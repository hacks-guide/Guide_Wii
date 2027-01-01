---
outline: false
---

# Homebrew-Kanal und BootMii-Installation

<br>

::::: tabs

:::: tab Wii

## Homebrew Channel and BootMii Installation for Wii

This guide instructs you on how to install the Homebrew Channel and BootMii. The Homebrew Channel is where you will go to launch homebrew applications, and BootMii allows you to create and restore backups of your Wii's NAND storage.

::: warning

If you do not have an SD card, you cannot install nor use BootMii, and therefore will not be able to utilize any of the mentioned benefits.

You can always [install it later](hackmii).

:::

:::details Disclaimer for BootMii with boot2

BootMii can be installed in two ways: via IOS, or directly to a part of the Wii bootloader called boot2. If possible, it is urged to install as boot2 as it provides extended brick protection and can be loaded prior to most major brick errors, but Wiis with a vulnerable boot1 that allows this installation are considerably rarer; all having been manufactured before 2009.

In most cases, you will not be able to install BootMii under boot2. Installing BootMii as IOS will usually be good enough, as long as you also install [Priiloader](priiloader). If you DO have the option to install as boot2, you should install both boot2 and IOS as instructed below so that you can launch BootMii in ways other than starting the console.

Please note that if you install Bootmii as boot2, your disc drive will flash very briefly after the immediate flash that happens when you press the POWER Button.

:::

## Instructions

1. Your console should be powered on and showing the HackMii Installer from the previous part of the guide.

   - Du wirst eine Betrugswarnung sehen.

   ![](/images/hackmii/scam.png)

2. Warte 30 Sekunden, bis der Text "Press 1 to continue" erscheint und drücke dann die 1-Taste.

3. Select `Continue`.

   ![](/images/hackmii/test_results.png)

4. Select `Install the Homebrew Channel`.

   ![](/images/hackmii/hbc_install.png)

5. Once it is completed, select `Continue`.

   ![](/images/hackmii/hbc_install_ok.png)

6. Select `BootMii...`.

   ![](/images/hackmii/bootmii_install.png)

7. Select `Install BootMii as IOS`.

   ![](/images/hackmii/bootmii_install1.png)

   ![](/images/hackmii/bootmii_install2.png)

   ![](/images/hackmii/bootmii_install3.png)

   ![](/images/hackmii/bootmii_install_ok.png)

8. Once it is completed, select `Continue`.

9. If you have the option to `Install BootMii as boot2`, please do so as well.

   ![](/images/hackmii/bootmii_install4.png)

10. Select `Return to the main menu`, then select `Exit`.

11. Your console will have booted into the Homebrew Channel.

    ![](/images/hbc/blank.png)

### Post-Installation Info

You can now use the Homebrew Channel to launch homebrew apps.

Here's a tip - when installing homebrew applications on your SD Card or USB drive, your folder structure should look like this:

```shell
💾 SD Card or USB Drive
 ┗ 📁 apps
   ┣ 📁 AppName1
   ┃ ┣ 📄 boot.dol
   ┃ ┣ 📄 meta.xml
   ┃ ┗ 📄 icon.png
   ┗ 📁 AppName2
     ┣ 📄 boot.dol
     ┣ 📄 meta.xml
     ┗ 📄 icon.png
```

`AppName1` and `AppName2` are placeholder names. Do not nest multiple `apps` folders inside the `apps` folder itself.

### Autobooten

Wenn du BootMii als boot2 installieren konntest, aber beim Einschalten der Wii nicht jedes Mal den BootMii-Bildschirm laden möchtest, hast du die Möglichkeit, den Autoboot-Vorgang zum Systemmenü einzustellen. This will restore your console behavior to booting to the system menu instead of to BootMii.

1. Open `SD:/bootmii/bootmii.ini` with a text editor.
2. Ändere `#AUTOBOOT=SYSMENU` zu `AUTOBOOT=SYSMENU` indem du `#` entfernst.
3. Ändere dann `#BOOTDELAY=5` zu `BOOTDELAY=1` indem du `#` entfernst und die `5` in eine `1` verwandelst.
4. Speichere die Datei und beende.

::: info

Du kannst auch die [BootMii Config Editor](https://oscwii.org/library/app/BootMiiConfigurationEditor) App in der Wii verwenden, um diese Einstellungen zu ändern.

:::

---

::: tip

**Making a NAND backup at this point is highly recommended, as they can be used to recover from bricks.**

[Continue to NAND Backup Creation →](nand-backup){.btn .btn-solid}

:::

::::

:::: tab vWii/Wii mini

## Homebrew Channel Installation for vWii and Wii mini

This guide instructs you on how to install the Homebrew Channel, which is where you will go to launch homebrew applications.

::: warning

While it is possible to install BootMii on a Wii mini, you will need to solder an SD card slot. That requires opening up your Wii mini and using special tools, so it is not recommended.

BootMii should not be installed on a Wii U.

:::

### Steps:

1. Your console should be powered on and showing the HackMii Installer from the previous part of the guide.

   - Du wirst eine Betrugswarnung sehen.

   ![](/images/hackmii/scam.png)

2. Warte 30 Sekunden, bis der Text "Press 1 to continue" erscheint und drücke dann die 1-Taste.

3. Select `Continue`.

   ![](/images/hackmii/test_results.png)

4. Select `Install the Homebrew Channel`.

   ![](/images/hackmii/hbc_install.png)

5. Once it is completed, select `Continue`.

   ![](/images/hackmii/hbc_install_ok.png)

6. Select `Exit`.

7. Your console will have booted into the Homebrew Channel.

   ![](/images/hbc/blank.png)

### Required Reading

You can now use the Homebrew Channel to launch homebrew apps.

Note: When installing homebrew applications on your USB drive, your folder structure should look like this:

```shell
💾 USB Drive
 ┗ 📁 apps
   ┣ 📁 AppName1
   ┃ ┣ 📄 boot.dol
   ┃ ┣ 📄 meta.xml
   ┃ ┗ 📄 icon.png
   ┗ 📁 AppName2
     ┣ 📄 boot.dol
     ┣ 📄 meta.xml
     ┗ 📄 icon.png
```

`AppName1` and `AppName2` are placeholder names. Do not nest multiple `apps` folders inside the `apps` folder itself.

---

::: tip

**Making a NAND backup at this point is highly recommended, as they can be used to recover from bricks.**

[Continue to NAND Backup Creation →](nand-backup){.btn .btn-solid}

:::

::::

:::::
