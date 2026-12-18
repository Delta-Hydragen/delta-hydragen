# Messprotokoll

[English](MEASUREMENT_PROTOCOL.md) · [Messwerte](BENCHMARKS.de.md) · [Rohdaten](RAW_DATA.md)

So sind die Zahlen für Qwen4-35B-A3B in [BENCHMARKS.de.md](BENCHMARKS.de.md) (Tabellen 1.1 und 1.2) entstanden.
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
| Verwendet für | alle Tabellen der RTX 5090 (1.1, 1.3 bis 1.6, Abschnitte 2 und 4) | Tabelle 1.2 und die Stärken der RTX 4070 Ti |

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

**RTX 4070 Ti, Linux (12.12.2026):**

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
  Schreiben und Agents mit Entwurf; bei 16 und 32 Agents hält der Entwurf, während alle Anfragen gleichzeitig laufen,
  und alle 32 Anfragen sind gleichzeitig bedient.
- **Prefill 128K:** 2 560 MiB der Karte für beide Programme durch Ballast belegt; frei nach dem Start: Delta 1 884 MiB,
  llama.cpp 788 MiB.
- Die Einzelläufe dieser Messung liegen nicht in [`RAW_DATA.md`](RAW_DATA.md).
