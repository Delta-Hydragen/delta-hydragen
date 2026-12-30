# Messprotokoll

[English](MEASUREMENT_PROTOCOL.md) · [Messwerte](BENCHMARKS.de.md) · [Rohdaten](RAW_DATA.md)

So sind die Zahlen für Qwen4-35B-A3B in [BENCHMARKS.de.md](BENCHMARKS.de.md) (Tabellen 1.1 und 1.2) entstanden;
Abschnitt 11 beschreibt Tabelle 1.10 (Muse Glimmer 1.5 30B), Abschnitt 12 den Kurzvergleich für 0.1.0-beta.13 (Tabellen 1.11 und 1.12).
Tabelle 1.1 ist am 18.12.2026 mit dem Server, der mit 0.1.0-beta.8 ausgeliefert wird, neu gemessen (Abschnitt 10); die
Abschnitte 1 bis 9 beschreiben die früheren Messungen vom 12. und 14.12.2026, die Tabelle 1.1 bis dahin zeigte, und
Tabelle 1.2. Alle Vergleiche laufen auf der RTX 5090 mit einer **Leistungsgrenze von 400 W**. Deltas eigene Werte bei
voller Leistung (600 W, ohne Faktoren) stehen in Abschnitt 4 der [Messwerte](BENCHMARKS.de.md). Zeilen von anderen Tagen, die übrigen Modelle und der Vergleich mit Basalt nennen ihre
Bedingungen in den Fussnoten der Tafel.

## 1 Hardware und System

**Messrechner**

| Teil | Windows-Rechner | Linux-Rechner |
|---|---|---|
| CPU | AMD Ryzen 9 9950X3D2 (16 Kerne, 32 Threads) | AMD Ryzen 9 5900X (12 Kerne, 24 Threads) |
| RAM (verbaut) | 192 GB | 128 GB (4 × 32 GB) |
| Karte | NVIDIA GeForce RTX 5090 (32 GB); dazu NVIDIA RTX A4000 (16 GB) | NVIDIA GeForce RTX 4070 Ti (12 GB) |
| Leistungsgrenze | RTX 5090: 400 W, bei jedem Lauf geprüft (Abschnitt 4 der Messwerte: 600 W) | – |
| Treiber | 621.40 | 620.73.04 (Stand 18.12.2026) |
| System | Windows 11 Pro (Build 26300) | Ubuntu 26.04.1 LTS (Stand 18.12.2026) |
| Anzeige | an derselben RTX 5090 (wie bei den meisten Nutzern) | – |
| Verwendet für | alle Tabellen der RTX 5090 (1.1, 1.3 bis 1.6, Abschnitte 2 und 4) | Tabelle 1.2 und die Stärken der RTX 4070 Ti (Vergleiche mit llama.cpp am 23.12.2026 zurückgezogen) |

Zeilen mit «RAM auf 32 GB begrenzt» oder «… GiB RAM frei (begrenzt)» liefen auf dem Linux-Rechner; der Speicher für
beide Programme war dort per Linux-cgroup begrenzt (`memory.max`, ohne Swap): «32 GB» heisst eine Grenze von
29,8 GiB, wie auf einem PC mit 32 GB; «16 GiB RAM frei» heisst eine Grenze von 16 GiB. Der Rechner selbst hat 128 GB.

## 2 Programme

| Programm | Version |
|---|---|
| Server von Delta HydraGen, «Delta-Server vom 14.12.2026» | Server von Delta HydraGen 0.1.0-beta.5, gemessen am 14.12.2026 |
| Server von Delta HydraGen, «Delta-Server vom 14.12.2026, Abendstand» | neuerer Stand desselben Tages (nur Zeile «8 Agents») |
| Server von Delta HydraGen, «Delta-Server vom 12.12.2026» | Server-Paket von Delta HydraGen 0.1.0-beta.1 (Windows und Linux), gemessen am 12.12.2026 |
| llama.cpp | Release b13050 (7.12.2026), eigener Bau mit CUDA |

Die Messungen der Abschnitte 1 bis 9 sind nicht mit dem Server gemacht, der mit 0.1.0-beta.8 ausgeliefert wird;
Tabelle 1.1 zeigt jetzt die Messung mit ihm (Abschnitt 10).

## 3 Modell und Dateien

| | |
|---|---|
| Modell | Qwen4-35B-A3B (MoE) |
| Quelle | Hugging Face, `unsloth/Qwen4-35B-A3B-GGUF` (Apache-2.0) |
| Quantisierung | UD-Q4_K_XL (GGUF) |
| Datei, Teil 1 | `Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf`, 24 719 106 144 Bytes, sha256 `c70ce391c1a6bb464837e52c5c5648292cb48b7ab38fb01b2238ed0676b97cb8` |
| Datei, Teil 2 | `Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf`, 11 520 258 240 Bytes, sha256 `419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4` |
| Zusammen | 36 239 364 384 Bytes |
| Heruntergeladen | 4.12.2026, Prüfsummen gleich wie auf Hugging Face veröffentlicht |

Beide Programme lesen **dieselbe Datei**. Der MTP-Entwurfskopf steckt in dieser Datei; Delta und llama.cpp (mit
`--spec-type draft-mtp`) nutzen ihn beide. Keine eigene Entwurfsdatei.

## 4 Kommandozeilen

Pfade, Host und Port sind weggelassen. `<modell>` ist Teil 1 der Datei oben; Teil 2 lädt automatisch mit.

**Delta HydraGen (RTX 5090):** Vorgaben, gesetzt sind nur Plätze (`-np`) und Kontext (`-c`, je Platz):

```
delta-hydragen-server serve --model <modell> --device cuda:0 -np <plätze> -c <kontext>
```

**llama.cpp b13050 (RTX 5090):** gemeinsame Schalter für alle Zeilen:

```
llama-server -m <modell> -ngl 999 -fa on -ctk f16 -ctv f16 --cache-ram 0 --ctx-checkpoints 0 \
  --lazy-mode auto -ot per_layer_token_embd=CPU -ub 4096 -b 4096 -np <plätze> -c <kontext> [--no-kv-unified] [--spec-type draft-mtp]
```

`--spec-type draft-mtp` ist der Arm «mit Entwurf» (MTP). Bei llama.cpp gilt `-c` für alle Plätze zusammen; bei
mehreren Plätzen gibt `--no-kv-unified` jedem Platz seinen eigenen Teil.

**Plätze und Kontext je Zeile (gemessen am 14.12.2026):**

| Zeile | Delta HydraGen | llama.cpp |
|---|---|---|
| Prefill 512 / 2K / 8K, 16K, 16K neuer Text | `-np 1 -c 34816` | `-np 1 -c 34816` |
| Prefill 64K, Schreiben nach 64K, fertige Antwort 64K | `-np 1 -c 66560` | `-np 1 -c 66560` (fertige Antwort 64K: besserer Arm) |
| Fertige Antwort 16K → 1024 | `-np 1 -c 17408` | `-np 1 -c 17408 --spec-type draft-mtp` |
| Schreiben, 1 Agent | `-np 1 -c 4096` | `-np 1 -c 4096 --spec-type draft-mtp` |
| 8 Agents | `-np 8 -c 2688` | `-np 8 -c 21504 --no-kv-unified` (besserer Arm: ohne Entwurf) |
| 16 Agents | `-np 16 -c 2688 --entwurf aus` (am 14.12.2026 wurde Delta ohne Entwurf gemessen, siehe Abschnitt 8) | `-np 16 -c 43008 --no-kv-unified` (besserer Arm: ohne Entwurf) |

Die volle Kommandozeile jedes Laufs steht in
[`RAW_DATA_rtx5090_2026-12-14_runs.csv`](RAW_DATA_rtx5090_2026-12-14_runs.csv). Die Zeilen vom 12.12.2026 liefen mit
denselben Schaltern für llama.cpp und mit Delta in den Vorgaben.

**RTX 4070 Ti, Linux (12.12.2026):** Die Vergleiche mit diesen Schaltern sind am 23.12.2026 zurückgezogen (die alte Tabelle messen wir nicht nach; die neu gemessenen Werte stehen in Tabelle 1.2):
Beide Programme durften nur einen kleinen Teil der Prozessoren nutzen ([Messwerte](BENCHMARKS.de.md), Tabelle 1.2).

```
Delta HydraGen:  -c 20480, 1 Platz, --entwurf mtp --reserve 256
llama.cpp:       -ngl 99 -fa on -b 2048 -ub 2048 --spec-type draft-mtp --n-cpu-moe 29, -c 20480, 1 Platz
```

## 5 Aufgaben

Derselbe Messclient schickt beiden Servern gleiche Anfragen über die HTTP-Schnittstelle.

| Zeile | Aufgabe |
|---|---|
| Laden bis erste Antwort | vom Start des Servers bis zur ersten fertigen Antwort; «warm» = Modelldatei schon im Dateicache des Systems, «kalt» ab dem zweiten Start mit derselben Datei |
| Prefill N | Prompt mit N Tokens, Verarbeitungstempo in Tokens/s; bei 16K auch die Zeit bis zum ersten Token |
| Prefill 16K, neuer Text | je Lauf andere Textabschnitte, nichts aus früheren Prompts wiederverwendbar |
| Prefill 16K nach Neustart, Datei nicht im Cache | Dateicache geleert und Server neu gestartet vor der Anfrage |
| Fertige Antwort 16K → 1024 | Prompt mit 16K Tokens, Antwort mit 1024 Tokens, Zeit bis die Antwort fertig ist |
| Fertige Antwort 64K → 512 | Prompt mit 64K Tokens, Antwort mit 512 Tokens |
| Schreiben, 1 Agent | Schreibtempo; vier Textarten (Gespräch, strukturierte Ausgabe, Fliesstext, Code), je ein Prompt, Temperatur 0, 256 Tokens; geometrisches Mittel über die vier Arten |
| 8 / 16 / 32 Agents | 8, 16 oder 32 Anfragen gleichzeitig; Tokens/s zusammen; geometrisches Mittel über zwei Textarten |

## 6 Ablauf

- **Reihenfolge:** beide Programme abwechselnd im Muster A B B A A B (bei mehr Armen sinngemäss erweitert), jeder Lauf
  mit frisch gestartetem Server.
- **Anzahl Läufe:**
  - Zeilen vom 14.12.2026 (auch Abendstand): 3 gültige Läufe je Programm; die Tabelle zeigt den Median;
  - Zeilen vom 12.12.2026: je Zelle ein Lauf («vorläufig»);
  - RTX 4070 Ti (Linux): Median aus 3 Läufen.
- **Besserer Arm:** Bei «fertige Antwort 64K» und bei mehreren Agents wird llama.cpp mit und ohne Entwurf gemessen; es
  zählt der bessere Arm. Beim Schreiben mit einem Agent und bei «fertige Antwort 16K» nutzen beide Programme den
  Entwurf.
- **Messzeiten:** 14.12.2026, 14:24–16:15 und 17:33–17:39 (Zeile «8 Agents»); 12.12.2026 ab 00:15, 32 Agents ab 01:45
  (MEZ).
- **Faktor:** aus den ungerundeten Medianen gerechnet; > 1 heisst Delta vorn.

## 7 Gültigkeitsregeln

Ein Lauf zählt nur, wenn diese Regeln erfüllt sind; sonst wird er wiederholt:

- Leistungsgrenze 400 W beim Start des Laufs;
- der Messclient läuft auf reservierten CPU-Kernen, und die Last auf diesen Kernen ändert sich während des Laufs nicht;
- der Kartenspeicher anderer Programme (vor allem der Anzeige) wird vor jeder Zelle geprüft und bei jedem Lauf
  festgehalten; über etwa 2,7 GB wartet die Messung;
- in Zellen mit Entwurf muss Delta den Entwurf wirklich nutzen (der MTP-Entwurf darf nicht weichen); sonst hat die Zelle
  keinen Wert oder wird ausdrücklich ohne Entwurf gemessen und so bezeichnet (16 Agents);
- bei mehreren Agents müssen alle Anfragen gleichzeitig bedient werden (sonst kein Wert: 32 Agents);
- ein Wert unter der Hälfte des Werts des anderen Programms gilt als gestört und wird wiederholt.

## 8 Bekannte Störungen und Grenzen

- **Anzeige auf derselben Karte.** Andere Programme belegten am 12.12. 1,3–2,2 GB und am 14.12. 1,6–1,8 GB
  Kartenspeicher. Deshalb schreibt Delta bei 16 Agents ohne Entwurf und bedient bei 32 Agents nur 24 von 32 Anfragen
  gleichzeitig.
- **Prefill 128K (12.12.2026):** Kartenspeicher anderer Programme zusammen etwa 2,5 GB, für beide Programme gleich.
- **Wiederholte Läufe am 12.12.2026:** Mehrere erste Läufe waren ungültig (Last auf den Messkernen wechselte) oder
  unplausibel tief (llama.cpp 128K) und wurden wiederholt; es zählen nur die Wiederholungen.
- **Zeilen vom 12.12.2026** sind Einzelläufe; in der vollen Messung können sie sich um einige Prozent verschieben.
- **Leistungsgrenze:** alle Vergleiche bei 400 W. Deltas eigene Werte bei voller Leistung (600 W) sind am 18.12.2026
  mit denselben Aufgaben gemessen, Median aus 3 Läufen (Messwerte, Abschnitt 4).

## 9 Rohdaten

[`RAW_DATA.md`](RAW_DATA.md) enthält jeden gültigen Lauf der Zeilen vom 14.12.2026 und die Einzelläufe der Zeilen vom
12.12.2026, bereinigt um lokale Pfade und interne Kennungen.

## 10 Messung vom 18.12.2026 (Tabelle 1.1)

Tabelle 1.1 in [BENCHMARKS.de.md](BENCHMARKS.de.md) ist am 18.12.2026, 17:42–18:44 (MEZ), neu gemessen. Ihre 19 Zeilen
ersetzen die Werte vom 12. bis 16.12.2026.

- **Delta HydraGen:** der mit 0.1.0-beta.8 ausgelieferte Server (das unveränderte Server-Paket), Vorgaben, nur Plätze
  und Kontext gesetzt wie in Abschnitt 4.
- **llama.cpp:** b13050 mit derselben Datei und den gemeinsamen Schaltern aus Abschnitt 4; Plätze und Kontext je Zeile
  wie in Abschnitt 4. Dazu: Prefill 128K mit `-np 1 -c 133120` für beide Programme; 32 Agents mit `-np 32 -c 2688`
  (Delta) und `-np 32 -c 86016 --no-kv-unified` (llama.cpp).
- **Rechner:** wie in Abschnitt 1; RTX 5090 mit 400 W, Leistungsgrenze vor und nach jedem Lauf gelesen; PCIe Gen5 x16,
  Treiber 621.40, Windows. Beide Programme auf derselben CPU-Hälfte (16 logische Kerne).
- **Ablauf:** beide Programme abwechselnd, 3 gültige Läufe je Programm und Zeile, die Tabelle zeigt den Median; alle 19
  Zeilen gültig. Faktor aus den ungerundeten Medianen.
- **Besserer Arm:** llama.cpp je Zeile der bessere seiner beiden Arme (mit bzw. ohne Entwurf). Delta in den Zeilen
  Schreiben und bei 8 und 16 Agents mit Entwurf; bei 16 Agents hält der Entwurf, während alle Anfragen gleichzeitig
  laufen. Bei 32 Agents läuft Deltas Vorgabe ohne Entwurf, weil alle 32 Anfragen nur ohne die MTP-Köpfe zugleich Platz
  haben; alle 32 Anfragen sind gleichzeitig bedient.
- **Prefill 128K:** 2 560 MiB der Karte für beide Programme durch Ballast belegt; frei nach dem Start: Delta 1 884 MiB,
  llama.cpp 788 MiB.
- Die Einzelläufe dieser Messung liegen nicht in [`RAW_DATA.md`](RAW_DATA.md).

## 11 Messung vom 23.12.2026: Muse Glimmer 1.5 30B (Tabelle 1.10)

- **Delta HydraGen:** Entwicklungsbauten des Servers von 0.1.0-beta.12, mit den Vorgaben der App ausser Plätzen und
  Kontext, also mit eingeschaltetem Gedächtnis für frühere Antworten. Ohne App ist es ausgeschaltet; zum Nachmessen
  `DELTA_KERN_NGRAMM_GEDAECHTNIS=an` in die Umgebung setzen, wie es die App tut.
  `delta-hydragen-server serve --model <Modell> -np 1 -c 9216`
- **llama.cpp:** b13050 mit derselben Modelldatei.
  `llama-server -m <Modell> -c 9216 -np 1 --jinja --no-ui -ngl 999 --model-draft <Entwerfer> --spec-type draft-dflash2,ngram-mod --spec-draft-n-max 7 -ngld 999`;
  auf der RTX 5090 bei Prompts mit rund 1 200 Tokens zusätzlich nur mit `--spec-type draft-dflash2`.
- **Dateien:** `unsloth/Muse-Glimmer-1.5-30B-GGUF` (Apache-2.0). RTX 5090: `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`,
  15 686 273 120 Bytes. RTX A4000: `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, 13 124 419 872 Bytes.
- **Entwerfer DFlash-2:** Delta nimmt auf beiden Karten die Datei Q4_K_M (1 883 987 232 Bytes), llama.cpp dieselbe Datei.
  Ausnahme: Beim Lesen auf der RTX 5090 stammen drei Zeilen (1K Fliesstext, 8K Code und 8K Fliesstext) aus einer ersten
  Messung, in der llama.cpp die Datei Q8_0 nutzte. Es zählt je Zeile der kleinere Vorsprung aus beiden Messungen.
- **Rechner:** der Windows-Rechner aus Abschnitt 1, Treiber 621.40. RTX 5090 mit 400 W, mit angeschlossenem Bildschirm.
  RTX A4000 mit 140 W, ohne Bildschirm und ohne andere Programme auf der Karte.
- **Aufgaben:** ein Chat, acht Aufgaben mit Code und acht mit Fliesstext, getrennt ausgewertet. Prompts mit rund 1 200
  und rund 8 400 Tokens, Temperatur 0, Denken «low», Antworten mit 256 Tokens.
- **Ablauf:** je Programm und Zelle ein frisch gestarteter Server, darin laufen die acht Texte nacheinander. Beide Programme
  dürfen den gemeinsamen Anfang der Prompts wiederverwenden. RTX 5090: drei Durchgänge mit wechselnder Reihenfolge der
  Programme. RTX A4000: ein Durchgang. Das erste sichtbare Zeichen auf der RTX A4000 ist in eigenen Starts mit Antworten von
  32 Tokens gemessen.
- **Auswertung:** je Text das Verhältnis von Delta zu llama.cpp, auf der RTX 5090 der Median der drei Verhältnisse aus den drei
  Durchgängen. Der Faktor ist das geometrische Mittel über die acht Texte. Sein 95-%-Bereich ist mit der t-Verteilung aus den
  Logarithmen der acht Verhältnisse gerechnet (7 Freiheitsgrade). Als vorn gilt Delta nur, wenn auch das untere Ende über 1
  liegt; sonst heisst es «kein belegter Unterschied».
- **Einstellungen wie in der App:** folgt mit den nächsten Messungen.
- **Tafel und Bedingungen je Lauf:** [Messtafel zu 0.1.0-beta.12](benchmarks/v0.1.0-beta.12/README.de.md) und
  [RUNS](benchmarks/v0.1.0-beta.12/RUNS.de.md).
- **Einzelläufe:** nicht in [`RAW_DATA.md`](RAW_DATA.md), sondern als CSV neben der Messtafel:
  [RTX A4000](benchmarks/v0.1.0-beta.12/muse-glimmer-rtx-a4000.csv), [RTX 5090](benchmarks/v0.1.0-beta.12/muse-glimmer-rtx-5090.csv).

## 12 Messung vom 30.12.2026: Qwen4-35B-A3B, Kurzvergleich für 0.1.0-beta.13 (Tabellen 1.11 und 1.12)

- **Delta HydraGen:** Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026) mit seinen Vorgaben und dem Entwurf MTP.
  `delta-hydragen-server serve --model <Modell> -np 1 --entwurf-mtp <MTP-Kopf> -c 32768` (auf der GB10 ohne `-c`). Auf der
  RTX A4000 ab Lauf R-A4000-21, der RTX PRO 6000 und der RTX 4070 Ti der Delta-Server vom 30.12.2026; er unterscheidet sich von dem
  vom 29.12.2026 nur in der Prüfung der FP4-Option.
- **llama.cpp:** `3e9bf4a` (master vom 29.12.2026, `llama-server --version` 1.2.0-dev), eigener CUDA-Bau ohne Änderungen, mit
  demselben MTP-Kopf als Entwurf in seiner vorgegebenen Entwurfslänge.
  `llama-server -m <Modell> -np 1 -ngl auto --spec-type draft-mtp --spec-draft-model <MTP-Kopf> --spec-draft-ngl auto --no-cache-prompt -c 32768`
  (auf der GB10 ohne `-c`). Auf der RTX A4000 ab Lauf R-A4000-21 und auf der RTX 4070 Ti zusätzlich `--moe-cache-fit`, sein
  Expertencache für Experten auf dem Prozessor; Cachegrösse, Lademodus, Fäden und Stückgrösse wählt es selbst.
- **Dateien:** `unsloth` `Qwen4-35B-A3B-UD-Q4_K_XL.gguf`, zwei Teile zu 24 719 106 144 und 11 520 258 240 Bytes, und der MTP-Kopf
  `mtp-Qwen4-35B-A3B-Q8_0.gguf`, 2 006 805 984 Bytes; dieselben Dateien für beide Programme (sha256 der ganzen Dateien auf der GB10:
  `df7f699db92f4950ec820c89925eb40d912ea6a4c3f0388610b37ffe8a9421e6`, `419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4`,
  `397b01d27efe1fc0f3f53bafb33f9d4f065cb1c22d7e4b5d042823e03b571f89`). Auf den Rechnern mit der RTX PRO 6000 und der RTX 4070 Ti hatten
  die drei Dateien dieselben Grössen und denselben sha256 ihrer ersten 16 MiB.
- **Rechner:** GX10 mit NVIDIA GB10 (121 GiB Speicher für Prozessor und Grafik gemeinsam, 20 Kerne, Ubuntu 24.04.5 LTS, Treiber
  580.196.07). Der Windows-Rechner aus Abschnitt 1 mit Treiber 621.40: RTX 5090 mit 400 W und angeschlossener Anzeige, PCIe Gen5
  x16; RTX A4000 mit 140 W in einem PCIe-x4-Steckplatz, ohne Anzeige. Unter Windows liefen beide Programme auf den logischen
  Prozessoren 16 bis 31. Ein Linux-Rechner mit AMD Ryzen Threadripper PRO 9965WX (24 Kerne), 246 GiB RAM, Ubuntu 26.04.1 LTS,
  Treiber 620.73.04 und zwei RTX PRO 6000, davon eine benutzt (400 W, so auf dem Rechner eingestellt, PCIe Gen5 x16, keine
  Anzeige); beide Programme konnten alle 48 logischen Prozessoren nutzen. Ein Linux-Rechner mit AMD Ryzen 9 5900X (12 Kerne),
  121 GiB RAM, Ubuntu 26.04.1 LTS, Treiber 620.73.04 und der RTX 4070 Ti (12 GB, 285 W, PCIe Gen4 x16); beide Programme konnten
  alle 24 logischen Prozessoren nutzen.
- **Aufgaben:** vier Zellen: Prefill 2K und 16K, Schreiben nach einem Prompt von 1K und 8K. Jeder Prompt ist fester Programmcode
  als Kontext, danach die Bitte, nur eine kleine Python-Funktion `add(a, b)` zu schreiben; ein Anhang mit einem Zufallswert je
  Lauf macht jeden Prompt einmalig, nichts kann aus einem Zwischenspeicher kommen. Seed 42, Temperatur 0,7, top_p 0,8,
  höchstens 256 Tokens, Denken aus, `cache_prompt` aus.
- **Ablauf:** je Karte und Programm ein frisch gestarteter Server, eine Aufwärmanfrage, dann die vier Zellen je zweimal, eine
  Anfrage nach der anderen. Zuerst Delta, dann llama.cpp. Jede Antwort wurde geprüft: Status 200, nicht leer, natürliches Ende,
  keine Tokens aus dem Zwischenspeicher, und die Funktion wurde mit vier Zahlenpaaren ausgeführt. Auf der RTX PRO 6000 liefen
  beide Programme danach ein zweites Mal, mit 60 s Ruhe zwischen «Server bereit» und der ersten Anfrage (Kontrolllauf).
- **Auswertung:** Prefill-Tempo wie vom Server für den Prompt gemeldet (`prompt_per_second`), Schreibtempo wie für die Antwort
  gemeldet (`predicted_per_second`); je Zelle das Mittel der beiden Läufe und das Verhältnis Delta zu llama.cpp. Mit zwei Läufen
  gibt es keinen Vertrauensbereich: Eine Zeile gilt nur dann als vorn, wenn beide Läufe des einen Programms schneller sind als
  beide Läufe des anderen.
- **Grenzen:** Die Antworten sind kurz (13 bis 18 Tokens), das Schreibtempo beruht also auf wenigen Tokens; llama.cpp nutzte
  seine vorgegebene Entwurfslänge. Beides macht die Schreibzeilen vorläufig. Auf der RTX A4000 passt das Modell nicht auf die
  Karte; Delta schaltete dort den Entwurf nach eigener Regel ab. Auf dem Windows-Rechner überlappte der Delta-Lauf auf der
  RTX A4000 mit den Läufen auf der RTX 5090 (dieselben Prozessoren); siehe [RUNS](benchmarks/v0.1.0-beta.13/RUNS.de.md). In den ersten
  Läufen auf der RTX A4000 (R-A4000-09 bis -12) hielt llama.cpp einen Teil der Experten auf dem Prozessor, ohne seinen Expertencache;
  das ist dort nicht sein schnellster Weg, den Prompt zu lesen. Die Tabelle nimmt stattdessen die Läufe mit `--moe-cache-fit`. Beim
  Schreiben ist llama.cpp auf der RTX A4000 ohne Cache schneller; die Tabelle vergleicht mit beidem. Die Aufteilung der
  Cache-Fehlgriffe zwischen Prozessor und Karte (`--moe-cache-cpu-share`) ist bei llama.cpp nicht abgestimmt. Auf der RTX PRO 6000 streute Deltas
  Schreibtempo im normalen Lauf stark; die Schreibzeilen dort stammen aus dem Kontrolllauf.
- **Tabelle und Bedingungen je Lauf:** [Messtafel für 0.1.0-beta.13](benchmarks/v0.1.0-beta.13/README.de.md) und
  [RUNS](benchmarks/v0.1.0-beta.13/RUNS.de.md).
- **Einzelläufe:** als CSV neben der Tabelle: [GB10](benchmarks/v0.1.0-beta.13/qwen4-gb10.csv),
  [RTX 5090](benchmarks/v0.1.0-beta.13/qwen4-rtx-5090.csv), [RTX A4000](benchmarks/v0.1.0-beta.13/qwen4-rtx-a4000.csv),
  [RTX PRO 6000](benchmarks/v0.1.0-beta.13/qwen4-rtx-pro-6000.csv), [RTX 4070 Ti](benchmarks/v0.1.0-beta.13/qwen4-rtx-4070-ti.csv).
