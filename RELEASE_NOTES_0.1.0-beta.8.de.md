# Delta HydraGen 0.1.0-beta.8 – Release-Notizen

[English](RELEASE_NOTES_0.1.0-beta.8.md)

Vorabversion vom 18.12.2026. App und Server werden gemeinsam aktualisiert; die Version des mitgelieferten Servers
steht unter «Über Delta HydraGen». Alle Änderungen seit der ersten Testfassung stehen in den
[Änderungen](CHANGELOG.de.md).

## Neu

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

## Behoben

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

## Server (mitgeliefert)

- Meldet genau, was er wegen knappen Grafikspeichers kürzen musste, und warum (Grundlage der Warnung in der App).
- Ruhender Desktop-Speicher zählt nicht mehr als belegt; mit stark belegtem Desktop schreiben grosse Modelle wieder
  mit vollem Tempo.
- Mehr Qwen4-Dateien laufen direkt über Delta.
- Auf Karten mit 16 GB schreiben Qwen4-Modelle schneller (RTX A4000, Qwen4-35B-A3B in der Abwandlung von huihui-ai
  mit den Einstellungen der App: 29 statt 23 Tokens/s).

## Bekannt

- Die Programme sind noch nicht signiert (Hinweis von SmartScreen unter Windows).
- Dies ist eine Vorabversion zum Testen. Bis zum Launch mit Version 0.1.0 gilt der Platzhalter in
  [LICENSE.de.md](LICENSE.de.md).

## Rückmeldung

swissgiant@deltahydragen.com
