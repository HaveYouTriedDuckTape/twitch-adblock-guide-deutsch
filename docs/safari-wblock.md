[← Übersicht](../README.md) · iOS, iPadOS & macOS

# Safari + wBlock

> **1. Wahl für Apple-Geräte:** Kostenlos im App Store, Open Source, nativer Userscript-Support ohne Sideloading.

| Wertung | Plattform | Umfang | Proxy | Open Source | Stand |
| :---: | :--- | :--- | :---: | :---: | :---: |
| `★★★★★` | iPhone, iPad, Mac, Vision Pro | Livestreams + Banner | Nein | Ja (GPL-3.0) | 12/2026 |

---

## Auf einen Blick

| Stärken | Grenzen |
| :--- | :--- |
| Offiziell im Apple App Store – kein 7-Tage-Signieren | Twitch läuft in **Safari** (oder als Homescreen-Web-App) |
| Integrierter Katalog mit **TwitchAdSolutions (`vaft`)** & AdGuard Extra | Klassische iOS-Content-Blocker allein reichen nicht gegen SSAI |
| 100 % lokal, kostenlos & Open Source (auch als DMG/Homebrew für Mac) | Eigene Skript-URL bei schnellen Twitch-Patches manuell ergänzbar |

---

## Offizielle Quellen

* **GitHub & App-Store-Link:** [github.com/0xCUB3/wBlock](https://github.com/0xCUB3/wBlock)
* **Aktuelle `vaft`-URL (optional):** [github.com/Helli24/TwitchAdSolutions](https://github.com/Helli24/TwitchAdSolutions)

---

## Einrichtung

1. Öffne [github.com/0xCUB3/wBlock](https://github.com/0xCUB3/wBlock) und installiere **wBlock** aus dem Apple App Store.
2. Aktiviere alle wBlock-Erweiterungen (inkl. **wBlock Scripts**) in Safari:
   * **iPhone / iPad:** *Einstellungen → Apps → Safari → Erweiterungen* → aktivieren & für `twitch.tv` zulassen.
   * **Mac:** *Safari → Einstellungen → Erweiterungen* → aktivieren.
3. Öffne die **wBlock**-App → **Userscripts** → aktiviere **entweder** **TwitchAdSolutions (`vaft`)** **oder** **AdGuard Extra**.
4. Öffne `twitch.tv` in **Safari** und lade die Seite neu.

> [!IMPORTANT]
> **Nicht kombinieren:** Laut wBlock-Entwickler dürfen **TwitchAdSolutions (`vaft`)** und **AdGuard Extra** in wBlock **nicht gleichzeitig** aktiviert sein – schalte immer nur eines der beiden ein!

> [!TIP]
> **App-Gefühl auf dem Homescreen:** In Safari auf `twitch.tv` das Teilen-Menü öffnen → **Zum Home-Bildschirm**.  
> **Alternative:** Die App **Userscripts** (App Store) + manuelles `vaft`-Skript von `Helli24/TwitchAdSolutions`.

---

[← Zurück zur Übersicht](../README.md) · Native iOS-App (Sideloading): [TwitchMods →](ios-sideloading-twitchmods.md)
