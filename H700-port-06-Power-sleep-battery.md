<a id="06--power-sleep-battery-lid"></a>

# 06. Power, sleep, battery, and lid

This page explains H700 power management: how the platform behaves, the code
choices, what went wrong, and what to check. The pre-merge test evidence and device
results are in [08-testing-status](H700-port-08-Testing-status#power-sleep-and-battery).
Stage requirements and accepted behavior are in [09-roadmap](H700-port-09-Roadmap).

## Sleep/wake incident and resolution (2026-07-09)

The former "#1 open defect" turned out to be four separate bugs. All four were
found and fixed:

1. **Deep sleep powered off instead of suspending.** The `suspend` script began with
   `set -uo pipefail`. The device's `/bin/sh` rejects `-o pipefail`, so the script
   exited with code 2 *before it ever wrote to `/sys/power/state`*. `PWR_deepSleep`
   treats a non-zero script exit as a failed suspend and then calls `PWR_powerOff`.
   Fix: use `set -u` only. A comment in the script warns about this.
2. **Second and later sleeps bounced back awake (about 1 s of black screen).** The
   persistent `wake_fd`, a second open of event0 that only `PLAT_shouldWake` uses,
   was never drained while the device was awake. The power-key release that
   *triggered* the sleep was still waiting in the buffer, and it woke the device
   instantly. Only the first sleep of each process worked, because the fd was opened
   only when first needed. Launching any pak "fixed" it once by restarting
   nextui.elf. Fix: `drain_wake_fd()` runs on every `PLAT_pollInput`.
3. **Closing the lid never caused sleep.** Lid close injected
   `just_released |= BTN_SLEEP`, but the manual-sleep condition in `PWR_update` also
   requires `power_pressed_at`, which only a real power-key press sets. The injected
   event could never cause sleep. Fix: lid close now calls the new
   `PWR_requestSleep()` (api.c), and the existing "hardware requested sleep" branch
   handles it. The old injection also ran wrongly on lid *open*. It has been removed.
4. **Keys and UI froze for about 5–10 s after wake.** Two causes combined:
   - (a) The script's `after()` step (alsactl restore, syncsettings, and the WiFi/BT
     restart) had to finish before the caller could return from `system()`.
   - (b) Far worse, if an ALSA PCM stays open across suspend, SDL takes about
     9–10 s to close it on wake (`SND_quit` inside `SND_resetAudio`).

   Fix: `PWR_enterSleep` now calls `SND_quit()`, which closes the healthy PCM
   *before* suspend, so wake only needs to reopen it. Since `h700-rc9` (`fa86a2a5`)
   this requires `SND_CLOSE_ON_SLEEP`, which only H700 defines. Other platforms
   keep pausing audio. The script now splits resume
   work into two parts. `after_sync` runs alsactl and syncsettings and must finish
   before the script exits. `after_async &` restarts WiFi/BT and runs the hooks in
   the background. Measured time from wake to response is about 0.5–1.2 s. Audio
   reinit takes 150–200 ms, down from 9–10 s.

POWER-01 through POWER-04 in the
[test report](H700-port-08-Testing-status#power-sleep-and-battery) record the
hardware evidence for the fixed paths, including repeated cycles, autosleep, in-game
resume, lid handling, and state restoration. The code leaves long-press power-off
unchanged.

Stockmod and logind were ruled out as causes. Our launch.sh drop-in sets
`HandlePowerKey=ignore`. stockmod's `pwr_new.sh` does not run under NextUI. No evdev
device exposes a lid switch (`sw=0` everywhere). The hall sensor exists *only* as
the AXP2202 `hallkey` sysfs node that our code polls, so nothing else can react to
it.

## Hardware facts (00 has the full list)

- `/sys/power/state` lists `freeze mem`, and `echo mem` suspend works.
- The only wake source is the **power button** (AXP2202 PEK). RTC alarm wake does
  not fire.
- WiFi does not recover by itself after resume, so it must be restarted (07).

<a id="sleep-design-as-shipped"></a>

## How sleep works

As shipped, sleep has two layers, as on tg5040:

1. **Screen-off light sleep.** `PLAT_enableBacklight(0)` sets raw brightness to 0
   through the `/dev/disp` ioctl, blanks the framebuffer through
   `/sys/class/graphics/fb0/blank`, and turns `work_led` off. The governor switches
   to powersave. The `work_led` write is from `h700-rc9`; through `h700-gm` this call
   turned the LED **on** for sleep (00). Since `h700-rc9`, HDMI sleep also calls
   `PLAT_enableBacklight`, which then changes only the LED.
2. **Deep sleep.** `PLAT_supportsDeepSleep()=1`, and the generic
   `PLAT_deepSleep()` runs `skeleton/SYSTEM/h700/bin/suspend`:
   - `before()` turns off `work_led` and the RGB LED MCU rail (`mcu_pwr`), runs the
     `pre-sleep.d` hooks, saves the mixer state with `alsactl store`, and stops
     bluetoothd and wpa_supplicant.
   - If the SP-only `axp2202-battery/os_sleep` attribute exists, the script writes
     stock's saved Super Standby value (`16`) before every attempt. The vendor driver
     treats any non-zero value the same way, but matching stock keeps the code easy
     to recognize. This value selects full USB-controller suspend and removes
     hall-open (lid open) from the kernel wake set. Non-SP kernels have no such
     attribute and already use full USB suspend.
   - The script runs `echo mem > /sys/power/state` in a retry loop of 5 tries. It
     uses the tg5040-style workaround for false failures: if the device was asleep
     for more than 5 s, a write that looks failed counts as success.
   - If the lid is still closed after a successful wake (`hallkey` reads `0`), the
     script suspends again instead of returning. See the lid section below.
   - `after_sync()` runs before the script exits. It turns `work_led` and `mcu_pwr`
     back on, restores the mixer with
     `alsactl restore`, and runs **`syncsettings.elf`**, which reapplies volume,
     brightness, color temperature, **and the displaycal gamma LUT**. It also calls the
     contrast, saturation and exposure setters, which do nothing on H700 since
     `h700-rc9` (03). The panel loses the display settings across suspend. This step
     must finish before the script exits, because the caller reinitializes ALSA as
     soon as `system()` returns. Running alsactl restore at the same time stalls ALSA
     initialization.
   - `after_async()` runs in the background (`&`). It restarts the WiFi and BT
     services, then runs the `post-resume.d` hooks. This takes about 5 s, so it must
     not delay the script's exit. Otherwise, the caller cannot handle input for that
     long.
   - The script skips systemd on purpose and writes to sysfs directly, so it works the
     same on BaseOS, which has no systemd. When logind
     is present (stock OS and StockMod), launch.sh makes a best-effort attempt to install a drop-in
     (`HandlePowerKey=ignore`, `HandlePowerKeyLongPress=ignore`) and restarts logind,
     so logind does not handle the power key (02).

<a id="wake--autosleep"></a>

### Wake and automatic sleep

- `PLAT_shouldWake` reads the power key (code 116) from a persistent non-blocking fd
  on event0. While the device is awake, every `PLAT_pollInput` drains the same fd
  (see fix #2 above). The lid check is described below. Generic autosleep (`PWR_*`
  in api.c, with its idle timeout, disabled while charging or on HDMI) works
  unchanged on top of this.

## Lid (RG34XXSP)

The lid sensor is read from `LID_PATH = axp2202-battery/hallkey`. `PLAT_initLid` sets `has_lid` if that file
exists (it is absent on RG40XXV). Hardware tests verified the polarity: 1 means
open. Closing the lid calls `PWR_requestSleep()`, which starts the normal two-stage
sleep: screen off, then suspend after the suspend timeout. Opening the lid wakes the
device from *screen-off* sleep, because `PLAT_shouldWake` polls hallkey. Waking from
*deep* suspend requires the power key, because the hall sensor is not a kernel wake
source. This matches stock firmware and is considered desirable.

The software is meant to ignore the power key while the lid is closed, and
`PLAT_shouldWake()` has that check. On hardware, POWER can still wake **light**
sleep while the lid is closed. In **deep** sleep, if POWER briefly wakes the unit
and the lid is still closed, the unit goes back to sleep. The lifecycle decision is
in the [roadmap](H700-port-09-Roadmap#accepted-behavior-and-non-gates).

## Battery

- `PLAT_getBatteryStatus` reads `axp2202-battery/capacity`, `axp2202-usb/online`
  and `axp2202-battery/time_to_full_now`, and shared code maps the level into broad
  groups. Since `h700-rc9` (`7e641b76`), H700 reports charging only when USB `online`
  is 1 **and** `time_to_full_now` is positive, as tg5040 does. The commit cites the
  RG SP, which reports a positive time-to-full while charging. Through `h700-gm`, H700
  used the USB `online` value alone, so USB power always counted as charging.
  The recorded RG34XXSP evidence in POWER-04 and POWER-05 is from the earlier rule. One observation after
  a long suspend found the top-right battery icon and the Battery pak temporarily out
  of sync, although a fresh boot reported a reasonable level. Check for a stale
  cached value or a gap in polling after a long suspend.
- **"Keep awake over USB"** (upstream #783). Through `h700-gm`,
  `PLAT_isUSBConnected()` was a stub that returned 0, and the Settings toggle was
  tg5040-only. Since `h700-rc9` (`53f704cb`), `PLAT_isUSBConnected()` returns 1 when a
  USB device controller under `/sys/class/udc/*/state` reads `configured`, the same
  check as tg5040, and Settings shows "Keep awake over USB" on H700. The commit cites
  the RG SP, whose controller reports `configured` when connected to a computer.
  [CAP-02](H700-port-08-Testing-status#capability-boundaries) records the rc8 state;
  no H700 test of the new setting is recorded.
- While charging, lid or power-key sleep reaches only screen-off light sleep. This
  matches the shared `PWR_waitForWake()` behavior: the charging check deliberately
  skips `PWR_deepSleep()` and checks again a minute later. This is shared product
  behavior, not a failed suspend attempt or an H700-specific override. See POWER-04
  and the [roadmap](H700-port-09-Roadmap#accepted-behavior-and-non-gates). Since the
  `h700-rc9` charging rule above, a device on USB power whose `time_to_full_now` is 0
  (for example, a full battery) no longer counts as charging, so this check no longer
  blocks deep sleep for it. No test of that case is recorded.
- Richer metrics (`time_to_empty_now`, `voltage_now`, `temp`, and `charge_counter`)
  are available for future batmon extensions. The code does not use them.
- Standby drain: [POWER-06](H700-port-08-Testing-status#power-sleep-and-battery) is
  complete. It verified the sleep-drain work against the stock OS on RG34XXSP. This
  replaces the earlier rough, capacity-only observation from before Super Standby
  (40% down to 33% over 8.5 h).

## Power off / reboot

The launch loop watches for sentinel files. `/tmp/poweroff` runs `poweroff_next`,
and `/tmp/reboot` runs `reboot_next`. Each falls back to the plain `poweroff` or
`reboot` command if the tool exits non-zero. That command is systemd's on the stock
OS and StockMod, and BaseOS's own shutdown wrapper on BaseOS. u-boot and the stock firmware handle charging
while the device is off, before our boot hijack runs, and we leave that untouched.

### The AXP2202 needs an explicit software power-off

The port first shipped plain `poweroff`, assuming that "systemd poweroff works
fine". It does not. `reboot(LINUX_REBOOT_CMD_POWER_OFF)` calls the kernel's generic
`axp20x_power_off`, which writes `AXP20X_OFF_CTRL` at **0x32**. That is not the
power-off register on this part. The AXP2202 (the same die as the AXP717) moved the
on/off control group, which the AXP2101 keeps at 0x10, to **0x27**, so the kernel's
write does nothing. The CPU stops, but the power rails stay on. `PLAT_powerOff` has
already turned off the backlight and blanked the framebuffer, so the user sees "the
screen went black but it never turned off".

`workspace/h700/poweroff_next/` fixes this. It is adapted from tg5040's tool, which
was itself vendored from Helaas's `nextui-brick-poweroff-hook`. It writes this
sequence to the AXP2202 at 0x34:

| Write | Why |
|---|---|
| `0x40`–`0x44` ← `0x00` | Block every IRQ source |
| `0x48`–`0x4C` ← `0xFF` | Clear pending IRQ status (write-1-to-clear) |
| `0x22` ← `0x0A` | `PWROFF_EN`: bit0=0 button event powers off (not restart), bit1 long-press, bit3 LDO-OC, bit2 die-overtemp off |
| `0x27` ← `0x01` | `SOFT_PWROFF` bit0 starts power-off |

Masking the IRQs is probably the main fix. A pending unmasked IRQ holds the AXP's
IRQ pin low, and after more than 16 ms that powers the PMU straight back on. Stock
firmware enables the power-key edge IRQs (`PONP`/`PONN` in `IRQ_EN1`), so the same
press that asked for power-off is the most likely cause of powering back on. The
`0x27` write is a plain store, not a read-modify-write. It also clears bit3, which
makes the system restart when PWROK is pulled low. Stock H700 firmware sets that bit
(observed as `0x27 = 0x08`).

**This is not a battery disconnect.** Battery disconnect is `0x12` bit 3
(`BATFET_CTRL`), and the sequence never touches it. The "soft-disconnect the
battery" description of the Brick fix came from an earlier brute-force experiment,
which used different registers and gave them the wrong names. `0x12` has an eFuse
default and controls the battery-only powered-off case. Leave it alone.

<a id="h700-specific-divergences-from-the-tg5040-tool"></a>

### H700 differences from the tg5040 tool

- **The bus is auto-detected**, not hardcoded. tg5040 uses `/dev/i2c-6`, but H700
  has the PMIC on `/dev/i2c-5` (`soc/twi5/i2c-5/5-0034`). The tool scans
  `/sys/bus/i2c/devices/*/name` for an `axp*` device at 0x34 and falls back to
  `/dev/i2c-5`.
- **The card path is resolved with `realpath`.** `SDCARD_PATH` is `/mnt/SDCARD`,
  which launch.sh makes a symlink (or bind mount) onto `/mnt/sdcard`. `/proc/mounts`
  and `/proc/*/fd` both name the resolved path, so tg5040's string comparisons
  against `/mnt/SDCARD` would never match here.
- **No global process kill.** tg5040 sends SIGTERM and SIGKILL to every pid before
  powering off. On BaseOS, BusyBox init respawns the
  frontend session from `/etc/inittab`. This does not apply to the stock OS or StockMod. The entry was `::respawn:/sbin/nextui-session` in BaseOS
  v1.1.0 and became `::respawn:/sbin/frontend-session` in later releases, after BaseOS
  commit `5d33a22`. Killing launch.sh there starts a *new* frontend that
  races the shutdown. That race is the exact failure this tool fixes. The PMIC cuts
  all power at once, so no processes need to be cleaned up first.
  `CFG_getPowerOffProtection()` controls whether the tool runs a sync, swapoff, and
  detach-unmount, and it controls nothing more.
- **`reboot_next` does no PMIC writes at all.** Restarting is the SoC's job. The
  tool exists for a predictable sync and signal blocking. (tg5040's launch.sh calls
  `reboot_next` but never builds or ships it, so on the Brick that line gives
  command-not-found and is followed by `exit 0`.)
- `--dry-run` reports the detected bus, the resolved card path, and the planned
  writes, and it touches nothing. It is safe to run on a live device.

## CPU / GPU governor

`governor.sh` reads the list of available CPU frequencies. Auto uses `schedutil`
across the full advertised range. Performance uses `performance` at the highest
advertised frequency. Powersave uses `conservative`, capped mid-range. H700's
advertised 1.5 GHz ceiling is within the specification and is not an overclock, so
Auto no longer caps its maximum one frequency step below that ceiling. Menu and
in-game profiles use the shared settings, and performance is forced during game
launch. Manual in-game changes work without problems.

~~RG34XXSP MD Auto CPU slowdown~~ Fixed (user-verified 2026-07-20). Earlier, some
shader and scale combinations left Auto near 480 MHz, and play felt slow. Tests no
longer reproduce this. Manual powersave and performance were already smooth. The
CPU has a single cluster, so there is no core pinning.

The same script also manages the GPU frequency floor. Stock `simple_ondemand` sets
the clock too low for vsync-paced shader loads with brief spikes. It measures the
percentage of time the GPU is busy over 100 ms, which does not account for a single
missed frame. So auto and performance raise the GPU `min_freq` to the highest
advertised rate, and powersave drops it to the minimum. The measured cost on RG40XXV
is about 0.5% of a 6-hour run (about 2 minutes). The HUD read path finds the working
`devfreq` node once (with 648 MHz as a last-resort fallback), so minarch does not
waste CPU checking dead paths every frame.
