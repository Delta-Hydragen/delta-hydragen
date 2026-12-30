# Delta-HydraGen 0.1.0-beta.13 – Release-Notizen

[English](RELEASE_NOTES_0.1.0-beta.13.md)

Vorabversion. App und Server werden gemeinsam aktualisiert; die Version des mitgelieferten Servers steht unter
«Über Delta HydraGen». Alle Änderungen seit der ersten Testfassung stehen in den [Änderungen](CHANGELOG.de.md).

## Neu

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
  [Bekannt](#bekannt).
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

## Behoben

- **Viele grosse Bilder sperren einen Chat nicht mehr:** Jede Nachricht schickt alle Bilder des Chats erneut mit, und der
  Server nimmt höchstens 32 MiB je Anfrage an. Bisher konnte ein Chat nach etwa zweimal acht grossen Fotos gesperrt sein, auch
  für reinen Text. Jetzt bleiben zuerst die ältesten Bilder weg, dann die aus dem Projektwissen; die neuesten acht gehen immer
  mit.

## Server (mitgeliefert)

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

## Tempo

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

## Bekannt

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

## Rückmeldungen

swissgiant@deltahydragen.com
