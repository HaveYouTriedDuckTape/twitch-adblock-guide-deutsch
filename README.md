<div align="center">

# Twitch ohne Werbung

**Geprüfte Lösungen & Kurzanleitungen für Desktop, Mobilgeräte und Smart TV.**

![Stand](https://img.shields.io/badge/Stand-12%2F2026-2563eb?style=flat-square)
![Quellen](https://img.shields.io/badge/Links-Nur%20offizielle%20Quellen-16a34a?style=flat-square)
![Hosting](https://img.shields.io/badge/Downloads-Kein%20eigenes%20Hosting-475569?style=flat-square)

[Schnellauswahl](#-schnellauswahl) · [Alle Lösungen](#-alle-lösungen-im-vergleich) · [Troubleshooting](#-schnelle-fehlerbehebung) · [Hinweise](#-hintergrund--alternativen)

</div>

---

## ⚡ Schnellauswahl

Du willst sofort loslegen? Wähle **genau eine** Lösung für dein Gerät:

| Gerät / Ziel | Empfehlung | Auf einen Blick |
| :--- | :--- | :--- |
| **PC-Browser** *(nur Livestreams)* | [**Purple Adblock**](docs/purple-adblock.md) | 1-Klick-Add-on · 100 % lokal · kein Proxy |
| **PC-Browser** *(Live + VODs)* | [**TTV AB**](docs/ttv-ab.md) | 1-Klick-Add-on · inkl. VOD-Schutz & Whitelist |
| **PC-Browser** *(Power-User)* | [**`vaft`-Userscript**](docs/vaft-userscript.md) | Schnellste Patches nach Twitch-Updates |
| **Android** *(ohne Sideloading)* | [**Firefox + Purple Adblock**](docs/firefox-android-purple-adblock.md) | Direkt aus Play Store & Mozilla Add-ons |
| **Android (App) & Smart TV** | [**XtraPlus**](docs/xtraplus-android.md) | 1 App für Handy & TV · bis 4K · 7TV/BTTV/FFZ |
| **iPhone, iPad & Mac** | [**Safari + wBlock**](docs/safari-wblock.md) | Kostenlos im App Store · kein Sideloading |

> [!IMPORTANT]
> **Goldene Regel:** Aktiviere **niemals zwei Twitch-Video-Blocker gleichzeitig** (z. B. Purple Adblock + TTV AB + `vaft`). Das verursacht Blackscreens, Endlos-Laden oder Error #2000. Ein normaler Banner-Blocker (wie uBlock Origin *ohne* Twitch-Skript) darf parallel laufen.

---

## 📋 Alle Lösungen im Vergleich

Klicke auf einen Namen für den Steckbrief, offizielle Quellen und die Schritt-für-Schritt-Anleitung.

### Desktop-Browser

| Lösung | Fokus | Proxy | Open Source | Wertung |
| :--- | :--- | :---: | :---: | :---: |
| [**Purple Adblock**](docs/purple-adblock.md) | Livestreams (Chrome, Firefox, Edge, Brave, Opera) | Nein | Ja | `★★★★★` |
| [**TTV AB**](docs/ttv-ab.md) | Livestreams + VODs + Kanal-Whitelist | Nein | Ja | `★★★★☆` |
| [**`vaft`-Userscript**](docs/vaft-userscript.md) | Power-User (`Helli24` / `ryanbr` Forks) | Nein | Ja | `★★★★★` |
| [**Brave Shields**](docs/brave-shields.md) | Direkt in Brave integriert, kein Add-on | Nein | Ja | `★★★★☆` |
| [**TTV LOL PRO**](docs/ttv-lol-pro.md) | Proxy-Fallback (HTTP-Proxy + uBlock Origin) | **Ja** | Ja | `★★★☆☆` |

### Native Desktop-Apps

| Lösung | Fokus | Proxy | Open Source | Wertung |
| :--- | :--- | :---: | :---: | :---: |
| [**XtraPlus Desktop**](docs/xtraplus-desktop.md) | Windows 10/11 · Chat, 4K, Live-DVR, Multistream | Optional | Ja | `★★★★☆` |
| [**Streamlink + `ttvlol`**](docs/streamlink-ttvlol.md) | VLC / mpv · minimale CPU-/RAM-Last | **Ja** | Ja | `★★★★☆` |

### Smartphone & Tablet

| Lösung | Fokus | Proxy | Open Source | Wertung |
| :--- | :--- | :---: | :---: | :---: |
| [**Firefox + Purple Adblock**](docs/firefox-android-purple-adblock.md) | Android · offizieller Store, 100 % lokal | Nein | Ja | `★★★★★` |
| [**XtraPlus**](docs/xtraplus-android.md) | Android · native App, Emotes, bis 4K | Optional | Ja | `★★★★★` |
| [**Safari + wBlock**](docs/safari-wblock.md) | iOS / iPadOS / macOS / visionOS · App Store | Nein | Ja | `★★★★★` |
| [**TwitchMods (Sideloading)**](docs/ios-sideloading-twitchmods.md) | iOS · gemoddete App *(7-Tage-Signierung)* | **Ja** | Ja | `★★★☆☆` |

### Smart TV (Android TV / Google TV / Fire TV)

| Lösung | Fokus | Proxy | Open Source | Wertung |
| :--- | :--- | :---: | :---: | :---: |
| [**XtraPlus**](docs/xtraplus-android.md) | TV-UI, Multistream (bis 6x), bis 4K | Optional | Ja | `★★★★★` |
| [**Smarter Purple TV**](docs/smarter-purple-tv.md) | Proxyfrei, Multistream, Emotes, QR-Code-Chat | Nein | Ja | `★★★★☆` |
| [**S0undTV**](docs/s0undtv.md) | Standalone-Beta (Adblock bis 1080p, Proxy optional) | Optional | **Nein** | `★★★☆☆` |

---

## 🛡️ Sicherheit

> [!CAUTION]
> **Kein eigenes Hosting:** Dieses Repository enthält **keine** `.exe`-, `.zip`- oder `.apk`-Dateien. Alle Links führen direkt zu den offiziellen Entwickler-Repositories oder App-Stores.  
> **Malware-Warnung:** Lade niemals „Twitch AdBlock Utility“-Archive (oft passwortgeschützte `.rar`/`.zip`) aus fremden Quellen herunter und deaktiviere dafür niemals deinen Virenschutz.

---

## 🔧 Schnelle Fehlerbehebung

| Problem | Lösung |
| :--- | :--- |
| **Blackscreen / Error #2000 / Endlos-Laden** | Prüfen, ob nur **ein** Twitch-Blocker aktiv ist → Tab hart neu laden (`Strg + F5`). |
| **Chrome + Tampermonkey greift nicht** | In Chrome `Benutzerskripte zulassen` **und** in Tampermonkey `UserScripts API Dynamic` aktivieren. |
| **Firefox + uBlock Origin greift nicht** | Skript-URL gehört unter `userResourcesLocation` – **nicht** unter *Filterlisten*. |
| **Ständiges Buffering bei `vaft`** | Kurz im Inkognito-Modus ohne **7TV** testen (bekannter Konflikt). |

---

## 💡 Hintergrund & Alternativen

<details>
<summary><strong>Warum funktionieren Pi-hole & normale Werbeblocker nicht?</strong></summary>

* **SSAI:** Twitch bettet Videowerbung serverseitig direkt in die `.m3u8`-Stream-Playlist ein (zusätzlich zu clientseitigen Einblendungen über `edge.ads.twitch.tv`).
* Reine DNS-Filter (Pi-hole, AdGuard DNS) und reguläre Browser-Filterlisten können Videowerbung deshalb nicht zuverlässig herausschneiden.
* Das frühere Standard-Repo `pixeltris/TwitchAdSolutions` wurde am **5. März 2026 archiviert** – die oben verlinkten Tools und aktiven Forks ersetzen es.

</details>

<details>
<summary><strong>Offizielle Wege & VPN (Konsolen, LG/Samsung TV)</strong></summary>

* **Twitch Turbo:** Plattformweit werbefrei auf allen Geräten *(Sponsorings direkt im Stream bleiben sichtbar)*.
* **Kanal-Abo / Prime-Sub:** Werbefrei im jeweiligen Kanal, sofern vom Streamer nicht deaktiviert *(Prime-Sub monatlich neu vergeben)*.
* **VPN:** Funktioniert geräteübergreifend, bleibt aber ein Katz-und-Maus-Spiel (gesperrte VPN-IPs, wechselnde Werberegionen) – daher keine feste Länderliste. *Sonderfall 2026:* In **Vietnam** müssen Online-Videowerbungen seit dem 15. Februar 2026 per Gesetz (*Decree 342/2025/ND-CP*) nach maximal 5 Sekunden überspringbar sein.

</details>

<details>
<summary><strong>Veraltete oder bewusst nicht empfohlene Tools</strong></summary>

* **`pixeltris/TwitchAdSolutions`:** Seit 05.03.2026 archiviert → stattdessen [`vaft`-Forks](docs/vaft-userscript.md) nutzen.
* **`PurpleTV` / `PurpleTV ReVive`:** Altes PurpleTV ist eingestellt; *PurpleTV ReVive* blockiert bewusst **keine** Werbung (es senkt lediglich optional die Werbelautstärke auf 5–50 %).
* **`SmartTwitchTV` Original (`fgl27`):** Blockiert laut Entwickler keine Werbung → stattdessen [XtraPlus](docs/xtraplus-android.md) oder den Fork [Smarter Purple TV](docs/smarter-purple-tv.md) nutzen.
* **AdGuard für iOS (allein):** Klassische Content-Blocker/DNS-Filter greifen nicht gegen SSAI → stattdessen [Safari + wBlock](docs/safari-wblock.md).

</details>
