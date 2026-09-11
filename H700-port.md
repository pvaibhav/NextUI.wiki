# NextUI → Allwinner H700 (Anbernic RG XX) Port

These pages explain how the H700 platform works, why it was built this way, and what tests show. They are for people working on NextUI itself. To install and use NextUI on a handheld, see [NextUI for Anbernic H700 handhelds](NextUI-for-Anbernic-H700-handhelds). For community Paks, see [Porting NextUI Paks to H700](Porting-NextUI-Paks-to-H700).

**Goal:** Run NextUI on the Anbernic RG XX line (Allwinner H700) with the same features as
the TrimUI Brick (tg5040): displaycal, WiFi/BT, and full sleep support. Install it *on top
of the stock Anbernic OS*. No reflash is needed, and the install can be fully undone.

**Lifecycle:** `h700-rc8` is golden master: the build chosen for the upstream merge
PR. See [09](H700-port-09-Roadmap) for the requirements at each stage and [08](H700-port-08-Testing-status) for
current test evidence.

This section is the reference for H700 maintainers. Documents 00–07 record lasting
facts, how the system works, decisions and their reasons, causes of failures, ways to find
problems, and lessons for future platform ports. They may explain how a fact was checked.
Current release status belongs elsewhere. Documents 08–10 record tests,
release plans, and which cores have been tested.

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
| [08-testing-status](H700-port-08-Testing-status) | Test record | Fixed test IDs, current results, devices tested, and details for each model |
| [09-roadmap](H700-port-09-Roadmap) | Release rules | Requirements for Alpha 1/2/3, Beta, RC, and Release; work left for later, future work, improvements, and stretch goals |
| [10-core-game-matrix](H700-port-10-Core-game-matrix) | Test record | Evidence for each system/core/game and emulator bugs behind the GAME test rows |

## Architecture in one paragraph

One `h700` platform supports every RG XX SKU through exact `DEVICE` tokens. At
boot, `h700-device.sh` gets these from stock `dmenu.bin`'s `RGXX_MODEL`. The platform builds inside the **h700-toolchain image**. This uses the same
aarch64/A53 target and TG5040-derived SDK sysroot as the earlier tg5040 setup.
Binaries built with its glibc can run with newer glibc versions. The image includes a built copy of mali-fbdev SDL2
(`JohnnyonFlame/SDL-malifbdev-rot`) for the Mali blob's fbdev EGL winsys.
NextUI's shared `generic_video.c`/`generic_wifi.c`/`generic_bt.c` run unchanged.
Putting one `dmenu.bin` file on the stock card's FAT partition takes over boot. NextUI
itself stays entirely on TF2. It makes full use of the stock Ubuntu tools and libraries:
systemd, timedatectl, dhclient, firmware-provided BlueZ, and stock unzip. It relies on
these stock components instead of bundling a separate userland.

## Key decisions — outcome register

| Decision | Planned | Shipped / outcome |
|---|---|---|
| Platform | one `h700`, `DEVICE` env per device | ✅ as planned |
| Arch / toolchain | 64-bit; separate `h700-toolchain` (TG5040 SDK recipe) | ✅ separate image; problems from mismatched sysroots listed in 01 |
| SDL2 | malifbdev-rot in h700-toolchain | ✅ built into image; early only copies libs to the staging area |
| Video | generic_video GLES pipeline on Mali blob | ✅ main pipeline works; UI scaling on multiple panels and box art pass; overlays sized for the panels are not shipped |
| **Input** | SDL joystick route | **Deviation:** raw evdev is still the main path for the built-in pad. The SDL classification fix lets SDL find it, but its SDL button order differs from external-pad `JOY_*` mappings. Using it would repeat events and map them to the wrong buttons. SDL is used for external pads (03) |
| **Audio linkage** | SDK libasound, bundled | **Deviation:** load the device's libasound with dlopen (`--enable-alsa-shared`). This fixes glitchy audio caused by a symbol-versioning bug (05) |
| **BT audio** | build + ship bluealsa | **Deviation:** use the stock BlueALSA/ALSA/SBC/BlueZ stack. Change an ALSA option only for H700, set the starting mixer volume, and update the mixer after connecting (05/07) |
| Sleep | `echo mem` + tg5040-style wrapper | ✅ keep the shared power design; the order of H700 service and ALSA steps is documented in 06 |
| Lid | hallkey → PLAT lid API | ✅ check the lid through sysfs and use the shared sleep request API (06) |
| WiFi | NextUI-owned wpa_supplicant | ✅ as planned; credentials on SD, dhclient + wpa_action renew (07) |
| Rumble | moto sysfs | ✅ as planned; tests pass |
| LEDs | MAX_LIGHTS 0 — "no RGB on RG XX" | **Reversed.** RG40XX H/V and RG CubeXX do have RGB. An MCU drives it over UART5, so it does not appear in `/sys/class/leds`. That is why the first check missed it (03) |
| Brightness / displaycal | same disp ioctls as tg5040 | ✅ 1:1 as predicted; tests pass, including keeping settings through sleep |
| Install | TF1 gets one file; NextUI on TF2; no TF1-only mode | ✅ as planned; mountpoint+cmp checks guard TF1 writes |
| **Splash** | per-panel raw-BMP `dd` assets | **Deviation:** `fbsplash` draws text. No separate assets are needed for each resolution (02) |
| RG28XX rotation | SDL-level first, GL hook fallback | ✅ SDL/driver rotation alone works. Adding the GL hook caused double rotation and broke minarch scaling. It was removed after hardware tests (04) |
| HDMI | stretch goal | ✅ disp2/fbdev hotplug with layer-geometry repair and ALSA routing (04) |

## Maintenance model

- Update 00 when hardware, firmware, stock-OS paths, or facts checked by testing change.
- Update 01–07 when code, reasons for decisions, ways to find problems, or lessons about part of the system
  change. Keep past problem reports when they explain a limit that is hard to see.
- Record test evidence once in 08 and per-core evidence once in 10.
- Record stage requirements, accepted risk, work left for later, improvements, and future work only in
  09. Pages about parts of the system should link there instead of repeating release rules.
- Check how NextUI works with the stock OS after Anbernic firmware changes. Read the relevant
  reference chapter before deciding that a new NextUI change caused a failure.
