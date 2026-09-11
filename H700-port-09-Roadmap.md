# 09 — Release Roadmap and Gates

This document sets the H700 release stages. It says what each stage proves, which tests
are required to move forward, and what can wait or is optional. Test results are not repeated here.
Every test ID links to the main report in
[08-testing-status](H700-port-08-Testing-status). Details for each core are in
[10-core-game-matrix](H700-port-10-Core-game-matrix).

## Current position

Alpha 1–3, Beta (`h700-beta1`), and RC1–RC8 are complete. **`h700-rc8` is the golden
master** about to be opened as the PR for official merge upstream.

RC8 added no features over RC7. It rebuilt the H700 port on
the exact upstream commit used by NextUI **v6.14.0**. It deliberately left out a later
RetroAchievements-related change that stopped many achievements from triggering.
minarch was rebuilt on that base. The H700 platform work otherwise follows the same
development history as RC7.

This document still needs its requirements and evidence checked for the merge PR (open
rows in 08 and any unresolved RC/Release checklist items). Further Alpha/Beta setup work is not part of this document’s remaining work.

## Stage roadmap

The Alpha rows group the completed setup work into clear stages. Use
these definitions when reading older alpha builds and commit notes.

| Stage | Purpose and issue focus | Required test areas | Status / exit |
|---|---|---|---|
| Alpha 1 — platform bring-up | Prove stock-card boot, basic display/input/audio, WiFi, and playable cores on the RG40XXV baseline | [BUILD-01](H700-port-08-Testing-status#build-and-binary-compatibility), [BOOT-01, BOOT-02](H700-port-08-Testing-status#boot-install-and-launcher), [DISP-01](H700-port-08-Testing-status#display-and-user-interface), [INPUT-01](H700-port-08-Testing-status#input-and-controllers), [AUDIO-01, AUDIO-02](H700-port-08-Testing-status#audio), [NET-01](H700-port-08-Testing-status#network-and-online-features), [GAME-01](H700-port-08-Testing-status#games-and-performance) | ✅ Complete |
| Alpha 2 — family expansion | Fix sleep/Files/UI regressions and check actual hardware differences: RG34XXSP panel/lid/sticks, RG28XX rotation, Bootlogo sizes, and shared checks for supported features | [POWER-01, POWER-03](H700-port-08-Testing-status#power-sleep-and-battery), [APP-01](H700-port-08-Testing-status#applications-and-device-specific-hardware), [DISP-02, DISP-03, DISP-04, DISP-05, DISP-06, DISP-07](H700-port-08-Testing-status#display-and-user-interface), [INPUT-02, INPUT-03](H700-port-08-Testing-status#input-and-controllers), [DEV-02, DEV-03, DEV-05, DEV-06, DEV-07](H700-port-08-Testing-status#applications-and-device-specific-hardware) | ✅ Complete |
| Alpha 3 — Beta hardening | Fill feature gaps and clarify unclear policies: HDMI, Bluetooth controller/audio, screenshots, headphone route, MD Auto CPU, PS1 packaging, and basic checks on representative cores | [DISP-08](H700-port-08-Testing-status#display-and-user-interface), [INPUT-05](H700-port-08-Testing-status#input-and-controllers), [AUDIO-03, AUDIO-04, AUDIO-05](H700-port-08-Testing-status#audio), [GAME-03, GAME-04, GAME-06](H700-port-08-Testing-status#games-and-performance), [PERF-04](H700-port-08-Testing-status#games-and-performance) | ✅ Complete; rows with partial status for less common systems are explained below |
| Beta — public validation | Publish the supported H700 family build, collect test results from more devices/firmware, and fix any new critical bug caused by a change | Beta entry gates below | ✅ Complete (`h700-beta1`) |
| RC — release qualification | Freeze the planned work, settle the recovery checks, test the packaged candidate, and accept or fix all Beta findings | RC entry gates below | ✅ Complete through `h700-rc8` (GM) |
| Release — supported baseline | Promote an RC with no open release blocker and with support/known-issue docs that match its behavior | Release gates below | ✅ Release gates satisfied for `h700-rc8`; open the upstream merge PR |

## Beta entry gates

All required rows must pass on the Beta artifact. Evidence from the family is enough
unless the code or hardware differs.

| Gate | Required tests | Current status |
|---|---|---|
| Candidate build checks | [BUILD-01, BUILD-02, BUILD-03, BUILD-04](H700-port-08-Testing-status#build-and-binary-compatibility) | Satisfied on `h700-rc8`; BUILD-02 notes a tg5040 LedControl persistence report ([#23](https://github.com/pvaibhav/NextUI/issues/23)) |
| Boot and shared runtime | [BOOT-01, BOOT-02](H700-port-08-Testing-status#boot-install-and-launcher), [DISP-01](H700-port-08-Testing-status#display-and-user-interface), [INPUT-01](H700-port-08-Testing-status#input-and-controllers), [AUDIO-01, AUDIO-02](H700-port-08-Testing-status#audio), [NET-01](H700-port-08-Testing-status#network-and-online-features), [GAME-01](H700-port-08-Testing-status#games-and-performance) | Satisfied |
| Power and resume | [POWER-01, POWER-02](H700-port-08-Testing-status#power-sleep-and-battery) | Satisfied |
| Hardware differences | [DEV-01, DEV-02, DEV-03, DEV-04](H700-port-08-Testing-status#applications-and-device-specific-hardware) | Satisfied (DEV-04 user-confirmed on cube) |
| HDMI | [DISP-08](H700-port-08-Testing-status#display-and-user-interface), [AUDIO-05](H700-port-08-Testing-status#audio) | Satisfied |
| Bluetooth audio | [AUDIO-04](H700-port-08-Testing-status#audio) | Satisfied |
| Core/performance baseline | [GAME-02, GAME-03, GAME-04](H700-port-08-Testing-status#games-and-performance), [PERF-01, PERF-04](H700-port-08-Testing-status#games-and-performance) | Satisfied |
| Auto CPU full range | [PERF-05](H700-port-08-Testing-status#games-and-performance) | Satisfied |

## Beta planned work

| Work | Priority / target | Completion condition |
|---|---|---|
| ~~Auto governor full-range scaling~~ | Was required for Beta | ✅ [PERF-05](H700-port-08-Testing-status#games-and-performance) passed on hardware |
| Per-model out-of-box defaults | **Post-merge enhancement** (not a `h700-rc8` merge blocker) | Ship tested H700-model profiles for shader choice, emulator/core options, and relevant frontend defaults. Each model should start with sensible settings |

The per-model profiles deliberately give H700 different defaults from NextUI's
otherwise basic cross-platform defaults. Keep the overrides small. Document
and test them so they improve the first run without silently changing other
platforms. They are **not** required to open or merge the upstream PR.

Beta does not require every device or less common core to be tested. A new Beta finding
becomes a Beta blocker only when it causes data loss, prevents boot/gameplay on the
supported baseline, breaks a promised feature, or shows that evidence from one family device
does not apply to the others.

## RC entry gates

| Gate | Exit condition |
|---|---|
| Beta blocker closure | Every critical/high-impact Beta bug caused by a change is fixed, or the affected feature/model is explicitly removed from RC scope |
| Recovery | — | [BOOT-03](H700-port-08-Testing-status#boot-install-and-launcher), [ROBUST-01](H700-port-08-Testing-status#recovery-and-robustness), and [ROBUST-02](H700-port-08-Testing-status#recovery-and-robustness) are accepted as not required (code is present; deliberately triggered E2E tests are not required for `h700-rc8`) |
| Packaged build | [BUILD-01, BUILD-02, BUILD-03, BUILD-04](H700-port-08-Testing-status#build-and-binary-compatibility) pass on the RC artifact |
| Regression smoke | [BOOT-01](H700-port-08-Testing-status#boot-install-and-launcher), [GAME-01, GAME-04](H700-port-08-Testing-status#games-and-performance), [POWER-01, POWER-02](H700-port-08-Testing-status#power-sleep-and-battery), [NET-02](H700-port-08-Testing-status#network-and-online-features), and [AUDIO-02, AUDIO-04](H700-port-08-Testing-status#audio) are rerun on a representative H700 device |
| Hardware-change targeting | Re-run the relevant DEV/INPUT/DISP row only when Beta changes affect that hardware difference |
| Documentation | Install requirements, supported models, and accepted issues below match the RC behavior |

## Release gates

| Gate | Exit condition | Disposition (`h700-rc8`) |
|---|---|---|
| RC soak | No unresolved regression (a bug caused by a change) in boot, suspend/resume, audio-route, save-state, or data-integrity is found during RC use | ✅ Satisfied |
| Final artifact | BUILD-01, BUILD-02, BUILD-03, BUILD-04, and the RC regression smoke pass on the exact release package | ✅ Satisfied on `h700-rc8`. AUDIO-04 remains Pass; one report says automatic BT re-pair does not work after sleep/wake. This behavior is not expected to work and is filed for review ([#20](https://github.com/pvaibhav/NextUI/issues/20)) |
| Known issues | Every accepted partial/failing row is documented with user impact and workaround where one exists | ✅ Documented. Includes accepted known bug [LED-01b](H700-port-08-Testing-status#capability-boundaries) (dual-bank left LED; the maintainer has no test device; upstream decides on the merge). Other non-blockers: INPUT-06, GAME-05, GAME-06, [#20](https://github.com/pvaibhav/NextUI/issues/20), [#23](https://github.com/pvaibhav/NextUI/issues/23) |
| Support boundary | Supported family behavior, hardware-specific exceptions, firmware prerequisites, and out-of-scope features are clearly stated | ✅ Satisfied by the current docs (`README` install/theme notes, accepted non-gates, stretch/out-of-scope, and 08/10 known partials) |
| Rollback | The one-file `dmenu.bin` removal path and old-style-theme prerequisite are present in release instructions | ✅ Satisfied (`skeleton/BASE/README.txt`) |

## Accepted behavior and non-gates

These decisions have been made. They are not unfinished stage work.

| Item | Test evidence | Decision |
|---|---|---|
| AirPods do not always auto-connect | [AUDIO-04](H700-port-08-Testing-status#audio) | AirPods may prefer a nearby paired iPhone/Mac. Saved pairing plus manual Connect is the supported method |
| No automatic BT audio re-pair after sleep/wake | [AUDIO-04](H700-port-08-Testing-status#audio) / [#20](https://github.com/pvaibhav/NextUI/issues/20) | This is not promised or supported. Use manual Connect. Filed for review; not a blocker for `h700-rc8` Release |
| RG34XXSP POWER while lid is closed | [POWER-03](H700-port-08-Testing-status#power-sleep-and-battery) | Light sleep may wake; deep sleep re-sleeps while the lid remains closed |
| Charging permits light sleep only | [POWER-04](H700-port-08-Testing-status#power-sleep-and-battery) | Shared product behavior is accepted |
| FBNeo missing-BIOS hard-lock | [GAME-05](H700-port-08-Testing-status#games-and-performance) | Upstream core bug. Ship as a known issue. Gameplay works with a valid BIOS |
| Basic tests of less common EXTRAS cores incomplete | [GAME-06](H700-port-08-Testing-status#games-and-performance) | Maintainer covered A2600 / mGBA / SMS / Pico-8; the other systems in [10](H700-port-10-Core-game-matrix) remain untested by the maintainer. There are no specific user bug reports. This is known and does not block the merge |
| Two-bank RGB left stick dead | [LED-01b](H700-port-08-Testing-status#capability-boundaries) | **Accepted known bug** for the `h700-rc8` PR: users of dual-bank models report that only the right LED can be changed. Maintainer has no dual-bank test device. Upstream may merge with this open or wait for a fix; it is not silently treated as Pass |
| Clean uninstall exercise | [BOOT-04](H700-port-08-Testing-status#boot-install-and-launcher) | Not a required runtime test; deleting the only hijack file restores stock boot by design |
| Stock MU-style theme | [BOOT-05](H700-port-08-Testing-status#boot-install-and-launcher) | Install prerequisite: use old style. MU style bypasses NextUI before its code runs |
| Full matrix on every H700 model | [Test rules](H700-port-08-Testing-status#status-and-evidence-rules) | Not required unless hardware/firmware differs or evidence suggests the family results do not apply |
| FN1/FN2/HOME and keep-awake-over-USB | [CAP-01, CAP-02](H700-port-08-Testing-status#capability-boundaries) | Unsupported RG XX/Brick-specific capabilities; not release promises |
| Crash-loop cutoff exercise | [BOOT-03](H700-port-08-Testing-status#boot-install-and-launcher) | Guard exists in the launcher; deliberately triggering poweroff after five crashes is not required for Release of `h700-rc8` |
| Stock-launcher SIGUSR1 resilience | [ROBUST-01](H700-port-08-Testing-status#recovery-and-robustness) | Shim ignores USR1 by design; untested end to end and not a Release blocker for `h700-rc8` |
| Dirty-card recovery exercise | [ROBUST-02](H700-port-08-Testing-status#recovery-and-robustness) | Boot fsck/repair path exists; untested end to end and not a Release blocker for `h700-rc8` |

## Deferred from Beta to RC

All recovery checks previously left for later ([BOOT-03](H700-port-08-Testing-status#boot-install-and-launcher),
[ROBUST-01](H700-port-08-Testing-status#recovery-and-robustness),
[ROBUST-02](H700-port-08-Testing-status#recovery-and-robustness)) and the cross-platform
build check ([BUILD-02](H700-port-08-Testing-status#build-and-binary-compatibility)) are
resolved for `h700-rc8`: BUILD-02 passed; the recovery rows are accepted as not required.
See [Accepted behavior and non-gates](#accepted-behavior-and-non-gates).

## Future hardening

These add confidence or test more areas. They do not block the current release unless new
evidence shows a bug in the supported baseline.

| Work | Evidence / next result needed |
|---|---|
| Matching battery UI values | Reproduce the mismatch between the top-bar and Battery-pak noted in POWER-05 |
| Bluetooth soak | Longer suspend/resume, device-switch, and game-switch cycles beyond the passing AUDIO-04 path; review [#20](https://github.com/pvaibhav/NextUI/issues/20) (no auto re-pair after sleep) |
| Consistent controller mapping | Fix and retest [INPUT-06](H700-port-08-Testing-status#input-and-controllers) across tg5040/tg5050/H700 |
| TrimUI LedControl persistence | [BUILD-02](H700-port-08-Testing-status#build-and-binary-compatibility) / [#23](https://github.com/pvaibhav/NextUI/issues/23) — settings do not stick on tg5040 with the shared `h700-rc8` lineage; not an H700 LED failure |
| Bluetooth audio-link detection | Tell A2DP and controller-only ACL links apart before applying sample-rate rules |
| Long-tail core coverage | Expand [GAME-06](H700-port-08-Testing-status#games-and-performance) and the matrix in [10](H700-port-10-Core-game-matrix) — known to be incomplete; does not block the merge |
| RGcubexx deeper functional/core walk | [DEV-04](H700-port-08-Testing-status#applications-and-device-specific-hardware) UI/10-row layout is Pass; optional broader core coverage on cube remains post-merge |
| Two-bank LED bank order | [LED-01b](H700-port-08-Testing-status#capability-boundaries) — accepted known bug (left LED unchangeable on dual-bank reports); fix when a dual-bank device is available or someone reproduces it remotely. Upstream may hold the merge on this |
| Additional model strings | Confirm remaining RG35XX-family `RGXX_MODEL` values on hardware (`RG40xxH` / `RGSP` / etc. already confirmed from firmware) |

## Enhancements

| Enhancement | Scope |
|---|---|
| H700 overlay packs | Ship useful overlays for 640×480, 720×480, and 720×720 logical output. Target Beta if tested packs are ready; otherwise ship after Release. This is not a Beta gate because the rendering pipeline already passes DISP-05 |
| Per-panel DisplayCal defaults | Partly done: RG28XX, RG34XXSP, RG SP, and RG40XXV ship calibrated enabled presets. Remaining H700 models stay neutral until measured |
| Headphone UI | Optional HP icon and independent headphone volume; hardware routing already passes AUDIO-03 |
| Richer battery metrics | Add voltage, charge-counter, and time-to-empty data to the battery model |
| Broader per-game tuning | Extend the planned post-merge per-model defaults only where a core or title has a proven need for a more specific override |
| Per-model out-of-box defaults | Post-merge: shader / emulator / frontend defaults per H700 model (not a `h700-rc8` merge blocker) |
| 720×480 Files density | Try PPU 3; PPU 2 already passes APP-01 |

## Stretch goals and out-of-scope work

| Item | Classification |
|---|---|
| Broader HDMI EDID/display compatibility | Stretch: fixed-mode HDMI already passes; add fallback modes when real displays require them |
| Panel-Fix tool | Stretch feature |
| Jammy-matched libasound / richer H700 sysroot | Optional: SDL2 is already prebuilt; BlueZ not in image |
| Pak Store | Separate product scope; NET-04 is not tested for this port |
| OTA updates | Separate product scope; NET-05 is not tested for this port |

## Next actions

1. Open the upstream merge PR from the `h700-rc8` golden master (rebased on the
   NextUI v6.14.0 commit so RetroAchievements behave correctly).
2. Keep post-merge follow-ups in Future hardening / Enhancements (per-model defaults,
   less common cores, [#20](https://github.com/pvaibhav/NextUI/issues/20),
   [#23](https://github.com/pvaibhav/NextUI/issues/23), remaining LED fleet gaps).
3. After merge, update the documentation and tags to match the published Release baseline.
