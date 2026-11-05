<a id="00--device--os-facts"></a>

# 00. Device and OS facts

Verified facts and test notes for the H700 platform. Recorded pass/fail results are
in [08](H700-port-08-Testing-status); release decisions are in [09](H700-port-09-Roadmap).
The hardware facts come from live SSH probes on 2026-07-08, development and review
corrections through 2026-07-10, and git history. Those probes ran on the Anbernic stock
OS. StockMod is a modified stock image with the same Ubuntu userland. BaseOS is a
separate BusyBox-based OS with its own init and services, so the userland, boot-chain
and service facts below do not describe BaseOS. See the
[BaseOS repository](https://github.com/pvaibhav/BaseOS). Run the probes again after any
Anbernic stock-firmware update. Paths have stayed the same so far, but the
`dmenu_ln`/muOS hooks depend on the stockmod version.

Unless a note names an older tag, code references describe the H700 code merged
into official NextUI in PR #807. That is commit `fb6a4113`, close to `h700-rc11`.

## Devices

| Device | Evidence | Role |
|---|---|---|
| TrimUI Brick (TG5040, A133P) | Probed live | Reference. NextUI runs perfectly |
| Anbernic RG40XXV (H700) | Probed live | 640×480, one stick, HDMI; primary probe device |
| Anbernic RG34XXSP (H700) | User-tested | 720×480, dual sticks, clamshell lid sensor |
| Anbernic RG28XX (H700) | User-tested | Rotated 480×640 panel |
| Anbernic RG SP (H700) | Analysed from firmware, then tested live | 720×480, **no** sticks; RG34XXSP hardware minus the sticks. |

RG SP support began with firmware analysis without hardware in `87e75e98` on
2026-07-29. Later work used a real unit. Panel refresh was measured by IRQ timing
in `a2a64f04` on 2026-09-15, and [INPUT-07](H700-port-08-Testing-status#input-and-controllers)
records a live SDL check.

### RG SP vs RG34XXSP

Checked by comparing the stock `2026-07-27 ANBERNIC RG SP TF1.img` against both
the RG34XXSP stock and StockMod images. The two devices are almost identical. They have the same
DRAM type (boot0 differs by 11 bytes of parameter block), same kernel size to the
byte, and `mali_kbase`/`8821cs`/`rtl_btlpm` with byte-identical `.text`.

The device trees differ by just 34 lines:

| Change | Meaning |
|---|---|
| `lcd_*` values are unchanged, including `lcd_driver_name = "rg34xxsp_v1"`, 720×480, identical timings | same panel; DTB fingerprint `26-820-536`, the `34xx` entry in the panel-fix table below |
| `pmu_battery_cap` `0xce4` → `0xdac` | 3300 → 3500 mAh |
| `keyL3`/`keyR3` removed; `amux-en-gpios`, `A0_gpio`, `A1_gpio`, `adc-en-gpios` removed | no analog sticks |
| GPADC `status` `okay` → `disabled`, five unused `key0..4_vol/val` added | stick ADC turned off |

**The stock `bootlogo.bmp` is 640×480 on a 720×480 panel. This also applies to the RG34XXSP.**
This is a quirk of the stock package. It does not tell us the panel size. StockMod replaces it
with a correct 720×480 image. Do not use the vendor bootlogo to find the panel size.

<a id="rg40xxv-h700--probed-live"></a>

## RG40XXV (H700), probed live

### SoC / kernel / userland
- SoC: Allwinner H700, device-tree compatible: `allwinner,h616`, `arm,sun50iw9p1`
- `/proc/device-tree/model`: `sun50iw9`
- Kernel: `Linux ANBERNIC 4.9.170 #16 SMP PREEMPT aarch64` (built 2026-05-21)
- Userland (stock OS and StockMod): **Ubuntu 22.04 (Jammy) arm64, glibc 2.35**, full distro with apt,
  systemd, and sshd already installed. **`/bin/sh` is dash, not bash**. Pak/launch scripts
  must be POSIX (`&>` silently backgrounds under dash; this broke game launch once).
  BaseOS instead runs BusyBox init with BusyBox tools and no systemd; its `/bin/sh` is
  BusyBox, so the same POSIX rule applies.
- RAM: 1 GB (`MemTotal: 996628 kB`)
- CPU: 4× Cortex-A53 (`CPU part 0xd03`), cpufreq 480 MHz – 1.512 GHz, single cluster
  - governors: `interactive conservative ondemand userspace powersave performance schedutil`
  - policy path: `/sys/devices/system/cpu/cpu0/cpufreq/`
- Thermal zones (`/sys/class/thermal/thermal_zone*/type`):
  **zone0=cpu, zone1=gpu, zone2=ve, zone3=ddr, zone4=battery**
  A first draft of platform.c incorrectly read zone2 for the GPU. Zone2 is the video engine.

### Display
- `/dev/fb0`: 640×480 (virtual_size `640,480`); modes list includes `U:1280x1024p-59`, `U:640x480p-75`, `U:640x480p-59` (HDMI modes appear here)
- Allwinner **disp2** driver: `/dev/disp` char device present
- `/sys/class/disp/disp/attr/` contains: `color_temperature`, `enhance_bright`, `enhance_contrast`, `enhance_saturation`, `enhance_mode`, `xres`, `yres`, and others. The attribute set is almost identical to TG5040, which uses the same disp2 driver family. `color_temperature` works; the `enhance_*` attrs let you write values but have **no visible effect** on RG XX panels (unlike tg5040)
- There is no `/sys/class/backlight`. Set brightness through `/dev/disp` ioctl `DISP_LCD_SET_BRIGHTNESS` (0x102), args `{0, raw 0-255, 0, 0}`. Confirmed working in the shipped port (level curve in 03). There is also a `brightness` file under the AXP battery sysfs used by the stock `brightCtrl.bin` daemon. We kill that daemon at launch.
- Gamma LUT ioctls `DISP_LCD_SET_GAMMA_TABLE (0x10b)` / `GAMMA_CORRECTION_ENABLE (0x10c)` / `DISABLE (0x10d)`, **confirmed working**: displaycal RGB gains visibly change the image, persist, and survive sleep + game launch on RG40XXV.
- Boot arg: `lcd_type=boe` (panel vendor in cmdline, may vary per unit)
- HDMI hotplug: `/sys/class/extcon/hdmi/` (extcon0); `state` and `cable.0/state` both probed by the shipped `GetHDMI()`.

<a id="gpu--fully-verified-"></a>

### GPU

The GPU configuration below is fully verified.

- Mali-G31 MP2 ("bifrost"), kernel module `mali_kbase` **r20p0-01rel0 (UK 11.17)**, `/dev/mali0`
- Vendor blob: single `/usr/lib/libmali.so.0.20.0` (19 MB), **ELF 64-bit aarch64**;
  `libEGL.so.1.4.0` / `libGLESv2.so.2.1.0` / `libGLESv1_CM.so` are 4 KB 64-bit shims over it
- Blob version string: **`OpenGL ES 3.2 v1.r20p0-01rel0`**, userspace r20p0 matches kernel kbase r20p0.
- The blob uses the fbdev EGL window system, as shown by `mali_egl_winsys_fbdev.c` paths in the binary. The SDL mali-fbdev backend uses this system. Confirmed in use: NextUI's full GLES 3 shader pipeline (shaders, overlays, effects) runs on it.
- Stock `/usr/lib/libSDL2-2.0.so.0.12.0` is 64-bit, built with only the `mali` + `dummy` video drivers. The stock OS itself uses the SDL-on-mali-fbdev stack.
- **Do not link GLES via the tg5040 SDK's `glesv2` pkg-config**. It pulls in libUMP (Utgard-era, absent on Mali-G31 stock). Link `-lGLESv2 -lEGL` directly.
- Mesa copies under `/usr/lib/aarch64-linux-gnu/` do not help on the 4.9 kernel (no DRM).

### Audio
- ALSA cards: `0 audiocodec` (speaker/lineout/headphone), `1 ahubdam`, `2 ahubhdmi` (HDMI audio)
- amixer simple controls on card 0: `'digital volume'`, `'lineout volume'`, `'LINEOUT'`, `'SPK'`, `'OutputL/R Mixer DACL/R'`, `'tx hub mode'`
- `digital volume` is a **volume reducer with a reversed scale** (range 0–63; larger raw value = quieter). The shipped msettings writes `100 - val` percent, confirmed correct by listening on device. Volume control has no known issues on RG40XXV or RG34XXSP; the UI and audible levels are correct from mute through 100%.
- The codec natively supports 48000 and 44100 Hz.
- **Stock libasound quirk (critical):** the device's `/usr/lib/libasound.so` provides both
  versioned symbols and old unversioned `ALSA_0.9` value-semantic `snd_pcm_hw_params_set_*`
  symbols. A binary cross-built against a libasound *without* symbol versioning (the tg5040
  SDK's) chooses the unversioned variants when it loads. Then `set_rate_near` uses the
  0.9 API behavior. This forced the codec to 192 kHz while SDL thought it was 32.768 kHz.
  The result was sliced/glitchy audio. The fix is to build SDL2 with `--enable-alsa-shared`.
  This way, it **dlopens** the device libasound, and dlsym picks the default/new-API symbols.
  See 05.
- Headphone jack: the codec/hardware auto-mutes the speaker and routes audio without
  NextUI. The old `snd_soc_sunxi_component_jack/parameters/jack_state` software path
  was historically always 0 and remains unused; see 05.

### Input

The event numbers below are what the 2026-07 RG40XXV stock-OS probe saw. The kernel
does not promise this order, and most NextUI code does not rely on it. Platform input
opens every `/dev/input/event0`..`event11` and handles any key or axis code it knows,
from any device ([`platform.c`](https://github.com/pvaibhav/NextUI/blob/990b85df/workspace/h700/platform/platform.c#L78-L111)).
Only the SDL joystick skip looks a device up by name, `ANBERNIC-keys`. Two paths do
use fixed numbers. `PLAT_shouldWake` opens `event0` for POWER, and keymon opens
`event0`..`event2` and reads MENU, SELECT and the volume keys from any of them
([`keymon.c`](https://github.com/pvaibhav/NextUI/blob/990b85df/workspace/h700/keymon/keymon.c#L28-L94)).
If firmware renumbers the devices, check those two paths first.

- `event0` is `axp2202-pek`, the PMIC power button. KEY_POWER = 116.
- `event1` is `ANBERNIC-keys` (gpio-keys-polled), with handlers `kbd js0 event1`.
  - KEY bits: {1, 114, 115, 304–316, 354}, **no d-pad keycodes**; the d-pad is sent
    as ABS_HAT0X/Y (the old port's UP 103 / DOWN 108 / LEFT 105 / RIGHT 106 codes do
    **not** appear on current firmware)
  - ABS bits: ABS_HAT0X/Y (d-pad) on every model. Models with sticks add ABS_Z, ABS_RX,
    ABS_RY, ABS_RZ at −4096..4096 (RG40XXV: `0x3003c`; H700 scales the signed values by
    ×32767/4096). The RG40XXV's single stick uses ABS_Z/ABS_RX; its ABS_RY/RZ never move.
    Models without sticks declare only ABS_RX/RY/RZ at −1..1. They stay at 0 unless the
    kernel's d-pad-as-stick mode (`nds_pwrkey`) is switched on, which NextUI and BaseOS
    never do.
  - FF bits present (input-FF rumble is theoretically available; port uses `moto` sysfs instead)
- `event2` is `dierct-keys-polled`, a keyboard copy of some keys that only reports in the
  kernel's keyboard mode (`nds_esckey`). The volume keys (PLUS 115, MINUS 114) come from
  `ANBERNIC-keys`.
- `/dev/input/js0` exists. NextUI's own input reads `event1` through evdev and skips
  the pad as an SDL joystick; SDL joystick input stays enabled for external
  controllers (`SDL_JOYSTICK_DISABLE_UDEV=1`). Other SDL apps and paks see the fixed
  layout below.
- Verified evdev button codes (event1): A 304, B 305, Y 306, X 307, L1 308, R1 309,
  SELECT 310, START 311, MENU 312, L3 313, L2 314, R2 315, R3 316,
  PLUS 115, MINUS 114.
- **MENU sends several events on short taps** (verified via evtest on RG34XXSP,
  likely all RG XX H700 models). It sends 312 down when pressed and 312 up when released.
  It then sends a synthetic 354 (`KEY_GOTO`) down at the same instant as the 312 up.
  It sends 354 up ~190 ms later. On a long hold, only 312 fires (down/up, no 354).
  So 312 tracks the physical button. The firmware sends 354 to mean "tap detected".
  It **must not be mapped to BTN_MENU**. Doing so extends every tap past the 250 ms
  long-press threshold. The tap is then read as a hold, which shows the brightness
  overlay instead of shortcuts. The extra KEY_ESC (code 1) capability bit has not
  been observed to fire.
- **SDL view of the built-in pad** (toolchain `support/sdl2-h700.patch`). SDL gives
  it one fixed layout on every model, matching tg5040 "Player1" and Xbox 360 raw
  indices, under the tagged GUID `19000000010000000100000000016e01` (the untagged
  `…00010000` GUID collides with community RG28XX and ODROID entries written for the
  old ascending layout):

  | Index | Button | evdev |   | Axis | Source |
  |---|---|---|---|---|---|
  | b0 | B (south) | 305 | | a0 | LX (`ABS_Z`) |
  | b1 | A (east) | 304 | | a1 | LY (`ABS_RX`) |
  | b2 | Y (west) | 306 | | a2 | L2, synthesised from key 314 |
  | b3 | X (north) | 307 | | a3 | RX (`ABS_RY`) |
  | b4 / b5 | L1 / R1 | 308 / 309 | | a4 | RY (`ABS_RZ`) |
  | b6 / b7 | SELECT / START | 310 / 311 | | a5 | R2, synthesised from key 315 |
  | b8 | MENU | 312 | | h0 | D-pad (`ABS_HAT0X/Y`) |
  | b9 / b10 | L3 / R3 | 313 / 316 | | | |
  | b13 / b14 | VOL− / VOL+ | 114 / 115 | | | |

  b11–b12 are reserved and never fire; KEY_ESC and the MENU-tap `KEY_GOTO` pulse are
  dropped. Triggers rest at −32768 and go to 32767 when pressed. Sticks use absinfo
  when it is a plausible centred range, otherwise ±4096. SDL loads this mapping
  itself, at default priority, so files, `SDL_GAMECONTROLLERCONFIG` and apps can
  override it on the tagged GUID:

  ```
  19000000010000000100000000016e01,ANBERNIC-keys,a:b0,b:b1,x:b2,y:b3,leftshoulder:b4,rightshoulder:b5,back:b6,start:b7,guide:b8,leftstick:b9,rightstick:b10,lefttrigger:a2,righttrigger:a5,leftx:a0,lefty:a1,rightx:a3,righty:a4,dpup:h0.1,dpright:h0.2,dpdown:h0.4,dpleft:h0.8,platform:Linux,
  ```

  `SDL_JOYSTICK_H700_FIXED_LAYOUT=0` restores the old untagged layout (ESC/VOL−/VOL+
  at 0–2, A at 3, and L2/R2 shifted up by one on stick models) for A/B testing.
- `evtest` is available on the device for mapping discovery.

### Power / battery / sleep
- `/sys/power/state`: **`freeze mem`**, actual suspend-to-RAM (same as TG5040)
- `echo mem` suspend works; wake source is the **power button** (AXP2202 PEK).
  **RTC alarm wake does not fire**. There is no timed wake, so do not build features on it.
  The shipped sleep/wake path is reliable in repeated RG40XXV/RG34XXSP testing,
  including in-game resume and power-off auto-resume. On RG34XXSP, POWER can wake
  light sleep while the lid is closed; deep sleep re-sleeps if the lid remains closed
  (06). Charging intentionally prevents deep sleep in shared code.
- PMIC: **AXP2202**, `/sys/class/power_supply/axp2202-battery/` and `axp2202-usb/`
- Battery: `capacity`, `status`, `voltage_now`, `temp`, `time_to_empty_now`,
  `time_to_full_now`, `charge_counter`, `health`
- Anbernic kernel extras under `axp2202-battery/`:
  - `moto` controls the rumble motor. Write 1/0 to turn it on/off. This is confirmed working.
  - `work_led` controls the small power-indicator LED next to the charge LED. It is present on every
    H700 model, separate from the RGB stick LEDs. **Polarity is `0=off, 1=on`**. An
    earlier note here had it backwards. Verified the same way on RG40XXV and RG28XX
    with the `h700-rc8`-era build: the LED is lit through stock boot and went out as
    soon as that build's `launch.sh` wrote `0`. Plugging in USB lights it
    independently of any of this.
    The meaning of the LED changed in `h700-rc9` (`7de90a16`, 2026-09-07):
    - Through `h700-rc8` and `h700-gm`, the port copied the old rg35xxplus port.
      `launch.sh` wrote `0`, `PLAT_enableBacklight(1)` wrote `0`, `PLAT_enableBacklight(0)`
      wrote `1`, and the `suspend` script wrote `1` before sleep and `0` after resume.
      The LED was off while awake and lit while asleep.
    - From `h700-rc9`, the LED means *on and awake*. `h700_init_leds` in
      [`h700-init.sh`](https://github.com/pvaibhav/NextUI/blob/990b85df/skeleton/SYSTEM/h700/bin/h700-init.sh#L105-L108)
      writes `1` at launch, and
      [`PLAT_enableBacklight`](https://github.com/pvaibhav/NextUI/blob/990b85df/workspace/h700/platform/platform.c#L699-L716)
      writes `enable ? 1 : 0` before its HDMI check, so screen-off sleep turns the LED off
      even on HDMI. `PLAT_powerOff` calls `PLAT_enableBacklight(0)`, and the `suspend`
      script writes `0` in `before()` and `1` in `after_sync()`.
    No hardware check of the rc9 behavior is recorded in [08](H700-port-08-Testing-status).
    The commit message reports the old behavior ("off during use and on while asleep")
    as the problem it fixes.
  - `workled_sleep` controls LED behavior during sleep.
  - The kernel also exposes `lowpwr_led` and `led_test`.
  - `mcu_pwr` controls the power rail for the RGB LED MCU. Write 1 to enable it. See "RGB LEDs" below.
  - `hallkey` reports the lid/hall sensor on RG34XXSP only. It is absent on RG40XXV.
    The verified polarity is `1` = open. Closing the lid sleeps; opening it wakes screen-off. Deep suspend still
    requires power. POWER can wake light sleep while closed; deep sleep re-sleeps if
    the lid remains closed (06).
  - Other files are `brightness`, `display_id` (panel variant id), `spk_state`, `mcu_esckey`, `nds_esckey`, and `boot_mode`.
- `/sys/class/pwm/pwmchip0` exists (alternative rumble path; `moto` is simpler)

### RGB LEDs

Only three models have them: **RG40XX H, RG40XX V, RG CubeXX** (the same three muOS
flags with `device/<dev>/config/led/rgb = 1`; every other RG XX is `0`).

An early probe concluded that RG XX had no RGB LEDs. That was wrong. They do not appear
as LED-class devices. On an RG40XXV, `/sys/class/leds` is empty, there is no
`led_anim` driver (TrimUI only), and the device tree has no LED node. They connect to a
**separate MCU reached over UART5**:

- The MCU uses `/dev/ttyS5` at 115200 8N1 in raw mode (`uart@05001400`; char 248,5, verified present).
- `/sys/class/power_supply/axp2202-battery/mcu_pwr` must be `1` to power the MCU
- Frame: `<mode> <brightness> <payload...> <checksum>`, checksum = `sum(preceding) & 0xFF`,
  written as raw bytes. Brightness is one byte for the whole strip (0-255).
  - Mode 1 is solid colour. Its payload has 8 RGB triplets for one bank, then
    8 for the other, for 16 positions in two banks of 8.
  - Modes 2, 3, and 4 are fast, medium, and slow breathing. Their payload has
    16 RGB triplets. Through `h700-gm` the port repeated one colour across all 16.
    From `h700-rc9` (`16663cfc`) it sends a separate colour for each bank, as KNULLI
    does, and dims each bank through its RGB values because the brightness byte is
    shared. The commit message states that the firmware accepts separate bank colours
    in breathing modes; no test row in 08 records it.
  - Modes 5 and 6 are monochrome and multicolour rainbow. Their payload is `<1> <1> <speed 0-255>`.
- The MCU animates on its own. The port has no userspace animation.
  Effect ids are mapped to these modes in `workspace/h700/platform/led.c`.
- Protocol source: muOS `MustardOS/internal`, `script/device/rgb.sh` (SERIAL backend).

### Network / Bluetooth
- WiFi: RTL8821CS (SDIO), module `8821cs`; interfaces `wlan0` (+`wlan1` virtual);
  `/sys/class/net/wlan0/operstate` for link state
- Stock runs wpa_supplicant (`-u -s` dbus mode), NetworkManager, and dnsmasq. The port
  stops NetworkManager and runs its own wpa_supplicant instance (07)
- **WiFi does not recover on its own after `mem` suspend**, confirmed; the suspend
  script restarts it on resume (06/07)
- Bluetooth: `rtl_btlpm` module and stock BlueZ (5.66 on clean 2026 RG40XXV;
  5.64 was observed on earlier firmware). The stock frontend normally runs
  `rtk_hciattach -n -s 115200 ttyS1 rtk_h5`. But NextUI replaces that frontend
  before it performs the attach. So the H700 init script must run the vendor
  `setBluetooth.sh` path itself.
- The clean 2026 RG40XXV image contains BlueALSA 4.2.0, its ALSA PCM/control
  plugins, ALSA configuration, and D-Bus policy. The earlier probe
  recorded here said otherwise. Its `a2dp-source` profile successfully registers SBC media
  endpoints with stock BlueZ. NextUI uses these stock components directly and does
  not bundle or replace BlueALSA, its ALSA plugins, SBC, or BlueZ. Ubuntu has no
  `udhcpc` (DHCP = `dhclient`).

### Storage & partitions (TF1 = the stock OS card)
```
mmcblk0p1..4  special/boot-resource/env/boot (u-boot, kernel, DTB…)
mmcblk0p5  →  /            ext4  (Ubuntu rootfs)
mmcblk0p6  →  /mnt/vendor  ext4  (stock frontend, emulators, libs)
mmcblk0p7  →  /mnt/data    ext4  (also used as swap by loadapp.sh)
mmcblk0p8  →  /mnt/mmc     vfat  (ROMs partition — user-visible FAT32; our dmenu.bin lives here)
```
This is the stock OS and StockMod layout. A BaseOS card has its own partition
layout and does not use `dmenu.bin`.
- The boot shim also writes its log, `nextui-h700.log`, to the root of this FAT
  partition when it is mounted. See 02.
- TF2 (second slot): `/dev/mmcblk1p1` → stock mountpoint `/mnt/sdcard`; the port
  mounts it itself when needed (vfat or exfat via helper, with fsck repair, see 02)
- DTB is read raw from `/dev/mmcblk0` by the old "Panel Fix" tool (offset 17954816, magic `d00dfeed`)
- Kernel 4.9 has no native exfat; boot shim falls back through vfat → exfat → auto

<a id="stock-os-boot-chain-the-hijack-point"></a>

### Where NextUI takes over stock boot

This section applies to the stock OS and StockMod. BaseOS does not take this path. Its
`frontend-session` runs pending `MinUI.zip`/`*.pakz` installers and starts
`.system/h700/paks/MinUI.pak/launch.sh` directly, and it ships a `dmenu.bin`
model-string stub for model detection. BaseOS documents this in `docs/01-rootfs-and-init.md`.

systemd `launcher.service` runs `/etc/init.d/launcher.sh start`, which starts
`brightCtrl.bin`, `cexpert`, and `/mnt/vendor/ctrl/loadapp.sh`. After setting up swap,
resizing, and configuring RetroArch, `loadapp.sh` runs `/mnt/vendor/ctrl/dmenu_ln`.
That wrapper selects NextUI at the point shown below:

```sh
CMD="/mnt/vendor/bin/dmenu.bin"          # stock fallback
MISCBIN="/mnt/mmc/dmenu.bin"             # ← OUR HIJACK POINT (FAT partition!)
if [ -f "/mnt/vendor/muos1.ini" ]; then MISCBIN="/mnt/vendor/bin/muos1.bin"; fi   # stockmod!
if [ -f "/mnt/vendor/muos2.ini" ]; then MISCBIN="/mnt/vendor/bin/muos2.bin"; fi
[ -f $MISCBIN ] && CMD=$MISCBIN
...
if $CMD; then
    [ -f /tmp/.next ] && sh /tmp/.next    # chain-exec mechanism after CMD exits
fi
```

Consequences:
1. Putting an executable named **`dmenu.bin` onto the FAT ROMs partition (`/mnt/mmc`)**
   makes the stock OS run it instead of its own frontend. No reflashing is needed. This is how the
   shipped port (and old MinUI, and muOS "in-place") installs.
2. **MU-style theme caveat:** selecting stock/stockmod **MU style 1/2** creates
   `muos1.ini`/`muos2.ini` under `/mnt/vendor`, which *override* the
   `/mnt/mmc/dmenu.bin` check so the MU frontend runs instead. NextUI never starts
   and cannot show a warning from that path. Install requires stock **old style**
   theme (documented in `skeleton/BASE/README.txt`; see 02).
3. `/tmp/.next` chain-exec exists in the stock wrapper; NextUI runs its own launch loop.
4. `launcher.sh stop` kills via `SIGUSR1 dmenu.bin`. The shim handles USR1 with `trap`.
5. Model detection: `strings /mnt/vendor/bin/dmenu.bin | grep -m1 ^RG` → `RGXX_MODEL`
   (stock display string). `h700-device.sh` maps that 1:1 to exact `DEVICE` SKU tokens
   used for behaviour. Other ways to detect the model if reading the string stops working: fb0 mode
   `480x640` → 28xx, `xres/yres` in /sys/class/disp, `axp2202-battery/display_id`,
   DTB lcd timings.

   Confirmed stock strings from vendor `dmenu.bin` (p6 / `/mnt/vendor`): **`RGSP`**,
   `RG34xx`, `RG34xxSP`, `RG40xxH`, `RG40xxV`, `RG28xx`, `RGcubexx`, and bare
   `RG35xx` (Plus and 2024 share that string → `DEVICE=rg35xxplus`). Unknown /
   empty scrapes fall back to `rg35xxplus` (640×480, no sticks).

<a id="tg5040-reference--probed-live"></a>

## TG5040 (reference), probed live
- Kernel `4.9.191 aarch64` (TinaLinux/OpenWRT-flavored), **glibc 2.33**
- `/sys/power/state`: `freeze mem`; same disp2 attrs incl. `color_temperature`;
  also no `/sys/class/backlight`
- NextUI install: `/mnt/SDCARD/.system/tg5040/{bin,lib,cores,paks,shaders,etc}`.
  SDL2 comes from the stock OS there. On H700 we bundle our own (04).

<a id="glibc-compatibility-conclusion"></a>

## glibc compatibility

| | kernel | arch | glibc |
|---|---|---|---|
| TG5040 | 4.9.191 | aarch64 | 2.33 |
| H700 stock | 4.9.170 | aarch64 | **2.35** |

h700-toolchain-built binaries (GCC 8.3, glibc ≤ 2.33 from the TG5040 SDK sysroot,
aarch64, cortex-a53) load and run on the H700 stock OS without changes. This is proven
in production by this port (first via the shared tg5040 image, now via dedicated
`h700-toolchain`). There is no ABI barrier. Testing also showed that libc compatibility
is not enough. See the libasound symbol-versioning and libpng12 pitfalls in 01.

<a id="old-rg35xxplus-port--git-archaeology-summary"></a>

## Old rg35xxplus port history

- Last full commit at its canonical path: **`8cd78866`**
  (`git show 8cd78866:workspace/rg35xxplus/<path>`). Renamed to `workspace/_unmaintained/`
  in `fc9a5f3a`, deleted in `57e53bbe`.
- Was **32-bit** (`arm-buildroot-linux-gnueabihf`), toolchain `LoveRetro/rg35xxplus-toolchain`;
  custom SDL2 2.28.5 from `JohnnyonFlame/SDL-malifbdev-rot` (the same repo the new port uses, rebuilt 64-bit)
- Its sysfs list was the hardware-paths reference for this port; all relevant details
  have been checked again and recorded above. Other useful details from the old port:
  - Panel geometry per model: default (RG35XX+/H/SP, RG40XX*) 640×480; RG34xx 720×480;
    RGcubexx 720×720 (only overscan-capable device); RG28XX physically 480×640 portrait
  - Panel-fix DTB timing table (SKU fingerprints, `lcd_dclk_freq-lcd_ht-lcd_vt`):
    `24-770-526`=35xx2024/Plus, `24-770-528`=35xxH, `24-586-686`=28xx, `24-770-525`=35xxSP,
    `24-770-522`=40xxH, `36-812-756`=CubeXX, `26-820-536`=34xx
  - HDMI machinery: `hdmimon.sh` via `/sys/kernel/debug/dispdbg` + `fbset`
    (`git show 8cd78866:skeleton/SYSTEM/rg35xxplus/bin/hdmimon.sh`)
- Scope note: the old port is a hardware-paths reference only; its software design
  (SDL_Renderer compositing, 32-bit, pre-shader APIs) is outdated. tg5040 was the source
  copied for this port.

<a id="known-hardware-unknowns"></a>

## Hardware facts still to check

1. Panel refresh rate on most models. Through `h700-gm`, `SCREEN_FPS` was a fixed,
   unmeasured `60.0`. From `h700-rc9` (`5e70800f`) each `DEVICE` has a nominal rate in
   `detect_device()`, and `h700-rc10` (`a2a64f04`) replaced four of them with measured
   values: RG28XX 57.7317 Hz and RG40XXV 59.7104 Hz match their DTB timings, and
   RG34XXSP and RG SP measured 59.5691 Hz over three-minute IRQ runs. The other models
   still use rates derived from the DTB, and HDMI uses 60 Hz.
2. Exact stock `RGXX_MODEL` strings for the RG35XX family. (RG40XXH is now
   confirmed as `RG40xxH`, read from its StockMod `dmenu.bin`.) `h700-device.sh`
   also matches `RG35xxH`, `RG35xxPro` and `RG35xxSP`. This page has no record that
   those three were read from firmware.
3. RG SP support started from firmware analysis alone (`87e75e98`, 2026-07-29: "Untested
   on hardware"). Later work used a real RG SP: the refresh measurement above,
   USB-host and charging checks (`53f704cb`, `7e641b76`), and the live SDL test in
   [INPUT-07](H700-port-08-Testing-status#input-and-controllers). The test report still
   has no RG SP row for panel geometry, the stickless Input pak, or the displaycal preset.
