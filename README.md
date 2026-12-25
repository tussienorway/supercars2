# SUPER CARS II — Arcade Combat Racing (supercars2)

Toppstyrt arcade-bilkamp i HTML5 Canvas + Web Audio API, inspirert av Amiga-klassikeren *Super Cars II*:
- 4 baner med hoppramper, oljeflekker, pickups, missiler, miner, nitro og garasjeoppgraderinger
- 1-spiller mesterskap og 2-spiller lokal splitscreen (støtter tastatur og dual gamepad)
- Ekte kjørefølelse: håndbrekk/sladd, understyring, dynamisk dekkhvin (syntetisert Web Audio) og dekkrøyk
- Dual Gamepad API med haptisk rumble ved hopplandinger, treff, kollisjoner og nitro
- Fullskjerm-modus (<kbd>F11</kbd> / ⛶ UI-knapp) og berøringskontroller for mobil med sladd-knapp
- Vanskelighetsgrader (LETT, MEDIUM, VANSKELIG) og lagring av mesterskapsstatus i `localStorage`
- Runde- og mesterskapsrekorder lagres i `localStorage`

## Spill lokalt

```bash
node server.js
```

Åpnes på http://127.0.0.1:8082/ (endre med PORT / HOST). Spillet er én enkelt `index.html` uten byggesteg, så den kan også åpnes direkte i nettleseren.

## Live

- GitHub Pages: https://tussienorway.github.io/supercars2/ (publiseres automatisk fra main)

## Kontroller

| Handling | Spiller 1 | Spiller 2 (splitscreen) | Gamepad (1P / 2P) |
| --- | --- | --- | --- |
| Gass / brems / styre | W S A D (i 1P også piltaster) | I K J L eller piltaster | Venstre stikke / D-pad / RT & LT / A & B |
| Missil | Space / F | O / Enter | RB |
| Mine | Q / X | U | X (Square) |
| Nitro | E / C | H | Y (Triangle) |
| Håndbrekk / sladd | Shift | B / høyre Shift | LB |

- **Pause**: P eller Esc (eller Start på gamepad). Spillet pauses også automatisk når vinduet mister fokus.
- **Fullskjerm**: F11 eller ⛶-knappen i topplinjen.
- **Lyd av/på**: M eller lydknappen. Valget huskes i `localStorage`.
- **Mobil/nettbrett**: Touch-knapper med styrepiler, gass/brems, våpen og sladd-knapp (🛑).
