# Raw data

[Deutsch](#deutsch)

Excerpts from the measurement records behind [BENCHMARKS.md](BENCHMARKS.md). The procedure is described in
[MEASUREMENT_PROTOCOL.md](MEASUREMENT_PROTOCOL.md). Local paths, ports and internal identifiers have been removed; the command
lines keep every flag that affects the result.

Table 1.1 now shows the measurement of 18 Dec 2026 with the server shipped with 0.1.0-beta.8 (procedure:
[MEASUREMENT_PROTOCOL.md](MEASUREMENT_PROTOCOL.md), section 10); its individual runs are not included here. The two
files below belong to the earlier measurements of table 1.1.

| File | Content |
|---|---|
| [`RAW_DATA_rtx5090_2026-12-14_runs.csv`](RAW_DATA_rtx5090_2026-12-14_runs.csv) | RTX 5090, measured on 14 Dec 2026: every valid run of every row that uses the Delta server of 14 Dec 2026, both programs, three runs per program, with the median of each row. Table 1.1 showed these values until 18 Dec 2026 (prefill 512 and prefill 64K from 16 Dec 2026). |
| [`RAW_DATA_rtx5090_2026-12-12_cells.csv`](RAW_DATA_rtx5090_2026-12-12_cells.csv) | RTX 5090, measured on 12 Dec 2026: the rows of this measurement (one run per cell). All of them were measured again later, last on 18 Dec 2026. |

Columns of [`RAW_DATA_rtx5090_2026-12-14_runs.csv`](RAW_DATA_rtx5090_2026-12-14_runs.csv):

- `start_local`: local start time of the run (CET).
- `program`: "Delta HydraGen (defaults)" = server with its default settings; "Delta HydraGen (draft off)" = started
  with `--entwurf aus` (only the row "16 agents" on 14 Dec 2026); "llama.cpp b13050 (no draft)" and
  "llama.cpp b13050 (MTP draft)" = the two arms of llama.cpp. The table uses llama.cpp's better arm per row.
- `value`: result of the run; `median_of_3`: median of the three runs of this program.
- `other_programs_on_gpu_mib`: GPU memory used by other programs (mainly the display) at the start of the run.
- `command`: server command line without path, host and port. Both programs read the same two-part GGUF file; the
  first part is named, the second is loaded automatically.

The RTX 4070 Ti rows (Linux, 12 Dec 2026) are medians of 3 runs reported by the measurement on that machine; the
individual runs are not included here. These rows were withdrawn on 23 Dec 2026 (see table 1.2 in the benchmarks). The runs are also missing for the rows measured on other days (13 to 18 Dec 2026); their
conditions are in the footnotes of the table. The runs behind table 1.10 (23 Dec 2026) are not included either; their
conditions are in section 11 of the [measurement protocol](MEASUREMENT_PROTOCOL.md). The individual runs behind tables 1.11 and 1.12
(30 Dec 2026, 0.1.0-beta.13) are in CSV files next to those tables, one row per cell, run and program:
[GB10](benchmarks/v0.1.0-beta.13/qwen4-gb10.csv), [RTX 5090](benchmarks/v0.1.0-beta.13/qwen4-rtx-5090.csv),
[RTX A4000](benchmarks/v0.1.0-beta.13/qwen4-rtx-a4000.csv), [RTX PRO 6000](benchmarks/v0.1.0-beta.13/qwen4-rtx-pro-6000.csv),
[RTX 4070 Ti](benchmarks/v0.1.0-beta.13/qwen4-rtx-4070-ti.csv); their conditions are in section 12 of the
[measurement protocol](MEASUREMENT_PROTOCOL.md) and in [RUNS](benchmarks/v0.1.0-beta.13/RUNS.md).

---

## Deutsch

Auszüge aus den Messbelegen zu [BENCHMARKS.de.md](BENCHMARKS.de.md); das Verfahren steht in
[MEASUREMENT_PROTOCOL.de.md](MEASUREMENT_PROTOCOL.de.md). Lokale Pfade, Ports und interne Kennungen sind entfernt; die
Kommandozeilen enthalten alle Schalter, die das Ergebnis beeinflussen.

Tabelle 1.1 zeigt jetzt die Messung vom 18.12.2026 mit dem Server, der mit 0.1.0-beta.8 ausgeliefert wird (Verfahren:
[MEASUREMENT_PROTOCOL.de.md](MEASUREMENT_PROTOCOL.de.md), Abschnitt 10); ihre Einzelläufe liegen hier nicht bei. Die
beiden Dateien unten gehören zu den früheren Messungen der Tabelle 1.1.

- [`RAW_DATA_rtx5090_2026-12-14_runs.csv`](RAW_DATA_rtx5090_2026-12-14_runs.csv): RTX 5090, gemessen am 14.12.2026, jeder gültige Lauf jeder Zeile mit dem
  Delta-Server vom 14.12.2026, beide Programme, je drei Läufe, dazu der Median jeder Zeile. Tabelle 1.1 zeigte diese
  Werte bis zum 18.12.2026 (Prefill 512 und Prefill 64K vom 16.12.2026).
- [`RAW_DATA_rtx5090_2026-12-12_cells.csv`](RAW_DATA_rtx5090_2026-12-12_cells.csv): RTX 5090, gemessen am 12.12.2026, die Zeilen dieser Messung (je Zelle ein Lauf).
  Alle sind später neu gemessen, zuletzt am 18.12.2026.
- Spaltennamen und Werte sind englisch; Bedeutung wie oben im englischen Teil. «Delta HydraGen (draft off)» ist die
  Zeile «16 Agents» vom 14.12.2026.
- Die Zeilen der RTX 4070 Ti (Linux, 12.12.2026) sind Mediane aus 3 Läufen; die Einzelläufe liegen hier nicht bei.
  Diese Zeilen sind am 23.12.2026 zurückgezogen (Tabelle 1.2 der Messwerte). Die Einzelläufe fehlen auch für die Zeilen von anderen Tagen (13. bis 18.12.2026); ihre Bedingungen stehen in den Fussnoten der Tabelle. Auch die
  Läufe hinter Tabelle 1.10 (23.12.2026) liegen nicht bei; ihre Bedingungen stehen in Abschnitt 11 des
  [Messprotokolls](MEASUREMENT_PROTOCOL.de.md). Die Einzelläufe hinter den Tabellen 1.11 und 1.12 (30.12.2026, 0.1.0-beta.13) liegen als CSV neben
  diesen Tabellen, eine Zeile je Zelle, Lauf und Programm: [GB10](benchmarks/v0.1.0-beta.13/qwen4-gb10.csv),
  [RTX 5090](benchmarks/v0.1.0-beta.13/qwen4-rtx-5090.csv), [RTX A4000](benchmarks/v0.1.0-beta.13/qwen4-rtx-a4000.csv),
  [RTX PRO 6000](benchmarks/v0.1.0-beta.13/qwen4-rtx-pro-6000.csv), [RTX 4070 Ti](benchmarks/v0.1.0-beta.13/qwen4-rtx-4070-ti.csv); ihre
  Bedingungen stehen in Abschnitt 12 des [Messprotokolls](MEASUREMENT_PROTOCOL.de.md) und in [RUNS](benchmarks/v0.1.0-beta.13/RUNS.de.md).
