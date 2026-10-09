# Entwicklung und Quellen

## Dokumentationsgrundlage

Dieses Wiki beschreibt **0.1.0-alpha.2** anhand des veröffentlichten Commits [`dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45`](https://github.com/nikdwo/DisplayPad-Software/tree/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45). Verhaltensbeschreibungen wurden mit README, Oberfläche und Implementierung dieses Stands abgeglichen. Die Dokumentation behauptet keine in ihrem Rahmen neu durchgeführten Hardware-, Netzwerk- oder Release-Tests.

| Bereich | Quellcode |
|---|---|
| Tastendruck, Ziele, Profile und Seiten | [MainViewModel](https://github.com/nikdwo/DisplayPad-Software/blob/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45/src/DisplayPad.Host/ViewModels/MainViewModel.cs) |
| Navigation und bestätigte Geräteansicht | [PageNavigation](https://github.com/nikdwo/DisplayPad-Software/blob/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45/src/DisplayPad.Host/Services/PageNavigation.cs) |
| Bildübertragung | [DeviceUploadCoordinator](https://github.com/nikdwo/DisplayPad-Software/blob/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45/src/DisplayPad.Host/Services/DeviceUploadCoordinator.cs) |
| Host → Agent und Zertifikatprüfung | [ActionDispatcher](https://github.com/nikdwo/DisplayPad-Software/blob/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45/src/DisplayPad.Host/Services/ActionDispatcher.cs) |
| Agent-Endpunkte | [Program.cs](https://github.com/nikdwo/DisplayPad-Software/blob/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45/src/DisplayPad.Agent/Program.cs) |
| Konfiguration, Sicherung und DPAPI | [ConfigStore](https://github.com/nikdwo/DisplayPad-Software/blob/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45/src/DisplayPad.Shared/Models/ConfigStore.cs) |
| Programmstarts | [ProgramExecutor](https://github.com/nikdwo/DisplayPad-Software/blob/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45/src/DisplayPad.Shared/Execution/ProgramExecutor.cs) |
| OBS | [ObsService](https://github.com/nikdwo/DisplayPad-Software/blob/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45/src/DisplayPad.Host/Services/ObsService.cs) |
| NVIDIA | [NvidiaOverlayService](https://github.com/nikdwo/DisplayPad-Software/blob/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45/src/DisplayPad.Host/Services/NvidiaOverlayService.cs) |

## Projektaufbau

- **DisplayPad.Host:** WPF-Oberfläche, Geräteanbindung und Aktionsverteilung.
- **DisplayPad.Agent:** Tray-Anwendung und HTTPS-Endpunkte für Remote-Ausführung.
- **DisplayPad.Shared:** Gemeinsame Modelle, Nachrichten, Konfiguration und Aktionsausführung.
- **tests:** Getrennte Testprojekte für Shared, Host und Agent.

Die Hardwareanbindung basiert auf dem [offiziellen MOUNTAIN DisplayPad SDK](https://github.com/Mountain-BC/DisplayPad.SDK.Demo).

## Lokal bauen

Auf Windows mit .NET 8 SDK im Repository-Verzeichnis:

```powershell
dotnet restore DisplayPadRemote.sln
dotnet build DisplayPadRemote.sln -c Release --no-restore
dotnet test DisplayPadRemote.sln -c Release --no-build
```

Das sind Befehle zur eigenen Prüfung, keine Aussage, dass sie für diese Wiki-Erstellung erneut ausgeführt wurden.

Für portable Windows-x64-Einzeldateien enthält das Repository `build.bat`. Es erzeugt self-contained Ausgaben für Host und Agent unter `build` und **löscht vorher den bisherigen Inhalt dieses Buildordners**.

Das Skript versucht standardmäßig mit einem lokal konfigurierten Zertifikat zu signieren. Auf einem anderen Entwicklungsrechner ist dieses Zertifikat normalerweise nicht vorhanden. Für einen bewusst unsignierten lokalen Build unterstützt das Skript:

```powershell
$env:SKIP_SIGNING = '1'
.\build.bat
Remove-Item Env:SKIP_SIGNING
```

Die Ergebnisse sind `build\DisplayPad.Host.exe` und `build\DisplayPad.Agent.exe`. Eine erzeugte Signatur und das Vertrauen des Zielsystems sind getrennte Dinge; der Build allein bestätigt keine problemlose Ausführung unter dessen Windows-Sicherheitsrichtlinien.

## Prüfumfang und Releases

Die [Release-Checkliste](https://github.com/nikdwo/DisplayPad-Software/blob/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45/docs/RELEASE_CHECKLIST.md) beschreibt automatisierte Prüfungen sowie manuelle Prüfungen für Windows-VM, DisplayPad, USB-Hub, Base Camp, OBS und Remote-Verbindung. Bestehende Tests ersetzen diese Hardwarematrix nicht.

Produktversionen werden zentral in `src/Directory.Build.props` geführt. Der dokumentierte Workflow entwickelt auf `testing`, veröffentlicht einen versionierten Stand auf `main`, taggt ihn mit `v<Version>` und führt `testing` anschließend per Fast-Forward nach. Die Konfigurationsversion ist davon unabhängig.

Die [Lizenz](https://github.com/nikdwo/DisplayPad-Software/blob/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45/LICENSE) und der [Backlog](https://github.com/nikdwo/DisplayPad-Software/blob/dfd78bcc2f632b5ab3d4ad5c62996262aa7bbd45/docs/BACKLOG.md) stehen im Hauptrepository. Backlog-Einträge sind keine bereits verfügbaren Funktionen.
