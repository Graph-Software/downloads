<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/graph-light.png">
  <img src="assets/graph-dark.png" width="72" height="72" alt="Graph">
</picture>

# Graph Software — download

Software audio di Graph: plugin, moduli per VCV Rack, linguaggi per programmare il suono e app, per macOS, Windows e Linux.

[English](README.md) · **Italiano**


## Per cominciare

<img src="assets/controlgraph.png" width="64" height="64" align="left" alt="ControlGraph">

Scarica ControlGraph, aprilo, e installa da lì tutto il resto. Controlla la firma di ogni file prima di installarlo, e tiene aggiornati i tuoi programmi. Non serve un account.
<br clear="left">

| Il tuo computer | Scarica |
|---|---|
| macOS 11 o più nuovo, Apple silicon | [ControlGraph-0.1.19-arm64.dmg](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-0.1.19-arm64.dmg) |
| macOS 11 o più nuovo, Apple silicon o Intel | [ControlGraph-0.1.19-universal.dmg](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-0.1.19-universal.dmg) |
| macOS 10.13 o più nuovo, Intel | [ControlGraph-0.1.19-legacy.dmg](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-0.1.19-legacy.dmg) |
| Linux, x86_64 (glibc 2.35 o più nuova, come Ubuntu 22.04) | [ControlGraph-x86_64.AppImage](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-x86_64.AppImage) |
| Linux, arm64 (glibc 2.35 o più nuova, come Ubuntu 22.04) | [ControlGraph-arm64.AppImage](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-arm64.AppImage) |
| Windows 8.1 o più nuovo, x64 | [ControlGraph-0.1.19-x64.msi](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-0.1.19-x64.msi) |
| Windows 11, ARM64 | [ControlGraph-0.1.11-arm64.msi](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-0.1.11-arm64.msi) |

- **macOS**: l'app non è ancora firmata con un Developer ID di Apple, quindi la prima volta macOS la ferma. Apri Impostazioni di Sistema › Privacy e sicurezza, e fai clic su «Apri comunque».
- **Windows**: l'installatore non è ancora firmato, quindi SmartScreen avvisa. Fai clic su «Ulteriori informazioni», poi su «Esegui comunque».

## Che cosa c'è

| Sezione | Che cos'è | Prodotti |
|---|---|---|
| [App](apps/README.it.md) | Programmi da usare da soli. | 7 |
| [Plugin](plugins/README.it.md) | Plugin per la tua DAW. | 24 |
| [Moduli](modules/README.it.md) | Moduli per VCV Rack. | 30 |
| [Linguaggi](languages/README.it.md) | Linguaggi per programmare il suono. | 3 |
| [Librerie](libraries/README.it.md) | Wavetable, preset e suoni. | 1 |

## Stato

Qui è tutto una versione di prova o un beta, per le persone a cui abbiamo chiesto di provarlo.

## Segnalazioni

Hai trovato un problema, o hai un'idea? [Apri una segnalazione](https://github.com/Graph-Software/downloads/issues/new/choose): scegli «Problem» o «Request».

## Sicurezza

ControlGraph controlla ogni file che scarica coi metadati firmati (The Update Framework) prima di installarlo. Per segnalare un problema di sicurezza non aprire una segnalazione pubblica: leggi [SECURITY.md](SECURITY.md).

## Per i programmi e gli assistenti AI

[catalog.json](catalog.json) elenca ogni prodotto con la versione, i sistemi, la licenza e i file; [llms.txt](llms.txt) è la guida breve per i modelli linguistici.

Le release segnate «Pre-release» («Manager data: …») sono dati per ControlGraph, e lì c'è anche il codice sorgente dei programmi open source che costruiamo: per usare i programmi non ti servono.

---

Graph Software è fatto da [Gauna](https://github.com/gaunamusic) — Francesco Gauna Rizzo, programmatore e fondatore.
