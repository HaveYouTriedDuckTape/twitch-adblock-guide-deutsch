[← Übersicht](../README.md) · Native Desktop-Apps

# Streamlink + `streamlink-ttvlol`

> **Minimaler Ressourcenverbrauch:** Twitch direkt in VLC oder mpv über die TTV.LOL-Proxy-API.

| Wertung | Plattform | Umfang | Proxy | Open Source | Stand |
| :---: | :--- | :--- | :---: | :---: | :---: |
| `★★★★☆` | Windows, macOS, Linux | Livestreams (VLC / mpv) | **Ja** | Ja (BSD-2-Clause) | 12/2026 |

---

## Auf einen Blick

| Stärken | Grenzen |
| :--- | :--- |
| Extrem wenig CPU-, RAM- und Akkuverbrauch | Einrichtung per Konfigurationsdatei / Terminal |
| Perfekt für Zweitmonitore und ältere Hardware | Abhängig von Verfügbarkeit & Limit des Proxys |
| Ideal kombinierbar mit **Chatterino** für den Chat | Kein eingebauter Browser-Chat |

---

## Offizielle Quellen

* **Streamlink:** [streamlink.github.io](https://streamlink.github.io/)
* **Proxy-Plugin:** [github.com/2bc4/streamlink-ttvlol](https://github.com/2bc4/streamlink-ttvlol)
* **Player & Chat (optional):** [VLC](https://www.videolan.org/vlc/) · [mpv](https://mpv.io/) · [Chatterino](https://chatterino.com/)

---

## Einrichtung

1. Installiere **VLC** (oder **mpv**) sowie **Streamlink** von den offiziellen Seiten.
2. Lade `twitch.py` aus den **Releases** (nicht vom `master`-Branch) von [2bc4/streamlink-ttvlol](https://github.com/2bc4/streamlink-ttvlol/releases).
3. Lege `twitch.py` in den passenden Plugin-Ordner:
   * **Windows:** `%APPDATA%\streamlink\plugins\`
   * **Linux:** `~/.local/share/streamlink/plugins/`
   * **macOS:** `~/Library/Application Support/streamlink/plugins/`
4. Füge in deiner Streamlink-Config (oder in Chatterino / Streamlink Twitch GUI) die gewünschten `--twitch-proxy-playlist`-Parameter laut Plugin-README hinzu *(optional `--twitch-proxy-playlist-exclude` für abonnierte Kanäle und `--twitch-proxy-playlist-fallback`)*.
5. Stream starten:
   ```bash
   streamlink twitch.tv/KANALNAME best
   ```

---

[← Zurück zur Übersicht](../README.md) · Windows-App mit GUI & Chat: [XtraPlus Desktop →](xtraplus-desktop.md)
