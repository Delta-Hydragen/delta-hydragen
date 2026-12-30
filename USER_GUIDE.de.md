# Anleitung

[English](USER_GUIDE.md)

Delta-HydraGen 0.1.0-beta.13 (Vorabversion). Überblick und Systemanforderungen: [README](README.de.md).

1. [Installation unter Windows](#1-installation-unter-windows)
2. [Installation unter Linux](#2-installation-unter-linux)
3. [Erster Start](#3-erster-start)
4. [Modelle](#4-modelle)
5. [Chat](#5-chat)
6. [Projekte](#6-projekte)
7. [Werkzeuge und MCP-Server](#7-werkzeuge-und-mcp-server)
8. [Claude Code und andere Programme](#8-claude-code-und-andere-programme)
9. [Updates, Daten, Deinstallieren](#9-updates-daten-deinstallieren)
10. [Einen anderen Rechner als KI-Server nutzen](#10-einen-anderen-rechner-als-ki-server-nutzen)

## 1 Installation unter Windows

Die Dateien stehen unter [Releases](../../releases):

| Datei | Wofür |
| --- | --- |
| `Delta-HydraGen_0.1.0-beta.13_x64-setup.exe` | empfohlen: Installation für den eigenen Benutzer, ohne Adminrechte |
| `Delta-HydraGen_0.1.0-beta.13_x64_de-DE.msi`, `…_en-US.msi` | Verteilung im Unternehmen, mit Adminrechten |
| `SHA256SUMS` | Prüfsummen aller Dateien |

Die App bringt ihren Server mit; die Server-Pakete im Release brauchst du nicht.

**Falls Windows warnt:** Die Programme sind mit einem Zertifikat für die Code-Signatur signiert (Herausgeber: Kohler
Consulting). Bei einem neu signierten Programm kann Windows die Warnung von SmartScreen trotzdem zeigen, bis es das
Programm kennt. Wer sicher
sein will, dass die Datei unverändert ist, vergleicht vorher die Prüfsumme (Schritt 1).

1. Optional: Prüfsumme vergleichen. In PowerShell im Download-Ordner:

   ```powershell
   Get-FileHash .\Delta-HydraGen_0.1.0-beta.13_x64-setup.exe -Algorithm SHA256
   ```

   Der Wert muss mit der Zeile für diese Datei in `SHA256SUMS` übereinstimmen (Gross- und Kleinschreibung zählt
   nicht).
2. Warnt der Browser beim Herunterladen, die Datei im Menü «…» der Download-Liste mit «Beibehalten» behalten.
3. Datei doppelklicken. Erscheint «Der Computer wurde durch Windows geschützt», auf **«Weitere Informationen»**
   klicken, dann auf **«Trotzdem ausführen»**.
4. Sprache wählen, die Lizenzseite lesen und bestätigen.
5. Installationsordner: Die Vorgabe (`%LOCALAPPDATA%\Delta HydraGen`) passt meistens. Modelle, die du in der App lädst,
   landen in dessen Unterordner `Modelle` und brauchen viel Platz (bis rund 37 GB je Modell). Hat das Laufwerk C: wenig
   Platz, wähle hier ein anderes Laufwerk.
6. Fertigstellen; das Häkchen zum Starten ist gesetzt. Unter Windows 10 ohne WebView2 lädt das Installationsprogramm
   es nach (Internet nötig).

Unter Windows lädt die App nach der Installation den nötigen Teil von llama.cpp im Hintergrund (rund 550 MB).

## 2 Installation unter Linux

Installation geprüft mit Ubuntu 22.04, 24.04 und 26.04 (x86_64). Für die NVIDIA DGX Spark (Linux auf ARM, geprüft mit
Ubuntu 24.04) gelten dieselben Schritte mit den Dateien `…_arm64.deb` und `…_arm64.AppImage`. Prüfsummen im Ordner der heruntergeladenen Dateien:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

**.deb** (mit Eintrag im Anwendungsmenü):

```bash
sudo apt install ./delta-hydragen_0.1.0-beta.13_amd64.deb
```

Danach «Delta HydraGen» im Anwendungsmenü starten; das Paket öffnet die App nicht selbst.

**AppImage** (ohne Installation):

```bash
chmod +x delta-hydragen_0.1.0-beta.13_amd64.AppImage
./delta-hydragen_0.1.0-beta.13_amd64.AppImage
```

Meldet die AppImage einen Fehler mit FUSE: `sudo apt install libfuse2` (22.04) bzw. `sudo apt install libfuse2t64`
(24.04 und neuer), oder ohne FUSE starten mit `--appimage-extract-and-run`.

## 3 Erster Start

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/first-start-de-dark.png">
  <img alt="Erster Start: Modelle für diesen Rechner" src="images/first-start-de-light.png">
</picture>

Die App öffnet ein Fenster. Schliesst du es, läuft Delta im Infobereich weiter, damit andere Programme die API
erreichen (abschaltbar in den Einstellungen: «Im Hintergrund weiterlaufen»). Ganz beenden: Symbol im Infobereich →
«Beenden».

1. **«Das ist dein Rechner»:** Delta prüft Grafiktreiber und Karte. Passt etwas nicht, steht dort, was zu tun ist
   (z. B. neuen Treiber von nvidia.com installieren oder den Rechner neu starten), dazu «Erneut prüfen». Bis das
   behoben ist, sind Bench und Modellstart gesperrt; Chats, Projekte und Einstellungen gehen weiter. Delta misst den
   Rechner kurz (Speicherbandbreite der Karte, PCIe, Arbeitsspeicher und Platte; ohne Modell, wenige Sekunden) und
   zeigt einen Rechner-Index von 0 bis 100 mit den Einzelwerten. Empfehlung und «Weiter» stehen ganz oben.
2. **«Wofür möchtest du Delta nutzen?»:** Gespräche, Programmieren (auch mit Claude Code), Lange Dokumente oder
   Mehrere Programme. Danach richtet sich die Empfehlung.
3. **«Modelle für diesen Rechner»:** die Startauswahl, gerechnet für diesen Rechner, mit Status (z. B. «Empfohlen»,
   «Nicht empfohlen» mit Grund), geschätztem Tempo und Kontext je Platz. «Herunterladen» lädt das Modell von Hugging
   Face; danach bereitet die App das Modell vor und zeigt den Fortschritt, dann «Starten». Ein nicht empfohlenes Modell
   lässt sich nach einer Rückfrage trotzdem laden.

Schon Modelle auf dem Rechner? «Ich habe schon Modelle» findet Dateien aus LM Studio, dem Hugging-Face-Cache und
Ollama; «Lokales Modell prüfen» prüft eine einzelne Datei oder einen Ordner.

Das erste Laden nach dem Einschalten dauert länger, weil die Datei von der Platte kommt (Qwen4-35B-A3B: rund 36 GB).
Bereit ist Delta, wenn oben links «Bereit» steht. Bei «Wärmt auf» kannst du schon schreiben; die ersten Antworten
kommen dann etwas langsamer, weil Delta noch Teile des Modells in den Arbeitsspeicher lädt.

## 4 Modelle

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/models-de-dark.png">
  <img alt="Modelle: Dateien auf diesem Rechner mit Passt-Anzeige" src="images/models-de-light.png">
</picture>

Seite «Modelle» in der Seitenleiste, mit drei Reitern:

- **«Auf diesem Rechner»:** die Modelldateien mit der Rechnung, ob sie auf Karte und Arbeitsspeicher passen (auch in
  Prozent der Grafikkarte), und «Starten». «Läuft» steht erst, wenn das Modell bereit ist.
- **«Hugging Face»:** Suche mit Filtern (z. B. «Kann Bilder»); je Datei die Passt-Anzeige und «Herunterladen».
  Gesperrte Modelle brauchen ein Hugging-Face-Token; Delta legt es im Schlüsselspeicher des Systems ab.
- **«Downloads»:** Fortschritt, anhalten, fortsetzen (auch nach einem Neustart der App), abbrechen. Am Ende prüft
  Delta die Prüfsumme.

Modelle mit «Optimiert» rechnet der eigene Server von Delta-HydraGen; andere Modelle startet die App unter Windows mit dem mitgelieferten llama.cpp («Nicht optimiert»), sie laufen dann langsamer. GGUF-Dateien derselben Modelle von anderen
Anbietern (zum Beispiel Fassungen von Qwen4 ohne Verweigerungen) laufen ebenfalls über Delta. Auf Grafikkarten ab 24 GB
ist die Vorgabe Qwen4-35B-A3B in einer Abwandlung ohne Verweigerungen (huihui-ai), ganz auf der Grafikkarte und mit
Bildern.

**Muse Glimmer 1.5 30B** läuft nur mit Text. Mit dem Entwerfer DFlash-2, einer Zusatzdatei von 1,9 GB, schreibt es schneller,
wenn er neben dem Modell auf die Karte passt. Löschst du das Modell, löscht die App auch seinen Entwerfer.

- **Karten ab 24 GB:** Nimm UD-Q4_K_XL. Den Entwerfer lädst du in der Modellzeile.
- **Karten mit 16 GB:** Du hast zwei Dateien zur Wahl. UD-IQ3_XXS (13,1 GB) ist empfohlen, weil der Entwerfer daneben passt, wenn
  sonst fast nichts Grafikspeicher belegt. Die App lädt ihn gleich mit; mit «Entwerfer mitladen» kannst du das ausschalten.
  UD-Q3_K_XL (14,1 GB) ist genauer, läuft dort aber immer ohne den Entwerfer.

Passt ein Modell mit Delta nicht, llama.cpp kann es aber starten, bietet die App unter Windows «Mit llama.cpp starten» an.

**Aus früheren Antworten schneller schreiben** (Einstellungen, «Modelle») ist ab Werk an. Delta schlägt dem Modell dann Stellen
aus früheren Antworten vor. Was dafür im Arbeitsspeicher bleibt, steht unter «Daten und Datenschutz».

Delta hält ein Modell zur gleichen Zeit; ein Wechsel startet den Server mit dem neuen Modell neu. Wo der Speicher
reicht, nutzt Delta zwei Plätze als Vorgabe: zwei Aufgaben zugleich, jede mit eigenem Kontext. Den Kontext schlägt die
App je Modell und Rechner vor (mit Qwen4 bis 1 Million Tokens); ein Hinweis zeigt, ab wo es langsamer wird.

Modellordner: Vorgabe ist der Ordner `Modelle` im Installationsordner (Windows mit `setup.exe`, z. B.
`%LOCALAPPDATA%\Delta HydraGen\Modelle`), bei der MSI `%USERPROFILE%\Delta\Modelle` und unter Linux `~/modelle`;
änderbar in den Einstellungen. Deinstallation und Update löschen diesen Ordner nie. Ein Modell löschen: «Modelle» →
«Auf diesem Rechner» → «Löschen»; die App sagt, wie viel Platz frei wurde.

## 5 Chat

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/chat-de-dark.png">
  <img alt="Chat mit Antwort und Messwerten" src="images/chat-de-light.png">
</picture>

- «Neuer Chat» oben in der Seitenleiste. Das laufende Modell steht im Eingabefeld; ein Klick darauf wählt ein anderes.
- «Senden» schickt die Nachricht. Während einer Antwort kannst du weiterschreiben: Weitere Nachrichten werden der Reihe
  nach beantwortet und lassen sich vorher bearbeiten oder löschen. Esc bricht die laufende Antwort ab.
- Unter jeder Antwort stehen Tokens/s und die Zeit bis zum ersten Token; aufgeklappt alle Messwerte. Dazu Kopieren,
  «Neu antworten lassen» und «Nachricht bearbeiten».
- «Denken» gilt je Nachricht: Das Modell denkt vor der Antwort nach.
- Formeln erscheinen als Formeln.
- **Bilder:** über die Büroklammer, mit Strg+V oder durch Ziehen ins Fenster, nur bei Modellen mit Bildteil («Kann
  Bilder»). Bilder sind an, wenn das Modell einen Bildteil hat; reicht der Speicher nicht, sagt die App warum und
  bietet «Plätze verringern» an. Textdateien (z. B. .txt, .md, .csv, .json, Quellcode bis 256 KB) gehen mit jedem
  Modell.
- **Dokumente** (PDF, Word `.docx`, Excel `.xlsx`, `.xls`, `.ods`, PowerPoint `.pptx`) gehen wie Textdateien in den
  Chat, mit jedem Modell. Das Modell bekommt den ausgezogenen Text, nicht die Datei; am Anhang gibt es «Original
  herunterladen».
  - Vor dem Senden zeigt der Anhang die Tokenzahl («≈ N Tokens»).
  - Passt das Dokument nicht mehr in den Chat, sagt Delta, wie viele Tokens noch frei sind, und fragt: **«Gekürzt
    senden»** oder **«Ins Projekt legen (nur abgelegt)»** (nur in einem Chat im Projekt). Ohne Wahl geht nichts weg;
    Delta kürzt nie still.
  - Eine alte PowerPoint-Datei (`.ppt`) nimmt Delta nicht an: «Bitte als .pptx speichern».
- Menü am Chat in der Seitenleiste: umbenennen, anheften, in ein Projekt verschieben, exportieren (Markdown, JSON),
  löschen. Die Suche oben findet Chats auch in Projekten.
- Bilder von fremden Adressen in Antworten lädt Delta nicht; sie stehen als Link da. Das schützt davor, dass
  eingeschleuste Anweisungen Daten nach aussen tragen.

## 6 Projekte

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/project-page-de-dark.png">
  <img alt="Projektseite mit Chats, Ausgaben und Eingaben" src="images/project-page-de-light.png">
</picture>

- **Anlegen:** in der Seitenleiste bei «Projekte» → «Neues Projekt»: Name und, wenn du willst, eine Anweisung für alle
  Chats. Ein Klick auf den Projektnamen öffnet die Projektseite.
- **Projektseite:** oben Name, Beschreibung, «Bearbeiten», «Ordner öffnen» und «Neuer Chat im Projekt». Links die Chats
  und die Ausgaben, rechts die Eingaben.
- **Eingaben:** «Dateien hinzufügen…», «Text einfügen…», Ziehen oder Strg+V. Möglich sind Text, Markdown, Code, PDF,
  Word (.docx), Excel (.xlsx, .xls, .ods), PowerPoint (.pptx) und Bilder.
  - Mit **«Immer mitgeben»** ist die Eingabe Projektwissen: Sie steht vorne in jedem Chat des Projekts.
  - Ohne steht am Eintrag **«nur abgelegt»**: Die Datei liegt im Projekt und geht an kein Modell.
  - Bei PDF, Word, Excel und PowerPoint zieht Delta den Text aus (Excel je Blatt als Tabelle, PowerPoint je Folie mit
    Notizen). Das Modell bekommt diesen Text, nicht die Datei; die Vorschau zeigt genau diesen Text. Ein gescanntes PDF
    ohne Textebene meldet Delta.
  - Der Balken «Projektwissen belegt … von … Tokens» zeigt, wie viel vom Kontext belegt ist. Passt es nicht mehr, weist
    der Chat ab, statt still zu kürzen: die Kontextlänge in den Einstellungen erhöhen oder Eingaben abwählen.
- **Ausgaben:** im Chat an einer Antwort oder einem Codeblock «Im Projekt speichern». Die Datei steht dann unter
  «Ausgaben». Gibt es den Namen schon, fragt Delta: «Ersetzen» oder unter einem neuen Namen (`…-2`) speichern.
- **Projektordner:** Zuerst liegen die Dateien in der Ablage von Delta. Mit «Eigenen Ordner wählen…» wählst du einen
  vorhandenen Ordner oder legst einen neuen an; alles darin (auch in Unterordnern) gehört dann zum Projekt, und Delta
  legt die Unterordner «Ausgaben», «Artefakte» und «Notizen» an. Dateien aus einem vorhandenen Ordner kommen zuerst
  «nur abgelegt» ins Projekt, bis du «Immer mitgeben» einschaltest. Entfernen in der App fragt vorher nach.
- **Ordner für Projekte:** Einstellungen → «Ordner für Projekte» → «Ordner wählen…»; Delta verschiebt dann alle
  Projektordner dorthin.
- **Löschen:** Die Chats des Projekts bleiben (danach unter «Chats»), der Ordner mit den Dateien auch.

## 7 Werkzeuge und MCP-Server

**Werkzeuge im Chat.** Qwen4-35B-A3B (auch in der kompakten Fassung Q3), Qwen3.8-27B, Gemma 4 31B und 26B-A4B,
Qwen3.6-35B-A3B sowie Qwen3.5-9B, -4B und -2B können Werkzeuge nutzen; ohne Werkzeuge bleibt nur Qwen3.6-12B. Für Muse
Glimmer 1.5 30B sind sie noch nicht freigegeben und darum aus; im Expertenmodus geht es mit «Werkzeuge trotzdem versuchen». Mit
Werkzeugen kann das Modell:

- im Web suchen und Seiten lesen (auch PDF);
- Word-, Excel- und PowerPoint-Dateien lesen und bearbeiten;
- Daten auswerten und Python in einer geschützten Umgebung ausführen;
- sich Dinge merken, allgemein und je Projekt;
- HTML und Diagramme in einer Vorschau zeigen;
- Text als Datei speichern (`.txt`, `.md`, `.csv`, `.json`): im Projekt bei dessen Ausgaben, ohne Projekt im Ordner
  «Downloads»; die Karte bietet «Öffnen», «Ordner zeigen» und «Rückgängig»;
- deine MCP-Server nutzen.

Die App fragt, bevor eine deiner Dateien geändert wird. Konsolenbefehle sind zuerst aus und fragen bei jedem Befehl.

**Websuche.** Im Chat schaltest du sie mit der Weltkugel je Chat ein und aus. Einstellungen → Werkzeuge → «Werkzeuge
und Websuche»: «Websuche in neuen Chats einschalten», der Suchanbieter (manche ohne Schlüssel und ohne Konto, andere
mit deinem eigenen Schlüssel) und «Verbindung prüfen». Nur Suchanfragen und abgerufene Adressen verlassen deinen
Rechner. Bekommt das laufende Modell keine Werkzeuge, ist «Web» gesperrt und sagt warum.

**MCP-Server.** Einstellungen → Werkzeuge → «MCP-Server»:

- **«Server hinzufügen»:** Name und Art (lokales Programm mit Befehl, Argumenten und Umgebungsvariablen oder eine
  Adresse über HTTP mit Kopfzeilen). Werte von Umgebungsvariablen und Kopfzeilen liegen im Schlüsselspeicher deines
  Systems und werden danach nicht mehr angezeigt.
- **«Aus Claude übernehmen»:** «Auf diesem Rechner suchen» liest die Einstellungen von Claude Desktop, Claude Code,
  Cursor und LM Studio (die Dateien werden nur gelesen). Oder einen Eintrag einfügen: JSON mit «mcpServers», zum
  Beispiel aus der Anleitung eines Servers. Übernommene Server sind zuerst ausgeschaltet; schalte sie einzeln ein.
- **Aus dem Chat:** Fügst du einen Block «mcpServers» in den Chat ein, bietet die App «Als MCP-Server übernehmen» an,
  mit derselben Vorschau. Fehlen nur schliessende Klammern, ergänzt sie diese und sagt es.
- **Je Werkzeug:** «Aus», «Jedes Mal fragen» oder «Immer erlauben». Je Server: «Diesem Server vertrauen» (Werkzeuge
  laufen dann ohne Rückfrage, ausser solche, die der Server als zerstörerisch kennzeichnet), «Neu verbinden»,
  «Protokoll» und «Entfernen». Ein Server lässt sich auf die Chats bestimmter Projekte beschränken.
- **Rückfragen:** Werkzeuge eines Servers auf diesem Rechner, die laut Server nur lesen und nichts ausführen, laufen
  ohne Rückfrage. Sonst sagt die Bestätigung in Klartext, was passiert, mit «Für diesen Chat erlauben».
- Fehlt ein Programm, das ein Server braucht (z. B. Node.js, uv, Python, Docker), sagt die App, was zu installieren
  ist. Ein Server mit einer fehlenden Datei in den Argumenten meldet den Pfad.

Trag nur Server ein, denen du vertraust: Ein MCP-Server ist ein fremdes Programm oder ein fremder Dienst und bekommt
alles, was das Modell beim Aufruf mitgibt.

**Delta weiss, was es ist.** Das Modell kennt die App, das Modell, auf dem es gerade läuft, deinen Rechner, seine
Werkzeuge und deine MCP-Server und sagt, wo du was einstellst. Im Expertenmodus lässt sich das abschalten.

## 8 Claude Code und andere Programme

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/api-claude-code-de-dark.png">
  <img alt="Seite API: Claude Code mit Delta" src="images/api-claude-code-de-light.png">
</picture>

Seite «API» in der Seitenleiste. Der Server von Delta ist nur von diesem Rechner aus erreichbar, unter der Adresse,
die die Seite «API» zeigt (normalerweise `http://127.0.0.1:40080`). 40080 ist nur die Vorgabe: Ist der Port belegt,
nimmt Delta den nächsten freien. Nimm deshalb immer den Port von der Seite «API»; in den Beispielen unten steht die
Vorgabe. Ein Schlüssel ist nicht nötig; verlangt ein Programm einen, `delta` eintragen. Jeder Modellname führt zum
Modell, das gerade läuft.

**Claude Code**

1. Ein Modell starten. Empfohlen ist Qwen4-35B-A3B (mit Claude Code geprüft). Andere Modelle sind mit Claude Code nicht
   geprüft; Qwen3.6-12B ruft keine Werkzeuge auf.
2. Seite «API» → Reiter «Claude Code». Delta prüft die Anthropic-Schnittstelle samt Werkzeugen; dann erscheinen unter
   «Claude Code mit Delta» die Zeilen für Windows (PowerShell) und Linux, schon mit Adresse und Modell. Kopieren und in
   einem Terminal ausführen; die letzte Zeile startet `claude`.

   So sehen die Zeilen aus (Beispiel mit Qwen4-35B-A3B und der Vorgabe-Adresse). Tippst du sie selbst ab, übernimm
   bei `ANTHROPIC_BASE_URL` den Port von der Seite «API»:

   ```powershell
   $env:ANTHROPIC_BASE_URL = "http://127.0.0.1:40080"
   $env:ANTHROPIC_AUTH_TOKEN = "delta"
   $env:ANTHROPIC_MODEL = "Qwen4-35B-A3B"
   $env:ANTHROPIC_DEFAULT_SONNET_MODEL = "Qwen4-35B-A3B"
   $env:ANTHROPIC_DEFAULT_OPUS_MODEL = "Qwen4-35B-A3B"
   $env:ANTHROPIC_DEFAULT_HAIKU_MODEL = "Qwen4-35B-A3B"
   $env:CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC = "1"
   $env:CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS = "1"
   claude
   ```

   ```bash
   export ANTHROPIC_BASE_URL="http://127.0.0.1:40080"
   export ANTHROPIC_AUTH_TOKEN="delta"
   export ANTHROPIC_MODEL="Qwen4-35B-A3B"
   export ANTHROPIC_DEFAULT_SONNET_MODEL="Qwen4-35B-A3B"
   export ANTHROPIC_DEFAULT_OPUS_MODEL="Qwen4-35B-A3B"
   export ANTHROPIC_DEFAULT_HAIKU_MODEL="Qwen4-35B-A3B"
   export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC="1"
   export CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS="1"
   claude
   ```

   Die Zeilen gelten nur für dieses Terminal. `delta` ist ein Platzhalter; Delta prüft das Token nicht.
3. **Chat und Claude Code gleichzeitig:** Dafür braucht es mindestens 2 Plätze. Wo der Speicher reicht, nutzt Delta
   schon als Vorgabe zwei Plätze. Mit einem Platz rechnet Delta eine Anfrage nach der anderen; arbeitet Claude Code,
   wartet der Chat. Ändern: Einstellungen → «Expertenmodus» einschalten → Reiter «Experten» → unter «Engine»
   «Gleichzeitige Anfragen» setzen. Der Server startet dafür neu, und jeder Platz braucht eigenen Speicher für den
   Kontext. Auf Karten bis 12 GB ist die Zahl der Plätze begrenzt.
4. **Kontext:** Claude Code schickt schon mit der ersten Anfrage rund 20 000 Tokens (in unseren Proben mit
   Qwen4-35B-A3B). Die Seite «API» zeigt den Kontext je Platz; reicht er nicht, in den Einstellungen die Kontextlänge
   erhöhen.

**OpenAI-Clients** (Python, JavaScript, curl, Agenten): Basis-Adresse ist die Adresse, die die Seite «API» zeigt
(normalerweise `http://127.0.0.1:40080`), mit `/v1` dahinter; Schlüssel `delta`, Modell `delta` (jeder Name geht). Die
Seite «API» zeigt fertige Beispiele für Python, JavaScript und curl, schon mit dem richtigen Port.

```bash
OPENAI_BASE_URL=http://127.0.0.1:40080/v1
OPENAI_API_KEY=delta
```

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:40080/v1", api_key="delta")
antwort = client.chat.completions.create(
    model="delta",
    messages=[{"role": "user", "content": "Sag in einem Satz, wer du bist."}],
)
print(antwort.choices[0].message.content)
```

**Programme mit Anthropic-Schnittstelle:** Basis-Adresse ohne `/v1`, also die Adresse, die die Seite «API» zeigt
(normalerweise `http://127.0.0.1:40080`; Weg `/v1/messages`), Schlüssel beliebig.

«Probeanfrage senden» auf der Seite «API» schickt eine kurze Frage und zeigt die Antwort. Anfragen anderer Programme
stehen in der «Statistik» als eigene Zeilen.

## 9 Updates, Daten, Deinstallieren

**Updates**

- Delta sucht beim Start und einmal am Tag nach Updates (Einstellungen → Allgemein → «Updates» → «Anonyme
  Update-Prüfung», Vorgabe an). Gesendet werden Version, System, Kartenklasse (grob), eine zufällige ID, Lizenz ja/nein
  und Firmenhinweis ja/nein; keine Namen, keine Dateien, die IP-Adresse wird nicht gespeichert. Aus: keine
  automatische Suche; «Jetzt suchen» geht immer und sendet dann nur Version und System.
- Gibt es ein Update, steht oben links «Update verfügbar», und unter «Updates» erscheint neben «Jetzt suchen» der Knopf
  «Update durchführen», mit «Was ist neu» zum Aufklappen. App und Server werden gemeinsam aktualisiert und nur nach
  deinem Klick; Modelle, Chats und Einstellungen bleiben. Jedes Update ist signiert; veränderte Dateien lehnt Delta ab.
  Startet ein neuer Server nicht, kehrt Delta von selbst zur bisherigen Version zurück; unter «Server-Version» kannst
  du auch selbst zur Vorversion wechseln («Vorversion verwenden»).
- Die Windows-Installation mit `setup.exe` und die AppImage aktualisieren sich selbst. MSI und `.deb` zeigen einen
  Link zur neuen Version; diese dann wie oben installieren.
- Eine neue Version kannst du auch von Hand über die bestehende installieren.

**Daten und Datenschutz**

Chats, Projekte, Modelle und Einstellungen bleiben auf dem Rechner. Ins Internet geht Delta nur für die
Update-Prüfung, für Suche und Downloads auf Hugging Face, für Websuche und Seitenabruf, wenn Werkzeuge genutzt werden,
für MCP-Server im Netz, die du einträgst, und wenn du einem Chat ein Bild über eine Adresse anhängst. Tokens und
Schlüssel liegen nur im Schlüsselspeicher des Systems.

Damit Delta ähnliche Antworten schneller schreiben kann, behält es frühere Antworten und das Ende deiner Fragen in einem
Gedächtnis im Arbeitsspeicher, bis das Modell entladen wird oder du die App ganz beendest. Nur das Fenster zu schliessen genügt
nicht, wenn Delta im Infobereich weiterläuft. Löschst du einen Chat, wird dieses Gedächtnis geleert, und zwar für alle Chats.
Auf die Platte wird dafür nichts geschrieben.

| Was | Windows | Linux |
| --- | --- | --- |
| Einstellungen, Chats, Statistik | `%APPDATA%\Delta` | `~/.local/share/delta` |
| Modelle (Vorgabe) | `Modelle` im Installationsordner (`setup.exe`); MSI: `%USERPROFILE%\Delta\Modelle` | `~/modelle` |
| Projekte (Vorgabe) | `Dokumente\Delta HydraGen\Projekte` | Dokumente-Ordner, `Delta HydraGen/Projekte` |

**Deinstallieren**

- Zuerst die App beenden: Symbol im Infobereich → «Beenden».
- Windows: Einstellungen → Apps → Installierte Apps → «Delta HydraGen» → Deinstallieren.
- Linux: `sudo apt remove delta-hydragen` bzw. die AppImage-Datei löschen.
- Eigene Daten (Einstellungen, Chats, Modelle im Ordner `Modelle`, Projektordner) bleiben und lassen sich von Hand
  löschen.

## 10 Einen anderen Rechner als KI-Server nutzen

[<img alt="Zeichnung aus dem Video: dein PC und der KI-Server im Hausnetz, verschlüsselt verbunden" src="images/remote-sharing.png" width="720">](https://youtu.be/w7sXRtY12Kk)

Ein PC mit starker Grafikkarte, ein Linux-Rechner oder eine NVIDIA DGX Spark kann für deinen PC rechnen. Dazu läuft die
App auf beiden Rechnern im selben Hausnetz.

1. Auf dem Rechner, der rechnen soll: ein Modell starten, dann Einstellungen → Modelle → «Freigabe im Hausnetz» →
   «Diesen PC als KI-Server freigeben» einschalten. Die App fragt einmal nach Rechten für die Firewall (Windows: nur
   private Netze; Linux: ufw oder firewalld, wenn aktiv).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/sharing-server-en-dark.png">
  <img alt="Einstellung «Freigabe im Hausnetz» auf dem Server-PC (englische Oberfläche: «Sharing on the home network»): Schalter an, Firewall offen, ein erlaubtes Gerät" src="images/sharing-server-en-light.png" width="770">
</picture>

2. Auf deinem PC: an derselben Stelle unter «Server im Hausnetz» den Rechner wählen und «Mit … verbinden».
3. Auf dem Rechner, der rechnen soll: «Erlauben». Beide zeigen dieselbe Kennung.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/sharing-request-en-dark.png">
  <img alt="Anfrage auf dem Server-PC (englische Oberfläche): «LAPTOP wants to connect» mit Allow, Decline und Later" src="images/sharing-request-en-light.png" width="412">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/sharing-connected-en-dark.png">
  <img alt="Auf deinem PC (englische Oberfläche): Server im Hausnetz verbunden, unter «Paired servers» gespeichert" src="images/sharing-connected-en-light.png" width="770">
</picture>

Die Rechner finden sich selbst, die Verbindung ist verschlüsselt (TLS 1.3), und nur erlaubte Geräte bekommen Antworten.
Unter «Erlaubte Geräte» entfernst du ein Gerät wieder, unter «Gekoppelte Server» vergisst du einen Server. Schaltest du
die Freigabe aus, schliesst die App die Firewall wieder. Nur für das eigene Netz, nur IPv4. Video: [Remote](https://youtu.be/w7sXRtY12Kk)

**Kontakt**

Fehler und Wünsche bitte als Issue ([Rückmeldung](FEEDBACK.de.md)). Sonst erreichst du das Projekt unter
[swissgiant@deltahydragen.com](mailto:swissgiant@deltahydragen.com).
