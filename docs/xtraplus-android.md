[← Übersicht](../README.md) · Android & Smart TV

# XtraPlus (Android & Android TV / Fire TV)

> **1. Wahl als native App:** Eine einzige APK für Handy, Tablet und Fernseher – bis 4K, mit Emotes.

| Wertung | Plattform | Umfang | Proxy | Open Source | Stand |
| :---: | :--- | :--- | :---: | :---: | :---: |
| `★★★★★` | Android, Android TV, Google TV, Fire TV | Livestreams + VOD-Modus | Optional | Ja (AGPL-3.0) | 12/2026 |

---

## Auf einen Blick

| Stärken | Grenzen |
| :--- | :--- |
| 1 APK für Mobil & TV (automatische TV-Remote-UI) | Installation per APK-Sideloading |
| Adblock ohne Proxy-Zwang (`Swap+`, `Swap/VAFT`, `VOD`) | **1440p/4K** erfordert Web-Login + `Swap/VAFT`, `VOD` oder eigenen Proxy |
| Live-DVR, Chromecast, 6x Multistream (TV) & 7TV/BTTV/FFZ | Öffentliche Proxys & `Swap+` sind auf 1080p60 begrenzt |

---

## Offizielle Quellen

* **XtraPlus GitHub & Releases:** [github.com/razeNFR/XtraPlus](https://github.com/razeNFR/XtraPlus)
* **AFTVnews Downloader-Code (TV):** `8750269` *(offizieller Code laut GitHub-README)*
* **Klassisches Original-Projekt:** [crackededed/Xtra](https://github.com/crackededed/Xtra) *(weniger Features, zeitweise stärker proxy-abhängig)*

---

## Einrichtung

### Android-Smartphone & Tablet

1. Öffne [github.com/razeNFR/XtraPlus/releases](https://github.com/razeNFR/XtraPlus/releases) im Browser und lade die aktuelle `.apk`.
2. Erlaube für deinen Browser die Installation unbekannter Apps und installiere die APK.
3. Starte **XtraPlus**, melde dich an *(für 1440p/4K zwingend per **Web-Login**, nicht nur Code-Login)* und wähle in den Einstellungen deinen Adblock-Modus.

### Android TV / Google TV / Fire TV

1. Installiere die App **Downloader by AFTVnews** aus dem TV-Store.
2. Aktiviere in den TV-Entwickleroptionen *Unbekannte Apps installieren* für **Downloader**.
3. Gib in Downloader den Code **`8750269`** (oder die offizielle Releases-URL) ein und installiere die APK.
4. Starte **XtraPlus** – die Fernbedienungs-Oberfläche wird automatisch aktiviert *(bei unzertifizierten Boxen ggf. manuell unter Einstellungen → Interface umschalten)*.

> [!NOTE]
> **Hinweis zu PurpleTV:** Das alte PurpleTV ist eingestellt; *PurpleTV ReVive* blockiert bewusst keine Werbung mehr (es senkt nur optional die Werbelautstärke). XtraPlus ist die direkte, aktiv gepflegte Alternative.

---

[← Zurück zur Übersicht](../README.md) · TV-Alternative: [Smarter Purple TV →](smarter-purple-tv.md)
