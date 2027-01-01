# 자주 묻는 질문 및 문제 해결

## Primary FAQ

### 콘솔 해킹은 얼마나 위험한가요?

There is very low risk to hacking your console. The Wii requires very little equipment to hack and can usually be done entirely through software. As long as you follow the general advice laid on the [brick overview page](bricks#brick-prevention), install [BootMii](bootmii) and [Priiloader](priiloader), and apply instructions as written, you should be OK. If you have specific concerns about the hacking process, feel free to join the Nintendo Homebrew discord at the bottom of the page.

### 자녀 보호는 어떻게 해제하나요?

[mkey 생성기](https://mkey.nintendohomebrew.com/)를 사용하면 보호자 통제 기능을 제거하는 데 필요한 코드를 생성할 수 있습니다.

### 내 Wii가 고장난 것 같거나 심각한 문제가 있는 경우 어떻게 해야 하나요?

[이](bricks) 페이지를 참조합니다.

## Error Code FAQ

### I got error code XXXXXX, how to fix it?

오류의 의미를 확인하려면 [Wiimmfi 오류 페이지](https://wiimmfi.de/error)를 방문합니다. 더 일반적인 오류에 대한 해결책은 아래와 같습니다:

#### 오류 051330/51330

Run an Internet connection test by going to `Wii Settings` -> `Internet` -> `Connection settings` -> `Connection` -> `Test this connection`

#### 오류 220602

<br>

##### For WiiLink Users

You are using an old DNS server for WiiLink. You should set your DNS to what is specified [on the WiiLink website](https://wiilink.ca/guide/dns/).

##### For non-WiiLink Users

기본 DNS 서버가 잘못되었거나 작동하지 않습니다.

프록시 서버를 사용하고 해당 서버가 다운된 경우에도 이런 일이 발생할 수 있습니다.

#### 오류 107304

<br>

##### For WiiLink Users

If you receive the above error or you see Nintendo's User Agreement without WiiLink's logo, that means your ISP (Internet Service Provider) or network is blocking the use of WiiLink DNS. You can set the `Auto-Obtain DNS` option to `On` to resolve this. You can also use the [WiiLink DNS Server](https://github.com/WiiLink24/DNS-Server/releases/latest) as an alternative.

##### For non-WiiLink Users

If you receive this error, your Internet or DNS server is having issues. 나중에 다시 시도합니다.

#### FORE000006

If you receive error FORE000006, your Wii's clock is likely set incorrectly. See [the RTC clock update guide](wiiconnect24#updating-rtc-clock) for instructions on how to properly sync it. If you continue to receive this error, remove the Wii's clock battery (located on the bottom of the system behind a screw) for an hour and reinsert it. Then, set the Wii's clock to the correct time.

## 저장 장치 자주 묻는 질문

::: danger

Flash drives are NOT recommended to be used on a Wii if possible because of their unpredictability and potential to become corrupt on the console. Using a USB flash drive may result in the following behavior:

- Game backups failing to load
- UI glitches in homebrew apps
- Data randomly becoming corrupted

If you experience the issues above, or other inexplicable issues with your flash drive, use a USB hard drive or an SD card instead.

:::

::: warning

Wii 메뉴 버전이 4.0 미만인 경우, Wii 시스템 소프트웨어의 제한으로 인해 2GB가 넘는 SD 카드를 사용할 수 없습니다.

Wii 메뉴 버전 4.0 이상에서는 이러한 제한이 없어지며 용량에 상관없이 SD 카드를 사용할 수 있습니다.

:::

::: info

Wii는 용량에 상관없이 모든 SD 카드 (32GB보다 큰 카드 포함)를 읽을 수 있지만, 카드는 [FAT32/MS-DOS 형식으로 포맷](https://wiki.hacks.guide/wiki/Formatting_an_SD_card)(exFAT 또는 NTFS 형식은 **안 됨**)되어 있어야 합니다.

For USB devices, FAT32/MS-DOS is also recommended. However, users should be aware of FAT32 limitations, which only allow volumes up to 2TB in size and files up to 4GB in size. WBFS is another file system used for Wii game backups (not to be confused with WBFS files) commonly used in the past, but it is now outdated and should not be used.

:::

::: info

For the [BlueBomb](bluebomb), [str2hax](str2hax), and [FlashHax](flashhax) exploits, you do not need an SD card to hack your Wii. However, it is highly recommended to use one anyway for homebrew and other tasks.

:::

### Storage Space Recommendations

When considering, buying, or using an SD card or USB storage device, it is worth considering what you will be using it for. Based on your planned usage, sizing recommendations are outlined below:

|   Device Usage   |                      Recommended Storage Space                      |
| :--------------: | :-----------------------------------------------------------------: |
|   Exploit-only   |                                128MB                                |
|   NAND backups   | Minimum: 512MB<br>Recommended: 1GB+ |
|  Homebrew usage  |                                 2GB+                                |
|  Emulation usage |                                32GB+                                |
| GameCube backups |                                64GB+                                |
|    Wii backups   |                                128GB+                               |

### SD 카드 구매

::: danger

Listings for SD cards larger than 2TB are almost certainly scams, and would not work on a Wii anyway as it is not compatible with the SDUC standard.

:::

When buying SD cards, it is generally recommended that you stick to well-known brands, especially with higher capacity cards. You can buy a generic 2GB SD card and it will most likely work as intended, but the same cannot be said for something like a 512GB SD card. General current pricing for SD cards is around 10-35 USD for 256GB and below, whereas 512GB is around 60 USD. 아마존에서 구매할 경우, 카드가 `아마존에서 판매/아마존에서 배송` 또는 `[브랜드]에서 판매, 아마존에서 배송` 중 하나인지 확인합니다. Be careful when buying storage on eBay.

Our recommended brands:

- [Samsung](https://www.amazon.com/stores/page/99A645D0-BE70-4DF8-A0C5-CDED2FA59DE9) (EVO Select, EVO Plus, PRO Plus)
- [SanDisk](https://www.amazon.com/stores/page/6187A5D4-11BE-4006-8AFB-6EC233258034) (Extreme, Ultra, etc)
- [Lexar](https://www.amazon.com/stores/page/B1E6F5A7-1459-4D06-8FDA-963327D1B00C) (E-Series, Professional)
- [Silicon Power](https://www.amazon.com/stores/page/A2CCB3CD-8C18-46EC-8497-5A3FE2E3FC1D) (3D NAND, Elite)
- [PNY](https://www.amazon.com/stores/page/9F7889F9-FA53-4078-BA65-08F7F8104CF6) (Elite, Elite-X, etc)
- [INLAND by Micro Center](https://www.amazon.com/stores/page/B43B257E-9D36-4368-B7E2-A4095BD5384B)

### USB 장치 구매 - 하드 드라이브

USB 하드 드라이브를 구매할 때 현재 판매되는 HDD 제조업체는 Western Digital, Seagate, Toshiba의 세 곳 뿐입니다. Any and all other hard drive companies are defunct and have either went bankrupt, or were absorbed by the three aforementioned companies. 즉, 다른 회사에서 만든 추가 하드 드라이브가 있다면 여전히 작동할 것입니다! 하드 드라이브 기술은 지난 10여 년간 크게 변하지 않았습니다. 모든 데이터를 드라이브에 넣기 전에 S.M.A.R.T 데이터를 확인하여 드라이브에 오류가 없는지 확인합니다.

For hard drive sizing, 2.5 inch drives should work fine in most cases running off of USB power alone on a Wii, but 3.5 inch drives consume more power and will always need an external power adapter. 외장 드라이브로 무엇을 할지 결정할 때 이 점도 꼭 고려합니다.

For Wii U users, it is highly recommended to have a hard drive that uses external power, or to use a powered USB hub and/or Y cable for 2.5 inch drives. This is due to the Wii U not providing enough power over its USB ports, unlike the Wii.

Wii 미니 사용자의 경우 외부 저장장치, 인터넷 어댑터 및 기타 주변 장치를 동시에 연결할 수 있도록 외부 전원 공급 USB 허브를 사용하는 것이 좋습니다. 구동 전원을 위해 Y 케이블을 사용할 수도 있습니다.

쇼핑할 때 선택할 수 있는 것은 크게 세 가지 시나리오로 나뉩니다:

- 새 외장 하드 드라이브를 처음부터 구매하는 경우: 새 외장 드라이브는 2TB의 경우 60 달러, 1TB의 경우 50 달러, 1TB보다 작은 크기의 경우 30 달러 정도에 새 제품으로 출시됩니다. Try to stick within the three present manufacturing brands listed above, but bear in mind that offerings are sparse for drive sizes lower than 1TB.
- Buying a new hard drive, and a new enclosure: You can buy a hard drive, as well as an enclosure to store this hard drive, with the added benefit that the drive can be swapped as desired. 2.5 inch enclosures can normally be powered off of USB alone, while 3.5 inch enclosures almost always need externally provided power. An example is buying a 1TB 2.5 inch hard drive as well as 2.5 inch drive enclosure, which may cost around 80 USD.
- Buying an enclosure for an already existing hard drive: If you already have a usable drive, you can slot it into an enclosure and use it with your Wii. Enclosures can be found for prices ranging between 10 to 20 USD on Amazon.

### USB 장치 구매 - 솔리드 스테이트 드라이브 (SSD)

::: warning

Wii에서 드라이브를 사용하려면 외장형 SSD가 기존 하드 드라이브보다 가격이 비싼 편이며, Wii에서는 눈에 띄는 속도 향상이 없습니다. (콘솔은 최대 USB 2.0 데이터 속도만 지원) 구입하고 싶거나 이미 가지고 있다면 선택 사항이지만, 일반적으로 하드 드라이브가 없다면 그냥 구매하는 것이 좋습니다.

:::

## 네트워킹 자주 묻는 질문

### Wireless Networking

::: warning

We do not recommend using cellular hotspots except as a temporary solution, as they will not work reliably for online play (due to being placed behind CGNAT) and are generally inconsistent. Instead, look into one of the recommended solutions provided below.

:::

The Wii's wireless networking hardware supports the maximum standard of 802.11g on the 2.4 GHz band (retroactively named Wi-Fi 3), with a maximum security level of WPA2-PSK (AES). 따라서 Wii는 다음 액세스 포인트 (AP)에 연결할 수 없습니다.

- WPA 엔터프라이즈 암호화 또는 WPA3만 적용하는 AP
- WiFi 3와 이전 버전과 호환되지 않거나 5GHz 대역에서만 브로드캐스팅하는 AP
- 기존 802.11b 또는 802.11g 속도를 지원하지 않는 AP (즉, 802.11n만 지원하는 AP)

The following ISPs known to provide routers incompatible with these settings:

- Xfinity
- Spectrum
- Cox

If your ISP will not let you change these settings, or your current networking hardware is not supported, we have two recommended options:

- LAN 어댑터를 사용할 수 있습니다. See [the below section](#wired-networking) for more information.
- 혹은 보조 라우터를 구매해서 메시처럼 이미 가지고 있는 네트워크를 계속 사용할 수도 있습니다. We recommend using GL.iNet travel routers like the [Mango V2](https://www.amazon.com/GL-iNET-GL-MT300N-V2-Repeater-300Mbps-Performance/dp/B073TSK26W) and the [Opal](https://www.amazon.com/GL-iNet-GL-SFT1200-Secure-Travel-Router/dp/B09N72FMH5), as they are tested and known to support the Wii's networking hardware.

### Wired Networking

The Wii, Wii U, and Wii mini are all capable of utilizing a 10/100 Ethernet adapter through an available USB 2.0 port on the console. Specifically, these LAN adapters must have the `ASIX AX88772` or `ASIX AX88772A` chipset; later variants of the chipset such as the `ASIX AX88772C/D/E` will not work.

We explicitly recommend the Apple USB Ethernet Adapter (model A1277) for three reasons:

- It is widely available, as it was produced in the millions over its several year long production run.
- It is cheap, ranging anywhere in cost from $5-12 typically.
- While not immediately compatible with the Wii, it can be easily reflashed to support it.

These adapters cannot be bought new from storefronts like Walmart or Amazon, but they can be bought on secondhand marketplaces like eBay by simply searching up the model number. We have a [reflashing guide](a1277-flasher) available for the A1277 with up-to-date instructions for Windows/macOS/Linux.

Please note that the Wii mini MUST have Ethernet support re-enabled as it is not available from factory defaults. Please see the [Ethernet enable](mini-finalizing-setup#wii-mini-ethernet-enable) guide to restore support.

### Additional Information

Wii U의 경우, vWii는 Wii U의 기본 설정에서 설정된 인터넷 설정을 사용하지만, `Wii VC 실행` 아로마 플러그인을 사용하여 선택적으로 분리할 수 있습니다.

---

[← Return to Site Navigation](site-navigation){.btn .btn-solid}
