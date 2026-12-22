# Oryven für Windows 11

[![Aktuelle Version](https://img.shields.io/github/v/release/YvesBerlin1990/Oryven-Updates?label=Oryven)](https://github.com/YvesBerlin1990/Oryven-Updates/releases/latest) · [Versionshinweise](https://github.com/YvesBerlin1990/Oryven-Updates/releases/latest) · [Ansichten](#einblicke-in-oryven) · [Technische Details](docs/UPDATEKANAL.md)

Oryven trennt Favoriten, Anmeldungen und Scripts nach Profil. Du kannst häufig genutzte Websites als eigene Fenster öffnen und mit Orvonkey anpassen.

![Startseite mit Schnellzugriffen und zuletzt besuchten Seiten](docs/screenshots/1.0.129/startseite.png)

## Oryven aktualisieren

**Für eine vorhandene Oryven-Installation ab 1.0.85** auf Windows 11 x64 mit Microsoft WebView2 Evergreen. Der Download ist ohne GitHub-Konto möglich.

1. Öffne **Einstellungen → Über Oryven → Nach Updates suchen**.
2. Lies die Versionshinweise und starte den Download.
3. Wähle **Installieren und neu starten** oder die Installation beim Beenden. Bis einschließlich 1.0.97 schließt du die Website-Apps vorher selbst.

Du möchtest das Update manuell starten? Lade [Oryven-Aktualisieren.exe](https://github.com/YvesBerlin1990/Oryven-Updates/releases/latest/download/Oryven-Aktualisieren.exe) und schließe vor der Bestätigung alle Oryven-Fenster und Website-Apps. Für eine Erstinstallation eignet sich keine der Dateien in diesem Kanal.

Profile, Einstellungen, Lesezeichen, Passwörter, Scripts und Websiteanmeldungen bleiben beim Update erhalten.

## Einblicke in Oryven

Die Aufnahmen zeigen Oryven 1.0.129 mit Beispieldaten. Klicke auf ein Bild für die volle Größe.

### Verbindung und Websiteberechtigungen

Öffne das Symbol neben der Adresse, um Verschlüsselung, Zertifikat und Zugriffe zu prüfen. „Dieses Mal“ gilt bis zum Neuladen oder Verlassen der Seite. „Immer erlauben“ merkt sich Oryven für die Website im normalen Profil, auch in ihrer Website-App. Damit können weitere Nachrichten ohne erneute Freigabe ankommen. Bei privaten Tabs und fremden eingebetteten Websites endet „Immer“ mit dem Tab.

| Verbindungsdetails | Zugriff erlauben oder blockieren |
| --- | --- |
| ![HTTPS mit Zertifikatsangaben](docs/screenshots/1.0.129/websiteinformationen.png) | ![Vier Antworten für eine Standortanfrage](docs/screenshots/1.0.129/websiteberechtigung.png) |

### Orvonkey 1.1 und Browserfunktionen

Sortiere die Tabelle über die Spaltenköpfe. In den [Scriptdetails](docs/screenshots/1.0.129/orvonkey-details.png) siehst du die betroffenen Websites und die erlaubten Zugriffe. Der Editor bleibt als Reiter geöffnet, während du zur Übersicht oder zu den Einstellungen wechselst.

![Scripttabelle mit Statusfiltern und sortierbaren Spalten](docs/screenshots/1.0.129/orvonkey.png)

| [Favoriten](docs/screenshots/1.0.129/favoriten.png) | [Einstellungen](docs/screenshots/1.0.129/einstellungen.png) |
| --- | --- |
| ![Favoritenleiste und Ordner](docs/screenshots/1.0.129/favoriten.png) | ![Startseite und Profil](docs/screenshots/1.0.129/einstellungen.png) |

[Startseite anpassen](docs/screenshots/1.0.129/anpassen.png) · [Funktionen](docs/screenshots/1.0.129/funktionen.png) · [Hilfe](docs/screenshots/1.0.129/hilfe.png) · [Erweiterungen](docs/screenshots/1.0.129/erweiterungen.png) · [Katalog](docs/screenshots/1.0.129/katalog.png) · [Orvonkey-Menü](docs/screenshots/1.0.129/schnellmenue.png) · [Scripteditor](docs/screenshots/1.0.129/orvonkey-editor.png) · [Script-Einstellungen](docs/screenshots/1.0.129/orvonkey-settings.png)

Die native Zahlungs-API `PaymentRequest` bleibt eine Einschränkung der WebView2-Plattform. Die Versionshinweise bestätigen keine allgemeine Unterstützung sämtlicher Händler-Checkouts.

## Release-Dateien

| Datei | Zweck |
|---|---|
| `Oryven-Update.exe` | Reines internes Update einer vorhandenen nativen Installation |
| `Oryven-Aktualisieren.exe` | Manueller Start für eine bereits vorhandene Installation |
| `Oryven-Delta-<Ausgangsversion>.orydelta` | Datenpaket für eine passende Vorgängerversion mit identischem lokalem Updater |
| `Oryven-Delta-<Ausgangsversion>.exe` | Änderungspaket mit ausführbarem Updater für ältere Clients oder bei geändertem Updater |
| `Oryven-Setup.exe` | Bytegleicher Updater-Alias für den festen Downloadnamen des Clients 1.0.85 |
| `oryven-release.json` | Version, Downloadnamen, Größe, SHA-256 und Changelog |
| `releases.private.json` | Leerer historischer Feed für alte Velopack-Clients |
| `source-<Version>.json` | Herkunftsnachweis zu tatsächlichem Quellcommit, Buildkonfiguration und Paketprüfsummen |

**Der aktuelle Download namens Oryven-Setup.exe ist kein Erstinstaller.** Neue Clients verwenden direkt Oryven-Update.exe. Der Updater enthält keinen Einrichtungsassistenten oder WebView2-Bootstrapper. Alte Velopack-Clients bis 1.0.84 erhalten darüber keine nachträgliche automatische Systemumstellung. Frühere originale Releases und Downloads bleiben als historische Stände erhalten.

Paketgröße, SHA-256, Version und eingebettete Dateien werden geprüft. Frühere Programmdateien bleiben bis zum bestätigten Neustart verfügbar. Die ausführbaren Dateien sind unsigniert. HTTPS und Hashprüfung ersetzen keine unabhängige Herausgebersignatur.

## Zugehörige Repositories

| Repository | Aufgabe | Zugriff |
|---|---|---|
| [Oryven](https://github.com/YvesBerlin1990/Oryven) | Quellcode, Tests, Buildwerkzeuge, privates Meldearchiv und maßgebliche Versionshinweise | Privat |
| Oryven-Updates | Updatepakete, öffentlicher Feed, Changelog und Herkunftsnachweise | Öffentlich |

Fehler- und Wunschmeldungen sowie ihr Bearbeitungsstand werden im privaten [Oryven-Meldearchiv](https://github.com/YvesBerlin1990/Oryven/tree/main/project/feedback) gepflegt. Das frühere Feedback-Repository wurde am 1. Dezember 2026 nach vollständiger Übernahme aller Meldungen und seiner Git-Historie gelöscht. Oryven-Updates bleibt der öffentliche Download- und Updatekanal.

Dieses Repository enthält die öffentliche Dokumentation; fertige Dateien liegen als GitHub-Release-Assets vor. Es besitzt kein eigenes Buildsystem. Die integrierte Hilfe und der Meldedialog im Browser sind die Anlaufstellen für Bedienungsfragen und Fehler.

Die App-Nutzungsbedingungen und bestehenden Lizenzhinweise bleiben erhalten. Durch den öffentlichen Downloadkanal wird keine allgemeine Quellcode-Lizenz erteilt.
