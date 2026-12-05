# THoPoH FTP-Magic

**Kostenloser Download für Windows — 64-Bit**

**[➜ THoPoH FTP-Magic 1.0.6 herunterladen — ZIP für Windows 64 Bit](https://github.com/thopoh-dev/THoPoH-FTP-Magic-Download/releases/download/v1.0.6/THoPoH_FTP-Magic_v1.0.6_win64.zip)**

> **Fassung 1.0.6 — 05.12.2026:** Ein Kunde konnte sich mit SFTP nicht verbinden. Die Meldung lautete „SFTP-Subsystem anfordern: Unable to complete request for channel-process-startup". Sein Server nimmt das SFTP-Subsystem nicht an — WinSCP arbeitet auf solchen Servern automatisch per **SCP** und fällt dort still zurück, deshalb fiel es dort nicht auf. Anmeldung und Verschlüsselung waren in Ordnung; es scheiterte allein am Start des SFTP-Servers.


Ein professioneller Zwei-Panel-Dateimanager! Endlich "WEB.DE, GMX, S3, SFTP und FTP
in einem einzigen, ultraschnellen Zwei-Panel-Manager – ohne Abo und ohne Installation.“
THoPoH FTP-Magic verbindet die Geschwindigkeit von FileZilla
(parallele Transfers mit Einzel-Fortschrittsbalken) mit der Flexibilität von
WinSCP (Root-Rechte per sudo, Schlüssel-Authentifizierung) — und bringt eine
Reihe eigener Komfortfunktionen mit.

## Drei Funktionen, die es sonst nirgends gibt

**Das ist der Grund, dieses Programm zu benutzen.** Alle drei sind abschaltbar,
messen vorher nach und lassen sich jederzeit rückgängig machen.

### 1. Smart-Pipelining — viele Dateien als EIN Paket

Hunderte kleiner Dateien einzeln zu übertragen ist quälend langsam: jede Datei
braucht eigene Befehle, eigene Antworten, eigenes Warten. **Smart-Pipelining**
packt sie **zu einem Archiv**, überträgt **einen** Datenstrom und **entpackt auf
dem Server** wieder — und in der Gegenrichtung genauso (auf dem Server packen,
lokal entpacken). Vorher misst das Programm die Leitung und sagt, ob sich das
Paket überhaupt lohnt. Gemessen auf der Testleitung: **93 ms je Kommando**, bei
2.700 Dateien allein rund **vier Minuten**, die das Paket einspart.

### 2. Smart-Transfer — Dateien von Konto A nach Konto B, ohne Ihren Rechner

Zwei Reiter, zwei Konten: der Admin mit vollen Rechten, der Kunde mit seinen.
Markieren, **Smart-Transfer** wählen — die Dateien werden **serverseitig**
kopiert und laufen **nicht** über Ihre Leitung. Vorher prüft eine Probedatei,
dass beide Reiter wirklich denselben Server meinen; der Besitzer wird auf den
des Zielordners gesetzt.

### 3. Smart-Converter — Bilder werden kleiner, bevor sie hochgehen

Vor dem Upload prüft das Programm, ob Umwandeln lohnt (Stichprobe von drei
Dateien, echte Zahlen statt Schätzung) und schreibt **WebP** oder **AVIF** —
**das Original bleibt** erhalten, wenn Sie es so eingestellt haben. Gemessen an
einem Logo: **WebP −95,6 %**, **AVIF −78,3 %** Größe bei gleicher Anzeige.

Zu finden unter **Extras → Smart-Pipelining - Messung und Empfehlungen**, im
Kontextmenü der beiden Dateilisten (Smart-Transfer) und über den Schalter
**Smart-Converter**. Ausführlich in der mitgelieferten `README.md`
(Abschnitte 1.1.1, 2.11 und 13.8).

Weiter dabei: **zwei Reiter A und B** (zwei Verbindungen gleichzeitig),
**Dunkelmodus** mit Automatik, **sechs Sprachen**, **Zertifikatsprüfung** mit
Schloss, **Delta-Übertragung** (nur Änderungen), **Schnellmodus** für
Schlüsselpaare und der neu aufgebaute **Servermanager** mit beliebig tiefen
Verzeichnissen, freien Trennern und eigener Reihenfolge.

> **⚠️ Ausschließlich 64-Bit-Windows.** Das Programm ist eine 64-Bit-Anwendung
> (x86_64) und läuft nicht auf 32-Bit-Windows.

---

## Download

**[➜ THoPoH FTP-Magic 1.0.6 herunterladen — ZIP für Windows 64 Bit](https://github.com/thopoh-dev/THoPoH-FTP-Magic-Download/releases/download/v1.0.6/THoPoH_FTP-Magic_v1.0.6_win64.zip)**

Prüfsumme zur Kontrolle:
[SHA256SUMS.txt](https://github.com/thopoh-dev/THoPoH-FTP-Magic-Download/releases/download/v1.0.6/SHA256SUMS.txt) —
frühere und künftige Fassungen: **[alle Releases](../../releases/latest)**.
ZIP entpacken, `ftpbrowser.exe` starten — keine Installation, kein Eintrag im
Benutzerprofil.

Im Paket enthalten:

| Datei | Zweck |
|---|---|
| `ftpbrowser.exe` | Das Programm (Fenster) |
| `ftpbrowser-cli.exe` | Dasselbe Programm ohne Fenster — für Skripte und die Windows-Aufgabenplanung |
| `libssh2.dll` | SSH-Bibliothek für SFTP/SCP |
| `libssl-3-x64.dll` | OpenSSL (TLS) |
| `libcrypto-3-x64.dll` | OpenSSL-Kryptografie (muss zu `libssl` passen) |
| `libwebp.dll` | Bild-Umwandlung: WebP |
| `libheif.dll` | Bild-Umwandlung: HEIC und AVIF (Container) |
| `libx265.dll` | HEIC/AVIF-Kodierung (H.265) |
| `de265.dll` | HEIF-Dekodierung (H.265) |
| `dav1d.dll` | AV1-Dekodierung |
| `lang\` | Sprachdateien (deutsch, englisch, französisch, niederländisch, polnisch, türkisch) |
| `README.md` | Ausführliche Anleitung |
| `README-cli.md` | Anleitung der Kommandozeile |
| `langpruefer.exe` | Prüfwerkzeug für die Sprachdateien |

`ftpbrowser.ini` und `ftpbrowser.profile.ini` sind **nicht** im Paket — sie
entstehen beim ersten Start bzw. beim ersten gespeicherten Profil.

## Installation

1. ZIP in einen **beschreibbaren** Ordner entpacken, z. B. `C:\Tools\FTP-Magic`
   oder einen Ordner unter `C:\Users\<Name>\...` — **nicht** nach
   `C:\Program Files`, dorthin darf das Programm nicht schreiben.
2. Prüfen, dass `ftpbrowser.exe` und **alle mitgelieferten DLLs** im selben
   Ordner liegen, und der Ordner `lang\` daneben liegt.
3. `ftpbrowser.exe` starten.

> **Warum der Ordner beschreibbar sein muss:** Alle Einstellungen und
> Verbindungsprofile liegen in zwei INI-Dateien **neben der EXE**. In einem
> schreibgeschützten Ordner startet das Programm zwar, kann aber nichts
> speichern — Einstellungen und Profile sind beim nächsten Start wieder weg.
>
> **Schnelltest:** Programm starten, schließen, in den Ordner schauen. Liegt
> dort eine `ftpbrowser.ini`, passt es.

> **Hinweis zu Risiken und Haftung:** Das Programm verändert Dateien auf Servern
> und auf Ihrem Rechner - bitte sichern Sie vorher, was Ihnen wichtig ist. Es
> fragt vor dem Überschreiben, zeigt Unterschiede vorher an und löscht nichts
> ohne Ihre Bestätigung. Es gilt die gesetzliche Gewährleistung; die Haftung ist
> im gesetzlich zulässigen Rahmen auf den vertragstypischen, vorhersehbaren
> Schaden begrenzt (Kapitel 20 der mitgelieferten `README.md`).

Eine Installation im System findet nicht statt; zum Entfernen genügt das
Löschen des Ordners.

> **⚠️ Vor dem Löschen sichern:** Im Programmordner liegen Ihre Daten. Mit dem
> Ordner verschwinden `ftpbrowser.ini` (Einstellungen),
> `ftpbrowser.profile.ini` (alle Verbindungen) und alle Protokolle. Liegt dort
> ein Unterordner `keys\` mit eigenen Schlüsseln (Schnellmodus), ist auch der
> weg — danach kommen Sie auf diese Server nur noch mit Passwort. Den Ordner
> also vorher **umbenennen oder kopieren**, nicht einfach löschen.

## Vertrauen und Sicherheit

THoPoH FTP-Magic stammt von Thomas Pohlmann (Gewerbe seit 2008) und ist bewusst
so gebaut, dass es nichts tut, was es nicht offen sagt:

* **Keine Telemetrie, kein „nach Hause telefonieren".** Übertragen werden nur
  Ihre eigenen Serververbindungen und — höchstens alle 7 oder 30 Tage,
  abschaltbar — eine anonyme Abfrage der Versionsnummer bei GitHub. Kein Konto,
  keine Kennung, keine Cookies.
* **Kein Hintergrunddienst, kein Autostart, keine Fernsteuerung** und keine
  stillen Änderungen an Systemeinstellungen, Browsern oder Firewall.
* **Kein automatisches Update.** Der Hinweis auf eine neue Fassung öffnet nur
  den Browser; entpackt und ersetzt wird von Hand.
* **Keine Installation.** Das Programm läuft portabel aus seinem Ordner; zum
  Entfernen genügt das Löschen des Ordners.
* **Lizenz ohne Server:** Die Freischaltung wird lokal geprüft, es gibt keine
  Online-Aktivierung und keine Übertragung Ihrer Daten. Eine registrierte
  Fassung gilt für einen Windows-Benutzer auf einem Rechner.
* **Nachvollziehbar:** Zu jedem Release gehört eine `SHA256SUMS.txt`. Prüfen mit

  ```powershell
  Get-FileHash .\THoPoH_FTP-Magic_v1.0.3_win64.zip -Algorithm SHA256
  ```

  Der angezeigte Hash muss Zeichen für Zeichen dem Eintrag in `SHA256SUMS.txt`
  entsprechen.

**Warum Windows warnt:** Das Programm ist nicht kostenpflichtig signiert (ein
Code-Signing-Zertifikat kostet jährlich einen dreistelligen Betrag und ist seit
2023 an Hardware-Token gebunden). Windows zeigt deshalb „Der Herausgeber konnte
nicht überprüft werden" — das ist eine Aussage über die fehlende Signatur, nicht
über den Inhalt der Datei. Weiter mit **Weitere Informationen → Trotzdem
ausführen**; bei einer ZIP aus dem Internet zusätzlich Rechtsklick →
Eigenschaften → unten **Zulassen** ankreuzen.

Die vollständige Liste — welche Verbindungen aufgebaut, welche Dateien angelegt
werden und was das Programm ausdrücklich nicht tut — steht in der
mitgelieferten `README.md`, Abschnitt 12.1 bis 12.5.

## Registrierung

Das Programm läuft **30 Tage als Testversion** und lässt sich danach mit einem
Freischalt-Schlüssel zur Vollversion machen:

* **Vollversion: 10,00 Euro (einmalig)** — Schlüssel per E-Mail an
  **info@thopoh.de** anfordern, Name für die Registrierung angeben.
* Eingetragen wird der Schlüssel in den **Einstellungen → Gruppe
  „Registrierung"** (Name + Schlüssel).
* Der Ueber-Dialog zeigt jederzeit, ob Test- oder Vollversion läuft.

Der Preis ist bewusst niedrig gehalten: Es ist kein großer Kopierschutz,
sondern eine Anerkennung für die Arbeit — eher ein Kaffee als eine Hürde.

## Änderungen

### 1.0.6 — 05.12.2026

**Warum diese Fassung sofort kommt:** Ein Kunde konnte sich mit SFTP nicht verbinden. Die Meldung lautete „SFTP-Subsystem anfordern: Unable to complete request for channel-process-startup". Sein Server nimmt das SFTP-Subsystem nicht an — WinSCP arbeitet auf solchen Servern automatisch per **SCP** und fällt dort still zurück, deshalb fiel es dort nicht auf. Anmeldung und Verschlüsselung waren in Ordnung; es scheiterte allein am Start des SFTP-Servers.

**Behoben**

- **SFTP verbindet jetzt auch zu Servern ohne SFTP-Subsystem.** Lehnt der Server das Subsystem `sftp` ab, startet das Programm den SFTP-Server direkt (`exec`) — mit den üblichen Pfaden von Debian/Ubuntu, RHEL/CentOS, Arch und älteren SuSE-Systemen, jeder Versuch mit eigenem Kanal. Klappt auch das nicht, sagt es klar, was los ist, und dass das Protokoll **SCP** zu wählen ist — statt einer libssh2-Meldung, mit der niemand etwas anfangen kann.
- **Das Protokoll nennt jetzt jeden Schritt**: „Subsystem abgelehnt", „exec <Pfad> abgelehnt", „SFTP-Server per exec gestartet". Damit lässt sich so ein Fall in einer Minute aufklären.

**Geprüft, ehrlich gesagt**

- Der Normalfall (Server mit SFTP-Subsystem) ist **unverändert**: Datei hochgeladen, zurückgeladen, SHA-256 gleich, beide Läufe ohne Fehler.
- Der Rückfall auf `exec` konnte am Original-Server **nicht** gemessen werden (kein Zugang mehr). Er ist gegen die üblichen Pfade gebaut und meldet jeden Fehlschlag im Protokoll. Wenn es bei einem Server weiter klemmt: bitte `ftpbrowser.log` aus dem Programmordner mitschicken — dort steht dann, welcher Pfad abgelehnt wurde.

### Nachgereicht am 05.12.2026 (20:00 Uhr) - das ZIP wurde ersetzt

**Die Ursache der SFTP-Meldung oben war nicht der Server, sondern der Import.**
Der Import aus WinSCP und FileZilla hat das Protokoll der Sitzung nicht
gelesen, sondern geraten: eine SFTP-Sitzung mit Passwort wurde als
"FTP, Port 21, Explizites FTP über TLS" importiert und konnte deshalb nicht
verbinden.

**Behoben**

- **Protokoll wird gelesen statt geraten**: WinSCP `FSProtocol`/`Ftps`,
  FileZilla `<Protocol>`. Der Port ergibt sich aus dem Protokoll (SFTP 22,
  FTP 21), die Verschlüsselung wird mitgeschrieben, und der Importbericht
  nennt das Protokoll in jeder Zeile - z. B.
  `SERVER\QNAP NAS -> 192.168.0.55 (WinSCP, SFTP)`. Fehlt die Angabe in der
  Quelle, gilt deren Vorgabe (WinSCP: SFTP, FileZilla: FTP).
- **Import meldet den Fortschritt**: Fenster mit Balken, Prozent, Zähler,
  Profilname und **Abbrechen**; ein Abbruch lässt die schon übernommenen
  Profile stehen und sagt es im Bericht.
- **Import ist rund 590-mal schneller**: die Profildatei wird mit einem
  Zugriff geschrieben statt je Profil komplett neu. Gemessen an einer echten
  Profildatei (169 Sektionen, 61 neue Profile): 18.784 ms -> 32 ms.
- **Der Servermanager merkt sich seine Baumansicht**: aufgeklappte Gruppen
  und der zuletzt gewählte Eintrag werden in `ftpbrowser.ini`
  (`[ServerManager]`) gespeichert und beim nächsten Öffnen samt Feldern und
  Sichtposition wiederhergestellt.

**Hinweis:** Bereits importierte, falsche Einträge bleiben in der Profilliste
stehen - den alten Block "Import aus WinSCP ..." löschen und neu importieren.

### 1.0.5 — 03.12.2026

**Behoben**

- **Beim ├£berschreiben wurden Dateien zerst├Ârt (FTP, SFTP, SCP, WebDAV).** Das Programm setzte den Upload an der Gr├Â├ƒe der vorhandenen Zieldatei fort, ohne die Datei vorher zu k├╝rzen. Eine gr├Â├ƒere neue Fassung ergab dadurch eine Mischdatei; bei gleicher Gr├Â├ƒe wurde der Upload bei FTP und SCP sogar ganz ├╝bersprungen, die alte Fassung blieb liegen. Jetzt wird beim Ersetzen **immer vollst├ñndig neu geschrieben**. FTP, SFTP und SCP lesen danach die Gr├Â├ƒe auf dem Server: weicht sie ab, wird die Datei **gel├Âscht** und ein Fehler gemeldet, statt eine stille Mischdatei liegenzulassen.
  Gemessen an einem echten SFTP-Server: f├╝nf F├ñlle ÔÇö neu, gr├Â├ƒer, kleiner, gleich gro├ƒ mit anderem Inhalt, wieder gr├Â├ƒer ÔÇö alle f├╝nf Byte f├╝r Byte gleich. Gegentest mit dem alten Stand: **20 000 fremde Bytes** in der Zieldatei, bei richtiger Gesamtgr├Â├ƒe.

**Neu**

- **Kapitel 20 ÔÇ×Datensicherung, Gew├ñhrleistung und Haftung"** im Handbuch: was das Programm von sich aus nie tut, was es nur nach Ihrer Best├ñtigung tut ÔÇö und wo **Sie** die Wahl haben (├£berschreiben, Smart-Converter, Umbenennen bei S3, L├Âschen). Download und Smart-Transfer lassen die Originale unangetastet.
- **Hinweis oben im Handbuch:** eine eigene Sicherung bleibt durch nichts zu ersetzen. Vor dem ersten gr├Â├ƒeren Lauf bitte die Daten sichern, die Ihnen wichtig sind.

**Wichtig, wenn Sie 1.0.4 benutzt haben**

Bitte pr├╝fen Sie Dateien, die Sie mit 1.0.4 **ersetzt** haben, und holen Sie sie aus einer Sicherung zur├╝ck. Neu hochgeladene Dateien sind nicht betroffen. Ein reiner Gr├Â├ƒenvergleich erkennt den Schaden nicht ÔÇö die Datei kann die richtige Gr├Â├ƒe haben und trotzdem aus altem Anfang und neuem Rest gemischt sein.

### 1.0.4 — 20.11.2026

**Das Wichtigste vorweg:** Diese Fassung bringt **Cloud-Speicher (S3) im selben Fenster** ÔÇö Backblaze B2, AWS S3, MinIO, Wasabi und Hetzner, mit gepr├╝ftem Zertifikat und derselben Warteschlange wie FTP. Dazu den **Ordnervergleich** (die ganze Liste gegen den Server stellen), den **Smart-Converter** ohne doppelte Last, die **Kommandozeile** `ftpbrowser-cli.exe` im selben Paket, verschl├╝sselte Zugangsdaten (Windows DPAPI) ÔÇö und einen deutlich schnelleren WebDAV-Weg: gro├ƒe Downloads laufen jetzt ohne Wartezeit am Ende durch.

**Neu**

- **Cloud-Speicher S3 ÔÇö Backblaze B2, AWS S3, MinIO, Wasabi, Hetzner.** Ordnerliste, Hoch- und Herunterladen, L├Âschen, Warteschlange, Smart-Transfer ÔÇö wie bei einem Server. Im Servermanager unter Protokoll **S3 (Cloud-Speicher)** mit Host (Endpunkt), Bucket, Region, Access Key und Secret Key. Rechte und Besitzer gibt es bei S3 nicht; dort erscheint eine klare Meldung. **Umbenennen** funktioniert (serverseitig kopieren, Quelle l├Âschen). Die Verbindung l├ñuft immer ├╝ber HTTPS. Anleitung: Abschnitt 14.5.
- **Ordnervergleich.** Stellt die **ganze Liste** gegen die Serverliste: nur lokal, nur auf dem Server, Gr├Â├ƒe oder Datum anders, Ordner gegen Datei, abweichende Schreibweise (`Bild.JPG` gegen `bild.jpg`). Es wird nichts geschrieben und nichts ├╝bertragen. Abschnitt 13.11.
- **Smart-Converter schickt nur noch die optimierte Fassung hoch.** Bisher wurde gewandelt und das Original **zus├ñtzlich** ├╝bertragen ÔÇö die beworbene Ersparnis war damit eine Mehrlast. Jetzt **ersetzt** die optimierte Fassung den Upload-Eintrag; das Original bleibt auf dem Rechner. Wer den alten Weg braucht, setzt den neuen Haken **Originale zus├ñtzlich mitschicken** (Standard: aus). Abschnitt 13.8.
- **Kommandozeile `ftpbrowser-cli.exe`.** Dasselbe Programm ohne Fenster ÔÇö f├╝r Skripte und die Windows-Aufgabenplanung: hochladen, herunterladen, l├Âschen, abgleichen (`-sync`), mit Exitcodes als festem Vertrag. Beide Programme liegen in **einem** Paket und m├╝ssen dieselbe Fassung haben. Eigene Anleitung: `README-cli.md`. Einzelhilfe zu jeder Angabe (`-help upload`) und Korrekturvorschlag bei Tippfehlern.
- **Zugangsdaten verschl├╝sselt.** Passw├Ârter und Passphrasen liegen nicht mehr im Klartext in der Profildatei, sondern verschl├╝sselt und an diesen Rechner gebunden (Windows DPAPI). Bestehende Profile werden beim ersten Start umgestellt ÔÇö vorher entsteht automatisch eine `.bak`-Sicherung. Auf einem anderen Rechner m├╝ssen die Passw├Ârter einmal neu eingetragen werden.
- **Schnellmodus mit Pflicht-Best├ñtigung.** Vor der Schl├╝sselerzeugung erkl├ñrt das Programm, wo die Schl├╝ssel liegen und was beim L├Âschen passiert. Der Knopf **Ja, einrichten** bleibt gesperrt, bis der Haken zur Sicherung der Keys gesetzt ist.
- **Kommandozeile: Log fortschreiben, JSON, Unterordner.** `-logappend` h├ñngt an die Logdatei an; `-json` liefert eine auswertbare Abschlusszeile f├╝r PowerShell; `-upload unter\*.*` beh├ñlt den Unterordner.
- **Smart-Diff ÔÇö vor dem ├£berschreiben sehen, was sich ├ñndert.** Textdateien bis 2 MB Zeile f├╝r Zeile mit Zeilennummern; Bilder, ZIPs, PDFs und Programme bis 32 MB ├╝ber die Pr├╝fsumme (SHA-256). Geschrieben wird dabei nichts. Abschnitt 13.9.
- **Nachfrage vor dem ├£berschreiben.** **├£berschreiben**, **├£berspringen**, **Erst vergleichen...** oder **Abbrechen** ÔÇö mit zwei Haken (ÔÇ×f├╝r alle weiteren in diesem Lauf" / ÔÇ×dauerhaft merken"). Abschnitt 13.10.
- **Sofortfilter ├╝ber den Listen.** Text (`log`) oder Maske (`*.php`, `IMG_????.jpg`) mit Z├ñhler ÔÇ×x von y" ÔÇö ohne neue Serveranfrage beim Tippen. Abschnitt 2.12.
- **Feste Profilnummern.** Jeder Eintrag hat eine Nummer (`Nr. 07` im Fenstertitel), die beim Umbenennen und Verschieben bleibt; die Kommandozeile spricht Profile nur ├╝ber diese Nummer an (`-profiles` listet sie auf).
- **Lizenz gilt f├╝r den ganzen Rechner.** Die Bindung an einen einzelnen Windows-Benutzer ist entfallen; die Bindung an den Rechner bleibt. **Bestehende Lizenz-Schl├╝ssel bleiben g├╝ltig** ÔÇö es muss nichts neu eingetragen werden.

**Behoben**

- **Gro├ƒe WebDAV-Downloads hingen am Ende.** Das Programm wartet nicht mehr darauf, dass der Server die Verbindung schlie├ƒt, sondern erkennt das Ende der Antwort selbst. Vorher lief ein 297-MB-Download bei 100 % noch rund 20 Sekunden weiter und wirkte wie ÔÇ×h├ñngt" ÔÇö danach fehlten die letzten Meldungen im Protokoll und die lokale Liste blieb leer. Gemessen: 20,2 s ÔåÆ 0,1 s.
- **WebDAV ├╝bertr├ñgt schneller und ohne Speicherlast.** Der Inhalt wird w├ñhrend des Empfangs direkt auf die Platte geschrieben ÔÇö auch bei Antworten im `chunked`-Format, die GMX und web.de immer liefern. Gemessen an 200 MB: vorher 407 MB Arbeitsspeicher und 54 s, nachher 7 MB und 1 s.
- **Die Geschwindigkeit wird angezeigt.** W├ñhrend der ├£bertragung steht in der Statusleiste ein eigenes Feld mit **Mbit/s** (bei schmalem Fenster ausgeblendet), und jede Datei ab 2 Sekunden oder 20 MB steht mit Dauer und Rate im Protokoll; am Ende eines Laufs zus├ñtzlich eine Summenzeile.
- **Beim Beenden wird nach offenen Verbindungen gefragt.** ├£ber das **X** im Fensterrahmen und ├╝ber **Beenden** im Men├╝: Das Programm nennt die noch verbundenen Sitzungen und bietet an, sie vorher zu trennen ÔÇö sonst belegen sie bis zum Schlie├ƒen einen der knappen Serverpl├ñtze. Der Dialog ist in allen sechs Sprachen ├╝bersetzt.

### 1.0.3 — 13.11.2026

**Das Wichtigste vorweg:** Diese Fassung bringt die drei Funktionen, die es in
dieser Form nirgends gibt — **Smart-Pipelining** (viele kleine Dateien als ein
Paket übertragen und auf dem Server entpacken, in beide Richtungen),
**Smart-Transfer** (serverseitig von Konto A nach Konto B, ohne Umweg über den
eigenen Rechner) und **Smart-Converter** (Bilder vor dem Upload auf WebP/AVIF,
mit Stichprobe und gemessener Ersparnis). Dazu zwei Reiter, Dunkelmodus, sechs
Sprachen, Zertifikatsprüfung und der neu aufgebaute Servermanager.

**Neu**

* **Zwei Reiter A und B.** Zwei Verbindungen gleichzeitig — gedacht für
  „Serveradmin mit vollem Zugriff" und „Usertask zum Gegenprüfen". Jeder Reiter
  hat eigene Verbindung, eigene Pfade, eigenes Schloss, eigene Dateiliste; die
  Warteschlange bleibt eine.
* **Smart-Pipelining.** Viele kleine Dateien werden zu einem Archiv gepackt, in
  einem Transfer übertragen und auf der Gegenseite entpackt. Unter **Extras →
  Smart-Pipelining - Messung und Empfehlungen...** misst das Programm vorher die
  Leitung und sagt, ob sich das Paket lohnt.
* **Smart-Transfer (A → B).** Markierte Dateien serverseitig in den Ordner des
  anderen Reiters kopieren, ohne Umweg über den eigenen Rechner — mit
  Probedatei-Prüfung und Übernahme des Ziel-Besitzers.
* **Smart-Converter.** Bilder vor dem Hochladen in WebP/AVIF umrechnen, mit
  Stichprobe und eigener Fortschrittsanzeige.
* **Dunkelmodus mit Automatik.** Schalter in der Statusleiste: Auto / Dunkel /
  Hell; „Auto" übernimmt die Windows-Einstellung.
* **Sechs Sprachen über Textdateien** im Ordner `lang` (deutsch, englisch,
  französisch, niederländisch, polnisch, türkisch), wählbar in den
  Einstellungen. Fehlt eine Übersetzung, wird die Stelle sichtbar markiert.
* **Nur Änderungen hochladen (Delta).** Unveränderte Dateien werden erkannt,
  gezählt und auf Wunsch übersprungen.
* **Schnellmodus.** Schlüsselpaar auf diesem Rechner erzeugen und auf dem
  Server eintragen — mit Rücknahme; Ablage in `keys\`.
* **Servermanager neu aufgebaut.** Beliebig tiefe Verzeichnisse, freie Trenner,
  eigene Reihenfolge, Importe in getrennten Blöcken, Einträge per Menü **oder
  Maus** verschieben, Trenner umbenennen.
* **Zertifikatsprüfung mit Schloss** in der Statusleiste, einschließlich
  selbst ausgestellter Zertifikate nach Rückfrage.
* **Schreibrechte-Prüfung beim Start.** Ist der Programmordner nicht
  beschreibbar, sagt das Programm es einmal je Start im Klartext.

**Behoben**

* **`german.lng` enthielt türkische Texte** — die Sprachspalte wurde nach
  Zeilenposition statt nach Sprachcode gewählt.
* **Schlüsseldatei gehörte dem falschen Konto** — der Dateiname enthielt nur den
  Server, jetzt steht der Benutzer darin; alte Dateien werden weiter gefunden.
* **Update-Prüfung meldete den falschen Stand**, wenn die Fassung im Netz älter
  war als die installierte.
* **„Gezählte Objekte (Remote)" zeigte eine alte Zahl** beim direkten
  Ordner-Download (übertragen wurde alles, nur die Anzeige war falsch).
* **Schnellmodus fror ein („Keine Rückmeldung")** — leere Argumente gingen auf
  der Kommandozeile verloren, dadurch wurde der Schlüssel still verschlüsselt.
* **Deutsche Reste in fremder Sprache** — geänderte Texte verloren ihren
  Schlüssel; sie sind wieder übersetzt.
* **Löschen einer Gruppe** sichert die Profildatei vorher und nennt im Dialog,
  wie viele Server betroffen sind.
* **Kein „+ Neuer Server" mehr im Baum** — ein Fehlklick legte einen Server an
  einer nicht gewählten Stelle an; der Knopf **Neuer Server** genügt.

### 1.0.2 — 08.11.2026

**Neu**

* **Hinweis auf neue Versionen.** Beim Start prüft das Programm höchstens alle
  7 oder 30 Tage (einstellbar, Standard 7, auch abschaltbar), ob eine neuere
  Fassung vorliegt — anonym, ohne Konto. Auf Wunsch öffnet sich der Download im
  Browser; installiert wird nichts automatisch.
* **Menü „Hilfe" erweitert:** **Funktionen...** zeigt die Leistungsübersicht in
  einem eigenen Fenster, **Auf Updates prüfen...** fragt sofort nach.
* **Neuer „Ueber"-Dialog:** Name, Version, Registrierung und die technischen
  Angaben — inklusive der Versionen von `libssh2.dll`, `libssl-3-x64.dll` und
  `libcrypto-3-x64.dll`.
* **Datei-Eigenschaften der EXE:** Beschreibung, Dateiversion, Produktname,
  Copyright und Sprache sind jetzt hinterlegt (Rechtsklick > Eigenschaften >
  Details).
* **Transparenz:** Die README listet vollständig alle Netzwerkverbindungen, alle
  angelegten Dateien und was das Programm ausdrücklich nicht tut.

**Behoben**

* Mehrfachauswahl per Maus im Remote-Fenster (die Spalten waren breiter als das
  Fenster, dadurch fehlte der freie Streifen für den Auswahlkasten).
* Markierung ging bei der automatischen Aktualisierung verloren.
* Beim Schließen der Einstellungen kam fälschlich „Kein Lizenz-Key eingetragen";
  zugleich blieb das Key-Feld leer. Beides behoben — bei unverändertem
  Schlüssel schließt das Fenster ohne Meldung.

### 1.0.1 — 07.11.2026

**Neu**

* **Registrierung:** Vollversion oder 30-Tage-Testversion, Schlüssel wird in den
  Einstellungen eingetragen.
* **Verbindungsmanager: Sortierung und Live-Suche.** Die Liste ist alphabetisch
  sortierbar (Knopf über der Liste zeigt `A-Z` bzw. `Z-A`) und hat ein
  Suchfeld, das beim Tippen sofort filtert (`t` → alles mit t, `th` → weiter
  eingegrenzt). Sortierung und Filter wirken nur auf die Anzeige — die
  Profildatei bleibt unverändert, neue Profile werden weiterhin unten angehängt.
* **pCloud-Endpunkte:** Bei Protokoll WebDAV zeigt der Dialog die beiden
  richtigen Adressen (EU `https://ewebdav.pcloud.com`, US
  `https://webdav.pcloud.com`, beide Port 443).

**Behoben**

* „Hostadresse konnte nicht aufgelöst werden" bei Eingabe einer vollständigen
  Adresse wie `https://server/pfad`.
* HTTP 401 trotz richtigem Passwort — Ursache war der falsche pCloud-Endpunkt
  (US-Adresse bei einem EU-Konto).
* Leeres Remote-Fenster bei WebDAV (Auswertung der Serverantwort).

### 1.0.0 — 06.11.2026

Erste Fassung: Zwei-Panel-Oberfläche für FTP, FTPS, SFTP, SCP und WebDAV,
parallele Übertragungen mit Fortschrittsbalken, Warteschlange, Resume,
Schlüssel-Authentifizierung, Root-Rechte per sudo-SFTP, Import aus FileZilla
und WinSCP, integrierter Editor, Protokollfenster, PuTTY-Schnellzugriff.

---

*THoPoH FTP-Magic — Thomas Pohlmann — info@thopoh.de*
