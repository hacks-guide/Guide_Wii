---
outline: false
---

# Dump dei giochi Wii/GameCube

Questa guida spiega come eseguire il dump dei dischi di gioco GameCube o Wii su una scheda SD locale o su un'unità USB.

## Compatibilità dei dump

::: warning

Tutte le console eccetto Wii originale **non possono** eseguire il dump dei dischi GameCube. Questo perché la Family Edition, Wii U e Wii mini sono tutte dotate di unità ottiche che bloccano il firmware dal leggere quei dischi, oltre ai meccanismi di rigetto dei dischi da 8cm nelle console con lettore frontale. L'unica eccezione è se l'unità a dischi di Wii originale viene usata sulla Family Edition.

:::

Il successo del processo di dump dipende da diversi fatto, tra cui, ma non solo, i seguenti:

- Il modello e il tipo dell'unità ottica nella console
- Le condizioni del disco da eseguire il dump
- Le condizioni dell'unità ottica

Fattori come l'accumulo di polvere o la mancanza di cura possono portare il laser dell'unità ottica della console sull'orlo della funzionalità prevista; a sua volta, ciò potrà causare errori intermittenti in CleanRip (poiché richiede stabilità per il processo di dump).

Per i dischi a doppio strato, il problema è amplificato. La console potrebbe leggere bene i dischi a singolo strato o quelli GameCube, ma con uno a doppio strato potrebbe riprodurre un suono caratteristico (come un "zanc zanc zanc") prima di dare un errore di lettura. Ciò può indicare che il laser è fallimentare O che è ostruito da polvere o altri detriti; questo è perché le unità ottiche hanno bisogno di maggiore potenza e precisione per leggere i dischi a doppio strato.

Potrebbe essere impossibile eseguire un dump anche di un gioco che funziona bene, particolarmente se ha vari graffi. Potrebbe anche risultare in un dump con un checksum MD5 leggermente diverso dal database di Redump a causa di discrepanze di lettura molto leggere.

## Processo di dump

### Requisiti

- Una scheda SD o un'unità USB con ampio spazio libero (1,3GB per dischi GameCube, 4,7GB per dischi a singolo strato e 8,5GB per dischi a doppio strato)
- [CleanRip](https://oscwii.org/library/app/cleanrip)

### Sezione I - Preparazione

1. Spegni la console.

2. Inserisci la scheda SD o l'unità USB nel computer.

3. Copia la cartella `apps` dal `.zip` di CleanRip nella root della scheda SD o dell'unità USB.

4. Reinserisci la scheda SD o l'unità USB nella console.

5. Accendi la console e avvia l'Homebrew Channel.

6. Avvia CleanRip dalla lista degli homebrew.

   ![](/images/homebrew/CleanRip/hbc-select.png)

7. Premi il pulsante `A` per accettare la clausola del software.

   ![](/images/homebrew/CleanRip/software-disclaimer.png)

8. Quando richiesto, seleziona `Yes` per calcolare i checksum del disco.

   ![](/images/homebrew/CleanRip/checksum.png)

9. Seleziona il dispositivo su cui eseguire il dump dei dati di gioco.

   - Read Only legge un disco nella sua interezza e lo convalida col database interno dei checksum di Redump.

   ![](/images/homebrew/CleanRip/device.png)

10. Selezionare il tipo di filesystem del dispositivo (dovrebbe essere FAT nella maggior parte dei casi).

    ![](/images/homebrew/CleanRip/filesystem.png)

11. Assicurati che il dispositivo sia connesso al sistema e premi il pulsante `A` per procedere.

    ![](/images/homebrew/CleanRip/insertdevice.png)

12. CleanRip chiederà di scaricare i file DAT da redump.info (usato per verificare l'integrità dei dump dei giochi). Se non sei connesso a Internet, puoi selezionare `No`. Altrimenti, seleziona `Yes`.

    - Se avevi già scaricato i file DAT, CleanRip chiederà di aggiornarli. Puoi scegliere se farlo o meno.

    ![](/images/homebrew/CleanRip/redump.png)

13. Inserisci il disco di cui effettuare il dump, poi premi `A` per continuare.

    ![](/images/homebrew/CleanRip/insertdisc.png)

### Section II - Dump di un disco

:::details Dischi Wii a doppio strato

Le informazioni sono state prese direttamente dalla [wiki di Dolphin](https://wiki.dolphin-emu.org/index.php?title=Category:Dual_Layer_Disc_games).

- Disney Infinity
- The Last Story
- Metroid: Other M
- Metroid Prime: Trilogy
- Miburi & Teburi
- Raving Rabbids: Party Collection
- Sakura Wars: So Long, My Love
- Samurai Warriors 3
- Sengoku Musou 3 Moushouden
- Super Smash Bros. Brawl
- The Hip Hop Dance Experience
- Xenoblade Chronicles
- Zumba Fitness: World Party

:::

::: warning

Se ricevi un errore di lettura non recuperabile, assicurati che il disco su cui esegui il dump sia pulito e che la console riesca a leggerlo correttamente. Potresti comunque ricevere questo errore anche se entrambi i casi sono veri. Se l'errore persiste, prova un altro disco o un'altra console.

:::

::: warning

Se CleanRip non riesce a rilevare il tipo del disco, chiederà di inserirlo prima di procedere.

:::

Scegli la sezione sottostante in base a quale disco vuoi eseguire il dump.

::::: tabs

:::: tab Disco Wii (singolo strato)

1. Verrà chiesto di scegliere le impostazioni per il processo. Nella maggior parte dei casi queste impostazioni non vanno toccate.

   ![](/images/homebrew/CleanRip/wiisettings.png)

2. Verrà chiesto se il disco è un Datel senza licenza. Nella maggior parte dei casi è `No`.

   ![](/images/homebrew/CleanRip/dateldisc.png)

3. Verrà chiesto se vuoi memorizzare le impostazioni per l'uso futuro nella sessione attuale. Nella maggior parte dei casi è `No`.

   ![](/images/homebrew/CleanRip/rmbsettings.png)

4. Verrà eseguito il dump del disco. Aspetta con pazienza la fine del processo, in quanto richiede la lettura e la riscrittura di tutti i 4,7 GB del DVD. Dovrebbe impiegarci 15-25 minuti in base alla velocità di lettura.

   ![](/images/homebrew/CleanRip/wiiprogress.png)

5. Una volta concluso il processo di dump, CleanRip mostrerà il checksum MD5 del dump completato. Premi `A` per procedere.

   ![](/images/homebrew/CleanRip/wiidumpcomplete.png)

6. Verrà chiesto se vuoi eseguire il dump di un altro disco. Premi `A` per ripetere il processo o `B` per uscire dal programma.

   ![](/images/homebrew/CleanRip/dumpagain.png)

::::

:::: tab Disco Wii (doppio strato)

1. Verrà chiesto di scegliere le impostazioni per il processo. Nella maggior parte dei casi queste impostazioni non vanno toccate.

   ![](/images/homebrew/CleanRip/wiisettings.png)

2. Verrà chiesto se il disco è un Datel senza licenza. Nella maggior parte dei casi è `No`.

   ![](/images/homebrew/CleanRip/dateldisc.png)

3. Verrà chiesto se vuoi memorizzare le impostazioni per l'uso futuro nella sessione attuale. Nella maggior parte dei casi è `No`.

   ![](/images/homebrew/CleanRip/rmbsettings.png)

4. Verrà eseguito il dump del disco. Aspetta con pazienza la fine del processo, in quanto richiede la lettura e la riscrittura di tutti i 8,5 GB del DVD. Dovrebbe impiegarci 30-40 minuti in base alla velocità di lettura.

   ![](/images/homebrew/CleanRip/dualwiiprogress.png)

5. Una volta concluso il processo di dump, CleanRip mostrerà il checksum MD5 del dump completato. Premi `A` per procedere.

   ![](/images/homebrew/CleanRip/dualwiidumpcomplete.png)

6. Verrà chiesto se vuoi eseguire il dump di un altro disco. Premi `A` per ripetere il processo o `B` per uscire dal programma.

   ![](/images/homebrew/CleanRip/dumpagain.png)

::::

:::: tab Disco GameCube

1. Verrà chiesto se il disco è un Datel senza licenza. Nella maggior parte dei casi è `No`.

   ![](/images/homebrew/CleanRip/dateldisc.png)

2. Verrà chiesto se vuoi memorizzare le impostazioni per l'uso futuro nella sessione attuale. Nella maggior parte dei casi è `No`.

   ![](/images/homebrew/CleanRip/rmbsettings.png)

3. Verrà eseguito il dump del disco. Aspetta con pazienza la fine del processo, in quanto richiede la lettura e la riscrittura di tutti i 1,3 GB del DVD mini. Dovrebbe impiegarci 8-13 minuti in base alla velocità di lettura.

   ![](/images/homebrew/CleanRip/gcprogress.png)

4. Una volta concluso il processo di dump, CleanRip mostrerà il checksum MD5 del dump completato. Premi `A` per procedere.

   ![](/images/homebrew/CleanRip/gcdumpcomplete.png)

5. Verrà chiesto se vuoi eseguire il dump di un altro disco. Premi `A` per ripetere il processo o `B` per uscire dal programma.

   ![](/images/homebrew/CleanRip/dumpagain.png)

::::

:::::

---

::: tip

**Ritorna all'indice del sito, o continua con Gestire i backup Wii e GameCube per ridurne la dimensione e poterli avviare.**

[← Ritorna all'indice](site-navigation){.btn .btn-solid} [Continua con la gestione dei backup Wii e GameCube →](backups){.btn .btn-solid}

:::
