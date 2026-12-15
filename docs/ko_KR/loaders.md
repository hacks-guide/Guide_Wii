# Wii 백업 로더

이 가이드에서는 Wii 백업 로더를 소개합니다. 이는 주로 판매용 게임 디스크에서 덤프한 SD나 USB에 게임 백업을 로드하는 데 사용될 수 있습니다. 로더에 따라서는 Wii가 아닌 게임의 프런트엔드로 작동할 수 있는 확장 기능이 있을 수도 있습니다. 가장 일반적으로 사용되는 두 가지 로더는 USB Loader GX와 WiiFlow Lite (원래 WiiFlow의 정기적 업데이트 모드) - 두 가지 로더 중 하나가 다른 하나보다 더 효과적일 수 있으므로 두 가지 모두 사용해 보는 것이 좋습니다.

::: warning

In order for Wii backup loaders to function properly, you must have the latest cIOS installed. Please check the [Wii cIOS](cios) guide or the [Wii mini cIOS](cios-mini) guide for instructions on installing cIOS.

:::

::: warning

To play games, you are advised to use a large SD card or an external hard drive. Flash drives are very sporadic in functionality and thus, not recommended. [스토리지 FAQ](faq)를 참조합니다.

:::

::: info

The official USB Loader GX forwarder can be downloaded directly from [GitHub](https://github.com/wiidev/usbloadergx/raw/updates/USBLoaderGX_forwarder%5BUNEO%5D_Wii.wad). [YAWM ModMii Edition](yawmme)으로 설치할 수 있습니다.

Information on WiiFlow Lite forwarders can be found on [wiki.hacks.guide](https://wiki.hacks.guide/wiki/Wii:Forwarders/WiiFlow).

:::

## WiiFlow Lite와 USB Loader GX의 차이점

- WiiFlow Lite는 애니메이션과 효과 측면에서 더욱 진보된 사용자 인터페이스를 제공하며 테마도 지원합니다.
    - WiiFlow Lite에서 Wii 게임을 로딩하려면 SD 카드가 완벽히 지원됩니다.
    - WiiFlow Lite에는 플러그인 시스템이 있습니다.
    - While the original WiiFlow was last updated in 2014, the WiiFlow Lite fork is still receiving regular updates.

    ![](/images/usb-loaders/wiiflow-ui.png)

- USB Loader GX는 주로 Wii 메뉴를 모델로 하여 만들어졌으며 테마를 지원합니다.
    - 이전에는 USB Loader GX에서 Wii 게임을 로딩할 때 SD 카드가 지원되지 않았지만, 최근 업데이트를 통해 로더에서 해당 지원이 추가되었습니다.
    - USB Loader GX에는 플러그인 시스템이 없습니다.
    - USB Loader GX는 정기적으로 업데이트를 받습니다.

    ![](/images/usb-loaders/usbloadergx-ui.png)

## Game Folder Structure

아래는 단일 WBFS의 예와 분할된 WBFS의 예입니다. WBFS가 4GB를 넘고 저장 장치가 FAT32로 포맷된 경우 WBFS를 분할해야 합니다. Software such as [TinyWiiBackupManager](backups#using-tinywiibackupmanager) can do this for you, and will automatically set up the game folder structure correctly.

```shell
💾 SD Card or USB Drive
 ┗ 📂wbfs
    ┣ 📂GameName [GameID]
    ┃  ┗ 📜gameid.wbfs (for non-split titles)
    ┗ 📂GameName [GameID]
       ┣ 📜gameid.wbfs
       ┗ 📜gameid.wbf1
```

## WiiFlow Lite

### 요구 사항

- 개조된 Wii
- [cIOS](cios)의 최신 버전
- [WiiFlow](https://oscwii.org/library/app/wiiflow)

### 설치

1. WiiFlow를 다운로드하여 SD 카드나 USB 장치에 설치합니다.

### 빠른 시작 가이드

#### 일반 사항

- WiiFlow는 기본적으로 SD 카드에 있는 게임만 찾도록 설정되어 있습니다. This can be changed by going to `Settings` -> `Startup Settings` to then turn off `Mount SD Only`.
- WiiFlow의 현재 보기를 플러그인, 게임, 홈브류, Wii 채널 간에 전환하려면 오른쪽 하단의 `홈` 왼쪽에 있는 버튼을 클릭합니다.
- You can download game covers by going to `Settings` -> `Download Covers and Banners`.

#### 사용자 인터페이스

WiiFlow가 게임을 감지하면 플로우 뷰에 표시됩니다.

게임을 클릭하면 다음과 같은 옵션이 제공됩니다:

- 별 - 게임을 즐겨찾기에 추가합니다.
- 책꽂이 - 게임을 선택한 6가지 카테고리 중 하나에 추가합니다.
- 기어 - 해당 게임의 설정 메뉴를 엽니다. 이러한 설정은 해당 게임에만 고유합니다.
- X - USB 드라이브나 SD 카드에서 게임을 삭제합니다.

플로우 보기에서 커서를 화면 하단으로 가져가면 6개의 아이콘이 있습니다.

- 책꽂이 - 선택한 카테고리에 따라 정렬된 게임을 확인합니다.
- 별 - 즐겨찾는 게임을 확인합니다.
- 기어 - WiiFlow 설정을 엽니다.
- 게임 유형 - 다양한 유형의 앱/게임을 전환합니다. 로고는 선택한 게임 유형에 따라 달라집니다.
- 디스크 - 디스크 드라이브에 있는 게임을 로드합니다.
- 집 - 아래 메뉴를 엽니다. 홈 버튼을 눌러서 메뉴를 실행할 수도 있습니다.

![](/images/usb-loaders/wiiflow-menu.png)

- 도움말 가이드 - WiiFlow에서 사용할 수 있는 모든 컨트롤을 보여줍니다.
- 캐시 다시 로드 - 이 버튼을 누르면 WiiFlow가 USB 장치나 SD 카드에 있는 게임을 다시 스캔합니다.
- 파일 탐색기 - USB 장치나 SD 카드의 디렉토리 목록을 탐색하고 개별 게임이나 실행 파일을 선택할 수 있습니다.
- 플러그인 선택 - 플러그인을 선택할 수 있습니다.
- 크레딧 - WiiFlow에 참여한 사람들을 보여줍니다.
- 종료 - 완전 종료 또는 대기 모드로 전환할 수 있습니다.
- 다음으로 나가기 - Wii 메뉴, 홈브류 채널, neek2o, Priiloader 또는 Bootmii로 종료할 수 있습니다.
- 설정 - WiiFlow 글로벌 설정 메뉴를 엽니다.

## USB Loader GX

### 요구 사항

- 개조된 Wii
- [cIOS](cios)의 최신 버전
- [USB Loader GX](https://github.com/wiidev/usbloadergx/releases)

### 설치

1. Wii에 이미 cIOS 248-251이 설치되어 있는지 확인합니다. [SysChecker](syscheck)나 d2x cIOS 설치 프로그램과 같은 애플리케이션으로 확인할 수 있습니다.
2. USB Loader GX를 다운로드하여 SD 카드나 USB 장치에 설치합니다.

### 빠른 시작 가이드

#### 일반 사항

- USB Loader GX가 20초 카운트다운과 함께 "HDD 대기 중..."이라는 메시지를 표시하면 USB 장치를 감지하지 못할 가능성이 큽니다. 앱을 종료해 봅니다. Wii를 수평으로 놓았을 때는 USB 장치가 하단 포트에 꽂혀 있는지, Wii를 수직으로 놓았을 때는 가장자리에 가장 가까운 포트에 꽂혀 있는지 확인합니다. 형식이 잘못되었을 수도 있습니다. USB 드라이브가 FAT32로 포맷되었고, MBR 파티션 테이블과 32kb(32768바이트) 할당 단위 크기/클러스터 크기가 지정되었는지 확인합니다.
- Wii 리모컨의 1 버튼을 누르면 대화 상자가 열리고 [GameTDB](https://gametdb.com/)에서 게임 커버와 아트워크를 다운로드할 수 있습니다. 게임 커버와 아트워크를 다운로드하는 데는 게임의 수에 따라 시간이 걸릴 수 있습니다.
- 게임큐브 또는 "커스텀" Wii 게임에는 USB Loader GX가 사용하는 커스텀 배너가 있을 수도 있고 없을 수도 있습니다. 이 기능을 사용하려면 앱을 설치한 드라이브의 `config/GXGlobal.cfg`에 `CustomBannersURL = http://banner.rc24.xyz/`를 찾거나 입력합니다. 그런 다음, Wii 리모컨의 1 버튼을 눌러 `커스텀 배너` 다운로드를 사용할 수 있습니다.

#### 사용자 인터페이스

화면 하단 중앙에서 USB 드라이브에 얼마나 많은 여유 공간이 있는지, 그리고 얼마나 많은 게임이 있는지 확인할 수 있습니다.

화면 상단바에 있는 버튼의 기능은 왼쪽에서 오른쪽으로 다음과 같습니다:

- 별 - "즐겨찾기"로 표시한 게임을 보여줍니다.
- 검색 - 이름으로 게임을 검색할 수 있습니다.
- 정렬 - 게임의 정렬 방법을 순환합니다.
- 플랫폼 - 플랫폼별로 게임을 정렬합니다.
- 카테고리 - 게임을 카테고리별로 정렬합니다.
- 목록 - 게임을 목록 보기로 표시합니다.
- 멀티커버 보기 - 게임을 멀티커버 보기로 표시합니다.
- 커버 회전형 보기 - 게임을 커버 회전형 보기로 표시합니다.
- Wii 메뉴 보기 - 게임을 Wii 메뉴 보기로 표시합니다.
- 자녀 보호 기능 - USB Loader GX를 잠금니다.
- 디스크 - 디스크 드라이브에 있는 게임을 로드합니다.

화면 하단에는 다른 버튼도 있습니다:

- (+) 아이콘 - 게임 "설치", 즉 디스크에서 게임을 로드하여 사전 설정된 저장 장치에 덤프합니다.
- Gears - USB Loader GX에 대한 글로벌 설정입니다.
- SD 카드 - SD 카드를 다시 마운트합니다.
- 홈브류 - 홈브류 앱을 로드합니다.
- Wii - 홈 메뉴를 엽니다.
- 전원 버튼 - Wii를 끕니다.

## 문제 해결

일부 게임은 작동하려면 특정 cIOS가 필요하거나 게임 내의 특정 기능을 활용해야 합니다.
예를 들면 다음과 같습니다:

- 타운으로 놀러가요 동물의 숲에서 키보드를 사용합니다.
- 스펀지 밥의 보팅 배쉬를 실행합니다.
- 락 밴드에서 USB 동글 사용합니다.

A more comprehensive (although still incomplete) list can be found [on GBAtemp](https://wiki.gbatemp.net/wiki/Wii_cIOS_base_Compatibility_List).

USB Loader GX와 WiiFlow Lite는 둘 다 가장 적합한 cIOS를 자동으로 찾아 기본 설정을 사용하여 게임을 로드하도록 프로그램되어 있습니다.  하지만, 어떤 이유로든 이러한 로더가 잘못된 cIOS를 선택하면 직접 변경할 수 있는 옵션이 있습니다.

특정 게임에 사용되는 cIOS를 변경하려면, USB 로더에 맞는 지침을 따르세요:

### USB Loader GX

1. 작동하지 않는 게임을 선택합니다.
2. 설정을 클릭합니다.
3. `게임 로드`를 선택합니다.
4. 아래로 스크롤하여 `게임 IOS`를 찾습니다.
5. 사용할 IOS 슬롯을 입력합니다.
    - 248, 249, 250, 251을 사용해 봅니다.
6. 확인을 누르고 게임을 로드해 봅니다.

### WiiFlow Lite

1. 작동하지 않는 게임을 선택합니다.
2. 기어 아이콘을 클릭합니다.
3. cIOS로 가서 화살표를 이용해 사용할 IOS 슬롯을 선택합니다.
    - 248, 249, 250, 251을 사용해 봅니다.
4. 저장을 누르고 게임을 로드해 봅니다.

---

[← Return to Site Navigation](site-navigation){.btn .btn-solid}
