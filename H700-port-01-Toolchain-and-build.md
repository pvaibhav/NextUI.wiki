<a id="01--toolchain--build-system"></a>

# 01. Toolchain and build system

How the build works, why dependencies were chosen, and lessons from cross-building. Test results
are in [08](H700-port-08-Testing-status); requirements for promotion are in
[09](H700-port-09-Roadmap).

## How the h700 build works

To stage one platform with CI support, run `make setup` followed by
`make h700`. (`make all` builds every configured platform; adding `PLATFORM=h700`
does not narrow it.) H700 builds in its own
**`ghcr.io/loveretro/h700-toolchain`** image (`LoveRetro/h700-toolchain`). It uses the same architecture
(aarch64/cortex-a53) and `-mcpu=cortex-a53` tuning. The image's glibc (2.33,
via the TG5040 SDK sysroot) is older than the target's (Ubuntu 22.04, glibc 2.35),
so builds work with the newer version. Early tests of the port confirmed this
(a cross-built displaycal.elf ran unmodified on RG40XXV stockmod and an RG34XXSP
running Knulli). It has kept working in production. The image is related to
`tg5040-toolchain` and uses the same GCC 8.3 + SDK recipe. It is managed separately in GHCR. H700
no longer shares the tg5040 container tag.

Integration points:
- Root `makefile`: `PLATFORMS = tg5050 tg5040 h700`; the `make h700` dispatcher runs
  the full `common` staging target for H700, while `make shell` passes
  `PLATFORM=$(PLATFORM)` through to `makefile.toolchain`. Its `build`, `build-cores`
  and `build-core` targets pass `-e PLATFORM -e UNION_PLATFORM` into the container.
  Since `h700-rc9` (`c1434206`), the interactive shell starts bash directly and relies
  on the image's own `UNION_PLATFORM`; through `h700-gm` it exported the variables
  itself.
- With `PLATFORM=h700`, `makefile.toolchain` clones `toolchains/h700-toolchain/`
  and uses `ghcr.io/loveretro/h700-toolchain:latest`. This follows the tg5040/tg5050
  pattern without remapping.
- `workspace/h700/platform/makefile.env`: tg5040-derived flags (`-mcpu=cortex-a53`,
  `SDL = SDL2`, `GL = GLES`), with the in-tree SDL2 prefix first in include/lib order.
- `workspace/h700/makefile`: platform-local `early` stages prebuilt SDL2 from the
  image and builds other dependencies (NextCommander, boot shim) before the apps.
- The full tg5040 core list, 28 cores plus patches, builds unchanged with the same architecture and tuning.

### Never pass the platform as a `make` argument to the guest build

See the note above the `build` target in `makefile.toolchain`. make records command-line variables in `MAKEOVERRIDES`.
They override assignments with the same name in *every* recursive make. This includes `PLATFORM = libretro`, which picodrive and pcsx_rearmed set in their
picoarch-derived build system. Their libretro frontend objects are then never added to `OBJS`.
The link uses `-flto`, a version script that keeps only `retro_*` global,
and `--gc-sections`. This leaves nothing reachable. The linker creates a ~10KB stub that segfaults
as soon as minarch resolves `retro_init`. Upstream is unaffected. It runs a plain
`make` in the container and passes `UNION_PLATFORM` through the environment. There, a
makefile assignment still takes priority. The h700 branch added the command-line form in
`d4fc5b51` (2026-07-08). It broke picodrive and pcsx_rearmed. It also shipped a
stub PS1 core for h700, tg5040, and tg5050 in the 20260720 and 20260724 builds
([#19](https://github.com/pvaibhav/NextUI/issues/19)). `469dd2c5` (2026-07-24) fixed
the cause. The guest commands now run a plain `make`, as upstream does, and pass the
platform only through the environment.

Two kinds of picodrive workaround existed. Only one was removed:

- `04a1d62d` added `picodrive_FLAGS += PLATFORM=libretro` to the shared
  `workspace/all/cores/makefile`. `469dd2c5` reverted it, and that file matches main again.
- The H700 picodrive patch, `workspace/h700/cores/patches/picodrive.patch`, still has
  two H700-only changes, from `e1596f67` and `4c1a6a91` (both 2026-07-08). Its `h700`
  platform block sets `override PLATFORM := libretro`, and after `include Makefile` it
  filters `-flto`, `-flto=4`, `-fuse-linker-plugin` and `-fwhole-program` out of
  `CFLAGS` and `LDFLAGS`. Both are present in `h700-rc8`, `h700-rc11` and the merged
  code. No other H700 core patch has either change.

The `override` repeats what the root fix now guarantees. The git history does not
show whether the LTO filter is still needed on its own. `e1596f67` added it on the
same day as `d4fc5b51`, when PLATFORM was being overridden. Nobody has recorded a
picodrive build without it since.

A stub core links and installs without reporting a problem. It fails only when
minarch resolves `retro_init`. If you suspect a core, check its symbols directly
rather than relying on its size:

```
nm -D workspace/<platform>/cores/output/<core>_libretro.so | grep retro_api_version
```

<a id="prebaked-sdl2-h700-toolchain-prefix_local"></a>

### Prebuilt SDL2 in h700-toolchain `PREFIX_LOCAL`
On tg5040 the stock OS supplies runtime SDL2; on H700 we ship our own. The
**h700-toolchain** image builds **`JohnnyonFlame/SDL-malifbdev-rot`** (commit
`d4a7d7503524cc469fe775242f3f925d4dd56c88` + `support/sdl2-h700.patch`) into
`PREFIX_LOCAL=/opt/nextui`. NextUI's `early` target only stages those libs (plus
SDK `SDL2_image`/`ttf`, tinyalsa, libpng12) into `other/sdl2/output` for packaging.
`makefile.env` still prefers `PREFIX_LOCAL` for includes/libs/pkg-config.

Main configure settings (see `h700-toolchain/support/build-sdl2.sh`):

- Use `--enable-video-mali --enable-video-opengles` and disable x11/wayland/kmsdrm.
  The build **asserts `#define SDL_VIDEO_DRIVER_MALI 1` in the generated
  `SDL_config.h`** right after configure. A silent fallback to the dummy driver
  causes a black screen much later, so the build must stop here if this check fails.
- Use `--enable-alsa --enable-alsa-shared` to load ALSA with dlopen at runtime
  instead of linking it directly. This is required for correct audio (see pitfall #1 below).
- Use `--enable-loadso --enable-filesystem`. loadso is required for GL context creation
  and for alsa-shared/image-shared dlopen to work at all. An early draft disabled
  both options. Keep both enabled.
- No udev (`SDL_JOYSTICK_DISABLE_UDEV=1` is also exported at runtime, see 03).
- **`support/sdl2-h700.patch`** (in h700-toolchain) restores joystick classification
  through `BTN_GAMEPAD` / `BTN_JOYSTICK` (the fork's Batocera patches replaced these checks
  with udev). It also gives the built-in pad the TrimUI button layout on every model
  (see 00, Input). NextUI's h700 build stops if the image still has the older SDL. An
  existing checkout only pulls the image once, so update it with
  `docker pull ghcr.io/loveretro/h700-toolchain:latest`.

### Runtime library bundling (`platform/makefile.copy`)
Bundle into `.system/h700/lib` only what is missing or unreliable in the stock OS:
`libSDL2*` (our custom build + matching SDL2_image/ttf), `libtinyalsa.so*`,
`libpng12.so*` (see pitfall #2). Do not bundle `libasound`. SDL dlopens the device's
copy; bundling the SDK's copy caused the audio bug. Do not bundle `libUMP` either.
It does not exist on Mali-G31 systems; an early build copied this choice without checking.
Run `ldd` on every shipped .elf against a clean stock rootfs. Bundle only the missing libraries.

The stock Anbernic OS also lacks the `curl` CLI used by NextUI's RetroAchievements
HTTP layer. The H700 build therefore uses fixed versions: curl 8.21.0, OpenSSL
3.5.7, and musl 1.2.6. It builds a static aarch64 binary, checks all source checksums and the
final linkage, and places it at `.system/h700/bin/curl`. Using musl avoids static
glibc's runtime dependency on matching NSS modules for DNS. A private CA bundle is
placed at `.system/h700/etc/ssl/certs/ca-certificates.crt`; `launch.sh` sets
`CURL_CA_BUNDLE` to that path. Since NextUI's bin directory is first on `PATH`, this
works on stock OS without installing or replacing anything on TF1.

Through `h700-gm`, CI applied that rule to the highest-risk h700 GUI binary:
`workspace/h700/check-settings-ldd.sh` ran `ldd` for `settings.elf` in an Ubuntu
22.04/Jammy arm64 runtime with `.system/h700/lib` first, and failed on unresolved
libraries or missing gio/glib linkage. `h700-rc9` (`08d11894`) removed the script and
its CI steps after upstream review. Run the same `ldd` check by hand when the library
set changes.

### Updater detection (multi-platform SD cards)
`skeleton/BOOT/common/updater` detects H700 via `grep -q sun50iw9
/proc/device-tree/model` **before** its cpuinfo `case`. H700's cpuinfo (CPU part
`0xd03`) is not enough to tell it apart from other A53 platforms. Through `h700-gm`
the `case` also had a `*"0xd03"*` branch for zero28, guarded so that it could not
override H700; `h700-rc9` (`a9b8470c`) removed that branch. On Anbernic the normal boot path doesn't go
through `updater` (our dmenu.bin calls `.tmp_update/h700.sh` directly), but correct
detection prevents flashing the wrong platform if a multi-platform card moves between devices.

<a id="sysroot-mismatch-pitfalls-lessons-for-future-platform-ports"></a>

## Problems caused by mismatched sysroots

H700 originally built inside the tg5040 image and still uses that SDK as the
h700-toolchain sysroot. Cross-building with a related platform's rootfs works, but differences between platforms caused every failure below. Check these first on any
future stock-OS port:

1. **libasound symbol-version differences caused glitchy audio.** The tg5040 SDK's libasound has no
   symbol versioning. SDL linked directly against it. At runtime, the dynamic linker chose the
   *unversioned* legacy `ALSA_0.9` `snd_pcm_hw_params_set_*` symbols from the device's
   (versioned) libasound. These pass values instead of
   pointer-in/out arguments. As a result, `set_rate_near` silently clamped the codec to 192 kHz while SDL
   believed it was 32.768 kHz. This caused sliced, glitchy audio that *almost* worked. Fix:
   `--enable-alsa-shared` (dlopen; dlsym always picks the default/current symbol
   version). Lesson: **for libraries that exist on the target, prefer dlopen
   over cross-linking whenever the SDK's copy may differ in symbol versioning.**
2. **Libraries loaded with dlopen must also match the target architecture.** SDL2_image dlopens
   `libpng12.so.0`. The stock H700 OS only has a *32-bit* copy (under
   `/mnt/vendor/lib`). dlopen fails silently, so PNGs do not load. We bundle the
   toolchain's 64-bit `libpng12.so.0`. Lesson: check not just `ldd` output but the
   *dlopen list* of every shipped library (`strings *.so | grep '\.so'`).
3. **pkg-config can report dependencies for the wrong platform.** The tg5040 SDK's `glesv2.pc` links
   libUMP (a Utgard-GPU-era dependency that doesn't exist on Mali-G31/bifrost
   systems). Link `-lGLESv2 -lEGL` directly instead of trusting sibling-platform
   pkg-config for GPU libs.
4. **LTO + libretro cores.** The inherited `-flto` broke picodrive: the linker plugin
   dropped libretro glue objects. The H700 picodrive patch
   filters the LTO and linker-plugin flags and pins `override PLATFORM := libretro`. These changes are in the patch, not the cores makefile.
   The broader stub-core failure in 2026-07 came from the command-line `PLATFORM`
   described above, which also hit pcsx_rearmed. See that section for what was
   reverted and what remains.
5. **Launch scripts must support the target shell.** Stock `/bin/sh` is **dash**. The bash-only syntax `&>`
   was used throughout the tg5040 pak scripts we copied. dash reads it as
   "background the command and truncate a file named by the next word". Launch
   scripts exited instantly, and games went straight back to the menu. All h700 pak scripts use
   POSIX `> file 2>&1`. Check copied scripts for Bash-only syntax before shipping.
6. **Shared makefiles enable features by platform.** `workspace/all/minarch/makefile` enables features
   (RetroAchievements, CHD, SRM, libsamplerate) by platform name. Add a new platform
   to those filter lists. Otherwise, minarch silently builds without features (or not
   at all).

<a id="decision-dedicated-h700-toolchain-same-sdk-recipe-for-now"></a>

## Why H700 has its own toolchain image

The port first reused `tg5040-toolchain` within the same build process. The **pitfalls above are solved
in NextUI** (dlopen ALSA, direct GLES link, bundled libpng12). We now use a
**dedicated** `h700-toolchain` image/repo so H700 builds do not share the tg5040
container management. For now, it keeps the same tested GCC 8.3 + TG5040 SDK sysroot recipe.

The image prebuilds mali-fbdev SDL2 into `PREFIX_LOCAL` and does **not** rebuild
BlueZ. It uses stock H700 BlueALSA/BlueZ at runtime, as described in 05 and 07.
A possible later change is to add Jammy-matched libasound to the sysroot. This would
provide further protection against pitfall #1 if direct links return.

## Build outputs

After `make setup && make h700`, the staging tree contains:
- `build/SYSTEM/h700/bin/*` contains nextui.elf, minarch.elf, keymon.elf, batmon.elf, audiomon.elf,
  gametimectl.elf, syncsettings.elf, nextval.elf, show2.elf, settings.elf, clock, …
  plus `ledcontrol.elf` and `bootlogo.elf` (both gated to tg5040/tg5050/h700; Bootlogo
  ships in `EXTRAS/Tools/h700/Bootlogo.pak`), `poweroff_next`/`reboot_next`, `curl`,
  `evtest` and `jstest`. Through `h700-gm` the build also shipped its own minimal
  `/dev/rfkill` ioctl tool. `h700-rc9` (`fa3b9731`) removed it because stock OS,
  StockMod and BaseOS all provide `rfkill`. BaseOS uses a BusyBox applet.
- `build/SYSTEM/h700/lib/` contains libmsettings.so, libbatmondb.so, libgametimedb.so, …
  plus the bundled SDL2/tinyalsa/libpng12 set above.
- `build/SYSTEM/h700/cores/*.so` contains the full core list matching tg5040.
- `build/SYSTEM/h700/shaders/` contains the portable tg5040 `.glsl` set for ES 3.0.
- `build/BOOT/common/h700.sh` is the installer. `build/BASE/h700/dmenu.bin` is the boot shim described in 02.
  A second copy goes to `build/SYSTEM/h700/dat/dmenu.bin` so updates can refresh TF1.
- NextCommander (Files.pak) used `patches/NextCommander-h700.patch` through
  `h700-rc11`; in rc11 the patch only switched on the TrimUI button settings. The
  merged code (`fb6a4113`) removed the patch and builds NextCommander unmodified.

The later `make special && make package` steps rename `build/SYSTEM` to
`build/PAYLOAD/.system`, move the updater tree to `.tmp_update`, and create the
release archives.
