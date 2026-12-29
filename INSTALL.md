# Installing LineageOS 20 OC5-r2 on the Galaxy Tab Active2 (SM-T395, experimental SM-T390)

> **OC5-r2 is withdrawn (29 Dec 2026).** The zip says "Done" but writes nothing, so the tablet bootloops after a wipe. Don't install it. A fixed build is being tested and will be posted in Releases; the steps below are for that build.

## Before you start
- Made for the LTE model, SM-T395 (gtactive2lte). The Wi-Fi SM-T390 is **experimental and untested**: read the SM-T390 section first.
- A clean install erases everything on the tablet. Back up first.
- You need a Windows PC with Odin and Samsung USB drivers, and ideally `adb` (platform-tools).
- Check every download against its `.md5sum` file.

## 1. Allow bootloader unlock
1. Settings > About tablet > tap **Build number** 7 times.
2. Settings > System > Developer options > turn on **OEM unlocking**.

## 2. Install TWRP with Odin
1. Download `twrp-3.7.0_9-0-gtactive2lte.tar.md5` from the [TWRP release](https://github.com/ttabouch12/TWRP_GTA2LTE/releases/tag/v3.7.0_9-0-gtactive2lte).
2. Power off. Hold **Volume Down + Home + Power** to reach Download mode, press **Volume Up** to continue.
3. In Odin: put the file in **AP**, untick **Auto Reboot**, press **Start**.
4. When Odin says **PASS**, hold Volume Down + Power until the screen goes off, then straight away hold **Volume Up + Home + Power** until TWRP appears. If Android boots first, the stock recovery can replace TWRP; just flash it again.

Already have TWRP? Flash `twrp-3.7.0_9-0-gtactive2lte.img` with Install > Install Image > Recovery.

## 3. Clean install
1. In TWRP: **Wipe > Format Data**, type `yes`.
2. **Wipe > Advanced Wipe**: tick Dalvik/ART Cache, System and Cache, swipe.
3. **Reboot > Recovery** once.
4. Copy `lineage-20.0-20261217-gtactive2lte-OC5-r2.zip` to the tablet (MTP, or `adb push <zip> /sdcard/`), or use **Advanced > ADB Sideload** with `adb sideload <zip>`.
5. **Install** the zip. It writes system, vendor (on this ROM the CACHE partition holds /vendor) and boot, and applies the app-compiler fix.
6. Optional root: install `Magisk-v31.1.zip` now (see step 4).
7. Reboot. The first boot takes 5-10 minutes; /data is formatted as F2FS automatically. /data is not encrypted.

## 4. Optional: root with Magisk
1. Install `Magisk-v31.1.zip` in TWRP right after the ROM.
2. After the first boot, install the Magisk app (the same file, renamed to `.apk`, or from Magisk's GitHub releases).
3. Open it and accept **Additional setup**; the tablet reboots.

## 5. Updating from OC5 (keeps your data)
1. In TWRP, install the OC5-r2 zip. No wipe needed.
2. If you use Magisk, install the Magisk zip again before rebooting.

## SM-T390 (Wi-Fi): experimental
Nobody has tested this ROM on an SM-T390 yet. It's the same chip and, as far as I can tell, the same board without the modem, so it should work, but go step by step:

1. **Test TWRP first.** Install TWRP as in step 2. TWRP uses the same kernel board description as the ROM, so if TWRP starts on your T390, the ROM's kernel should too. If TWRP does not start, stop here: your Android 9 still boots normally, and please tell me in the issue.
2. **Back up in TWRP**: Backup > tick **EFS**, Boot and System, and copy the backup folder to your PC. EFS holds your Wi-Fi MAC and serial; keep it safe.
3. Do the clean install (step 3). The installer recognises the T390 from its bootloader version, shows *"SM-T390 (Wi-Fi) detected"*, turns off the modem services and marks the system as having no radio.
4. Before writing anything, the installer checks that your partitions are big enough. If it stops with *"partition layout differs, nothing was written"*, your tablet is unchanged; post the message in the issue.
5. If it doesn't boot: restore your TWRP backup, or flash the SM-T390 stock firmware with Odin.

Please report back either way (what works, what doesn't): that's how this becomes a supported build.
## Why OC5-r2?
- The original OC5 zip's installer crashes on this TWRP (`Updater process ended with signal: 6`, `__next_prime overflow` in the recovery log). OC5-r2 has the same OC5 system, vendor and boot, packed with a simple installer that writes them directly.
- It fixes a bug where apps were never compiled: OC5 set `dalvik.vm.dex2oat-Xmx` to 1024m, and the app compiler then can't reserve its memory and gives up. With the fix (512m), Chrome's cold start went from 3.97 s to 1.75 s on my tablet.
- On OC5 and not ready to reflash? With Magisk root, `su -c "resetprop dalvik.vm.dex2oat-Xmx 512m; cmd package compile -m speed -a"` compiles your current apps. It only lasts until the next reboot (apps installed after that aren't compiled), so OC5-r2 is the real fix.

## Troubleshooting
| Problem | Fix |
|---|---|
| "this zip is for the Galaxy Tab Active2" | Not a Tab Active2; don't flash it. |
| "partition layout differs, nothing was written" | Your partitions don't match OC5's; nothing changed. Report it in the issues. |
| Boot animation for more than 15 minutes | Format Data again and reinstall. |
| TWRP gone after a reboot | Stock recovery replaced it; flash TWRP again and boot straight into it. |

## Going back to stock
Download your model's firmware from SamFw ([SM-T395](https://samfw.com/firmware/SM-T395), [SM-T390](https://samfw.com/firmware/SM-T390)) and flash it with Odin.