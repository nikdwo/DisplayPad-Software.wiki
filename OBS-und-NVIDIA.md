# OBS und NVIDIA

## OBS verbinden

Der Host steuert OBS direkt über **obs-websocket v5**. Voraussetzung ist OBS 28 oder neuer mit aktiviertem WebSocket-Server. Der DisplayPad-Agent wird dafür nicht benötigt, auch wenn OBS auf einem anderen PC läuft.

1. Aktiviere in OBS unter **Werkzeuge → WebSocket-Servereinstellungen** den Server.
2. Übernimm den dort eingestellten Port und gegebenenfalls das Passwort. Der Standardport ist **4455**.
3. Öffne im DisplayPad-Host **Dienste → OBS-Einstellungen**.
4. Verwende für lokales OBS `127.0.0.1`, für entferntes OBS dessen erreichbare Rechneradresse.
5. Teste die Verbindung und speichere die Einstellungen.
6. Wähle bei einer Taste **OBS steuern** und den gewünschten Befehl.

Die Verbindung verwendet in Alpha 2 `ws://`, kein TLS. Ein OBS-Passwort ist sinnvoll, ersetzt aber keine Transportverschlüsselung. Gib die Verbindung nur in einer vertrauenswürdigen Umgebung frei.

## Verfügbare OBS-Aktionen

| Bereich | Funktionen | Benötigte Angaben/Voraussetzungen |
|---|---|---|
| Szenen | Programmszene wechseln | Exakter Szenenname |
| Streaming | Starten, stoppen, umschalten | OBS-Streaming muss eingerichtet sein |
| Aufnahme | Starten, stoppen, umschalten | OBS-Aufnahmeeinstellungen |
| Aufnahmepause | Pausieren, fortsetzen, Pause umschalten | OBS muss die jeweilige Aktion im aktuellen Zustand unterstützen |
| Audio | Stummschaltung einer Quelle umschalten | Name des Audioeingangs |
| Replay Buffer | Starten, stoppen, umschalten, speichern | Puffer in OBS eingerichtet; zum Speichern muss er laufen |
| Virtuelle Kamera | Starten, stoppen, umschalten | Entsprechende OBS-Funktion verfügbar |
| Studio-Modus | Vorschauszene setzen, Übergang auslösen | Studio-Modus und Szenen passend eingerichtet |
| OBS-Hotkey | Hotkey anhand seines Namens auslösen | Interner OBS-Hotkey-Name, keine Tastenkombination |
| Quellen | Quelle einer Szene ein-/ausblenden | Szenenname und Quellenname |
| Filter | Quellenfilter ein-/ausschalten | Quellenname und Filtername |

Bei bestehender Verbindung lädt der Host Szenen- und Eingangsnamen in die Auswahl. Freitext ist ebenfalls möglich. Benenne Szenen, Quellen oder Filter in OBS um, musst du betroffene Belegungen anpassen.

Beispiel: Eine Taste „Mikrofon“ erhält **OBS steuern → Stummschaltung umschalten** und den tatsächlichen Namen des Mikrofoneingangs. „Aktion jetzt testen“ verändert den Zustand sofort. Für eindeutig gewünschte Zustände eignen sich Start/Stop-Befehle oft besser als Umschalten.

## NVIDIA-Overlay

Die Aktion **NVIDIA Overlay** sendet auf dem Host-PC die Hotkeys, die in der NVIDIA App eingerichtet sind. Beispiele sind Instant Replay speichern, Aufnahme umschalten, Screenshot und Mikrofon stummschalten.

1. Aktiviere das Overlay in der NVIDIA App.
2. Stelle sicher, dass die gewünschte Funktion dort einen Hotkey besitzt.
3. Wähle an der DisplayPad-Taste **NVIDIA Overlay** und die Funktion.
4. Teste sie auf dem Host-PC und speichere die Belegung.

Der Host liest bei **jeder Ausführung** die Belegung aus:

```text
%LocalAppData%\NVIDIA Corporation\NVIDIA Overlay\ShareSettings.json
```

Änderungen an den NVIDIA-Hotkeys wirken dadurch ohne Neustart des Hosts. Fehlen die Datei oder die Belegung, meldet die Anwendung das. Die Integration hängt von diesem Dateiformat ab; eine NVIDIA-Änderung kann deshalb eine Anpassung der Integration erforderlich machen.

Diese Aktion steuert das NVIDIA-Overlay **auf dem Host-PC**. Eine Auswahl des Zweitrechners macht daraus keine Remote-NVIDIA-Integration.
