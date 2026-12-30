# Messtafel 0.1.0-beta.13 – Qwen4-35B-A3B und Muse Glimmer 1.5 30B

[English](README.md)

Frühere Messstände liegen unverändert in `BENCHMARKS.de.md` im Hauptordner, mit eigenem Datum und eigener Version je Tabelle.

| Angabe | NVIDIA DGX Spark (GB10) | RTX 5090 | RTX A4000 (16 GB) | RTX PRO 6000 | RTX 4070 Ti (12 GB) |
|---|---|---|---|---|---|
| Messdatum | 30.12.2026 | 30.12.2026 | 30.12.2026 | 30.12.2026 | 30.12.2026 |
| Delta-HydraGen | Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben, Entwurf MTP | gleich | Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026; er unterscheidet sich von dem vom 29.12.2026 nur in der Prüfung der FP4-Option), Vorgaben, Entwurf MTP | wie auf der RTX A4000 | wie auf der RTX A4000 |
| llama.cpp | `3e9bf4a` (master vom 29.12.2026), eigener CUDA-Bau, Entwurf MTP (`--spec-type draft-mtp`, seine vorgegebene Entwurfslänge) | gleich | gleich, dazu sein Expertencache (`--moe-cache-fit`) | wie auf der DGX Spark | wie auf der RTX A4000 |
| Modelldateien | unsloth `Qwen4-35B-A3B-UD-Q4_K_XL.gguf` (zweiteilig) und der MTP-Kopf `mtp-Qwen4-35B-A3B-Q8_0.gguf`, dieselben Dateien für beide Programme | gleich | gleich | gleich | gleich |
| Rechner | ASUS Ascent GX10 (Bauart NVIDIA DGX Spark, Chip GB10), 121 GiB Speicher für Prozessor und Grafik gemeinsam, 20 Kerne, Ubuntu 24.04.5 LTS, Treiber 580.196.07 | AMD Ryzen 9 9950X3D2, 192 GB RAM, Windows 11, Treiber 621.40, PCIe Gen5 x16, Anzeige auf dieser Karte | derselbe Rechner wie bei der RTX 5090, PCIe-3.0-x4-Steckplatz, keine Anzeige | AMD Ryzen Threadripper PRO 9965WX (24 Kerne), 246 GiB RAM, Ubuntu 26.04.1 LTS, Treiber 620.73.04, PCIe Gen5 x16, keine Anzeige; eine von zwei RTX PRO 6000 benutzt | AMD Ryzen 9 5900X (12 Kerne), 121 GiB RAM, Ubuntu 26.04.1 LTS, Treiber 620.73.04, PCIe Gen4 x16 |
| Leistungsgrenze der Karte | von uns nicht gesetzt | 400 W | 140 W | 400 W (so auf dem Rechner eingestellt; Vorgabe 600 W) | 285 W (Vorgabe) |
| Prozessoren je Programm | alle 20 Kerne | logische Prozessoren 16 bis 31 | logische Prozessoren 16 bis 31 | alle 48 logischen Prozessoren | alle 24 logischen Prozessoren |
| Vorgehen | [MEASUREMENT_PROTOCOL.de.md](../../MEASUREMENT_PROTOCOL.de.md), Abschnitt 12 | gleich | gleich | gleich | gleich |
| Bedingungen je Lauf | [RUNS.de.md](RUNS.de.md) | gleich | gleich | gleich | gleich |
| Rohdaten | [qwen4-gb10.csv](qwen4-gb10.csv) | [qwen4-rtx-5090.csv](qwen4-rtx-5090.csv) | [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv) | [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv) | [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv) |

## Nachmessung mit der besten Einstellung von llama.cpp – RTX 5090 (600 W), RTX PRO 6000, NVIDIA DGX Spark, Intel Arc Pro B70

Gemessen am 30.12.2026, ein Chat, kein Prompt-Cache, Startwert 42, Temperatur 0,7, top_p 0,8, Denken aus (Glimmer:
`reasoning_effort: low`). Code und Fliesstext getrennt. Bei llama.cpp `3e9bf4a` zählt je Zelle die schnellste gemessene
Einstellung: Entwurfslänge 3, 5 oder 7, auf der RTX 5090 zusätzlich `-ub` 512, 1024 oder 2048, auf der B70 SYCL oder Vulkan
und auch ohne Entwurf. Werte sind Mediane in Tok/s; Faktor > 1 heisst Delta-HydraGen vorn. Prefill 2K und Schreiben
stammen aus derselben Anfrage mit rund 2K Prompt-Tokens und mindestens 256 Antwort-Tokens.

| Karte, Modell | Zelle | Code: Delta-HydraGen / llama.cpp | Fliesstext: Delta-HydraGen / llama.cpp | schnellste Einstellung llama.cpp |
|---|---|---:|---:|---|
| RTX 5090, Qwen4-35B-A3B UD-Q4_K_XL | Prefill 2K | 15 098,5 / 8 153,0 = **1,85×** | 15 420,7 / 8 144,3 = **1,89×** | `-ub 2048` |
| | Prefill 16K | 18 775,8 / 11 035,2 = **1,70×** | 18 919,9 / 10 895,1 = **1,74×** | `-ub 2048` |
| | Schreiben | 402,2 / 253,1 = **1,59×** | 334,2 / 202,3 = **1,65×** | Entwurf 3, `-ub 512` |
| RTX 5090, Muse Glimmer 1.5 30B UD-Q4_K_XL | Prefill 2K | 4 430,0 / 3 936,2 = **1,13×** | 4 412,7 / 3 928,5 = **1,12×** | `-ub 2048` |
| | Prefill 16K | 4 263,0 / 4 156,1 = 1,03× | 4 216,3 / 4 147,3 = 1,02× | `-ub 1024` |
| | Schreiben | 161,6 / 179,5 = 0,90× | 123,3 / 140,6 = 0,88× | Entwurf 7 |
| RTX PRO 6000 (400 W), Qwen4-35B-A3B UD-Q4_K_XL | Prefill 2K | 14 683,1 / 11 506,0 = **1,28×** | 14 895,9 / 11 477,0 = **1,30×** | `-ub 2048` |
| | Prefill 16K | 17 946,2 / 12 224,0 = **1,47×** | 18 039,5 / 12 078,5 = **1,49×** | `-ub 2048` |
| NVIDIA DGX Spark, Qwen4-35B-A3B UD-Q4_K_XL | Prefill 2K | 3 234,8 / 2 250,9 = **1,44×** | 3 276,8 / 2 256,8 = **1,45×** | `-ub 2048` |
| | Prefill 16K | 3 733,5 / 2 371,5 = **1,57×** | 3 762,4 / 2 378,8 = **1,58×** | `-ub 2048` |
| | Schreiben | 100,6 / 77,8 = **1,29×** | 80,5 / 60,1 = **1,34×** | Entwurf 3 |
| Intel Arc Pro B70, Qwen4-35B-A3B UD-IQ3_XXS | Prefill 2K | 5 403,7 / 1 969,0 = **2,74×** | 5 403,7 / 1 990,9 = **2,71×** | SYCL, ohne Entwurf |
| | Prefill 16K | 4 478,8 / 1 645,1 = **2,72×** | 4 467,9 / 1 653,3 = **2,70×** | SYCL, Entwurf 3 |
| | Schreiben, mit DFlash-Entwurf ⁽ᴰ⁾ | 188,7 / 135,6 = **1,39×** | 136,7 / 86,7 = **1,58×** | SYCL, MTP-Entwurf 3 |
| | Schreiben, ohne Entwurf | 115,5 / 135,6 = 0,85× | 115,3 / 86,7 = 1,33× | SYCL, MTP-Entwurf 3 |

- **RTX 5090:** Windows-PC (AMD Ryzen 9 9950X3D2, Windows 11), Leistungsgrenze 600 W, Anzeige an derselben Karte, kein anderer
  Lauf auf dem Rechner. Server 9ba83ccee, je Zelle 8 Texte × 2 Durchgänge. Qwen4 mit MTP Q8_0, Glimmer mit DFlash-2 Q8_0,
  beide Seiten mit demselben Entwurf. K/V: Qwen4 Delta-HydraGen int8, llama.cpp f16; Glimmer beide f16. Glimmer denkt auch
  mit `reasoning_effort: low` kurz; die Tok/s zählen den Denkteil mit. Rohdaten: [qwen4-glimmer-rtx-5090-600w.csv](qwen4-glimmer-rtx-5090-600w.csv).
- **NVIDIA DGX Spark:** ASUS Ascent GX10, Ubuntu 24.04, Treiber 580.196.07, keine einstellbare Leistungsgrenze. Server 9ba83ccee,
  nur Schreiben, Antworten 512 Tokens, je Textart 4 Texte × 2 Durchgänge. Rohdaten: [qwen4-gb10-writing.csv](qwen4-gb10-writing.csv).
- **RTX PRO 6000 und DGX Spark, Prefill:** eigener Lauf, je Zelle 8 Texte × 2 Durchgänge, llama.cpp mit `-ub` 512, 1024 und
  2048. RTX PRO 6000 auf einem Linux-PC (AMD Threadripper PRO 9965WX, Ubuntu 26.04.1), Leistungsgrenze 400 W, Paket für Linux
  x86_64 (922ec491f). DGX Spark auf einer ASUS Ascent GX10, Paket für ARM (22879dde9); auf der DGX Spark lag zeitweise fremde Last auf dem
  Prozessor, und ein Delta-HydraGen-Wert (16K Code, ein Text) hielt 27 s an (Median unberührt). Der CUDA-Server ist in
  922ec491f, 22879dde9 und 9ba83ccee gleich. Delta-HydraGen lief je Rechner zuerst. K/V: Delta-HydraGen int8, llama.cpp f16.
  Rohdaten: [qwen4-prefill-pro6000-gb10.csv](qwen4-prefill-pro6000-gb10.csv).
- **Intel Arc Pro B70:** Linux-PC (AMD Threadripper PRO 9965WX, Ubuntu 26.04.1, Treiber xe), Leistungsgrenze 312 W.
  Server Xe 5a89e4e3f; llama.cpp mit dem MTP-Kopf Q8_0. ⁽ᴰ⁾ Mit DFlash-Entwurf: derselbe Server mit `--entwurf dflash`
  (DFlash-2 Q8_0, Prüfbreite 4), ein eigener Lauf am Nachmittag ([R-B70-02](RUNS.de.md#r-b70-02)); die llama.cpp-Werte
  sind die vom Vormittag. DFlash ist für Qwen4 auf der B70 ab Werk an; die Zeile ohne Entwurf
  steht zum Vergleich da. DFlash bei llama.cpp ist auf der B70 nicht gemessen. Gegen llama.cpp ohne Entwurf
  schreibt Delta-HydraGen ohne Entwurf 1,41× so schnell. SYCL war in jeder Zelle schneller als Vulkan. Je Zelle
  4 Texte × 2 Durchgänge, ein Lauf je Einstellung. K/V: Delta-HydraGen int8, llama.cpp f16. IAIS liest keine GGUF-Dateien
  und fehlt darum. Rohdaten: [qwen4-intel-b70.csv](qwen4-intel-b70.csv).

**Für die beiden folgenden Abschnitte gilt:** llama.cpp lief dort mit `-ub 512`, seiner Vorgabe. Auf der RTX 5090 liest es
mit `-ub 2048` rund 45 % schneller. Die Prefill-Faktoren dort sind darum nicht gegen die beste Einstellung von llama.cpp
gemessen; im README stehen sie ohne Faktor, bis sie nachgemessen sind. Die RTX-5090-Werte dort und der Prefill der RTX PRO 6000 und der DGX Spark sind oben nachgemessen.

## Qwen4-35B-A3B UD-Q4_K_XL gegen llama.cpp – DGX Spark, RTX 5090 und RTX A4000, ein Chat

Neu in 0.1.0-beta.13: ein Kurzvergleich gegen ein aktuelles llama.cpp (`3e9bf4a` statt b13050) auf drei Karten, erstmals auf der NVIDIA DGX Spark. Ein Chat, eine Anfrage nach der anderen, der Prompt nicht aus einem Zwischenspeicher, Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus. Jede Zelle zweimal je Programm; die Tabelle zeigt das Mittel der beiden Läufe. Alle 48 Antworten mit Status 200, nicht leer und von selbst beendet; die verlangte Funktion jeder Antwort wurde mit vier Zahlenpaaren ausgeführt und war in allen 48 richtig.

🟢 Delta in beiden Läufen vorn (der langsamere Delta-Lauf ist schneller als der schnellere llama.cpp-Lauf) · ⚪ gleichauf (kein belegter Unterschied) oder vorläufig · 🔴 llama.cpp in beiden Läufen vorn. Faktor > 1 heisst Delta vorn.

**Lauf:** die feste Kennung des Laufs, aus dem eine Zeile stammt. Bedingungen, Zeit und Zeilen in den Rohdaten stehen unter dieser Kennung in [RUNS.de.md](RUNS.de.md).

**Vorläufig beim Schreiben:** Die Antworten waren kurz (13 bis 18 Tokens; jeder Prompt verlangt eine kleine Funktion), das Schreibtempo beruht also auf sehr wenigen Tokens, und llama.cpp lief mit seiner vorgegebenen Entwurfslänge. Längere Antworten und andere Entwurfslängen von llama.cpp können andere Faktoren ergeben.

**Nicht vergleichbar mit Tabelle 1.1 in `BENCHMARKS.de.md`:** anderes Vorgehen (Entwurfskopf geladen, Prompt nicht zwischengespeichert, ein Prompt je Zelle, zwei Läufe) und ein neueres llama.cpp. Faktoren nur innerhalb dieser Seite vergleichen.

**NVIDIA DGX Spark (GB10), Linux** – zwei Läufe je Zelle, beide Programme allein auf dem Rechner

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th><th align="left" width="110">Lauf</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>3 273</b></td><td align="right">2 105</td><td align="right">🟢 <b>1,56×</b></td><td align="left"><a href="RUNS.de.md#r-gb10-01">R-GB10-01</a></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><b>3 858</b></td><td align="right">2 381</td><td align="right">🟢 <b>1,62×</b></td><td align="left"><a href="RUNS.de.md#r-gb10-02">R-GB10-02</a></td></tr>
<tr><td align="left">Schreiben nach 1K (Tok/s) <i>(vorläufig)</i></td><td align="right">124,2</td><td align="right">95,3</td><td align="right">⚪ 1,30×</td><td align="left"><a href="RUNS.de.md#r-gb10-03">R-GB10-03</a></td></tr>
<tr><td align="left">Schreiben nach 8K (Tok/s) <i>(vorläufig)</i></td><td align="right">89,7</td><td align="right">87,3</td><td align="right">⚪ 1,03×</td><td align="left"><a href="RUNS.de.md#r-gb10-04">R-GB10-04</a></td></tr>
</tbody>
</table>

**RTX 5090 (400 W), Windows, Anzeige auf dieser Karte** – zwei Läufe je Zelle ¹

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th><th align="left" width="110">Lauf</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>12 426</b></td><td align="right">5 698</td><td align="right">🟢 <b>2,18×</b></td><td align="left"><a href="RUNS.de.md#r-5090-13">R-5090-13</a></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><b>16 492</b></td><td align="right">7 717</td><td align="right">🟢 <b>2,14×</b></td><td align="left"><a href="RUNS.de.md#r-5090-14">R-5090-14</a></td></tr>
<tr><td align="left">Schreiben nach 1K (Tok/s) <i>(vorläufig)</i></td><td align="right">487,1</td><td align="right">234,6</td><td align="right">⚪ 2,08×</td><td align="left"><a href="RUNS.de.md#r-5090-15">R-5090-15</a></td></tr>
<tr><td align="left">Schreiben nach 8K (Tok/s) <i>(vorläufig)</i></td><td align="right">382,0</td><td align="right">210,8</td><td align="right">⚪ 1,81×</td><td align="left"><a href="RUNS.de.md#r-5090-16">R-5090-16</a></td></tr>
</tbody>
</table>

¹ Während der Delta-Läufe und des llama.cpp-Laufs auf der RTX 5090 lief gleichzeitig der erste Delta-Lauf auf der RTX A4000 im selben Rechner ([R-A4000-09](RUNS.de.md#r-a4000-09) bis [R-A4000-12](RUNS.de.md#r-a4000-12), nicht mehr in der Tabelle), auf denselben Prozessoren 16 bis 31. Das kann beide Programme auf der RTX 5090 gebremst haben. Die Werte stehen wie gemessen; eine Messung ohne den gleichzeitigen Lauf gibt es noch nicht.

**RTX A4000 (16 GB, 140 W), Windows, keine Anzeige** – zwei Läufe je Zelle, llama.cpp mit seinem Expertencache ²

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th><th align="left" width="110">Lauf</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>483</b></td><td align="right">418</td><td align="right">🟢 <b>1,16×</b></td><td align="left"><a href="RUNS.de.md#r-a4000-21">R-A4000-21</a></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right">1 402</td><td align="right">1 347</td><td align="right">⚪ 1,04×</td><td align="left"><a href="RUNS.de.md#r-a4000-22">R-A4000-22</a></td></tr>
<tr><td align="left">Schreiben nach 1K (Tok/s) <i>(vorläufig)</i> ³</td><td align="right">42,1</td><td align="right">37,2</td><td align="right">⚪ 1,13×</td><td align="left"><a href="RUNS.de.md#r-a4000-23">R-A4000-23</a></td></tr>
<tr><td align="left">Schreiben nach 8K (Tok/s) <i>(vorläufig)</i> ³</td><td align="right">38,3</td><td align="right">40,7</td><td align="right">⚪ 0,94×</td><td align="left"><a href="RUNS.de.md#r-a4000-24">R-A4000-24</a></td></tr>
<tr><td align="left">Schreiben nach 1K, llama.cpp ohne Expertencache (Tok/s) ³ ⁴</td><td align="right">42,1</td><td align="right">62,8</td><td align="right">🔴 0,67×</td><td align="left"><a href="RUNS.de.md#r-a4000-23">R-A4000-23</a> / <a href="RUNS.de.md#r-a4000-11">R-A4000-11</a></td></tr>
<tr><td align="left">Schreiben nach 8K, llama.cpp ohne Expertencache (Tok/s) ³ ⁴</td><td align="right">38,3</td><td align="right">57,6</td><td align="right">🔴 0,66×</td><td align="left"><a href="RUNS.de.md#r-a4000-24">R-A4000-24</a> / <a href="RUNS.de.md#r-a4000-12">R-A4000-12</a></td></tr>
</tbody>
</table>

² **Am 30.12.2026 (04:02 bis 04:06) mit dem Expertencache von llama.cpp neu gemessen.** In den ersten Läufen um 00:07 ([R-A4000-09](RUNS.de.md#r-a4000-09) bis [R-A4000-12](RUNS.de.md#r-a4000-12)) hielt llama.cpp einen Teil der Experten auf dem Prozessor, ohne seinen Expertencache. Auf einer Karte, auf die das Modell nicht passt, ist das nicht sein schnellster Weg, den Prompt zu lesen; diese Läufe stehen nicht mehr in der Tabelle. Jetzt lief llama.cpp mit `--moe-cache-fit`; es hielt damit alle Experten auf dem Prozessor und einen Cache von 7270 MiB auf der Karte (45 % der Experten). Delta lief mit dem Delta-Server vom 30.12.2026; die beiden Programme liefen nacheinander. Die Aufteilung der Cache-Fehlgriffe zwischen Prozessor und Karte (`--moe-cache-cpu-share`) ist bei llama.cpp nicht abgestimmt.

³ **Delta schreibt auf der RTX A4000 ohne Entwurf.** Das Modell passt nicht auf die 16-GB-Karte. Delta hielt 3829 von 10 240 Experten (37 %) auf der Karte und las den Rest mit 1,7 bis 3,1 GB/s aus dem Hauptspeicher (von Delta bei jedem Start gemessen). In dieser Lage schaltet Delta den Entwurf nach eigener Regel ab, weil jede Prüfrunde die Experten aller geprüften Tokens über PCIe holen müsste; es schrieb deshalb ohne Entwurf. llama.cpp schrieb mit Entwurf. **Geprüft am 30.12.2026:** Mit erzwungenem Entwurf (`--mtp-weichen aus`, Läufe [R-A4000-13](RUNS.de.md#r-a4000-13) bis [R-A4000-16](RUNS.de.md#r-a4000-16)) waren die Antworten Zeichen für Zeichen gleich. Gegen die automatische Einstellung desselben Baus ([R-A4000-09](RUNS.de.md#r-a4000-09) bis [R-A4000-12](RUNS.de.md#r-a4000-12)) war Delta damit langsamer (Prefill 2K, Prefill 16K, Schreiben nach 1K, Schreiben nach 8K): 0,89×, 0,77×, 0,93×, 0,66×. Gegen eine Wiederholung der automatischen Einstellung mit Delta allein auf dem Rechner ([R-A4000-17](RUNS.de.md#r-a4000-17) bis [R-A4000-20](RUNS.de.md#r-a4000-20)): 1,04×, 0,71×, 1,16×, 0,77×. Klar langsamer ist es mit den langen Prompts (16K und Schreiben nach 8K); nach den kurzen streuen die Läufe zu stark für eine Aussage. Die automatische Abschaltung bleibt deshalb. Diese Zeilen sind keine Verbesserung.

⁴ **Beim Schreiben ist llama.cpp auf dieser Karte ohne seinen Expertencache schneller:** 62,8 und 57,6 Tok/s statt 37,2 und 40,7 mit ihm (llama.cpp-Zeilen von [R-A4000-11](RUNS.de.md#r-a4000-11) und [R-A4000-12](RUNS.de.md#r-a4000-12), allein auf dem Rechner). Die letzten zwei Zeilen vergleichen Delta mit diesem schnelleren Weg: 0,67× und 0,66×. Eine einzelne Einstellung von llama.cpp, die beim Lesen des Prompts und beim Schreiben schnell ist, ist auf dieser Karte nicht gemessen.

## Qwen4-35B-A3B UD-Q4_K_XL gegen llama.cpp – RTX PRO 6000 und RTX 4070 Ti, ein Chat

Gleich gemessen am 30.12.2026 mit denselben Prompts und dem Delta-Server vom 30.12.2026, auf zwei Linux-Rechnern. Alle 48 Antworten mit Status 200, nicht leer und von selbst beendet; die Funktion war in allen 48 richtig.

Auf der RTX PRO 6000 passt das Modell für beide Programme auf die Karte: Delta hielt alle 10 240 Experten auf der Karte, llama.cpp keine auf dem Prozessor. Jedes Programm lief die vier Zellen zweimal durch: zuerst ein normaler Lauf wie auf den anderen Karten, dann ein Kontrolllauf, in dem beide Programme nach dem Start 60 s bis zur ersten Anfrage warteten. Prefill stammt aus dem normalen Lauf, Schreiben aus dem Kontrolllauf (Fussnote ⁵).

**RTX PRO 6000 (400 W), Linux, keine Anzeige** – zwei Läufe je Zelle

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th><th align="left" width="110">Lauf</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>17 127</b></td><td align="right">8 609</td><td align="right">🟢 <b>1,99×</b></td><td align="left"><a href="RUNS.de.md#r-pro6000-01">R-PRO6000-01</a></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><b>18 501</b></td><td align="right">10 227</td><td align="right">🟢 <b>1,81×</b></td><td align="left"><a href="RUNS.de.md#r-pro6000-02">R-PRO6000-02</a></td></tr>
<tr><td align="left">Schreiben nach 1K (Tok/s) <i>(vorläufig)</i> ⁵</td><td align="right">581,0</td><td align="right">342,8</td><td align="right">⚪ 1,69×</td><td align="left"><a href="RUNS.de.md#r-pro6000-07">R-PRO6000-07</a></td></tr>
<tr><td align="left">Schreiben nach 8K (Tok/s) <i>(vorläufig)</i> ⁵</td><td align="right">425,4</td><td align="right">363,5</td><td align="right">⚪ 1,17×</td><td align="left"><a href="RUNS.de.md#r-pro6000-08">R-PRO6000-08</a></td></tr>
</tbody>
</table>

⁵ **Schreiben auf der RTX PRO 6000 aus dem Kontrolllauf.** Die Antworten hatten 18 Tokens; Delta brauchte dafür auf dieser Karte nur 29–79 ms, eine kurze Pause verändert das Tempo also stark. Im normalen Lauf streute Deltas Schreibtempo stark (nach 1K: 613,7 / 253,8 Tok/s, nach 8K: 227,7 / 430,8 Tok/s; llama.cpp 316,5–366,7), Faktoren 1,27× und 0,90× ([R-PRO6000-03](RUNS.de.md#r-pro6000-03), [R-PRO6000-04](RUNS.de.md#r-pro6000-04)). Im Kontrolllauf schrieb Delta mit 374,8–621,4 Tok/s und llama.cpp wie zuvor mit 317,0–368,5. Die Antworten beider Läufe waren Zeichen für Zeichen gleich. Die Ursache ist nicht gemessen; möglicherweise fiel Arbeit, die Deltas Start im Hintergrund erledigt (die Experten in den Hauptspeicher laden), in die ersten Sekunden des normalen Laufs. Prefill im Kontrolllauf: 1,87× und 1,77× ([R-PRO6000-05](RUNS.de.md#r-pro6000-05), [R-PRO6000-06](RUNS.de.md#r-pro6000-06)).

**RTX 4070 Ti (12 GB, 285 W), Linux** – zwei Läufe je Zelle, llama.cpp mit seinem Expertencache ⁶

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th><th align="left" width="110">Lauf</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>2 122</b></td><td align="right">1 693</td><td align="right">🟢 <b>1,25×</b></td><td align="left"><a href="RUNS.de.md#r-4070ti-13">R-4070TI-13</a></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><b>3 861</b></td><td align="right">3 409</td><td align="right">🟢 <b>1,13×</b></td><td align="left"><a href="RUNS.de.md#r-4070ti-14">R-4070TI-14</a></td></tr>
<tr><td align="left">Schreiben nach 1K (Tok/s) <i>(vorläufig)</i></td><td align="right">84,2</td><td align="right">75,6</td><td align="right">⚪ 1,11×</td><td align="left"><a href="RUNS.de.md#r-4070ti-15">R-4070TI-15</a></td></tr>
<tr><td align="left">Schreiben nach 8K (Tok/s) <i>(vorläufig)</i></td><td align="right">81,0</td><td align="right">84,0</td><td align="right">🔴 0,96×</td><td align="left"><a href="RUNS.de.md#r-4070ti-16">R-4070TI-16</a></td></tr>
</tbody>
</table>

⁶ Das Modell passt nicht auf die 12-GB-Karte. llama.cpp lief mit seinem Expertencache (`--moe-cache-fit`; es hielt damit alle Experten auf dem Prozessor und einen Cache von 3729 MiB auf der Karte, 28 % der Experten, mit 12 Fäden). In einem ersten Lauf desselben Tages ohne den Cache war es in allen vier Zellen langsamer (nicht gezeigt). Die Aufteilung der Cache-Fehlgriffe zwischen Prozessor und Karte (`--moe-cache-cpu-share`) ist nicht abgestimmt. Delta schrieb ohne Entwurf: Mit den Entwurfsköpfen (937 MiB) fehlten in seinem Speicherplan bei einem Kontext von 32 768 Tokens 89 MiB.

## Chats auf der SSD: Platzbedarf mit Checkpointketten

Neu in 0.1.0-beta.13: Ein gespeicherter Stand verweist auf den Stand, den er fortsetzt, und legt nur seine eigenen Seiten
ab. Gemessen ist der Platz auf der SSD für denselben Verlauf, einmal mit Ketten, einmal mit ganzen Ständen ohne Ketten
(wie bis 0.1.0-beta.12). Die Ersparnis gilt für diesen Verlauf; andere Verläufe können mehr oder weniger sparen.

| Modell | Karte | mit Ketten (MiB) | ganze Stände (MiB) | weniger Platz |
|---|---|---:|---:|---:|
| Gemma 4 26B-A4B | RTX 5090 | 4 445 | 5 930 | 25,0 % |
| Gemma 4 26B-A4B | RTX A4000 | 3 607 | 4 957 | 27,2 % |
| Qwen4-35B-A3B | RTX 5090 | 1 308 | 2 199 | 40,5 % |
| Qwen4-35B-A3B | RTX A4000 | 1 403 | 2 424 | 42,1 % |
| Qwen3.5-4B | RTX 5090 und RTX A4000 | 1 361 | 2 615 | 48,0 % |

Verlauf: Kontext 16 384 Tokens; Chat X mit 4 Runden (zuletzt 15 607 Tokens), Chat Y mit 2 Runden, eine Abzweigung ab
Runde 3 von Chat X und ein langer Prompt von rund 13 000 bis 14 000 Tokens mit einer Abzweigung; ab Werk alle 4096 Tokens
ein Stand. Entwicklungsbau des Servers vom 28.12.2026, gemessen am 28.12.2026 auf den Rechnern der RTX 5090 und der
RTX A4000 (siehe oben). Jeder wiederhergestellte Stand wurde in einem eigenen Prozess gegen eine kalte Rechnung geprüft:
Bei Gemma 4 26B-A4B waren alle bitgleich; bei Qwen4-35B-A3B und Qwen3.5-4B war die Kette bitgleich mit dem ganzen Stand
ohne Kette. Die Rohdaten (Prüfausgaben je Lauf) liegen bei uns und sind nicht veröffentlicht.
