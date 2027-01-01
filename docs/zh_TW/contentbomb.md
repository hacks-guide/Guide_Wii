# Contentbomb

Contentbomb is an exploit for the Wii that is triggered using the SD Card Channel Management menu. It is compatible with Wii menu versions 2.0 through 4.3 in all regions, and can be triggered using a single universal binary for all version/region combinations. Contentbomb additionally supports all versions of the vWii menu.

This exploit can also be used to mod several consoles at once using the same files, as it requires no console unique information to execute.

::: info

For instructions on how to format your SD card correctly, please see [this guide](https://wiki.hacks.guide/wiki/Formatting_an_SD_card). If you have problems formatting as FAT32, it is highly recommended that you check it.

SD cards larger than 2GB will not work on Wii Menu versions before 4.0.

:::

:::details Technical Information

Contentbomb was discovered around September 2026 as part of the development of the GameCube and Wii emulator [Gecko](https://github.com/ioncodes/gecko). The author of both the exploit and the aforementioned emulator is Layle (also known as ioncodes). Contentbomb targets the Yaz0 decompression algorithm used on the SD Card Channel Management menu via specially crafted channel icons. Those channel icons trigger a buffer overflow that corrupts surrounding metadata, leading to arbitrary code execution. The code execution payload is triggered by exiting the menu, which allows you to choose whether to execute boot.elf on the SD card (or boot.dol as fallback).

For a much more detailed technical breakdown, see Layle's [first](https://layle.me/posts/contentbomb/) and [second](https://layle.me/posts/contentbomb-update/) blog posts. You can also view the exploit's [source code](https://github.com/ioncodes/wii-exploits) or visit Layle's [Twitter](https://x.com/layle_ctf).

:::

## 操作說明

- A Wii or vWii on a supported version
- An SD card [formatted to FAT32/MS-DOS](https://wiki.hacks.guide/wiki/Formatting_an_SD_card)
- The latest version of [Contentbomb](https://github.com/ioncodes/wii-exploits/releases/tag/latest)

### Section I - Prep Work

1. Insert the SD card that you will use to launch the exploit into your computer.
    - Ensure that your SD card has its lock switch in the unlocked position; this both ensures that the files will copy on your computer, and that it will work on the Wii!
2. Download `Contentbomb [Universal].zip` using the link above.

    ![](/images/exploits/contentbomb/cb-dl.png)

3. Copy the contents of the `.zip` to the root of your SD card.
    - If your SD card has existing data, there is no need to move it. Simply merge the contents of the `.zip` onto the SD card.

### Section II - Launching the Exploit

::: tip

If you are on vWii, skip Step 3. vWii does not allow you to enter Wii Settings on the stock menu.

:::

1. Insert your SD card into your console.
    - The SD card must be inserted in the SD card slot located in the front of the Wii. The SD card must be inserted in the SD card slot located in the front of the Wii. Using a USB adapter plugged into the Wii's USB port will not work.
2. While in the Wii Menu, navigate to `Wii Options` at the bottom left of the screen.

    ![](/images/exploits/contentbomb/cb-step1.png)

3. Navigate to `Data Management`.

    ![](/images/exploits/contentbomb/cb-step2.png)

4. Navigate to `Wii Channels`.

    ![](/images/exploits/contentbomb/cb-step3.png)

5. In the `Wii Channels` menu, select the `SD Card` button at the top right of the screen.

    ![](/images/exploits/contentbomb/cb-step4.png)

6. You should see three `CONTENTBOMB` channels appear. If you are using an SD card that already has several channels, you must scroll to the right until you can see _at least two_ of these channels. Once you can see the channels, select the `Back` button at the bottom left of the screen.

    ![](/images/exploits/contentbomb/cb-step5.png)

7. A dialog should appear saying `Run Contentbomb?`. Select `Yes` in order to start the executable at the root of your SD card (which should be the HackMii installer).
    - If you select `No`, the console will restart and nothing will be launched.

    ![](/images/exploits/contentbomb/cb-step6.png)

---

::: tip

**Now that you are in the HackMii Installer, you will be able to install the Homebrew Channel, as well as BootMii depending on your console.**

[Continue to HBC/BootMii Installation →](hbc){.btn .btn-solid}

:::
