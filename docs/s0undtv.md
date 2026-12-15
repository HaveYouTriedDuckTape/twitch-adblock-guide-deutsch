[← Übersicht](../README.md) · Smart TV

# S0undTV (Standalone-Beta)

> **TV-Fallback:** Flüssiger TV-Client – integrierter Stream-Adblocker in der **Standalone-Beta** (bis 1080p, Proxy optional).

| Wertung | Plattform | Umfang | Proxy | Open Source | Stand |
| :---: | :--- | :--- | :---: | :---: | :---: |
| `★★★☆☆` | Android TV, Google TV, Fire TV | Livestreams (bis 1080p) | Optional | **Nein** | 12/2026 |

---

## Auf einen Blick

| Stärken | Grenzen |
| :--- | :--- |
| Sehr flüssige TV-UI, PeekView, MultiView & 7TV/BTTV/FFZ | **Closed Source** (trotz GitHub-Hosting) |
| Integriertes Stream-Adblocking ab `beta_148` (Standard: an) | Google-Play-Version hat **kein** Beta-Update & kein Adblocking |
| Optionaler Proxy (URL oder HTTP/SOCKS5) für werbestarke Regionen | Adblocking funktioniert nur bis **1080p** (`Auto` / `Source` schaltet es aus) |

---

## Offizielle Quellen

* **GitHub & Standalone-APK:** [github.com/S0und/S0undTV](https://github.com/S0und/S0undTV)
* **Offizielle Downloader-URL (laut GitHub-README):** `https://bit.ly/S0und-TV`

---

## Einrichtung

1. Deinstalliere falls vorhanden die Google-Play-Version von S0undTV.
2. Öffne auf deinem TV **Downloader by AFTVnews**, lade über `https://bit.ly/S0und-TV` (oder direkt über [github.com/S0und/S0undTV/releases](https://github.com/S0und/S0undTV/releases)) die **Standalone-APK** und installiere sie.
3. Erlaube S0undTV in den Android-App-Berechtigungen das *Installieren unbekannter Apps*.
4. Öffne in S0undTV **Einstellungen → Einstellungen → Updates → Beta installieren** *(z. B. `beta_150`)* und installiere das Update.
5. Prüfe unter **Einstellungen → Stream settings → Ad blocking → Block stream ads** *(standardmäßig aktiv; Qualität auf `Auto (max 1080p)` belassen)*.
6. **Optional** (falls in deiner Region noch Werbung durchkommt): Unter **Proxy-Server** eine funktionierende Proxy-URL eintragen, z. B.:
   ```text
   https://eu2.luminous.dev/live/${channel}?allow_source=true&allow_audio_only=true
   ```

---

[← Zurück zur Übersicht](../README.md) · Open Source & bis 4K: [XtraPlus →](xtraplus-android.md)
