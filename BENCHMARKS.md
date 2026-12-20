# Delta HydraGen compared – benchmarks

[Deutsch](BENCHMARKS.de.md) · [Measurement protocol](MEASUREMENT_PROTOCOL.md) · [Raw data](RAW_DATA.md)

> [!IMPORTANT]
> **Embargo until 20 Dec 2026, 12:00 CET (11:00 UTC).** Please publish reviews, videos and numbers (for example
> benchmark results) about Delta HydraGen no earlier than that.

> **As of 20 Dec 2026, for Delta HydraGen 0.1.0-beta.11.** New for 0.1.0-beta.11, measured on 20 Dec 2026 with its
> server: table 1.9.
>
> **As of 19 Dec 2026, for Delta HydraGen 0.1.0-beta.10.** Most measurements were made with the server of 0.1.0-beta.8;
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
  server:** Delta HydraGen is ahead in all 19 rows, from 1.30× (prefill 512) to 2.51× (warm load). Writing with one
  agent: 477.7 instead of 246.7 tok/s (1.94×); 32 agents at once: 1,892 instead of 1,064 tok/s (1.78×).
- **Default model of the app (Qwen4-35B-A3B Uncensored by huihui-ai, UD-IQ4_XS) on the RTX 5090,** started the way
  the app starts it, against llama.cpp in its best setting: chat 474.9 instead of 200.6 tok/s (2.37×), warm load 3.76
  instead of 9.98 s (2.66×).
- **Qwen4-35B-A3B on the RTX 4070 Ti (12 GB, Linux):** 1.69× to 3.89×. Delta is **behind** on the first token when a
  very long prompt arrives right after start (13.5 s instead of 7.8 s); the finished answer still comes earlier
  (19.8 s instead of 32.9 s).
- **Qwen3.8-27B UD-Q4_K_XL:** ahead in 10 of 13 rows, from 1.05× (prefill 2K) to 1.88× (cold load); the same beginning
  again is answered after 47.4 instead of 696.3 ms. Level in the two context rows and with 16 agents (1.03×, below 3 %).
- **Gemma 4 31B:** ahead in 7 of 9 rows, from 1.01× (same first word) to 1.39× (finished answer 2K → 512 tokens);
  level on prefill 16K and with 8 agents.
- **Gemma 4 26B-A4B:** ahead in 7 of 9 rows, from 1.01× (same first word) to 1.40× (prefill 2K); level on cold load
  and with 8 agents.
- **Gemma 4:** the speed rows were measured again on 19 Dec 2026 with llama.cpp on 16 cores (see 1.4 and 1.5).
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
  (section 1); Basalt in its own format (section 2).
- **Method:** identical prompts and procedure for both programs; invalid runs were repeated; only valid runs count.
  Order and number of runs are above the table or in the footnote of each row. The procedure with all flags, for the
  measurement of 18 Dec 2026 (table 1.1) and the earlier ones of 12 and 14 Dec 2026:
  [MEASUREMENT_PROTOCOL.md](MEASUREMENT_PROTOCOL.md).
- **Factor > 1 means Delta ahead** (higher is better, e.g. tokens/s: Delta HydraGen ÷ other program; lower is better,
  e.g. times and KL distance: other program ÷ Delta HydraGen), rounded to two decimals.

## 1 Delta HydraGen compared with llama.cpp (same GGUF file)

llama.cpp version b13050 with the same file as Delta HydraGen.

🟢 Delta ahead · ⚪ level (no proven difference) · 🔴 the other program ahead. Delta values and factors in bold.

### 1.1 Qwen4-35B-A3B UD-Q4_K_XL – RTX 5090, Windows

Server of 0.1.0-beta.8, measured on 18 Dec 2026, RTX 5090 at 400 W, llama.cpp b13050 with the same file, same CPU
half (16 logical cores), median of 3 runs, measured alternately. All 19 rows valid. Power limit read before and after
every run; PCIe Gen5 x16, driver 621.40, Windows. These values replace those of 12 to 16 Dec 2026.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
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
<tr><td align="left">Writing, 1 agent, with draft (tok/s) ²</td><td align="right"><b>477.7</b></td><td align="right">246.7</td><td align="right">🟢 <b>1.94×</b></td></tr>
<tr><td align="left">Finished answer 16K → 1,024 tokens (s)</td><td align="right"><b>2.54</b></td><td align="right">4.94</td><td align="right">🟢 <b>1.94×</b></td></tr>
<tr><td align="left">Writing after a 64K prompt (tok/s) ² ³</td><td align="right"><b>458.0</b></td><td align="right">212.5</td><td align="right">🟢 <b>2.15×</b></td></tr>
<tr><td align="left">Finished answer 64K → 512 tokens (s)</td><td align="right"><b>5.18</b></td><td align="right">8.84</td><td align="right">🟢 <b>1.71×</b></td></tr>
<tr><td align="left">8 agents at once (tok/s) ²</td><td align="right"><b>1,321</b></td><td align="right">730.6</td><td align="right">🟢 <b>1.81×</b></td></tr>
<tr><td align="left">16 agents at once (tok/s) ²</td><td align="right"><b>1,706</b></td><td align="right">946.2</td><td align="right">🟢 <b>1.80×</b></td></tr>
<tr><td align="left">32 agents at once (tok/s) ²</td><td align="right"><b>1,892</b></td><td align="right">1,064</td><td align="right">🟢 <b>1.78×</b></td></tr>
</tbody>
</table>

¹ 2,560 MiB of GPU memory occupied by ballast for both programs; free after start: Delta 1,884 MiB, llama.cpp 788 MiB. Speed stable across the three runs.

² Delta with draft (MTP); llama.cpp the better of its two arms (with or without draft). At 16 and 32 agents Delta's draft holds with all requests running at once; at 32 agents all 32 requests are served at once.

³ Factor from the unrounded values (2.1548); the rounded values would give 2.16.

### 1.2 Qwen4-35B-A3B UD-Q4_K_XL – RTX 4070 Ti (12 GB), Linux

Linux (Ubuntu), AMD Ryzen 9 5900X, 128 GB RAM; Delta server of 12 Dec 2026 for Linux; measured on 12 Dec 2026, median of 3 runs, all
valid; same file, `-c 20480`, 1 slot. Delta: `--entwurf mtp --reserve 256`. llama.cpp b13050 with the same file:
`-ngl 99 -fa on -b 2048 -ub 2048 --spec-type draft-mtp --n-cpu-moe 29` (experts partly on the CPU because the card is
too small). Delta keeps the experts that do not fit on the card in system RAM.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s)</td><td align="right"><b>5.1</b></td><td align="right">11.2</td><td align="right">🟢 <b>2.20×</b></td></tr>
<tr><td align="left">Warm load to first answer (s)</td><td align="right"><b>2.9</b></td><td align="right">4.9</td><td align="right">🟢 <b>1.69×</b></td></tr>
<tr><td align="left">Prefill 512 (tok/s)</td><td align="right"><b>1,032</b></td><td align="right">470</td><td align="right">🟢 <b>2.20×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>2,638</b></td><td align="right">1,337</td><td align="right">🟢 <b>1.97×</b></td></tr>
<tr><td align="left">Prefill 8K (tok/s)</td><td align="right"><b>3,423</b></td><td align="right">1,899</td><td align="right">🟢 <b>1.80×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><b>3,964</b></td><td align="right">2,035</td><td align="right">🟢 <b>1.95×</b></td></tr>
<tr><td align="left">Writing, 1 agent (tok/s)</td><td align="right"><b>98.4</b></td><td align="right">29.9</td><td align="right">🟢 <b>3.29×</b></td></tr>
<tr><td align="left">Finished answer 2K → 512 (s)</td><td align="right"><b>5.81</b></td><td align="right">22.58</td><td align="right">🟢 <b>3.89×</b></td></tr>
<tr><td align="left">Finished answer 16K → 1024 (s)</td><td align="right"><b>14.70</b></td><td align="right">50.02</td><td align="right">🟢 <b>3.40×</b></td></tr>
</tbody>
</table>

**Quick start on the RTX 4070 Ti** (cold):
- Delta is ready after 3.1 s and answers after 5.1 s (llama.cpp 10.0 / 11.2 s).
- Delta then fills its expert store in the background; without load it is full after ≈ 11 s (≈ 15 s with a memory
  limit and a cold file).
- **Here Delta is behind:** if a very long prompt (16,228 tokens, 31 GB memory limit) arrives right after start, the
  first token comes after 13.5 s with Delta and 7.8 s with llama.cpp. The finished answer (512 tokens) still comes
  after 19.8 s with Delta and 32.9 s with llama.cpp (1.66×). After 30 s idle, Delta's first token comes after 5.0 s
  (llama.cpp 7.8 s).

**System RAM (RTX 4070 Ti, memory limit per process, cold):** writing in tok/s at 40 / 31 / 28 / 26 / 24 / 22 / 16 GB:
98.3 / 97.4 / 96.6 / 96.5 / 74.7 / 68.0 / 30.5 (llama.cpp ≈ 25–30 at all levels). Full speed from 26 GB free RAM;
slower below, at 16 GB still above llama.cpp.

### 1.3 Qwen3.8-27B UD-Q4_K_XL – RTX 5090

Dense model, the file the app downloads.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s) ¹</td><td align="right"><b>4.32</b></td><td align="right">8.13</td><td align="right">🟢 <b>1.88×</b></td></tr>
<tr><td align="left">Warm load to first answer (s) ¹</td><td align="right"><b>3.53</b></td><td align="right">6.33</td><td align="right">🟢 <b>1.79×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s) ²</td><td align="right"><b>3,965.6</b></td><td align="right">3,773.4</td><td align="right">🟢 <b>1.05×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s) ²</td><td align="right"><b>3,525.3</b></td><td align="right">3,308.8</td><td align="right">🟢 <b>1.07×</b></td></tr>
<tr><td align="left">Prefill 128K (tok/s) ¹</td><td align="right"><b>2,300.1</b></td><td align="right">2,044.9</td><td align="right">🟢 <b>1.12×</b></td></tr>
<tr><td align="left">Same beginning again: time to first token (ms) ¹</td><td align="right"><b>47.4</b></td><td align="right">696.3</td><td align="right">🟢 <b>14.69×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s) ²</td><td align="right"><b>203.1</b></td><td align="right">158.2</td><td align="right">🟢 <b>1.28×</b></td></tr>
<tr><td align="left">Finished answer 2K → 512 tokens (s) ²</td><td align="right"><b>2.42</b></td><td align="right">3.3</td><td align="right">🟢 <b>1.36×</b></td></tr>
<tr><td align="left">8 agents at once (tok/s) ³</td><td align="right"><b>755.4</b></td><td align="right">664.6</td><td align="right">🟢 <b>1.14×</b></td></tr>
<tr><td align="left">16 agents at once (tok/s) ¹</td><td align="right"><b>757.6</b></td><td align="right">737.4</td><td align="right">⚪ <b>1.03×</b></td></tr>
<tr><td align="left">32 agents at once (tok/s) ¹</td><td align="right"><b>1,107.3</b></td><td align="right">860.0</td><td align="right">🟢 <b>1.29×</b></td></tr>
<tr><td align="left">Agents with 8K each on the card (agents) ⁴ <i>(preliminary)</i></td><td align="right"><b>20</b></td><td align="right">20</td><td align="right">⚪ <b>1.00×</b></td></tr>
<tr><td align="left">Largest context for 1 agent on the card (tokens) ⁵ <i>(preliminary)</i></td><td align="right"><b>131,072</b></td><td align="right">131,072</td><td align="right">⚪ <b>1.00×</b></td></tr>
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

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s) ¹ <i>(preliminary)</i></td><td align="right"><b>9.44</b></td><td align="right">10.44</td><td align="right">🟢 <b>1.11×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s) ²</td><td align="right"><b>2,953.3</b></td><td align="right">2,505.9</td><td align="right">🟢 <b>1.18×</b></td></tr>
<tr><td align="left">Prefill 8K (tok/s) ²</td><td align="right"><b>2,771.2</b></td><td align="right">2,599.9</td><td align="right">🟢 <b>1.07×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s) ²</td><td align="right"><b>2,614.8</b></td><td align="right">2,554.5</td><td align="right">⚪ <b>1.02×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s) ²</td><td align="right"><b>157.2</b></td><td align="right">138.5</td><td align="right">🟢 <b>1.14×</b></td></tr>
<tr><td align="left">Finished answer 2K → 512 tokens (s) ²</td><td align="right"><b>2.89</b></td><td align="right">4.00</td><td align="right">🟢 <b>1.39×</b></td></tr>
<tr><td align="left">8 agents at once (tok/s) ³</td><td align="right"><b>377.4</b></td><td align="right">373.8</td><td align="right">⚪ <b>1.01×</b></td></tr>
<tr><td align="left">Distance to the original (KL, 512-token set) ⁴</td><td align="right"><b>0.1367</b></td><td align="right">0.1762</td><td align="right">🟢 <b>1.29×</b></td></tr>
<tr><td align="left">Same first word as the original (%) ⁴</td><td align="right"><b>94.58</b></td><td align="right">93.28</td><td align="right">🟢 <b>1.01×</b></td></tr>
</tbody>
</table>

¹ llama.cpp with draft (MTP); 4 valid cold starts each (file read from the drive), server of 0.1.0-beta.9, measured on 19 Dec 2026: 9.44 s [8.90–10.70] vs. 10.44 s [10.35–10.56]; server ready after 8.97 vs. 10.07 s. Preliminary: during two of the Delta starts something else was reading from the same drive, which is why the ranges overlap; the two undisturbed Delta starts took 8.90 and 9.07 s, the llama.cpp starts 10.35–10.56 s. Earlier (12 Dec 2026, server ready): 10.7 vs. 10.7 s (1.00×).

² Server of 0.1.0-beta.9, llama.cpp b13050 on 16 cores, measured on 19 Dec 2026 with a warm-up run and alternating order, median of 3 runs, valid. Writing and finished answer: both with MTP draft. Prefill 16K: level, because the lead is under 3 % (the ranges are separate).

³ Delta with draft against the better of llama.cpp's two settings by median, here with draft (MTP): 373.8 tok/s [333.4–389.4]; without draft 363.0 [357.9–395.0]. Delta 377.4 [375.8–378.9]; otherwise as ². Level: the ranges overlap. llama.cpp varies by about ±5 % between runs here. Earlier (17 Dec 2026, llama.cpp on 4 cores): 376.9 vs. 361.2 (1.04×).

⁴ Accuracy check with short texts (512 tokens), measured on 12 Dec 2026; passed on the fast path.

### 1.5 Gemma 4 26B-A4B – RTX 5090

As in 1.4: since 0.1.0-beta.10 the app runs Gemma 4 on Delta; Gemma 4 now also understands images in Delta (12B, 26B-A4B, 31B).

**Measured again on 19 Dec 2026** with the server of 0.1.0-beta.9 and llama.cpp on 16 cores (see 1.4). The two
accuracy rows are from 13 Dec 2026 and still preliminary; they do not depend on the number of cores.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s) ¹</td><td align="right"><b>9.19</b></td><td align="right">9.16</td><td align="right">⚪ <b>1.00×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s) ²</td><td align="right"><b>16,008.5</b></td><td align="right">11,463.9</td><td align="right">🟢 <b>1.40×</b></td></tr>
<tr><td align="left">Prefill 8K (tok/s) ²</td><td align="right"><b>14,128.6</b></td><td align="right">12,802.0</td><td align="right">🟢 <b>1.10×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s) ²</td><td align="right"><b>13,224.1</b></td><td align="right">12,655.9</td><td align="right">🟢 <b>1.04×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s) ²</td><td align="right"><b>383.2</b></td><td align="right">345.0</td><td align="right">🟢 <b>1.11×</b></td></tr>
<tr><td align="left">Finished answer 2K → 512 tokens (s) ²</td><td align="right"><b>1.526</b></td><td align="right">1.613</td><td align="right">🟢 <b>1.06×</b></td></tr>
<tr><td align="left">8 agents at once (tok/s) ³</td><td align="right"><b>759.9</b></td><td align="right">744.7</td><td align="right">⚪ <b>1.02×</b></td></tr>
<tr><td align="left">Distance to the original (KL, 512-token set) ⁴ <i>(preliminary)</i></td><td align="right"><b>0.3376</b></td><td align="right">0.3591</td><td align="right">🟢 <b>1.06×</b></td></tr>
<tr><td align="left">Same first word as the original (%) ⁴ <i>(preliminary)</i></td><td align="right"><b>85.705</b></td><td align="right">85.214</td><td align="right">🟢 <b>1.01×</b></td></tr>
</tbody>
</table>

¹ Draft head loaded too (llama.cpp with MTP), file cache cleared before every run and at least 80 % read from the drive. Server of 0.1.0-beta.9, measured on 19 Dec 2026, valid: 9.19 s [8.95–9.64] (4 starts) vs. 9.16 s [8.97–10.33] (5 starts). Level: the ranges overlap. Earlier (14 Dec 2026): 8.671 vs. 9.236 s (1.07×).

² Server of 0.1.0-beta.9, llama.cpp b13050 on 16 cores, measured on 19 Dec 2026 with a warm-up run and alternating order, median of 3 runs, valid. Writing and finished answer: both with MTP draft.

³ Delta with draft against the better of llama.cpp's two settings by median, here without draft: 744.7 tok/s [670.6–759.5]; with draft 565.0. Delta 759.9 [758.4–761.7]; otherwise as ². Level: the ranges overlap. With 16 cores llama.cpp is about 12 % faster here than with 4 (744.7 instead of 665.0 tok/s). Earlier (16 Dec 2026, llama.cpp on 4 cores): 696.1 vs. 665.0 (1.05×).

⁴ Fast path, accuracy check with 128 texts against llama.cpp with the same file. Distance: Delta server of 13 Dec 2026, 32,640 positions, PPL +0.87 % [−0.99; +2.72]; the 16K part will follow. Same first word: +0.49 points [+0.10; +0.89]; top-5 +0.34 points.

### 1.6 Default model of the app: Qwen4-35B-A3B Uncensored by huihui-ai, UD-IQ4_XS – RTX 5090

Delta started the way the app starts it: 2 slots, context 360,448 per slot, K/V int8, MTP draft, with vision part.
llama.cpp b13050 in its best setting: the same file with vision part, the flags of table 1.1, 1 slot with context
360,448. Server of 0.1.0-beta.8, measured alternately on 18 Dec 2026, RTX 5090 at 400 W; median of 2 runs (Delta)
and 3 runs (llama.cpp), all valid.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp, best setting</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Warm load to first answer (s) ¹</td><td align="right"><b>3.76</b></td><td align="right">9.98</td><td align="right">🟢 <b>2.66×</b></td></tr>
<tr><td align="left">Chat, 1 conversation (tok/s)</td><td align="right"><b>474.9</b></td><td align="right">200.6</td><td align="right">🟢 <b>2.37×</b></td></tr>
</tbody>
</table>

¹ Factor from the unrounded values; the rounded values would give 2.65.

### 1.7 Gemma 4 26B-A4B with experts in system memory – RTX A4000

New in 0.1.0-beta.10: when not all experts fit on the card and the connection to the card is slower than 5 GB/s, Delta
computes the experts in system memory on the processor (CPU path) instead of copying them to the card.

Conditions: Gemma 4 26B-A4B UD-Q4_K_XL, RTX A4000 (16 GB, PCIe 3.0 x4, measured 3.2–3.9 GB/s), Windows, card limited to
16 GiB or 10 GB, MTP draft on, 128 tokens written after the prompt. Development build of the 0.1.0-beta.10 server,
measured on 19 Dec 2026, median of 3 runs, valid; the answers with the CPU path are the same as without. llama.cpp
b13050 with the same file (with vision part), `-ngl 999 --n-cpu-moe N` with the best N for each setting (10 for 16 GiB,
22 for 10 GB), 16 cores.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">16 GiB, 1 chat: writing after 1K prompt (tok/s)</td><td align="right"><b>59.5</b></td><td align="right">49.4</td><td align="right">🟢 <b>1.20×</b></td></tr>
<tr><td align="left">16 GiB, 1 chat: writing after 8K prompt (tok/s)</td><td align="right"><b>71.3</b></td><td align="right">49.0</td><td align="right">🟢 <b>1.46×</b></td></tr>
<tr><td align="left">16 GiB, 1 chat: writing after 32K prompt (tok/s)</td><td align="right"><b>48.3</b></td><td align="right">45.6</td><td align="right">🟢 <b>1.06×</b></td></tr>
<tr><td align="left">16 GiB, 4 chats at once: writing after 1K prompt (tok/s, sum) ¹</td><td align="right"><b>56.6</b></td><td align="right">91.3</td><td align="right">🔴 <b>0.62×</b></td></tr>
<tr><td align="left">16 GiB, 4 chats at once: writing after 8K prompt (tok/s, sum) ¹</td><td align="right"><b>42.2</b></td><td align="right">35.6</td><td align="right">🟢 <b>1.19×</b></td></tr>
<tr><td align="left">10 GB, 1 chat: writing after 1K prompt (tok/s) ²</td><td align="right"><b>36.8</b></td><td align="right">32.4</td><td align="right">⚪ <b>1.14×</b></td></tr>
<tr><td align="left">10 GB, 1 chat: writing after 8K prompt (tok/s)</td><td align="right"><b>42.3</b></td><td align="right">35.6</td><td align="right">🟢 <b>1.19×</b></td></tr>
<tr><td align="left">10 GB, 1 chat: writing after 32K prompt (tok/s)</td><td align="right"><b>33.8</b></td><td align="right">31.8</td><td align="right">🟢 <b>1.06×</b></td></tr>
<tr><td align="left">10 GB, 4 chats at once: writing after 1K prompt (tok/s, sum) ¹</td><td align="right"><b>35.4</b></td><td align="right">not measured</td><td align="right">–</td></tr>
</tbody>
</table>

¹ 4 slots (`-np 4`), context 9,216, tokens per second of all four chats together.

² Level: the ranges touch (Delta 36.5–37.5, llama.cpp 32.3–36.5 tok/s).

Ranges of the other rows (Delta / llama.cpp, tok/s): 16 GiB 1 chat 56.2–66.8 / 48.4–51.7, 61.4–80.9 / 46.4–52.2,
46.0–53.1 / 44.1–45.7; 4 chats 55.0–59.9 / 86.7–91.8, 40.7–42.2 / 35.2–35.7; 10 GB 37.0–46.9 / 32.7–36.0, 32.8–35.3 /
31.8–32.0.

Compared with Delta without the CPU path (experts copied to the card, same rows in the same order): 45.1, 52.8, 38.8,
27.5, 27.9, 7.2, 8.6, 8.0 and 7.1 tok/s; the CPU path is 1.25×, 1.35×, 1.24×, 2.18×, 1.51×, 5.09×, 4.94×, 4.41× and
5.09× as fast (median of the ratio per run).

Prefill is the same with and without the CPU path (8K prompt, 16 GiB: 891 against 894 tok/s; llama.cpp 356). 64K was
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

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">1 chat: writing after 1K prompt (tok/s)</td><td align="right"><b>132.4</b></td><td align="right">93.6</td><td align="right">🟢 <b>1.41×</b></td></tr>
<tr><td align="left">1 chat: writing after 8K prompt (tok/s)</td><td align="right"><b>103.1</b></td><td align="right">90.7</td><td align="right">🟢 <b>1.14×</b></td></tr>
</tbody>
</table>

Ranges (Delta / llama.cpp, tok/s): 102.7–136.8 / 91.3–93.8 and 94.2–109.1 / 87.9–91.1.

Against Delta with one card (same reserve, experts copied to the card): 105.9 [91.9–111.4] and 93.6 [89.5–96.0] tok/s.
The ranges overlap, so a gain over one card alone is **not proven yet**. Prefill 1K / 8K: Delta with two cards 3,375 /
5,627, llama.cpp 2,795 / 4,213 tok/s.

### 1.9 Gemma 4 E4B and E2B against llama.cpp – RTX A4000

New in 0.1.0-beta.11: the two small Gemma 4 models run on Delta, by default with images and with MTP draft.

Conditions: Gemma 4 E4B and E2B, each UD-Q4_K_XL by unsloth with image part `mmproj-F16`; RTX A4000 (16 GB), alone on
the card; Windows; one chat, context 8,192, thinking off, temperature 0. Pre-release build of the 0.1.0-beta.11 server
with the same server code as the shipped package, default settings, **with MTP draft** (default). llama.cpp b13050,
started as in the app, **without draft** (`-c 8192 -np 1 --jinja -ngl 999`, with images also `--mmproj`). Measured on
20 Dec 2026: every run with a freshly started server and one warm-up question, Delta and llama.cpp alternating, median of
3 runs. Short question: 28 prompt tokens; long text: 2,842 prompt tokens; 256 tokens of answer each. Images: PNG 512×288
(small) and 1280×720 (large) with the same question, 128 tokens of answer. Other cards were not measured for these models.

**Gemma 4 E4B**

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th><th align="right" width="140">at least ¹</th></tr></thead>
<tbody>
<tr><td align="left">Writing, short question (tok/s)</td><td align="right"><b>105.4</b></td><td align="right">83.0</td><td align="right">🟢 <b>1.27×</b></td><td align="right">1.26×</td></tr>
<tr><td align="left">Writing after 2.8K text (tok/s)</td><td align="right"><b>129.7</b></td><td align="right">80.5</td><td align="right">🟢 <b>1.61×</b></td><td align="right">1.59×</td></tr>
<tr><td align="left">Prefill 2.8K text (tok/s)</td><td align="right"><b>5,211</b></td><td align="right">5,026</td><td align="right">⚪ <b>1.04×</b></td><td align="right">1.03×</td></tr>
<tr><td align="left">Finished answer, short question, 256 tokens (s)</td><td align="right"><b>2.46</b></td><td align="right">3.21</td><td align="right">🟢 <b>1.30×</b></td><td align="right">1.29×</td></tr>
<tr><td align="left">Finished answer after 2.8K text, 256 tokens (s)</td><td align="right"><b>2.52</b></td><td align="right">3.73</td><td align="right">🟢 <b>1.48×</b></td><td align="right">1.48×</td></tr>
<tr><td align="left">Small image: first token (ms)</td><td align="right"><b>90</b></td><td align="right">119</td><td align="right">🟢 <b>1.32×</b></td><td align="right">1.15×</td></tr>
<tr><td align="left">Large image: first token (ms) ²</td><td align="right"><b>216</b></td><td align="right">208</td><td align="right">🔴 <b>0.96×</b></td><td align="right">0.95×</td></tr>
<tr><td align="left">Writing after small image (tok/s)</td><td align="right"><b>131.9</b></td><td align="right">83.1</td><td align="right">🟢 <b>1.59×</b></td><td align="right">1.59×</td></tr>
<tr><td align="left">Writing after large image (tok/s)</td><td align="right"><b>126.4</b></td><td align="right">82.6</td><td align="right">🟢 <b>1.53×</b></td><td align="right">1.53×</td></tr>
</tbody>
</table>

**Gemma 4 E2B**

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th><th align="right" width="140">at least ¹</th></tr></thead>
<tbody>
<tr><td align="left">Writing, short question (tok/s)</td><td align="right"><b>158.3</b></td><td align="right">138.4</td><td align="right">🟢 <b>1.14×</b></td><td align="right">1.13×</td></tr>
<tr><td align="left">Writing after 2.8K text (tok/s)</td><td align="right"><b>203.0</b></td><td align="right">134.8</td><td align="right">🟢 <b>1.51×</b></td><td align="right">1.48×</td></tr>
<tr><td align="left">Prefill 2.8K text (tok/s)</td><td align="right"><b>14,517</b></td><td align="right">12,422</td><td align="right">🟢 <b>1.17×</b></td><td align="right">1.11×</td></tr>
<tr><td align="left">Finished answer, short question, 256 tokens (s)</td><td align="right"><b>1.64</b></td><td align="right">1.98</td><td align="right">🟢 <b>1.21×</b></td><td align="right">1.19×</td></tr>
<tr><td align="left">Finished answer after 2.8K text, 256 tokens (s)</td><td align="right"><b>1.46</b></td><td align="right">2.13</td><td align="right">🟢 <b>1.46×</b></td><td align="right">1.44×</td></tr>
<tr><td align="left">Small image: first token (ms)</td><td align="right"><b>65</b></td><td align="right">84</td><td align="right">🟢 <b>1.29×</b></td><td align="right">1.06×</td></tr>
<tr><td align="left">Large image: first token (ms) ²</td><td align="right"><b>163</b></td><td align="right">155</td><td align="right">🔴 <b>0.95×</b></td><td align="right">0.93×</td></tr>
<tr><td align="left">Writing after small image (tok/s)</td><td align="right"><b>191.6</b></td><td align="right">138.7</td><td align="right">🟢 <b>1.38×</b></td><td align="right">1.34×</td></tr>
<tr><td align="left">Writing after large image (tok/s)</td><td align="right"><b>168.0</b></td><td align="right">138.0</td><td align="right">🟢 <b>1.22×</b></td><td align="right">1.20×</td></tr>
</tbody>
</table>

For times the factor is llama.cpp ÷ Delta; above 1 Delta is faster.

¹ Worst Delta run against best llama.cpp run. Prefill E4B: on par, because the lead there is below 3 %.

² After a large image the first word comes slightly later with Delta (8 ms); writing afterwards is faster.

Ranges (Delta / llama.cpp, in row order): E4B 104.8–106.8 / 82.8–83.2, 129.0–131.5 / 80.3–80.9, 5,169–5,244 / 4,994–5,032, 2.43–2.48 / 3.20–3.21, 2.48–2.52 / 3.72–3.74, 88–103 / 118–125, 214–218 / 207–209, 131.9–132.0 / 83.0–83.1, 126.4–126.4 / 82.6–82.7; E2B 157.4–158.6 / 138.0–139.3, 201.9–203.3 / 134.4–136.3, 14,049–14,620 / 11,973–12,638, 1.63–1.65 / 1.97–1.98, 1.45–1.46 / 2.10–2.13, 64–66 / 70–89, 162–167 / 155–160, 189.5–192.0 / 138.3–141.7, 167.9–168.2 / 137.6–140.5.

## 2 Delta HydraGen compared with Basalt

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
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">Basalt</th><th align="right" width="140">Factor</th></tr></thead>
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
<tr><td align="left">32 agents at once, with draft (tok/s)</td><td align="right"><b>1,877</b></td><td align="right">1,532</td><td align="right">🟢 <b>1.23×</b></td></tr>
</tbody>
</table>

¹ Level: the ranges of the three runs overlap (Delta 16,762–17,393, Basalt 16,408–16,969 tok/s), so there is no proven difference. For both programs 2,560 MiB of GPU memory were occupied by other processes.

² Level: 2.064 against 2.065 s (factor 1.00×); the ranges of the three runs overlap (Delta 2.042–2.077, Basalt 2.063–2.069 s). Measured again on 19 Dec 2026 with a development build of the 0.1.0-beta.10 server, same procedure; on 18 Dec 2026 with the server of 0.1.0-beta.8 Basalt was ahead (2.06 against 2.14 s, 0.96×).

## 3 New and highlights

Measurements of their own, each with the conditions given in its text.

### New

- **Checked against the original weights: as accurate as llama.cpp.** Neutral reference from the BF16 original weights of Qwen4-35B-A3B (128 texts × 512 tokens), Delta on its default path with K/V int8 vs. llama.cpp (version b13050) with the same file, measured on 17 Dec 2026: KL distance UD-Q4_K_XL 0.0730 vs. 0.0737, huihui UD-IQ4_XS 0.1245 vs. 0.1255, dealignai Q4_K_M 0.1538 vs. 0.1529. Never worse than llama.cpp; on the exact path Delta is clearly closer to the original.
- **Default model fully on the GPU: ≈ 450 tok/s.** Qwen4-35B-A3B Uncensored by huihui-ai in UD-IQ4_XS, the default model from beta.7 on, on an RTX 5090 (400 W) with the Windows desktop running, measured the way the app starts it (K/V int8, vision on, MTP on): 448 tok/s for one request, prefill 8K 11,841 tok/s, fully on the GPU with no borrowed experts, ready after 4.9 s (first start 15.9 s). With 2 slots no speed loss for a single conversation (450.1 vs. 447.5 tok/s). Median of 3 runs, 17 Dec 2026.
- **Tools with the default model: 9 of 9.** huihui UD-IQ4_XS passes the live tool test (tool call, web search reading a page, several calls in a row, three times each): 9 of 9 through the app on an RTX A4000 under Windows and 9 of 9 on an RTX 4070 Ti under Linux, including three parallel calls in one answer (17 Dec 2026). In beta.7 tools are active at first start from 24 GB; on smaller GPUs pick huihui in the list.
- **Default model on 12 GB under Linux: 120.6 tok/s.** huihui UD-IQ4_XS on an RTX 4070 Ti (12 GB, PCIe Gen4 x16) under Linux with the beta.7 Linux server: 120.6 tok/s with MTP; GPU memory limited to 10,240 MiB 78.5 tok/s, limited to 8,192 MiB 60.6 tok/s (there without drafting). Measured on 17 Dec 2026.

### Highlights

- **Computes like the original: 1.01×.** KL distance to the BF16 original relative to llama.cpp (passed at 16K). Basalt's NVFP4 expert format is at 2.4×.
- **More accurate than Basalt in the same format: 0.76–0.83×.** KL distance to the BF16 original relative to Basalt, NVFP4 line: prefill 0.76×, generation 0.83× (checked against Basalt's own bound). Same format, less deviation.
- **Ready fast: 1.67–2.37×.** Load to first answer vs. Basalt in the same format (NVFP4): cold 5.37 vs 8.98 s, warm 4.57 vs 10.81 s (median of 3 runs, 18 Dec 2026). Vs. llama.cpp with the same file, warm 2.1× (measured on 10 Dec 2026). The vision part loads in the background after 'ready'.
- **Drafting without side effects: 24 of 24.** With MTP drafting, answers at T 0 are identical to those without drafting on both lines (bit-identical with vision too; checked in every new version). llama.cpp: 12 of 24.
- **Cold starts are Delta's home turf: 2.07×.** Prefill 16K after a restart vs Basalt (16,132 vs 7,811 tok/s, median of 3 runs, 18 Dec 2026); Delta no longer reads from disk during prefill.
- **Repeated preamble: 22–55 ms.** Answer to a known 15K preamble instead of 1.2 s (anchor kept in RAM).
- **Context is never cut off: 1M tokens.** One million tokens for Qwen4 on a single RTX 5090: K/V lives in RAM, the GPU fetches only the blocks it needs (prefill 280 s).
- **Not just Blackwell: RTX 30, 40, 50.** Basalt runs only on NVIDIA Blackwell. Delta also runs on RTX 30 and 40, there with the exact UD file; tested on RTX A4000 and RTX 4070 Ti, on Windows and Linux (Ubuntu).
- **Works with little RAM too: −3%.** If RAM can't hold the whole lookup table (11.5 GB), Delta reads its rows ahead from SSD: generation is only about 3% slower, same output.
- **Images without waiting: +0 s.** Vision is on by default and loads in the background after 'ready'; an early image waits briefly. UD is ready as fast as without vision (5.63 vs 5.57 s).
- **Several agents with drafting: 1.32×.** 8 agents at once on the NVFP4 line vs. Basalt (1,373 vs 1,037 tok/s, median of 3 runs, 18 Dec 2026); 32 agents 1.23× (1,877 vs 1,532 tok/s, both with draft).
- **Qwen4 with only 10 GB: 5.2×.** Qwen4-35B-A3B in UD-Q3_K_XL (unsloth) on an RTX 4070 Ti with GPU memory limited to exactly 10,240 MiB (RTX 3080 10 GB class), PCIe Gen4 x16, RAM limited to 32 GB, Linux: Delta (build of 15 Dec 2026) writes 113.8 tok/s with MTP, llama.cpp (version b13050) with the same file 22.0 tok/s (in its best setting). Without draft 83.9 vs. 21.8 tok/s (3.8×), prefill 2K 584 vs. 1,352 ms (2.3×). Median of 3 runs, 15 Dec 2026. All experts fit on the card; when RAM is tight, Delta reads the large lookup table (11.5 GB) from the SSD, so much less RAM is needed.
- **Qwen4 on 12 GB: 5.0×.** Qwen4-35B-A3B in UD-Q3_K_XL (unsloth) on an RTX 4070 Ti with 12 GB under Linux (PCIe Gen4 x16): Delta writes 119.9 tok/s with MTP, llama.cpp (version b13050) with the same file 23.8 tok/s (in its best setting). Without draft 81.1 tok/s (3.4×), prefill 2K 873 vs. 1,206 ms (1.38×). Median of 3 runs, 13 Dec 2026; experts that do not fit on the card are kept in system RAM. When RAM is tight, Delta reads the large lookup table (11.5 GB) from the SSD, so much less RAM is needed.
- **Strong on small GPUs: 3.3×.** On an RTX 4070 Ti (12 GB, Linux) Delta writes 3.3× as fast as llama.cpp with the same UD file (98 vs 30 tok/s), the finished 2K→512 answer arrives after 5.8 s instead of 22.6 s, prefill 1.9–2.2×. First answer after start: warm 2.9 s instead of 4.9 s, cold 5.1 s instead of 11.1 s.
- **More precise quantization on 12 GB: 3.0×.** Qwen4-35B-A3B in UD-Q4_K_XL (unsloth) on an RTX 4070 Ti with 12 GB under Linux (PCIe Gen4 x16, RAM limited to 32 GB): Delta (13 Dec 2026) writes 104.5 tok/s with MTP, llama.cpp (version b13050) with the same file 35.4 tok/s (in its best setting). Without draft 78.6 vs. 31.2 tok/s (2.5×), prefill 2K 686 vs. 1,337 ms (1.95×). Median of 3 runs, 13 Dec 2026.
- **8 agents on a 10 GB GPU: 3.2×.** Qwen4-35B-A3B in UD-Q3_K_XL (unsloth), RTX 4070 Ti limited to exactly 10,240 MiB (RTX 3080 10 GB class), PCIe Gen4 x16, RAM limited to 32 GB, Linux: 8 concurrent requests, Delta (build of 15 Dec 2026) 203.0 tok/s vs. llama.cpp (version b13050) with the same file 64.3 tok/s. Median of 3 runs, 15 Dec 2026. On a real 12 GB card on 13 Dec 2026: 205.7 vs. 68.0 tok/s (3.0×).
- **Even with little free RAM: 3.7×.** Qwen4-35B-A3B in UD-Q3_K_XL (unsloth), RTX 4070 Ti limited to exactly 10,240 MiB, Linux, only 16 GiB RAM free (limited; rest occupied, cold page cache, NVMe): Delta (build of 15 Dec 2026) writes 81.5 tok/s with MTP, llama.cpp (version b13050) with the same file 22.3 tok/s. Without draft 63.1 vs. 21.6 tok/s (2.9×), prefill 2K 754 vs. 1,749 ms (2.3×). Median of 3 runs, 15 Dec 2026. On 13 Dec 2026 with only 8 GiB free (card emulated at the time): 31.7 vs. 17.6 tok/s (1.8×).
- **35B model on an 8 GB GPU: 3.8×.** Qwen4-35B-A3B in UD-Q3_K_XL (unsloth), RTX 4070 Ti limited to exactly 8,192 MiB (RTX 3070 / 4060 Ti 8 GB class), PCIe Gen4 x16, RAM limited to 32 GB, Linux: Delta (build of 15 Dec 2026) writes 77.7 tok/s with MTP, llama.cpp (version b13050) with the same file 20.6 tok/s (in its best setting). Without draft 67.2 vs. 19.9 tok/s (3.4×), prefill 2K 883 vs. 1,573 ms (1.78×). Median of 3 runs, 15 Dec 2026. The app does not yet suggest Qwen4 on 8 GB (in progress).
- **32 agents on the RTX 5090: 1.8×.** Qwen4-35B-A3B in UD-Q4_K_XL (unsloth) on an RTX 5090 (Windows 11, 400 W): 32 concurrent requests, Delta (13 Dec 2026) 1,856 tok/s vs. llama.cpp (version b13050) with the same file 1,024 tok/s (faster setting each, no draft). Median of 3 rounds, 13 Dec 2026; repeated the same day 1.85×. Caveat: in each round only one of Delta's two passes was valid.
- **Qwen3.6-35B on 8 to 12 GB GPUs too: 1.9×.** Qwen3.6-35B-A3B in UD-Q4_K_XL (unsloth), RTX 4070 Ti with 12 GB and limited to exactly 10,240 and 8,192 MiB, PCIe Gen4 x16, RAM limited to 32 GB, Linux: Delta writes without draft 76.4 / 70.7 / 59.5 tok/s, llama.cpp (version b13050) with the same file 39.5 / 34.9 / 31.7 tok/s (in its best setting), i.e. 1.9× / 2.0× / 1.9×. Prefill 2K on 10 and 8 GB roughly level (952 vs. 983 ms, 1,044 vs. 1,097 ms). Median of 3 runs; 12 GB on 13 Dec 2026, 10 and 8 GB on 15 Dec 2026. Applies with 32 GB RAM; with only 16 GiB of free RAM Delta is currently slower than llama.cpp on this model (in progress).
- **Gemma 4 26B on real 8 and 10 GB GPUs: 1.7×.** Gemma 4 26B-A4B in UD-Q4_K_XL (unsloth) on an RTX 4070 Ti with GPU memory limited to exactly 8,192 or 10,240 MiB (like a real 8 or 10 GB card), PCIe Gen4 x16, 16 GiB RAM free (limited), Linux: Delta (14 Dec 2026) writes 39.6 or 46.4 tok/s, llama.cpp (version b13050) with the same file in its best setting 22.8 or 31.1 tok/s, i.e. 1.74× or 1.49×. Prefill 2K 835 vs. 2,728 ms (3.3×) or 797 vs. 1,723 ms (2.2×). Median of 3 runs, measured on 14 and 15 Dec 2026.
- **Qwen4 in Q4 on a real 10 GB GPU: 1.8×.** Qwen4-35B-A3B in UD-Q4_K_XL (unsloth) on an RTX 4070 Ti with GPU memory limited to exactly 10,240 MiB (like a real RTX 3080 10 GB), PCIe Gen4 x16, 20 GiB RAM free (limited), Linux: Delta (14 Dec 2026) writes 57.1 tok/s, llama.cpp (version b13050) with the same file in its best setting 31.8 tok/s (1.80×). Prefill 2K 1,335 vs. 1,885 ms (1.41×). Median of 3 runs, measured on 15 Dec 2026.
- **Uncensored builds with MTP, too: 1.5–1.6×.** Qwen4-35B-A3B “Uncensored” by dealignai (Q4_K_M, MTP head from a separate file) runs on Delta instead of llama.cpp. RTX 5090 (400 W), same file, both with MTP, validly measured on 15 Dec 2026: 1 agent 342.2 vs 230.7 tok/s (1.48×), 8 agents 883.4 vs 543.3 tok/s (1.63×). Preview of the next server (in progress, also validly measured): 393.4 vs 225.2 tok/s (1.75×) and 1,090.1 vs 540.0 tok/s (2.02×).

## 4 Absolute values of the RTX 5090 at full power

**Delta HydraGen only, no factors.** This table shows Delta's own values on the RTX 5090 without a power limit
(600 W). llama.cpp and Basalt were not measured at 600 W, so there are no factors against other programs here; all
comparisons are in sections 1 and 2 (400 W). For reference, the right column repeats Delta's values at 400 W from
table 1.1.

Server of 0.1.0-beta.8, Qwen4-35B-A3B UD-Q4_K_XL, measured on 18 Dec 2026, RTX 5090 without a power limit (600 W,
read before and after the measurement), PCIe Gen5 x16, driver 621.40, Windows, 16 logical CPU cores; same tasks and
sizes as table 1.1, median of 3 runs, all 19 rows valid. No stress test; afterwards the card was set back to 400 W.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen at 600 W</th><th align="right" width="140">Delta HydraGen at 400 W (table 1.1)</th><th align="right" width="140">Gain</th></tr></thead>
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
<tr><td align="left">16 agents at once (tok/s) ³</td><td align="right"><b>1,887</b></td><td align="right">1,706</td><td align="right"><b>+11 %</b></td></tr>
<tr><td align="left">32 agents at once (tok/s) ³</td><td align="right"><b>2,107</b></td><td align="right">1,892</td><td align="right"><b>+11 %</b></td></tr>
</tbody>
</table>

¹ Loading depends on the drive and on the start, not on the power of the card, and it varies between measurement sessions. That is why loading is shown at 400 W only.

² 2,560 MiB of GPU memory occupied by ballast; free after start: 1,917 MiB.

³ With draft (MTP). At 8 agents the draft holds; at 32 agents all 32 requests are served at once.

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
