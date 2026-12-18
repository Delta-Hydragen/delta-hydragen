# Raw data

[Deutsch](#deutsch)

Excerpts from the measurement records behind [BENCHMARKS.md](BENCHMARKS.md). The procedure is described in
[MEASUREMENT_PROTOCOL.md](MEASUREMENT_PROTOCOL.md). Local paths, ports and internal identifiers have been removed; the command
lines keep every flag that affects the result.

| File | Content |
|---|---|
| [`RAW_DATA_rtx5090_2026-12-14_runs.csv`](RAW_DATA_rtx5090_2026-12-14_runs.csv) | RTX 5090, measured on 14 Dec 2026: every valid run of every row that uses the Delta server of 14 Dec 2026, both programs, three runs per program, with the median of each row. Prefill 512 and prefill 64K were measured again on 16 Dec 2026; the table shows the newer values. |
| [`RAW_DATA_rtx5090_2026-12-12_cells.csv`](RAW_DATA_rtx5090_2026-12-12_cells.csv) | RTX 5090, measured on 12 Dec 2026: the rows of this measurement (one run per cell). Cold load and the two rows "16K strictly cold" in table 1.1 still come from it (marked "preliminary"); the other rows were measured again later. |

Columns of [`RAW_DATA_rtx5090_2026-12-14_runs.csv`](RAW_DATA_rtx5090_2026-12-14_runs.csv):

- `start_local`: local start time of the run (CET).
- `program`: "Delta HydraGen (defaults)" = server with its default settings; "Delta HydraGen (draft off)" = started
  with `--entwurf aus` (only the row "16 agents", see footnote ⁵ of table 1.1 in BENCHMARKS.md); "llama.cpp b13050 (no draft)" and
  "llama.cpp b13050 (MTP draft)" = the two arms of llama.cpp. The table uses llama.cpp's better arm per row.
- `value`: result of the run; `median_of_3`: median of the three runs of this program.
- `other_programs_on_gpu_mib`: GPU memory used by other programs (mainly the display) at the start of the run.
- `command`: server command line without path, host and port. Both programs read the same two-part GGUF file; the
  first part is named, the second is loaded automatically.

The RTX 4070 Ti rows (Linux, 12 Dec 2026) are medians of 3 runs reported by the measurement on that machine; the
individual runs are not included here. The same holds for the rows measured on other days (13 to 18 Dec 2026); their
conditions are in the footnotes of the table.

---

## Deutsch

Auszüge aus den Messbelegen zu [BENCHMARKS.de.md](BENCHMARKS.de.md); das Verfahren steht in
[MEASUREMENT_PROTOCOL.de.md](MEASUREMENT_PROTOCOL.de.md). Lokale Pfade, Ports und interne Kennungen sind entfernt; die
Kommandozeilen enthalten alle Schalter, die das Ergebnis beeinflussen.

- [`RAW_DATA_rtx5090_2026-12-14_runs.csv`](RAW_DATA_rtx5090_2026-12-14_runs.csv): RTX 5090, gemessen am 14.12.2026, jeder gültige Lauf jeder Zeile mit dem
  Delta-Server vom 14.12.2026, beide Programme, je drei Läufe, dazu der Median jeder Zeile. Prefill 512 und Prefill 64K
  sind am 16.12.2026 neu gemessen; die Tabelle zeigt die neueren Werte.
- [`RAW_DATA_rtx5090_2026-12-12_cells.csv`](RAW_DATA_rtx5090_2026-12-12_cells.csv): RTX 5090, gemessen am 12.12.2026, die Zeilen dieser Messung (je Zelle ein Lauf).
  Laden kalt und die beiden Zeilen «16K streng kalt» in Tabelle 1.1 stammen noch daraus («vorläufig»); die übrigen
  Zeilen sind später neu gemessen.
- Spaltennamen und Werte sind englisch; Bedeutung wie oben im englischen Teil. «Delta HydraGen (draft off)» ist die
  Zeile «16 Agents» (Fussnote ⁵ der Tabelle 1.1 in BENCHMARKS.de.md).
- Die Zeilen der RTX 4070 Ti (Linux, 12.12.2026) sind Mediane aus 3 Läufen; die Einzelläufe liegen hier nicht bei.
  Ebenso die Zeilen von anderen Tagen (13. bis 18.12.2026); ihre Bedingungen stehen in den Fussnoten der Tabelle.
