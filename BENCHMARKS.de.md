# Delta HydraGen im Vergleich – Messwerte

[English](BENCHMARKS.md) · [Messprotokoll](MEASUREMENT_PROTOCOL.de.md) · [Rohdaten](RAW_DATA.md)

> [!IMPORTANT]
> **Sperrfrist bis 20.12.2026, 12:00 Uhr MEZ (11:00 UTC).** Bitte Tests, Videos und Zahlen (zum Beispiel
> Messwerte) zu Delta HydraGen frühestens dann veröffentlichen.

> **Stand 20.12.2026, für Delta HydraGen 0.1.0-beta.11.** Neu für 0.1.0-beta.11, am 20.12.2026 mit seinem Server
> gemessen: Tabelle 1.9.
>
> **Stand 19.12.2026, für Delta HydraGen 0.1.0-beta.10.** Gemessen ist meist mit dem Server von 0.1.0-beta.8;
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
  ausgelieferten Server:** Delta HydraGen ist in allen 19 Zeilen vorn, von 1,30× (Prefill 512) bis 2,51× (Laden warm).
  Schreiben mit einem Agent: 477,7 statt 246,7 Tok/s (1,94×); 32 Agents gleichzeitig: 1 892 statt 1 064 Tok/s
  (1,78×).
- **Vorgabe-Modell der App (Qwen4-35B-A3B Uncensored von huihui-ai, UD-IQ4_XS) auf der RTX 5090,** so gestartet, wie
  die App es startet, gegen llama.cpp in seiner besten Einstellung: Chat 474,9 statt 200,6 Tok/s (2,37×), Laden warm
  3,76 statt 9,98 s (2,66×).
- **Qwen4-35B-A3B auf der RTX 4070 Ti (12 GB, Linux):** 1,69× bis 3,89×. **Hinten** liegt Delta beim ersten Token,
  wenn direkt nach dem Start ein sehr langer Prompt kommt (13,5 s statt 7,8 s); die fertige Antwort kommt trotzdem
  früher (19,8 s statt 32,9 s).
- **Qwen3.8-27B UD-Q4_K_XL:** in 10 von 13 Zeilen vorn, von 1,05× (Prefill 2K) bis 1,88× (Laden kalt); der gleiche
  Anfang nochmals ist nach 47,4 statt 696,3 ms beantwortet. Gleichauf in den beiden Kontext-Zeilen und mit 16 Agents (1,03×, unter 3 %).
- **Gemma 4 31B:** in 7 von 9 Zeilen vorn, von 1,01× (gleiches erstes Wort) bis 1,39× (fertige Antwort 2K → 512
  Tokens); gleichauf bei Prefill 16K und bei 8 Agents.
- **Gemma 4 26B-A4B:** in 7 von 9 Zeilen vorn, von 1,01× (gleiches erstes Wort) bis 1,40× (Prefill 2K); gleichauf
  beim Laden kalt und bei 8 Agents.
- **Gemma 4:** Die Zeilen zur Geschwindigkeit sind am 19.12.2026 mit llama.cpp auf 16 Kernen nachgemessen (siehe
  1.4 und 1.5).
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
  Datei (Abschnitt 1); Basalt in seinem eigenen Format (Abschnitt 2).
- **Verfahren:** Prompts und Ablauf für beide Programme gleich; ungültige Läufe wurden wiederholt; gewertet sind nur
  gültige Läufe. Folge und Zahl der Läufe stehen über der Tabelle oder in der Fussnote jeder Zeile. Das Verfahren mit
  allen Schaltern, für die Messung vom 18.12.2026 (Tabelle 1.1) und die früheren vom 12. und 14.12.2026:
  [MEASUREMENT_PROTOCOL.de.md](MEASUREMENT_PROTOCOL.de.md).
- **Faktor > 1 heisst Delta vorn** (höher ist besser, z. B. Tokens/s: Delta HydraGen ÷ anderes Programm; tiefer ist
  besser, z. B. Zeiten und KL-Abstand: anderes Programm ÷ Delta HydraGen), auf zwei Stellen gerundet.

## 1 Delta HydraGen im Vergleich mit llama.cpp (dieselbe GGUF-Datei)

llama.cpp Version b13050 mit derselben Datei wie Delta HydraGen.

🟢 Delta vorn · ⚪ gleichauf (kein belegter Unterschied) · 🔴 das andere Programm vorn. Delta-Werte und Faktoren fett.

### 1.1 Qwen4-35B-A3B UD-Q4_K_XL – RTX 5090, Windows

Server von 0.1.0-beta.8, gemessen am 18.12.2026, RTX 5090 mit 400 W, llama.cpp b13050 mit
derselben Datei, dieselbe CPU-Hälfte (16 logische Kerne), Median aus 3 Läufen, abwechselnd gemessen. Alle 19 Zeilen
gültig. Leistungsgrenze vor und nach jedem Lauf gelesen; PCIe Gen5 x16, Treiber 621.40, Windows. Die Werte
ersetzen die vom 12. bis 16.12.2026.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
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
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s) ²</td><td align="right"><b>477,7</b></td><td align="right">246,7</td><td align="right">🟢 <b>1,94×</b></td></tr>
<tr><td align="left">Fertige Antwort 16K → 1 024 Tokens (s)</td><td align="right"><b>2,54</b></td><td align="right">4,94</td><td align="right">🟢 <b>1,94×</b></td></tr>
<tr><td align="left">Schreiben nach 64K-Prompt (Tok/s) ² ³</td><td align="right"><b>458,0</b></td><td align="right">212,5</td><td align="right">🟢 <b>2,15×</b></td></tr>
<tr><td align="left">Fertige Antwort 64K → 512 Tokens (s)</td><td align="right"><b>5,18</b></td><td align="right">8,84</td><td align="right">🟢 <b>1,71×</b></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ²</td><td align="right"><b>1 321</b></td><td align="right">730,6</td><td align="right">🟢 <b>1,81×</b></td></tr>
<tr><td align="left">16 Agents gleichzeitig (Tok/s) ²</td><td align="right"><b>1 706</b></td><td align="right">946,2</td><td align="right">🟢 <b>1,80×</b></td></tr>
<tr><td align="left">32 Agents gleichzeitig (Tok/s) ²</td><td align="right"><b>1 892</b></td><td align="right">1 064</td><td align="right">🟢 <b>1,78×</b></td></tr>
</tbody>
</table>

¹ 2 560 MiB der Karte für beide Programme durch Ballast belegt; frei nach dem Start: Delta 1 884 MiB, llama.cpp 788 MiB. Tempo über die drei Läufe stabil.

² Delta mit Entwurf (MTP); llama.cpp der bessere seiner beiden Arme (mit bzw. ohne Entwurf). Bei 16 und 32 Agents hält Deltas Entwurf, während alle Anfragen gleichzeitig laufen; bei 32 Agents sind alle 32 Anfragen gleichzeitig bedient.

³ Faktor aus den ungerundeten Werten (2,1548); die gerundeten Werte ergäben 2,16.

### 1.2 Qwen4-35B-A3B UD-Q4_K_XL – RTX 4070 Ti (12 GB), Linux

Linux (Ubuntu), AMD Ryzen 9 5900X, 128 GB RAM; Delta-Server vom 12.12.2026 für Linux; gemessen am 12.12.2026, Median aus 3 Läufen, alle
gültig; dieselbe Datei, `-c 20480`, 1 Platz. Delta: `--entwurf mtp --reserve 256`. llama.cpp b13050 mit derselben
Datei: `-ngl 99 -fa on -b 2048 -ub 2048 --spec-type draft-mtp --n-cpu-moe 29` (Experten teils auf der CPU, weil die
Karte zu klein ist). Delta legt die Experten, die nicht auf die Karte passen, in den Arbeitsspeicher.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden kalt bis zur ersten Antwort (s)</td><td align="right"><b>5,1</b></td><td align="right">11,2</td><td align="right">🟢 <b>2,20×</b></td></tr>
<tr><td align="left">Laden warm bis zur ersten Antwort (s)</td><td align="right"><b>2,9</b></td><td align="right">4,9</td><td align="right">🟢 <b>1,69×</b></td></tr>
<tr><td align="left">Prefill 512 (Tok/s)</td><td align="right"><b>1 032</b></td><td align="right">470</td><td align="right">🟢 <b>2,20×</b></td></tr>
<tr><td align="left">Prefill 2K (Tok/s)</td><td align="right"><b>2 638</b></td><td align="right">1 337</td><td align="right">🟢 <b>1,97×</b></td></tr>
<tr><td align="left">Prefill 8K (Tok/s)</td><td align="right"><b>3 423</b></td><td align="right">1 899</td><td align="right">🟢 <b>1,80×</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s)</td><td align="right"><b>3 964</b></td><td align="right">2 035</td><td align="right">🟢 <b>1,95×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent (Tok/s)</td><td align="right"><b>98,4</b></td><td align="right">29,9</td><td align="right">🟢 <b>3,29×</b></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 (s)</td><td align="right"><b>5,81</b></td><td align="right">22,58</td><td align="right">🟢 <b>3,89×</b></td></tr>
<tr><td align="left">Fertige Antwort 16K → 1024 (s)</td><td align="right"><b>14,70</b></td><td align="right">50,02</td><td align="right">🟢 <b>3,40×</b></td></tr>
</tbody>
</table>

**Schnellstart auf der RTX 4070 Ti** (kalt):
- Delta ist nach 3,1 s bereit und antwortet nach 5,1 s (llama.cpp 10,0 / 11,2 s).
- Danach füllt Delta seinen Expertenspeicher im Hintergrund; ohne Last ist er nach ≈ 11 s voll (mit Speichergrenze und
  kalter Datei ≈ 15 s).
- **Hier liegt Delta hinten:** Kommt direkt nach dem Start ein sehr langer Prompt (16 228 Tokens, Speichergrenze
  31 GB), erscheint das erste Token bei Delta nach 13,5 s, bei llama.cpp nach 7,8 s. Die fertige Antwort (512 Tokens)
  hat Delta trotzdem nach 19,8 s, llama.cpp nach 32,9 s (1,66×). Nach 30 s Leerlauf kommt das erste Token bei Delta
  nach 5,0 s (llama.cpp 7,8 s).

**Arbeitsspeicher (RTX 4070 Ti, Speichergrenze je Prozess, kalt):** Schreiben in Tok/s bei 40 / 31 / 28 / 26 / 24 /
22 / 16 GB: 98,3 / 97,4 / 96,6 / 96,5 / 74,7 / 68,0 / 30,5 (llama.cpp ≈ 25–30 in allen Stufen). Volle Geschwindigkeit
ab 26 GB freiem Arbeitsspeicher; darunter langsamer, bei 16 GB noch über llama.cpp.

### 1.3 Qwen3.8-27B UD-Q4_K_XL – RTX 5090

Dichtes Modell, die Datei, die die App herunterlädt.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden kalt bis zur ersten Antwort (s) ¹</td><td align="right"><b>4,32</b></td><td align="right">8,13</td><td align="right">🟢 <b>1,88×</b></td></tr>
<tr><td align="left">Laden warm bis zur ersten Antwort (s) ¹</td><td align="right"><b>3,53</b></td><td align="right">6,33</td><td align="right">🟢 <b>1,79×</b></td></tr>
<tr><td align="left">Prefill 2K (Tok/s) ²</td><td align="right"><b>3 965,6</b></td><td align="right">3 773,4</td><td align="right">🟢 <b>1,05×</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s) ²</td><td align="right"><b>3 525,3</b></td><td align="right">3 308,8</td><td align="right">🟢 <b>1,07×</b></td></tr>
<tr><td align="left">Prefill 128K (Tok/s) ¹</td><td align="right"><b>2 300,1</b></td><td align="right">2 044,9</td><td align="right">🟢 <b>1,12×</b></td></tr>
<tr><td align="left">Gleicher Anfang nochmals: Zeit bis zum ersten Token (ms) ¹</td><td align="right"><b>47,4</b></td><td align="right">696,3</td><td align="right">🟢 <b>14,69×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s) ²</td><td align="right"><b>203,1</b></td><td align="right">158,2</td><td align="right">🟢 <b>1,28×</b></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 Tokens (s) ²</td><td align="right"><b>2,42</b></td><td align="right">3,3</td><td align="right">🟢 <b>1,36×</b></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ³</td><td align="right"><b>755,4</b></td><td align="right">664,6</td><td align="right">🟢 <b>1,14×</b></td></tr>
<tr><td align="left">16 Agents gleichzeitig (Tok/s) ¹</td><td align="right"><b>757,6</b></td><td align="right">737,4</td><td align="right">⚪ <b>1,03×</b></td></tr>
<tr><td align="left">32 Agents gleichzeitig (Tok/s) ¹</td><td align="right"><b>1 107,3</b></td><td align="right">860,0</td><td align="right">🟢 <b>1,29×</b></td></tr>
<tr><td align="left">Agents mit je 8K auf der Karte (Agents) ⁴ <i>(vorläufig)</i></td><td align="right"><b>20</b></td><td align="right">20</td><td align="right">⚪ <b>1,00×</b></td></tr>
<tr><td align="left">Grösster Kontext für 1 Agent auf der Karte (Tokens) ⁵ <i>(vorläufig)</i></td><td align="right"><b>131 072</b></td><td align="right">131 072</td><td align="right">⚪ <b>1,00×</b></td></tr>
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

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden kalt bis zur ersten Antwort (s) ¹ <i>(vorläufig)</i></td><td align="right"><b>9,44</b></td><td align="right">10,44</td><td align="right">🟢 <b>1,11×</b></td></tr>
<tr><td align="left">Prefill 2K (Tok/s) ²</td><td align="right"><b>2 953,3</b></td><td align="right">2 505,9</td><td align="right">🟢 <b>1,18×</b></td></tr>
<tr><td align="left">Prefill 8K (Tok/s) ²</td><td align="right"><b>2 771,2</b></td><td align="right">2 599,9</td><td align="right">🟢 <b>1,07×</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s) ²</td><td align="right"><b>2 614,8</b></td><td align="right">2 554,5</td><td align="right">⚪ <b>1,02×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s) ²</td><td align="right"><b>157,2</b></td><td align="right">138,5</td><td align="right">🟢 <b>1,14×</b></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 Tokens (s) ²</td><td align="right"><b>2,89</b></td><td align="right">4,00</td><td align="right">🟢 <b>1,39×</b></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ³</td><td align="right"><b>377,4</b></td><td align="right">373,8</td><td align="right">⚪ <b>1,01×</b></td></tr>
<tr><td align="left">Abstand zum Original (KL, Satz 512) ⁴</td><td align="right"><b>0,1367</b></td><td align="right">0,1762</td><td align="right">🟢 <b>1,29×</b></td></tr>
<tr><td align="left">Gleiches erstes Wort wie das Original (%) ⁴</td><td align="right"><b>94,58</b></td><td align="right">93,28</td><td align="right">🟢 <b>1,01×</b></td></tr>
</tbody>
</table>

¹ llama.cpp mit Entwurf (MTP); je 4 gültige Kaltstarts (Datei vom Laufwerk gelesen), Server von 0.1.0-beta.9, gemessen am 19.12.2026: 9,44 s [8,90–10,70] gegen 10,44 s [10,35–10,56]; Server bereit nach 8,97 gegen 10,07 s. Vorläufig: Bei zwei der Delta-Starts las gleichzeitig etwas anderes vom selben Laufwerk, darum überlappen die Spannen; die beiden ungestörten Delta-Starts brauchten 8,90 und 9,07 s, die Starts von llama.cpp 10,35–10,56 s. Vorher (12.12.2026, Server bereit) 10,7 gegen 10,7 s (1,00×).

² Server von 0.1.0-beta.9, llama.cpp b13050 auf 16 Kernen, gemessen am 19.12.2026 mit Aufwärmlauf und Wechselfolge, Median aus 3 Läufen, gültig. Schreiben und fertige Antwort: beide mit MTP-Entwurf. Prefill 16K: gleichauf, weil der Vorsprung unter 3 % liegt (die Spannen sind getrennt).

³ Delta mit Entwurf gegen die nach Median bessere der beiden Einstellungen von llama.cpp, hier mit Entwurf (MTP): 373,8 Tok/s [333,4–389,4]; ohne Entwurf 363,0 [357,9–395,0]. Delta 377,4 [375,8–378,9]; sonst wie ². Gleichauf: Die Spannen überlappen. llama.cpp schwankt hier zwischen Läufen um rund ±5 %. Vorher (17.12.2026, llama.cpp auf 4 Kernen) 376,9 gegen 361,2 (1,04×).

⁴ Genauigkeitsprüfung mit kurzen Texten (512 Tokens), gemessen am 12.12.2026; auf dem schnellen Rechenweg bestanden.

### 1.5 Gemma 4 26B-A4B – RTX 5090

Wie in 1.4: Seit 0.1.0-beta.10 rechnet die App Gemma 4 über Delta; Gemma 4 versteht Bilder jetzt auch in Delta (12B, 26B-A4B, 31B).

**Nachgemessen am 19.12.2026** mit dem Server von 0.1.0-beta.9 und llama.cpp auf 16 Kernen (siehe 1.4). Die beiden
Zeilen zur Genauigkeit stammen vom 13.12.2026 und sind weiter vorläufig; sie hängen nicht von der Zahl der Kerne ab.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden kalt bis zur ersten Antwort (s) ¹</td><td align="right"><b>9,19</b></td><td align="right">9,16</td><td align="right">⚪ <b>1,00×</b></td></tr>
<tr><td align="left">Prefill 2K (Tok/s) ²</td><td align="right"><b>16 008,5</b></td><td align="right">11 463,9</td><td align="right">🟢 <b>1,40×</b></td></tr>
<tr><td align="left">Prefill 8K (Tok/s) ²</td><td align="right"><b>14 128,6</b></td><td align="right">12 802,0</td><td align="right">🟢 <b>1,10×</b></td></tr>
<tr><td align="left">Prefill 16K (Tok/s) ²</td><td align="right"><b>13 224,1</b></td><td align="right">12 655,9</td><td align="right">🟢 <b>1,04×</b></td></tr>
<tr><td align="left">Schreiben, 1 Agent, mit Entwurf (Tok/s) ²</td><td align="right"><b>383,2</b></td><td align="right">345,0</td><td align="right">🟢 <b>1,11×</b></td></tr>
<tr><td align="left">Fertige Antwort 2K → 512 Tokens (s) ²</td><td align="right"><b>1,526</b></td><td align="right">1,613</td><td align="right">🟢 <b>1,06×</b></td></tr>
<tr><td align="left">8 Agents gleichzeitig (Tok/s) ³</td><td align="right"><b>759,9</b></td><td align="right">744,7</td><td align="right">⚪ <b>1,02×</b></td></tr>
<tr><td align="left">Abstand zum Original (KL, Satz 512) ⁴ <i>(vorläufig)</i></td><td align="right"><b>0,3376</b></td><td align="right">0,3591</td><td align="right">🟢 <b>1,06×</b></td></tr>
<tr><td align="left">Gleiches erstes Wort wie das Original (%) ⁴ <i>(vorläufig)</i></td><td align="right"><b>85,705</b></td><td align="right">85,214</td><td align="right">🟢 <b>1,01×</b></td></tr>
</tbody>
</table>

¹ Entwurfskopf mitgeladen (llama.cpp mit MTP), Dateicache vor jedem Lauf geleert und mindestens 80 % vom Laufwerk gelesen. Server von 0.1.0-beta.9, gemessen am 19.12.2026, gültig: 9,19 s [8,95–9,64] (4 Starts) gegen 9,16 s [8,97–10,33] (5 Starts). Gleichauf: Die Spannen überlappen. Vorher (14.12.2026) 8,671 gegen 9,236 s (1,07×).

² Server von 0.1.0-beta.9, llama.cpp b13050 auf 16 Kernen, gemessen am 19.12.2026 mit Aufwärmlauf und Wechselfolge, Median aus 3 Läufen, gültig. Schreiben und fertige Antwort: beide mit MTP-Entwurf.

³ Delta mit Entwurf gegen die nach Median bessere der beiden Einstellungen von llama.cpp, hier ohne Entwurf: 744,7 Tok/s [670,6–759,5]; mit Entwurf 565,0. Delta 759,9 [758,4–761,7]; sonst wie ². Gleichauf: Die Spannen überlappen. Mit 16 Kernen ist llama.cpp hier rund 12 % schneller als mit 4 (744,7 statt 665,0 Tok/s). Vorher (16.12.2026, llama.cpp auf 4 Kernen) 696,1 gegen 665,0 (1,05×).

⁴ Schneller Rechenweg, Genauigkeitsprüfung mit 128 Texten gegen llama.cpp mit derselben Datei. Abstand: Delta-Server vom 13.12.2026, 32 640 Stellen, PPL +0,87 % [−0,99; +2,72]; der 16K-Teil folgt. Gleiches erstes Wort: +0,49 Punkte [+0,10; +0,89]; Top-5 +0,34 Punkte.

### 1.6 Vorgabe-Modell der App: Qwen4-35B-A3B Uncensored von huihui-ai, UD-IQ4_XS – RTX 5090

Delta so gestartet, wie die App es startet: 2 Plätze, Kontext 360 448 je Platz, K/V int8, MTP-Entwurf, mit Bildteil.
llama.cpp b13050 in seiner besten Einstellung: dieselbe Datei mit Bildteil, die Schalter der Tabelle 1.1, 1 Platz mit
Kontext 360 448. Server von 0.1.0-beta.8, abwechselnd gemessen am 18.12.2026, RTX 5090 mit 400 W; Median aus 2 Läufen
(Delta) und 3 Läufen (llama.cpp), alle gültig.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp, beste Einstellung</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">Laden warm bis zur ersten Antwort (s) ¹</td><td align="right"><b>3,76</b></td><td align="right">9,98</td><td align="right">🟢 <b>2,66×</b></td></tr>
<tr><td align="left">Chat, 1 Unterhaltung (Tok/s)</td><td align="right"><b>474,9</b></td><td align="right">200,6</td><td align="right">🟢 <b>2,37×</b></td></tr>
</tbody>
</table>

¹ Faktor aus den ungerundeten Werten; die gerundeten Werte ergäben 2,65.

### 1.7 Gemma 4 26B-A4B mit Experten im Arbeitsspeicher – RTX A4000

Neu in 0.1.0-beta.10: Passen nicht alle Experten auf die Karte und ist die Verbindung zur Karte langsamer als 5 GB/s,
rechnet Delta die Experten im Arbeitsspeicher auf dem Prozessor (CPU-Weg), statt sie auf die Karte zu kopieren.

Bedingungen: Gemma 4 26B-A4B UD-Q4_K_XL, RTX A4000 (16 GB, PCIe 3.0 x4, gemessen 3,2–3,9 GB/s), Windows, Karte auf
16 GiB bzw. 10 GB begrenzt, MTP-Entwurf an, 128 Tokens geschrieben nach dem Prompt. Entwicklungsbau des Servers von
0.1.0-beta.10, gemessen am 19.12.2026, Median aus 3 Läufen, gültig; die Antworten mit CPU-Weg sind gleich wie ohne.
llama.cpp b13050 mit derselben Datei (mit Bildteil), `-ngl 999 --n-cpu-moe N` mit dem besten N je Lage (10 bei 16 GiB,
22 bei 10 GB), 16 Kerne.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">16 GiB, 1 Chat: Schreiben nach 1K-Prompt (Tok/s)</td><td align="right"><b>59,5</b></td><td align="right">49,4</td><td align="right">🟢 <b>1,20×</b></td></tr>
<tr><td align="left">16 GiB, 1 Chat: Schreiben nach 8K-Prompt (Tok/s)</td><td align="right"><b>71,3</b></td><td align="right">49,0</td><td align="right">🟢 <b>1,46×</b></td></tr>
<tr><td align="left">16 GiB, 1 Chat: Schreiben nach 32K-Prompt (Tok/s)</td><td align="right"><b>48,3</b></td><td align="right">45,6</td><td align="right">🟢 <b>1,06×</b></td></tr>
<tr><td align="left">16 GiB, 4 Chats gleichzeitig: Schreiben nach 1K-Prompt (Tok/s, Summe) ¹</td><td align="right"><b>56,6</b></td><td align="right">91,3</td><td align="right">🔴 <b>0,62×</b></td></tr>
<tr><td align="left">16 GiB, 4 Chats gleichzeitig: Schreiben nach 8K-Prompt (Tok/s, Summe) ¹</td><td align="right"><b>42,2</b></td><td align="right">35,6</td><td align="right">🟢 <b>1,19×</b></td></tr>
<tr><td align="left">10 GB, 1 Chat: Schreiben nach 1K-Prompt (Tok/s) ²</td><td align="right"><b>36,8</b></td><td align="right">32,4</td><td align="right">⚪ <b>1,14×</b></td></tr>
<tr><td align="left">10 GB, 1 Chat: Schreiben nach 8K-Prompt (Tok/s)</td><td align="right"><b>42,3</b></td><td align="right">35,6</td><td align="right">🟢 <b>1,19×</b></td></tr>
<tr><td align="left">10 GB, 1 Chat: Schreiben nach 32K-Prompt (Tok/s)</td><td align="right"><b>33,8</b></td><td align="right">31,8</td><td align="right">🟢 <b>1,06×</b></td></tr>
<tr><td align="left">10 GB, 4 Chats gleichzeitig: Schreiben nach 1K-Prompt (Tok/s, Summe) ¹</td><td align="right"><b>35,4</b></td><td align="right">nicht gemessen</td><td align="right">–</td></tr>
</tbody>
</table>

¹ 4 Plätze (`-np 4`), Kontext 9 216, Tokens pro Sekunde aller vier Chats zusammen.

² Gleichauf: Die Spannen berühren sich (Delta 36,5–37,5, llama.cpp 32,3–36,5 Tok/s).

Spannen der übrigen Zeilen (Delta / llama.cpp, Tok/s): 16 GiB 1 Chat 56,2–66,8 / 48,4–51,7, 61,4–80,9 / 46,4–52,2,
46,0–53,1 / 44,1–45,7; 4 Chats 55,0–59,9 / 86,7–91,8, 40,7–42,2 / 35,2–35,7; 10 GB 37,0–46,9 / 32,7–36,0, 32,8–35,3 /
31,8–32,0.

Im Vergleich mit Delta ohne CPU-Weg (Experten auf die Karte kopiert, dieselben Zeilen in derselben Folge): 45,1, 52,8,
38,8, 27,5, 27,9, 7,2, 8,6, 8,0 und 7,1 Tok/s; der CPU-Weg ist 1,25×, 1,35×, 1,24×, 2,18×, 1,51×, 5,09×, 4,94×, 4,41× und
5,09× so schnell (Median des Verhältnisses je Lauf).

Der Prefill ist mit und ohne CPU-Weg gleich (8K-Prompt, 16 GiB: 891 gegen 894 Tok/s; llama.cpp 356). 64K ist nicht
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

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th></tr></thead>
<tbody>
<tr><td align="left">1 Chat: Schreiben nach 1K-Prompt (Tok/s)</td><td align="right"><b>132,4</b></td><td align="right">93,6</td><td align="right">🟢 <b>1,41×</b></td></tr>
<tr><td align="left">1 Chat: Schreiben nach 8K-Prompt (Tok/s)</td><td align="right"><b>103,1</b></td><td align="right">90,7</td><td align="right">🟢 <b>1,14×</b></td></tr>
</tbody>
</table>

Spannen (Delta / llama.cpp, Tok/s): 102,7–136,8 / 91,3–93,8 und 94,2–109,1 / 87,9–91,1.

Gegen Delta mit einer Karte (gleiche Reserve, Experten auf die Karte kopiert): 105,9 [91,9–111,4] und 93,6 [89,5–96,0]
Tok/s. Die Spannen überlappen; ein Gewinn gegen eine Karte allein ist darum **noch nicht belegt**. Prefill 1K / 8K: Delta
mit zwei Karten 3 375 / 5 627, llama.cpp 2 795 / 4 213 Tok/s.

### 1.9 Gemma 4 E4B und E2B gegen llama.cpp – RTX A4000

Neu in 0.1.0-beta.11: Die beiden kleinen Gemma-4-Modelle rechnen über Delta, ab Werk mit Bildern und mit MTP-Entwurf.

Bedingungen: Gemma 4 E4B und E2B, je UD-Q4_K_XL von unsloth mit Bildteil `mmproj-F16`; RTX A4000 (16 GB), allein auf
der Karte; Windows; ein Chat, Kontext 8 192, Denken aus, Temperatur 0. Vorabbau des Servers von 0.1.0-beta.11 mit
demselben Servercode wie das ausgelieferte Paket, ab Werk ohne Schalter, **mit MTP-Entwurf** (Vorgabe). llama.cpp b13050,
so gestartet wie in der App, **ohne Entwurf** (`-c 8192 -np 1 --jinja -ngl 999`, mit Bild dazu `--mmproj`). Gemessen am
20.12.2026: jeder Lauf mit frisch gestartetem Server und einer Aufwärmfrage, Delta und llama.cpp abwechselnd, Median aus
3 Läufen. Kurze Frage: 28 Prompt-Tokens; langer Text: 2 842 Prompt-Tokens; je 256 Tokens Antwort. Bilder: PNG 512×288
(klein) und 1280×720 (gross) mit derselben Frage, 128 Tokens Antwort. Andere Karten sind für diese Modelle nicht gemessen.

**Gemma 4 E4B**

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th><th align="right" width="140">mindestens ¹</th></tr></thead>
<tbody>
<tr><td align="left">Schreiben, kurze Frage (Tok/s)</td><td align="right"><b>105,4</b></td><td align="right">83,0</td><td align="right">🟢 <b>1,27×</b></td><td align="right">1,26×</td></tr>
<tr><td align="left">Schreiben nach 2,8K-Text (Tok/s)</td><td align="right"><b>129,7</b></td><td align="right">80,5</td><td align="right">🟢 <b>1,61×</b></td><td align="right">1,59×</td></tr>
<tr><td align="left">Prefill 2,8K-Text (Tok/s)</td><td align="right"><b>5 211</b></td><td align="right">5 026</td><td align="right">⚪ <b>1,04×</b></td><td align="right">1,03×</td></tr>
<tr><td align="left">Fertige Antwort, kurze Frage, 256 Tokens (s)</td><td align="right"><b>2,46</b></td><td align="right">3,21</td><td align="right">🟢 <b>1,30×</b></td><td align="right">1,29×</td></tr>
<tr><td align="left">Fertige Antwort nach 2,8K-Text, 256 Tokens (s)</td><td align="right"><b>2,52</b></td><td align="right">3,73</td><td align="right">🟢 <b>1,48×</b></td><td align="right">1,48×</td></tr>
<tr><td align="left">Kleines Bild: erstes Token (ms)</td><td align="right"><b>90</b></td><td align="right">119</td><td align="right">🟢 <b>1,32×</b></td><td align="right">1,15×</td></tr>
<tr><td align="left">Grosses Bild: erstes Token (ms) ²</td><td align="right"><b>216</b></td><td align="right">208</td><td align="right">🔴 <b>0,96×</b></td><td align="right">0,95×</td></tr>
<tr><td align="left">Schreiben nach kleinem Bild (Tok/s)</td><td align="right"><b>131,9</b></td><td align="right">83,1</td><td align="right">🟢 <b>1,59×</b></td><td align="right">1,59×</td></tr>
<tr><td align="left">Schreiben nach grossem Bild (Tok/s)</td><td align="right"><b>126,4</b></td><td align="right">82,6</td><td align="right">🟢 <b>1,53×</b></td><td align="right">1,53×</td></tr>
</tbody>
</table>

**Gemma 4 E2B**

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Faktor</th><th align="right" width="140">mindestens ¹</th></tr></thead>
<tbody>
<tr><td align="left">Schreiben, kurze Frage (Tok/s)</td><td align="right"><b>158,3</b></td><td align="right">138,4</td><td align="right">🟢 <b>1,14×</b></td><td align="right">1,13×</td></tr>
<tr><td align="left">Schreiben nach 2,8K-Text (Tok/s)</td><td align="right"><b>203,0</b></td><td align="right">134,8</td><td align="right">🟢 <b>1,51×</b></td><td align="right">1,48×</td></tr>
<tr><td align="left">Prefill 2,8K-Text (Tok/s)</td><td align="right"><b>14 517</b></td><td align="right">12 422</td><td align="right">🟢 <b>1,17×</b></td><td align="right">1,11×</td></tr>
<tr><td align="left">Fertige Antwort, kurze Frage, 256 Tokens (s)</td><td align="right"><b>1,64</b></td><td align="right">1,98</td><td align="right">🟢 <b>1,21×</b></td><td align="right">1,19×</td></tr>
<tr><td align="left">Fertige Antwort nach 2,8K-Text, 256 Tokens (s)</td><td align="right"><b>1,46</b></td><td align="right">2,13</td><td align="right">🟢 <b>1,46×</b></td><td align="right">1,44×</td></tr>
<tr><td align="left">Kleines Bild: erstes Token (ms)</td><td align="right"><b>65</b></td><td align="right">84</td><td align="right">🟢 <b>1,29×</b></td><td align="right">1,06×</td></tr>
<tr><td align="left">Grosses Bild: erstes Token (ms) ²</td><td align="right"><b>163</b></td><td align="right">155</td><td align="right">🔴 <b>0,95×</b></td><td align="right">0,93×</td></tr>
<tr><td align="left">Schreiben nach kleinem Bild (Tok/s)</td><td align="right"><b>191,6</b></td><td align="right">138,7</td><td align="right">🟢 <b>1,38×</b></td><td align="right">1,34×</td></tr>
<tr><td align="left">Schreiben nach grossem Bild (Tok/s)</td><td align="right"><b>168,0</b></td><td align="right">138,0</td><td align="right">🟢 <b>1,22×</b></td><td align="right">1,20×</td></tr>
</tbody>
</table>

Bei Zeiten ist der Faktor llama.cpp ÷ Delta; über 1 ist Delta schneller.

¹ Schlechtester Delta-Lauf gegen besten llama.cpp-Lauf. Prefill E4B: gleichauf, weil der Vorsprung dort unter 3 % liegt.

² Nach einem grossen Bild kommt das erste Wort mit Delta etwas später (8 ms); geschrieben wird danach schneller.

Spannen (Delta / llama.cpp, in der Reihenfolge der Zeilen): E4B 104,8–106,8 / 82,8–83,2, 129,0–131,5 / 80,3–80,9, 5 169–5 244 / 4 994–5 032, 2,43–2,48 / 3,20–3,21, 2,48–2,52 / 3,72–3,74, 88–103 / 118–125, 214–218 / 207–209, 131,9–132,0 / 83,0–83,1, 126,4–126,4 / 82,6–82,7; E2B 157,4–158,6 / 138,0–139,3, 201,9–203,3 / 134,4–136,3, 14 049–14 620 / 11 973–12 638, 1,63–1,65 / 1,97–1,98, 1,45–1,46 / 2,10–2,13, 64–66 / 70–89, 162–167 / 155–160, 189,5–192,0 / 138,3–141,7, 167,9–168,2 / 137,6–140,5.

## 2 Delta HydraGen im Vergleich mit Basalt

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
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">Basalt</th><th align="right" width="140">Faktor</th></tr></thead>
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
<tr><td align="left">32 Agents gleichzeitig, mit Entwurf (Tok/s)</td><td align="right"><b>1 877</b></td><td align="right">1 532</td><td align="right">🟢 <b>1,23×</b></td></tr>
</tbody>
</table>

¹ Gleichauf: Die Spannen der drei Läufe überlappen (Delta 16 762–17 393, Basalt 16 408–16 969 Tok/s), ein Unterschied ist also nicht belegt. Für beide Programme waren 2 560 MiB der Karte fremd belegt.

² Gleichauf: 2,064 gegen 2,065 s (Faktor 1,00×); die Spannen der drei Läufe überlappen (Delta 2,042–2,077, Basalt 2,063–2,069 s). Am 19.12.2026 mit einem Entwicklungsbau des Servers von 0.1.0-beta.10 nachgemessen, gleiches Verfahren; am 18.12.2026 mit dem Server von 0.1.0-beta.8 lag Basalt vorn (2,06 gegen 2,14 s, 0,96×).

## 3 Neu und Stärken

Eigene Messungen, jede mit den Bedingungen in ihrem Text.

### Neu

- **Geprüft gegen die Originalgewichte: so genau wie llama.cpp.** Neutrale Referenz aus den BF16-Originalgewichten von Qwen4-35B-A3B (128 Texte × 512 Tokens), Delta im Vorgabe-Weg mit K/V int8 gegen llama.cpp (Version b13050) mit derselben Datei, gemessen am 17.12.2026: KL-Abstand UD-Q4_K_XL 0,0730 gegen 0,0737, huihui UD-IQ4_XS 0,1245 gegen 0,1255, dealignai Q4_K_M 0,1538 gegen 0,1529. In keinem Fall schlechter als llama.cpp; im genauen Weg ist Delta klar näher am Original.
- **Vorgabe-Modell ganz auf der Karte: ≈ 450 Tok/s.** Qwen4-35B-A3B Uncensored von huihui-ai in UD-IQ4_XS, das Vorgabe-Modell ab beta.7, auf einer RTX 5090 (400 W) mit Windows-Desktop, gemessen so, wie die App startet (K/V int8, Bildteil an, MTP an): 448 Tok/s bei einem Auftrag, Prefill 8K 11 841 Tok/s, ganz auf der Karte ohne geliehene Experten, startklar nach 4,9 s (erster Start 15,9 s). Mit 2 Plätzen ohne Tempoverlust für eine Unterhaltung (450,1 gegen 447,5 Tok/s). Median aus 3 Läufen, 17.12.2026.
- **Werkzeuge mit dem Vorgabe-Modell: 9 von 9.** huihui UD-IQ4_XS besteht die Werkzeug-Echtprobe (Werkzeugaufruf, Websuche mit Lesen einer Seite, mehrere Aufrufe nacheinander, je dreimal): 9 von 9 über die App auf einer RTX A4000 unter Windows und 9 von 9 auf einer RTX 4070 Ti unter Linux, dort auch drei Aufrufe gleichzeitig in einer Antwort (17.12.2026). In beta.7 sind die Werkzeuge beim ersten Start ab 24 GB aktiv; auf kleineren Karten huihui in der Liste wählen.
- **Vorgabe-Modell auf 12 GB unter Linux: 120,6 Tok/s.** huihui UD-IQ4_XS auf einer RTX 4070 Ti (12 GB, PCIe Gen4 x16) unter Linux mit dem Linux-Server von beta.7: mit MTP 120,6 Tok/s; Grafikspeicher auf 10 240 MiB begrenzt 78,5 Tok/s, auf 8 192 MiB begrenzt 60,6 Tok/s (dort ohne Entwurf). Gemessen am 17.12.2026.

### Stärken

- **Rechnet wie das Original: 1,01-fach.** KL-Abstand zum BF16-Original im Verhältnis zu llama.cpp (Genauigkeitsprüfung bei 16K bestanden). Basalts Expertenformat NVFP4 liegt beim 2,4-Fachen.
- **Genauer als Basalt im selben Format: 0,76–0,83×.** KL-Abstand zum BF16-Original im Verhältnis zu Basalt, NVFP4-Linie: Prefill 0,76×, Schreiben 0,83× (geprüft gegen Basalts eigene Schranke). Gleiches Format, weniger Abweichung.
- **Schnell startklar: 1,67–2,37×.** Laden bis zur ersten Antwort gegen Basalt im selben Format (NVFP4): kalt 5,37 gegen 8,98 s, warm 4,57 gegen 10,81 s (Median aus 3 Läufen, 18.12.2026). Gegen llama.cpp mit derselben Datei warm 2,1× (gemessen am 10.12.2026). Der Bildteil lädt nach «bereit» nebenher: UD ist so schnell bereit wie ohne Bildteil.
- **Entwurf ohne Nebenwirkung: 24 von 24.** Antworten mit MTP-Entwurf sind bei T 0 identisch mit denen ohne Entwurf, auf beiden Linien (auch mit Bildteil Bit für Bit gleich; wird bei jeder neuen Version geprüft). llama.cpp: 12 von 24.
- **Kalt ist Delta zuhause: 2,07-fach.** Prefill 16K nach Neustart gegen Basalt (16 132 gegen 7 811 Tok/s, Median aus 3 Läufen, 18.12.2026); Delta liest im Prefill nichts mehr von der Platte.
- **Wiederholter Vorspann: 22–55 ms.** Antwort auf einen bekannten 15K-Vorspann statt 1,2 s (Anker im Arbeitsspeicher).
- **Kontext wird nie abgeschnitten: 1M Tokens.** Eine Million Tokens für Qwen4 auf einer einzigen RTX 5090: K/V liegt im RAM, die Karte holt nur die gebrauchten Blöcke (Prefill 280 s).
- **Nicht nur Blackwell: RTX 30, 40, 50.** Basalt läuft nur auf NVIDIA Blackwell. Delta rechnet auch auf RTX 30 und 40, dort mit der genauen UD-Datei; geprüft auf RTX A4000 und RTX 4070 Ti, unter Windows und Linux (Ubuntu).
- **Auch mit wenig RAM: −3 %.** Reicht der RAM nicht für die ganze Nachschlagetabelle (11,5 GB), liest Delta die Zeilen vorausschauend von der SSD: beim Schreiben nur rund 3 % langsamer, gleiche Ausgabe.
- **Bilder ohne Wartezeit: +0 s.** Der Bildteil (Vision) ist standardmässig an und lädt nach «bereit» nebenher; ein früh gesendetes Bild wartet kurz. UD ist so schnell bereit wie ohne Bildteil (5,63 gegen 5,57 s).
- **Mehrere Agents mit Entwurf: 1,32×.** 8 Agents gleichzeitig auf der NVFP4-Linie gegen Basalt (1 373 gegen 1 037 Tok/s, Median aus 3 Läufen, 18.12.2026); 32 Agents 1,23× (1 877 gegen 1 532 Tok/s, beide mit Entwurf).
- **Qwen4 mit nur 10 GB: 5,2×.** Qwen4-35B-A3B in UD-Q3_K_XL (unsloth) auf einer RTX 4070 Ti, Grafikspeicher exakt auf 10 240 MiB begrenzt (Klasse RTX 3080 10 GB), PCIe Gen4 x16, RAM auf 32 GB begrenzt, Linux: Delta (Stand 15.12.2026) schreibt mit MTP 113,8 Tok/s, llama.cpp (Version b13050) mit derselben Datei 22,0 Tok/s (in seiner besten Einstellung). Ohne Entwurf 83,9 gegen 21,8 Tok/s (3,8×), Prefill 2K 584 gegen 1 352 ms (2,3×). Median aus 3 Läufen, 15.12.2026. Alle Experten passen auf die Karte; die grosse Nachschlagetabelle (11,5 GB) liest Delta bei knappem RAM von der SSD, so reicht wesentlich weniger RAM.
- **Qwen4 auf 12 GB: 5,0×.** Qwen4-35B-A3B in UD-Q3_K_XL (unsloth) auf einer RTX 4070 Ti mit 12 GB unter Linux (PCIe Gen4 x16): Delta schreibt mit MTP 119,9 Tok/s, llama.cpp (Version b13050) mit derselben Datei 23,8 Tok/s (in seiner besten Einstellung). Ohne Entwurf 81,1 Tok/s (3,4×), Prefill 2K 873 gegen 1 206 ms (1,38×). Median aus 3 Läufen, 13.12.2026; die Experten, die nicht auf die Karte passen, hält Delta im RAM. Die grosse Nachschlagetabelle (11,5 GB) liest Delta bei knappem RAM von der SSD, so reicht wesentlich weniger RAM.
- **Stark auf kleinen Karten: 3,3×.** Auf einer RTX 4070 Ti (12 GB, Linux) schreibt Delta mit derselben UD-Datei 3,3× so schnell wie llama.cpp (98 gegen 30 Tok/s), die fertige Antwort 2K→512 kommt nach 5,8 statt 22,6 s, Prefill 1,9–2,2×. Erste Antwort nach dem Start: warm 2,9 statt 4,9 s, kalt 5,1 statt 11,1 s.
- **Genauere Quantisierung auf 12 GB: 3,0×.** Qwen4-35B-A3B in UD-Q4_K_XL (unsloth) auf einer RTX 4070 Ti mit 12 GB unter Linux (PCIe Gen4 x16, RAM auf 32 GB begrenzt): Delta (13.12.2026) schreibt mit MTP 104,5 Tok/s, llama.cpp (Version b13050) mit derselben Datei 35,4 Tok/s (in seiner besten Einstellung). Ohne Entwurf 78,6 gegen 31,2 Tok/s (2,5×), Prefill 2K 686 gegen 1 337 ms (1,95×). Median aus 3 Läufen, 13.12.2026.
- **8 Agents auf einer 10-GB-Karte: 3,2×.** Qwen4-35B-A3B in UD-Q3_K_XL (unsloth), RTX 4070 Ti exakt auf 10 240 MiB begrenzt (Klasse RTX 3080 10 GB), PCIe Gen4 x16, RAM auf 32 GB begrenzt, Linux: 8 gleichzeitige Anfragen, Delta (Stand 15.12.2026) 203,0 Tok/s gegen llama.cpp (Version b13050) mit derselben Datei 64,3 Tok/s. Median aus 3 Läufen, 15.12.2026. Auf einer echten 12-GB-Karte am 13.12.2026: 205,7 gegen 68,0 Tok/s (3,0×).
- **Auch mit wenig freiem RAM: 3,7×.** Qwen4-35B-A3B in UD-Q3_K_XL (unsloth), RTX 4070 Ti exakt auf 10 240 MiB begrenzt, Linux, nur 16 GiB RAM frei (begrenzt; Rest belegt, Seitencache kalt, NVMe): Delta (Stand 15.12.2026) schreibt mit MTP 81,5 Tok/s, llama.cpp (Version b13050) mit derselben Datei 22,3 Tok/s. Ohne Entwurf 63,1 gegen 21,6 Tok/s (2,9×), Prefill 2K 754 gegen 1 749 ms (2,3×). Median aus 3 Läufen, 15.12.2026. Am 13.12.2026 bei nur 8 GiB frei (Karte damals nachgebildet): 31,7 gegen 17,6 Tok/s (1,8×).
- **35B-Modell auf einer 8-GB-Karte: 3,8×.** Qwen4-35B-A3B in UD-Q3_K_XL (unsloth), RTX 4070 Ti exakt auf 8 192 MiB begrenzt (Klasse RTX 3070 / 4060 Ti 8 GB), PCIe Gen4 x16, RAM auf 32 GB begrenzt, Linux: Delta (Stand 15.12.2026) schreibt mit MTP 77,7 Tok/s, llama.cpp (Version b13050) mit derselben Datei 20,6 Tok/s (in seiner besten Einstellung). Ohne Entwurf 67,2 gegen 19,9 Tok/s (3,4×), Prefill 2K 883 gegen 1 573 ms (1,78×). Median aus 3 Läufen, 15.12.2026. Die App schlägt Qwen4 auf 8 GB noch nicht vor (in Arbeit).
- **32 Agents auf der RTX 5090: 1,8×.** Qwen4-35B-A3B in UD-Q4_K_XL (unsloth) auf einer RTX 5090 (Windows 11, 400 W): 32 gleichzeitige Anfragen, Delta (13.12.2026) 1 856 Tok/s gegen llama.cpp (Version b13050) mit derselben Datei 1 024 Tok/s (je die schnellere Einstellung, ohne Entwurf). Median aus 3 Runden, 13.12.2026; Wiederholung am selben Tag 1,85×. Vorbehalt: je Runde war bei Delta nur einer von zwei Durchgängen gültig.
- **Auch Qwen3.6-35B auf 8- bis 12-GB-Karten: 1,9×.** Qwen3.6-35B-A3B in UD-Q4_K_XL (unsloth), RTX 4070 Ti mit 12 GB sowie exakt auf 10 240 und 8 192 MiB begrenzt, PCIe Gen4 x16, RAM auf 32 GB begrenzt, Linux: Delta schreibt ohne Entwurf 76,4 / 70,7 / 59,5 Tok/s, llama.cpp (Version b13050) mit derselben Datei 39,5 / 34,9 / 31,7 Tok/s (in seiner besten Einstellung), also 1,9× / 2,0× / 1,9×. Prefill 2K auf 10 und 8 GB etwa gleichauf (952 gegen 983 ms, 1 044 gegen 1 097 ms). Median aus 3 Läufen; 12 GB am 13.12.2026, 10 und 8 GB am 15.12.2026. Gilt mit 32 GB RAM; mit nur 16 GiB freiem RAM ist Delta bei diesem Modell derzeit langsamer als llama.cpp (in Arbeit).
- **Gemma 4 26B auf echten 8- und 10-GB-Karten: 1,7×.** Gemma 4 26B-A4B in UD-Q4_K_XL (unsloth) auf einer RTX 4070 Ti, Grafikspeicher exakt auf 8 192 bzw. 10 240 MiB begrenzt (wie eine echte 8- bzw. 10-GB-Karte), PCIe Gen4 x16, 16 GiB RAM frei (begrenzt), Linux: Delta (14.12.2026) schreibt 39,6 bzw. 46,4 Tok/s, llama.cpp (Version b13050) mit derselben Datei in seiner besten Einstellung 22,8 bzw. 31,1 Tok/s, also 1,74× bzw. 1,49×. Prefill 2K 835 gegen 2 728 ms (3,3×) bzw. 797 gegen 1 723 ms (2,2×). Median aus 3 Läufen, gemessen am 14. und 15.12.2026.
- **Qwen4 in Q4 auf einer echten 10-GB-Karte: 1,8×.** Qwen4-35B-A3B in UD-Q4_K_XL (unsloth) auf einer RTX 4070 Ti, Grafikspeicher exakt auf 10 240 MiB begrenzt (wie eine echte RTX 3080 10 GB), PCIe Gen4 x16, 20 GiB RAM frei (begrenzt), Linux: Delta (14.12.2026) schreibt 57,1 Tok/s, llama.cpp (Version b13050) mit derselben Datei in seiner besten Einstellung 31,8 Tok/s (1,80×). Prefill 2K 1 335 gegen 1 885 ms (1,41×). Median aus 3 Läufen, gemessen am 15.12.2026.
- **Auch Uncensored-Fassungen mit MTP: 1,5–1,6×.** Qwen4-35B-A3B «Uncensored» von dealignai (Q4_K_M, MTP-Kopf aus eigener Datei) läuft über Delta statt über llama.cpp. RTX 5090 (400 W), gleiche Datei, beide mit MTP, gültig gemessen am 15.12.2026: 1 Agent 342,2 gegen 230,7 Tok/s (1,48×), 8 Agents 883,4 gegen 543,3 Tok/s (1,63×). Vorschau auf den nächsten Server (in Arbeit, ebenfalls gültig gemessen): 393,4 gegen 225,2 Tok/s (1,75×) und 1090,1 gegen 540,0 Tok/s (2,02×).

## 4 Absolute Werte der RTX 5090 bei voller Leistung

**Nur Delta HydraGen, keine Faktoren.** Diese Tabelle zeigt Deltas eigene Werte auf der RTX 5090 ohne
Leistungsgrenze (600 W). llama.cpp und Basalt sind mit 600 W nicht gemessen, darum gibt es hier keine Faktoren gegen
andere Programme; alle Vergleiche stehen in den Abschnitten 1 und 2 (400 W). Zum Vergleich wiederholt die rechte
Spalte Deltas Werte mit 400 W aus Tabelle 1.1.

Server von 0.1.0-beta.8, Qwen4-35B-A3B UD-Q4_K_XL, gemessen am 18.12.2026, RTX 5090 ohne Leistungsgrenze (600 W, vor
und nach der Messung gelesen), PCIe Gen5 x16, Treiber 621.40, Windows, 16 logische CPU-Kerne; gleiche Aufgaben und
Masse wie Tabelle 1.1, Median aus 3 Läufen, alle 19 Zeilen gültig. Kein Belastungstest; danach wurde die Karte
wieder auf 400 W gestellt.

<table>
<thead><tr><th align="left" width="400">Disziplin</th><th align="right" width="140">Delta HydraGen mit 600 W</th><th align="right" width="140">Delta HydraGen mit 400 W (Tabelle 1.1)</th><th align="right" width="140">Gewinn</th></tr></thead>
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
<tr><td align="left">16 Agents gleichzeitig (Tok/s) ³</td><td align="right"><b>1 887</b></td><td align="right">1 706</td><td align="right"><b>+11 %</b></td></tr>
<tr><td align="left">32 Agents gleichzeitig (Tok/s) ³</td><td align="right"><b>2 107</b></td><td align="right">1 892</td><td align="right"><b>+11 %</b></td></tr>
</tbody>
</table>

¹ Laden hängt am Datenträger und am Start, nicht an der Leistung der Karte, und streut zwischen Messfenstern. Darum steht Laden nur mit 400 W da.

² 2 560 MiB der Karte durch Ballast belegt; frei nach dem Start: 1 917 MiB.

³ Mit Entwurf (MTP). Bei 8 Agents hält der Entwurf; bei 32 Agents sind alle 32 Anfragen gleichzeitig bedient.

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
