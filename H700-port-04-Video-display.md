# 04 — Video, Display, Rotation, HDMI, DisplayCal

This chapter records the H700 display stack, the reasons for it, and the
hardware tests that support those decisions. The current test results and
per-device coverage are in [08 — Testing status](H700-port-08-Testing-status); release
criteria and deferred work are in [09 — Roadmap](H700-port-09-Roadmap).

## Rendering architecture

NextUI renders through `workspace/all/common/generic_video.c`: SDL2 window →
`SDL_GL_CreateContext` → GLES 3 shader pipeline → `SDL_GL_SwapWindow`. The H700
platform provides SDL2 + a working EGL/GLES stack and gets all features
(shaders, overlays, effects, scrolling text, screenshots) without extra work. **Confirmed on
hardware**: all shipped `.glsl` shaders, overlays, and effects run on the Mali-G31 at
full speed at 640×480.

The stack:
- Kernel 4.9 BSP, no DRM/KMS. Display = Allwinner disp2 (`/dev/disp` + fbdev).
- Mali-G31 MP2, kbase r20p0 + vendor blob (64-bit, ES 3.2, fbdev EGL winsys — 00).
- **Custom SDL2** from `JohnnyonFlame/SDL-malifbdev-rot`, pinned commit
  `d4a7d750…`, built aarch64 in-tree (01), `SDL_VIDEODRIVER=mali` exported by
  launch.sh. SDL 2.28-era — enough for current NextUI; no 2.30 rebase was needed.
- GLES linked directly (`-lGLESv2 -lEGL`), **not** via the SDK's pkg-config (libUMP
  trap, see 01). `generic_video.c` gained hard error checks: SDL init / window /
  renderer / GL-context failures now `exit(1)` instead of continuing. On a device
  with no display fallback, reporting an error and entering the crash-restart loop
  with a retry limit is better than a black screen. The launcher powers off after the crash limit.

## Panel geometry and scaling context

| Device | Panel | FIXED_W×H | Implementation / evidence |
|---|---|---|---|
| RG40XXV | 640×480 4:3 | 640×480 | Native landscape reference panel |
| RG34XXSP | 720×480 3:2 | 720×480 | Broad UI and scaling tests from initial development |
| RG SP | 720×480 3:2 | 720×480 | Same panel as RG34XXSP (`rg34xxsp_v1`, identical DTB timings); based on firmware, never run on hardware |
| RG28XX | 480×640 portrait | 640×480 logical | Driver-level rotation; see the rotation decision below |
| RGcubexx | 720×720 | 720×720 | `panel_w/panel_h` 720×720 (`DEVICE=rgcubexx`); community scaling feedback available |

### 480p UI observations and overlay assets
These panels are ~half the resolution of tg5040 (1280×720 / 1024×768); NextUI hadn't
rendered at 480p for ~2 years. Initial testing on RG40XXV and RG34XXSP found no widespread
scaling problems; the 720×480 checks included the RetroAchievements keyboard and
screenshots. Local observations also cover 640×480 and rotated 480×640; a community
tester reported normal general UI scaling on the 720×720 RGCubeXX. Refer to the test
report for the maintained coverage record.

**Panel-matched overlay assets** are a separate content question. The H700 tree ships
empty `Overlays/<system>/` directories plus two GBA PNGs at **1024×768** (TrimUI
Brick), not assets for H700's three logical rendering resolutions: 640×480 (including
the driver-rotated RG28XX), 720×480, and 720×720. The overlay GLES path itself runs on
Mali. The Input tester adapts to the device. Display controls that have no effect are hidden, and
Fn-switch settings are disabled on H700.

## RG28XX rotation decision (2026-07-12)

Hardware testing answered both open questions. The results removed the need for one of the
two planned layers:

1. **SDL level (the only layer)**: launch.sh exports `SDL_ROTATION=1` when
   `DEVICE=rg28xx`, used by the malifbdev-rot driver. It **does** cover the GL
   context path — the entire 640×480 landscape frame is rotated onto the portrait
   panel when the frame is displayed. The app-side coordinate space is plain 640×480 landscape;
   no NextUI code needs to know the panel is rotated.
2. **GL level — removed.** `platform.c` initially also set `should_rotate` for
   the RG28XX. This fed into `generic_video.c`'s dst-rect w/h swap in
   `setRectToAspectRatio()`. This did cause double-rotation. The UI path
   does not use that function, so menus looked fine. But minarch scaling broke.
   Aspect produced a rect too small for either axis (480×360 inside
   640×480). Fullscreen stretched into a 480×640 rect. It filled only the left
   75% of the screen, and the bottom was clipped. Removing the flag fixed both modes.
   The user verified this on hardware (`d738014`). A NOTE in `PLAT_initPlatform` explains
   why `should_rotate` must stay 0. (The flag was originally minarch's
   TATE/vertical-arcade content-rotation hook. That feature has since been removed.
   It was not a panel-orientation flag. h700 is the only platform that ever set it.)

One consequence for the Bootlogo pak: the bootloader blits `bootlogo.bmp`
in the panel’s native orientation (unrotated), so the 480×640 presets are made 90° CCW in file
space. The pak now rotates previews 90° CW on the RG28XX
(`BOOTLOGO_PREVIEW_ROTATE_CW` in platform.h, default-off for other devices) so the
carousel shows what the panel will actually display at boot; apply itself was
already correct (user-verified: applied logo renders upright at power-on).

## HDMI output switching

Plug-and-play behavior: when a cable is connected or disconnected the running app quits via the
existing `GFX_hdmiChanged()` code (nextui inline, minarch `hdmimon()`, settings
main loop). The relauncher restarts it. `PLAT_initPlatform()` sets the
output to match the cable state *before* SDL video starts. Boot-with-cable works the
same way without extra work.

- `GetHDMI()` probes `/sys/class/extcon/hdmi/state` plus `cable.0/state` and
  `cable.1/state` — hotplug detection (verified: `cable.0/state` is a bare 0/1; the
  top-level `state` file is `HDMI=n` text which `getInt` parses as 0, so a cable-state
  file is the check that works).
- `SetHDMI()` (libmsettings) now performs the proven old-port sequence in C:
  blank fb0 → zero fb → `/sys/kernel/debug/dispdbg` `disp0/switch` with param
  `"4 10 0 0 0x4 0x101 0 0 0 8"` (HDMI type 4, mode 10 = **1080p60 signal**) →
  `FBIOPUT_VSCREENINFO` to **1280×720** 32bpp double-buffered (the DE
  hardware-scales the 720p fb to the 1080p signal) → unblank. Unplug reverses to
  param `"1 0"` (LCD) + panel-native fb dims (RG28XX portrait 480×640!). Safe to repeat:
  it reads the live output type from `/sys/class/disp/disp/attr/sys` and does nothing
  when already correct. `dispdbg` presence verified on RG40XXV (4.9.170).
- The mali SDL winsys stores fb0 geometry at video init, so the restarted app
  automatically gets a 1280×720 EGL surface. `hdmi_active` (latched in
  `PLAT_initPlatform`) drives `FIXED_WIDTH/HEIGHT` → 1280×720, `MAIN_ROW_COUNT` → 10
  (tg5050's proven 720p/scale-2 layout); minarch rescales games via its runtime
  `DEVICE_WIDTH` latch. `HAS_HDMI`/`HDMI_*` are defined, which also activates the
  previously unused guards (SCALE_CROPPED downgrade, power-off screen dims).
- RG28XX: `PLAT_initPlatform` overrides `SDL_ROTATION` to 0 while HDMI is active
  (fb is landscape then); back to 1 on the panel.
- Audio: `SetHDMI` routes ALSA `default` to card `ahubhdmi` (card 2, verified on
  RG40XXV) via `$USERDATA_PATH/.asoundrc`, protected by a marker (`# nextui-hdmi`) so
  audiomon's Bluetooth/USB routing always wins and we never overwrite a file we
  did not write.
- **The hard part (found during testing, all validated on RG40XXV):** this BSP's
  fbdev code has **no `fb_set_par` hook**. `FBIOPUT_VSCREENINFO` only records the var.
  On each flip, `sunxi_fb_pan_display` rebuilds only the layer *crop*
  from the var. It never rebuilds `fb.size`/`screen_win`. Only the boot-time fb request
  and the device-attach code write the scanout layer's buffer size and output window.
  The device-attach code *restores the previous mode's layer config in the background*.
  So the layer is out of date after a switch. After unplug, the panel is blank but
  backlit: the crop exceeds the smaller fb, so DE rejects every pan. After plugging
  in during a game, the picture shifts and slows down. The old 640-wide buffer size
  sits under a 1280-wide crop, causing DE errors on every frame. Two mechanisms fix it in `SetHDMI()`:
  1. `waitForOutput()` — the dispdbg switch runs in the background (~700ms for LCD panel init;
     "attached ok" in dmesg). Poll `attr/sys` until it shows the target output.
     Only then change the fb.
  2. `commitLayerGeometry()` — read, modify, and write the fb0 layer (`/dev/disp`
     `DISP_LAYER_GET_CONFIG`/`SET_CONFIG` 0x48/0x47, channel 1 layer 0, structs
     in `libmsettings/sunxi_display2_min.h`). Set the correct buffer size, crop,
     and screen window. Then **read it back to check it, and retry until it stays**.
     The commit and the attach code's restore can overwrite each other. The last write wins.
     Commit again after unblank.
     The blob's pans then keep the crop in sync by copying the committed config.
  3. **Reset the pan origin to page 0.** `fb_var_screeninfo`'s `xoffset`/`yoffset`
     survive a `FBIOPUT_VSCREENINFO` resize. After using a 640×480 panel, `yoffset`
     can still be 480. That is not a page boundary in the new 1280×720×2 buffer.
     Tests on RG40XXV showed that this locks up the mali fbdev winsys. It stops panning.
     Every frame lands in page 0, while `commitLayerGeometry()` had set the scanout crop to
     page 1. Both TV and panel go black. `SetHDMI()` clears both offsets and
     commits `crop.y = 0`. The read-back retry also requires page 0.
     This prevents a late restore by the attach code from bringing back the old offset.
- **Hardware evidence (RG40XXV + TV, 2026-07-16):** plug/unplug in launcher and
  in-game (autosave →
  auto-resume), repeated cycles, game scaling correct at 1280×720, and HDMI audio
  routing all worked. An earlier
  "audio stutter on TV" symptom was caused by the stale-layer DE errors,
  not GPU load. If a display rejects mode 10, mode 5 = 720p60 is the known one-line
  fallback; broader EDID evidence is tracked in 09. Old reference:
  `git show 8cd78866:skeleton/SYSTEM/rg35xxplus/bin/hdmimon.sh`.
- Observed unplug-to-panel restore is ~4–5s. The current shared MinArch/NextUI
  handlers contribute a 1s cable-seating debounce; the remaining time is the output
  switch and panel restore.

## DisplayCal implementation and evidence

Same `/dev/disp` gamma-LUT ioctls as tg5040 (`0x10b` set / `0x10c` enable / `0x10d`
disable). On RG40XXV: RGB gain sliders visibly change the image, persist, and **survive sleep and
game launch** (syncsettings.elf re-applies the LUT after resume — 06). `settings.cpp`
gained the Anbernic vendor + RG XX models. H700 enables color-temperature,
DisplayCal, WiFi, and Bluetooth settings; the FN/mute-toggle menu remains disabled.

**Reboot persistence — fixed 2026-07-09.** `InitSettings()` used to call
`applyDisplayCalDefaultsForDevice()` every time *after* loading the persisted
`msettings.bin`, resetting white point / RGB gains to off/100/100/100 on every
boot (and every client attach). Now only the shm host sets displaycal defaults, and
only when the file is missing or predates v11. Verified on RG40XXV: patched values
survive reboot. (tg5040 has the same hidden bug, concealed by its calibrated presets —
flagged as a separate task.)

**Per-model default presets — partly calibrated.** `displaycal.h` has a preset per
H700 model (RG28XX, RG34XX, RG34XXSP, RGSP, RG35XX = Plus/H/2024 shared,
RG35XXSP, RG35XXPRO, RG40XXH, RG40XXV, RGCubeXX). Calibrated and enabled today:

| Model | Enabled | R / G / B |
|---|---|---|
| RG28XX | yes | 100 / 92 / 65 |
| RG34XXSP | yes | 100 / 83 / 86 |
| RG SP | yes | 100 / 68 / 61 |
| RG40XXV | yes | 91 / 100 / 63 |

The remaining models stay disabled with neutral 100/100/100 until measured. The
RG SP keeps its own preset rather than sharing the RG34XXSP's, so calibrating one
panel cannot silently change the settings for the other. Selection uses exact `DEVICE` tokens
(from `h700-device.sh`; e.g. `rg28xx`, `rg34xxsp`, `rgsp`, `rg40xxv`, `rgcubexx`,
`rg35xxplus` for Plus/2024) in both h700 libmsettings and the settings app's
reset-to-defaults. Further panel calibration = editing numbers in `displaycal.h`
only. Default brightness on h700 is 4 (tg5040 Brick keeps 2).

**What actually works on RG XX panels:** LCD backlight brightness, color temperature,
white-point correction (displaycal), RGB tuning. The `enhance_*` display controls
(contrast/saturation/exposure) **do nothing on RG XX** — the sysfs attrs exist (00)
yet have no visible effect — so since 2026-07-09 they are hidden on h700 via the
`DeviceInfo` capability gates in settings.cpp (including the mute-toggle variants),
visually verified on RG40XXV.
The libmsettings code remains (harmless no-ops; the shared API keeps the
symbols), and syncsettings still "restores" them on resume. Removing this would only tidy up the code.

## Incident: alpha/tinted-bitmap blits (libpng, not blending)

During initial testing, graphical glitches were blamed on main's alpha-blending work. A
compatibility experiment (`GFX_needsBitmapBlendCompat()` gated in shared `api.c`) was
committed, then reverted 16 minutes later. The branch stayed on the
pre-alpha graphics stack. **The actual cause was the missing 64-bit
`libpng12` bundle**. SDL2_image dlopens libpng. The stock OS only has a 32-bit copy.
The dlopen failed silently and corrupted image loading (fixed in `510d3bb1`, see
pitfall #2 in 01). The alpha-blending code on main was never at fault.

Consequence: the h700 branch was **rebased onto main with the alpha-blending work
included** (done 2026-07-09). `workspace/all/` carried zero net change from the
reverted experiment, so the rebase was clean in that area. Game-switcher and box-art
checks at 720×480 and RG34XXSP screenshots supported the conclusion; retained
coverage details belong in the testing report. Panel-matched overlay assets remain
Brick-sized GBA only.

## Incident: Bootlogo preset previews (2026-07-13)

The RG34XXSP "no visible presets" issue was checked by running the pak remotely over
SSH on the SP with the current branch build. All 23 `720x480/` presets loaded.
A framebuffer capture showed that the carousel rendered correctly. The user also
confirmed this. The failing binary was the alpha1.1-era `bootlogo.elf` (built from a
pre-commit working tree). Its exact defect was never found because current source no longer
reproduces it. To make these failures easier to diagnose, `bootlogo.c` now logs the preset
search path, each file's `IMG_Load` failures, and the final count to the pak's
`log.txt`. If nothing loads, it shows the searched path on screen. It also prevents
scroll/apply when the preset list is empty (apply previously dereferenced a NULL
array). RG28XX previews are rotated to boot orientation (see rotation section
above). Community feedback covers the 720×720 scaling path. The testing report
keeps the current cube coverage details.

## Boot splash decision

Change from the plan: instead of per-panel raw-BMP `dd` assets, the shim ships
`fbsplash` — an fb0 text renderer with no dependencies (02). Post-install, SDL-based
`show2.elf` handles rich splash/progress as on other platforms. No per-resolution
splash assets to maintain.
