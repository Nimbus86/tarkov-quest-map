# Tarkov Quest Map

Interactieve quest-map voor alle 13 mappen van Escape from Tarkov — in het Nederlands.
Leefbaar op GitHub Pages; geen build-stappen nodig.

## Mappen
Streets of Tarkov · Ground Zero · Customs · Factory · Icebreaker · Interchange · The Lab ·
The Labyrinth · Lighthouse · Reserve · Shoreline · Terminal · Woods
(609 questlocaties in totaal, incl. extractpunten, transits en plekken).

## Structuur
- `index.html` — overview met alle mappen
- `map.html?map=<id>` — viewer per map (verdiepingen, zoom/pan, zoek, layer-toggles)
- `data.js` — alle quest-/extract-/transitdata (gegenereerd uit tarkov.dev-catalogus)
- `maps/` — kaartafbeeldingen per verdieping
- `build/` — build-scripts (niet nodig om te kijken)

## Data & credits
- Kaartafbeeldingen: [the-hideout/tarkov-dev-svg-maps](https://github.com/the-hideout/tarkov-dev-svg-maps) (Shebuka) — CC BY-NC-SA 4.0, niet-commercieel
- Questdata: tarkov.dev / TarkovTracker — MIT
- Projectposities: atlas-core projectie (world→pixel), zelfde catalogue als de SVG-mappen

## Eigen website?
Gewoon mappen clonen en `index.html` openen, of GitHub Pages aanzetten op de `main`-branch.

## Account-sync & raid-planner
- Klik op **🔗 Account** en plak een API-token van **tarkovtracker.org** (Settings → API Tokens, lees-rechten). Let op: .io-tokens werken niet.
- Het token blijft in je browser (localStorage) en gaat alleen naar api.tarkovtracker.org.
- queststatus op de kaart: 🎯 beschikbaar · ✅ klaar · ✖ gemist · 🔒 vergrendeld + filteren.
- Raid-planner toont beschikbare questen op deze map; popups tonen wat je nodig hebt (sleutels/items).
