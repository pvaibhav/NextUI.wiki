<a id="10--core--game-compatibility-matrix"></a>

# 10. Core and game compatibility matrix

This records H700 compatibility for each system. It gives detailed test results
for the games and performance rows in [08-testing-status](H700-port-08-Testing-status#games-and-performance).
It records what was tested, issues that can be reproduced, and device-specific differences.
[09-roadmap](H700-port-09-Roadmap) sets the requirements for each release stage. The first tests are on
RG34XXSP (720×480). Add RG40XXV and other RG XX results where behavior differs.

These results come from the fork's pre-merge builds through 2026-07-20.
The tests have not been re-run on official NextUI v6.15.0. The existing results also predate the
full test procedure below. An initial Pass means launch and gameplay were reported to work. It does not mean every step was repeated for that system.

✅ Passed. ⚠️ Launches or reaches the core but has an issue. ⬜ Untested.

<a id="minimum-test-per-system"></a>

## Minimum tests for each system

1. Launch at least one known-good ROM with required BIOS files present.
2. Check video, audio, controls, in-game menu, clean exit, save and load state.
3. Play for at least 10 minutes on Auto CPU and note unusual frequency/performance behavior.
4. Test sleep/resume and power-off auto-resume for representative major systems.
5. Record the exact game, format, shader, scale, interpolation, CPU profile, and BIOS
   state for every failure.

## RG34XXSP results (updated 2026-07-20)

| System | Core | Status | Evidence / issue |
|---|---|---|---|
| GB | Gambatte | ✅ | Launch and gameplay work perfectly |
| GBC | Gambatte | ✅ | Launch and gameplay work perfectly |
| GBA | gpSP | ✅ | Launch and gameplay work perfectly |
| FC | FCEUmm | ✅ | Launch and gameplay work perfectly |
| SFC | Snes9x | ✅ | Launch and gameplay work perfectly |
| MD | PicoDrive | ✅ | Launch and gameplay work well. The earlier Auto CPU slowdown (some shader/scale combinations stuck near 480 MHz) is fixed. A user confirmed this on 2026-07-20 |
| FBN | FBNeo | ⚠️ | With required BIOS: launch and gameplay pass (2026-07-20). Without BIOS: MinArch freezes (no menu/exit; power cycle required). The upstream FBNeo error path does not check frontend input. Track this upstream. |
| PS | PCSX-ReARMed | ✅ | Launch and gameplay pass after a clean core rebuild. The earlier crashes across 2–3 titles came from an outdated/corrupted core, not a runtime bug specific to the model. H700 `PS.pak/default.cfg` maps L3/R3 to DualShock stick clicks |
| 32X | PicoDrive | ⬜ | Untested |
| A2600 | Stella 2014 | ✅ | Launch and gameplay pass (2026-07-20) |
| A5200 | a5200 | ⬜ | Untested |
| A7800 | ProSystem | ⬜ | Untested |
| C128 | VICE x128 | ⬜ | Untested |
| C64 | VICE x64 | ⬜ | Untested |
| COLECO | Gearcoleco | ⬜ | Untested |
| CPC | Caprice32 | ⬜ | Untested |
| FDS | FCEUmm | ⬜ | Untested |
| GG | PicoDrive | ⬜ | Untested |
| LYNX | Handy | ⬜ | Untested |
| MGBA | mGBA | ✅ | Another GBA core. Launch and gameplay pass (2026-07-20) |
| MSX | blueMSX | ⬜ | Untested |
| NGP | RACE | ⬜ | Untested |
| NGPC | RACE | ⬜ | Untested |
| P8 | Fake-08 | ✅ | Launch and gameplay pass (maintainer-tested) |
| PCE | Mednafen PCE Fast | ⬜ | Untested |
| PET | VICE xpet | ⬜ | Untested |
| PKM | PokeMini | ⬜ | Untested |
| PLUS4 | VICE xplus4 | ⬜ | Untested |
| PRBOOM | PrBoom | ⬜ | Untested |
| PUAE | PUAE 2021 | ⬜ | Untested |
| SEGACD | PicoDrive | ⬜ | Untested |
| SG1000 | PicoDrive | ⬜ | Untested |
| SGB | mGBA | ⬜ | Untested |
| SMS | PicoDrive | ✅ | Launch and gameplay pass (2026-07-20) |
| SUPA | Supafaust | ⬜ | Another SNES core |
| VB | Mednafen VB | ⬜ | Untested |
| VIC | VICE xvic | ⬜ | Untested |
