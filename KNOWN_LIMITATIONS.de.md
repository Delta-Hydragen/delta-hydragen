# Bekannte Grenzen

[English](KNOWN_LIMITATIONS.md)

Delta HydraGen 0.1.0-beta.11 ist eine Vorabversion. Das hier ist bekannt; Rückmeldungen dazu helfen trotzdem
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

## Modelle

- Nur GGUF-Dateien. Bauarten, die Delta nicht unterstützt, kennzeichnet die App.
- Ein Modell zur gleichen Zeit; ein Wechsel startet den Server neu.
- Modelle mit «Nicht optimiert» laufen über das mitgelieferte llama.cpp und sind langsamer als optimierte. Gemma 4 läuft über
  Delta; Gemma 4 versteht Bilder jetzt auch in Delta (E2B, E4B, 12B, 26B-A4B, 31B).
- Qwen3.8-27B und Gemma 4 31B brauchen rund 24 GB Grafikspeicher.
- Qwen3.6-12B bekommt keine Werkzeuge; alle anderen Modelle im Katalog schon.
- Einen selbst gesetzten Kontext begrenzt die App auf das, was sicher auf die Grafikkarte passt. Reicht der
  Arbeitsspeicher nicht für den eingestellten Kontext, startet Delta mit einem kleineren Kontext und sagt das.
- Bilder verstehen nur Modelle mit Bildteil («Kann Bilder»). Auf Karten mit rund 16 GB (z. B. RTX 4080, RTX 5080,
  RTX A4000) schreibt ein Modell mit Entwurf (MTP) bei eingeschalteten Bildern etwa ein Drittel langsamer; die
  Modellliste bietet dort «Bilder an» oder «Bilder aus».
- Der allererste Start mit einer neuen Modelldatei dauert länger, weil Delta die Datei einmal gegen gekippte Bits
  prüft: bei Qwen4-35B-A3B auf der RTX 5090 etwa 20 s statt etwa 5 s. Ab dem zweiten Start fällt das weg.
- In den ersten Sekunden nach dem Start füllt Delta auf Karten mit weniger als 32 GB seinen Expertenspeicher im
  Hintergrund. Kommt in dieser Zeit ein sehr langer Prompt, erscheint das erste Wort später als sonst. Nach etwa 15
  Sekunden ist der Speicher voll.
- Zeigt dieselbe Karte auch den Bildschirm an, kann Delta bei vielen gleichzeitigen Anfragen den Entwurf (MTP)
  abschalten, damit alles auf die Karte passt; mehrere Agents zugleich schreiben dann zusammen langsamer. Ein
  einzelner Chat ist nicht betroffen. Zahlen stehen in den [Messwerten](BENCHMARKS.de.md).
- Deltas NVFP4-Linie für die RTX 50 bietet die App noch nicht an, siehe [Ausblick](#ausblick).
- Gemma 4 26B-A4B auf langsam angebundenen Karten: Mit mehreren Chats gleichzeitig
  ist llama.cpp nach kurzem Prompt schneller (RTX A4000, 4 Chats: 56,6 gegen 91,3 Tok/s). Bei sehr grossem Kontext auf
  Karten mit 16 GB und weniger liegen mehr Experten im Arbeitsspeicher; Delta schreibt dann langsamer.
- Bei Gemma 4 mit Bild auf Karten mit wenig Grafikspeicher kommt das erste Wort etwas später als mit llama.cpp; die Antwort ist insgesamt gleich schnell oder schneller.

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
- Apple Silicon (Mac), AMD-Grafikkarten und Intel-Grafikkarten sind geplant, noch ohne Termin.
