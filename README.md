# SUPER CARS II — Arcade Combat Racing (supercars2)

Toppstyrt arcade-bilkamp i HTML5 Canvas + Web Audio API, inspirert av Amiga-klassikeren *Super Cars II*:
- 4 baner med hoppramper, oljeflekker, pickups, missiler, miner, nitro og garasjeoppgraderinger
- 1-spiller mesterskap og 2-spiller lokal splitscreen
- Runde- og mesterskapsrekorder lagres i localStorage

## Spill lokalt

```bash
node server.js
```

Åpnes på http://127.0.0.1:8082/ (endre med PORT / HOST). Spillet er én enkelt index.html uten byggesteg, så den kan også åpnes direkte i nettleseren.

## Live

- GitHub Pages: https://tussienorway.github.io/supercars2/ (publiseres automatisk fra main)

## Kontroller

| Handling | Spiller 1 | Spiller 2 (splitscreen) |
| --- | --- | --- |
| Gass / brems / styre | W S A D (i 1P også piltaster) | I K J L eller piltaster |
| Missil | Space / F | O / Enter |
| Mine | Q / X (i 1P også Shift) | U |
| Nitro | E / C | H |

- Pause: P eller Esc. Spillet pauses også automatisk når vinduet mister fokus.
- Lyd av/på: M eller lydknappen. Valget huskes til neste gang.
- Mobil/nettbrett: berøringsknapper og en pause-knapp vises på enheter med berøringsskjerm.
