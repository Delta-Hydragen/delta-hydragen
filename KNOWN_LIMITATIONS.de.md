# Bekannte Grenzen

[English](KNOWN_LIMITATIONS.md)

Delta HydraGen 0.1.0-beta.12 ist eine Vorabversion. Das hier ist bekannt; Rückmeldungen dazu helfen trotzdem
([Rückmeldung](FEEDBACK.de.md)).

## Hardware und System

- Nur NVIDIA-Grafikkarten mit Compute Capability 8.6, 8.9 oder 12.0 (RTX 30, RTX 40, RTX 50 und die Profikarten dieser
  Generationen). Ohne passende Karte startet die App, aber kein Modell. AMD- und Intel-Grafikkarten gehen noch
  nicht – geplant, siehe [Ausblick](#ausblick).
- Nur Windows (x64) und Linux (x86_64); macOS noch nicht – geplant, siehe [Ausblick](#ausblick). Unter Linux ist die Installation mit Ubuntu 22.04, 24.04 und 26.04
  geprüft, mit anderen Distributionen nicht.
- Rechner mit mehreren Karten: Die Rechnung, ob ein Modell passt, nimmt die grösste Karte, nicht unbedingt die, auf
  der das Modell startet.
- Das Tempo in den Modelllisten ist eine Schätzung aus der gemessenen Speicherbandbreite bzw. dem Datenblatt. Sind auf
  der Karte schon mehr als 4 GiB belegt, misst der Bench sie nicht.
- Belegen andere Programme viel Grafikspeicher, startet der Server mit kleinerem Kontext; die App startet dann einmal
  mit dem Vorschlag des Servers neu. Bei sehr knappem Grafikspeicher startet der Server ohne Entwurf (MTP); die
  Prüfung sagt das jetzt vorher richtig an.

- Unter Linux liegen Lizenzschlüssel und Tokens nur in einem Schlüsselbund (Secret Service, zum Beispiel
  `gnome-keyring`). Ohne ihn speichert die App die übrigen Einstellungen und sagt, was zu installieren ist.
## Installation und Updates

- Die Windows-Programme sind signiert. Bei einem neu signierten Programm kann Windows die Warnung von SmartScreen
  trotzdem zeigen, bis es das Programm kennt ([Anleitung](USER_GUIDE.de.md#1-installation-unter-windows)).
- MSI und `.deb` aktualisieren sich nicht selbst, sie zeigen einen Link zur neuen Version.
- Update von 0.1.0-beta.10 oder älter: Bricht «Jetzt aktualisieren» mit einem Fehler ab, wähle unter Einstellungen → Allgemein →
  Updates «Jetzt suchen» oder starte die App neu, dann noch einmal «Jetzt aktualisieren». Ab 0.1.0-beta.11 ist das nicht mehr
  nötig.

## Modelle

- Nur GGUF-Dateien. Bauarten, die Delta nicht unterstützt, kennzeichnet die App.
- Ein Modell zur gleichen Zeit; ein Wechsel startet den Server neu.
- Modelle mit «Nicht optimiert» laufen unter Windows über das mitgelieferte llama.cpp und sind langsamer als optimierte. Gemma 4 läuft über
  Delta; Gemma 4 versteht Bilder jetzt auch in Delta (E2B, E4B, 12B, 26B-A4B, 31B).
- **Linux, kein llama.cpp dabei:** Die App bringt llama.cpp in 0.1.0-beta.12 nur unter Windows mit. Unter Linux starten
  darum nur Modelle, die Deltas eigener Server rechnen kann.
- Qwen3.8-27B und Gemma 4 31B brauchen rund 24 GB Grafikspeicher.
- Qwen3.6-12B und Muse Glimmer 1.5 30B bekommen keine Werkzeuge; alle anderen Modelle im Katalog schon.
- Bei sehr vielen gleichzeitigen Anfragen kostet der Entwurf mehr, als er bringt. Ein einzelner Chat ist nicht betroffen.
- Einen selbst gesetzten Kontext begrenzt die App auf das, was sicher auf die Grafikkarte passt. Reicht der
  Arbeitsspeicher nicht für den eingestellten Kontext, startet Delta mit einem kleineren Kontext und sagt das.
- Bilder verstehen nur Modelle mit Bildteil («Kann Bilder»). Auf Karten mit rund 16 GB (z. B. RTX 4080, RTX 5080,
  RTX A4000) schreibt ein Modell mit Entwurf (MTP) bei eingeschalteten Bildern etwa ein Drittel langsamer; die
  Modellliste bietet dort «Bilder an» oder «Bilder aus».
- Der allererste Start mit einer neuen Modelldatei dauert länger, weil Delta die Datei einmal gegen gekippte Bits
  prüft: bei Qwen4-35B-A3B auf der RTX 5090 etwa 20 s statt etwa 5 s. Ab dem zweiten Start fällt das weg.
- Damit Delta ähnliche Antworten schneller schreiben kann, behält es frühere Antworten und das Ende deiner Fragen in
  einem Gedächtnis im Arbeitsspeicher (höchstens 32 768 Tokens), bis das Modell entladen wird oder du die App ganz
  beendest. Löschst du einen Chat, wird dieses Gedächtnis geleert. Auf die Platte wird dafür nichts geschrieben.
  Abschaltbar in den Einstellungen («Aus früheren Antworten schneller schreiben»).
- Qwen4-35B-A3B auf der RTX 5090 mit vielen offenen Programmen: Mit dem vorgeschlagenen Kontext kann ein Teil des Modells in
  den Arbeitsspeicher ausweichen. Es schreibt dann langsamer.
- Füllt ein Modell die Karte fast ganz, kann die App beim Start einen kleineren Kontext wählen, als sie vorgeschlagen hat. Sie
  startet das Modell dann von selbst ein zweites Mal und zeigt an, mit wie vielen Tokens Kontext es läuft.
- Stoppen und Modellwechsel unter Windows dauern rund 5 Sekunden länger als nötig, wenn das Modell auf Delta läuft, ebenso das
  Beenden der App. Tun musst du nichts. Wir beheben das in einer späteren Version.
- In den ersten Sekunden nach dem Start füllt Delta auf Karten mit weniger als 32 GB seinen Expertenspeicher im
  Hintergrund. Kommt in dieser Zeit ein sehr langer Prompt, erscheint das erste Wort später als sonst. Nach etwa 15
  Sekunden ist der Speicher voll.
- Deltas NVFP4-Linie für die RTX 50 bietet die App noch nicht an, siehe [Ausblick](#ausblick).
- Gemma 4 26B-A4B auf langsam angebundenen Karten: Mit mehreren Chats gleichzeitig
  ist llama.cpp nach kurzem Prompt schneller <s>(RTX A4000, 4 Chats, mit einem früheren Server: 56,6 gegen 91,3 Tok/s)</s>; der Vergleich wird neu gemessen. Bei sehr grossem Kontext auf
  Karten mit 16 GB und weniger liegen mehr Experten im Arbeitsspeicher; Delta schreibt dann langsamer.
- Bei Gemma 4 mit Bild auf Karten mit wenig Grafikspeicher kommt das erste Wort etwas später als mit llama.cpp.
- Gemma 4 12B, 26B-A4B und 31B: Delta rundet Zwischenwerte auf 8 Bit. An manchen Stellen kann darum ein anderes Wort
  stehen, als das Modell ohne diese Rundung schreibt. Den Entwurf auszuschalten oder nur einen Chat zu nutzen hilft
  dagegen nicht. Gegen llama.cpp (b13050) mit derselben Datei ist beim 12B und beim 31B kein Unterschied bei der
  Genauigkeit belegt (RTX 5090, Code und Fliesstext, je 64 Texte zu 512 Tokens). Beim 31B mit 8K Tokens (je 16 Texte,
  gewertet die letzten 512 Tokens) ist kein Unterschied zu llama.cpp belegt: Code im Mittel −4,6 % (95-%-Bereich −23,5
  bis +19,0 %), Fliesstext im Mittel +0,4 % (95-%-Bereich −11,6 bis +14,1 %). Plus heisst, dass Delta weiter von der
  ungerundeten Rechnung entfernt ist. Das 12B haben wir mit so langen Texten nicht verglichen.
- Gemma 4 26B-A4B mit mehreren Plätzen (mehrere Anfragen gleichzeitig möglich): Der schnellere Rechenweg ist ab Werk
  aus, in unserer Messung war er bei Code ungenauer als llama.cpp. Mit mehreren Chats gleichzeitig kann Delta hier
  langsamer sein als in 0.1.0-beta.11. Mit einem Platz ändert sich nichts.
- **Modell löschen:** Löschst du ein Modell in der App, bleibt eine kleine Datei des Servers mit Speicherwerten liegen (weniger als 1 KB je Modell, Grafikkarte und Treiberversion). Ihr Name enthält den Dateinamen des Modells und die Kennung deiner Grafikkarte. Inhalte aus Chats stehen nicht darin. Du kannst sie von Hand löschen: unter Windows in `%LOCALAPPDATA%\Delta\server\messwerte_alle`, unter Linux in `~/.cache/delta/server/messwerte_alle`. Eine spätere Version soll sie mitlöschen.

### Muse Glimmer 1.5 30B

- **Nur Text:** Den Bildteil des Modells kann Delta HydraGen noch nicht laden. Ist «Denken» ausgeschaltet, gilt die niedrigste Denkstufe des
  Modells.
- **Denkgrenze:** Die «Denkgrenze (Tokens)» in den Einstellungen wirkt bei diesem Modell noch nicht, weder mit Delta
  noch mit llama.cpp, auch wenn die App es dort anders beschreibt. Das Modell kann darum länger nachdenken als
  eingestellt. In unseren Läufen hörte es von selbst auf und antwortete danach vollständig. Nach sehr langem Nachdenken
  kann die Antwort aber abgeschnitten sein oder fehlen. Dauert es dir zu lange, stoppe die Antwort oder schalte «Denken»
  aus. Dann nimmt das Modell seine niedrigste Denkstufe.
- **Werkzeuge und Websuche** sind für dieses Modell noch nicht freigegeben und darum im Chat aus. Im Expertenmodus geht es mit
  «Werkzeuge trotzdem versuchen».
- **Entwerfer auf Karten mit 16 GB:** Der Entwerfer DFlash-2 passt dort nur neben UD-IQ3_XXS und nur, wenn sonst fast nichts
  Grafikspeicher belegt. Gemessen haben wir das nur auf einer RTX A4000 unter Windows ohne Bildschirm. Nach unserer Rechnung startet das Modell vorerst
  auch auf RTX 40 und RTX 50 mit 16 GB meist ohne ihn, unter Linux auf jeder 16-GB-Karte. Einstellen musst du nichts. In diesen Fällen kannst du
  beim Herunterladen «Entwerfer mitladen» ausschalten und sparst 1,9 GB.
- **Karten mit 16 GB und angeschlossenem Bildschirm:** Dort fehlt neben dem Modell der Platz für den Entwerfer DFlash-2. Das
  Modell startet ohne ihn und schreibt darum langsamer. Das ist gerechnet: Mit einem Bildschirm an einer 16-GB-Karte haben wir
  es nicht gemessen. Dasselbe gilt, wenn andere Programme die Karte mitnutzen.
- **Weitere Fragen bei wenig Arbeitsspeicher:** Damit weitere Fragen auf 16-GB-Karten schnell beginnen, braucht Delta beim Start
  des Modells mindestens rund 9 GB freien Arbeitsspeicher, mit sehr langem Kontext bis rund 10,5 GB und für mehrere Chats
  entsprechend mehr. Ist weniger frei, läuft das Modell trotzdem, liest aber bei jeder weiteren Frage den ganzen Chat neu. In
  einem Chat mit rund 5500 Tokens kam das erste Zeichen auf unserer RTX A4000 dann nach knapp 7 statt nach 0,4 Sekunden, in
  längeren Chats dauert es länger. Einen Hinweis darauf zeigt diese Version nicht. Schliesse andere Programme und starte das
  Modell neu.
- **Kurze Pause beim Schreiben:** Bei langen Prompts stockt auf 16-GB-Karten eine Antwort nach rund 128 Tokens einmal für etwa
  0,2 Sekunden, während Delta den Stand des Chats sichert. Kürzere Antworten, Denkteil mitgezählt, stocken nicht, solange nur
  ein Chat läuft.
- **Karten mit 12 GB und weniger:** Delta startet das Modell dort nicht selbst, und die App schlägt es nicht vor. Hast du die kleinere Datei
  UD-IQ2_M selbst geladen, startet sie unter Windows mit dem mitgelieferten llama.cpp. Ein Teil liegt dann im Arbeitsspeicher, und das Modell
  schreibt deutlich langsamer, als wenn es ganz auf der Karte läge.

## Messwerte

- Die Vergleiche in den [Messwerten](BENCHMARKS.de.md) wurden auf einer RTX 5090 mit einer Leistungsgrenze von 400 W
  gemessen. Deltas eigene Werte der RTX 5090 bei voller Leistung (600 W) stehen in Abschnitt 4 der Messwerte, ohne
  Faktoren gegen andere Programme.

## Werkzeuge und MCP

- Die Websuche schickt Suchanfragen und abgerufene Adressen an den gewählten Suchanbieter. Anbieter ohne Schlüssel
  können eine Grenze je Internetanschluss haben.
- MCP-Server: unterstützt sind lokale Programme und Streamable HTTP, nicht die alte Übertragung «SSE». Adressen ohne
  `https://` gehen nur für diesen Rechner und das eigene Netz.
- Ein MCP-Server bekommt alles, was das Modell beim Aufruf mitgibt. Trag nur Server ein, denen du vertraust.
- Konsolenbefehle sind zuerst aus und fragen bei jedem Befehl.

## Chat und Projekte

- PDF und Word: Das Modell bekommt nur den ausgezogenen Text, keine Bilder und kein Layout.
- PDF: Der Text folgt der Reihenfolge, in der er in der Datei steht. Bei mehrspaltigen Seiten aus manchen Programmen
  kann er zwischen den Spalten springen. Bei gedrehtem oder senkrechtem Text stimmen Zeilen und Abstände nicht immer.
- Gescannte PDF ohne Textebene: keine Texterkennung; Delta meldet, dass es keinen Text gibt.
- PDF mit Kennwort werden nicht gelesen (nur solche, die sich ohne Kennwort öffnen lassen). Die Meldung sagt dann, die
  Datei liess sich nicht lesen; das Kennwort nennt sie nicht.
- Word: nur `.docx`. Gelesen wird der Haupttext, nicht Kopf- und Fusszeilen, Fussnoten oder Kommentare.
- Excel (`.xlsx`, `.xls`, `.ods`): je Blatt eine Tabelle mit den gespeicherten Werten (bei Formeln das zuletzt
  berechnete Ergebnis), keine Diagramme und keine Formatierung; höchstens 50 Blätter, 20 000 Zeilen und 200 000 Zellen
  je Datei, darüber steht im Text, was weggelassen wurde.
- PowerPoint: nur `.pptx`; eine alte `.ppt` bitte als `.pptx` speichern. Gelesen werden Text, Tabellen und Notizen je
  Folie, keine Bilder und Diagramme.
- Excel, PowerPoint und Dokumente im Chat sind nur mit nachgebauten Testdateien geprüft, noch nicht mit echten
  Office-Dateien aus dem Alltag. Rückmeldungen dazu helfen sehr.
- Audio und Video werden noch nicht gelesen.
- Ein Dokument im Chat, das nicht in den freien Platz passt, geht nur gekürzt («Gekürzt senden») oder bleibt im Projekt
  («Ins Projekt legen (nur abgelegt)», nur in einem Chat im Projekt).
- Grenzen je Projekt: höchstens 64 Dateien und 32 MiB; Dokumente (PDF, Word, Excel, PowerPoint) je höchstens 32 MiB,
  ausgezogener Text höchstens 2 MiB. Das Projektwissen muss in den Kontext passen; Delta kürzt nicht still, sondern
  weist ab.
- Ein ganzes Projekt lässt sich noch nicht exportieren. Chats gehen einzeln (Markdown, JSON).

## API und Claude Code

- Die API ist nur von diesem Rechner aus erreichbar (127.0.0.1) und hat keine Schlüssel; Zugriff aus dem Netzwerk gibt
  es noch nicht.
- Mit einem Platz rechnet Delta eine Anfrage nach der anderen: Arbeitet Claude Code, wartet der Chat. Jeder weitere
  Platz braucht eigenen Speicher für den Kontext. Auf Karten bis 12 GB ist die Zahl der Plätze begrenzt.
- Mit Claude Code geprüft ist nur Qwen4-35B-A3B.

## Sprachen und Bedienung

- Französisch, Italienisch, Spanisch, Portugiesisch (Brasilien), Japanisch, Chinesisch, Russisch und Arabisch hat ein
  KI-Modell übersetzt; Muttersprachler haben sie noch nicht gelesen. Deutsch und Englisch sind die Vorlage.
- Bildschirmleser: automatisch geprüft (axe, WCAG 2.1 AA), noch nicht von Hand mit NVDA.

## Noch wenig geprüft

Hier sind Rückmeldungen besonders willkommen:

- Dateien aus dem Explorer bzw. Dateimanager ins Fenster ziehen.
- «Ordner wählen…» und «Ordner öffnen» in der installierten App, unter Linux auf einem echten Desktop.

- **Zweite Grafikkarte (Gemma 4 26B-A4B):** experimentell und ab Werk aus, Schalter in der App. Sie hilft nur,
  wenn auf der ersten Karte wenig Platz für die Experten bleibt, mit mehreren Chats auch bei etwas mehr Platz; sonst
  bleibt Delta bei einer Karte. Nur unter Windows geprüft.

## Ausblick

- Ist die Systemsprache keine Sprache der App, startet die App auf Englisch statt auf Deutsch. (Die Sprache oder «Wie das System» lässt sich schon heute in den Einstellungen wählen.)
- NVFP4 für RTX 50 folgt nach 0.1.0.
- Apple Silicon (Mac) und AMD-Grafikkarten sind geplant, noch ohne Termin. Intel Arc und NVIDIA GB10 sind im Test, siehe [README](README.de.md#geplant).
