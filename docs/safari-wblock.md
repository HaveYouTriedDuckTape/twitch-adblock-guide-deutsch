[← Zurück zur Übersicht](../README.md)

# Safari + wBlock (iOS, iPadOS & macOS)

**Bewertung:** ⭐⭐⭐⭐⭐ (1. Wahl für Apple-Geräte aus dem App Store)  
**Plattformen:** iPhone (iOS), iPad (iPadOS), Mac (macOS), Apple Vision Pro  
**Open Source:** Ja (GPL-3.0) | **Proxy nötig:** Nein (100 % lokal) | **Zuletzt geprüft:** 12/2026

---

## Was ist wBlock?

Da alle Browser unter iOS/iPadOS auf Apples WebKit basieren, funktionieren Desktop-Erweiterungen wie Purple Adblock oder TTV AB dort nicht. Auch klassische Content-Blocker (wie das reguläre AdGuard für iOS allein) können serverseitig eingebettete Twitch-Videowerbung (SSAI) nicht herausfiltern.

**wBlock** ist ein kostenloser, quelloffener Safari-Adblocker direkt aus dem **Apple App Store**, der eine vollwertige **Userscript-Engine** mitbringt. In seinem integrierten Userscript-Katalog lassen sich **TwitchAdSolutions** und **AdGuard Extra** direkt aktivieren – ganz ohne Sideloading oder 7-Tage-Neusignierung.

### Vorteile & Einschränkungen
* **Vorteile:** Kostenlos, Open Source, direkt über den offiziellen Apple App Store verfügbar, kein Proxy, funktioniert auf iPhone, iPad und Mac.
* **Einschränkungen:** Twitch wird über **Safari** (oder als Web-App auf dem Homescreen) geschaut, nicht in der offiziellen Twitch-iOS-App.

---

## Offizielle Quellen

* **GitHub-Repository & App-Store-Link:** [github.com/0xCUB3/wBlock](https://github.com/0xCUB3/wBlock)
* **Aktuelle `vaft`-Skript-URL (falls manuelles Update nötig):** [github.com/Helli24/TwitchAdSolutions](https://github.com/Helli24/TwitchAdSolutions)

---

## Schritt-für-Schritt-Installation

1. Öffne [github.com/0xCUB3/wBlock](https://github.com/0xCUB3/wBlock) und installiere **wBlock** über den dort verlinkten offiziellen **Apple App Store**-Eintrag.
2. Öffne die **wBlock**-App und folge der Ersteinrichtung.
3. Aktiviere die Safari-Erweiterungen von wBlock in den Apple-Systemeinstellungen:
   * **iOS / iPadOS:** *Einstellungen → Apps → Safari → Erweiterungen* → alle wBlock-Erweiterungen (inklusive der Userscript-Erweiterung) einschalten und für `twitch.tv` bzw. *Alle Websites* zulassen.
   * **macOS:** *Safari → Einstellungen → Erweiterungen* → wBlock-Erweiterungen aktivieren.
4. Öffne in der **wBlock**-App den Bereich **Userscripts**:
   * Aktiviere dort **TwitchAdSolutions** (standardmäßig deaktiviert) – optional kannst du auch **AdGuard Extra** einschalten.
   * *Power-User-Tipp:* Falls das eingebaute Skript nach einem Twitch-Update kurz hinterherhinkt, kannst du in wBlock auch direkt die aktuelle Raw-URL von `Helli24/TwitchAdSolutions` (`vaft`) als eigenes Userscript hinzufügen (deaktiviere dann das eingebaute TwitchAdSolutions-Skript, damit nicht zwei Skripte parallel laufen).
5. Öffne `twitch.tv` in **Safari** und lade die Seite neu.

### Alternative für Safari
Alternativ zu wBlock funktioniert in Safari auch die Open-Source-App **Userscripts** (App Store) zusammen mit dem manuell hinzugefügten `vaft`-Userscript aus [github.com/Helli24/TwitchAdSolutions](https://github.com/Helli24/TwitchAdSolutions).

---

## Tipps & Fehlerbehebung

* **Twitch-App öffnet sich automatisch:** Tippe in Safari lange auf einen Twitch-Link und wähle **In neuem Tab öffnen**, oder tippe oben im Safari-Banner nicht auf „Öffnen“. Für ein App-ähnliches Gefühl kannst du `twitch.tv` über das Teilen-Menü in Safari **Zum Home-Bildschirm** hinzufügen.

---

[← Zurück zur Übersicht](../README.md)
