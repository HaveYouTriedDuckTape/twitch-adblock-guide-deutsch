[← Zurück zur Übersicht](../README.md)

# XtraPlus (Android Smartphone, Tablet & Android TV / Fire TV)

**Bewertung:** ⭐⭐⭐⭐⭐ (1. Wahl für native Android- & TV-App)  
**Plattformen:** Android (Smartphone & Tablet), Android TV, Google TV, Amazon Fire TV  
**Open Source:** Ja (AGPL-3.0) | **Proxy nötig:** Nein (optional nutzbar) | **Zuletzt geprüft:** 12/2026

---

## Was ist XtraPlus?

**XtraPlus** ist ein stark weiterentwickelter, sehr aktiv gepflegter Open-Source-Fork von `crackededed/Xtra`. Das Besondere: **Eine einzige APK** funktioniert sowohl auf Android-Smartphones und -Tablets als auch auf **Android TV, Google TV und Fire TV** (inklusive automatischer Erkennung und eigener Fernbedienungs-Oberfläche).

### Features
* Integriertes Adblocking ohne zwingende Proxy-Suche (**Swap+**, **Swap/VAFT**, **VOD-Modus** sowie optionaler Proxy-Support)
* Hohe Qualität bis **1440p60 / 4K**
* **Live-DVR** (Zurückspulen im Livestream), **Chromecast-Support** und **Multistream** (bis zu 6 Kanäle auf TV)
* Chat-Integration mit **7TV-, BTTV- und FFZ-Emotes**

> [!IMPORTANT]
> **Wichtiges Detail für 1440p / 4K:** Hohe Auflösungen über 1080p60 erfordern den **Web-Login** in der App sowie den Modus **Swap/VAFT**, den **VOD-Modus** oder einen eigenen 1440p-fähigen Proxy. Öffentliche Proxys und der Modus *Swap+* sind auf **1080p60** begrenzt.

---

## Offizielle Quellen

* **XtraPlus GitHub-Repository & Releases:** [github.com/razeNFR/XtraPlus](https://github.com/razeNFR/XtraPlus)
* **AFTVnews Downloader-Code (für Fire TV / Android TV):** `8750269` *(verweist auf das offizielle Release – prüfe im Zweifel immer die aktuelle Angabe im GitHub-Repository!)*
* **Klassische Alternative (Original-Projekt):** [github.com/crackededed/Xtra](https://github.com/crackededed/Xtra) (ebenfalls AGPL-3.0, jedoch mit weniger Features und nach Twitch-Updates zeitweise stärker auf Proxys angewiesen).

---

## Schritt-für-Schritt-Installation

### Auf Android-Smartphones & -Tablets
1. Öffne [github.com/razeNFR/XtraPlus/releases](https://github.com/razeNFR/XtraPlus/releases) im mobilen Browser.
2. Lade die aktuelle offizielle `.apk`-Datei herunter.
3. Erlaube bei Bedarf im Android-System die Installation aus unbekannten Quellen für deinen Browser und installiere die APK.
4. Starte **XtraPlus**, melde dich (für 1440p/4K per Web-Login) an und wähle in den Einstellungen deinen gewünschten Adblock-Modus (z. B. *Swap+* oder *Swap/VAFT*).

### Auf Android TV / Google TV / Amazon Fire TV
1. Installiere auf deinem TV-Gerät die App **Downloader by AFTVnews** aus dem jeweiligen Store.
2. Aktiviere in den Geräte-Einstellungen (Entwickleroptionen) das Installieren unbekannter Apps für *Downloader*.
3. Öffne *Downloader*, gib den offiziellen Code **`8750269`** (oder direkt die offizielle GitHub-Releases-URL `https://github.com/razeNFR/XtraPlus/releases`) ein und installiere die APK.
4. Starte **XtraPlus** – die App erkennt automatisch deinen Fernseher und wechselt in die Fernbedienungs-Oberfläche.

---

## Hinweis zu PurpleTV / PurpleTV ReVive

Viele Android-Nutzer kennen noch das frühere **PurpleTV**. Dieses Projekt ist eingestellt. Das Nachfolgeprojekt [PurpleTV ReVive](https://github.com/alienware377/purpletv-revive) fügt der offiziellen Twitch-App zwar Emotes (7TV/BTTV/FFZ) hinzu, **blockiert aber ganz bewusst keine Werbung** (es senkt lediglich auf Wunsch die Werbelautstärke). Für werbefreies Schauen nutze daher **XtraPlus** oder [Firefox + Purple Adblock](firefox-android-purple-adblock.md).

---

[← Zurück zur Übersicht](../README.md)
