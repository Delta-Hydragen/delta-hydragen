# Delta HydraGen 0.1.0-beta.10 – Release-Notizen

[English](RELEASE_NOTES_0.1.0-beta.10.md)

Vorabversion vom 20.12.2026. App und Server werden gemeinsam aktualisiert; die Version des mitgelieferten Servers
steht unter «Über Delta HydraGen». Alle Änderungen seit der ersten Testfassung stehen in den
[Änderungen](CHANGELOG.de.md).

## Neu

- **Gemma 4 über Delta:** Alle Gemma-4-Modelle (12B, 26B-A4B und 31B) laufen in der App jetzt über Deltas eigenen
  Server statt über llama.cpp. Gemma 4 versteht Bilder jetzt auch in Delta (12B, 26B-A4B, 31B).
  Messwerte für 31B und 26B-A4B: [Messwerte](BENCHMARKS.de.md), Abschnitte 1.4 und 1.5.
- **Experten im Arbeitsspeicher rechnet die CPU (Gemma 4 26B-A4B):** Passen nicht alle Experten auf die Karte,
  rechnet Delta die Experten im Arbeitsspeicher jetzt auf dem Prozessor, statt sie für jedes Token auf die Karte zu
  kopieren. Das schaltet sich ab Werk ein, wenn die Verbindung zur Grafikkarte langsamer als 5 GB/s ist (zum Beispiel
  PCIe 3.0 x4); sonst bleibt das Kopieren. Gleiche Antworten wie vorher. Gemessen auf einer RTX A4000 (PCIe 3.0 x4),
  ein Chat, Delta mit MTP-Entwurf, llama.cpp ohne Entwurf:
  - mit 16 GiB 1,24–1,35× schneller als vorher <s>und 1,06–1,46× so schnell wie llama.cpp</s>;
  - auf 10 GB begrenzt 4,4–5,1× schneller als vorher (36,8 statt 7,2 Tok/s nach 1K-Prompt) <s>und bis 1,19× so schnell
    wie llama.cpp</s>;
  - <s>mit 16 GiB und vier Chats gleichzeitig nach kurzem Prompt liegt llama.cpp vorn (0,62×); daran arbeiten wir.</s>

  **Zurückgezogen am 23.12.2026:** die Vergleiche mit llama.cpp in diesem Punkt. llama.cpp lief hier ohne Expertencache und ohne Entwurf. Der Vergleich ist zurückgezogen und wird neu gemessen.

  Einzelheiten in den [Messwerten](BENCHMARKS.de.md#17-gemma-4-26b-a4b-mit-experten-im-arbeitsspeicher--rtx-a4000). Auf
  einer RTX 5090 (PCIe 5.0 x16) ist das Kopieren schneller, dort bleibt es aus.
- **Zweite Grafikkarte (experimentell, ab Werk aus, Windows):** Gemma 4 26B-A4B kann Experten auf eine
  zweite Karte legen; einschalten unter Einstellungen → Modelle → Server mit «Zweite Grafikkarte nutzen
  (experimentell)». Das hilft, wenn auf der ersten Karte sehr wenig Platz ist; sonst bleibt Delta bei einer Karte. Die Antworten bleiben gleich. Unter
  Linux mit zwei Karten noch nicht geprüft. Gemessen unter Windows (RTX 5090 + RTX
  A4000, 1 Chat, Delta mit MTP-Entwurf, llama.cpp ohne Entwurf): 1,41× so schnell wie llama.cpp auf denselben zwei Karten nach 1K-Prompt (132,4 gegen 93,6 Tok/s)
  und 1,14× nach 8K (103,1 gegen 90,7); gegen eine Karte allein noch kein belegter Gewinn. Einzelheiten und Bedingungen
  in den [Messwerten](BENCHMARKS.de.md#18-gemma-4-26b-a4b-auf-zwei-grafikkarten--rtx-5090--rtx-a4000).
- **Signierte Windows-Programme:** App, Installer, Deinstallationsprogramm,
  Server und das mitgelieferte llama.cpp sind mit einem Zertifikat für die Code-Signatur signiert.
- **Version in der Statuszeile:** Die Version steht rechts in der Statuszeile; ein Klick führt zu Einstellungen →
  Allgemein → Updates.
- **Lizenztext in der App:** Die Lizenz (EULA, Version 1.0 vom 19.12.2026) liegt jetzt der App und den Installern
  bei: auf der Lizenzseite der Installer, unter «Über Delta HydraGen» → «Lizenz» und als Datei `LICENSE`. Hinweise zu Software Dritter liegen
  als `THIRD_PARTY_NOTICES` bei.

## Behoben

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

## Server (mitgeliefert)

- **Prüfung und Start sind einig:** Bei sehr knappem Grafikspeicher startet der Server ohne Entwurf (MTP); die Prüfung
  sagt das jetzt vorher richtig an. Für Gemma 4 31B entspricht die Kontextempfehlung dem tatsächlichen Start.
- **Schneller bei langen Prompts:** Die fertige Antwort nach 16 000 Tokens Prompt kommt auf der RTX 5090 rund 3 % früher (Qwen4-35B-A3B mit Bildteil, Experten in NVFP4, 16K-Prompt).
- **Gemma 4 26B-A4B auf langsam angebundenen Karten:** wechselt nicht mehr zu llama.cpp, sondern bleibt bei Delta,
  mit CPU-Weg, wo die Verbindung langsamer als 5 GB/s ist. Auf Karten mit 16 GB ist die empfohlene Kontextlänge darum
  grösser.
- Antworten unverändert.

## Bekannt

- Linux braucht einen Schlüsselbund (Secret Service, zum Beispiel `gnome-keyring`), um Lizenzschlüssel und Tokens zu
  speichern.
- Zweite Grafikkarte: experimentell und ab Werk aus; mit zwei Karten nur unter Windows geprüft.
- Gemma 4 26B-A4B auf langsam angebundenen Karten: Mit mehreren Chats gleichzeitig ist llama.cpp nach kurzem
  Prompt schneller (RTX A4000, 4 Chats: 56,6 gegen 91,3 Tok/s). Bei sehr grossem Kontext auf Karten mit 16 GB und
  weniger liegen mehr Experten im Arbeitsspeicher; Delta schreibt dann langsamer.
- Bei Gemma 4 mit Bild auf Karten mit wenig Grafikspeicher kommt das erste Wort etwas später als mit llama.cpp; die Antwort ist insgesamt gleich schnell oder schneller.
- Wer zwei Versionen zurückliegt (zum Beispiel 0.1.0-beta.8): zuerst unter Einstellungen → Allgemein → Updates
  «Jetzt suchen» wählen oder die App neu starten, dann «Jetzt aktualisieren». Behoben in 0.1.0-beta.11.

## Rückmeldungen

swissgiant@deltahydragen.com
