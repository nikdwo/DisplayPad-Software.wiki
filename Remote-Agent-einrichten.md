# Remote-Agent einrichten

Der Remote-Agent wird nur auf dem Windows-Rechner benötigt, der Hotkeys, Medienaktionen, Befehle oder Programmstarts vom Host empfangen soll. Er läuft als Anwendung im Infobereich der angemeldeten Sitzung.

## 1. Zweitrechner vorbereiten

1. Starte `DisplayPad.Agent.exe` auf dem Zweitrechner.
2. Beim ersten Start werden Token und selbstsigniertes HTTPS-Zertifikat angelegt.
3. Öffne die Verbindungsdaten im Agent-Fenster oder über das Tray-Menü **„Verbindungsdaten kopieren“**.
4. Notiere Rechneradresse, Port, Token und vollständigen SHA-256-Fingerabdruck für die Einrichtung des Hosts.

Die Daten liegen unter `%LocalAppData%\DisplayPadRemote\Agent`. Der Agent lauscht standardmäßig auf `0.0.0.0:5599`, also auf den IPv4-Schnittstellen dieses Rechners. `0.0.0.0` ist keine Zieladresse für den Host: Dort wird die erreichbare IP oder der Rechnername des Zweitrechners eingetragen.

## 2. Firewall freigeben

Falls die Windows-Firewall eingehende Verbindungen blockiert, kann auf dem **Agent-PC** in einem Terminal mit Administratorrechten diese Regel angelegt werden:

```bat
netsh advfirewall firewall add rule name="DisplayPad Agent" dir=in action=allow protocol=TCP localport=5599 profile=private
```

Die Regel gilt nur im privaten Netzwerkprofil. Verwende sie nur im eigenen vertrauenswürdigen Netzwerk; bei Bedarf lässt sich der Zugriff zusätzlich auf die Host-IP begrenzen. Bei einem geänderten Agent-Port muss die Regel dazu passen. Eine Router-Portweiterleitung ins Internet gehört nicht zu dieser Einrichtung.

## 3. Host verbinden

Öffne auf dem Host-PC **Dienste → Remote-Einstellungen** und trage ein:

| Feld | Inhalt |
|---|---|
| IP/Name | Erreichbare Adresse des Agent-PCs, zum Beispiel `192.168.1.50` |
| Port | Standardmäßig `5599` |
| Token | Vom Agent erzeugtes Token |
| SHA-256-Fingerabdruck | Vollständiger Fingerabdruck des Agent-Zertifikats |

`127.0.0.1` bezeichnet immer den Rechner selbst und eignet sich nicht als Adresse eines anderen PCs. Verwende beim Hostfeld den Rechnernamen oder die IP, nicht eine vollständige URL mit Pfad.

Vergleiche den Fingerabdruck mit den Daten **direkt auf dem Agent-PC**. Erst danach speichern und die Verbindung testen. Der Host akzeptiert nur das passend gepinnte Zertifikat. Ein fehlender oder falscher Fingerabdruck wird nicht durch einen unsicheren HTTP-Fallback umgangen.

Lege danach eine Taste an, wähle **Zweitrechner** und teste eine harmlose Aktion. Für **Beiden** wird zusätzlich die lokale Aktion ausgeführt; die Statuszeile zeigt beide Ergebnisse getrennt.

## Token und Zertifikat

HTTPS verschlüsselt die Verbindung. Der SHA-256-Fingerabdruck bindet sie an das erwartete Agent-Zertifikat. Das Token autorisiert die Anfragen; der Host sendet es im Header `X-Auth-Token`.

**Token rotieren:** Wähle im Agent-Tray **„Token rotieren“** und übernimm das neue Token anschließend im Host. Das alte Token ist sofort ungültig.

**Fingerabdruck unerwartet verändert:** Übernimm ihn nicht blind. Prüfe auf dem Agent-PC, ob das Zertifikat bewusst ersetzt wurde. Tokenrotation und Zertifikatswechsel sind verschiedene Vorgänge.

Wer den Agent erreichen kann und sein Token besitzt, kann in dessen Benutzerkontext Befehle ausführen. Teile deshalb keine ungeschwärzten Verbindungsdaten, Konfigurationen oder Screenshots mit Token.

## Grenzen und Autostart

- Hotkeys wirken in der interaktiven Sitzung. Sie bedienen keinen Sperrbildschirm und keinen UAC-Secure-Desktop.
- Pfade für Programme, Skripte und Arbeitsverzeichnisse beziehen sich auf den Agent-PC.
- Für Programmstarts muss ein entsprechend neuer Agent laufen; bei fehlender Unterstützung erscheint ein Updatehinweis.
- Der Agent erlaubt remote nur `Hotkey`, `Command` und `LaunchProgram`. Multimedia wird als Medienhotkey übertragen.
- OBS-Aktionen brauchen diese Agent-Verbindung nicht. Siehe [OBS und NVIDIA](OBS-und-NVIDIA).

Für Agent-Autostart kannst du eine Verknüpfung zur EXE im über `shell:startup` erreichbaren Autostartordner des gewünschten Windows-Benutzers anlegen.

Bei Problemen: [Fehlerbehebung](Fehlerbehebung).
