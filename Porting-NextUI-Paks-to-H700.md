# Porting a NextUI Pak to H700

H700 is the NextUI platform for the Anbernic RG XX family. Official NextUI supports H700 starting with v6.15.0. This guide covers the changes you usually need to make an existing `tg5040` Pak work on H700.

## 1. Add the H700 package

Put the H700 version in the matching platform folder:

```text
Emus/h700/<NAME>.pak/
Tools/h700/<NAME>.pak/
```

Do not install community Paks under `.system`. NextUI replaces that folder during updates.

## 2. Check or rebuild bundled binaries

TG5040 and H700 both use 64-bit AArch64/Cortex-A53, so a simple binary may already run. Check first. Graphics, audio, input, device paths and the OS tools and libraries differ.

Use the [NextUI H700 toolchain](https://github.com/LoveRetro/h700-toolchain) for bundled executables and libretro cores. Check the result before release:

```sh
file your_binary
ldd your_binary
```

It must be AArch64. The loader must be able to find every shared library it needs on a clean H700 installation. For a bundled libretro core, also check that LTO has not removed its frontend symbols:

```sh
nm -D core_libretro.so | grep retro_api_version
```

## 3. Use a POSIX `launch.sh`

H700's `/bin/sh` may be `dash`. TrimUI launchers often use the Bash-only `&>` redirect by mistake. Under `dash`, this can run the emulator in the background and return to NextUI right away.

Use:

```sh
command > "$LOGS_PATH/MyPak.txt" 2>&1
```

Avoid `&>`, `[[ ... ]]`, arrays, `source`, brace expansion and other Bash-only syntax. Use Unix line endings. Put paths in quotes and keep executable permissions.

This tool launcher is safe to use:

```sh
#!/bin/sh

PAK_DIR=$(CDPATH= cd -- "$(dirname -- "$0")" && pwd)
cd "$PAK_DIR" || exit 1

./mytool > "$LOGS_PATH/MyTool.txt" 2>&1
```

## 4. Use NextUI paths, not OS paths

NextUI provides a standard environment for Paks, including:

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

H700 normally mounts TF2 at `/mnt/sdcard`. NextUI provides `/mnt/SDCARD` through `$SDCARD_PATH`. This can be a symlink or bind mount, depending on the base OS. Always use `$SDCARD_PATH`. Do not compare resolved mount paths as strings.

Keep saved settings in `$USERDATA_PATH` or `$SHARED_USERDATA_PATH`. Put logs in `$LOGS_PATH`.

## 5. Do not depend on the host OS

NextUI supports Anbernic stock OS, StockMod and [BaseOS](https://github.com/pvaibhav/BaseOS). Stock and StockMod use Ubuntu/systemd. BaseOS uses a smaller BusyBox-style init setup. The installed commands and the way services work differ.

- Do not call `systemctl`, `loginctl`, `/etc/init.d/*`, `apt` or vendor scripts.
- Do not manage NetworkManager, `wpa_supplicant`, BlueZ or audio services.
- Do not assume `bash`, `timeout`, `realpath`, `readlink -f`, `udhcpc` or `dhclient` exists.
- Run tools by name through `PATH`, not through fixed `/usr/bin/...` paths.
- Check for optional commands with `command -v`.

Stock OS does not include `curl`. NextUI includes a static build, puts it first on `PATH` and sets the environment to use its CA bundle. This works on all three OSes:

```sh
curl -fL "$URL"
```

Do not hard-code the path:

```sh
/usr/bin/curl -fL "$URL"
```

A Pak should not normally need to check which OS it is running on. The Stock/StockMod "MU style" setting only affects whether NextUI boots. A Pak does not need to handle it after launch.

## 6. Reuse NextUI's graphics and audio runtime

Unlike TG5040, H700 uses a custom NextUI SDL2 build for its Mali-G31 framebuffer stack. The launcher already sets the environment variables needed for SDL, EGL, GLES, audio, input and rotation.

- Dynamically link SDL2 and let NextUI's `LD_LIBRARY_PATH` select the runtime.
- Do not bundle a generic desktop, X11, Wayland or KMS/DRM SDL build.
- Do not clear or replace `LD_LIBRARY_PATH`, `SDL_VIDEODRIVER`, `SDL_AUDIODRIVER`, `SDL_ROTATION` or the EGL/GLES driver variables.
- Link GLES directly with `-lGLESv2 -lEGL`; TrimUI's `glesv2.pc` may incorrectly add the unavailable `libUMP`.
- Do not bundle TrimUI's `libUMP` or `libasound`.

If the Pak needs its own libraries, add only its library folder at the start:

```sh
LD_LIBRARY_PATH="$PAK_DIR/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export LD_LIBRARY_PATH
```

Check libraries loaded with `dlopen` as well as those listed by `ldd`. A missing library loaded at runtime can cause a failure with no error message.

<a id="7-handle-h700-device-skus"></a>

## 7. Use DEVICE to identify the exact SKU

There is one `h700` platform. `$DEVICE` gives the exact SKU, not a group of models:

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

Use `$DEVICE` to choose how the Pak behaves. Use `$RGXX_MODEL` only to show stock names to users or write them in logs.

SDL applications should keep NextUI's environment, including `SDL_ROTATION` on RG28XX. Software that opens `/dev/fb0`, `/dev/input/event*`, LEDs, mixer controls or PMIC devices directly needs changes for H700. TrimUI paths will not work as they are, but SDL button numbers match TrimUI (see below). Do not assume every model has analog sticks, RGB LEDs, a lid sensor or HDMI.

### Built-in controls in SDL

SDL uses the same built-in control numbers on every H700 model starting with the fork's `h700-rc11` build. This also applies to official NextUI v6.15.0 and later. The merged build rejects SDL without this layout in `workspace/h700/makefile`. The numbers match TrimUI's `tg5040` layout:

| SDL input | Button |
|---|---|
| button 0 | B (bottom) |
| button 1 | A (right) |
| button 2 | Y (left) |
| button 3 | X (top) |
| buttons 4 / 5 | L1 / R1 |
| buttons 6 / 7 | SELECT / START |
| button 8 | MENU |
| buttons 9 / 10 | L3 / R3 |
| buttons 13 / 14 | VOL− / VOL+ |
| axes 2 / 5 | L2 / R2 (−32768 released, 32767 pressed) |
| axes 0 / 1 | left stick |
| axes 3 / 4 | right stick |
| hat 0 | D-pad |

Every model reports the same numbers. On models without sticks, the stick axes stay centred and L3/R3 never fire. The RG40XX V's single stick is the left stick, and its right-stick axes stay centred. Buttons 11 and 12 are never used.

This applies to apps that use NextUI's SDL, which NextUI's `LD_LIBRARY_PATH` selects (see §6). Apps with their own SDL2, and 32-bit apps, still see the old numbers.

SDL also recognises the built-in controls as a game controller, with the GUID `19000000010000000100000000016e01` and its own mapping. The mapping is positional, like SDL's own controller database: `a` is the bottom button, which is labelled B.

In the fork's pre-merge builds before rc11, the numbers depended on the model. On the RG SP, for example, A was button 3 and B was button 4. Paks written for those numbers get the wrong buttons from rc11 on. To update a Pak:

- **Raw button numbers** (`SDL_JoystickGetButton`, `SDL_JOYBUTTONDOWN`): use the TrimUI numbers on H700 too.
- **SDL's controller support** (`SDL_GameController*`): nothing to change if the Pak follows SDL's positional convention. If it ships a TrimUI mapping where `a` is the button labelled A, add the same mapping for the H700 GUID. A mapping the Pak adds takes priority over the built-in one:

  ```text
  19000000010000000100000000016e01,ANBERNIC-keys,a:b1,b:b0,x:b3,y:b2,back:b6,start:b7,guide:b8,leftshoulder:b4,rightshoulder:b5,lefttrigger:a2,righttrigger:a5,leftx:a0,lefty:a1,rightx:a3,righty:a4,dpup:h0.1,dpdown:h0.4,dpleft:h0.8,dpright:h0.2,platform:Linux,
  ```

- Mappings for the old GUID `19000000010000000100000000010000` no longer match. Move them to the new GUID and the TrimUI numbers.
- The gabagool library's built-in H700 table still has the old numbers. Paks built on it need a gabagool update that uses its TrimUI mapping on H700.
- If you read `/dev/input/event*` directly, nothing changes. The evdev key codes are the same as before.

To support the older pre-merge H700 builds, check the pad's GUID. If it is `19000000010000000100000000016e01`, use the new numbers. Otherwise, use the old ones.

Until a Pak is updated, this line in its `launch.sh` brings back the old numbers for that Pak only:

```sh
export SDL_JOYSTICK_H700_FIXED_LAYOUT=0
```

## 8. Standalone emulator notes

A standalone emulator does not automatically get MinArch quicksave, auto-resume, menu or input support.

If it resets brightness or volume during startup, run this before it:

```sh
syncsettings.elf &
```

Do not run `poweroff` or `reboot` directly. Ask the NextUI launcher to handle it for the current platform, then exit:

```sh
touch /tmp/poweroff    # or /tmp/reboot
exit 0
```

<a id="9-minimum-test-pass"></a>

## 9. Run the minimum tests for H700 support

Before advertising H700 support, test at least the following:

- launch and clean exit, including paths containing spaces;
- whether saves and settings are kept;
- sleep/resume and brightness/volume after exit;
- network use through `curl`, if needed;
- stock OS, StockMod and BaseOS;
- a 640x480 device and a non-640x480 device;
- the buttons on a model with sticks and one without, if the Pak reads buttons through SDL;
- RG28XX rotation or CubeXX layout if the Pak draws its own UI;
- HDMI if the application sets up the display itself.

For the general Pak format and standard MinArch launcher code, see [PAKS.md](https://github.com/LoveRetro/NextUI/blob/main/PAKS.md) in official NextUI. This link used to point at the fork's `h700` development branch. The official copy is maintained now that the port is merged.
