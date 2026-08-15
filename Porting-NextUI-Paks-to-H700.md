# Porting a NextUI Pak to H700

H700 is the NextUI platform for the Anbernic RG XX family. This playbook covers the changes commonly needed when porting an existing `tg5040` Pak.

## 1. Add the H700 package

Place the H700 version under the appropriate platform folder:

```text
Emus/h700/<NAME>.pak/
Tools/h700/<NAME>.pak/
```

Do not install community Paks under `.system`; NextUI replaces that directory during updates.

## 2. Check or rebuild bundled binaries

TG5040 and H700 are both 64-bit AArch64/Cortex-A53 targets, so a simple binary may already run. Do not assume it will: graphics, audio, input, device paths and the host userland differ.

Use the [NextUI H700 toolchain](https://github.com/LoveRetro/h700-toolchain) for bundled executables and libretro cores. Check the result before release:

```sh
file your_binary
ldd your_binary
```

It must be AArch64 and every dynamic dependency must resolve on a clean H700 installation. For a bundled libretro core, also verify that LTO has not stripped its frontend symbols:

```sh
nm -D core_libretro.so | grep retro_api_version
```

## 3. Use a POSIX `launch.sh`

H700's `/bin/sh` may be `dash`. A common TrimUI launcher bug is using the Bash-only `&>` redirect. Under `dash` this can background the emulator and immediately return to NextUI.

Use:

```sh
command > "$LOGS_PATH/MyPak.txt" 2>&1
```

Avoid `&>`, `[[ ... ]]`, arrays, `source`, brace expansion and other Bash-only syntax. Use Unix line endings, quote paths and preserve executable permissions.

A safe tool launcher is:

```sh
#!/bin/sh

PAK_DIR=$(CDPATH= cd -- "$(dirname -- "$0")" && pwd)
cd "$PAK_DIR" || exit 1

./mytool > "$LOGS_PATH/MyTool.txt" 2>&1
```

## 4. Use NextUI paths, not OS paths

NextUI exports a normalized environment including:

```text
$PLATFORM             h700
$DEVICE               exact SKU token (see §7)
$SDCARD_PATH          NextUI SD card
$SYSTEM_PATH          .system/h700
$USERDATA_PATH        platform-specific writable data
$SHARED_USERDATA_PATH cross-platform writable data
$BIOS_PATH            $ROMS_PATH
$SAVES_PATH           $CHEATS_PATH
$CORES_PATH           $LOGS_PATH
$HOME
$RGXX_MODEL           stock firmware name (display/logs only)
```

Use these variables instead of `/mnt/sdcard`, `/mnt/mmc`, `/mnt/vendor`, `/usr/trimui`, raw `mmcblk` devices or `.userdata/tg5040`.

The real H700 TF2 mount is normally `/mnt/sdcard`, while NextUI exposes `/mnt/SDCARD` through `$SDCARD_PATH`. It can be a symlink or bind mount depending on the base OS. Treat `$SDCARD_PATH` as authoritative and do not compare resolved mount paths as strings.

Store persistent configuration in `$USERDATA_PATH` or `$SHARED_USERDATA_PATH`, and logs in `$LOGS_PATH`.

## 5. Do not depend on the host OS

NextUI supports Anbernic stock OS, StockMod and [BaseOS](https://github.com/pvaibhav/BaseOS). Stock and StockMod use an Ubuntu/systemd environment; BaseOS has a smaller BusyBox-style init environment. Installed commands and service behavior are not identical.

- Do not call `systemctl`, `loginctl`, `/etc/init.d/*`, `apt` or vendor scripts.
- Do not manage NetworkManager, `wpa_supplicant`, BlueZ or audio services.
- Do not assume `bash`, `timeout`, `realpath`, `readlink -f`, `udhcpc` or `dhclient` exists.
- Invoke tools by name through `PATH`, not through hardcoded `/usr/bin/...` paths.
- Feature-test optional commands with `command -v`.

Stock OS does not ship `curl`, but NextUI bundles a static build, places it first on `PATH` and exports its CA bundle. This is portable across all three OSes:

```sh
curl -fL "$URL"
```

This is not:

```sh
/usr/bin/curl -fL "$URL"
```

A Pak should not normally need to detect the underlying OS. The Stock/StockMod "MU style" setting only affects whether NextUI boots; it needs no handling after a Pak has launched.

## 6. Reuse NextUI's graphics and audio runtime

Unlike TG5040, H700 uses a custom NextUI SDL2 build for its Mali-G31 framebuffer stack. The launcher already exports the required SDL, EGL, GLES, audio, input and rotation environment.

- Dynamically link SDL2 and let NextUI's `LD_LIBRARY_PATH` select the runtime.
- Do not bundle a generic desktop, X11, Wayland or KMS/DRM SDL build.
- Do not clear or replace `LD_LIBRARY_PATH`, `SDL_VIDEODRIVER`, `SDL_AUDIODRIVER`, `SDL_ROTATION` or the EGL/GLES driver variables.
- Link GLES directly with `-lGLESv2 -lEGL`; TrimUI's `glesv2.pc` may incorrectly add the unavailable `libUMP`.
- Do not bundle TrimUI's `libUMP` or `libasound`.

If the Pak needs private libraries, prepend only its own directory:

```sh
LD_LIBRARY_PATH="$PAK_DIR/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export LD_LIBRARY_PATH
```

Audit libraries loaded with `dlopen` as well as those reported by `ldd`; missing runtime-loaded dependencies can fail silently.

## 7. Handle H700 DEVICE SKUs

One `h700` platform; `$DEVICE` is an exact SKU token (not a family bucket):

| `$DEVICE` | Panel (app) | Sticks | RGB |
|---|---|---|---|
| `rg28xx` | 640×480 via SDL rotation (physical 480×640) | none | no |
| `rg34xx` | 720×480 | none | no |
| `rg34xxsp` | 720×480 | dual | no |
| `rgsp` | 720×480 | none | no |
| `rg35xxplus` | 640×480 (Plus and 2024) | none | no |
| `rg35xxh` | 640×480 | dual | no |
| `rg35xxsp` | 640×480 | none | no |
| `rg35xxpro` | 640×480 | dual | no |
| `rg40xxv` | 640×480 | left | 1 bank |
| `rg40xxh` | 640×480 | dual | 2 banks |
| `rgcubexx` | 720×720 | dual | 2 banks |

Key behaviour on `$DEVICE`. Use `$RGXX_MODEL` only for user-facing stock names / logs.

SDL applications should inherit NextUI's environment, including `SDL_ROTATION` on RG28XX. Software that directly opens `/dev/fb0`, `/dev/input/event*`, LEDs, mixer controls or PMIC devices needs a real H700 port; TrimUI paths and mappings will not carry over. Do not assume every model has analog sticks, RGB LEDs, a lid sensor or HDMI.

## 8. Standalone emulator notes

A standalone emulator does not automatically receive MinArch quicksave, auto-resume, menu or input integration.

If it resets brightness or volume during startup, run this before it:

```sh
syncsettings.elf &
```

Do not invoke `poweroff` or `reboot` directly. Ask the NextUI launcher to perform the platform-appropriate operation, then exit:

```sh
touch /tmp/poweroff    # or /tmp/reboot
exit 0
```

## 9. Minimum test pass

Before advertising H700 support, test:

- launch and clean exit, including paths containing spaces;
- save and configuration persistence;
- sleep/resume and brightness/volume after exit;
- network use through `curl`, if applicable;
- stock OS, StockMod and BaseOS;
- a 640x480 device and a non-640x480 device;
- RG28XX rotation or CubeXX layout if the Pak draws its own UI;
- HDMI if the application owns display setup.

For the general Pak format and MinArch launcher boilerplate, see [PAKS.md](https://github.com/pvaibhav/NextUI/blob/h700/PAKS.md).
