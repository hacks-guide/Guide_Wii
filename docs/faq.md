# FAQ and Troubleshooting

## Primary FAQ

### How risky is hacking my console?

There is very low risk to hacking your console. The Wii requires very little equipment to hack and can usually be done entirely through software. As long as you follow the general advice laid on the [brick overview page](bricks#brick-prevention), install [BootMii](bootmii) and [Priiloader](priiloader), and apply instructions as written, you should be OK. If you have specific concerns about the hacking process, feel free to join the Nintendo Homebrew discord at the bottom of the page.

### How can I remove parental controls?

The [mkey generator](https://mkey.nintendohomebrew.com/) can generate the code required to remove parental controls.

### I think my Wii is bricked, or something is seriously wrong, what do I do?

See [this](bricks) page.

## Main Guide Troubleshooting

This section contains various troubleshooting guides for issues that may arise during the modding process.

::: info

**Getting Assistance**

If you have attempted the solutions suggested by this page and your issue is still occouring, join the [Nintendo Homebrew Discord](https://discord.gg/C29hYvh) and ask for help in English on the `#wii-vwii-assistance` channel. Please provide this information:

1. The exact error message, or what you see on the screen (include a photo if possible)
1. Your specific console model (Original Wii, Family Edition Wii, Wii mini, vWii on Wii U)

If you do not speak English well, please use a translator like [Google Translate](https://translate.google.com/) to write your question. We are happy to help you. Please explain your problem clearly!

:::

### Contentbomb

::: details After selecting yes to run the exploit, the console freezes
* Your SD card could not be read. Please try again, if the issue proceeds, please use a different SD card or try another exploit.

### Wilbrand or Letterbomb

::: details The hacked letter does not appear in the Wii Message Board.
* Ensure the date on your Wii is correct, otherwise you might be unable to find the letter.

* In some cases, you may need to check the messages for tomorrow or yesterday for the letter to show up.

* If you are still experiencing this issue, [reformat your SD card](https://wiki.hacks.guide/wiki/Formatting_an_SD_card) and try again.
:::

::: details After opening the hacked letter, I get sent back to the Wii Menu.
Ensure your SD card's write-lock switch is disabled. The switch should be facing upwards, so it matches the image below.
![](/images/troubleshooting/sdlock.png)
:::

::: details My Wii freezes after opening the hacked letter.
* If your Wii freezes after opening the letter, you most likely chose the wrong system menu region for Wilbrand/Letterbomb. Recreate the exploit files, ensuring you select the correct version.

* If all is correct and your Wii is still freezing after opening the letter, keep on trying until the exploit is successful or attempt [another exploit](get-started#select-your-exploit).
:::

::: details The screen goes black and the disc drive light begins to flash when I opened the hacked letter.
Ensure you also copied `boot.elf` from the Wilbrand/Letterbomb `.zip` file to the root of your SD card. 
:::

### str2hax

::: details Connection test fails with an error code.
* Please verify that you have entered the DNS correctly.
* If it is still unsuccessful, try another connection, or attempt [another exploit](get-started#select-your-exploit).
:::

::: details The normal User Agreements appears instead of the exploit page.
Your ISP blocks the use of custom DNS. Try another connection, or attempt [another exploit](get-started#select-your-exploit).
:::

::: details The HackMii installer never loads, or an error like `Hanging.` or `ERROR! if_config (ret = ...)` appears
* Please restart your Wii and try again.
* If the exploit is still unsuccessful, try another connection, or attempt [another exploit](get-started#select-your-exploit).
:::

### FlashHax

::: details My Wii freezes whenever I attempt the exploit
FlashHax is known to be very inconsistent, outdated and unreliable. If after 5-10 tries you are unable to successfully perform the exploit, you should attempt [another exploit](get-started#select-your-exploit).
:::

### Bluebomb

::: details The bluebomb script is stuck on waiting to accept.
Ensure you have not connected any Wii remotes and ensure you are also repeatedly pressing sync.
:::

::: details The bluebomb script is stuck awaiting response from stage0.
This can indicate one of two things
* You either selected the wrong console type, region or system menu version, or
* Your Wii is [error 003 bricked](bricks#koreankiierror-003-brick).
:::

### Homebrew Channel and BootMii installation

::: details The installed boot1 version prevents a boot2 install. (-2)
This is normal as BootMii can only be installed into boot2 on early Wiis. You may proceed with the guide as normal. 
:::

::: details FAILED (-1) when installing BootMii.
Ensure your SD card is inserted into the front SD slot. 
:::

::: details FAILED (-2) when installing BootMii.
Ensure your SD card's write-lock switch is disabled. The switch should be facing upwards, so it matches the image below. If this does not fix your issue, ensure that your SD card has at least 400 KB of space available.
![](/images/troubleshooting/sdlock.png) 
:::

### NAND backup (nanddumper@ios)

::: details Not enough space available.
Try deleting some unnesecary files to regain storage space. Keep in mind you need at least 560 MB available to perform a NAND backup.
:::

::: details fseek: I/O error
Ensure your SD card's write-lock switch is disabled. The switch should be facing upwards, so it matches the image below.
![](/images/troubleshooting/sdlock.png) 
:::

### NAND backup (BootMii)

::: details Backup failed: -1 or wtf wrote 0 bytes, ret - 2.
This error indicates that BackupMii was unable to write to your SD card.
* Try deleting some unnesecary files to regain storage space. Keep in mind you need at least 560 MB available to perform a NAND backup.
* If you have attempted the above solution and you are still experiencing this issue, your SD card may be illegitimate and should be replaced immediately, see [this page](faq#storage-device-faq).
:::

### Priiloader

::: details Installer crashes with an error stating "cIOS Infected".
Your Wii was modified in the past and the installed softmod is outdated, follow [ModMii SysCheck Updater Wizard](https://wii.hacks.guide/modmii#syscheck-updater-wizard) to resolve this.
:::

### cIOS

::: details `d2x-v11-beta3` does not show up as an option when attempting to install cIOS.
Ensure your SD card's write-lock switch is disabled. The switch should be facing upwards, so it matches the image below.
![](/images/troubleshooting/sdlock.png)
:::

::: details The cIOS installation failed during the download stage.
Ensure that you have followed Section I on the cIOS guide and you have renamed the four `.wad` files to match **EXACTLY** what is stated by Section I, as any deviation will cause an error.
:::


## Error Code FAQ

### I got error code XXXXXX, how do I fix it?

In order to check what the error means, please visit the [Wiimmfi error page](https://wiimmfi.de/error). More common errors have fixes listed below:

#### Error 051330/51330

Run an Internet connection test by going to `Wii Settings` -> `Internet` -> `Connection settings` -> `Connection` -> `Test this connection`

#### Error 220602

<br>

##### For WiiLink Users

You are using an old DNS server for WiiLink. You should set your DNS to what is specified [on the WiiLink website](https://wiilink.ca/guide/dns/).

##### For non-WiiLink Users

Your Primary DNS server is incorrect or not working.

This can also happen if you use a proxy server and it is down.

#### Error 107304

<br>

##### For WiiLink Users

If you receive the above error or you see Nintendo's User Agreement without WiiLink's logo, that means your ISP (Internet Service Provider) or network is blocking the use of WiiLink DNS. You can set the `Auto-Obtain DNS` option to `On` to resolve this. You can also use the [WiiLink DNS Server](https://github.com/WiiLink24/DNS-Server/releases/latest) as an alternative.

##### For non-WiiLink Users

If you receive this error, your Internet or DNS server is having issues. Try again later.

#### FORE000006

If you receive error FORE000006, your Wii's clock is likely set incorrectly. See [the RTC clock update guide](wiiconnect24#updating-rtc-clock) for instructions on how to properly sync it. If you continue to receive this error, remove the Wii's clock battery (located on the bottom of the system behind a screw) for an hour and reinsert it. Then, set the Wii's clock to the correct time.

## Storage Device FAQ

::: danger

Flash drives are NOT recommended to be used on a Wii if possible because of their unpredictability and potential to become corrupt on the console. Using a USB flash drive may result in the following behavior:

* Game backups failing to load
* UI glitches in homebrew apps
* Data randomly becoming corrupted

If you experience the issues above, or other inexplicable issues with your flash drive, use a USB hard drive or an SD card instead.

:::

::: warning

For stock Wii Menu versions lower than 4.0, a limitation in the Wii system software prevents SD cards bigger than 2GB from being used.

For stock Wii Menu versions 4.0 or higher, this limitation is removed and SD cards of any size can be used.

:::

::: info

The Wii can read SD cards of any capacity (even those larger than 32GB), but the card must be [formatted to FAT32/MS-DOS](https://wiki.hacks.guide/wiki/Formatting_an_SD_card) (**not** exFAT or NTFS).

For USB devices, FAT32/MS-DOS is also recommended. However, users should be aware of FAT32 limitations, which only allow volumes up to 2TB in size and files up to 4GB in size. WBFS is another file system used for Wii game backups (not to be confused with WBFS files) commonly used in the past, but it is now outdated and should not be used.

:::

::: info

For the [BlueBomb](bluebomb), [str2hax](str2hax), and [FlashHax](flashhax) exploits, you do not need an SD card to hack your Wii. However, it is highly recommended to use one anyway for homebrew and other tasks.

:::

### Storage Space Recommendations

When considering, buying, or using an SD card or USB storage device, it is worth considering what you will be using it for. Based on your planned usage, sizing recommendations are outlined below:

  | Device Usage     | Recommended Storage Space           |
  | :--------------: | :---------------------------------: |
  | Exploit-only     | 128MB                               |
  | NAND backups     | Minimum: 512MB<br>Recommended: 1GB+ |
  | Homebrew usage   | 2GB+                                |
  | Emulation usage  | 32GB+                               |
  | GameCube backups | 64GB+                               |
  | Wii backups      | 128GB+                              |

### Buying SD Cards

::: danger

Listings for SD cards larger than 2TB are almost certainly scams, and would not work on a Wii anyway as it is not compatible with the SDUC standard.

:::

When buying SD cards, it is generally recommended that you stick to well-known brands, especially with higher capacity cards. You can buy a generic 2GB SD card and it will most likely work as intended, but the same cannot be said for something like a 512GB SD card. General current pricing for SD cards is around 10-35 USD for 256GB and below, whereas 512GB is around 60 USD. When buying off of Amazon, make sure that your card is either `Sold by/Shipped by Amazon` or `Sold by [brand], Shipped by Amazon`. Be careful when buying storage on eBay.

Our recommended brands:

* [Samsung](https://www.amazon.com/stores/page/99A645D0-BE70-4DF8-A0C5-CDED2FA59DE9) (EVO Select, EVO Plus, PRO Plus)
* [SanDisk](https://www.amazon.com/stores/page/6187A5D4-11BE-4006-8AFB-6EC233258034) (Extreme, Ultra, etc)
* [Lexar](https://www.amazon.com/stores/page/B1E6F5A7-1459-4D06-8FDA-963327D1B00C) (E-Series, Professional)
* [Silicon Power](https://www.amazon.com/stores/page/A2CCB3CD-8C18-46EC-8497-5A3FE2E3FC1D) (3D NAND, Elite)
* [PNY](https://www.amazon.com/stores/page/9F7889F9-FA53-4078-BA65-08F7F8104CF6) (Elite, Elite-X, etc)
* [INLAND by Micro Center](https://www.amazon.com/stores/page/B43B257E-9D36-4368-B7E2-A4095BD5384B)

### Buying USB Devices - Hard Drives

When buying USB hard drives, there are only three existing present-day HDD manufacturers: Western Digital, Seagate, and Toshiba. Any and all other hard drive companies are defunct and have either went bankrupt, or were absorbed by the three aforementioned companies. With that said, if you have an extra hard drive lying around made by another company, it should still work! Hard drive technology has remained largely the same within the past 10 or so years. Just make sure to check the S.M.A.R.T data to ensure that the drive isn't failing before you throw all of your data on there.

For hard drive sizing, 2.5 inch drives should work fine in most cases running off of USB power alone on a Wii, but 3.5 inch drives consume more power and will always need an external power adapter. Make sure to plan for this when determining what you want to do with an external drive.

For Wii U users, it is highly recommended to have a hard drive that uses external power, or to use a powered USB hub and/or Y cable for 2.5 inch drives. This is due to the Wii U not providing enough power over its USB ports, unlike the Wii.

For Wii mini users, it is recommended to have an externally powered USB hub in order to have external storage, internet adapters, and other peripherals connected simultaneously. You may also want to use a Y cable for drive power.

As for your choices in shopping, this largely comes down to three different scenarios:

* Buying a new external hard drive from scratch: New external drives come brand new around 60 USD for 2TB, 50 USD for 1TB, around 30 USD for sizes lower than 1TB. Try to stick within the three present manufacturing brands listed above, but bear in mind that offerings are sparse for drive sizes lower than 1TB.
* Buying a new hard drive, and a new enclosure: You can buy a hard drive, as well as an enclosure to store this hard drive, with the added benefit that the drive can be swapped as desired. 2.5 inch enclosures can normally be powered off of USB alone, while 3.5 inch enclosures almost always need externally provided power. An example is buying a 1TB 2.5 inch hard drive as well as 2.5 inch drive enclosure, which may cost around 80 USD.
* Buying an enclosure for an already existing hard drive: If you already have a usable drive, you can slot it into an enclosure and use it with your Wii. Enclosures can be found for prices ranging between 10 to 20 USD on Amazon.

### Buying USB Devices - Solid State Drives

::: warning

For the purpose of using a drive with a Wii, external SSDs are often more expensive than conventional hard drives for no visible gain in speed on a Wii (the console only supports up to USB 2.0 data speeds). If you would like to buy one or already have one lying around, it's an option, but generally it's recommended to just go for a hard drive if you don't already have one.

:::

## Networking FAQ

### Wireless Networking

::: warning

We do not recommend using cellular hotspots except as a temporary solution, as they will not work reliably for online play (due to being placed behind CGNAT) and are generally inconsistent. Instead, look into one of the recommended solutions provided below.

:::

The Wii's wireless networking hardware supports the maximum standard of 802.11g on the 2.4 GHz band (retroactively named Wi-Fi 3), with a maximum security level of WPA2-PSK (AES). Therefore, the Wii will NOT be able to connect to the following access points (APs):

* APs enforcing WPA enterprise encryption, or WPA3 only
* APs not backwards compatible with WiFi 3, or broadcasting only on the 5 GHz band
* APs not supporting legacy 802.11b or 802.11g rates (i.e. APs supporting only 802.11n)

The following ISPs known to provide routers incompatible with these settings:

* Xfinity
* Spectrum
* Cox

If your ISP will not let you change these settings, or your current networking hardware is not supported, we have two recommended options:

* You can use a LAN adapter. See [the below section](#wired-networking) for more information.
* Alternatively, you can buy a secondary router and continue to use the network you already have, like a mesh. We recommend using GL.iNet travel routers like the [Mango V2](https://www.amazon.com/GL-iNET-GL-MT300N-V2-Repeater-300Mbps-Performance/dp/B073TSK26W) and the [Opal](https://www.amazon.com/GL-iNet-GL-SFT1200-Secure-Travel-Router/dp/B09N72FMH5), as they are tested and known to support the Wii's networking hardware.

### Wired Networking

The Wii, Wii U, and Wii mini are all capable of utilizing a 10/100 Ethernet adapter through an available USB 2.0 port on the console. Specifically, these LAN adapters must have the `ASIX AX88772` or `ASIX AX88772A` chipset; later variants of the chipset such as the `ASIX AX88772C/D/E` will not work.

We explicitly recommend the Apple USB Ethernet Adapter (model A1277) for three reasons:

* It is widely available, as it was produced in the millions over its several year long production run.
* It is cheap, ranging anywhere in cost from $5-12 typically.
* While not immediately compatible with the Wii, it can be easily reflashed to support it.

These adapters cannot be bought new from storefronts like Walmart or Amazon, but they can be bought on secondhand marketplaces like eBay by simply searching up the model number. We have a [reflashing guide](a1277-flasher) available for the A1277 with up-to-date instructions for Windows/macOS/Linux.

Please note that the Wii mini MUST have Ethernet support re-enabled as it is not available from factory defaults. Please see the [Ethernet enable](mini-finalizing-setup#wii-mini-ethernet-enable) guide to restore support.

### Additional Information

For the Wii U, vWii uses the internet settings set in the Wii U's main settings, but can be optionally separated with the `Wii VC Launch` Aroma plugin.

---

[← Return to Site Navigation](site-navigation){.btn .btn-solid}
