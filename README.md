# Aggiornamenti di GB-CAD

Qui ci sono solo i pacchetti di GB-CAD per Windows, Linux e macOS. GB-CAD li trova da solo all'avvio e propone di installarli (menu ? > Verifica aggiornamenti).

## Ultima versione: 2026-12-21-5b0bac8

- Windows: [GB-CAD-Rust-2026-12-21-5b0bac8-Windows-x64.msi](https://raw.githubusercontent.com/gbucciante/gbcad-aggiornamenti/rilascio-2026-12-21-5b0bac8/GB-CAD-Rust-2026-12-21-5b0bac8-Windows-x64.msi) (21.5 MB, SHA-256 `6d27a3266c9eec1bc4eb2e38ae6b328298089e40983dfa6e9d81275358832455`)
- Windows: [GB-CAD-Rust-2026-12-21-5b0bac8-Windows-x64.zip](https://raw.githubusercontent.com/gbucciante/gbcad-aggiornamenti/rilascio-2026-12-21-5b0bac8/GB-CAD-Rust-2026-12-21-5b0bac8-Windows-x64.zip) (20.0 MB, SHA-256 `63cef791f179f2a791c79b492e7918b5d86c0eeead0e4b9b4beec27021d0835f`)
- Linux: [GB-CAD-Rust-2026-12-21-5b0bac8-Linux-x64.tar.gz](https://raw.githubusercontent.com/gbucciante/gbcad-aggiornamenti/rilascio-2026-12-21-5b0bac8/GB-CAD-Rust-2026-12-21-5b0bac8-Linux-x64.tar.gz) (19.4 MB, SHA-256 `7b2febba6858cdb8bb6381cc7b4102c43823f666ba8cf44adde01dc3f3e17e6c`)

- Windows: doppio clic sull'MSI (o lo zip, senza installare).
- Linux x64 (glibc 2.31 o successiva): estrarre il .tar.gz e lanciare `./installa.sh` nella cartella GB-CAD.
- macOS 11 o successivo (Apple Silicon e Intel): estrarre lo zip e trascinare GB-CAD.app in Applicazioni; la prima volta clic destro > Apri.

## Novità

- GB-CAD ora c'è anche per **Linux x64** (Ubuntu 20.04, Debian 11, Fedora 32 e successive): estrarre il .tar.gz e lanciare `./installa.sh`.
- Gli aggiornamenti automatici funzionano anche su Linux e macOS: GB-CAD scarica il pacchetto, ne controlla l'impronta SHA-256, si chiude, si aggiorna e si riapre.
- Su Windows nessun cambiamento nel programma.

Le versioni precedenti stanno nei rami `rilascio-<data>-<commit>`.
