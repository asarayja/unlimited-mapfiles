# Unlimited kartpakke (2026-11-04)

Åpne `index.html` via en webserver (f.eks. GitHub Pages) for å teste. Fra disk virker den ikke i alle nettlesere.

## Lag (256 px, samme projeksjon som Unlimited)
- `tiles/atlas_cayo/`     – GTA + Cayo kart (uendret kopi av det gamle kartet)
- `tiles/postal_02/`      – postkoder for GTA, rettet etter postal.psd: 1 687 koder, ingen doble
- `tiles/postal_roxwood/` – postkoder for Roxwood, eget lag (vises bare når Roxwood er på)
    - 770–999: fra map_postals (gammel Roxwood-postkart), 229 koder (820 fantes ikke)
    - 300–591: nye koder for resten av Roxwood (utkast, 292 koder)
- `tiles/roxwood/`        – Roxwood-spillkartet (fra Extra Map Tiles-ressursen)
- `tiles/raceisland/`     – racerbane-øya, gjennomsiktig lag oppå Atlas, Roxwood eller spillkartet
- `tiles/gamemap*/`       – kartstilen «Spillkart» (zoom 0–6), laget med Unlimited Map Editor («Unlimited-fliser: spillkart»):
    - `gamemap`                – GTA-kartet slik det er redigert, rent uten navn (ingen gatenavn/stedsnavn)
    - `gamemap_roxwood`        – bare det Roxwood endrer, gjennomsiktig lag oppå `gamemap`
    - `gamemap_postal`         – postnumrene for GTA, gjennomsiktig lag
    - `gamemap_postal_roxwood` – Roxwood-postnumrene, gjennomsiktig lag (bare med Roxwood på)
- `tiles/rdr2/`           – RedM-kartet (RDR2, zoom 2–7, jpg). Testside: `rdr2.html`. Kilde: Rockstars kart (s.rsg.sc).

## Kreditering
- Atlas og de originale postkodene: den originale utvikleren av Unlimited.
- Roxwood County: Ambitioneers. Roxwood-postkoder 770–999: postal code map
  (https://forum.cfx.re/t/release-postal-code-map-minimap-new-improved-v1-2/147458).

## Gammelt kart
Gamle lenker og full kopi: `~/Desktop/unlimited-kart-backup-gammel-2026-11-04/`.
Unlimited og testsiden bruker bare de nye lagene.
