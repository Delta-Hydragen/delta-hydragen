# Läufe 0.1.0-beta.12 – Bedingungen je Lauf

[English](RUNS.md)

Das Verfahren steht in [MEASUREMENT_PROTOCOL.de.md](../../MEASUREMENT_PROTOCOL.de.md), Abschnitt 11. Hier stehen nur die Bedingungen je Lauf.

**Lauf-Kennungen.** Jede Zeile der Tafeln in [README.de.md](README.de.md) nennt den Lauf, aus dem sie stammt, zum Beispiel [R-A4000-01](#r-a4000-01). Eine Kennung besteht aus `R`, der Karte und einer zweistelligen Nummer je Karte. Sie ist fest: Sie wird nie umnummeriert oder neu vergeben, und ein zurückgezogener Lauf behält seine Kennung mit Vermerk. Jede Kennung hat unten einen eigenen Abschnitt; verlinken als `RUNS.de.md#r-a4000-01`.

| Reihe | Läufe | Karte | Messdatum | Delta HydraGen | llama.cpp | Entwerfer Delta / llama.cpp | Leistungsgrenze | Treiber | Modelldatei |
|---|---|---|---|---|---|---|---|---|---|
| Tempo-Paar, 1K und 8K, Code und Fliesstext | [R-A4000-01](#r-a4000-01) bis [R-A4000-08](#r-a4000-08) | RTX A4000 | 23.12.2026 | Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket | b13050 | Q4_K_M / Q4_K_M | 140 W | 621.40 | UD-IQ3_XXS, Revision ed6648be |
| Vergleich ab Werk, 1K und 8K, drei Durchgänge | [R-5090-01](#r-5090-01) bis [R-5090-04](#r-5090-04) | RTX 5090 | 23.12.2026 | Entwicklungsstände vom 23.12.2026, vor dem Auslieferpaket | b13050 | Q4_K_M / **Q8_0** | 400 W | 621.40 | UD-Q4_K_XL, Revision ed6648be |
| Nachmessung, 1K und 8K | [R-5090-05](#r-5090-05) bis [R-5090-08](#r-5090-08) | RTX 5090 | 23.12.2026 | Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket | b13050 | Q4_K_M / Q4_K_M | 400 W | 621.40 | UD-Q4_K_XL, Revision ed6648be |
| Qwen4, Tabelle 1.1, «Schreiben, 1 Agent», Entwurfslängen von llama.cpp | [R-5090-09](#r-5090-09) | RTX 5090 | 23.12.2026 | Server von 0.1.0-beta.12 (gleicher Rechenstand für Qwen4 wie das Paket) | b13050 | MTP-Kopf der Datei / MTP mit 2 und 3 Tokens je Runde | 400 W | 621.40 | Qwen4-35B-A3B UD-Q4_K_XL |
| Qwen4, Tabelle 1.1, «Fertige Antwort 16K» sowie 8 und 16 Agents, Entwurfslängen von llama.cpp | [R-5090-10](#r-5090-10), [R-5090-11](#r-5090-11), [R-5090-12](#r-5090-12) | RTX 5090 | 23.12.2026 | Server von 0.1.0-beta.12 (gleicher Rechenstand für Qwen4 wie das Paket) | b13050 | MTP-Kopf der Datei / ohne Entwurf und MTP mit 2, 3, 5 und 7 Tokens je Runde | 400 W | 621.40 | Qwen4-35B-A3B UD-Q4_K_XL |
| «Wie in der App» | folgt mit den nächsten Messungen | RTX 5090, RTX A4000 | folgt mit den nächsten Messungen | folgt mit den nächsten Messungen | b13050 | folgt mit den nächsten Messungen | folgt mit den nächsten Messungen | folgt mit den nächsten Messungen | folgt mit den nächsten Messungen |
| Genauigkeit (KL, Top-1, Top-5) | folgt mit den nächsten Messungen | RTX PRO 6000 | folgt mit den nächsten Messungen | folgt mit den nächsten Messungen | b13050 | ohne Entwerfer | folgt mit den nächsten Messungen | folgt mit den nächsten Messungen | UD-Q4_K_XL, UD-IQ3_XXS, UD-Q3_K_XL |
| RTX 4070 Ti, Linux, Nachmessung mit allen Prozessoren, UD-Q3_K_XL auf 8, 10 und 12 GB (ersetzt die am 23.12.2026 zurückgezogenen Vergleiche, soweit nachgemessen) | [R-4070TI-01](#r-4070ti-01) bis [R-4070TI-12](#r-4070ti-12) | RTX 4070 Ti | 23.12.2026 | Entwicklungsbau von 0.1.0-beta.12 für Linux, 23.12.2026 | b13050 | je Zeile, siehe Lauf | – | 620.73.04 | UD-Q3_K_XL Revision 3260a77d, UD-Q4_K_XL ältere Fassung vom 04.12.2026 |

**Entwurfslänge von llama.cpp:** In allen Läufen dieser Seite schlug llama.cpp je Runde höchstens 7 Tokens vor (`--spec-draft-n-max 7`), mit dem DFlash-2-Entwerfer, mit und ohne `ngram-mod`. Kürzere Längen haben wir für Muse Glimmer nicht gemessen.

**RTX 5090, welcher Wert zählt (Regel vor der Nachmessung festgelegt):** je Zelle der kleinere Vorsprung aus dem Vergleich ab Werk (llama.cpp mit Q8_0) und der Nachmessung (Q4_K_M). Stammt der gezählte Wert aus dem Vergleich ab Werk, steht in der Tafel dessen Stand und Entwerfer, nicht «0.1.0-beta.12».

## Läufe

### R-A4000-01

Tempo-Paar, Reihe Durchsatz · RTX A4000 (16 GB) · Prompt 1K · Code · 23.12.2026, 07:43–07:50 MEZ

- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket, mit den Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0. llama.cpp b13050 mit `ngram-mod`, dieselbe Modelldatei. Beide mit dem DFlash-2-Entwerfer Q4_K_M.
- Karte: Leistungsgrenze 140 W, Treiber 621.40, Windows, kein Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, Revision ed6648be.
- Texte: acht Code-Texte (C1 bis C8), ein Durchgang.
- Zeilen der Tafel: Schreiben, ganze Antwort und Lesen nach 1K, Code.
- Rohdaten: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), Zeilen mit `series` = `throughput`, `prompt_size` = `1K`, `task_type` = `code` (8 Texte × 2 Programme).

### R-A4000-02

Tempo-Paar, Reihe Durchsatz · RTX A4000 (16 GB) · Prompt 1K · Fliesstext · 23.12.2026, 07:50–07:58 MEZ

- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket, mit den Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0. llama.cpp b13050 mit `ngram-mod`, dieselbe Modelldatei. Beide mit dem DFlash-2-Entwerfer Q4_K_M.
- Karte: Leistungsgrenze 140 W, Treiber 621.40, Windows, kein Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, Revision ed6648be.
- Texte: acht Fliesstext-Texte (T1 bis T8), ein Durchgang.
- Zeilen der Tafel: Schreiben, ganze Antwort und Lesen nach 1K, Fliesstext.
- Rohdaten: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), Zeilen mit `series` = `throughput`, `prompt_size` = `1K`, `task_type` = `prose` (8 Texte × 2 Programme).

### R-A4000-03

Tempo-Paar, Reihe Durchsatz · RTX A4000 (16 GB) · Prompt 8K · Code · 23.12.2026, 07:58–08:12 MEZ

- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket, mit den Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0. llama.cpp b13050 mit `ngram-mod`, dieselbe Modelldatei. Beide mit dem DFlash-2-Entwerfer Q4_K_M.
- Karte: Leistungsgrenze 140 W, Treiber 621.40, Windows, kein Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, Revision ed6648be.
- Texte: acht Code-Texte (C1 bis C8), ein Durchgang.
- Zeilen der Tafel: Schreiben, ganze Antwort und Lesen nach 8K, Code.
- Rohdaten: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), Zeilen mit `series` = `throughput`, `prompt_size` = `8K`, `task_type` = `code` (8 Texte × 2 Programme).

### R-A4000-04

Tempo-Paar, Reihe Durchsatz · RTX A4000 (16 GB) · Prompt 8K · Fliesstext · 23.12.2026, 08:12–08:27 MEZ

- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket, mit den Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0. llama.cpp b13050 mit `ngram-mod`, dieselbe Modelldatei. Beide mit dem DFlash-2-Entwerfer Q4_K_M.
- Karte: Leistungsgrenze 140 W, Treiber 621.40, Windows, kein Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, Revision ed6648be.
- Texte: acht Fliesstext-Texte (T1 bis T8), ein Durchgang.
- Zeilen der Tafel: Schreiben, ganze Antwort und Lesen nach 8K, Fliesstext.
- Rohdaten: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), Zeilen mit `series` = `throughput`, `prompt_size` = `8K`, `task_type` = `prose` (8 Texte × 2 Programme).

### R-A4000-05

Tempo-Paar, erstes sichtbares Zeichen · RTX A4000 (16 GB) · Prompt 1K · Code · 23.12.2026, 08:27–08:34 MEZ (in einem Ablauf mit [R-A4000-06](#r-a4000-06))

- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket, mit den Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0. llama.cpp b13050 mit `ngram-mod`, dieselbe Modelldatei. Beide mit dem DFlash-2-Entwerfer Q4_K_M.
- Karte: Leistungsgrenze 140 W, Treiber 621.40, Windows, kein Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, Revision ed6648be.
- Texte: acht Code-Texte (C1 bis C8), ein Durchgang.
- Zeilen der Tafel: erstes sichtbares Zeichen 1K, Code.
- Rohdaten: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), Zeilen mit `series` = `first visible character`, `prompt_size` = `1K`, `task_type` = `code` (8 Texte × 2 Programme).

### R-A4000-06

Tempo-Paar, erstes sichtbares Zeichen · RTX A4000 (16 GB) · Prompt 1K · Fliesstext · 23.12.2026, 08:27–08:34 MEZ (in einem Ablauf mit [R-A4000-05](#r-a4000-05))

- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket, mit den Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0. llama.cpp b13050 mit `ngram-mod`, dieselbe Modelldatei. Beide mit dem DFlash-2-Entwerfer Q4_K_M.
- Karte: Leistungsgrenze 140 W, Treiber 621.40, Windows, kein Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, Revision ed6648be.
- Texte: acht Fliesstext-Texte (T1 bis T8), ein Durchgang.
- Zeilen der Tafel: erstes sichtbares Zeichen 1K, Fliesstext.
- Rohdaten: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), Zeilen mit `series` = `first visible character`, `prompt_size` = `1K`, `task_type` = `prose` (8 Texte × 2 Programme).

### R-A4000-07

Tempo-Paar, erstes sichtbares Zeichen · RTX A4000 (16 GB) · Prompt 8K · Code · 23.12.2026, 08:34–08:44 MEZ

- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket, mit den Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0. llama.cpp b13050 mit `ngram-mod`, dieselbe Modelldatei. Beide mit dem DFlash-2-Entwerfer Q4_K_M.
- Karte: Leistungsgrenze 140 W, Treiber 621.40, Windows, kein Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, Revision ed6648be.
- Texte: acht Code-Texte (C1 bis C8), ein Durchgang.
- Zeilen der Tafel: erstes sichtbares Zeichen 8K, Code.
- Rohdaten: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), Zeilen mit `series` = `first visible character`, `prompt_size` = `8K`, `task_type` = `code` (8 Texte × 2 Programme).

### R-A4000-08

Tempo-Paar, erstes sichtbares Zeichen · RTX A4000 (16 GB) · Prompt 8K · Fliesstext · 23.12.2026, 08:44–08:55 MEZ

- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket, mit den Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0. llama.cpp b13050 mit `ngram-mod`, dieselbe Modelldatei. Beide mit dem DFlash-2-Entwerfer Q4_K_M.
- Karte: Leistungsgrenze 140 W, Treiber 621.40, Windows, kein Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, Revision ed6648be.
- Texte: acht Fliesstext-Texte (T1 bis T8), ein Durchgang.
- Zeilen der Tafel: erstes sichtbares Zeichen 8K, Fliesstext.
- Rohdaten: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), Zeilen mit `series` = `first visible character`, `prompt_size` = `8K`, `task_type` = `prose` (8 Texte × 2 Programme).

### R-5090-01

Vergleich ab Werk (llama.cpp mit dem Entwerfer Q8_0) · RTX 5090 · Prompt 1K · Code · 23.12.2026, 06:15–07:11 MEZ · drei Durchgänge

- Delta HydraGen: Entwicklungsstand vom 23.12.2026 vor dem Auslieferpaket. Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0, Entwerfer DFlash-2 Q4_K_M. llama.cpp b13050, dieselbe Modelldatei, Entwerfer Q8_0, mit und ohne `ngram-mod`; es zählt der für Delta strengere Weg.
- Karte: Leistungsgrenze 400 W, Treiber 621.40, Windows, Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, Revision ed6648be.
- Texte: acht Code-Texte (C1 bis C8), drei Durchgänge.
- Zeilen der Tafel: keine; die Tafel nimmt für diese Zelle die andere Messung (kleinerer Vorsprung).
- Rohdaten: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), Zeilen mit `series` = `default settings`, `prompt_size` = `1K`, `task_type` = `code`.

### R-5090-02

Vergleich ab Werk (llama.cpp mit dem Entwerfer Q8_0) · RTX 5090 · Prompt 1K · Fliesstext · 23.12.2026, 06:35–07:11 MEZ · drei Durchgänge

- Delta HydraGen: Entwicklungsstand vom 23.12.2026 vor dem Auslieferpaket. Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0, Entwerfer DFlash-2 Q4_K_M. llama.cpp b13050, dieselbe Modelldatei, Entwerfer Q8_0, mit und ohne `ngram-mod`; es zählt der für Delta strengere Weg.
- Karte: Leistungsgrenze 400 W, Treiber 621.40, Windows, Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, Revision ed6648be.
- Texte: acht Fliesstext-Texte (T1 bis T8), drei Durchgänge.
- Zeilen der Tafel: Lesen nach 1K, Fliesstext.
- Rohdaten: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), Zeilen mit `series` = `default settings`, `prompt_size` = `1K`, `task_type` = `prose`.

### R-5090-03

Vergleich ab Werk (llama.cpp mit dem Entwerfer Q8_0) · RTX 5090 · Prompt 8K · Code · 23.12.2026, 03:19–04:05 MEZ · drei Durchgänge

- Delta HydraGen: Entwicklungsstand vom 23.12.2026 vor dem Auslieferpaket. Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0, Entwerfer DFlash-2 Q4_K_M. llama.cpp b13050, dieselbe Modelldatei, Entwerfer Q8_0, mit `ngram-mod`.
- Karte: Leistungsgrenze 400 W, Treiber 621.40, Windows, Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, Revision ed6648be.
- Texte: acht Code-Texte (C1 bis C8), drei Durchgänge.
- Zeilen der Tafel: Lesen nach 8K, Code.
- Rohdaten: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), Zeilen mit `series` = `default settings`, `prompt_size` = `8K`, `task_type` = `code`.

### R-5090-04

Vergleich ab Werk (llama.cpp mit dem Entwerfer Q8_0) · RTX 5090 · Prompt 8K · Fliesstext · 23.12.2026, 03:14–04:00 MEZ · drei Durchgänge

- Delta HydraGen: Entwicklungsstand vom 23.12.2026 vor dem Auslieferpaket. Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0, Entwerfer DFlash-2 Q4_K_M. llama.cpp b13050, dieselbe Modelldatei, Entwerfer Q8_0, mit `ngram-mod`.
- Karte: Leistungsgrenze 400 W, Treiber 621.40, Windows, Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, Revision ed6648be.
- Texte: acht Fliesstext-Texte (T1 bis T8), drei Durchgänge.
- Zeilen der Tafel: Lesen nach 8K, Fliesstext.
- Rohdaten: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), Zeilen mit `series` = `default settings`, `prompt_size` = `8K`, `task_type` = `prose`.

### R-5090-05

Nachmessung (beide mit dem Entwerfer Q4_K_M) · RTX 5090 · Prompt 1K · Code · 23.12.2026, 10:49–11:06 MEZ · drei Durchgänge

- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket. Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0, Entwerfer DFlash-2 Q4_K_M. llama.cpp b13050, dieselbe Modelldatei, Entwerfer Q4_K_M, mit und ohne `ngram-mod`; es zählt der für Delta strengere Weg.
- Karte: Leistungsgrenze 400 W, Treiber 621.40, Windows, Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, Revision ed6648be.
- Texte: acht Code-Texte (C1 bis C8), drei Durchgänge.
- Zeilen der Tafel: Schreiben, ganze Antwort, Lesen nach 1K, Code.
- Rohdaten: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), Zeilen mit `series` = `repeat, same drafter file`, `prompt_size` = `1K`, `task_type` = `code`.

### R-5090-06

Nachmessung (beide mit dem Entwerfer Q4_K_M) · RTX 5090 · Prompt 1K · Fliesstext · 23.12.2026, 10:45–11:10 MEZ · drei Durchgänge

- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket. Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0, Entwerfer DFlash-2 Q4_K_M. llama.cpp b13050, dieselbe Modelldatei, Entwerfer Q4_K_M, mit und ohne `ngram-mod`; es zählt der für Delta strengere Weg.
- Karte: Leistungsgrenze 400 W, Treiber 621.40, Windows, Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, Revision ed6648be.
- Texte: acht Fliesstext-Texte (T1 bis T8), drei Durchgänge.
- Zeilen der Tafel: Schreiben, ganze Antwort nach 1K, Fliesstext.
- Rohdaten: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), Zeilen mit `series` = `repeat, same drafter file`, `prompt_size` = `1K`, `task_type` = `prose`.

### R-5090-07

Nachmessung (beide mit dem Entwerfer Q4_K_M) · RTX 5090 · Prompt 8K · Code · 23.12.2026, 11:10–11:31 MEZ · drei Durchgänge

- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket. Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0, Entwerfer DFlash-2 Q4_K_M. llama.cpp b13050, dieselbe Modelldatei, Entwerfer Q4_K_M, mit `ngram-mod`.
- Karte: Leistungsgrenze 400 W, Treiber 621.40, Windows, Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, Revision ed6648be.
- Texte: acht Code-Texte (C1 bis C8), drei Durchgänge.
- Zeilen der Tafel: Schreiben, ganze Antwort nach 8K, Code.
- Rohdaten: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), Zeilen mit `series` = `repeat, same drafter file`, `prompt_size` = `8K`, `task_type` = `code`.

### R-5090-08

Nachmessung (beide mit dem Entwerfer Q4_K_M) · RTX 5090 · Prompt 8K · Fliesstext · 23.12.2026, 11:14–11:36 MEZ · drei Durchgänge

- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12, gleicher Rechenstand wie das Paket. Servereinstellungen der App (N-Gramm-Gedächtnis an), Temperatur 0, Entwerfer DFlash-2 Q4_K_M. llama.cpp b13050, dieselbe Modelldatei, Entwerfer Q4_K_M, mit `ngram-mod`.
- Karte: Leistungsgrenze 400 W, Treiber 621.40, Windows, Bildschirm an dieser Karte.
- Modelldatei: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, Revision ed6648be.
- Texte: acht Fliesstext-Texte (T1 bis T8), drei Durchgänge.
- Zeilen der Tafel: Schreiben, ganze Antwort nach 8K, Fliesstext.
- Rohdaten: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), Zeilen mit `series` = `repeat, same drafter file`, `prompt_size` = `8K`, `task_type` = `prose`.

### R-5090-09

Nachmessung «Schreiben, 1 Agent» der Tabelle 1.1 · RTX 5090 · Qwen4-35B-A3B UD-Q4_K_XL · 23.12.2026, 15:08–15:14 MEZ

- Delta HydraGen: Server von 0.1.0-beta.12, für Qwen4 derselbe Rechenstand wie das Paket, mit MTP-Entwurf.
- llama.cpp b13050 mit dem MTP-Kopf der Datei (`--spec-type draft-mtp`), in zwei getrennten Paaren mit Delta: `--spec-draft-n-max 2` und ohne Angabe (Vorgabe 3).
- Aufbau wie am 18.12.2026 (Tabelle 1.1): dieselben vier Prompts, `-c 4096`, beide Programme auf denselben 16 logischen Prozessoren, Leistungsgrenze 400 W, Treiber 621.40, Windows. Folge Delta, llama.cpp, llama.cpp, Delta, Delta, llama.cpp, je Arm 3 gültige Läufe, Median.
- Ergebnis, zwei getrennte Paare: mit 2 Tokens je Runde Delta 476,4 gegen llama.cpp 249,3 Tok/s (1,91×); mit 3 (Vorgabe) Delta 475,6 gegen 244,2 (1,95×). Gezählt ist der schnellere Arm von llama.cpp: 1,91×.
- Längen über 3: in diesem Aufbau nicht gemessen. In einem Vorversuch mit anderen Prompts und demselben Server waren 5 und 7 Tokens je Runde langsamer als 2.
- Rohdaten: [R-5090-09.csv](R-5090-09.csv).

### R-5090-10

Nachmessung «Fertige Antwort 16K → 1 024 Tokens» der Tabelle 1.1 · RTX 5090 · Qwen4-35B-A3B UD-Q4_K_XL · 23.12.2026, 17:01–17:08 MEZ

- Delta HydraGen: Server von 0.1.0-beta.12, für Qwen4 derselbe Rechenstand wie das Paket, mit MTP-Entwurf.
- llama.cpp b13050 ohne Entwurf und mit dem MTP-Kopf der Datei (`--spec-type draft-mtp`) mit 2, 3, 5 und 7 Tokens je Runde (`--spec-draft-n-max`).
- Aufbau: je Arm 2 gezählte Läufe zu 3 Prompts von 16 384 Tokens (gedrehte Fassungen desselben Textes), 1 024 Tokens Antwort, Temperatur 0, davor ein ungezählter Aufwärmlauf von Delta (2,82 s), beide Programme auf denselben 16 logischen Prozessoren, Leistungsgrenze 400 W, Treiber 621.40, Windows. Anderes Messwerkzeug als am 18.12.2026.
- Ergebnis (Sekunden, kleiner ist besser): Delta 2,68 (2,65 und 2,70). llama.cpp mit 3 Tokens je Runde 5,01 (4,95 und 5,07), mit 2 Tokens 5,05, mit 5 Tokens 5,41, mit 7 Tokens 6,09, ohne Entwurf 6,67. Gezählt ist der schnellste Arm von llama.cpp: 1,87×.
- Rohdaten: [R-5090-10.csv](R-5090-10.csv). Die Spalte `gezaehlt` kennzeichnet den ungezählten Aufwärmlauf.

### R-5090-11

Nachmessung «8 Agents» und «16 Agents» der Tabelle 1.1 · RTX 5090 · Qwen4-35B-A3B UD-Q4_K_XL · 23.12.2026, 17:18–17:24 MEZ

- Delta HydraGen: Server von 0.1.0-beta.12, für Qwen4 derselbe Rechenstand wie das Paket, mit MTP-Entwurf, der während aller Anfragen hielt.
- llama.cpp b13050 ohne Entwurf und mit dem MTP-Kopf der Datei mit 2, 3, 5 und 7 Tokens je Runde.
- Aufbau: 8 bzw. 16 Anfragen gleichzeitig zu höchstens 256 Tokens, ein gezählter Lauf je Arm, Tokens aller Anfragen durch die Wanduhr, davor ein ungezählter Aufwärmlauf von Delta mit 8 Agents (923,7 Tok/s), beide Programme auf denselben 16 logischen Prozessoren, Leistungsgrenze 400 W, Treiber 621.40, Windows. Anderes Messwerkzeug als am 18.12.2026.
- Ergebnis (Tok/s aller Anfragen zusammen): 8 Agents Delta 906,3, llama.cpp ohne Entwurf 625,7 (1,45×), mit 2, 3, 5 und 7 Tokens je Runde 351,6, 315,0, 284,4 und 295,4. 16 Agents Delta 1 208,0, llama.cpp ohne Entwurf 864,7 (1,40×), mit Entwurf 354,6, 318,9, 297,1 und 224,2. Gezählt ist der schnellste Arm von llama.cpp, beide Male ohne Entwurf. In Tabelle 1.1 zählt dieser Lauf nur für «16 Agents», für «8 Agents» zählt R-5090-12.
- Am 18.12.2026 standen hier 1 321 gegen 730,6 und 1 706 gegen 946,2 Tok/s. Damals zählte nur die Zeit, in der alle Anfragen gleichzeitig schrieben, heute alle Tokens über die ganze Zeit, vom Absenden bis zur letzten Antwort. Gleich gerechnet wie heute ergäbe die Messung vom 18.12.2026 1 131 gegen 682 Tok/s (1,66×) und 1 358 gegen 879 Tok/s (1,55×). Der übrige Unterschied ist nicht geklärt, auch die Texte waren andere.
- Rohdaten: [R-5090-11.csv](R-5090-11.csv). Die Spalte `gezaehlt` kennzeichnet den ungezählten Aufwärmlauf.

### R-5090-12

Nachmessung «8 Agents» der Tabelle 1.1 im Aufbau vom 18.12.2026 · RTX 5090 · Qwen4-35B-A3B UD-Q4_K_XL · 23.12.2026, 17:37–17:39 MEZ

- Delta HydraGen: Server von 0.1.0-beta.12, für Qwen4 derselbe Rechenstand wie das Paket, mit MTP-Entwurf, der während aller Anfragen hielt.
- llama.cpp b13050 ohne Entwurf, sein schnellster Arm bei 8 Agents (siehe R-5090-11).
- Aufbau wie am 18.12.2026: dasselbe Messwerkzeug, Gespräch und Code je in einer eigenen Runde, danach geometrisch gemittelt, 256 Tokens je Antwort, gezählt die Zeit, in der alle Anfragen gleichzeitig schreiben. Beide Programme auf denselben 16 logischen Prozessoren, Leistungsgrenze 400 W, Treiber 621.40, Windows. Folge Delta, llama.cpp, llama.cpp, Delta, je Arm 2 gültige Läufe, Median.
- Ergebnis: Delta 1 291,9 Tok/s (1 282,9 und 1 301,0), llama.cpp 725,2 (722,9 und 727,5), 1,78×. Über die ganze Zeit vom Absenden bis zur letzten Antwort gerechnet, aus denselben Läufen: 1 108,0 gegen 676,3 (1,64×). Am 18.12.2026 standen hier 1 321 gegen 730,6 (1,81×).
- Rohdaten: [R-5090-12.csv](R-5090-12.csv).

### R-4070TI-01

Nachmessung mit allen Prozessoren · RTX 4070 Ti auf 8 192 MiB begrenzt (8 GB) · UD-Q3_K_XL · Schreiben · Code · 23.12.2026, Delta 11:36 MEZ, llama.cpp 15:20 MEZ (nicht abwechselnd)

- Modell: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, Revision 3260a77d. Ein Chat, `-c 20480`, Temperatur 0, 512 Tokens je Antwort, Median aus drei Aufträgen.
- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12 für Linux (23.12.2026), `-np 1 -c 20480 --reserve 4090 --entwurf mtp`.
- llama.cpp b13050, schnellste gefundene Einstellung für diese Zeile: MTP-Entwurf mit 2 Tokens je Runde, der schnellsten der gemessenen Längen 1, 2, 3, 4, 5 und 7, Expertencache 3 072 MiB, Prozessoranteil 0,75, `--spec-type draft-mtp --spec-draft-n-max 2 -cmoe --moe-cache-mib 3072 --load-mode none --moe-cache-cpu-share 0.75`. 12 Rechenfäden (seine Vorgabe).
- Rechner: AMD Ryzen 9 5900X, beide Programme auf den logischen Prozessoren 0–23, RAM auf 29,8 GiB begrenzt, PCIe Gen4 x16, Ubuntu, Treiber 620.73.04.
- Ergebnis: Delta 96,8, llama.cpp 104,5 (Tok/s); llama.cpp vorn (0,93×; je Auftrag 0,89–0,95). Mit seiner Vorgabe von 3 Tokens je Runde waren es 99,5 (0,97×).
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-01`.

### R-4070TI-02

Nachmessung mit allen Prozessoren · RTX 4070 Ti auf 8 192 MiB begrenzt (8 GB) · UD-Q3_K_XL · Schreiben · Fliesstext · 23.12.2026, Delta 11:36 MEZ, llama.cpp 12:59 MEZ (nicht abwechselnd)

- Modell: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, Revision 3260a77d. Ein Chat, `-c 20480`, Temperatur 0, 512 Tokens je Antwort, Median aus drei Aufträgen.
- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12 für Linux (23.12.2026), `-np 1 -c 20480 --reserve 4090 --entwurf mtp`.
- llama.cpp b13050, schnellste gefundene Einstellung für diese Zeile: ohne Entwurf, Expertencache 3 584 MiB, `-cmoe --moe-cache-mib 3584 --load-mode none`. 12 Rechenfäden (seine Vorgabe).
- Rechner: AMD Ryzen 9 5900X, beide Programme auf den logischen Prozessoren 0–23, RAM auf 29,8 GiB begrenzt, PCIe Gen4 x16, Ubuntu, Treiber 620.73.04.
- Ergebnis: Delta 87,1, llama.cpp 84,1 (Tok/s); gleichauf (1,04×; je Auftrag 0,96–1,04).
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-02`.

### R-4070TI-03

Nachmessung mit allen Prozessoren · RTX 4070 Ti auf 8 192 MiB begrenzt (8 GB) · UD-Q3_K_XL · Prompt mit 2K Tokens einlesen · 23.12.2026, Delta 11:36 MEZ, llama.cpp 13:40 MEZ (nicht abwechselnd)

- Modell: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, Revision 3260a77d. Ein Chat, `-c 20480`, Temperatur 0, 512 Tokens je Antwort, Median aus drei Aufträgen.
- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12 für Linux (23.12.2026), `-np 1 -c 20480 --reserve 4090 --entwurf mtp`.
- llama.cpp b13050, schnellste gefundene Einstellung für diese Zeile: ohne Entwurf, Expertencache 3 584 MiB, Prozessoranteil 0,95, `-cmoe --moe-cache-mib 3584 --load-mode none --moe-cache-cpu-share 0.95`. 12 Rechenfäden (seine Vorgabe).
- Rechner: AMD Ryzen 9 5900X, beide Programme auf den logischen Prozessoren 0–23, RAM auf 29,8 GiB begrenzt, PCIe Gen4 x16, Ubuntu, Treiber 620.73.04.
- Ergebnis: Delta 815, llama.cpp 795 (ms); gleichauf (0,98×).
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-03`.

### R-4070TI-04

Nachmessung mit allen Prozessoren · RTX 4070 Ti auf 10 240 MiB begrenzt (10 GB) · UD-Q3_K_XL · Schreiben · Code · 23.12.2026, Delta 11:26 MEZ, llama.cpp 15:19 MEZ (nicht abwechselnd)

- Modell: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, Revision 3260a77d. Ein Chat, `-c 20480`, Temperatur 0, 512 Tokens je Antwort, Median aus drei Aufträgen.
- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12 für Linux (23.12.2026), `-np 1 -c 20480 --reserve 2042 --entwurf mtp`.
- llama.cpp b13050, schnellste gefundene Einstellung für diese Zeile: MTP-Entwurf mit seiner Vorgabe von höchstens 3 Tokens je Runde, der schnellsten der gemessenen Längen 1, 2, 3, 4, 5 und 7, Expertencache 5 120 MiB, Prozessoranteil 0,75, `--spec-type draft-mtp -cmoe --moe-cache-mib 5120 --load-mode none --moe-cache-cpu-share 0.75`. 12 Rechenfäden (seine Vorgabe).
- Rechner: AMD Ryzen 9 5900X, beide Programme auf den logischen Prozessoren 0–23, RAM auf 29,8 GiB begrenzt, PCIe Gen4 x16, Ubuntu, Treiber 620.73.04.
- Ergebnis: Delta 115,7, llama.cpp 120,7 (Tok/s), der schnellere von zwei gleichen Läufen von llama.cpp (119,8 und 120,7); llama.cpp knapp vorn (0,96×; je Auftrag 0,91–1,02).
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-04`.

### R-4070TI-05

Nachmessung mit allen Prozessoren · RTX 4070 Ti auf 10 240 MiB begrenzt (10 GB) · UD-Q3_K_XL · Schreiben · Fliesstext · 23.12.2026, Delta 11:26 MEZ, llama.cpp 13:08 MEZ (nicht abwechselnd)

- Modell: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, Revision 3260a77d. Ein Chat, `-c 20480`, Temperatur 0, 512 Tokens je Antwort, Median aus drei Aufträgen.
- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12 für Linux (23.12.2026), `-np 1 -c 20480 --reserve 2042 --entwurf mtp`.
- llama.cpp b13050, schnellste gefundene Einstellung für diese Zeile: ohne Entwurf, Expertencache 5 632 MiB, `-cmoe --moe-cache-mib 5632 --load-mode none`. 12 Rechenfäden (seine Vorgabe).
- Rechner: AMD Ryzen 9 5900X, beide Programme auf den logischen Prozessoren 0–23, RAM auf 29,8 GiB begrenzt, PCIe Gen4 x16, Ubuntu, Treiber 620.73.04.
- Ergebnis: Delta 103,0, llama.cpp 90,8 (Tok/s); gleichauf (1,13×; je Auftrag 1,04–1,15; die Spannen berühren sich).
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-05`.

### R-4070TI-06

Nachmessung mit allen Prozessoren · RTX 4070 Ti auf 10 240 MiB begrenzt (10 GB) · UD-Q3_K_XL · Prompt mit 2K Tokens einlesen · 23.12.2026, Delta 11:26 MEZ, llama.cpp 13:08 MEZ (nicht abwechselnd)

- Modell: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, Revision 3260a77d. Ein Chat, `-c 20480`, Temperatur 0, 512 Tokens je Antwort, Median aus drei Aufträgen.
- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12 für Linux (23.12.2026), `-np 1 -c 20480 --reserve 2042 --entwurf mtp`.
- llama.cpp b13050, schnellste gefundene Einstellung für diese Zeile: ohne Entwurf, Expertencache 5 632 MiB, `-cmoe --moe-cache-mib 5632 --load-mode none`. 12 Rechenfäden (seine Vorgabe).
- Rechner: AMD Ryzen 9 5900X, beide Programme auf den logischen Prozessoren 0–23, RAM auf 29,8 GiB begrenzt, PCIe Gen4 x16, Ubuntu, Treiber 620.73.04.
- Ergebnis: Delta 569, llama.cpp 739 (ms); Delta 1,30× so schnell.
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-06`.

### R-4070TI-07

Nachmessung mit allen Prozessoren · RTX 4070 Ti (12 GB) · UD-Q3_K_XL · Schreiben · Code · 23.12.2026, Delta 11:46 MEZ, llama.cpp 13:45 MEZ (nicht abwechselnd)

- Modell: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, Revision 3260a77d. Ein Chat, `-c 20480`, Temperatur 0, 512 Tokens je Antwort, Median aus drei Aufträgen.
- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12 für Linux (23.12.2026), `-np 1 -c 20480 --entwurf mtp`.
- llama.cpp b13050, schnellste gefundene Einstellung für diese Zeile: MTP-Entwurf mit seiner Vorgabe von höchstens 3 Tokens je Runde, der schnellsten der gemessenen Längen 1, 2, 3, 4, 5 und 7, Expertencache 7 168 MiB, Prozessoranteil 0,75, `--spec-type draft-mtp -cmoe --moe-cache-mib 7168 --load-mode none --moe-cache-cpu-share 0.75`. 12 Rechenfäden (seine Vorgabe).
- Rechner: AMD Ryzen 9 5900X, beide Programme auf den logischen Prozessoren 0–23, RAM auf 31,0 GiB begrenzt, PCIe Gen4 x16, Ubuntu, Treiber 620.73.04.
- Ergebnis: Delta 141,4, llama.cpp 130,0 (Tok/s); Delta 1,09× so schnell (je Auftrag 1,08–1,11; llama.cpp mit MTP und 3 Tokens je Runde, der schnellsten Länge).
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-07`.

### R-4070TI-08

Nachmessung mit allen Prozessoren · RTX 4070 Ti (12 GB) · UD-Q3_K_XL · Schreiben · Fliesstext · 23.12.2026, Delta 11:46 MEZ, llama.cpp 13:17 MEZ (nicht abwechselnd)

- Modell: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, Revision 3260a77d. Ein Chat, `-c 20480`, Temperatur 0, 512 Tokens je Antwort, Median aus drei Aufträgen.
- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12 für Linux (23.12.2026), `-np 1 -c 20480 --entwurf mtp`.
- llama.cpp b13050, schnellste gefundene Einstellung für diese Zeile: ohne Entwurf, Expertencache 7 680 MiB, `-cmoe --moe-cache-mib 7680 --load-mode none`. 12 Rechenfäden (seine Vorgabe).
- Rechner: AMD Ryzen 9 5900X, beide Programme auf den logischen Prozessoren 0–23, RAM auf 31,0 GiB begrenzt, PCIe Gen4 x16, Ubuntu, Treiber 620.73.04.
- Ergebnis: Delta 119,7, llama.cpp 93,4 (Tok/s); Delta 1,28× so schnell (je Auftrag 1,18–1,33).
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-08`.

### R-4070TI-09

Nachmessung mit allen Prozessoren · RTX 4070 Ti (12 GB) · UD-Q3_K_XL · Prompt mit 2K Tokens einlesen · 23.12.2026, Delta 11:46 MEZ, llama.cpp 13:17 MEZ (nicht abwechselnd)

- Modell: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, Revision 3260a77d. Ein Chat, `-c 20480`, Temperatur 0, 512 Tokens je Antwort, Median aus drei Aufträgen.
- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12 für Linux (23.12.2026), `-np 1 -c 20480 --entwurf mtp`.
- llama.cpp b13050, schnellste gefundene Einstellung für diese Zeile: ohne Entwurf, Expertencache 7 680 MiB, `-cmoe --moe-cache-mib 7680 --load-mode none`. 12 Rechenfäden (seine Vorgabe).
- Rechner: AMD Ryzen 9 5900X, beide Programme auf den logischen Prozessoren 0–23, RAM auf 31,0 GiB begrenzt, PCIe Gen4 x16, Ubuntu, Treiber 620.73.04.
- Ergebnis: Delta 469, llama.cpp 702 (ms); Delta 1,50× so schnell.
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-09`.

### R-4070TI-10

Nachmessung mit allen Prozessoren · RTX 4070 Ti (12 GB) · UD-Q4_K_XL · Schreiben · Code · 23.12.2026, Delta 11:53 MEZ, llama.cpp 13:43 MEZ (nicht abwechselnd)

- Modell: Qwen4-35B-A3B, unsloth `UD-Q4_K_XL`, ältere Fassung vom 04.12.2026, Revision nicht festgehalten, Teil 1 sha256 `c70ce391…`, dieselbe Datei wie im Messprotokoll. Ein Chat, `-c 20480`, Temperatur 0, 512 Tokens je Antwort, Median aus drei Aufträgen.
- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12 für Linux (23.12.2026), `-np 1 -c 20480 --entwurf mtp`.
- llama.cpp b13050, schnellste gefundene Einstellung für diese Zeile: MTP-Entwurf mit seiner Vorgabe von höchstens 3 Tokens je Runde, der schnellsten der gemessenen Längen 1, 2, 3, 4, 5 und 7, Expertencache 6 912 MiB, Prozessoranteil 0,75, `--spec-type draft-mtp -cmoe --moe-cache-mib 6912 --load-mode none --moe-cache-cpu-share 0.75`. 12 Rechenfäden (seine Vorgabe).
- Rechner: AMD Ryzen 9 5900X, beide Programme auf den logischen Prozessoren 0–23, RAM auf 29,8 GiB begrenzt, PCIe Gen4 x16, Ubuntu, Treiber 620.73.04.
- Ergebnis: Delta 104,6, llama.cpp 113,6 (Tok/s); llama.cpp vorn (0,92×; je Auftrag 0,92–0,98).
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-10`.

### R-4070TI-11

Nachmessung mit allen Prozessoren · RTX 4070 Ti (12 GB) · UD-Q4_K_XL · Schreiben · Fliesstext · 23.12.2026, Delta 11:53 MEZ, llama.cpp 13:27 MEZ (nicht abwechselnd)

- Modell: Qwen4-35B-A3B, unsloth `UD-Q4_K_XL`, ältere Fassung vom 04.12.2026, Revision nicht festgehalten, Teil 1 sha256 `c70ce391…`, dieselbe Datei wie im Messprotokoll. Ein Chat, `-c 20480`, Temperatur 0, 512 Tokens je Antwort, Median aus drei Aufträgen.
- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12 für Linux (23.12.2026), `-np 1 -c 20480 --entwurf mtp`.
- llama.cpp b13050, schnellste gefundene Einstellung für diese Zeile: ohne Entwurf, Expertencache 7 680 MiB, `-cmoe --moe-cache-mib 7680 --load-mode none`. 12 Rechenfäden (seine Vorgabe).
- Rechner: AMD Ryzen 9 5900X, beide Programme auf den logischen Prozessoren 0–23, RAM auf 29,8 GiB begrenzt, PCIe Gen4 x16, Ubuntu, Treiber 620.73.04.
- Ergebnis: Delta 92,2, llama.cpp 86,3 (Tok/s); gleichauf (1,07×; je Auftrag 1,01–1,09; Spannen überlappen).
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-11`.

### R-4070TI-12

Nachmessung mit allen Prozessoren · RTX 4070 Ti (12 GB) · UD-Q4_K_XL · Prompt mit 2K Tokens einlesen · 23.12.2026, Delta 11:53 MEZ, llama.cpp 13:29 MEZ (nicht abwechselnd)

- Modell: Qwen4-35B-A3B, unsloth `UD-Q4_K_XL`, ältere Fassung vom 04.12.2026, Revision nicht festgehalten, Teil 1 sha256 `c70ce391…`, dieselbe Datei wie im Messprotokoll. Ein Chat, `-c 20480`, Temperatur 0, 512 Tokens je Antwort, Median aus drei Aufträgen.
- Delta HydraGen: Entwicklungsbau von 0.1.0-beta.12 für Linux (23.12.2026), `-np 1 -c 20480 --entwurf mtp`.
- llama.cpp b13050, schnellste gefundene Einstellung für diese Zeile: ohne Entwurf, Expertencache 7 680 MiB, Prozessoranteil 0,95, `-cmoe --moe-cache-mib 7680 --load-mode none --moe-cache-cpu-share 0.95`. 12 Rechenfäden (seine Vorgabe).
- Rechner: AMD Ryzen 9 5900X, beide Programme auf den logischen Prozessoren 0–23, RAM auf 29,8 GiB begrenzt, PCIe Gen4 x16, Ubuntu, Treiber 620.73.04.
- Ergebnis: Delta 636, llama.cpp 819 (ms); Delta 1,29× so schnell.
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-12`.
