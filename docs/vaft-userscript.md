[← Zurück zur Übersicht](../README.md)

# `vaft`-Userscript (Power-User)

**Bewertung:** ⭐⭐⭐⭐⭐ (Beste Wahl für Power-User & schnellste Fixes)  
**Plattformen:** Chrome, Edge, Brave (Tampermonkey/Violentmonkey) & Firefox (uBlock Origin oder Tampermonkey/Violentmonkey)  
**Open Source:** Ja | **Proxy nötig:** Nein (100 % lokal) | **Zuletzt geprüft:** 12/2026

---

## Was ist das `vaft`-Userscript?

Nach der Archivierung von `pixeltris/TwitchAdSolutions` am 5. März 2026 führen aktive Community-Forks das **`vaft`**-Skript („Video Ad-Free Twitch“) weiter. Wenn Twitch neue Gegenmaßnahmen ausrollt, erscheinen Anpassungen und Workarounds hier in der Regel am schnellsten.

Das Skript arbeitet komplett lokal im Browser und nutzt moderne Strategien wie alternative Player-Typen (z. B. PlayStation-App-Backup für hohe Qualität), ausgeloggte Backup-Tokens (funktioniert allerdings nicht bei Sub-only- oder altersbeschränkten Kanälen) sowie einen 360p-Fallback mit Ton während Werbepausen.

### Vorteile & Einschränkungen
* **Vorteile:** Sehr schnelle Community-Updates, volle Kontrolle, kein Proxy, komplett Open Source.
* **Einschränkungen:** Aufwändigere Einrichtung als ein fertiges Store-Add-on. In Kombination mit Emote-Add-ons (insbesondere **7TV**) kann es gelegentlich zu Endlos-Buffering kommen.

---

## Offizielle Quellen (Aktive Forks)

Nutze einen der beiden aktiv gepflegten Nachfolge-Forks:
* **Fork 1 (sehr aktiv):** [github.com/Helli24/TwitchAdSolutions](https://github.com/Helli24/TwitchAdSolutions)
* **Fork 2:** [github.com/ryanbr/TwitchAdSolutions](https://github.com/ryanbr/TwitchAdSolutions)

Benötigte Erweiterung (je nach Browser):
* **Chrome / Edge / Brave:** [Tampermonkey](https://www.tampermonkey.net/) oder [Violentmonkey](https://violentmonkey.github.io/) *(Hinweis: uBlock Origin Lite in Chrome unterstützt wegen Manifest V3 keine Custom-Scriptlets mehr!)*
* **Firefox:** [uBlock Origin](https://addons.mozilla.org/firefox/addon/ublock-origin/) (vollwertige Version) **oder** Tampermonkey / Violentmonkey.

---

## Schritt-für-Schritt-Installation

### Variante A: Chrome / Edge / Brave (über Tampermonkey – empfohlen)

1. Installiere **Tampermonkey** aus dem offiziellen Browser-Store.
2. **Pflichtschritt in Chrome/Edge:** Öffne `chrome://extensions/` (bzw. `edge://extensions/`), klicke bei Tampermonkey auf **Details** und aktiviere die Option **„Benutzerskripte zulassen“ (`Allow User Scripts`)**.
3. Öffne das Tampermonkey-Dashboard → **Einstellungen (Settings)**:
   * Stelle **Konfigurationsmodus (Config mode)** auf **Experte (Expert)**.
   * Scrolle zum Abschnitt **Sicherheit (Security)** und stelle **Content Script API** auf **`UserScripts API Dynamic`**.
4. Öffne [github.com/Helli24/TwitchAdSolutions](https://github.com/Helli24/TwitchAdSolutions) (oder `ryanbr/TwitchAdSolutions`) und klicke in der README auf den direkten Installationslink für das **`vaft`**-Userscript (`.user.js`).
5. Bestätige die Installation in Tampermonkey, deaktiviere andere Twitch-Video-Blocker und lade Twitch neu.

> [!TIP]
> **Hinweis für Brave-Nutzer:** Falls der Brave-Fingerprinting-Schutz Skript-Anfragen blockiert, findest du im `Helli24`-Repository bei Bedarf ein passendes Begleitskript bzw. Hinweise zur Brave-Konfiguration.

### Variante B: Firefox (nativ über uBlock Origin)

1. Öffne das **uBlock Origin Dashboard** (Zahnrad-Symbol).
2. Gehe zu **Meine Filter (My filters)**, füge folgende Zeile ein und klicke auf **Änderungen anwenden**:
   ```text
   twitch.tv##+js(twitch-videoad)
   ```
3. Gehe zu **Einstellungen (Settings)** und setze den Haken bei **Ich bin ein erfahrener Anwender (I am an advanced user)**.
4. Klicke auf das Zahnrad neben dieser Option (Erweiterte Einstellungen).
5. Kopiere aus dem `Helli24`- oder `ryanbr`-Repository die offizielle **Raw-URL** der `vaft`-uBlock-Version und trage sie hinter `userResourcesLocation` ein (ersetze `unset`). Klicke auf **Änderungen anwenden**.
6. Starte Firefox neu.

> [!WARNING]
> Trage die Skript-URL **niemals** unter *Filterlisten (Filter lists)* ein – sie gehört ausschließlich in das Feld `userResourcesLocation`!

---

## Tipps & Fehlerbehebung

* **Skript greift unter Chrome gar nicht:** Fast immer fehlt entweder **„Benutzerskripte zulassen“** in den Chrome-Erweiterungsdetails oder **`UserScripts API Dynamic`** in Tampermonkey.
* **Endlos-Buffering:** Teste Twitch kurz im Inkognito-Modus ohne **7TV**, um einen Konflikt auszuschließen.
* **Ergänzung:** Laut `vaft`-Dokumentation kann [AdGuard Extra](https://github.com/AdguardTeam/AdGuardExtra) auf einer anderen technischen Ebene teils auch ergänzend genutzt werden – andere Playlist-Blocker (Purple Adblock, TTV AB, TTV LOL PRO) müssen jedoch aus bleiben.

---

[← Zurück zur Übersicht](../README.md)
