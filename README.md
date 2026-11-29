# Kiosky für Home Assistant

Home-Assistant-Integration für die **Kiosky External Control API**, installierbar über HACS als benutzerdefiniertes Repository.

Die [vollständige Kiosky-Einrichtungsanleitung](docs/kiosky-setup.md) erklärt zusätzlich
Updates und GitHub-Tokens, transparente Lauftexte, native CMS-Medien sowie die
Einrichtung der externen API. Sie unterscheidet Updatezugang und Steuerzugang.

## Voraussetzungen

- Home Assistant **2026.3.0 oder neuer**, HACS und Kiosky **3.3.1 oder neuer**.
- Die Kiosky-API muss von Home Assistant aus erreichbar sein.
- Einen eigenen Schlüssel unter **Kiosky → Schnittstellen → Externe API → API-Zugänge** erzeugen. Der Schlüssel wird nur einmal angezeigt. **Keinen GitHub-Update-Token verwenden.**

## Installation über HACS

Repository-Adresse: **https://github.com/soerenelvers/hacs-kiosky**

1. In Home Assistant **HACS → ⋮ → Benutzerdefinierte Repositories** öffnen.
2. Die Repository-Adresse eingeben, Typ **Integration** wählen und hinzufügen.
3. Nach **Kiosky** suchen und herunterladen.
4. **Home Assistant neu starten**.
5. Unter **Einstellungen → Geräte & Dienste → Integration hinzufügen → Kiosky** Name, externe API-Basisadresse und Kiosky-API-Schlüssel eingeben.

Die Einrichtung prüft die Verbindung und den Schlüssel. Standalone, WordPress und TYPO3 werden unterstützt:

| Installation | Beispiel für die API-Basisadresse |
| --- | --- |
| Standalone | `https://kiosky.example/api/v1` |
| WordPress | `https://website.example/wp-json/kiosky/v1/control` |
| TYPO3 | `https://website.example/kiosky-api/v1` |
| WordPress ohne sprechende Permalinks | `https://website.example/?rest_route=/kiosky/v1/control` |

Die **in Kiosky angezeigte externe API-Adresse** vollständig übernehmen, einschließlich eines Installations-Unterverzeichnisses. Nicht die Player- oder Backend-Adresse eingeben. HTTPS mit gültigem Zertifikat verwenden; HTTP wird für lokale Netze unterstützt. Weiterleitungen werden aus Sicherheitsgründen nicht verfolgt: die endgültige API-Adresse eintragen.

## Entitäten und Bedienung

- **Displays und Displaygruppen:** Auswahl eines extern zugewiesenen Kanals. `[Kiosky schedule]` entfernt die direkten externen Zuweisungen dieses Ziels, ohne Warnungen zu beenden. Ein Display kann danach weiterhin den externen Kanal seiner Gruppe übernehmen. Die Auswahl zeigt die direkte externe Zuweisung, nicht den vollständigen effektiven Player-Zustand. Bei einer direkten Slide-Zuweisung ist die Kanalwahl unbekannt.
- **Presets:** Eine Schaltfläche pro Preset führt dessen gespeicherte Ziele und Einstellungen aus. Presets ohne gespeicherte Ziele über die Aktion `execute_preset` mit expliziten Zielen ausführen.
- **Warnung aktiv:** Binärsensor mit Typ, Titel und Zielen der aktiven Emergency-Warnung. Andere veröffentlichte Webhook-Warnungen werden damit nicht erfasst.
- **Diagnosesensoren:** Anzahl sowie Namen/IDs von Displays, Gruppen, Kanälen, Slides und Presets. Damit stehen die benötigten IDs für Automationen bereit; Player-Schlüssel werden nicht als Attribute veröffentlicht.

Neue Displays, Gruppen und Presets werden beim nächsten Abruf automatisch hinzugefügt. Gelöschte Ressourcen werden nicht verfügbar und können über die Home-Assistant-Entitätsverwaltung entfernt werden.

Standardmäßig wird alle **30 Sekunden** abgefragt. Unter **Einstellungen → Geräte & Dienste → Kiosky → Konfigurieren** lässt sich das Intervall zwischen 10 und 3600 Sekunden einstellen. Nach Steuerbefehlen wird der Zustand direkt neu abgefragt. Mehrere Kiosky-Installationen sind möglich.

## Automationsaktionen

Unter **Entwicklerwerkzeuge → Aktionen** und in Automationen stehen bereit:

| Aktion | Funktion |
| --- | --- |
| `kiosky.assign_content` | Kanal oder Slide an Display, Gruppe, Matrix, Standort oder global zuweisen; optional mit Priorität und Zeitfenster |
| `kiosky.clear_assignments` | Externe Zuweisungen der angegebenen Ziele entfernen; Warnungen bleiben bestehen |
| `kiosky.execute_preset` | Preset ausführen; optional Ziele, Kanal, Warnung oder Zeitfenster überschreiben |
| `kiosky.activate_emergency` | Warnung aktivieren; ersetzt die bisherige aktive Emergency-Warnung |
| `kiosky.end_emergency` | Aktive Emergency-Warnung systemweit beenden |
| `kiosky.trigger_dwd_warning` | Höchste Warnung (ab Kiosky 3.55.0) oder alle gültigen Warnungen gemeinsam und begrenzte Wiederholung (ab 3.56.0) |
| `kiosky.refresh` | Sofort neu abfragen |

Bei genau einer geladenen Installation ist `config_entry_id` optional. Bei mehreren Installationen im Aktionsdialog die gewünschte Kiosky-Installation auswählen.

### Kanal zuweisen

```yaml
action: kiosky.assign_content
data:
  target_type: display
  target_id: DISPLAY_ID
  content_type: channel
  content_id: CHANNEL_ID
  priority: 200
  expires_at: "2026-12-01T23:00:00+01:00"
```

### Warnung anzeigen

```yaml
action: kiosky.activate_emergency
data:
  warning_type: information
  title: "Veranstaltung beendet"
  instructions: "Bitte nutzen Sie den Hauptausgang."
  targets:
    - type: group
      id: GROUP_ID
```

### DWD-Warnungen auslösen

Die Aktion heißt ab Integrationsversion **1.2.0** in der Oberfläche **DWD-Warnungen auslösen**.
Der technische Name bleibt `kiosky.trigger_dwd_warning`. Ohne neue Parameter bleiben
bisherige Automationen und Kiosky 3.55.0 kompatibel.

### Alle Warnungen gemeinsam und begrenzte Wiederholung

Mit **Kiosky 3.56.0** und **HACS-Integration 1.2.0**:

```yaml
action: kiosky.trigger_dwd_warning
data:
  location_id: LOCATION_ID
  selection: all
  mode: interval
  duration_seconds: 30
  interval_minutes: 5
  max_presentations: 3
  total_duration_minutes: 60
response_variable: dwd_result
```

Alle aktuell gültigen Warnungen des Standorts werden gemeinsam auf einer Warnfolie
ausgegeben, höchstens dreimal je Display, jeweils 30 Sekunden mit fünf Minuten
zwischen den Einblendungsstarts. Die Ausgabe endet spätestens nach einer Stunde
ab Trigger oder früher durch amtlichen Ablauf/bekannte Rücknahme.
`max_presentations` ist optional (1–1000), ausschließlich für `mode: interval`.
Bei Anzahl und Zeit gilt die zuerst erreichte Grenze; die externe Gesamtlaufzeit
beträgt ohne Änderung weiterhin 60 Minuten. Ausgefallene Intervalle zählen nicht;
ein Neustart setzt das Budget nicht zurück. Eine Gruppe zählt als eine Ausgabe.
Gezählt wird der erste berechtigte Playerabruf eines Anzeigefensters, keine
physisch bestätigte Darstellung. `selection: highest` wählt weiterhin eine Warnung;
bei älteren Kiosky-Versionen die neuen Parameter vollständig weglassen.
Die Antwort einer Sammelauslösung enthält zusätzlich `warnings` und `groupId`.
Die Auswahl erfolgt einmalig beim Trigger, maximal 20 Warnungen. Später neu
eintreffende Warnungen werden nicht ungefragt hinzugefügt. Erneutes Triggern startet neu.

### Bisherige Auswahl der höchsten Warnung

Kiosky auf **3.55.0**, diese HACS-Integration auf **1.1.0** aktualisieren und Home Assistant neu starten.
Unter **Entwicklerwerkzeuge → Aktionen → Kiosky: DWD-Warnungen auslösen** stehen die Parameter zur Verfügung.
Die Standort-ID stammt aus `GET /locations` der Kiosky-API oder der Standortkonfiguration; sie ist nicht die DWD-WarnCellID.
Am Standort muss eine gültige DWD-Warngebietskennung hinterlegt und der DWD-Import aktiviert sein.

```yaml
action: kiosky.trigger_dwd_warning
data:
  location_id: LOCATION_ID
  targets:
    - type: group
      id: GROUP_ID
  mode: interval
  duration_seconds: 30
  interval_minutes: 5
  total_duration_minutes: 60
  min_severity: 1
response_variable: dwd_result
```

Das zeigt die ausgewählte Warnung 30 Sekunden lang, wiederholt alle fünf Minuten, höchstens eine Stunde ab dem Trigger.
Ohne `targets` wird der Quellstandort verwendet. `once` zeigt einmalig, `continuous` durchgehend bis zum früheren Ausspiel-/Warnungsende.
Einblenddauer darf im Intervallmodus das Intervall nicht überschreiten. Die Gesamtlaufzeit umfasst auch die Pausen und beginnt beim Trigger, nicht erst beim ersten Playerabruf.
Für ausschließlich Unwetter ab DWD-Stufe 3 `min_severity: 3` setzen.

Gewählt wird genau eine bereits gültige Warnung: höchste Stufe, bei Gleichstand frühester Beginn, dann stabile Warnungskennung.
Angekündigte und abgelaufene Warnungen bleiben unberücksichtigt. Der Trigger aktiviert keine später neu eingehenden Warnungen; dafür die Aktion bei Bedarf erneut ausführen.
Jeder erneute Trigger startet die gewählte Warnung bewusst neu. Eine HA-Automation daher nicht mit jedem kurzen Status-Poll erneut auslösen.
Keine passende Warnung liefert `dwd_result.triggered: false`, Providerfehler sind echte Fehler und löschen keine vorhandene Ausspielung.
Die Aktion und Antwort betreffen DWD-Warnungen; `end_emergency` und der bestehende Emergency-Sensor betreffen weiterhin den separaten Notfallkanal.
Frühere amtliche Abläufe und bekannte Rücknahmen gelten immer; für Rücknahmen muss der bestehende Kiosky-Hintergrundabgleich laufen.

### Externe Zuweisung zurücksetzen

```yaml
action: kiosky.clear_assignments
data:
  targets:
    - type: display
      id: DISPLAY_ID
```

Für ein globales Ziel immer `type: global` und `id: global` verwenden. IDs aus den Kiosky-Ressourcensensoren übernehmen.

## Schlüsselwechsel und Fehlerbehebung

Bei widerrufenem oder ungültigem Schlüssel fordert Home Assistant eine erneute Authentifizierung an. Ein neuer Schlüssel kann auch über **Neu konfigurieren** eingetragen werden. Eine andere Serveradresse als neue Installation hinzufügen.

- **Keine Verbindung:** API-Adresse, Erreichbarkeit aus Home Assistant, TLS-Zertifikat und Kiosky-Version prüfen. Bei WordPress muss der Webserver den Authorization-Header weiterreichen.
- **Schlüssel abgewiesen:** Einen Kiosky-API-Zugang verwenden, keine WordPress-Anmeldedaten und keinen GitHub-Token.
- **Preset schlägt fehl:** Ziele im Kiosky-Preset speichern oder über die Aktion mitgeben.
- **Update:** Über HACS herunterladen und Home Assistant neu starten.

HTTP-Aufrufe sind asynchron und zeitlich begrenzt. Schreibbefehle werden bei Verbindungsfehlern nicht automatisch wiederholt. Geheimnisse und API-Antwortkörper werden nicht in Fehlermeldungen übernommen.

## Entwicklung

Python 3.14 und eine virtuelle Umgebung verwenden:

```sh
pip install -r requirements-test.txt
ruff check .
ruff format --check .
pytest -q
```

CI prüft Home-Assistant-Einrichtung, Entitäten, Aktionen und HTTP-Verhalten sowie die HACS-Struktur. Die Integration besitzt eine eigene Versionsnummer, unabhängig von der Kiosky-Serverversion.

## Lizenz

Copyright © 2026 Sören Elvers. Diese eigenständige Home-Assistant-Integration wird unter der MIT-Lizenz veröffentlicht. Die Lizenz des Kiosky-Servers wird dadurch nicht geändert.
