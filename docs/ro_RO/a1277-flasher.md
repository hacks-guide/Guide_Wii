# Apple A1277 Ethernet Flashing for Wii and Wii U

This guide outlines how to flash a used Apple USB Ethernet Adapter (model A1277) for usage across the Wii and Wii U family. Once flashed, the A1277 works identically to an RVL-015 Nintendo Wii LAN Adapter.

## Instrumente necesare

::: warning

You MUST use a Chromium-based web browser capable of WebUSB functionality for the steps in this guide. This means that Mozilla Firefox, Safari, and other non-Chromium browsers will not work.

:::

::: tip

Please note that this guide lacks instructions for ChromeOS/Android while it is under construction.

:::

- An Apple USB Ethernet Adapter (model A1277)
- A Windows/macOS/chromeOS/Linux PC, or an Android phone (OTG adapter needed)
- A Wii, Wii U, or Wii mini
- A Chromium-based web browser (e.g. Chrome, Brave, Edge)
- The [WebUSB A1277 flashing utility](https://itwasntmewhofarted.com/ethernet/)

## Section I - Flashing the Adapter

This section will split depending on whether or not you have a Windows, macOS, or Linux PC, as each system has unique steps based on if the adapter is automatically read by the OS and flashing utility.

::::: tabs

::::tab Windows

::: info

This section was tested on Windows 11 IoT Enterprise LTSC 2024 (24H2). It should work on versions Windows 10 and up, provided that browser and USB binding requirements are met. We cannot guarantee functionality on Windows 8.1 and below.

:::

::: tip

**Important Information**

Please note that after flashing the A1277, it will be locked as a networking adapter in Device Manager. As a result, you will not be able to restore the original `.bin` EEPROM backup unless you download [Zadig](https://zadig.akeo.ie/) and use it to manually restore the WinUSB driver to the A1277. Once this has been done, you can follow the process as normal to restore the A1277 to its original EEPROM.

If you are using Brave Browser, you should turn off Brave Shields if it interferes with the flashing process.

:::

1. Insert your Apple A1277 into your computer. Type `devmgmt.msc` into Search or the Start Menu in order to open Device Manager. You should see the `Apple USB Ethernet Adapter` appear under `Other devices`.

    ![](/images/networking/a1277-flasher/pre-devmgmt.png)

2. Right-click `Apple USB Ethernet Adapter` and select `Update driver`.

    ![](/images/networking/a1277-flasher/devmgmt-upd-1.png)

3. Select `Browse my computer for drivers` in the pop-up window.

    ![](/images/networking/a1277-flasher/devmgmt-upd-2.png)

4. Select `Let me pick from a list of available drivers on my computer` in the following window.

    ![](/images/networking/a1277-flasher/devmgmt-upd-3.png)

5. In the device selection list, scroll down and choose `Universal Serial Bus devices` and click `Next`.

    ![](/images/networking/a1277-flasher/devmgmt-upd-4.png)

6. Select `WinUsb Device` as the manufacturer and `WinUsb Device` as the model. Then, click `Next`.

    ![](/images/networking/a1277-flasher/devmgmt-upd-5.png)

7. In the `Update Driver Warning` pop-up window, click `Yes` to confirm the device driver installation.

    ![](/images/networking/a1277-flasher/devmgmt-upd-6.png)

8. Wait for the driver to finish installing, and then click `Close` on the driver update window. You should now see `Apple USB Ethernet Adapter` appear under `Universal Serial Bus devices` as displayed:

    ![](/images/networking/a1277-flasher/post-devmgmt.png)

9. Visit the flashing utility listed in the requirements section above. You should see the following page:

    ![](/images/networking/a1277-flasher/flashing-site-windows.png)

10. Press `Select USB Adapter` to open the prompt to select a USB adapter for WebUSB, and then select the `Apple USB Ethernet Adapter` that appears.

    ![](/images/networking/a1277-flasher/select-eth-adapter-win-1.png)

    ![](/images/networking/a1277-flasher/select-eth-adapter-win-2.png)

11. Your device should appear with its MAC address and serial number listed. Press the `Flash to generic AX88772` button when ready. It will begin flashing immediately without a confirmation, which should take around 15-20 seconds. It will also dump a `.bin` backup of the original EEPROM for restoration if desired; keep this backup safe!

    ![](/images/networking/a1277-flasher/pre-flash-windows.png)

12. Once the flashing process is done, the infobox should appear as follows:

    ```md
    > Flashing AX88772 image (MAC: AA:BB:CC:DD:EE:FF, Serial: ABC123, Product: "AX88772")...
    > Flashed 64 / 256 words...
    > Flashed 128 / 256 words...
    > Flashed 192 / 256 words...
    > Flashed 256 / 256 words...
    > SUCCESS! Unplug and reconnect adapter to enumerate as 0b95:7720 ("AX88772").
    ```

    You will want to unplug your adapter at this point and reinsert it into your computer.

13. Your device should now appear as the ASIX AX88772 on the web flashing utility, with the option to allow restoring from the original `.bin` backup that was downloaded prior to flashing. If it does not refresh automatically after reconnecting, press `Select USB Adapter` again and choose the AX88772.

    ![](/images/networking/a1277-flasher/post-flash-windows.png)

14. You may additionally check Device Manager to double-check that the flashing process has completed successfully. It should appear as the following device under `Network adapters`:

    ![](/images/networking/a1277-flasher/post-flash-devmgmt.png)

::: info

The flashing process has now concluded, and you are ready to use the adapter on your Wii/Wii U family console. Proceed to [Section II](#section-ii---using-on-console).

:::

::::

::::tab macOS

::: info

This section was tested on a macOS Sonoma 14.8.10 virtual machine. It should work reliably on real hardware provided that browser requirements are met (remember that you CANNOT use Safari).

:::

::: tip

**Important Information**

macOS users do not need any special instructions to flash between A1277 and AX88772 modes on a Chromium-based browser.

If you are using Brave Browser, you should turn off Brave Shields if it interferes with the flashing process.

:::

1. Insert your Apple A1277 into your computer. Should you open System Report, you should see the following device appear under `USB`:

    ![](/images/networking/a1277-flasher/sysreport-apple.png)

2. Visit the flashing utility listed in the requirements section above. You should see the following page:

    ![](/images/networking/a1277-flasher/flashing-site-macos.png)

3. Press `Select USB Adapter` to open the prompt to select a USB adapter for WebUSB, and then select the `Apple USB Ethernet Adapter` that appears.

    ![](/images/networking/a1277-flasher/select-eth-adapter-macos-1.png)

    ![](/images/networking/a1277-flasher/select-eth-adapter-macos-2.png)

4. Your device should appear with its MAC address and serial number listed. Press the `Flash to generic AX88772` button when ready. It will begin flashing immediately without a confirmation, which should take around 15-20 seconds. It will also dump a `.bin` backup of the original EEPROM for restoration if desired; keep this backup safe!

    ![](/images/networking/a1277-flasher/pre-flash-macos.png)

5. Once the flashing process is done, the infobox should appear as follows:

    ```md
    > Flashing AX88772 image (MAC: AA:BB:CC:DD:EE:FF, Serial: ABC123, Product: "AX88772")...
    > Flashed 64 / 256 words...
    > Flashed 128 / 256 words...
    > Flashed 192 / 256 words...
    > Flashed 256 / 256 words...
    > SUCCESS! Unplug and reconnect adapter to enumerate as 0b95:7720 ("AX88772").
    ```

    You will want to unplug your adapter at this point and reinsert it into your computer.

6. Your device should now appear as the ASIX AX88772 on the web flashing utility, with the option to allow restoring from the original `.bin` backup that was downloaded prior to flashing. If it does not refresh automatically after reconnecting, press `Select USB Adapter` again and choose the AX88772.

    ![](/images/networking/a1277-flasher/post-flash-macos.png)

7. You may additionally check System Report to double-check that the flashing process has completed successfully. It should appear as the following device under `USB`:

    ![](/images/networking/a1277-flasher/sysreport-asix.png)

::: info

The flashing process has now concluded, and you are ready to use the adapter on your Wii/Wii U family console. Proceed to [Section II](#section-ii---using-on-console).

:::

::::

::::tab Linux

::: info

This section was tested on Fedora 45 (Workstation Edition), and should work on any distribution, provided that browser and USB binding requirements are met.

:::

::: tip

**Important Information**

Most users will notice that their browser lacks the ability to bind directly to a USB device like the A1277 for flashing by default, due to how permissions are designed on Linux. As such, most users should run the UDEV rule creation command in Step 2 unless you KNOW in advance that the device will work.

If you run the command in Step 2 and your device still fails to enumerate on your browser even after verifying the above, please replug your device and restart your browser.

If you are using a browser installed via Flatpak or Snap, you may need to swap to a browser installed via your native package manager (e.g. apt, dnf, etc) or grant raw USB access to it. This is because sandboxing normally locks off access to system level devices.

If you are using Brave Browser, you should turn off Brave Shields if it interferes with the flashing process.

:::

1. Insert your Apple A1277 into your computer. When running `lsusb`, it should appear as the following device (bus and device no. may differ):

    ```shell
    Bus 001 Device 036: ID 05ac:1402 Apple, Inc. Ethernet Adapter [A1277]
    ```

2. Run the following command on your terminal (you will be required to enter your password as it utilizes sudo). It creates UDEV rules for both the `05ac:1402` (Apple A1277) and `0b95:7720` (ASIX AX88772) adapters on your system, and will allow your browser to flash the device between both IDs.

    ```shell
    echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="05ac", ATTR{idProduct}=="1402", MODE="0666"
    SUBSYSTEM=="usb", ATTR{idVendor}=="0b95", ATTR{idProduct}=="7720", MODE="0666"' | sudo tee /etc/udev/rules.d/50-a1277-webusb.rules && sudo udevadm control --reload-rules && sudo udevadm trigger
    ```

3. Visit the flashing utility listed in the requirements section above. You should see the following page:

    ![](/images/networking/a1277-flasher/flashing-site-linux.png)

4. Press `Select USB Adapter` to open the prompt to select a USB adapter for WebUSB, and then select the `Apple USB Ethernet Adapter` that appears.

    ![](/images/networking/a1277-flasher/select-eth-adapter-linux-1.png)

    ![](/images/networking/a1277-flasher/select-eth-adapter-linux-2.png)

5. Your device should appear with its MAC address and serial number listed. Press the `Flash to generic AX88772` button when ready. It will begin flashing immediately without a confirmation, which should take around 15-20 seconds. It will also dump a `.bin` backup of the original EEPROM for restoration if desired; keep this backup safe!

    ![](/images/networking/a1277-flasher/pre-flash-linux.png)

6. Once the flashing process is done, the infobox should appear as follows:

    ```md
    > Flashing AX88772 image (MAC: AA:BB:CC:DD:EE:FF, Serial: ABC123, Product: "AX88772")...
    > Flashed 64 / 256 words...
    > Flashed 128 / 256 words...
    > Flashed 192 / 256 words...
    > Flashed 256 / 256 words...
    > SUCCESS! Unplug and reconnect adapter to enumerate as 0b95:7720 ("AX88772").
    ```

    You will want to unplug your adapter at this point and reinsert it into your computer.

7. Your device should now appear as the ASIX AX88772 on the web flashing utility, with the option to allow restoring from the original `.bin` backup that was downloaded prior to flashing. If it does not refresh automatically after reconnecting, press `Select USB Adapter` again and choose the AX88772.

    ![](/images/networking/a1277-flasher/post-flash-linux.png)

8. You may additionally run `lsusb` in your terminal to double-check that the flashing process has completed successfully. It should appear as the following device (bus and device no. may differ):

    ```shell
    Bus 001 Device 040: ID 0b95:7720 ASIX Electronics Corp. AX88772
    ```

::: info

The flashing process has now concluded, and you are ready to use the adapter on your Wii/Wii U family console. Proceed to [Section II](#section-ii---using-on-console).

:::

::::

:::::

## Section II - Using on Console

::: warning

Please note that if you are using a Wii mini, the system must have Ethernet capabilities manually re-enabled. We have a guide instructing on how to achieve this on the [Wii mini finalizing setup](mini-finalizing-setup#wii-mini-ethernet-enable) page. Once capabilities have been restored, you will automatically have wired internet functionality once the adapter is connected to the console; there is no need to adjust any settings!

:::

::: tip

Please note that this guide lacks network config instructions for the Wii U while it is under construction.

:::

Once the flashing process has completed, the device may now be used on your console. Each section outlines how to use the console's built-in network configuration to set up wired internet.

::::: tabs

::::tab Wii

::: warning

If you receive error 51422 while attempting a connection test, your adapter has not been flashed, or you are using an incompatible Ethernet adapter.

:::

::: tip

If there is a connection slot labelled `Wired` already, go into that slot and perform a connection test. If the connection test succeeds, ensure that the slot is surrounded by red brackets OR that you have selected `Use this connection`. If there are no available slots labelled `None`, go into an existing slot and select `Clear settings`.

:::

1. While in the Wii Menu, navigate to `Wii Options` at the bottom left of the screen.

    ![](/images/networking/a1277-flasher/wii-netsetup-1.png)

2. Select `Wii Settings`.

    ![](/images/networking/a1277-flasher/wii-netsetup-2.png)

3. On Page 2, select `Internet`.

    ![](/images/networking/a1277-flasher/wii-netsetup-3.png)

4. Select `Connection Settings`.

    ![](/images/networking/a1277-flasher/wii-netsetup-4.png)

5. Select a connection slot that is labelled `None`.

    ![](/images/networking/a1277-flasher/wii-netsetup-5.png)

6. Select `Wired Connection`.

    ![](/images/networking/a1277-flasher/wii-netsetup-6.png)

7. You will see a message that states `Initiating connection test`. Select `OK` to proceed with the test.

    ![](/images/networking/a1277-flasher/wii-netsetup-7.png)

8. The console will attempt to connect to Nintendo's servers and if it is successful (as seen here), it will pass and label the connection as active. You may then proceed with using the console as normal!

    ![](/images/networking/a1277-flasher/wii-netsetup-8.png)

::::

::::tab Wii U

::::

:::::

---

[← Return to Site Navigation](site-navigation){.btn .btn-solid}
