---
outline: false
---

# A játék mentések átvitele

This guide is a repository of information on how to transfer game saves to and from various mediums.

The first row of tabs corresponds to what you are transferring games from, and the second row of tabs corresponds to what you are transferring games to. Each combination has distinct instructions.

::::::: tabs id="from"

:::::: tab From a Wii/vWii

::::: tabs id="to-1"

:::: tab To another Wii/vWii

<!-- From a Wii/vWii to another Wii/vWii -->

## Option I - Data Management

### Követelmények

- An SD Card formatted to FAT32/MS-DOS

### Lépések

1. Helyezd be az SD kártyát a Wii/Wii U-ba.
2. In the Wii Menu, select `Wii Options` at the bottom left.
3. Select `Data Management` (if on Wii), `Save Data`, then `Wii`.
4. Select a save you would like to transfer, then select `Copy`.
   - If the `Copy` button is greyed out, you will need to [install Priiloader](priiloader) and enable its `Remove NoCopy Save File Protection` hack in order to disable copy protection.
5. Ismételd meg az előző lépést minden egyes átvinni kívánt mentés esetében.
6. Ha befejezted, tedd be az SD-kártyát a másik Wii/Wii U készülékedbe.
7. In the Wii Menu, select `Wii Options` at the bottom left.
8. Select `Data Management` (if on Wii), `Save Data`, then `Wii`.
9. Select the `SD Card` tab at the top right.
10. Select one of the saves you have copied to your SD card, then select `Copy`.
11. Ismételd meg az előző lépést minden egyes SD-kártyára másolt mentésnél.

## Option II - SaveGame Manager GX

::: warning

Make sure you have installed [cIOS](cios) before following this!

:::

### Követelmények

- A Homebrew Channel csatornára mindkét rendszeren
- Egy SD kártya vagy USB drive
- [SaveGame Manager GX](https://oscwii.org/library/app/SaveGame_Manager_GX)

### Lépések

1. Csomagold ki a SaveGame Manager GX-et az SD-kártya vagy USB-meghajtó gyökerébe, és helyezd be a forrás Wii/Wii U-ba.
2. Indítsd el a Homebrew Channel csatornát, majd indítsd el a SaveGame Manager GX-et.
3. Győződj meg róla, hogy a forrás Wii-re van állítva.
4. Find and select your save, then `Extract`, then `Default`.
   - Ismételd meg ezt a többi mentésnél is, amit másolni szeretnél.
5. Nyomd meg a HOME gombot, és lépj ki a SaveGame Manager GX-ből.
6. Tedd az SD-kártyát a cél Wii/Wii U-ba.
7. Hozz létre egy új mentési fájlt minden egyes játékhoz. Erre azért van szükség, hogy a SaveGame Manager GX felül tudja írni azt.
8. Indítsd el a Homebrew Channel csatornát, és indítsa el a SaveGame Manager GX-et.
9. Győződj meg róla, hogy a forrásként az SD vagy az USB van beállítva.
10. Select each save you copied and click `Install`.

::::

<!-- From a Wii/vWii to Dolphin Emulator -->

:::: tab To Dolphin

## Option I - NAND Backup (Wii)

::: info

A NAND mentés Dolphinba történő importálásával gyakorlatilag mindent átmásolsz a Wii-n (a mentés időpontjában).
This also has the benefit of allowing access to [WiiConnect24](wiiconnect24) and [Nintendo Wi-Fi Connection](nintendowfc).

If you have already done this, consider the **SaveGame Manager GX** method below to save time.

:::

### Követelmények

- [A NAND Backup](nand-backup)
- [Dolphin Emulator](https://dolphin-emu.org/download/)

### Lépések

1. After creating your NAND backup, insert your SD card into your PC and open Dolphin Emulator.
2. Select `Tools > Manage NAND... > Import BootMii NAND Backup`.
3. In the file dialog that opens, go to your SD card and select `nand.bin`.

## Option II - SaveGame Manager GX

::: warning

Make sure you have installed [cIOS](cios) before following this!

:::

### Követelmények

- A Homebrew Channel csatornára a Wii/vWii-den
- [SaveGame Manager GX](https://oscwii.org/library/app/SaveGame_Manager_GX)
- Egy SD kártya vagy USB drive
- [Dolphin Emulator](https://dolphin-emu.org/download/)

### Lépések

1. A Wii/Wii U-on indítsd el a Homebrew Channel csatornát, majd indítsd el a SaveGame Manager GX-et.
2. Find and select the save you would like to transfer, select `Extract`, then select `Default`.
   - Repeat this for all the saves you would like to transfer.
3. Ha az összes mentési fájlt kicsomagoltad, nyomd meg a HOME gombot, és lépj ki a SaveGame Manager GX-ből.
4. Csatlakoztasd a pendrive-ot vagy az SD kártyát a PC-dhez.
5. Indítsd el a Dolphin Emulátort.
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

### Követelmények

- An SD Card

### Lépések

1. Indítsd el a Dolphin Emulátort.
2. If you are exporting a select game's save, right-click the game inside the Dolphin window and select `Export Wii Save`.
   - If you are exporting all your Wii saves from Dolphin, select `Tools > Export All Wii Saves`.
3. A felugró mappa párbeszédpanelen válaszd ki az SD-kártyát. (Ne menj bele más mappába!)
4. Biztonságosan válaszd le az SD-kártyát, majd tedd be a Wii/Wii U-ba.
   - Ha Wii U-n vagy, mindenképpen indítsd el a Wii Mode-ot.
5. Select the `Wii Options` button at the bottom left.
6. Select `Data Management` (if on Wii), `Save Data`, then `Wii`.
7. Go to the `SD Card` tab at the top right.
8. Select each save that you would like to copy to your Wii/Wii U and select `Copy`.

## Option II - SaveGame Manager GX

::: warning

Make sure you have installed [cIOS](cios) before following this!

:::

### Követelmények

- A Homebrew Channel csatornára a Wii/vWii-den
- Egy SD kártya vagy USB drive
- [SaveGame Manager GX](https://oscwii.org/library/app/SaveGame_Manager_GX)

### Lépések

1. Indítsd el a Dolphin Emulátort.
2. If you are exporting a select game's save, right-click the game inside the Dolphin window and select `Export Wii Save`.
   - If you are exporting all your Wii saves from Dolphin, select `Tools > Export All Wii Saves`.
3. A felugró mappa párbeszédpanelen válaszd ki az SD-kártyát/USB drive-ot. (Ne menj bele más mappába!)
4. Biztonságosan válaszd le az SD-kártyát/USB drive-ot, majd tedd be a Wii/Wii U-ba.
   - Ha Wii U-n vagy, mindenképpen indítsd el a Wii Mode-ot.
5. Indítsd el a Homebrew Channel csatornát, majd indítsd el a SaveGame Manager GX-et.
6. Győződj meg róla, hogy a forrásként az SD vagy az USB van beállítva.
7. Select each save and click `Install`.

::::

<!-- From Dolphin Emulator to a GameCube Memory Card -->

:::: tab To a GC MemCard

### Követelmények

- egy Wii, GameCube portokkal és a Homebrew Channel telepítéssel
- Egy SD kártya vagy USB drive
- [GCMM](https://oscwii.org/library/app/gcmm)

### Lépések

::: info

If Dolphin is set to use a `.raw` memory card, use `Tools > Memory Card Manager` to export your desired saves to `.gci`.

:::

1. Indítsd el a Dolphin Emulátort.

2. In the main menu, select `File > Open User Folder`.

3. In the folder that opens, navigate to `GC > [Save region] > Card A`.

4. Copy the `.gci` files you would like to put on your Memory Card.

5. Create a folder named `MCBACKUP` on your SD card or USB drive, and place the `.gci` files you copied into it.

6. Töltsd le és csomagold ki a GCMM-et az SD-kártya vagy USB-meghajtó gyökerébe.

7. Biztonságosan válaszd le az SD kártyát/USB drive-ot a számítógépről, majd helyezd be a Wii-be.

8. Indítsd el a Homebrew Channel csatornát, majd indítsd el a GCMM-et.

9. Select the device you have copied the `.gci` files to.

   ![](/images/homebrew/gcsaves/gcmm-select-device.jpg)

10. Press `+`/`X` to enter Restore mode.

    ![](/images/homebrew/gcsaves/gcmm-menu.jpg)

11. Válaszd ki a memóriakártyát tartalmazó slot-ot.

    ![](/images/homebrew/gcsaves/gcmm-mem-select.jpg)

12. Válaszd ki a visszaállítani kívánt mentést.

    - If you would like to restore all the saves in `MCBACKUP`, press `1`/`R`.

    ![](/images/homebrew/gcsaves/gcmm-restore-save.jpg)

13. Amikor a visszaállítás megtörtént, nyomj tetszőleges gombot a folytatáshoz.

::::

<!-- From Dolphin Emulator to Nintendont -->

:::: tab To Nintendont

### Lépések

1. Open Dolphin Emulator and select `Tools > Memory Card Manager` from the main menu.
2. Select the `Open` button next to Slot B.
3. Go to the `saves` folder on your SD card or USB drive, and select the `.raw` file named after the game's ID.
   - If you do not already have a save on Nintendont, select `Create` and set the Card size to 251 blocks.
   - If you are using one memory card for all games, open the `ninmem.raw`/`ninmemj.raw` file on the root of your SD/USB.
4. Ha a Dolphin a mentéseket egy GCI mappában tárolja (alapértelmezett):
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

### Követelmények

- [GCMM](https://oscwii.org/library/app/gcmm)
- Egy Wii GameCube portokkal

### Lépések

1. Töltsd le és csomagold ki a GCMM-et az SD-kártya vagy USB-meghajtó gyökerébe.

2. Biztonságosan válaszd le az SD kártyát/USB drive-ot a számítógépről, majd helyezd be a Wii-be.

3. Indítsd el a Homebrew Channel csatornát, majd indítsd el a GCMM-et.

4. Válaszd ki az eszközt, amire mentés fájlt másolnád.

   ![](/images/homebrew/gcsaves/gcmm-select-device.jpg)

5. Press `B` and `-`/`L` and `Y` to enter Raw backup mode.

   ![](/images/homebrew/gcsaves/gcmm-menu.jpg)

6. Válaszd ki a memóriakártyát tartalmazó slot-ot.

   ![](/images/homebrew/gcsaves/gcmm-mem-select.jpg)

7. Amikor a dump megtörtént, nyomj tetszőleges gombot a folytatáshoz.

8. Nyomj HOME/START gombot a GCMM-ből való kilépéshez.

9. Csatlakoztasd az SD kártyát/USB driveot az PC-dhez.

10. Open Dolphin Emulator, and select `Tools > Memory Card Manager` from the main menu.

11. Click `Open` next to slot B.

12. Go into the `MCBACKUP` folder on your SD/USB, and open the newly created `.raw` file.

13. Click `Switch to B`.

14. Ha a Dolphin úgyvan beálltva, hogy a mentéseket egy GCI mappában tárolja (alapértelmezett):
    - Válaszd ki a másolni kívánt mentéseket.
    - Click `Export as .gci`.
    - Export the `.gci` files to `<REGION>/Card A/`.

15. Otherwise, if Dolphin is set to store saves in a `.raw` file,
    - Válaszd ki a másolni kívánt mentéseket.
    - Click `Copy to A`.

::::

<!-- From a GameCube Memory Card to Nintendont -->

:::: tab To Nintendont

### Követelmények

- [GCMM](https://oscwii.org/library/app/gcmm)
- Egy Wii GameCube portokkal

### Lépések

1. Töltsd le és csomagold ki a GCMM-et az SD-kártya vagy USB-meghajtó gyökerébe.

2. Biztonságosan válaszd le az SD kártyát/USB drive-ot a számítógépről, majd helyezd be a Wii-be.

3. Indítsd el a Homebrew Channel csatornát, majd indítsd el a GCMM-et.

4. Válaszd ki az eszközt, amire mentés fájlt másolnád.

   ![](/images/homebrew/gcsaves/gcmm-select-device.jpg)

5. Press `B` and `-`/`L` and `Y` to enter Raw backup mode.

   ![](/images/homebrew/gcsaves/gcmm-menu.jpg)

6. Válaszd ki a memóriakártyát tartalmazó slot-ot.

   ![](/images/homebrew/gcsaves/gcmm-mem-select.jpg)

7. Amikor a dump megtörtént, nyomj tetszőleges gombot a folytatáshoz.

8. Nyomj HOME/START gombot a GCMM-ből való kilépéshez.

9. Csatlakoztasd az SD kártyát/USB driveot az PC-dhez.

10. Copy the `.raw` file inside `MCBACKUP` to the root of the device used for Nintendont and name it `ninmem.raw`.
    - If your games are Japanese, Nintendont will use `ninmemj.raw`, because Japanese games do not play very nicely when there are other region saves present.

11. Launch Nintendont and set Memcard emulation to `multi [ ? ]`

::::

<!-- From a GameCube Memory Card to another GameCube Memory Card -->

:::: tab To a GC MemCard

### Követelmények

- Egy Wii GameCube portokkal

### Lépések

1. Csatlakoztasd mindkettő memória kártyát a Wii-dhez.

2. Indtsd el a Wii Menu-t és válaszd a Wii Options-t baloldalt alul.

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

### Követelmények

- [Dolphin Emulator](https://dolphin-emu.org/download/)

### Lépések

1. Csatlakoztasd a pendrive-ot vagy az SD kártyát a PC-dhez.
2. Open Dolphin Emulator, and select `Tools > Memory Card Manager` from the main menu.
3. Click `Open` next to slot B.
4. Navigate to the `saves` folder on your SD/USB, and open the `.raw` file named after the game ID of your game.
5. Click `Switch to B`.
6. Ha a Dolphin úgyvan beálltva, hogy a mentéseket egy GCI mappában tárolja (alapértelmezett):
   - Válaszd ki a másolni kívánt mentéseket.
   - Click `Export as .gci`.
   - Export the `.gci` files to `<REGION>/Card A/`.
7. Otherwise, if Dolphin is set to store saves in a `.raw` file:
   - Válaszd ki a másolni kívánt mentéseket.
   - Click `Copy to A`.

::::

<!-- From Nintendont to a GameCube Memory Card -->

:::: tab To a GC MemCard

### Követelmények

- A Homebrew Channel telepíítésre került a Wii-odra
- Egy SD kártya vagy pendrive
- [GCMM](https://oscwii.org/library/app/gcmm)

### Független memóriakártyák (.gci files)

1. Csatlakoztasd a pendrive-ot vagy az SD kártyát a PC-dhez.

2. Create a folder named `MCBACKUP`.

3. Copy the `.gci` files inside the `saves` folder to the `MCBACKUP` folder.

4. Töltsd le és csomagold ki a GCMM-et az SD-kártya vagy USB-meghajtó gyökerébe.

5. Biztonságosan válaszd le az SD kártyát/USB drive-ot a számítógépről, majd helyezd be a Wii-be.

6. Indítsd el a Homebrew Channel csatornát, majd indítsd el a GCMM-et.

7. Select the device you have copied the `.gci` files to.

   ![](/images/homebrew/gcsaves/gcmm-select-device.jpg)

8. Press `+`/`X` to enter Restore mode.

   ![](/images/homebrew/gcsaves/gcmm-menu.jpg)

9. Válaszd ki a memóriakártyát tartalmazó slot-ot.

   ![](/images/homebrew/gcsaves/gcmm-mem-select.jpg)

10. Válaszd ki a visszaállítani kívánt mentést.

    - If you would like to restore all the saves in `MCBACKUP`, press `1`/`R`.

    ![](/images/homebrew/gcsaves/gcmm-restore-save.jpg)

11. Amikor a visszaállítás megtörtént, nyomj tetszőleges gombot a folytatáshoz.

::::

:::::

::::::

:::::::

---

[← Vissza a tartalomjegyzékhez](site-navigation){.btn .btn-solid}
