# Messtafel 0.1.0-beta.12 – Muse Glimmer 1.5 30B

[English](README.md)

Frühere Messstände liegen unverändert in `BENCHMARKS.de.md` im Hauptordner, mit eigenem Datum und eigener Version je Tabelle.

| Angabe | RTX 5090 | RTX A4000 (16 GB) |
|---|---|---|
| Messdatum | 23.12.2026 | 23.12.2026 |
| Delta HydraGen | Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket; drei Zeilen zum Lesen von Entwicklungsständen vom 23.12.2026 vor dem Paket ⁷ | Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket |
| llama.cpp | b13050, dieselbe Datei, mit und ohne `ngram-mod` | b13050, dieselbe Datei, mit `ngram-mod` |
| Entwerfer DFlash-2 | Delta Q4_K_M; llama.cpp Q4_K_M, im ersten Vergleich Q8_0 ⁷ | beide Q4_K_M |
| Leistungsgrenze der Karte | 400 W | 140 W |
| Treiber | 621.40 | 621.40 |
| Betriebssystem | Windows, mit Bildschirm an dieser Karte | Windows, ohne Bildschirm |
| Modelldatei | unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, Revision ed6648be | unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, Revision ed6648be |
| Verfahren | [MEASUREMENT_PROTOCOL.de.md](../../MEASUREMENT_PROTOCOL.de.md), Abschnitt 11 | ebenso |
| Bedingungen je Lauf | [RUNS.de.md](RUNS.de.md) | ebenso |
| Rohdaten | [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), je Text, Durchgang und Programm eine Zeile, beide Messungen | [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), je Text und Programm eine Zeile |

## Muse Glimmer 1.5 30B gegen llama.cpp – RTX 5090 und RTX A4000, ein Chat

Neu in 0.1.0-beta.12: Muse Glimmer 1.5 30B läuft auf Deltas eigenem Server. Gemessen mit den Servereinstellungen der App (Delta mit eingeschaltetem N-Gramm-Gedächtnis, sonst ohne Schalter von Hand), aber ohne Zufall (siehe unten) gegen llama.cpp b13050 mit derselben Datei. Beide Seiten mit dem Entwerfer DFlash-2 und mit N-Gramm aus früheren Antworten (llama.cpp `--spec-type draft-dflash2,ngram-mod`). Entwerferdatei: Delta Q4_K_M ab Werk; llama.cpp ebenfalls Q4_K_M; auf der RTX 5090 ist llama.cpp zuerst mit Q8_0 gemessen, und je Zelle zählt der kleinere Vorsprung ⁷. Bei 1K Prompt zählt der schnellere der beiden llama.cpp-Wege, mit und ohne `ngram-mod` ¹. Ein Chat, Temperatur 0, Denken «low», 256 Tokens Antwort, acht Texte je Zelle (Code und Fliesstext getrennt), Prompts mit rund 1 000 und 8 000 Tokens. Jeder Lauf mit frisch gestartetem Server, Delta und llama.cpp abwechselnd.

🟢 Delta vorn (auch die Untergrenze des Vertrauensbereichs liegt über null) · ⚪ gleichauf (kein belegter Unterschied) oder vorläufig · 🔴 llama.cpp vorn.

**Lauf:** die feste Kennung des Laufs, aus dem eine Zeile stammt. Bedingungen, Uhrzeit und Zeilen in den Rohdaten stehen unter dieser Kennung in [RUNS.de.md](RUNS.de.md).

**Vorläufig bei «Schreiben», «Ganze Antwort» und «Erstes sichtbares Zeichen»:** llama.cpp schlug in diesen Läufen je Runde höchstens 7 Tokens vor. Kürzere Vorschläge können schneller sein, das haben wir für Glimmer noch nicht gemessen. Bis dahin steht dort ⚪ statt 🟢. Die Zeilen zum Lesen hängen nicht an der Entwurfslänge.

**RTX 5090 (400 W), UD-Q4_K_XL, mit Bildschirm** – drei Durchgänge mit acht Texten je Zelle

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor ³</th><th align="left" width="110">Lauf</th></tr></thead>
<tbody>
<tr><td align="left">Schreiben nach 1K, Code (Tok/s) <i>(vorläufig)</i></td><td align="right">213,7</td><td align="right">199,9</td><td align="right">⚪ 1,06×</td><td align="left"><a href="RUNS.de.md#r-5090-05">R-5090-05</a></td></tr>
<tr><td align="left">Schreiben nach 1K, Fliesstext (Tok/s) <i>(vorläufig)</i></td><td align="right">132,9</td><td align="right">129,7</td><td align="right">⚪ 1,03×</td><td align="left"><a href="RUNS.de.md#r-5090-06">R-5090-06</a></td></tr>
<tr><td align="left">Schreiben nach 8K, Code (Tok/s) <i>(vorläufig)</i></td><td align="right">200,4</td><td align="right">181,1</td><td align="right">⚪ 1,09×</td><td align="left"><a href="RUNS.de.md#r-5090-07">R-5090-07</a></td></tr>
<tr><td align="left">Schreiben nach 8K, Fliesstext (Tok/s) <i>(vorläufig)</i></td><td align="right">126,7</td><td align="right">120,5</td><td align="right">⚪ 1,05×</td><td align="left"><a href="RUNS.de.md#r-5090-08">R-5090-08</a></td></tr>
<tr><td align="left">Ganze Antwort nach 1K, Code (Tok/s je Wandzeit) ² <i>(vorläufig)</i></td><td align="right">164,2</td><td align="right">153,2</td><td align="right">⚪ 1,07×</td><td align="left"><a href="RUNS.de.md#r-5090-05">R-5090-05</a></td></tr>
<tr><td align="left">Ganze Antwort nach 1K, Fliesstext (Tok/s je Wandzeit) ² <i>(vorläufig)</i></td><td align="right">112,1</td><td align="right">107,7</td><td align="right">⚪ 1,04×</td><td align="left"><a href="RUNS.de.md#r-5090-06">R-5090-06</a></td></tr>
<tr><td align="left">Ganze Antwort nach 8K, Code (Tok/s je Wandzeit) ² <i>(vorläufig)</i></td><td align="right">68,7</td><td align="right">64,2</td><td align="right">⚪ 1,07×</td><td align="left"><a href="RUNS.de.md#r-5090-07">R-5090-07</a></td></tr>
<tr><td align="left">Ganze Antwort nach 8K, Fliesstext (Tok/s je Wandzeit) ² <i>(vorläufig)</i></td><td align="right">57,1</td><td align="right">54,2</td><td align="right">⚪ 1,06×</td><td align="left"><a href="RUNS.de.md#r-5090-08">R-5090-08</a></td></tr>
<tr><td align="left">Lesen 1K, Code (ms)</td><td align="right"><b>327</b></td><td align="right">341</td><td align="right">🟢 <b>1,04×</b></td><td align="left"><a href="RUNS.de.md#r-5090-05">R-5090-05</a></td></tr>
<tr><td align="left">Lesen 1K, Fliesstext (ms) ⁷</td><td align="right"><b>327</b></td><td align="right">342</td><td align="right">🟢 <b>1,04×</b></td><td align="left"><a href="RUNS.de.md#r-5090-02">R-5090-02</a></td></tr>
<tr><td align="left">Lesen 8K, Code (ms) ⁷</td><td align="right"><b>2 403</b></td><td align="right">2 456</td><td align="right">🟢 <b>1,02×</b></td><td align="left"><a href="RUNS.de.md#r-5090-03">R-5090-03</a></td></tr>
<tr><td align="left">Lesen 8K, Fliesstext (ms) ⁷</td><td align="right"><b>2 397</b></td><td align="right">2 461</td><td align="right">🟢 <b>1,03×</b></td><td align="left"><a href="RUNS.de.md#r-5090-04">R-5090-04</a></td></tr>
</tbody>
</table>

**RTX A4000 (16 GB), UD-IQ3_XXS, ohne Bildschirm** – ein Durchgang mit acht Texten je Zelle, Entwicklungsbau von 0.1.0-beta.12 (gleicher Rechenstand wie das Paket)

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor ³</th><th align="left" width="110">Lauf</th></tr></thead>
<tbody>
<tr><td align="left">Schreiben nach 1K, Code (Tok/s) <i>(vorläufig)</i></td><td align="right">56,5</td><td align="right">47,8</td><td align="right">⚪ 1,18×</td><td align="left"><a href="RUNS.de.md#r-a4000-01">R-A4000-01</a></td></tr>
<tr><td align="left">Schreiben nach 1K, Fliesstext (Tok/s) <i>(vorläufig)</i></td><td align="right">38,0</td><td align="right">32,3</td><td align="right">⚪ 1,18×</td><td align="left"><a href="RUNS.de.md#r-a4000-02">R-A4000-02</a></td></tr>
<tr><td align="left">Schreiben nach 8K, Code (Tok/s) ⁴ <i>(vorläufig)</i></td><td align="right">56,8</td><td align="right">50,4</td><td align="right">⚪ 1,12×</td><td align="left"><a href="RUNS.de.md#r-a4000-03">R-A4000-03</a></td></tr>
<tr><td align="left">Schreiben nach 8K, Fliesstext (Tok/s) ⁴ <i>(vorläufig)</i></td><td align="right">36,8</td><td align="right">31,9</td><td align="right">⚪ 1,16×</td><td align="left"><a href="RUNS.de.md#r-a4000-04">R-A4000-04</a></td></tr>
<tr><td align="left">Ganze Antwort nach 1K, Code (Tok/s je Wandzeit) ² <i>(vorläufig)</i></td><td align="right">42,1</td><td align="right">36,7</td><td align="right">⚪ 1,15×</td><td align="left"><a href="RUNS.de.md#r-a4000-01">R-A4000-01</a></td></tr>
<tr><td align="left">Ganze Antwort nach 1K, Fliesstext (Tok/s je Wandzeit) ² <i>(vorläufig)</i></td><td align="right">30,8</td><td align="right">26,7</td><td align="right">⚪ 1,15×</td><td align="left"><a href="RUNS.de.md#r-a4000-02">R-A4000-02</a></td></tr>
<tr><td align="left">Ganze Antwort nach 8K, Code (Tok/s je Wandzeit) ² <i>(vorläufig)</i></td><td align="right">17,3</td><td align="right">15,8</td><td align="right">⚪ 1,09×</td><td align="left"><a href="RUNS.de.md#r-a4000-03">R-A4000-03</a></td></tr>
<tr><td align="left">Ganze Antwort nach 8K, Fliesstext (Tok/s je Wandzeit) ² <i>(vorläufig)</i></td><td align="right">14,9</td><td align="right">13,4</td><td align="right">⚪ 1,12×</td><td align="left"><a href="RUNS.de.md#r-a4000-04">R-A4000-04</a></td></tr>
<tr><td align="left">Lesen 1K, Code (ms) ⁵</td><td align="right"><b>1 501</b></td><td align="right">1 530</td><td align="right">⚪ <b>1,02×</b></td><td align="left"><a href="RUNS.de.md#r-a4000-01">R-A4000-01</a></td></tr>
<tr><td align="left">Lesen 1K, Fliesstext (ms) ⁵</td><td align="right"><b>1 519</b></td><td align="right">1 545</td><td align="right">⚪ <b>1,02×</b></td><td align="left"><a href="RUNS.de.md#r-a4000-02">R-A4000-02</a></td></tr>
<tr><td align="left">Lesen 8K, Code (ms)</td><td align="right"><b>10 134</b></td><td align="right">10 669</td><td align="right">🟢 <b>1,05×</b></td><td align="left"><a href="RUNS.de.md#r-a4000-03">R-A4000-03</a></td></tr>
<tr><td align="left">Lesen 8K, Fliesstext (ms)</td><td align="right"><b>10 111</b></td><td align="right">10 667</td><td align="right">🟢 <b>1,06×</b></td><td align="left"><a href="RUNS.de.md#r-a4000-04">R-A4000-04</a></td></tr>
<tr><td align="left">Erstes sichtbares Zeichen 1K, Code (ms) ⁶ <i>(vorläufig)</i></td><td align="right">1 567</td><td align="right">1 637</td><td align="right">⚪ 1,04×</td><td align="left"><a href="RUNS.de.md#r-a4000-05">R-A4000-05</a></td></tr>
<tr><td align="left">Erstes sichtbares Zeichen 1K, Fliesstext (ms) ⁶ <i>(vorläufig)</i></td><td align="right">1 576</td><td align="right">1 646</td><td align="right">⚪ 1,04×</td><td align="left"><a href="RUNS.de.md#r-a4000-06">R-A4000-06</a></td></tr>
<tr><td align="left">Erstes sichtbares Zeichen 8K, Code (ms) ⁶ <i>(vorläufig)</i></td><td align="right">10 205</td><td align="right">11 013</td><td align="right">⚪ 1,08×</td><td align="left"><a href="RUNS.de.md#r-a4000-07">R-A4000-07</a></td></tr>
<tr><td align="left">Erstes sichtbares Zeichen 8K, Fliesstext (ms) ⁶ <i>(vorläufig)</i></td><td align="right">10 238</td><td align="right">10 989</td><td align="right">⚪ 1,07×</td><td align="left"><a href="RUNS.de.md#r-a4000-08">R-A4000-08</a></td></tr>
</tbody>
</table>

**Im Mittel, nicht bei jedem Text:** Auf der RTX A4000 schreibt Delta bei 8K Code zwei der acht Texte langsamer als llama.cpp (−8,7 und −2,8 %). Auf der RTX 5090 schreibt Delta diese Texte langsamer als llama.cpp: bei 1K Code C2 (−8,0 %) und C5 (−10,1 %), bei 1K Fliesstext T3 (−1,8 %), T5 (−1,5 %) und T7 (−9,9 %), bei 8K Code C2 (−2,7 %) und C8 (−5,8 %), bei 8K Fliesstext T3 (−0,4 %), T5 (−5,0 %) und T6 (−0,1 %).

¹ Bei 1K Prompt ist llama.cpp auf der RTX 5090 auf zwei Wegen gemessen, mit und ohne `ngram-mod`. Beim Schreiben und beim Gesamtoutput zählt je Zelle der schnellere der beiden, beim Lesen der für Delta strengere. Die beiden Wege liegen höchstens 1,8 % auseinander (Lesen 1K Fliesstext, Nachmessung), sonst unter 1 %. Die RTX A4000 ist nur gegen llama.cpp mit `ngram-mod` gemessen (Regel vor dem Lauf).

² Gesamtoutput: Tokens der Antwort geteilt durch die Zeit von der Anfrage bis zum letzten Token, Lesen des Prompts eingeschlossen.

³ Tok/s sind arithmetische, Zeiten geometrische Mittel über acht Texte. Der Faktor ist das geometrische Mittel der Faktoren je Text. Er kann darum in der letzten Stelle vom Quotienten der gezeigten Mittelwerte abweichen. Grün nur, wenn die Untergrenze des 95-%-Bereichs über 1 liegt; der Bereich ist mit der t-Verteilung über die acht Faktoren je Text gerechnet. RTX 5090: drei Durchgänge. Für die gezeigten Werte zählt je Text der Median seiner drei Durchgänge, für den Faktor je Text der Median der Faktoren der drei Durchgänge.

⁴ Bei langen Prompts sichert Delta auf 16-GB-Karten einmal je Antwort den Stand des Chats im Arbeitsspeicher, und zwar nach rund 128 Tokens. Das Schreiben stockt dabei rund 0,2 s, bei llama.cpp 0,07 s. Dafür beginnt eine weitere Frage im selben Chat nach rund 0,4 s statt nach 7 bis 9 s. Kürzere Antworten, Denkteil mitgezählt, stocken nicht, solange nur ein Chat läuft. Die Werte mit 32 Tokens in den Rohdaten sind mit einem Stand gemessen, der schon nach 16 Tokens sicherte. Sie gelten nicht für 0.1.0-beta.12 und werden neu gemessen.

⁵ Gleichauf: Der kleine Vorsprung kommt fast ganz vom ersten Text nach dem Start. Ab dem zweiten Text liegen beide Programme innerhalb von 0,6 %.

⁶ Ein Durchgang mit acht Texten je Zelle. Gemessen beim Programm, das die Anfrage schickt, mit Denktext, in eigenen Starts. Die Differenz zur Lesezeit ist darum nicht die Wartezeit danach. Für die RTX 5090 nicht gemessen.

⁷ RTX 5090, welcher Wert zählt (Regel vor der Nachmessung festgelegt): llama.cpp ist zweimal gemessen, zuerst mit der Entwerferdatei Q8_0 gegen Entwicklungsstände vom 23.12.2026 vor dem Auslieferpaket (Vergleich ab Werk), dann mit Q4_K_M wie Delta gegen den Entwicklungsbau von 0.1.0-beta.12 (Nachmessung). Je Zelle und Kennzahl zählt der kleinere Vorsprung der beiden; die Spalte «Lauf» nennt den Lauf. Schreiben und ganze Antwort stammen überall aus der Nachmessung, Lesen bei 1K Fliesstext und bei 8K aus dem ersten Vergleich (Zeilen mit ⁷).

Teil B «wie in der App» folgt mit den nächsten Messungen.
