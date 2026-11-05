<a id="what-is-it"></a>

## About this port

This is NextUI for Anbernic RG XX devices. **Anbernic H700 support is part of official
NextUI from [v6.15.0](https://github.com/LoveRetro/NextUI/releases/tag/v6.15.0).** Download official releases from
[LoveRetro/NextUI](https://github.com/LoveRetro/NextUI/releases/latest). The official
[installation guide](https://nextui.loveretro.games/getting-started/installation/) is
the main reference; the steps below match the H700 section of the release's `README.txt`.

This repository, pvaibhav/NextUI, is where the port was developed. It is now the
maintainer's experimental fork. Its `v6.15.0-pvaibhav.N` releases add experimental
features on top of official NextUI; use official releases if you want the stable build.

Before the merge, this page described the fork's pre-release `h700-rcN`
builds, which were based on NextUI 6.14.0. rc4 was not released publicly. The port was
merged upstream as [LoveRetro/NextUI#807](https://github.com/LoveRetro/NextUI/pull/807)
on 2026-10-02 UTC.

<a id="which-devices-are-supported"></a>

## Supported devices

* RG28XX
* RG34XX
* RG34XX SP
* RG35XX+ and RG35 XX 2024
* RG35XX Pro
* RG35XX SP
* RG35XX H
* RG40XX H
* RG40XX V
* RG Cube XX
* RG SP

The original RG35XX is *not* supported.

TrimUI Brick, Brick Pro, Smart Pro, and Smart Pro S are also supported. You can move your NextUI card between any supported devices.

<a id="how-to-install-fresh"></a>

## Install NextUI

You need:

- One of the supported devices.
- The Anbernic stock OS that came with your handheld or [StockMod OS](https://github.com/cbepx-me/Anbernic-H700-RG-xx-StockOS-Modification/releases/tag/20260605), already running from your first SD card slot.
- A second SD card for NextUI and your games.

You can also use [BaseOS](https://github.com/pvaibhav/BaseOS/releases/latest). It is a minimal, direct replacement for the stock OS. It boots in under 7 seconds and supports all features. BaseOS is **not** associated with NextUI. Using it is optional. BaseOS's own README lists official NextUI v6.15.0 and later as supported. This guide first linked BaseOS v1.1.0.

<a id="steps"></a>

### Install steps

1. Use an empty SD card formatted as FAT32 or exFAT, with MBR partitions. Download the release's `-all.zip` or `-base.zip` file and unzip its contents onto this card. Leave the `MinUI.zip` inside it zipped; NextUI installs from it on first boot. This is your NextUI card.
2. If you want, copy your games and BIOS files to the `Roms/` and `Bios/` folders now.

The card should look like this:

<img width="370" height="423" alt="image" src="https://github.com/user-attachments/assets/a92d7de1-7276-45ed-8193-214622a16fdd" />

If you use BaseOS, skip to step 4. If you use stock OS or StockMod, complete step 3 first.

3. Open the `h700/` folder and find `dmenu.bin`. Copy only this file to the root of the `NONAME` or `Roms` partition on your stock OS card (*not* inside the `Roms` folder!).

<img width="489" height="330" alt="SCR-20260709-tjae" src="https://github.com/user-attachments/assets/457e0847-554b-4bcc-985e-06c6c1a88f0a" />

**Important.** Set the stock OS theme to "old style", the default. Do not use "MU style", or NextUI will not start.

4. Put the stock OS (or BaseOS) card in your first SD card slot. Put the NextUI card in the second SD card slot. Then turn on your handheld.

NextUI should install and then start.

If you already copied your games, they'll appear. If not, turn off your device. Take out the NextUI card and copy your games onto it. Put the card back in and restart your device to play.

<a id="how-to-update"></a>

## Update NextUI

Unzip the contents of the new release's `-all.zip` onto your NextUI card. Overwrite or merge the existing files. Pre-merge builds were named `NextUI-xxx-h700-rcX-all.zip`.

For a minimal update, the release `README.txt` says to copy the new `MinUI.zip` to the root of the card without unzipping it.

You can also use this terminal command:

`unzip -o <drop the NextUI release zip here> -d <drop your SD card here>`

<a id="what-works-and-what-doesnt"></a>

## Supported features

See the [H700 port notes](H700-port) for supported features and known limits. Pak Store
and the built-in updater were the two exceptions in the fork's pre-merge rc builds.
This wiki has no H700 test result for Pak Store or the updater in official NextUI
releases. Check the official NextUI release notes for their current status.

The fork's experimental releases bundle a separate Updater (pvaibhav) for fork
builds only.

## Bug reports

For official NextUI releases, open a [LoveRetro/NextUI issue](https://github.com/LoveRetro/NextUI/issues), or ask on the [NextUI Discord](https://discord.gg/HKd7wqZk3h). The [h700-stuff channel](https://discord.com/channels/1347893601337737338/1524774502033002526) is where H700 testing happened during the port. Report problems that only happen with this fork's experimental releases as [pvaibhav/NextUI issues](https://github.com/pvaibhav/NextUI/issues). I do this as a hobby in my free time, so I cannot promise support. Reports about what works and what doesn't are helpful.
