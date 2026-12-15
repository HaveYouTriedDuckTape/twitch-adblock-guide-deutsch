# Twitch werbefrei schauen – Community-Leitfaden

![Stand](https://img.shields.io/badge/Stand-Dezember%202026-blue)
![Quellen](https://img.shields.io/badge/Downloads-Nur%20offizielle%20Quellen-brightgreen)
![Hosting](https://img.shields.io/badge/Dateien-Kein%20eigenes%20Hosting-lightgrey)

Dieser Leitfaden sammelt aktuell funktionierende, geprüfte Lösungen, um Twitch auf Desktop, Smartphone und Smart TV möglichst werbefrei zu schauen. Jede Lösung hat eine eigene Unterseite mit verständlicher Erklärung, Vor- und Nachteilen sowie Schritt-für-Schritt-Anleitung.

> [!CAUTION]
> **Sicherheits- & Malware-Warnung:** Auf GitHub und in Suchmaschinen kursieren gefälschte „Twitch AdBlock Utility“-Projekte mit passwortgeschützten `.rar`- oder `.zip`-Archiven, die Nutzer auffordern, den Virenschutz zu deaktivieren.
> **Dieses Repository hostet keinerlei eigene `.exe`-, `.zip`- oder `.apk`-Dateien.** Alle Links verweisen ausschließlich auf die offiziellen Original-Repositories, Browser-Stores oder App-Stores. Lade niemals Dateien aus fremden Re-Uploads herunter!

---

## Warum klassische Werbeblocker auf Twitch nicht reichen

Klassische Browser-Filterlisten (Standard-uBlock Origin / uBlock Origin Lite) und DNS-Blocker wie **Pi-hole** oder **AdGuard DNS** blockieren Twitch-Videowerbung nicht zuverlässig. Twitch bettet Werbung serverseitig direkt in den Videostream ein (**SSAI** über die `.m3u8`-Playlist) und nutzt zusätzlich clientseitige Einblendungen (**CSAI** über `edge.ads.twitch.tv`).

> [!NOTE]
> Das jahrelange Standard-Repository `pixeltris/TwitchAdSolutions` wurde am **5. März 2026 archiviert** und wird nicht mehr gepflegt. Die unten gelisteten Lösungen und aktiven Forks ersetzen es.

---

## Übersicht & Bewertung nach Plattform

Wähle für dein Gerät am besten **genau eine** Lösung aus (in der Regel die **1. Wahl**). Klicke auf den Namen der Lösung, um zur vollständigen Installationsanleitung zu gelangen.

### Desktop-Browser

| Lösung | Geeignet für | Bewertung | Open Source | Proxy nötig? | Stand | Anleitung |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| [**Purple Adblock**](docs/purple-adblock.md) | Chrome, Firefox, Edge, Brave, Opera (nur Livestreams) | ⭐⭐⭐⭐⭐ (1. Wahl – Live) | Ja | Nein | 12/2026 | [Zur Anleitung →](docs/purple-adblock.md) |
| [**TTV AB**](docs/ttv-ab.md) | Chrome, Firefox, Edge (Livestreams **+ VODs**) | ⭐⭐⭐⭐☆ (1. Wahl – Live & VOD) | Ja | Nein | 12/2026 | [Zur Anleitung →](docs/ttv-ab.md) |
| [**`vaft`-Userscript**](docs/vaft-userscript.md) | Chrome, Edge, Firefox (Power-User, schnellste Fixes) | ⭐⭐⭐⭐⭐ (Power-User) | Ja | Nein | 12/2026 | [Zur Anleitung →](docs/vaft-userscript.md) |
| [**Brave Shields**](docs/brave-shields.md) | Brave Browser (ohne Zusatz-Add-on) | ⭐⭐⭐⭐☆ (Integriert) | Ja | Nein | 12/2026 | [Zur Anleitung →](docs/brave-shields.md) |
| [**TTV LOL PRO**](docs/ttv-lol-pro.md) | Firefox, Chromium (Proxy-Alternative) | ⭐⭐⭐☆☆ (Fallback) | Ja | **Ja** | 12/2026 | [Zur Anleitung →](docs/ttv-lol-pro.md) |

### Native Desktop-Apps (Windows / Player)

| Lösung | Geeignet für | Bewertung | Open Source | Proxy nötig? | Stand | Anleitung |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| [**XtraPlus Desktop**](docs/xtraplus-desktop.md) | Windows (native App mit Chat, 4K & Live-DVR) | ⭐⭐⭐⭐☆ (Neu / Aktiv) | Ja | Optional | 12/2026 | [Zur Anleitung →](docs/xtraplus-desktop.md) |
| [**Streamlink + `streamlink-ttvlol`**](docs/streamlink-ttvlol.md) | Windows, macOS, Linux (VLC / mpv) | ⭐⭐⭐⭐☆ (Ressourcenschonend) | Ja | **Ja** | 12/2026 | [Zur Anleitung →](docs/streamlink-ttvlol.md) |

### Mobilgeräte (Android & iOS / iPadOS)

| Lösung | Geeignet für | Bewertung | Open Source | Proxy nötig? | Stand | Anleitung |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| [**Firefox Android + Purple Adblock**](docs/firefox-android-purple-adblock.md) | Android (ohne Sideloading, direkt aus dem Store) | ⭐⭐⭐⭐⭐ (1. Wahl – Einfach) | Ja | Nein | 12/2026 | [Zur Anleitung →](docs/firefox-android-purple-adblock.md) |
| [**XtraPlus (Android & TV)**](docs/xtraplus-android.md) | Android Smartphone, Tablet & Android TV | ⭐⭐⭐⭐⭐ (1. Wahl – App) | Ja | Optional | 12/2026 | [Zur Anleitung →](docs/xtraplus-android.md) |
| [**Safari + wBlock**](docs/safari-wblock.md) | iOS, iPadOS, macOS, visionOS (App Store) | ⭐⭐⭐⭐⭐ (1. Wahl – Apple) | Ja | Nein | 12/2026 | [Zur Anleitung →](docs/safari-wblock.md) |
| [**TwitchAdBlock / TwitchMods (iOS)**](docs/ios-sideloading-twitchmods.md) | iOS / iPadOS (native App per Sideloading) | ⭐⭐⭐☆☆ (Power-User) | Ja | **Ja** | 12/2026 | [Zur Anleitung →](docs/ios-sideloading-twitchmods.md) |

### Smart TV (Android TV / Google TV / Fire TV)

| Lösung | Geeignet für | Bewertung | Open Source | Proxy nötig? | Stand | Anleitung |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| [**XtraPlus (Android & TV)**](docs/xtraplus-android.md) | Android TV, Google TV, Fire TV (1 APK, bis 4K) | ⭐⭐⭐⭐⭐ (1. Wahl – TV) | Ja | Optional | 12/2026 | [Zur Anleitung →](docs/xtraplus-android.md) |
| [**Smarter Purple TV**](docs/smarter-purple-tv.md) | Android TV, Fire TV (ohne Proxy, mit Emotes) | ⭐⭐⭐⭐☆ (2. Wahl – TV) | Ja | Nein | 12/2026 | [Zur Anleitung →](docs/smarter-purple-tv.md) |
| [**S0undTV**](docs/s0undtv.md) | Android TV, Fire TV (nur Beta + manueller Proxy) | ⭐⭐⭐☆☆ (Fallback – TV) | **Nein** | **Ja** | 12/2026 | [Zur Anleitung →](docs/s0undtv.md) |

---

## Goldene Regel: Keine zwei Twitch-Video-Blocker kombinieren!

> [!IMPORTANT]
> Installiere **niemals** zwei Erweiterungen oder Skripte gleichzeitig, die beide den Twitch-Video-Worker oder die `.m3u8`-Stream-Playlist manipulieren (z. B. *Purple Adblock* + *TTV AB* + *`vaft`*-Skript). Sie stören sich gegenseitig und verursachen fast sicher **Blackscreens, Endlos-Ladekreise oder Error #2000**.
>
> Ein normaler Werbeblocker (z. B. **uBlock Origin** *ohne* zusätzliches Twitch-Scriptlet) für Seitenbanner und Tracker darf dagegen problemlos parallel laufen.

---

## Kurze Troubleshooting-Checkliste (wenn es hakt)

Bevor du nach Hilfe fragst, prüfe diese vier Punkte:

1. **Läuft wirklich nur *ein* Twitch-Video-Blocker?** Alle anderen Twitch-Adblocker testweise deaktivieren und den Tab komplett neu laden (`Strg + F5`).
2. **Chrome / Edge + Tampermonkey:** Sind in den Chrome-Erweiterungsdetails **„Benutzerskripte zulassen“ (`Allow User Scripts`)** *und* in Tampermonkey **`UserScripts API Dynamic`** aktiviert?
3. **Firefox + uBlock Origin:** Steht die `vaft`-URL wirklich unter **`userResourcesLocation`** (und **nicht** versehentlich unter *Filterlisten*)?
4. **Konflikt mit Emote-Erweiterungen testen:** Teste den Stream kurz im Inkognito-Modus ohne Emote-Add-ons (insbesondere **7TV** kann in Kombination mit `vaft` gelegentlich zu Endlos-Buffering führen).

---

## Plattformübergreifende & offizielle Alternativen

### VPN (Smart-TVs ohne Android, Konsolen, offizielle Apps)
Ein VPN über Regionen mit geringer Twitch-Werbeauslieferung funktioniert plattformübergreifend – auch auf LG webOS, Samsung Tizen oder in offiziellen Apps. Da Twitch bekannte VPN-IPs regelmäßig sperrt und sich Werberegionen ständig ändern, gibt es **keine dauerhafte Garantie-Länderliste**.
* *Sonderfall (Stand 2026):* In **Vietnam** verpflichtet *Decree 342/2025* Plattformen dazu, Videowerbung nach 5 Sekunden überspringbar zu machen – das reduziert Unterbrechungen spürbar, macht Streams aber nicht komplett werbefrei.

### Offizielle Wege
* **Twitch Turbo:** Plattformweit werbefrei auf allen Geräten (blendet jedoch keine direkt vom Streamer eingebauten Sponsorings aus).
* **Kanal-Abo / Prime-Sub:** Schaltet Werbung im abonnierten Kanal ab, *sofern der Streamer diese Option nicht deaktiviert hat*. Ein Prime-Sub muss jeden Monat manuell neu vergeben werden.

---

## Bewusst nicht empfohlene / veraltete Lösungen

* **`pixeltris/TwitchAdSolutions`:** Seit März 2026 archiviert – stattdessen die aktiven Forks (`Helli24` / `ryanbr`) nutzen.
* **`PurpleTV` / `PurpleTV ReVive` (Android):** Das alte PurpleTV ist eingestellt. Das Nachfolgeprojekt [PurpleTV ReVive](https://github.com/alienware377/purpletv-revive) bietet zwar 7TV/BTTV/FFZ-Emotes für die offizielle App, **blockiert aber ganz bewusst keine Werbung** (es regelt lediglich auf Wunsch die Lautstärke herunter).
* **`SmartTwitchTV` Original (`fgl27/SmartTwitchTV`):** Blockiert laut Entwickler keine Werbung – für werbefreies TV-Schauen stattdessen [XtraPlus](docs/xtraplus-android.md) oder den Fork [Smarter Purple TV](docs/smarter-purple-tv.md) nutzen.
* **Klassische DNS-Blocker / AdGuard für iOS (allein):** Reine DNS-Filter und klassische Safari-Content-Blocker können serverseitig eingebettete Twitch-Videowerbung (SSAI) nicht herausfiltern.
