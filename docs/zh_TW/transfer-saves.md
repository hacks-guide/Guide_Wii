---
outline: false
---

# Transferring Game Saves

This guide is a repository of information on how to transfer game saves to and from various mediums.

The first row of tabs corresponds to what you are transferring games from, and the second row of tabs corresponds to what you are transferring games to. Each combination has distinct instructions.

::::::: tabs id="from"

:::::: tab From a Wii/vWii

::::: tabs id="to-1"

:::: tab To another Wii/vWii

<!-- From a Wii/vWii to another Wii/vWii -->

## Option I - Data Management

### What you need

- An SD Card formatted to FAT32/MS-DOS

### Instructions

1. Insert your SD card into your Wii/Wii U.
2. In the Wii Menu, select `Wii Options` at the bottom left.
3. Select `Data Management` (if on Wii), `Save Data`, then `Wii`.
4. Select a save you would like to transfer, then select `Copy`.
   - If the `Copy` button is greyed out, you will need to [install Priiloader](priiloader) and enable its `Remove NoCopy Save File Protection` hack in order to disable copy protection.
5. Repeat the previous step for each save you would like to transfer.
6. Once you are finished, put the SD card into your other Wii/Wii U.
7. In the Wii Menu, select `Wii Options` at the bottom left.
8. Select `Data Management` (if on Wii), `Save Data`, then `Wii`.
9. Select the `SD Card` tab at the top right.
10. Select one of the saves you have copied to your SD card, then select `Copy`.
11. Repeat the previous step for each save you have copied to your SD card.

## Option II - SaveGame Manager GX

::: warning

Make sure you have installed [cIOS](cios) before following this!

:::

### What you need

- The Homebrew Channel on both systems
- 一張 SD 卡或 USB 隨身碟
- [SaveGame Manager GX](https://oscwii.org/library/app/SaveGame_Manager_GX)

### Instructions

1. Extract SaveGame Manager GX to the root of your SD card or USB drive, and put it into your source Wii/Wii U.
2. Launch the Homebrew Channel, then launch SaveGame Manager GX.
3. Ensure that the source is set to Wii.
4. Find and select your save, then `Extract`, then `Default`.
   - Repeat this for the rest of the saves you would like to copy.
5. Press the HOME button and exit SaveGame Manager GX.
6. Put the SD card into the target Wii/Wii U.
7. Create a new save file for each game. Create a new save file for each game. This is needed so that SaveGame Manager GX can overwrite it.
8. Launch the Homebrew Channel, and launch SaveGame Manager GX.
9. Ensure that the source is set to your SD or USB.
10. Select each save you copied and click `Install`.

::::

<!-- From a Wii/vWii to Dolphin Emulator -->

:::: tab To Dolphin

## Option I - NAND Backup (Wii)

::: info

By importing your NAND backup into Dolphin, you effectively copy everything on your Wii (at the time of the backup). This also has the benefit of allowing access to <a href="https://wiimmfi.de/">Wiimmfi</a>, as well as carrying over RiiConnect24 patched channels.
If you have already done this, consider the SaveGame Manager GX method to save time.
{: .notice--info}
This also has the benefit of allowing access to [WiiConnect24](wiiconnect24) and [Nintendo Wi-Fi Connection](nintendowfc).

If you have already done this, consider the **SaveGame Manager GX** method below to save time.

:::

### What you need

- [A NAND Backup](nand-backup)
- [Dolphin Emulator](https://dolphin-emu.org/download/)

### Instructions

1. After creating your NAND backup, insert your SD card into your PC and open Dolphin Emulator.
2. Select `Tools > Manage NAND... > Import BootMii NAND Backup`.
3. In the file dialog that opens, go to your SD card and select `nand.bin`.

## Option II - SaveGame Manager GX

::: warning

Make sure you have installed [cIOS](cios) before following this!

:::

### What you need

- The Homebrew Channel on your Wii/vWii
- [SaveGame Manager GX](https://oscwii.org/library/app/SaveGame_Manager_GX)
- 一張 SD 卡或 USB 隨身碟
- [Dolphin Emulator](https://dolphin-emu.org/download/)

### Instructions

1. On your Wii/Wii U, launch the Homebrew Channel, then launch SaveGame Manager GX.
2. Find and select the save you would like to transfer, select `Extract`, then select `Default`.
   - Repeat this for all the saves you would like to transfer.
3. Once you have extracted all your save files, press HOME and exit SaveGame Manager GX.
4. Insert your SD card or USB drive into your PC.
5. Open Dolphin Emulator.
6. Select `Tools > Import Wii Save...`.
7. In the file dialog that opens, go to the `savegames` folder on your SD or USB, and select each `.bin` file inside it.

::: info

Keep in mind that you can only select one at a time, so you must repeat the last step for each `.bin` file.

:::

::::

:::::

::::::

:::::: tab From Dolphin

::::: tabs id="to-2"

<!-- From Dolphin Emulator to another Wii/vWii -->

:::: tab To another Wii/vWii

## Option I - Data Management

### What you need

- An SD Card

### Instructions

1. Open Dolphin Emulator.
2. If you are exporting a select game's save, right-click the game inside the Dolphin window and select `Export Wii Save`.
   - If you are exporting all your Wii saves from Dolphin, select `Tools > Export All Wii Saves`.
3. In the folder dialog that pops up, select your SD card. (Don't go inside any other folder!) (Don't go inside any other folder!)
4. Safely eject your SD card, then put it into your Wii/Wii U.
   - If on a Wii U, be sure to launch Wii Mode.
5. Select the `Wii Options` button at the bottom left.
6. Select `Data Management` (if on Wii), `Save Data`, then `Wii`.
7. Go to the `SD Card` tab at the top right.
8. Select each save that you would like to copy to your Wii/Wii U and select `Copy`.

## Option II - SaveGame Manager GX

::: warning

Make sure you have installed [cIOS](cios) before following this!

:::

### What you need

- The Homebrew Channel on your Wii/vWii
- 一張 SD 卡或 USB 隨身碟
- [SaveGame Manager GX](https://oscwii.org/library/app/SaveGame_Manager_GX)

### Instructions

1. Open Dolphin Emulator.
2. If you are exporting a select game's save, right-click the game inside the Dolphin window and select `Export Wii Save`.
   - If you are exporting all your Wii saves from Dolphin, select `Tools > Export All Wii Saves`.
3. In the folder dialog that pops up, select your SD card/USB drive. (don't go inside any other folder!) (Don't go inside any other folder!)
4. Safely eject your SD card/USB drive, then put it into your Wii/Wii U.
   - If on a Wii U, be sure to launch Wii Mode.
5. Launch the Homebrew Channel, then launch SaveGame Manager GX.
6. Ensure that the source is set to your SD or USB.
7. Select each save and click `Install`.

::::

<!-- From Dolphin Emulator to a GameCube Memory Card -->

:::: tab To a GC MemCard

### What you need

- a Wii with GameCube ports and the Homebrew Channel installed
- 一張 SD 卡或 USB 隨身碟
- [GCMM](https://oscwii.org/library/app/gcmm)

### Instructions

::: info

If Dolphin is set to use a `.raw` memory card, use `Tools > Memory Card Manager` to export your desired saves to `.gci`.

:::

1. Open Dolphin Emulator.

2. In the main menu, select `File > Open User Folder`.

3. In the folder that opens, navigate to `GC > [Save region] > Card A`.

4. Copy the `.gci` files you would like to put on your Memory Card.

5. Create a folder named `MCBACKUP` on your SD card or USB drive, and place the `.gci` files you copied into it.

6. Download and extract GCMM to the root of your SD card or USB drive.

7. Safely eject the SD/USB from your PC, then insert it into your Wii.

8. Launch the Homebrew Channel, then launch GCMM.

9. Select the device you have copied the `.gci` files to.

   ![](/images/homebrew/gcsaves/gcmm-select-device.jpg)

10. Press `+`/`X` to enter Restore mode.

    ![](/images/homebrew/gcsaves/gcmm-menu.jpg)

11. Select the slot that has your Memory card.

    ![](/images/homebrew/gcsaves/gcmm-mem-select.jpg)

12. Select the save you would like to restore.

    - If you would like to restore all the saves in `MCBACKUP`, press `1`/`R`.

    ![](/images/homebrew/gcsaves/gcmm-restore-save.jpg)

13. It should restore the .raw file to your memory card. When restoration is complete, press any button to continue. When restoration is complete, press any button to continue.

::::

<!-- From Dolphin Emulator to Nintendont -->

:::: tab To Nintendont

### Instructions

1. Open Dolphin Emulator and select `Tools > Memory Card Manager` from the main menu.
2. Select the `Open` button next to Slot B.
3. Go to the `saves` folder on your SD card or USB drive, and select the `.raw` file named after the game's ID.
   - If you do not already have a save on Nintendont, select `Create` and set the Card size to 251 blocks.
   - If you are using one memory card for all games, open the `ninmem.raw`/`ninmemj.raw` file on the root of your SD/USB.
4. If Dolphin is storing your saves in a GCI folder (default):
   - Select `Switch to B`.
   - Select `Import`, and navigate to `<REGION>/Card A/`.
   - Select the `.gci` file(s) you would like to import.
   Otherwise, if Dolphin is storing your saves in a `.raw` file, simply select your saves on the left side and select `Copy to B`.

::::

:::::

::::::

:::::: tab From a GC MemCard

::::: tabs id="to-3"

<!-- From a GameCube Memory Card to Dolphin Emulator -->

:::: tab To Dolphin

### What you need

- [GCMM](https://oscwii.org/library/app/gcmm)
- A Wii with GameCube ports

### Instructions

1. Download and extract GCMM to the root of your SD card or USB drive.

2. Safely eject the SD/USB from your PC, then put it into your Wii.

3. Launch the Homebrew Channel, then launch GCMM.

4. Select the device you would like to copy the save file to.

   ![](/images/homebrew/gcsaves/gcmm-select-device.jpg)

5. Press `B` and `-`/`L` and `Y` to enter Raw backup mode.

   ![](/images/homebrew/gcsaves/gcmm-menu.jpg)

6. Select the slot that has your memory card.

   ![](/images/homebrew/gcsaves/gcmm-mem-select.jpg)

7. When the dump is complete, press any key to continue.

8. Press HOME/START to exit GCMM.

9. Insert your SD card/USB drive into your PC.

10. Open Dolphin Emulator, and select `Tools > Memory Card Manager` from the main menu.

11. Click `Open` next to slot B.

12. Go into the `MCBACKUP` folder on your SD/USB, and open the newly created `.raw` file.

13. Click `Switch to B`.

14. If Dolphin is set to store saves in a GCI folder (default):
    - Select the saves you would like to copy.
    - Click `Export as .gci`.
    - Export the `.gci` files to `<REGION>/Card A/`.

15. Otherwise, if Dolphin is set to store saves in a `.raw` file,
    - Select the saves you would like to copy.
    - Click `Copy to A`.

::::

<!-- From a GameCube Memory Card to Nintendont -->

:::: tab To Nintendont

### What you need

- [GCMM](https://oscwii.org/library/app/gcmm)
- A Wii with GameCube ports

### Instructions

1. Download and extract GCMM to the root of your SD card or USB drive.

2. Safely eject the SD/USB from your PC, then put it into your Wii.

3. Launch the Homebrew Channel, then launch GCMM.

4. Select the device you would like to copy the save file to.

   ![](/images/homebrew/gcsaves/gcmm-select-device.jpg)

5. Press `B` and `-`/`L` and `Y` to enter Raw backup mode.

   ![](/images/homebrew/gcsaves/gcmm-menu.jpg)

6. Select the slot that has your memory card.

   ![](/images/homebrew/gcsaves/gcmm-mem-select.jpg)

7. When the dump is complete, press any key to continue.

8. Press HOME/START to exit GCMM.

9. Insert your SD card/USB drive into your PC.

10. Copy the `.raw` file inside `MCBACKUP` to the root of the device used for Nintendont and name it `ninmem.raw`.
    - If your games are Japanese, Nintendont will use `ninmemj.raw`, because Japanese games do not play very nicely when there are other region saves present.

11. Launch Nintendont and set Memcard emulation to `multi [ ? ]`

::::

<!-- From a GameCube Memory Card to another GameCube Memory Card -->

:::: tab To a GC MemCard

### What you need

- A Wii with GameCube ports

### Instructions

1. Insert both memory cards into your Wii.

2. Launch the Wii menu and select the Wii Options button at the bottom left.

   ![](/images/wii/wii-options.png)

3. Select `Data Management > Save Data > Nintendo GameCube`.

4. Select the save you would like to copy and select `Copy`.

   ![](/images/homebrew/gcsaves/gc-data-management.png)

::::

:::::

::::::

:::::: tab From Nintendont

::::: tabs id="to-4"

<!-- From Nintendont to Dolphin Emulator -->

:::: tab To Dolphin

### What you need

- [Dolphin Emulator](https://dolphin-emu.org/download/)

### Instructions

1. Insert your SD card or USB drive into your PC.
2. Open Dolphin Emulator, and select `Tools > Memory Card Manager` from the main menu.
3. Click `Open` next to slot B.
4. Navigate to the `saves` folder on your SD/USB, and open the `.raw` file named after the game ID of your game.
5. Click `Switch to B`.
6. If Dolphin is set to store saves in a GCI folder (default):
   - Select the saves you would like to copy.
   - Click `Export as .gci`.
   - Export the `.gci` files to `<REGION>/Card A/`.
7. Otherwise, if Dolphin is set to store saves in a `.raw` file:
   - Select the saves you would like to copy.
   - Click `Copy to A`.

::::

<!-- From Nintendont to a GameCube Memory Card -->

:::: tab To a GC MemCard

### What you need

- The Homebrew Channel installed on your Wii
- 一張 SD 卡或 USB 隨身碟
- [GCMM](https://oscwii.org/library/app/gcmm)

### Individual memcards (.gci files)

1. Insert your SD card or USB drive into your PC.

2. Create a folder named `MCBACKUP`.

3. Copy the `.gci` files inside the `saves` folder to the `MCBACKUP` folder.

4. Download and extract GCMM to the root of your SD card or USB drive.

5. Safely eject the SD/USB from your PC, then insert it into your Wii.

6. Launch the Homebrew Channel, then launch GCMM.

7. Select the device you have copied the `.gci` files to.

   ![](/images/homebrew/gcsaves/gcmm-select-device.jpg)

8. Press `+`/`X` to enter Restore mode.

   ![](/images/homebrew/gcsaves/gcmm-menu.jpg)

9. Select the slot that has your Memory card.

   ![](/images/homebrew/gcsaves/gcmm-mem-select.jpg)

10. Select the save you would like to restore.

    - If you would like to restore all the saves in `MCBACKUP`, press `1`/`R`.

    ![](/images/homebrew/gcsaves/gcmm-restore-save.jpg)

11. It should restore the .raw file to your memory card. When restoration is complete, press any button to continue. When restoration is complete, press any button to continue.

::::

:::::

::::::

:::::::

---

[← Return to Site Navigation](site-navigation){.btn .btn-solid}
