---
outline: false
---

# Trasferire i salvataggi

Questa guida è un archivio di informazioni su come trasferire i salvataggi di gioco da e verso vari mezzi.

La prima riga di schede indica da dove si sta trasferendo, mentre la seconda verso dove. Ogni combinazione ha istruzioni diverse.

::::::: tabs id="from"

:::::: tab Da Wii/vWii

::::: tabs id="to-1"

:::: tab A Wii/vWii

<!-- From a Wii/vWii to another Wii/vWii -->

## Opzione I - Gestione dati

### Di cosa hai bisogno

- Una scheda SD formattata in FAT32/MS-DOS

### Istruzioni

1. Inserisci la scheda SD nella console Wii o Wii U.
2. Nel menu Wii, seleziona `Opzioni Wii` in basso a sinistra.
3. Seleziona `Gestione dati` (se su Wii), `Dati salvati`, poi `Wii`.
4. Seleziona un salvataggio che vuoi trasferire, poi clicca `Copia`.
   - Se il pulsante `Copia` è ingrigito, dovrai [installare Priiloader](priiloader) e abilitare l'hack `Remove NoCopy Save File Protection` per rimuovere la protezione da copia.
5. Ripeti il passaggio precedente per ciascun salvataggio che vuoi trasferire.
6. Una volta finito, inserisci la scheda SD nell'altra console.
7. Nel menu Wii, seleziona `Opzioni Wii` in basso a sinistra.
8. Seleziona `Gestione dati` (se su Wii), `Dati salvati`, poi `Wii`.
9. Seleziona la scheda `Scheda SD` in alto a destra.
10. Selezione uno dei salvataggi che hai copiato sulla scheda SD, poi clicca `Copia`.
11. Ripeti il passaggio precedente per ciascun salvataggio che hai copiato sulla scheda SD.

## Opzione II - SaveGame Manager GX

::: warning

Assicurati di aver installato i [cIOS](cios) prima di proseguire!

:::

### Di cosa hai bisogno

- L'Homebrew Channel su entrambi i sistemi
- Una scheda SD o un'unità USB
- [SaveGame Manager GX](https://oscwii.org/library/app/SaveGame_Manager_GX)

### Istruzioni

1. Estrai SaveGame Manager GX nella root della scheda SD o dell'unità USB e inseriscila nella prima console.
2. Avvia l'Homebrew Channel e poi SaveGame Manager GX.
3. Assicurati che la fonte sia impostata su Wii.
4. Trova il salvataggio e selezionalo, poi clicca `Extract`, poi `Default`.
   - Ripeti questo passaggio per gli altri salvataggi che vuoi copiare.
5. Premi il pulsante HOME ed esci da SaveGame Manager GX.
6. Inserisci la scheda SD nella console di destinazione.
7. Crea un nuovo file di salvataggio per ogni gioco. Ciò è necessario per farli sovrascrivere da SaveGame Manager GX.
8. Avvia l'Homebrew Channel e poi SaveGame Manager GX.
9. Assicurati che la fonte sia impostata su SD o su USB.
10. Seleziona ciascuno dei salvataggi e clicca `Install`.

::::

<!-- From a Wii/vWii to Dolphin Emulator -->

:::: tab A Dolphin

## Opzione I - Backup della NAND (Wii)

::: info

Importando il tuo backup della NAND su Dolphin, avrai effettivamente copiato tutto ciò che era nella console (al momento del backup).
Avrai anche il beneficio di accedere a [WiiConnect24](wiiconnect24) e [Nintendo Wi-Fi Connection](nintendowfc).

Se l'hai già fatto, usa il metodo **SaveGame Manager DX** per risparmiare tempo.

:::

### Di cosa hai bisogno

- [Un backup della NAND](nand-backup)
- [L'emulatore Dolphin](https://it.dolphin-emu.org/download)

### Istruzioni

1. Dopo aver creato il backup della NAND, inserisci la scheda SD nel PC e apri l'emulatore Dolphin.
2. Seleziona `Strumenti > Gestisci NAND > Importa backup NAND BootMii...`.
3. Nella finestra di dialogo che si apre, vai alla scheda SD e seleziona `nand.bin`.

## Opzione II - SaveGame Manager GX

::: warning

Assicurati di aver installato i [cIOS](cios) prima di proseguire!

:::

### Di cosa hai bisogno

- L'Homebrew Channel su Wii/vWii
- [SaveGame Manager GX](https://oscwii.org/library/app/SaveGame_Manager_GX)
- Una scheda SD o un'unità USB
- [L'emulatore Dolphin](https://it.dolphin-emu.org/download)

### Istruzioni

1. Sulla console, avvia l'Homebrew Channel e poi SaveGame Manager GX.
2. Trova il salvataggio che vuoi trasferire e selezionalo, poi clicca `Extract`, poi `Default`.
   - Ripeti questo passaggio per gli altri salvataggi che vuoi trasferire.
3. Una volta estratti tutti i file di salvataggio, premi HOME ed esci da SaveGame Manager GX.
4. Inserisci la scheda SD o l'unità USB nel PC.
5. Avvia l'emulatore Dolphin.
6. Seleziona `Strumenti > Importa salvataggio Wii...`.
7. Nella finestra di dialogo che si apre, vai nella cartella `savegames` della scheda SD o dell'unità USB e seleziona ciascun file .bin al suo interno.

::: info

Tieni a mente che puoi selezionarne solo uno alla volta, quindi dovrai ripetere l'ultimo passaggio per ogni file `.bin`.

:::

::::

:::::

::::::

:::::: tab Da Dolphin

::::: tabs id="to-2"

<!-- From Dolphin Emulator to another Wii/vWii -->

:::: tab A Wii/vWii

## Opzione I - Gestione dati

### Di cosa hai bisogno

- Una scheda SD

### Istruzioni

1. Avvia l'emulatore Dolphin.
2. Se vuoi esportare il salvataggio di un gioco specifico, facci clic col tasto destro da Dolphin e seleziona `Esporta salvataggio Wii`.
   - Se invece vuoi esportare tutti i salvataggi, seleziona `Strumenti > Esporta tutti i salvataggi Wii`.
3. Nella finestra di dialogo che si apre, seleziona la scheda SD. (Non entrare nelle altre cartelle!)
4. Espelli la scheda SD in modo sicuro, poi inseriscila nella console.
   - Se sei su Wii U, assicurati di avviare la modalità Wii.
5. Seleziona il pulsante `Opzioni Wii` in basso a sinistra.
6. Seleziona `Gestione dati` (se su Wii), `Dati salvati`, poi `Wii`.
7. Seleziona la scheda `Scheda SD` in alto a destra.
8. Seleziona ogni salvataggio che vuoi copiare sulla console e seleziona `Copia`.

## Opzione II - SaveGame Manager GX

::: warning

Assicurati di aver installato i [cIOS](cios) prima di proseguire!

:::

### Di cosa hai bisogno

- L'Homebrew Channel su Wii/vWii
- Una scheda SD o un'unità USB
- [SaveGame Manager GX](https://oscwii.org/library/app/SaveGame_Manager_GX)

### Istruzioni

1. Avvia l'emulatore Dolphin.
2. Se vuoi esportare il salvataggio di un gioco specifico, facci clic col tasto destro da Dolphin e seleziona `Esporta salvataggio Wii`.
   - Se invece vuoi esportare tutti i salvataggi, seleziona `Strumenti > Esporta tutti i salvataggi Wii`.
3. Nella finestra di dialogo che si apre, seleziona la scheda SD o l'unità USB. (Non entrare nelle altre cartelle!)
4. Espelli la scheda SD o l'unità USB in modo sicuro, poi inseriscila nella console.
   - Se sei su Wii U, assicurati di avviare la modalità Wii.
5. Avvia l'Homebrew Channel e poi SaveGame Manager GX.
6. Assicurati che la fonte sia impostata su SD o su USB.
7. Seleziona ciascuno dei salvataggi e clicca `Install`.

::::

<!-- From Dolphin Emulator to a GameCube Memory Card -->

:::: tab A Memory Card GameCube

### Di cosa hai bisogno

- Una console Wii dotata di porte GameCube e l'Homebrew Channel installato
- Una scheda SD o un'unità USB
- [GCMM](https://oscwii.org/library/app/gcmm)

### Istruzioni

::: info

Se Dolphin è impostato a usare una Memory Card in `.raw`, usa `Strumenti > Gestione Memory Card` per esportare i salvataggi in `.gci`.

:::

1. Avvia l'emulatore Dolphin.

2. Nel menu principale, seleziona `File > Apri cartella utente`.

3. Nella cartella che si apre, vai su `GC > [Regione] > Card A`.

4. Copia i file `.gci` che desideri trasferire sulla Memory Card.

5. Crea una cartella chiamata `MCBACKUP` nella scheda SD o nell'unità USB, poi incollaci i file `.gci` che hai copiato.

6. Scarica ed estrai GCMM nella root della scheda SD o dell'unità USB.

7. Espelli la scheda SD o l'unità USB dal PC in modo sicuro, poi inseriscila nella console.

8. Avvia l'Homebrew Channel e poi GCMM.

9. Seleziona il dispositivo dove sono stati incollati i file `.gci`.

   ![](/images/homebrew/gcsaves/gcmm-select-device.jpg)

10. Premi `+`/`X` per entrare in modalità Restore.

    ![](/images/homebrew/gcsaves/gcmm-menu.jpg)

11. Seleziona lo slot che contiene la Memory Card.

    ![](/images/homebrew/gcsaves/gcmm-mem-select.jpg)

12. Seleziona il salvataggio che vuoi ripristinare.

    - Se vuoi ripristinare tutti i salvataggi in `MCBACKUP`, premi `1`/`R`.

    ![](/images/homebrew/gcsaves/gcmm-restore-save.jpg)

13. Appena completato il ripristino, premi un pulsante qualsiasi per continuare.

::::

<!-- From Dolphin Emulator to Nintendont -->

:::: tab A Nintendont

### Istruzioni

1. Apri l'emulatore Dolphin e seleziona `Strumenti > Gestione Memory Card` dal menu principale.
2. Clicca il pulsante `Apri...` sotto Slot B.
3. Vai alla cartella `saves` nella scheda SD o nell'unità USB, poi seleziona il file `.raw` col nome dell'ID del gioco.
   - Se non hai già creato un salvataggio con Nintendont, clicca `Nuovo...` e imposta la Dimensione scheda su 251 blocchi.
   - Se stai usando una Memory Card per tutti i giochi, apri il file `ninmem.raw`/`ninmemj.raw` nella root della scheda SD o dell'unità USB.
4. Se Dolphin archivia i salvataggi in una cartella GCI (per predefinito):
   - Seleziona `Scambia con B`.
   - Seleziona `Importa...` e vai su `<REGIONE>/Card A/`.
   - Seleziona il/i file `.gci` che vuoi importare.
   Altrimenti, se Dolphin memorizza i salvataggi in un file `.raw`, seleziona i salvataggi dal lato sinistro e clicca `Copia su B`.

::::

:::::

::::::

:::::: tab Da Memory Card GameCube

::::: tabs id="to-3"

<!-- From a GameCube Memory Card to Dolphin Emulator -->

:::: tab A Dolphin

### Di cosa hai bisogno

- [GCMM](https://oscwii.org/library/app/gcmm)
- Una console Wii dotata di porte GameCube

### Istruzioni

1. Scarica ed estrai GCMM nella root della scheda SD o dell'unità USB.

2. Espelli la scheda SD o unità USB dal PC in modo sicuro, poi inseriscila nella console.

3. Avvia l'Homebrew Channel e poi GCMM.

4. Seleziona il dispositivo su cui copiare il file di salvataggio.

   ![](/images/homebrew/gcsaves/gcmm-select-device.jpg)

5. Premi `B`, `-`/`L` e `Y` per entrare in modalità Raw backup.

   ![](/images/homebrew/gcsaves/gcmm-menu.jpg)

6. Seleziona lo slot che contiene la Memory Card.

   ![](/images/homebrew/gcsaves/gcmm-mem-select.jpg)

7. Appena completato il dump, premi un pulsante qualsiasi per continuare.

8. Premi HOME/START per uscire da GCMM.

9. Inserisci la scheda SD o l'unità USB nel PC.

10. Apri l'emulatore Dolphin e seleziona `Strumenti > Gestione Memory Card` dal menu principale.

11. Clicca `Apri...` sotto Slot B.

12. Vai alla cartella `MCBACKUP` nella scheda SD o nell'unità USB e seleziona il file `.raw` appena creato.

13. Clicca `Scambia con B`.

14. Se Dolphin archivia i tuoi salvataggi in una cartella GCI (per predefinito):
    - Seleziona i salvataggi che vuoi copiare.
    - Clicca `Esporta come .gci`.
    - Esporta i file `.gci` in `<REGIONE>/Card A/`.

15. Altrimenti, se Dolphin memorizza i salvataggi in un file `.raw`:
    - Seleziona i salvataggi che vuoi copiare.
    - Clicca `Copia su A`.

::::

<!-- From a GameCube Memory Card to Nintendont -->

:::: tab A Nintendont

### Di cosa hai bisogno

- [GCMM](https://oscwii.org/library/app/gcmm)
- Una console Wii dotata di porte GameCube

### Istruzioni

1. Scarica ed estrai GCMM nella root della scheda SD o dell'unità USB.

2. Espelli la scheda SD o unità USB dal PC in modo sicuro, poi inseriscila nella console.

3. Avvia l'Homebrew Channel e poi GCMM.

4. Seleziona il dispositivo su cui copiare il file di salvataggio.

   ![](/images/homebrew/gcsaves/gcmm-select-device.jpg)

5. Premi `B`, `-`/`L` e `Y` per entrare in modalità Raw backup.

   ![](/images/homebrew/gcsaves/gcmm-menu.jpg)

6. Seleziona lo slot che contiene la Memory Card.

   ![](/images/homebrew/gcsaves/gcmm-mem-select.jpg)

7. Appena completato il dump, premi un pulsante qualsiasi per continuare.

8. Premi HOME/START per uscire da GCMM.

9. Inserisci la scheda SD o l'unità USB nel PC.

10. Copia il file `.raw` dentro `MCBACKUP` nella root del dispositivo utilizzato per Nintendont e rinominalo in `ninmem.raw`.
    - Se i tuoi giochi sono giapponesi, Nintendont userà `ninmemj.raw`, in quanto non funzionano molto bene quando sono presenti salvataggi di altre regioni.

11. Avvia Nintendont e imposta Memcard emulation su `multi [ ? ]`

::::

<!-- From a GameCube Memory Card to another GameCube Memory Card -->

:::: tab A Memory Card GameCube

### Di cosa hai bisogno

- Una console Wii dotata di porte GameCube

### Istruzioni

1. Inserisci entrambe le Memory Card nella console.

2. Avvia il menu Wii, poi clicca il pulsante Opzioni Wii in basso a sinistra.

   ![](/images/wii/wii-options.png)

3. Seleziona `Gestione dati > Dati salvati > Nintendo GameCube`.

4. Seleziona il gioco che vuoi copiare e clicca `Copia`.

   ![](/images/homebrew/gcsaves/gc-data-management.png)

::::

:::::

::::::

:::::: tab Da Nintendont

::::: tabs id="to-4"

<!-- From Nintendont to Dolphin Emulator -->

:::: tab A Dolphin

### Di cosa hai bisogno

- [L'emulatore Dolphin](https://it.dolphin-emu.org/download)

### Istruzioni

1. Inserisci la scheda SD o l'unità USB nel PC.
2. Apri l'emulatore Dolphin e seleziona `Strumenti > Gestione Memory Card` dal menu principale.
3. Clicca `Apri...` sotto Slot B.
4. Vai alla cartella `saves` nella scheda SD o nell'unità USB, poi apri il file `.raw` col nome dell'ID del gioco.
5. Clicca `Scambia con B`.
6. Se Dolphin archivia i tuoi salvataggi in una cartella GCI (per predefinito):
   - Seleziona i salvataggi che vuoi copiare.
   - Clicca `Esporta come .gci`.
   - Esporta i file `.gci` in `<REGIONE>/Card A/`.
7. Altrimenti, se Dolphin memorizza i salvataggi in un file `.raw`:
   - Seleziona i salvataggi che vuoi copiare.
   - Clicca `Copia su A`.

::::

<!-- From Nintendont to a GameCube Memory Card -->

:::: tab A Memory Card GameCube

### Di cosa hai bisogno

- L'Homebrew Channel installato sulla console
- Una scheda SD o un'unità USB
- [GCMM](https://oscwii.org/library/app/gcmm)

### Memory Card individuali (file .gci)

1. Inserisci la scheda SD o l'unità USB nel PC.

2. Crea una cartella chiamata `MCBACKUP`.

3. Copia i file `.gci` dalla cartella `saves` in questa appena creata.

4. Scarica ed estrai GCMM nella root della scheda SD o dell'unità USB.

5. Espelli la scheda SD o l'unità USB dal PC in modo sicuro, poi inseriscila nella console.

6. Avvia l'Homebrew Channel e poi GCMM.

7. Seleziona il dispositivo dove sono stati incollati i file `.gci`.

   ![](/images/homebrew/gcsaves/gcmm-select-device.jpg)

8. Premi `+`/`X` per entrare in modalità Restore.

   ![](/images/homebrew/gcsaves/gcmm-menu.jpg)

9. Seleziona lo slot che contiene la Memory Card.

   ![](/images/homebrew/gcsaves/gcmm-mem-select.jpg)

10. Seleziona il salvataggio che vuoi ripristinare.

    - Se vuoi ripristinare tutti i salvataggi in `MCBACKUP`, premi `1`/`R`.

    ![](/images/homebrew/gcsaves/gcmm-restore-save.jpg)

11. Appena completato il ripristino, premi un pulsante qualsiasi per continuare.

::::

:::::

::::::

:::::::

---

[← Ritorna all'indice](site-navigation){.btn .btn-solid}
