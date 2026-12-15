[← Übersicht](../README.md) · Desktop-Browser

# Purple Adblock

> **1. Wahl für Livestreams:** Schlanke, komplett lokale Open-Source-Erweiterung ohne Proxy.

| Wertung | Plattform | Umfang | Proxy | Open Source | Stand |
| :---: | :--- | :--- | :---: | :---: | :---: |
| `★★★★★` | Chrome, Firefox, Edge, Brave, Opera | Nur Livestreams | Nein | Ja (Apache-2.0) | 12/2026 |

---

## Auf einen Blick

| Stärken | Grenzen |
| :--- | :--- |
| 1-Klick-Installation (Chrome Web Store & Firefox Add-ons) | Blockiert **keine VODs**, Clips oder Seiten-Banner |
| 100 % lokal, kein Proxy, keine Datenerfassung | Für Banner parallel normalen Adblocker (z. B. uBlock Origin) nutzen |
| Pro Kanal per Toolbar-Button pausierbar; auch als Userscript | Für VOD-Schutz besser [TTV AB](ttv-ab.md) wählen |

**Technik:** Klinkt sich lokal vor Twitch in den Web-Worker ein, wechselt bei Prerolls/Midrolls auf werbefreie Backup-Player-Typen in aktueller Qualität und blockiert clientseitige Anfragen (`edge.ads.twitch.tv`).

---

## Offizielle Quellen

* **GitHub & Store-Links:** [github.com/arthurbolsoni/Purple-adblock](https://github.com/arthurbolsoni/Purple-adblock) *(verlinkt direkt zu Chrome Web Store, Firefox Add-ons & Userscript)*

---

## Einrichtung

1. Öffne [github.com/arthurbolsoni/Purple-adblock](https://github.com/arthurbolsoni/Purple-adblock).
2. Klicke auf den offiziellen Store-Link für deinen Browser und installiere die Erweiterung.
3. Deaktiviere alle anderen Twitch-Video-Blocker (z. B. TTV AB, TTV LOL PRO, `vaft`).
4. Lade Twitch einmal hart neu (`Strg + F5`).

---

[← Zurück zur Übersicht](../README.md) · Auch mit VOD-Schutz: [TTV AB →](ttv-ab.md)
