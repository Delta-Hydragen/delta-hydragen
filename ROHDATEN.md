# Raw data

[Deutsch](#deutsch)

Excerpts from the measurement records behind [MESSWERTE.md](MESSWERTE.md). The procedure is described in
[MESSPROTOKOLL.md](MESSPROTOKOLL.md). Local paths, ports and internal identifiers have been removed; the command
lines keep every flag that affects the result.

| File | Content |
|---|---|
| [`ROHDATEN_rtx5090_2026-12-14_runs.csv`](ROHDATEN_rtx5090_2026-12-14_runs.csv) | RTX 5090, measured on 14 Dec 2026: every valid run of every row that uses the Delta server of 14 Dec 2026, both programs, three runs per program, with the median that appears in the table. |
| [`ROHDATEN_rtx5090_2026-12-12_cells.csv`](ROHDATEN_rtx5090_2026-12-12_cells.csv) | RTX 5090, measured on 12 Dec 2026: the rows that still come from this measurement (one run per cell, marked "preliminary" in the table). |

Columns of [`ROHDATEN_rtx5090_2026-12-14_runs.csv`](ROHDATEN_rtx5090_2026-12-14_runs.csv):

- `start_local`: local start time of the run (CET).
- `program`: "Delta HydraGen (defaults)" = server with its default settings; "Delta HydraGen (draft off)" = started
  with `--entwurf aus` (only the row "16 agents", see footnote ² in MESSWERTE.md); "llama.cpp b13050 (no draft)" and
  "llama.cpp b13050 (MTP draft)" = the two arms of llama.cpp. The table uses llama.cpp's better arm per row.
- `value`: result of the run; `median_of_3`: median of the three runs of this program.
- `other_programs_on_gpu_mib`: GPU memory used by other programs (mainly the display) at the start of the run.
- `command`: server command line without path, host and port. Both programs read the same two-part GGUF file; the
  first part is named, the second is loaded automatically.

The RTX 4070 Ti rows (Linux, 12 Dec 2026) are medians of 3 runs reported by the measurement on that machine; the
individual runs are not included here.

---

## Deutsch

Auszüge aus den Messbelegen zu [MESSWERTE.de.md](MESSWERTE.de.md); das Verfahren steht in
[MESSPROTOKOLL.de.md](MESSPROTOKOLL.de.md). Lokale Pfade, Ports und interne Kennungen sind entfernt; die
Kommandozeilen enthalten alle Schalter, die das Ergebnis beeinflussen.

- [`ROHDATEN_rtx5090_2026-12-14_runs.csv`](ROHDATEN_rtx5090_2026-12-14_runs.csv): RTX 5090, gemessen am 14.12.2026, jeder gültige Lauf jeder Zeile mit dem
  Delta-Server vom 14.12.2026, beide Programme, je drei Läufe, dazu der Median aus der Tabelle.
- [`ROHDATEN_rtx5090_2026-12-12_cells.csv`](ROHDATEN_rtx5090_2026-12-12_cells.csv): RTX 5090, gemessen am 12.12.2026, die Zeilen, die noch aus dieser Messung stammen (je
  Zelle ein Lauf, in der Tabelle «vorläufig»).
- Spaltennamen und Werte sind englisch; Bedeutung wie oben im englischen Teil.
- Die Zeilen der RTX 4070 Ti (Linux, 12.12.2026) sind Mediane aus 3 Läufen; die Einzelläufe liegen hier nicht bei.
