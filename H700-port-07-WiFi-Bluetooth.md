# 07 — WiFi & Bluetooth

This page explains H700 connections: how stock services fit in, who runs each service,
why choices were made, and how to diagnose problems. Current test evidence and device results are in
[08-testing-status](H700-port-08-Testing-status#network-and-online-features) (with
Bluetooth audio under [Audio](H700-port-08-Testing-status#audio)); lifecycle decisions are
in [09-roadmap](H700-port-09-Roadmap).

## Hardware / stock OS (verified — details in 00)

- WiFi: Realtek RTL8821CS (SDIO), driver `8821cs`, `wlan0`; link state via
  `/sys/class/net/wlan0/operstate`
- BT: same combo chip, connected through UART; stock already runs `rtk_hciattach` and
  `bluetoothd` (BlueZ 5.64–5.66 depending on firmware) at boot
- Stock also runs wpa_supplicant (D-Bus mode), NetworkManager, and dnsmasq. NextUI
  stops NetworkManager and the stock supplicant before starting its own.
  The H700 scripts do not directly manage dnsmasq

## WiFi architecture (NextUI-owned wpa_supplicant)

Option 1 from the plan shipped as designed: `generic_wifi.c` remains unchanged and
NextUI owns the supplicant. Evidence for scan/connect/forget, resume recovery, and
NTP synchronization is recorded in NET-01 and NET-02 of the
[test report](H700-port-08-Testing-status#network-and-online-features).

`skeleton/SYSTEM/h700/etc/wifi/wifi_init.sh`:
- launch.sh stops NetworkManager; wifi_init owns a wpa_supplicant instance. Its
  control socket directory is `WIFI_SOCK_DIR = /tmp/wifi/sockets`
- **Credentials are saved**: `wpa_supplicant.conf` lives at
  `$USERDATA_PATH/wifi/wpa_supplicant.conf` (on the SD card, `update_config=1`) — an
  early version kept it in tmpfs and lost networks on reboot
- **DHCP**: Ubuntu has no udhcpc, so `dhclient` (udhcpc as fallback if someone ships
  it). Reconnecting is handled by a generated `wpa_action` script registered via
  `wpa_cli -a`: on `CONNECTED` it does `dhclient -r` + `dhclient -nw`. Switching
  networks therefore runs DISCOVER again instead of keeping an old lease
- Teardown uses `systemctl stop wpa_supplicant …` *and* `killall` to make sure the process stops
- `rfkill`: h700 builds its own minimal `/dev/rfkill` ioctl tool (03)

How suspend works with WiFi: WiFi does not survive `mem` suspend on its own; the suspend
script stops the stack in `before()` and restarts it in `after_async()` (06). NET-02
records the resulting resume behavior.

RetroAchievements uses this connection path; its current evidence is NET-03. Pak Store
and OTA are separate product scope; their recorded status and decisions are in the
[test report](H700-port-08-Testing-status#network-and-online-features) and
[roadmap](H700-port-09-Roadmap#stretch-goals-and-out-of-scope-work).

## Bluetooth architecture (system BlueZ and stock A2DP)

- NextUI uses the stock BlueZ stack → no `btmanager`/upgrade-pakz. A clean 2026
  RG40XXV reports 5.66 for both `bluetoothd` and `bluetoothctl`; earlier firmware
  probing reported 5.64. `generic_bt.c` detects the client version at runtime.
- The stock frontend normally creates `hci0` by calling
  `/mnt/vendor/ctrl/setBluetooth.sh`. NextUI replaces that frontend before the
  call occurs. `bt_init.sh` now handles that vendor attach/enable sequence. It waits for
  `hci0`. Only then does it start or restart stock `bluetooth.service`.
- Failures during the Bluetooth lifecycle are recorded in
  `$LOGS_PATH/bluetooth.txt` instead of being silently ignored.
- `HAS_BTAGENT` is enabled for H700 (the Settings pairing agent; the Jammy sysroot
  supplies glib). Settings registers it as BlueZ's default agent while the Bluetooth
  menu/pairing window is active. It unregisters the agent after a successful pairing. The
  init script enables discoverable/pairable state but does not run a
  `bluetoothctl` agent.
- **BT audio: stock-first A2DP enabled** — the clean 2026 RG40XXV stock image has
  BlueALSA 4.2.0, its ALSA plugins/configuration, and its D-Bus policy. `bt_init.sh`
  starts `bluealsa -p a2dp-source --initial-volume=100` after BlueZ is ready and
  verifies `org.bluealsa`. It intentionally keeps BlueALSA's default volume mode;
  `--a2dp-volume` can leave AirPods at volume zero on this firmware. The H700
  `audiomon` build leaves out only the
  `delay 0` setting that the stock plugin rejects. Its other behavior is shared.
  BlueALSA, its ALSA plugins, SBC, and BlueZ all remain stock and are not bundled or
  replaced. For AirPods 4 ANC, NextUI retains pairing, manual Connect selects the
  audio route, and casing the buds returns audio to the internal speaker. Auto-connect
  is not assumed because nearby paired iPhone or Mac devices may take priority. See
  AUDIO-04 for the recorded evidence and the
  [roadmap](H700-port-09-Roadmap#accepted-behavior-and-non-gates) for the supported path.
- BT controller transport: Settings discovers, pairs, trusts, connects, and exposes a
  DualSense as an SDL joystick and evdev input device; INPUT-05 records the device
  evidence.
  Button meanings are not fully consistent because the shared tg5040/tg5050/H700
  input architecture reads raw SDL joystick indices using platform constants.
  This is a controller-mapping issue across platforms, rather than a failure
  in the controller connection. INPUT-05 and INPUT-06 record the observed attachment and mapping
  results.

## Diagnostics

`PLAT_wifiDiagnosticsEnabled/Enable` + BT equivalents: tg5040 mechanism (verbose logs
under `$LOGS_PATH`) kept. H700 has no separate keep-network flag or crash-loop
SSH rescue path. Collect logs from TF2 after poweroff or use stock SSH while the device
is already reachable.
