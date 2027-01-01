# Contentbomb

Contentbomb è un exploit per Wii che viene eseguito tramite la gestione canali della scheda SD. È compatibile con le versioni del menu Wii dalla 2.0 alla 4.3 in tutte le regioni e può essere eseguito tramite un binario universale per tutte le combinazioni di versione/regione. In più, supporta tutte le versioni del menu vWii.

Questo exploit può essere usato anche per modificare più console alla volta usando gli stessi file, in quanto non richiede di alcuna informazione univoca per essere eseguito.

::: info

Per istruzioni su come formattare una scheda SD in modo corretto, vedi [questa guida](https://wiki.hacks.guide/wiki/Formatting_an_SD_card). Se hai problemi a formattare in FAT32, dovresti assolutamente controllarla.

Le schede SD di dimensioni superiori a 2GB non funzionano con le versioni del menu Wii precedenti alla 4.0.

:::

:::details Informazioni tecniche

Contentbomb è stato scoperto intorno a settembre 2026 come parte dello sviluppo dell'emulatore Gamecube e Wii [Gecko](https://github.com/ioncodes/gecko). L'autore sia dell'exploit che dell'emulatore menzionato è Layle (conosciuto anche come ioncodes). Contentbomb mira all'algoritmo di decompressione Yaz0 usato nella gestione canali della scheda SD attraverso le icone di canali creati appositamente. Queste icone causano un buffer overflow che corrompe i metadati ciscostanti, portando all'esecuzione di codice arbitrario. Il payload è attivato uscendo dal menu, che ti consente di scegliere se eseguire il boot.elf dalla scheda SD (o boot.dol se non presente).

Per informazioni tecniche più dettagliate, leggi il [primo](https://layle.me/posts/contentbomb/) e il [secondo](https://layle.me/posts/contentbomb-update/) blog di Layle al riguardo. Puoi anche vedere il [codice sorgente](https://github.com/ioncodes/wii-exploits) dell'exploit o visitare il suo [Twitter](https://x.com/layle_ctf).

:::

## Requisiti

- Una console Wii o vWii su una versione supportata
- Una scheda SD [formattata in FAT32/MS-DOS](https://wiki.hacks.guide/wiki/Formatting_an_SD_card)
- L'ultima versione di [Contentbomb](https://github.com/ioncodes/wii-exploits/releases/tag/latest)

### Sezione I - Preparazione

1. Inserisci la scheda SD che userai per avviare l'exploit nel computer.
    - Assicurati che la levetta della scheda SD sia in posizione sbloccata; questo assicura che i file possano essere copiati e che funzionerà su Wii!
2. Scarica `Contentbomb [Universal].zip` dal link sopracitato.

    ![](/images/exploits/contentbomb/cb-dl.png)

3. Copia i contenuti del file `.zip` nella root della scheda SD.
    - Se la scheda SD ha già dei file sopra, non c'è bisogno di rimuoverli. Unisci i contenuti del `.zip` nella scheda SD.

### Sezione II - Avviare l'exploit

::: tip

Se sei su vWii, salta il passaggio 3. La vWii non consente di entrare nelle Opzioni Wii nel menu originale.

:::

1. Inserisci la scheda SD nella console.
    - La scheda SD deve essere inserita nello slot SD situato nella parte anteriore della console. L'uso di un adattatore da SD a USB nella porta USB non funzionerà.
2. Nel menu Wii, vai su `Opzioni wii` in basso a sinistra dello schermo.

    ![](/images/exploits/contentbomb/cb-step1.png)

3. Vai su `Gestione dati`.

    ![](/images/exploits/contentbomb/cb-step2.png)

4. Vai su `Canali`.

    ![](/images/exploits/contentbomb/cb-step3.png)

5. Nel menu `Canali`, seleziona il pulsante `Scheda SD` in alto a destra dello schermo.

    ![](/images/exploits/contentbomb/cb-step4.png)

6. Dovresti vedere apparire tre canali `CONTENTBOMB`. Se stai usando una scheda SD che ha già diversi canali, dovrai scorrere a destra finché non vedi _almeno due_ di questi. Una volta che vedi i canali, premi il pulsante `Indietro` in basso a sinistra.

    ![](/images/exploits/contentbomb/cb-step5.png)

7. Dovrebbe apparire una finestra che dice `Run Contentbomb?`. Seleziona `Yes` per avviare l'eseguibile nella root della scheda SD (che dovrebbe essere l'HackMii Installer).
    - Se selezioni `No`, la console si riavvierà e non verrà eseguito nulla.

    ![](/images/exploits/contentbomb/cb-step6.png)

---

::: tip

**Ora che sei nell'HackMii Installer, potrai installare l'Homebrew Channel e BootMii, a seconda della tua console.**

[Continua con l'installazione di HBC/BootMii →](hbc){.btn .btn-solid}

:::
