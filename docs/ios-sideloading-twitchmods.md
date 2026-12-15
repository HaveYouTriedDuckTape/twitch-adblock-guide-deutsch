[← Zurück zur Übersicht](../README.md)

# TwitchAdBlock / TwitchMods für iOS (Sideloading)

**Bewertung:** ⭐⭐⭐☆☆ (Nur für Power-User, die zwingend eine native iOS-App wollen)  
**Plattformen:** iOS / iPadOS  
**Open Source:** Ja | **Proxy nötig:** **Ja** (integriert / konfigurierbar) | **Zuletzt geprüft:** 12/2026

---

## Was ist TwitchAdBlock / TwitchMods?

**`gunnerkidBT/TwitchAdBlock` (TwitchMods)** ist ein aktiv gepflegter 2026er-Fork des früheren `level3tjg/TwitchAdBlock`-Projekts. Es handelt sich um eine modifizierte iOS-Twitch-App (`.ipa`) mit integriertem Proxy-Adblocking (für **Livestreams und VODs**) sowie **7TV-, BTTV- und FFZ-Emotes**.

Bei abonnierten Kanälen oder aktivem Twitch Turbo überspringt die Mod den Proxy automatisch.

### Vorteile & Einschränkungen
* **Vorteile:** Volles natives Twitch-App-Gefühl auf iPhone/iPad inklusive Chat-Emotes und Live-/VOD-Blocking.
* **Einschränkungen:** Erfordert **Sideloading** (über AltStore, SideStore, Feather oder TrollStore). Mit einer kostenlosen Apple-ID muss die App **alle 7 Tage neu signiert** werden. Zudem laufen Stream-Playlist-Anfragen über einen Proxy. Für die meisten iOS-Nutzer ist [Safari + wBlock](safari-wblock.md) im Alltag deutlich unkomplizierter.

---

## Offizielle Quellen

* **GitHub-Repository & `apps.json`-Quelle:** [github.com/gunnerkidBT/TwitchAdBlock](https://github.com/gunnerkidBT/TwitchAdBlock)
* **Sideloading-Tools (Beispiele):** [SideStore](https://sidestore.io/) oder [AltStore](https://altstore.io/)

---

## Schritt-für-Schritt-Einrichtung (Überblick)

1. Richte auf deinem iPhone/iPad ein Sideloading-Tool wie **SideStore** oder **AltStore** (oder auf unterstützten iOS-Versionen **TrollStore**) über dessen offizielle Anleitung ein.
2. Öffne [github.com/gunnerkidBT/TwitchAdBlock](https://github.com/gunnerkidBT/TwitchAdBlock).
3. Füge die im Repository bereitgestellte offizielle **`apps.json`-Quelle** in SideStore/AltStore hinzu (oder lade die offizielle `.ipa` aus den GitHub-Releases).
4. Installiere die App über dein Sideloading-Tool und melde dich mit deinem Twitch-Konto an.
5. Konfiguriere in den Mod-Einstellungen innerhalb der App bei Bedarf Proxy- und Emote-Optionen.

---

## Tipps & Fehlerbehebung

* **App öffnet nach 7 Tagen nicht mehr:** Bei einer kostenlosen Apple-ID läuft die Signatur nach 7 Tagen ab – öffne SideStore/AltStore und aktualisiere (Refresh) die App rechtzeitig.

---

[← Zurück zur Übersicht](../README.md)
