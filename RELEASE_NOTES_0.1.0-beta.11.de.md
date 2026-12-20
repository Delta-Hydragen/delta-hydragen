# Delta HydraGen 0.1.0-beta.11 – Release-Notizen

[English](RELEASE_NOTES_0.1.0-beta.11.md)

Vorabversion vom 20.12.2026. App und Server werden gemeinsam aktualisiert; die Version des mitgelieferten Servers
steht unter «Über Delta HydraGen». Alle Änderungen seit der ersten Testfassung stehen in den
[Änderungen](CHANGELOG.de.md).

## Neu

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

## Behoben

- **Update über zwei Versionen:** Wer zwei Versionen zurückliegt (zum Beispiel 0.1.0-beta.9), bekommt das Update
  jetzt direkt angeboten.
- **«davon Bildteil» bei Gemma 4:** Die Anzeige nennt jetzt den Platz, den der Bildteil auf der Karte braucht (Gemma 4
  12B: 0,3 statt 0,8 GiB); was «Bilder aus» spart, steht getrennt daneben.
- **Kontextangabe bei Gemma 4 12B und 31B:** Die Angabe vor dem Start rechnet den Entwurf (MTP) jetzt wie der Server;
  bisher zeigte sie dort oft einen kleineren Kontext ohne Entwurf.
- **Linux:** Der Server-Teil (Serverpaket, `.deb`, AppImage) enthält jetzt ebenfalls den Lizenztext (EULA 1.0) statt
  eines Platzhalters.
- **usage:** Die Zahl der geschriebenen Tokens stimmt jetzt (vorher fehlten eingesetzte Tokens).

## Server (mitgeliefert)

- Gemma 4 E2B und E4B rechnen über Delta statt über llama.cpp (Text und Bilder); ihre Antworten sind darum nicht mehr
  Bit für Bit die von llama.cpp, in den Proben aber gleich gut. Alle übrigen Textwege rechnen Bit für Bit wie
  0.1.0-beta.10.

## Bekannt

- Linux braucht einen Schlüsselbund (Secret Service, zum Beispiel `gnome-keyring`), um Lizenzschlüssel und Tokens zu
  speichern.
- Zweite Grafikkarte: experimentell und ab Werk aus; mit zwei Karten nur unter Windows geprüft.
- Gemma 4 26B-A4B auf langsam angebundenen Karten: Mit mehreren Chats gleichzeitig ist llama.cpp nach kurzem
  Prompt schneller.
- Bei Gemma 4 mit Bild auf Karten mit wenig Grafikspeicher kommt das erste Wort etwas später als mit llama.cpp; die
  Antwort ist insgesamt gleich schnell oder schneller. Bei E4B und E2B auf einer RTX A4000 kommt das erste Wort
  nach einem grossen Bild 0,93–0,96× so schnell; geschrieben wird danach schneller (Abschnitt 1.9).

## Rückmeldungen

swissgiant@deltahydragen.com
