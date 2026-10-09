# Profile, Seiten und Ordner

Ein **Profil** enthält mehrere **Seiten**. Jede Hauptseite besitzt zwölf frei belegbare Tasten. Eine Taste kann wiederum einen **Ordner** öffnen. Ordner besitzen elf frei belegbare Tasten und eine feste Zurücktaste unten rechts.

```text
Profil „Streaming“
├── Seite „Live“                 12 freie Tasten
│   ├── Taste „Szene wechseln“
│   └── Ordner „Audio“          11 freie Tasten + Zurück
│       └── Unterordner         11 freie Tasten + Zurück
└── Seite „Programme“           12 freie Tasten
```

## Profile verwenden

Unter **Profile** kannst du Profile anlegen, umbenennen, kopieren, löschen sowie importieren und exportieren. Das aktive Profil lässt sich auch oben rechts wechseln. Das letzte vorhandene Profil kann nicht gelöscht werden.

Ein Profilwechsel öffnet dessen erste Seite. Unterschiedliche Profile eignen sich beispielsweise für Streaming, Büroarbeit und Spiele. Sie haben eigene Belegungen, teilen sich aber die globalen Remote- und OBS-Einstellungen der Host-Konfiguration.

## Seiten verwenden

Unter **Tastenbelegung** steht die Seitenliste neben dem Raster. Dort lassen sich Seiten hinzufügen, umbenennen, entfernen und importieren/exportieren. Eine Seite kann in ein anderes Profil kopiert werden. Die letzte Seite eines Profils bleibt erhalten.

Eine Taste mit **Seite wechseln** kann:

- die nächste Seite öffnen;
- die vorherige Seite öffnen;
- eine bestimmte Seitennummer öffnen.

Nächste und vorherige Seite laufen im Kreis: Auf die letzte folgt die erste und vor der ersten liegt die letzte. Direkte Ziele sind Seitennummern ab **1** innerhalb des aktuellen Profils. Nach dem Entfernen von Seiten solltest du solche Ziele prüfen.

Die Bilder der neuen Hauptseite werden automatisch übertragen. Ein Seitenwechsel verlässt einen geöffneten Ordner.

## Ordner bearbeiten

1. Wähle für eine Taste die Aktion **Ordner**.
2. Öffne **„Ordner-Inhalt bearbeiten…“**.
3. Belege die elf verfügbaren Plätze.
4. Kehre mit der Schaltfläche über dem Raster eine Ebene zurück.
5. Speichere und übertrage die gewünschte Ansicht.

Am Pad öffnet ein Druck auf die Ordnertaste denselben Ordner. Die feste Taste unten rechts führt genau eine Ebene zurück. Sie lässt sich nicht mit einer eigenen Aktion überschreiben. Unterordner sind möglich; die Konfigurationsprüfung erlaubt höchstens acht Ordnerebenen.

## Verhalten bei Verbindung und Fehlern

Mit angeschlossenem Pad wird ein Ordnerwechsel erst nach erfolgreicher Bildübertragung übernommen. Scheitert sie, bleiben bisherige Ansicht und Ordnerpfad erhalten. Ohne angeschlossenes Pad kannst du Ordner sofort bearbeiten und wechseln.

Bei einem Seiten- oder Profilwechsel kann die neue Softwareauswahl auch nach einem Uploadfehler bestehen bleiben. Die Pad-Aktionen bleiben dann gesperrt, bis die aktuelle Ansicht erfolgreich übertragen wurde. Damit soll eine Taste nicht eine andere Aktion ausführen, als ihr Bild erwarten lässt.

## Belegungen teilen

Profil- und Seitenexporte enthalten die Belegung als JSON. Ein Import fügt das Profil beziehungsweise die Seite hinzu. **Die referenzierten Bilddateien werden nicht eingebettet.** Kopiere diese separat und passe bei Bedarf die Bildpfade an.

Ein Profil ist kein vollständiges Backup der Host-Einstellungen. Details: [Konfiguration und Datensicherung](Konfiguration-und-Datensicherung).
