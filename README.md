# Oryven Updates

Öffentlicher Updatekanal für den privaten Windows-11-Browser Oryven. Updates und Versionshinweise funktionieren ohne GitHub-Konto; Quellcode und Meldearchiv bleiben privat.

Dokumentationsstand: 11. Dezember 2026 · Aktuell veröffentlicht: **Oryven 1.0.98** vom 11. Dezember 2026.

## Oryven 1.0.98 aktualisieren

Voraussetzung ist eine bereits auf das native EXE-System umgestellte Installation **ab 1.0.85**, Windows 11 x64 und die vorhandene Microsoft WebView2 Evergreen Runtime. Seit **1.0.86** laufen reguläre Aktualisierungen ausschließlich über die interne Oryven-Updatefunktion:

1. In Oryven **Einstellungen → Über Oryven → Nach Updates suchen** öffnen.
2. Versionshinweise lesen und das Update herunterladen.
3. **Installieren und neu starten** oder die Installation beim Beenden wählen. Danach zeigt Oryven **1.0.98** an.

**Beim Übergang von 1.0.97 oder älter noch Website-Apps manuell schließen.** Die neue automatische Schließfunktion steht erst im aktualisierten Browser ab 1.0.98 für dessen folgende Updates zur Verfügung.

Profile, Einstellungen, Lesezeichen, Passwörter, Scripts und Websiteanmeldungen bleiben erhalten. Es gibt keine erneute Einrichtung und keinen zweiten Profilumzug.

[Release 1.0.98 und Changelog](https://github.com/YvesBerlin1990/Oryven-Updates/releases/tag/v1.0.98) · [Versionshinweise im Repository](docs/1.0.98.de.md) · [Updatevertrag](docs/UPDATEKANAL.md)

## Änderungen in 1.0.98

- **Sichtbare Updatesuche:** Während der manuellen Suche zeigen ein animierter Ladebalken und „Suche läuft …“ den laufenden Vorgang. Danach erscheint das Ergebnis mit Uhrzeit und installierter Version. Auch bei einer erneuten Suche ohne neues Update bleibt der Abschluss erkennbar. Fehlgeschlagene Prüfungen werden ausdrücklich gemeldet.
- **Gemeinsam aktualisieren:** „Installieren und neu starten“ schließt weitere Browserfenster und Website-Apps derselben Oryven-Installation geordnet. Erst nach ihrem Prozessende startet das Update; anschließend öffnet sich der Browser mit seinen gespeicherten normalen Tabs. Website-Apps werden nicht automatisch wieder geöffnet.
- **Änderungen sicher behandeln:** Sitzungssicherung und Rückfragen zu ungespeicherten Scriptänderungen bleiben erhalten. Reagiert ein Fenster nicht oder wird sein Schließen abgebrochen, startet die Installation nicht. Das geprüfte Update bleibt für einen erneuten Versuch vorbereitet. Prozesse werden nicht zwangsweise beendet; andere Installationen bleiben geöffnet.

Die native Zahlungs-API `PaymentRequest` bleibt eine Einschränkung der WebView2-Plattform. Die Versionshinweise bestätigen keine allgemeine Unterstützung sämtlicher Händler-Checkouts.

## Release-Dateien

| Datei | Zweck |
|---|---|
| `Oryven-Update.exe` | Reines internes Update einer vorhandenen nativen Installation |
| `Oryven-Setup.exe` | Bytegleicher Updater-Alias für den festen Downloadnamen des Clients 1.0.85 |
| `oryven-release.json` | Version, Downloadnamen, Größe, SHA-256 und Changelog |
| `releases.private.json` | Leerer historischer Feed für alte Velopack-Clients |
| `source-1.0.98.json` | Herkunftsnachweis zu tatsächlichem Quellcommit, Buildkonfiguration und Paketprüfsummen |

**Der aktuelle Download namens Oryven-Setup.exe ist kein Erstinstaller.** Neue Clients verwenden direkt Oryven-Update.exe. Der Updater enthält keinen Einrichtungsassistenten oder WebView2-Bootstrapper. Alte Velopack-Clients bis 1.0.84 erhalten darüber keine nachträgliche automatische Systemumstellung. Frühere originale Releases und Downloads bleiben als historische Stände erhalten.

Paketgröße, SHA-256, Version und eingebettete Dateien werden geprüft. Frühere Programmdateien bleiben bis zum bestätigten Neustart verfügbar. Die EXE ist bewusst unsigniert; HTTPS und Hashprüfung ersetzen keine unabhängige Herausgebersignatur.

## Zugehörige Repositories

| Repository | Aufgabe | Zugriff |
|---|---|---|
| [Oryven](https://github.com/YvesBerlin1990/Oryven) | Quellcode, Tests, Buildwerkzeuge, privates Meldearchiv und maßgebliche Versionshinweise | Privat |
| Oryven-Updates | Updatepakete, öffentlicher Feed, Changelog und Herkunftsnachweise | Öffentlich |

Fehler- und Wunschmeldungen sowie ihr Bearbeitungsstand werden im privaten [Oryven-Meldearchiv](https://github.com/YvesBerlin1990/Oryven/tree/main/project/feedback) gepflegt. Das frühere Feedback-Repository wurde am 1. Dezember 2026 nach vollständiger Übernahme aller Meldungen und seiner Git-Historie gelöscht. Oryven-Updates bleibt der öffentliche Download- und Updatekanal.

Dieses Repository enthält die öffentliche Dokumentation; fertige Dateien liegen als GitHub-Release-Assets vor. Es besitzt kein eigenes Buildsystem. Die integrierte Hilfe und der Meldedialog im Browser sind die Anlaufstellen für Bedienungsfragen und Fehler.

Die App-Nutzungsbedingungen und bestehenden Lizenzhinweise bleiben erhalten. Durch den öffentlichen Downloadkanal wird keine allgemeine Quellcode-Lizenz erteilt.
