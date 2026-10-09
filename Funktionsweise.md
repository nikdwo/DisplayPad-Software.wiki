# Funktionsweise

## Vom Tastendruck zur Aktion

```mermaid
flowchart TD
    Pad[DisplayPad: Tastendruck] -->|USB / MOUNTAIN SDK| Host[DisplayPad Host]
    Host --> Zuordnung[Aktuelle Seite oder Ordner: Taste zuordnen]
    Zuordnung --> Lokal[Hotkey / Multimedia / Programm / Befehl lokal]
    Zuordnung -->|HTTPS + Token, Port 5599| Agent[Agent auf dem Zweitrechner]
    Zuordnung -->|WebSocket, Port 4455| OBS[Konfiguriertes OBS]
    Zuordnung --> NVIDIA[NVIDIA-Hotkey auf dem Host-PC]
    Zuordnung --> Navigation[Seite oder Ordner wechseln]
    Navigation --> Bilder[Tastenbilder rendern und per USB übertragen]
    Bilder --> Pad
```

Der Host empfängt den Tastencode vom SDK, ordnet ihn einer der zwölf Positionen zu und sucht die Aktion in der aktuellen Ansicht. Die aktuelle Ansicht ist entweder eine Hauptseite oder ein geöffneter Ordner.

Bei Hotkeys, Multimedia, Programmstarts und Befehlen entscheidet das Feld **„Ausführen auf“**, ob die Aktion lokal, auf dem Zweitrechner oder auf beiden ausgeführt wird. „Beiden“ startet zuerst den lokalen und anschließend den entfernten Teil. Das ist keine synchronisierte Ausführung: Einer der beiden Teile kann erfolgreich sein, während der andere fehlschlägt. Die Statusmeldung unterscheidet die Ergebnisse.

OBS, NVIDIA und Navigation haben eigene Wege: OBS verwendet die konfigurierte WebSocket-Verbindung, NVIDIA läuft auf dem Host-PC, Seiten und Ordner werden im Host gewechselt. Für diese Aktionen bestimmt die gewöhnliche Local/Remote-Auswahl nicht das Ziel.

## Was wird auf dem Pad gespeichert?

Der Host setzt ein Tastenbild aus dem gewählten Bild und der Beschriftung zusammen. Der Renderer erzeugt dafür PNGs mit 128 × 128 Pixeln; das SDK übernimmt die Übergabe an das Gerät. Beim Übertragen werden alle zwölf Positionen aktualisiert, ungestaltete leere Tasten erscheinen schwarz.

Die Aktionen dieser Anwendung bleiben in der Host-Konfiguration und werden durch den laufenden Host ausgeführt. Die Bildübertragung installiert keine eigenständig laufende Kopie der Host-Software auf dem Pad.

Bereits von Base Camp gespeicherte Gerätebelegungen können dagegen im Flash-Speicher des Pads liegen und unabhängig vom Base-Camp-Fenster aktiv bleiben. Deshalb übernimmt der Host standardmäßig beim Verbinden die Softwarekontrolle mit `APEnable`; zusätzlich gibt es die gezielte Funktion zum Löschen alter Gerätebelegungen.

## Warum sind Tasten während einer Übertragung gesperrt?

Angezeigtes Bild und tatsächlich ausgeführte Aktion sollen zusammenpassen. Während der Übertragung sind Bearbeitung und Navigation gesperrt. Bei einem fehlgeschlagenen Seiten- oder Profilwechsel kann die neue Auswahl bereits im Editor stehen, während das Pad noch keine bestätigte neue Ansicht hat. Dann bleiben Pad-Aktionen bis zu einer erfolgreichen Übertragung gesperrt.

Ein Ordnerwechsel mit angeschlossenem Gerät wird erst nach erfolgreicher Bildübertragung übernommen. Ohne Pad kannst du direkt durch Ordner navigieren; nach dem Wiederverbinden muss die aktuelle Ansicht übertragen werden, bevor Pad-Aktionen freigegeben werden.

## Welche Verbindungen bestehen?

| Verbindung | Technik | Zweck |
|---|---|---|
| Host ↔ DisplayPad | USB und offizielles MOUNTAIN SDK | Tastendrücke, Gerätesteuerung, Bilder |
| Host → Agent | HTTPS, standardmäßig TCP 5599 | Authentifizierte Remote-Aktionen |
| Host → OBS | WebSocket v5, standardmäßig TCP 4455 | Direkte OBS-Steuerung |
| Host → NVIDIA-Overlay | Lokale Konfigurationsdatei und simulierte Hotkeys | Overlay-Funktionen |

Der Agent-Zugriff ist mit Token und geprüftem Zertifikatfingerabdruck abgesichert. Die OBS-Verbindung verwendet in diesem Stand `ws://` und teilt diese HTTPS-Absicherung nicht. Betreibe beide Netzwerkdienste nur in einer passenden vertrauenswürdigen Umgebung.

Weiter: [Bedienung und Tastenaktionen](Bedienung-und-Tastenaktionen) · [Remote-Agent einrichten](Remote-Agent-einrichten)
