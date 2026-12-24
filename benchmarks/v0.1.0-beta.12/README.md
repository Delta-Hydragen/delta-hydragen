# Benchmarks 0.1.0-beta.12 – Muse Glimmer 1.5 30B

[Deutsch](README.de.md)

Earlier measurements remain unchanged in `BENCHMARKS.md` in the main folder, each table with its own date and version.

| | RTX 5090 | RTX A4000 (16 GB) |
|---|---|---|
| Date measured | 23 Dec 2026 | 23 Dec 2026 |
| Delta HydraGen | development build of 0.1.0-beta.12, same computation as the release package; three reading rows from development builds of 23 Dec 2026 before the package ⁷ | development build of 0.1.0-beta.12, same computation as the release package |
| llama.cpp | b13050, same file, with and without `ngram-mod` | b13050, same file, with `ngram-mod` |
| DFlash-2 draft model | Delta Q4_K_M; llama.cpp Q4_K_M, in the first comparison Q8_0 ⁷ | both Q4_K_M |
| Power limit of the card | 400 W | 140 W |
| Driver | 621.40 | 621.40 |
| Operating system | Windows, display on this card | Windows, no display |
| Model file | unsloth `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`, revision ed6648be | unsloth `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, revision ed6648be |
| Method | [MEASUREMENT_PROTOCOL.md](../../MEASUREMENT_PROTOCOL.md), section 11 | same |
| Conditions per run | [RUNS.md](RUNS.md) | same |
| Raw data | [muse-glimmer-rtx-5090.csv](muse-glimmer-rtx-5090.csv), one row per text, pass and program, both measurements | [muse-glimmer-rtx-a4000.csv](muse-glimmer-rtx-a4000.csv), one row per text and program |

## Muse Glimmer 1.5 30B against llama.cpp – RTX 5090 and RTX A4000, one chat

New in 0.1.0-beta.12: Muse Glimmer 1.5 30B runs on Delta's own server. Measured with the app's server settings (Delta with n-gram memory switched on, otherwise no flags set by hand), but without randomness (see below) against llama.cpp b13050 with the same file. Both sides with the DFlash-2 draft model and with n-gram drafting from earlier answers (llama.cpp `--spec-type draft-dflash2,ngram-mod`). Draft file: Delta Q4_K_M by default; llama.cpp also Q4_K_M; on the RTX 5090 llama.cpp was first measured with Q8_0, and per cell the smaller lead counts ⁷. With a 1K prompt the faster of the two llama.cpp paths counts, with and without `ngram-mod` ¹. One chat, temperature 0, thinking “low”, 256 tokens of answer, eight texts per cell (code and prose separately), prompts of about 1,000 and 8,000 tokens. Every run with a freshly started server, Delta and llama.cpp alternating.

🟢 Delta ahead (the lower bound of the confidence interval is above zero as well) · ⚪ level (no proven difference) or preliminary · 🔴 llama.cpp ahead.

**Run:** the fixed ID of the run a row comes from. Its conditions, time and rows in the raw data are under that ID in [RUNS.md](RUNS.md).

**Preliminary for “writing”, “whole answer” and “first visible character”:** in these runs llama.cpp suggested at most 7 tokens per round. Shorter suggestions may be faster; we have not measured that for Glimmer yet. Until then these rows show ⚪ instead of 🟢. The rows for reading do not depend on the draft length.

**RTX 5090 (400 W), UD-Q4_K_XL, display on this card** – three passes with eight texts per cell

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor ³</th><th align="left" width="110">Run</th></tr></thead>
<tbody>
<tr><td align="left">Writing after 1K, code (tok/s) <i>(preliminary)</i></td><td align="right">213.7</td><td align="right">199.9</td><td align="right">⚪ 1.06×</td><td align="left"><a href="RUNS.md#r-5090-05">R-5090-05</a></td></tr>
<tr><td align="left">Writing after 1K, prose (tok/s) <i>(preliminary)</i></td><td align="right">132.9</td><td align="right">129.7</td><td align="right">⚪ 1.03×</td><td align="left"><a href="RUNS.md#r-5090-06">R-5090-06</a></td></tr>
<tr><td align="left">Writing after 8K, code (tok/s) <i>(preliminary)</i></td><td align="right">200.4</td><td align="right">181.1</td><td align="right">⚪ 1.09×</td><td align="left"><a href="RUNS.md#r-5090-07">R-5090-07</a></td></tr>
<tr><td align="left">Writing after 8K, prose (tok/s) <i>(preliminary)</i></td><td align="right">126.7</td><td align="right">120.5</td><td align="right">⚪ 1.05×</td><td align="left"><a href="RUNS.md#r-5090-08">R-5090-08</a></td></tr>
<tr><td align="left">Whole answer after 1K, code (tok/s of wall time) ² <i>(preliminary)</i></td><td align="right">164.2</td><td align="right">153.2</td><td align="right">⚪ 1.07×</td><td align="left"><a href="RUNS.md#r-5090-05">R-5090-05</a></td></tr>
<tr><td align="left">Whole answer after 1K, prose (tok/s of wall time) ² <i>(preliminary)</i></td><td align="right">112.1</td><td align="right">107.7</td><td align="right">⚪ 1.04×</td><td align="left"><a href="RUNS.md#r-5090-06">R-5090-06</a></td></tr>
<tr><td align="left">Whole answer after 8K, code (tok/s of wall time) ² <i>(preliminary)</i></td><td align="right">68.7</td><td align="right">64.2</td><td align="right">⚪ 1.07×</td><td align="left"><a href="RUNS.md#r-5090-07">R-5090-07</a></td></tr>
<tr><td align="left">Whole answer after 8K, prose (tok/s of wall time) ² <i>(preliminary)</i></td><td align="right">57.1</td><td align="right">54.2</td><td align="right">⚪ 1.06×</td><td align="left"><a href="RUNS.md#r-5090-08">R-5090-08</a></td></tr>
<tr><td align="left">Reading 1K, code (ms)</td><td align="right"><b>327</b></td><td align="right">341</td><td align="right">🟢 <b>1.04×</b></td><td align="left"><a href="RUNS.md#r-5090-05">R-5090-05</a></td></tr>
<tr><td align="left">Reading 1K, prose (ms) ⁷</td><td align="right"><b>327</b></td><td align="right">342</td><td align="right">🟢 <b>1.04×</b></td><td align="left"><a href="RUNS.md#r-5090-02">R-5090-02</a></td></tr>
<tr><td align="left">Reading 8K, code (ms) ⁷</td><td align="right"><b>2,403</b></td><td align="right">2,456</td><td align="right">🟢 <b>1.02×</b></td><td align="left"><a href="RUNS.md#r-5090-03">R-5090-03</a></td></tr>
<tr><td align="left">Reading 8K, prose (ms) ⁷</td><td align="right"><b>2,397</b></td><td align="right">2,461</td><td align="right">🟢 <b>1.03×</b></td><td align="left"><a href="RUNS.md#r-5090-04">R-5090-04</a></td></tr>
</tbody>
</table>

**RTX A4000 (16 GB), UD-IQ3_XXS, no display** – one run with eight texts per cell, development build of 0.1.0-beta.12 (same computation as the release package)

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor ³</th><th align="left" width="110">Run</th></tr></thead>
<tbody>
<tr><td align="left">Writing after 1K, code (tok/s) <i>(preliminary)</i></td><td align="right">56.5</td><td align="right">47.8</td><td align="right">⚪ 1.18×</td><td align="left"><a href="RUNS.md#r-a4000-01">R-A4000-01</a></td></tr>
<tr><td align="left">Writing after 1K, prose (tok/s) <i>(preliminary)</i></td><td align="right">38.0</td><td align="right">32.3</td><td align="right">⚪ 1.18×</td><td align="left"><a href="RUNS.md#r-a4000-02">R-A4000-02</a></td></tr>
<tr><td align="left">Writing after 8K, code (tok/s) ⁴ <i>(preliminary)</i></td><td align="right">56.8</td><td align="right">50.4</td><td align="right">⚪ 1.12×</td><td align="left"><a href="RUNS.md#r-a4000-03">R-A4000-03</a></td></tr>
<tr><td align="left">Writing after 8K, prose (tok/s) ⁴ <i>(preliminary)</i></td><td align="right">36.8</td><td align="right">31.9</td><td align="right">⚪ 1.16×</td><td align="left"><a href="RUNS.md#r-a4000-04">R-A4000-04</a></td></tr>
<tr><td align="left">Whole answer after 1K, code (tok/s of wall time) ² <i>(preliminary)</i></td><td align="right">42.1</td><td align="right">36.7</td><td align="right">⚪ 1.15×</td><td align="left"><a href="RUNS.md#r-a4000-01">R-A4000-01</a></td></tr>
<tr><td align="left">Whole answer after 1K, prose (tok/s of wall time) ² <i>(preliminary)</i></td><td align="right">30.8</td><td align="right">26.7</td><td align="right">⚪ 1.15×</td><td align="left"><a href="RUNS.md#r-a4000-02">R-A4000-02</a></td></tr>
<tr><td align="left">Whole answer after 8K, code (tok/s of wall time) ² <i>(preliminary)</i></td><td align="right">17.3</td><td align="right">15.8</td><td align="right">⚪ 1.09×</td><td align="left"><a href="RUNS.md#r-a4000-03">R-A4000-03</a></td></tr>
<tr><td align="left">Whole answer after 8K, prose (tok/s of wall time) ² <i>(preliminary)</i></td><td align="right">14.9</td><td align="right">13.4</td><td align="right">⚪ 1.12×</td><td align="left"><a href="RUNS.md#r-a4000-04">R-A4000-04</a></td></tr>
<tr><td align="left">Reading 1K, code (ms) ⁵</td><td align="right"><b>1,501</b></td><td align="right">1,530</td><td align="right">⚪ <b>1.02×</b></td><td align="left"><a href="RUNS.md#r-a4000-01">R-A4000-01</a></td></tr>
<tr><td align="left">Reading 1K, prose (ms) ⁵</td><td align="right"><b>1,519</b></td><td align="right">1,545</td><td align="right">⚪ <b>1.02×</b></td><td align="left"><a href="RUNS.md#r-a4000-02">R-A4000-02</a></td></tr>
<tr><td align="left">Reading 8K, code (ms)</td><td align="right"><b>10,134</b></td><td align="right">10,669</td><td align="right">🟢 <b>1.05×</b></td><td align="left"><a href="RUNS.md#r-a4000-03">R-A4000-03</a></td></tr>
<tr><td align="left">Reading 8K, prose (ms)</td><td align="right"><b>10,111</b></td><td align="right">10,667</td><td align="right">🟢 <b>1.06×</b></td><td align="left"><a href="RUNS.md#r-a4000-04">R-A4000-04</a></td></tr>
<tr><td align="left">First visible character 1K, code (ms) ⁶ <i>(preliminary)</i></td><td align="right">1,567</td><td align="right">1,637</td><td align="right">⚪ 1.04×</td><td align="left"><a href="RUNS.md#r-a4000-05">R-A4000-05</a></td></tr>
<tr><td align="left">First visible character 1K, prose (ms) ⁶ <i>(preliminary)</i></td><td align="right">1,576</td><td align="right">1,646</td><td align="right">⚪ 1.04×</td><td align="left"><a href="RUNS.md#r-a4000-06">R-A4000-06</a></td></tr>
<tr><td align="left">First visible character 8K, code (ms) ⁶ <i>(preliminary)</i></td><td align="right">10,205</td><td align="right">11,013</td><td align="right">⚪ 1.08×</td><td align="left"><a href="RUNS.md#r-a4000-07">R-A4000-07</a></td></tr>
<tr><td align="left">First visible character 8K, prose (ms) ⁶ <i>(preliminary)</i></td><td align="right">10,238</td><td align="right">10,989</td><td align="right">⚪ 1.07×</td><td align="left"><a href="RUNS.md#r-a4000-08">R-A4000-08</a></td></tr>
</tbody>
</table>

**On average, not for every text:** On the RTX A4000 Delta writes two of the eight texts at 8K code more slowly than llama.cpp (−8.7 and −2.8 %). On the RTX 5090 Delta writes these texts more slowly than llama.cpp: at 1K code C2 (−8.0 %) and C5 (−10.1 %), at 1K prose T3 (−1.8 %), T5 (−1.5 %) and T7 (−9.9 %), at 8K code C2 (−2.7 %) and C8 (−5.8 %), at 8K prose T3 (−0.4 %), T5 (−5.0 %) and T6 (−0.1 %).

¹ With a 1K prompt llama.cpp was measured on the RTX 5090 in two ways, with and without `ngram-mod`. For writing and the whole answer the faster of the two counts per cell, for reading the one stricter for Delta. The two ways are at most 1.8 % apart (reading 1K prose, re-measurement), elsewhere less than 1 %. The RTX A4000 was measured only against llama.cpp with `ngram-mod` (rule set before the run).

² Whole answer: answer tokens divided by the time from the request to the last token, reading the prompt included.

³ Tok/s are arithmetic, times geometric means over eight texts. The factor is the geometric mean of the factors per text. It may therefore differ in the last digit from the quotient of the averages shown. Green only if the lower bound of the 95 % range is above 1; the range uses the t-distribution over the eight per-text factors. RTX 5090: three passes. For the values shown, each text counts with the median of its three passes; for the factor, each text counts with the median of the factors of the three passes.

⁴ With long prompts on 16 GB cards, Delta saves the state of the chat in system memory once per answer, after about 128 tokens. Writing pauses for about 0.2 s, with llama.cpp 0.07 s. In return, a further question in the same chat starts after about 0.4 s instead of 7 to 9 s. Shorter answers, including the thinking part, do not pause as long as only one chat is running. The values with 32 tokens in the raw data were measured with a build that already saved after 16 tokens. They do not apply to 0.1.0-beta.12 and will be measured again.

⁵ Level: the small lead comes almost entirely from the first text after the start. From the second text on, both programs are within 0.6 %.

⁶ One run with eight texts per cell. Measured at the program sending the request, including thinking text, in separate starts. The difference to the reading time is therefore not the waiting time afterwards. Not measured for the RTX 5090.

⁷ RTX 5090, which value counts (rule set before the re-measurement): llama.cpp was measured twice, first with the draft file Q8_0 against development builds of 23 Dec 2026 from before the release package (default-settings comparison), then with Q4_K_M like Delta against the development build of 0.1.0-beta.12 (re-measurement). Per cell and measure the smaller lead of the two counts; the column “Run” names the run. Writing and whole answer come from the re-measurement throughout, reading at 1K prose and at 8K from the first comparison (rows marked ⁷).

Part B “as in the app” follows with the next measurements.
