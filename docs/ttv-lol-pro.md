[← Zurück zur Übersicht](../README.md)

# TTV LOL PRO (Proxy-basiert)

**Bewertung:** ⭐⭐⭐☆☆ (Solider Fallback, wenn lokale Blocker streiken)  
**Plattformen:** Firefox & Chromium-Browser (Chrome, Edge, Brave, Opera)  
**Open Source:** Ja | **Proxy nötig:** **Ja** (HTTP, HTTPS, SOCKS4, SOCKS5) | **Zuletzt geprüft:** 12/2026

---

## Was ist TTV LOL PRO?

**TTV LOL PRO** verfolgt einen anderen Ansatz als lokale Playlist-Blocker: Die Erweiterung leitet gezielt die Stream-Playlist-Anfragen über einen Proxy-Server (unterstützt **HTTP, HTTPS, SOCKS4 und SOCKS5**) aus Regionen mit geringer oder keiner Twitch-Werbeauslieferung.

Die Erweiterung nutzt Twitchs Usher-V2-API, kann abonnierte Kanäle auf Wunsch automatisch whitelisten (um den Proxy zu entlasten) und fällt automatisch auf den regulären Stream zurück, falls über den Proxy doch Werbung ausgeliefert wird.

### Vorteile & Einschränkungen
* **Vorteile:** Funktioniert oft auch dann weiter, wenn Twitch gerade lokale Backup-Stream-Methoden blockiert; unterstützt eigene Proxy-Server.
* **Datenschutz- & Qualitäts-Hinweis:**
  * Bei **öffentlichen Proxys** vertraust du fremden Servern deine Playlist-Anfragen an.
  * Öffentliche Proxys sind gelegentlich überlastet oder fallen aus (was zu Ladekreisen oder Purple-Screens führen kann).
  * Öffentliche Proxys deckeln die Stream-Qualität häufig auf **1080p60** (für 1440p/4K brauchst du in der Regel einen eigenen Proxy).

---

## Offizielle Quellen

* **GitHub-Repository:** [github.com/younesaassila/ttv-lol-pro](https://github.com/younesaassila/ttv-lol-pro)
* **Store-Links & Proxy-Dokumentation:** Direkt in der README und im Wiki des offiziellen GitHub-Repositories verlinkt.

---

## Schritt-für-Schritt-Installation

1. Öffne [github.com/younesaassila/ttv-lol-pro](https://github.com/younesaassila/ttv-lol-pro).
2. Installiere die Erweiterung über den dort verlinkten offiziellen **Firefox Add-ons**- oder **Chrome Web Store**-Eintrag.
3. Deaktiviere andere Twitch-Video-Blocker (wie Purple Adblock, TTV AB oder `vaft`).
4. Öffne die Einstellungen von TTV LOL PRO und folge den Hinweisen im offiziellen Repository/Wiki zum Eintragen eines Proxys (öffentlich oder selbst gehostet).
5. Aktiviere optional die Funktion, abonnierte Kanäle automatisch auszunehmen.
6. Lade Twitch einmal komplett neu (`Strg + F5`).

---

## Tipps & Fehlerbehebung

* **Stream lädt nicht oder bricht ab:** Der eingetragene öffentliche Proxy ist wahrscheinlich überlastet oder temporär offline – wechsle in den Einstellungen auf einen anderen Proxy aus der Community-Liste oder auf eine lokale Lösung wie [Purple Adblock](purple-adblock.md).

---

[← Zurück zur Übersicht](../README.md)
