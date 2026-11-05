<a id="04--video-display-rotation-hdmi-displaycal"></a>

# 04. Video, display, rotation, HDMI, and DisplayCal

This chapter records the H700 display stack, why it is built this way, and the
hardware tests behind those decisions. The pre-merge test results and per-device
coverage are in [08. Testing status](H700-port-08-Testing-status). Release criteria
and deferred work are in [09. Roadmap](H700-port-09-Roadmap).

<a id="rendering-architecture"></a>

## How rendering works

NextUI renders through `workspace/all/common/generic_video.c`. It creates an SDL2
window, creates a GL context with `SDL_GL_CreateContext`, runs the GLES 3 shader
pipeline, and presents each frame with `SDL_GL_SwapWindow`. The H700 platform only
has to provide SDL2 and a working EGL/GLES stack to get every feature (shaders,
overlays, effects, scrolling text, and screenshots) without extra work. **Confirmed
on hardware:** all shipped `.glsl` shaders, overlays, and effects run at full speed
on the Mali-G31 at 640×480.

The stack:
- Kernel 4.9 BSP with no DRM/KMS. The display controller is Allwinner disp2
  (`/dev/disp` and fbdev).
- Mali-G31 MP2 GPU with kbase r20p0 and the vendor blob (64-bit, OpenGL ES 3.2,
  fbdev EGL window system; see 00).
- **Custom SDL2** from `JohnnyonFlame/SDL-malifbdev-rot`, pinned to commit
  `d4a7d750…` and built for aarch64 in the tree (01). launch.sh exports
  `SDL_VIDEODRIVER=mali`. This SDL dates from the 2.28 era. That is enough for
  current NextUI, so no rebase onto 2.30 was needed.
- GLES is linked directly (`-lGLESv2 -lEGL`), **not** through the SDK's pkg-config,
  because of the libUMP dependency trap (see 01).
- `generic_video.c` gained hard error checks. If window creation, renderer
  creation, or GL context creation fails, it calls `exit(1)` instead of
  continuing. The device has no display fallback, so reporting an error and entering
  the launcher's restart loop is better than a black screen. The port also added an
  `SDL_Init` check; `h700-rc9` (`b496645d`) removed it after upstream review. Through
  `h700-gm` the launcher powered off after five crashes in a row. Since `h700-rc9`
  (`c0456496`) it keeps restarting (02).

<a id="panel-geometry-and-scaling-context"></a>

## Panel sizes and scaling

| Device | Panel | FIXED_W×H | Implementation / evidence |
|---|---|---|---|
| RG40XXV | 640×480 4:3 | 640×480 | Native landscape reference panel |
| RG34XXSP | 720×480 3:2 | 720×480 | Broad UI and scaling tests from initial development |
| RG SP | 720×480 3:2 | 720×480 | Same panel as RG34XXSP (`rg34xxsp_v1`, identical DTB timings). Added from firmware analysis; later used on a real unit (refresh measured in `a2a64f04`, INPUT-07). The test report has no RG SP display row |
| RG28XX | 480×640 portrait | 640×480 logical | Driver-level rotation; see the rotation decision below |
| RGcubexx | 720×720 | 720×720 | `panel_w/panel_h` 720×720 (`DEVICE=rgcubexx`); community scaling feedback available |

### 480p UI observations and overlay assets

These panels have about half the resolution of tg5040 (1280×720 / 1024×768), and
NextUI had not rendered at 480p for about 2 years. Initial testing on RG40XXV and
RG34XXSP found no widespread scaling problems. The 720×480 checks included the
RetroAchievements keyboard and screenshots. Local observations also cover 640×480
and rotated 480×640, and a community tester reported normal general UI scaling on
the 720×720 RGCubeXX. The test report keeps the maintained coverage record.

**Overlay assets matched to each panel** are a separate content question. The shared
release tree at `skeleton/BASE/Overlays` ships empty `Overlays/<system>/` directories
and two GBA PNGs at **1024×768**, which is the TrimUI Brick's size. It has no assets for H700's three logical
rendering resolutions: 640×480 (including the driver-rotated RG28XX), 720×480, and
720×720. The overlay GLES path itself runs on Mali. The Input tester adapts to the
device. Display controls that have no effect are hidden, and Fn-switch settings are
disabled on H700.

## RG28XX rotation decision (2026-07-12)

Hardware testing answered both open questions. The results removed the need for
one of the two planned rotation layers:

1. **SDL level (the only layer).** When `DEVICE=rg28xx`, launch.sh exports
   `SDL_ROTATION=1`, which the malifbdev-rot driver uses. It **does** cover the GL
   context path. The driver rotates the entire 640×480 landscape frame onto the
   portrait panel when it displays the frame. Apps use a plain 640×480 landscape
   coordinate space, and no NextUI code needs to know that the panel is rotated.
2. **GL rotation was removed.** At first, `platform.c` also set `should_rotate` for
   the RG28XX. That flag made `setRectToAspectRatio()` in `generic_video.c` swap the
   width and height of the destination rectangle, which rotated the image a second
   time. The UI path does not use that function, so menus looked fine, but minarch
   scaling broke. Aspect mode produced a rectangle too small on both axes (480×360
   inside 640×480). Fullscreen mode stretched into a 480×640 rectangle that filled
   only the left 75% of the screen and clipped the bottom. Removing the flag fixed
   both modes, and the user verified this on hardware (`d738014`). A NOTE in
   `PLAT_initPlatform` explains why `should_rotate` must stay 0. The flag was
   originally minarch's content-rotation hook for TATE (vertical arcade) games, a
   feature that has since been removed. It was never a panel-orientation flag, and
   h700 is the only platform that ever set it.

This affects the Bootlogo pak. The bootloader draws `bootlogo.bmp` in the panel's
native, unrotated orientation, so the 480×640 presets are stored rotated 90°
counterclockwise in the file. On the RG28XX, the pak now rotates previews 90°
clockwise, so the carousel shows what the panel will actually display at boot. Since
`h700-rc9`, `bootlogo.c` does this when `DEVICE=rg28xx`; through `h700-gm` the switch
was `BOOTLOGO_PREVIEW_ROTATE_CW` in `platform.h`.
Applying a logo already worked. The user verified that an applied logo appears
upright at power-on.

## HDMI output switching

HDMI is plug and play. When a cable is connected or disconnected, the running app
quits through the existing `GFX_hdmiChanged()` code (inline in nextui, `hdmimon()`
in minarch, and the settings main loop), and the relauncher restarts it.
The output is set to match the cable state *before* SDL video starts, so booting with
the cable attached works the same way without extra work. Since `h700-rc9`
(`0ce6c157`), shared `GFX_init` reads `GetHDMI()` into `hdmi_active`, calls
`PLAT_initPlatform()`, and then calls `SetHDMI()`. Through `h700-gm`,
`PLAT_initPlatform()` did this itself.

- `GetHDMI()` detects hotplug by probing `/sys/class/extcon/hdmi/state`,
  `cable.0/state`, and `cable.1/state`. Verified on hardware: `cable.0/state` holds
  a bare 0 or 1. The top-level `state` file holds `HDMI=n` text, which `getInt`
  parses as 0, so a cable-state file is the check that works.
- `SetHDMI()` in libmsettings now runs the old port's proven sequence in C. It blanks
  fb0, zeroes the framebuffer, and writes `disp0/switch` to
  `/sys/kernel/debug/dispdbg` with param `"4 10 0 0 0x4 0x101 0 0 0 8"` (HDMI type 4,
  mode 10, which is a **1080p60 signal**). It then calls `FBIOPUT_VSCREENINFO` to set
  the framebuffer to **1280×720**, 32bpp, double-buffered, and unblanks. The display
  engine (DE) scales the 720p framebuffer to the 1080p signal in hardware. On unplug,
  it reverses this with param `"1 0"` (LCD) and the panel's native framebuffer size.
  Note that the RG28XX is portrait (480×640). The function is safe to repeat. It
  reads the live output type from `/sys/class/disp/disp/attr/sys` and does nothing
  when the output is already correct. `dispdbg` is present on RG40XXV (kernel
  4.9.170, verified).
- The mali SDL window system stores fb0's geometry at video init, so the restarted
  app automatically gets a 1280×720 EGL surface. `hdmi_active`, latched in
  `GFX_init` (in `PLAT_initPlatform` through `h700-gm`), sets `FIXED_WIDTH/HEIGHT` to 1280×720 and `MAIN_ROW_COUNT` to
  10, which is tg5050's proven 720p layout at scale 2. minarch rescales games through
  its runtime `DEVICE_WIDTH` latch. `HAS_HDMI` and `HDMI_*` are defined, which also
  turns on guards that were previously unused (the SCALE_CROPPED downgrade and the
  power-off screen dimensions).
- On the RG28XX, `PLAT_initPlatform` overrides `SDL_ROTATION` to 0 while HDMI is
  active, because the framebuffer is landscape then. It goes back to 1 on the panel.
- For audio, `SetHDMI` routes ALSA `default` to card `ahubhdmi` (card 2, verified on
  RG40XXV) through `$USERDATA_PATH/.asoundrc`. A marker line (`# nextui-hdmi`)
  protects that file, so audiomon's Bluetooth/USB routing always wins, and we never
  overwrite a file we did not write.
- **Layer geometry bug.** This was the hard part of HDMI support. Testing found it,
  and tests on RG40XXV validated the cause and all of the fixes below. This BSP's
  fbdev code has **no `fb_set_par` hook**, so `FBIOPUT_VSCREENINFO` only records the
  new variable screen info (the var). On each flip, `sunxi_fb_pan_display` rebuilds
  only the layer *crop* from the var. It never rebuilds `fb.size` or `screen_win`.
  Only the boot-time framebuffer request and the device-attach code write the scanout
  layer's buffer size and output window, and the device-attach code *restores the
  previous mode's layer config in the background*. As a result, the layer is out of
  date after a switch. After unplugging, the panel is backlit but blank, because the
  crop is larger than the smaller framebuffer and the DE rejects every pan. After
  plugging in during a game, the picture shifts and slows down, because the old
  640-wide buffer size sits under a 1280-wide crop and causes DE errors on every
  frame. `SetHDMI()` fixes this in three steps:
  1. `waitForOutput()` waits for the output switch. The dispdbg switch runs in the
     background and takes about 700 ms for LCD panel init (dmesg then shows
     "attached ok"). This step polls `attr/sys` until it shows the target output, and
     only then changes the framebuffer.
  2. `commitLayerGeometry()` reads, modifies, and writes the fb0 layer config through
     `/dev/disp` (`DISP_LAYER_GET_CONFIG`/`SET_CONFIG`, 0x48/0x47, channel 1 layer 0;
     the structs are in `libmsettings/sunxi_display2_min.h`). It sets the correct
     buffer size, crop, and screen window. It then **reads the config back to check
     it, and retries until the config stays**, because the commit and the attach
     code's restore can overwrite each other and the last write wins. It commits
     again after unblanking. From then on, the blob's pans keep the crop in sync by
     copying the committed config.
  3. **Reset the pan origin to page 0.** The `xoffset` and `yoffset` fields of
     `fb_var_screeninfo` survive a `FBIOPUT_VSCREENINFO` resize. After the 640×480
     panel, `yoffset` can still be 480, which is not a page boundary in the new
     1280×720×2 buffer. Tests on RG40XXV showed that this locks up the mali fbdev
     window system, and it stops panning. Every frame lands in page 0, while
     `commitLayerGeometry()` has set the scanout crop to page 1, so both the TV and
     the panel go black. `SetHDMI()` clears both offsets and commits `crop.y = 0`,
     and the read-back retry also requires page 0. This stops a late restore by the
     attach code from bringing back the old offset.
- **Hardware evidence (RG40XXV and a TV, 2026-07-16).** All of these worked:
  plugging and unplugging in the launcher and in a game (the game autosaves, then
  resumes), repeated cycles, correct game scaling at 1280×720, and HDMI audio
  routing. An earlier "audio stutter on TV" symptom came from the stale-layer DE
  errors, not from GPU load. If a display rejects mode 10, the known one-line
  fallback is mode 5 (720p60). Broader EDID evidence is tracked in 09. Old
  reference: `git show 8cd78866:skeleton/SYSTEM/rg35xxplus/bin/hdmimon.sh`.
- In observed tests, restoring the panel after unplugging takes about 4–5 s. The
  current shared MinArch/NextUI handlers add a 1 s debounce while the cable seats.
  The rest of the time is the output switch and the panel restore.

## DisplayCal implementation and evidence

DisplayCal uses the same `/dev/disp` gamma-LUT ioctls as tg5040 (`0x10b` set,
`0x10c` enable, `0x10d` disable). On RG40XXV, the RGB gain sliders visibly change
the image, the values persist, and they **survive sleep and game launch**, because
syncsettings.elf reapplies the LUT after resume (06). `settings.cpp` gained the
Anbernic vendor and the RG XX models. H700 enables the color temperature,
DisplayCal, WiFi, and Bluetooth settings. The FN/mute-toggle menu remains disabled.

**Reboot persistence (fixed 2026-07-09).** `InitSettings()` used to call
`applyDisplayCalDefaultsForDevice()` every time *after* loading the saved
`msettings.bin`. This reset the white point and RGB gains to off/100/100/100 on
every boot and on every client attach. The fix made only the shm host set DisplayCal
defaults, and only when the file was missing or predated settings version 11. Tests
on RG40XXV confirmed that patched values survive reboot. tg5040 has the same bug, hidden by its
calibrated presets. It is flagged as a separate task.

In `h700-rc9`, commit `c747be8f` restarted the H700 settings file at version 1 without
the inherited TrimUI formats. `InitSettings()` puts the per-device DisplayCal defaults
into the default record, and the shm host then loads `msettings.bin` over it. A file
that is incomplete or has an unknown version is ignored, so the device defaults apply.

**Per-model default presets (partly calibrated).** `displaycal.h` has a preset for
each H700 `DEVICE`: RG28XX, RG34XX, RG34XXSP, RGSP, RG35XXPlus (shared by Plus and
2024, which both report `RG35xx`), RG35XXH, RG35XXSP, RG35XXPRO, RG40XXH, RG40XXV, and
RGCubeXX. These are calibrated and enabled in the merged code:

| Model | Enabled | R / G / B |
|---|---|---|
| RG28XX | yes | 100 / 92 / 65 |
| RG34XXSP | yes | 100 / 83 / 86 |
| RG SP | yes | 100 / 68 / 61 |
| RG40XXV | yes | 91 / 100 / 63 |

The remaining models stay disabled, with neutral 100/100/100, until they are
measured. The RG SP has its own preset instead of sharing the RG34XXSP's, so
calibrating one panel cannot silently change the other. Both h700 libmsettings and
the settings app's reset-to-defaults select presets by exact `DEVICE` token from
`h700-device.sh`, for example `rg28xx`, `rg34xxsp`, `rgsp`, `rg40xxv`, `rgcubexx`,
and `rg35xxplus` (for Plus/2024). To calibrate another panel, change only the
numbers in `displaycal.h`. Default brightness on h700 is 4. The tg5040 Brick keeps 2.

The maintainer's pvaibhav/NextUI fork later replaced the on/off white-point toggle
with 1D LUT colour correction in `79bab02b`, merged into the fork in `88bc13e9`.
This is a fork-only feature, absent from official NextUI 6.15. It has Off, On and
Custom modes. On loads bundled `.cube` files for RG40XXV, RG SP and RG34XXSP and
falls back to the gains above for other models. Only Custom uses the RGB sliders.
That change moved the H700 settings file to version 2.

**What actually works on RG XX panels.** LCD backlight brightness, color
temperature, white-point correction (displaycal), and RGB tuning work. The
`enhance_*` display controls (contrast, saturation, and exposure) **do nothing on RG
XX**. Their sysfs attributes exist (00) but have no visible effect. Since
2026-07-09, H700 hides these controls through the `DeviceInfo` capability gates in
settings.cpp, including the mute-toggle variants. This was visually verified on
RG40XXV. Through `h700-gm`, libmsettings still wrote the `enhance_*` attributes and
syncsettings "restored" them on resume, with no visible result. Since `h700-rc9`
(`317db908`), `SetRawContrast`, `SetRawSaturation` and `SetRawExposure` are empty
functions. The shared API keeps the symbols, and the commit leaves room for a later
LUT-based version.

## Incident: alpha/tinted-bitmap blits (libpng, not blending)

During initial testing, we blamed graphical glitches on main's alpha-blending work.
A compatibility experiment (`GFX_needsBitmapBlendCompat()`, gated in shared
`api.c`) was committed and then reverted 16 minutes later, and the branch stayed on
the graphics stack from before the alpha work. **The actual cause was the missing
64-bit `libpng12` bundle.** SDL2_image loads libpng with dlopen, and the stock OS
only has a 32-bit copy. The dlopen failed silently and corrupted image loading
(fixed in `510d3bb1`; see pitfall #2 in 01). The alpha-blending code on main was
never at fault.

As a result, the h700 branch was **rebased onto main with the alpha-blending work
included** (done 2026-07-09). The reverted experiment left zero net change in
`workspace/all/`, so the rebase was clean in that area. Game-switcher and box-art
checks at 720×480 and RG34XXSP screenshots supported the conclusion. The testing
report keeps the coverage details. Overlay assets matched to each panel are still
limited to the Brick-sized GBA ones.

## Incident: Bootlogo preset previews (2026-07-13)

To check the RG34XXSP "no visible presets" issue, we ran the pak remotely over SSH
on the SP with the current branch build. All 23 `720x480/` presets loaded, and a
framebuffer capture showed that the carousel rendered correctly. The user also
confirmed this. The failing binary was the alpha1.1-era `bootlogo.elf`, built from a
working tree before its changes were committed. Its exact defect was never found,
because the current source no longer reproduces it.

To make these failures easier to diagnose, `bootlogo.c` now logs the preset search
path, each file's `IMG_Load` failures, and the final count to the pak's `log.txt`.
If nothing loads, it shows the searched path on screen. It also blocks scrolling and
applying when the preset list is empty, because apply used to dereference a NULL
array. RG28XX previews are rotated to boot orientation (see the rotation section
above). Community feedback covers the 720×720 scaling path, and the testing report
keeps the current cube coverage details.

## Boot splash decision

This changed from the plan. Instead of raw-BMP assets for each panel written with
`dd`, the shim ships `fbsplash`, an fb0 text renderer with no dependencies (02).
After installation, the SDL-based `show2.elf` handles the rich splash and progress
screens, as on other platforms. There are no per-resolution splash assets to
maintain.
