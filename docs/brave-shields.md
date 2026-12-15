[← Zurück zur Übersicht](../README.md)

# Brave Shields (Integrierte Lösung im Brave Browser)

**Bewertung:** ⭐⭐⭐⭐☆ (Bequeme Bordmittel-Lösung für Brave)  
**Plattformen:** Brave Browser (Desktop)  
**Open Source:** Ja | **Proxy nötig:** Nein | **Zuletzt geprüft:** 12/2026

---

## Was ist Brave Shields mit Experimental Adblock Rules?

Wenn du ohnehin den **Brave Browser** nutzt, brauchst du nicht zwingend eine zusätzliche Erweiterung. Brave bringt mit **Brave Shields** einen integrierten Werbeblocker mit, der über die optionale Filterliste **„Experimental Adblock Rules“** Regeln aus einem TwitchAdSolutions-Fork direkt anwendet.

### Vorteile & Einschränkungen
* **Vorteile:** Keine extra Erweiterung nötig, in 30 Sekunden aktiviert, komplett lokal ohne Proxy.
* **Einschränkungen:** Nach größeren Twitch-Änderungen kann es kurzzeitig zu Aussetzern kommen, bis Brave die experimentelle Liste aktualisiert. Falls du maximale Zuverlässigkeit möchtest, kannst du die experimentelle Liste deaktivieren und stattdessen [Purple Adblock](purple-adblock.md), [TTV AB](ttv-ab.md) oder das [`vaft`-Userscript](vaft-userscript.md) nutzen.

---

## Offizielle Quelle

* **Brave Browser (offizielle Website):** [brave.com](https://brave.com/)
* **Interne Einstellungsseite in Brave:** `brave://settings/shields/filters`

---

## Schritt-für-Schritt-Einrichtung

1. Öffne im Brave Browser ein neues Tab und rufe `brave://settings/shields/filters` auf.
2. Klicke im Bereich **Filterlisten** auf **Alle Listen anzeigen** (bzw. *Show full list*).
3. Suche nach der Liste **„Experimental Adblock Rules“** (ggf. *Experimentelle Werbeblocker-Regeln*) und setze den Haken.
4. Klicke auf **Listen aktualisieren (Update lists)**, damit Brave sofort die neueste Version lädt.
5. Stelle sicher, dass **Brave Shields** auf `twitch.tv` aktiviert ist (Löwen-Symbol in der Adressleiste) und keine weitere Twitch-Adblock-Erweiterung parallel läuft.
6. Lade Twitch einmal komplett neu (`Strg + F5`).

---

## Tipps & Fehlerbehebung

* **Werbung kommt plötzlich wieder durch:** Öffne `brave://settings/shields/filters` und klicke auf **Listen aktualisieren**. Besteht das Problem weiter, warte kurz auf das Brave-Listenupdate oder wechsle temporär (nach Deaktivieren der Liste) auf [Purple Adblock](purple-adblock.md).
* **Kombination mit anderen Add-ons:** Wenn du später auf Purple Adblock, TTV AB oder `vaft` wechselst, deaktiviere **Experimental Adblock Rules** wieder, damit sich die Skripte nicht in die Quere kommen.

---

[← Zurück zur Übersicht](../README.md)
