# Fehlerbehebung

Beginne mit der Statuszeile und trenne **USB-Gerät**, **Agent-Verbindung** und **OBS-Verbindung**. Eine funktionierende Verbindung in einem Bereich beweist nicht, dass die anderen funktionieren.

## Gerät und Bilder

| Symptom | Prüfen und beheben |
|---|---|
| Pad wird nicht erkannt | USB-Verbindung prüfen, testweise direkt statt über einen Hub anschließen, Host starten und Base-Camp-Konflikt unter Dienste prüfen |
| Alte Makros laufen zusätzlich | Base-Camp-Dienst prüfen; bei weiter aktiver Flash-Belegung nach Sicherung bewusst „Alte Belegung löschen…“ verwenden |
| Bilder bleiben alt | „Auf Gerät übertragen“ ausführen und dessen Erfolg abwarten; „Speichern“ allein überträgt keine Bilder |
| Falsche Taste reagiert | Gerätezuordnung unter Einstellungen verwenden; Rohcode in der Statuszeile mit `KeyMatrixMap` vergleichen |
| Bilder sind um eine Position versetzt | Nach Sicherung und bei beendetem Host `UploadButtonIndexBase` prüfen; je nach Geräteverhalten 0 oder 1 |
| Nach Wechsel reagieren keine Pad-Tasten | Eine fehlgeschlagene Übertragung kann die Aktionen sperren; Verbindung wiederherstellen und aktuelle Ansicht erfolgreich übertragen |
| Ordner wechselt nach Fehler nicht | Bei angeschlossenem Pad bleibt der bisherige Ordner bestehen, bis die neue Ansicht erfolgreich übertragen wurde |

## Lokale und entfernte Aktionen

| Symptom | Prüfen und beheben |
|---|---|
| Lokale Taste meldet Remote-Fehler | „Ausführen auf“ kontrollieren; in Alpha 2 ist bei neuen Tasten zunächst der Zweitrechner voreingestellt |
| Hotkey hat keine Wirkung | Aktive Anwendung, deren Tastenkürzel und Windows-Sitzung prüfen; erhöhte Programme und geschützte Desktops unterliegen Windows-Eingabegrenzen |
| Medienaktion steuert falschen Player | Windows bzw. Anwendungen entscheiden über Medienhotkeys; eine Playerauswahl bietet diese Aktion nicht |
| Programm nicht gefunden | Absoluten EXE-/LNK-Pfad auf dem tatsächlichen Ziel-PC prüfen; der Dateidialog zeigt den Host-PC |
| Programmstart blockiert | Die konkrete Windows-Meldung sowie Rechte und Anwendungskontrolle prüfen; die Software umgeht keine Startverbote |
| Agent-Update für Programmstart verlangt | Host und Agent auf einen Stand mit `LaunchProgram`-Unterstützung bringen |
| Skript meldet Erfolg, erledigt aber nichts | Die Meldung bestätigt den Prozessstart; der spätere Exitcode wird nicht ausgewertet. Skript im passenden Benutzerkontext separat prüfen |
| „Beiden“ funktioniert nur auf einem PC | Beide Teilergebnisse in der Statuszeile lesen; Pfade, Programme, aktive Fenster und Berechtigungen können verschieden sein |

## Agent nicht erreichbar

Prüfe der Reihe nach:

1. Läuft der Agent auf dem Zweitrechner ohne Startfehler?
2. Stimmt die IP bzw. der Rechnername? `127.0.0.1` zeigt auf den Host selbst, `0.0.0.0` ist keine Zieladresse.
3. Stimmen Agent-Port, Host-Einstellung und Firewallregel überein?
4. Ist die Firewallregel im aktuellen Netzwerkprofil wirksam?
5. Ist das Token aktuell, besonders nach einer Rotation?
6. Entspricht der vollständige SHA-256-Fingerabdruck dem direkt am Agent-PC angezeigten Wert?

Bei vielen Fehlanmeldungen begrenzt der Agent weitere Versuche. Korrigiere zuerst die Zugangsdaten, statt den Test fortlaufend mit falschem Token zu wiederholen. Über **„Log öffnen“** im Agent-Tray lässt sich das Protokoll ansehen.

Deaktiviere zur Fehlersuche nicht einfach die Zertifikatprüfung oder die gesamte Firewall. Die Einrichtung mit passenden Werten ist unter [Remote-Agent einrichten](Remote-Agent-einrichten) beschrieben.

## OBS und NVIDIA

| Symptom | Prüfen und beheben |
|---|---|
| OBS nicht verbunden | WebSocket-Server in OBS aktivieren; Adresse, Port 4455 bzw. eigenen Port, Passwort und gegebenenfalls Firewall prüfen |
| OBS verbunden, Befehl scheitert | Exakte Szenen-/Quellen-/Filternamen und Voraussetzungen prüfen, etwa laufenden Replay Buffer oder Studio-Modus |
| NVIDIA-Konfiguration fehlt | NVIDIA App und aktiviertes Overlay auf dem Host-PC prüfen; die Integration erwartet `ShareSettings.json` am dokumentierten Ort |
| NVIDIA-Funktion nicht belegt | Tastenkombination in der NVIDIA App zuweisen; der Host liest sie bei jeder Ausführung neu |

## Anwendung oder Konfiguration

Das Host-Fenster schließt nicht wirklich mit **X**, sondern wird in den Infobereich ausgeblendet. Für einen Neustart oder Dateireparaturen zuerst dort **Beenden** wählen.

Bei Konfigurationsfehlern gilt: vorhandene Dateien sichern, erst danach reparieren. Kopierte DPAPI-geschützte Daten eines anderen Benutzers/PCs können nicht einfach als portable Zugangsdaten verwendet werden. Siehe [Konfiguration und Datensicherung](Konfiguration-und-Datensicherung).

## Fehler nachvollziehbar melden

Für einen [Issue](https://github.com/nikdwo/DisplayPad-Software/issues) sind hilfreich: Host-/Agent-Version, Windows-Version, genaue Fehlermeldung, betroffene Aktion, Ausführungsziel und Schritte zum Wiederholen. Bei Gerätefehlern zusätzlich Firmware und Anschlussart (direkter USB-Port oder Hub).

Vor dem Veröffentlichen Token, Passwörter, private Pfade und vertrauliche Befehle aus Texten und Screenshots entfernen. Eine komplette Konfigurationsdatei ist für einen ersten Fehlerbericht meist nicht erforderlich.
