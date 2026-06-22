# 🎡 Spin the wheel — Sparring partner Halim

Een mini-webapp die het draairad uit de video nabootst. Draai het rad en
vind je sparring partner!

**Live:** _(zie GitHub Pages link in de repo-settings / hieronder)_

## De grap 🤫

Het rad ziet er volledig willekeurig uit — het spint, het zwiept, het maakt
spanning op met 6 tot 8 volledige slagen en wat ruis. Maar het komt **altijd
op Djordy** terecht. Iedereen mag draaien, niemand wint behalve Djordy.

## Hoe het werkt

- `index.html` — alles zit in één bestand (canvas-rad, spin-logica, confetti).
- De spin-functie kiest een van de "Djordy"-segmenten en berekent precies de
  einddraaihoek zodat dat segment onder de pointer stopt. De random aantal
  slagen + lichte jitter binnen de slice maken het natuurlijk.

## Lokaal draaien

Open gewoon `index.html` in je browser, of:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Namen op het rad: Djordy · Michael · Rolo · Sander · Joep
