<p align="center">
  <img alt="Delta HydraGen" src="delta-hydragen-logo.svg" width="480">
</p>

# Delta HydraGen

[English](README.md)

> [!IMPORTANT]
> **Sperrfrist bis 20.12.2026, 12:00 Uhr MEZ (11:00 UTC).** Bitte Tests, Videos und Zahlen (zum Beispiel
> Messwerte) zu Delta HydraGen frühestens dann veröffentlichen.

> [!NOTE]
> **Vorabversion 0.1.0-beta.10.** Diese Version ist zum Testen vor der Veröffentlichung von 0.1.0. Es fehlt noch
> einiges, und es kann Fehler geben: [Bekannte Grenzen](KNOWN_LIMITATIONS.de.md).

> [!TIP]
> **Videos** auf dem YouTube-Kanal Delta-HydraGen: [Vergleich in Echtzeit mit llama.cpp](https://youtu.be/qtUHvmyrl28) ·
> [Übersicht (46 s)](https://youtu.be/CiFihmaVOeI) · [Erklärvideo: Modell zu gross für die Grafikkarte](https://youtu.be/-hrjBAUqE28)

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

## Neu in 0.1.0-beta.10

- **Gemma 4 über Delta:** Alle Gemma-4-Modelle laufen in der App jetzt über Deltas eigenen Server; Gemma 4 versteht Bilder jetzt auch in Delta (12B, 26B-A4B, 31B).
- **Gemma 4 26B-A4B auf langsam angebundenen Karten:** Experten, die nicht auf die
  Karte passen, rechnet der Prozessor, statt sie für jedes Token zu kopieren; gleiche Antworten. RTX A4000 (PCIe 3.0
  x4), ein Chat: 1,06–1,46× so schnell wie llama.cpp, auf 10 GB begrenzt 4,4–5,1× schneller als vorher. Mit vier Chats
  nach kurzem Prompt liegt llama.cpp vorn (0,62×). Bei schneller Anbindung wie auf der RTX 5090 aus.
- **Zweite Grafikkarte (Windows):** experimentell, ab Werk aus, Schalter in der App; hilft nur, wenn auf der
  ersten Karte sehr wenig Platz für die Experten bleibt.
- **Weniger Fehlalarm:** «Grafikspeicher knapp» erscheint nur noch, wenn der Kontext wirklich gekürzt werden musste.
- **Linux:** Zum Speichern von Lizenzschlüssel und Tokens braucht es jetzt einen Schlüsselbund (zum Beispiel
  `gnome-keyring`); die App sagt, was zu installieren ist.
- Alle Änderungen: [Release-Notizen](RELEASE_NOTES_0.1.0-beta.10.de.md).

## Systemanforderungen

| | |
| --- | --- |
| Betriebssystem | Windows 10 oder 11, 64 Bit (x64). Linux x86_64; Installation geprüft mit Ubuntu 22.04, 24.04 und 26.04. Unter Linux braucht es einen Schlüsselbund (Secret Service, zum Beispiel `gnome-keyring`) für Lizenzschlüssel und Tokens. Noch kein macOS, siehe [Geplant](#geplant). |
| Grafikkarte | NVIDIA GeForce RTX 30, RTX 40 oder RTX 50 (Compute Capability 8.6, 8.9 oder 12.0) sowie die Profikarten derselben Generationen (z. B. RTX A4000, RTX 6000 Ada). Nicht unterstützt sind z. B. RTX 20, A100, H100 und GB10. Ohne passende Karte startet die App, aber kein Modell. |
| Grafiktreiber | NVIDIA ab 580.88 (Windows) bzw. ab 580.65.06 (Linux), also Treiberreihe 580 oder neuer. Ein CUDA Toolkit brauchst du nicht. Die App prüft den Treiber und sagt, was zu tun ist. |
| Grafikspeicher | Hängt vom Modell ab. Kleine Modelle (Qwen3.5-2B bis 9B) laufen schon auf Karten mit 8 GB. Das grosse Qwen4-35B-A3B läuft auf kleineren Karten in der kompakten Fassung (Q3). Qwen3.8-27B und Gemma 4 31B brauchen rund 24 GB. Die App rechnet für jede Datei, ob sie passt. |
| Arbeitsspeicher | 16 GB reichen für kleine Modelle. Für Qwen4-35B-A3B 32 GB: Teile des Modells liegen dann im Arbeitsspeicher. Volles Tempo ab rund 26 GiB frei; bei 22 bis 26 GiB frei etwa ein Viertel langsamer. |
| Platte | Je Modell 1,3 GB (Qwen3.5-2B) bis rund 37 GB (Qwen4-35B-A3B mit Bildteil). Dazu das Programm: unter Windows rund 380 MB, und rund 550 MB für llama.cpp, die die App nach der Installation im Hintergrund lädt. Eine SSD lädt Modelle deutlich schneller. |
| Internet | Für Modell-Downloads, die Suche auf Hugging Face, die Websuche im Chat, die Update-Prüfung und unter Windows 10 einmal für WebView2. Chats selbst brauchen kein Internet. |

## Geplant

- **Weitere Plattformen, noch ohne Termin:** Apple Silicon (Mac), AMD-Grafikkarten und Intel-Grafikkarten sind
  geplant. Heute läuft Delta HydraGen auf NVIDIA RTX 30, 40 und 50 unter Windows und Linux.
- **Wir arbeiten daran (Modelle), noch ohne Termin und ohne Messwerte:**
  - **Muse Glimmer 1.5** (Meta, 30B dicht, Apache 2.0, erschienen am 18.12.2026): ein eigener Delta-Weg auf Basis von
    Gemma 4 ist in Arbeit; bis dahin läuft das Modell über llama.cpp (Rückfall).
  - **Mistral NemoChonk Nano 95B-A7B Preview** (MoE, 6,7B aktiv, rund 59 GiB, Experten in MXFP4): in Arbeit; Ziel
    ist die RTX 5090 mit Experten im Arbeitsspeicher.
- Ist die Systemsprache keine Sprache der App, startet die App auf Englisch statt auf Deutsch. (Die Sprache oder «Wie das System» lässt sich schon heute in den Einstellungen wählen.)

## Herunterladen und installieren

Das Repo ist privat: Nimm die Einladung an (E-Mail von GitHub), melde dich bei GitHub an und öffne
[Releases](../../releases) → «Delta HydraGen 0.1.0-beta.10» (Vorabversion). Hier gibt es nur die Programme, keinen
Quellcode.

| System | Datei |
| --- | --- |
| Windows 10 und 11 | `Delta-HydraGen_0.1.0-beta.10_x64-setup.exe` (empfohlen; für deinen Benutzer, ohne Adminrechte). Die MSI-Dateien (`…_de-DE.msi`, `…_en-US.msi`) nur für die Verteilung mit Adminrechten. |
| Linux x86_64 | `delta-hydragen_0.1.0-beta.10_amd64.deb` oder `delta-hydragen_0.1.0-beta.10_amd64.AppImage` |
| alle | `SHA256SUMS` mit den Prüfsummen aller Dateien |

Die App bringt ihren Server mit; die Server-Pakete im Release brauchst du nicht eigens zu laden.

**Prüfsumme (optional).** Windows, PowerShell im Download-Ordner:
`Get-FileHash .\Delta-HydraGen_0.1.0-beta.10_x64-setup.exe -Algorithm SHA256`. Linux:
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

- `.deb` (mit Eintrag im Anwendungsmenü): `sudo apt install ./delta-hydragen_0.1.0-beta.10_amd64.deb`, danach
  «Delta HydraGen» im Anwendungsmenü starten.
- AppImage (ohne Installation): `chmod +x delta-hydragen_0.1.0-beta.10_amd64.AppImage`, dann starten. Meldet sie einen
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
Die Tabellen zeigen ausgewählte Zeilen. Alle 69 Zeilen, die allein auf der RTX 5090 gemessen sind, mit allen Fussnoten, die RTX 4070 Ti (12 GB,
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
gültig.

**2,51×** Laden warm · **2,23×** Prefill 16K streng kalt · **2,15×** Schreiben nach 64K-Prompt · **1,94×** fertige Antwort 16K

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-qwen4-factors-de-dark.svg">
  <img alt="Balkendiagramm: Faktor von Delta HydraGen gegen llama.cpp mit derselben Datei, Qwen4-35B-A3B UD-Q4_K_XL auf der RTX 5090 mit 400 W. Alle 11 Balken liegen über 1×, von 1,42× bis 2,51× (Laden warm bis zur ersten Antwort (s))." src="chart-qwen4-factors-de-light.svg" width="100%">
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
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s) ²</td><td align="right"><b>477,7</b></td><td align="right">246,7</td><td align="right">🟢 <b>1,94×</b></td></tr>
<tr><td align="left">Fertige Antwort 16K → 1 024 Tokens (s)</td><td align="right"><b>2,54</b></td><td align="right">4,94</td><td align="right">🟢 <b>1,94×</b></td></tr>
<tr><td align="left">Schreiben nach 64K-Prompt (Tok/s) ² ³</td><td align="right"><b>458,0</b></td><td align="right">212,5</td><td align="right">🟢 <b>2,15×</b></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ²</td><td align="right"><b>1 321</b></td><td align="right">730,6</td><td align="right">🟢 <b>1,81×</b></td></tr>
<tr><td align="left">32 Agents gleichzeitig (Tok/s) ²</td><td align="right"><b>1 892</b></td><td align="right">1 064</td><td align="right">🟢 <b>1,78×</b></td></tr>
</tbody>
</table>

¹ 2 560 MiB der Karte für beide Programme durch Ballast belegt.

² Delta mit Entwurf (MTP); llama.cpp der bessere seiner beiden Arme (mit bzw. ohne Entwurf). Bei 32 Agents sind alle 32 Anfragen gleichzeitig bedient, mit Entwurf.

³ Faktor aus den ungerundeten Werten (2,1548).

**Vorgabe-Modell der App: Qwen4-35B-A3B Uncensored von huihui-ai, UD-IQ4_XS** (RTX 5090)

Delta so gestartet, wie die App es startet (2 Plätze, Kontext 360 448 je Platz, K/V int8, MTP-Entwurf, mit Bildteil),
llama.cpp b13050 in seiner besten Einstellung (dieselbe Datei mit Bildteil, 1 Platz mit Kontext 360 448). Server von
0.1.0-beta.8, abwechselnd gemessen am 18.12.2026, RTX 5090 mit 400 W; Median aus 2 Läufen (Delta) und 3 Läufen
(llama.cpp), alle gültig.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp, beste Einstellung</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden warm bis zur ersten Antwort (s) ¹</td><td align="right"><b>3,76</b></td><td align="right">9,98</td><td align="right">🟢 <b>2,66×</b></td></tr>
<tr><td align="left">Chat, 1 Unterhaltung (Tok/s)</td><td align="right"><b>474,9</b></td><td align="right">200,6</td><td align="right">🟢 <b>2,37×</b></td></tr>
</tbody>
</table>

¹ Faktor aus den ungerundeten Werten.

**Qwen3.8-27B UD-Q4_K_XL** (RTX 5090)

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden warm bis zur ersten Antwort (s)</td><td align="right"><b>3,53</b></td><td align="right">6,33</td><td align="right">🟢 <b>1,79×</b></td></tr>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>3 965,6</b></td><td align="right">3 773,4</td><td align="right">🟢 <b>1,05×</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><b>3 525,3</b></td><td align="right">3 308,8</td><td align="right">🟢 <b>1,07×</b></td></tr>
<tr><td align="left">Gleicher Anfang nochmals: Zeit bis zum ersten Token (ms)</td><td align="right"><b>47,4</b></td><td align="right">696,3</td><td align="right">🟢 <b>14,69×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s)</td><td align="right"><b>203,1</b></td><td align="right">158,2</td><td align="right">🟢 <b>1,28×</b></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 Tokens (s)</td><td align="right"><b>2,42</b></td><td align="right">3,3</td><td align="right">🟢 <b>1,36×</b></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s)</td><td align="right"><b>755,4</b></td><td align="right">664,6</td><td align="right">🟢 <b>1,14×</b></td></tr>
<tr><td align="left">32 Agents gleichzeitig (Tok/s) ¹</td><td align="right"><b>1 107,3</b></td><td align="right">860,0</td><td align="right">🟢 <b>1,29×</b></td></tr>
<tr><td align="left">Grösster Kontext für 1 Agent auf der Karte (Tokens) ² <i>(vorläufig)</i></td><td align="right"><b>131 072</b></td><td align="right">131 072</td><td align="right">⚪ <b>1,00×</b></td></tr>
</tbody>
</table>

¹ Delta ohne Entwurf.

² 1 Agent, Kontext gefüllt; zählt nur, solange das Schreiben höchstens 25 % langsamer ist.

**Gemma 4 31B** (RTX 5090). Seit 0.1.0-beta.10 rechnet die App Gemma 4 über Delta; Gemma 4 versteht Bilder jetzt auch in Delta (12B, 26B-A4B, 31B).

Hinweis zu beiden Gemma-4-Tabellen: Die Zeilen zur Geschwindigkeit sind am 19.12.2026 mit dem Server von 0.1.0-beta.9
nachgemessen, nach der Korrektur des Messwerkzeugs vom 18.12.2026 (llama.cpp auf 16 statt 4 Kernen). Alle Zeilen mit
ihren Spannen: [Messwerte](BENCHMARKS.de.md), Abschnitte 1.4 und 1.5.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>2 953,3</b></td><td align="right">2 505,9</td><td align="right">🟢 <b>1,18×</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s) ¹</td><td align="right"><b>2 614,8</b></td><td align="right">2 554,5</td><td align="right">⚪ <b>1,02×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s)</td><td align="right"><b>157,2</b></td><td align="right">138,5</td><td align="right">🟢 <b>1,14×</b></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 Tokens (s)</td><td align="right"><b>2,89</b></td><td align="right">4,00</td><td align="right">🟢 <b>1,39×</b></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ²</td><td align="right"><b>377,4</b></td><td align="right">373,8</td><td align="right">⚪ <b>1,01×</b></td></tr>
<tr><td align="left">Abstand zum Original (KL, Satz 512)</td><td align="right"><b>0,1367</b></td><td align="right">0,1762</td><td align="right">🟢 <b>1,29×</b></td></tr>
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
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s)</td><td align="right"><b>383,2</b></td><td align="right">345,0</td><td align="right">🟢 <b>1,11×</b></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 Tokens (s)</td><td align="right"><b>1,526</b></td><td align="right">1,613</td><td align="right">🟢 <b>1,06×</b></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ²</td><td align="right"><b>759,9</b></td><td align="right">744,7</td><td align="right">⚪ <b>1,02×</b></td></tr>
<tr><td align="left">Abstand zum Original (KL, Satz 512) ³ <i>(vorläufig)</i></td><td align="right"><b>0,3376</b></td><td align="right">0,3591</td><td align="right">🟢 <b>1,06×</b></td></tr>
</tbody>
</table>

¹ Gleichauf: Die Spannen der Läufe überlappen.

² llama.cpp mit seiner schnelleren Einstellung (ohne Entwurf). Gleichauf: Die Spannen der Läufe überlappen.

³ Genauigkeitsprüfung mit 128 Texten; der 16K-Teil folgt.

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

- Nur NVIDIA-Karten der Reihen RTX 30, 40 und 50 (und die Profikarten dieser Generationen). macOS, AMD und Intel
  noch nicht – geplant (siehe [Geplant](#geplant)).
- Delta hält ein Modell zur gleichen Zeit; ein Wechsel startet den Server neu.
- Modelle mit «Nicht optimiert» laufen über llama.cpp und sind langsamer als optimierte. Gemma 4 läuft über Delta;
  Gemma 4 versteht Bilder jetzt auch in Delta (12B, 26B-A4B, 31B).
- Ohne Werkzeuge bleibt nur Qwen3.6-12B.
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
