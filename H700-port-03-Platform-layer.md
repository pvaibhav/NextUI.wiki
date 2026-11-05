<a id="03--platform-layer-workspaceh700"></a>

# 03. Platform layer (`workspace/h700/`)

A guide to the platform API, device detection, input architecture, settings
backend, and H700-specific tools. Evidence is listed in [08](H700-port-08-Testing-status)
and release categories are in [09](H700-port-09-Roadmap).

The port started as a copy of `workspace/tg5040/`. Keep the
`generic_video.c`/`generic_wifi.c`/`generic_bt.c` includes and the current `PLAT_*` API.
Change hardware access to the H700 paths (00). Use only hardware
constants from the old rg35xxplus port (`git show 8cd78866:...`).

One platform supports all devices. `h700-device.sh` reads stock `RGXX_MODEL` and
exports exact `DEVICE` SKU tokens (see 02). `detect_device()` uses only `DEVICE`
and sets `panel_w` / `panel_h` (app framebuffer size) plus stick/LED capability
flags. Panel rotation on RG28XX is handled entirely by the SDL driver via
`SDL_ROTATION=1` (`needs_portrait_sdl`). The app does not rotate anything. See 04.

The `DEVICE` contract defines these analog-stick and LED capabilities:

| `$DEVICE` | Sticks | RGB LEDs |
|---|---|---|
| `rg28xx`, `rg34xx`, `rgsp`, `rg35xxplus`, `rg35xxsp` | none | no |
| `rg34xxsp`, `rg35xxh`, `rg35xxpro` | dual | no |
| `rg40xxv` | left only | 1 bank |
| `rg40xxh`, `rgcubexx` | dual | 2 banks |

Unknown models map to `rg35xxplus` (640×480, no sticks, no RGB). No H700 Anbernic
device has an Fn switch. The H700 PS1 pak binds L3/R3 so DualShock titles can use
stick clicks on models that have them.

The RG SP has no sticks, based on its device tree rather than spec sheets: its DTB has
no `keyL3`/`keyR3` nodes, none of the analog multiplexer pins the RG34XXSP carries
(`amux-en-gpios`, `A0_gpio`, `A1_gpio`, `adc-en-gpios`), and the GPADC itself is
`status = "disabled"`.

The Input pak uses the per-device capability flags to show only the sticks that exist,
including their analog axis movement and L3/R3 click state. This is verified on the
single-stick RG40XXV and dual-stick RG34XXSP: movement is shown correctly for the
left stick on RG40XXV and for both sticks on RG34XXSP.

<a id="platformh-as-shipped"></a>

## Definitions in platform.h

This excerpt shows the definitions in the merged code. `hdmi_active` is now declared in
shared `api.h` and set by `GFX_init` (see 04).

```c
extern int panel_w, panel_h;       // app framebuffer from DEVICE
extern double panel_fps;           // per-DEVICE panel refresh, set by detect_device()
extern int dev_has_lstick, dev_has_rstick;
extern int dev_has_rgb, dev_num_leds;
extern int needs_portrait_sdl;     // DEVICE=rg28xx

#define HAS_HDMI     1
#define HDMI_WIDTH   1280
#define HDMI_HEIGHT  720
#define FIXED_SCALE   2
#define FIXED_WIDTH   (hdmi_active?HDMI_WIDTH:panel_w)
#define FIXED_HEIGHT  (hdmi_active?HDMI_HEIGHT:panel_h)
#define FIXED_BPP     2
#define SCREEN_FPS    (hdmi_active ? 60.0 : panel_fps)
#define SDCARD_PATH   "/mnt/SDCARD"   // symlink to the real TF2 mountpoint (02)
#define SND_CLOSE_ON_SLEEP 1          // close ALSA before suspend (06)
#define MAX_LIGHTS    2               // ceiling; PLAT_getNumLeds() reports 0/1/2 per model
#define MAIN_ROW_COUNT ((hdmi_active||panel_h>=720)?10:6)
#define PADDING        ((hdmi_active||panel_h>=720)?5:10)
```

Through `h700-gm`, `SCREEN_FPS` was a fixed `60.0` that had never been measured, and
`platform.h` also defined the Bootlogo settings (`BOOTLOGO_PARTITION`,
`BOOTLOGO_PREVIEW_ROTATE_CW`). `h700-rc9` added per-model rates (`5e70800f`) and moved
the Bootlogo choices into `workspace/all/bootlogo/bootlogo.c`. `h700-rc10` (`a2a64f04`)
replaced four rates with measured values (00).

<a id="input--dual-path-evdev-primary-deviation-from-plan"></a>

## Input through evdev and SDL

The plan preferred the tg5040-style pure-SDL-joystick route. The shipped port
differs from that plan. Raw evdev is the primary path for built-in controls,
with SDL joystick as a secondary path for external controllers. Initial testing
showed why both paths were needed:
- SDL is built without udev and `SDL_JOYSTICK_DISABLE_UDEV=1` is exported. During
  initial testing, the built-in pad did not appear. The SDL fork's Batocera
  patches had removed the joystick detection rule in `SDL_EVDEV_GuessDeviceClass()`.
  Without udev, the fallback code could no longer recognize any device as a joystick.
  h700-toolchain's `support/sdl2-h700.patch` fixes this (see 01). SDL can now find
  the built-in pad. The fork then assigned SDL button indices in ascending
  evdev-keycode order (ESC/VOL−/VOL+ at 0–2, A=3 … MENU=11, shifted on stick models),
  which did not match the external-pad `JOY_*` table. The same patch now gives the
  built-in pad a fixed TrimUI-compatible layout under a tagged GUID, with its own
  GameController mapping (see 00, Input), so SDL apps, paks and ports get correct
  buttons.
  **platform.c still never opens the built-in pad as an SDL joystick**.
  `poll_sdl_input()` reads SDL joysticks with the label-based `JOY_*` table meant
  for BT pads, and evdev already delivers the built-in pad's events, so using SDL
  as well would apply them twice (B→L1, VOL−→back, MENU→volume UI, seen in
  Settings 2026-07-09 with the old layout). `is_builtin_pad()` skips
  "ANBERNIC-keys" both during the first scan and when a device is connected.
- POWER lives on a different device (`axp2202-pek`), and MENU tap-versus-hold needs
  the raw 312/354 timing, which SDL does not expose (it drops the 354 pulse).
- evdev codes are needed for keymon and wake handling anyway.

`poll_evdev_input()` reads `/dev/input/event0..11` directly and rescans every 2 s for newly connected devices. It maps events through the `CODE_*` defines, whichever device sends them. It does not need to know which event number belongs to which device. `poll_sdl_input()` handles SDL joystick events from Bluetooth pads through `JOY_*` indices.

Verified mappings (also recorded in 00):
- evdev (`ANBERNIC-keys`, event1 in the RG40XXV probe): A 304, B 305, Y 306, X 307, L1 308, R1 309,
  SELECT 310, START 311, MENU 312, L3 313, L2 314, R2 315, R3 316, PLUS 115,
  MINUS 114; POWER 116 (`axp2202-pek`, event0 in the probe; note tg5040 uses 102).
  An earlier version of this page put the volume keys on event2. The 2026-09 input
  review corrected that: `ANBERNIC-keys` reports 114/115, and event2
  (`dierct-keys-polled`) reports only in the kernel's keyboard mode (00).
  The D-pad has no keycodes on current firmware. It arrives as ABS_HAT0X/Y.
- **MENU compound-tap quirk (fixed)**: the firmware reports the physical MENU button
  correctly on 312 (down while held, up on release). On a *short tap*, it also
  sends a synthetic 354 (`KEY_GOTO`) pulse. This starts the instant 312 releases and
  lasts ~190 ms (verified via evtest on RG34XXSP; on a long hold 354 never fires).
  Mapping both 312 and 354 to `BTN_MENU` was what the old rg35xxplus platform did through
  `CODE_MENU_ALT`. This stretched every tap past the 250 ms `MENU_DELAY` threshold.
  A quick MENU tap was read as a hold. The home screen then switched from the
  shortcuts overlay into brightness mode. To fix this, `button_from_code()` no longer maps
  `CODE_MENU_ALT` to `BTN_MENU` (keymon also ignores it). The code decides between
  tap and hold using the correct 312 timing. The SDL path was never affected (`JOY_MENU_ALT = JOY_NA`).
- Analog sticks: ABS_Z/RX/RY/RZ; signed values are scaled ×32767/4096. Presence varies
  per model (see the stick matrix above). When a stick is absent,
  `dev_has_lstick`/`dev_has_rstick` set CODE_L3/R3, JOY_L3/R3, and AXIS_LX/LY/RX/RY to NA, so
  the Input pak and shared input code adapt without platform-independent changes.
  Previously CODE_L3/R3 were always enabled, so the Input pak drew L3/R3 pills on
  every device.
- SDL indices (secondary path, external pads): A=0 B=1 Y=2 X=3 L1=4 R1=5 SELECT=6
  START=7 MENU=8, L3=9 L2=10 R2=11 R3=12, MINUS=15 PLUS=16; axes LX=0 LY=1 RX=2 RY=3.
  The built-in pad's SDL layout differs (positional, B=0 A=1; see 00).

Button meanings: `BTN_RESUME=BTN_X`, `BTN_SLEEP/WAKE=BTN_POWER`,
`BTN_MOD_BRIGHTNESS=BTN_MENU`, `BTN_MOD_COLORTEMP=BTN_SELECT`, dedicated
`BTN_MOD_PLUS/MINUS` on the volume keys, the same as tg5040 conventions.

**Not supported:** user-set FN1/FN2/HOME pak-launch actions (upstream #788).
H700 has no dedicated FN1/FN2/HOME buttons, so `BTN_FN*` are `BTN_NONE` with empty
names (Settings hides the Assignments menu; main-menu FN presses are no-ops).

`PLAT_shouldWake` keeps a **persistent** `wake_fd` on event0 (opened once
O_NONBLOCK|O_CLOEXEC, drained per poll, closed in `PLAT_quitInput`). An early version opened and closed the descriptor on each poll, which could lose a wake press between polls.

<a id="platformc--subsystem-map-as-shipped"></a>

## Subsystems in platform.c

These are the shipped implementations.

| Subsystem | Implementation |
|---|---|
| Video | Includes `generic_video.c` with `#include "generic_video.c"`. The custom SDL2 mali driver handles the rest (04). |
| Battery | Reads `axp2202-battery/capacity`, `axp2202-usb/online` and `axp2202-battery/time_to_full_now`. Shared code groups battery levels into broad ranges. Since `h700-rc9` (`7e641b76`), charging means USB `online` is 1 **and** `time_to_full_now` is positive, as on tg5040. |
| CPU speed | Calls `governor.sh` through `system()`. Auto uses schedutil; Auto and performance both allow the highest advertised frequency. Powersave uses conservative with a mid-range cap. H700's advertised 1.5 GHz ceiling is within spec, so Auto no longer caps it one step below maximum. Manual changes work. The MD Auto slowdown near 480 MHz is fixed, as user-verified on 2026-07-20. There is one A53 cluster, so `PLAT_pinToCores` does nothing. |
| CPU temperature | Reads thermal_zone0. |
| GPU temperature | Reads thermal_zone1. A first draft incorrectly read zone2, which is the video engine. See the zone map in 00. |
| GPU speed / governor | The HUD finds `devfreq`/`clk` paths once and uses the first readable path, with 648 MHz as a last-resort fallback. `governor.sh` pins GPU `min_freq` to the maximum under auto/performance and to the minimum under powersave. This avoids `simple_ondemand` under-clocking vsync'd loads with short bursts of activity (06). |
| Rumble | Uses `echo 1/0 > axp2202-battery/moto` for on/off only. Any strength>0 becomes 1. This passes testing. Input-FF remains unexplored, though event1 advertises FF bits. |
| LEDs | Only RG40XX H, RG40XX V, and RG CubeXX have RGB LEDs. An MCU on `/dev/ttyS5` at 115200 8N1 drives them; `axp2202-battery/mcu_pwr` controls its power. See `platform/led.c`. `MAX_LIGHTS 2` is an upper limit. `PLAT_getNumLeds()` returns 0 for no RGB, 1 for RG40XXV's single populated bank, or 2. The MCU firmware runs effects without userspace animation. `work_led` is the separate power LED on every model (00). |
| Backlight | `PLAT_enableBacklight(0)` sets raw brightness to 0 through the disp ioctl and blanks the framebuffer; `(1)` unblanks, restores brightness, and repaints the RGB LEDs. On HDMI it skips the panel steps. Since `h700-rc9` it first writes `work_led` = `enable` (LED on while awake). |
| Lid | `PLAT_initLid`/`PLAT_lidChanged` use `hallkey`. `has_lid` is true when the file exists. Closing the lid sleeps; opening it wakes screen-off. On RG34XXSP, POWER can wake light sleep with the lid closed, but deep sleep re-sleeps if the lid remains closed (06). |
| Model | `PLAT_getModel` copies raw `RGXX_MODEL` into a static buffer. If unavailable, it returns `Anbernic RG XX`. |
| Date/time | Runs `timedatectl`, `hwclock`, and `date` through commands bounded by snprintf. It parses timezone choices from `/usr/share/zoneinfo/zone.tab`, sets them with `timedatectl set-timezone`, and switches NTP with `set-ntp`. On the stock OS and StockMod that is systemd's `timedatectl` and systemd-timesyncd. BaseOS ships its own `timedatectl` shim for the same calls. |
| Turbo | Turbo is not implemented. `PLAT_canTurbo()` returns false. Since `h700-rc9` (`958eb2f3`) H700 uses the shared fallback stubs in `api.c` instead of its own identical ones. tg5040 uses trimui_inputd, but H700 has no equivalent connected. |
| USB host | Since `h700-rc9` (`53f704cb`), `PLAT_isUSBConnected()` reports 1 when any `/sys/class/udc/*/state` reads `configured`, and Settings shows "Keep awake over USB" on H700. |
| Deep sleep | `PLAT_supportsDeepSleep()=1`. The `suspend` script wraps `echo mem` (06). |
| Sample rate | Uses tg5040 logic and checks only `PLAT_bluetoothConnected()`. Calling `GetAudioSink()` here caused minarch to segfault before `InitSettings()`, because shared memory was not yet mapped. |
| WiFi/BT | Uses generic_wifi.c / generic_bt.c and init scripts (07). |

Through `h700-gm`, H700 detected charging from `online` alone.

Through `h700-gm`, the backlight function wrote the inverse, so the LED lit only in sleep. See 00.

Through `h700-gm`, the USB-host check was a stub returning 0. See 06.

<a id="libmsettings-workspaceh700libmsettingsmsettingsc-1600-lines"></a>

## libmsettings (`workspace/h700/libmsettings/msettings.c`, about 950 lines)

`h700-rc9` (`c747be8f`) cut the file from about 1600 lines. It dropped the inherited
TrimUI settings formats and FN-switch state and restarted the H700 settings file at
version 1. The fork's 1D LUT calibration later moved it to version 2 (see 04).

- Brightness uses the `/dev/disp` ioctl `DISP_LCD_SET_BRIGHTNESS (0x102)`, args
  `{0, raw, 0, 0}`; level curve `0→4, 1→6, 2→10, 3→16, 4→32, 5→48, 6→64, 7→96,
  8→128, 9→192, 10→255`. Stock `brightCtrl.bin` is killed at launch so it cannot override our settings.
- Volume uses tinyalsa on card 0. `digital volume` is a 0–63 volume reducer. The code
  writes `mixer_ctl_set_percent(digital, 0, 100 - val)` (reversed mapping, confirmed
  correct by ear; the control's TLV metadata is wrong). `lineout volume` is secondary.
  Tested on RG40XXV and RG34XXSP: UI and audible levels are correct from mute through
  100%, with no current volume-control issues.
- Volume 0 turns off the `SPK` and `LINEOUT` switches; any other level turns them back
  on. H700 has no `/sys/class/speaker/mute` and no Fn mute switch. Since `h700-rc9`, `GetMute`/`SetMute`
  are stubs in `msettings.h` (through `h700-gm` they carried inherited TrimUI FN-switch state), and Settings hides the FN-switch mute toggle menu
  because `hasMuteToggle()` excludes h700. Shared code can still force the speaker off
  through `PLAT_overrideMute`, which toggles `SPK`.
- Color temperature uses `/sys/class/disp/disp/attr/color_temperature` and passes testing. The sibling `enhance_contrast` / `enhance_saturation` /
  `enhance_bright` attrs **have no visible effect on RG XX panels**. Through
  `h700-gm` libmsettings still wrote them. Since `h700-rc9` (`317db908`)
  `SetRawContrast`, `SetRawSaturation` and `SetRawExposure` do nothing, and Settings
  hides those controls (04). All
  `scale*()` switches have `default:` cases (a draft could use uninitialized
  values on out-of-range input).
- DisplayCal uses the same gamma-LUT ioctls as tg5040 (0x10b/0x10c/0x10d). They
  worked without changes, as predicted. Tests pass on RG40XXV, including
  persistence across sleep and game launch.
- For HDMI, `GetHDMI()` probes `/sys/class/extcon/hdmi/{state,cable.0/state,...}` and
  `SetHDMI()` switches disp0, framebuffer/layer geometry, and the ALSA route. Menu,
  game, audio, and in-game hotplug in both directions pass on RG40XXV (04).
- Jack detection is not connected. The path exists but historically reported no changes. See 00.
- Debug printfs were removed or commented out in the runtime path; remaining prints are
  error paths.

## keymon (`workspace/h700/keymon/keymon.c`)

keymon follows the tg5040 structure with H700 codes. At start it opens
`/dev/input/event0`, `event1` and `event2` by number (`INPUT_COUNT 3`) and reads key
events from all three without checking device names. It reacts only to MENU 312,
SELECT 310, PLUS 115 and MINUS 114, whichever device sends them; it does not handle
POWER. As on tg5040, MENU+volume
changes brightness, SELECT+volume changes color temperature, and volume alone
changes volume. keymon does not rescan, so a device that appears later, or a pad
numbered above event2, is not read. H700 has no mute DIP switch, so the gpio243 watcher was dropped.
keymon tracks MENU on code 312 only and ignores the synthetic 354 post-tap pulse.
See the MENU quirk above.

## Cores (`workspace/h700/cores/`)

The full 28-core tg5040 set builds and ships for the same aarch64/a53 target.
The picodrive LTO and patch-hygiene fixes are recorded in 01.

<a id="shared-code-integration-surface"></a>

## Shared code that includes H700 support

Most H700 code is kept in its own platform files, but these shared areas also include H700
support. Review them when rebasing or adding another platform:

- `workspace/all/common/generic_video.c` exits on window, renderer and GL context
  creation errors instead of continuing into a black screen. It also had an
  `SDL_Init` check, which `h700-rc9` (`b496645d`) removed after upstream review.
- `workspace/all/common/api.c` / `api.h` expose `PWR_requestSleep()` for lid-driven
  sleep, select HDMI in `GFX_init` (04), and close audio with `SND_quit()` before
  suspend. Since `h700-rc9` (`fa86a2a5`) that close happens only on platforms that
  define `SND_CLOSE_ON_SLEEP`, which only H700 does.
- The Makefile for `workspace/all/audiomon/audiomon.cpp` defines `H700_BLUEALSA_NO_DELAY`
  for H700, which leaves out the unsupported `delay 0` option. Through `h700-gm`
  audiomon also checked that `bluealsa` was on `PATH`; `h700-rc9` (`0dc46ac9`) removed
  that check.
- `workspace/all/minarch/makefile` includes H700 in the tg5040-class RA/CHD/SRM/
  sample-rate feature filters.
- `workspace/all/settings/settings.cpp`, `btmenu.*`, and the settings Makefile carry
  the Anbernic vendor/model capabilities and stock-Bluetooth-audio integration.
- `workspace/all/syncsettings/syncsettings.c` restores the display settings and gamma
  LUT after suspend.
- `workspace/all/bootlogo/bootlogo.c` contains the diagnostic empty-state handling
  and the H700 choices: preset folder by `DEVICE`, `/dev/mmcblk0p2` as the target,
  and clockwise preview rotation when `DEVICE=rg28xx`. Through `h700-gm` the
  partition and rotation came from `BOOTLOGO_PARTITION` and
  `BOOTLOGO_PREVIEW_ROTATE_CW` in `platform.h`.
- Root/workspace makefiles register the H700 platform, dedicated `h700-toolchain`,
  LedControl, and the H700 Bootlogo build (and, through `h700-gm`, the H700 rfkill tool).

Every change in these areas requires the H700 build and tg5040 regression build
recorded as BUILD-01 and BUILD-02 in 08. A new shared button or `PLAT_*` hook must be
defined on every platform; a full build is required because single-pak builds leave out
some translation units.

<a id="what-disappeared-vs-tg5040-as-planned"></a>

## Differences from tg5040

The original plan omitted the following tg5040 components. Some decisions changed
during development, as recorded below.

- `btmanager/`, the BlueZ-upgrade pakz, remains omitted because H700 uses firmware-provided BlueZ.
- The plan omitted `poweroff_next/` and `reboot_next` on the assumption that systemd
  poweroff/reboot worked. That decision was reversed for two reasons (`24a150d5`).
  The AXP2202 has the same kind of power-off latch as the tg5040 PMIC, which no init
  system can fix. On the stock OS and StockMod, systemd's `poweroff` could leave the rails
  on. Second, BaseOS, the optional replacement OS, runs BusyBox init with no systemd
  at all, so "systemd poweroff" does not even exist there. Both tools are now ported.
  See [06](H700-port-06-Power-sleep-battery#power-off--reboot).
- The plan also omitted LED animation support (`led_anim`) and ledcontrol.elf,
  which was limited to tg50x0 in `workspace/makefile`. This decision was partly
  reversed. `led_anim` is TrimUI-only, but the claim that RG XX has no RGB LEDs was
  wrong. RG40XX H/V and RG CubeXX drive theirs from an MCU over UART5 (00).
  `ledcontrol.elf` now builds and ships for h700 too. LedControl asks the platform
  for the light count, names, and effect list. On models without RGB LEDs, it shows
  a "no RGB lights" screen.
  Bootlogo was initially disabled too, but has since been ported. `Bootlogo.pak`
  builds for h700 and selects preset folders by `$DEVICE`. The folders are named
  by resolution: `640x480`, `720x480`, `480x640`, and `720x720`. It writes
  `bootlogo.bmp` to `mmcblk0p2` (set in `bootlogo.c` since `h700-rc9`; through
  `h700-gm` as `BOOTLOGO_PARTITION` in `platform.h`).
  On first apply, it backs up the stock logo as `original.bmp`. See 02 for this
  exception to the TF1 write policy. On RG28XX, it rotates previews to boot
  orientation (04).
- `trimui_inputd` interactions for turbo and gpio 5V export remain omitted.

Through `h700-gm`, H700 added `rfkill/`, a newly written `/dev/rfkill` ioctl tool of
about 120 lines, because the stock binary was not trusted. `h700-rc9` (`fa3b9731`)
removed it because the stock OS, StockMod and BaseOS all provide
`rfkill`. BaseOS uses a BusyBox applet.
