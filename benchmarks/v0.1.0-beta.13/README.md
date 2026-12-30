# Benchmarks 0.1.0-beta.13 – Qwen4-35B-A3B and Muse Glimmer 1.5 30B

[Deutsch](README.de.md)

Earlier measurements remain unchanged in `BENCHMARKS.md` in the main folder, each table with its own date and version.

| | NVIDIA DGX Spark (GB10) | RTX 5090 | RTX A4000 (16 GB) | RTX PRO 6000 | RTX 4070 Ti (12 GB) |
|---|---|---|---|---|---|
| Date measured | 30 Dec 2026 | 30 Dec 2026 | 30 Dec 2026 | 30 Dec 2026 | 30 Dec 2026 |
| Delta-HydraGen | development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings, MTP draft | same | development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026; it differs from that of 29 Dec 2026 only in the check of the FP4 option), default settings, MTP draft | as on the RTX A4000 | as on the RTX A4000 |
| llama.cpp | `3e9bf4a` (master of 29 Dec 2026), own CUDA build, MTP draft (`--spec-type draft-mtp`, its default draft length) | same | same, plus its expert cache (`--moe-cache-fit`) | as on the DGX Spark | as on the RTX A4000 |
| Model files | unsloth `Qwen4-35B-A3B-UD-Q4_K_XL.gguf` (two parts) and the MTP head `mtp-Qwen4-35B-A3B-Q8_0.gguf`, the same files for both programs | same | same | same | same |
| Machine | ASUS Ascent GX10 (NVIDIA DGX Spark class, GB10 chip), 121 GiB memory shared by processor and graphics, 20 cores, Ubuntu 24.04.5 LTS, driver 580.196.07 | AMD Ryzen 9 9950X3D2, 192 GB RAM, Windows 11, driver 621.40, PCIe Gen5 x16, display on this card | same machine as the RTX 5090, PCIe 3.0 x4 slot, no display | AMD Ryzen Threadripper PRO 9965WX (24 cores), 246 GiB RAM, Ubuntu 26.04.1 LTS, driver 620.73.04, PCIe Gen5 x16, no display; one of two RTX PRO 6000 used | AMD Ryzen 9 5900X (12 cores), 121 GiB RAM, Ubuntu 26.04.1 LTS, driver 620.73.04, PCIe Gen4 x16 |
| Power limit of the card | not set by us | 400 W | 140 W | 400 W (as set on the machine; default 600 W) | 285 W (default) |
| Processors per program | all 20 cores | logical processors 16 to 31 | logical processors 16 to 31 | all 48 logical processors | all 24 logical processors |
| Method | [MEASUREMENT_PROTOCOL.md](../../MEASUREMENT_PROTOCOL.md), section 12 | same | same | same | same |
| Conditions per run | [RUNS.md](RUNS.md) | same | same | same | same |
| Raw data | [qwen4-gb10.csv](qwen4-gb10.csv) | [qwen4-rtx-5090.csv](qwen4-rtx-5090.csv) | [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv) | [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv) | [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv) |

## Measured again with llama.cpp's best setting – RTX 5090 (600 W), RTX PRO 6000, NVIDIA DGX Spark, Intel Arc Pro B70

Measured on 30 Dec 2026, one chat, no prompt cache, seed 42, temperature 0.7, top_p 0.8, thinking off (Glimmer:
`reasoning_effort: low`). Code and prose separately. For llama.cpp `3e9bf4a` each cell counts its fastest measured setting:
draft length 3, 5 or 7, on the RTX 5090 also `-ub` 512, 1024 or 2048, on the B70 SYCL or Vulkan and also without a draft.
Values are medians in tok/s; factor > 1 means Delta-HydraGen is ahead. Prefill 2K and writing come from the same request
with about 2K prompt tokens and at least 256 answer tokens.

| Card, model | Cell | Code: Delta-HydraGen / llama.cpp | Prose: Delta-HydraGen / llama.cpp | fastest llama.cpp setting |
|---|---|---:|---:|---|
| RTX 5090, Qwen4-35B-A3B UD-Q4_K_XL | Prefill 2K | 15,098.5 / 8,153.0 = **1.85×** | 15,420.7 / 8,144.3 = **1.89×** | `-ub 2048` |
| | Prefill 16K | 18,775.8 / 11,035.2 = **1.70×** | 18,919.9 / 10,895.1 = **1.74×** | `-ub 2048` |
| | Writing | 402.2 / 253.1 = **1.59×** | 334.2 / 202.3 = **1.65×** | draft 3, `-ub 512` |
| RTX 5090, Muse Glimmer 1.5 30B UD-Q4_K_XL | Prefill 2K | 4,430.0 / 3,936.2 = **1.13×** | 4,412.7 / 3,928.5 = **1.12×** | `-ub 2048` |
| | Prefill 16K | 4,263.0 / 4,156.1 = 1.03× | 4,216.3 / 4,147.3 = 1.02× | `-ub 1024` |
| | Writing | 161.6 / 179.5 = 0.90× | 123.3 / 140.6 = 0.88× | draft 7 |
| RTX PRO 6000 (400 W), Qwen4-35B-A3B UD-Q4_K_XL | Prefill 2K | 14,683.1 / 11,506.0 = **1.28×** | 14,895.9 / 11,477.0 = **1.30×** | `-ub 2048` |
| | Prefill 16K | 17,946.2 / 12,224.0 = **1.47×** | 18,039.5 / 12,078.5 = **1.49×** | `-ub 2048` |
| NVIDIA DGX Spark, Qwen4-35B-A3B UD-Q4_K_XL | Prefill 2K | 3,234.8 / 2,250.9 = **1.44×** | 3,276.8 / 2,256.8 = **1.45×** | `-ub 2048` |
| | Prefill 16K | 3,733.5 / 2,371.5 = **1.57×** | 3,762.4 / 2,378.8 = **1.58×** | `-ub 2048` |
| | Writing | 100.6 / 77.8 = **1.29×** | 80.5 / 60.1 = **1.34×** | draft 3 |
| Intel Arc Pro B70, Qwen4-35B-A3B UD-IQ3_XXS | Prefill 2K | 5,403.7 / 1,969.0 = **2.74×** | 5,403.7 / 1,990.9 = **2.71×** | SYCL, no draft |
| | Prefill 16K | 4,478.8 / 1,645.1 = **2.72×** | 4,467.9 / 1,653.3 = **2.70×** | SYCL, draft 3 |
| | Writing, with DFlash draft ⁽ᴰ⁾ | 188.7 / 135.6 = **1.39×** | 136.7 / 86.7 = **1.58×** | SYCL, MTP draft 3 |
| | Writing, without draft | 115.5 / 135.6 = 0.85× | 115.3 / 86.7 = 1.33× | SYCL, MTP draft 3 |

- **RTX 5090:** Windows PC (AMD Ryzen 9 9950X3D2, Windows 11), power limit 600 W, display on the same card, no other run on the
  machine. Server 9ba83ccee, 8 texts × 2 passes per cell. Qwen4 with MTP Q8_0, Glimmer with DFlash-2 Q8_0, the same draft on
  both sides. K/V: Qwen4 Delta-HydraGen int8, llama.cpp f16; Glimmer f16 on both. Even with `reasoning_effort: low`, Glimmer
  thinks briefly; the tok/s include the thinking part. Raw data: [qwen4-glimmer-rtx-5090-600w.csv](qwen4-glimmer-rtx-5090-600w.csv).
- **NVIDIA DGX Spark:** ASUS Ascent GX10, Ubuntu 24.04, driver 580.196.07, no settable power limit. Server 9ba83ccee, writing only,
  answers of 512 tokens, 4 texts × 2 passes per text type. Raw data: [qwen4-gb10-writing.csv](qwen4-gb10-writing.csv).
- **RTX PRO 6000 and DGX Spark, prefill:** separate run, 8 texts × 2 passes per cell, llama.cpp with `-ub` 512, 1024 and 2048.
  RTX PRO 6000 on a Linux PC (AMD Threadripper PRO 9965WX, Ubuntu 26.04.1), power limit 400 W, Linux x86_64 package
  (922ec491f). DGX Spark on an ASUS Ascent GX10, ARM package (22879dde9); on the DGX Spark there was foreign processor load at times, and one
  Delta-HydraGen value (16K code, one text) stalled for 27 s (median unaffected). The CUDA server is the same in 922ec491f,
  22879dde9 and 9ba83ccee. Delta-HydraGen ran first on each machine. K/V: Delta-HydraGen int8, llama.cpp f16.
  Raw data: [qwen4-prefill-pro6000-gb10.csv](qwen4-prefill-pro6000-gb10.csv).
- **Intel Arc Pro B70:** Linux PC (AMD Threadripper PRO 9965WX, Ubuntu 26.04.1, xe driver), power limit 312 W. Xe server
  5a89e4e3f; llama.cpp with the MTP head Q8_0. ⁽ᴰ⁾ With DFlash draft: the same server with `--entwurf dflash` (DFlash-2
  Q8_0, verify width 4), a separate run in the afternoon ([R-B70-02](RUNS.md#r-b70-02)); the llama.cpp values are those of
  the morning. DFlash is on by default for Qwen4 on the B70; the row without a draft is
  shown for comparison. DFlash in llama.cpp was not measured on the B70. Against llama.cpp without a draft,
  Delta-HydraGen without a draft writes 1.41× as fast. SYCL was faster than Vulkan in every cell. 4 texts × 2 passes per
  cell, one run per setting. K/V: Delta-HydraGen int8, llama.cpp f16. IAIS does not read GGUF files and is therefore missing.
  Raw data: [qwen4-intel-b70.csv](qwen4-intel-b70.csv).

**For the two following sections:** llama.cpp ran there with `-ub 512`, its default. On the RTX 5090 it reads about 45 %
faster with `-ub 2048`. The prefill factors there are therefore not measured against llama.cpp's best setting; the README
shows them without a factor until they are measured again. The RTX 5090 values there and the prefill of the RTX PRO 6000 and the DGX Spark are measured again above.

## Qwen4-35B-A3B UD-Q4_K_XL against llama.cpp – DGX Spark, RTX 5090 and RTX A4000, one chat

New in 0.1.0-beta.13: a short comparison against a current llama.cpp (`3e9bf4a` instead of b13050) on three cards, for the first time on the NVIDIA DGX Spark. One chat, one request at a time, the prompt not taken from a cache, seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off. Each cell twice per program; the table shows the mean of the two runs. All 48 answers had status 200, were not empty and ended by themselves; the function asked for in each answer was run with four pairs of numbers and was correct in all 48.

🟢 Delta ahead in both runs (the slower Delta run is faster than the faster llama.cpp run) · ⚪ level (no proven difference) or preliminary · 🔴 llama.cpp ahead in both runs. Factor > 1 means Delta ahead.

**Run:** the fixed ID of the run a row comes from. Its conditions, time and rows in the raw data are under that ID in [RUNS.md](RUNS.md).

**Preliminary for writing:** the answers were short (13 to 18 tokens; each prompt asks for a small function), so the writing speed rests on very few tokens, and llama.cpp ran with its default draft length. Longer answers and other draft lengths of llama.cpp may give other factors.

**Not comparable with table 1.1 in `BENCHMARKS.md`:** another procedure (draft head loaded, prompt not cached, one prompt per cell, two runs) and a newer llama.cpp. Compare factors within this page only.

**NVIDIA DGX Spark (GB10), Linux** – two runs per cell, both programs alone on the machine

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th><th align="left" width="110">Run</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>3,273</b></td><td align="right">2,105</td><td align="right">🟢 <b>1.56×</b></td><td align="left"><a href="RUNS.md#r-gb10-01">R-GB10-01</a></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><b>3,858</b></td><td align="right">2,381</td><td align="right">🟢 <b>1.62×</b></td><td align="left"><a href="RUNS.md#r-gb10-02">R-GB10-02</a></td></tr>
<tr><td align="left">Writing after 1K (tok/s) <i>(preliminary)</i></td><td align="right">124.2</td><td align="right">95.3</td><td align="right">⚪ 1.30×</td><td align="left"><a href="RUNS.md#r-gb10-03">R-GB10-03</a></td></tr>
<tr><td align="left">Writing after 8K (tok/s) <i>(preliminary)</i></td><td align="right">89.7</td><td align="right">87.3</td><td align="right">⚪ 1.03×</td><td align="left"><a href="RUNS.md#r-gb10-04">R-GB10-04</a></td></tr>
</tbody>
</table>

**RTX 5090 (400 W), Windows, display on this card** – two runs per cell ¹

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th><th align="left" width="110">Run</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>12,426</b></td><td align="right">5,698</td><td align="right">🟢 <b>2.18×</b></td><td align="left"><a href="RUNS.md#r-5090-13">R-5090-13</a></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><b>16,492</b></td><td align="right">7,717</td><td align="right">🟢 <b>2.14×</b></td><td align="left"><a href="RUNS.md#r-5090-14">R-5090-14</a></td></tr>
<tr><td align="left">Writing after 1K (tok/s) <i>(preliminary)</i></td><td align="right">487.1</td><td align="right">234.6</td><td align="right">⚪ 2.08×</td><td align="left"><a href="RUNS.md#r-5090-15">R-5090-15</a></td></tr>
<tr><td align="left">Writing after 8K (tok/s) <i>(preliminary)</i></td><td align="right">382.0</td><td align="right">210.8</td><td align="right">⚪ 1.81×</td><td align="left"><a href="RUNS.md#r-5090-16">R-5090-16</a></td></tr>
</tbody>
</table>

¹ While the Delta runs and the llama.cpp run on the RTX 5090 took place, the first Delta run on the RTX A4000 in the same machine ([R-A4000-09](RUNS.md#r-a4000-09) to [R-A4000-12](RUNS.md#r-a4000-12), no longer in the table) ran at the same time on the same processors 16 to 31. This may have slowed both programs on the RTX 5090. The values stand as measured; a measurement without the parallel run has not been made yet.

**RTX A4000 (16 GB, 140 W), Windows, no display** – two runs per cell, llama.cpp with its expert cache ²

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th><th align="left" width="110">Run</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>483</b></td><td align="right">418</td><td align="right">🟢 <b>1.16×</b></td><td align="left"><a href="RUNS.md#r-a4000-21">R-A4000-21</a></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right">1,402</td><td align="right">1,347</td><td align="right">⚪ 1.04×</td><td align="left"><a href="RUNS.md#r-a4000-22">R-A4000-22</a></td></tr>
<tr><td align="left">Writing after 1K (tok/s) <i>(preliminary)</i> ³</td><td align="right">42.1</td><td align="right">37.2</td><td align="right">⚪ 1.13×</td><td align="left"><a href="RUNS.md#r-a4000-23">R-A4000-23</a></td></tr>
<tr><td align="left">Writing after 8K (tok/s) <i>(preliminary)</i> ³</td><td align="right">38.3</td><td align="right">40.7</td><td align="right">⚪ 0.94×</td><td align="left"><a href="RUNS.md#r-a4000-24">R-A4000-24</a></td></tr>
<tr><td align="left">Writing after 1K, llama.cpp without expert cache (tok/s) ³ ⁴</td><td align="right">42.1</td><td align="right">62.8</td><td align="right">🔴 0.67×</td><td align="left"><a href="RUNS.md#r-a4000-23">R-A4000-23</a> / <a href="RUNS.md#r-a4000-11">R-A4000-11</a></td></tr>
<tr><td align="left">Writing after 8K, llama.cpp without expert cache (tok/s) ³ ⁴</td><td align="right">38.3</td><td align="right">57.6</td><td align="right">🔴 0.66×</td><td align="left"><a href="RUNS.md#r-a4000-24">R-A4000-24</a> / <a href="RUNS.md#r-a4000-12">R-A4000-12</a></td></tr>
</tbody>
</table>

² **Measured again on 30 Dec 2026 (04:02 to 04:06) with llama.cpp's expert cache.** In the first runs at 00:07 ([R-A4000-09](RUNS.md#r-a4000-09) to [R-A4000-12](RUNS.md#r-a4000-12)) llama.cpp kept part of the experts on the processor without its expert cache. On a card where the model does not fit, that is not its fastest way to read the prompt; those runs are no longer in the table. Now llama.cpp ran with `--moe-cache-fit`, which chose to keep all experts on the processor with a cache of 7,270 MiB on the card (45 % of the experts), and Delta with the Delta server of 30 Dec 2026; the two programs ran one after the other. llama.cpp's split of cache misses between processor and card (`--moe-cache-cpu-share`) was not tuned.

³ **Delta writes without draft on the RTX A4000.** The model does not fit on the 16 GB card. Delta kept 3,829 of 10,240 experts (37 %) on the card and read the rest from system memory at 1.7 to 3.1 GB/s (measured by Delta at each start). In this situation Delta switches its draft off by its own rule, because every checking round would fetch the experts of all checked tokens over PCIe; it therefore wrote without draft. llama.cpp wrote with draft. **Checked on 30 Dec 2026:** with the draft forced on (`--mtp-weichen aus`, runs [R-A4000-13](RUNS.md#r-a4000-13) to [R-A4000-16](RUNS.md#r-a4000-16)) the answers were the same, character for character. Compared with the automatic setting of the same build ([R-A4000-09](RUNS.md#r-a4000-09) to [R-A4000-12](RUNS.md#r-a4000-12)), Delta was slower with it (prefill 2K, prefill 16K, writing after 1K, writing after 8K): 0.89×, 0.77×, 0.93×, 0.66×. Compared with a repeat of the automatic setting with Delta alone on the machine ([R-A4000-17](RUNS.md#r-a4000-17) to [R-A4000-20](RUNS.md#r-a4000-20)): 1.04×, 0.71×, 1.16×, 0.77×. It is clearly slower with the long prompts (16K and writing after 8K); after the short ones the runs scatter too much for a statement. The automatic switch-off therefore stays. These rows are not an improvement.

⁴ **When writing, llama.cpp is faster on this card without its expert cache:** 62.8 and 57.6 tok/s instead of 37.2 and 40.7 with it (llama.cpp rows of [R-A4000-11](RUNS.md#r-a4000-11) and [R-A4000-12](RUNS.md#r-a4000-12), alone on the machine). The last two rows compare Delta with this faster way: 0.67× and 0.66×. A single llama.cpp setting that is fast at both reading the prompt and writing has not been measured on this card.

## Qwen4-35B-A3B UD-Q4_K_XL against llama.cpp – RTX PRO 6000 and RTX 4070 Ti, one chat

Measured in the same way on 30 Dec 2026 with the same prompts and the Delta server of 30 Dec 2026, on two Linux machines. All 48 answers had status 200, were not empty and ended by themselves; the function was correct in all 48.

On the RTX PRO 6000 the model fits on the card for both programs: Delta kept all 10,240 experts on the card, llama.cpp kept none on the processor. Each program ran through the four cells twice: first a normal run as on the other cards, then a control run in which both programs waited 60 s after start before the first request. Prefill comes from the normal run, writing from the control run (footnote ⁵).

**RTX PRO 6000 (400 W), Linux, no display** – two runs per cell

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th><th align="left" width="110">Run</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>17,127</b></td><td align="right">8,609</td><td align="right">🟢 <b>1.99×</b></td><td align="left"><a href="RUNS.md#r-pro6000-01">R-PRO6000-01</a></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><b>18,501</b></td><td align="right">10,227</td><td align="right">🟢 <b>1.81×</b></td><td align="left"><a href="RUNS.md#r-pro6000-02">R-PRO6000-02</a></td></tr>
<tr><td align="left">Writing after 1K (tok/s) <i>(preliminary)</i> ⁵</td><td align="right">581.0</td><td align="right">342.8</td><td align="right">⚪ 1.69×</td><td align="left"><a href="RUNS.md#r-pro6000-07">R-PRO6000-07</a></td></tr>
<tr><td align="left">Writing after 8K (tok/s) <i>(preliminary)</i> ⁵</td><td align="right">425.4</td><td align="right">363.5</td><td align="right">⚪ 1.17×</td><td align="left"><a href="RUNS.md#r-pro6000-08">R-PRO6000-08</a></td></tr>
</tbody>
</table>

⁵ **Writing on the RTX PRO 6000 from the control run.** The answers had 18 tokens, which took Delta only 29–79 ms on this card, so a short pause changes the rate a lot. In the normal run Delta's writing rates scattered strongly (after 1K: 613.7 / 253.8 tok/s, after 8K: 227.7 / 430.8 tok/s; llama.cpp 316.5–366.7), factors 1.27× and 0.90× ([R-PRO6000-03](RUNS.md#r-pro6000-03), [R-PRO6000-04](RUNS.md#r-pro6000-04)). In the control run Delta wrote at 374.8–621.4 tok/s and llama.cpp at 317.0–368.5, as before. The answers of both runs were the same, character for character. The cause was not measured; possibly work that Delta's start does in the background (loading the experts into system memory) fell into the first seconds of the normal run. Prefill in the control run: 1.87× and 1.77× ([R-PRO6000-05](RUNS.md#r-pro6000-05), [R-PRO6000-06](RUNS.md#r-pro6000-06)).

**RTX 4070 Ti (12 GB, 285 W), Linux** – two runs per cell, llama.cpp with its expert cache ⁶

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th><th align="left" width="110">Run</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>2,122</b></td><td align="right">1,693</td><td align="right">🟢 <b>1.25×</b></td><td align="left"><a href="RUNS.md#r-4070ti-13">R-4070TI-13</a></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><b>3,861</b></td><td align="right">3,409</td><td align="right">🟢 <b>1.13×</b></td><td align="left"><a href="RUNS.md#r-4070ti-14">R-4070TI-14</a></td></tr>
<tr><td align="left">Writing after 1K (tok/s) <i>(preliminary)</i></td><td align="right">84.2</td><td align="right">75.6</td><td align="right">⚪ 1.11×</td><td align="left"><a href="RUNS.md#r-4070ti-15">R-4070TI-15</a></td></tr>
<tr><td align="left">Writing after 8K (tok/s) <i>(preliminary)</i></td><td align="right">81.0</td><td align="right">84.0</td><td align="right">🔴 0.96×</td><td align="left"><a href="RUNS.md#r-4070ti-16">R-4070TI-16</a></td></tr>
</tbody>
</table>

⁶ The model does not fit on the 12 GB card. llama.cpp ran with its expert cache (`--moe-cache-fit`; it chose to keep all experts on the processor with a cache of 3,729 MiB on the card, 28 % of the experts, and 12 threads). In a first run of the same day without the cache it was slower in all four cells (not shown). Its split of cache misses between processor and card (`--moe-cache-cpu-share`) was not tuned. Delta wrote without draft: with the draft heads (937 MiB), 89 MiB were missing in its memory plan at a context of 32,768 tokens.

## Chats on the SSD: space with checkpoint chains

New in 0.1.0-beta.13: a saved state refers to the state it continues and only stores its own pages. Measured is the
space on the SSD for the same history, once with chains and once with whole states without chains (as up to
0.1.0-beta.12). The saving applies to this history; other histories can save more or less.

| Model | Card | with chains (MiB) | whole states (MiB) | less space |
|---|---|---:|---:|---:|
| Gemma 4 26B-A4B | RTX 5090 | 4,445 | 5,930 | 25.0 % |
| Gemma 4 26B-A4B | RTX A4000 | 3,607 | 4,957 | 27.2 % |
| Qwen4-35B-A3B | RTX 5090 | 1,308 | 2,199 | 40.5 % |
| Qwen4-35B-A3B | RTX A4000 | 1,403 | 2,424 | 42.1 % |
| Qwen3.5-4B | RTX 5090 and RTX A4000 | 1,361 | 2,615 | 48.0 % |

History: context 16,384 tokens; chat X with 4 rounds (last 15,607 tokens), chat Y with 2 rounds, a branch from round 3
of chat X and a long prompt of about 13,000 to 14,000 tokens with a branch; by default a state every 4,096 tokens.
Development build of the server of 28 Dec 2026, measured on 28 Dec 2026 on the computers of the RTX 5090 and the
RTX A4000 (see above). Every restored state was checked in its own process against a cold computation: for Gemma 4
26B-A4B all were bit-identical; for Qwen4-35B-A3B and Qwen3.5-4B the chain was bit-identical with the whole state
without a chain. The raw data (check outputs per run) are kept by us and are not published.
