---
outline: false
---

# Wii- és GameCube-játékok dumpolása

Ezen az oldalon megismerkedhetsz a GameCube-/Wii-játéklemezek dumpolásával SD kártyára vagy USB drive-ra.

## Dumping Compatibility

::: warning

All consoles other than the original Wii **cannot** dump GameCube discs. This is because the Wii Family Edition, the Wii U, and the Wii mini all have optical drives incapable of reading the discs in firmware, in addition to 8cm disc rejection mechanisms in the front loading consoles. The only exception is if a disc drive from the original Wii is swapped into a Wii Family Edition.

:::

The success of the disc dumping process depends on a variety of factors, including but not limited to the below:

- The model and type of optical drive in your console
- The condition of the disc to be dumped
- The condition of your optical drive

Factors like dust build-up or a lack of care can put a Wii's optical disc drive laser on the brink of expected functionality; in turn, this may result in intermittent errors in CleanRip (as it requires stability for the dumping process).

For dual-layer discs, this problem is amplified. Your console may very well read single-layer and GameCube discs fine, but when inserting a dual-layer disc, it may make a characteristic sound (such as a "thunk thunk thunk" pattern) before yielding a read error. This may indicate an optical drive laser that is beginning to fail OR one that has slight obstruction from dust or other debris; this is because optical drives require extra power and focus to optimally read dual-layer discs.

A game that functions fine when playing may not be able to be dumped, particularly if it has many scratches. It may also result in a game dump with a slightly different MD5 checksum than what is in the Redump database due to very slight read discrepancies.

## Dumping Process

### Követelmények

- An SD card or USB drive with ample free space (1.3 GB for GameCube discs, 4.7 GB for single-layer Wii discs, 8.5 GB for dual-layer Wii discs)
- [CleanRip](https://oscwii.org/library/app/cleanrip)

### I. rész - Előkészületek

1. Kapcsold ki a konzolod.

2. Csatlakoztasd a pendrive-ot vagy az SD kártyát a számítógépedbe!

3. Másold át az `apps` mappát a CleanRip `.zip` fájlból az SD kártya vagy az USB drive gyökerébe.

4. Csatlakoztasd az SD kártyát vagy a pendrive-ot a konzolodba!

5. Power on your console and launch the Homebrew Channel.

6. Indítsd el a homebrew listáról a CleanRip-et.

   ![](/images/homebrew/CleanRip/hbc-select.png)

7. Press the `A` button to accept the software disclaimer.

   ![](/images/homebrew/CleanRip/software-disclaimer.png)

8. Amikor a program megkérdezi, hogy „Enable checksum calculations?”, válaszolj igennel (`Yes`).

   ![](/images/homebrew/CleanRip/checksum.png)

9. Select your device that you would like to dump the game data to.

   - Read Only reads a disc in its entirety and validates it against CleanRip's internal Redump checksum database.

   ![](/images/homebrew/CleanRip/device.png)

10. Select the filesystem type of the device (should be FAT in most cases).

    ![](/images/homebrew/CleanRip/filesystem.png)

11. Ensure that your device is connected to the system and press the `A` button to proceed.

    ![](/images/homebrew/CleanRip/insertdevice.png)

12. CleanRip will prompt you to download DAT files from redump.info (used for verifying game dumps against known clean dumps). If you are not connected to the Internet, you can select `No`. Most users will want to select `Yes`.

    - If you have already downloaded DAT files before, CleanRip will ask you if you would like to update these files, which you can choose at your discretion.

    ![](/images/homebrew/CleanRip/redump.png)

13. Insert the game disc you would like to dump, and press `A` to continue.

    ![](/images/homebrew/CleanRip/insertdisc.png)

### Section II - Dumping a Disc

:::details Dual-Layer Wii Discs

Information is taken directly from the [Dolphin Wiki](https://wiki.dolphin-emu.org/index.php?title=Category:Dual_Layer_Disc_games).

- Disney Infinity
- The Last Story
- Metroid: Other M
- Metroid Prime: Trilogy
- Miburi & Teburi
- Raving Rabbids Party Collection
- Sakura Wars: So Long, My Love
- Samurai Warriors 3
- Sengoku Musou 3 Moushouden
- Super Smash Bros. Brawl
- The Hip Hop Dance Experience
- Xenoblade Chronicles
- Zumba Fitness: World Party

:::

::: warning

Ha a program hibát ír ki, ellenőrizd, hogy a dumpolni kívánt lemez tiszta-e és, hogy a konzol be tudja-e olvasni. Lehetséges, hogy ezt a hibát a program akkor is kiírja, ha egyébként tudsz játszani a játékkal. If the error persists, attempt another disc or console to troubleshoot.

:::

::: warning

If CleanRip fails to detect your disc type properly, it will ask you to select the correct type before proceeding.

:::

Choose the section below according to what disc you are attempting to dump.

::::: tabs

:::: tab Wii Disc (Single Layer)

1. You will be prompted to choose settings for the Wii disc ripper. Most users should leave these settings alone and proceed.

   ![](/images/homebrew/CleanRip/wiisettings.png)

2. You will be prompted to choose if your disc is an unlicensed Datel disc. Most users should select `No`.

   ![](/images/homebrew/CleanRip/dateldisc.png)

3. You will be asked if you would like to remember settings for future usage in the current session. Most users should select `No`.

   ![](/images/homebrew/CleanRip/rmbsettings.png)

4. The disc will begin the dumping process. Please wait patiently for this process to conclude as it requires reading and dumping all 4.7 GB of the DVD. You should expect a 15-25 minute wait time based on read speeds.

   ![](/images/homebrew/CleanRip/wiiprogress.png)

5. Once the disc dumping process has concluded, CleanRip will notify you and output the MD5 checksum of the completed dump. Press `A` to proceed.

   ![](/images/homebrew/CleanRip/wiidumpcomplete.png)

6. You will be asked if you would like to dump another disc. Press `A` to repeat the process, or `B` to exit the program.

   ![](/images/homebrew/CleanRip/dumpagain.png)

::::

:::: tab Wii Disc (Dual Layer)

1. You will be prompted to choose settings for the Wii disc ripper. Most users should leave these settings alone and proceed.

   ![](/images/homebrew/CleanRip/wiisettings.png)

2. You will be prompted to choose if your disc is an unlicensed Datel disc. Most users should select `No`.

   ![](/images/homebrew/CleanRip/dateldisc.png)

3. You will be asked if you would like to remember settings for future usage in the current session. Most users should select `No`.

   ![](/images/homebrew/CleanRip/rmbsettings.png)

4. The disc will begin the dumping process. Please wait patiently for this process to conclude as it requires reading and dumping all 8.5 GB of the DVD. You should expect a 30-40 minute wait time based on read speeds.

   ![](/images/homebrew/CleanRip/dualwiiprogress.png)

5. Once the disc dumping process has concluded, CleanRip will notify you and output the MD5 checksum of the completed dump. Press `A` to proceed.

   ![](/images/homebrew/CleanRip/dualwiidumpcomplete.png)

6. You will be asked if you would like to dump another disc. Press `A` to repeat the process, or `B` to exit the program.

   ![](/images/homebrew/CleanRip/dumpagain.png)

::::

:::: tab GameCube Disc

1. You will be prompted to choose if your disc is an unlicensed Datel disc. Most users should select `No`.

   ![](/images/homebrew/CleanRip/dateldisc.png)

2. You will be asked if you would like to remember settings for future usage in the current session. Most users should select `No`.

   ![](/images/homebrew/CleanRip/rmbsettings.png)

3. The disc will begin the dumping process. Please wait patiently for this process to conclude as it requires reading and dumping all 1.3 GB of the mini DVD. You should expect an 8-13 minute wait time based on read speeds.

   ![](/images/homebrew/CleanRip/gcprogress.png)

4. Once the disc dumping process has concluded, CleanRip will notify you and output the MD5 checksum of the completed dump. Press `A` to proceed.

   ![](/images/homebrew/CleanRip/gcdumpcomplete.png)

5. You will be asked if you would like to dump another disc. Press `A` to repeat the process, or `B` to exit the program.

   ![](/images/homebrew/CleanRip/dumpagain.png)

::::

:::::

---

::: tip

**Visszatérhetsz a tartalomjegyzékhez vagy folytathatod a Wii és GameCube mentések kezelésével, hogy csökkentsd a dumpok méretét és kezeld a játékaid.**

[← Return to Site Navigation](site-navigation){.btn .btn-solid} [Continue to Managing Wii and GameCube Backups →](backups){.btn .btn-solid}

:::
