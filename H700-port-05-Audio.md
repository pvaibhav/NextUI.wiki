<a id="05--audio"></a>

# 05. Audio

This chapter explains how H700 audio works, the choices made, and the diagnostic
evidence. The pre-merge test record is
[08. Testing status](H700-port-08-Testing-status). Release requirements and work left
for later are in [09. Roadmap](H700-port-09-Roadmap).

<a id="playback-architecture"></a>

## How playback works

`SND_init` in shared `api.c` opens SDL audio, which uses the **ALSA backend on card
0, `audiocodec`**. launch.sh exports `SDL_AUDIODRIVER=alsa`. In early H700 tests,
GBA, SNES, and PS1 ran at full speed with clean audio and no underruns. The testing
report lists the devices tested so far.

```
card 0: audiocodec   ← speaker / lineout / headphone (the one we use)
card 1: ahubdam
card 2: ahubhdmi     ← HDMI audio
```

<a id="the-dlopend-alsa-fix-the-ports-hardest-bug--full-story"></a>

## Glitchy audio and the dlopen ALSA fix

This was the port's hardest bug. Audio played, but it was glitchy and sounded
"sliced". The cause:

1. SDL2 was linked directly against the tg5040 SDK's `libasound`, and that copy has
   **no symbol versioning**. At first, the port also bundled the SDK's copy of
   libasound.
2. The device's libasound is versioned. At runtime, the dynamic linker matched SDL's
   *unversioned* references to the **legacy `ALSA_0.9` compatibility symbols**.
   These pass values instead of the modern pointer in/out arguments. This affected
   the whole `snd_pcm_hw_params_set_*` family.
3. As a result, `snd_pcm_hw_params_set_rate_near` behaved wrongly. It clamped the
   codec to **192 kHz** while SDL believed it got **32.768 kHz**. Resampling then
   produced sliced audio.

The fix (commit `752cefe8`) builds SDL2 with `--enable-alsa-shared`, so SDL **loads
the device's own libasound with dlopen**. `dlsym` always picks the default (current)
symbol version. The bundled libasound copy was removed. Only `libtinyalsa`, which
libmsettings uses directly, is bundled. The broader lesson is in 01: for libraries
that exist on the target, prefer dlopen over cross-linking.

<a id="volume-and-mute-behavior-libmsettings--details-in-03"></a>

## Volume and mute behavior (libmsettings, details in 03)

- Master volume uses the `digital volume` control, a 0–63 **attenuator with a
  reversed scale**, so the code writes `100 - val` percent. Listening tests confirmed
  that this is correct. The control's TLV metadata is wrong, so do not trust `amixer`
  ranges here. `lineout volume` is a secondary control.
- H700 has no `/sys/class/speaker/mute` and no Fn mute switch. Setting volume 0
  turns the `SPK` and `LINEOUT` switches off, and any other level turns them on.
  Settings hides the FN-switch mute toggle menu on H700.
  `hasMuteToggle()` is true only for tg5040 and tg5050, in both `h700-rc8` and the
  merged code.
- Early test evidence: on RG40XXV and RG34XXSP, the volume UI and the audible level
  behaved as intended across the whole range from mute to 100%.
- On suspend, the `suspend` script saves the full mixer state with `alsactl store`
  in `before()` and **restores it in `after_sync()`** on resume. An early version had
  the restore commented out. It runs now.

## Headphone jack routing and detection

**Hardware behavior.** When you plug in headphones, the hardware mutes the speaker
and routes audio to the jack by itself. NextUI does nothing for either step.

**Software.** The h700 code does **not** connect the Brick-style jack features:
`SetJack`, separate speaker and headphone volumes, and the headphone volume icon.
`keymon` never checks for a jack event, so `GetJack()` stays 0 and the volume UI
keeps using the speaker path. This affects only the display and the separate volume
levels. Routing does not depend on it. 09 classifies the improvement for a headphone
icon and independent volume. (The `jack_state` sysfs value was always 0 in past
checks, and it was never needed once hardware auto-mute was confirmed.)

<a id="bluetooth-audio--stock-first-a2dp-enabled"></a>

## Bluetooth audio with stock A2DP

A2DP Bluetooth audio is enabled, and it uses the stock firmware's components first.
The clean 2026 RG40XXV stock image contains BlueALSA 4.2.0, its ALSA PCM and control
plugins, `/etc/alsa/conf.d/20-bluealsa.conf`, and the system D-Bus policy. A live
startup check confirmed that `bluealsa -p a2dp-source` gets the `org.bluealsa` name
and registers two SBC source endpoints under `/org/bluez/hci0`.

H700 now follows the tg5040 start and stop flow, using only stock components:
- `bt_init.sh` starts BlueALSA only after `hci0` and stock BlueZ are ready, then
  waits for BlueALSA's D-Bus name. It uses BlueALSA's default volume mode with
  `--initial-volume=100` and logs useful startup failures. It leaves out
  `--a2dp-volume`, which can leave AirPods at absolute volume zero on this firmware.
- `/usr/bin/bluealsa`, the ALSA PCM and control plugins, the SBC runtime, the ALSA
  configuration, and BlueZ all come from the stock firmware. NextUI does not bundle
  or replace any of them.
- Settings provides the existing maximum sampling rate control. The H700-specific
  `NO_BT_AUDIO` build gate has been removed.
- Shared `audiomon` selects the connected device and writes `$HOME/.asoundrc`.
  MinArch's existing device watcher then reopens SDL audio on the stock `bluealsa`
  PCM. Only the H700 build leaves out the `delay 0` option, which its stock BlueALSA
  plugin rejects. Output on tg5040 and tg5050 stays the same.
- Turning Bluetooth off stops BlueALSA before BlueZ. NextUI does not bundle or
  replace `bluetoothd`, `bluetoothctl`, or any other BlueZ component.

### Evidence and observed behavior

**RG40XXV with AirPods 4 ANC.** Pairing, remembered pairing, manual connection, A2DP
routing, SBC transport, and audible game audio all pass. Putting the AirPods back in
their case disconnects them and returns audio to the internal speaker, as expected.

The original silent stream was not a 44.1/48 kHz problem. BlueZ created the AirPods
transport with absolute volume zero, and setting its `MediaTransport1.Volume` to 127
made the already-running stream audible. The shipped path works differently. It
starts BlueALSA with an initial mixer volume, and libmsettings updates the connected
A2DP mixer control.

A timing conflict while publishing an A2DP PCM was also seen, during an artificial
daemon restart while the device stayed logically connected. Shared code has no
H700-only workaround for it. Adding one would require the problem to happen again
during a normal connection.

### Connection policy and operating limits

NextUI deliberately does not control AirPods auto-connect, because AirPods often
connect to a nearby paired iPhone or Mac instead. NextUI keeps the pairing, and
manual Connect is the reliable way to connect them. If the stock firmware has no
working BlueALSA, the device stays controller-only. NextUI does not supply a
replacement Bluetooth audio stack.

## Sample rates

`PLAT_pickSampleRate` uses the tg5040 logic, with one H700-specific fix. It must not
call `GetAudioSink()`, which reads the shared-memory settings, because minarch calls
`PLAT_pickSampleRate` before `InitSettings()` maps the shared memory. Calling it
there caused a segfault. The function now checks only `PLAT_bluetoothConnected()`.
The codec natively supports 48000 and 44100 Hz.
