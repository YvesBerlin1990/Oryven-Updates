# Oryven – öffentlicher Updatekanal

## Aktuelle Version

[Neuester Release und Changelog](https://github.com/YvesBerlin1990/Oryven-Updates/releases/latest) · [Aktuelles Update-Manifest](https://github.com/YvesBerlin1990/Oryven-Updates/releases/latest/download/oryven-release.json)

Die aktive Kanaldokumentation ist versionsübergreifend. Versionsnummer und aktuelle Änderungen werden im Release und seinem Manifest gepflegt; eine zusätzliche Anpassung dieser Dokumentation gehört nicht zur Veröffentlichung. Historische Abnahmen und Versionshinweise bleiben unverändert.

Nach der einmaligen Umstellung auf 1.0.85 gilt dauerhaft der interne Oryven-Updateweg. 1.0.86 und spätere Versionen werden in der bereits installierten Anwendung angeboten, heruntergeladen und nach Nutzerwahl angewandt. Ein neuer Erstinstaller oder ein erneuter Profilumzug gehört nicht dazu.

## Ablauf

Unter **Einstellungen → Über Oryven → Nach Updates suchen** prüfen. „Installieren und neu starten“ und die Installation beim Beenden verwenden dieselbe vorhandene Oberfläche. Im Client ab 1.0.98 schließt „Installieren und neu starten“ weitere Browserfenster und Website-Apps derselben Installation geordnet. Sicherung und Rückfragen bleiben erhalten; bei verweigertem oder nicht rechtzeitig abgeschlossenem Schließen startet keine Installation. Andere Installationen bleiben geöffnet. Beim Übergang aus älteren Clients müssen weitere Fenster noch manuell geschlossen werden. Die normale Browsersitzung wird gespeichert; der eigene Updater wartet auf genau diesen Prozess und startet denselben Profilpfad wieder.

`oryven-release.json` enthält Version, Namen, Größe, SHA-256 und Changelog. Downloadadressen sind an die gelesene Version gebunden. Größe und Hash werden vor dem Austausch erneut geprüft. Das vollständige eingebettete Dateiverzeichnis wird validiert. Die vorhandene Dateitransaktion erhält die Rückfallversion bis zur passenden Startbestätigung.

## Kleinere Änderungspakete

Ab Client 1.0.101 kann Oryven ein optionales Änderungspaket für den direkten Vorgänger verwenden. Unveränderte Programmdateien werden vor der Verwendung anhand ihrer Größe und SHA-256 geprüft; die Installation erhält nochmals ein vollständiges geprüftes Zielverzeichnis. Bei ungeeigneter Ausgangsversion, beschädigten oder fehlenden Dateien und Delta-Downloadfehlern wird automatisch das Vollpaket verwendet. Ein ausdrücklicher Abbruch löst keinen weiteren Download aus. Transaktion, Rücknahme, Startbestätigung und Profile bleiben erhalten.

Seit 1.0.125 kann Oryven den bereits installierten Updater erneut verwenden. Stimmt sein SHA-256-Wert mit dem erwarteten Wert im Manifest überein, genügt bei einem passenden Update ein Datenpaket mit geänderten Blöcken oder Dateien. Bei geändertem Updater kann ein ausführbares Änderungspaket angeboten werden. Oryven prüft das rekonstruierte Zielverzeichnis vor der Aktivierung.

Für den [manuellen Start](../README.md#oryven-aktualisieren) prüft Oryven-Aktualisieren.exe die vorhandene Installation und lädt das passende Paket. Vor dem Bestätigen alle Oryven-Fenster und Website-Apps schließen.

## Dateien

| Datei | Zweck |
|---|---|
| `Oryven-Update.exe` | Reines internes Update einer vorhandenen nativen Oryven-Installation |
| `Oryven-Aktualisieren.exe` | Manueller Start für eine bereits vorhandene Installation |
| `Oryven-Delta-<Ausgangsversion>.orydelta` | Datenpaket für eine passende Vorgängerversion mit identischem lokalem Updater |
| `Oryven-Delta-<Ausgangsversion>.exe` | Änderungspaket mit ausführbarem Updater für ältere Clients oder bei geändertem Updater |
| `Oryven-Setup.exe` | Bytegleicher Updater-Alias für den fest erwarteten Downloadnamen des Clients 1.0.85; kein Installer |
| `oryven-release.json` | Updateversion, Dateinamen, Größe, SHA-256 und Changelog |
| `releases.private.json` | Leerer alter Feed, damit Velopack-Clients keine ungeeigneten Pakete erhalten |
| `source-<Version>.json` | Tatsächlicher privater Quellcommit, Inhaltsfingerabdruck, Baukonfiguration und Paketprüfsummen |

Der Client 1.0.85 akzeptiert nur den früheren festen Dateinamen. `Oryven-Setup.exe` und `Oryven-Update.exe` sind deshalb identisch. `PreferredFileName` lässt neue Clients direkt die Update-EXE beziehen. Es werden kein WebView2-Bootstrapper und kein Installationsassistent mitgeliefert. Ersteinrichtung, Reparatur und Profilumzug werden abgewiesen. Vorhandener Starter, Profile und Datenpfade bleiben erhalten.

Die bewusst unsignierte Ausgabe braucht kein privates Codesignaturzertifikat. HTTPS und SHA-256 ersetzen keine unabhängige Herausgebersignatur. Windows-Sicherheitsrichtlinien werden nicht verändert.

## Liveprüfung nach der Repository-Umstellung

Am **1. Dezember 2026** wurden [Update-Manifest](https://github.com/YvesBerlin1990/Oryven-Updates/releases/latest/download/oryven-release.json), [Oryven-Update.exe](https://github.com/YvesBerlin1990/Oryven-Updates/releases/latest/download/Oryven-Update.exe) und [Oryven-Setup.exe](https://github.com/YvesBerlin1990/Oryven-Updates/releases/latest/download/Oryven-Setup.exe) ohne GitHub-Anmeldung öffentlich abgerufen. Beide EXE-Dateien wurden vollständig geladen und sind mit jeweils 140.376.083 Byte bytegleich; Größe und SHA-256 stimmen mit Manifest und Herkunftsnachweis überein. Der Legacy-Feed bleibt leer.

Auch der echte veröffentlichte Vorgänger **1.0.93** wurde mit aktivierter automatischer Startprüfung und ausschließlich synthetischen geschützten Profildaten gegen die eingebaute öffentliche Standardquelle geprüft. Der vollständige interne Online-Übergang auf **1.0.94** einschließlich Download, Paketprüfung, Anwendung, Neustart und Startbestätigung bestand um **20:38:49 Uhr (Europe/Berlin)**. Alle 284 installierten Paketdateien entsprechen dem öffentlichen Updatepaket. Starter, Profilpfad und geschützte Testdaten bleiben erhalten. Die Prüfclients sind geschlossen und temporäre Prüfdateien bereinigt; persönliche Installationen und Profile wurden nicht verändert. Die Repository-Zusammenlegung hat weder den öffentlichen Kanal noch bestehende Releases, Tags oder Downloadadressen verändert.

## Historische Abnahme 1.0.100

Der Quelltag `v1.0.100` gehört zum privaten Quellcommit `225a827d6728c5d97aedff57f8037a406db3a516`. [Manuelle Release-CI](https://github.com/YvesBerlin1990/Oryven/actions/runs/48989198301), Herkunftsnachweis und veröffentlichte Asset-Prüfsummen verbinden die geprüfte Ausgabe mit diesem Stand. Die lokalen Prüfungen umfassen 734 C#-Tests, 864 native Browserprüfungen, 76 ROMEO-Prüfpunkte mit vier vollständigen Prozessneustarts sowie 36 Meldetool-Prüfpunkte mit den gepackten Bibliotheken. Interne Übergänge von den echten Vorgängern 1.0.85, 1.0.98 und 1.0.99 prüfen Profilerhalt, unveränderten Starter, Paketprüfung, Anwendung und Neustart.

Der Helfer wird nicht mitgeliefert oder automatisch installiert. Die ausdrücklich bestätigte Installation lädt ausschließlich das unveränderte Originalpaket 2.0.52 mit ZIP-SHA-256 `1FF3AF15A766A06605DA2863BBCF0AC5825AE8C77E6C03293B2F499E5037D269` vom Anbieter. Die technische Grundprüfung nutzt ein isoliertes synthetisches Profil auf einem unsichtbaren Desktop. Eine Anmeldung und echte Adminabläufe auf geschützten Knuddels-Seiten sind damit nicht abgenommen. Automatische Chrome-Web-Store-Updates werden nicht versprochen.

## Historische Abnahme 1.0.98

Die gepackten Bibliotheken werden mit der nativen Browserabnahme einschließlich Updatesuche und Mehrprozess-Schließen sowie vollständigen synthetischen ROMEO-Prozessneustarts geprüft. Interne Übergänge von den echten Clients 1.0.85, 1.0.96 und 1.0.97 prüfen Paketprüfung, Neustart, unveränderten Starter und Profilpfad sowie geschützte Testdaten. Der Quelltag `v1.0.98` gehört zum privaten Quellcommit `142c0a0e5420e6894d49917892539e5b8c14d37d`. Der Herkunftsnachweis und die Asset-Prüfsummen verbinden das Paket mit diesem Stand. Persönliche Installationen und Profile werden nicht als Prüfmaterial verwendet.

## Historische Abnahme 1.0.97

Die gepackten Bibliotheken wurden mit der nativen Browserabnahme und vollständigen synthetischen ROMEO-Prozessneustarts geprüft. Echte interne Übergänge von 1.0.85 und 1.0.96 auf 1.0.97 bestätigen Paketprüfung, Neustart, unveränderten Starter und Profilpfad sowie erhaltene Favoriten, Zugangsdaten und Scriptwerte. Die Freigabe gehört zum Quelltag `v1.0.97` am privaten Quellcommit `0f25cf7584dcd51d6d0fc19c81e089a18367b640`. Der Herkunftsnachweis und die veröffentlichten Asset-Prüfsummen verbinden das Update mit diesem Stand.

## Zuständigkeiten und Herkunft

[Oryven](https://github.com/YvesBerlin1990/Oryven) enthält privat Quellcode, Tests und die maßgeblichen Versionshinweise. Dieses öffentliche Repository stellt Updatepakete und Changelog bereit. Oryven liest seine Ansicht „Neu in Oryven“ aus den Texten dieser Releases. Das private [Meldearchiv mit Bearbeitungsstand](https://github.com/YvesBerlin1990/Oryven/tree/main/project/feedback) ist ebenfalls in Oryven integriert. Die Zusammenlegung verändert weder diesen öffentlichen Kanal noch bestehende Releases, Downloadadressen oder Versions-Tags.

### Historische Abnahme 1.0.94

Die damalige Abnahme prüfte interne Übergänge von den echten Clients 1.0.85, 1.0.91, 1.0.92 und 1.0.93 mit synthetischen geschützten Profilen, einschließlich der verschlüsselten ROMEO-Freigabe und ihres Tresoreintrags. Nach dem Update wird der Appstart über den unveränderten vorhandenen Starter geprüft. Zur bestehenden nativen Browserabnahme mit 650 Prüfpunkten kommen 69 ROMEO-Prüfpunkte mit den gepackten Bibliotheken und vier vollständigen Prozessneustarts hinzu. Sie prüfen Einrichtung, manuelles Anmelden nach Vorausfüllen, eigene Eingaben, Widerruf und die Grenzen zu normalen und privaten Ansichten, fremden Ursprüngen und Frames. Die persönliche ROMEO-Sitzung ist damit nicht abgenommen; deren Verlustursache bleibt offen. Keine persönlichen Browserdaten werden kopiert oder verändert. Der Build-Commit für 1.0.94 ist `a9a0d0f1f995860e55cdb93cd36ff8787b1bbae3` mit `v1.0.94`; der Herkunftsnachweis verbindet die Pakete genau mit diesem Stand. Spätere Dokumentationspflege verändert weder Paket noch Tag.

Veröffentlichte Originaldateien und frühere Tags bleiben unverändert. Der frühere Release 1.0.84 verwendet noch Velopack und bleibt als historischer Stand verfügbar; er erhält dadurch keine nachträgliche automatische Umstellung auf das neue System. Der Kanalname `private` ist die historische technische Kanalkennung und keine Zugriffsbeschränkung der öffentlichen Downloads.
