<a id="07--wifi--bluetooth"></a>

# 07. WiFi and Bluetooth

This page explains H700 connectivity: how the stock services fit in, which component
runs each service, why the port made its choices, and how to diagnose problems.
Pre-merge test evidence and device results are in
[08-testing-status](H700-port-08-Testing-status#network-and-online-features), with
Bluetooth audio under [Audio](H700-port-08-Testing-status#audio). Lifecycle decisions
are in [09-roadmap](H700-port-09-Roadmap).

<a id="hardware--stock-os-verified--details-in-00"></a>

## Hardware and stock OS facts

These facts were verified on the device with the Anbernic stock OS. 00 has the details.
StockMod uses the same stock services. BaseOS uses BusyBox `udhcpc` for DHCP
and `systemctl`/`setBluetooth.sh` compatibility scripts for the calls NextUI makes.
BaseOS documents these in `docs/01-rootfs-and-init.md`.

- WiFi uses a Realtek RTL8821CS over SDIO, with the `8821cs` driver and the `wlan0`
  interface. Link state is in `/sys/class/net/wlan0/operstate`.
- Bluetooth uses the same combo chip, connected over UART. The stock firmware
  already runs `rtk_hciattach` and `bluetoothd` (BlueZ 5.64–5.66, depending on
  firmware) at boot.
- The stock firmware also runs wpa_supplicant (in D-Bus mode), NetworkManager, and
  dnsmasq. NextUI stops NetworkManager and the stock supplicant before starting its
  own. The H700 scripts do not manage dnsmasq directly.

<a id="wifi-architecture-nextui-owned-wpa_supplicant"></a>

## WiFi with a NextUI-owned wpa_supplicant

Option 1 from the plan shipped as designed. `generic_wifi.c` is unchanged, and
NextUI owns the supplicant. NET-01 and NET-02 in the
[test report](H700-port-08-Testing-status#network-and-online-features) record the
evidence for scan, connect, and forget, resume recovery, and NTP synchronization.

How `skeleton/SYSTEM/h700/etc/wifi/wifi_init.sh` and its helpers work:
- launch.sh stops NetworkManager, and wifi_init owns a wpa_supplicant instance. Its
  control socket directory is `WIFI_SOCK_DIR = /tmp/wifi/sockets`.
- **Credentials are saved.** `wpa_supplicant.conf` lives at
  `$USERDATA_PATH/wifi/wpa_supplicant.conf` on the SD card, with `update_config=1`.
  An early version kept it in tmpfs and lost networks on reboot.
- **wlan0 wait.** Since `h700-rc10` (`2218a46b`), `wifi_init.sh start` waits up to
  25 s for `wlan0` before starting the supplicant, because BaseOS can bring the
  interface up a few seconds after the frontend starts. launch.sh runs it in the
  background, so the wait does not delay the UI.
- **DHCP.** Ubuntu (stock OS and StockMod) has no udhcpc, so the script uses `dhclient` when it exists
  and falls back to `udhcpc` otherwise. BaseOS's DHCP client is BusyBox `udhcpc`
  (BaseOS `docs/05-runtime-power-network.md`), so the fallback runs there. A generated `wpa_action` script, registered with
  `wpa_cli -a`, handles reconnects. On `CONNECTED`, it runs `dhclient -r` and
  `dhclient -nw`. Switching networks therefore runs DISCOVER again instead of keeping
  an old lease.
- Teardown uses both `systemctl stop wpa_supplicant …` *and* `killall`, to make sure
  the process stops.
- The scripts call the OS `rfkill` command. Through `h700-gm`, h700 shipped its own
  minimal `/dev/rfkill` ioctl tool; `h700-rc9` removed it because stock OS, StockMod
  and BaseOS all provide `rfkill` (03).
- **Saved networks after reboot.** Through `h700-rc9`, Settings saved to
  `.userdata/msettings.bin` while NextUI read `.userdata/h700/msettings.bin`. On H700,
  toggling WiFi in Settings also used a different saved-network file, so networks
  could look forgotten after reboot or sleep. `h700-rc10` (`06b8fb0a`) fixed the path
  on all platforms.

WiFi does not survive `mem` suspend on its own. The suspend script stops the WiFi
stack in `before()` and restarts it in `after_async()` (06). NET-02 records the
resulting resume behavior.

RetroAchievements uses this connection path, and NET-03 holds its recorded evidence.
Pak Store and OTA updates were outside the port's own scope. The test record has
no H700 results for them in NET-04 or NET-05. Their recorded status and decisions
are in the [test report](H700-port-08-Testing-status#network-and-online-features)
and the [roadmap](H700-port-09-Roadmap#stretch-goals-and-out-of-scope-work).

<a id="bluetooth-architecture-system-bluez-and-stock-a2dp"></a>

## Bluetooth with system BlueZ and stock A2DP

- NextUI uses the stock BlueZ stack, so it needs no `btmanager` or upgrade-pakz. A
  clean 2026 RG40XXV reports 5.66 for both `bluetoothd` and `bluetoothctl`. Probing
  earlier firmware reported 5.64. `generic_bt.c` detects the client version at
  runtime.
- The stock frontend normally creates `hci0` by calling
  `/mnt/vendor/ctrl/setBluetooth.sh`, but NextUI replaces that frontend before the
  call happens. `bt_init.sh` now runs that vendor attach and enable sequence. It
  waits for `hci0`, and only then starts or restarts the stock `bluetooth.service`.
- Failures during the Bluetooth lifecycle are logged to `$LOGS_PATH/bluetooth.txt`
  instead of being silently ignored.
- `HAS_BTAGENT` is enabled for H700. It is the Settings pairing agent, and the Jammy
  sysroot supplies glib for it. Settings registers it as BlueZ's default agent while
  the Bluetooth menu or pairing window is active, and unregisters it after a
  successful pairing. The init script enables the discoverable and pairable state
  but does not run a `bluetoothctl` agent.
- **Bluetooth audio is enabled, using stock A2DP components first.** The clean 2026
  RG40XXV stock image has BlueALSA 4.2.0, its ALSA plugins and configuration, and
  its D-Bus policy. After BlueZ is ready, `bt_init.sh` starts
  `bluealsa -p a2dp-source --initial-volume=100` and verifies `org.bluealsa`. It
  intentionally keeps BlueALSA's default volume mode, because `--a2dp-volume` can
  leave AirPods at volume zero on this firmware. The H700 `audiomon` build leaves out
  only the `delay 0` setting that the stock plugin rejects. The rest of its behavior
  is shared. BlueALSA, its ALSA plugins, SBC, and BlueZ all stay stock, and NextUI
  does not bundle or replace them. With AirPods 4 ANC, NextUI keeps the pairing,
  manual Connect selects the audio route, and putting the earbuds back in their case
  returns audio to the internal speaker. Auto-connect is not assumed, because nearby
  paired iPhone or Mac devices may take priority. See AUDIO-04 for the recorded
  evidence and the [roadmap](H700-port-09-Roadmap#accepted-behavior-and-non-gates)
  for the supported path.
- **Bluetooth controllers.** Settings discovers, pairs, trusts, and connects a
  DualSense, and exposes it as an SDL joystick and an evdev input device. INPUT-05
  records the device evidence. Button meanings are not fully consistent, because the
  shared tg5040/tg5050/H700 input architecture reads raw SDL joystick indices through
  platform constants. This is a controller-mapping issue across platforms, not a
  failure of the controller connection. INPUT-05 and INPUT-06 record the observed
  attachment and mapping results.

## Diagnostics

`PLAT_wifiDiagnosticsEnabled/Enable` and the BT equivalents keep the tg5040
mechanism, which writes verbose logs under `$LOGS_PATH`. H700 has no separate
keep-network flag and no crash-loop SSH rescue path. To collect logs, read them from
TF2 after powering off, or use stock SSH if the device is already reachable.
