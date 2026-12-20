# Änderungen

[English](CHANGELOG.md)

Alle wichtigen Änderungen an Delta HydraGen, die neueste zuerst. Das Datum ist das Datum der Veröffentlichung.

### 0.1.0-beta.11 (20.12.2026)

Vorabversion mit neuem Server (mitgeliefert, Version unter «Über Delta HydraGen»).

**Neu**

- **Gemma 4 E4B und E2B über Delta:** Die beiden kleinen Gemma-4-Modelle stehen jetzt in der Modellauswahl und laufen
  über Deltas eigenen Server, ab Werk auch mit Bildern. Gegen llama.cpp auf einer RTX A4000 mit einem Chat (Delta ab Werk mit MTP-Entwurf,
  llama.cpp ohne): Schreiben mindestens 1,13× so schnell, fertige Antwort mindestens 1,19×, Prefill 1,03–1,17×; das erste
  Wort nach einem grossen Bild kommt etwas später (0,93–0,96×). Messwerte in [Abschnitt 1.9](BENCHMARKS.de.md#19-gemma-4-e4b-und-e2b-gegen-llamacpp--rtx-a4000).
- **Zweite Grafikkarte (experimentell, ab Werk aus, Windows):** Mit mehreren Chats gleichzeitig rechnet die zweite
  Karte jetzt auch dann mit, wenn auf der ersten etwas mehr Platz ist (eigene Grenze für breite Runden); für einen
  einzelnen Chat gilt die Grenze wie bisher.
- **Experten auf dem Prozessor:** Delta nimmt ab Werk einen Faden je Kern statt aller Threads.
- **Bilder schneller vorbereitet:** Die Vorbereitung eines Bildes auf dem Prozessor ist schneller, mit gleichem
  Ergebnis.
- **Signierte Bausteine des Installers:** Auch die NSIS-Plugins und die Sprachwahl des Windows-Installers sind jetzt
  signiert.

**Behoben**

- **Update über zwei Versionen:** Wer zwei Versionen zurückliegt (zum Beispiel 0.1.0-beta.9), bekommt das Update
  jetzt direkt angeboten.
- **«davon Bildteil» bei Gemma 4:** Die Anzeige nennt jetzt den Platz, den der Bildteil auf der Karte braucht (Gemma 4
  12B: 0,3 statt 0,8 GiB); was «Bilder aus» spart, steht getrennt daneben.
- **Kontextangabe bei Gemma 4 12B und 31B:** Die Angabe vor dem Start rechnet den Entwurf (MTP) jetzt wie der Server;
  bisher zeigte sie dort oft einen kleineren Kontext ohne Entwurf.
- **Linux:** Der Server-Teil (Serverpaket, `.deb`, AppImage) enthält jetzt ebenfalls den Lizenztext (EULA 1.0) statt
  eines Platzhalters.
- **usage:** Die Zahl der geschriebenen Tokens stimmt jetzt (vorher fehlten eingesetzte Tokens).

**Server (mitgeliefert)**

- Gemma 4 E2B und E4B rechnen über Delta statt über llama.cpp (Text und Bilder); ihre Antworten sind darum nicht mehr
  Bit für Bit die von llama.cpp, in den Proben aber gleich gut. Alle übrigen Textwege rechnen Bit für Bit wie
  0.1.0-beta.10.

**Bekannt**

- Linux braucht einen Schlüsselbund (Secret Service, zum Beispiel `gnome-keyring`), um Lizenzschlüssel und Tokens zu
  speichern.
- Zweite Grafikkarte: experimentell und ab Werk aus; mit zwei Karten nur unter Windows geprüft.
- Gemma 4 26B-A4B auf langsam angebundenen Karten: Mit mehreren Chats gleichzeitig ist llama.cpp nach kurzem
  Prompt schneller.
- Bei Gemma 4 mit Bild auf Karten mit wenig Grafikspeicher kommt das erste Wort etwas später als mit llama.cpp; die
  Antwort ist insgesamt gleich schnell oder schneller. Bei E4B und E2B auf einer RTX A4000 kommt das erste Wort
  nach einem grossen Bild 0,93–0,96× so schnell; geschrieben wird danach schneller (Abschnitt 1.9).

### 0.1.0-beta.10 (20.12.2026)

Vorabversion mit neuem Server (mitgeliefert, Version unter «Über Delta HydraGen»).

**Neu**

- **Gemma 4 über Delta:** Alle Gemma-4-Modelle (12B, 26B-A4B und 31B) laufen in der App jetzt über Deltas eigenen
  Server statt über llama.cpp. Gemma 4 versteht Bilder jetzt auch in Delta (12B, 26B-A4B, 31B).
  Messwerte für 31B und 26B-A4B: [Messwerte](BENCHMARKS.de.md), Abschnitte 1.4 und 1.5.
- **Experten im Arbeitsspeicher rechnet die CPU (Gemma 4 26B-A4B):** Passen nicht alle Experten auf die Karte,
  rechnet Delta die Experten im Arbeitsspeicher jetzt auf dem Prozessor, statt sie für jedes Token auf die Karte zu
  kopieren. Das schaltet sich ab Werk ein, wenn die Verbindung zur Grafikkarte langsamer als 5 GB/s ist (zum Beispiel
  PCIe 3.0 x4); sonst bleibt das Kopieren. Gleiche Antworten wie vorher. Gemessen auf einer RTX A4000 (PCIe 3.0 x4),
  ein Chat:
  - mit 16 GiB 1,24–1,35× schneller als vorher und 1,06–1,46× so schnell wie llama.cpp;
  - auf 10 GB begrenzt 4,4–5,1× schneller als vorher (36,8 statt 7,2 Tok/s nach 1K-Prompt) und bis 1,19× so schnell
    wie llama.cpp;
  - mit 16 GiB und vier Chats gleichzeitig nach kurzem Prompt liegt llama.cpp vorn (0,62×); daran arbeiten wir.
  Einzelheiten in den [Messwerten](BENCHMARKS.de.md#17-gemma-4-26b-a4b-mit-experten-im-arbeitsspeicher--rtx-a4000). Auf
  einer RTX 5090 (PCIe 5.0 x16) ist das Kopieren schneller, dort bleibt es aus.
- **Zweite Grafikkarte (experimentell, ab Werk aus, Windows):** Gemma 4 26B-A4B kann Experten auf eine
  zweite Karte legen; einschalten unter Einstellungen → Modelle → Server mit «Zweite Grafikkarte nutzen
  (experimentell)». Das hilft, wenn auf der ersten Karte sehr wenig Platz ist; sonst bleibt Delta bei einer Karte. Die Antworten bleiben gleich. Unter
  Linux mit zwei Karten noch nicht geprüft. Gemessen unter Windows (RTX 5090 + RTX
  A4000, 1 Chat): 1,41× so schnell wie llama.cpp auf denselben zwei Karten nach 1K-Prompt (132,4 gegen 93,6 Tok/s)
  und 1,14× nach 8K (103,1 gegen 90,7); gegen eine Karte allein noch kein belegter Gewinn. Einzelheiten und Bedingungen
  in den [Messwerten](BENCHMARKS.de.md#18-gemma-4-26b-a4b-auf-zwei-grafikkarten--rtx-5090--rtx-a4000).
- **Signierte Windows-Programme:** App, Installer, Deinstallationsprogramm,
  Server und das mitgelieferte llama.cpp sind mit einem Zertifikat für die Code-Signatur signiert.
- **Version in der Statuszeile:** Die Version steht rechts in der Statuszeile; ein Klick führt zu Einstellungen →
  Allgemein → Updates.
- **Lizenztext in der App:** Die Lizenz (EULA, Version 1.0 vom 19.12.2026) liegt jetzt der App und den Installern
  bei: auf der Lizenzseite der Installer, unter «Über Delta HydraGen» → «Lizenz» und als Datei `LICENSE`. Hinweise zu Software Dritter liegen
  als `THIRD_PARTY_NOTICES` bei.

**Behoben**

- **«Grafikspeicher knapp» nur bei echtem Mangel:** Die Warnung erscheint nur noch, wenn der Kontext gekürzt werden
  musste. Dass der Server den Speicher der Karte für sich reserviert, ist normal; weniger gleichzeitige Chats oder ein
  nicht geladener Entwurf stehen als neutraler Hinweis da.
- **Lizenz:** Abzeichen und Text zeigen die gültige Firmenlizenz, zum Beispiel «Business – Micro» statt «Privat». Das
  Feld «Kunde» zeigt die E-Mail, wenn kein Name hinterlegt ist.
- **Server-Version:** Bei «Vorversion: keine» steht jetzt, wann es eine gibt.
- **Prüfung bei Gemma 4 26B-A4B auf sehr knapper Karte:** Die Prüfung sagte manchmal etwas mehr Expertenplätze zu,
  als der Server anlegte; jetzt nie mehr als der Server. Antworten unverändert.
- **Linux:** Fehlt ein Schlüsselbund (Secret Service), scheitert die App nicht mehr still. Einstellungen ohne
  Geheimnisse werden gespeichert; für Lizenzschlüssel und Tokens zeigt sie, was zu installieren ist (zum Beispiel
  `sudo apt install gnome-keyring`), und einen Knopf «Erneut versuchen». Geheimnisse landen nie in einer Datei.

**Server**

- **Prüfung und Start sind einig:** Bei sehr knappem Grafikspeicher startet der Server ohne Entwurf (MTP); die Prüfung
  sagt das jetzt vorher richtig an. Für Gemma 4 31B entspricht die Kontextempfehlung dem tatsächlichen Start.
- **Schneller bei langen Prompts:** Die fertige Antwort nach 16 000 Tokens Prompt kommt auf der RTX 5090 rund 3 % früher (Qwen4-35B-A3B mit Bildteil, Experten in NVFP4, 16K-Prompt).
- **Gemma 4 26B-A4B auf langsam angebundenen Karten:** wechselt nicht mehr zu llama.cpp, sondern bleibt bei Delta,
  mit CPU-Weg, wo die Verbindung langsamer als 5 GB/s ist. Auf Karten mit 16 GB ist die empfohlene Kontextlänge darum
  grösser.
- Antworten unverändert.

### 0.1.0-beta.9 (19.12.2026)

Vorabversion mit neuem Server (mitgeliefert, Version unter «Über Delta HydraGen»).

**Neu**

- Websuche und «Seite lesen» deutlich ruhiger: Eine Website lässt sich mit «Für ‹Website› in diesem Chat erlauben»
  einmal freigeben, auch wenn der Chat Dateien gelesen hat. Adressen aus den Suchergebnissen und aus gelesenen Seiten
  brauchen keine Bestätigung mehr. Adressen, die das Modell selbst zusammensetzt, ruft die App nicht ab.
- Stabilere Suche: Gleiche Suchen kommen 15 Minuten aus dem Zwischenspeicher, je Anbieter gilt ein Mindestabstand, und
  bei einem Limit geht dieselbe Suche an den nächsten Anbieter der Reihe. In den Einstellungen siehst du die Reihenfolge
  und ob ein Anbieter gerade bremst; ein eigener Schlüssel (z. B. Brave oder Tavily) macht die Suche zuverlässiger.
- Sprache: Beim ersten Start nimmt die App die Sprache deines Systems, wenn sie eine der zehn Sprachen ist, sonst
  Englisch. In den Einstellungen änderbar wie bisher.
- Updates: Die App sucht beim Start und danach jede Stunde nach Updates (abschaltbar wie bisher).

**Behoben**

- Schnellerer Rückfall auf llama.cpp: Läuft ein Modell über llama.cpp, legt die App auf Karten mit wenig Grafikspeicher
  mehr Experten auf die Karte (die Einbettungstabelle mancher Qwen4-Dateien zählt nicht mehr mit). Das schreibt deutlich
  schneller als bisher.
- Start neben anderen Programmen auf der Karte: Lehnt der Server den gewünschten Kontext ab, startet die App einmal mit
  dem Kontext neu, den er vorschlägt, und sagt es.
- «Seite lesen» bricht bei grossen PDFs nicht mehr nach 10 Sekunden ab, sondern nutzt die Zeit des Werkzeugs.
- Nach einer fehlenden Seite (404) rät das Modell keine weiteren Adressen derselben Website; nach drei Fehlversuchen in
  einer Antwort ist Schluss.
- Suchen je Antwort begrenzt (zwei je Schritt, vier je Antwort), damit kein Anbieter ins Limit läuft.

**Server**

- Start neben anderen Programmen auf der Karte: Der Server wählt bei fremder Belegung den Platz für die Experten jetzt
  wie die Prüfung und startet auch dort, wo er bisher ab rund 10 GB fremder Last abgelehnt hat.
- Die Prüfung rechnet bei fremder Belegung wie der Server und nennt bei zu grossem Kontext einen Vorschlag, der passt.
- Antworten unverändert.

### 0.1.0-beta.8 (18.12.2026)

Vorabversion mit neuem Server (mitgeliefert, Version unter «Über Delta HydraGen»).

**Neu**

- Delta HydraGen weiss, wer es ist: Das Modell kennt die App, das Modell, auf dem es gerade läuft, deinen Rechner,
  seine Werkzeuge und deine MCP-Server und sagt, wo du was einstellst. Im Expertenmodus lässt sich das abschalten.
- Werkzeuge für fast alle Modelle: Qwen4-35B-A3B in der kompakten Fassung (Q3), Qwen3.8-27B, Gemma 4 31B und
  26B-A4B, Qwen3.6-35B-A3B sowie Qwen3.5-9B, -4B und -2B können jetzt im Web suchen und die übrigen Werkzeuge nutzen.
  Ohne Werkzeuge bleibt nur Qwen3.6-12B.
- Text als Datei speichern: Das Modell legt .txt, .md, .csv und .json an, im Projekt bei dessen Ausgaben, ohne Projekt
  im Ordner «Downloads». Die Karte bietet «Öffnen», «Ordner zeigen» und «Rückgängig».
- MCP-Server aus dem Chat: Fügst du einen Block «mcpServers» in den Chat ein, bietet die App «Als MCP-Server
  übernehmen» an, mit derselben Vorschau wie in den Einstellungen. Fehlen nur schliessende Klammern, ergänzt sie diese
  und sagt es.
- Weniger Rückfragen bei MCP: Reine Abfragen lokaler Server laufen ohne Bestätigung. Neu sind «Für diesen Chat
  erlauben» und je Server «Diesem Server vertrauen». Die Bestätigung sagt in Klartext, was passiert.
- Einstellungen in Tabs: Allgemein, Modelle, Werkzeuge, Projekte & Gedächtnis, Hardware & Benchmark und Experten.
- Updates direkt in den Einstellungen: Unter «Updates» steht neben «Jetzt suchen» der Knopf «Update durchführen»,
  sobald ein Update bereitliegt, mit «Was ist neu» zum Aufklappen.

**Behoben**

- Werkzeuge und Websuche sind jetzt auch beim ersten Start auf Karten mit 10 bis 16 GB aktiv (in beta.7 nur ab
  24 GB).
- «Grafikspeicher knapp» erscheint nur noch, wenn es eine echte Folge hat; die Texte sagen immer «Grafikspeicher»
  oder «Arbeitsspeicher».
- «Web» ist gesperrt und sagt warum, wenn das laufende Modell keine Werkzeuge bekommt.
- Erster Start: Tempo-Zahlen erst nach der ganzen Messung; der Kontext vor dem Download ist als Schätzung
  gekennzeichnet.
- Modellliste: Modellnamen brechen nicht mehr um, die Abwandlung von Qwen4 steht bei den Qwen4-Dateien, «Läuft» erst,
  wenn das Modell bereit ist.
- Die Messzeile unter einer Antwort bleibt einzeilig, die Knöpfe daneben.
- Ein MCP-Server mit einer fehlenden Datei in den Argumenten startet nicht dreimal neu, sondern meldet den Pfad.
- Die Seitenleiste endet über der Statusleiste.
- Server: Meldet genau, was er wegen knappen Grafikspeichers kürzen musste, und warum (Grundlage der Warnung in der
  App). Ruhender Desktop-Speicher zählt nicht mehr als belegt; mit stark belegtem Desktop schreiben grosse Modelle
  wieder mit vollem Tempo. Auf Karten mit 16 GB schreiben Qwen4-Modelle schneller (RTX A4000, Qwen4-35B-A3B in der Abwandlung von huihui-ai mit den Einstellungen der App:
  29 statt 23 Tokens/s).
- Bekannt: Die Programme sind noch nicht signiert (Hinweis von SmartScreen unter Windows).

### 0.1.0-beta.7 (17.12.2026)

Vorabversion mit neuem Server (mitgeliefert, Version unter «Über Delta HydraGen»).

**Neu**

- Werkzeuge im Chat (vorerst mit Qwen4-35B-A3B, siehe «Bekannt»): Das Modell kann im Web suchen und Seiten lesen (auch PDF), Word-, Excel- und
  PowerPoint-Dateien lesen und bearbeiten, Daten auswerten, Python in einem geschützten Bereich ausführen, sich Dinge
  merken (allgemein und je Projekt), HTML und Diagramme in einer Vorschau zeigen und MCP-Server anbinden. Die Websuche
  ist ab Werk an und je Chat abschaltbar. Bevor eine deiner Dateien geändert wird, fragt die App nach; Befehle in der
  Konsole sind ab Werk aus und fragen je Befehl nach.
- Neues Vorgabe-Modell für Grafikkarten ab 24 GB: Qwen4-35B-A3B in einer Abwandlung ohne Ablehnungen (huihui-ai),
  ganz auf der Grafikkarte und mit Bildern.
- Zwei Plätze ab Werk, wo der Speicher reicht: zwei Aufgaben gleichzeitig, jede mit grossem Kontext. Mehr Plätze
  lassen sich in den Einstellungen wählen.
- Mehr Kontext bei gleichem Grafikspeicher: Der Zwischenspeicher des Kontexts braucht nur noch halb so viel Platz.
- Nachrichten einreihen: Während eine Antwort läuft, kannst du weiterschreiben. Die Nachrichten werden der Reihe nach
  beantwortet und lassen sich vorher ändern oder löschen.
- Formeln im Chat werden als Formeln dargestellt.
- Nach dem Herunterladen bereitet die App das Modell vor und zeigt den Fortschritt; der erste Start geht danach
  schneller.
- Der erste Start zeigt Tempo und Kontext je Platz.
- Bilder sind ab Werk an, wenn das Modell einen Bildteil hat. Reicht der Speicher nicht, sagt die App warum und
  bietet «Plätze verringern» an.

**Behoben**

- App und Server werden nur noch gemeinsam aktualisiert.
- Die Tempo-Anzeige zeigt den echten Wert über die ganze Antwort; die Verarbeitung der Eingabe steht getrennt daneben.
- Angezeigter und gestarteter Kontext stimmen überein, auch bei Gemma 4. Ein selbst eingestellter Kontext wird auf das
  begrenzt, was sicher auf die Grafikkarte passt.
- «Bilder an» gilt vor dem Herunterladen wie danach.
- Modelle der Llama-Familie auf deinem Rechner starten über llama.cpp, statt als «Noch nicht unterstützt» zu
  erscheinen.
- Modellliste: eine Zahl für «braucht mindestens» überall, klare Angaben bei nicht unterstützten Dateien,
  «Herunterladen» auch dann, wenn die Grafikkarte gerade belegt ist.
- Linux, Grafikkarten mit 10 GB: Qwen4 in der kompakten Fassung (Q3) mit MTP ist wieder so schnell wie in beta.5.

**Bekannt**

- Werkzeuge und Websuche sind beim ersten Start nur auf Grafikkarten ab 24 GB aktiv. Auf Karten mit 10 bis 16 GB in
  der Modellliste Qwen4-35B-A3B (huihui-ai) wählen, dann sind sie dabei; dort schreibt es langsamer. Weitere Modelle mit
  Werkzeugen folgen mit dem nächsten Update.
- Die Programme sind noch nicht signiert (Hinweis von SmartScreen unter Windows).

### 0.1.0-beta.6 (16.12.2026)

Vorabversion mit neuem Server (mitgeliefert, Version unter «Über Delta HydraGen»).

**Neu**

- «Das ist dein Rechner»: Empfehlung und «Weiter» gleich oben, dazu ein Rechner-Index von 0 bis 100 mit den
  Einzelwerten; grösseres Logo und beschriftete Schritte.
- Projektordner: einen Ordner wählen oder anlegen (mit Ausgaben, Artefakte, Notizen). Dateien darin gehören
  automatisch zum Projekt; im Ordner gelöschte verschwinden aus dem Projekt; Entfernen in der App fragt nach.
- Kontext je Modell: Vorschlag und Höchstwert passend zu Modell und Rechner, bei Qwen4 bis 1 Million Tokens. Ein
  Hinweis zeigt, ab wann es langsamer wird; der Kontext gilt je Unterhaltung.
- Speicherbedarf zusätzlich in Prozent der Grafikkarte.
- Bessere Suche und Empfehlung: Dateien in der Suche eingestuft wie die Vorschläge, je Modell eine Empfehlung mit
  Begründung, Genauigkeit («kompakt», «genau» …) und Generation im Klartext, «mit MTP» oder «ohne MTP» sichtbar,
  Tempo kurz mit Herkunft in den Details.
- GGUF-Dateien anderer Anbieter derselben Modelle (zum Beispiel «uncensored»-Fassungen von Qwen4) laufen über
  Delta, auch mit MTP-Kopf aus einer eigenen Datei.
- llama.cpp als Rückfall rechnet auf der NVIDIA-Grafikkarte; der nötige Teil wird bei Bedarf nachgeladen. Fehlt er,
  sagt die App es deutlich.

**Schneller**

- Die erste Anfrage nach dem Start wartet nicht mehr bis zu 4 Sekunden auf die Einrichtung.
- Linux, Grafikkarten mit 8 GB: Qwen4 in der kompakten Fassung (Q3) bis zu 19 % schneller.

**Behoben**

- Zahlen in Bildern, etwa Bestellnummern, liest Qwen wieder richtig; die Denkgrenze wirkt auch bei Qwen3.5.
- Rechner-Seite: ehrliche Angabe, wenn die Grafikkarte beim Messen belegt war; Inhalt auf breiten Bildschirmen
  mittig; Beschriftungen der Skalen überlappen nicht mehr; keine internen Namen mehr in den Details.
- Dasselbe Modell zeigt auf allen Seiten dieselben Zahlen; die Empfehlung springt nach dem Stoppen nicht mehr.
- Die Diagnose findet Modelle auch in Unterordnern.
- «mit MTP» erscheint nicht mehr, wenn der Anschluss der Grafikkarte dafür zu schmal ist.
- Arabisch: Zahl und Einheit stehen in der richtigen Reihenfolge.

**Bekannt**

- Die Programme sind noch nicht signiert (Hinweis von SmartScreen unter Windows).
- Linux, Grafikkarten mit 10 GB: Qwen4 in der kompakten Fassung (Q3) mit MTP kann etwas langsamer sein als in beta.5.
  Die Behebung folgt mit einem der nächsten Updates.

### 0.1.0-beta.5 (15.12.2026)

Vorabversion für die ersten Tester, mit neuem Server (mitgeliefert, Version unter «Über Delta HydraGen»). Verteilt als
Testpaket, noch nicht über die Update-Prüfung; Testfassungen ab dem 13.12.2026 tragen dieselbe Nummer, hier steht der
letzte Stand.

**Neu**

- Mehr Modelle: Gemma 4 31B und Qwen3.8-27B (ab rund 24 GB Grafikspeicher), Gemma 4 26B-A4B (ab rund 10 GB) und
  Qwen3.6-12B (ohne Werkzeuge).
- Qwen4-35B-A3B auch auf Grafikkarten mit 10 GB, in der kompakten Fassung (Q3) mit Teilen des Modells im
  Arbeitsspeicher.
- Erster Start: Die App misst Grafikkarte, PCIe, Arbeitsspeicher und Platte und schlägt ohne Suche Modelle vor, die
  dazu passen, mit geschätztem Tempo.
- llama.cpp als Rückfall: Modelle, die Delta noch nicht rechnet oder die gerade nicht passen, startet die App mit dem
  mitgelieferten llama.cpp, langsamer und deutlich gekennzeichnet.
- Bilder im Chat für Modelle mit Bildteil.
- Denkgrenze in den Einstellungen: So viele Tokens darf ein Modell höchstens nachdenken, danach antwortet es.
- Modelle: Downloads landen unter Windows im Ordner «Modelle» im Installationsordner, auch auf einem anderen Laufwerk.
  Modelle lassen sich ganz löschen (mit Rückfrage); Deinstallation und Update löschen den Ordner «Modelle» nie.
- Updates: anonyme Update-Prüfung über den eigenen Update-Dienst (abschaltbar in den Einstellungen).
- «Diagnose exportieren» (Einstellungen → Hilfe): eine Datei für Rückmeldungen, ohne Schlüssel, Benutzer- und
  Rechnernamen.
- Lizenz: privat, in der Ausbildung und für Non-Profits gratis; Firmen mit Jahreslizenz. Die App sperrt nichts.
- Zehn Sprachen: neu Russisch und Arabisch.

**Bekannt**

- Die Programme sind noch nicht signiert (Hinweis von SmartScreen unter Windows).

### 0.1.0-beta.4 (13.12.2026)

Vorabversion zum Ausprobieren und die erste Fassung für Tester. Sie fasst die internen Testversionen vom 8. bis
10.12.2026 zusammen (0.1.0-beta.1 bis beta.3); deshalb beginnt sie bei beta.4.

- Desktop-App für Windows 10 und 11 sowie Linux (x86_64, `.deb` und AppImage); dieselbe Oberfläche auch im Browser
  (`http://127.0.0.1:40090`). Läuft im Infobereich weiter, wenn das Fenster geschlossen wird.
- Erster Start: Treiber prüfen (klare Meldung je Fall), Rechner messen, Verwendungszweck wählen, passende Modelle
  vorschlagen, mit Empfehlung nach freiem Arbeitsspeicher.
- Chat mit Projekten, Suche und angehefteten Chats; Antworten als Strom mit Abbruch; Messwerte je Antwort.
- Projekte mit eigener Seite: Eingaben (Text, Bilder, PDF, Word, Excel und PowerPoint; bei Dokumenten bekommt das
  Modell den ausgezogenen Text), «immer mitgeben» für jeden Chat im Projekt, Ausgaben und ein Ordner je Projekt.
- Dokumente auch als Anhang im Chat: Tokenzahl vor dem Senden; passt ein Dokument nicht, «Gekürzt senden» oder «Ins
  Projekt legen (nur abgelegt)».
- Modelle: GGUF-Dateien und Ordner auf dem Rechner prüfen, Suche und Download von Hugging Face, Anzeige, ob ein
  Modell auf die Grafikkarte passt, mit geschätztem Tempo.
- Hardware und Schnell-Bench; Statusleiste mit Live-Werten; Statistik je Anfrage mit Verlauf und CSV-Export.
- API-Seite: Schnittstellen im Stil von OpenAI und Anthropic mit Werkzeugaufrufen (z. B. für Claude Code),
  Anleitungen für Claude Code, Python, JavaScript und curl.
- Updates von App und Server mit Signaturprüfung und Rücksprung bei Fehlern.
- Sicherheit: Bilder von fremden Adressen in Antworten werden nicht geladen, sondern als Link gezeigt (gegen
  eingeschleuste Anweisungen, die Daten nach aussen tragen wollen); die Oberfläche läuft mit einer strengen Content
  Security Policy.
- Acht Sprachen; Bedienung mit Tastatur und Bildschirmleser (WCAG 2.1 AA).
- Bekannt: Die Programme sind noch nicht signiert (Hinweis von SmartScreen unter Windows). Als Vorabversion steht
  sie nicht unter «Latest»; die App meldet erst 0.1.0 als Update.
