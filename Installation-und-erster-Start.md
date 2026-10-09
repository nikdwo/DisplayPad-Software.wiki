# Installation und erster Start

## Voraussetzungen

- Ein Windows-PC und ein MOUNTAIN DisplayPad am USB-Anschluss.
- Die Host-Anwendung; für einen zweiten PC zusätzlich die Agent-Anwendung.
- Für die vom Buildskript erzeugten portablen Windows-x64-Ausgaben ist keine gesonderte .NET-Installation auf dem Zielrechner erforderlich.
- Zum Selbstbauen wird das .NET 8 SDK benötigt. Siehe [Entwicklung und Quellen](Entwicklung-und-Quellen).

Prüfe im [Releases-Bereich](https://github.com/nikdwo/DisplayPad-Software/releases), ob passende Binärdateien angeboten werden. Ein Quellcode-ZIP allein enthält keine fertig installierte Anwendung. Dieses Wiki setzt keine bestimmten Download-Dateinamen oder einen Installer voraus.

## 1. Host starten und Base Camp berücksichtigen

1. Lege `DisplayPad.Host.exe` in einen dauerhaften Ordner und schließe das DisplayPad an.
2. Starte den Host.
3. Prüfe unter **Dienste** den Base-Camp-Status. Falls Base Camp das Gerät ebenfalls beansprucht, verwende **„Base Camp deaktivieren“**. Die Funktion benötigt Administratorrechte, stoppt `BaseCampService` und setzt dessen Starttyp auf „Deaktiviert“.
4. Falls das Pad zusätzlich alte Makros ausführt, kann unter **Einstellungen → Alte Belegung löschen…** die gespeicherte Gerätebelegung zurückgesetzt werden.

**Achtung beim Zurücksetzen:** „Alte Belegung löschen…“ entfernt die bisherigen Belegungen und Tastenbilder aus dem Gerät dauerhaft. Sichere benötigte alte Einstellungen vorher mit dem dafür verwendeten Werkzeug. Das ist kein notwendiger Schritt für jedes neu eingerichtete Pad.

Das bloße Schließen des Base-Camp-Fensters reicht bei laufendem Dienst möglicherweise nicht aus. **„Base Camp aktivieren“** setzt den Dienst wieder auf automatischen Start und startet ihn; es stellt keine zuvor gelöschten Gerätebelegungen wieder her.

## 2. Eine erste lokale Taste einrichten

1. Öffne **Tastenbelegung** und wähle eine Taste im Raster.
2. Trage beispielsweise **„Play/Pause“** als Beschriftung ein.
3. Wähle **Multimedia → Wiedergabe/Pause**.
4. Setze **„Ausführen auf“ auf „Hauptrechner (dieser PC)“**. In Alpha 2 ist zunächst der Zweitrechner voreingestellt.
5. Starte auf diesem PC einen Mediaplayer und probiere **„Aktion jetzt testen“**. Windows und der Player bestimmen, welcher Player den Medienhotkey verarbeitet.
6. Klicke **„Speichern“**, danach **„Auf Gerät übertragen“**.
7. Warte auf die erfolgreiche Übertragung und drücke die Taste am Pad.

„Aktion jetzt testen“ führt die Aktion wirklich aus. Wähle für den Einstieg deshalb eine leicht überprüfbare Aktion, keinen Löschbefehl oder Streamstart.

## 3. Betrieb im Hintergrund

Das **X** am Host-Fenster blendet die Anwendung in den Infobereich neben der Windows-Uhr aus. Sie läuft weiter und verarbeitet Tastendrücke. Über das Tray-Menü kannst du das Fenster wieder anzeigen oder die Anwendung mit **Beenden** tatsächlich schließen.

Unter **Einstellungen** lässt sich der Host-Autostart aktivieren. Der Eintrag verweist auf die aktuelle EXE-Datei; verschiebe diese danach nicht ohne den Autostart entsprechend neu einzurichten. Sprache und helles/dunkles Design sind ebenfalls dort wählbar.

## 4. Optional erweitern

- [Remote-Agent einrichten](Remote-Agent-einrichten): zweiter Windows-PC.
- [OBS und NVIDIA](OBS-und-NVIDIA): direkte OBS-Befehle und Overlay-Aktionen.
- [Profile, Seiten und Ordner](Profile-Seiten-und-Ordner): weitere Belegungen organisieren.
- [Fehlerbehebung](Fehlerbehebung): Gerät nicht erkannt, versetzte Bilder oder falsche Tastenreaktion.
