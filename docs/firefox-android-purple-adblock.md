[← Zurück zur Übersicht](../README.md)

# Firefox für Android + Purple Adblock

**Bewertung:** ⭐⭐⭐⭐⭐ (1. Wahl auf Android ohne Sideloading)  
**Plattformen:** Android (Smartphone & Tablet)  
**Open Source:** Ja | **Proxy nötig:** Nein (100 % lokal) | **Zuletzt geprüft:** 12/2026

---

## Was ist diese Lösung?

Im Gegensatz zu Chrome für Android unterstützt **Firefox für Android** vollwertige Browser-Erweiterungen direkt aus dem offiziellen Mozilla-Add-on-Store. Zusammen mit **Purple Ads Blocker** erhältst du eine sehr stabile, komplett lokale Lösung ohne APK-Sideloading und ohne Proxy.

### Vorteile & Einschränkungen
* **Vorteile:** Alles aus offiziellen Stores (Google Play / F-Droid & Mozilla Add-ons), kein Sideloading nötig, automatische Updates, kein Proxy.
* **Einschränkungen:** Du schaust Twitch im mobilen Browser statt in einer nativen App, und Purple Adblock filtert nur **Livestreams** (keine VODs). Wer eine vollwertige native Android-App mit 7TV/BTTV/FFZ-Emotes und Live-DVR sucht, greift zu [XtraPlus](xtraplus-android.md).

---

## Offizielle Quellen

* **Firefox für Android:** Google Play Store oder [mozilla.org](https://www.mozilla.org/firefox/browsers/mobile/android/)
* **Purple Adblock (GitHub & AMO-Link):** [github.com/arthurbolsoni/Purple-adblock](https://github.com/arthurbolsoni/Purple-adblock)

---

## Schritt-für-Schritt-Installation

1. Installiere **Firefox** auf deinem Android-Gerät (aus dem Google Play Store).
2. Öffne Firefox, tippe unten/oben rechts auf das **Dreipunkt-Menü** → **Erweiterungen (Extensions)**.
3. Suche nach **Purple Ads Blocker** (oder öffne den offiziellen Firefox-Add-ons-Link direkt über [github.com/arthurbolsoni/Purple-adblock](https://github.com/arthurbolsoni/Purple-adblock)) und tippe auf **+ Hinzufügen**.
4. Optional für Banner-Werbung: Du kannst zusätzlich **uBlock Origin** (ohne Twitch-Scriptlet) installieren.
5. Öffne `m.twitch.tv` oder `twitch.tv` in Firefox, melde dich an und starte einen Stream.

### Alternative in Firefox für Android (Power-User)
Statt Purple Ads Blocker kannst du in Firefox für Android auch **uBlock Origin** installieren und dort das [`vaft`-Scriptlet](vaft-userscript.md) über `userResourcesLocation` einrichten. **Achtung:** Nicht beides gleichzeitig aktivieren!

---

## Tipps & Fehlerbehebung

* **App-Weiterleitung verhindern:** Falls Android beim Öffnen von `twitch.tv` automatisch die offizielle Twitch-App startet, deaktiviere in den Android-App-Einstellungen der Twitch-App unter *Standardmäßig öffnen* die Option *Unterstützte Links öffnen*.

---

[← Zurück zur Übersicht](../README.md)
