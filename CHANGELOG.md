# Changelog

## 1.2.0

- DWD-Aktion mit optionaler Auswahl `selection: all` für eine gemeinsame Ausgabe aller aktuell gültigen Standortwarnungen und `max_presentations` für eine begrenzte Anzahl von Wiederholungen. Neue Parameter benötigen Kiosky 3.56.0.
- Gesamtlaufzeit und Anzahl gelten gemeinsam; die frühere Grenze beendet die Ausgabe. Ausgefallene Intervalle verbrauchen kein Budget; Neustarts setzen es nicht zurück.
- Aktionsname in der Oberfläche: „DWD-Warnungen auslösen“. Technischer Dienstname und vorhandene Aufrufe bleiben unverändert. Ohne neue Parameter weiterhin mit Kiosky 3.55.0 nutzbar.

## 1.1.0

- Neue Aktion `kiosky.trigger_dwd_warning` für die höchste aktuell gültige DWD-Warnung eines Kiosky-Standorts; benötigt Kiosky 3.55.0.
- Ziele, Einblenddauer, Wiederholungsintervall, Gesamtlaufzeit und Mindestwarnstufe einstellbar. Amtliche Texte und Gültigkeit bleiben erhalten.
- Optionale Aktionsantwort mit `triggered`, ausgewählter Warnung und Ausspielungsende; keine passende Warnung ist ein erfolgreicher Leerlauf.

## 1.0.0

- Einrichtung mit externer API-Adresse und eigenem Kiosky-API-Schlüssel.
- Standalone, WordPress (auch ohne sprechende Permalinks) und TYPO3 ab Kiosky 3.3.1.
- Kanalwahl für Displays und Gruppen, Preset-Schaltflächen, Warnungsstatus und Ressourcen-IDs.
- Automationsaktionen für Kanäle, Slides, Presets, Warnungen und Zurücksetzen von Zuweisungen.
- Einstellbares Abfrageintervall, mehrere Installationen und erneute Authentifizierung bei Schlüsselwechsel.

### Dokumentationsnachtrag

- Öffentliche [Kiosky-Einrichtungsanleitung](docs/kiosky-setup.md) für Updates, Fine-grained-GitHub-Tokens, native CMS-Medien, transparente Lauftexte, externe API und HACS.
- Gemeinsame Versionsübersicht: Kiosky 3.3.0/3.3.1 und eigenständige HACS-Integration 1.0.0.
- Veröffentlichte Tags und Integrationsdateien bleiben unverändert; der Nachtrag ergänzt die Anleitung und Releasebeschreibung.
