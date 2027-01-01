# Restaurar la NAND de la Wii a su estado original

This guide details how to create a stock NAND for your Wii system using a program called Ohneschwanzenegger. Unlike the `Format Wii System Memory` option in the Wii settings, this will completely wipe any changes to the NAND by downloading a stock Wii System Menu from NUS servers. If followed correctly, the Wii should have no homebrew left on the system, stock IOSes, and boot up to a factory setup screen when the NAND is flashed.

Please note that this program **needs** an existing (even bricked!) NAND backup to function, as it needs to have a copy of the first 8 blocks of NAND, a bad blocks list, and AES/HMAC keys.

::: info

Do not attempt this tutorial on the Wii U's vWii.

:::

::: danger

The instructions detailed in this guide **WILL ERASE YOUR WII SYSTEM MEMORY** and should only be considered as a **LAST RESORT** or if you are trying to do any of the following:

- Restore the Wii to a state comparable to when it left the factory.
- Fix a brick where you do not have a functional NAND backup or access to the Homebrew Channel but can still make one using BootMii.
- You are unable to revert certain changes to the Wii System Memory such as all cIOS with DARKCORP.

:::

::: danger

If you are formatting your Wii because:

- You want to re-mod it
- You want to update outdated homebrew and/or cIOS
- You want to change SD cards
- Your SD card was lost or corrupted
- One of your games is broken
- One of your homebrew applications is broken
- Your console is unable to boot to the System Menu
- You want to update your System Menu version

<u>**STOP!!!**</u> Formatting your Wii is an unnecessary risk that will at best waste your time and at worst [**BRICK**](bricks#low-level-brick) your console!

If you are trying to [update your Wii to 4.3U](update) with homebrew or update outdated homebrew/IOS, you most likely do not need to follow this guide. Instead, you can use a tool like the SysCheck Updater Wizard built into [ModMii](modmii#syscheck-updater-wizard). If you are confused about this process, consider joining the [Nintendo Homebrew Discord](https://discord.gg/C29hYvh) and going to the `#wii-vwii-assistance` channel.

:::

## Requisitos

- An SD card with a minimum 512MB of free space (1GB or more recommended), [formatted to FAT32/MS-DOS](https://wiki.hacks.guide/wiki/Formatting_an_SD_card)
- A [NAND backup](nand-backup) from the specific system you are trying to flash
- A Windows computer with an Internet connection
- [Ohneschwanzenegger](https://raw.githubusercontent.com/modmii/modmii.github.io/master/temp/ohneschwanzenegger.zip)
- [Nand BIN Checker](/assets/files/nandBinCheck.zip)

## Instrucciones

### Section I - Preparation

1. Start Ohneschwanzenegger. You may get a Windows SmartScreen prompt, this is a false positive and you can run the program anyway by pressing `More info` and `Run anyway`.

2. Press the `Local Cache` button, create a new folder for the NUS cache to be output in, and then press OK. An example folder is given below.

    ![](/images/factory-reset/nuscache.png)

3. Press `Nand Dump` on the toolbar, and then press `New nand`. This should open a pop-up window where you can adjust parameters for a new NAND dump. Press the large `Existing Nand...` button and find your existing NAND dump from your Wii.

    ![](/images/factory-reset/newnand.png)

4. This will fill in information such as the keys, Boot 1/2, and your bad blocks automatically. Change _only_ the Destination box to `./blankNand.bin`, which will output the NAND to the program folder with the name `blankNand.bin`. Then, press OK.

    ![](/images/factory-reset/renamenand.png)

### Section II - Creating a Blank NAND

1. Now that the NAND is loaded into the program, select `Content` on the toolbar and then press Format. This will initialize your _blank_ NAND, not your backup NAND.

    ![](/images/factory-reset/formatnand.png)

2. Select the top left text box in the program and type in the Wii System Menu version that you need the NAND to have. Note that this should optimally be 4.3 (examples: `4.3E`, `4.3U`, `4.3J`, `4.3K`).

    ![](/images/factory-reset/sysmenu.png)

3. Once you have confirmed you have entered the version of the menu that you want, press enter or `Get It!`. This will begin downloading the menu from NUS servers, with the progress displayed in the program.

    ![](/images/factory-reset/menudownload.png)

4. Once the menu has finished downloading, a pop-up will display showing the settings appended to the NAND. It will be autofilled with what was in your NAND, although the serial number may be incorrect. You can edit this if you would like, otherwise leave everything as-is and press OK.

    ![](/images/factory-reset/settings.png)

5. Next, press `Content` on the taskbar and press `Write meta entries`. Then, go back to the menu and press `Flush`. You may then close the window.

    ![](/images/factory-reset/finalsteps.png)

### Section III - Verifying the NAND

1. If NAND Bin Checker is not already in the same folder as Ohneschwanzenegger, copy it there now. Then, open a terminal in that folder. Run the following command: `.\nandBinCheck.exe .\blankNand.bin`. If you named the NAND something else, adjust the command accordingly. The program will then check the validity of the NAND.

    ![](/images/factory-reset/nandcheck.png)

2. If all is well, the result should look similar to the below. If there are _any_ errors that stand out, **DO NOT** use this NAND, as it may damage or permanently brick your Wii. If you continue to get errors on further attempts, join the [Nintendo Homebrew Discord](https://discord.gg/C29hYvh) and go to the `#wii-vwii-assistance` channel for assistance.

    ![](/images/factory-reset/nandcheckresult.png)

3. Move the `blankNand.bin` to your Wii SD card and rename it to `nand.bin` so that it can be flashed by BootMii. Remember not to overwrite your existing NAND!

    ![](/images/factory-reset/nandname.png)

---

::: tip

**Now that you have a blank NAND, you can restore it on your Wii using BootMii.**

[Continue to BootMii Recovery →](bootmiirecover){.btn .btn-solid}

:::
