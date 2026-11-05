<a id="02--boot-hijack-installer--sd-layout"></a>

# 02. Boot, installer, and SD card layout

A guide to stock boot, how NextUI takes over, storage rules, the installer,
and the runtime launcher. The pre-merge test record is in [08](H700-port-08-Testing-status); lifecycle
requirements are in [09](H700-port-09-Roadmap).

## How NextUI takes over the stock OS (no reflash, fully reversible)

The stock launcher wrapper `/mnt/vendor/ctrl/dmenu_ln` prefers **`/mnt/mmc/dmenu.bin`**
(the FAT32 ROMs partition of the boot SD, TF1) over the built-in frontend (verified,
full chain in 00). Putting our own `dmenu.bin` there takes over boot. Deleting it restores
pure stock. `dmenu.bin` is the only file the install puts on TF1, and the only file
uninstalling needs to remove. While it is installed, the shim also writes a boot log,
`nextui-h700.log`, next to it on each boot. See [SD card layout](#sd-card-layout-tf1-stays-stock-nextui-lives-on-tf2).
Stock boot ignores that file, and it can be deleted with `dmenu.bin`.
When `dmenu.bin` is absent, `dmenu_ln` cannot select
NextUI. BOOT-04 records the related design check. 09 defines its release requirements.

This takeover applies to the stock OS and StockMod. BaseOS does not use `dmenu.bin`.
Its own `frontend-session` mounts the NextUI card, runs pending `MinUI.zip`/`*.pakz`
installers, and starts `.system/h700/paks/MinUI.pak/launch.sh` directly. BaseOS documents this in
`docs/01-rootfs-and-init.md`. The boot shim described below does not run on BaseOS.

```
stock boot:  systemd launcher.service → launcher.sh → loadapp.sh → dmenu_ln
                                                                    │
                              /mnt/mmc/dmenu.bin exists? ───────────┤
                                YES → run it  (= NextUI boot shim)  │
                                NO  → /mnt/vendor/bin/dmenu.bin (stock UI)
```

<a id="stock-mu-style-theme-caveat-install-prerequisite"></a>

### Set the stock theme to "old style" before installing
Boot takeover fails because of a **stock UI theme setting**, not a separate muOS install.
In stock (and stockmod) Settings, **MU style 1 / MU style 2** makes `dmenu_ln` choose
the MU frontend (`muos1.bin` / `muos2.bin`, enabled by `/mnt/vendor/muos*.ini`). This happens
**before** `/mnt/mmc/dmenu.bin` can run. On hardware, the device boots the
stock/MU UI normally. NextUI never starts. No splash or warning appears because our shim
never runs.

NextUI cannot help in that boot path. The install docs
already state the requirement (`skeleton/BASE/README.txt`): set the stock theme to
**"old style" (default)**, not MU style. The decision is to document this
as an install requirement. Code to warn or stop cannot run before the override.

Note: `boot/boot.sh` still has a `muos1.ini`/`muos2.ini` → "STOCK TARGET REQUIRED"
check. Also, `launch.sh` can write `stockmod-warning.txt`. But this code can run only if our `dmenu.bin` was already selected. The same override prevents that.
Treat the splash as a precaution that cannot run unless stock's `dmenu_ln` logic changes.

<a id="sd-card-layout-tf1-stays-stock-nextui-lives-on-tf2"></a>

## SD card layout

The port follows the project owner's storage rules:
- Routine installation and updates write only to TF1's user-visible FAT partition
  (`/mnt/mmc`, p8). The policy forbids writes to stock partitions p1–p7, including bootlogo
  replacement, DTB Panel-Fix writes, and apt installs, except for the optional tool below.
  The port writes two files on p8:
  - `dmenu.bin`. Both writers, `install/update.sh` and the launch-time self-heal in
    `h700_prepare_stock_os` (`skeleton/SYSTEM/h700/bin/h700-init.sh`), check
    `mountpoint -q /mnt/mmc` **and** `cmp -s`. They write only when TF1 is mounted
    and the content differs.
  - The boot log `nextui-h700.log`. [`boot/boot.sh`](https://github.com/pvaibhav/NextUI/blob/990b85df/workspace/h700/boot/boot.sh#L9-L16)
    uses `/tmp/nextui-h700.log` unless `/mnt/mmc` is a mountpoint. When it is mounted,
    the shim truncates `/mnt/mmc/nextui-h700.log` on every boot and appends its own
    messages plus the output of the installer (`.tmp_update/h700.sh`) and `install.sh`.
    The file is therefore rewritten on each boot, but it does not grow across boots.
  - **One allowed exception**: the optional `Bootlogo.pak` tool (EXTRAS, see 03)
    writes `bootlogo.bmp` on the vfat boot-resource partition `mmcblk0p2`, the same
    mechanism the old port used at install time, but here only on an explicit user
    action inside the pak, never automatically. Before the first overwrite, it copies
    the stock logo into the pak's preset folder as `original.bmp`. This lets users
    restore the stock look from the pak at any time. The installer and boot shim
    never write to p1–p7.
- **TF2 = NextUI's card** (`/dev/mmcblk1p1`): `.system`, `.tmp_update`, `.userdata`,
  Bios, Roms, Saves. FAT32 recommended; the shim also tries exfat and `-t auto` as
  fallbacks. Kernel 4.9 has no native exfat support, so exfat works only if the
  stock OS has a helper. `SDCARD_PATH` stays `/mnt/SDCARD` via symlink/bind to the real mountpoint,
  so shared code's hardcoded paths keep working.
- **TF1-only layouts are not supported.** Unlike the old port, this port deliberately
  omits them to keep the stock card unchanged and limit the layouts to support.
  Without TF2, the shim shows "INSERT NEXTUI TF2 CARD", then starts the stock
  frontend so the device can still boot.

Install steps are documented in `skeleton/BASE/README.txt`:
1. Drag `h700/dmenu.bin` from the release onto TF1's ROMs partition root (any PC + card
   reader).
2. Copy `MinUI.zip` (plus Bios/Roms) onto a FAT32 TF2. NextUI installs on first boot.
3. To uninstall, delete `dmenu.bin` from TF1. The device then boots stock. `.system`/`.userdata` on
   TF2 remain as unused data.

## The boot shim (`workspace/h700/boot/`)

`build.sh` produces `dmenu.bin` as a self-extracting script: `boot.sh` + an
`echo BINARY` sentinel + a gzipped tar payload (`fbsplash`, static `unzip` helper).
Main implementation details (`boot/boot.sh`):

- `trap '' USR1` keeps the shim alive when stock `launcher.sh stop` sends SIGUSR1.
- The shim finds the payload offset with `grep -na '^BINARY' "$0" | cut -d: -f1 | head -1`.
  It uses `head`, not `tail`, because the script's own grep line would otherwise match last.
- Logs to `/tmp/nextui-h700.log` by default. If `/mnt/mmc` is a real mountpoint, it
  logs to `/mnt/mmc/nextui-h700.log` instead and clears that file each boot, so it
  cannot keep growing on the stock card. This is the one TF1 write besides `dmenu.bin`.
- The splash renderer `fbsplash` (`boot/fbsplash.c`, ~180 lines) mmaps `/dev/fb0` and renders
  text with a built-in 5×7 bitmap font. It is statically bundled and safe for early
  boot; the shim extracts the embedded payload before running it. Messages:
  `INSTALLING NEXTUI`, `UPDATING NEXTUI`,
  `INSERT NEXTUI TF2 CARD`, `NEXTUI INSTALL MISSING`, `STOCK TARGET REQUIRED`.
  Rendered text needs no per-resolution assets, so it replaces the old port's
  per-panel raw-BMP `dd` scheme. After installation, SDL-based `show2.elf` takes over as usual.
- `shim-common.sh` contains shared helpers. It is packed into the self-extracting payload and
  sourced after extraction, so boot and installer share TF2 mount/repair, `/mnt/SDCARD`
  compatibility, and logging helpers.
- To mount TF2, the shim tries vfat, then exfat, then auto. If all fail, it runs
  `repair_tf2()`, which uses `blkid` to choose `fsck.fat -a` or `fsck.exfat -a`.
  It then retries the mount once.
- The presence of `MinUI.zip` always starts an update. If
  `.tmp_update/h700.sh` is missing (fresh card), the shim first extracts only
  `.tmp_update/*` from that zip, then hands over to the installer. The shim leaves
  the zip in place for the installer to process and delete. Root-level `*.pakz` files also invoke the installer when an
  executable `.tmp_update/h700.sh` is already present; a pakz alone cannot set up
  a fresh card.
- The shim then uses `exec` to run `.system/h700/paks/MinUI.pak/launch.sh`; any failure falls back to the
  stock frontend.
- The shim uses stock Ubuntu's full userland where possible. It prefers the stock OS's
  `unzip` and falls back to the embedded static helper if it is absent.

## The installer (`workspace/h700/install/`)

- `boot.sh` ships as `.tmp_update/h700.sh` and handles the update. It
  removes and replaces `.system/h700/bin`, `lib`, and `paks/MinUI.pak` (`rm -rf` then
  extract). This prevents old files from remaining after an update. It processes `*.pakz`, including
  `post_install.sh` hooks. It deletes `MinUI.zip` itself when done.
- `update.sh` ships as `.system/h700/bin/install.sh` for in-place updates from the
  running OS. It also repairs TF1's `dmenu.bin`, subject to the mountpoint and cmp
  checks above.

<a id="minuipaklaunchsh-the-master-runtime-script"></a>

## Runtime launcher in `MinUI.pak/launch.sh`

The merged launcher, `skeleton/SYSTEM/h700/paks/MinUI.pak/launch.sh`, has about 170
lines. Since `h700-rc9`, commit `90a566b4`, it calls stock-OS setup functions in
`skeleton/SYSTEM/h700/bin/h700-init.sh`. Through `h700-gm`, those steps were inline
in a launcher of about 225 lines. The merged launcher does the following:

- Runs `export PLATFORM=h700`, exports paths, and creates the `/mnt/SDCARD` compatibility symlink.
- For device detection, the launcher sources `h700-device.sh`, which reads
  `RGXX_MODEL` from stock `dmenu.bin` and exports exact `DEVICE` SKU tokens
  (`rg28xx`, `rg34xx`, `rg34xxsp`, `rgsp`, `rg35xxplus`, `rg35xxh`, `rg35xxsp`,
  `rg35xxpro`, `rg40xxv`, `rg40xxh`, `rgcubexx`; unknown/empty → `rg35xxplus`).
  `RGXX_MODEL` is scrape/display only; behavior depends on `DEVICE`.
- Sets `LD_LIBRARY_PATH=$SYSTEM_PATH/lib:...` so our SDL2 loads first.
- The launcher sets these graphics, audio, and input environment variables: `SDL_VIDEODRIVER=mali`,
  `SDL_AUDIODRIVER=alsa`, `SDL_JOYSTICK_DISABLE_UDEV=1`, `SDL_HIDAPI_JOYSTICK_DISABLE_UDEV=1`,
  `SDL_VIDEO_EGL_DRIVER`/`SDL_VIDEO_GL_DRIVER` (the first stock EGL/GLES library found),
  `CURL_CA_BUNDLE`, and `SDL_ROTATION=1` when `DEVICE=rg28xx`.
- Kills/stops stock services we replace: `brightCtrl.bin`, `cexpert`, NetworkManager.
  If `loginctl show-logind` works (stock OS and StockMod), it writes a
  `/run/systemd/logind.conf.d/nextui-h700.conf` drop-in with
  `HandlePowerKey=ignore` + `HandlePowerKeyLongPress=ignore` and restarts logind (so
  systemd does not handle the power button at the same time). BaseOS has no logind,
  so that step does nothing there.
- Writes `1` to `work_led` so the power LED stays lit while NextUI runs (from
  `h700-rc9`; earlier builds wrote `0`, see 00).
- Starts `keymon.elf`, `batmon.elf`, and `audiomon.elf`, then initializes WiFi and
  Bluetooth according to settings (07). It runs boot hooks, then the standard
  crash-restart loop around `nextui.elf` and `/tmp/next` chaining.
- Uses sentinel files to request shutdown or reboot. `/tmp/poweroff` invokes
  `poweroff_next`; `/tmp/reboot` invokes `reboot_next`. Each falls back to plain
  `poweroff`/`reboot` if the tool exits non-zero. Bare systemd `poweroff` is not
  enough on this PMIC. See 06.
- The loop runs `nextui.elf` again for as long as `/tmp/nextui_exec`
  exists, and logs each start and exit code to `launch.txt`. A crash leaves that file
  in place, so the launcher restarts. A normal power-off removes it in
  `PLAT_powerOff`. Through `h700-gm`, the loop also counted crashes. After 5 in a row,
  it logged the limit, removed `/tmp/nextui_exec`, and powered off. `h700-rc9`
  (`c0456496`) removed that limit after upstream review. H700 does not ship an
  automatic WiFi/SSH rescue path in the release runtime.

<a id="maintainer-development-loop"></a>

## Build and test changes on a device

- The stock OS runs sshd with a full Ubuntu userland. After the first install, copy
  freshly built `.elf` files into `.system/h700/bin` and restart the launch loop;
  routine changes do not require moving SD cards.
- The launcher restarts `nextui.elf` after each crash and logs every exit code to
  `.userdata/h700/logs/launch.txt` on TF2. Builds through `h700-gm` instead powered off
  after five crashes. Get logs from TF2, or use stock SSH while the device is already
  reachable.
- Test the self-extracting shim and installer as separate layers: the shim handles early
  mount/repair/fallback, while `.tmp_update/h700.sh` handles the update.
