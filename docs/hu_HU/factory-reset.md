# A Wii NAND visszaállítása gyárira

Ez az útmutató részletesen bemutatja, hogyan hozhatsz létre egy alap NAND-ot a Wii rendszeredhez az Ohneschwanzenegger nevű program segítségével. A Wii beállításaiban található `Format Wii System Memory` opcióval ellentétben ez teljesen törli a NAND minden módosítását a NUS szerverekről letöltött alap Wii System Menu segítségével. Ha helyesen követed, a Wii-n nem marad homebrew a rendszeren, stock IOS-eket tartalmaz és egy gyári beállítási képernyőre kell bootolnia, ha a NAND flashelve lett.

Kérjük, vedd figyelembe, hogy ennek a programnak **szüksége van** egy meglévő (akár brickelt!) NAND biztonsági mentésre a működéshez, mivel szüksége van a NAND első 8 blokkjának másolatára, a rossz blokkok listájára és az AES/HMAC kulcsokra.

::: info

Ne próbáld meg ezt az útmutatót a Wii U vWii rendszerénél.

:::

::: danger

The instructions detailed in this guide **WILL ERASE YOUR WII SYSTEM MEMORY** and should only be considered as a **LAST RESORT** or if you are trying to do any of the following:

- A Wii-t visszaállítani a gyári állapothoz hasonló állapotba.
- Egy olyan brick javítása, ahol nincs működő NAND biztonsági mentés vagy hozzáférés a Homebrew Channel csatornához, de a BootMii segítségével mégis tusz készíteni egyet.
- A Wii rendszermemóriájának bizonyos módosításait, például az összes cIOS-t nem tudtad visszaállítani a DARKCORP segítségével.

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

Ha a Wii-od [próbálod 4.3U-ra frissíteni](update) homebrew-vel, vagy elavult homebrew/IOS-t frissíteni, akkor valószínűleg nem kell követned ezt az útmutatót. Ehelyett használhatsz egy olyan eszközt, mint a [ModMii](modmii#syscheck-updater-wizard)-be épített SysCheck Updater Wizard. Ha össze vagy zavarodva ezzel a folyamattal, csatlakozz a [Nintendo Homebrew Discord](https://discord.gg/C29hYvh)-hoz, és lépj a `#wii-vwii-assistance` csatornára.

:::

## Követelmények

- Egy SD kártya minimum 512 MB szabad területtel (1 GB vagy több ajánlott) [FAT32/MS-DOS-ra formatálva](https://wiki.hacks.guide/wiki/Formatting_an_SD_card)
- Egy [NAND mentés](nand-backup) arról az eszközről, amit flash-elni próbálsz
- Egy internetkapcsolattal rendelkező Windows PC
- [Ohneschwanzenegger](https://raw.githubusercontent.com/modmii/modmii.github.io/master/temp/ohneschwanzenegger.zip)
- [Nand BIN Checker](/assets/files/nandBinCheck.zip)

## Lépések

### I. rész - Előkészületek

1. Indítsd el az Ohneschwanzenegger-t. Előfordulhat, hogy a Windows SmartScreen promptot kapsz, ez egy téves pozitív találat; a programot a `További információk` és a `Futtatás` gomb megnyomásával mindenképpen indítsd el.

2. Nyomd meg a `Local Cache` gombot, és hozz létre egy új mappát a NUS gyorsítótár kimenetéhez, majd nyomd meg az OK gombot. Egy példamappa az alábbiakban látható.

    ![](/images/factory-reset/nuscache.png)

3. Nyomd meg az eszköztáron a `Nand Dump` gombot, majd az `New nand` gombot. Ez megnyit egy felugró ablakot, ahol beállíthaod az új NAND-dump paramétereit. Nyomja meg a nagy meglévő `Existing Nand...` gombot, és keresd meg a meglévő NAND-dumpod a Wii-dről.

    ![](/images/factory-reset/newnand.png)

4. Ez automatikusan kitölti az olyan információkat, mint a kulcsok, a Boot 1/2 és a rossz blokkok. **Csak** a Destination mezőt változtasd meg `./blankNand.bin`-re, ami a NAND-ot a program mappájába fogja kiadni `blankNand.bin` néven. Aztán nyomj OK-t.

    ![](/images/factory-reset/renamenand.png)

### II. rész - Üres NAND készítése

1. Most, hogy a NAND be van töltve a programba, válaszd a `Content` lehetőséget az eszköztáron, majd nyomd meg a Format gombot. Ez a **üres** NAND-od inicializálja, nem pedig a NAND mentésed.

    ![](/images/factory-reset/formatnand.png)

2. Válaszd ki a program bal felső szövegmezőjét, és írd be a Wii System Menu verziót, amelyet a NAND-nak kell tartalmaznia. Érdemes megjegyezni, hogy ez optimális esetben 4.3 (példák: `4.3E`, `4.3U`, `4.3J`, `4.3K`).

    ![](/images/factory-reset/sysmenu.png)

3. Miután megerősítette, hogy megadtad a kívánt menüverziót, nyomd meg az Entert vagy a `Get It!` gombot. Ekkor megkezdődik a menü letöltése a NUS szerveréről, és a programban megjelenik folyamat előrehaladása.

    ![](/images/factory-reset/menudownload.png)

4. Amint a menü letöltése befejeződött, egy felugró ablakban megjelennek a NAND-hoz csatolt beállítások. Ez automatikusan kitöltődik attól függően, hogy mi volt a NAND-ban, bár a sorozatszám lehet, hogy hibás. Ezt szerkesztheted, ha szeretnéd, egyébként hagyj mindent üresen, és nyomd meg az OK gombot.

    ![](/images/factory-reset/settings.png)

5. Ezután nyomd meg a `Content` gombot a tálcán, majd nyomd meg a `Write meta entries` gombot. Ezután menj vissza a menübe, és nyomd meg a `Flush` gombot. Ezután bezárhatod az ablakot.

    ![](/images/factory-reset/finalsteps.png)

### III. rész - A NAND ellenőrzése

1. Ha a NAND Bin Checker még nincs az Ohneschwanzeneggerrel azonos könyvtárban, másold oda most. Ezután nics egy terminál ablakot a mappában. Futtasd a következő parancsot: `.\nandBinCheck.exe .\blankNand.bin`. Ha a NAND-ot máshogy nevezted el, a parancsot ennek megfelelően módosítsd. A program ezután ellenőrizni fogja a NAND érvényességét.

    ![](/images/factory-reset/nandcheck.png)

2. Ha minden rendben van, az eredménynek az alábbihoz hasonlóan kell kinéznie. Ha **bármilyen** hiba feltűnik, **NE HASZNÁLD** ezt a NAND-ot, és ne próbáld meg újra, mert ez károsíthatja vagy brickelheti a Wii-odat. Ha későbbi próbálkozásoknál is hibákat kapsz, csatlakozz a [Nintendo Homebrew Discord](https://discord.gg/C29hYvh)-hoz és menj a `#wii-vwii-assistance` csatornához segítségért.

    ![](/images/factory-reset/nandcheckresult.png)

3. Helyezd át a `blankNand.bin` fájlt a Wii-od SD-kártyájára, és nevezd át `nand.bin`-re, hogy a BootMii segítségével flashelni lehessen. Ne feledd, hogy ne írd felül a meglévő NAND-ot!

    ![](/images/factory-reset/nandname.png)

---

::: tip

**Most, hogy van egy üres NAND-od, helyre állíthatod azt a Wii-odon a BootMii segítségével.**

[Folytatás a BootMii Recovery-vel →](bootmiirecover){.btn .btn-solid}

:::
