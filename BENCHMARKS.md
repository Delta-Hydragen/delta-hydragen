# Delta-HydraGen compared – benchmarks

[Deutsch](BENCHMARKS.de.md) · [Measurement protocol](MEASUREMENT_PROTOCOL.md) · [Raw data](RAW_DATA.md)

> **As of 30 Dec 2026, for Delta-HydraGen 0.1.0-beta.13.** New for 0.1.0-beta.13: table 1.13, measured against llama.cpp
> `3e9bf4a` at its best setting (draft length and `-ub` searched per cell). Qwen4-35B-A3B on the RTX 5090 (600 W): prefill 2K
> 1.85× and 1.89×, prefill 16K 1.70× and 1.74×, writing 1.59× (code) and 1.65× (prose). RTX PRO 6000 (400 W): prefill 2K 1.28× and 1.30×, 16K 1.47× and 1.49×. NVIDIA
> DGX Spark: prefill 2K 1.44× and 1.45×, 16K 1.57× and 1.58×, writing 1.29× and 1.34×.
> Intel Arc Pro B70 (UD-IQ3_XXS): prefill 2.70× to 2.74×, writing with DFlash draft 1.39× (code) and 1.58× (prose);
> DFlash is on by default there, without a draft 0.85× and 1.33×.
> Muse Glimmer 1.5 30B on the RTX 5090: prefill 1.02× to 1.13×, writing 0.90× and 0.88× (llama.cpp ahead). Tables 1.11 and 1.12
> (short comparison of 30 Dec 2026) ran llama.cpp with `-ub 512`; their prefill factors are therefore not measured against its
> best setting. The other tables are unchanged.
>
> **As of 24 Dec 2026, for Delta-HydraGen 0.1.0-beta.12.** New for 0.1.0-beta.12: table 1.10. Corrected:
> at 32 agents Delta ran without draft in the measurement of
> 18 Dec 2026 (table 1.1, footnote ²); the accuracy compared with llama.cpp is worded more precisely (section 3);
> in tables 1.6, 1.7 and 1.8 Delta ran with MTP draft and llama.cpp without, which the text did not say, or not clearly. The comparisons for
> writing in 1.6 and 1.8 are therefore struck through; in 1.7 the whole comparison is withdrawn.
> **Struck through for Gemma 4:** rows for writing and for the finished answer in tables 1.4, 1.5 and 1.9. llama.cpp ran
> there without draft or with at most 3 tokens per suggestion. It may be faster with longer drafts. We will measure them
> again.
> **Withdrawn:** all comparisons with llama.cpp on the RTX 4070 Ti (table 1.2, section 3; reason at table 1.2). Four of them were measured again (Qwen4 UD-Q3_K_XL on 8, 10 and 12 GB, UD-Q4_K_XL on 12 GB), with all processors on both sides and with llama.cpp's expert cache; values at table 1.2.
> New values will follow. The comparisons with llama.cpp in table 1.7 are withdrawn as well (reason given there).
> Also withdrawn: table 1.3 (Qwen3.8-27B) and, in section 3, three comparisons with llama.cpp on the RTX 5090
> (32 agents 1.8×, warm load 2.1×, uncensored build by dealignai 1.5–1.6×). Both programs had only 4 or 12 logical processors there.
>
> **As of 20 Dec 2026, for Delta-HydraGen 0.1.0-beta.11.** New for 0.1.0-beta.11, measured on 20 Dec 2026 with its
> server: table 1.9.
>
> **As of 19 Dec 2026, for Delta-HydraGen 0.1.0-beta.10.** Most measurements were made with the server of 0.1.0-beta.8;
> 0.1.0-beta.9 and 0.1.0-beta.10 ship newer servers (answers unchanged).
> - New for 0.1.0-beta.10, measured on 19 Dec 2026 with a development build of its server: tables 1.7 and 1.8 and the
>   row "finished answer 16K" against Basalt (section 2).
> - Qwen4-35B-A3B UD-Q4_K_XL against llama.cpp on the RTX 5090 (table 1.1), the default model of the app (1.6) and
>   Qwen4 with vision part against Basalt (section 2) were measured on 18 Dec 2026 with the server of
>   0.1.0-beta.8.
> - Gemma 4 on the RTX 5090 (tables 1.4 and 1.5) was measured again on 19 Dec 2026 with the server of 0.1.0-beta.9,
>   after the correction of the measuring tool of 18 Dec 2026 (llama.cpp on 16 instead of 4 cores).
> - The other rows were measured between 12 and 18 Dec 2026 with the Delta servers of those days; the footnote of each
>   row names the day and the server.
> - The comparisons on the RTX 5090 were measured with a power limit of **400 W**. Delta's own values at full power
>   (600 W, without factors) are in section 4.
> - Rows marked "preliminary" are not final yet.
> - Since 0.1.0-beta.10 the app runs Gemma 4 on Delta; Gemma 4 now also understands images in Delta (12B, 26B-A4B, 31B).

## Summary

- **Qwen4-35B-A3B UD-Q4_K_XL on the RTX 5090, same file as llama.cpp, measured on 18 Dec 2026 with the shipped
  server:** without the three struck-through rows, Delta-HydraGen is ahead in 15 of 16 rows, from 1.30× (prefill 512) to 2.51× (warm load). At 16 agents Delta was ahead in one run (1.40×); this is not proven yet. Writing with one
  agent: 476.4 instead of 249.3 tok/s (1.91×, measured again on 23 Dec 2026).
- **Default model of the app (Qwen4-35B-A3B Uncensored by huihui-ai, UD-IQ4_XS) on the RTX 5090,** started the way
  the app starts it: warm load 3.76 instead of 9.98 s with llama.cpp (2.66×, both with vision part). In chat Delta
  writes 474.9 tok/s with MTP draft. llama.cpp was only measured without draft here, so we give no factor.
- **Qwen4-35B-A3B on the RTX 4070 Ti (12 GB, Linux):** comparison withdrawn (reason: table 1.2). <s>Qwen4-35B-A3B on the RTX 4070 Ti (12 GB, Linux): 1.69× to 3.89×. Delta is behind on the first token when a
  very long prompt arrives right after start (13.5 s instead of 7.8 s); the finished answer still comes earlier
  (19.8 s instead of 32.9 s).</s>
- **Qwen3.8-27B UD-Q4_K_XL:** comparison withdrawn, to be measured again (reason: table 1.3). <s>Qwen3.8-27B UD-Q4_K_XL: ahead in 10 of 13 rows, from 1.05× (prefill 2K) to 1.88× (cold load); the same beginning
  again is answered after 47.4 instead of 696.3 ms. Level in the two context rows and with 16 agents (1.03×, below 3 %).</s>
- **Gemma 4 31B:** without the struck-through rows ahead in 2 of 6 rows, 1.07× (prefill 8K) and 1.18× (prefill 2K);
  level on cold load, on prefill 16K and on the same first word, no proven difference in the distance to the original. Writing against llama.cpp will be measured again with its best settings.
  <s>Ahead in 7 of 9 rows, from 1.01× (same first word) to 1.39× (finished answer 2K → 512 tokens); level on prefill 16K and with 8 agents.</s>
- **Gemma 4 26B-A4B:** without the struck-through rows ahead in 3 of 6 rows, from 1.04× (prefill 16K) to 1.40× (prefill 2K); level on cold load, no proven difference in the distance to the original or in the same first word.
  <s>Ahead in 7 of 9 rows; level on cold load and with 8 agents.</s>
- **Gemma 4:** the speed rows were measured again on 19 Dec 2026 with llama.cpp on 16 cores (see 1.4 and 1.5).
- **Qwen4-35B-A3B and Muse Glimmer 1.5 30B against llama.cpp `3e9bf4a` at its best setting (table 1.13, 30 Dec 2026):**
  Qwen4 on the RTX 5090 (600 W) prefill 1.70× to 1.89×, writing 1.59× and 1.65×; RTX PRO 6000 prefill 1.28× to 1.49×; NVIDIA DGX Spark prefill 1.44× to 1.58×, writing 1.29× and 1.34×; Intel
  Arc Pro B70 prefill 2.70× to 2.74×, writing with DFlash draft 1.39× (code) and 1.58× (prose), without a draft 0.85× and 1.33×. Glimmer on the RTX 5090 prefill 1.02× to 1.13×,
  writing 0.88× and 0.90×. The older short comparison (tables 1.11 and 1.12) ran llama.cpp with `-ub 512` and very short
  answers; its factors only apply with this caveat.
- **Muse Glimmer 1.5 30B (table 1.10):** On the RTX 5090, Delta reads the prompt faster than llama.cpp on average (1.02× to 1.04×).
  For writing, no difference is proven. Writing and the whole answer are preliminary: llama.cpp ran only with at most 7 tokens per suggestion, and shorter suggestions may be faster. RTX A4000: being measured again.
- **Qwen4 with vision part against Basalt in its own format (NVFP4), measured on 18 Dec 2026 with the shipped
  server:** ahead in 15 of 17 rows, level in two (prefill 128K; finished answer 16K, measured again on 19 Dec 2026 for 0.1.0-beta.10).
  Where Delta is ahead: from 1.04× (prefill 64K, writing with one agent) to 3.05× (prefill 512).

## Conditions

- **Machine (RTX 5090 tables):** AMD Ryzen 9 9950X3D2 (16 cores), 192 GB RAM, Windows 11 Pro; NVIDIA GeForce RTX 5090
  (32 GB), **power limit 400 W**. **The display runs on the same card** (as for most users).
- **Machine (RTX 4070 Ti, Linux):** AMD Ryzen 9 5900X (12 cores), 128 GB RAM, Ubuntu. Rows with "RAM limited to 32 GB" or
  "GiB RAM free (limited)" limit the memory with a Linux cgroup ([measurement protocol](MEASUREMENT_PROTOCOL.md)).
- **Server measured:** tables 1.1 and 1.6 and section 2: the server shipped with 0.1.0-beta.8 ("server of
  0.1.0-beta.8", the unchanged server package). Elsewhere "Delta server of <date>" is the Delta server as of that day;
  the footnote of every row names it. Default settings unless a footnote says otherwise.
- **Compared with:** llama.cpp, version b13050 (released on 7 Dec 2026, own CUDA build), with the same file
  (section 1; tables 1.11 and 1.12: `3e9bf4a`, master of 29 Dec 2026); Basalt in its own format (section 2).
- **Method:** identical prompts and procedure for both programs; invalid runs were repeated; only valid runs count.
  Order and number of runs are above the table or in the footnote of each row. The procedure with all flags, for the
  measurement of 18 Dec 2026 (table 1.1), the earlier ones of 12 and 14 Dec 2026 and table 1.10:
  [MEASUREMENT_PROTOCOL.md](MEASUREMENT_PROTOCOL.md).
- **Factor > 1 means Delta ahead** (higher is better, e.g. tokens/s: Delta-HydraGen ÷ other program; lower is better,
  e.g. times and KL distance: other program ÷ Delta-HydraGen), rounded to two decimals.

## 1 Delta-HydraGen compared with llama.cpp (same GGUF file)

llama.cpp version b13050 with the same file as Delta-HydraGen (tables 1.11 and 1.12: `3e9bf4a`).

🟢 Delta ahead · ⚪ level or preliminary (no proven difference) · 🔴 the other program ahead. Delta values and factors in bold.

### 1.1 Qwen4-35B-A3B UD-Q4_K_XL – RTX 5090, Windows

Server of 0.1.0-beta.8, measured on 18 Dec 2026, RTX 5090 at 400 W, llama.cpp b13050 with the same file, same CPU
half (16 logical cores), median of 3 runs, measured alternately. All 19 rows valid. Four rows were measured again on 23 Dec 2026 with the server of 0.1.0-beta.12 (²), three are struck through. Power limit read before and after
every run; PCIe Gen5 x16, driver 621.40, Windows. These values replace those of 12 to 16 Dec 2026. Delta uses
K/V in int8 (its default), llama.cpp K/V in f16.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s)</td><td align="right"><b>5.12</b></td><td align="right">11.05</td><td align="right">🟢 <b>2.16×</b></td></tr>
<tr><td align="left">Warm load to first answer (s)</td><td align="right"><b>3.41</b></td><td align="right">8.55</td><td align="right">🟢 <b>2.51×</b></td></tr>
<tr><td align="left">Prefill 512 tokens (tok/s)</td><td align="right"><b>11,793</b></td><td align="right">9,086</td><td align="right">🟢 <b>1.30×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>19,379</b></td><td align="right">13,606</td><td align="right">🟢 <b>1.42×</b></td></tr>
<tr><td align="left">Prefill 8K (tok/s)</td><td align="right"><b>18,534</b></td><td align="right">13,042</td><td align="right">🟢 <b>1.42×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><b>17,790</b></td><td align="right">12,258</td><td align="right">🟢 <b>1.45×</b></td></tr>
<tr><td align="left">Prefill 16K: time to first token (ms)</td><td align="right"><b>945</b></td><td align="right">1,360</td><td align="right">🟢 <b>1.44×</b></td></tr>
<tr><td align="left">Prefill 64K (tok/s)</td><td align="right"><b>15,729</b></td><td align="right">10,909</td><td align="right">🟢 <b>1.44×</b></td></tr>
<tr><td align="left">Prefill 128K (tok/s) ¹</td><td align="right"><b>15,455</b></td><td align="right">10,581</td><td align="right">🟢 <b>1.46×</b></td></tr>
<tr><td align="left">Prefill 16K cold, new text (tok/s)</td><td align="right"><b>17,732</b></td><td align="right">11,994</td><td align="right">🟢 <b>1.48×</b></td></tr>
<tr><td align="left">Prefill 16K strictly cold, after restart (tok/s)</td><td align="right"><b>15,076</b></td><td align="right">6,750</td><td align="right">🟢 <b>2.23×</b></td></tr>
<tr><td align="left">16K strictly cold: start to answer (s)</td><td align="right"><b>6.60</b></td><td align="right">13.66</td><td align="right">🟢 <b>2.07×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s) ²</td><td align="right"><b>476.4</b> <s>477.7</s></td><td align="right">249.3 <s>246.7</s></td><td align="right">🟢 <b>1.91×</b> <s>1.94×</s></td></tr>
<tr><td align="left">Finished answer 16K → 1,024 tokens (s)</td><td align="right"><b>2.68</b> <s>2.54</s></td><td align="right">5.01 <s>4.94</s></td><td align="right">🟢 <b>1.87×</b> <s>1.94×</s></td></tr>
<tr><td align="left">Writing after a 64K prompt (tok/s) ² ³</td><td align="right"><s>458.0</s></td><td align="right"><s>212.5</s></td><td align="right"><s>2.15×</s></td></tr>
<tr><td align="left">Finished answer 64K → 512 tokens (s)</td><td align="right"><s>5.18</s></td><td align="right"><s>8.84</s></td><td align="right"><s>1.71×</s></td></tr>
<tr><td align="left">8 agents at once (tok/s) ²</td><td align="right"><b>1,291.9</b> <s>1,321</s></td><td align="right">725.2 <s>730.6</s></td><td align="right">🟢 <b>1.78×</b> <s>1.81×</s></td></tr>
<tr><td align="left">16 agents at once (tok/s) ² <i>(preliminary)</i></td><td align="right">1,208.0 <s>1,706</s></td><td align="right">864.7 <s>946.2</s></td><td align="right">⚪ 1.40× <s>1.80×</s></td></tr>
<tr><td align="left">32 agents at once (tok/s) ²</td><td align="right"><s>1,892</s></td><td align="right"><s>1,064</s></td><td align="right"><s>1.78×</s></td></tr>
</tbody>
</table>

**Struck through:** we did not measure these rows again with other draft lengths of llama.cpp before the release. With a length
other than its default of 3 tokens per round, llama.cpp may be faster. We will measure them again.

¹ 2,560 MiB of GPU memory occupied by ballast for both programs; free after start: Delta 1,884 MiB, llama.cpp 788 MiB. Speed stable across the three runs.

² Delta with draft (MTP), except at 32 agents; llama.cpp the better of its two arms (with or without draft); with draft, llama.cpp ran at its default of 3 tokens per round. We measured “writing, 1 agent” again on 23 Dec 2026 in the same setup, with the server of 0.1.0-beta.12, 16 logical processors per side and 3 runs each ([R-5090-09](benchmarks/v0.1.0-beta.12/RUNS.md#r-5090-09)): llama.cpp with 2 tokens per round 249.3 tok/s, with 3 tokens (default) 244.2. The faster one counts. Before, the row showed 477.7 against 246.7 (1.94×). In a preliminary run with other prompts, 5 and 7 tokens per round were slower than 2. We also measured “finished answer 16K” again on 23 Dec 2026, with llama.cpp without draft and with 2, 3, 5 and 7 tokens per round ([R-5090-10](benchmarks/v0.1.0-beta.12/RUNS.md#r-5090-10)). The fastest arm counts, 3 tokens per round. We measured “8 agents” again on 23 Dec 2026 in the same setup as on 18 Dec 2026, 2 runs each ([R-5090-12](benchmarks/v0.1.0-beta.12/RUNS.md#r-5090-12)): 1,291.9 against 725.2 tok/s, llama.cpp without draft. As on 18 Dec 2026, it counts the time in which all requests are writing at once. Over the whole time, from sending to the last answer, it is 1,108 against 676 tok/s (1.64×). With 2, 3, 5 and 7 tokens per round llama.cpp was far slower at 8 and 16 agents, measured in a separate run with a different measuring tool ([R-5090-11](benchmarks/v0.1.0-beta.12/RUNS.md#r-5090-11)). The row with 16 agents was measured only that way: over the whole time, with other texts and only one run per program, so it is preliminary. In the same run, 8 agents gave 906.3 against 625.7 tok/s (1.45×). The two rows of the table therefore cannot be compared with each other. At 16 agents Delta's draft holds with all requests running at once. At 32 agents Delta's default (server of 0.1.0-beta.8) runs without draft, because all 32 requests fit at once only without the MTP heads; all 32 requests are served at once.

³ Factor from the unrounded values (2.1548); the rounded values would give 2.16.

### 1.2 Qwen4-35B-A3B UD-Q4_K_XL – RTX 4070 Ti (12 GB), Linux

**Withdrawn on 23 Dec 2026:** all comparisons with llama.cpp on the RTX 4070 Ti under Linux, measured from 12 to 15 Dec 2026.
Two things were not fair. Both programs could use only a small part of the processors, 4 of 24 logical ones in the cross-check.
And llama.cpp ran without its expert cache, so not in its fastest setting. The stated lead was therefore far too large.
This table is not measured again. The highlights with UD-Q3_K_XL on 8, 10 and 12 GB and with UD-Q4_K_XL on 12 GB were measured again with all processors on both
sides and with the expert cache (below). The previous values are struck through and no longer count. Even then, Delta was behind on the first token when a very
long prompt arrived right after start.

**Measured again on 23 Dec 2026:** Qwen4-35B-A3B (unsloth) in UD-Q3_K_XL on 8, 10 and 12 GB and in UD-Q4_K_XL on 12 GB, one chat, server of 0.1.0-beta.12.

| GPU memory | Test | Delta-HydraGen | llama.cpp | Result | Run |
|---|---|---:|---:|---|---|
| 8 GB | Writing code (tok/s) | 96.8 | 104.5 | llama.cpp ahead (0.93×; per job 0.89–0.95) | [R-4070TI-01](benchmarks/v0.1.0-beta.12/RUNS.md#r-4070ti-01) |
| 8 GB | Writing prose (tok/s) | 87.1 | 84.1 | level (1.04×; per job 0.96–1.04) | [R-4070TI-02](benchmarks/v0.1.0-beta.12/RUNS.md#r-4070ti-02) |
| 8 GB | Reading a 2K-token prompt (ms) | 815 | 795 | level (0.98×) | [R-4070TI-03](benchmarks/v0.1.0-beta.12/RUNS.md#r-4070ti-03) |
| 10 GB | Writing code (tok/s) | 115.7 | 120.7 | llama.cpp slightly ahead (0.96×; per job 0.91–1.02) | [R-4070TI-04](benchmarks/v0.1.0-beta.12/RUNS.md#r-4070ti-04) |
| 10 GB | Writing prose (tok/s) | 103.0 | 90.8 | level (1.13×; per job 1.04–1.15; the ranges touch) | [R-4070TI-05](benchmarks/v0.1.0-beta.12/RUNS.md#r-4070ti-05) |
| 10 GB | Reading a 2K-token prompt (ms) | 569 | 739 | **Delta 1.30× as fast** | [R-4070TI-06](benchmarks/v0.1.0-beta.12/RUNS.md#r-4070ti-06) |
| 12 GB | Writing code (tok/s) | 141.4 | 130.0 | **Delta 1.09× as fast** (per job 1.08–1.11; llama.cpp with MTP and 3 tokens per round, the fastest length) | [R-4070TI-07](benchmarks/v0.1.0-beta.12/RUNS.md#r-4070ti-07) |
| 12 GB | Writing prose (tok/s) | 119.7 | 93.4 | **Delta 1.28× as fast** (per job 1.18–1.33) | [R-4070TI-08](benchmarks/v0.1.0-beta.12/RUNS.md#r-4070ti-08) |
| 12 GB | Reading a 2K-token prompt (ms) | 469 | 702 | **Delta 1.50× as fast** | [R-4070TI-09](benchmarks/v0.1.0-beta.12/RUNS.md#r-4070ti-09) |
| 12 GB, UD-Q4_K_XL | Writing code (tok/s) | 104.6 | 113.6 | llama.cpp ahead (0.92×; per job 0.92–0.98) | [R-4070TI-10](benchmarks/v0.1.0-beta.12/RUNS.md#r-4070ti-10) |
| 12 GB, UD-Q4_K_XL | Writing prose (tok/s) | 92.2 | 86.3 | level (1.07×; per job 1.01–1.09; ranges overlap) | [R-4070TI-11](benchmarks/v0.1.0-beta.12/RUNS.md#r-4070ti-11) |
| 12 GB, UD-Q4_K_XL | Reading a 2K-token prompt (ms) | 636 | 819 | **Delta 1.29× as fast** | [R-4070TI-12](benchmarks/v0.1.0-beta.12/RUNS.md#r-4070ti-12) |

Conditions: RTX 4070 Ti (12 GB), limited to 8,192 and 10,240 MiB for the first two groups; AMD Ryzen 9 5900X, PCIe Gen4 x16, Ubuntu, RAM limited to 29.8 GiB (UD-Q3_K_XL on 12 GB: 31.0 GiB). Both programs could use all 24 logical processors. llama.cpp b13050 ran in the fastest setting we found for each row (expert cache, with or without MTP). With MTP we measured the draft lengths 1, 2, 3, 4, 5 and 7; for each row the fastest counts. Median of three jobs in one run. “Level” means that the gap is below 3%, or that Delta is ahead but the ranges of both sides overlap. Where llama.cpp is more than 3% ahead, the row says so. Each row names the llama.cpp setting in its run, everywhere plus `-ngl 99 -fa on -b 2048 -ub 2048 -fit off`. Delta and llama.cpp were measured one after the other, not alternately. Raw data: [qwen4-rtx-4070-ti.csv](benchmarks/v0.1.0-beta.12/qwen4-rtx-4070-ti.csv).

<s>Linux (Ubuntu), AMD Ryzen 9 5900X, 128 GB RAM; Delta server of 12 Dec 2026 for Linux; measured on 12 Dec 2026, median of 3 runs, all
valid; same file, `-c 20480`, 1 slot. Delta: `--entwurf mtp --reserve 256`. llama.cpp b13050 with the same file:
`-ngl 99 -fa on -b 2048 -ub 2048 --spec-type draft-mtp --n-cpu-moe 29` (experts partly on the CPU because the card is
too small). Delta keeps the experts that do not fit on the card in system RAM.</s>

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s)</td><td align="right"><s>5.1</s></td><td align="right"><s>11.2</s></td><td align="right"><s>2.20×</s></td></tr>
<tr><td align="left">Warm load to first answer (s)</td><td align="right"><s>2.9</s></td><td align="right"><s>4.9</s></td><td align="right"><s>1.69×</s></td></tr>
<tr><td align="left">Prefill 512 (tok/s)</td><td align="right"><s>1,032</s></td><td align="right"><s>470</s></td><td align="right"><s>2.20×</s></td></tr>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><s>2,638</s></td><td align="right"><s>1,337</s></td><td align="right"><s>1.97×</s></td></tr>
<tr><td align="left">Prefill 8K (tok/s)</td><td align="right"><s>3,423</s></td><td align="right"><s>1,899</s></td><td align="right"><s>1.80×</s></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><s>3,964</s></td><td align="right"><s>2,035</s></td><td align="right"><s>1.95×</s></td></tr>
<tr><td align="left">Writing, 1 agent (tok/s)</td><td align="right"><s>98.4</s></td><td align="right"><s>29.9</s></td><td align="right"><s>3.29×</s></td></tr>
<tr><td align="left">Finished answer 2K → 512 (s)</td><td align="right"><s>5.81</s></td><td align="right"><s>22.58</s></td><td align="right"><s>3.89×</s></td></tr>
<tr><td align="left">Finished answer 16K → 1024 (s)</td><td align="right"><s>14.70</s></td><td align="right"><s>50.02</s></td><td align="right"><s>3.40×</s></td></tr>
</tbody>
</table>

<s>Quick start on the RTX 4070 Ti (cold):</s>
- <s>Delta is ready after 3.1 s and answers after 5.1 s (llama.cpp 10.0 / 11.2 s).</s>
- <s>Delta then fills its expert store in the background; without load it is full after ≈ 11 s (≈ 15 s with a memory
  limit and a cold file).</s>
- <s>Here Delta is behind: if a very long prompt (16,228 tokens, 31 GB memory limit) arrives right after start, the
  first token comes after 13.5 s with Delta and 7.8 s with llama.cpp. The finished answer (512 tokens) still comes
  after 19.8 s with Delta and 32.9 s with llama.cpp (1.66×). After 30 s idle, Delta's first token comes after 5.0 s
  (llama.cpp 7.8 s).</s>

<s>System RAM (RTX 4070 Ti, memory limit per process, cold): writing in tok/s at 40 / 31 / 28 / 26 / 24 / 22 / 16 GB:
98.3 / 97.4 / 96.6 / 96.5 / 74.7 / 68.0 / 30.5 (llama.cpp ≈ 25–30 at all levels). Full speed from 26 GB free RAM;
slower below, at 16 GB still above llama.cpp.</s>

### 1.3 Qwen3.8-27B UD-Q4_K_XL – RTX 5090

**Withdrawn on 23 Dec 2026, to be measured again.** In the measurements of 12 Dec 2026, both programs could use only
12 logical processors, but llama.cpp started 16 threads. Whether this slowed llama.cpp down, and by how much, has not
been measured. For the rows of 13 and 14 Dec 2026, the number of processors is not yet known. The previous values are
struck through and do not count until they are measured again.

Dense model, the file the app downloads.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s) ¹</td><td align="right"><s>4.32</s></td><td align="right"><s>8.13</s></td><td align="right"><s>1.88×</s></td></tr>
<tr><td align="left">Warm load to first answer (s) ¹</td><td align="right"><s>3.53</s></td><td align="right"><s>6.33</s></td><td align="right"><s>1.79×</s></td></tr>
<tr><td align="left">Prefill 2K (tok/s) ²</td><td align="right"><s>3,965.6</s></td><td align="right"><s>3,773.4</s></td><td align="right"><s>1.05×</s></td></tr>
<tr><td align="left">Prefill 16K (tok/s) ²</td><td align="right"><s>3,525.3</s></td><td align="right"><s>3,308.8</s></td><td align="right"><s>1.07×</s></td></tr>
<tr><td align="left">Prefill 128K (tok/s) ¹</td><td align="right"><s>2,300.1</s></td><td align="right"><s>2,044.9</s></td><td align="right"><s>1.12×</s></td></tr>
<tr><td align="left">Same beginning again: time to first token (ms) ¹</td><td align="right"><s>47.4</s></td><td align="right"><s>696.3</s></td><td align="right"><s>14.69×</s></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s) ²</td><td align="right"><s>203.1</s></td><td align="right"><s>158.2</s></td><td align="right"><s>1.28×</s></td></tr>
<tr><td align="left">Finished answer 2K → 512 tokens (s) ²</td><td align="right"><s>2.42</s></td><td align="right"><s>3.3</s></td><td align="right"><s>1.36×</s></td></tr>
<tr><td align="left">8 agents at once (tok/s) ³</td><td align="right"><s>755.4</s></td><td align="right"><s>664.6</s></td><td align="right"><s>1.14×</s></td></tr>
<tr><td align="left">16 agents at once (tok/s) ¹</td><td align="right"><s>757.6</s></td><td align="right"><s>737.4</s></td><td align="right"><s>1.03×</s></td></tr>
<tr><td align="left">32 agents at once (tok/s) ¹</td><td align="right"><s>1,107.3</s></td><td align="right"><s>860.0</s></td><td align="right"><s>1.29×</s></td></tr>
<tr><td align="left">Agents with 8K each on the card (agents) ⁴ <i>(preliminary)</i></td><td align="right"><s>20</s></td><td align="right"><s>20</s></td><td align="right"><s>1.00×</s></td></tr>
<tr><td align="left">Largest context for 1 agent on the card (tokens) ⁵ <i>(preliminary)</i></td><td align="right"><s>131,072</s></td><td align="right"><s>131,072</s></td><td align="right"><s>1.00×</s></td></tr>
</tbody>
</table>

¹ Measured on 12 Dec 2026 with the app's file, llama.cpp with the same file, valid. Load rows re-measured on 12 Dec 2026; for warm load a newer version needed 4.28 instead of 7.36 s. Same beginning again: median of 6 runs. 16 and 32 agents: Delta without draft.

² Delta server of 14 Dec 2026, RTX 5090 at 400 W, measured alternately on 14 Dec 2026, median of 3 runs, valid. Prefill 16K: time to first token 4,663 vs. 4,963 ms. Writing, 1 agent: both with MTP draft, mean over 4 kinds of text. Finished answer: both with draft.

³ Delta server of 13 Dec 2026, measured alternately on 13 Dec 2026, median of 3 runs, valid.

⁴ Agents with 8K each (7,680 + 512), all fully at once, measured fairly on 13 Dec 2026. Delta (13 Dec 2026; K/V int8 with several agents, accuracy check passed): 20 agents. llama.cpp: 20 (21 only if Windows moves graphics memory out to system memory). Level.

⁵ 1 agent, context filled, by the definition of the table (writing at most 25 % slower). Delta (13 Dec 2026): K/V int8 131,072, f16 114,688; 147K/196K/262K with int8 fit on the card but write only 31/27/24.6 tok/s (of 129.6) and therefore do not count. llama.cpp: 131,072 fit, 196,608 do not.

### 1.4 Gemma 4 31B – RTX 5090

Since 0.1.0-beta.10 the app runs Gemma 4 on Delta; Gemma 4 now also understands images in Delta (12B, 26B-A4B, 31B). The table compares Delta's own
server with llama.cpp and the same file.

**Measured again on 19 Dec 2026** with the server of 0.1.0-beta.9, after the correction of the measuring tool of
18 Dec 2026 (llama.cpp now runs on 16 instead of 4 cores). The two accuracy rows are unchanged; they do not depend on
the number of cores.

**Struck through:** These three rows were measured with the server of 0.1.0-beta.9. With draft, llama.cpp suggested at
most 3 tokens at once. In a first measurement on an RTX PRO 6000, it wrote faster with 7 tokens per suggestion than with
3; we have not measured that on the RTX 5090 yet. The comparisons for writing, for the finished answer and with 8 agents
therefore do not count. We will measure them again. Loading, prefill and accuracy are not affected.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s) ¹ <i>(preliminary)</i></td><td align="right">9.44</td><td align="right">10.44</td><td align="right">⚪ level <s>1.11×</s></td></tr>
<tr><td align="left">Prefill 2K (tok/s) ²</td><td align="right"><b>2,953.3</b></td><td align="right">2,505.9</td><td align="right">🟢 <b>1.18×</b></td></tr>
<tr><td align="left">Prefill 8K (tok/s) ²</td><td align="right"><b>2,771.2</b></td><td align="right">2,599.9</td><td align="right">🟢 <b>1.07×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s) ²</td><td align="right"><b>2,614.8</b></td><td align="right">2,554.5</td><td align="right">⚪ <b>1.02×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s) ²</td><td align="right"><s>157.2</s></td><td align="right"><s>138.5</s></td><td align="right"><s>1.14×</s></td></tr>
<tr><td align="left">Finished answer 2K → 512 tokens (s) ²</td><td align="right"><s>2.89</s></td><td align="right"><s>4.00</s></td><td align="right"><s>1.39×</s></td></tr>
<tr><td align="left">8 agents at once (tok/s) ³</td><td align="right"><s>377.4</s></td><td align="right"><s>373.8</s></td><td align="right"><s>1.01×</s></td></tr>
<tr><td align="left">Distance to the original (KL, 512-token set) ⁴</td><td align="right">0.125 <s>0.1367</s></td><td align="right">0.126 <s>0.1762</s></td><td align="right">⚪ no proven difference <s>1.29×</s></td></tr>
<tr><td align="left">Same first word as the original (%) ⁴</td><td align="right">93.7 <s>94.58</s></td><td align="right">93.7 <s>93.28</s></td><td align="right">⚪ level <s>1.01×</s></td></tr>
</tbody>
</table>

**Writing with 0.1.0-beta.12:** will be measured again against llama.cpp with its best settings; no factor until then.

¹ llama.cpp with draft (MTP); 4 valid cold starts each (file read from the drive), server of 0.1.0-beta.9, measured on 19 Dec 2026: 9.44 s [8.90–10.70] vs. 10.44 s [10.35–10.56]; server ready after 8.97 vs. 10.07 s. Preliminary: during two of the Delta starts something else was reading from the same drive, which is why the ranges overlap; the two undisturbed Delta starts took 8.90 and 9.07 s, the llama.cpp starts 10.35–10.56 s. Earlier (12 Dec 2026, server ready): 10.7 vs. 10.7 s (1.00×).

² Server of 0.1.0-beta.9, llama.cpp b13050 on 16 cores, measured on 19 Dec 2026 with a warm-up run and alternating order, median of 3 runs, valid. Writing and finished answer: both with MTP draft. Prefill 16K: level, because the lead is under 3 % (the ranges are separate).

³ Delta with draft against the better of llama.cpp's two settings by median, here with draft (MTP): 373.8 tok/s [333.4–389.4]; without draft 363.0 [357.9–395.0]. Delta 377.4 [375.8–378.9]; otherwise as ². Level: the ranges overlap. llama.cpp varies by about ±5 % between runs here. Earlier (17 Dec 2026, llama.cpp on 4 cores): 376.9 vs. 361.2 (1.04×).

⁴ Accuracy check with short texts (512 tokens, prose), measured on 12 and 14 Dec 2026 on the RTX 5090; the reference is the unrounded calculation of the same file. **Corrected on 23 Dec 2026:** the previous values (struck through) came from the first 16 of 128 texts. With all 128 texts: Delta 0.125 (95%: 0.105 to 0.146), llama.cpp b13050 0.126 (0.104 to 0.154). Paired per text, Delta minus llama.cpp −0.002 (−0.018 to +0.012), no difference proven. Same first word 93.7% for both.

### 1.5 Gemma 4 26B-A4B – RTX 5090

As in 1.4: since 0.1.0-beta.10 the app runs Gemma 4 on Delta; Gemma 4 now also understands images in Delta (12B, 26B-A4B, 31B).

**Measured again on 19 Dec 2026** with the server of 0.1.0-beta.9 and llama.cpp on 16 cores (see 1.4). The two
accuracy rows are from 13 Dec 2026 and still preliminary; they do not depend on the number of cores.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s) ¹</td><td align="right"><b>9.19</b></td><td align="right">9.16</td><td align="right">⚪ <b>1.00×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s) ²</td><td align="right"><b>16,008.5</b></td><td align="right">11,463.9</td><td align="right">🟢 <b>1.40×</b></td></tr>
<tr><td align="left">Prefill 8K (tok/s) ²</td><td align="right"><b>14,128.6</b></td><td align="right">12,802.0</td><td align="right">🟢 <b>1.10×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s) ²</td><td align="right"><b>13,224.1</b></td><td align="right">12,655.9</td><td align="right">🟢 <b>1.04×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s) ²</td><td align="right"><s>383.2</s></td><td align="right"><s>345.0</s></td><td align="right"><s>1.11×</s></td></tr>
<tr><td align="left">Finished answer 2K → 512 tokens (s) ²</td><td align="right"><s>1.526</s></td><td align="right"><s>1.613</s></td><td align="right"><s>1.06×</s></td></tr>
<tr><td align="left">8 agents at once (tok/s) ³</td><td align="right"><s>759.9</s></td><td align="right"><s>744.7</s></td><td align="right"><s>1.02×</s></td></tr>
<tr><td align="left">Distance to the original (KL, 512-token set) ⁴</td><td align="right">0.355 <s>0.3376</s></td><td align="right">0.359 <s>0.3591</s></td><td align="right">⚪ no proven difference <s>1.06×</s></td></tr>
<tr><td align="left">Same first word as the original (%) ⁴</td><td align="right">85.01 <s>85.705</s></td><td align="right">85.214</td><td align="right">⚪ no proven difference <s>1.01×</s></td></tr>
</tbody>
</table>

**Struck through:** These rows were measured with the server of 0.1.0-beta.9. With draft, llama.cpp suggested at most 3
tokens at once. It may be faster with longer drafts; we have not measured that here. The comparisons for writing and for
the finished answer therefore do not count. We will measure them again. Loading, prefill and accuracy are not affected.
The row with 8 agents also does not apply to 0.1.0-beta.12, because the faster path is now off by default for 26B-A4B with several chats. We have not measured how fast it is without it.

¹ Draft head loaded too (llama.cpp with MTP), file cache cleared before every run and at least 80 % read from the drive. Server of 0.1.0-beta.9, measured on 19 Dec 2026, valid: 9.19 s [8.95–9.64] (4 starts) vs. 9.16 s [8.97–10.33] (5 starts). Level: the ranges overlap. Earlier (14 Dec 2026): 8.671 vs. 9.236 s (1.07×).

² Server of 0.1.0-beta.9, llama.cpp b13050 on 16 cores, measured on 19 Dec 2026 with a warm-up run and alternating order, median of 3 runs, valid. Writing and finished answer: both with MTP draft.

³ Delta with draft against the better of llama.cpp's two settings by median, here without draft: 744.7 tok/s [670.6–759.5]; with draft 565.0. Delta 759.9 [758.4–761.7]; otherwise as ². Level: the ranges overlap. With 16 cores llama.cpp is about 12 % faster here than with 4 (744.7 instead of 665.0 tok/s). Earlier (16 Dec 2026, llama.cpp on 4 cores): 696.1 vs. 665.0 (1.05×). Measured on the faster path of 0.1.0-beta.9; does not apply to 0.1.0-beta.12.

⁴ Accuracy check with 128 texts against llama.cpp with the same file, with one slot. The reference is the unrounded calculation of the same file. **Corrected on 23 Dec 2026:** with the computation of 0.1.0-beta.12 (32,640 positions), Delta is at 0.355 (95%: 0.318 to 0.394), llama.cpp b13050 at 0.359 (0.322 to 0.398). Paired per text, Delta minus llama.cpp −0.004 (−0.021 to +0.013), Delta closer in 63 of 128 texts. PPL against llama.cpp +1.12 % (−1.1 to +3.5). Same first word −0.21 points (−0.65 to +0.23). No proven difference. Same texts, same reference and the same llama.cpp run as on 12 Dec 2026; only Delta was computed again. The struck-through values come from a development build of 12 Dec 2026; the 16K part will follow.

### 1.6 Default model of the app: Qwen4-35B-A3B Uncensored by huihui-ai, UD-IQ4_XS – RTX 5090

Delta started the way the app starts it: 2 slots, context 360,448 per slot, K/V int8, MTP draft, with vision part.
llama.cpp b13050 without draft; it was not measured here with the MTP head of the file. The same file with vision
part, otherwise the flags of table 1.1, 1 slot with context 360,448. Server of 0.1.0-beta.8, measured alternately on 18 Dec 2026, RTX 5090 at 400 W; median of 2 runs (Delta)
and 3 runs (llama.cpp), all valid.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp, without draft</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Warm load to first answer (s) ¹</td><td align="right"><b>3.76</b></td><td align="right">9.98</td><td align="right">🟢 <b>2.66×</b></td></tr>
<tr><td align="left">Chat, 1 conversation (tok/s)</td><td align="right">474.9</td><td align="right"><s>200.6</s></td><td align="right"><s>2.37×</s></td></tr>
</tbody>
</table>

**Struck through:** For writing, llama.cpp ran without draft here, Delta with MTP draft. With draft, llama.cpp may be
faster; we have not measured that. This comparison therefore does not count. We will measure it again.

¹ Factor from the unrounded values; the rounded values would give 2.65.

### 1.7 Gemma 4 26B-A4B with experts in system memory – RTX A4000

New in 0.1.0-beta.10: when not all experts fit on the card and the connection to the card is slower than 5 GB/s, Delta
computes the experts in system memory on the processor (CPU path) instead of copying them to the card.

Conditions: Gemma 4 26B-A4B UD-Q4_K_XL, RTX A4000 (16 GB, PCIe 3.0 x4, measured 3.2–3.9 GB/s), Windows, card limited to
16 GiB or 10 GB, 128 tokens written after the prompt. Development build of the 0.1.0-beta.10 server,
measured on 19 Dec 2026, median of 3 runs, valid; the answers with the CPU path are the same as without. llama.cpp
b13050 with the same file (with vision part), without expert cache, `-ngl 999 --n-cpu-moe N` with the best N for each setting (10 for 16 GiB,
22 for 10 GB), 16 cores.

**Withdrawn on 23 Dec 2026:** all comparisons with llama.cpp in this section. llama.cpp ran here without expert cache and without a
draft, Delta with MTP draft. The comparison is withdrawn and will be measured again. The llama.cpp values and the factors are struck
through. Delta's own values with one chat remain.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">16 GiB, 1 chat: writing after 1K prompt (tok/s)</td><td align="right">59.5</td><td align="right"><s>49.4</s></td><td align="right"><s>1.20×</s></td></tr>
<tr><td align="left">16 GiB, 1 chat: writing after 8K prompt (tok/s)</td><td align="right">71.3</td><td align="right"><s>49.0</s></td><td align="right"><s>1.46×</s></td></tr>
<tr><td align="left">16 GiB, 1 chat: writing after 32K prompt (tok/s)</td><td align="right">48.3</td><td align="right"><s>45.6</s></td><td align="right"><s>1.06×</s></td></tr>
<tr><td align="left">16 GiB, 4 chats at once: writing after 1K prompt (tok/s, sum) ¹</td><td align="right"><s>56.6</s></td><td align="right"><s>91.3</s></td><td align="right"><s>0.62×</s></td></tr>
<tr><td align="left">16 GiB, 4 chats at once: writing after 8K prompt (tok/s, sum) ¹</td><td align="right"><s>42.2</s></td><td align="right"><s>35.6</s></td><td align="right"><s>1.19×</s></td></tr>
<tr><td align="left">10 GB, 1 chat: writing after 1K prompt (tok/s) ²</td><td align="right">36.8</td><td align="right"><s>32.4</s></td><td align="right"><s>1.14×</s></td></tr>
<tr><td align="left">10 GB, 1 chat: writing after 8K prompt (tok/s)</td><td align="right">42.3</td><td align="right"><s>35.6</s></td><td align="right"><s>1.19×</s></td></tr>
<tr><td align="left">10 GB, 1 chat: writing after 32K prompt (tok/s)</td><td align="right">33.8</td><td align="right"><s>31.8</s></td><td align="right"><s>1.06×</s></td></tr>
<tr><td align="left">10 GB, 4 chats at once: writing after 1K prompt (tok/s, sum) ¹</td><td align="right"><s>35.4</s></td><td align="right">not measured</td><td align="right">–</td></tr>
</tbody>
</table>

**Rows with 4 chats:** Delta's values do not apply to 0.1.0-beta.12. The faster path is now off by default for 26B-A4B with several chats; we have not measured how fast it is without it. The comparison with llama.cpp is withdrawn anyway.

¹ 4 slots (`-np 4`), context 9,216, tokens per second of all four chats together.

² Range of Delta 36.5–37.5 tok/s. <s>Level: the ranges touch (llama.cpp 32.3–36.5 tok/s).</s>

Ranges of the other rows (Delta / llama.cpp, tok/s; the llama.cpp values belong to the withdrawn comparison): 16 GiB 1 chat 56.2–66.8 / 48.4–51.7, 61.4–80.9 / 46.4–52.2,
46.0–53.1 / 44.1–45.7; 4 chats 55.0–59.9 / 86.7–91.8, 40.7–42.2 / 35.2–35.7; 10 GB 37.0–46.9 / 32.7–36.0, 32.8–35.3 /
31.8–32.0.

Compared with Delta without the CPU path (experts copied to the card, same rows in the same order): 45.1, 52.8, 38.8,
27.5, 27.9, 7.2, 8.6, 8.0 and 7.1 tok/s; the CPU path is 1.25×, 1.35×, 1.24×, 2.18×, 1.51×, 5.09×, 4.94×, 4.41× and
5.09× as fast (median of the ratio per run). Here too, the values with 4 chats do not apply to 0.1.0-beta.12, nor do their ranges above.

Prefill is the same with and without the CPU path (8K prompt, 16 GiB: 891 against 894 tok/s<s>; llama.cpp 356</s>). 64K was
not measured. On an RTX 5090 (PCIe 5.0 x16) the CPU path is about 32 % slower than copying to the card (158 against
233 tok/s); there it stays off.

### 1.8 Gemma 4 26B-A4B on two graphics cards – RTX 5090 + RTX A4000

New in 0.1.0-beta.10, **experimental and off by default**, only Gemma 4 26B-A4B, tested
on Windows only: experts that do not fit on the first card are placed on a second card. Both programs on the same two
cards.

Conditions: Gemma 4 26B-A4B UD-Q4_K_XL, context 32,768, 128 tokens written after the prompt. RTX 5090 at 400 W as first
card with an **artificial reserve**, so that by plan only about 10 % of the experts (386 of 3,712) fit on it (11.6–12.5 % during the runs); RTX A4000 as
second card, otherwise free. Windows. Development build of the 0.1.0-beta.10 server, measured on 19 Dec 2026, median of
3 paired runs, valid; same answers with one and with two cards. llama.cpp b13050 with the same file on both cards,
`-ts 2,3` (better than `-ts 1,2`: 89.6 and 86.3 tok/s). Graphics memory used on the RTX 5090 at the end of each run,
including 2.2–2.3 GiB for the desktop: Delta 10.4–10.6 GiB, llama.cpp 10.1 GiB.

**Struck through:** For writing, llama.cpp ran without draft here, Delta with MTP draft. With draft, llama.cpp may be
faster; we have not measured that. These comparisons therefore do not count. We will measure them again. Delta's own
values remain.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp, without draft</th><th align="right" width="140">Factor (llama.cpp without draft)</th></tr></thead>
<tbody>
<tr><td align="left">1 chat: writing after 1K prompt (tok/s)</td><td align="right">132.4</td><td align="right"><s>93.6</s></td><td align="right"><s>1.41×</s></td></tr>
<tr><td align="left">1 chat: writing after 8K prompt (tok/s)</td><td align="right">103.1</td><td align="right"><s>90.7</s></td><td align="right"><s>1.14×</s></td></tr>
</tbody>
</table>

Ranges (Delta / llama.cpp, tok/s): 102.7–136.8 / 91.3–93.8 and 94.2–109.1 / 87.9–91.1.

Against Delta with one card (same reserve, experts copied to the card): 105.9 [91.9–111.4] and 93.6 [89.5–96.0] tok/s.
The ranges overlap, so a gain over one card alone is **not proven yet**. Prefill 1K / 8K: Delta with two cards 3,375 /
5,627, llama.cpp 2,795 / 4,213 tok/s.

### 1.9 Gemma 4 E4B and E2B against llama.cpp – RTX A4000

New in 0.1.0-beta.11: the two small Gemma 4 models run on Delta, by default with images and with MTP draft.

**Struck through:** For writing, llama.cpp ran without draft here, Delta with MTP draft. With draft, llama.cpp may be
faster; we have not measured that. The comparisons for writing and for the finished answer therefore do not count. We
will measure them again. Prefill and the time to the first token after an image are not affected.

Conditions: Gemma 4 E4B and E2B, each UD-Q4_K_XL by unsloth with image part `mmproj-F16`; RTX A4000 (16 GB), alone on
the card; Windows; one chat, context 8,192, thinking off, temperature 0. Pre-release build of the 0.1.0-beta.11 server
with the same server code as the shipped package, default settings, **with MTP draft** (default). llama.cpp b13050,
started as in the app, **without draft** (`-c 8192 -np 1 --jinja -ngl 999`, with images also `--mmproj`). Measured on
20 Dec 2026: every run with a freshly started server and one warm-up question, Delta and llama.cpp alternating, median of
3 runs. Short question: 28 prompt tokens; long text: 2,842 prompt tokens; 256 tokens of answer each. Images: PNG 512×288
(small) and 1280×720 (large) with the same question, 128 tokens of answer. Other cards were not measured for these models.

**Gemma 4 E4B**

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th><th align="right" width="140">at least ¹</th></tr></thead>
<tbody>
<tr><td align="left">Writing, short question (tok/s)</td><td align="right"><s>105.4</s></td><td align="right"><s>83.0</s></td><td align="right"><s>1.27×</s></td><td align="right"><s>1.26×</s></td></tr>
<tr><td align="left">Writing after 2.8K text (tok/s)</td><td align="right"><s>129.7</s></td><td align="right"><s>80.5</s></td><td align="right"><s>1.61×</s></td><td align="right"><s>1.59×</s></td></tr>
<tr><td align="left">Prefill 2.8K text (tok/s)</td><td align="right"><b>5,211</b></td><td align="right">5,026</td><td align="right">⚪ <b>1.04×</b></td><td align="right">1.03×</td></tr>
<tr><td align="left">Finished answer, short question, 256 tokens (s)</td><td align="right"><s>2.46</s></td><td align="right"><s>3.21</s></td><td align="right"><s>1.30×</s></td><td align="right"><s>1.29×</s></td></tr>
<tr><td align="left">Finished answer after 2.8K text, 256 tokens (s)</td><td align="right"><s>2.52</s></td><td align="right"><s>3.73</s></td><td align="right"><s>1.48×</s></td><td align="right"><s>1.48×</s></td></tr>
<tr><td align="left">Small image: first token (ms)</td><td align="right"><b>90</b></td><td align="right">119</td><td align="right">🟢 <b>1.32×</b></td><td align="right">1.15×</td></tr>
<tr><td align="left">Large image: first token (ms) ²</td><td align="right"><b>216</b></td><td align="right">208</td><td align="right">🔴 <b>0.96×</b></td><td align="right">0.95×</td></tr>
<tr><td align="left">Writing after small image (tok/s)</td><td align="right"><s>131.9</s></td><td align="right"><s>83.1</s></td><td align="right"><s>1.59×</s></td><td align="right"><s>1.59×</s></td></tr>
<tr><td align="left">Writing after large image (tok/s)</td><td align="right"><s>126.4</s></td><td align="right"><s>82.6</s></td><td align="right"><s>1.53×</s></td><td align="right"><s>1.53×</s></td></tr>
</tbody>
</table>

**Gemma 4 E2B**

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th><th align="right" width="140">at least ¹</th></tr></thead>
<tbody>
<tr><td align="left">Writing, short question (tok/s)</td><td align="right"><s>158.3</s></td><td align="right"><s>138.4</s></td><td align="right"><s>1.14×</s></td><td align="right"><s>1.13×</s></td></tr>
<tr><td align="left">Writing after 2.8K text (tok/s)</td><td align="right"><s>203.0</s></td><td align="right"><s>134.8</s></td><td align="right"><s>1.51×</s></td><td align="right"><s>1.48×</s></td></tr>
<tr><td align="left">Prefill 2.8K text (tok/s)</td><td align="right"><b>14,517</b></td><td align="right">12,422</td><td align="right">🟢 <b>1.17×</b></td><td align="right">1.11×</td></tr>
<tr><td align="left">Finished answer, short question, 256 tokens (s)</td><td align="right"><s>1.64</s></td><td align="right"><s>1.98</s></td><td align="right"><s>1.21×</s></td><td align="right"><s>1.19×</s></td></tr>
<tr><td align="left">Finished answer after 2.8K text, 256 tokens (s)</td><td align="right"><s>1.46</s></td><td align="right"><s>2.13</s></td><td align="right"><s>1.46×</s></td><td align="right"><s>1.44×</s></td></tr>
<tr><td align="left">Small image: first token (ms)</td><td align="right"><b>65</b></td><td align="right">84</td><td align="right">🟢 <b>1.29×</b></td><td align="right">1.06×</td></tr>
<tr><td align="left">Large image: first token (ms) ²</td><td align="right"><b>163</b></td><td align="right">155</td><td align="right">🔴 <b>0.95×</b></td><td align="right">0.93×</td></tr>
<tr><td align="left">Writing after small image (tok/s)</td><td align="right"><s>191.6</s></td><td align="right"><s>138.7</s></td><td align="right"><s>1.38×</s></td><td align="right"><s>1.34×</s></td></tr>
<tr><td align="left">Writing after large image (tok/s)</td><td align="right"><s>168.0</s></td><td align="right"><s>138.0</s></td><td align="right"><s>1.22×</s></td><td align="right"><s>1.20×</s></td></tr>
</tbody>
</table>

For times the factor is llama.cpp ÷ Delta; above 1 Delta is faster.

¹ Worst Delta run against best llama.cpp run. Prefill E4B: on par, because the lead there is below 3 %.

² After a large image the first word comes slightly later with Delta (8 ms)<s>; writing afterwards is faster</s>.

Ranges (Delta / llama.cpp, in row order): E4B 104.8–106.8 / 82.8–83.2, 129.0–131.5 / 80.3–80.9, 5,169–5,244 / 4,994–5,032, 2.43–2.48 / 3.20–3.21, 2.48–2.52 / 3.72–3.74, 88–103 / 118–125, 214–218 / 207–209, 131.9–132.0 / 83.0–83.1, 126.4–126.4 / 82.6–82.7; E2B 157.4–158.6 / 138.0–139.3, 201.9–203.3 / 134.4–136.3, 14,049–14,620 / 11,973–12,638, 1.63–1.65 / 1.97–1.98, 1.45–1.46 / 2.10–2.13, 64–66 / 70–89, 162–167 / 155–160, 189.5–192.0 / 138.3–141.7, 167.9–168.2 / 137.6–140.5.

### 1.10 Muse Glimmer 1.5 30B – RTX 5090 and RTX A4000

Table 1.10, with versions, cards and settings, is in the [benchmarks for 0.1.0-beta.12](benchmarks/v0.1.0-beta.12/README.md);
the conditions of each run are in [RUNS](benchmarks/v0.1.0-beta.12/RUNS.md).

### 1.11 Qwen4-35B-A3B UD-Q4_K_XL – NVIDIA DGX Spark, RTX 5090 and RTX A4000 (short comparison, llama.cpp `3e9bf4a`)

Table 1.11, with versions, cards, settings and footnotes, is in the [benchmarks for 0.1.0-beta.13](benchmarks/v0.1.0-beta.13/README.md);
the conditions of each run are in [RUNS](benchmarks/v0.1.0-beta.13/RUNS.md). It was measured with another procedure than
table 1.1 (draft head loaded, prompt not cached, two runs per cell) and a newer llama.cpp; its values are not comparable
with table 1.1. The RTX A4000 was measured again with llama.cpp's expert cache (footnote ² at the table); for writing the table
also compares with llama.cpp without the cache, which is faster there (footnote ⁴).

### 1.12 Qwen4-35B-A3B UD-Q4_K_XL – RTX PRO 6000 and RTX 4070 Ti (short comparison, llama.cpp `3e9bf4a`)

Table 1.12 is in the same [benchmarks for 0.1.0-beta.13](benchmarks/v0.1.0-beta.13/README.md#qwen4-35b-a3b-ud-q4_k_xl-against-llamacpp--rtx-pro-6000-and-rtx-4070-ti-one-chat),
measured in the same way as table 1.11 with the Delta server of 30 Dec 2026 on two Linux machines. RTX PRO 6000 at 400 W:
prefill 2K 1.99×, prefill 16K 1.81×; writing after 1K 1.69× and after 8K 1.17×, preliminary. Writing comes from a control run
in which both programs waited 60 s after start: the answers had only 18 tokens, and in the normal run Delta's writing
rate scattered strongly (footnote ⁵ at the table). RTX 4070 Ti (12 GB), llama.cpp with its expert cache: prefill 2K 1.25×,
prefill 16K 1.13×; writing after 1K 1.11× (preliminary), after 8K 0.96× (llama.cpp ahead); Delta wrote without draft there
(footnote ⁶).

**Caveat for 1.11 and 1.12:** llama.cpp ran there with `-ub 512`, its default; on the RTX 5090 it reads about 45 % faster
with `-ub 2048`. The prefill factors of these two tables are therefore not measured against its best setting. Table 1.13
replaces the RTX 5090 values and the prefill of the RTX PRO 6000 and the DGX Spark there.

### 1.13 Qwen4-35B-A3B and Muse Glimmer 1.5 30B – RTX 5090 (600 W), RTX PRO 6000, NVIDIA DGX Spark, Intel Arc Pro B70 (llama.cpp `3e9bf4a`, best setting)

Table 1.13 is in the [benchmark table for 0.1.0-beta.13](benchmarks/v0.1.0-beta.13/README.md#measured-again-with-llamacpps-best-setting--rtx-5090-600-w-rtx-pro-6000-nvidia-dgx-spark-intel-arc-pro-b70),
the conditions per run in [RUNS](benchmarks/v0.1.0-beta.13/RUNS.md#measured-again-with-llamacpps-best-setting-30-dec-2026).
For llama.cpp each cell counts its fastest measured setting (draft length 3, 5 or 7; on the RTX 5090 also `-ub` 512, 1024 or
2048; on the B70 SYCL or Vulkan, also without a draft). Code and prose separately, answers of at least 256 tokens.

## 2 Delta-HydraGen compared with Basalt

### Qwen4 with vision part, in Basalt's own format (bf16 with NVFP4 experts, K/V int8)

The app does not offer Delta's NVFP4 line for the RTX 50 yet ([Known limitations](KNOWN_LIMITATIONS.md)).

Conditions: Basalt commit 9c51e137 (`v0.6.2-560-g9c51e137`, 4 Dec 2026, from github.com/jesdga95/basalt, built
ourselves on Windows); Qwen4-35B-A3B as a Basalt package from the bf16 weights with Basalt's own NVFP4 experts,
K/V int8, MTP draft as default. Delta: server of 0.1.0-beta.8 on the same line with NVFP4 experts. RTX 5090 with a
power limit of 400 W, PCIe Gen5 x16, driver 621.40, Windows; both programs on the same CPU half (16 logical cores).
Same prompts and procedure for both, measured alternately on 18 Dec 2026, median of 3 runs; all 17 rows valid (3 of
3 runs per program). These values replace those of 12 and 14 Dec 2026.

Delta is ahead in 15 of 17 rows, level in two (prefill 128K; finished answer 16K, measured again on 19 Dec 2026 for 0.1.0-beta.10). In every row except prefill 128K and finished answer 16K the ranges of the three runs of the two programs do not overlap.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">Basalt</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s)</td><td align="right"><b>5.37</b></td><td align="right">8.98</td><td align="right">🟢 <b>1.67×</b></td></tr>
<tr><td align="left">Warm load to first answer (s)</td><td align="right"><b>4.57</b></td><td align="right">10.81</td><td align="right">🟢 <b>2.37×</b></td></tr>
<tr><td align="left">Prefill 512 tokens (tok/s)</td><td align="right"><b>11,588</b></td><td align="right">3,798</td><td align="right">🟢 <b>3.05×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>19,246</b></td><td align="right">12,972</td><td align="right">🟢 <b>1.48×</b></td></tr>
<tr><td align="left">Prefill 8K (tok/s)</td><td align="right"><b>19,527</b></td><td align="right">17,307</td><td align="right">🟢 <b>1.13×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><b>18,383</b></td><td align="right">17,349</td><td align="right">🟢 <b>1.06×</b></td></tr>
<tr><td align="left">Prefill 16K: time to first token (ms)</td><td align="right"><b>910</b></td><td align="right">963</td><td align="right">🟢 <b>1.06×</b></td></tr>
<tr><td align="left">Prefill 64K (tok/s)</td><td align="right"><b>18,079</b></td><td align="right">17,438</td><td align="right">🟢 <b>1.04×</b></td></tr>
<tr><td align="left">Prefill 128K (tok/s) ¹</td><td align="right"><b>17,373</b></td><td align="right">16,901</td><td align="right">⚪ <b>1.03×</b></td></tr>
<tr><td align="left">Prefill 16K cold, new text (tok/s)</td><td align="right"><b>18,493</b></td><td align="right">12,000</td><td align="right">🟢 <b>1.54×</b></td></tr>
<tr><td align="left">Prefill 16K strictly cold, after restart (tok/s)</td><td align="right"><b>16,132</b></td><td align="right">7,811</td><td align="right">🟢 <b>2.07×</b></td></tr>
<tr><td align="left">16K strictly cold: start to answer (s)</td><td align="right"><b>6.94</b></td><td align="right">16.20</td><td align="right">🟢 <b>2.33×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s)</td><td align="right"><b>540.3</b></td><td align="right">521.3</td><td align="right">🟢 <b>1.04×</b></td></tr>
<tr><td align="left">Finished answer 16K → 1,024 tokens (s) ²</td><td align="right"><b>2.064</b></td><td align="right">2.065</td><td align="right">⚪ <b>1.00×</b></td></tr>
<tr><td align="left">8 agents at once, with draft (tok/s)</td><td align="right"><b>1,373</b></td><td align="right">1,037</td><td align="right">🟢 <b>1.32×</b></td></tr>
<tr><td align="left">16 agents at once, with draft (tok/s)</td><td align="right"><b>1,711</b></td><td align="right">1,312</td><td align="right">🟢 <b>1.30×</b></td></tr>
<tr><td align="left">32 agents at once (tok/s)</td><td align="right"><b>1,877</b></td><td align="right">1,532</td><td align="right">🟢 <b>1.23×</b></td></tr>
</tbody>
</table>

¹ Level: the ranges of the three runs overlap (Delta 16,762–17,393, Basalt 16,408–16,969 tok/s), so there is no proven difference. For both programs 2,560 MiB of GPU memory were occupied by other processes.

² Level: 2.064 against 2.065 s (factor 1.00×); the ranges of the three runs overlap (Delta 2.042–2.077, Basalt 2.063–2.069 s). Measured again on 19 Dec 2026 with a development build of the 0.1.0-beta.10 server, same procedure; on 18 Dec 2026 with the server of 0.1.0-beta.8 Basalt was ahead (2.06 against 2.14 s, 0.96×).

## 3 New and highlights

Measurements of their own, each with the conditions given in its text.

### New

- **Checked against the original weights: no proven difference in KL distance from llama.cpp.** Neutral reference from the BF16 original weights of Qwen4-35B-A3B (128 text sections × 512 tokens), Delta on its default path with K/V int8 vs. llama.cpp (version b13050, default K/V f16) with the same file, measured on 17 Dec 2026: KL distance UD-Q4_K_XL 0.0730 vs. 0.0737, huihui UD-IQ4_XS 0.1245 vs. 0.1255, dealignai Q4_K_M 0.1538 vs. 0.1529, Heretic IQ3_XXS 0.4238 vs. 0.4257. Lower than llama.cpp in three of the four files, 0.0009 higher with dealignai Q4_K_M (paired difference, 95 % range −0.0011 to +0.0029); no KL difference exceeds the measurement spread. Three of the four files (huihui-ai, dealignai, Heretic) come from modified versions of the model; their distance to the original includes that modification, equally for both programs. Top-1 agreement with the original: huihui 0.28 points lower than llama.cpp (95 % range −0.55 to −0.02), dealignai 0.34 points higher (+0.07 to +0.61), the other two level. On the exact path, which is not the default, Delta with UD-Q4_K_XL is closer to the original than llama.cpp: 0.0711 vs. 0.0737 (paired difference −0.0026, 95 % range −0.0044 to −0.0008).
- **Default model fully on the GPU: ≈ 450 tok/s.** Qwen4-35B-A3B Uncensored by huihui-ai in UD-IQ4_XS, the default model from beta.7 on, on an RTX 5090 (400 W) with the Windows desktop running, measured the way the app starts it (K/V int8, vision on, MTP on): 448 tok/s for one request, prefill 8K 11,841 tok/s, fully on the GPU with no borrowed experts, ready after 4.9 s (first start 15.9 s). With 2 slots no speed loss for a single conversation (450.1 vs. 447.5 tok/s). Median of 3 runs, 17 Dec 2026.
- **Tools with the default model: 9 of 9.** huihui UD-IQ4_XS passes the live tool test (tool call, web search reading a page, several calls in a row, three times each): 9 of 9 through the app on an RTX A4000 under Windows and 9 of 9 on an RTX 4070 Ti under Linux, including three parallel calls in one answer (17 Dec 2026). In beta.7 tools are active at first start from 24 GB; on smaller GPUs pick huihui in the list.
- **Default model on 12 GB under Linux: 120.6 tok/s.** huihui UD-IQ4_XS on an RTX 4070 Ti (12 GB, PCIe Gen4 x16) under Linux with the beta.7 Linux server: 120.6 tok/s with MTP; GPU memory limited to 10,240 MiB 78.5 tok/s, limited to 8,192 MiB 60.6 tok/s (there without drafting). Measured on 17 Dec 2026.

### Highlights

- **More accurate than Basalt in the same format: 0.76–0.83×.** KL distance to the BF16 original relative to Basalt, NVFP4 line: prefill 0.76×, generation 0.83× (checked against Basalt's own bound). Same format, less deviation.
- **Ready fast: 1.67–2.37×.** Load to first answer vs. Basalt in the same format (NVFP4): cold 5.37 vs 8.98 s, warm 4.57 vs 10.81 s (median of 3 runs, 18 Dec 2026). Vs. llama.cpp with the same file, warm 2.51× (Qwen4-35B-A3B UD-Q4_K_XL, 18 Dec 2026, table 1.1). The earlier value is withdrawn, both programs had only 4 or 12 logical processors there: <s>warm 2.1× (measured on 10 Dec 2026)</s>. The vision part loads in the background after 'ready'.
- **Drafting without side effects: 24 of 24.** With MTP drafting, answers of Qwen4-35B-A3B at T 0 are identical to those without drafting (bit-identical with vision too; checked in every new version). llama.cpp: 12 of 24.
- **Cold starts are Delta's home turf: 2.07×.** Prefill 16K after a restart vs Basalt (16,132 vs 7,811 tok/s, median of 3 runs, 18 Dec 2026); Delta no longer reads from disk during prefill.
- **Repeated preamble: 22–55 ms.** Answer to a known 15K preamble instead of 1.2 s (anchor kept in RAM).
- **Context is never cut off: 1M tokens.** One million tokens for Qwen4 on a single RTX 5090: K/V lives in RAM, the GPU fetches only the blocks it needs (prefill 280 s).
- **Not just Blackwell: RTX 30, 40, 50.** Basalt runs only on NVIDIA Blackwell. Delta also runs on RTX 30 and 40, there with the exact UD file; tested on RTX A4000 and RTX 4070 Ti, on Windows and Linux (Ubuntu).
- **Works with little RAM too: 3 to 5% slower.** If RAM can't hold the whole lookup table of Qwen4-35B-A3B (11.5 GB), Delta reads its rows ahead from SSD: generation is 3 to 5% slower, same output (measured on 7 Dec 2026, one chat with drafting).
- **Images without waiting: +0 s.** Vision is on by default and loads in the background after 'ready'; an early image waits briefly. UD is ready as fast as without vision (5.63 vs 5.57 s).
- **Several agents with drafting: 1.32×.** 8 agents at once on the NVFP4 line vs. Basalt (1,373 vs 1,037 tok/s, median of 3 runs, 18 Dec 2026); 32 agents 1.23× (1,877 vs 1,532 tok/s).
- **Qwen4 with only 10 GB.** Comparison withdrawn. Reason and new values: table 1.2. <s>Qwen4 with only 10 GB: 5.2×. Qwen4-35B-A3B in UD-Q3_K_XL (unsloth) on an RTX 4070 Ti with GPU memory limited to exactly 10,240 MiB (RTX 3080 10 GB class), PCIe Gen4 x16, RAM limited to 32 GB, Linux: Delta (build of 15 Dec 2026) writes 113.8 tok/s with MTP, llama.cpp (version b13050) with the same file 22.0 tok/s (in its best setting). Without draft 83.9 vs. 21.8 tok/s (3.8×), prefill 2K 584 vs. 1,352 ms (2.3×). Median of 3 runs, 15 Dec 2026. All experts fit on the card; when RAM is tight, Delta reads the large lookup table (11.5 GB) from the SSD, so much less RAM is needed.</s>
- **Qwen4 on 12 GB.** Comparison withdrawn. Reason and new values: table 1.2. <s>Qwen4 on 12 GB: 5.0×. Qwen4-35B-A3B in UD-Q3_K_XL (unsloth) on an RTX 4070 Ti with 12 GB under Linux (PCIe Gen4 x16): Delta writes 119.9 tok/s with MTP, llama.cpp (version b13050) with the same file 23.8 tok/s (in its best setting). Without draft 81.1 tok/s (3.4×), prefill 2K 873 vs. 1,206 ms (1.38×). Median of 3 runs, 13 Dec 2026; experts that do not fit on the card are kept in system RAM. When RAM is tight, Delta reads the large lookup table (11.5 GB) from the SSD, so much less RAM is needed.</s>
- **Strong on small GPUs.** Comparison withdrawn (reason: table 1.2). <s>Strong on small GPUs: 3.3×. On an RTX 4070 Ti (12 GB, Linux) Delta writes 3.3× as fast as llama.cpp with the same UD file (98 vs 30 tok/s), the finished 2K→512 answer arrives after 5.8 s instead of 22.6 s, prefill 1.9–2.2×. First answer after start: warm 2.9 s instead of 4.9 s, cold 5.1 s instead of 11.1 s.</s>
- **More precise quantization on 12 GB.** Comparison withdrawn. Reason and new values: table 1.2. <s>More precise quantization on 12 GB: 3.0×. Qwen4-35B-A3B in UD-Q4_K_XL (unsloth) on an RTX 4070 Ti with 12 GB under Linux (PCIe Gen4 x16, RAM limited to 32 GB): Delta (13 Dec 2026) writes 104.5 tok/s with MTP, llama.cpp (version b13050) with the same file 35.4 tok/s (in its best setting). Without draft 78.6 vs. 31.2 tok/s (2.5×), prefill 2K 686 vs. 1,337 ms (1.95×). Median of 3 runs, 13 Dec 2026.</s>
- **8 agents on a 10 GB GPU.** Comparison withdrawn (reason: table 1.2). <s>8 agents on a 10 GB GPU: 3.2×. Qwen4-35B-A3B in UD-Q3_K_XL (unsloth), RTX 4070 Ti limited to exactly 10,240 MiB (RTX 3080 10 GB class), PCIe Gen4 x16, RAM limited to 32 GB, Linux: 8 concurrent requests, Delta (build of 15 Dec 2026) 203.0 tok/s vs. llama.cpp (version b13050) with the same file 64.3 tok/s. Median of 3 runs, 15 Dec 2026. On a real 12 GB card on 13 Dec 2026: 205.7 vs. 68.0 tok/s (3.0×).</s>
- **Even with little free RAM.** Comparison withdrawn (reason: table 1.2). <s>Even with little free RAM: 3.7×. Qwen4-35B-A3B in UD-Q3_K_XL (unsloth), RTX 4070 Ti limited to exactly 10,240 MiB, Linux, only 16 GiB RAM free (limited; rest occupied, cold page cache, NVMe): Delta (build of 15 Dec 2026) writes 81.5 tok/s with MTP, llama.cpp (version b13050) with the same file 22.3 tok/s. Without draft 63.1 vs. 21.6 tok/s (2.9×), prefill 2K 754 vs. 1,749 ms (2.3×). Median of 3 runs, 15 Dec 2026. On 13 Dec 2026 with only 8 GiB free (card emulated at the time): 31.7 vs. 17.6 tok/s (1.8×).</s>
- **35B model on an 8 GB GPU.** Comparison withdrawn. Reason and new values: table 1.2. <s>35B model on an 8 GB GPU: 3.8×. Qwen4-35B-A3B in UD-Q3_K_XL (unsloth), RTX 4070 Ti limited to exactly 8,192 MiB (RTX 3070 / 4060 Ti 8 GB class), PCIe Gen4 x16, RAM limited to 32 GB, Linux: Delta (build of 15 Dec 2026) writes 77.7 tok/s with MTP, llama.cpp (version b13050) with the same file 20.6 tok/s (in its best setting). Without draft 67.2 vs. 19.9 tok/s (3.4×), prefill 2K 883 vs. 1,573 ms (1.78×). Median of 3 runs, 15 Dec 2026. The app does not yet suggest Qwen4 on 8 GB (in progress).</s>
- **32 agents on the RTX 5090.** Comparison withdrawn, will be measured again (table 1.1). <s>32 agents on the RTX 5090: 1.78×. Qwen4-35B-A3B in UD-Q4_K_XL: 1,892 tok/s vs. 1,064 tok/s with llama.cpp (b13050) and the same file, measured on 18 Dec 2026 (table 1.1). The earlier value of 13 Dec 2026 is withdrawn, both programs had only 4 logical processors there: 32 agents on the RTX 5090: 1.8×. Qwen4-35B-A3B in UD-Q4_K_XL (unsloth) on an RTX 5090 (Windows 11, 400 W): 32 concurrent requests, Delta (13 Dec 2026) 1,856 tok/s vs. llama.cpp (version b13050) with the same file 1,024 tok/s (faster setting each, no draft). Median of 3 rounds, 13 Dec 2026; repeated the same day 1.85×. Caveat: in each round only one of Delta's two passes was valid.</s>
- **Qwen3.6-35B on 8 to 12 GB GPUs too.** Comparison withdrawn (reason: table 1.2). Still true: with only 16 GiB of free RAM, Delta is slower than llama.cpp on this model. <s>Qwen3.6-35B on 8 to 12 GB GPUs too: 1.9×. Qwen3.6-35B-A3B in UD-Q4_K_XL (unsloth), RTX 4070 Ti with 12 GB and limited to exactly 10,240 and 8,192 MiB, PCIe Gen4 x16, RAM limited to 32 GB, Linux: Delta writes without draft 76.4 / 70.7 / 59.5 tok/s, llama.cpp (version b13050) with the same file 39.5 / 34.9 / 31.7 tok/s (in its best setting), i.e. 1.9× / 2.0× / 1.9×. Prefill 2K on 10 and 8 GB roughly level (952 vs. 983 ms, 1,044 vs. 1,097 ms). Median of 3 runs; 12 GB on 13 Dec 2026, 10 and 8 GB on 15 Dec 2026. Applies with 32 GB RAM; with only 16 GiB of free RAM Delta is currently slower than llama.cpp on this model (in progress).</s>
- **Gemma 4 26B on real 8 and 10 GB GPUs.** Comparison withdrawn (reason: table 1.2). <s>Gemma 4 26B on real 8 and 10 GB GPUs: 1.7×. Gemma 4 26B-A4B in UD-Q4_K_XL (unsloth) on an RTX 4070 Ti with GPU memory limited to exactly 8,192 or 10,240 MiB (like a real 8 or 10 GB card), PCIe Gen4 x16, 16 GiB RAM free (limited), Linux: Delta (14 Dec 2026) writes 39.6 or 46.4 tok/s, llama.cpp (version b13050) with the same file 22.8 or 31.1 tok/s, i.e. 1.74× or 1.49×. Prefill 2K 835 vs. 2,728 ms (3.3×) or 797 vs. 1,723 ms (2.2×). Median of 3 runs, measured on 14 and 15 Dec 2026.</s>
- **Qwen4 in Q4 on a real 10 GB GPU.** Comparison withdrawn (reason: table 1.2). <s>Qwen4 in Q4 on a real 10 GB GPU: 1.8×. Qwen4-35B-A3B in UD-Q4_K_XL (unsloth) on an RTX 4070 Ti with GPU memory limited to exactly 10,240 MiB (like a real RTX 3080 10 GB), PCIe Gen4 x16, 20 GiB RAM free (limited), Linux: Delta (14 Dec 2026) writes 57.1 tok/s, llama.cpp (version b13050) with the same file 31.8 tok/s (1.80×). Prefill 2K 1,335 vs. 1,885 ms (1.41×). Median of 3 runs, measured on 15 Dec 2026.</s>
- **Uncensored builds with MTP, too.** Comparison withdrawn, to be measured again: in the measurements of 15 Dec 2026, both programs had only 12 logical processors, but llama.cpp started 16 threads. <s>Uncensored builds with MTP, too: 1.5–1.6×. Qwen4-35B-A3B “Uncensored” by dealignai (Q4_K_M, MTP head from a separate file) runs on Delta instead of llama.cpp. RTX 5090 (400 W), same file, both with MTP, validly measured on 15 Dec 2026: 1 agent 342.2 vs 230.7 tok/s (1.48×), 8 agents 883.4 vs 543.3 tok/s (1.63×). Preview of the next server (in progress, also validly measured): 393.4 vs 225.2 tok/s (1.75×) and 1,090.1 vs 540.0 tok/s (2.02×).</s>

## 4 Absolute values of the RTX 5090 at full power

**Delta-HydraGen only, no factors.** This table shows Delta's own values on the RTX 5090 without a power limit
(600 W). llama.cpp and Basalt were not measured at 600 W, so there are no factors against other programs here; all
comparisons are in sections 1 and 2 (400 W). For reference, the right column repeats Delta's values at 400 W from
table 1.1.

Server of 0.1.0-beta.8, Qwen4-35B-A3B UD-Q4_K_XL, measured on 18 Dec 2026, RTX 5090 without a power limit (600 W,
read before and after the measurement), PCIe Gen5 x16, driver 621.40, Windows, 16 logical CPU cores; same tasks and
sizes as table 1.1, median of 3 runs, all 19 rows valid. No stress test; afterwards the card was set back to 400 W.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen at 600 W</th><th align="right" width="140">Delta-HydraGen at 400 W (table 1.1)</th><th align="right" width="140">Gain</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s) ¹</td><td align="right">–</td><td align="right">5.12</td><td align="right">–</td></tr>
<tr><td align="left">Warm load to first answer (s) ¹</td><td align="right">–</td><td align="right">3.41</td><td align="right">–</td></tr>
<tr><td align="left">Prefill 512 tokens (tok/s)</td><td align="right"><b>12,359</b></td><td align="right">11,793</td><td align="right"><b>+5 %</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>21,660</b></td><td align="right">19,379</td><td align="right"><b>+12 %</b></td></tr>
<tr><td align="left">Prefill 8K (tok/s)</td><td align="right"><b>22,084</b></td><td align="right">18,534</td><td align="right"><b>+19 %</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><b>21,348</b></td><td align="right">17,790</td><td align="right"><b>+20 %</b></td></tr>
<tr><td align="left">Prefill 16K: time to first token (ms)</td><td align="right"><b>790</b></td><td align="right">945</td><td align="right"><b>+20 %</b></td></tr>
<tr><td align="left">Prefill 64K (tok/s)</td><td align="right"><b>19,966</b></td><td align="right">15,729</td><td align="right"><b>+27 %</b></td></tr>
<tr><td align="left">Prefill 128K (tok/s) ²</td><td align="right"><b>18,709</b></td><td align="right">15,455</td><td align="right"><b>+21 %</b></td></tr>
<tr><td align="left">Prefill 16K cold, new text (tok/s)</td><td align="right"><b>21,411</b></td><td align="right">17,732</td><td align="right"><b>+21 %</b></td></tr>
<tr><td align="left">Prefill 16K strictly cold, after restart (tok/s)</td><td align="right"><b>17,989</b></td><td align="right">15,076</td><td align="right"><b>+19 %</b></td></tr>
<tr><td align="left">16K strictly cold: start to answer (s)</td><td align="right"><b>6.39</b></td><td align="right">6.60</td><td align="right"><b>+3 %</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s) ³</td><td align="right"><b>485.1</b></td><td align="right">477.7</td><td align="right"><b>+2 %</b></td></tr>
<tr><td align="left">Finished answer 16K → 1,024 tokens (s)</td><td align="right"><b>2.34</b></td><td align="right">2.54</td><td align="right"><b>+9 %</b></td></tr>
<tr><td align="left">Writing after a 64K prompt (tok/s) ³</td><td align="right"><b>465.6</b></td><td align="right">458.0</td><td align="right"><b>+2 %</b></td></tr>
<tr><td align="left">Finished answer 64K → 512 tokens (s)</td><td align="right"><b>4.38</b></td><td align="right">5.18</td><td align="right"><b>+18 %</b></td></tr>
<tr><td align="left">8 agents at once (tok/s) ³</td><td align="right"><b>1,350</b></td><td align="right">1,321</td><td align="right"><b>+2 %</b></td></tr>
<tr><td align="left">16 agents at once (tok/s)</td><td align="right"><b>1,887</b></td><td align="right">1,706</td><td align="right"><b>+11 %</b></td></tr>
<tr><td align="left">32 agents at once (tok/s) ⁴</td><td align="right"><b>2,107</b></td><td align="right">1,892</td><td align="right"><b>+11 %</b></td></tr>
</tbody>
</table>

¹ Loading depends on the drive and on the start, not on the power of the card, and it varies between measurement sessions. That is why loading is shown at 400 W only.

² 2,560 MiB of GPU memory occupied by ballast; free after start: 1,917 MiB.

³ With draft (MTP). At 8 agents the draft holds.

⁴ All 32 requests are served at once.

At full power, prefill gains about 5 to 27 % and 16 and 32 agents about 11 %. Writing with one agent and 8 agents
gains only 1 to 2 %: there the memory bandwidth sets the limit, not the compute power.

## What these figures do not say

- The number of runs per row is above its table or in its footnote; RTX 4070 Ti: median of 3 runs. Differences of a few percent between
  runs and between measurement blocks are normal.
- Other cards, drivers, power limits and models may differ.

## Making your own measurements comparable

- Below every answer in the chat you see tokens/s and the time to first token; expanded, all metrics.
- The "Statistics" page shows every request with all values, also requests from other programs; export as CSV.
- Measure load times from the second start with the same file: the very first start with a new file takes longer
  because Delta checks the file once for flipped bits.
- Every number needs: card, power limit, driver, system, model and file, context, slots, version of the app and of the
  Delta server package.
