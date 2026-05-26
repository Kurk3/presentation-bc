# Tvorba moderných backendových riešení

Prezentácia bakalárskej práce **Adam Kurek**, vedúci **doc. Ing. Michal Černanský, PhD.** · FPV UCM Aplikovaná Informatika.

Postavená na [Reveal.js](https://revealjs.com) — dark hacker-green theme, JetBrains Mono pre kód, Space Grotesk pre text.

## Spustenie

Lokálne (potrebný HTTP server kvôli iframe / CORS):

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

## Deployment

Hostované na Vercel — statické súbory v root, žiadny build krok.

## Štruktúra

```
.
├── index.html          # Reveal.js prezentácia (47 snímok)
├── theme.css           # Dark hacker-green theme
├── image-cropped.png   # UCM logo (titulná snímka)
├── script_my.md        # Hovorený skript pre obhajobu
├── script.md           # Formálny skript verzia
└── Tvorba moderných backendových riešení.pdf   # PDF fallback
```

## Ovládanie počas prezentácie

| Klávesa | Akcia |
|--------|-------|
| `→` / `Space` | Ďalšia snímka / fragment |
| `←` | Predchádzajúca |
| `S` | Speaker view (notes + timer) |
| `F` | Fullscreen |
| `Esc` | Prehľad všetkých snímok |
| `?` | Pomocník |

## Export do PDF

```
http://localhost:8000/?print-pdf
```
Potom `⌘ + P` → Save as PDF (Landscape, žiadne margins).
