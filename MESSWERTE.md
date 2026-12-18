# Delta HydraGen compared – benchmarks

[Deutsch](MESSWERTE.de.md) · [Measurement protocol](MESSPROTOKOLL.md) · [Raw data](ROHDATEN.md)

> [!IMPORTANT]
> **Embargo until 20 Dec 2026, 12:00 CET (11:00 UTC).** Please publish reviews, videos and numbers (for example
> benchmark results) about Delta HydraGen no earlier than that.

> **As of 18 Dec 2026, for Delta HydraGen 0.1.0-beta.8.**
> - All comparisons were measured with the RTX 5090 limited to **400 W**.
> - **Absolute values at full power will follow.**
> - Before the public launch on 20 Dec 2026, the whole table will be measured again with the current release, including absolute values for the RTX 5090 at full power.
> - The figures were measured on 14 Dec 2026 and 12 Dec 2026 with the Delta servers of those days (see
>   "Server measured"). The server shipped with 0.1.0-beta.8 has not been measured for this table yet.
> - Rows marked "preliminary" (one run per cell) will be replaced by a full measurement.

## Summary

- **Qwen4-35B-A3B (MoE) on the RTX 5090, same file as llama.cpp:** Delta HydraGen is ahead in every cell with a value,
  from 1.18× (prefill 512) to 2.34× (warm load). Writing with one agent: 470.8 instead of 243.3 tokens/s (1.93×).
  At 32 agents there is no Delta value (footnote ³).
- **Qwen4-35B-A3B on the RTX 4070 Ti (12 GB, Linux):** 1.69× to 3.89×. Delta is **behind** on the first token when a
  very long prompt arrives right after start (13.5 s instead of 7.8 s); the finished answer still comes earlier
  (19.8 s instead of 32.9 s).
- **Other models** (Gemma 4, Qwen3.8-27B): no comparable published measurement yet; will follow.
- **Compared with Basalt:** to be added (section 2).

## Conditions

- **Machine:** AMD Ryzen 9 9950X3D2 (16 cores), 189 GB RAM, Windows 11 Pro (build 26300).
- **GPU:** NVIDIA GeForce RTX 5090 (32 GB), **power limit 400 W**, driver 621.40. **The display runs on the same
  card** (as for most users; other programs used 1.3–2.2 GB per cell on 12 Dec, 1.6–1.8 GB on 14 Dec).
- **Server measured:**
  - "Delta server of 14 Dec 2026": server of Delta HydraGen 0.1.0-beta.5, measured on 14 Dec 2026.
  - "Delta server of 14 Dec 2026, evening build" (only the row "8 agents"): a newer build of the same day, measured on
    14 Dec 2026. It keeps the draft (MTP) at 8 agents even when the display is connected to the same card.
  - "Delta server of 12 Dec 2026": server package of Delta HydraGen 0.1.0-beta.1, measured on 12 Dec 2026.
  - Default settings, no switches (exception: footnote ²).
- **Compared with:** llama.cpp, version b13050 (released on 7 Dec 2026, own CUDA build), with the same file. Flags and
  the full procedure: [MESSPROTOKOLL.md](MESSPROTOKOLL.md).
- **Method:** identical prompts and procedure for both programs; measurements on reserved CPU cores; invalid runs
  were repeated; only valid runs count.
  - Rows with the Delta server of 14 Dec 2026 (including the evening build): median of 3 runs per program, both
    programs measured alternately, all runs valid.
  - Rows with the Delta server of 12 Dec 2026: one run per cell ("preliminary").
- **Factor > 1 means Delta ahead** (tokens/s: Delta HydraGen ÷ llama.cpp; times: llama.cpp ÷ Delta HydraGen), computed
  from the unrounded values.

## 1 Delta HydraGen compared with llama.cpp (same GGUF file)

llama.cpp b13050 with
`-ngl 999 -fa on -ctk f16 -ctv f16 --cache-ram 0 --ctx-checkpoints 0 --lazy-mode auto -ot per_layer_token_embd=CPU -ub 4096 -b 4096`.
With MTP (`--spec-type draft-mtp`) for "writing, 1 agent" (also after a 64K prompt) and "finished answer 16K". For
"finished answer 64K" and with several agents, llama.cpp's better arm counts (with or without draft); here it was
always the arm without draft (finished answer 64K with draft: 9.43 s). Loading and prefill without draft.

### 1.1 Qwen4-35B-A3B, unsloth UD-Q4_K_XL – RTX 5090, Windows

The same file for both programs (2 parts, 36,239,364,384 bytes).

| Cell | Delta HydraGen | llama.cpp | Factor | Measured on |
|---|---:|---:|---:|---|
| Cold load to first answer (s) ¹ | 5.58 | 11.28 | 2.02 | 12 Dec 2026, preliminary |
| Warm load to first answer (s) | 3.81 | 8.89 | 2.34 | 12 Dec 2026, preliminary |
| Prefill 512 tokens (tok/s) | 10,249 | 8,673 | 1.18 | 14 Dec 2026 |
| Prefill 2K (tok/s) | 18,179 | 13,370 | 1.36 | 14 Dec 2026 |
| Prefill 8K (tok/s) | 18,361 | 12,683 | 1.45 | 14 Dec 2026 |
| Prefill 16K (tok/s) | 17,519 | 12,065 | 1.45 | 14 Dec 2026 |
| Prefill 16K, time to first token (ms) | 956 | 1,379 | 1.44 | 14 Dec 2026 |
| Prefill 16K, new text (tok/s) | 17,578 | 11,680 | 1.50 | 14 Dec 2026 |
| Prefill 16K after restart, file not cached (tok/s) | 10,078 | 7,230 | 1.39 | 12 Dec 2026, preliminary |
| … start to answer (s) | 7.19 | 13.57 | 1.89 | 12 Dec 2026, preliminary |
| Prefill 64K (tok/s) | 15,702 | 10,874 | 1.44 | 14 Dec 2026 |
| Prefill 128K (tok/s) | 15,148 | 10,445 | 1.45 | 12 Dec 2026, preliminary |
| Finished answer 16K → 1024 tokens (s) | 2.81 | 5.03 | 1.79 | 14 Dec 2026 |
| Finished answer 64K → 512 tokens (s) | 5.31 | 8.89 | 1.67 | 14 Dec 2026 |
| Writing, 1 agent (tok/s, with draft) ⁴ | 470.8 | 243.3 | 1.93 | 14 Dec 2026 |
| Writing, 1 agent, after a 64K prompt (tok/s, with draft) | 452.7 | 212.6 | 2.13 | 14 Dec 2026 |
| 8 agents at once (tok/s) ⁵ | 1,297 | 736 | 1.76 | 14 Dec 2026, evening build |
| 16 agents at once (tok/s) ² | 1,478 (without draft) | 918 | 1.61 | 14 Dec 2026 |
| 32 agents at once (tok/s) ³ | – | 1,037 | – | 12 Dec 2026, preliminary |

¹ From the second start with the same file (checksums already stored). The very first start with a new file takes
longer (measured 20.4 s instead of 11.0 s) because Delta checks the file once for flipped bits.
² With the display on the card, Delta writes without draft at 16 agents (the MTP draft yields at 1.7–2 GB used by other
programs); hence Delta is measured without draft here.
³ With the display on the card, Delta serves only 24 of 32 requests at once at 32 agents (≈ 1.9 GB short); no value
under the rules of the table.
⁴ Factor from the unrounded medians: 470.76 ÷ 243.34 = 1.9346.
⁵ **Delta with the default settings**; the draft (MTP) stays on although the display is connected to the same card.
llama.cpp in its best setting, here without draft (with draft 628.7 tok/s). Median of 3 runs, both programs measured
alternately, all runs valid: 1,297.0 against 735.7 tok/s = 1.763.

Deviations from the procedure of 12 Dec 2026 (rows measured on 14 Dec 2026): prefill 2K from the measurement block for
512/2K/8K; "prefill 16K, new text" with different text sections in each run; the 64K rows with a context of 66,560
tokens (`-c 66560`).

### 1.2 Qwen4-35B-A3B, unsloth UD-Q4_K_XL – RTX 4070 Ti (12 GB), Linux

Linux (Ubuntu), 122 GB RAM; Delta server of 12 Dec 2026 for Linux; measured on 12 Dec 2026, median of 3 runs, all
valid; same file, `-c 20480`, 1 slot. Delta: `--entwurf mtp --reserve 256`. llama.cpp b13050 with the same file:
`-ngl 99 -fa on -b 2048 -ub 2048 --spec-type draft-mtp --n-cpu-moe 29` (experts partly on the CPU because the card is
too small). Delta keeps the experts that do not fit on the card in system RAM.

| Cell | Delta HydraGen | llama.cpp | Factor |
|---|---:|---:|---:|
| Cold load to first answer (s) | 5.1 | 11.2 | 2.20 |
| Warm load to first answer (s) | 2.9 | 4.9 | 1.69 |
| Prefill 512 (tok/s) | 1,032 | 470 | 2.20 |
| Prefill 2K (tok/s) | 2,638 | 1,337 | 1.97 |
| Prefill 8K (tok/s) | 3,423 | 1,899 | 1.80 |
| Prefill 16K (tok/s) | 3,964 | 2,035 | 1.95 |
| Writing, 1 agent (tok/s) | 98.4 | 29.9 | 3.29 |
| Finished answer 2K → 512 (s) | 5.81 | 22.58 | 3.89 |
| Finished answer 16K → 1024 (s) | 14.70 | 50.02 | 3.40 |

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

### 1.3 Other models

Gemma 4 (26B-A4B, 31B) and Qwen3.8-27B: no comparable published measurement yet (same file, same flags). Numbers will
follow.

## 2 Delta HydraGen compared with Basalt

**To be added.** This section will show numbers once every cell is measured and Delta HydraGen is at least level in
each cell; measured on the same machine and card as section 1, with the exact Basalt version stated.

## 3 Absolute values of the RTX 5090 at full power

**Absolute values at full power will follow.** All values above were measured with a 400 W power limit. Before the public launch on 20 Dec 2026, the whole table will be measured again with the current release, including absolute values for the RTX 5090 at full power.

## What these figures do not say

- Rows measured on 14 Dec 2026: median of 3 runs; rows measured on 12 Dec 2026: one run per cell; RTX 4070 Ti: median of
  3 runs. Differences of a few percent between runs are normal.
- Other cards, drivers, power limits and models may differ.

## Making your own measurements comparable

- Below every answer in the chat you see tokens/s and the time to first token; expanded, all metrics.
- The "Statistics" page shows every request with all values, also requests from other programs; export as CSV.
- Measure load times from the second start with the same file (footnote ¹).
- Every number needs: card, power limit, driver, system, model and file, context, slots, version of the app and of the
  Delta server package.
