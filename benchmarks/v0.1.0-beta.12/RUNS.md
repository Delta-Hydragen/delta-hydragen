# Runs 0.1.0-beta.12 – conditions per run

[Deutsch](RUNS.de.md)

The method is described in [MEASUREMENT_PROTOCOL.md](../../MEASUREMENT_PROTOCOL.md), section 11. This page lists only the conditions per run.

**Run IDs.** Every row of the tables in [README.md](README.md) names the run it comes from, for example [R-A4000-01](#r-a4000-01). An ID is made of `R`, the card and a two-digit number per card. It is fixed: it is never renumbered or reused, and a withdrawn run keeps its ID with a note. Each ID has its own section below; link to it as `RUNS.md#r-a4000-01`.

| Series | Runs | Card | Date measured | Delta HydraGen | llama.cpp | Draft model Delta / llama.cpp | Power limit | Driver | Model file |
|---|---|---|---|---|---|---|---|---|---|
| Speed pair, 1K and 8K, code and prose | [R-A4000-01](#r-a4000-01) to [R-A4000-08](#r-a4000-08) | RTX A4000 | 23 Dec 2026 | development build of 0.1.0-beta.12, same computation as the release package | b13050 | Q4_K_M / Q4_K_M | 140 W | 621.40 | UD-IQ3_XXS, revision ed6648be |
| Default-settings comparison, 1K and 8K, three passes | [R-5090-01](#r-5090-01) to [R-5090-04](#r-5090-04) | RTX 5090 | 23 Dec 2026 | development builds of 23 Dec 2026, before the release package | b13050 | Q4_K_M / **Q8_0** | 400 W | 621.40 | UD-Q4_K_XL, revision ed6648be |
| Re-measurement, 1K and 8K | [R-5090-05](#r-5090-05) to [R-5090-08](#r-5090-08) | RTX 5090 | 23 Dec 2026 | development build of 0.1.0-beta.12, same computation as the release package | b13050 | Q4_K_M / Q4_K_M | 400 W | 621.40 | UD-Q4_K_XL, revision ed6648be |
| Qwen4, table 1.1, “writing, 1 agent”, draft lengths of llama.cpp | [R-5090-09](#r-5090-09) | RTX 5090 | 23 Dec 2026 | server of 0.1.0-beta.12 (same computation for Qwen4 as the release package) | b13050 | MTP head of the file / MTP with 2 and 3 tokens per round | 400 W | 621.40 | Qwen4-35B-A3B UD-Q4_K_XL |
| Qwen4, table 1.1, “finished answer 16K” and 8 and 16 agents, draft lengths of llama.cpp | [R-5090-10](#r-5090-10), [R-5090-11](#r-5090-11), [R-5090-12](#r-5090-12) | RTX 5090 | 23 Dec 2026 | server of 0.1.0-beta.12 (same computation for Qwen4 as the release package) | b13050 | MTP head of the file / without draft and MTP with 2, 3, 5 and 7 tokens per round | 400 W | 621.40 | Qwen4-35B-A3B UD-Q4_K_XL |
| “As in the app” | follows with the next measurements | RTX 5090, RTX A4000 | follows with the next measurements | follows with the next measurements | b13050 | follows with the next measurements | follows with the next measurements | follows with the next measurements | follows with the next measurements |
| Accuracy (KL, top-1, top-5) | follows with the next measurements | RTX PRO 6000 | follows with the next measurements | follows with the next measurements | b13050 | no draft model | follows with the next measurements | follows with the next measurements | UD-Q4_K_XL, UD-IQ3_XXS, UD-Q3_K_XL |
| RTX 4070 Ti, Linux, re-measurement with all processors, UD-Q3_K_XL on 8, 10 and 12 GB (replaces the comparisons withdrawn on 23 Dec 2026 as far as re-measured) | [R-4070TI-01](#r-4070ti-01) to [R-4070TI-12](#r-4070ti-12) | RTX 4070 Ti | 23 Dec 2026 | development build of 0.1.0-beta.12 for Linux, 23 Dec 2026 | b13050 | per row, see run | – | 620.73.04 | UD-Q3_K_XL revision 3260a77d, UD-Q4_K_XL older version of 4 Dec 2026 |

**Draft length of llama.cpp:** in all runs on this page, llama.cpp suggested at most 7 tokens per round (`--spec-draft-n-max 7`), with the DFlash-2 drafter, with and without `ngram-mod`. We did not measure shorter lengths for Muse Glimmer.

**RTX 5090, which value counts (rule set before the re-measurement):** per cell the smaller lead of the default-settings comparison (llama.cpp with Q8_0) and the re-measurement (Q4_K_M). If the value counted comes from that comparison, the table names its build and draft model, not “0.1.0-beta.12”.

## Runs

### R-A4000-01

Speed pair, throughput series · RTX A4000 (16 GB) · 1K prompt · code · 23 Dec 2026, 07:43–07:50 CET

- Delta HydraGen: development build of 0.1.0-beta.12, same computation as the release package, with the app's server settings (n-gram memory on), temperature 0. llama.cpp b13050 with `ngram-mod`, same model file. Both with the DFlash-2 draft model Q4_K_M.
- Card: power limit 140 W, driver 621.40, Windows, no display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, revision ed6648be.
- Texts: eight code texts (C1 to C8), one pass.
- Rows in the table: writing, whole answer and reading after 1K, code.
- Raw data: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), rows with `series` = `throughput`, `prompt_size` = `1K`, `task_type` = `code` (8 texts × 2 programs).

### R-A4000-02

Speed pair, throughput series · RTX A4000 (16 GB) · 1K prompt · prose · 23 Dec 2026, 07:50–07:58 CET

- Delta HydraGen: development build of 0.1.0-beta.12, same computation as the release package, with the app's server settings (n-gram memory on), temperature 0. llama.cpp b13050 with `ngram-mod`, same model file. Both with the DFlash-2 draft model Q4_K_M.
- Card: power limit 140 W, driver 621.40, Windows, no display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, revision ed6648be.
- Texts: eight prose texts (T1 to T8), one pass.
- Rows in the table: writing, whole answer and reading after 1K, prose.
- Raw data: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), rows with `series` = `throughput`, `prompt_size` = `1K`, `task_type` = `prose` (8 texts × 2 programs).

### R-A4000-03

Speed pair, throughput series · RTX A4000 (16 GB) · 8K prompt · code · 23 Dec 2026, 07:58–08:12 CET

- Delta HydraGen: development build of 0.1.0-beta.12, same computation as the release package, with the app's server settings (n-gram memory on), temperature 0. llama.cpp b13050 with `ngram-mod`, same model file. Both with the DFlash-2 draft model Q4_K_M.
- Card: power limit 140 W, driver 621.40, Windows, no display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, revision ed6648be.
- Texts: eight code texts (C1 to C8), one pass.
- Rows in the table: writing, whole answer and reading after 8K, code.
- Raw data: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), rows with `series` = `throughput`, `prompt_size` = `8K`, `task_type` = `code` (8 texts × 2 programs).

### R-A4000-04

Speed pair, throughput series · RTX A4000 (16 GB) · 8K prompt · prose · 23 Dec 2026, 08:12–08:27 CET

- Delta HydraGen: development build of 0.1.0-beta.12, same computation as the release package, with the app's server settings (n-gram memory on), temperature 0. llama.cpp b13050 with `ngram-mod`, same model file. Both with the DFlash-2 draft model Q4_K_M.
- Card: power limit 140 W, driver 621.40, Windows, no display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, revision ed6648be.
- Texts: eight prose texts (T1 to T8), one pass.
- Rows in the table: writing, whole answer and reading after 8K, prose.
- Raw data: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), rows with `series` = `throughput`, `prompt_size` = `8K`, `task_type` = `prose` (8 texts × 2 programs).

### R-A4000-05

Speed pair, first visible character · RTX A4000 (16 GB) · 1K prompt · code · 23 Dec 2026, 08:27–08:34 CET (one sequence with [R-A4000-06](#r-a4000-06))

- Delta HydraGen: development build of 0.1.0-beta.12, same computation as the release package, with the app's server settings (n-gram memory on), temperature 0. llama.cpp b13050 with `ngram-mod`, same model file. Both with the DFlash-2 draft model Q4_K_M.
- Card: power limit 140 W, driver 621.40, Windows, no display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, revision ed6648be.
- Texts: eight code texts (C1 to C8), one pass.
- Rows in the table: first visible character 1K, code.
- Raw data: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), rows with `series` = `first visible character`, `prompt_size` = `1K`, `task_type` = `code` (8 texts × 2 programs).

### R-A4000-06

Speed pair, first visible character · RTX A4000 (16 GB) · 1K prompt · prose · 23 Dec 2026, 08:27–08:34 CET (one sequence with [R-A4000-05](#r-a4000-05))

- Delta HydraGen: development build of 0.1.0-beta.12, same computation as the release package, with the app's server settings (n-gram memory on), temperature 0. llama.cpp b13050 with `ngram-mod`, same model file. Both with the DFlash-2 draft model Q4_K_M.
- Card: power limit 140 W, driver 621.40, Windows, no display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, revision ed6648be.
- Texts: eight prose texts (T1 to T8), one pass.
- Rows in the table: first visible character 1K, prose.
- Raw data: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), rows with `series` = `first visible character`, `prompt_size` = `1K`, `task_type` = `prose` (8 texts × 2 programs).

### R-A4000-07

Speed pair, first visible character · RTX A4000 (16 GB) · 8K prompt · code · 23 Dec 2026, 08:34–08:44 CET

- Delta HydraGen: development build of 0.1.0-beta.12, same computation as the release package, with the app's server settings (n-gram memory on), temperature 0. llama.cpp b13050 with `ngram-mod`, same model file. Both with the DFlash-2 draft model Q4_K_M.
- Card: power limit 140 W, driver 621.40, Windows, no display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, revision ed6648be.
- Texts: eight code texts (C1 to C8), one pass.
- Rows in the table: first visible character 8K, code.
- Raw data: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), rows with `series` = `first visible character`, `prompt_size` = `8K`, `task_type` = `code` (8 texts × 2 programs).

### R-A4000-08

Speed pair, first visible character · RTX A4000 (16 GB) · 8K prompt · prose · 23 Dec 2026, 08:44–08:55 CET

- Delta HydraGen: development build of 0.1.0-beta.12, same computation as the release package, with the app's server settings (n-gram memory on), temperature 0. llama.cpp b13050 with `ngram-mod`, same model file. Both with the DFlash-2 draft model Q4_K_M.
- Card: power limit 140 W, driver 621.40, Windows, no display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, revision ed6648be.
- Texts: eight prose texts (T1 to T8), one pass.
- Rows in the table: first visible character 8K, prose.
- Raw data: [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), rows with `series` = `first visible character`, `prompt_size` = `8K`, `task_type` = `prose` (8 texts × 2 programs).

### R-5090-01

Default-settings comparison (llama.cpp with the Q8_0 draft model) · RTX 5090 · 1K prompt · code · 23 Dec 2026, 06:15–07:11 CET · three passes

- Delta HydraGen: development build of 23 Dec 2026 from before the release package. App's server settings (n-gram memory on), temperature 0, DFlash-2 draft model Q4_K_M. llama.cpp b13050, same model file, draft model Q8_0, with and without `ngram-mod`; the stricter of the two counts.
- Card: power limit 400 W, driver 621.40, Windows, display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, revision ed6648be.
- Texts: eight code texts (C1 to C8), three passes.
- Rows in the table: none; the table uses the other measurement for this cell (smaller lead).
- Raw data: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), rows with `series` = `default settings`, `prompt_size` = `1K`, `task_type` = `code`.

### R-5090-02

Default-settings comparison (llama.cpp with the Q8_0 draft model) · RTX 5090 · 1K prompt · prose · 23 Dec 2026, 06:35–07:11 CET · three passes

- Delta HydraGen: development build of 23 Dec 2026 from before the release package. App's server settings (n-gram memory on), temperature 0, DFlash-2 draft model Q4_K_M. llama.cpp b13050, same model file, draft model Q8_0, with and without `ngram-mod`; the stricter of the two counts.
- Card: power limit 400 W, driver 621.40, Windows, display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, revision ed6648be.
- Texts: eight prose texts (T1 to T8), three passes.
- Rows in the table: reading after 1K, prose.
- Raw data: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), rows with `series` = `default settings`, `prompt_size` = `1K`, `task_type` = `prose`.

### R-5090-03

Default-settings comparison (llama.cpp with the Q8_0 draft model) · RTX 5090 · 8K prompt · code · 23 Dec 2026, 03:19–04:05 CET · three passes

- Delta HydraGen: development build of 23 Dec 2026 from before the release package. App's server settings (n-gram memory on), temperature 0, DFlash-2 draft model Q4_K_M. llama.cpp b13050, same model file, draft model Q8_0, with `ngram-mod`.
- Card: power limit 400 W, driver 621.40, Windows, display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, revision ed6648be.
- Texts: eight code texts (C1 to C8), three passes.
- Rows in the table: reading after 8K, code.
- Raw data: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), rows with `series` = `default settings`, `prompt_size` = `8K`, `task_type` = `code`.

### R-5090-04

Default-settings comparison (llama.cpp with the Q8_0 draft model) · RTX 5090 · 8K prompt · prose · 23 Dec 2026, 03:14–04:00 CET · three passes

- Delta HydraGen: development build of 23 Dec 2026 from before the release package. App's server settings (n-gram memory on), temperature 0, DFlash-2 draft model Q4_K_M. llama.cpp b13050, same model file, draft model Q8_0, with `ngram-mod`.
- Card: power limit 400 W, driver 621.40, Windows, display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, revision ed6648be.
- Texts: eight prose texts (T1 to T8), three passes.
- Rows in the table: reading after 8K, prose.
- Raw data: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), rows with `series` = `default settings`, `prompt_size` = `8K`, `task_type` = `prose`.

### R-5090-05

Re-measurement (both Q4_K_M draft model) · RTX 5090 · 1K prompt · code · 23 Dec 2026, 10:49–11:06 CET · three passes

- Delta HydraGen: development build of 0.1.0-beta.12, same computation as the release package. App's server settings (n-gram memory on), temperature 0, DFlash-2 draft model Q4_K_M. llama.cpp b13050, same model file, draft model Q4_K_M, with and without `ngram-mod`; the stricter of the two counts.
- Card: power limit 400 W, driver 621.40, Windows, display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, revision ed6648be.
- Texts: eight code texts (C1 to C8), three passes.
- Rows in the table: writing, whole answer, reading after 1K, code.
- Raw data: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), rows with `series` = `repeat, same drafter file`, `prompt_size` = `1K`, `task_type` = `code`.

### R-5090-06

Re-measurement (both Q4_K_M draft model) · RTX 5090 · 1K prompt · prose · 23 Dec 2026, 10:45–11:10 CET · three passes

- Delta HydraGen: development build of 0.1.0-beta.12, same computation as the release package. App's server settings (n-gram memory on), temperature 0, DFlash-2 draft model Q4_K_M. llama.cpp b13050, same model file, draft model Q4_K_M, with and without `ngram-mod`; the stricter of the two counts.
- Card: power limit 400 W, driver 621.40, Windows, display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, revision ed6648be.
- Texts: eight prose texts (T1 to T8), three passes.
- Rows in the table: writing, whole answer after 1K, prose.
- Raw data: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), rows with `series` = `repeat, same drafter file`, `prompt_size` = `1K`, `task_type` = `prose`.

### R-5090-07

Re-measurement (both Q4_K_M draft model) · RTX 5090 · 8K prompt · code · 23 Dec 2026, 11:10–11:31 CET · three passes

- Delta HydraGen: development build of 0.1.0-beta.12, same computation as the release package. App's server settings (n-gram memory on), temperature 0, DFlash-2 draft model Q4_K_M. llama.cpp b13050, same model file, draft model Q4_K_M, with `ngram-mod`.
- Card: power limit 400 W, driver 621.40, Windows, display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, revision ed6648be.
- Texts: eight code texts (C1 to C8), three passes.
- Rows in the table: writing, whole answer after 8K, code.
- Raw data: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), rows with `series` = `repeat, same drafter file`, `prompt_size` = `8K`, `task_type` = `code`.

### R-5090-08

Re-measurement (both Q4_K_M draft model) · RTX 5090 · 8K prompt · prose · 23 Dec 2026, 11:14–11:36 CET · three passes

- Delta HydraGen: development build of 0.1.0-beta.12, same computation as the release package. App's server settings (n-gram memory on), temperature 0, DFlash-2 draft model Q4_K_M. llama.cpp b13050, same model file, draft model Q4_K_M, with `ngram-mod`.
- Card: power limit 400 W, driver 621.40, Windows, display on this card.
- Model file: unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, revision ed6648be.
- Texts: eight prose texts (T1 to T8), three passes.
- Rows in the table: writing, whole answer after 8K, prose.
- Raw data: [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), rows with `series` = `repeat, same drafter file`, `prompt_size` = `8K`, `task_type` = `prose`.

### R-5090-09

Re-measurement of “writing, 1 agent” in table 1.1 · RTX 5090 · Qwen4-35B-A3B UD-Q4_K_XL · 23 Dec 2026, 15:08–15:14 CET

- Delta HydraGen: server of 0.1.0-beta.12, for Qwen4 the same computation as the release package, with MTP draft.
- llama.cpp b13050 with the file's MTP head (`--spec-type draft-mtp`), in two separate pairs with Delta: `--spec-draft-n-max 2` and without the option (default 3).
- Setup as on 18 Dec 2026 (table 1.1): the same four prompts, `-c 4096`, both programs on the same 16 logical processors, power limit 400 W, driver 621.40, Windows. Order Delta, llama.cpp, llama.cpp, Delta, Delta, llama.cpp, 3 valid runs per arm, median.
- Result, two separate pairs: with 2 tokens per round Delta 476.4 against llama.cpp 249.3 tok/s (1.91×); with 3 (default) Delta 475.6 against 244.2 (1.95×). The faster llama.cpp arm counts: 1.91×.
- Lengths above 3: not measured in this setup. In a preliminary run with other prompts and the same server, 5 and 7 tokens per round were slower than 2.
- Raw data: [R-5090-09.csv](R-5090-09.csv).

### R-5090-10

Re-measurement of “finished answer 16K → 1,024 tokens” in table 1.1 · RTX 5090 · Qwen4-35B-A3B UD-Q4_K_XL · 23 Dec 2026, 17:01–17:08 CET

- Delta HydraGen: server of 0.1.0-beta.12, for Qwen4 the same computation as the release package, with MTP draft.
- llama.cpp b13050 without draft and with the file's MTP head (`--spec-type draft-mtp`) at 2, 3, 5 and 7 tokens per round (`--spec-draft-n-max`).
- Setup: 2 counted runs per arm of 3 prompts of 16,384 tokens (rotated versions of the same text), 1,024 tokens of answer, temperature 0, preceded by an uncounted warm-up run of Delta (2.82 s), both programs on the same 16 logical processors, power limit 400 W, driver 621.40, Windows. Different measuring tool than on 18 Dec 2026.
- Result (seconds, lower is better): Delta 2.68 (2.65 and 2.70). llama.cpp with 3 tokens per round 5.01 (4.95 and 5.07), with 2 tokens 5.05, with 5 tokens 5.41, with 7 tokens 6.09, without draft 6.67. The fastest llama.cpp arm counts: 1.87×.
- Raw data: [R-5090-10.csv](R-5090-10.csv). The column `gezaehlt` marks the uncounted warm-up run.

### R-5090-11

Re-measurement of “8 agents” and “16 agents” in table 1.1 · RTX 5090 · Qwen4-35B-A3B UD-Q4_K_XL · 23 Dec 2026, 17:18–17:24 CET

- Delta HydraGen: server of 0.1.0-beta.12, for Qwen4 the same computation as the release package, with MTP draft, which held during all requests.
- llama.cpp b13050 without draft and with the file's MTP head at 2, 3, 5 and 7 tokens per round.
- Setup: 8 or 16 requests at once of at most 256 tokens each, one counted run per arm, tokens of all requests over wall-clock time, preceded by an uncounted warm-up run of Delta with 8 agents (923.7 tok/s), both programs on the same 16 logical processors, power limit 400 W, driver 621.40, Windows. Different measuring tool than on 18 Dec 2026.
- Result (tok/s of all requests together): 8 agents Delta 906.3, llama.cpp without draft 625.7 (1.45×), with 2, 3, 5 and 7 tokens per round 351.6, 315.0, 284.4 and 295.4. 16 agents Delta 1,208.0, llama.cpp without draft 864.7 (1.40×), with draft 354.6, 318.9, 297.1 and 224.2. The fastest llama.cpp arm counts, both times without draft. In table 1.1 this run counts only for “16 agents”; for “8 agents” R-5090-12 counts.
- On 18 Dec 2026 this showed 1,321 against 730.6 and 1,706 against 946.2 tok/s. Back then only the time in which all requests were writing at once counted, today all tokens over the whole time, from sending to the last answer. Calculated the same way as today, the measurement of 18 Dec 2026 would give 1,131 against 682 tok/s (1.66×) and 1,358 against 879 tok/s (1.55×). The remaining difference is not explained; the texts were also different.
- Raw data: [R-5090-11.csv](R-5090-11.csv). The column `gezaehlt` marks the uncounted warm-up run.

### R-5090-12

Re-measurement of “8 agents” in table 1.1 in the setup of 18 Dec 2026 · RTX 5090 · Qwen4-35B-A3B UD-Q4_K_XL · 23 Dec 2026, 17:37–17:39 CET

- Delta HydraGen: server of 0.1.0-beta.12, for Qwen4 the same computation as the release package, with MTP draft, which held during all requests.
- llama.cpp b13050 without draft, its fastest arm at 8 agents (see R-5090-11).
- Setup as on 18 Dec 2026: the same measuring tool, conversation and code each in their own round, then the geometric mean, 256 tokens per answer, counting the time in which all requests write at once. Both programs on the same 16 logical processors, power limit 400 W, driver 621.40, Windows. Order Delta, llama.cpp, llama.cpp, Delta, 2 valid runs per arm, median.
- Result: Delta 1,291.9 tok/s (1,282.9 and 1,301.0), llama.cpp 725.2 (722.9 and 727.5), 1.78×. Calculated over the whole time from sending to the last answer, from the same runs: 1,108.0 against 676.3 (1.64×). On 18 Dec 2026 this showed 1,321 against 730.6 (1.81×).
- Raw data: [R-5090-12.csv](R-5090-12.csv).

### R-4070TI-01

Re-measurement with all processors · RTX 4070 Ti limited to 8,192 MiB (8 GB) · UD-Q3_K_XL · Writing · code · 23 Dec 2026, Delta 11:36 CET, llama.cpp 15:20 CET (not alternating)

- Model: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, revision 3260a77d. One chat, `-c 20480`, temperature 0, 512 tokens per answer, median of three jobs.
- Delta HydraGen: development build of 0.1.0-beta.12 for Linux (23 Dec 2026), `-np 1 -c 20480 --reserve 4090 --entwurf mtp`.
- llama.cpp b13050, fastest setting found for this row: MTP draft with 2 tokens per round, the fastest of the measured lengths 1, 2, 3, 4, 5 and 7, expert cache 3,072 MiB, CPU share 0.75, `--spec-type draft-mtp --spec-draft-n-max 2 -cmoe --moe-cache-mib 3072 --load-mode none --moe-cache-cpu-share 0.75`. 12 compute threads (its default).
- Computer: AMD Ryzen 9 5900X, both programs on logical processors 0–23, RAM limited to 29.8 GiB, PCIe Gen4 x16, Ubuntu, driver 620.73.04.
- Result: Delta 96.8, llama.cpp 104.5 (tok/s); llama.cpp ahead (0.93×; per job 0.89–0.95). With its default of 3 tokens per round it was 99.5 (0.97×).
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-01`.

### R-4070TI-02

Re-measurement with all processors · RTX 4070 Ti limited to 8,192 MiB (8 GB) · UD-Q3_K_XL · Writing · prose · 23 Dec 2026, Delta 11:36 CET, llama.cpp 12:59 CET (not alternating)

- Model: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, revision 3260a77d. One chat, `-c 20480`, temperature 0, 512 tokens per answer, median of three jobs.
- Delta HydraGen: development build of 0.1.0-beta.12 for Linux (23 Dec 2026), `-np 1 -c 20480 --reserve 4090 --entwurf mtp`.
- llama.cpp b13050, fastest setting found for this row: no draft, expert cache 3,584 MiB, `-cmoe --moe-cache-mib 3584 --load-mode none`. 12 compute threads (its default).
- Computer: AMD Ryzen 9 5900X, both programs on logical processors 0–23, RAM limited to 29.8 GiB, PCIe Gen4 x16, Ubuntu, driver 620.73.04.
- Result: Delta 87.1, llama.cpp 84.1 (tok/s); level (1.04×; per job 0.96–1.04).
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-02`.

### R-4070TI-03

Re-measurement with all processors · RTX 4070 Ti limited to 8,192 MiB (8 GB) · UD-Q3_K_XL · Reading a 2K-token prompt · 23 Dec 2026, Delta 11:36 CET, llama.cpp 13:40 CET (not alternating)

- Model: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, revision 3260a77d. One chat, `-c 20480`, temperature 0, 512 tokens per answer, median of three jobs.
- Delta HydraGen: development build of 0.1.0-beta.12 for Linux (23 Dec 2026), `-np 1 -c 20480 --reserve 4090 --entwurf mtp`.
- llama.cpp b13050, fastest setting found for this row: no draft, expert cache 3,584 MiB, CPU share 0.95, `-cmoe --moe-cache-mib 3584 --load-mode none --moe-cache-cpu-share 0.95`. 12 compute threads (its default).
- Computer: AMD Ryzen 9 5900X, both programs on logical processors 0–23, RAM limited to 29.8 GiB, PCIe Gen4 x16, Ubuntu, driver 620.73.04.
- Result: Delta 815, llama.cpp 795 (ms); level (0.98×).
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-03`.

### R-4070TI-04

Re-measurement with all processors · RTX 4070 Ti limited to 10,240 MiB (10 GB) · UD-Q3_K_XL · Writing · code · 23 Dec 2026, Delta 11:26 CET, llama.cpp 15:19 CET (not alternating)

- Model: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, revision 3260a77d. One chat, `-c 20480`, temperature 0, 512 tokens per answer, median of three jobs.
- Delta HydraGen: development build of 0.1.0-beta.12 for Linux (23 Dec 2026), `-np 1 -c 20480 --reserve 2042 --entwurf mtp`.
- llama.cpp b13050, fastest setting found for this row: MTP draft at its default of at most 3 tokens per round, the fastest of the measured lengths 1, 2, 3, 4, 5 and 7, expert cache 5,120 MiB, CPU share 0.75, `--spec-type draft-mtp -cmoe --moe-cache-mib 5120 --load-mode none --moe-cache-cpu-share 0.75`. 12 compute threads (its default).
- Computer: AMD Ryzen 9 5900X, both programs on logical processors 0–23, RAM limited to 29.8 GiB, PCIe Gen4 x16, Ubuntu, driver 620.73.04.
- Result: Delta 115.7, llama.cpp 120.7 (tok/s), the faster of two identical llama.cpp runs (119.8 and 120.7); llama.cpp slightly ahead (0.96×; per job 0.91–1.02).
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-04`.

### R-4070TI-05

Re-measurement with all processors · RTX 4070 Ti limited to 10,240 MiB (10 GB) · UD-Q3_K_XL · Writing · prose · 23 Dec 2026, Delta 11:26 CET, llama.cpp 13:08 CET (not alternating)

- Model: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, revision 3260a77d. One chat, `-c 20480`, temperature 0, 512 tokens per answer, median of three jobs.
- Delta HydraGen: development build of 0.1.0-beta.12 for Linux (23 Dec 2026), `-np 1 -c 20480 --reserve 2042 --entwurf mtp`.
- llama.cpp b13050, fastest setting found for this row: no draft, expert cache 5,632 MiB, `-cmoe --moe-cache-mib 5632 --load-mode none`. 12 compute threads (its default).
- Computer: AMD Ryzen 9 5900X, both programs on logical processors 0–23, RAM limited to 29.8 GiB, PCIe Gen4 x16, Ubuntu, driver 620.73.04.
- Result: Delta 103.0, llama.cpp 90.8 (tok/s); level (1.13×; per job 1.04–1.15; the ranges touch).
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-05`.

### R-4070TI-06

Re-measurement with all processors · RTX 4070 Ti limited to 10,240 MiB (10 GB) · UD-Q3_K_XL · Reading a 2K-token prompt · 23 Dec 2026, Delta 11:26 CET, llama.cpp 13:08 CET (not alternating)

- Model: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, revision 3260a77d. One chat, `-c 20480`, temperature 0, 512 tokens per answer, median of three jobs.
- Delta HydraGen: development build of 0.1.0-beta.12 for Linux (23 Dec 2026), `-np 1 -c 20480 --reserve 2042 --entwurf mtp`.
- llama.cpp b13050, fastest setting found for this row: no draft, expert cache 5,632 MiB, `-cmoe --moe-cache-mib 5632 --load-mode none`. 12 compute threads (its default).
- Computer: AMD Ryzen 9 5900X, both programs on logical processors 0–23, RAM limited to 29.8 GiB, PCIe Gen4 x16, Ubuntu, driver 620.73.04.
- Result: Delta 569, llama.cpp 739 (ms); Delta 1.30× as fast.
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-06`.

### R-4070TI-07

Re-measurement with all processors · RTX 4070 Ti (12 GB) · UD-Q3_K_XL · Writing · code · 23 Dec 2026, Delta 11:46 CET, llama.cpp 13:45 CET (not alternating)

- Model: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, revision 3260a77d. One chat, `-c 20480`, temperature 0, 512 tokens per answer, median of three jobs.
- Delta HydraGen: development build of 0.1.0-beta.12 for Linux (23 Dec 2026), `-np 1 -c 20480 --entwurf mtp`.
- llama.cpp b13050, fastest setting found for this row: MTP draft at its default of at most 3 tokens per round, the fastest of the measured lengths 1, 2, 3, 4, 5 and 7, expert cache 7,168 MiB, CPU share 0.75, `--spec-type draft-mtp -cmoe --moe-cache-mib 7168 --load-mode none --moe-cache-cpu-share 0.75`. 12 compute threads (its default).
- Computer: AMD Ryzen 9 5900X, both programs on logical processors 0–23, RAM limited to 31.0 GiB, PCIe Gen4 x16, Ubuntu, driver 620.73.04.
- Result: Delta 141.4, llama.cpp 130.0 (tok/s); Delta 1.09× as fast (per job 1.08–1.11; llama.cpp with MTP and 3 tokens per round, the fastest length).
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-07`.

### R-4070TI-08

Re-measurement with all processors · RTX 4070 Ti (12 GB) · UD-Q3_K_XL · Writing · prose · 23 Dec 2026, Delta 11:46 CET, llama.cpp 13:17 CET (not alternating)

- Model: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, revision 3260a77d. One chat, `-c 20480`, temperature 0, 512 tokens per answer, median of three jobs.
- Delta HydraGen: development build of 0.1.0-beta.12 for Linux (23 Dec 2026), `-np 1 -c 20480 --entwurf mtp`.
- llama.cpp b13050, fastest setting found for this row: no draft, expert cache 7,680 MiB, `-cmoe --moe-cache-mib 7680 --load-mode none`. 12 compute threads (its default).
- Computer: AMD Ryzen 9 5900X, both programs on logical processors 0–23, RAM limited to 31.0 GiB, PCIe Gen4 x16, Ubuntu, driver 620.73.04.
- Result: Delta 119.7, llama.cpp 93.4 (tok/s); Delta 1.28× as fast (per job 1.18–1.33).
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-08`.

### R-4070TI-09

Re-measurement with all processors · RTX 4070 Ti (12 GB) · UD-Q3_K_XL · Reading a 2K-token prompt · 23 Dec 2026, Delta 11:46 CET, llama.cpp 13:17 CET (not alternating)

- Model: Qwen4-35B-A3B, unsloth `UD-Q3_K_XL`, revision 3260a77d. One chat, `-c 20480`, temperature 0, 512 tokens per answer, median of three jobs.
- Delta HydraGen: development build of 0.1.0-beta.12 for Linux (23 Dec 2026), `-np 1 -c 20480 --entwurf mtp`.
- llama.cpp b13050, fastest setting found for this row: no draft, expert cache 7,680 MiB, `-cmoe --moe-cache-mib 7680 --load-mode none`. 12 compute threads (its default).
- Computer: AMD Ryzen 9 5900X, both programs on logical processors 0–23, RAM limited to 31.0 GiB, PCIe Gen4 x16, Ubuntu, driver 620.73.04.
- Result: Delta 469, llama.cpp 702 (ms); Delta 1.50× as fast.
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-09`.

### R-4070TI-10

Re-measurement with all processors · RTX 4070 Ti (12 GB) · UD-Q4_K_XL · Writing · code · 23 Dec 2026, Delta 11:53 CET, llama.cpp 13:43 CET (not alternating)

- Model: Qwen4-35B-A3B, unsloth `UD-Q4_K_XL`, older version of 4 Dec 2026, revision not recorded, part 1 sha256 `c70ce391…`, the same file as in the measurement protocol. One chat, `-c 20480`, temperature 0, 512 tokens per answer, median of three jobs.
- Delta HydraGen: development build of 0.1.0-beta.12 for Linux (23 Dec 2026), `-np 1 -c 20480 --entwurf mtp`.
- llama.cpp b13050, fastest setting found for this row: MTP draft at its default of at most 3 tokens per round, the fastest of the measured lengths 1, 2, 3, 4, 5 and 7, expert cache 6,912 MiB, CPU share 0.75, `--spec-type draft-mtp -cmoe --moe-cache-mib 6912 --load-mode none --moe-cache-cpu-share 0.75`. 12 compute threads (its default).
- Computer: AMD Ryzen 9 5900X, both programs on logical processors 0–23, RAM limited to 29.8 GiB, PCIe Gen4 x16, Ubuntu, driver 620.73.04.
- Result: Delta 104.6, llama.cpp 113.6 (tok/s); llama.cpp ahead (0.92×; per job 0.92–0.98).
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-10`.

### R-4070TI-11

Re-measurement with all processors · RTX 4070 Ti (12 GB) · UD-Q4_K_XL · Writing · prose · 23 Dec 2026, Delta 11:53 CET, llama.cpp 13:27 CET (not alternating)

- Model: Qwen4-35B-A3B, unsloth `UD-Q4_K_XL`, older version of 4 Dec 2026, revision not recorded, part 1 sha256 `c70ce391…`, the same file as in the measurement protocol. One chat, `-c 20480`, temperature 0, 512 tokens per answer, median of three jobs.
- Delta HydraGen: development build of 0.1.0-beta.12 for Linux (23 Dec 2026), `-np 1 -c 20480 --entwurf mtp`.
- llama.cpp b13050, fastest setting found for this row: no draft, expert cache 7,680 MiB, `-cmoe --moe-cache-mib 7680 --load-mode none`. 12 compute threads (its default).
- Computer: AMD Ryzen 9 5900X, both programs on logical processors 0–23, RAM limited to 29.8 GiB, PCIe Gen4 x16, Ubuntu, driver 620.73.04.
- Result: Delta 92.2, llama.cpp 86.3 (tok/s); level (1.07×; per job 1.01–1.09; ranges overlap).
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-11`.

### R-4070TI-12

Re-measurement with all processors · RTX 4070 Ti (12 GB) · UD-Q4_K_XL · Reading a 2K-token prompt · 23 Dec 2026, Delta 11:53 CET, llama.cpp 13:29 CET (not alternating)

- Model: Qwen4-35B-A3B, unsloth `UD-Q4_K_XL`, older version of 4 Dec 2026, revision not recorded, part 1 sha256 `c70ce391…`, the same file as in the measurement protocol. One chat, `-c 20480`, temperature 0, 512 tokens per answer, median of three jobs.
- Delta HydraGen: development build of 0.1.0-beta.12 for Linux (23 Dec 2026), `-np 1 -c 20480 --entwurf mtp`.
- llama.cpp b13050, fastest setting found for this row: no draft, expert cache 7,680 MiB, CPU share 0.95, `-cmoe --moe-cache-mib 7680 --load-mode none --moe-cache-cpu-share 0.95`. 12 compute threads (its default).
- Computer: AMD Ryzen 9 5900X, both programs on logical processors 0–23, RAM limited to 29.8 GiB, PCIe Gen4 x16, Ubuntu, driver 620.73.04.
- Result: Delta 636, llama.cpp 819 (ms); Delta 1.29× as fast.
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-12`.
