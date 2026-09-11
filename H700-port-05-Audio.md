# 05 — Audio

This chapter explains how H700 audio works, the choices made, and the diagnostic evidence.
The maintained test report is [08 — Testing status](H700-port-08-Testing-status); release
requirements and work left for later are in [09 — Roadmap](H700-port-09-Roadmap).

## Playback architecture

`SND_init` (shared `api.c`) → SDL audio → **ALSA backend → card 0 `audiocodec`**.
`SDL_AUDIODRIVER=alsa` exported by launch.sh. GBA/SNES/PS1 run full speed with clean
audio and no underruns in early H700 tests; see the testing report for the
devices currently tested.

```
card 0: audiocodec   ← speaker / lineout / headphone (the one we use)
card 1: ahubdam
card 2: ahubhdmi     ← HDMI audio
```

## The dlopen'd-ALSA fix (the port's hardest bug — full story)

Symptom: audio played but was glitchy/"sliced". What caused it:

1. SDL2 linked directly against the tg5040 SDK's `libasound`. This copy has **no symbol
   versioning**. The SDK's copy of libasound was also bundled at first.
2. The device's libasound is versioned. At runtime, the dynamic linker matched
   SDL's *unversioned* references to the **legacy `ALSA_0.9` compatibility symbols**.
   These pass values, not the modern pointer-in/out arguments. This affected the
   whole `snd_pcm_hw_params_set_*` family.
3. `snd_pcm_hw_params_set_rate_near` therefore behaved wrongly. It clamped the codec to
   **192 kHz** while SDL believed it got **32.768 kHz**. Resampling then produced
   sliced audio.

Fix (commit `752cefe8`): build SDL2 with `--enable-alsa-shared` so it **dlopens the
device's own libasound**. `dlsym` always chooses the default (current) symbol
version. The bundled libasound copy was removed. Only `libtinyalsa` (used directly by
libmsettings) is bundled. Broader lesson in 01: prefer dlopen over cross-linking
for libraries that exist on the target.

## Volume and mute behavior (libmsettings — details in 03)

- Master: `digital volume`, a 0–63 **attenuator with a reversed scale** — code writes
  `100 - val` percent. Confirmed correct by listening; the control's TLV metadata is
  wrong, so do not trust `amixer` ranges here. `lineout volume` secondary.
- Mute: `SPK` switch off + saved/restored volume (H700 has no
  `/sys/class/speaker/mute`). The settings application enables the mute toggle.
- Early test evidence: on RG40XXV and RG34XXSP, the volume UI and audible level range
  behaved as intended from mute through 100%.
- Suspend: the `suspend` script saves the full mixer state (`alsactl store`) in
  `before()` and **restores it in `after_sync()`** on resume (an early version had
  the restore commented out; it's live now).

## Headphone jack routing and detection

**Hardware behavior:** plugging headphones auto-mutes the speaker and routes audio
to the jack with no help from NextUI.

**Software:** Brick-style `SetJack` / separate speaker vs headphones volume / HP
volume icon are **not** connected in the h700 code. `keymon` never checks for a jack event.
`GetJack()` therefore stays 0, and the volume UI keeps the speaker path. This affects only the display /
separate volume levels. Routing does not depend on it. The HP-icon/independent-
volume improvement is classified in 09. (`jack_state` sysfs was
historically always 0 and was never needed once hardware auto-mute was confirmed.)

## Bluetooth audio — stock-first A2DP enabled

The clean 2026 RG40XXV stock image contains BlueALSA 4.2.0, its ALSA PCM/control
plugins, `/etc/alsa/conf.d/20-bluealsa.conf`, and the system D-Bus policy. A live
startup check confirmed that `bluealsa -p a2dp-source` gets `org.bluealsa` and
registers two SBC source endpoints below `/org/bluez/hci0`.

H700 now follows the tg5040 start/stop flow using only stock components:
- `bt_init.sh` starts BlueALSA only after `hci0` and stock BlueZ are ready. It waits for
  its D-Bus name. It uses BlueALSA's default volume mode with `--initial-volume=100`.
  It logs useful startup failures. It leaves out `--a2dp-volume`, which can
  leave AirPods at absolute volume zero on this firmware
- `/usr/bin/bluealsa`, the ALSA PCM/control plugins, SBC runtime, ALSA configuration,
  and BlueZ all come from the stock firmware; none are bundled or replaced
- settings provides the existing maximum-sampling-rate control (the H700-specific
  `NO_BT_AUDIO` build gate is removed)
- shared `audiomon` selects the connected device and writes `$HOME/.asoundrc`. MinArch's
  existing device watcher then reopens SDL audio against the stock `bluealsa` PCM. The
  H700 build alone omits the `delay 0` option rejected by its stock BlueALSA plugin;
  tg5040 and tg5050 output stays the same
- disabling Bluetooth stops BlueALSA before BlueZ; no `bluetoothd`, `bluetoothctl`,
  or other BlueZ component is bundled or replaced

### Evidence and observed behavior

**RG40XXV / AirPods 4 ANC:** pairing, remembered pairing,
manual connection, A2DP routing, SBC transport, and audible game audio all pass.
Putting the AirPods back in their case disconnects them and restores audio to the
internal speaker as expected.
The original silent stream was not a 44.1/48 kHz problem. BlueZ created the AirPods
transport with absolute volume zero. Setting its `MediaTransport1.Volume` to 127 made
the already-running stream audible. The shipped path instead starts BlueALSA with an
initial mixer volume and has libmsettings update the connected A2DP mixer control.
A timing conflict when publishing an A2DP PCM was also seen during an artificial daemon
restart while the device remained logically connected. There is no
H700-only workaround in shared code for this. Such a workaround requires the problem to happen again during a normal connection.

### Connection policy and operating limits

NextUI deliberately does not control AirPods auto-connect. They commonly connect
to a nearby paired iPhone or Mac instead. NextUI keeps the pairing and provides the
reliable manual Connect path. If the stock firmware has no working BlueALSA, the
device remains controller-only rather than receiving a replacement Bluetooth audio
stack from NextUI.

## Sample rates

`PLAT_pickSampleRate`: tg5040 logic. One H700-specific fix: it must not call
`GetAudioSink()` (shared-memory settings) — minarch calls it before `InitSettings()`
maps the shm. This caused a segfault. It now checks only `PLAT_bluetoothConnected()`.
Codec natively supports 48000/44100.
