# Flash adattatore Ethernet Apple A1277 per Wii e Wii U

La seguente guida delinea come flashare un adattatore Ethernet USB Apple (modello A1277) per l'utilizzo su tutta la famiglia Wii e Wii U. Una volta flashato, il A1277 funzionerà in modo identico a un adattatore LAN Wii RVL-015.

## Requisiti

::: warning

DEVI avere un browser basato su Chromium in grado di funzionalità WebUSB per i passaggi di questa guida. Ciò significa che Mozilla Firefox, Safari e altri browser non funzioneranno.

:::

::: tip

Nota che questa guida manca di istruzioni per ChromeOS/Android in quanto sono in lavorazione.

:::

- Un adattatore Ethernet USB Apple (modello A1277)
- Un PC Windows/macOS/ChromeOS/Linux o un telefono Android (con adattatore OTG)
- Una console Wii, Wii U o Wii mini
- Un browser basato su Chromium (come Chrome, Brave o Edge)
- Lo [strumento di flash WebUSB per l'A1277](https://itwasntmewhofarted.com/ethernet/)

## Sezione I - Flash dell'adattatore

Questa sezione verrà divisa a seconda che tu abbia un computer Windows, macOS o Linux, in quanto ogni sistema ha passaggi diversi in base a se l'adattatore viene letto automaticamente dal sistema e dallo strumento di flash.

::::: tabs

::::tab Windows

::: info

Questa sezione è stata testata su Windows 11 IoT Enterprise LTSC 2024 (24H2). Dovrebbe funzionare da Windows 10 in su, a condizione che i requisiti del browser e del collegamento USB siano soddisfatti. Non possiamo garantire che funzioni su Windows 8.1 o precedenti.

:::

::: tip

**Informazioni importanti**

Nota che dopo aver flashato l'A1277, sarà bloccato come adattatore di rete in Gestione dispositivi. Di conseguenza, non sarai in grado di ripristinare il backup `.bin` dell'EEPROM originale a meno che non scarichi [Zadig](https://zadig.akeo.ie/) e lo usi per ripristinare manualmente il driver WinUSB sull'A1277. Dopo aver fatto ciò, potrai seguire i processi come normale per ripristinare l'EEPROM originale dell'A1277.

Se usi il browser Brave, dovrai disattivare Shields se interferisce con il processo di flash.

:::

1. Inserisci l'Apple A1277 nel computer. Digita `devmgmt.msc` in Cerca o nel menu Start per aprire Gestione dispositivi. Dovresti vedere apparire `Apple USB Ethernet Adapter` sotto `Altri dispositivi`.

    ![](/images/networking/a1277-flasher/pre-devmgmt.png)

2. Clicca col tasto destro su `Apple USB Ethernet Adapter` e seleziona `Aggiorna driver`.

    ![](/images/networking/a1277-flasher/devmgmt-upd-1.png)

3. Seleziona `Cerca i driver nel computer` nella finestra a comparsa.

    ![](/images/networking/a1277-flasher/devmgmt-upd-2.png)

4. Seleziona `Scegli da un elenco di driver disponibili nel computer` nella finestra seguente.

    ![](/images/networking/a1277-flasher/devmgmt-upd-3.png)

5. Nell'elenco di selezione dispositivi, scendi, scegli `Dispositivi USB (Universal Serial Bus)` e clicca `Avanti`.

    ![](/images/networking/a1277-flasher/devmgmt-upd-4.png)

6. Seleziona `Dispositivo WinUSB` come produttore e `Dispositivo WinUSB` come modello. Poi, clicca `Avanti`.

    ![](/images/networking/a1277-flasher/devmgmt-upd-5.png)

7. Nella finestra a comparsa `Avviso aggiornamento driver`, clicca `Sì` per confermare l'installazione del driver.

    ![](/images/networking/a1277-flasher/devmgmt-upd-6.png)

8. Attendi che l'installazione termini, poi clicca `Chiudi` nella finestra di aggiornamento del driver. Ora dovresti vedere apparire `Apple USB Ethernet Adapter` sotto `Dispositivi USB (Universal Serial Bus)` come mostrato:

    ![](/images/networking/a1277-flasher/post-devmgmt.png)

9. Vai allo strumento di flash elencato nei requisiti sopra. Dovresti vedere la seguente pagina:

    ![](/images/networking/a1277-flasher/flashing-site-windows.png)

10. Premi `Select USB Adapter` per aprire la selezione dell'adattatore USB per WebUSB, poi seleziona `Apple USB Ethernet Adapter`.

    ![](/images/networking/a1277-flasher/select-eth-adapter-win-1.png)

    ![](/images/networking/a1277-flasher/select-eth-adapter-win-2.png)

11. Il dispositivo dovrebbe apparire con il suo indirizzo MAC e numero seriale. Premi il pulsante `Flash to generic AX88772` quando pronto. Inizierà a flashare immediatamente senza conferma, il che dovrebbe richiedere circa 15-20 secondi. Inoltre eseguirà il backup in `.bin` dell'EEPROM originale per il ripristino, se necessario; tienilo al sicuro!

    ![](/images/networking/a1277-flasher/pre-flash-windows.png)

12. Una volta terminato il processo, la finestra informativa dovrebbe apparire come segue:

    ```md
    > Flashing AX88772 image (MAC: AA:BB:CC:DD:EE:FF, Serial: ABC123, Product: "AX88772")...
    > Flashed 64 / 256 words...
    > Flashed 128 / 256 words...
    > Flashed 192 / 256 words...
    > Flashed 256 / 256 words...
    > SUCCESS! Unplug and reconnect adapter to enumerate as 0b95:7720 ("AX88772").
    ```

    Ora dovrai scollegare l'adattatore e reinserirlo nel computer.

13. Il dispositivo ora dovrebbe apparire come ASIX AX88772 sullo strumento di flash, con l'opzione di ripristinare il backup `.bin` originale scaricato prima del flash. Se non si ricarica automaticamente dopo aver ricollegato il dispositivo, premi di nuovo `Select USB Adapter` e seleziona l'AX88772.

    ![](/images/networking/a1277-flasher/post-flash-windows.png)

14. Puoi anche verificare che il flash sia stato eseguito con successo tramite Gestione dispositivi. Dovrebbe apparire come il dispositivo seguente sotto `Schede di rete`:

    ![](/images/networking/a1277-flasher/post-flash-devmgmt.png)

::: info

Il processo di flash è ora concluso e puoi usare l'adattatore sulla famiglia Wii/Wii U. Procedi alla [sezione II](#section-ii---using-on-console).

:::

::::

::::tab macOS

::: info

Questa sezione è stata testata su una macchina virtuale di macOS Sonoma 14.8.10. Dovrebbe funzionare in modo affidabile su hardware reale a condizione che i requisiti del browser siano soddisfatti (ricorda che NON PUOI usare Safari).

:::

::: tip

**Informazioni importanti**

macOS non ha bisogno di istruzioni speciali per flashare tra A1277 e AX88772 su un browser basato su Chromium.

Se usi il browser Brave, dovrai disattivare Shields se interferisce con il processo di flash.

:::

1. Inserisci l'Apple A1277 nel computer. Se apri il Resoconto di sistema, dovresti vedere il seguente dispositivo apparire sotto `USB`:

    ![](/images/networking/a1277-flasher/sysreport-apple.png)

2. Vai allo strumento di flash elencato nei requisiti sopra. Dovresti vedere la seguente pagina:

    ![](/images/networking/a1277-flasher/flashing-site-macos.png)

3. Premi `Select USB Adapter` per aprire la selezione dell'adattatore USB per WebUSB, poi seleziona `Apple USB Ethernet Adapter`.

    ![](/images/networking/a1277-flasher/select-eth-adapter-macos-1.png)

    ![](/images/networking/a1277-flasher/select-eth-adapter-macos-2.png)

4. Il dispositivo dovrebbe apparire con il suo indirizzo MAC e numero seriale. Premi il pulsante `Flash to generic AX88772` quando pronto. Inizierà a flashare immediatamente senza conferma, il che dovrebbe richiedere circa 15-20 secondi. Inoltre eseguirà il backup in `.bin` dell'EEPROM originale per il ripristino, se necessario; tienilo al sicuro!

    ![](/images/networking/a1277-flasher/pre-flash-macos.png)

5. Una volta terminato il processo, la finestra informativa dovrebbe apparire come segue:

    ```md
    > Flashing AX88772 image (MAC: AA:BB:CC:DD:EE:FF, Serial: ABC123, Product: "AX88772")...
    > Flashed 64 / 256 words...
    > Flashed 128 / 256 words...
    > Flashed 192 / 256 words...
    > Flashed 256 / 256 words...
    > SUCCESS! Unplug and reconnect adapter to enumerate as 0b95:7720 ("AX88772").
    ```

    Ora dovrai scollegare l'adattatore e reinserirlo nel computer.

6. Il dispositivo ora dovrebbe apparire come ASIX AX88772 sullo strumento di flash, con l'opzione di ripristinare il backup `.bin` originale scaricato prima del flash. Se non si ricarica automaticamente dopo aver ricollegato il dispositivo, premi di nuovo `Select USB Adapter` e seleziona l'AX88772.

    ![](/images/networking/a1277-flasher/post-flash-macos.png)

7. Puoi anche verificare che il flash sia stato eseguito con successo tramite Resoconto di sistema. Dovrebbe apparire come il dispositivo seguente sotto `USB`:

    ![](/images/networking/a1277-flasher/sysreport-asix.png)

::: info

Il processo di flash è ora concluso e puoi usare l'adattatore sulla famiglia Wii/Wii U. Procedi alla [sezione II](#section-ii---using-on-console).

:::

::::

::::tab Linux

::: info

Questa sezione è stata testata su Fedora 45 (Workstation Edition) e dovrebbe funzionare su qualsiasi distribuzione, a condizione che i requisiti del browser e del collegamento USB siano soddisfatti.

:::

::: tip

**Informazioni importanti**

La maggior parte degli utenti noterà che il browser non ha la possibilità di collegarsi direttamente a un dispositivo USB come l'A1277, questo a causa di come i permessi sono progettati su Linux. Come tale, si dovrebbe eseguire il comando di creazione della regola UDEV nel passaggio 2 a meno che SAI in anticipo che il dispositivo funzionerà.

Se esegui il comando nel passaggio 2 e il dispositivo continua a non collegarsi sul browser anche dopo aver verificato quanto sopra, ricollegalo e riavvia il browser.

Se stai usando un browser installato tramite Flatpak o Snap, potrebbe essere necessario passare a un browser installato dal gestore dei pacchetti di sistema (ad es. apt, dnf, ecc) o concedere l'accesso diretto alle porte USB. Questo perché la sandbox normalmente blocca l'accesso ai dispositivi a livello di sistema.

Se usi il browser Brave, dovrai disattivare Shields se interferisce con il processo di flash.

:::

1. Inserisci l'Apple A1277 nel computer. Quando esegui `lsusb`, dovrebbe apparire come il dispositivo seguente (bus e numero potrebbero cambiare):

    ```shell
    Bus 001 Device 036: ID 05ac:1402 Apple, Inc. Ethernet Adapter [A1277]
    ```

2. Esegui il seguente comando nel terminale (dovrai inserire la password in quanto utilizza sudo). Creerà delle regole UDEV per entrambi gli adattatori `05ac:1402` (Apple A1277) e `0b95:7720` (ASIX AX88772)\` sul sistema, e permetterà al browser di flashare il dispositivo tra entrambi gli ID.

    ```shell
    echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="05ac", ATTR{idProduct}=="1402", MODE="0666"
    SUBSYSTEM=="usb", ATTR{idVendor}=="0b95", ATTR{idProduct}=="7720", MODE="0666"' | sudo tee /etc/udev/rules.d/50-a1277-webusb.rules && sudo udevadm control --reload-rules && sudo udevadm trigger
    ```

3. Vai allo strumento di flash elencato nei requisiti sopra. Dovresti vedere la seguente pagina:

    ![](/images/networking/a1277-flasher/flashing-site-linux.png)

4. Premi `Select USB Adapter` per aprire la selezione dell'adattatore USB per WebUSB, poi seleziona `Apple USB Ethernet Adapter`.

    ![](/images/networking/a1277-flasher/select-eth-adapter-linux-1.png)

    ![](/images/networking/a1277-flasher/select-eth-adapter-linux-2.png)

5. Il dispositivo dovrebbe apparire con il suo indirizzo MAC e numero seriale. Premi il pulsante `Flash to generic AX88772` quando pronto. Inizierà a flashare immediatamente senza conferma, il che dovrebbe richiedere circa 15-20 secondi. Inoltre eseguirà il backup in `.bin` dell'EEPROM originale per il ripristino, se necessario; tienilo al sicuro!

    ![](/images/networking/a1277-flasher/pre-flash-linux.png)

6. Una volta terminato il processo, la finestra informativa dovrebbe apparire come segue:

    ```md
    > Flashing AX88772 image (MAC: AA:BB:CC:DD:EE:FF, Serial: ABC123, Product: "AX88772")...
    > Flashed 64 / 256 words...
    > Flashed 128 / 256 words...
    > Flashed 192 / 256 words...
    > Flashed 256 / 256 words...
    > SUCCESS! Unplug and reconnect adapter to enumerate as 0b95:7720 ("AX88772").
    ```

    Ora dovrai scollegare l'adattatore e reinserirlo nel computer.

7. Il dispositivo ora dovrebbe apparire come ASIX AX88772 sullo strumento di flash, con l'opzione di ripristinare il backup `.bin` originale scaricato prima del flash. Se non si ricarica automaticamente dopo aver ricollegato il dispositivo, premi di nuovo `Select USB Adapter` e seleziona l'AX88772.

    ![](/images/networking/a1277-flasher/post-flash-linux.png)

8. Puoi anche verificare che il flash sia stato eseguito con successo eseguendo `lsusb` nel terminale. Dovrebbe apparire come il dispositivo seguente (bus e numero potrebbero cambiare):

    ```shell
    Bus 001 Device 040: ID 0b95:7720 ASIX Electronics Corp. AX88772
    ```

::: info

Il processo di flash è ora concluso e puoi usare l'adattatore sulla famiglia Wii/Wii U. Procedi alla [sezione II](#section-ii---using-on-console).

:::

::::

:::::

## Sezione II - Uso su console

::: warning

Nota che se stai usando Wii mini, il sistema deve avere le funzionalità Ethernet riabilitate manualmente. Abbiamo una guida su come farlo nella pagina [Completamento dell'installazione (Wii mini)](mini-finalizing-setup#wii-mini-ethernet-enable). Una volta ripristinate, avrai automaticamente la funzionalità Internet una volta che l'adattatore è connesso alla console; non c'è bisogno di modificare alcuna impostazione!

:::

::: tip

Nota che questa guida manca di istruzioni per la configurazione di rete per Wii U in quanto sono in lavorazione.

:::

Una volta che il processo di flash è stato completato, il dispositivo può ora essere utilizzato sulla console. Ogni sezione delinea come utilizzare la configurazione di rete integrata per configurare Internet cablato.

::::: tabs

::::tab Wii

::: warning

Se ricevi un errore 51422 durante il prova di connessione, l'adattatore non è stato flashato, oppure stai usando un adattatore Ethernet non compatibile.

:::

::: tip

Se c'è già una connessione chiamata `Cablata`, cliccaci sopra ed esegui un prova di connessione. Se ha successo, assicurati che la connessione sia circondata da angoli rossi O che hai selezionato `Utilizza questa connessione`. Se non hai alcuna connessione libera, vai in una già esistente e seleziona `Cancella`.

:::

1. Nel menu Wii, vai su `Opzioni wii` in basso a sinistra dello schermo.

    ![](/images/networking/a1277-flasher/wii-netsetup-1.png)

2. Seleziona `Impostazioni console Wii`.

    ![](/images/networking/a1277-flasher/wii-netsetup-2.png)

3. Alla pagina 2, seleziona `Internet`.

    ![](/images/networking/a1277-flasher/wii-netsetup-3.png)

4. Seleziona `Impostazioni di collegamento`.

    ![](/images/networking/a1277-flasher/wii-netsetup-4.png)

5. Seleziona una connessione etichettata `Nessuna`.

    ![](/images/networking/a1277-flasher/wii-netsetup-5.png)

6. Seleziona `Connessione via cavo LAN`.

    ![](/images/networking/a1277-flasher/wii-netsetup-6.png)

7. Vedrai un messaggio che dice `Sarà eseguita una prova di connessione`. Seleziona `OK` per procedere.

    ![](/images/networking/a1277-flasher/wii-netsetup-7.png)

8. La console proverà a connettersi ai server di Nintendo e, se ha successo (come visto qui), etichetterà la connessione come attiva. Ora puoi procedere a utilizzare la console come di norma!

    ![](/images/networking/a1277-flasher/wii-netsetup-8.png)

::::

::::tab Wii U

::::

:::::

---

[← Ritorna all'indice](site-navigation){.btn .btn-solid}
