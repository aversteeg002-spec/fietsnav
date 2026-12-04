# FietsNav — E-Bike & Wandel Navigatie

Web-app (PWA) voor fiets-, e-bike- en wandelroutes met:
- Routeberekening via BRouter (met OSRM als fallback) en ondersteuning voor rondritten en tussenpunten.
- Eerst route bekijken op de kaart, daarna bewust starten met **Start navigatie**.
- Actuele weersverwachting en uurverwachting.
- Opgeslagen routes (`localStorage`), GPX-import/export en caching van bezochte kaarttegels via Service Worker (`sw.js`).

## Bestanden in de repository
- `index.html` — De hoofdapplicatie (v3.5).
- `manifest.json` — PWA-manifest voor installatie op het beginscherm.
- `sw.js` — Service Worker voor caching van app-bestanden en kaarttegels.
- `icon-192.svg` en `icon-512.svg` — App-iconen.

## Live testen via GitHub Pages
1. Pak het ZIP-bestand uit en upload alle 6 bestanden naar de hoofdmap (`root`) van je GitHub-repository.
2. Ga op GitHub naar **Settings → Pages**.
3. Kies bij **Branch** de hoofdbranch (`main`) en map `/ (root)`, en klik op **Save**.
4. Open de gepubliceerde `https://...` URL op je telefoon of iPad en kies **Zet op beginscherm** / **App installeren**.
