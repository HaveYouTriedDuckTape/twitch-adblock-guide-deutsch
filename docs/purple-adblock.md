[← Zurück zur Übersicht](../README.md)

# Purple Adblock (Desktop-Browser)

**Bewertung:** ⭐⭐⭐⭐⭐ (1. Wahl für Livestreams)  
**Plattformen:** Chrome, Firefox, Edge, Brave, Opera (auch als Userscript und für Firefox Android)  
**Open Source:** Ja (Apache-2.0) | **Proxy nötig:** Nein (100 % lokal) | **Zuletzt geprüft:** 12/2026

---

## Was ist Purple Adblock?

**Purple Adblock** ist eine etablierte, quelloffene Browser-Erweiterung, die Twitch-Werbung in **Livestreams** komplett lokal im Browser blockiert – ohne Drittanbieter-Proxy und ohne Datenerfassung.

Die Erweiterung klinkt sich vor Twitch in den Web-Worker ein, wechselt bei erkannten Werbesegmenten automatisch auf saubere Backup-Player-Typen in deiner aktuellen Qualität, entfernt Werbe-Overlays und blockiert clientseitige Anfragen (`edge.ads.twitch.tv`).

### Vorteile & Einschränkungen
* **Vorteile:** Sehr einfache 1-Klick-Installation, kein externer Proxy, aktiv gepflegt (u. a. Fixes gegen Ton-/Bildversatz und fMP4-/Enhanced-Broadcasting-Aussetzer).
* **Einschränkungen:** Blockiert **nur Livestreams** – keine VODs, keine Clips und keine Seiten-Banner. Für Seiten-Banner kannst du problemlos parallel einen normalen Blocker (z. B. uBlock Origin *ohne* Twitch-Scriptlet) nutzen. Wenn du auch VOD-Werbung blockieren möchtest, schau dir [TTV AB](ttv-ab.md) an.

---

## Offizielle Quellen

* **GitHub-Repository:** [github.com/arthurbolsoni/Purple-adblock](https://github.com/arthurbolsoni/Purple-adblock)
* Die offiziellen Links zum **Chrome Web Store**, zu **Firefox Add-ons (AMO)** und zum Userscript findest du direkt im verlinkten GitHub-Repository.

---

## Schritt-für-Schritt-Installation

1. Öffne das offizielle Repository [github.com/arthurbolsoni/Purple-adblock](https://github.com/arthurbolsoni/Purple-adblock).
2. Klicke dort auf den offiziellen Store-Link für deinen Browser (Chrome Web Store für Chrome/Edge/Brave/Opera bzw. Firefox Add-ons für Firefox).
3. Installiere die Erweiterung direkt aus dem Browser-Store.
4. Deaktiviere alle anderen Twitch-spezifischen Video-Werbeblocker (z. B. TTV AB, TTV LOL PRO oder `vaft`-Skripte), damit es nicht zu Konflikten kommt.
5. Lade geöffnete Twitch-Tabs einmal komplett neu (`Strg + F5`).

---

## Tipps & Fehlerbehebung

* **Blackscreen oder Error #2000:** Prüfe, ob noch ein zweiter Twitch-Video-Blocker oder ein altes `vaft`-Scriptlet in uBlock Origin aktiv ist.
* **Banner-Werbung auf der Twitch-Startseite:** Da Purple Adblock gezielt den Livestream-Player schützt, ergänze bei Bedarf einen regulären Adblocker (ohne Twitch-Video-Scriptlet).

---

[← Zurück zur Übersicht](../README.md)
