# Bedienung und Tastenaktionen

## Orientierung in der Oberfläche

| Bereich | Inhalt |
|---|---|
| Tastenbelegung | Seiten, zwölf Tasten der aktuellen Ansicht und Tasteneditor |
| Profile | Profile verwalten, kopieren und importieren/exportieren |
| Dienste | Remote-Agent, OBS und Base Camp |
| Einstellungen | Gerätezuordnung, alte Belegung löschen, Autostart, Sprache und Design |
| Fußleiste | Speichern, Auf Gerät übertragen und Statusmeldungen |

Wähle eine Taste mit einem kurzen Klick. Der Editor bearbeitet ihre Beschriftung, ihr Bild, ihre Schriftgestaltung und ihre Aktion. Bilder werden über einen Dateipfad referenziert: Verschiebe oder lösche die Originaldatei nicht, wenn du sie weiter verwenden möchtest.

## Aktionen im Überblick

| Aktion | Wirkung | Ausführungsort |
|---|---|---|
| Keine Aktion | Keine Aktion auslösen | — |
| Hotkey senden | Tastenkombination an Windows senden | Hauptrechner, Zweitrechner oder beide |
| Multimedia | Medienhotkey senden | Hauptrechner, Zweitrechner oder beide |
| Programm ausführen | EXE oder Windows-Verknüpfung starten | Hauptrechner, Zweitrechner oder beide |
| Befehl | Befehlszeile über `cmd.exe /c` starten | Hauptrechner, Zweitrechner oder beide |
| Seite wechseln | Nächste, vorherige oder bestimmte Hauptseite öffnen | Aktives Profil im Host |
| Ordner | Unterbelegung öffnen | Aktuelle Ansicht im Host |
| OBS steuern | OBS-WebSocket-Befehl ausführen | In den OBS-Einstellungen gewählter Rechner |
| NVIDIA Overlay | Aktuell konfigurierte NVIDIA-Tastenkombination senden | Hauptrechner |

## Hotkeys

Klicke ins Hotkey-Feld und drücke die Kombination, zum Beispiel `Ctrl+Alt+F1`. Mediennamen wie `MediaPlayPause` oder `VolumeUp` lassen sich auch manuell eingeben.

Der Host beziehungsweise Agent simuliert Tastatureingaben. Es wird damit kein bestimmtes Programmfenster adressiert. Die aktive Anwendung und registrierte globale Hotkeys bestimmen, wer die Eingabe verarbeitet. Ein UAC-Dialog oder Sperrbildschirm lässt sich so nicht bedienen.

## Multimedia

Die Auswahl umfasst Wiedergabe/Pause, Stopp, nächsten/vorherigen Titel, Lauter, Leiser und Stummschaltung ein/aus. Neue Multimedia-Belegungen verwenden zunächst Wiedergabe/Pause.

Intern sind das normale Medienhotkeys. Ein bestehender reiner Medienhotkey wird beim Laden als Multimedia dargestellt. `Ctrl+MediaNext` bleibt dagegen ein normaler Hotkey. Playerauswahl, Spulen, Shuffle und Wiederholung sind nicht enthalten.

## Programm ausführen

1. Wähle **Programm ausführen**.
2. Wähle mit **Durchsuchen** eine `.exe` oder `.lnk` oder trage einen absoluten Pfad ein.
3. Bei einer EXE kannst du Startparameter und ein Arbeitsverzeichnis ergänzen. Ohne Arbeitsverzeichnis wird der Programmordner verwendet.
4. Wähle den Zielrechner und teste den Start.

Beispiel für einen lokalen Test:

| Feld | Beispiel |
|---|---|
| Programmpfad | `C:\Windows\System32\notepad.exe` |
| Startparameter | leer |
| Arbeitsverzeichnis | leer |
| Ausführen auf | Hauptrechner (dieser PC) |

Der Beispielpfad setzt Windows im üblichen Ordner `C:\Windows` voraus. Pfad und Arbeitsverzeichnis müssen auf dem ausführenden Rechner existieren. **Durchsuchen zeigt Dateien des Host-PCs**, nicht die des Zweitrechners. Bei „Beiden“ muss der eingetragene Pfad auf beiden PCs funktionieren.

Bei einer `.lnk` verwendet Windows die in der Verknüpfung hinterlegten Parameter und das Arbeitsverzeichnis. Dafür gelten nicht die zusätzlichen EXE-Felder. Die Anwendung bietet keinen gesonderten „Als Administrator“-Schalter.

Für Remote-Programmstarts müssen Host **und** Agent diese Funktion unterstützen. Vor dem Start fragt der Host die Fähigkeit des Agenten ab und meldet bei älteren Agenten einen Updatebedarf.

## Befehle und Skripte

**Befehl** startet eine Befehlszeile über `cmd.exe /c`. Verwende diese Aktion für Shell-Befehle oder Skriptaufrufe; für eine einfache EXE ist **Programm ausführen** meist übersichtlicher.

Beispiel für einen Programmstart über die Shell:

```bat
start "" "C:\Program Files\obs-studio\bin\64bit\obs64.exe"
```

Der Pfad ist ein Beispiel und muss zum Zielrechner passen. Die leeren Anführungszeichen sind bei `start` der Fenstertitel vor dem in Anführungszeichen gesetzten Pfad.

Der Befehl läuft mit den Rechten des Host- bzw. Agent-Prozesses. Die Anwendung wartet nicht auf sein Ende und wertet keinen abschließenden Skript-Exitcode aus. Eine erfolgreiche Startmeldung bedeutet deshalb nicht, dass das Skript seine gesamte Aufgabe erfolgreich beendet hat.

## Tasten verschieben

Ziehe eine Taste mit gedrückter linker Maustaste auf eine andere Rasterposition. Aktion, Beschriftung, Bild und gegebenenfalls Ordnerinhalt ziehen gemeinsam um. Ist das Ziel belegt, tauschen die beiden Belegungen ihre Plätze.

Escape oder Loslassen außerhalb des Rasters bricht den Vorgang ab. In Ordnern ist die zwölfte Taste als „Zurück“ reserviert. Während einer Übertragung oder Gerätezuordnung ist Verschieben gesperrt.

Anschließend **Speichern** und **Auf Gerät übertragen**. Weitere Organisation: [Profile, Seiten und Ordner](Profile-Seiten-und-Ordner).
