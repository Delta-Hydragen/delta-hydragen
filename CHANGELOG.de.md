# Änderungen

[English](CHANGELOG.md)

Alle wichtigen Änderungen an Delta-HydraGen, die neueste zuerst. Das Datum ist das Datum der Veröffentlichung.

### 0.1.0-beta.13 (30.12.2026)

Vorabversion mit neuem Server (mitgeliefert, Version unter «Über Delta HydraGen»).

**Neu**

- **Ein anderer Rechner als KI-Server (Freigabe im Hausnetz):** Auf dem Rechner, der rechnen soll, schaltest du unter
  Einstellungen → Modelle → «Freigabe im Hausnetz» den Schalter «Diesen PC als KI-Server freigeben» ein. Auf deinem PC
  erscheint er dann unter «Server im Hausnetz»; «Mit … verbinden» fragt dort einmal um Erlaubnis. Die Rechner finden sich
  selbst (mDNS), die Verbindung ist verschlüsselt (TLS 1.3, ein Zertifikat je Gerät), und nur erlaubte Geräte bekommen
  Antworten. Die App öffnet die Firewall nur für sich und nur im Hausnetz und schliesst sie beim Ausschalten wieder.
- **Intel Arc Pro B70 (Linux):** Die App erkennt die Karte und startet Delta-HydraGen direkt darauf. Qwen4-35B-A3B
  UD-IQ3_XXS schreibt ab Werk mit DFlash-Entwurf und versteht Bilder (rund 1 s je Bild).
- **NVIDIA DGX Spark (Linux auf ARM):** eigene App als `.deb` und AppImage für aarch64, z. B. für die ASUS Ascent GX10.
- **Einen Delta-Server auf einem anderen Rechner nutzen:** Unter Einstellungen → Modelle → «Server» wählst du «Auf diesem
  Rechner» oder «Remote-Server» mit seiner Adresse. «Verbindung testen» zeigt Version, Modell und was der Server kann (oder
  warum er nicht erreichbar ist). Im Remote-Modus startet die App nie einen Server auf diesem Rechner und weicht nie ungefragt
  darauf aus; Modelle starten lässt sich nur lokal, Herunterladen und Löschen bleiben möglich. Die Statusleiste zeigt
  «Remote» und die Werte des Remote-Servers; bei einer NVIDIA DGX Spark, die keinen eigenen Grafikspeicher hat, zeigt sie den
  Namen der Karte.
- **Profile:** Du kannst deine Einstellungen als Profile speichern, laden und löschen. Ein Profil hält jetzt auch fest, wo die App
  rechnet (dieser Rechner oder ein Remote-Server mit Adresse), das Modell, den Kontext, «Chats auf der SSD» und das Gedächtnis
  für frühere Antworten. Das aktive Profil steht in der Statusleiste, mit «geändert», wenn deine Einstellungen davon abweichen;
  das Laden eines Profils wechselt zu seinem Server oder startet sein Modell.
- **FP4-Variante:** Liegt neben der GGUF-Datei ein Ordner mit NVIDIAs FP4-Dateien des Modells (etwa `nvidia-FP4-Local` zu
  Qwen4-35B-A3B), bieten die Modellzeile und die Profile «FP4» als ausdrückliche Wahl an. GGUF bleibt die Vorgabe, und die App
  wechselt nie von selbst. Die FP4-Variante schreibt auf grossen Karten langsamer als GGUF; Einzelheiten unter
  [Bekannt](RELEASE_NOTES_0.1.0-beta.13.de.md#bekannt).
- **Chats auf der SSD, ab Werk an:** Der Server hält den Stand deiner Chats auf der SSD, damit ein Chat nach einem Neustart
  schnell weitergeht. Die App verwaltet das jetzt über den Server: «Gespeicherte Stände löschen» löscht alle; einen Chat
  löschen, in ein anderes Projekt verschieben oder Anweisung bzw. Wissen eines Projekts ändern löscht seinen Stand im
  Hintergrund. Ausschalten gilt ab dem nächsten Start und löscht nichts.
- **Ab Werk ein Chat, mit vollem Kontext:** Die App startet jedes Modell jetzt mit einem Chat statt mit zwei. Wer mehrere
  Chats gleichzeitig will, stellt das selbst ein.
- **Wiederholungswache:** Wiederholt sich das Modell immer wieder, in der Antwort oder im Denken, beendet die App die Antwort
  dort und behält sie ohne die Wiederholung.
- **Ohne NVIDIA-Treiber oder ohne NVIDIA-Karte:** Modelle, die über das mitgelieferte llama.cpp laufen, starten jetzt auf dem
  Prozessor. Modelle für Deltas eigenen Server bleiben gesperrt. Die App nennt jeweils den Grund.

**Behoben**

- **Viele grosse Bilder sperren einen Chat nicht mehr:** Jede Nachricht schickt alle Bilder des Chats erneut mit, und der
  Server nimmt höchstens 32 MiB je Anfrage an. Bisher konnte ein Chat nach etwa zweimal acht grossen Fotos gesperrt sein, auch
  für reinen Text. Jetzt bleiben zuerst die ältesten Bilder weg, dann die aus dem Projektwissen; die neuesten acht gehen immer
  mit.

**Server (mitgeliefert)**

- **Chats auf der SSD brauchen weniger Platz:** Ein gespeicherter Stand verweist jetzt auf den Stand, den er fortsetzt, und
  legt nur seine eigenen Seiten dazu; Verzweigungen teilen ihren gemeinsamen Anfang. Dazu wird alle 4096 Tokens ein Stand
  gesichert. Ein Chat, der aus einer solchen Kette wiederhergestellt wird, rechnet Bit für Bit wie aus einem ganzen Stand. Neu sind das Löschen einzelner
  Chats und ein schnelles, sicheres Beenden.
- **Gemma 4 E2B und E4B auf Karten der Reihen RTX 30 und RTX A:** zwei kleine Beschleunigungen mit Bit für Bit gleichen
  Ergebnissen; in unseren Messungen auf einer RTX A4000 machte jede das Schreiben um 1 bis 2,5 % schneller.
- **Muse Glimmer 1.5 30B mit Bildern:** Bisher lief dieses Modell auf Delta nur mit Text. Der Server rechnet den Bildteil des
  Modells jetzt selbst, auf der Karte oder gestreamt aus dem Hauptspeicher; Bilder sind ab Werk an. Geprüft auf einer RTX A4000
  und einer RTX 5090.
- **FP4 für Qwen4-35B-A3B:** Der Server kann die gerouteten Experten aus NVIDIAs FP4-Dateien nehmen (`--experten-nvfp4`); das
  ist die FP4-Variante der App. Weitere FP4-Teile gibt es nur als Schalter des Servers zum Testen, ab Werk aus.

**Tempo**

- **Gemessen gegen llama.cpp `3e9bf4a` mit seiner besten Einstellung (30.12.2026):** Qwen4-35B-A3B, dieselben Dateien
  für beide Programme, ein Chat, Code und Fliesstext getrennt; bei llama.cpp zählt je Zelle die schnellste Entwurfslänge
  (3, 5 oder 7) und auf NVIDIA der schnellere `-ub` (512 oder 2048). RTX 5090 (600 W): Prefill 2K 1,85× (Code) und 1,89×
  (Fliesstext), Prefill 16K 1,70×, Schreiben 1,59× (Code) und 1,65× (Fliesstext). RTX PRO 6000 (400 W): Prefill 1,28× bis
  1,49×. NVIDIA DGX Spark: Prefill 1,44× bis 1,58×, Schreiben 1,29× und 1,34×.
  Intel Arc Pro B70 (UD-IQ3_XXS, gegen llama.cpp mit SYCL): Prefill 2,71× bis 2,74×, Schreiben mit DFlash-Entwurf
  1,39× (Code) und 1,58× (Fliesstext). DFlash ist dort ab Werk an; ohne Entwurf schreibt Delta-HydraGen Code
  mit 0,85× und Fliesstext mit 1,33×. Muse Glimmer 1.5 30B auf der RTX 5090: Prefill 1,02× bis 1,13×, beim Schreiben liegt llama.cpp vorn
  (0,88× und 0,90×). Ein früherer Kurzvergleich auf der RTX 4070 Ti und der RTX A4000 lief bei llama.cpp mit `-ub 512`;
  er steht ohne Faktoren in der Messtafel, bis er mit der besten Einstellung nachgemessen ist.
  Alle Werte und Bedingungen: [Messwerte im README](README.de.md#messwerte) und
  [Messtafel](benchmarks/v0.1.0-beta.13/README.de.md).

**Bekannt**

- **Intel Arc Pro B70:** Gemma 4 E2B und E4B laufen dort noch nicht; Gemma 4 31B passt nur bis etwa 22 500 Tokens Kontext.
- **Freigabe im Hausnetz:** nur IPv4. War die Freigabe beim Deinstallieren noch an, bleibt die Firewall-Regel für
  Delta-HydraGen stehen.
- **FP4-Variante:** Auf der RTX 5090 schreibt sie mit 0,44× des Tempos der GGUF und liest den Prompt mit 0,79× bis 0,85×; auf
  einer RTX PRO 6000 schreibt sie mit 0,44× und auf der NVIDIA DGX Spark mit 0,74×. Auf der RTX A4000 (16 GB) schrieb sie schneller
  (1,28×), weil mehr ihrer kleineren Experten auf die Karte passen. Ihre Antworten unterscheiden sich von denen der GGUF.
  Gemessen am 29.12.2026 mit einem Entwicklungsbau.
- **Qwen4-35B-A3B auf Karten, auf die es nicht passt, etwa die RTX A4000:** Delta schreibt dort ohne Entwurf und ist dann
  langsamer als llama.cpp mit Entwurf (siehe Tempo).
- **Muse Glimmer 1.5 30B:** Übernimmt llama.cpp das Modell statt Delta, läuft es ohne Bilder.
- **Modell löschen:** Seine gespeicherten Stände der Chats können auf der Platte bleiben; entferne sie in den Einstellungen mit
  «Gespeicherte Stände löschen».
- **Windows:** Nach der Deinstallation bleiben ein kleiner, harmloser Registry-Eintrag mit dem alten Installationsordner
  und eventuell nachgeladene cuBLAS-Dateien zurück. Sie enthalten keine Chatdaten.
- Alle bekannten Grenzen: [Bekannte Grenzen](KNOWN_LIMITATIONS.de.md).

### 0.1.0-beta.12 (24.12.2026)

Vorabversion mit neuem Server (mitgeliefert, Version unter «Über Delta HydraGen»).

**Neu**

- **Muse Glimmer 1.5 30B läuft auf Delta:** Das Modell steht jetzt in der Modellauswahl, und Deltas eigener Server
  rechnet es.
  - **Dateien:** UD-Q4_K_XL für Karten ab 24 GB. Für Karten mit 16 GB gibt es zwei kleinere Dateien, siehe nächster
    Punkt. Alle sind von unsloth, Apache-2.0.
  - **Schneller schreiben mit dem Entwerfer:** Delta sagt mehrere Tokens voraus, und das Modell prüft jedes davon. Am
    schnellsten geht das mit dem Entwerfer DFlash-2, einer Zusatzdatei von 1,9 GB. Für UD-Q4_K_XL lädst du sie mit
    einem Klick in der Modellzeile. Fehlt die Datei oder der Platz auf der Karte, nimmt Delta ein einfacheres
    Verfahren ohne Zusatzdatei (N-Gramm) und schreibt langsamer.
  - **Nur Text:** Bilder versteht das Modell in Delta-HydraGen noch nicht, die App zeigt «Ohne Bilder». Schaltest du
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
    [Bekannt](RELEASE_NOTES_0.1.0-beta.12.de.md#bekannt)). Die App lädt den Entwerfer gleich mit (1,9 GB), du kannst ihn abwählen.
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

**Behoben**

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

**Übriges**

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

**Server (mitgeliefert)**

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

**Bekannt**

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
  ein Chat, Delta mit MTP-Entwurf, llama.cpp ohne Entwurf:
  - mit 16 GiB 1,24–1,35× schneller als vorher <s>und 1,06–1,46× so schnell wie llama.cpp</s>;
  - auf 10 GB begrenzt 4,4–5,1× schneller als vorher (36,8 statt 7,2 Tok/s nach 1K-Prompt) <s>und bis 1,19× so schnell
    wie llama.cpp</s>;
  - <s>mit 16 GiB und vier Chats gleichzeitig nach kurzem Prompt liegt llama.cpp vorn (0,62×); daran arbeiten wir.</s>

  **Zurückgezogen am 23.12.2026:** die Vergleiche mit llama.cpp in diesem Punkt. llama.cpp lief hier ohne Expertencache
  und ohne Entwurf. Der Vergleich ist zurückgezogen und wird neu gemessen.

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

- Delta-HydraGen weiss, wer es ist: Das Modell kennt die App, das Modell, auf dem es gerade läuft, deinen Rechner,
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
