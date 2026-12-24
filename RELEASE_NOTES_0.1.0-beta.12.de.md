# Delta HydraGen 0.1.0-beta.12 – Release-Notizen

[English](RELEASE_NOTES_0.1.0-beta.12.md)

Vorabversion vom 24.12.2026. App und Server werden gemeinsam aktualisiert; die Version des mitgelieferten Servers steht unter
«Über Delta HydraGen». Alle Änderungen seit der ersten Testfassung stehen in den [Änderungen](CHANGELOG.de.md).

## Neu

- **Muse Glimmer 1.5 30B läuft auf Delta:** Das Modell steht jetzt in der Modellauswahl, und Deltas eigener Server
  rechnet es.
  - **Dateien:** UD-Q4_K_XL für Karten ab 24 GB. Für Karten mit 16 GB gibt es zwei kleinere Dateien, siehe nächster
    Punkt. Alle sind von unsloth, Apache-2.0.
  - **Schneller schreiben mit dem Entwerfer:** Delta sagt mehrere Tokens voraus, und das Modell prüft jedes davon. Am
    schnellsten geht das mit dem Entwerfer DFlash-2, einer Zusatzdatei von 1,9 GB. Für UD-Q4_K_XL lädst du sie mit
    einem Klick in der Modellzeile. Fehlt die Datei oder der Platz auf der Karte, nimmt Delta ein einfacheres
    Verfahren ohne Zusatzdatei (N-Gramm) und schreibt langsamer.
  - **Nur Text:** Bilder versteht das Modell in Delta HydraGen noch nicht, die App zeigt «Ohne Bilder». Schaltest du
    «Denken» aus, nimmt es seine niedrigste Denkstufe; ganz abschalten lässt sich das Denken nicht.
  - **Wenn es mit Delta nicht geht:** Dann startet das Modell unter Windows mit dem mitgelieferten llama.cpp; die App
    sagt es.
  - **Tempo gegen llama.cpp:**
    - RTX 5090 (UD-Q4_K_XL, mit Bildschirm): Delta liest Prompts 1,02–1,04× so schnell. Schreiben und ganze Antwort
      messen wir nach: llama.cpp lief nur mit höchstens 7 Tokens je Vorschlag, kürzere Vorschläge können schneller sein.
    - RTX A4000 mit 16 GB (UD-IQ3_XXS, ohne Bildschirm): Muse Glimmer läuft hier jetzt auf Deltas eigenem Server. Wie
      schnell das gegen llama.cpp in seiner besten Einstellung ist, messen wir nach und tragen es in die Messtafel ein.
    - Gemessen mit einem Chat, ohne Zufall (Temperatur 0) und mit 256 Tokens je Antwort, im Mittel über acht Texte.
      Beide Programme hatten dieselbe Modelldatei und den Entwerfer DFlash-2, llama.cpp war b13050.
    - Alle Disziplinen, die Bedingungen je Lauf und die Rohdaten: [Abschnitt
      1.10](BENCHMARKS.de.md#110-muse-glimmer-15-30b--rtx-5090-und-rtx-a4000) und
      [Messtafel](benchmarks/v0.1.0-beta.12/README.de.md).
- **Muse Glimmer 1.5 30B auf Karten mit 16 GB:** Du hast zwei Dateien zur Wahl.
  - **UD-IQ3_XXS (13,1 GB), empfohlen:** Neben dieser Datei passt der Entwerfer DFlash-2 auf die Karte, wenn sonst
    fast nichts Grafikspeicher belegt. Mit ihm schreibt das Modell deutlich schneller. Hängt ein Bildschirm an der
    Karte, fehlt dieser Platz, und das Modell schreibt langsamer (gerechnet, nicht gemessen; mehr dazu unter
    [Bekannt](#bekannt)). Die App lädt den Entwerfer gleich mit (1,9 GB), du kannst ihn abwählen.
  - **UD-Q3_K_XL (14,1 GB):** Diese Datei ist genauer, läuft auf 16 GB aber immer ohne den Entwerfer.
  - **Passender Start:** Hat der Entwerfer nur bei einem Chat Platz, startet Delta UD-IQ3_XXS mit einem Chat und
    32 768 Tokens Kontext. Die Modellzeile sagt das vor dem Start. Hast du Chats, Kontext oder Entwurf selbst
    eingestellt, gilt deine Wahl.
  - **Weitere Fragen im selben Chat beginnen schnell:** Delta merkt sich im Arbeitsspeicher den Stand von bis zu acht
    Chats, wenn genug davon frei ist, und liest bei der nächsten Frage nur das Neue. Auf unserer RTX A4000 mit
    UD-IQ3_XXS und Entwerfer erscheint das erste Zeichen in Chats mit rund 5500 bis 7000 Tokens nach etwa
    0,4 Sekunden. Müsste Delta den ganzen Chat neu lesen, wären es dort 7 bis 9 Sekunden, in längeren Chats mehr.
- **Aus früheren Antworten schneller schreiben:** Delta schlägt dem Modell passende Stellen aus früheren Antworten
  vor. Das hilft vor allem, wenn sich Antworten ähneln, zum Beispiel wenn du eine Aufgabe wiederholst oder abwandelst;
  sonst merkst du davon kaum etwas.
  - **Gut zu wissen:** Dafür behält Delta frühere Antworten und das Ende deiner Fragen im Arbeitsspeicher, bis das
    Modell entladen wird oder du die App ganz beendest. Nur das Fenster zu schliessen genügt nicht, wenn Delta im
    Infobereich weiterläuft. Löschst du einen Chat, wird dieses Gedächtnis geleert, und zwar für alle Chats. Auf die
    Platte wird dafür nichts geschrieben.
  - In der App ist es ab Werk an. Ausschalten kannst du es in den Einstellungen unter «Modelle». Startest du den
    Server ohne die App, ist es aus.
- **Entwurf sichtbar:** Entwirft ein Modell mit N-Gramm oder DFlash-2, zeigt seine Zeile die Art und wie viel davon das
  Modell annimmt. Auch die Messwerte einer Antwort nennen den Entwerfer.
- **Neuer MTP-Kopf für Qwen4-35B-A3B:** Qwen hat am 7. Dezember 2026 den Teil des Modells ersetzt, der mehrere Tokens
  auf einmal voraussagt. Delta prüft, ob deine Dateien noch den alten Kopf enthalten, und empfiehlt dann «Neuen Kopf
  laden». Der neue Kopf kommt als eigene Datei neben das Modell, wird geprüft und gilt ab dem nächsten Start; die
  Modelldatei bleibt unverändert. Liegt ein alter Kopf schon als eigene Datei da, fragt Delta zuerst und löscht ihn
  erst, wenn der neue geladen und geprüft ist. Neue Downloads enthalten den neuen Kopf bereits.
- **Modell löschen nimmt Zusatzdateien mit:** Ein nachgeladener MTP-Kopf oder Entwerfer, der nur zu diesem Modell gehört,
  wird mit ihm gelöscht. Die Rückfrage nennt diese Dateien mit ihrer Grösse.
- **«Mit llama.cpp starten», wo Delta nicht passt:** Passt ein Modell mit Deltas Server nicht auf die Karte, llama.cpp
  kann es aber starten, bietet die App das unter Windows jetzt an und nennt den Kontext. Passt es mit Delta und
  kleinerem Kontext, steht dieser Weg zuerst. Bisher blieb «Starten» gesperrt.
- **Hinweis bei belegter Grafikkarte:** Belegen andere Programme viel Grafikspeicher, sagen der Erste Start und die
  Modellliste das jetzt bei der Empfehlung. Bekommt ein Modell deshalb weniger Kontext, steht das in seiner Zeile. Ist
  die Karte wieder frei, sagt die Zeile eines laufenden Modells, wenn ein neuer Start deutlich mehr Kontext bekäme.
- **Heller Modus mit weicheren Farben:** Der helle Modus hat getönte Flächen statt reinem Weiss, farbige Texte sind
  dunkler und damit besser lesbar (Kontrast mindestens 4,5:1). Ein frischer Start öffnet weiterhin dunkel.

## Behoben

- **«Denken» ausschalten bei langen Chat-Vorlagen:** Bei Modellen mit einer Chat-Vorlage über 4096 Bytes blieb das
  ohne Wirkung. Jetzt wird die Vorlage ganz gelesen.
- **Speicheranzeige in der Modellliste:** Die Zeile «… GiB von … GiB» rechnet mit demselben Kontext wie der Start.
- **Knapper Grafikspeicher:** Startet ein Modell mit kleinerem Kontext, sagt die Modellzeile das und nennt den Kontext,
  mit dem es wirklich läuft.
- **Kontext eines laufenden Modells:** Die Zeile nennt den Kontext, mit dem das Modell läuft. Hast du die Einstellungen
  seither geändert, sagt sie auch, was ein neuer Start bekäme.
- **Selbst eingestellter Kontext von 32 768 Tokens:** Die Einstellungen prüfen ihn jetzt wie jeden anderen Wert. Bisher
  konnten sie einen anderen Kontext zeigen als der Start.
- **Zu grosser eigener Kontext:** Passt dein eingestellter Kontext nicht auf die Karte, kürzt Delta jetzt zuerst den
  Kontext und prüft dann, ob zwei Chats gleichzeitig gehen. Bisher fiel gleich ein Chat weg, oder die Zeile sagte
  «Passt nicht», obwohl das Modell startet.
- **Gleiche Aussage vor und nach dem Download:** Ein Modell konnte vor dem Download «Passt» und danach «Passt knapp»
  heissen, nur weil der Start mehr Kontext nimmt. Jetzt bleibt es in diesem Fall bei «Passt».
- **Gerundete Speicherangaben:** Meldungen wie «braucht mindestens 14,1 GiB, frei sind 14,1» gibt es nicht mehr. Wären
  beide Zahlen gerundet gleich, stehen zwei Nachkommastellen da.
- **Genauere Speicherschätzung für Modelle über llama.cpp:** Zeile und Start rechnen gleich. Passt ein Modell nicht ganz
  auf die Karte, sagt die Zeile, dass llama.cpp es trotzdem startet, mit wie viel Kontext und dass es dann deutlich
  langsamer läuft.
- **Kleinere Datei vorgeschlagen:** Der Vorschlag «kleinere Datei auf kleinen Karten» wirkt jetzt bei jedem Modell, das
  eine hat, nicht nur beim ersten.
- **Modellliste:** Zeilen mit «Noch nicht unterstützt» oder «Nicht startbar» zeigen keine Eignung mehr.
- **«Lokales Modell prüfen»:** Kann die App kein Tempo nennen («–»), steht jetzt auch hier, warum.
- **Unbekannter Bildteil neben einer Modelldatei:** Kann das mitgelieferte llama.cpp eine `mmproj`-Datei nicht laden,
  startet das Modell jetzt ohne Bilder und zeigt «Ohne Bilder».
- **Ordner mit vielen Modelldateien:** Jede Datei bekommt jetzt das Urteil des Servers («Optimiert» oder «Nicht
  optimiert»). Bisher konnte die Prüfung zu lange dauern, dann urteilte die App nur nach dem Dateinamen.
- **llama.cpp und lange Buchstabenfolgen:** Eine Nachricht mit rund 200 Buchstaben ohne Leerzeichen (zum Beispiel Thai,
  Chinesisch ohne Satzzeichen, DNA-Folgen, Base64) oder mit mehreren tausend Zeilenwechseln wurde bei einigen Modellen
  abgewiesen («Failed to process regex»), und der Chat liess sich nicht fortsetzen. Unter Windows ist das behoben.

## Übriges

- **Messwerte berichtigt:** Was genau, steht am Anfang der [Messwerte](BENCHMARKS.de.md).
  - **RTX 4070 Ti, zurückgezogen:** Alle Vergleiche mit llama.cpp auf dieser Karte unter Linux gelten nicht mehr. Beide
    Programme durften dort nur einen kleinen Teil der Prozessoren nutzen, und llama.cpp lief ohne seinen Expertencache.
    Dieser hält oft gebrauchte Teile des Modells auf der Karte und ist bei llama.cpp ab Werk aus. Der angegebene
    Vorsprung war darum viel zu gross. Vier dieser Vergleiche haben wir mit allen Prozessoren und mit Expertencache neu
    gemessen, alle mit Qwen4-35B-A3B ([Tabelle
    1.2](BENCHMARKS.de.md#12-qwen4-35b-a3b-ud-q4_k_xl--rtx-4070-ti-12-gb-linux)). Mit UD-Q3_K_XL auf 8 GB sind beide
    beim Lesen und beim Fliesstext gleichauf, beim Code liegt llama.cpp vorn. Mit UD-Q3_K_XL auf 12 GB liest Delta
    Prompts schneller und schreibt schneller, beim Code knapp (1,09×), beim Fliesstext deutlicher (1,28×). Auf 10 GB und
    mit UD-Q4_K_XL auf 12 GB liest Delta Prompts schneller, beim Fliesstext sind beide gleichauf, und beim Code liegt
    llama.cpp vorn, auf 10 GB nur knapp. Mit Entwurf (MTP) haben wir llama.cpp mit 1, 2, 3, 4, 5 und 7 Tokens je
    Vorschlag gemessen, gezählt ist seine schnellste Einstellung.
  - **RTX A4000, zurückgezogen:** Auch die Vergleiche mit llama.cpp in Tabelle 1.7 (Gemma 4 26B-A4B mit Experten im
    Arbeitsspeicher) gelten nicht mehr. llama.cpp lief dort ohne Expertencache und ohne Entwurf. Deltas eigene Werte mit
    einem Chat bleiben stehen, den Vergleich messen wir neu.
  - **RTX 5090, zurückgezogen:** Auch Tabelle 1.3 (Qwen3.8-27B) und drei einzelne Vergleiche mit llama.cpp gelten nicht
    mehr: 32 Agents 1,8×, Laden warm 2,1× und die Uncensored-Fassung von dealignai 1,5–1,6×. Beide Programme hatten
    dort, soweit geklärt, nur 4 oder 12 logische Prozessoren. Für Laden warm (2,51×) gilt der Wert vom 18.12.2026 aus
    Tabelle 1.1, das Übrige messen wir neu.
  - **Qwen4-35B-A3B in Tabelle 1.1:** Beim Schreiben mit einem Agent haben wir nachgemessen, llama.cpp auch mit 2 statt
    nur 3 Tokens je Vorschlag: 1,91× statt 1,94×. Die zwei Zeilen mit 64K-Prompt (2,15× und 1,71×) sind durchgestrichen,
    bis wir sie neu gemessen haben. Mit dem Server von 0.1.0-beta.12 haben wir auch die fertige Antwort nach 16K-Prompt
    (1,87× statt 1,94×) und 8 Agents (1,78× statt 1,81×) nachgemessen. Bei 8 Agents zählt wie bisher nur die Zeit, in
    der alle zugleich schreiben. Über die ganze Dauer, vom Absenden bis zur letzten Antwort, waren es 1,64×. In einem
    weiteren Lauf mit anderen Texten waren es über die ganze Dauer 1,45× bei 8 und 1,40× bei 16 Agents. Bei 16 Agents
    steht darum vorläufig 1,40× statt 1,80×. 32 Agents (1,78×) haben wir nicht neu gemessen, die Zeile ist
    durchgestrichen.
  - **Vergleiche beim Schreiben, zurückgezogen:** In den Tabellen 1.4, 1.5 und 1.9 (Gemma 4) gelten die Vergleiche mit
    llama.cpp beim Schreiben und bei der fertigen Antwort nicht mehr, in den Tabellen 1.6 (Vorgabe-Modell der App) und
    1.8 (Gemma 4 26B-A4B auf zwei Karten) die beim Schreiben. In 1.6, 1.8 und 1.9 (E4B und E2B) lief llama.cpp beim
    Schreiben ohne Entwurf, Delta aber mit Entwurf (MTP). Das ist kein Vergleich unter gleichen Bedingungen. In 1.6 und
    1.8 stand das nicht oder nicht klar, und in 1.6 hiess es bei llama.cpp «beste Einstellung», was nicht belegt ist. In
    1.4 und 1.5 schlug llama.cpp mit Entwurf höchstens 3 Tokens auf einmal vor. Mit längeren Entwürfen kann es schneller
    sein: In einer ersten Messung auf einer RTX PRO 6000 schrieb es das 31B mit 7 Tokens je Vorschlag schneller als mit
    3. Wir messen alle neu.
  - **Genauigkeit von Qwen4-35B-A3B:** Unsere Aussage war zu pauschal. Beim Abstand zum Originalmodell ist mit den vier
    geprüften Dateien kein Unterschied zu llama.cpp messbar (je 128 Texte zu 512 Tokens). Beim wahrscheinlichsten
    nächsten Token stimmt Delta mit einer dieser Dateien etwas seltener mit dem Original überein als llama.cpp, mit
    einer anderen etwas häufiger.
  - **Genauigkeit von Gemma 4 31B:** In Tabelle 1.4 standen Werte aus den ersten 16 von 128 Texten (Abstand zum Original
    0,1367 gegen 0,1762, gleiches erstes Wort 94,58 gegen 93,28 %). Mit allen 128 Texten sind Delta und llama.cpp
    gleichauf: 0,125 gegen 0,126 und je 93,7 %.
  - **Genauigkeit von Gemma 4 26B-A4B:** Bisher lag Delta in Tabelle 1.5 vorn (Abstand zum Original 0,3376 gegen 0,3591,
    gleiches erstes Wort 85,705 gegen 85,214 %). Diese Werte stammten von einem Entwicklungsstand vom 12.12.2026. Neu
    gemessen mit einem Stand von 0.1.0-beta.12, einem Platz und 128 Texten ist kein Unterschied belegt: 0,355 gegen
    0,359 und 85,0 gegen 85,2 %.
  - **Ein weiterer Wert von Gemma 4:** Beim 31B ist das kalte Laden gleichauf statt 1,11× schneller, weil sich die
    Spannen der Läufe überlappen (Tabelle 1.4).
  - **32 Agents:** In der Messung der [Tabelle 1.1](BENCHMARKS.de.md#11-qwen4-35b-a3b-ud-q4_k_xl--rtx-5090-windows)
    lief Delta ohne Entwurf (eine Fussnote sagte mit Entwurf).
  - **Gemma 4, ältere Tempowerte:** Diese Werte sind mit dem schnelleren Weg früherer Versionen gemessen und gelten
    nicht für 0.1.0-beta.12: 26B-A4B mit mehreren Chats in den Tabellen 1.5 und 1.7.

## Server (mitgeliefert)

- **Muse Glimmer 1.5 auf eigenem Weg:** Der Server rechnet das Modell ab Werk selbst. Die Antworten sind darum nicht
  Zeichen für Zeichen dieselben wie mit llama.cpp. Wie genau Delta bei diesem Modell gegenüber llama.cpp rechnet,
  prüfen wir am fertigen Paket noch nach.
- **Gemma 4 12B und 26B-A4B mit einem Platz (eine Anfrage zur Zeit):** Ein Rechenschritt braucht weniger Zeit.
- **Gemma 4 mit Temperatur:** Der Server wählt das nächste Token schneller aus. Das gilt auch für den normalen Chat in
  der App.
- **Gemma 4 26B-A4B mit mehreren Plätzen, anderer Rechenweg:** Bisher rechnete Delta dort, also wenn der Server mehrere
  Anfragen gleichzeitig annehmen kann, auf einem schnelleren Weg. In unserer Messung lag er bei Code je Text im Mittel
  rund 7 % weiter von der ungerundeten Rechnung entfernt als llama.cpp (b13050) mit derselben Datei, bei Fliesstext ist
  kein Unterschied belegt (RTX 5090, 8 Chats, je 128 Texte; llama.cpp las die Texte am Stück). Auf dem anderen Weg waren
  es bei Code rund 4 %, dieser Unterschied ist nicht belegt. Gegenüber dem anderen Weg ist der schnellere bei Code
  wahrscheinlich etwas ungenauer, sicher belegt ist das nicht. Er ist jetzt ab Werk aus. Die Antworten können sich darum
  von 0.1.0-beta.11 unterscheiden, auch wenn gerade nur ein Chat läuft. Mit mehreren Chats gleichzeitig kann Delta hier
  langsamer sein als in 0.1.0-beta.11. Mit einem Platz ändert sich am Rechenweg nichts. Die App startet die Datei aus
  ihrer Modellauswahl mit einem Platz.
- **Gemma 4 E2B, E4B, 12B und 31B mit Entwurf oder mehreren Plätzen, also wenn der Server mehrere Anfragen gleichzeitig
  annehmen kann:** Auf dieselbe Frage können auch ohne Zufall andere Wörter kommen als mit einem Platz ohne Entwurf,
  auch wenn gerade nur ein Chat läuft. Delta rechnet dort auf einem schnelleren Weg, der etwas anders rundet. Das war
  schon in 0.1.0-beta.11 so. Gemessen am 31B ist zwischen beiden Wegen mit 512 Tokens kein Unterschied bei der
  Genauigkeit belegt. Beim 31B ist für Code ein Nachteil des schnelleren Wegs aber nicht ausgeschlossen. Beim 31B mit 8K
  Tokens (je 16 Texte, gewertet die letzten 512 Tokens) ist zwischen beiden Wegen kein Unterschied belegt: Code im
  Mittel +1,1 % (95-%-Bereich −13,1 bis +17,5 %), Fliesstext im Mittel −1,2 % (95-%-Bereich −11,3 bis +10,1 %). Plus
  heisst, dass der schnellere Weg weiter von der ungerundeten Rechnung entfernt ist. Beim 12B sind unsere Messungen noch
  nicht eindeutig: Auf einer RTX A4000 lag der schnellere Weg bei Fliesstext je Text im Mittel rund 8 % weiter von der
  ungerundeten Rechnung entfernt als der andere, bei Code und auf einer RTX 5090 zeigte sich das nicht (je 128 Texte).
  Auf einer RTX A4000 schrieb das 12B auf dem schnelleren Weg in einem von 16 schwierigen Testtexten «momoin» statt
  «moin», der andere Weg nicht. In 0.1.0-beta.11 kann derselbe Fehler vorkommen. Falsche Wörter schrieben in diesen
  Texten beide Wege und auch llama.cpp (b13050). Klare Fehler insgesamt, also auch endlose Wiederholungen, zählten wir
  auf dem schnelleren Weg in 12, auf dem anderen in 10 und bei llama.cpp in 9 der 16 Texte. Gezählt haben wir beim
  Lesen, meist ohne zu wissen, von welchem Programm der Text stammt. Dass der schnellere Weg beim 12B insgesamt
  schlechter ist, ist damit nicht belegt. Neu misst der Server vor dem ersten Chat fertig, wie viele Tokens er auf
  einmal vorschlägt, und wählt oft andere Mengen als bisher. Darum kann der Wortlaut auch von 0.1.0-beta.11 abweichen.
- **Qwen4-35B-A3B auf der RTX 5090, wenn andere Programme viel Grafikspeicher belegen:** Mit einem Chat schlägt der
  Server jetzt in der Regel mindestens 32 768 Tokens Kontext vor. Bisher konnten es nur 4096 sein. Dafür liegt ein
  Teil des Modells im Arbeitsspeicher, und es schreibt etwas langsamer.
- **Speicherbedarf gemessen statt geschätzt:** Der Server misst beim Start, wie viel Grafikspeicher ein Modell
  zusätzlich braucht, merkt sich den Wert je Modell und rechnet beim nächsten Mal damit.
- **Vorgeschlagener Kontext bei knappem Grafikspeicher:** Der Server lehnte einen Kontext, den er selbst vorgeschlagen
  hatte, beim Start manchmal ab, weil wenige MiB fehlten. Der Vorschlag lässt jetzt etwas Platz frei und kann darum
  etwas kleiner sein als bisher.
- **Qwen3.8-27B (UD-Q4_K_XL) mit Entwurf:** Auf dieselbe Frage kann auch ohne Zufall ein anderer Text kommen als in
  0.1.0-beta.11. In unserer Probe auf einer RTX 5090 war das in allen sieben Testfällen so. Am Rechenweg liegt es nicht:
  Mit denselben gemessenen Werten schrieb 0.1.0-beta.11 genau dasselbe wie 0.1.0-beta.12. Neu misst der Server vor dem
  ersten Chat fertig, wie viele Tokens er auf einmal vorschlägt, und wählt oft andere Mengen als bisher. Bei diesem
  Modell hängt der Wortlaut davon ab, weil Delta mehrere vorgeschlagene Tokens auf einem Weg prüft, der etwas anders
  rundet. Schon 0.1.0-beta.11 schrieb darum auf dieselbe Frage nicht immer denselben Text. In den abweichenden Antworten
  fanden wir beim Lesen kein verstümmeltes Wort. Ob sie besser oder schlechter sind, haben wir nicht gemessen.
- **Qwen4-35B-A3B, Qwen3.6-35B-A3B und Qwen3.6-27B:** In unseren Proben auf einer RTX 5090 antworten alle drei mit einem
  Chat wie in 0.1.0-beta.11 (gleiche Fragen, ohne Zufall; Qwen3.6-27B mit N-Gramm-Entwurf).
- **Server-Paket:** Version 0.1.0-beta.12, Commit a93799c9. Es läuft auf RTX 30, RTX 40 und RTX 50 und auf den
  Profikarten dieser Generationen (Compute Capability 8.6, 8.9 und 12.0). Die App bringt den Server mit, du musst das
  Paket nicht eigens laden. Beide Archive haben rund 126 MB, das für Windows ergibt ausgepackt rund 294 MB. sha256:
  - Windows: `5e691fd6bc0c867574551b9f88fd1c1384ad52b159c54d2f2da1116b34b52b86`
  - Linux: `136f00fa71571ee8a86b2fe5ac5e6476fff8dc283de4ee6f0830437bd088e5f5`

## Bekannt

**Muse Glimmer 1.5 30B**

- **Nur Text:** Weder Deltas Server noch das mitgelieferte llama.cpp kann den Bildteil laden.
- **Denkgrenze:** Die «Denkgrenze (Tokens)» in den Einstellungen wirkt bei diesem Modell noch nicht, weder mit Delta
  noch mit llama.cpp, auch wenn die App es dort anders beschreibt. Das Modell kann darum länger nachdenken als
  eingestellt. In unseren Läufen hörte es von selbst auf und antwortete danach vollständig. Nach sehr langem Nachdenken
  kann die Antwort aber abgeschnitten sein oder fehlen. Dauert es dir zu lange, stoppe die Antwort oder schalte «Denken»
  aus. Dann nimmt das Modell seine niedrigste Denkstufe.
- **Werkzeuge:** Werkzeuge und Websuche sind für dieses Modell noch nicht freigegeben und darum im Chat aus. Im
  Expertenmodus geht es mit «Werkzeuge trotzdem versuchen».
- **Karten mit 12 GB und weniger:** Delta startet das Modell dort nicht selbst, und die App schlägt es auf diesen Karten
  nicht vor. Hast du die kleinere Datei UD-IQ2_M selbst geladen, startet sie unter Windows mit dem mitgelieferten
  llama.cpp. Sie passt nicht ganz auf eine 12-GB-Karte: Ein Teil liegt im Arbeitsspeicher, und das Modell schreibt
  deutlich langsamer.
- **Karten mit 16 GB und angeschlossenem Bildschirm:** Dort fehlt neben dem Modell der Platz für den Entwerfer
  DFlash-2. Das Modell startet ohne ihn und schreibt darum langsamer. Das ist gerechnet: Mit einem Bildschirm an einer
  16-GB-Karte haben wir es nicht gemessen. Dasselbe gilt, wenn andere Programme die Karte mitnutzen.
- **Entwerfer auf Karten mit 16 GB ohne Bildschirm:** Gemessen ist DFlash-2 nur auf einer RTX A4000 unter Windows,
  ohne Bildschirm und fast ohne andere Programme auf der Karte. Nach unserer Rechnung passt er auf RTX 40 und RTX 50
  mit 16 GB vorerst auch ohne Bildschirm meist nicht, und unter Linux auf keiner 16-GB-Karte. Einstellen musst du
  nichts. Startet dein Modell ohne ihn, kannst du beim Herunterladen «Entwerfer mitladen» ausschalten und sparst
  1,9 GB.
- **Vor dem ersten Start auf 16 GB:** Die App sagt dann nur, dass das Modell schneller ist, wenn der Entwerfer auf die
  Karte passt. Ob er wirklich läuft, zeigt die Modellzeile nach dem Start.
- **Weitere Fragen bei wenig Arbeitsspeicher:** Der schnelle Beginn auf 16-GB-Karten braucht beim Start des Modells
  rund 9 GB freien Arbeitsspeicher, mit sehr langem Kontext bis rund 10,5 GB und für mehrere Chats entsprechend mehr.
  Ist weniger frei, läuft das Modell trotzdem, liest aber bei jeder weiteren Frage den ganzen Chat neu. In einem Chat
  mit rund 5500 Tokens kam das erste Zeichen auf unserer RTX A4000 dann nach knapp 7 statt nach 0,4 Sekunden, in
  längeren Chats dauert es länger. Einen Hinweis darauf zeigt diese Version nicht. Schliesse andere Programme und
  starte das Modell neu.
- **Kurze Pause beim Schreiben:** Bei langen Prompts stockt auf 16-GB-Karten eine Antwort nach rund 128 Tokens einmal
  für etwa 0,2 Sekunden (gemessen mit 5500 bis 8400 Tokens), während Delta den Stand des Chats sichert. Kürzere
  Antworten, Denkteil mitgezählt, stocken nicht, solange nur ein Chat läuft.
- **Lange Prompts:** Das Modell schreibt manchmal den langen Text ab, statt die Aufgabe zu lösen. Mit llama.cpp haben wir
  dasselbe gesehen. Es hilft, die Aufgabe vor und nach dem langen Text zu nennen.
- **Gleiche Frage, leicht andere Antwort:** Der Wortlaut kann sich auch ohne Zufall leicht ändern, zum Beispiel weil
  der Anfang des Chats schon gelesen war oder weil Delta mehrere Tokens auf einmal prüft. Auf RTX-40-Karten gilt das
  auch, wenn mehrere Chats gleichzeitig laufen.

**Übrige Modelle und System**

- **Qwen4-35B-A3B auf der RTX 5090 mit vielen offenen Programmen:** Mit dem vorgeschlagenen Kontext kann ein Teil des
  Modells in den Arbeitsspeicher ausweichen. Es schreibt dann langsamer.
- **Erster Start eines Modells mit Entwurf:** Er dauert länger als in 0.1.0-beta.11, weil der Server zuerst misst, wie
  viele Tokens er auf einmal vorschlagen soll. Ab Werk ist auf einer Grafikkarte ein Entwurf an, auch ohne eigene
  Entwurfsdatei. Bei Gemma 4 12B auf einer RTX A4000 waren es rund 17 statt 5,5 Sekunden. Das geschieht einmal je
  Modell, Grafikkarte, Treiber und Einstellung.
- **Knapper Grafikspeicher beim Start:** Belegen andere Programme während des Starts deutlich mehr Speicher, kann der
  Server den vorgeschlagenen Kontext ablehnen und einen kleineren nennen. Die App startet dann einmal neu.
- **Update von 0.1.0-beta.10 oder älter:** Bricht «Jetzt aktualisieren» mit einem Fehler ab, wähle unter Einstellungen
  → Allgemein → Updates «Jetzt suchen» oder starte die App neu, dann noch einmal «Jetzt aktualisieren». Ab
  0.1.0-beta.11 ist das nicht mehr nötig.
- **Gemma 4 26B-A4B auf langsam angebundenen Karten:** Mit mehreren Chats gleichzeitig ist llama.cpp nach kurzem Prompt
  schneller. Nach langem Prompt haben wir es mit dieser Version noch nicht gemessen.
- **Gemma 4 rechnet mit gerundeten Eingaben:** Delta rundet bei diesen Modellen die Zwischenwerte vor den grossen
  Rechenschritten auf 8 Bit, wie schon in 0.1.0-beta.10 (12B, 26B-A4B und 31B) und in 0.1.0-beta.11 (dazu E2B und E4B).
  An manchen Stellen kann darum ein anderes Wort stehen, als das Modell ohne diese Rundung schreibt. Den Entwurf
  auszuschalten oder nur einen Chat zu nutzen hilft dagegen nicht. Gegen llama.cpp (b13050) mit derselben Datei ist beim
  12B und beim 31B kein Unterschied bei der Genauigkeit belegt (RTX 5090, Code und Fliesstext, je 64 Texte zu 512
  Tokens). Beim 31B mit 8K Tokens (je 16 Texte, gewertet die letzten 512 Tokens) ist kein Unterschied zu llama.cpp
  belegt: Code im Mittel −4,6 % (95-%-Bereich −23,5 bis +19,0 %), Fliesstext im Mittel +0,4 % (95-%-Bereich −11,6 bis
  +14,1 %). Plus heisst, dass Delta weiter von der ungerundeten Rechnung entfernt ist. Das 12B haben wir mit so langen
  Texten nicht verglichen. Wie stark ein Modell betroffen ist, sagt der Abstand (KL): wie weit die Wahrscheinlichkeiten
  für das nächste Token im Mittel von der ungerundeten Rechnung derselben Datei entfernt sind, 0 heisst gleich. Gemessen
  auf einer RTX 5090 mit je 128 Texten Code und Fliesstext zu 512 Tokens (E2B: je 64).
  - **E2B:** kaum betroffen. Abstand (KL): Code 0,0027, Fliesstext 0,0041
  - **E4B:** kaum betroffen. Abstand (KL): Code 0,0015, Fliesstext 0,0018
  - **12B:** betroffen. Abstand (KL): Code 0,117, Fliesstext 0,180
  - **26B-A4B:** betroffen. Abstand (KL): Code 0,478, Fliesstext 0,674 (mit 8 Chats gemessen; llama.cpp kommt auf
    denselben Texten auf 0,469 und 0,647, ein Unterschied ist nicht belegt)
  - **31B:** betroffen. Abstand (KL): Code 0,121, Fliesstext 0,148
- **Gemma 4 mit Bild auf Karten mit wenig Grafikspeicher:** Das erste Wort kommt etwas später als mit llama.cpp. Bei E4B
  und E2B auf einer RTX A4000 kam es mit 0.1.0-beta.11 nach einem grossen Bild 0,93–0,96× so schnell (Abschnitt 1.9 der
  Messwerte).
- **Tempo von Gemma 4 26B-A4B mit mehreren Chats:** Es kann langsamer sein als in 0.1.0-beta.11, gemessen haben wir es
  noch nicht.
- **Linux, kein llama.cpp dabei:** Die App bringt llama.cpp in 0.1.0-beta.12 nur unter Windows mit. Unter Linux starten
  darum nur Modelle, die Deltas eigener Server rechnen kann.
- **Linux:** Für Lizenzschlüssel und Tokens braucht es einen Schlüsselbund (Secret Service, zum Beispiel `gnome-keyring`).
- **Zweite Grafikkarte:** experimentell und ab Werk aus; mit zwei Karten nur unter Windows geprüft.

## Rückmeldungen

swissgiant@deltahydragen.com
