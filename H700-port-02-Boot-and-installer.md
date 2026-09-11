# 02 — Boot Hijack, Installer & SD Layout

A guide to stock boot, how NextUI takes over, storage rules, the installer,
and the runtime launcher. Current tests are in [08](H700-port-08-Testing-status); lifecycle
requirements are in [09](H700-port-09-Roadmap).

## How NextUI takes over the stock OS (no reflash, fully reversible)

The stock launcher wrapper `/mnt/vendor/ctrl/dmenu_ln` prefers **`/mnt/mmc/dmenu.bin`**
(the FAT32 ROMs partition of the boot SD, TF1) over the built-in frontend (verified,
full chain in 00). Putting our own `dmenu.bin` there takes over boot. Deleting it restores
pure stock. This shipped as designed and is all that installing or uninstalling changes on TF1.
The rollback rule is simple: when that file is absent, `dmenu_ln` cannot select
NextUI. BOOT-04 records the related design check. 09 defines its gate policy.

```
stock boot:  systemd launcher.service → launcher.sh → loadapp.sh → dmenu_ln
                                                                    │
                              /mnt/mmc/dmenu.bin exists? ───────────┤
                                YES → run it  (= NextUI boot shim)  │
                                NO  → /mnt/vendor/bin/dmenu.bin (stock UI)
```

### Stock “MU style” theme caveat (install prerequisite)
Boot takeover fails because of a **stock UI theme setting**, not a separate muOS install.
In stock (and stockmod) Settings, **MU style 1 / MU style 2** makes `dmenu_ln` choose
the MU frontend (`muos1.bin` / `muos2.bin`, enabled by `/mnt/vendor/muos*.ini`). This happens
**before** `/mnt/mmc/dmenu.bin` can run. On hardware, the device boots the
stock/MU UI normally. NextUI never starts. No splash or warning appears because our shim
never runs.

NextUI cannot help in that boot path. The install docs
already state the requirement (`skeleton/BASE/README.txt`): set the stock theme to
**“old style” (default)**, not MU style. The decision is to document this
as an install requirement. Code to warn or stop cannot run before the override.

Note: `boot/boot.sh` still has a `muos1.ini`/`muos2.ini` → “STOCK TARGET REQUIRED”
check. Also, `launch.sh` can write `stockmod-warning.txt`. But this code can run only if our `dmenu.bin` was already selected. The same override prevents that.
Treat the splash as a precaution that cannot run unless stock’s `dmenu_ln` logic changes.

## SD card layout: TF1 stays stock, NextUI lives on TF2

**Policy (project owner), implemented as designed:**
- The only file ever written to TF1 is `dmenu.bin` on its user-visible FAT
  partition. Stock partitions p1–p7 are never written — no bootlogo replacement, no DTB
  Panel-Fix writes, no apt installs. Both writers of that file (`install/update.sh` and
  the launch.sh self-heal) check `mountpoint -q /mnt/mmc` **and** `cmp -s`. They
  write to TF1 only when it is mounted and the content differs.
  - **One allowed exception**: the optional `Bootlogo.pak` tool (EXTRAS, see 03)
    writes `bootlogo.bmp` on the vfat boot-resource partition `mmcblk0p2` — the same
    mechanism the old port used at install time, but here only on an explicit user
    action inside the pak, never automatically. Before the first overwrite, it copies
    the stock logo into the pak's preset folder as `original.bmp`. This lets users
    restore the stock look from the pak at any time. The installer/boot shim remain
    write-free on p1–p7.
- **TF2 = NextUI's card** (`/dev/mmcblk1p1`): `.system`, `.tmp_update`, `.userdata`,
  Bios, Roms, Saves. FAT32 recommended; the shim also tries exfat and `-t auto` as
  fallbacks (kernel 4.9 has no native exfat — exfat works only if the stock OS has a
  helper). `SDCARD_PATH` stays `/mnt/SDCARD` via symlink/bind to the real mountpoint,
  so shared code's hardcoded paths keep working.
- **TF1-only layout: not supported** (left out on purpose compared with the old port — keeps the
  stock card unchanged and limits the layouts to support). No TF2 → "INSERT NEXTUI TF2 CARD"
  splash, then fall through to the stock frontend so the device always boots something.

**End-user install** (documented in `skeleton/BASE/README.txt`):
1. Drag `h700/dmenu.bin` from the release onto TF1's ROMs partition root (any PC + card
   reader).
2. Copy `MinUI.zip` (plus Bios/Roms) onto a FAT32 TF2. First boot self-installs.
3. Uninstall: delete `dmenu.bin` from TF1 → pure stock boot. `.system`/`.userdata` on
   TF2 remain as unused data.

## The boot shim (`workspace/h700/boot/`)

`build.sh` produces `dmenu.bin` as a self-extracting script: `boot.sh` + an
`echo BINARY` sentinel + a gzipped tar payload (`fbsplash`, static `unzip` helper).
Main implementation details (`boot/boot.sh`):

- `trap '' USR1` — the stock `launcher.sh stop` sends SIGUSR1; must not kill the shim.
- Payload offset found with `grep -na '^BINARY' "$0" | cut -d: -f1 | head -1`
  (`head`, not `tail` — the script's own grep line would otherwise match last).
- Logs to `/tmp/nextui-h700.log` by default; only writes a log to TF1 if it is a real
  mountpoint, clearing it each boot (so it cannot keep growing on the stock card).
- **Splash**: `fbsplash` (`boot/fbsplash.c`, ~180 lines) mmaps `/dev/fb0` and renders
  text with a built-in 5×7 bitmap font. It is statically bundled and safe for early
  boot; the shim extracts the embedded payload before running it. Messages:
  `INSTALLING NEXTUI`, `UPDATING NEXTUI`,
  `INSERT NEXTUI TF2 CARD`, `NEXTUI INSTALL MISSING`, `STOCK TARGET REQUIRED`.
  (The old port's per-panel raw-BMP `dd` scheme was dropped — rendered text needs no
  per-resolution assets. Post-install, SDL-based `show2.elf` takes over as usual.)
- **Shared helpers**: `shim-common.sh` is packed into the self-extracting payload and
  sourced after extraction, so boot and installer share TF2 mount/repair, `/mnt/SDCARD`
  compatibility, and logging helpers.
- **TF2 mount**: tries vfat → exfat → auto; on failure runs `repair_tf2()` —
  `fsck.fat -a` or `fsck.exfat -a` chosen by `blkid` — then retries once.
- **Update trigger**: `MinUI.zip` always starts an update. If
  `.tmp_update/h700.sh` is missing (fresh card), the shim first extracts only
  `.tmp_update/*` from that zip, then hands over to the installer — **the zip is left in place for
  the installer to own**. Root-level `*.pakz` files also invoke the installer when an
  executable `.tmp_update/h700.sh` is already present; a pakz alone cannot set up
  a fresh card.
- Then uses `exec` to run `.system/h700/paks/MinUI.pak/launch.sh`; any failure falls back to the
  stock frontend.
- Prefers the stock OS's `unzip` when present; the embedded static helper is the
  fallback (stock Ubuntu has a full userland — use it).

## The installer (`workspace/h700/install/`)

- `boot.sh` → ships as `.tmp_update/h700.sh`. Handles the update. It
  removes and replaces `.system/h700/bin`, `lib`, and `paks/MinUI.pak` (`rm -rf` then
  extract). This prevents old files from remaining after an update. It processes `*.pakz`, including
  `post_install.sh` hooks. It deletes `MinUI.zip` itself when done.
- `update.sh` → ships as `.system/h700/bin/install.sh` (in-place updates from within
  the running OS). Also handles the TF1 `dmenu.bin` self-heal (mountpoint + cmp
  guarded, above).

## `MinUI.pak/launch.sh` (the master runtime script)

What the shipped script does (`skeleton/SYSTEM/h700/paks/MinUI.pak/launch.sh`, ~225 lines):
- `export PLATFORM=h700`, path exports, `/mnt/SDCARD` compat symlink.
- **Device detection**: sources `h700-device.sh`, which reads
  `RGXX_MODEL` from stock `dmenu.bin` and exports exact `DEVICE` SKU tokens
  (`rg28xx`, `rg34xx`, `rg34xxsp`, `rgsp`, `rg35xxplus`, `rg35xxh`, `rg35xxsp`,
  `rg35xxpro`, `rg40xxv`, `rg40xxh`, `rgcubexx`; unknown/empty → `rg35xxplus`).
  `RGXX_MODEL` is scrape/display only; behavior depends on `DEVICE`.
- `LD_LIBRARY_PATH=$SYSTEM_PATH/lib:...` — our SDL2 first.
- Env for the graphics/audio/input stack: `SDL_VIDEODRIVER=mali`,
  `SDL_AUDIODRIVER=alsa`, `SDL_JOYSTICK_DISABLE_UDEV=1`, and `SDL_ROTATION=1` when
  `DEVICE=rg28xx`.
- Kills/stops stock services we replace: `brightCtrl.bin`, `cexpert`, NetworkManager;
  writes a `/run/systemd/logind.conf.d/nextui-h700.conf` drop-in with
  `HandlePowerKey=ignore` + `HandlePowerKeyLongPress=ignore` and restarts logind (so
  systemd does not handle the power button at the same time).
- Starts `keymon.elf`, `batmon.elf`, `audiomon.elf`; wifi/bt init per settings (07);
  runs boot hooks; then the standard crash-restart loop around `nextui.elf` /
  `/tmp/next` chaining.
- Poweroff/reboot via sentinel files: `/tmp/poweroff` → `poweroff_next`,
  `/tmp/reboot` → `reboot_next`, each falling back to plain `poweroff`/`reboot` if
  the tool exits non-zero. Bare systemd `poweroff` is not enough on this PMIC —
  see 06.
- Crash-loop handling: after 5 consecutive `nextui.elf` crashes, the loop logs the
  crash limit, removes `/tmp/nextui_exec`, and falls through to poweroff. H700 does
  not ship an automatic WiFi/SSH rescue path in the release runtime.

## Maintainer development loop

- The stock OS runs sshd with a full Ubuntu userland. After the first install, copy
  freshly built `.elf` files into `.system/h700/bin` and restart the launch loop;
  routine changes do not require moving SD cards.
- The crash loop has a limit and writes its diagnostics before powering off. Get logs
  from TF2, or use stock SSH while the device is already reachable.
- Test the self-extracting shim and installer as separate layers: the shim handles early
  mount/repair/fallback, while `.tmp_update/h700.sh` handles the update.
