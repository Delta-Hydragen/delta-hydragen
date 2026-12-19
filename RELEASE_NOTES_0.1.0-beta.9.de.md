# Delta HydraGen 0.1.0-beta.9 – Release-Notizen

[English](RELEASE_NOTES_0.1.0-beta.9.md)

Vorabversion vom 19.12.2026. App und Server werden gemeinsam aktualisiert; die Version des mitgelieferten Servers
steht unter «Über Delta HydraGen». Alle Änderungen seit der ersten Testfassung stehen in den
[Änderungen](CHANGELOG.de.md).

## Neu

- Websuche und «Seite lesen» deutlich ruhiger: Eine Website lässt sich mit «Für ‹Website› in diesem Chat erlauben»
  einmal freigeben, auch wenn der Chat Dateien gelesen hat. Adressen aus den Suchergebnissen und aus gelesenen Seiten
  brauchen keine Bestätigung mehr. Adressen, die das Modell selbst zusammensetzt, ruft die App nicht ab.
- Stabilere Suche: Gleiche Suchen kommen 15 Minuten aus dem Zwischenspeicher, je Anbieter gilt ein Mindestabstand, und
  bei einem Limit geht dieselbe Suche an den nächsten Anbieter der Reihe. In den Einstellungen siehst du die Reihenfolge
  und ob ein Anbieter gerade bremst; ein eigener Schlüssel (z. B. Brave oder Tavily) macht die Suche zuverlässiger.
- Sprache: Beim ersten Start nimmt die App die Sprache deines Systems, wenn sie eine der zehn Sprachen ist, sonst
  Englisch. In den Einstellungen änderbar wie bisher.
- Updates: Die App sucht beim Start und danach jede Stunde nach Updates (abschaltbar wie bisher).

## Behoben

- Schnellerer Rückfall auf llama.cpp: Läuft ein Modell über llama.cpp, legt die App auf Karten mit wenig Grafikspeicher
  mehr Experten auf die Karte (die Einbettungstabelle mancher Qwen4-Dateien zählt nicht mehr mit). Das schreibt deutlich
  schneller als bisher.
- Start neben anderen Programmen auf der Karte: Lehnt der Server den gewünschten Kontext ab, startet die App einmal mit
  dem Kontext neu, den er vorschlägt, und sagt es.
- «Seite lesen» bricht bei grossen PDFs nicht mehr nach 10 Sekunden ab, sondern nutzt die Zeit des Werkzeugs.
- Nach einer fehlenden Seite (404) rät das Modell keine weiteren Adressen derselben Website; nach drei Fehlversuchen in
  einer Antwort ist Schluss.
- Suchen je Antwort begrenzt (zwei je Schritt, vier je Antwort), damit kein Anbieter ins Limit läuft.

## Server (mitgeliefert)

- Start neben anderen Programmen auf der Karte: Der Server wählt bei fremder Belegung den Platz für die Experten jetzt
  wie die Prüfung und startet auch dort, wo er bisher ab rund 10 GB fremder Last abgelehnt hat.
- Die Prüfung rechnet bei fremder Belegung wie der Server und nennt bei zu grossem Kontext einen Vorschlag, der passt.
- Antworten unverändert.

## Bekannt

- Die Programme sind noch nicht signiert (SmartScreen-Hinweis unter Windows).
- Gemma 4 läuft in der App weiter über llama.cpp.
- Dies ist eine Vorabversion zum Testen. Die Lizenzbedingungen stehen in der [Lizenz](LICENSE.de.md) (EULA, Version 1.0).

## Rückmeldungen

swissgiant@deltahydragen.com
