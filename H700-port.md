<a id="nextui--allwinner-h700-anbernic-rg-xx-port"></a>

# NextUI port for Anbernic RG XX handhelds with Allwinner H700

These pages explain how the H700 platform works, the reasons for its design, and the test results. They are for people working on NextUI itself. To install and use NextUI on a handheld, see [NextUI for Anbernic H700 handhelds](NextUI-for-Anbernic-H700-handhelds). For community Paks, see [Porting NextUI Paks to H700](Porting-NextUI-Paks-to-H700).

The goal is to run NextUI on the Anbernic RG XX line with the Allwinner H700 chip and the same features as the TrimUI Brick (`tg5040`). These include displaycal, WiFi, Bluetooth, and full sleep support. NextUI installs over the stock Anbernic OS or StockMod without reflashing, and you can fully undo the installation. It also runs on BaseOS, a separate replacement OS that starts NextUI directly.

**H700 support is official from NextUI v6.15.0.** The port merged as
[LoveRetro/NextUI#807](https://github.com/LoveRetro/NextUI/pull/807) on 2026-10-02 UTC, with squash commit
`fb6a4113`. H700 support ships in official NextUI from [v6.15.0](https://github.com/LoveRetro/NextUI/releases/tag/v6.15.0); get
releases from [LoveRetro/NextUI](https://github.com/LoveRetro/NextUI/releases).
pvaibhav/NextUI is now the maintainer's experimental fork.

During development, the fork published pre-release builds based on NextUI
6.14. `h700-rc8` (2026-08-09) was chosen as the golden master for the merge PR, and
upstream review then added `h700-rc9` to `h700-rc11`. See [09](H700-port-09-Roadmap) for that
history and [08](H700-port-08-Testing-status) for the pre-merge test record.

Documents 00–07 are the maintainer reference. They record lasting facts, how the system works, design decisions, failure causes, troubleshooting steps, and lessons for future platform ports. They may explain how a fact was checked. Unless a page names an older tag, it describes the merged code at `fb6a4113`, close to `h700-rc11`. Documents 08–10 contain release status, release plans, test evidence, and core test coverage. Those records are from the pre-merge builds.

## Documents

| Doc | Role | Contents |
|---|---|---|
| [00-device-facts](H700-port-00-Device-facts) | Knowledge base | Checked hardware/OS facts, sysfs/ioctl/evdev reference, stock boot steps, facts still unknown |
| [01-toolchain-and-build](H700-port-01-Toolchain-and-build) | Knowledge base | Separate h700-toolchain image, in-tree SDL2, rules for dependencies, and cross-toolchain lessons |
| [02-boot-and-installer](H700-port-02-Boot-and-installer) | Knowledge base | Boot takeover with `dmenu.bin`, storage/write rules, and the jobs of the boot shim, installer, and launcher |
| [03-platform-layer](H700-port-03-Platform-layer) | Knowledge base | Platform API map, device detection, evdev/SDL input split, libmsettings, keymon, and cores |
| [04-video-display](H700-port-04-Video-display) | Knowledge base | How Mali/fbdev works, display sizes and layout, rotation and HDMI decisions, DisplayCal, and graphics problems |
| [05-audio](H700-port-05-Audio) | Knowledge base | How ALSA works, the symbol-versioning problem, routing, Bluetooth audio, and sample-rate limits |
| [06-power-sleep-battery](H700-port-06-Power-sleep-battery) | Knowledge base | How sleep works and what went wrong, lid behavior, charging behavior, battery facts, and governors |
| [07-wifi-bluetooth](H700-port-07-WiFi-Bluetooth) | Knowledge base | Stock components, what NextUI controls, start/stop scripts, and ways to find problems |
| [08-testing-status](H700-port-08-Testing-status) | Test record | Fixed test IDs, pre-merge results (mostly `h700-rc8`), devices tested, and details for each model |
| [09-roadmap](H700-port-09-Roadmap) | Release rules | Official status, then the pre-merge requirements for Alpha 1/2/3, Beta, RC, and Release; deferred work, future work, improvements, and stretch goals |
| [10-core-game-matrix](H700-port-10-Core-game-matrix) | Test record | Evidence for each system/core/game and emulator bugs behind the GAME test rows |

<a id="architecture-in-one-paragraph"></a>

## How the port works

One `h700` platform supports every RG XX SKU through exact `DEVICE` tokens. At boot, `h700-device.sh` gets these from the stock `dmenu.bin`'s `RGXX_MODEL`.

The platform builds inside the h700-toolchain image. It uses the same aarch64/A53 target and TG5040-derived SDK sysroot as the earlier tg5040 setup.
Binaries built with its glibc can run with newer glibc versions. The image includes a built copy of mali-fbdev SDL2
(`JohnnyonFlame/SDL-malifbdev-rot`) for the Mali blob's fbdev EGL winsys.
NextUI's shared `generic_video.c`/`generic_wifi.c`/`generic_bt.c` run unchanged.

On the stock OS and StockMod, putting one `dmenu.bin` file on the stock card's FAT
partition takes over boot. The boot shim also writes its log there. NextUI
itself stays entirely on TF2. It uses the stock Ubuntu tools and libraries:
systemd, timedatectl, dhclient, firmware-provided BlueZ, and stock unzip. It does not bundle a separate userland.
BaseOS has no Ubuntu userland or systemd. It starts NextUI's launcher itself and
provides BusyBox tools plus small `systemctl`/`timedatectl` compatibility scripts, so the
same NextUI scripts run there.

<a id="key-decisions--outcome-register"></a>

## Key decisions and results

| Decision | Planned | Shipped / outcome |
|---|---|---|
| Platform | One `h700` platform, with a `DEVICE` environment variable for each device | ✅ Matches the plan |
| Architecture and toolchain | 64-bit; separate `h700-toolchain` (TG5040 SDK recipe) | ✅ Separate image. Chapter 01 lists problems caused by mismatched sysroots |
| SDL2 | malifbdev-rot in h700-toolchain | ✅ Built into the image. The early target only copies libraries to the staging area |
| Video | generic_video GLES pipeline on Mali blob | ✅ The main pipeline works. UI scaling on multiple panels and box art pass. Overlays sized for these panels are not shipped |
| Input | SDL joystick route | Changed from the plan. Raw evdev is still the main path for the built-in pad. The SDL classification fix lets SDL find it, but its SDL button order differs from external-pad `JOY_*` mappings. Using it would repeat events and map them to the wrong buttons. SDL is used for external pads (03) |
| Audio linkage | SDK libasound, bundled | Changed from the plan. Load the device's libasound with dlopen (`--enable-alsa-shared`). This fixes glitchy audio caused by a symbol-versioning bug (05) |
| Bluetooth audio | Build and ship bluealsa | Changed from the plan. Use the stock BlueALSA/ALSA/SBC/BlueZ stack. Change an ALSA option only for H700, set the starting mixer volume, and update the mixer after connecting (05/07) |
| Sleep | `echo mem` + tg5040-style wrapper | ✅ Keeps the shared power design. Chapter 06 documents the order of H700 service and ALSA steps |
| Lid | Read hallkey through the PLAT lid API | ✅ Checks the lid through sysfs and uses the shared sleep request API (06) |
| WiFi | NextUI-owned wpa_supplicant | ✅ Matches the plan; Credentials stay on the SD card. dhclient and wpa_action renew the lease (07) |
| Rumble | moto sysfs | ✅ Matches the plan; tests pass |
| LEDs | MAX_LIGHTS 0, "no RGB on RG XX" | **Reversed.** RG40XX H/V and RG CubeXX do have RGB. An MCU drives it over UART5, so it does not appear in `/sys/class/leds`. That is why the first check missed it (03) |
| Brightness / displaycal | same disp ioctls as tg5040 | ✅ Works as predicted. Tests pass, including keeping settings through sleep |
| Install | TF1 gets one file; NextUI on TF2; no TF1-only mode | ✅ Matches the plan on the stock OS and StockMod, except that the boot shim also rewrites its log `nextui-h700.log` on TF1 each boot (02). Mountpoint and cmp checks protect `dmenu.bin` writes. BaseOS needs no TF1 file |
| Splash | per-panel raw-BMP `dd` assets | Changed from the plan. `fbsplash` draws text. No separate assets are needed for each resolution (02) |
| RG28XX rotation | SDL-level first, GL hook fallback | ✅ SDL/driver rotation alone works. Adding the GL hook caused double rotation and broke minarch scaling. It was removed after hardware tests (04) |
| HDMI | stretch goal | ✅ Supports disp2/fbdev hotplug, layer-geometry repair, and ALSA routing (04) |

<a id="maintenance-model"></a>

## Maintain these pages

- Update 00 when hardware, firmware, stock-OS paths, or facts checked by testing change.
- Update 01–07 when code, design reasons, troubleshooting steps, or lessons about a subsystem change. Keep past problem reports when they explain a limit that is hard to see.
- Record test evidence once in 08 and per-core evidence once in 10.
- Record stage requirements, accepted risk, work left for later, improvements, and future work only in
  09. Pages about parts of the system should link there instead of repeating release rules.
- Check how NextUI works with the stock OS after Anbernic firmware changes. Read the relevant
  reference chapter before deciding that a new NextUI change caused a failure.
