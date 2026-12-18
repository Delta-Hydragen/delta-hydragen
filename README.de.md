# Delta HydraGen

[English](README.md)

> [!IMPORTANT]
> **Sperrfrist bis 20.12.2026, 12:00 Uhr MEZ (11:00 UTC).** Bitte Tests, Videos und Zahlen (zum Beispiel
> Messwerte) zu Delta HydraGen frühestens dann veröffentlichen.

> [!NOTE]
> **Vorabversion 0.1.0-beta.8.** Diese Version ist zum Testen vor der Veröffentlichung von 0.1.0. Es fehlt noch
> einiges, und es kann Fehler geben: [Bekannte Grenzen](BEKANNTE_GRENZEN.de.md).

1. [Was ist Delta HydraGen?](#was-ist-delta-hydragen)
2. [Systemanforderungen](#systemanforderungen)
3. [Herunterladen und installieren](#herunterladen-und-installieren)
4. [Erster Start](#erster-start)
5. [Werkzeuge und MCP-Server](#werkzeuge-und-mcp-server)
6. [Update](#update)
7. [Messwerte](#messwerte)
8. [Bekannte Grenzen](#bekannte-grenzen)
9. [Geplant](#geplant)
10. [Dokumente, Lizenz, Kontakt](#dokumente-lizenz-kontakt)

## Was ist Delta HydraGen?

Delta HydraGen ist eine Desktop-App für Windows und Linux. Sie lässt Sprachmodelle (KI-Modelle wie Qwen oder Gemma) auf
deiner eigenen NVIDIA-Grafikkarte laufen. Chats, Projekte und Modelle bleiben auf deinem Rechner; für einen Chat
braucht Delta kein Internet.

- **Erster Start:** Die App prüft Grafiktreiber und Karte, misst den Rechner kurz und schlägt Modelle vor, die passen.
- **Modelle:** Für jede Modelldatei rechnet die App, ob sie auf Grafikkarte und Arbeitsspeicher passt und wie schnell
  sie etwa schreibt. Modelle lädst du in der App von Hugging Face, oder du nimmst Dateien, die du schon hast (auch aus
  LM Studio, dem Hugging-Face-Cache oder Ollama).
- **Eigener Server:** Modelle mit dem Zeichen «Optimiert» rechnet der eigene Server von Delta HydraGen auf schnellen
  Wegen. Andere Modelle startet die App mit dem mitgelieferten llama.cpp; sie laufen dann langsamer («Nicht
  optimiert»).
- **Chat:** Antworten mit Messwerten (Tokens pro Sekunde, Zeit bis zum ersten Token), Bilder bei Modellen mit Bildteil,
  Dokumente (PDF, Word, Excel, PowerPoint) als Text.
- **Werkzeuge:** Fast alle Modelle im Katalog können im Web suchen, Seiten lesen, mit Office-Dateien arbeiten, Daten
  auswerten, Python in einer geschützten Umgebung ausführen, Text als Datei speichern und deine MCP-Server nutzen. Die
  App fragt, bevor eine deiner Dateien geändert wird.
- **Weiss, was es ist:** Das Modell kennt die App, das Modell, auf dem es gerade läuft, deinen Rechner, seine Werkzeuge
  und deine MCP-Server und sagt, wo du was einstellst. Im Expertenmodus lässt sich das abschalten.
- **Projekte:** eine Seite je Projekt mit Eingaben (Text, Bilder, PDF, Word, Excel, PowerPoint), die auf Wunsch jedem
  Chat des Projekts mitgegeben werden, gespeicherten Ausgaben und auf Wunsch einem eigenen Ordner.
- **Für andere Programme:** Schnittstellen im Stil von OpenAI und Anthropic, zum Beispiel für Claude Code; nur vom
  eigenen Rechner aus erreichbar.
- Hardware-Seite mit Bench, Statusleiste mit Live-Werten, Statistik je Anfrage mit CSV-Export, zehn Sprachen.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bilder/projektseite-de-dunkel.png">
  <img alt="Projektseite mit Chats, Ausgaben und Eingaben" src="bilder/projektseite-de-hell.png" width="800">
</picture>

## Systemanforderungen

| | |
| --- | --- |
| Betriebssystem | Windows 10 oder 11, 64 Bit (x64). Linux x86_64; Installation geprüft mit Ubuntu 22.04, 24.04 und 26.04. Kein macOS. |
| Grafikkarte | NVIDIA GeForce RTX 30, RTX 40 oder RTX 50 (Compute Capability 8.6, 8.9 oder 12.0) sowie die Profikarten derselben Generationen (z. B. RTX A4000, RTX 6000 Ada). Nicht unterstützt sind z. B. RTX 20, A100, H100 und GB10. Ohne passende Karte startet die App, aber kein Modell. |
| Grafiktreiber | NVIDIA ab 580.88 (Windows) bzw. ab 580.65.06 (Linux), also Treiberreihe 580 oder neuer. Ein CUDA Toolkit brauchst du nicht. Die App prüft den Treiber und sagt, was zu tun ist. |
| Grafikspeicher | Hängt vom Modell ab. Kleine Modelle (Qwen3.5-2B bis 9B) laufen schon auf Karten mit 8 GB. Das grosse Qwen4-35B-A3B läuft auf kleineren Karten in der kompakten Fassung (Q3). Qwen3.8-27B und Gemma 4 31B brauchen rund 24 GB. Die App rechnet für jede Datei, ob sie passt. |
| Arbeitsspeicher | 16 GB reichen für kleine Modelle. Für Qwen4-35B-A3B 32 GB: Teile des Modells liegen dann im Arbeitsspeicher. Volles Tempo ab rund 26 GiB frei; bei 22 bis 26 GiB frei etwa ein Viertel langsamer. |
| Platte | Je Modell 1,3 GB (Qwen3.5-2B) bis rund 37 GB (Qwen4-35B-A3B mit Bildteil). Dazu das Programm: unter Windows rund 380 MB, und rund 550 MB für llama.cpp, die die App nach der Installation im Hintergrund lädt. Eine SSD lädt Modelle deutlich schneller. |
| Internet | Für Modell-Downloads, die Suche auf Hugging Face, die Websuche im Chat, die Update-Prüfung und unter Windows 10 einmal für WebView2. Chats selbst brauchen kein Internet. |

## Herunterladen und installieren

Das Repo ist privat: Nimm die Einladung an (E-Mail von GitHub), melde dich bei GitHub an und öffne
[Releases](../../releases) → «Delta HydraGen 0.1.0-beta.8» (Vorabversion). Hier gibt es nur die Programme, keinen
Quellcode.

| System | Datei |
| --- | --- |
| Windows 10 und 11 | `Delta-HydraGen_0.1.0-beta.8_x64-setup.exe` (empfohlen; für deinen Benutzer, ohne Adminrechte). Die MSI-Dateien (`…_de-DE.msi`, `…_en-US.msi`) nur für die Verteilung mit Adminrechten. |
| Linux x86_64 | `delta-hydragen_0.1.0-beta.8_amd64.deb` oder `delta-hydragen_0.1.0-beta.8_amd64.AppImage` |
| alle | `SHA256SUMS` mit den Prüfsummen aller Dateien |

Die App bringt ihren Server mit; die Server-Pakete im Release brauchst du nicht eigens zu laden.

**Prüfsumme (optional).** Windows, PowerShell im Download-Ordner:
`Get-FileHash .\Delta-HydraGen_0.1.0-beta.8_x64-setup.exe -Algorithm SHA256`. Linux:
`sha256sum -c --ignore-missing SHA256SUMS`. Der Wert muss mit der Zeile in `SHA256SUMS` übereinstimmen.

**Windows.**

1. Warnt der Browser beim Herunterladen, die Datei im Menü «…» der Download-Liste mit «Beibehalten» behalten.
2. Datei doppelklicken. Die Programme sind noch nicht signiert; Windows zeigt deshalb «Der Computer wurde durch Windows
   geschützt». Klicke auf **«Weitere Informationen»** und dann auf **«Trotzdem ausführen»**.
3. Sprache wählen, Lizenzseite lesen und bestätigen.
4. Installationsordner: Die Vorgabe (`%LOCALAPPDATA%\Delta HydraGen`) passt meistens. **Wichtig:** Modelle, die du in
   der App lädst, landen im Unterordner `Modelle` dieses Ordners und brauchen viel Platz (bis rund 37 GB je Modell).
   Hat das Laufwerk C: wenig Platz, wähle hier ein anderes Laufwerk.
5. Fertigstellen; das Häkchen zum Starten ist gesetzt. Unter Windows 10 ohne WebView2 lädt das Installationsprogramm
   es nach (Internet nötig).

**Linux.**

- `.deb` (mit Eintrag im Anwendungsmenü): `sudo apt install ./delta-hydragen_0.1.0-beta.8_amd64.deb`, danach
  «Delta HydraGen» im Anwendungsmenü starten.
- AppImage (ohne Installation): `chmod +x delta-hydragen_0.1.0-beta.8_amd64.AppImage`, dann starten. Meldet sie einen
  Fehler mit FUSE: `sudo apt install libfuse2t64` (Ubuntu 24.04 und neuer) bzw. `libfuse2` (22.04), oder mit
  `--appimage-extract-and-run` starten.
- Unter Linux liegen Modelle in `~/modelle`.

Einzelheiten, auch zum Deinstallieren: [Anleitung](ANLEITUNG.de.md).

Die Bilder unten stammen aus einem Testlauf der Vorabversion: frisch installiert, echter Server, echtes Modell. Der
Testrechner hatte eine Karte mit 10 GB Grafikspeicher und 32 GB Arbeitsspeicher in einem schmalen Steckplatz (PCIe 3.0
×4); darum steht unten rechts «Testkarte», bei dir steht dort nichts.

## Erster Start

1. **«Das ist dein Rechner»:** Die App prüft Grafiktreiber und Karte und misst den Rechner kurz (ohne Modell, wenige
   Sekunden): Speicherbandbreite der Karte, PCIe, Arbeitsspeicher und Platte. Darunter steht eine Empfehlung für deinen
   Rechner. Passt beim Treiber etwas nicht, steht dort, was zu tun ist (zum Beispiel neuen Treiber von nvidia.com
   installieren). Danach «Weiter».

2. **«Wofür möchtest du Delta nutzen?»:** Gespräche, Programmieren (auch mit Claude Code), Lange Dokumente oder Mehrere
   Programme. Danach richtet sich die Empfehlung.
3. **«Modelle für diesen Rechner»:** die Startauswahl, gerechnet für deinen Rechner, mit geschätztem Tempo und Status.
   Klicke beim gewünschten Modell auf **«Herunterladen»**; den Fortschritt siehst du unter «Modelle» → «Downloads».
   Schon Modelle auf dem Rechner? «Ich habe schon Modelle» findet Dateien aus LM Studio, dem Hugging-Face-Cache und
   Ollama.

   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="bilder/erster-start-de-dunkel.png">
     <img alt="Erster Start: Modelle für diesen Rechner" src="bilder/erster-start-de-hell.png" width="800">
   </picture>

4. **Modell starten:** Unter «Modelle» → «Auf diesem Rechner» steht das geladene Modell mit derselben Rechnung wie
   vorher und dem Knopf **«Starten»**. Das erste Laden dauert etwas länger, weil die Datei von der Platte kommt.

   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="bilder/modelle-de-dunkel.png">
     <img alt="Modelle, Auf diesem Rechner: geladenes Modell mit Knopf Starten" src="bilder/modelle-de-hell.png" width="800">
   </picture>

5. **Chatten:** Steht oben links «Bereit», kannst du schreiben. Unter jeder Antwort stehen Tokens pro Sekunde und die
   Zeit bis zum ersten Token.

   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="bilder/chat-de-dunkel.png">
     <img alt="Chat mit Antwort, Tokens pro Sekunde und Zeit bis zum ersten Token" src="bilder/chat-de-hell.png" width="800">
   </picture>

Schliesst du das Fenster, läuft Delta im Infobereich weiter, damit andere Programme die Schnittstelle erreichen
(abschaltbar in den Einstellungen). Ganz beenden: Symbol im Infobereich → «Beenden».

## Werkzeuge und MCP-Server

- **Werkzeuge im Chat:** Qwen4-35B-A3B (auch in der kompakten Fassung Q3), Qwen3.8-27B, Gemma 4 31B und 26B-A4B,
  Qwen3.6-35B-A3B sowie Qwen3.5-9B, -4B und -2B können Werkzeuge nutzen. Ohne Werkzeuge bleibt nur Qwen3.6-12B. Die
  Websuche schaltest du im Chat mit der Weltkugel je Chat ein und aus; die Vorgabe für neue Chats und den Suchanbieter
  findest du unter **Einstellungen → Werkzeuge → «Werkzeuge und Websuche»**. Bekommt das laufende Modell keine
  Werkzeuge, ist «Web» gesperrt und sagt warum.
- **Text als Datei speichern:** Das Modell legt `.txt`, `.md`, `.csv` und `.json` an, im Projekt bei dessen Ausgaben,
  ohne Projekt im Ordner «Downloads». Die Karte bietet «Öffnen», «Ordner zeigen» und «Rückgängig».
- **MCP-Server:** **Einstellungen → Werkzeuge → «MCP-Server»**. «Server hinzufügen» für ein lokales Programm oder eine
  Adresse (HTTP); «Aus Claude übernehmen» liest die Einstellungen von Claude Desktop, Claude Code, Cursor und LM Studio
  auf diesem Rechner oder nimmt einen eingefügten Eintrag mit «mcpServers». Übernommene Server sind zuerst
  ausgeschaltet; schalte sie einzeln ein.
- **MCP aus dem Chat:** Fügst du einen Block «mcpServers» in den Chat ein, bietet die App «Als MCP-Server übernehmen»
  an, mit derselben Vorschau.
- **Rückfragen:** Reine Abfragen lokaler Server laufen ohne Bestätigung. Sonst fragt die App, mit «Für diesen Chat
  erlauben»; je Server gibt es «Diesem Server vertrauen». Trag nur Server ein, denen du vertraust: Ein MCP-Server
  bekommt alles, was das Modell beim Aufruf mitgibt.

Mehr in der [Anleitung](ANLEITUNG.de.md#7-werkzeuge-und-mcp-server).

## Update

- Delta sucht beim Start und einmal am Tag nach neuen Versionen (**Einstellungen → Allgemein → «Updates»**, «Anonyme
  Update-Prüfung», abschaltbar). Gesendet werden Version, System, eine grobe Kartenklasse, eine zufällige ID, Lizenz
  ja/nein und Firmenhinweis ja/nein; keine Namen, keine Dateien, die IP-Adresse wird nicht gespeichert. «Jetzt suchen»
  geht immer.
- Gibt es eine neue Version, steht oben links «Update verfügbar», und unter «Updates» erscheint neben «Jetzt suchen»
  der Knopf «Update durchführen», mit «Was ist neu» zum Aufklappen. App und Server werden gemeinsam aktualisiert und nur
  nach deinem Klick. Jedes Update ist signiert; Delta lehnt veränderte Dateien ab. Startet ein neuer Server nicht, geht
  Delta von selbst zur bisherigen Version zurück.
- Die Installation mit `setup.exe` und die AppImage aktualisieren sich selbst. MSI und `.deb` zeigen einen Link zur
  neuen Version; die installierst du wie die erste.
- Du kannst eine neue Version auch jederzeit von Hand über die bestehende Installation installieren.
- Modelle, Chats, Projekte und Einstellungen bleiben bei jedem Update erhalten.

## Messwerte

[Delta HydraGen im Vergleich](MESSWERTE.de.md): Messwerte gegen llama.cpp mit derselben Modelldatei, mit genauen
Versionen und Parametern. Wie gemessen wurde, steht im [Messprotokoll](MESSPROTOKOLL.de.md). Die Vergleiche wurden auf
einer RTX 5090 mit einer Leistungsgrenze von 400 W gemessen. **Absolute Werte der RTX 5090 bei voller Leistung
folgen.** Vor dem öffentlichen Start am 20.12.2026 wird die ganze Tafel mit dem aktuellen Release neu gemessen, auch die absoluten Werte der RTX 5090 bei voller Leistung.

## Bekannte Grenzen

Das Wichtigste; die ganze Liste steht unter [Bekannte Grenzen](BEKANNTE_GRENZEN.de.md).

- Die Windows-Programme sind noch nicht signiert, daher die Warnung von SmartScreen beim Installieren.
- Nur NVIDIA-Karten der Reihen RTX 30, 40 und 50 (und die Profikarten dieser Generationen); kein macOS.
- Delta hält ein Modell zur gleichen Zeit; ein Wechsel startet den Server neu.
- Modelle mit «Nicht optimiert» laufen über llama.cpp und sind langsamer als optimierte. Gemma 4 läuft in der App
  derzeit über llama.cpp.
- Ohne Werkzeuge bleibt nur Qwen3.6-12B.
- Das Tempo in den Listen ist eine Schätzung aus der Messung beim ersten Start.
- Die Sprachen ausser Deutsch und Englisch hat ein KI-Modell übersetzt; Hinweise auf holprige Stellen helfen.

## Geplant

- Ist die Systemsprache keine Sprache der App, startet die App auf Englisch statt auf Deutsch. (Die Sprache oder «Wie das System» lässt sich schon heute in den Einstellungen wählen.)
- Absolute Messwerte der RTX 5090 bei voller Leistung ([Messwerte](#messwerte)).

## Dokumente, Lizenz, Kontakt

- [Anleitung](ANLEITUNG.de.md): Installation, erster Start, Modelle, Chat, Projekte, Werkzeuge und MCP, Claude Code
  und andere Programme, Updates, Daten, Deinstallieren
- [Bekannte Grenzen](BEKANNTE_GRENZEN.de.md)
- [Rückmeldung](RUECKMELDUNG.de.md): wo und wie du Fehler und Wünsche meldest
- [Messwerte](MESSWERTE.de.md) und [Messprotokoll](MESSPROTOKOLL.de.md)
- [Änderungen](CHANGELOG.de.md)
- [Lizenz](LIZENZ.de.md)

**Lizenz.** Siehe [Lizenz](LIZENZ.de.md) (englisch: [LICENSE](LICENSE)). Modelle sind nicht enthalten; für sie gelten ihre eigenen Lizenzen. Komponenten
Dritter und ihre Lizenzen stehen in der App unter «Über Delta HydraGen».

**Kontakt.** Fehler und Wünsche am liebsten als Issue ([Rückmeldung](RUECKMELDUNG.de.md)). Sonst per E-Mail an
[swissgiant@deltahydragen.com](mailto:swissgiant@deltahydragen.com).
