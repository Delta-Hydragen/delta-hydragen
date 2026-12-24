<p align="center">
  <img alt="Delta HydraGen" src="delta-hydragen-logo.svg" width="480">
</p>

# Delta HydraGen

[English](README.md)

> [!NOTE]
> **Vorabversion 0.1.0-beta.12.** Diese Version ist zum Testen vor der Veröffentlichung von 0.1.0. Es fehlt noch
> einiges, und es kann Fehler geben: [Bekannte Grenzen](KNOWN_LIMITATIONS.de.md).

> [!IMPORTANT]
> **Muse Glimmer 1.5 30B läuft direkt über Delta HydraGen,** vorerst nur mit Text und ohne Werkzeuge: UD-Q4_K_XL auf
> Karten ab 24 GB, auf 16 GB UD-IQ3_XXS (empfohlen) oder UD-Q3_K_XL. Auf 16 GB passt der Entwerfer nur neben UD-IQ3_XXS,
> und nur, wenn sonst fast nichts Grafikspeicher belegt. Mit angeschlossenem Bildschirm, unter Linux und meist auch auf
> RTX 40 und RTX 50 läuft das Modell dort ohne ihn und schreibt langsamer (gerechnet, nicht gemessen). Auf Karten mit 12
> GB und weniger läuft es ab Werk nicht über Delta. Auf einer RTX 5090 liest Delta Prompts mit derselben Datei im Mittel
> über acht Texte 1,02–1,04× so schnell wie llama.cpp. Alle Werte je Disziplin und Karte stehen in der
> [Messtafel](benchmarks/v0.1.0-beta.12/README.de.md); ausser denen zum Lesen sind sie vorläufig.
>
> **Gemma 4 läuft direkt über Delta HydraGen:** E2B, E4B, 12B, 26B-A4B und 31B rechnet Deltas eigener Server, mit Text
> und Bildern. Das gilt für Dateien in Q4_K, Q5_K, Q6_K und Q8_0; kleinere (Q3, Q2) startet die App unter Windows mit
> llama.cpp. Bekannt: Bei 12B, 26B-A4B und 31B rundet Delta Zwischenwerte auf 8 Bit, an manchen Stellen kann darum ein
> anderes Wort stehen. Langsamer als in 0.1.0-beta.11: 26B-A4B höchstens mit mehreren Chats.

**Genauigkeit im Vergleich mit llama.cpp**

Delta HydraGen und llama.cpp (b13050) rechnen dieselbe Modelldatei; beide werden mit einer genaueren Vorlage verglichen,
die unter der Tabelle steht. **KL:** Abstand zur Vorlage, kleiner ist besser. **Top-1:** wie oft das wahrscheinlichste
nächste Token gleich ist.

| Modelldatei | KL Delta | KL llama.cpp | Top-1 Delta | Top-1 llama.cpp |
|---|---:|---:|---:|---:|
| Qwen4-35B-A3B UD-Q4_K_XL (unsloth) | 0,0730 | 0,0737 | 90,14 % | 90,33 % |
| Qwen4-35B-A3B Uncensored UD-IQ4_XS (huihui-ai) | 0,1245 | 0,1255 | 87,73 % | 88,01 % |
| Qwen4-35B-A3B Q4_K_M (dealignai) | 0,1538 | 0,1529 | 86,53 % | 86,19 % |
| Qwen4-35B-A3B IQ3_XXS (Heretic) | 0,4238 | 0,4257 | 77,62 % | 77,61 % |

Verglichen mit den BF16-Originalgewichten von Qwen4-35B-A3B; 128 Textabschnitte zu 512 Tokens, Code und Fliesstext nicht
getrennt. RTX 5090, Delta HydraGen Stand 17.12.2026 (vor beta.12) im Vorgabe-Weg mit K/V int8, llama.cpp mit seiner
Vorgabe K/V f16. Drei der vier Dateien (huihui-ai, dealignai, Heretic) stammen von veränderten Fassungen des Modells.
Ihr Abstand zum Original enthält auch diese Veränderung, bei beiden Programmen gleich. Beim KL-Abstand ist bei keiner der
vier Dateien ein Unterschied belegt. Beim Top-1 gehen zwei Unterschiede über die Messstreuung hinaus: Mit UD-IQ4_XS
liegt llama.cpp 0,28 Punkte vorn, mit Q4_K_M Delta 0,34 Punkte.

**Muse Glimmer 1.5 30B:** Wie genau Delta bei diesem Modell gegenüber llama.cpp rechnet, prüfen wir am fertigen Paket noch nach.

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
  Wegen. Andere Modelle startet die App unter Windows mit dem mitgelieferten llama.cpp; sie laufen dann langsamer («Nicht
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

## Neu in 0.1.0-beta.12

- **Muse Glimmer 1.5 30B über Delta:** Das Modell steht in der Modellauswahl und läuft über Deltas eigenen Server, nur mit
  Text und auf Wunsch mit einem Entwerfer, der es schneller schreiben lässt.
- **Aus früheren Antworten schneller schreiben:** hilft, wenn sich Antworten ähneln; in den Einstellungen abschaltbar.
- **Neuer MTP-Kopf für Qwen4-35B-A3B:** Die App prüft deine Dateien und empfiehlt den neuen Kopf, wo noch der alte läuft.
- **«Mit llama.cpp starten»:** wird unter Windows angeboten, wo ein Modell mit Delta nicht passt, llama.cpp es aber starten kann.
- **Heller Modus mit weicheren Farben;** ein frischer Start öffnet weiterhin dunkel.
- **Behoben:** «Denken» ausschalten bei langen Chat-Vorlagen; Kontext und Speicher in der Anzeige stimmen mit dem Start überein.
- Alle Änderungen: [Release-Notizen](RELEASE_NOTES_0.1.0-beta.12.de.md).

## Systemanforderungen

| | |
| --- | --- |
| Betriebssystem | Windows 10 oder 11, 64 Bit (x64). Linux x86_64; Installation geprüft mit Ubuntu 22.04, 24.04 und 26.04. Unter Linux braucht es einen Schlüsselbund (Secret Service, zum Beispiel `gnome-keyring`) für Lizenzschlüssel und Tokens. Noch kein macOS, siehe [Geplant](#geplant). |
| Grafikkarte | NVIDIA GeForce RTX 30, RTX 40 oder RTX 50 (Compute Capability 8.6, 8.9 oder 12.0) sowie die Profikarten derselben Generationen (z. B. RTX A4000, RTX 6000 Ada). Nicht unterstützt sind z. B. RTX 20, A100, H100 und GB10. Ohne passende Karte startet die App, aber kein Modell. |
| Grafiktreiber | NVIDIA ab 580.88 (Windows) bzw. ab 580.65.06 (Linux), also Treiberreihe 580 oder neuer. Ein CUDA Toolkit brauchst du nicht. Die App prüft den Treiber und sagt, was zu tun ist. |
| Grafikspeicher | Hängt vom Modell ab. Kleine Modelle (Qwen3.5-2B bis 9B) laufen schon auf Karten mit 8 GB. Das grosse Qwen4-35B-A3B läuft auf kleineren Karten in der kompakten Fassung (Q3). Muse Glimmer 1.5 30B läuft ab 16 GB (UD-IQ3_XXS oder UD-Q3_K_XL); UD-Q4_K_XL braucht 24 GB. Qwen3.8-27B und Gemma 4 31B brauchen rund 24 GB. Die App rechnet für jede Datei, ob sie passt. |
| Arbeitsspeicher | 16 GB reichen für kleine Modelle. Für Qwen4-35B-A3B 32 GB: Teile des Modells liegen dann im Arbeitsspeicher. Volles Tempo ab rund 26 GiB frei; bei 22 bis 26 GiB frei etwa ein Viertel langsamer. |
| Platte | Je Modell 1,3 GB (Qwen3.5-2B) bis rund 37 GB (Qwen4-35B-A3B mit Bildteil). Dazu das Programm: unter Windows rund 380 MB, und rund 550 MB für llama.cpp (nur unter Windows), die die App nach der Installation im Hintergrund lädt. Eine SSD lädt Modelle deutlich schneller. |
| Internet | Für Modell-Downloads, die Suche auf Hugging Face, die Websuche im Chat, die Update-Prüfung und unter Windows 10 einmal für WebView2. Chats selbst brauchen kein Internet. |

## Geplant

- **Im Test, in 0.1.0-beta.12 noch nicht enthalten:**
  - **Intel Arc:** Delta läuft in unserem Labor schon auf einer Intel Arc Pro B70. Die Unterstützung ist im Test und
    für die nächste Beta geplant.
  - **NVIDIA GB10 (ASUS Ascent GX10):** Wir arbeiten an einem eigenen Bau für ARM. Erste Modelle laufen schon auf dem
    Gerät.
- **Weitere Plattformen, noch ohne Termin:** Apple Silicon (Mac) und AMD-Grafikkarten sind geplant. Heute läuft
  Delta HydraGen auf NVIDIA RTX 30, 40 und 50 unter Windows und Linux.
- **Wir arbeiten daran (Modelle), noch ohne Termin und ohne Messwerte:**
  - **Mistral NemoChonk Nano 95B-A7B Preview** (MoE, 6,7B aktiv, rund 59 GiB, Experten in MXFP4): in Arbeit; Ziel
    ist die RTX 5090 mit Experten im Arbeitsspeicher.
- Ist die Systemsprache keine Sprache der App, startet die App auf Englisch statt auf Deutsch. (Die Sprache oder «Wie das System» lässt sich schon heute in den Einstellungen wählen.)

## Herunterladen und installieren

Öffne [Releases](../../releases) → «Delta HydraGen 0.1.0-beta.12» (Vorabversion) und lade die Datei für dein System
herunter. Du brauchst weder eine Einladung noch ein GitHub-Konto. Hier gibt es nur die Programme, keinen Quellcode.

| System | Datei |
| --- | --- |
| Windows 10 und 11 | `Delta-HydraGen_0.1.0-beta.12_x64-setup.exe` (empfohlen; für deinen Benutzer, ohne Adminrechte). Die MSI-Dateien (`…_de-DE.msi`, `…_en-US.msi`) nur für die Verteilung mit Adminrechten. |
| Linux x86_64 | `delta-hydragen_0.1.0-beta.12_amd64.deb` oder `delta-hydragen_0.1.0-beta.12_amd64.AppImage` |
| alle | `SHA256SUMS` mit den Prüfsummen aller Dateien |

Die App bringt ihren Server mit; die Server-Pakete im Release brauchst du nicht eigens zu laden.

**Prüfsumme (optional).** Windows, PowerShell im Download-Ordner:
`Get-FileHash .\Delta-HydraGen_0.1.0-beta.12_x64-setup.exe -Algorithm SHA256`. Linux:
`sha256sum -c --ignore-missing SHA256SUMS`. Der Wert muss mit der Zeile in `SHA256SUMS` übereinstimmen.

**Windows.**

1. Warnt der Browser beim Herunterladen, die Datei im Menü «…» der Download-Liste mit «Beibehalten» behalten.
2. Datei doppelklicken. Die Programme sind signiert (Herausgeber: Kohler Consulting). Zeigt Windows trotzdem «Der Computer
   wurde durch Windows geschützt», klicke auf **«Weitere Informationen»** und dann auf **«Trotzdem ausführen»**.
3. Sprache wählen, Lizenzseite lesen und bestätigen.
4. Installationsordner: Die Vorgabe (`%LOCALAPPDATA%\Delta HydraGen`) passt meistens. **Wichtig:** Modelle, die du in
   der App lädst, landen im Unterordner `Modelle` dieses Ordners und brauchen viel Platz (bis rund 37 GB je Modell).
   Hat das Laufwerk C: wenig Platz, wähle hier ein anderes Laufwerk.
5. Fertigstellen; das Häkchen zum Starten ist gesetzt. Unter Windows 10 ohne WebView2 lädt das Installationsprogramm
   es nach (Internet nötig).

**Linux.**

- `.deb` (mit Eintrag im Anwendungsmenü): `sudo apt install ./delta-hydragen_0.1.0-beta.12_amd64.deb`, danach
  «Delta HydraGen» im Anwendungsmenü starten.
- AppImage (ohne Installation): `chmod +x delta-hydragen_0.1.0-beta.12_amd64.AppImage`, dann starten. Meldet sie einen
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
  Qwen3.6-35B-A3B sowie Qwen3.5-9B, -4B und -2B können Werkzeuge nutzen. Ohne Werkzeuge bleibt nur Qwen3.6-12B; für Muse Glimmer 1.5 30B sind sie noch nicht freigegeben und darum aus. Die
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
Die Tabellen zeigen ausgewählte Zeilen. Alle 69 Zeilen, die allein auf der RTX 5090 gemessen sind, mit allen Fussnoten, die zurückgezogenen Werte der RTX 4070 Ti (12 GB,
Linux) und alle Stärken stehen unter [Messwerte](BENCHMARKS.de.md), das Verfahren im
[Messprotokoll](MEASUREMENT_PROTOCOL.de.md).

- RTX 5090 mit einer Leistungsgrenze von 400 W unter Windows 11, die Anzeige auf derselben Karte; llama.cpp Version
  b13050.
- Messrechner: Windows mit AMD Ryzen 9 9950X3D2 (16 Kerne) und 192 GB RAM (RTX 5090); Linux mit AMD Ryzen 9 5900X
  (12 Kerne) und 128 GB RAM (RTX 4070 Ti). Einzelheiten: [Messprotokoll](MEASUREMENT_PROTOCOL.de.md).
- Qwen4-35B-A3B gegen llama.cpp (die ersten beiden Tabellen) und gegen Basalt (die letzte Tabelle): gemessen am
  18.12.2026 mit dem Server von 0.1.0-beta.8 (0.1.0-beta.9 und 0.1.0-beta.10 liefern neuere Server mit; Antworten unverändert). Die übrigen Tabellen: gemessen zwischen dem 12.
  und 18.12.2026 mit den Delta-Servern dieser Tage.
- Faktor > 1 heisst Delta vorn (Tokens/s: Delta ÷ anderes Programm; Zeiten und KL-Abstand: anderes Programm ÷ Delta).
  «vorläufig»: noch nicht endgültig.
- Deltas eigene Werte der RTX 5090 bei voller Leistung (600 W) stehen in den [Messwerten](BENCHMARKS.de.md),
  Abschnitt 4: nur Delta, ohne Faktoren gegen andere Programme.

**Qwen4-35B-A3B UD-Q4_K_XL** (RTX 5090)

Server von 0.1.0-beta.8, gemessen am 18.12.2026, RTX 5090 mit 400 W, llama.cpp b13050 mit
derselben Datei, dieselbe CPU-Hälfte (16 logische Kerne), Median aus 3 Läufen, abwechselnd gemessen. Alle Zeilen
gültig. Drei Zeilen sind am 23.12.2026 mit dem Server von 0.1.0-beta.12 nachgemessen (²), zwei sind durchgestrichen.

**2,51×** Laden warm · **2,23×** Prefill 16K streng kalt · **1,91×** Schreiben mit einem Agent

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-qwen4-factors-de-dark.svg">
  <img alt="Balkendiagramm: Faktor von Delta HydraGen gegen llama.cpp mit derselben Datei, Qwen4-35B-A3B UD-Q4_K_XL auf der RTX 5090 mit 400 W. Alle 9 Balken liegen über 1×, von 1,42× bis 2,51× (Laden warm bis zur ersten Antwort (s))." src="chart-qwen4-factors-de-light.svg" width="100%">
</picture>

🟢 Delta vorn · ⚪ gleichauf · 🔴 das andere Programm vorn

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden warm bis zur ersten Antwort (s)</td><td align="right"><b>3,41</b></td><td align="right">8,55</td><td align="right">🟢 <b>2,51×</b></td></tr>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>19 379</b></td><td align="right">13 606</td><td align="right">🟢 <b>1,42×</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><b>17 790</b></td><td align="right">12 258</td><td align="right">🟢 <b>1,45×</b></td></tr>
<tr><td align="left">Prefill 16K: Zeit bis zum ersten Token (ms)</td><td align="right"><b>945</b></td><td align="right">1 360</td><td align="right">🟢 <b>1,44×</b></td></tr>
<tr><td align="left">Prefill 128K (Tok/s) ¹</td><td align="right"><b>15 455</b></td><td align="right">10 581</td><td align="right">🟢 <b>1,46×</b></td></tr>
<tr><td align="left">Prefill 16K streng kalt, nach Neustart (Tok/s)</td><td align="right"><b>15 076</b></td><td align="right">6 750</td><td align="right">🟢 <b>2,23×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s) ²</td><td align="right"><b>476,4</b> <s>477,7</s></td><td align="right">249,3 <s>246,7</s></td><td align="right">🟢 <b>1,91×</b> <s>1,94×</s></td></tr>
<tr><td align="left">Fertige Antwort 16K → 1 024 Tokens (s)</td><td align="right"><b>2,68</b> <s>2,54</s></td><td align="right">5,01 <s>4,94</s></td><td align="right">🟢 <b>1,87×</b> <s>1,94×</s></td></tr>
<tr><td align="left">Schreiben nach 64K-Prompt (Tok/s) ² ³</td><td align="right"><s>458,0</s></td><td align="right"><s>212,5</s></td><td align="right"><s>2,15×</s></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ²</td><td align="right"><b>1 291,9</b> <s>1 321</s></td><td align="right">725,2 <s>730,6</s></td><td align="right">🟢 <b>1,78×</b> <s>1,81×</s></td></tr>
<tr><td align="left">32 Agents gleichzeitig (Tok/s) ²</td><td align="right"><s>1 892</s></td><td align="right"><s>1 064</s></td><td align="right"><s>1,78×</s></td></tr>
</tbody>
</table>

**Durchgestrichen:** Diese Zeilen haben wir bis zum Release nicht mit anderen Entwurfslängen von llama.cpp nachgemessen. Mit einer
anderen Länge als seiner Vorgabe von 3 Tokens je Runde kann llama.cpp schneller sein. Wir messen sie neu.

¹ 2 560 MiB der Karte für beide Programme durch Ballast belegt.

² Delta mit Entwurf (MTP), ausser bei 32 Agents: Dort läuft Deltas Vorgabe (Server von 0.1.0-beta.8) ohne Entwurf, weil alle 32 Anfragen nur ohne die MTP-Köpfe zugleich Platz haben; alle 32 Anfragen sind gleichzeitig bedient. llama.cpp der bessere seiner beiden Arme (mit bzw. ohne Entwurf); mit Entwurf lief llama.cpp in seiner Vorgabe von 3 Tokens je Runde. «Schreiben, 1 Agent» haben wir am 23.12.2026 im selben Aufbau nachgemessen, mit dem Server von 0.1.0-beta.12, 16 logischen Prozessoren je Seite und je 3 Läufen ([R-5090-09](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-5090-09)): llama.cpp mit 2 Tokens je Runde 249,3 Tok/s, mit 3 Tokens (Vorgabe) 244,2. Gezählt ist der schnellere. Vorher standen dort 477,7 gegen 246,7 (1,94×). In einem Vorversuch mit anderen Prompts waren 5 und 7 Tokens je Runde langsamer als 2. «Fertige Antwort 16K» haben wir am 23.12.2026 ebenfalls nachgemessen, mit llama.cpp ohne Entwurf und mit 2, 3, 5 und 7 Tokens je Runde ([R-5090-10](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-5090-10)). Gezählt ist der schnellste Arm, 3 Tokens je Runde. «8 Agents» haben wir am 23.12.2026 im selben Aufbau wie am 18.12.2026 nachgemessen, je 2 Läufe ([R-5090-12](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-5090-12)): 1 291,9 gegen 725,2 Tok/s, llama.cpp ohne Entwurf. Gezählt ist dort, wie am 18.12.2026, die Zeit, in der alle Anfragen gleichzeitig schreiben. Über die ganze Zeit, vom Absenden bis zur letzten Antwort, sind es 1 108 gegen 676 Tok/s (1,64×). Mit 2, 3, 5 und 7 Tokens je Runde war llama.cpp bei 8 Agents weit langsamer, gemessen in einem eigenen Lauf mit einem anderen Messwerkzeug ([R-5090-11](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-5090-11)).

³ Faktor aus den ungerundeten Werten (2,1548).

**Vorgabe-Modell der App: Qwen4-35B-A3B Uncensored von huihui-ai, UD-IQ4_XS** (RTX 5090)

Delta so gestartet, wie die App es startet (2 Plätze, Kontext 360 448 je Platz, K/V int8, MTP-Entwurf, mit Bildteil),
llama.cpp b13050 ohne Entwurf (dieselbe Datei mit Bildteil, 1 Platz mit Kontext 360 448); mit dem MTP-Kopf der Datei
ist es hier nicht gemessen, darum steht für den Chat kein Faktor. Server von
0.1.0-beta.8, abwechselnd gemessen am 18.12.2026, RTX 5090 mit 400 W; Median aus 2 Läufen (Delta) und 3 Läufen
(llama.cpp), alle gültig.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp, ohne Entwurf</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden warm bis zur ersten Antwort (s) ¹</td><td align="right"><b>3,76</b></td><td align="right">9,98</td><td align="right">🟢 <b>2,66×</b></td></tr>
<tr><td align="left">Chat, 1 Unterhaltung (Tok/s)</td><td align="right">474,9</td><td align="right"><s>200,6</s></td><td align="right">–</td></tr>
</tbody>
</table>

¹ Faktor aus den ungerundeten Werten.

**Qwen3.8-27B UD-Q4_K_XL** (RTX 5090)

**Zurückgezogen am 23.12.2026, wird nachgemessen.** Bei den Messungen vom 12.12.2026 durften beide Programme nur
12 logische Prozessoren nutzen, llama.cpp startete aber 16 Threads. Ob und wie stark das llama.cpp gebremst hat, ist
nicht gemessen. Für die Zeilen vom 13. und 14.12.2026 ist die Zahl der Prozessoren noch nicht geklärt. Die bisherigen
Werte stehen durchgestrichen da und gelten bis zur Nachmessung nicht. Einzelheiten:
[Messwerte](BENCHMARKS.de.md), Abschnitt 1.3.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden warm bis zur ersten Antwort (s)</td><td align="right"><s>3,53</s></td><td align="right"><s>6,33</s></td><td align="right"><s>1,79×</s></td></tr>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><s>3 965,6</s></td><td align="right"><s>3 773,4</s></td><td align="right"><s>1,05×</s></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><s>3 525,3</s></td><td align="right"><s>3 308,8</s></td><td align="right"><s>1,07×</s></td></tr>
<tr><td align="left">Gleicher Anfang nochmals: Zeit bis zum ersten Token (ms)</td><td align="right"><s>47,4</s></td><td align="right"><s>696,3</s></td><td align="right"><s>14,69×</s></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s)</td><td align="right"><s>203,1</s></td><td align="right"><s>158,2</s></td><td align="right"><s>1,28×</s></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 Tokens (s)</td><td align="right"><s>2,42</s></td><td align="right"><s>3,3</s></td><td align="right"><s>1,36×</s></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s)</td><td align="right"><s>755,4</s></td><td align="right"><s>664,6</s></td><td align="right"><s>1,14×</s></td></tr>
<tr><td align="left">32 Agents gleichzeitig (Tok/s) ¹</td><td align="right"><s>1 107,3</s></td><td align="right"><s>860,0</s></td><td align="right"><s>1,29×</s></td></tr>
<tr><td align="left">Grösster Kontext für 1 Agent auf der Karte (Tokens) ² <i>(vorläufig)</i></td><td align="right"><s>131 072</s></td><td align="right"><s>131 072</s></td><td align="right"><s>1,00×</s></td></tr>
</tbody>
</table>

¹ Delta ohne Entwurf.

² 1 Agent, Kontext gefüllt; zählt nur, solange das Schreiben höchstens 25 % langsamer ist.

**Gemma 4 31B** (RTX 5090). Seit 0.1.0-beta.10 rechnet die App Gemma 4 über Delta; Gemma 4 versteht Bilder jetzt auch in Delta (12B, 26B-A4B, 31B).

**Durchgestrichen:** llama.cpp schlug mit Entwurf höchstens 3 Tokens auf einmal vor. In einer ersten Messung auf einer
RTX PRO 6000 schrieb es mit 7 Tokens je Vorschlag schneller als mit 3, auf der RTX 5090 haben wir das noch nicht
gemessen. Die Vergleiche beim Schreiben, bei der fertigen Antwort und mit 8 Agents gelten darum nicht. Wir messen sie
neu.

Hinweis zu beiden Gemma-4-Tabellen: Die Zeilen zur Geschwindigkeit sind am 19.12.2026 mit dem Server von 0.1.0-beta.9
nachgemessen, nach der Korrektur des Messwerkzeugs vom 18.12.2026 (llama.cpp auf 16 statt 4 Kernen). Alle Zeilen mit
ihren Spannen: [Messwerte](BENCHMARKS.de.md), Abschnitte 1.4 und 1.5.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>2 953,3</b></td><td align="right">2 505,9</td><td align="right">🟢 <b>1,18×</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s) ¹</td><td align="right"><b>2 614,8</b></td><td align="right">2 554,5</td><td align="right">⚪ <b>1,02×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s)</td><td align="right"><s>157,2</s></td><td align="right"><s>138,5</s></td><td align="right"><s>1,14×</s></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 Tokens (s)</td><td align="right"><s>2,89</s></td><td align="right"><s>4,00</s></td><td align="right"><s>1,39×</s></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ²</td><td align="right"><s>377,4</s></td><td align="right"><s>373,8</s></td><td align="right"><s>1,01×</s></td></tr>
<tr><td align="left">Abstand zum Original (KL, Satz 512)</td><td align="right">0,125 <s>0,1367</s></td><td align="right">0,126 <s>0,1762</s></td><td align="right">⚪ kein belegter Unterschied <s>1,29×</s></td></tr>
</tbody>
</table>

¹ Gleichauf: Der Vorsprung liegt unter 3 %.

² llama.cpp in der besseren seiner beiden Einstellungen (hier mit Entwurf). Gleichauf: Die Spannen der Läufe überlappen.

**Gemma 4 26B-A4B** (RTX 5090)

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden kalt bis zur ersten Antwort (s) ¹</td><td align="right"><b>9,19</b></td><td align="right">9,16</td><td align="right">⚪ <b>1,00×</b></td></tr>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>16 008,5</b></td><td align="right">11 463,9</td><td align="right">🟢 <b>1,40×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s)</td><td align="right"><s>383,2</s></td><td align="right"><s>345,0</s></td><td align="right"><s>1,11×</s></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 Tokens (s)</td><td align="right"><s>1,526</s></td><td align="right"><s>1,613</s></td><td align="right"><s>1,06×</s></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ²</td><td align="right"><s>759,9</s></td><td align="right"><s>744,7</s></td><td align="right"><s>1,02×</s></td></tr>
<tr><td align="left">Abstand zum Original (KL, Satz 512) ³</td><td align="right">0,355 <s>0,3376</s></td><td align="right">0,359 <s>0,3591</s></td><td align="right">⚪ kein belegter Unterschied <s>1,06×</s></td></tr>
</tbody>
</table>

**Durchgestrichen:** llama.cpp schlug mit Entwurf höchstens 3 Tokens auf einmal vor. Mit längeren Entwürfen kann es
schneller sein, das haben wir hier nicht gemessen. Die Vergleiche beim Schreiben und bei der fertigen Antwort gelten
darum nicht. Wir messen sie neu.
Die Zeile mit 8 Agents gilt für 0.1.0-beta.12 auch darum nicht, weil der schnellere Weg beim 26B-A4B mit mehreren Chats jetzt ab Werk aus ist. Wie schnell es damit ist, haben wir nicht gemessen.

¹ Gleichauf: Die Spannen der Läufe überlappen.

² llama.cpp mit seiner schnelleren Einstellung (ohne Entwurf). Gleichauf: Die Spannen der Läufe überlappen.

³ Genauigkeitsprüfung mit 128 Texten und einem Platz, Massstab ist die ungerundete Rechnung derselben Datei; der 16K-Teil folgt. Berichtigt am 23.12.2026 mit dem Rechenstand von 0.1.0-beta.12: gepaart je Text Delta minus llama.cpp −0,004 (95 %: −0,021 bis +0,013), kein Unterschied belegt. Die durchgestrichenen Werte stammen von einem Entwicklungsstand vom 12.12.2026.

**Qwen4 mit Bildteil gegen Basalt** in seinem eigenen Format (bf16 mit NVFP4-Experten, K/V int8). Deltas
NVFP4-Linie für die RTX 50 bietet die App noch nicht an ([Bekannte Grenzen](KNOWN_LIMITATIONS.de.md)).

Bedingungen: Basalt Commit 9c51e137 (`v0.6.2-560-g9c51e137`, 4.12.2026, von github.com/jesdga95/basalt, selbst
gebaut unter Windows); Qwen4-35B-A3B als Basalt-Paket aus den bf16-Gewichten mit Basalts eigenen NVFP4-Experten,
K/V int8, MTP-Entwurf nach Vorgabe. Delta: Server von 0.1.0-beta.8 auf derselben Linie mit NVFP4-Experten. RTX 5090
mit Leistungsgrenze 400 W, PCIe Gen5 x16, Treiber 621.40, Windows; beide Programme auf derselben CPU-Hälfte
(16 logische Kerne). Abwechselnd gemessen am 18.12.2026, Median aus 3 Läufen, alle Zeilen gültig. Über alle 17 Zeilen
ist Delta in 15 vorn, in zwei gleichauf (Prefill 128K; fertige Antwort 16K, am 19.12.2026 für 0.1.0-beta.10 nachgemessen).

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">Basalt</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden warm bis zur ersten Antwort (s)</td><td align="right"><b>4,57</b></td><td align="right">10,81</td><td align="right">🟢 <b>2,37×</b></td></tr>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>19 246</b></td><td align="right">12 972</td><td align="right">🟢 <b>1,48×</b></td></tr>
<tr><td align="left">Prefill 128K (Tok/s) ¹</td><td align="right"><b>17 373</b></td><td align="right">16 901</td><td align="right">⚪ <b>1,03×</b></td></tr>
<tr><td align="left">Prefill 16K streng kalt, nach Neustart (Tok/s)</td><td align="right"><b>16 132</b></td><td align="right">7 811</td><td align="right">🟢 <b>2,07×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s)</td><td align="right"><b>540,3</b></td><td align="right">521,3</td><td align="right">🟢 <b>1,04×</b></td></tr>
<tr><td align="left">Fertige Antwort 16K → 1 024 Tokens (s) ²</td><td align="right"><b>2,064</b></td><td align="right">2,065</td><td align="right">⚪ <b>1,00×</b></td></tr>
<tr><td align="left">8 Agents gleichzeitig, mit Entwurf (Tok/s)</td><td align="right"><b>1 373</b></td><td align="right">1 037</td><td align="right">🟢 <b>1,32×</b></td></tr>
</tbody>
</table>

¹ Gleichauf: Die Spannen der drei Läufe überlappen, ein Unterschied ist also nicht belegt. Für beide Programme waren 2 560 MiB der Karte fremd belegt.

² Gleichauf: 2,064 gegen 2,065 s (Faktor 1,00×); die Spannen der drei Läufe überlappen (Delta 2,042–2,077, Basalt 2,063–2,069 s). Am 19.12.2026 mit einem Entwicklungsbau des Servers von 0.1.0-beta.10 nachgemessen, gleiches Verfahren; am 18.12.2026 mit dem Server von 0.1.0-beta.8 lag Basalt vorn (2,06 gegen 2,14 s, 0,96×).

### ⚡ Volle Leistung · 600 W

Nur Delta HydraGen: die RTX 5090 ohne Leistungsgrenze (600 W) gegen dieselbe Messung mit 400 W, gemessen am
18.12.2026 mit dem Server von 0.1.0-beta.8, Median aus 3 Läufen. Die Vergleiche mit llama.cpp und Basalt oben gelten
mit 400 W.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-full-power-de-dark.svg">
  <img alt="Balkendiagramm: wie viel schneller Delta HydraGen auf der RTX 5090 mit 600 W ist als mit 400 W, nur Delta. Von +2 % (Schreiben, 1 Agent, mit Entwurf (Tok/s)) bis +27 % (Prefill 64K (Tok/s))." src="chart-full-power-de-light.svg" width="100%">
</picture>

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">600 W</th><th align="right" width="140">400 W</th><th align="right" width="140">Gewinn</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><b>21 348</b></td><td align="right">17 790</td><td align="right"><b><code>███████░░░</code> +20 %</b></td></tr>
<tr><td align="left">Prefill 16K: Zeit bis zum ersten Token (ms)</td><td align="right"><b>790</b></td><td align="right">945</td><td align="right"><b><code>███████░░░</code> +20 %</b></td></tr>
<tr><td align="left">Prefill 64K (Tok/s)</td><td align="right"><b>19 966</b></td><td align="right">15 729</td><td align="right"><b><code>█████████░</code> +27 %</b></td></tr>
<tr><td align="left">Prefill 128K (Tok/s)</td><td align="right"><b>18 709</b></td><td align="right">15 455</td><td align="right"><b><code>███████░░░</code> +21 %</b></td></tr>
<tr><td align="left">Fertige Antwort 64K → 512 Tokens (s)</td><td align="right"><b>4,38</b></td><td align="right">5,18</td><td align="right"><b><code>██████░░░░</code> +18 %</b></td></tr>
<tr><td align="left">16 Agents gleichzeitig (Tok/s)</td><td align="right"><b>1 887</b></td><td align="right">1 706</td><td align="right"><b><code>████░░░░░░</code> +11 %</b></td></tr>
<tr><td align="left">32 Agents gleichzeitig (Tok/s)</td><td align="right"><b>2 107</b></td><td align="right">1 892</td><td align="right"><b><code>████░░░░░░</code> +11 %</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s)</td><td align="right"><b>485,1</b></td><td align="right">477,7</td><td align="right"><b><code>█░░░░░░░░░</code> +2 %</b></td></tr>
</tbody>
</table>

Gewinn = wie viel schneller mit 600 W als mit 400 W; bei Zeiten (ms, s) die Zeit mit 400 W geteilt durch die mit 600 W.
Volle Leistung lohnt sich vor allem im Prefill (+5 bis +27 %) und bei vielen Agents (+11 %); ein Agent und 8 Agents
gewinnen nur 1 bis 2 %. Laden steht nur mit 400 W da. Alle 19 Zeilen: [Messwerte, Abschnitt 4](BENCHMARKS.de.md#4-absolute-werte-der-rtx-5090-bei-voller-leistung).

**Neu**

- **Vorgabe-Modell ganz auf der Karte: ≈ 450 Tok/s.** Qwen4-35B-A3B Uncensored von huihui-ai (UD-IQ4_XS) auf einer
  RTX 5090 (400 W), gemessen so, wie die App startet (17.12.2026).
- **Werkzeuge mit dem Vorgabe-Modell: 9 von 9.** Werkzeug-Echtprobe über die App auf einer RTX A4000 (Windows) und auf
  einer RTX 4070 Ti (Linux) (17.12.2026).
- **Vorgabe-Modell auf 12 GB unter Linux: 120,6 Tok/s.** RTX 4070 Ti mit MTP (17.12.2026).

**Stärken**

- **Qwen4 mit nur 10 GB.** Vergleich zurückgezogen. Grund und neue Werte: [Messwerte](BENCHMARKS.de.md), Tabelle 1.2. <s>Qwen4 mit nur 10 GB: 5,2×. UD-Q3_K_XL auf einer RTX 4070 Ti, auf 10 240 MiB begrenzt (Linux): 113,8 statt
  22,0 Tok/s mit llama.cpp und derselben Datei.</s>
- **Qwen4 auf 12 GB.** Vergleich zurückgezogen. Grund und neue Werte: [Messwerte](BENCHMARKS.de.md), Tabelle 1.2. <s>Qwen4 auf 12 GB: 5,0×. UD-Q3_K_XL auf einer RTX 4070 Ti mit 12 GB (Linux): 119,9 statt 23,8 Tok/s.</s>
- **Gemma 4 26B auf echten 8- und 10-GB-Karten.** Vergleich zurückgezogen (Grund: [Messwerte](BENCHMARKS.de.md), Tabelle 1.2). <s>Gemma 4 26B auf echten 8- und 10-GB-Karten: 1,7×. RTX 4070 Ti, auf 8 192 bzw. 10 240 MiB begrenzt (Linux):
  39,6 bzw. 46,4 statt 22,8 bzw. 31,1 Tok/s.</s>
- **Entwurf ohne Nebenwirkung: 24 von 24.** Antworten von Qwen4-35B-A3B mit MTP-Entwurf sind bei T 0 identisch mit denen ohne Entwurf
  (llama.cpp: 12 von 24).
- **Nicht nur Blackwell: RTX 30, 40, 50.** Basalt läuft nur auf NVIDIA Blackwell; Delta rechnet auch auf RTX 30 und
  40, geprüft auf RTX A4000 und RTX 4070 Ti, unter Windows und Linux.

Weitere Stärken, jede mit ihren Bedingungen: [Messwerte](BENCHMARKS.de.md).

## Bekannte Grenzen

Das Wichtigste; die ganze Liste steht unter [Bekannte Grenzen](KNOWN_LIMITATIONS.de.md).

- Nur NVIDIA-Karten der Reihen RTX 30, 40 und 50 (und die Profikarten dieser Generationen). macOS, AMD und Intel
  noch nicht – geplant (siehe [Geplant](#geplant)).
- Delta hält ein Modell zur gleichen Zeit; ein Wechsel startet den Server neu.
- Modelle mit «Nicht optimiert» laufen unter Windows über llama.cpp und sind langsamer als optimierte. Gemma 4 läuft über Delta;
  Gemma 4 versteht Bilder jetzt auch in Delta (12B, 26B-A4B, 31B). Muse Glimmer 1.5 30B läuft über Delta, ohne Bilder.
- **Linux, kein llama.cpp dabei:** Die App bringt llama.cpp in 0.1.0-beta.12 nur unter Windows mit. Unter Linux starten
  darum nur Modelle, die Deltas eigener Server rechnen kann.
- Ohne Werkzeuge bleibt Qwen3.6-12B; für Muse Glimmer 1.5 30B sind sie noch nicht freigegeben und darum aus.
- Das Tempo in den Listen ist eine Schätzung aus der Messung beim ersten Start.
- Die Sprachen ausser Deutsch und Englisch hat ein KI-Modell übersetzt; Hinweise auf holprige Stellen helfen.

## Dokumente, Lizenz, Kontakt

- [Anleitung](USER_GUIDE.de.md): Installation, erster Start, Modelle, Chat, Projekte, Werkzeuge und MCP, Claude Code
  und andere Programme, Updates, Daten, Deinstallieren
- [Bekannte Grenzen](KNOWN_LIMITATIONS.de.md)
- [Rückmeldung](FEEDBACK.de.md): wo und wie du Fehler und Wünsche meldest
- [Messwerte](BENCHMARKS.de.md) und [Messprotokoll](MEASUREMENT_PROTOCOL.de.md)
- [Änderungen](CHANGELOG.de.md)
- [Lizenz](LICENSE.de.md)

**Lizenz.** Kostenlos für private, nicht kommerzielle Nutzung, für Forschung und Lehre und für gemeinnützige
Organisationen in ihrer nicht kommerziellen Tätigkeit; jede kommerzielle Nutzung braucht eine Lizenz
(swissgiant@deltahydragen.com). Die Bedingungen stehen in der [Lizenz](LICENSE.de.md) (englisch: [LICENSE](LICENSE)). Modelle sind nicht enthalten; für sie gelten ihre eigenen Lizenzen. Komponenten
Dritter und ihre Lizenzen stehen in der App unter «Über Delta HydraGen».

**Kontakt.** Fehler und Wünsche am liebsten als Issue ([Rückmeldung](FEEDBACK.de.md)). Sonst per E-Mail an
[swissgiant@deltahydragen.com](mailto:swissgiant@deltahydragen.com).
