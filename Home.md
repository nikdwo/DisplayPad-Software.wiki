# DisplayPad Remote – Benutzerhandbuch

DisplayPad Remote macht das **MOUNTAIN DisplayPad** zur Steuerzentrale für einen oder zwei Windows-Rechner. Die zwölf Displaytasten können Hotkeys senden, Medien steuern, Programme und Befehle starten, OBS bedienen oder weitere Seiten und Ordner öffnen.

**Dokumentierter Stand: 0.1.0-alpha.2**, Quellcode-Commit [`dfd78bc`](https://github.com/nikdwo/DisplayPad-Software/tree/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45). Stand der Anleitung: 9. Oktober 2026. Die Software ist eine Alpha-Version. Diese Anleitung beschreibt den veröffentlichten Quellcodestand; sie ist kein Nachweis eines Hardwaretests.

## Schnell zum Ziel

| Ich möchte … | Anleitung |
|---|---|
| das Pad erstmals benutzen | [Installation und erster Start](Installation-und-erster-Start) |
| verstehen, was beim Tastendruck passiert | [Funktionsweise](Funktionsweise) |
| Tasten und Bilder bearbeiten | [Bedienung und Tastenaktionen](Bedienung-und-Tastenaktionen) |
| mehr als zwölf Aktionen organisieren | [Profile, Seiten und Ordner](Profile-Seiten-und-Ordner) |
| einen zweiten PC steuern | [Remote-Agent einrichten](Remote-Agent-einrichten) |
| OBS oder das NVIDIA-Overlay bedienen | [OBS und NVIDIA](OBS-und-NVIDIA) |
| Belegungen sichern oder umziehen | [Konfiguration und Datensicherung](Konfiguration-und-Datensicherung) |
| ein Problem lösen | [Fehlerbehebung](Fehlerbehebung) |
| die Software selbst bauen | [Entwicklung und Quellen](Entwicklung-und-Quellen) |

## Welche Komponenten brauche ich?

| Komponente | Aufgabe | Wann erforderlich? |
|---|---|---|
| DisplayPad + `DisplayPad.Host.exe` | USB-Gerät bedienen, Tasten gestalten und Aktionen verteilen | Für den Betrieb des Pads |
| `DisplayPad.Agent.exe` | Aktionen auf dem zweiten Windows-Rechner ausführen | Nur für Remote-Hotkeys, Remote-Multimedia, Remote-Befehle und Remote-Programmstarts |
| OBS mit WebSocket-Server | OBS-Befehle empfangen | Nur für OBS-Aktionen; Verbindung direkt vom Host |
| NVIDIA App mit aktiviertem Overlay | NVIDIA-Funktionen über deren Hotkeys ausführen | Nur für NVIDIA-Aktionen auf dem Host-PC |

**Für einen einzelnen PC ist kein Agent nötig.** Wähle bei gewöhnlichen Aktionen ausdrücklich „Hauptrechner (dieser PC)“ als Ziel. In dieser Version ist bei neuen Tasten zunächst der Zweitrechner voreingestellt.

## Drei wichtige Grundregeln

1. **Der Host muss laufen.** Die Softwareaktionen werden vom Host ausgelöst. Das Schließen seines Fensters mit **X** blendet ihn in den Infobereich aus; richtig beendet wird er über das Tray-Menü.
2. **Speichern und Übertragen erfüllen unterschiedliche Aufgaben.** „Speichern“ sichert die Konfiguration auf dem PC. „Auf Gerät übertragen“ aktualisiert die zwölf Tastenbilder der aktuellen Ansicht.
3. **Alte Base-Camp-Belegungen können stören.** Der Base-Camp-Dienst und die im Pad gespeicherten Makros sind getrennte Themen. Die [Einrichtung](Installation-und-erster-Start) erklärt beides.

## Versionsgrenze

Die Alpha 2 enthält noch **keine Liste installierter Programme und keine automatische Übernahme ihrer Symbole**. Programme werden per Dateiauswahl oder Pfad eingetragen; Tastenbilder wählst du selbst. Lokale Entwicklungserweiterungen sind nicht Bestandteil dieses Handbuchstands.
