[← Übersicht](../README.md) · Desktop-Browser

# `vaft`-Userscript (Power-User)

> **Schnellste Updates:** Die aktiven Nachfolge-Forks des archivierten `pixeltris/TwitchAdSolutions`.

| Wertung | Plattform | Umfang | Proxy | Open Source | Stand |
| :---: | :--- | :--- | :---: | :---: | :---: |
| `★★★★★` | Chrome, Edge, Brave, Firefox | Livestreams | Nein | Ja | 12/2026 |

---

## Auf einen Blick

| Stärken | Grenzen |
| :--- | :--- |
| Fixes nach Twitch-Änderungen meist zuerst verfügbar | Einrichtung technischer als 1-Klick-Add-ons |
| 100 % lokal (PS4-Backup, ausgeloggte Tokens, 360p-Fallback) | Gelegentliche Buffering-Konflikte mit **7TV** |
| Läuft unter Firefox weiterhin nativ in uBlock Origin | **Greasemonkey** wird nicht unterstützt (Tamper-/Violentmonkey nutzen) |

---

## Offizielle Quellen

* **Aktive Forks (einen wählen):** [Helli24/TwitchAdSolutions](https://github.com/Helli24/TwitchAdSolutions) · [ryanbr/TwitchAdSolutions](https://github.com/ryanbr/TwitchAdSolutions)
* **Script-Manager (Chrome/Edge/Brave):** [Tampermonkey](https://www.tampermonkey.net/) oder [Violentmonkey](https://violentmonkey.github.io/) *(uBlock Origin Lite unterstützt keine Custom-Scriptlets)*
* **Firefox-Alternative:** [uBlock Origin](https://addons.mozilla.org/firefox/addon/ublock-origin/) (vollwertige Version)

---

## Einrichtung

### Option A: Chrome / Edge / Brave (Tampermonkey)

1. Installiere **Tampermonkey** aus dem offiziellen Store.
2. Öffne `chrome://extensions/` → Tampermonkey → **Details** → **Benutzerskripte zulassen** aktivieren.
3. Öffne Tampermonkey → **Einstellungen**:
   * **Konfigurationsmodus:** `Experte`
   * **Sicherheit → Content Script API:** `UserScripts API Dynamic` → speichern.
4. Öffne [Helli24/TwitchAdSolutions](https://github.com/Helli24/TwitchAdSolutions) (oder `ryanbr`) und klicke auf den Installationslink für **`vaft` (`.user.js`)**.
5. Andere Twitch-Video-Blocker deaktivieren und Twitch neu laden.

### Option B: Firefox (uBlock Origin)

1. uBlock-Dashboard → **Meine Filter** → folgende Zeile einfügen & anwenden:
   ```text
   twitch.tv##+js(twitch-videoad)
   ```
2. **Einstellungen** → Haken bei **Ich bin ein erfahrener Anwender** → Zahnrad-Symbol öffnen.
3. Kopiere die offizielle **Raw-URL** der uBlock-`vaft`-Datei aus dem Fork und setze sie hinter `userResourcesLocation` *(ersetzt `unset`)* → speichern & Firefox neu starten.

> [!WARNING]
> Die URL darf **niemals** unter *Filterlisten* stehen – ausschließlich unter `userResourcesLocation`!

<details>
<summary><strong>Tipps & Konflikte (Brave, 7TV, AdGuard Extra)</strong></summary>

* **Brave:** Falls der Fingerprinting-Schutz Anfragen blockiert, siehe Brave-Begleitskript im `Helli24`-Repository.
* **7TV-Konflikt:** Bei Endlos-Buffering kurz im Inkognito-Modus ohne 7TV gegenprüfen.
* **AdGuard Extra (Desktop):** Arbeitet laut `Helli24`-Doku auf einer anderen Ebene und kann auf dem Desktop neben `vaft` laufen *(gilt **nicht** für Safari/wBlock – dort nur eines aktivieren)*.

</details>

---

[← Zurück zur Übersicht](../README.md) · Einfacher per Add-on: [Purple Adblock →](purple-adblock.md)
