# 10 — Core & Game Compatibility Matrix

This records H700 compatibility for each system. It gives detailed test results
for the games and performance rows in [08-testing-status](H700-port-08-Testing-status#games-and-performance).
It records what was tested, issues that can be reproduced, and device-specific differences.
[09-roadmap](H700-port-09-Roadmap) sets the requirements for each release stage. The first tests are on
RG34XXSP (720×480). Add RG40XXV and other RG XX results where behavior differs.

The existing results came before the full test steps below. A green initial result means
launch and gameplay were reported to work. It does not yet mean every test step was
repeated for that system.

✅ passed ⚠️ launches or reaches the core but has an issue ⬜ untested

## Minimum test per system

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
| FBN | FBNeo | ⚠️ | With required BIOS: launch and play OK (2026-07-20). Without BIOS: MinArch freezes (no menu/exit; power cycle required). The upstream FBNeo error path does not check frontend input. Track this upstream. |
| PS | PCSX-ReARMed | ✅ | Launch and gameplay pass after a clean core rebuild. The earlier crashes across 2–3 titles came from an outdated/corrupted core, not a runtime bug specific to the model. H700 `PS.pak/default.cfg` maps L3/R3 to DualShock stick clicks |
| 32X | PicoDrive | ⬜ | — |
| A2600 | Stella 2014 | ✅ | Launch and gameplay pass (2026-07-20) |
| A5200 | a5200 | ⬜ | — |
| A7800 | ProSystem | ⬜ | — |
| C128 | VICE x128 | ⬜ | — |
| C64 | VICE x64 | ⬜ | — |
| COLECO | Gearcoleco | ⬜ | — |
| CPC | Caprice32 | ⬜ | — |
| FDS | FCEUmm | ⬜ | — |
| GG | PicoDrive | ⬜ | — |
| LYNX | Handy | ⬜ | — |
| MGBA | mGBA | ✅ | Another GBA core — launch and gameplay pass (2026-07-20) |
| MSX | blueMSX | ⬜ | — |
| NGP | RACE | ⬜ | — |
| NGPC | RACE | ⬜ | — |
| P8 | Fake-08 | ✅ | Launch and gameplay pass (maintainer-tested) |
| PCE | Mednafen PCE Fast | ⬜ | — |
| PET | VICE xpet | ⬜ | — |
| PKM | PokeMini | ⬜ | — |
| PLUS4 | VICE xplus4 | ⬜ | — |
| PRBOOM | PrBoom | ⬜ | — |
| PUAE | PUAE 2021 | ⬜ | — |
| SEGACD | PicoDrive | ⬜ | — |
| SG1000 | PicoDrive | ⬜ | — |
| SGB | mGBA | ⬜ | — |
| SMS | PicoDrive | ✅ | Launch and gameplay pass (2026-07-20) |
| SUPA | Supafaust | ⬜ | Another SNES core |
| VB | Mednafen VB | ⬜ | — |
| VIC | VICE xvic | ⬜ | — |
