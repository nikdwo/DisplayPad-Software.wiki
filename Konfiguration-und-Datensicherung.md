# Konfiguration und Datensicherung

## Welche Daten liegen wo?

Die Pfade beziehen sich jeweils auf den Windows-Benutzer, unter dem die betreffende Anwendung läuft.

| Pfad | Inhalt |
|---|---|
| `%AppData%\DisplayPadRemote\config.json` | Host-Einstellungen, Profile, Seiten und Tasten |
| `%AppData%\DisplayPadRemote\config.json.bak` | Vorherige Host-Konfiguration nach einem ersetzenden Speichervorgang |
| `%AppData%\DisplayPadRemote\rendered` | Erzeugte Tastenbilder für die Geräteübertragung |
| Eigene Bildpfade | Originaldateien der ausgewählten Tastenbilder |
| `%LocalAppData%\DisplayPadRemote\Agent\agent.json` | Agent-Konfiguration und geschützte Geheimnisse |
| `%LocalAppData%\DisplayPadRemote\Agent\agent.pfx` | HTTPS-Zertifikat des Agents mit privatem Schlüssel |
| `%LocalAppData%\DisplayPadRemote\Agent\agent.log` | Agent-Protokoll; ältere Dateien werden rotiert |

## Speichern, Exportieren und Übertragen

- **Speichern** schreibt die gesamte Host-Konfiguration auf die Festplatte.
- **Profil exportieren** schreibt das gewählte Profil mit seinen Seiten als JSON.
- **Seite exportieren** schreibt die gewählte Seite als JSON.
- **Auf Gerät übertragen** erzeugt und überträgt die Bilder der aktuellen Ansicht. Es ersetzt kein Backup.

Profil- und Seitenexporte enthalten **keine eingebetteten Bilddateien und keine vollständigen globalen Remote-/OBS-Einstellungen**. Sie enthalten aber die Aktionsdaten, beispielsweise Befehle und Programmpfade. Prüfe Exporte vor dem Weitergeben, besonders wenn du selbst Zugangsdaten in einen Befehl eingetragen hast.

## Empfohlene Sicherung

1. Speichere deine aktuellen Änderungen im Host.
2. Beende den Host über das Tray-Menü. Sichere bei Bedarf auch Agent-Daten bei beendetem Agent.
3. Kopiere den Host-Konfigurationsordner und alle verwendeten Originalbilder an einen geschützten Sicherungsort.
4. Exportiere wichtige Profile zusätzlich, wenn du sie später einzeln importieren möchtest.
5. Sichere bei Änderungen am Agent dessen Konfiguration und Zertifikat zusammen.

Die automatisch angelegte `.bak` ist nur eine vorherige Fassung und wird beim nächsten ersetzenden Speichern erneuert. Sie ersetzt kein unabhängiges Backup.

## Schutz von Token und Passwort

Der Host speichert Agent-Token und OBS-Passwort mit Windows **DPAPI für den aktuellen Benutzer** geschützt. Auch der Agent schützt sein Token und sein Zertifikatkennwort auf diese Weise.

Eine Kopie von `config.json` oder `agent.json` allein ist deshalb kein verlässlich portabler Zugangsdatenexport für einen anderen PC oder Windows-Benutzer. Für einen Umzug ist der übersichtlichere Weg:

1. Profile/Seiten exportieren und am neuen Host importieren.
2. Originalbilder mitnehmen und ihre Pfade anpassen.
3. Remote-Verbindungsdaten und OBS-Zugangsdaten auf dem neuen Host erneut einrichten.
4. Bei einem neu eingerichteten Agent dessen neue Verbindungsdaten direkt prüfen und im Host übernehmen.

## Beschädigte Konfiguration

Der Host schreibt zunächst eine temporäre Datei und ersetzt dann die Hauptdatei atomar. Wenn eine vorhandene Hauptdatei nicht gelesen oder validiert werden kann, versucht er die `.bak` und zeigt eine Warnung bei erfolgreichem Laden der Sicherung. Ist auch diese ungültig oder keine brauchbare Sicherung vorhanden, erfolgt ein sichtbarer Startfehler.

**Vor einer manuellen Reparatur beide Dateien sichern.** Ersetze bei beendetem Host die Hauptdatei nur durch eine bekannte gültige Sicherung. Eine Warnung, dass eine Sicherung geladen wurde, bedeutet nicht, dass du bereits wieder mehrere unabhängige gültige Sicherungen besitzt.

Beim Agent führt eine beschädigte Konfiguration zu einem Startfehler; er erzeugt dabei bewusst kein stillschweigend neues Token. Lösche Agent-Konfiguration und Zertifikat daher nicht als ersten Reparaturversuch.

## Versionen und manuelle Änderungen

Alpha 2 verwendet Host-Konfigurationsversion **3**. Ältere unterstützte Strukturen werden beim Laden angepasst. Programmstarts sind eine eigene Aktion `LaunchProgram`; vorhandene Shell-Befehle werden nicht automatisch umgewandelt. Sichere die Konfiguration vor einem Rückwechsel zu älteren Anwendungen, die neue Aktionswerte möglicherweise nicht lesen können.

Manuelle Änderungen nur bei beendetem Host und nach einer Sicherung vornehmen. Für die Gerätezuordnung sind insbesondere relevant:

| Feld | Bedeutung |
|---|---|
| `KeyMatrixMap` | Arrayposition = Tastenindex, Wert = dazugehöriger SDK-Tastencode |
| `UploadButtonIndexBase` | Indexbasis der Bildübertragung, 0 oder 1 |
| `AutoApEnable` | Automatische Softwarekontrolle beim Verbinden; standardmäßig `true` |

Nutze zuerst die Gerätezuordnung in der Oberfläche. Hinweise zu abweichenden Tasten oder Bildern stehen unter [Fehlerbehebung](Fehlerbehebung).
