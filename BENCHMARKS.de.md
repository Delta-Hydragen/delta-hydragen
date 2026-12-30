# Delta-HydraGen im Vergleich – Messwerte

[English](BENCHMARKS.md) · [Messprotokoll](MEASUREMENT_PROTOCOL.de.md) · [Rohdaten](RAW_DATA.md)

> **Stand 30.12.2026, für Delta-HydraGen 0.1.0-beta.13.** Neu für 0.1.0-beta.13: Tabelle 1.13, gemessen gegen llama.cpp
> `3e9bf4a` mit seiner besten Einstellung (Entwurfslänge und `-ub` je Zelle gesucht). Qwen4-35B-A3B auf der RTX 5090 (600 W):
> Prefill 2K 1,85× und 1,89×, Prefill 16K 1,70× und 1,74×, Schreiben 1,59× (Code) und 1,65× (Fliesstext). RTX PRO 6000
> (400 W): Prefill 2K 1,28× und 1,30×, 16K 1,47× und 1,49×. NVIDIA DGX Spark: Prefill 2K 1,44× und 1,45×, 16K 1,57× und 1,58×,
> Schreiben 1,29× und 1,34×. Intel Arc Pro B70 (UD-IQ3_XXS): Prefill 2,70× bis 2,74×, Schreiben mit DFlash-Entwurf 1,39× (Code)
> und 1,58× (Fliesstext); DFlash ist dort ab Werk an, ohne Entwurf 0,85× und 1,33×. Muse Glimmer 1.5 30B auf der RTX 5090: Prefill 1,02× bis 1,13×, Schreiben 0,90× und
> 0,88× (llama.cpp vorn). Die Tabellen 1.11 und 1.12 (Kurzvergleich vom 30.12.2026) liefen bei llama.cpp mit `-ub 512`; ihre
> Prefill-Faktoren sind darum nicht gegen seine beste Einstellung gemessen. Die übrigen Tabellen sind unverändert.
>
> **Stand 24.12.2026, für Delta-HydraGen 0.1.0-beta.12.** Neu für 0.1.0-beta.12: Tabelle 1.10. Berichtigt:
> bei 32 Agents lief Delta in der Messung vom 18.12.2026 ohne Entwurf
> (Tabelle 1.1, Fussnote ²); die Genauigkeit im Vergleich mit llama.cpp ist genauer beschrieben (Abschnitt 3);
> in den Tabellen 1.6, 1.7 und 1.8 lief Delta mit MTP-Entwurf und llama.cpp ohne, das stand dort nicht oder nicht klar. Die Vergleiche beim
> Schreiben in 1.6 und 1.8 sind darum durchgestrichen, in 1.7 ist der ganze Vergleich zurückgezogen.
> **Durchgestrichen bei Gemma 4:** Zeilen zum Schreiben und zur fertigen Antwort in den Tabellen 1.4, 1.5 und 1.9.
> llama.cpp lief dort ohne Entwurf oder mit höchstens 3 Tokens je Vorschlag. Mit längeren Entwürfen kann es schneller
> sein. Wir messen sie neu.
> **Zurückgezogen:** alle Vergleiche mit llama.cpp auf der RTX 4070 Ti (Tabelle 1.2, Abschnitt 3; Grund bei Tabelle 1.2). Vier davon (Qwen4 UD-Q3_K_XL auf 8, 10 und 12 GB, UD-Q4_K_XL auf 12 GB) sind neu gemessen, mit allen Prozessoren auf beiden Seiten und dem Expertencache von llama.cpp; Werte bei Tabelle 1.2.
> Neue Werte folgen. Ebenso zurückgezogen sind die Vergleiche mit llama.cpp in Tabelle 1.7 (Grund dort).
> Auch zurückgezogen sind Tabelle 1.3 (Qwen3.8-27B) und in Abschnitt 3 drei Vergleiche mit llama.cpp auf der RTX 5090
> (32 Agents 1,8×, Laden warm 2,1×, Uncensored-Fassung von dealignai 1,5–1,6×). Beide Programme hatten dort nur 4 oder 12 logische Prozessoren.
>
> **Stand 20.12.2026, für Delta-HydraGen 0.1.0-beta.11.** Neu für 0.1.0-beta.11, am 20.12.2026 mit seinem Server
> gemessen: Tabelle 1.9.
>
> **Stand 19.12.2026, für Delta-HydraGen 0.1.0-beta.10.** Gemessen ist meist mit dem Server von 0.1.0-beta.8;
> 0.1.0-beta.9 und 0.1.0-beta.10 liefern neuere Server mit (Antworten unverändert).
> - Neu für 0.1.0-beta.10, am 19.12.2026 mit einem Entwicklungsbau seines Servers gemessen: Tabellen 1.7 und 1.8 und
>   die Zeile «fertige Antwort 16K» gegen Basalt (Abschnitt 2).
> - Qwen4-35B-A3B UD-Q4_K_XL gegen llama.cpp auf der RTX 5090 (Tabelle 1.1), das Vorgabe-Modell der App (1.6) und
>   Qwen4 mit Bildteil gegen Basalt (Abschnitt 2) sind am 18.12.2026 mit dem Server von
>   0.1.0-beta.8 gemessen.
> - Gemma 4 auf der RTX 5090 (Tabellen 1.4 und 1.5) ist am 19.12.2026 mit dem Server von 0.1.0-beta.9 nachgemessen,
>   nach der Korrektur des Messwerkzeugs vom 18.12.2026 (llama.cpp auf 16 statt 4 Kernen).
> - Die übrigen Zeilen sind zwischen dem 12. und 18.12.2026 mit den Delta-Servern dieser Tage gemessen; die Fussnote
>   jeder Zeile nennt Tag und Server.
> - Die Vergleiche auf der RTX 5090 sind mit einer Leistungsgrenze von **400 W** gemessen. Deltas eigene Werte bei voller
>   Leistung (600 W, ohne Faktoren) stehen in Abschnitt 4.
> - Zeilen mit «vorläufig» sind noch nicht endgültig.
> - Seit 0.1.0-beta.10 rechnet die App Gemma 4 über Delta; Gemma 4 versteht Bilder jetzt auch in Delta (12B, 26B-A4B, 31B).

## Kurzfassung

- **Qwen4-35B-A3B UD-Q4_K_XL auf der RTX 5090, dieselbe Datei wie llama.cpp, gemessen am 18.12.2026 mit dem
  ausgelieferten Server:** Delta-HydraGen ist ohne die drei durchgestrichenen Zeilen in 15 von 16 Zeilen vorn, von 1,30× (Prefill 512) bis 2,51× (Laden warm). Bei 16 Agents lag Delta in einem Lauf vorn (1,40×), belegt ist das noch nicht.
  Schreiben mit einem Agent: 476,4 statt 249,3 Tok/s (1,91×, am 23.12.2026 nachgemessen).
- **Vorgabe-Modell der App (Qwen4-35B-A3B Uncensored von huihui-ai, UD-IQ4_XS) auf der RTX 5090,** so gestartet, wie
  die App es startet: Laden warm 3,76 statt 9,98 s mit llama.cpp (2,66×, beide mit Bildteil). Im Chat schreibt Delta
  474,9 Tok/s mit MTP-Entwurf. llama.cpp ist hier nur ohne Entwurf gemessen, darum nennen wir keinen Faktor.
- **Qwen4-35B-A3B auf der RTX 4070 Ti (12 GB, Linux):** Vergleich zurückgezogen (Grund: Tabelle 1.2). <s>Qwen4-35B-A3B auf der RTX 4070 Ti (12 GB, Linux): 1,69× bis 3,89×. Hinten liegt Delta beim ersten Token,
  wenn direkt nach dem Start ein sehr langer Prompt kommt (13,5 s statt 7,8 s); die fertige Antwort kommt trotzdem
  früher (19,8 s statt 32,9 s).</s>
- **Qwen3.8-27B UD-Q4_K_XL:** Vergleich zurückgezogen, wird nachgemessen (Grund: Tabelle 1.3). <s>Qwen3.8-27B UD-Q4_K_XL: in 10 von 13 Zeilen vorn, von 1,05× (Prefill 2K) bis 1,88× (Laden kalt); der gleiche
  Anfang nochmals ist nach 47,4 statt 696,3 ms beantwortet. Gleichauf in den beiden Kontext-Zeilen und mit 16 Agents (1,03×, unter 3 %).</s>
- **Gemma 4 31B:** ohne die durchgestrichenen Zeilen in 2 von 6 Zeilen vorn, 1,07× (Prefill 8K) und 1,18× (Prefill 2K);
  gleichauf beim Laden kalt, bei Prefill 16K und beim gleichen ersten Wort, beim Abstand zum Original kein belegter Unterschied. Das Schreiben gegen llama.cpp wird mit seinen besten Einstellungen nachgemessen.
  <s>In 7 von 9 Zeilen vorn, von 1,01× (gleiches erstes Wort) bis 1,39× (fertige Antwort 2K → 512 Tokens); gleichauf bei Prefill 16K und bei 8 Agents.</s>
- **Gemma 4 26B-A4B:** ohne die durchgestrichenen Zeilen in 3 von 6 Zeilen vorn, von 1,04× (Prefill 16K) bis 1,40× (Prefill 2K); gleichauf beim Laden kalt, beim Abstand zum Original und beim gleichen ersten Wort kein belegter Unterschied.
  <s>In 7 von 9 Zeilen vorn; gleichauf beim Laden kalt und bei 8 Agents.</s>
- **Gemma 4:** Die Zeilen zur Geschwindigkeit sind am 19.12.2026 mit llama.cpp auf 16 Kernen nachgemessen (siehe
  1.4 und 1.5).
- **Qwen4-35B-A3B und Muse Glimmer 1.5 30B gegen llama.cpp `3e9bf4a` mit seiner besten Einstellung (Tabelle 1.13,
  30.12.2026):** Qwen4 auf der RTX 5090 (600 W) Prefill 1,70× bis 1,89×, Schreiben 1,59× und 1,65×; RTX PRO 6000 Prefill 1,28× bis 1,49×;
  NVIDIA DGX Spark Prefill 1,44× bis 1,58×, Schreiben 1,29× und 1,34×; Intel Arc Pro B70 Prefill 2,70× bis 2,74×, Schreiben mit DFlash-Entwurf 1,39× (Code) und 1,58× (Fliesstext), ohne Entwurf 0,85× und 1,33×. Glimmer auf der
  RTX 5090 Prefill 1,02× bis 1,13×, Schreiben 0,88× und 0,90×. Der ältere Kurzvergleich (Tabellen 1.11 und 1.12) lief bei
  llama.cpp mit `-ub 512` und mit sehr kurzen Antworten; seine Faktoren gelten nur mit diesem Vorbehalt.
- **Muse Glimmer 1.5 30B (Tabelle 1.10):** Auf der RTX 5090 liest Delta den Prompt im Mittel schneller als llama.cpp (1,02× bis 1,04×).
  Beim Schreiben ist kein Unterschied belegt. Schreiben und ganze Antwort sind vorläufig: llama.cpp lief nur mit höchstens 7 Tokens je Vorschlag, kürzere Vorschläge können schneller sein. RTX A4000: wird nachgemessen.
- **Qwen4 mit Bildteil gegen Basalt in seinem eigenen Format (NVFP4), gemessen am 18.12.2026 mit dem ausgelieferten
  Server:** in 15 von 17 Zeilen vorn, in zwei gleichauf (Prefill 128K; fertige Antwort 16K, am 19.12.2026 für 0.1.0-beta.10 nachgemessen). Wo Delta vorn ist: von 1,04× (Prefill 64K, Schreiben mit einem Agent) bis 3,05× (Prefill 512).

## Bedingungen

- **Rechner (Tabellen der RTX 5090):** AMD Ryzen 9 9950X3D2 (16 Kerne), 192 GB RAM, Windows 11 Pro; NVIDIA GeForce
  RTX 5090 (32 GB), **Leistungsgrenze 400 W**. **Die Anzeige läuft auf derselben Karte** (wie bei den meisten
  Nutzern).
- **Rechner (RTX 4070 Ti, Linux):** AMD Ryzen 9 5900X (12 Kerne), 128 GB RAM, Ubuntu. Zeilen mit «RAM auf 32 GB begrenzt»
  oder «GiB RAM frei (begrenzt)» begrenzen den Speicher per Linux-cgroup ([Messprotokoll](MEASUREMENT_PROTOCOL.de.md)).
- **Gemessener Server:** Tabellen 1.1 und 1.6 sowie Abschnitt 2: der mit 0.1.0-beta.8 ausgelieferte Server («Server
  von 0.1.0-beta.8», das unveränderte Server-Paket). Sonst ist «Delta-Server vom <Datum>» der Delta-Server mit dem
  Stand dieses Tages; die Fussnote jeder Zeile nennt ihn. Vorgaben, sofern die Fussnote nichts anderes sagt.
- **Im Vergleich mit:** llama.cpp, Version b13050 (veröffentlicht am 7.12.2026, eigener Bau mit CUDA), mit derselben
  Datei (Abschnitt 1; Tabellen 1.11 und 1.12: `3e9bf4a`, master vom 29.12.2026); Basalt in seinem eigenen Format (Abschnitt 2).
- **Verfahren:** Prompts und Ablauf für beide Programme gleich; ungültige Läufe wurden wiederholt; gewertet sind nur
  gültige Läufe. Folge und Zahl der Läufe stehen über der Tabelle oder in der Fussnote jeder Zeile. Das Verfahren mit
  allen Schaltern, für die Messung vom 18.12.2026 (Tabelle 1.1), die früheren vom 12. und 14.12.2026 und Tabelle 1.10:
  [MEASUREMENT_PROTOCOL.de.md](MEASUREMENT_PROTOCOL.de.md).
- **Faktor > 1 heisst Delta vorn** (höher ist besser, z. B. Tokens/s: Delta-HydraGen ÷ anderes Programm; tiefer ist
  besser, z. B. Zeiten und KL-Abstand: anderes Programm ÷ Delta-HydraGen), auf zwei Stellen gerundet.

## 1 Delta-HydraGen im Vergleich mit llama.cpp (dieselbe GGUF-Datei)

llama.cpp Version b13050 mit derselben Datei wie Delta-HydraGen (Tabellen 1.11 und 1.12: `3e9bf4a`).

🟢 Delta vorn · ⚪ gleichauf oder vorläufig (kein belegter Unterschied) · 🔴 das andere Programm vorn. Delta-Werte und Faktoren fett.

### 1.1 Qwen4-35B-A3B UD-Q4_K_XL – RTX 5090, Windows

Server von 0.1.0-beta.8, gemessen am 18.12.2026, RTX 5090 mit 400 W, llama.cpp b13050 mit
derselben Datei, dieselbe CPU-Hälfte (16 logische Kerne), Median aus 3 Läufen, abwechselnd gemessen. Alle 19 Zeilen
gültig. Vier Zeilen sind am 23.12.2026 mit dem Server von 0.1.0-beta.12 nachgemessen (²), drei sind durchgestrichen. Leistungsgrenze vor und nach jedem Lauf gelesen; PCIe Gen5 x16, Treiber 621.40, Windows. Die Werte
ersetzen die vom 12. bis 16.12.2026. Delta rechnet mit K/V in int8 (seine Vorgabe), llama.cpp mit K/V in f16.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden kalt bis zur ersten Antwort (s)</td><td align="right"><b>5,12</b></td><td align="right">11,05</td><td align="right">🟢 <b>2,16×</b></td></tr>
<tr><td align="left">Laden warm bis zur ersten Antwort (s)</td><td align="right"><b>3,41</b></td><td align="right">8,55</td><td align="right">🟢 <b>2,51×</b></td></tr>
<tr><td align="left">Prefill 512 Tokens (Tok/s)</td><td align="right"><b>11 793</b></td><td align="right">9 086</td><td align="right">🟢 <b>1,30×</b></td></tr>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>19 379</b></td><td align="right">13 606</td><td align="right">🟢 <b>1,42×</b></td></tr>
<tr><td align="left">Prefill 8K (Tok/s)</td><td align="right"><b>18 534</b></td><td align="right">13 042</td><td align="right">🟢 <b>1,42×</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><b>17 790</b></td><td align="right">12 258</td><td align="right">🟢 <b>1,45×</b></td></tr>
<tr><td align="left">Prefill 16K: Zeit bis zum ersten Token (ms)</td><td align="right"><b>945</b></td><td align="right">1 360</td><td align="right">🟢 <b>1,44×</b></td></tr>
<tr><td align="left">Prefill 64K (Tok/s)</td><td align="right"><b>15 729</b></td><td align="right">10 909</td><td align="right">🟢 <b>1,44×</b></td></tr>
<tr><td align="left">Prefill 128K (Tok/s) ¹</td><td align="right"><b>15 455</b></td><td align="right">10 581</td><td align="right">🟢 <b>1,46×</b></td></tr>
<tr><td align="left">Prefill 16K kalt, neuer Text (Tok/s)</td><td align="right"><b>17 732</b></td><td align="right">11 994</td><td align="right">🟢 <b>1,48×</b></td></tr>
<tr><td align="left">Prefill 16K streng kalt, nach Neustart (Tok/s)</td><td align="right"><b>15 076</b></td><td align="right">6 750</td><td align="right">🟢 <b>2,23×</b></td></tr>
<tr><td align="left">16K streng kalt: Start bis Antwort (s)</td><td align="right"><b>6,60</b></td><td align="right">13,66</td><td align="right">🟢 <b>2,07×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s) ²</td><td align="right"><b>476,4</b> <s>477,7</s></td><td align="right">249,3 <s>246,7</s></td><td align="right">🟢 <b>1,91×</b> <s>1,94×</s></td></tr>
<tr><td align="left">Fertige Antwort 16K → 1 024 Tokens (s)</td><td align="right"><b>2,68</b> <s>2,54</s></td><td align="right">5,01 <s>4,94</s></td><td align="right">🟢 <b>1,87×</b> <s>1,94×</s></td></tr>
<tr><td align="left">Schreiben nach 64K-Prompt (Tok/s) ² ³</td><td align="right"><s>458,0</s></td><td align="right"><s>212,5</s></td><td align="right"><s>2,15×</s></td></tr>
<tr><td align="left">Fertige Antwort 64K → 512 Tokens (s)</td><td align="right"><s>5,18</s></td><td align="right"><s>8,84</s></td><td align="right"><s>1,71×</s></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ²</td><td align="right"><b>1 291,9</b> <s>1 321</s></td><td align="right">725,2 <s>730,6</s></td><td align="right">🟢 <b>1,78×</b> <s>1,81×</s></td></tr>
<tr><td align="left">16 Agents gleichzeitig (Tok/s) ² <i>(vorläufig)</i></td><td align="right">1 208,0 <s>1 706</s></td><td align="right">864,7 <s>946,2</s></td><td align="right">⚪ 1,40× <s>1,80×</s></td></tr>
<tr><td align="left">32 Agents gleichzeitig (Tok/s) ²</td><td align="right"><s>1 892</s></td><td align="right"><s>1 064</s></td><td align="right"><s>1,78×</s></td></tr>
</tbody>
</table>

**Durchgestrichen:** Diese Zeilen haben wir bis zum Release nicht mit anderen Entwurfslängen von llama.cpp nachgemessen. Mit einer
anderen Länge als seiner Vorgabe von 3 Tokens je Runde kann llama.cpp schneller sein. Wir messen sie neu.

¹ 2 560 MiB der Karte für beide Programme durch Ballast belegt; frei nach dem Start: Delta 1 884 MiB, llama.cpp 788 MiB. Tempo über die drei Läufe stabil.

² Delta mit Entwurf (MTP), ausser bei 32 Agents; llama.cpp der bessere seiner beiden Arme (mit bzw. ohne Entwurf); mit Entwurf lief llama.cpp in seiner Vorgabe von 3 Tokens je Runde. «Schreiben, 1 Agent» haben wir am 23.12.2026 im selben Aufbau nachgemessen, mit dem Server von 0.1.0-beta.12, 16 logischen Prozessoren je Seite und je 3 Läufen ([R-5090-09](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-5090-09)): llama.cpp mit 2 Tokens je Runde 249,3 Tok/s, mit 3 Tokens (Vorgabe) 244,2. Gezählt ist der schnellere. Vorher standen dort 477,7 gegen 246,7 (1,94×). In einem Vorversuch mit anderen Prompts waren 5 und 7 Tokens je Runde langsamer als 2. «Fertige Antwort 16K» haben wir am 23.12.2026 ebenfalls nachgemessen, mit llama.cpp ohne Entwurf und mit 2, 3, 5 und 7 Tokens je Runde ([R-5090-10](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-5090-10)). Gezählt ist der schnellste Arm, 3 Tokens je Runde. «8 Agents» haben wir am 23.12.2026 im selben Aufbau wie am 18.12.2026 nachgemessen, je 2 Läufe ([R-5090-12](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-5090-12)): 1 291,9 gegen 725,2 Tok/s, llama.cpp ohne Entwurf. Gezählt ist dort, wie am 18.12.2026, die Zeit, in der alle Anfragen gleichzeitig schreiben. Über die ganze Zeit, vom Absenden bis zur letzten Antwort, sind es 1 108 gegen 676 Tok/s (1,64×). Mit 2, 3, 5 und 7 Tokens je Runde war llama.cpp bei 8 und 16 Agents weit langsamer, gemessen in einem eigenen Lauf mit einem anderen Messwerkzeug ([R-5090-11](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-5090-11)). Die Zeile mit 16 Agents ist nur so gemessen: über die ganze Zeit, mit anderen Texten und nur einem Lauf je Programm, darum vorläufig. Im selben Lauf ergaben 8 Agents 906,3 gegen 625,7 Tok/s (1,45×). Die beiden Zeilen der Tabelle lassen sich darum nicht miteinander vergleichen. Bei 16 Agents hält Deltas Entwurf, während alle Anfragen gleichzeitig laufen. Bei 32 Agents läuft Deltas Vorgabe (Server von 0.1.0-beta.8) ohne Entwurf, weil alle 32 Anfragen nur ohne die MTP-Köpfe zugleich Platz haben; alle 32 Anfragen sind gleichzeitig bedient.

³ Faktor aus den ungerundeten Werten (2,1548); die gerundeten Werte ergäben 2,16.

### 1.2 Qwen4-35B-A3B UD-Q4_K_XL – RTX 4070 Ti (12 GB), Linux

**Zurückgezogen am 23.12.2026:** alle Vergleiche mit llama.cpp auf der RTX 4070 Ti unter Linux, gemessen vom 12. bis 15.12.2026.
Zwei Dinge waren nicht fair. Beide Programme durften nur einen kleinen Teil der Prozessoren nutzen, in der Gegenprobe 4 von 24 logischen.
Und llama.cpp lief ohne seinen Expertencache, also nicht in seiner schnellsten Einstellung. Der angegebene Vorsprung war darum viel zu gross.
Diese Tabelle messen wir nicht nach. Die Stärken mit UD-Q3_K_XL auf 8, 10 und 12 GB und mit UD-Q4_K_XL auf 12 GB haben wir mit allen Prozessoren auf beiden Seiten
und mit dem Expertencache neu gemessen (unten). Die bisherigen Werte stehen durchgestrichen da und gelten nicht mehr. Schon damals lag Delta beim ersten Token hinten,
wenn direkt nach dem Start ein sehr langer Prompt kam.

**Neu gemessen am 23.12.2026:** Qwen4-35B-A3B (unsloth) in UD-Q3_K_XL auf 8, 10 und 12 GB und in UD-Q4_K_XL auf 12 GB, ein Chat, Server von 0.1.0-beta.12.

| Kartenspeicher | Disziplin | Delta-HydraGen | llama.cpp | Ergebnis | Lauf |
|---|---|---:|---:|---|---|
| 8 GB | Code schreiben (Tok/s) | 96,8 | 104,5 | llama.cpp vorn (0,93×; je Auftrag 0,89–0,95) | [R-4070TI-01](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-4070ti-01) |
| 8 GB | Fliesstext schreiben (Tok/s) | 87,1 | 84,1 | gleichauf (1,04×; je Auftrag 0,96–1,04) | [R-4070TI-02](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-4070ti-02) |
| 8 GB | Prompt mit 2K Tokens einlesen (ms) | 815 | 795 | gleichauf (0,98×) | [R-4070TI-03](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-4070ti-03) |
| 10 GB | Code schreiben (Tok/s) | 115,7 | 120,7 | llama.cpp knapp vorn (0,96×; je Auftrag 0,91–1,02) | [R-4070TI-04](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-4070ti-04) |
| 10 GB | Fliesstext schreiben (Tok/s) | 103,0 | 90,8 | gleichauf (1,13×; je Auftrag 1,04–1,15; die Spannen berühren sich) | [R-4070TI-05](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-4070ti-05) |
| 10 GB | Prompt mit 2K Tokens einlesen (ms) | 569 | 739 | **Delta 1,30× so schnell** | [R-4070TI-06](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-4070ti-06) |
| 12 GB | Code schreiben (Tok/s) | 141,4 | 130,0 | **Delta 1,09× so schnell** (je Auftrag 1,08–1,11; llama.cpp mit MTP und 3 Tokens je Runde, der schnellsten Länge) | [R-4070TI-07](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-4070ti-07) |
| 12 GB | Fliesstext schreiben (Tok/s) | 119,7 | 93,4 | **Delta 1,28× so schnell** (je Auftrag 1,18–1,33) | [R-4070TI-08](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-4070ti-08) |
| 12 GB | Prompt mit 2K Tokens einlesen (ms) | 469 | 702 | **Delta 1,50× so schnell** | [R-4070TI-09](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-4070ti-09) |
| 12 GB, UD-Q4_K_XL | Code schreiben (Tok/s) | 104,6 | 113,6 | llama.cpp vorn (0,92×; je Auftrag 0,92–0,98) | [R-4070TI-10](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-4070ti-10) |
| 12 GB, UD-Q4_K_XL | Fliesstext schreiben (Tok/s) | 92,2 | 86,3 | gleichauf (1,07×; je Auftrag 1,01–1,09; Spannen überlappen) | [R-4070TI-11](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-4070ti-11) |
| 12 GB, UD-Q4_K_XL | Prompt mit 2K Tokens einlesen (ms) | 636 | 819 | **Delta 1,29× so schnell** | [R-4070TI-12](benchmarks/v0.1.0-beta.12/RUNS.de.md#r-4070ti-12) |

Bedingungen: RTX 4070 Ti (12 GB), für die ersten zwei Gruppen auf 8 192 bzw. 10 240 MiB begrenzt; AMD Ryzen 9 5900X, PCIe Gen4 x16, Ubuntu, RAM auf 29,8 GiB begrenzt (UD-Q3_K_XL auf 12 GB: 31,0 GiB). Beide Programme durften alle 24 logischen Prozessoren nutzen. llama.cpp b13050 lief je Zeile in der schnellsten Einstellung, die wir gefunden haben (Expertencache, mit oder ohne MTP). Mit MTP haben wir die Entwurfslängen 1, 2, 3, 4, 5 und 7 gemessen, gezählt ist je Zeile die schnellste. Median aus drei Aufträgen in einem Lauf. «Gleichauf» heisst: Der Abstand liegt unter 3 %, oder Delta liegt vorn, aber die Spannen beider Seiten überlappen. Liegt llama.cpp mehr als 3 % vorn, steht das so da. Die Einstellung von llama.cpp steht je Zeile im Lauf, überall dazu `-ngl 99 -fa on -b 2048 -ub 2048 -fit off`. Delta und llama.cpp sind nacheinander gemessen, nicht abwechselnd. Rohdaten: [qwen4-rtx-4070-ti.csv](benchmarks/v0.1.0-beta.12/qwen4-rtx-4070-ti.csv).

<s>Linux (Ubuntu), AMD Ryzen 9 5900X, 128 GB RAM; Delta-Server vom 12.12.2026 für Linux; gemessen am 12.12.2026, Median aus 3 Läufen, alle
gültig; dieselbe Datei, `-c 20480`, 1 Platz. Delta: `--entwurf mtp --reserve 256`. llama.cpp b13050 mit derselben
Datei: `-ngl 99 -fa on -b 2048 -ub 2048 --spec-type draft-mtp --n-cpu-moe 29` (Experten teils auf der CPU, weil die
Karte zu klein ist). Delta legt die Experten, die nicht auf die Karte passen, in den Arbeitsspeicher.</s>

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden kalt bis zur ersten Antwort (s)</td><td align="right"><s>5,1</s></td><td align="right"><s>11,2</s></td><td align="right"><s>2,20×</s></td></tr>
<tr><td align="left">Laden warm bis zur ersten Antwort (s)</td><td align="right"><s>2,9</s></td><td align="right"><s>4,9</s></td><td align="right"><s>1,69×</s></td></tr>
<tr><td align="left">Prefill 512 (Tok/s)</td><td align="right"><s>1 032</s></td><td align="right"><s>470</s></td><td align="right"><s>2,20×</s></td></tr>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><s>2 638</s></td><td align="right"><s>1 337</s></td><td align="right"><s>1,97×</s></td></tr>
<tr><td align="left">Prefill 8K (Tok/s)</td><td align="right"><s>3 423</s></td><td align="right"><s>1 899</s></td><td align="right"><s>1,80×</s></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><s>3 964</s></td><td align="right"><s>2 035</s></td><td align="right"><s>1,95×</s></td></tr>
<tr><td align="left">Schreiben, 1 Agent (Tok/s)</td><td align="right"><s>98,4</s></td><td align="right"><s>29,9</s></td><td align="right"><s>3,29×</s></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 (s)</td><td align="right"><s>5,81</s></td><td align="right"><s>22,58</s></td><td align="right"><s>3,89×</s></td></tr>
<tr><td align="left">Fertige Antwort 16K → 1024 (s)</td><td align="right"><s>14,70</s></td><td align="right"><s>50,02</s></td><td align="right"><s>3,40×</s></td></tr>
</tbody>
</table>

<s>Schnellstart auf der RTX 4070 Ti (kalt):</s>
- <s>Delta ist nach 3,1 s bereit und antwortet nach 5,1 s (llama.cpp 10,0 / 11,2 s).</s>
- <s>Danach füllt Delta seinen Expertenspeicher im Hintergrund; ohne Last ist er nach ≈ 11 s voll (mit Speichergrenze und
  kalter Datei ≈ 15 s).</s>
- <s>Hier liegt Delta hinten: Kommt direkt nach dem Start ein sehr langer Prompt (16 228 Tokens, Speichergrenze
  31 GB), erscheint das erste Token bei Delta nach 13,5 s, bei llama.cpp nach 7,8 s. Die fertige Antwort (512 Tokens)
  hat Delta trotzdem nach 19,8 s, llama.cpp nach 32,9 s (1,66×). Nach 30 s Leerlauf kommt das erste Token bei Delta
  nach 5,0 s (llama.cpp 7,8 s).</s>

<s>Arbeitsspeicher (RTX 4070 Ti, Speichergrenze je Prozess, kalt): Schreiben in Tok/s bei 40 / 31 / 28 / 26 / 24 /
22 / 16 GB: 98,3 / 97,4 / 96,6 / 96,5 / 74,7 / 68,0 / 30,5 (llama.cpp ≈ 25–30 in allen Stufen). Volle Geschwindigkeit
ab 26 GB freiem Arbeitsspeicher; darunter langsamer, bei 16 GB noch über llama.cpp.</s>

### 1.3 Qwen3.8-27B UD-Q4_K_XL – RTX 5090

**Zurückgezogen am 23.12.2026, wird nachgemessen.** Bei den Messungen vom 12.12.2026 durften beide Programme nur
12 logische Prozessoren nutzen, llama.cpp startete aber 16 Threads. Ob und wie stark das llama.cpp gebremst hat, ist
nicht gemessen. Für die Zeilen vom 13. und 14.12.2026 ist die Zahl der Prozessoren noch nicht geklärt. Die bisherigen
Werte stehen durchgestrichen da und gelten bis zur Nachmessung nicht.

Dichtes Modell, die Datei, die die App herunterlädt.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden kalt bis zur ersten Antwort (s) ¹</td><td align="right"><s>4,32</s></td><td align="right"><s>8,13</s></td><td align="right"><s>1,88×</s></td></tr>
<tr><td align="left">Laden warm bis zur ersten Antwort (s) ¹</td><td align="right"><s>3,53</s></td><td align="right"><s>6,33</s></td><td align="right"><s>1,79×</s></td></tr>
<tr><td align="left">Prefill 2K (Tok/s) ²</td><td align="right"><s>3 965,6</s></td><td align="right"><s>3 773,4</s></td><td align="right"><s>1,05×</s></td></tr>
<tr><td align="left">Prefill 16K (Tok/s) ²</td><td align="right"><s>3 525,3</s></td><td align="right"><s>3 308,8</s></td><td align="right"><s>1,07×</s></td></tr>
<tr><td align="left">Prefill 128K (Tok/s) ¹</td><td align="right"><s>2 300,1</s></td><td align="right"><s>2 044,9</s></td><td align="right"><s>1,12×</s></td></tr>
<tr><td align="left">Gleicher Anfang nochmals: Zeit bis zum ersten Token (ms) ¹</td><td align="right"><s>47,4</s></td><td align="right"><s>696,3</s></td><td align="right"><s>14,69×</s></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s) ²</td><td align="right"><s>203,1</s></td><td align="right"><s>158,2</s></td><td align="right"><s>1,28×</s></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 Tokens (s) ²</td><td align="right"><s>2,42</s></td><td align="right"><s>3,3</s></td><td align="right"><s>1,36×</s></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ³</td><td align="right"><s>755,4</s></td><td align="right"><s>664,6</s></td><td align="right"><s>1,14×</s></td></tr>
<tr><td align="left">16 Agents gleichzeitig (Tok/s) ¹</td><td align="right"><s>757,6</s></td><td align="right"><s>737,4</s></td><td align="right"><s>1,03×</s></td></tr>
<tr><td align="left">32 Agents gleichzeitig (Tok/s) ¹</td><td align="right"><s>1 107,3</s></td><td align="right"><s>860,0</s></td><td align="right"><s>1,29×</s></td></tr>
<tr><td align="left">Agents mit je 8K auf der Karte (Agents) ⁴ <i>(vorläufig)</i></td><td align="right"><s>20</s></td><td align="right"><s>20</s></td><td align="right"><s>1,00×</s></td></tr>
<tr><td align="left">Grösster Kontext für 1 Agent auf der Karte (Tokens) ⁵ <i>(vorläufig)</i></td><td align="right"><s>131 072</s></td><td align="right"><s>131 072</s></td><td align="right"><s>1,00×</s></td></tr>
</tbody>
</table>

¹ Gemessen am 12.12.2026 mit der App-Datei, llama.cpp mit derselben Datei, gültig. Laden nachgemessen am 12.12.2026; bei «Laden warm» brauchte ein neuerer Stand 4,28 statt 7,36 s. Gleicher Anfang nochmals: Median aus 6 Läufen. 16 und 32 Agents: Delta ohne Entwurf.

² Delta-Server vom 14.12.2026, RTX 5090 mit 400 W, abwechselnd gemessen am 14.12.2026, Median aus 3 Läufen, gültig. Prefill 16K: Zeit bis zum ersten Token 4 663 gegen 4 963 ms. Schreiben, 1 Agent: beide mit MTP-Entwurf, Mittel über 4 Textarten. Fertige Antwort: beide mit Entwurf.

³ Delta-Server vom 13.12.2026, abwechselnd gemessen am 13.12.2026, Median aus 3 Läufen, gültig.

⁴ Agents mit je 8K (7680 + 512), alle voll gleichzeitig, ehrlich gemessen am 13.12.2026. Delta (13.12.2026; K/V int8 bei mehreren Agents, Genauigkeitsprüfung bestanden): 20 Agents. llama.cpp: 20 (21 nur, wenn Windows Grafikspeicher in den Arbeitsspeicher auslagert). Gleichauf.

⁵ 1 Agent, Kontext gefüllt, nach der Definition der Tafel (Schreiben höchstens 25 % langsamer). Delta (13.12.2026): K/V int8 131 072, f16 114 688; 147K/196K/262K mit int8 passen auf die Karte, schreiben aber nur 31/27/24,6 Tok/s (von 129,6) und zählen darum nicht. llama.cpp: 131 072 passen, 196 608 nicht.

### 1.4 Gemma 4 31B – RTX 5090

Seit 0.1.0-beta.10 rechnet die App Gemma 4 über Delta; Gemma 4 versteht Bilder jetzt auch in Delta (12B, 26B-A4B, 31B). Die Tabelle vergleicht Deltas
eigenen Server mit llama.cpp und derselben Datei.

**Nachgemessen am 19.12.2026** mit dem Server von 0.1.0-beta.9, nach der Korrektur des Messwerkzeugs vom 18.12.2026
(llama.cpp läuft jetzt auf 16 statt 4 Kernen). Die beiden Zeilen zur Genauigkeit sind unverändert; sie hängen nicht
von der Zahl der Kerne ab.

**Durchgestrichen:** Diese drei Zeilen sind mit dem Server von 0.1.0-beta.9 gemessen. llama.cpp schlug mit Entwurf
höchstens 3 Tokens auf einmal vor. In einer ersten Messung auf einer RTX PRO 6000 schrieb es mit 7 Tokens je Vorschlag
schneller als mit 3, auf der RTX 5090 haben wir das noch nicht gemessen. Die Vergleiche beim Schreiben, bei der fertigen
Antwort und mit 8 Agents gelten darum nicht. Wir messen sie neu. Laden, Prefill und Genauigkeit sind davon nicht
betroffen.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden kalt bis zur ersten Antwort (s) ¹ <i>(vorläufig)</i></td><td align="right">9,44</td><td align="right">10,44</td><td align="right">⚪ gleichauf <s>1,11×</s></td></tr>
<tr><td align="left">Prefill 2K (Tok/s) ²</td><td align="right"><b>2 953,3</b></td><td align="right">2 505,9</td><td align="right">🟢 <b>1,18×</b></td></tr>
<tr><td align="left">Prefill 8K (Tok/s) ²</td><td align="right"><b>2 771,2</b></td><td align="right">2 599,9</td><td align="right">🟢 <b>1,07×</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s) ²</td><td align="right"><b>2 614,8</b></td><td align="right">2 554,5</td><td align="right">⚪ <b>1,02×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s) ²</td><td align="right"><s>157,2</s></td><td align="right"><s>138,5</s></td><td align="right"><s>1,14×</s></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 Tokens (s) ²</td><td align="right"><s>2,89</s></td><td align="right"><s>4,00</s></td><td align="right"><s>1,39×</s></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ³</td><td align="right"><s>377,4</s></td><td align="right"><s>373,8</s></td><td align="right"><s>1,01×</s></td></tr>
<tr><td align="left">Abstand zum Original (KL, Satz 512) ⁴</td><td align="right">0,125 <s>0,1367</s></td><td align="right">0,126 <s>0,1762</s></td><td align="right">⚪ kein belegter Unterschied <s>1,29×</s></td></tr>
<tr><td align="left">Gleiches erstes Wort wie das Original (%) ⁴</td><td align="right">93,7 <s>94,58</s></td><td align="right">93,7 <s>93,28</s></td><td align="right">⚪ gleichauf <s>1,01×</s></td></tr>
</tbody>
</table>

**Schreiben mit 0.1.0-beta.12:** wird gegen llama.cpp mit seinen besten Einstellungen nachgemessen, bis dahin ohne Faktor.

¹ llama.cpp mit Entwurf (MTP); je 4 gültige Kaltstarts (Datei vom Laufwerk gelesen), Server von 0.1.0-beta.9, gemessen am 19.12.2026: 9,44 s [8,90–10,70] gegen 10,44 s [10,35–10,56]; Server bereit nach 8,97 gegen 10,07 s. Vorläufig: Bei zwei der Delta-Starts las gleichzeitig etwas anderes vom selben Laufwerk, darum überlappen die Spannen; die beiden ungestörten Delta-Starts brauchten 8,90 und 9,07 s, die Starts von llama.cpp 10,35–10,56 s. Vorher (12.12.2026, Server bereit) 10,7 gegen 10,7 s (1,00×).

² Server von 0.1.0-beta.9, llama.cpp b13050 auf 16 Kernen, gemessen am 19.12.2026 mit Aufwärmlauf und Wechselfolge, Median aus 3 Läufen, gültig. Schreiben und fertige Antwort: beide mit MTP-Entwurf. Prefill 16K: gleichauf, weil der Vorsprung unter 3 % liegt (die Spannen sind getrennt).

³ Delta mit Entwurf gegen die nach Median bessere der beiden Einstellungen von llama.cpp, hier mit Entwurf (MTP): 373,8 Tok/s [333,4–389,4]; ohne Entwurf 363,0 [357,9–395,0]. Delta 377,4 [375,8–378,9]; sonst wie ². Gleichauf: Die Spannen überlappen. llama.cpp schwankt hier zwischen Läufen um rund ±5 %. Vorher (17.12.2026, llama.cpp auf 4 Kernen) 376,9 gegen 361,2 (1,04×).

⁴ Genauigkeitsprüfung mit kurzen Texten (512 Tokens, Fliesstext), gemessen am 12. und 14.12.2026 auf der RTX 5090, Massstab ist die ungerundete Rechnung derselben Datei. **Berichtigt am 23.12.2026:** Die bisherigen Werte (durchgestrichen) stammten aus den ersten 16 von 128 Texten. Mit allen 128 Texten: Delta 0,125 (95 %: 0,105 bis 0,146), llama.cpp b13050 0,126 (0,104 bis 0,154). Gepaart je Text Delta minus llama.cpp −0,002 (−0,018 bis +0,012), kein Unterschied belegt. Gleiches erstes Wort bei beiden 93,7 %.

### 1.5 Gemma 4 26B-A4B – RTX 5090

Wie in 1.4: Seit 0.1.0-beta.10 rechnet die App Gemma 4 über Delta; Gemma 4 versteht Bilder jetzt auch in Delta (12B, 26B-A4B, 31B).

**Nachgemessen am 19.12.2026** mit dem Server von 0.1.0-beta.9 und llama.cpp auf 16 Kernen (siehe 1.4). Die beiden
Zeilen zur Genauigkeit stammen vom 13.12.2026 und sind weiter vorläufig; sie hängen nicht von der Zahl der Kerne ab.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden kalt bis zur ersten Antwort (s) ¹</td><td align="right"><b>9,19</b></td><td align="right">9,16</td><td align="right">⚪ <b>1,00×</b></td></tr>
<tr><td align="left">Prefill 2K (Tok/s) ²</td><td align="right"><b>16 008,5</b></td><td align="right">11 463,9</td><td align="right">🟢 <b>1,40×</b></td></tr>
<tr><td align="left">Prefill 8K (Tok/s) ²</td><td align="right"><b>14 128,6</b></td><td align="right">12 802,0</td><td align="right">🟢 <b>1,10×</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s) ²</td><td align="right"><b>13 224,1</b></td><td align="right">12 655,9</td><td align="right">🟢 <b>1,04×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s) ²</td><td align="right"><s>383,2</s></td><td align="right"><s>345,0</s></td><td align="right"><s>1,11×</s></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 Tokens (s) ²</td><td align="right"><s>1,526</s></td><td align="right"><s>1,613</s></td><td align="right"><s>1,06×</s></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ³</td><td align="right"><s>759,9</s></td><td align="right"><s>744,7</s></td><td align="right"><s>1,02×</s></td></tr>
<tr><td align="left">Abstand zum Original (KL, Satz 512) ⁴</td><td align="right">0,355 <s>0,3376</s></td><td align="right">0,359 <s>0,3591</s></td><td align="right">⚪ kein belegter Unterschied <s>1,06×</s></td></tr>
<tr><td align="left">Gleiches erstes Wort wie das Original (%) ⁴</td><td align="right">85,01 <s>85,705</s></td><td align="right">85,214</td><td align="right">⚪ kein belegter Unterschied <s>1,01×</s></td></tr>
</tbody>
</table>

**Durchgestrichen:** Diese Zeilen sind mit dem Server von 0.1.0-beta.9 gemessen. llama.cpp schlug mit Entwurf höchstens
3 Tokens auf einmal vor. Mit längeren Entwürfen kann es schneller sein, das haben wir hier nicht gemessen. Die
Vergleiche beim Schreiben und bei der fertigen Antwort gelten darum nicht. Wir messen sie neu. Laden, Prefill und
Genauigkeit sind davon nicht betroffen.
Die Zeile mit 8 Agents gilt für 0.1.0-beta.12 auch darum nicht, weil der schnellere Weg beim 26B-A4B mit mehreren Chats jetzt ab Werk aus ist. Wie schnell es damit ist, haben wir nicht gemessen.

¹ Entwurfskopf mitgeladen (llama.cpp mit MTP), Dateicache vor jedem Lauf geleert und mindestens 80 % vom Laufwerk gelesen. Server von 0.1.0-beta.9, gemessen am 19.12.2026, gültig: 9,19 s [8,95–9,64] (4 Starts) gegen 9,16 s [8,97–10,33] (5 Starts). Gleichauf: Die Spannen überlappen. Vorher (14.12.2026) 8,671 gegen 9,236 s (1,07×).

² Server von 0.1.0-beta.9, llama.cpp b13050 auf 16 Kernen, gemessen am 19.12.2026 mit Aufwärmlauf und Wechselfolge, Median aus 3 Läufen, gültig. Schreiben und fertige Antwort: beide mit MTP-Entwurf.

³ Delta mit Entwurf gegen die nach Median bessere der beiden Einstellungen von llama.cpp, hier ohne Entwurf: 744,7 Tok/s [670,6–759,5]; mit Entwurf 565,0. Delta 759,9 [758,4–761,7]; sonst wie ². Gleichauf: Die Spannen überlappen. Mit 16 Kernen ist llama.cpp hier rund 12 % schneller als mit 4 (744,7 statt 665,0 Tok/s). Vorher (16.12.2026, llama.cpp auf 4 Kernen) 696,1 gegen 665,0 (1,05×). Gemessen auf dem schnelleren Weg von 0.1.0-beta.9, gilt nicht für 0.1.0-beta.12.

⁴ Genauigkeitsprüfung mit 128 Texten gegen llama.cpp mit derselben Datei, mit einem Platz. Massstab ist die ungerundete Rechnung derselben Datei. **Berichtigt am 23.12.2026:** Mit dem Rechenstand von 0.1.0-beta.12 (32 640 Stellen) liegt Delta bei 0,355 (95 %: 0,318 bis 0,394), llama.cpp b13050 bei 0,359 (0,322 bis 0,398). Gepaart je Text Delta minus llama.cpp −0,004 (−0,021 bis +0,013), Delta bei 63 von 128 Texten näher. PPL gegen llama.cpp +1,12 % (−1,1 bis +3,5). Gleiches erstes Wort −0,21 Punkte (−0,65 bis +0,23). Kein Unterschied belegt. Gleiche Texte, gleicher Massstab und derselbe Lauf von llama.cpp wie am 12.12.2026, nur Delta ist neu gerechnet. Die durchgestrichenen Werte stammen von einem Entwicklungsstand vom 12.12.2026; der 16K-Teil folgt.

### 1.6 Vorgabe-Modell der App: Qwen4-35B-A3B Uncensored von huihui-ai, UD-IQ4_XS – RTX 5090

Delta so gestartet, wie die App es startet: 2 Plätze, Kontext 360 448 je Platz, K/V int8, MTP-Entwurf, mit Bildteil.
llama.cpp b13050 ohne Entwurf; mit dem MTP-Kopf der Datei ist es hier nicht gemessen. Dieselbe Datei mit Bildteil,
sonst die Schalter der Tabelle 1.1, 1 Platz mit Kontext 360 448. Server von 0.1.0-beta.8, abwechselnd gemessen am 18.12.2026, RTX 5090 mit 400 W; Median aus 2 Läufen
(Delta) und 3 Läufen (llama.cpp), alle gültig.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp, ohne Entwurf</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden warm bis zur ersten Antwort (s) ¹</td><td align="right"><b>3,76</b></td><td align="right">9,98</td><td align="right">🟢 <b>2,66×</b></td></tr>
<tr><td align="left">Chat, 1 Unterhaltung (Tok/s)</td><td align="right">474,9</td><td align="right"><s>200,6</s></td><td align="right"><s>2,37×</s></td></tr>
</tbody>
</table>

**Durchgestrichen:** Beim Schreiben lief llama.cpp hier ohne Entwurf, Delta mit MTP-Entwurf. Mit Entwurf kann llama.cpp
schneller sein, das haben wir nicht gemessen. Dieser Vergleich gilt darum nicht. Wir messen ihn neu.

¹ Faktor aus den ungerundeten Werten; die gerundeten Werte ergäben 2,65.

### 1.7 Gemma 4 26B-A4B mit Experten im Arbeitsspeicher – RTX A4000

Neu in 0.1.0-beta.10: Passen nicht alle Experten auf die Karte und ist die Verbindung zur Karte langsamer als 5 GB/s,
rechnet Delta die Experten im Arbeitsspeicher auf dem Prozessor (CPU-Weg), statt sie auf die Karte zu kopieren.

Bedingungen: Gemma 4 26B-A4B UD-Q4_K_XL, RTX A4000 (16 GB, PCIe 3.0 x4, gemessen 3,2–3,9 GB/s), Windows, Karte auf
16 GiB bzw. 10 GB begrenzt, 128 Tokens geschrieben nach dem Prompt. Entwicklungsbau des Servers von
0.1.0-beta.10, gemessen am 19.12.2026, Median aus 3 Läufen, gültig; die Antworten mit CPU-Weg sind gleich wie ohne.
llama.cpp b13050 mit derselben Datei (mit Bildteil), ohne Expertencache, `-ngl 999 --n-cpu-moe N` mit dem besten N je Lage (10 bei 16 GiB,
22 bei 10 GB), 16 Kerne.

**Zurückgezogen am 23.12.2026:** alle Vergleiche mit llama.cpp in diesem Abschnitt. llama.cpp lief hier ohne Expertencache und ohne
Entwurf, Delta mit MTP-Entwurf. Der Vergleich ist zurückgezogen und wird neu gemessen. Die Werte von llama.cpp und die Faktoren stehen
durchgestrichen da. Deltas eigene Werte mit einem Chat bleiben.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">16 GiB, 1 Chat: Schreiben nach 1K-Prompt (Tok/s)</td><td align="right">59,5</td><td align="right"><s>49,4</s></td><td align="right"><s>1,20×</s></td></tr>
<tr><td align="left">16 GiB, 1 Chat: Schreiben nach 8K-Prompt (Tok/s)</td><td align="right">71,3</td><td align="right"><s>49,0</s></td><td align="right"><s>1,46×</s></td></tr>
<tr><td align="left">16 GiB, 1 Chat: Schreiben nach 32K-Prompt (Tok/s)</td><td align="right">48,3</td><td align="right"><s>45,6</s></td><td align="right"><s>1,06×</s></td></tr>
<tr><td align="left">16 GiB, 4 Chats gleichzeitig: Schreiben nach 1K-Prompt (Tok/s, Summe) ¹</td><td align="right"><s>56,6</s></td><td align="right"><s>91,3</s></td><td align="right"><s>0,62×</s></td></tr>
<tr><td align="left">16 GiB, 4 Chats gleichzeitig: Schreiben nach 8K-Prompt (Tok/s, Summe) ¹</td><td align="right"><s>42,2</s></td><td align="right"><s>35,6</s></td><td align="right"><s>1,19×</s></td></tr>
<tr><td align="left">10 GB, 1 Chat: Schreiben nach 1K-Prompt (Tok/s) ²</td><td align="right">36,8</td><td align="right"><s>32,4</s></td><td align="right"><s>1,14×</s></td></tr>
<tr><td align="left">10 GB, 1 Chat: Schreiben nach 8K-Prompt (Tok/s)</td><td align="right">42,3</td><td align="right"><s>35,6</s></td><td align="right"><s>1,19×</s></td></tr>
<tr><td align="left">10 GB, 1 Chat: Schreiben nach 32K-Prompt (Tok/s)</td><td align="right">33,8</td><td align="right"><s>31,8</s></td><td align="right"><s>1,06×</s></td></tr>
<tr><td align="left">10 GB, 4 Chats gleichzeitig: Schreiben nach 1K-Prompt (Tok/s, Summe) ¹</td><td align="right"><s>35,4</s></td><td align="right">nicht gemessen</td><td align="right">–</td></tr>
</tbody>
</table>

**Zeilen mit 4 Chats:** Deltas Werte gelten nicht für 0.1.0-beta.12. Der schnellere Weg ist beim 26B-A4B mit mehreren Chats jetzt ab Werk aus, wie schnell es damit ist, haben wir nicht gemessen. Der Vergleich mit llama.cpp ist ohnehin zurückgezogen.

¹ 4 Plätze (`-np 4`), Kontext 9 216, Tokens pro Sekunde aller vier Chats zusammen.

² Spanne Delta 36,5–37,5 Tok/s. <s>Gleichauf: Die Spannen berühren sich (llama.cpp 32,3–36,5 Tok/s).</s>

Spannen der übrigen Zeilen (Delta / llama.cpp, Tok/s; die Werte von llama.cpp gehören zum zurückgezogenen Vergleich): 16 GiB 1 Chat 56,2–66,8 / 48,4–51,7, 61,4–80,9 / 46,4–52,2,
46,0–53,1 / 44,1–45,7; 4 Chats 55,0–59,9 / 86,7–91,8, 40,7–42,2 / 35,2–35,7; 10 GB 37,0–46,9 / 32,7–36,0, 32,8–35,3 /
31,8–32,0.

Im Vergleich mit Delta ohne CPU-Weg (Experten auf die Karte kopiert, dieselben Zeilen in derselben Folge): 45,1, 52,8,
38,8, 27,5, 27,9, 7,2, 8,6, 8,0 und 7,1 Tok/s; der CPU-Weg ist 1,25×, 1,35×, 1,24×, 2,18×, 1,51×, 5,09×, 4,94×, 4,41× und
5,09× so schnell (Median des Verhältnisses je Lauf). Die Werte mit 4 Chats gelten auch hier nicht für 0.1.0-beta.12, ebenso ihre Spannen oben.

Der Prefill ist mit und ohne CPU-Weg gleich (8K-Prompt, 16 GiB: 891 gegen 894 Tok/s<s>; llama.cpp 356</s>). 64K ist nicht
gemessen. Auf einer RTX 5090 (PCIe 5.0 x16) ist der CPU-Weg rund 32 % langsamer als das Kopieren auf die Karte (158
gegen 233 Tok/s); dort bleibt er aus.

### 1.8 Gemma 4 26B-A4B auf zwei Grafikkarten – RTX 5090 + RTX A4000

Neu in 0.1.0-beta.10, **experimentell und ab Werk aus**, nur Gemma 4 26B-A4B, nur unter
Windows geprüft: Experten, die nicht auf die erste Karte passen, liegen auf einer zweiten Karte. Beide Programme auf
denselben zwei Karten.

Bedingungen: Gemma 4 26B-A4B UD-Q4_K_XL, Kontext 32 768, 128 Tokens geschrieben nach dem Prompt. RTX 5090 bei 400 W als
erste Karte mit einer **künstlichen Reserve**, sodass nach Plan nur rund 10 % der Experten (386 von 3 712) darauf passen (in den Läufen 11,6–12,5 %); RTX
A4000 als zweite Karte, sonst frei. Windows. Entwicklungsbau des Servers von 0.1.0-beta.10, gemessen am 19.12.2026,
Median aus 3 gepaarten Läufen, gültig; gleiche Antworten mit einer und mit zwei Karten. llama.cpp b13050 mit
derselben Datei auf beiden Karten, `-ts 2,3` (besser als `-ts 1,2`: 89,6 und 86,3 Tok/s). Belegter Grafikspeicher auf der
RTX 5090 am Ende jedes Laufs, mit 2,2–2,3 GiB für den Desktop: Delta 10,4–10,6 GiB, llama.cpp 10,1 GiB.

**Durchgestrichen:** Beim Schreiben lief llama.cpp hier ohne Entwurf, Delta mit MTP-Entwurf. Mit Entwurf kann llama.cpp
schneller sein, das haben wir nicht gemessen. Diese Vergleiche gelten darum nicht. Wir messen sie neu. Deltas eigene
Werte bleiben.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp, ohne Entwurf</th><th align="right" width="140">Faktor (llama.cpp ohne Entwurf)</th></tr></thead>
<tbody>
<tr><td align="left">1 Chat: Schreiben nach 1K-Prompt (Tok/s)</td><td align="right">132,4</td><td align="right"><s>93,6</s></td><td align="right"><s>1,41×</s></td></tr>
<tr><td align="left">1 Chat: Schreiben nach 8K-Prompt (Tok/s)</td><td align="right">103,1</td><td align="right"><s>90,7</s></td><td align="right"><s>1,14×</s></td></tr>
</tbody>
</table>

Spannen (Delta / llama.cpp, Tok/s): 102,7–136,8 / 91,3–93,8 und 94,2–109,1 / 87,9–91,1.

Gegen Delta mit einer Karte (gleiche Reserve, Experten auf die Karte kopiert): 105,9 [91,9–111,4] und 93,6 [89,5–96,0]
Tok/s. Die Spannen überlappen; ein Gewinn gegen eine Karte allein ist darum **noch nicht belegt**. Prefill 1K / 8K: Delta
mit zwei Karten 3 375 / 5 627, llama.cpp 2 795 / 4 213 Tok/s.

### 1.9 Gemma 4 E4B und E2B gegen llama.cpp – RTX A4000

Neu in 0.1.0-beta.11: Die beiden kleinen Gemma-4-Modelle rechnen über Delta, ab Werk mit Bildern und mit MTP-Entwurf.

**Durchgestrichen:** Beim Schreiben lief llama.cpp hier ohne Entwurf, Delta mit MTP-Entwurf. Mit Entwurf kann llama.cpp
schneller sein, das haben wir nicht gemessen. Die Vergleiche beim Schreiben und bei der fertigen Antwort gelten darum
nicht. Wir messen sie neu. Prefill und die Zeit bis zum ersten Token nach einem Bild sind davon nicht betroffen.

Bedingungen: Gemma 4 E4B und E2B, je UD-Q4_K_XL von unsloth mit Bildteil `mmproj-F16`; RTX A4000 (16 GB), allein auf
der Karte; Windows; ein Chat, Kontext 8 192, Denken aus, Temperatur 0. Vorabbau des Servers von 0.1.0-beta.11 mit
demselben Servercode wie das ausgelieferte Paket, ab Werk ohne Schalter, **mit MTP-Entwurf** (Vorgabe). llama.cpp b13050,
so gestartet wie in der App, **ohne Entwurf** (`-c 8192 -np 1 --jinja -ngl 999`, mit Bild dazu `--mmproj`). Gemessen am
20.12.2026: jeder Lauf mit frisch gestartetem Server und einer Aufwärmfrage, Delta und llama.cpp abwechselnd, Median aus
3 Läufen. Kurze Frage: 28 Prompt-Tokens; langer Text: 2 842 Prompt-Tokens; je 256 Tokens Antwort. Bilder: PNG 512×288
(klein) und 1280×720 (gross) mit derselben Frage, 128 Tokens Antwort. Andere Karten sind für diese Modelle nicht gemessen.

**Gemma 4 E4B**

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th><th align="right" width="140">mindestens ¹</th></tr></thead>
<tbody>
<tr><td align="left">Schreiben, kurze Frage (Tok/s)</td><td align="right"><s>105,4</s></td><td align="right"><s>83,0</s></td><td align="right"><s>1,27×</s></td><td align="right"><s>1,26×</s></td></tr>
<tr><td align="left">Schreiben nach 2,8K-Text (Tok/s)</td><td align="right"><s>129,7</s></td><td align="right"><s>80,5</s></td><td align="right"><s>1,61×</s></td><td align="right"><s>1,59×</s></td></tr>
<tr><td align="left">Prefill 2,8K-Text (Tok/s)</td><td align="right"><b>5 211</b></td><td align="right">5 026</td><td align="right">⚪ <b>1,04×</b></td><td align="right">1,03×</td></tr>
<tr><td align="left">Fertige Antwort, kurze Frage, 256 Tokens (s)</td><td align="right"><s>2,46</s></td><td align="right"><s>3,21</s></td><td align="right"><s>1,30×</s></td><td align="right"><s>1,29×</s></td></tr>
<tr><td align="left">Fertige Antwort nach 2,8K-Text, 256 Tokens (s)</td><td align="right"><s>2,52</s></td><td align="right"><s>3,73</s></td><td align="right"><s>1,48×</s></td><td align="right"><s>1,48×</s></td></tr>
<tr><td align="left">Kleines Bild: erstes Token (ms)</td><td align="right"><b>90</b></td><td align="right">119</td><td align="right">🟢 <b>1,32×</b></td><td align="right">1,15×</td></tr>
<tr><td align="left">Grosses Bild: erstes Token (ms) ²</td><td align="right"><b>216</b></td><td align="right">208</td><td align="right">🔴 <b>0,96×</b></td><td align="right">0,95×</td></tr>
<tr><td align="left">Schreiben nach kleinem Bild (Tok/s)</td><td align="right"><s>131,9</s></td><td align="right"><s>83,1</s></td><td align="right"><s>1,59×</s></td><td align="right"><s>1,59×</s></td></tr>
<tr><td align="left">Schreiben nach grossem Bild (Tok/s)</td><td align="right"><s>126,4</s></td><td align="right"><s>82,6</s></td><td align="right"><s>1,53×</s></td><td align="right"><s>1,53×</s></td></tr>
</tbody>
</table>

**Gemma 4 E2B**

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th><th align="right" width="140">mindestens ¹</th></tr></thead>
<tbody>
<tr><td align="left">Schreiben, kurze Frage (Tok/s)</td><td align="right"><s>158,3</s></td><td align="right"><s>138,4</s></td><td align="right"><s>1,14×</s></td><td align="right"><s>1,13×</s></td></tr>
<tr><td align="left">Schreiben nach 2,8K-Text (Tok/s)</td><td align="right"><s>203,0</s></td><td align="right"><s>134,8</s></td><td align="right"><s>1,51×</s></td><td align="right"><s>1,48×</s></td></tr>
<tr><td align="left">Prefill 2,8K-Text (Tok/s)</td><td align="right"><b>14 517</b></td><td align="right">12 422</td><td align="right">🟢 <b>1,17×</b></td><td align="right">1,11×</td></tr>
<tr><td align="left">Fertige Antwort, kurze Frage, 256 Tokens (s)</td><td align="right"><s>1,64</s></td><td align="right"><s>1,98</s></td><td align="right"><s>1,21×</s></td><td align="right"><s>1,19×</s></td></tr>
<tr><td align="left">Fertige Antwort nach 2,8K-Text, 256 Tokens (s)</td><td align="right"><s>1,46</s></td><td align="right"><s>2,13</s></td><td align="right"><s>1,46×</s></td><td align="right"><s>1,44×</s></td></tr>
<tr><td align="left">Kleines Bild: erstes Token (ms)</td><td align="right"><b>65</b></td><td align="right">84</td><td align="right">🟢 <b>1,29×</b></td><td align="right">1,06×</td></tr>
<tr><td align="left">Grosses Bild: erstes Token (ms) ²</td><td align="right"><b>163</b></td><td align="right">155</td><td align="right">🔴 <b>0,95×</b></td><td align="right">0,93×</td></tr>
<tr><td align="left">Schreiben nach kleinem Bild (Tok/s)</td><td align="right"><s>191,6</s></td><td align="right"><s>138,7</s></td><td align="right"><s>1,38×</s></td><td align="right"><s>1,34×</s></td></tr>
<tr><td align="left">Schreiben nach grossem Bild (Tok/s)</td><td align="right"><s>168,0</s></td><td align="right"><s>138,0</s></td><td align="right"><s>1,22×</s></td><td align="right"><s>1,20×</s></td></tr>
</tbody>
</table>

Bei Zeiten ist der Faktor llama.cpp ÷ Delta; über 1 ist Delta schneller.

¹ Schlechtester Delta-Lauf gegen besten llama.cpp-Lauf. Prefill E4B: gleichauf, weil der Vorsprung dort unter 3 % liegt.

² Nach einem grossen Bild kommt das erste Wort mit Delta etwas später (8 ms)<s>; geschrieben wird danach schneller</s>.

Spannen (Delta / llama.cpp, in der Reihenfolge der Zeilen): E4B 104,8–106,8 / 82,8–83,2, 129,0–131,5 / 80,3–80,9, 5 169–5 244 / 4 994–5 032, 2,43–2,48 / 3,20–3,21, 2,48–2,52 / 3,72–3,74, 88–103 / 118–125, 214–218 / 207–209, 131,9–132,0 / 83,0–83,1, 126,4–126,4 / 82,6–82,7; E2B 157,4–158,6 / 138,0–139,3, 201,9–203,3 / 134,4–136,3, 14 049–14 620 / 11 973–12 638, 1,63–1,65 / 1,97–1,98, 1,45–1,46 / 2,10–2,13, 64–66 / 70–89, 162–167 / 155–160, 189,5–192,0 / 138,3–141,7, 167,9–168,2 / 137,6–140,5.

### 1.10 Muse Glimmer 1.5 30B – RTX 5090 und RTX A4000

Tabelle 1.10 mit Versionen, Karten und Einstellungen steht in der [Messtafel zu 0.1.0-beta.12](benchmarks/v0.1.0-beta.12/README.de.md),
die Bedingungen je Lauf in [RUNS](benchmarks/v0.1.0-beta.12/RUNS.de.md).

### 1.11 Qwen4-35B-A3B UD-Q4_K_XL – NVIDIA DGX Spark, RTX 5090 und RTX A4000 (Kurzvergleich, llama.cpp `3e9bf4a`)

Tabelle 1.11 mit Versionen, Karten, Einstellungen und Fussnoten steht in der [Messtafel zu 0.1.0-beta.13](benchmarks/v0.1.0-beta.13/README.de.md),
die Bedingungen je Lauf in [RUNS](benchmarks/v0.1.0-beta.13/RUNS.de.md). Sie ist mit einem anderen Vorgehen als Tabelle 1.1 gemessen
(Entwurfskopf geladen, Prompt nicht zwischengespeichert, zwei Läufe je Zelle) und mit einem neueren llama.cpp; ihre Werte sind
nicht mit Tabelle 1.1 vergleichbar. Die RTX A4000 ist mit dem Expertencache von llama.cpp neu gemessen (Fussnote ² bei der Tabelle);
beim Schreiben vergleicht die Tabelle auch mit llama.cpp ohne Cache, das dort schneller ist (Fussnote ⁴).

### 1.12 Qwen4-35B-A3B UD-Q4_K_XL – RTX PRO 6000 und RTX 4070 Ti (Kurzvergleich, llama.cpp `3e9bf4a`)

Tabelle 1.12 steht in derselben [Messtafel zu 0.1.0-beta.13](benchmarks/v0.1.0-beta.13/README.de.md#qwen4-35b-a3b-ud-q4_k_xl-gegen-llamacpp--rtx-pro-6000-und-rtx-4070-ti-ein-chat),
gleich gemessen wie Tabelle 1.11, mit dem Delta-Server vom 30.12.2026 auf zwei Linux-Rechnern. RTX PRO 6000 mit 400 W:
Prefill 2K 1,99×, Prefill 16K 1,81×; Schreiben nach 1K 1,69× und nach 8K 1,17×, vorläufig. Das Schreiben stammt aus einem
Kontrolllauf, in dem beide Programme nach dem Start 60 s warteten: Die Antworten hatten nur 18 Tokens, und im normalen Lauf
streute Deltas Schreibtempo stark (Fussnote ⁵ bei der Tabelle). RTX 4070 Ti (12 GB), llama.cpp mit seinem Expertencache: Prefill 2K
1,25×, Prefill 16K 1,13×; Schreiben nach 1K 1,11× (vorläufig), nach 8K 0,96× (llama.cpp vorn); Delta schrieb dort ohne Entwurf
(Fussnote ⁶).

**Vorbehalt zu 1.11 und 1.12:** llama.cpp lief dort mit `-ub 512`, seiner Vorgabe; auf der RTX 5090 liest es mit
`-ub 2048` rund 45 % schneller. Die Prefill-Faktoren dieser beiden Tabellen sind darum nicht gegen seine beste Einstellung
gemessen. Die Werte der RTX 5090 und den Prefill der RTX PRO 6000 und der DGX Spark ersetzt Tabelle 1.13.

### 1.13 Qwen4-35B-A3B und Muse Glimmer 1.5 30B – RTX 5090 (600 W), RTX PRO 6000, NVIDIA DGX Spark, Intel Arc Pro B70 (llama.cpp `3e9bf4a`, beste Einstellung)

Tabelle 1.13 steht in der [Messtafel zu 0.1.0-beta.13](benchmarks/v0.1.0-beta.13/README.de.md#nachmessung-mit-der-besten-einstellung-von-llamacpp--rtx-5090-600-w-rtx-pro-6000-nvidia-dgx-spark-intel-arc-pro-b70),
die Bedingungen je Lauf in [RUNS](benchmarks/v0.1.0-beta.13/RUNS.de.md#nachmessung-mit-der-besten-einstellung-von-llamacpp-30122026).
Bei llama.cpp zählt je Zelle die schnellste gemessene Einstellung (Entwurfslänge 3, 5 oder 7; auf der RTX 5090 dazu `-ub`
512, 1024 oder 2048; auf der B70 SYCL oder Vulkan, auch ohne Entwurf). Code und Fliesstext getrennt, Antworten mindestens
256 Tokens.

## 2 Delta-HydraGen im Vergleich mit Basalt

### Qwen4 mit Bildteil, in Basalts eigenem Format (bf16 mit NVFP4-Experten, K/V int8)

Deltas NVFP4-Linie für die RTX 50 bietet die App noch nicht an ([Bekannte Grenzen](KNOWN_LIMITATIONS.de.md)).

Bedingungen: Basalt Commit 9c51e137 (`v0.6.2-560-g9c51e137`, 4.12.2026, von github.com/jesdga95/basalt, selbst
gebaut unter Windows); Qwen4-35B-A3B als Basalt-Paket aus den bf16-Gewichten mit Basalts eigenen NVFP4-Experten,
K/V int8, MTP-Entwurf nach Vorgabe. Delta: Server von 0.1.0-beta.8 auf derselben Linie mit NVFP4-Experten. RTX 5090
mit Leistungsgrenze 400 W, PCIe Gen5 x16, Treiber 621.40, Windows; beide Programme auf derselben CPU-Hälfte
(16 logische Kerne). Prompts und Ablauf für beide gleich, abwechselnd gemessen am 18.12.2026, Median aus 3 Läufen;
alle 17 Zeilen gültig (je Programm 3 von 3 Läufen). Diese Werte ersetzen die vom 12. und 14.12.2026.

Delta ist in 15 von 17 Zeilen vorn, in zwei gleichauf (Prefill 128K; fertige Antwort 16K, am 19.12.2026 für 0.1.0-beta.10 nachgemessen). In allen Zeilen ausser Prefill 128K und fertiger Antwort 16K überlappen sich die Spannen der drei Läufe beider Programme
nicht.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">Basalt</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden kalt bis zur ersten Antwort (s)</td><td align="right"><b>5,37</b></td><td align="right">8,98</td><td align="right">🟢 <b>1,67×</b></td></tr>
<tr><td align="left">Laden warm bis zur ersten Antwort (s)</td><td align="right"><b>4,57</b></td><td align="right">10,81</td><td align="right">🟢 <b>2,37×</b></td></tr>
<tr><td align="left">Prefill 512 Tokens (Tok/s)</td><td align="right"><b>11 588</b></td><td align="right">3 798</td><td align="right">🟢 <b>3,05×</b></td></tr>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>19 246</b></td><td align="right">12 972</td><td align="right">🟢 <b>1,48×</b></td></tr>
<tr><td align="left">Prefill 8K (Tok/s)</td><td align="right"><b>19 527</b></td><td align="right">17 307</td><td align="right">🟢 <b>1,13×</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><b>18 383</b></td><td align="right">17 349</td><td align="right">🟢 <b>1,06×</b></td></tr>
<tr><td align="left">Prefill 16K: Zeit bis zum ersten Token (ms)</td><td align="right"><b>910</b></td><td align="right">963</td><td align="right">🟢 <b>1,06×</b></td></tr>
<tr><td align="left">Prefill 64K (Tok/s)</td><td align="right"><b>18 079</b></td><td align="right">17 438</td><td align="right">🟢 <b>1,04×</b></td></tr>
<tr><td align="left">Prefill 128K (Tok/s) ¹</td><td align="right"><b>17 373</b></td><td align="right">16 901</td><td align="right">⚪ <b>1,03×</b></td></tr>
<tr><td align="left">Prefill 16K kalt, neuer Text (Tok/s)</td><td align="right"><b>18 493</b></td><td align="right">12 000</td><td align="right">🟢 <b>1,54×</b></td></tr>
<tr><td align="left">Prefill 16K streng kalt, nach Neustart (Tok/s)</td><td align="right"><b>16 132</b></td><td align="right">7 811</td><td align="right">🟢 <b>2,07×</b></td></tr>
<tr><td align="left">16K streng kalt: Start bis Antwort (s)</td><td align="right"><b>6,94</b></td><td align="right">16,20</td><td align="right">🟢 <b>2,33×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s)</td><td align="right"><b>540,3</b></td><td align="right">521,3</td><td align="right">🟢 <b>1,04×</b></td></tr>
<tr><td align="left">Fertige Antwort 16K → 1 024 Tokens (s) ²</td><td align="right"><b>2,064</b></td><td align="right">2,065</td><td align="right">⚪ <b>1,00×</b></td></tr>
<tr><td align="left">8 Agents gleichzeitig, mit Entwurf (Tok/s)</td><td align="right"><b>1 373</b></td><td align="right">1 037</td><td align="right">🟢 <b>1,32×</b></td></tr>
<tr><td align="left">16 Agents gleichzeitig, mit Entwurf (Tok/s)</td><td align="right"><b>1 711</b></td><td align="right">1 312</td><td align="right">🟢 <b>1,30×</b></td></tr>
<tr><td align="left">32 Agents gleichzeitig (Tok/s)</td><td align="right"><b>1 877</b></td><td align="right">1 532</td><td align="right">🟢 <b>1,23×</b></td></tr>
</tbody>
</table>

¹ Gleichauf: Die Spannen der drei Läufe überlappen (Delta 16 762–17 393, Basalt 16 408–16 969 Tok/s), ein Unterschied ist also nicht belegt. Für beide Programme waren 2 560 MiB der Karte fremd belegt.

² Gleichauf: 2,064 gegen 2,065 s (Faktor 1,00×); die Spannen der drei Läufe überlappen (Delta 2,042–2,077, Basalt 2,063–2,069 s). Am 19.12.2026 mit einem Entwicklungsbau des Servers von 0.1.0-beta.10 nachgemessen, gleiches Verfahren; am 18.12.2026 mit dem Server von 0.1.0-beta.8 lag Basalt vorn (2,06 gegen 2,14 s, 0,96×).

## 3 Neu und Stärken

Eigene Messungen, jede mit den Bedingungen in ihrem Text.

### Neu

- **Geprüft gegen die Originalgewichte: beim KL-Abstand kein belegter Unterschied zu llama.cpp.** Neutrale Referenz aus den BF16-Originalgewichten von Qwen4-35B-A3B (128 Textabschnitte × 512 Tokens), Delta im Vorgabe-Weg mit K/V int8 gegen llama.cpp (Version b13050, Vorgabe K/V f16) mit derselben Datei, gemessen am 17.12.2026: KL-Abstand UD-Q4_K_XL 0,0730 gegen 0,0737, huihui UD-IQ4_XS 0,1245 gegen 0,1255, dealignai Q4_K_M 0,1538 gegen 0,1529, Heretic IQ3_XXS 0,4238 gegen 0,4257. Bei drei der vier Dateien kleiner als bei llama.cpp, bei dealignai Q4_K_M um 0,0009 grösser (gepaarte Differenz, 95-%-Bereich −0,0011 bis +0,0029); kein KL-Unterschied geht über die Messstreuung hinaus. Drei der vier Dateien (huihui-ai, dealignai, Heretic) stammen von veränderten Fassungen des Modells; ihr Abstand zum Original enthält auch diese Veränderung, bei beiden Programmen gleich. Top-1-Übereinstimmung mit dem Original: huihui 0,28 Punkte tiefer als llama.cpp (95-%-Bereich −0,55 bis −0,02), dealignai 0,34 Punkte höher (+0,07 bis +0,61), die anderen zwei gleichauf. Im genauen Weg, der nicht ab Werk gilt, liegt Delta mit UD-Q4_K_XL näher am Original als llama.cpp: 0,0711 gegen 0,0737 (gepaarte Differenz −0,0026, 95-%-Bereich −0,0044 bis −0,0008).
- **Vorgabe-Modell ganz auf der Karte: ≈ 450 Tok/s.** Qwen4-35B-A3B Uncensored von huihui-ai in UD-IQ4_XS, das Vorgabe-Modell ab beta.7, auf einer RTX 5090 (400 W) mit Windows-Desktop, gemessen so, wie die App startet (K/V int8, Bildteil an, MTP an): 448 Tok/s bei einem Auftrag, Prefill 8K 11 841 Tok/s, ganz auf der Karte ohne geliehene Experten, startklar nach 4,9 s (erster Start 15,9 s). Mit 2 Plätzen ohne Tempoverlust für eine Unterhaltung (450,1 gegen 447,5 Tok/s). Median aus 3 Läufen, 17.12.2026.
- **Werkzeuge mit dem Vorgabe-Modell: 9 von 9.** huihui UD-IQ4_XS besteht die Werkzeug-Echtprobe (Werkzeugaufruf, Websuche mit Lesen einer Seite, mehrere Aufrufe nacheinander, je dreimal): 9 von 9 über die App auf einer RTX A4000 unter Windows und 9 von 9 auf einer RTX 4070 Ti unter Linux, dort auch drei Aufrufe gleichzeitig in einer Antwort (17.12.2026). In beta.7 sind die Werkzeuge beim ersten Start ab 24 GB aktiv; auf kleineren Karten huihui in der Liste wählen.
- **Vorgabe-Modell auf 12 GB unter Linux: 120,6 Tok/s.** huihui UD-IQ4_XS auf einer RTX 4070 Ti (12 GB, PCIe Gen4 x16) unter Linux mit dem Linux-Server von beta.7: mit MTP 120,6 Tok/s; Grafikspeicher auf 10 240 MiB begrenzt 78,5 Tok/s, auf 8 192 MiB begrenzt 60,6 Tok/s (dort ohne Entwurf). Gemessen am 17.12.2026.

### Stärken

- **Genauer als Basalt im selben Format: 0,76–0,83×.** KL-Abstand zum BF16-Original im Verhältnis zu Basalt, NVFP4-Linie: Prefill 0,76×, Schreiben 0,83× (geprüft gegen Basalts eigene Schranke). Gleiches Format, weniger Abweichung.
- **Schnell startklar: 1,67–2,37×.** Laden bis zur ersten Antwort gegen Basalt im selben Format (NVFP4): kalt 5,37 gegen 8,98 s, warm 4,57 gegen 10,81 s (Median aus 3 Läufen, 18.12.2026). Gegen llama.cpp mit derselben Datei warm 2,51× (Qwen4-35B-A3B UD-Q4_K_XL, 18.12.2026, Tabelle 1.1). Der frühere Wert ist zurückgezogen, beide Programme hatten dort nur 4 oder 12 logische Prozessoren: <s>warm 2,1× (gemessen am 10.12.2026)</s>. Der Bildteil lädt nach «bereit» nebenher: UD ist so schnell bereit wie ohne Bildteil.
- **Entwurf ohne Nebenwirkung: 24 von 24.** Antworten von Qwen4-35B-A3B mit MTP-Entwurf sind bei T 0 identisch mit denen ohne Entwurf (auch mit Bildteil Bit für Bit gleich; wird bei jeder neuen Version geprüft). llama.cpp: 12 von 24.
- **Kalt ist Delta zuhause: 2,07-fach.** Prefill 16K nach Neustart gegen Basalt (16 132 gegen 7 811 Tok/s, Median aus 3 Läufen, 18.12.2026); Delta liest im Prefill nichts mehr von der Platte.
- **Wiederholter Vorspann: 22–55 ms.** Antwort auf einen bekannten 15K-Vorspann statt 1,2 s (Anker im Arbeitsspeicher).
- **Kontext wird nie abgeschnitten: 1M Tokens.** Eine Million Tokens für Qwen4 auf einer einzigen RTX 5090: K/V liegt im RAM, die Karte holt nur die gebrauchten Blöcke (Prefill 280 s).
- **Nicht nur Blackwell: RTX 30, 40, 50.** Basalt läuft nur auf NVIDIA Blackwell. Delta rechnet auch auf RTX 30 und 40, dort mit der genauen UD-Datei; geprüft auf RTX A4000 und RTX 4070 Ti, unter Windows und Linux (Ubuntu).
- **Auch mit wenig RAM: 3 bis 5 % langsamer.** Reicht der RAM nicht für die ganze Nachschlagetabelle von Qwen4-35B-A3B (11,5 GB), liest Delta die Zeilen vorausschauend von der SSD: beim Schreiben 3 bis 5 % langsamer, gleiche Ausgabe (gemessen am 7.12.2026, ein Chat mit Entwurf).
- **Bilder ohne Wartezeit: +0 s.** Der Bildteil (Vision) ist standardmässig an und lädt nach «bereit» nebenher; ein früh gesendetes Bild wartet kurz. UD ist so schnell bereit wie ohne Bildteil (5,63 gegen 5,57 s).
- **Mehrere Agents mit Entwurf: 1,32×.** 8 Agents gleichzeitig auf der NVFP4-Linie gegen Basalt (1 373 gegen 1 037 Tok/s, Median aus 3 Läufen, 18.12.2026); 32 Agents 1,23× (1 877 gegen 1 532 Tok/s).
- **Qwen4 mit nur 10 GB.** Vergleich zurückgezogen. Grund und neue Werte: Tabelle 1.2. <s>Qwen4 mit nur 10 GB: 5,2×. Qwen4-35B-A3B in UD-Q3_K_XL (unsloth) auf einer RTX 4070 Ti, Grafikspeicher exakt auf 10 240 MiB begrenzt (Klasse RTX 3080 10 GB), PCIe Gen4 x16, RAM auf 32 GB begrenzt, Linux: Delta (Stand 15.12.2026) schreibt mit MTP 113,8 Tok/s, llama.cpp (Version b13050) mit derselben Datei 22,0 Tok/s (in seiner besten Einstellung). Ohne Entwurf 83,9 gegen 21,8 Tok/s (3,8×), Prefill 2K 584 gegen 1 352 ms (2,3×). Median aus 3 Läufen, 15.12.2026. Alle Experten passen auf die Karte; die grosse Nachschlagetabelle (11,5 GB) liest Delta bei knappem RAM von der SSD, so reicht wesentlich weniger RAM.</s>
- **Qwen4 auf 12 GB.** Vergleich zurückgezogen. Grund und neue Werte: Tabelle 1.2. <s>Qwen4 auf 12 GB: 5,0×. Qwen4-35B-A3B in UD-Q3_K_XL (unsloth) auf einer RTX 4070 Ti mit 12 GB unter Linux (PCIe Gen4 x16): Delta schreibt mit MTP 119,9 Tok/s, llama.cpp (Version b13050) mit derselben Datei 23,8 Tok/s (in seiner besten Einstellung). Ohne Entwurf 81,1 Tok/s (3,4×), Prefill 2K 873 gegen 1 206 ms (1,38×). Median aus 3 Läufen, 13.12.2026; die Experten, die nicht auf die Karte passen, hält Delta im RAM. Die grosse Nachschlagetabelle (11,5 GB) liest Delta bei knappem RAM von der SSD, so reicht wesentlich weniger RAM.</s>
- **Stark auf kleinen Karten.** Vergleich zurückgezogen (Grund: Tabelle 1.2). <s>Stark auf kleinen Karten: 3,3×. Auf einer RTX 4070 Ti (12 GB, Linux) schreibt Delta mit derselben UD-Datei 3,3× so schnell wie llama.cpp (98 gegen 30 Tok/s), die fertige Antwort 2K→512 kommt nach 5,8 statt 22,6 s, Prefill 1,9–2,2×. Erste Antwort nach dem Start: warm 2,9 statt 4,9 s, kalt 5,1 statt 11,1 s.</s>
- **Genauere Quantisierung auf 12 GB.** Vergleich zurückgezogen. Grund und neue Werte: Tabelle 1.2. <s>Genauere Quantisierung auf 12 GB: 3,0×. Qwen4-35B-A3B in UD-Q4_K_XL (unsloth) auf einer RTX 4070 Ti mit 12 GB unter Linux (PCIe Gen4 x16, RAM auf 32 GB begrenzt): Delta (13.12.2026) schreibt mit MTP 104,5 Tok/s, llama.cpp (Version b13050) mit derselben Datei 35,4 Tok/s (in seiner besten Einstellung). Ohne Entwurf 78,6 gegen 31,2 Tok/s (2,5×), Prefill 2K 686 gegen 1 337 ms (1,95×). Median aus 3 Läufen, 13.12.2026.</s>
- **8 Agents auf einer 10-GB-Karte.** Vergleich zurückgezogen (Grund: Tabelle 1.2). <s>8 Agents auf einer 10-GB-Karte: 3,2×. Qwen4-35B-A3B in UD-Q3_K_XL (unsloth), RTX 4070 Ti exakt auf 10 240 MiB begrenzt (Klasse RTX 3080 10 GB), PCIe Gen4 x16, RAM auf 32 GB begrenzt, Linux: 8 gleichzeitige Anfragen, Delta (Stand 15.12.2026) 203,0 Tok/s gegen llama.cpp (Version b13050) mit derselben Datei 64,3 Tok/s. Median aus 3 Läufen, 15.12.2026. Auf einer echten 12-GB-Karte am 13.12.2026: 205,7 gegen 68,0 Tok/s (3,0×).</s>
- **Auch mit wenig freiem RAM.** Vergleich zurückgezogen (Grund: Tabelle 1.2). <s>Auch mit wenig freiem RAM: 3,7×. Qwen4-35B-A3B in UD-Q3_K_XL (unsloth), RTX 4070 Ti exakt auf 10 240 MiB begrenzt, Linux, nur 16 GiB RAM frei (begrenzt; Rest belegt, Seitencache kalt, NVMe): Delta (Stand 15.12.2026) schreibt mit MTP 81,5 Tok/s, llama.cpp (Version b13050) mit derselben Datei 22,3 Tok/s. Ohne Entwurf 63,1 gegen 21,6 Tok/s (2,9×), Prefill 2K 754 gegen 1 749 ms (2,3×). Median aus 3 Läufen, 15.12.2026. Am 13.12.2026 bei nur 8 GiB frei (Karte damals nachgebildet): 31,7 gegen 17,6 Tok/s (1,8×).</s>
- **35B-Modell auf einer 8-GB-Karte.** Vergleich zurückgezogen. Grund und neue Werte: Tabelle 1.2. <s>35B-Modell auf einer 8-GB-Karte: 3,8×. Qwen4-35B-A3B in UD-Q3_K_XL (unsloth), RTX 4070 Ti exakt auf 8 192 MiB begrenzt (Klasse RTX 3070 / 4060 Ti 8 GB), PCIe Gen4 x16, RAM auf 32 GB begrenzt, Linux: Delta (Stand 15.12.2026) schreibt mit MTP 77,7 Tok/s, llama.cpp (Version b13050) mit derselben Datei 20,6 Tok/s (in seiner besten Einstellung). Ohne Entwurf 67,2 gegen 19,9 Tok/s (3,4×), Prefill 2K 883 gegen 1 573 ms (1,78×). Median aus 3 Läufen, 15.12.2026. Die App schlägt Qwen4 auf 8 GB noch nicht vor (in Arbeit).</s>
- **32 Agents auf der RTX 5090.** Vergleich zurückgezogen, wird neu gemessen (Tabelle 1.1). <s>32 Agents auf der RTX 5090: 1,78×. Qwen4-35B-A3B in UD-Q4_K_XL: 1 892 Tok/s gegen 1 064 Tok/s mit llama.cpp (b13050) und derselben Datei, gemessen am 18.12.2026 (Tabelle 1.1). Der frühere Wert vom 13.12.2026 ist zurückgezogen, beide Programme hatten dort nur 4 logische Prozessoren: 32 Agents auf der RTX 5090: 1,8×. Qwen4-35B-A3B in UD-Q4_K_XL (unsloth) auf einer RTX 5090 (Windows 11, 400 W): 32 gleichzeitige Anfragen, Delta (13.12.2026) 1 856 Tok/s gegen llama.cpp (Version b13050) mit derselben Datei 1 024 Tok/s (je die schnellere Einstellung, ohne Entwurf). Median aus 3 Runden, 13.12.2026; Wiederholung am selben Tag 1,85×. Vorbehalt: je Runde war bei Delta nur einer von zwei Durchgängen gültig.</s>
- **Auch Qwen3.6-35B auf 8- bis 12-GB-Karten.** Vergleich zurückgezogen (Grund: Tabelle 1.2). Weiterhin gilt: Mit nur 16 GiB freiem RAM ist Delta bei diesem Modell langsamer als llama.cpp. <s>Auch Qwen3.6-35B auf 8- bis 12-GB-Karten: 1,9×. Qwen3.6-35B-A3B in UD-Q4_K_XL (unsloth), RTX 4070 Ti mit 12 GB sowie exakt auf 10 240 und 8 192 MiB begrenzt, PCIe Gen4 x16, RAM auf 32 GB begrenzt, Linux: Delta schreibt ohne Entwurf 76,4 / 70,7 / 59,5 Tok/s, llama.cpp (Version b13050) mit derselben Datei 39,5 / 34,9 / 31,7 Tok/s (in seiner besten Einstellung), also 1,9× / 2,0× / 1,9×. Prefill 2K auf 10 und 8 GB etwa gleichauf (952 gegen 983 ms, 1 044 gegen 1 097 ms). Median aus 3 Läufen; 12 GB am 13.12.2026, 10 und 8 GB am 15.12.2026. Gilt mit 32 GB RAM; mit nur 16 GiB freiem RAM ist Delta bei diesem Modell derzeit langsamer als llama.cpp (in Arbeit).</s>
- **Gemma 4 26B auf echten 8- und 10-GB-Karten.** Vergleich zurückgezogen (Grund: Tabelle 1.2). <s>Gemma 4 26B auf echten 8- und 10-GB-Karten: 1,7×. Gemma 4 26B-A4B in UD-Q4_K_XL (unsloth) auf einer RTX 4070 Ti, Grafikspeicher exakt auf 8 192 bzw. 10 240 MiB begrenzt (wie eine echte 8- bzw. 10-GB-Karte), PCIe Gen4 x16, 16 GiB RAM frei (begrenzt), Linux: Delta (14.12.2026) schreibt 39,6 bzw. 46,4 Tok/s, llama.cpp (Version b13050) mit derselben Datei 22,8 bzw. 31,1 Tok/s, also 1,74× bzw. 1,49×. Prefill 2K 835 gegen 2 728 ms (3,3×) bzw. 797 gegen 1 723 ms (2,2×). Median aus 3 Läufen, gemessen am 14. und 15.12.2026.</s>
- **Qwen4 in Q4 auf einer echten 10-GB-Karte.** Vergleich zurückgezogen (Grund: Tabelle 1.2). <s>Qwen4 in Q4 auf einer echten 10-GB-Karte: 1,8×. Qwen4-35B-A3B in UD-Q4_K_XL (unsloth) auf einer RTX 4070 Ti, Grafikspeicher exakt auf 10 240 MiB begrenzt (wie eine echte RTX 3080 10 GB), PCIe Gen4 x16, 20 GiB RAM frei (begrenzt), Linux: Delta (14.12.2026) schreibt 57,1 Tok/s, llama.cpp (Version b13050) mit derselben Datei 31,8 Tok/s (1,80×). Prefill 2K 1 335 gegen 1 885 ms (1,41×). Median aus 3 Läufen, gemessen am 15.12.2026.</s>
- **Auch Uncensored-Fassungen mit MTP.** Vergleich zurückgezogen, wird nachgemessen: Beide Programme hatten in den Messungen vom 15.12.2026 nur 12 logische Prozessoren, llama.cpp startete aber 16 Threads. <s>Auch Uncensored-Fassungen mit MTP: 1,5–1,6×. Qwen4-35B-A3B «Uncensored» von dealignai (Q4_K_M, MTP-Kopf aus eigener Datei) läuft über Delta statt über llama.cpp. RTX 5090 (400 W), gleiche Datei, beide mit MTP, gültig gemessen am 15.12.2026: 1 Agent 342,2 gegen 230,7 Tok/s (1,48×), 8 Agents 883,4 gegen 543,3 Tok/s (1,63×). Vorschau auf den nächsten Server (in Arbeit, ebenfalls gültig gemessen): 393,4 gegen 225,2 Tok/s (1,75×) und 1090,1 gegen 540,0 Tok/s (2,02×).</s>

## 4 Absolute Werte der RTX 5090 bei voller Leistung

**Nur Delta-HydraGen, keine Faktoren.** Diese Tabelle zeigt Deltas eigene Werte auf der RTX 5090 ohne
Leistungsgrenze (600 W). llama.cpp und Basalt sind mit 600 W nicht gemessen, darum gibt es hier keine Faktoren gegen
andere Programme; alle Vergleiche stehen in den Abschnitten 1 und 2 (400 W). Zum Vergleich wiederholt die rechte
Spalte Deltas Werte mit 400 W aus Tabelle 1.1.

Server von 0.1.0-beta.8, Qwen4-35B-A3B UD-Q4_K_XL, gemessen am 18.12.2026, RTX 5090 ohne Leistungsgrenze (600 W, vor
und nach der Messung gelesen), PCIe Gen5 x16, Treiber 621.40, Windows, 16 logische CPU-Kerne; gleiche Aufgaben und
Masse wie Tabelle 1.1, Median aus 3 Läufen, alle 19 Zeilen gültig. Kein Belastungstest; danach wurde die Karte
wieder auf 400 W gestellt.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen mit 600 W</th><th align="right" width="140">Delta-HydraGen mit 400 W (Tabelle 1.1)</th><th align="right" width="140">Gewinn</th></tr></thead>
<tbody>
<tr><td align="left">Laden kalt bis zur ersten Antwort (s) ¹</td><td align="right">–</td><td align="right">5,12</td><td align="right">–</td></tr>
<tr><td align="left">Laden warm bis zur ersten Antwort (s) ¹</td><td align="right">–</td><td align="right">3,41</td><td align="right">–</td></tr>
<tr><td align="left">Prefill 512 Tokens (Tok/s)</td><td align="right"><b>12 359</b></td><td align="right">11 793</td><td align="right"><b>+5 %</b></td></tr>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>21 660</b></td><td align="right">19 379</td><td align="right"><b>+12 %</b></td></tr>
<tr><td align="left">Prefill 8K (Tok/s)</td><td align="right"><b>22 084</b></td><td align="right">18 534</td><td align="right"><b>+19 %</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><b>21 348</b></td><td align="right">17 790</td><td align="right"><b>+20 %</b></td></tr>
<tr><td align="left">Prefill 16K: Zeit bis zum ersten Token (ms)</td><td align="right"><b>790</b></td><td align="right">945</td><td align="right"><b>+20 %</b></td></tr>
<tr><td align="left">Prefill 64K (Tok/s)</td><td align="right"><b>19 966</b></td><td align="right">15 729</td><td align="right"><b>+27 %</b></td></tr>
<tr><td align="left">Prefill 128K (Tok/s) ²</td><td align="right"><b>18 709</b></td><td align="right">15 455</td><td align="right"><b>+21 %</b></td></tr>
<tr><td align="left">Prefill 16K kalt, neuer Text (Tok/s)</td><td align="right"><b>21 411</b></td><td align="right">17 732</td><td align="right"><b>+21 %</b></td></tr>
<tr><td align="left">Prefill 16K streng kalt, nach Neustart (Tok/s)</td><td align="right"><b>17 989</b></td><td align="right">15 076</td><td align="right"><b>+19 %</b></td></tr>
<tr><td align="left">16K streng kalt: Start bis Antwort (s)</td><td align="right"><b>6,39</b></td><td align="right">6,60</td><td align="right"><b>+3 %</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s) ³</td><td align="right"><b>485,1</b></td><td align="right">477,7</td><td align="right"><b>+2 %</b></td></tr>
<tr><td align="left">Fertige Antwort 16K → 1 024 Tokens (s)</td><td align="right"><b>2,34</b></td><td align="right">2,54</td><td align="right"><b>+9 %</b></td></tr>
<tr><td align="left">Schreiben nach 64K-Prompt (Tok/s) ³</td><td align="right"><b>465,6</b></td><td align="right">458,0</td><td align="right"><b>+2 %</b></td></tr>
<tr><td align="left">Fertige Antwort 64K → 512 Tokens (s)</td><td align="right"><b>4,38</b></td><td align="right">5,18</td><td align="right"><b>+18 %</b></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ³</td><td align="right"><b>1 350</b></td><td align="right">1 321</td><td align="right"><b>+2 %</b></td></tr>
<tr><td align="left">16 Agents gleichzeitig (Tok/s)</td><td align="right"><b>1 887</b></td><td align="right">1 706</td><td align="right"><b>+11 %</b></td></tr>
<tr><td align="left">32 Agents gleichzeitig (Tok/s) ⁴</td><td align="right"><b>2 107</b></td><td align="right">1 892</td><td align="right"><b>+11 %</b></td></tr>
</tbody>
</table>

¹ Laden hängt am Datenträger und am Start, nicht an der Leistung der Karte, und streut zwischen Messfenstern. Darum steht Laden nur mit 400 W da.

² 2 560 MiB der Karte durch Ballast belegt; frei nach dem Start: 1 917 MiB.

³ Mit Entwurf (MTP). Bei 8 Agents hält der Entwurf.

⁴ Alle 32 Anfragen sind gleichzeitig bedient.

Mit voller Leistung gewinnt der Prefill rund 5 bis 27 %, 16 und 32 Agents rund 11 %. Schreiben mit einem Agent und
mit 8 Agents gewinnt nur 1 bis 2 %: Dort begrenzt die Speicherbandbreite, nicht die Rechenleistung.

## Was diese Zahlen nicht sagen

- Die Zahl der Läufe je Zeile steht über ihrer Tabelle oder in ihrer Fussnote; RTX 4070 Ti: Median aus 3 Läufen. Abweichungen von einigen
  Prozent zwischen Läufen und zwischen Messblöcken sind normal.
- Andere Karten, Treiber, Leistungsgrenzen und Modelle können anders ausfallen.

## Eigene Messungen vergleichbar machen

- Unter jeder Antwort im Chat stehen Tokens/s und die Zeit bis zum ersten Token; aufgeklappt alle Messwerte.
- Die Seite «Statistik» zeigt jede Anfrage mit allen Werten, auch Anfragen anderer Programme; Export als CSV.
- Ladezeiten ab dem zweiten Start mit derselben Datei messen: Der allererste Start mit einer neuen Datei dauert länger,
  weil Delta die Datei einmal gegen gekippte Bits prüft.
- Zu jeder Zahl gehören: Karte, Leistungsgrenze, Treiber, System, Modell und Datei, Kontext, Plätze, Version von App
  und Delta-Server-Paket.
