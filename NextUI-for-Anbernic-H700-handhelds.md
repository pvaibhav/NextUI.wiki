## What is it?

This is NextUI for Anbernic RG XX devices. It is based on NextUI 6.14.0. rc4 was not released publicly.

**NOTE: This port is not official yet** - report bugs only in this GitHub repo or in the #h700-stuff channel on Discord.

## Which devices are supported?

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

TrimUI Brick, Brick Pro, Smart Pro and Smart Pro S are also supported. You can move your NextUI card between any supported devices.

## How to install fresh?

You need:

- one of the above devices.
- the Anbernic stock OS that came with your handheld or [StockMod OS](https://github.com/cbepx-me/Anbernic-H700-RG-xx-StockOS-Modification/releases/tag/20260605), already running from your 1st SD card slot.
- a second SD card for NextUI and your games

You can also use [BaseOS](https://github.com/pvaibhav/BaseOS/releases/tag/v1.1.0). It is a minimal, direct replacement for the stock OS. It boots in under 7 seconds and supports all features. BaseOS is **not** associated with NextUI. You do not have to use it.

### Steps:

1. Use an empty SD card formatted as FAT32 or exFAT, with MBR partitions. Download the zip file and unzip its contents onto this card. This is your Next UI card.
2. If you want, copy your games and bios to the `Roms/ `and `Bios/` folders now.

It should look like this:
<img width="370" height="423" alt="image" src="https://github.com/user-attachments/assets/a92d7de1-7276-45ed-8193-214622a16fdd" />

If you're using BaseOS, skip to step 4.
If you're using stock or stock mod OS, do this extra step:

3. Open the `h700/` folder and find `dmenu.bin`. Copy only this file to the root of the `NONAME` or `Roms` partition on your Stock OS card (*not* inside the `Roms` folder!).

<img width="489" height="330" alt="SCR-20260709-tjae" src="https://github.com/user-attachments/assets/457e0847-554b-4bcc-985e-06c6c1a88f0a" />

**IMPORTANT:** change your theme to "old style" (default). Do NOT use "MU style", or NextUI will not start.

4. Put the stock OS (or BaseOS) card in your 1st SD card slot. Put the Next UI card in the 2nd SD card slot. Then turn on your handheld.

NextUI should install and then start.

If you already copied your games, they'll appear. If not, turn off your device. Take out the NextUI card and copy your games onto it. Put the card back in and restart your device to play.

## How to update?

Unzip the contents of `NextUI-xxx-h700-rcX-all.zip` onto your NextUI card. Overwrite (/merge) the files already there.

You can also use this terminal command:

`unzip -o <drop the NextUI release zip here> -d <drop your SD card here>`

## What works and what doesn't?

Everything works, except:

* No Pak Store
* No Updater

These will be added for the final release.

## Bug reports

Report bugs on [NextUI discord](https://discord.gg/HKd7wqZk3h) in the [h700-stuff channel](https://discord.com/channels/1347893601337737338/1524774502033002526), or open a GitHub issue. GitHub issues are preferred for bugs you can repeat that are specific to NextUI on Anbernic. I do this as a hobby in my free time, so I cannot promise support. Reports about what works and what doesn't are helpful.
