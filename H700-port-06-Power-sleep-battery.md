# 06 — Power, Sleep, Battery, Lid

This page explains H700 power management: how the platform behaves, code
choices, what went wrong, and what to check. The current test evidence and
device results are in [08-testing-status](H700-port-08-Testing-status#power-sleep-and-battery);
stage requirements and accepted behavior are in
[09-roadmap](H700-port-09-Roadmap).

## Sleep/wake incident and resolution (2026-07-09)

The former "#1 open defect" turned out to be four separate bugs, all found and fixed:

1. **Deep sleep powered off instead of suspending.** The `suspend` script began with
   `set -uo pipefail`; the device's `/bin/sh` rejects `-o pipefail` and the script
   exited 2 *before ever writing to `/sys/power/state`*. `PWR_deepSleep` treats a
   non-zero script exit as suspend failure and then calls `PWR_powerOff`. Fix:
   `set -u` only (comment in the script warns about this).
2. **Second and later sleeps bounced back awake (~1 s black screen).** The persistent
   `wake_fd` (a second open of event0 used only by `PLAT_shouldWake`) was never
   emptied while awake. The power-key release that *triggered* a sleep was still
   waiting in the buffer. It woke the device instantly. Only the first sleep of a process worked
   (fd opened only when needed); launching any pak "fixed" it once by restarting nextui.elf.
   Fix: `drain_wake_fd()` runs every `PLAT_pollInput`.
3. **Lid close never slept.** Lid close injected `just_released |= BTN_SLEEP`, but the
   manual-sleep condition in `PWR_update` also requires `power_pressed_at` (a real
   power-key press). The injected event could never cause sleep. Fix: lid close now calls the new
   `PWR_requestSleep()` (api.c), which the existing "hardware requested sleep" branch
   handles. The old injection also ran wrongly on lid *open*. It has been removed.
4. **Keys/UI frozen ~5–10 s after wake.** Two causes combined: (a) the script's
   `after()` (alsactl restore, syncsettings, wifi/bt restart) had to finish before
   the caller could return from `system()`. (b) Far worse, if an ALSA PCM stays open across
   suspend, SDL takes ~9–10 s to close it on wake (`SND_quit` inside `SND_resetAudio`).
   Fix: `PWR_enterSleep` now calls `SND_quit()`. This closes the healthy PCM *before*
   suspend, so wake only needs to reopen it. The script splits resume work into `after_sync`
   (alsactl/syncsettings, must finish before the script exits) and `after_async &`
   (wifi/bt/hooks). Measured time from wake to response: ~0.5–1.2 s (audio reinit 150–200 ms,
   formerly 9–10 s).

Hardware evidence for the fixed paths—including repeated cycles, autosleep,
in-game resume, lid handling, and state restoration—is recorded in POWER-01 through
POWER-04 of the [test report](H700-port-08-Testing-status#power-sleep-and-battery). The
code leaves long-press power-off unchanged.

Stockmod/logind was ruled out as a cause. `HandlePowerKey=ignore` is in place through our
launch.sh drop-in. stockmod's `pwr_new.sh` is not running under NextUI. No evdev
device exposes a lid switch (`sw=0` everywhere). The hall sensor exists *only* as the
AXP2202 `hallkey` sysfs node that our code polls. Nothing else can react to it.

## Hardware facts (00 has the full list)

- `/sys/power/state` = `freeze mem`; `echo mem` suspend works
- Wake source: **power button only** (AXP2202 PEK). RTC alarm wake does not fire.
- WiFi does not recover on its own after resume — must be restarted (07).

## Sleep design (as shipped)

Two layers, as on tg5040:

1. **Screen-off light sleep** — `PLAT_enableBacklight(0)`: raw brightness 0 via
   `/dev/disp` ioctl + fb blank (`/sys/class/graphics/fb0/blank`) + `work_led` off;
   governor set to powersave.
2. **Deep sleep** — `PLAT_supportsDeepSleep()=1`; generic `PLAT_deepSleep()` runs
   `skeleton/SYSTEM/h700/bin/suspend`:
   - `before()`: `alsactl store` mixer state, stop bluetoothd/wpa_supplicant,
     `pre-sleep.d` hooks
   - when the SP-only `axp2202-battery/os_sleep` attribute exists, write stock's
     saved Super Standby value (`16`) before every attempt. Any non-zero value is
     equivalent in the vendor driver, but matching stock keeps the code
     easy to recognize. This selects full USB-controller suspend and removes hall-open from
     the kernel wake set; non-SP kernels have no attribute and already use full USB
     suspend.
   - `echo mem > /sys/power/state` in a retry loop (5 tries, with the tg5040-style
     false-negative workaround: if we were asleep >5 s, a failed-looking write is
     counted as success)
   - `after_sync()` (before the script exits): `alsactl restore` mixer,
     **`syncsettings.elf`** (re-applies volume, brightness, colortemp, contrast,
     saturation, exposure **and the displaycal gamma LUT** — the panel does lose
     state across suspend). This must finish before the script exits. The caller reinitializes ALSA
     as soon as `system()` returns. Running alsactl restore at the same time stalls ALSA initialization.
   - `after_async()` (backgrounded, `&`): restart wifi/bt services, then
     `post-resume.d` hooks. This takes ~5 s. It must not delay the script's exit. Otherwise,
     the caller cannot handle input for that long.
   - systemd is skipped on purpose (direct sysfs write); when logind is present,
     launch.sh best-effort installs a drop-in (`HandlePowerKey=ignore`,
     `HandlePowerKeyLongPress=ignore`) and restarts logind so it does not handle the
     power key (02)

### Wake & autosleep
- `PLAT_shouldWake`: power-key (code 116) read from a persistent non-blocking fd on
  event0; the same fd is drained every `PLAT_pollInput` while awake (see fix #2
  above); lid gate below. Generic autosleep (`PWR_*` in api.c: idle timeout, disabled
  while charging/HDMI) works unchanged on top.

## Lid (RG34XXSP)

`LID_PATH = axp2202-battery/hallkey`; `PLAT_initLid` sets `has_lid` if the file exists
(absent on RG40XXV). Polarity verified on hardware: 1 = open. Lid close →
`PWR_requestSleep()` → normal two-stage sleep (screen off, then suspend after the
suspend timeout). Lid open wakes from *screen-off* sleep (hallkey polled by
`PLAT_shouldWake`); waking from *deep* suspend requires the power key because the hall
sensor is not a kernel wake source — same as stock firmware, considered desirable.
The software is meant to ignore power while the lid is closed.
`PLAT_shouldWake()` has that check. Hardware: POWER can still wake **light** sleep
while the lid is closed. In **deep** sleep, if POWER briefly wakes the unit and the
lid is still closed, the unit returns to sleep. The lifecycle decision is in the
[roadmap](H700-port-09-Roadmap#accepted-behavior-and-non-gates).

## Battery

- `PLAT_getBatteryStatus`: `axp2202-battery/capacity` + `axp2202-usb/online`, with
  broad level groups in shared code. H700 uses the USB `online` value directly; unlike
  tg5040 it does not also require a positive `time_to_full_now`. The recorded
  RG34XXSP evidence is in POWER-04 and POWER-05. One long-suspend observation found the
  top-right battery icon and Battery pak temporarily out of sync, despite a reasonable
  reported level after a fresh boot. Check for an old cached value or a gap in polling after
  long suspend.
- **Not supported:** “Keep awake over USB” (upstream #783). `PLAT_isUSBConnected()` is
  a stub returning 0; the Settings toggle remains tg5040-only. Charging already blocks
  deep sleep via `is_charging`; gadget/data keep-awake is not implemented.
- While charging, lid or power sleep reaches screen-off/light sleep only. This matches
  shared `PWR_waitForWake()` behavior: the charging check deliberately skips
  `PWR_deepSleep()` and checks again a minute later. It is a shared product behavior,
  not a failed suspend attempt or an H700-specific override; see POWER-04 and the
  [roadmap](H700-port-09-Roadmap#accepted-behavior-and-non-gates).
- Richer metrics (`time_to_empty_now`, `voltage_now`, `temp`, `charge_counter`) are
  available for future batmon extensions; not connected in the code.
- Standby drain: [POWER-06](H700-port-08-Testing-status#power-sleep-and-battery) completed —
  sleep-drain work verified against stock OS on RG34XXSP (replaces the earlier
  rough 40%→33% / 8.5 h capacity-only observation from before Super Standby).

## Power off / reboot

Launch-loop sentinels: `/tmp/poweroff` → `poweroff_next`, `/tmp/reboot` → `reboot_next`,
each falling back to the plain busybox/systemd command if the tool exits non-zero.
Charging-while-off is handled by u-boot/stock before our hijack, untouched.

### The AXP2202 needs an explicit software power-off

The port first shipped plain `poweroff` on the assumption that "systemd poweroff works
fine". It does not. `reboot(LINUX_REBOOT_CMD_POWER_OFF)` calls the kernel's generic
`axp20x_power_off`, which writes `AXP20X_OFF_CTRL` at **0x32** — not the power-off
register on this part. AXP2202 (same die as AXP717) moved the on/off control group the
AXP2101 keeps at 0x10 out to **0x27**, so the kernel's write does nothing. The CPU stops,
but the power rails stay on. `PLAT_powerOff` has already turned off the backlight and
blanked the framebuffer. The user sees "the screen went black but it never turned off".

`workspace/h700/poweroff_next/` fixes it, adapted from tg5040's tool (itself vendored
from Helaas's `nextui-brick-poweroff-hook`). Sequence, against the AXP2202 at 0x34:

| Write | Why |
|---|---|
| `0x40`–`0x44` ← `0x00` | Block every IRQ source |
| `0x48`–`0x4C` ← `0xFF` | Clear pending IRQ status (write-1-to-clear) |
| `0x22` ← `0x0A` | `PWROFF_EN`: bit0=0 button event powers off (not restart), bit1 long-press, bit3 LDO-OC, bit2 die-overtemp off |
| `0x27` ← `0x01` | `SOFT_PWROFF` bit0 — starts power-off |

Masking IRQs is likely the main fix. A pending unmasked IRQ holds the AXP's IRQ
pin low. After >16 ms, this powers the PMU straight back on. Stock firmware enables the power-key edge IRQs
(`PONP`/`PONN` in `IRQ_EN1`). So the same press that asked
for power-off is the most likely cause of powering back on. The `0x27` write is a plain store,
not read-modify-write. It also clears bit3 (PWROK pulled low restarts the system). This bit is
set on stock H700 firmware, observed as `0x27 = 0x08`.

**This is not a battery disconnect.** That is `0x12` bit 3 (`BATFET_CTRL`), which the
sequence never touches. The "soft-disconnect the battery" description used
for the Brick fix came from an earlier brute-force experiment. That experiment used different registers
and wrongly assigned names. `0x12` is eFuse-defaulted and controls the battery-only
powered-off case; leave it alone.

### H700-specific divergences from the tg5040 tool

- **Bus is auto-detected**, not hardcoded. tg5040 uses `/dev/i2c-6`; H700 has the PMIC
  on `/dev/i2c-5` (`soc/twi5/i2c-5/5-0034`). The tool scans
  `/sys/bus/i2c/devices/*/name` for an `axp*` at 0x34 and falls back to `/dev/i2c-5`.
- **The card path is resolved with `realpath`.** `SDCARD_PATH` is `/mnt/SDCARD`, which
  launch.sh makes a symlink (or bind mount) onto `/mnt/sdcard`. `/proc/mounts` and
  `/proc/*/fd` both name the resolved path, so the tg5040 string comparisons against
  `/mnt/SDCARD` would never match here.
- **No global process kill.** tg5040 SIGTERM/SIGKILLs every pid before powering off.
  On the base OS `/etc/inittab` has `::respawn:/sbin/nextui-session`, so killing
  launch.sh starts a *new* frontend racing the shutdown — the exact failure being
  fixed. The PMIC cuts all power at once, so no processes need to be cleaned up first;
  `CFG_getPowerOffProtection()` gates a sync + swapoff + detach-unmount and no more.
- **`reboot_next` does no PMIC writes at all** — a restart is the SoC's job. It exists
  for the predictable sync and signal blocking. (tg5040's launch.sh calls
  `reboot_next` but never builds or ships it, so on the Brick that line is a
  command-not-found followed by `exit 0`.)
- `--dry-run` reports the detected bus, resolved card path and planned writes, and
  touches nothing. Safe on a live device.

## CPU / GPU governor

`governor.sh` reads the available CPU frequency list. Auto uses `schedutil` across
the full advertised range, performance uses `performance` at the greatest advertised
frequency, and powersave uses `conservative` capped mid-range. H700's advertised
1.5 GHz ceiling is within the specification, rather than an overclock, so Auto no longer caps its
maximum one frequency step below that ceiling. Menu vs in-game profiles use the
shared settings; performance is forced during game launch. Manual in-game changes
work without problems.
~~RG34XXSP MD Auto CPU slowdown~~ Fixed (user-verified 2026-07-20): earlier, some
shader/scale combinations left Auto near 480 MHz and felt slow; tests no longer reproduce this.
Manual powersave/performance were already smooth. Single cluster → no core pinning.

The same script also manages the GPU floor. Stock `simple_ondemand` sets the clock too low for
vsync'd shader loads with brief spikes. It measures busy-% over 100 ms, which does not account for a single missed
frame. So auto/performance raise GPU `min_freq` to the greatest advertised rate.
Powersave drops it to the minimum. Measured cost on RG40XXV is about 0.5% of
a 6-hour run (~2 minutes); the HUD read path resolves the working `devfreq` node
once (648 MHz last-resort fallback) so minarch does not waste CPU checking dead
paths every frame.
