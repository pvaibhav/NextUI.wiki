<a id="08--testing-status"></a>

# 08. Testing status

This is the main H700 test report. It records each test, its
result, and the device used. It does not decide whether a test blocks Alpha, Beta, RC, or Release. Those requirements are in
[09-roadmap](H700-port-09-Roadmap). Test details for each core are in
[10-core-game-matrix](H700-port-10-Core-game-matrix).

<a id="record-scope"></a>

**Scope of this record.** H700 support is now part of official NextUI, from v6.15.0.
It was merged as [LoveRetro/NextUI#807](https://github.com/LoveRetro/NextUI/pull/807)
on 2026-10-02 UTC, with commit `fb6a4113`. This page is the port's pre-merge test record, kept
as history. It is not a test report for official NextUI releases.

- Most results were recorded through 2026-08-09 on the fork's builds: Alpha,
  `h700-beta1`, then `h700-rc1` through `h700-rc8`. `h700-rc8` was chosen then as the
  golden master. It was rebuilt on the NextUI v6.14.0 commit, without a later
  RetroAchievements change that broke achievements (see [09](H700-port-09-Roadmap#current-position)).
- INPUT-07 was added on 2026-09-27 for `h700-rc11`.
- The later tags `h700-gm` (2026-08-15) and `h700-rc9` through `h700-rc11`
  (2026-09-07 to 2026-09-27), and the merged code, changed behavior that some rows
  describe. Notes on those rows say what changed. No row was re-run for those builds
  unless it says so, and no row here is a result for official v6.15.0.

## Status and evidence rules

| Status | Meaning |
|---|---|
| ✅ Pass | The test passed |
| ⚠️ Partial | Useful behavior passed, but there is a known issue or testing is incomplete |
| ⬜ Not run | No finished test result is recorded yet |
| ➖ Not applicable | The behavior is unsupported, or the design guarantees it without a runtime test |
| ❌ Fail | The test failed |

The H700 devices share one platform implementation, SoC, stock-OS integration, and
core runtime. A passing shared-runtime test on one representative H700 device
counts for the whole family. Repeat it on another model only when its panel geometry/rotation,
lid, controls, connectors, firmware, or model-specific code differs. Also repeat it when evidence
suggests a regression (a bug caused by a change) on a specific model. The device column identifies where the test ran. It does not limit support.

<a id="test-fleet"></a>

## Test devices

| Device | Evidence | Hardware coverage |
|---|---|---|
| RG40XXV | Checked live | 640×480, one stick, HDMI, Bluetooth audio; family baseline |
| RG34XXSP | User-tested | 720×480, dual sticks, clamshell lid |
| RG28XX | User-tested | 480×640 portrait panel and rotation |
| RGcubexx | Community-tested | 720×720 general UI scaling only |
| RG SP | Checked live (INPUT-07 only, `h700-rc11`) | 720×480, no sticks; SDL built-in pad layout only |
| TrimUI Brick TG5040 | Checked live | Reference for checking shared code for bugs caused by changes |

## Build and binary compatibility

| ID | Test | Status | Evidence/device | Result and notes |
|---|---|---|---|---|
| BUILD-01 | H700 staging build using CI steps (`make setup`, then `make h700`) | ✅ | CI/release build | H700 binaries, tools, cores, libraries, boot shim, and installer assets are staged successfully |
| BUILD-02 | Full tg5040 build to check shared-code changes for new bugs | ✅ | TrimUI Brick / shared `h700-rc8` artifact | The same candidate runs on tg5040. Users report LedControl settings do not stick on TrimUI in this version ([#23](https://github.com/pvaibhav/NextUI/issues/23)). The H700 LED path is separate (LED-01…). Track this as a tg5040 bug caused by a change, not an H700 build failure. |
| BUILD-03 | Jammy `settings.elf` runtime linkage check | ✅ | Automated container check | The H700 library path works, and the required gio/glib libraries are linked. |
| BUILD-04 | Bundled curl static linkage and HTTPS | ✅ | arm64 Jammy container | Pinned musl curl 8.21.0 + OpenSSL 3.5.7 has no dynamic section; DNS and TLS reach the RetroAchievements API using the bundled CA file (HTTP 422 is the expected unauthenticated response) |

For BUILD-02, `h700-rc9` includes `62726c16`, which stops Brick and Brick Pro saving LED settings to the Smart Pro file. That commit does not cite #23, and no re-test is recorded.

For BUILD-03, `h700-rc9` (`08d11894`) removed `check-settings-ldd.sh` from CI after upstream review. Later builds therefore have no automated result for this row.

## Boot, install, and launcher

| ID | Test | Status | Evidence/device | Result and notes |
|---|---|---|---|---|
| BOOT-01 | Cold boot to NextUI and at least 10 reboots | ✅ | RG40XXV | Stable boot with reasonable startup time |
| BOOT-02 | Stock-card hijack with the required **old style** theme | ✅ | RG40XXV/RG34XXSP | `/mnt/mmc/dmenu.bin` launches NextUI from TF2 |
| BOOT-03 | Limit on repeated launcher crashes | ➖ | Design / accepted | In `h700-rc8`, the code stopped restarting the launcher after five crashes, then powered off. Deliberately causing this in an end-to-end test was not required for release of `h700-rc8`. |
| BOOT-04 | Remove `dmenu.bin` to restore stock boot | ➖ | Design inspection | Stock `dmenu_ln` cannot launch NextUI when the single hijack file is missing. There is no separate uninstall process |
| BOOT-05 | Stock **MU style** theme behavior | ✅ | On-device observation | MU style bypasses `/mnt/mmc/dmenu.bin` and boots the stock/MU frontend; NextUI cannot show a warning in the shim |

For BOOT-03, `h700-rc9` (`c0456496`) removed the limit, so later builds keep restarting `nextui.elf` (02).

## Display and user interface

| ID | Test | Status | Evidence/device | Result and notes |
|---|---|---|---|---|
| DISP-01 | Launcher, settings, keyboard, and in-game UI rendering | ✅ | RG40XXV, RG34XXSP, RG28XX | Clean rendering at 640×480, 720×480, and rotated 480×640 |
| DISP-02 | Brightness 0–10 and color-temperature behavior/persistence | ✅ | RG40XXV | Controls work and keep their settings. The fresh default brightness is 4 |
| DISP-03 | DisplayCal RGB gains, persistence, sleep, and game launch | ✅ | RG40XXV, RG34XXSP | Gains work and keep their settings after reboot, sleep, and game launch |
| DISP-04 | Nonworking enhance controls and Fn-switch settings hidden | ✅ | RG40XXV/code inspection | Contrast/saturation/exposure controls and the Fn switch are hidden when unsupported. RG XX has no Fn switch |
| DISP-05 | Shaders, overlay pipeline, and effects on Mali-G31 | ✅ | RG40XXV | All shipped GLSL paths were tested. This tests the pipeline, not overlay content sized for each panel |
| DISP-06 | Box art, game switcher, and alpha-blended assets | ✅ | RG34XXSP | Clean at 720×480 after the 64-bit libpng fix |
| DISP-07 | Screenshots | ✅ | RG34XXSP | Capture succeeds at 720×480 |
| DISP-08 | HDMI video hotplug and scaling | ✅ | RG40XXV + TV | Menu and game output, plug/unplug in both directions, repeated cycles, autosave/resume, and 1280×720 framebuffer scaling pass |

## Input and controllers

| ID | Test | Status | Evidence/device | Result and notes |
|---|---|---|---|---|
| INPUT-01 | Local controls in launcher, games, and menus | ✅ | RG40XXV, RG34XXSP, RG28XX | Raw evdev input path works across tested models |
| INPUT-02 | MENU short tap versus hold | ✅ | RG34XXSP | Short tap opens shortcuts; hold changes brightness despite the firmware compound event |
| INPUT-03 | Per-device stick layout, analog movement, and L3/R3 | ✅ | RG40XXV, RG34XXSP | The Input pak correctly shows the RG40XXV left stick and the RG34XXSP left/right sticks, including movement and their L3/R3 clicks |
| INPUT-04 | Rumble | ✅ | RG40XXV | `moto` on/off path works |
| INPUT-05 | Bluetooth controller discovery, pairing, and attachment | ✅ | RG40XXV + DualSense | Discovers, pairs, trusts, connects, and provides an SDL joystick plus evdev. Five restart cycles created no duplicate daemon/attach processes |
| INPUT-06 | Bluetooth controller button mapping | ⚠️ | DualSense/shared tg50x0 path | Attachment works, but raw button indices differ by controller and are not made consistent across platforms |
| INPUT-07 | Built-in pad in third-party SDL apps with a fixed layout, tagged GUID, and built-in GameController mapping | ⚠️ | RG SP (live + uinput clone with ±4096 sticks) | 15 buttons, 6 axes, and 1 hat on GUID `…00016e01` with the built-in mapping. Every code reaches its table index. ESC and the MENU-tap `KEY_GOTO` pulse are dropped. L2/R2 range from −32768 to 32767, or 0 to 32767 through GameController, and rest at 0. `SDL_JOYSTICK_H700_FIXED_LAYOUT=0` restores the old layout, an `SDL_GAMECONTROLLERCONFIG` entry on the tagged GUID overrides the mapping, and state resyncs after `SYN_DROPPED`. Still to test: physical sticks on a stick model, plus Files and Bluetooth regression with a full build |

## Audio

| ID | Test | Status | Evidence/device | Result and notes |
|---|---|---|---|---|
| AUDIO-01 | Internal volume UI, mute, and levels from 0–100% | ✅ | RG40XXV, RG34XXSP | Audible levels and reversed `digital volume` scale behave correctly |
| AUDIO-02 | Game audio and underruns | ✅ | RG40XXV, tested RG34XXSP games | GBA/SNES and broader gameplay have clean audio with no observed underruns |
| AUDIO-03 | Headphone insertion and speaker routing | ✅ | RG34XXSP | Hardware auto-mutes the speaker and routes to headphones; NextUI does not show a separate HP icon/volume |
| AUDIO-04 | Bluetooth A2DP pairing and playback | ✅ | RG40XXV + AirPods 4 ANC | Pairing is saved. Manual Connect plays audible SBC audio. Putting AirPods back in the case restores the internal speaker. AirPods may auto-connect to nearby iPhone/Mac devices first. One report concerns automatic re-pairing after sleep. This is not supported or expected to work. The report awaits review ([#20](https://github.com/pvaibhav/NextUI/issues/20)) |
| AUDIO-05 | HDMI audio routing and restoration | ✅ | RG40XXV + TV | HDMI route is audible; unplug restores the panel/internal route |

## Network and online features

| ID | Test | Status | Evidence/device | Result and notes |
|---|---|---|---|---|
| NET-01 | WiFi scan, connect, and forget | ✅ | RG40XXV | NextUI-owned wpa_supplicant path works |
| NET-02 | WiFi after sleep and NTP synchronization | ✅ | RG40XXV | The network works again after sleep, and the system time syncs |
| NET-03 | RetroAchievements login and unlock | ✅ | RG34XXSP | Entering credentials with the on-screen keyboard and unlocking an achievement both work |
| NET-04 | Pak Store install | ➖ | Scope | Not tested for the H700 port |
| NET-05 | OTA update flow | ➖ | Scope | Not tested for the H700 port |

## Power, sleep, and battery

| ID | Test | Status | Evidence/device | Result and notes |
|---|---|---|---|---|
| POWER-01 | Manual/automatic deep sleep and wake | ✅ | RG40XXV, RG34XXSP | Repeated sleep/wake, in-game resume, and wake without the former ALSA delay pass |
| POWER-02 | Fast resume and power-off auto-resume | ✅ | RG40XXV, RG34XXSP | Resume returns to the running game as designed |
| POWER-03 | RG34XXSP lid close/open | ✅ | RG34XXSP | Closing the lid puts the device to sleep. Opening it wakes the device. POWER may wake it from light sleep with the lid closed. After waking from deep sleep, it goes back to sleep while the lid stays closed |
| POWER-04 | Charging indication and sleep while charging | ✅ | RG34XXSP | The indicator works. Shared product behavior allows light/screen-off sleep and prevents deep sleep while charging. This was tested with the rc8 rule, USB `online` alone. |
| POWER-05 | Battery percentage versus stock | ✅ | RG34XXSP | The percentage after a fresh boot matches stock. After long sleep, the top-bar icon and Battery pak briefly showed different values |
| POWER-06 | Overnight suspend drain versus stock | ✅ | RG34XXSP | Sleep-drain work completed and verified against stock OS |

For POWER-04, `h700-rc9` (`7e641b76`) also requires a positive `time_to_full_now`. This has not been re-tested. See 06.

## Games and performance

See [10-core-game-matrix](H700-port-10-Core-game-matrix) for the record for each game.

| ID | Test | Status | Evidence/device | Result and notes |
|---|---|---|---|---|
| GAME-01 | Browse, launch, play, menu, save/load, and clean exit | ✅ | RG40XXV, RG34XXSP | The main system pak/core flow works from start to finish |
| GAME-02 | GB/GBC/GBA/FC/SFC basic gameplay tests | ✅ | RG34XXSP | Tested games launch and play correctly |
| GAME-03 | MD/PicoDrive launch, gameplay, and Auto CPU | ✅ | RG34XXSP | The earlier slowdown near 480 MHz is fixed |
| GAME-04 | PS1/PCSX-ReARMed launch and performance | ✅ | RG40XXV, RG34XXSP | A clean core rebuild fixed the outdated/corrupted packaged build |
| GAME-05 | FBNeo with a valid BIOS and without the required BIOS | ⚠️ | RG34XXSP | With the required BIOS, launch/play work. Without BIOS, the upstream core stops checking frontend input. MinArch cannot open the menu or exit |
| GAME-06 | Remaining EXTRAS basic core tests | ⚠️ | RG34XXSP (maintainer) | Tested and passed by the maintainer: A2600, mGBA, SMS, and Pico-8 (Fake-08). The other less common systems in [10](H700-port-10-Core-game-matrix) are untested by the maintainer; other users may have tested them. There are no specific bug reports so far. Testing is known to be incomplete. This does not block the merge |
| PERF-01 | GBA/SNES full speed with vsync | ✅ | RG40XXV, tested RG34XXSP games | Full speed with no observed audio underruns |
| PERF-02 | Frame pacing, tearing, and input latency | ✅ | RG40XXV | No visible issue during gameplay. This result comes from observation, not measurements |
| PERF-03 | Manual CPU governor changes during play | ✅ | RG34XXSP | Powersave/performance changes do not stutter audio |
| PERF-04 | Automatic governor load/frequency selection | ✅ | RG34XXSP | The MD Auto CPU slowdown caused by a change is fixed |
| PERF-05 | Auto governor full-range scaling | ✅ | Representative H700 device | With Auto selected, `scaling_max_freq` reaches the highest listed frequency (~1.5 GHz) and schedutil scales under load; no new performance, heat, or audio problems caused by changes were seen |

## Applications and device-specific hardware

| ID | Test | Status | Evidence/device | Result and notes |
|---|---|---|---|---|
| APP-01 | Files/NextCommander input, scaling, and first frame | ✅ | RG40XXV, RG34XXSP | Works at PPU 2 |
| APP-02 | Recently Played and game switcher | ✅ | RG40XXV, RG34XXSP | Both flows work. Images render correctly |
| DEV-01 | RG40XXV 640×480/single-stick baseline | ✅ | RG40XXV | UI, input, game runtime, HDMI, and Bluetooth paths pass |
| DEV-02 | RG34XXSP 720×480/lid/dual-stick differences | ✅ | RG34XXSP | UI scaling, lid, controls, apps, and games pass |
| DEV-03 | RG28XX 480×640 rotation differences | ✅ | RG28XX | UI, game Aspect/Fullscreen scaling, bootlogo apply, and rotated preview pass |
| DEV-04 | RGcubexx 720×720 differences | ✅ | Community / user confirmation | General UI scaling passes. [#18](https://github.com/pvaibhav/NextUI/issues/18) under-fill fixed (`MAIN_ROW_COUNT` 10 on cube/HDMI); user confirmed the 10-row layout on cube hardware |
| DEV-05 | Bootlogo 640×480 apply/backup | ✅ | RG40XXV | Carousel, apply, backup, and original entry pass; restore uses the same code as apply |
| DEV-06 | Bootlogo 720×480 preview/apply/backup/restore | ✅ | RG34XXSP | All 23 presets render. The first backup and restore work |
| DEV-07 | Bootlogo 480×640 apply and preview orientation | ✅ | RG28XX | Applied logo and rotated previews are upright |

## Recovery and robustness

| ID | Test | Status | Evidence/device | Result and notes |
|---|---|---|---|---|
| ROBUST-01 | Stock `launcher.sh stop` SIGUSR1 does not terminate the NextUI boot shim | ➖ | Design / accepted | Shim uses `trap '' USR1`; not tested end to end and not required for Release of `h700-rc8` |
| ROBUST-02 | Dirty FAT card recovery via `fsck.fat -a` | ➖ | Design / accepted | Boot `fsck.fat -a` / repair path exists; not deliberately triggered end to end and not required for Release of `h700-rc8` |

## Capability boundaries

| ID | Test | Status | Evidence/device | Result and notes |
|---|---|---|---|---|
| CAP-01 | FN1/FN2/HOME assignable pak actions | ➖ | RG XX hardware/platform API | RG XX devices have no dedicated buttons; Settings hides the assignment UI |
| CAP-02 | Keep awake over USB data connection | ➖ | H700 platform API | In `h700-rc8`, `PLAT_isUSBConnected()` was a stub; charging-state power behavior is covered by POWER-04. |
| LED-01 | RGB LEDs driven over the UART5 MCU | ✅ | RG40XXV | Tested from start to finish: raw frames light the left stick ring, and NextUI drives it with the `0x440044` default set after update. The second bank controls nothing on the V. This confirms `dev_num_leds = 1`. `/dev/ttyS5` is free (console and getty are on `ttyS0`) |
| LED-02 | Colour, brightness, all four effects | ✅ | RG40XXV | User-verified in LedControl |
| LED-03 | Ambient Mode narrowed to Off/On | ✅ | RG40XXV | User-verified |
| LED-04 | LedControl on a model without RGB | ✅ | RG34XXSP, RG28XX | Shows the "no RGB lights" screen, exits on B, and does not open `/dev/ttyS5` |
| LED-05 | Speed control | ✅ | RG40XXV | Rainbow/Rainbow Multi take a continuous 0-255 speed byte and vary smoothly across the whole 0-4900 range. Breathe has only the three firmware rates (modes 2/3/4), so its Speed row divides the range into thirds, one for each rate. This is a known cosmetic quirk, not a defect |
| LED-06 | tg5040 regression after `PLAT_getNumLeds` | ✅ | TrimUI Brick | Per-LED mapping is still correct. Each LED responded to its own mode change. In this path, a wrong count would write brightness 0 to the global `max_scale` and turn off every LED |
| LED-07 | Ambient Mode UI when lights ≤2 / 0 | ✅ | RG40XXV, RG34XXSP | Ambient Mode appears on RG40XXV (≤2 lights, Off/On). Hidden on RG34XXSP (0 lights / no RGB) |
| LED-01b | Two-bank models, bank order | ⚠️ | External users (RG40XX H / RG CubeXX class) | Only the right LED responds; the left cannot be changed. Likely caused by bank-order / `H700_LED_RIGHT_FIRST` mapping. Single-bank RG40XXV path (LED-01) remains Pass. Accepted known bug for the merge PR. The maintainer has no dual-bank device. At the time, upstream had to decide whether to merge with the bug or wait for a fix. |

For CAP-02, `h700-rc9` (`53f704cb`) implemented USB-host detection and shows the Settings toggle on H700. No test of it is recorded here, so this row stays ➖ for rc8 and has no result for later builds.

For LED-01b, `h700-rc9` (`16663cfc`) changed how each bank's colour and brightness are sent and removed the `H700_LED_RIGHT_FIRST` switch. The frame now always sends the right bank first. No dual-bank re-test is recorded.

<a id="test-execution-protocol"></a>

## Run the tests

- Candidate builds must record BUILD-01, BUILD-02, BUILD-03, and BUILD-04 against
  the actual build being promoted. This was the rule for the fork's RC builds.
  `h700-rc9` removed BUILD-03's automated script. Run the `ldd` check
  by hand, as described in 01.
- Changes under `workspace/all/` require both H700 and tg5040 builds.
- A new device needs a short shared-runtime check and tests for its hardware/model
  differences. Repeat the full matrix only if there is a specific risk.
- Re-run stock integration probes after an Anbernic firmware update because boot,
  model detection, WiFi, Bluetooth, and sysfs paths depend on firmware.
- When shared code adds a button or `PLAT_*` API, check all platform definitions and
  run a full build; single-pak builds can miss translation units.
