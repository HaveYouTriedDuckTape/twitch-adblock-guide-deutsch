[← Zurück zur Übersicht](../README.md)

# Streamlink + `streamlink-ttvlol` (VLC / mpv)

**Bewertung:** ⭐⭐⭐⭐☆ (Ideal für geringe CPU-/RAM-Last)  
**Plattformen:** Windows, macOS, Linux  
**Open Source:** Ja | **Proxy nötig:** **Ja** (TTV.LOL-Proxy-API) | **Zuletzt geprüft:** 12/2026

---

## Was ist Streamlink + `streamlink-ttvlol`?

**Streamlink** leitet Twitch-Streams direkt an einen lokalen Mediaplayer wie **VLC** oder **mpv** weiter – ganz ohne ressourcenhungrigen Browser-Tab. Mit dem Community-Plugin **`streamlink-ttvlol`** werden die Twitch-Playlist-Anfragen über die TTV.LOL-Proxy-API abgerufen, um Werbung zu vermeiden.

Für den Twitch-Chat kombinieren viele Nutzer dieses Setup mit dem eigenständigen, extrem schnellen Chat-Client **Chatterino**.

### Vorteile & Einschränkungen
* **Vorteile:** Deutlich geringerer CPU-, RAM- und Akkuverbrauch als im Browser; sehr stabiles Bild in VLC/mpv; hervorragend für ältere PCs oder Zweitmonitore.
* **Einschränkungen:** Einrichtung erfolgt über Kommandozeile/Konfigurationsdatei; hängt wie alle Proxy-Lösungen von der Verfügbarkeit und Qualitätsgrenze des verwendeten Proxys ab; kein integrierter Browser-Chat (dafür z. B. Chatterino nutzen).

---

## Offizielle Quellen

* **Streamlink (offizielle Website):** [streamlink.github.io](https://streamlink.github.io/)
* **Plugin `streamlink-ttvlol`:** [github.com/2bc4/streamlink-ttvlol](https://github.com/2bc4/streamlink-ttvlol)
* **Optional – Chatterino (Chat-Client):** [chatterino.com](https://chatterino.com/)
* **Mediaplayer:** [VLC](https://www.videolan.org/vlc/) oder [mpv](https://mpv.io/)

---

## Schritt-für-Schritt-Installation

1. Installiere einen lokalen Mediaplayer (z. B. **VLC** oder **mpv**) sowie **Streamlink** über die offiziellen Websites.
2. Öffne [github.com/2bc4/streamlink-ttvlol](https://github.com/2bc4/streamlink-ttvlol) und lade das aktuelle `twitch.py`-Plugin aus den offiziellen Releases herunter.
3. Lege die Plugin-Datei in den in der `streamlink-ttvlol`-README angegebenen Streamlink-Plugin-Ordner (unter Windows typischerweise `%APPDATA%\streamlink\plugins\`, unter Linux/macOS `~/.local/share/streamlink/plugins/`).
4. Konfiguriere in deiner Streamlink-Konfigurationsdatei die gewünschten `--twitch-proxy-playlist`-Parameter entsprechend der aktuellen Dokumentation im `streamlink-ttvlol`-Repository.
5. Starte einen Stream im Terminal / in der Eingabeaufforderung, z. B.:
   ```bash
   streamlink twitch.tv/KANALNAME best
   ```
6. Optional: Nutze **Chatterino** oder **Streamlink Twitch GUI**, um Streams per Klick statt über das Terminal zu öffnen.

---

## Tipps & Fehlerbehebung

* **Proxy-Fehler beim Start:** Prüfe im offiziellen `streamlink-ttvlol`-Repository, ob sich empfohlene Proxy-Endpunkte geändert haben, und aktualisiere deine Streamlink-Konfiguration.

---

[← Zurück zur Übersicht](../README.md)
