<p align="center">
  <img alt="Delta HydraGen" src="delta-hydragen-logo.svg" width="480">
</p>

# Delta HydraGen

[English](README.md)

> [!IMPORTANT]
> **Sperrfrist bis 20.12.2026, 12:00 Uhr MEZ (11:00 UTC).** Bitte Tests, Videos und Zahlen (zum Beispiel
> Messwerte) zu Delta HydraGen frühestens dann veröffentlichen.

> [!NOTE]
> **Vorabversion 0.1.0-beta.8.** Diese Version ist zum Testen vor der Veröffentlichung von 0.1.0. Es fehlt noch
> einiges, und es kann Fehler geben: [Bekannte Grenzen](KNOWN_LIMITATIONS.de.md).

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
  <source media="(prefers-color-scheme: dark)" srcset="images/project-page-de-dark.png">
  <img alt="Projektseite mit Chats, Ausgaben und Eingaben" src="images/project-page-de-light.png" width="800">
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

Einzelheiten, auch zum Deinstallieren: [Anleitung](USER_GUIDE.de.md).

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
     <source media="(prefers-color-scheme: dark)" srcset="images/first-start-de-dark.png">
     <img alt="Erster Start: Modelle für diesen Rechner" src="images/first-start-de-light.png" width="800">
   </picture>

4. **Modell starten:** Unter «Modelle» → «Auf diesem Rechner» steht das geladene Modell mit derselben Rechnung wie
   vorher und dem Knopf **«Starten»**. Das erste Laden dauert etwas länger, weil die Datei von der Platte kommt.

   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="images/models-de-dark.png">
     <img alt="Modelle, Auf diesem Rechner: geladenes Modell mit Knopf Starten" src="images/models-de-light.png" width="800">
   </picture>

5. **Chatten:** Steht oben links «Bereit», kannst du schreiben. Unter jeder Antwort stehen Tokens pro Sekunde und die
   Zeit bis zum ersten Token.

   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="images/chat-de-dark.png">
     <img alt="Chat mit Antwort, Tokens pro Sekunde und Zeit bis zum ersten Token" src="images/chat-de-light.png" width="800">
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

Mehr in der [Anleitung](USER_GUIDE.de.md#7-werkzeuge-und-mcp-server).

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

Delta HydraGen gegen llama.cpp mit derselben Modelldatei, bei Qwen4 in NVFP4 gegen Basalt in seinem eigenen Format.
Die Tabellen zeigen ausgewählte Zeilen. Alle 69 Zeilen der RTX 5090 mit allen Fussnoten, die RTX 4070 Ti (12 GB,
Linux) und alle Stärken stehen unter [Messwerte](BENCHMARKS.de.md), das Verfahren im
[Messprotokoll](MEASUREMENT_PROTOCOL.de.md).

- RTX 5090 mit einer Leistungsgrenze von 400 W unter Windows 11, die Anzeige auf derselben Karte; llama.cpp Version
  b13050.
- Qwen4-35B-A3B gegen llama.cpp (die ersten beiden Tabellen) und gegen Basalt (die letzte Tabelle): gemessen am
  18.12.2026 mit dem ausgelieferten Server (Server von 0.1.0-beta.8). Die übrigen Tabellen: gemessen zwischen dem 12.
  und 18.12.2026 mit den Delta-Servern dieser Tage.
- Faktor > 1 heisst Delta vorn (Tokens/s: Delta ÷ anderes Programm; Zeiten und KL-Abstand: anderes Programm ÷ Delta).
  «vorläufig»: noch nicht endgültig.
- Deltas eigene Werte der RTX 5090 bei voller Leistung (600 W) stehen in den [Messwerten](BENCHMARKS.de.md),
  Abschnitt 4: nur Delta, ohne Faktoren gegen andere Programme.

**Qwen4-35B-A3B UD-Q4_K_XL** (RTX 5090)

Server von 0.1.0-beta.8 (der ausgelieferte Server), gemessen am 18.12.2026, RTX 5090 mit 400 W, llama.cpp b13050 mit
derselben Datei, dieselbe CPU-Hälfte (16 logische Kerne), Median aus 3 Läufen, abwechselnd gemessen. Alle Zeilen
gültig.

| Disziplin | Delta HydraGen | llama.cpp | Faktor |
|---|---:|---:|---:|
| Laden warm bis zur ersten Antwort (s) | 3,41 | 8,55 | 2,51× |
| Prefill 2K (Tok/s) | 19 379 | 13 606 | 1,42× |
| Prefill 16K (Tok/s) | 17 790 | 12 258 | 1,45× |
| Prefill 16K: Zeit bis zum ersten Token (ms) | 945 | 1 360 | 1,44× |
| Prefill 128K (Tok/s) ¹ | 15 455 | 10 581 | 1,46× |
| Prefill 16K streng kalt, nach Neustart (Tok/s) | 15 076 | 6 750 | 2,23× |
| Schreiben, 1 Agent, mit Entwurf (Tok/s) ² | 477,7 | 246,7 | 1,94× |
| Fertige Antwort 16K → 1 024 Tokens (s) | 2,54 | 4,94 | 1,94× |
| Schreiben nach 64K-Prompt (Tok/s) ² ³ | 458,0 | 212,5 | 2,15× |
| 8 Agents gleichzeitig (Tok/s) ² | 1 321 | 730,6 | 1,81× |
| 32 Agents gleichzeitig (Tok/s) ² | 1 892 | 1 064 | 1,78× |

¹ 2 560 MiB der Karte für beide Programme durch Ballast belegt.

² Delta mit Entwurf (MTP); llama.cpp der bessere seiner beiden Arme (mit bzw. ohne Entwurf). Bei 32 Agents sind alle 32 Anfragen gleichzeitig bedient, mit Entwurf.

³ Faktor aus den ungerundeten Werten (2,1548).

**Vorgabe-Modell der App: Qwen4-35B-A3B Uncensored von huihui-ai, UD-IQ4_XS** (RTX 5090)

Delta so gestartet, wie die App es startet (2 Plätze, Kontext 360 448 je Platz, K/V int8, MTP-Entwurf, mit Bildteil),
llama.cpp b13050 in seiner besten Einstellung (dieselbe Datei mit Bildteil, 1 Platz mit Kontext 360 448). Server von
0.1.0-beta.8, abwechselnd gemessen am 18.12.2026, RTX 5090 mit 400 W; Median aus 2 Läufen (Delta) und 3 Läufen
(llama.cpp), alle gültig.

| Disziplin | Delta HydraGen | llama.cpp, beste Einstellung | Faktor |
|---|---:|---:|---:|
| Laden warm bis zur ersten Antwort (s) ¹ | 3,76 | 9,98 | 2,66× |
| Chat, 1 Unterhaltung (Tok/s) | 474,9 | 200,6 | 2,37× |

¹ Faktor aus den ungerundeten Werten.

**Qwen3.8-27B UD-Q4_K_XL** (RTX 5090)

| Disziplin | Delta HydraGen | llama.cpp | Faktor | Status |
|---|---:|---:|---:|---|
| Laden warm bis zur ersten Antwort (s) | 3,53 | 6,33 | 1,79× |  |
| Prefill 2K (Tok/s) | 3 965,6 | 3 773,4 | 1,05× |  |
| Prefill 16K (Tok/s) | 3 525,3 | 3 308,8 | 1,07× |  |
| Gleicher Anfang nochmals: Zeit bis zum ersten Token (ms) | 47,4 | 696,3 | 14,69× |  |
| Schreiben, 1 Agent, mit Entwurf (Tok/s) | 203,1 | 158,2 | 1,28× |  |
| Fertige Antwort 2K → 512 Tokens (s) | 2,42 | 3,3 | 1,36× |  |
| 8 Agents gleichzeitig (Tok/s) | 755,4 | 664,6 | 1,14× |  |
| 32 Agents gleichzeitig (Tok/s) ¹ | 1 107,3 | 860,0 | 1,29× |  |
| Grösster Kontext für 1 Agent auf der Karte (Tokens) ² | 131 072 | 131 072 | 1,00× | vorläufig |

¹ Delta ohne Entwurf.

² 1 Agent, Kontext gefüllt; zählt nur, solange das Schreiben höchstens 25 % langsamer ist.

**Gemma 4 31B** (RTX 5090). In 0.1.0-beta.8 rechnet die App Gemma 4 noch über llama.cpp; über Delta in einer kommenden Version.

Hinweis zu beiden Gemma-4-Tabellen: Alle Zeilen ausser «Laden kalt» und dem KL-Abstand sind gemessen vor der Korrektur
des Messwerkzeugs vom 18.12.2026 (llama.cpp lief dabei auf 4 statt 16 Kernen); bei Qwen4 auf der 5090 ohne Einfluss
bestätigt, für Gemma 4 noch nicht nachgemessen.

| Disziplin | Delta HydraGen | llama.cpp | Faktor | Status |
|---|---:|---:|---:|---|
| Prefill 2K (Tok/s) | 2 842,1 | 2 501,7 | 1,14× |  |
| Prefill 16K (Tok/s) ¹ | 2 626,2 | 2 542,5 | 1,03× | vorläufig |
| Schreiben, 1 Agent, mit Entwurf (Tok/s) | 151,9 | 139,0 | 1,09× |  |
| Fertige Antwort 2K → 512 Tokens (s) | 2,97 | 3,97 | 1,34× |  |
| 8 Agents gleichzeitig (Tok/s) ² | 376,9 | 361,2 | 1,04× |  |
| Abstand zum Original (KL, Satz 512) | 0,1367 | 0,1762 | 1,29× |  |

¹ Delta-Server mit dem neuen Prefill-Umbau, noch nicht in einem ausgelieferten Server-Paket (kommt mit dem nächsten).

² Delta-Server mit dem Umbau aus dem Server-Paket vom 18.12.2026 (in beta.8 enthalten); llama.cpp mit seiner schnelleren Einstellung (ohne Entwurf).

**Gemma 4 26B-A4B** (RTX 5090)

| Disziplin | Delta HydraGen | llama.cpp | Faktor | Status |
|---|---:|---:|---:|---|
| Laden kalt bis zur ersten Antwort (s) | 8,671 | 9,236 | 1,07× |  |
| Prefill 2K (Tok/s) | 15 905,8 | 11 417,9 | 1,39× |  |
| Schreiben, 1 Agent, mit Entwurf (Tok/s) | 353,3 | 339,8 | 1,04× |  |
| Fertige Antwort 2K → 512 Tokens (s) ¹ | 1,563 | 1,718 | 1,10× |  |
| 8 Agents gleichzeitig (Tok/s) ² | 696,1 | 665,0 | 1,05× |  |
| Abstand zum Original (KL, Satz 512) ³ | 0,3376 | 0,3591 | 1,06× | vorläufig |

¹ Delta-Server mit dem Umbau aus dem Server-Paket vom 18.12.2026 (in beta.8 enthalten).

² llama.cpp mit seiner schnelleren Einstellung (ohne Entwurf).

³ Genauigkeitsprüfung mit 128 Texten; der 16K-Teil folgt.

**Qwen4 mit Bildteil gegen Basalt** in seinem eigenen Format (bf16 mit NVFP4-Experten, K/V int8). Deltas
NVFP4-Linie für die RTX 50 bietet die App noch nicht an ([Bekannte Grenzen](KNOWN_LIMITATIONS.de.md)).

Bedingungen: Basalt Commit 9c51e137 (`v0.6.2-560-g9c51e137`, 4.12.2026, von github.com/jesdga95/basalt, selbst
gebaut unter Windows); Qwen4-35B-A3B als Basalt-Paket aus den bf16-Gewichten mit Basalts eigenen NVFP4-Experten,
K/V int8, MTP-Entwurf nach Vorgabe. Delta: Server von 0.1.0-beta.8 auf derselben Linie mit NVFP4-Experten. RTX 5090
mit Leistungsgrenze 400 W, PCIe Gen5 x16, Treiber 621.40, Windows; beide Programme auf derselben CPU-Hälfte
(16 logische Kerne). Abwechselnd gemessen am 18.12.2026, Median aus 3 Läufen, alle Zeilen gültig. Über alle 17 Zeilen
ist Delta in 15 vorn, in einer gleichauf (Prefill 128K), und in einer liegt Basalt vorn (fertige Antwort 16K, 0,96×).

| Disziplin | Delta HydraGen | Basalt | Faktor |
|---|---:|---:|---:|
| Laden warm bis zur ersten Antwort (s) | 4,57 | 10,81 | 2,37× |
| Prefill 2K (Tok/s) | 19 246 | 12 972 | 1,48× |
| Prefill 128K (Tok/s) ¹ | 17 373 | 16 901 | 1,03× |
| Prefill 16K streng kalt, nach Neustart (Tok/s) | 16 132 | 7 811 | 2,07× |
| Schreiben, 1 Agent, mit Entwurf (Tok/s) | 540,3 | 521,3 | 1,04× |
| Fertige Antwort 16K → 1 024 Tokens (s) ² | 2,14 | 2,06 | 0,96× |
| 8 Agents gleichzeitig, mit Entwurf (Tok/s) | 1 373 | 1 037 | 1,32× |

¹ Gleichauf: Die Spannen der drei Läufe überlappen, ein Unterschied ist also nicht belegt. Für beide Programme waren 2 560 MiB der Karte fremd belegt.

² Hier liegt Basalt vorn: 2,06 statt 2,14 s (Faktor 0,96×); die Spannen der drei Läufe überlappen nicht.

### ⚡ Volle Leistung · 600 W

Nur Delta HydraGen: die RTX 5090 ohne Leistungsgrenze (600 W) gegen dieselbe Messung mit 400 W, gemessen am
18.12.2026 mit dem Server von 0.1.0-beta.8, Median aus 3 Läufen. Die Vergleiche mit llama.cpp und Basalt oben gelten
mit 400 W.

| Disziplin | 600 W | 400 W | Gewinn |
|---|---:|---:|---|
| Prefill 16K (Tok/s) | 21 348 | 17 790 | `███████░░░` +20 % |
| Prefill 16K: Zeit bis zum ersten Token (ms) | 790 | 945 | `███████░░░` +20 % |
| Prefill 64K (Tok/s) | 19 966 | 15 729 | `█████████░` +27 % |
| Prefill 128K (Tok/s) | 18 709 | 15 455 | `███████░░░` +21 % |
| Fertige Antwort 64K → 512 Tokens (s) | 4,38 | 5,18 | `██████░░░░` +18 % |
| 16 Agents gleichzeitig (Tok/s) | 1 887 | 1 706 | `████░░░░░░` +11 % |
| 32 Agents gleichzeitig (Tok/s) | 2 107 | 1 892 | `████░░░░░░` +11 % |
| Schreiben, 1 Agent, mit Entwurf (Tok/s) | 485,1 | 477,7 | `█░░░░░░░░░` +2 % |

Gewinn = wie viel schneller mit 600 W als mit 400 W; bei Zeiten (ms, s) die Zeit mit 400 W geteilt durch die mit 600 W.
Volle Leistung lohnt sich vor allem im Prefill (+5 bis +27 %) und bei vielen Agents (+11 %); ein Agent und 8 Agents
gewinnen nur 1 bis 2 %. Laden steht nur mit 400 W da. Alle 19 Zeilen: [Messwerte, Abschnitt 4](BENCHMARKS.de.md#4-absolute-werte-der-rtx-5090-bei-voller-leistung).

**Neu**

- **Vorgabe-Modell ganz auf der Karte: ≈ 450 Tok/s.** Qwen4-35B-A3B Uncensored von huihui-ai (UD-IQ4_XS) auf einer
  RTX 5090 (400 W), gemessen so, wie die App startet (17.12.2026).
- **Werkzeuge mit dem Vorgabe-Modell: 9 von 9.** Werkzeug-Echtprobe über die App auf einer RTX A4000 (Windows) und auf
  einer RTX 4070 Ti (Linux) (17.12.2026).
- **Vorgabe-Modell auf 12 GB unter Linux: 120,6 Tok/s.** RTX 4070 Ti mit MTP (17.12.2026).
- **Geprüft gegen die Originalgewichte: so genau wie llama.cpp.** KL-Abstand zum BF16-Original in keinem Fall
  schlechter als llama.cpp (17.12.2026).

**Stärken**

- **Qwen4 mit nur 10 GB: 5,2×.** UD-Q3_K_XL auf einer RTX 4070 Ti, auf 10 240 MiB begrenzt (Linux): 113,8 statt
  22,0 Tok/s mit llama.cpp und derselben Datei.
- **Qwen4 auf 12 GB: 5,0×.** UD-Q3_K_XL auf einer RTX 4070 Ti mit 12 GB (Linux): 119,9 statt 23,8 Tok/s.
- **Gemma 4 26B auf echten 8- und 10-GB-Karten: 1,7×.** RTX 4070 Ti, auf 8 192 bzw. 10 240 MiB begrenzt (Linux):
  39,6 bzw. 46,4 statt 22,8 bzw. 31,1 Tok/s.
- **Entwurf ohne Nebenwirkung: 24 von 24.** Antworten mit MTP-Entwurf sind bei T 0 identisch mit denen ohne Entwurf
  (llama.cpp: 12 von 24).
- **Nicht nur Blackwell: RTX 30, 40, 50.** Basalt läuft nur auf NVIDIA Blackwell; Delta rechnet auch auf RTX 30 und
  40, geprüft auf RTX A4000 und RTX 4070 Ti, unter Windows und Linux.

Weitere Stärken, jede mit ihren Bedingungen: [Messwerte](BENCHMARKS.de.md).

## Bekannte Grenzen

Das Wichtigste; die ganze Liste steht unter [Bekannte Grenzen](KNOWN_LIMITATIONS.de.md).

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

## Dokumente, Lizenz, Kontakt

- [Anleitung](USER_GUIDE.de.md): Installation, erster Start, Modelle, Chat, Projekte, Werkzeuge und MCP, Claude Code
  und andere Programme, Updates, Daten, Deinstallieren
- [Bekannte Grenzen](KNOWN_LIMITATIONS.de.md)
- [Rückmeldung](FEEDBACK.de.md): wo und wie du Fehler und Wünsche meldest
- [Messwerte](BENCHMARKS.de.md) und [Messprotokoll](MEASUREMENT_PROTOCOL.de.md)
- [Änderungen](CHANGELOG.de.md)
- [Lizenz](LICENSE.de.md)

**Lizenz.** Siehe [Lizenz](LICENSE.de.md) (englisch: [LICENSE](LICENSE)). Modelle sind nicht enthalten; für sie gelten ihre eigenen Lizenzen. Komponenten
Dritter und ihre Lizenzen stehen in der App unter «Über Delta HydraGen».

**Kontakt.** Fehler und Wünsche am liebsten als Issue ([Rückmeldung](FEEDBACK.de.md)). Sonst per E-Mail an
[swissgiant@deltahydragen.com](mailto:swissgiant@deltahydragen.com).
