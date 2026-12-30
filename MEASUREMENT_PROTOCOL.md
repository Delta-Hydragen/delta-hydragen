# Measurement protocol

[Deutsch](MEASUREMENT_PROTOCOL.de.md) · [Benchmarks](BENCHMARKS.md) · [Raw data](RAW_DATA.md)

How the figures for Qwen4-35B-A3B in [BENCHMARKS.md](BENCHMARKS.md) (tables 1.1 and 1.2) were measured; section 11
describes table 1.10 (Muse Glimmer 1.5 30B), section 12 the short comparison for 0.1.0-beta.13 (tables 1.11 and 1.12). Table 1.1 was
measured again on 18 Dec 2026 with the server shipped with 0.1.0-beta.8 (section 10); sections 1 to 9 describe the
earlier measurements of 12 and 14 Dec 2026, which table 1.1 showed until then, and table 1.2. All comparisons use the RTX 5090 with a **400 W power limit**. Delta's own values at full power (600 W, without factors) are in section 4 of [BENCHMARKS.md](BENCHMARKS.md).
Rows measured on other days, the other models and the comparison with Basalt name their conditions in the footnotes
of the table.

## 1 Hardware and system

**Measurement machines**

| Part | Windows machine | Linux machine |
|---|---|---|
| CPU | AMD Ryzen 9 9950X3D2 (16 cores, 32 threads) | AMD Ryzen 9 5900X (12 cores, 24 threads) |
| RAM (installed) | 192 GB | 128 GB (4 × 32 GB) |
| GPU | NVIDIA GeForce RTX 5090 (32 GB); also NVIDIA RTX A4000 (16 GB) | NVIDIA GeForce RTX 4070 Ti (12 GB) |
| Power limit | RTX 5090: 400 W, checked for every run (section 4 of the benchmarks: 600 W) | – |
| Driver | 621.40 | 620.73.04 (as of 18 Dec 2026) |
| System | Windows 11 Pro (build 26300) | Ubuntu 26.04.1 LTS (as of 18 Dec 2026) |
| Display | connected to the same RTX 5090 (as for most users) | – |
| Used for | all RTX 5090 tables (1.1, 1.3 to 1.6, sections 2 and 4) | table 1.2 and the RTX 4070 Ti highlights (comparisons with llama.cpp withdrawn on 23 Dec 2026) |

Rows that say "RAM limited to 32 GB" or "… GiB RAM free (limited)" ran on the Linux machine with the memory available
to both programs limited by a Linux cgroup (`memory.max`, no swap): "32 GB" means a limit of 29.8 GiB, as on a PC with
32 GB; "16 GiB RAM free" means a limit of 16 GiB. The machine itself has 128 GB.

## 2 Programs

| Program | Version |
|---|---|
| Delta HydraGen server, "Delta server of 14 Dec 2026" | server of Delta HydraGen 0.1.0-beta.5, measured on 14 Dec 2026 |
| Delta HydraGen server, "Delta server of 14 Dec 2026, evening build" | newer build of the same day (only the row "8 agents") |
| Delta HydraGen server, "Delta server of 12 Dec 2026" | server package of Delta HydraGen 0.1.0-beta.1 (Windows and Linux), measured on 12 Dec 2026 |
| llama.cpp | release b13050 (7 Dec 2026), own build with CUDA |

The measurements in sections 1 to 9 were not made with the server shipped with 0.1.0-beta.8; table 1.1 now shows the
measurement with it (section 10).

## 3 Model and files

| | |
|---|---|
| Model | Qwen4-35B-A3B (MoE) |
| Source | Hugging Face, `unsloth/Qwen4-35B-A3B-GGUF` (Apache-2.0) |
| Quantisation | UD-Q4_K_XL (GGUF) |
| File, part 1 | `Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf`, 24,719,106,144 bytes, sha256 `c70ce391c1a6bb464837e52c5c5648292cb48b7ab38fb01b2238ed0676b97cb8` |
| File, part 2 | `Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf`, 11,520,258,240 bytes, sha256 `419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4` |
| Total | 36,239,364,384 bytes |
| Downloaded | 4 Dec 2026, checksums matched the values published on Hugging Face |

Both programs read **the same file**. The MTP draft head is part of this file; Delta and llama.cpp (with
`--spec-type draft-mtp`) both use it. No separate draft file.

## 4 Command lines

Paths, host and port are left out. `<model>` is part 1 of the file above; part 2 is loaded automatically.

**Delta HydraGen (RTX 5090):** default settings, only slots (`-np`) and context (`-c`, per slot) are set:

```
delta-hydragen-server serve --model <model> --device cuda:0 -np <slots> -c <context>
```

**llama.cpp b13050 (RTX 5090):** common flags for every row:

```
llama-server -m <model> -ngl 999 -fa on -ctk f16 -ctv f16 --cache-ram 0 --ctx-checkpoints 0 \
  --lazy-mode auto -ot per_layer_token_embd=CPU -ub 4096 -b 4096 -np <slots> -c <context> [--no-kv-unified] [--spec-type draft-mtp]
```

`--spec-type draft-mtp` is the arm "with draft" (MTP). In llama.cpp `-c` is the total for all slots; with several
slots `--no-kv-unified` gives each slot its own share.

**Slots and context per row (measured on 14 Dec 2026):**

| Row | Delta HydraGen | llama.cpp |
|---|---|---|
| Prefill 512 / 2K / 8K, 16K, 16K new text | `-np 1 -c 34816` | `-np 1 -c 34816` |
| Prefill 64K, writing after 64K, finished answer 64K | `-np 1 -c 66560` | `-np 1 -c 66560` (finished answer 64K: better arm) |
| Finished answer 16K → 1024 | `-np 1 -c 17408` | `-np 1 -c 17408 --spec-type draft-mtp` |
| Writing, 1 agent | `-np 1 -c 4096` | `-np 1 -c 4096 --spec-type draft-mtp` |
| 8 agents | `-np 8 -c 2688` | `-np 8 -c 21504 --no-kv-unified` (better arm: without draft) |
| 16 agents | `-np 16 -c 2688 --entwurf aus` (on 14 Dec 2026 Delta was measured without draft, see section 8) | `-np 16 -c 43008 --no-kv-unified` (better arm: without draft) |

The full command line of every run is in [`RAW_DATA_rtx5090_2026-12-14_runs.csv`](RAW_DATA_rtx5090_2026-12-14_runs.csv).
The rows measured on 12 Dec 2026 used the same llama.cpp flags and Delta with its default settings.

**RTX 4070 Ti, Linux (12 Dec 2026):** The comparisons with these flags were withdrawn on 23 Dec 2026 (the old table is not measured again; the newly measured values are in table 1.2):
both programs could use only a small part of the processors ([benchmarks](BENCHMARKS.md), table 1.2).

```
Delta HydraGen:  -c 20480, 1 slot, --entwurf mtp --reserve 256
llama.cpp:       -ngl 99 -fa on -b 2048 -ub 2048 --spec-type draft-mtp --n-cpu-moe 29, -c 20480, 1 slot
```

## 5 Workloads

The same measuring client sends identical requests over the HTTP API to both servers.

| Row | Workload |
|---|---|
| Load to first answer | from starting the server to the first finished answer; "warm" = model file already in the system file cache, "cold" from the second start with the same file |
| Prefill N | prompt of N tokens, prompt processing speed in tokens/s; "time to first token" for 16K |
| Prefill 16K, new text | each run with different text sections, so nothing can be reused from earlier prompts |
| Prefill 16K after restart, file not cached | file cache emptied and server restarted before the request |
| Finished answer 16K → 1024 | 16K-token prompt, answer of 1024 tokens, time until the answer is complete |
| Finished answer 64K → 512 | 64K-token prompt, answer of 512 tokens |
| Writing, 1 agent | generation speed; four kinds of text (conversation, structured output, prose, code), one prompt each, temperature 0, 256 tokens; geometric mean over the four kinds |
| 8 / 16 / 32 agents | 8, 16 or 32 requests at the same time; total tokens/s; geometric mean over two kinds of text |

## 6 Procedure

- **Order:** both programs alternately in the pattern A B B A A B (for several arms extended in the same way), each run
  with a fresh server start.
- **Number of runs:**
  - rows measured on 14 Dec 2026 (including the evening build): 3 valid runs per program; the table shows the median;
  - rows measured on 12 Dec 2026: one run per cell ("preliminary");
  - RTX 4070 Ti (Linux): median of 3 runs.
- **Better arm:** for "finished answer 64K" and for several agents llama.cpp is measured with and without draft, and
  its better arm counts. For writing with one agent and for "finished answer 16K" both programs use the draft.
- **Measuring windows:** 14 Dec 2026, 14:24–16:15 and 17:33–17:39 (row "8 agents"); 12 Dec 2026 from 00:15, 32 agents
  from 01:45 (CET).
- **Factor:** computed from the unrounded medians; > 1 means Delta ahead.

## 7 Validity rules

A run counts only if these rules hold; otherwise it is repeated:

- power limit 400 W at the start of the run;
- the measuring client runs on reserved CPU cores, and the load on these cores does not change during the run;
- the GPU memory used by other programs (mainly the display) is checked before each cell and recorded for every run;
  above about 2.7 GB the measurement waits;
- in cells with draft, Delta must really use the draft (the MTP draft must not yield); otherwise the cell has no value
  or is measured explicitly without draft and labelled so (16 agents);
- with several agents, all requests must be served at the same time (otherwise no value: 32 agents);
- a value below half of the other program's value is treated as disturbed and repeated.

## 8 Known disturbances and limits

- **Display on the same card.** Other programs used 1.3–2.2 GB of GPU memory on 12 Dec and 1.6–1.8 GB on 14 Dec. This
  is why Delta writes without draft at 16 agents and serves only 24 of 32 requests at once at 32 agents.
- **Prefill 128K (12 Dec 2026):** GPU memory used by other programs about 2.5 GB in total for both programs.
- **Repeated runs on 12 Dec 2026:** several first runs were invalid (load on the measurement cores changed) or
  implausibly low (llama.cpp 128K) and were repeated; only the repetitions count.
- **Rows of 12 Dec 2026** are single runs; values may move by a few percent in the full measurement.
- **Power limit:** all comparisons at 400 W. Delta's own values at full power (600 W) were measured on 18 Dec 2026
  with the same tasks, median of 3 runs (BENCHMARKS.md, section 4).

## 9 Raw data

[`RAW_DATA.md`](RAW_DATA.md) contains every valid run of the rows measured on 14 Dec 2026 and the single runs of the rows
measured on 12 Dec 2026, cleaned of local paths and internal identifiers.

## 10 Measurement of 18 Dec 2026 (table 1.1)

Table 1.1 in [BENCHMARKS.md](BENCHMARKS.md) was measured again on 18 Dec 2026, 17:42–18:44 (CET). Its 19 rows replace
the values of 12 to 16 Dec 2026.

- **Delta HydraGen:** the server shipped with 0.1.0-beta.8 (the unchanged server package), default settings, only
  slots and context set as in section 4.
- **llama.cpp:** b13050 with the same file and the common flags of section 4; slots and context per row as in
  section 4. In addition: prefill 128K with `-np 1 -c 133120` for both programs; 32 agents with `-np 32 -c 2688`
  (Delta) and `-np 32 -c 86016 --no-kv-unified` (llama.cpp).
- **Machine:** as in section 1; RTX 5090 at 400 W, power limit read before and after every run; PCIe Gen5 x16,
  driver 621.40, Windows. Both programs on the same half of the CPU (16 logical cores).
- **Procedure:** both programs alternately, 3 valid runs per program and row, the table shows the median; all 19 rows
  valid. Factor from the unrounded medians.
- **Better arm:** llama.cpp per row the better of its two arms (with or without draft). Delta with draft in the
  writing rows and at 8 and 16 agents; at 16 agents the draft holds with all requests running at once. At 32 agents
  Delta's default runs without draft, because all 32 requests fit at once only without the MTP heads; all 32 requests
  are served at once.
- **Prefill 128K:** 2,560 MiB of GPU memory occupied by ballast for both programs; free after start: Delta 1,884 MiB,
  llama.cpp 788 MiB.
- The individual runs of this measurement are not included in [`RAW_DATA.md`](RAW_DATA.md).

## 11 Measurement of 23 Dec 2026: Muse Glimmer 1.5 30B (table 1.10)

- **Delta HydraGen:** development builds of the server of 0.1.0-beta.12, with the app's defaults except for slots and
  context, so with the memory for earlier answers switched on. Without the app it is off; to repeat the measurement, set
  `DELTA_KERN_NGRAMM_GEDAECHTNIS=an` in the environment, as the app does.
  `delta-hydragen-server serve --model <model> -np 1 -c 9216`
- **llama.cpp:** b13050 with the same model file.
  `llama-server -m <model> -c 9216 -np 1 --jinja --no-ui -ngl 999 --model-draft <drafter> --spec-type draft-dflash2,ngram-mod --spec-draft-n-max 7 -ngld 999`;
  on the RTX 5090 with prompts of about 1,200 tokens also with `--spec-type draft-dflash2` alone.
- **Files:** `unsloth/Muse-Glimmer-1.5-30B-GGUF` (Apache-2.0). RTX 5090: `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf`,
  15,686,273,120 bytes. RTX A4000: `Muse-Glimmer-1.5-30B-UD-IQ3_XXS.gguf`, 13,124,419,872 bytes.
- **DFlash-2 drafter:** Delta uses the Q4_K_M file on both cards (1,883,987,232 bytes). llama.cpp uses the same file.
  Exception: for reading on the RTX 5090, three rows (1K prose, 8K code and 8K prose) come from a first measurement in which
  llama.cpp used the Q8_0 file. For each row, the smaller lead of the two measurements counts.
- **Machine:** the Windows machine of section 1, driver 621.40. RTX 5090 at 400 W, with the display connected. RTX A4000 at
  140 W, without a display and without other programs on the card.
- **Tasks:** one chat, eight coding tasks and eight prose tasks, evaluated separately. Prompts of about 1,200 and
  about 8,400 tokens, temperature 0, thinking “low”, answers of 256 tokens.
- **Procedure:** a freshly started server per program and cell, in which the eight texts run one after the other. Both programs
  may reuse the shared beginning of the prompts. RTX 5090: three rounds, with the order of the programs changed. RTX A4000: one
  round. The first visible character on the RTX A4000 was measured in separate starts with answers of 32 tokens.
- **Evaluation:** one ratio of Delta to llama.cpp per text, on the RTX 5090 the median of the three ratios from the
  three rounds. The factor is the geometric mean over the eight texts. Its 95 % range is calculated with the t distribution
  from the logarithms of the eight ratios (7 degrees of freedom). Delta counts as ahead only if the lower end is above 1 as
  well; otherwise the text says “no proven difference”.
- **Same settings as in the app:** follows with the next measurements.
- **Table and conditions of each run:** [benchmarks for 0.1.0-beta.12](benchmarks/v0.1.0-beta.12/README.md) and
  [RUNS](benchmarks/v0.1.0-beta.12/RUNS.md).
- **Individual runs:** not in [`RAW_DATA.md`](RAW_DATA.md) but as CSV next to the table:
  [RTX A4000](benchmarks/v0.1.0-beta.12/muse-glimmer-rtx-a4000.csv), [RTX 5090](benchmarks/v0.1.0-beta.12/muse-glimmer-rtx-5090.csv).

## 12 Measurement of 30 Dec 2026: Qwen4-35B-A3B short comparison for 0.1.0-beta.13 (tables 1.11 and 1.12)

- **Delta HydraGen:** development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026) with its default settings and the MTP draft.
  `delta-hydragen-server serve --model <model> -np 1 --entwurf-mtp <MTP head> -c 32768` (on the GB10 without `-c`). On the
  RTX A4000 from run R-A4000-21, the RTX PRO 6000 and the RTX 4070 Ti the Delta server of 30 Dec 2026; it differs from that of
  29 Dec 2026 only in the check of the FP4 option.
- **llama.cpp:** `3e9bf4a` (master of 29 Dec 2026, `llama-server --version` 1.2.0-dev), own CUDA build without patches, with
  the same MTP head as draft at its default draft length.
  `llama-server -m <model> -np 1 -ngl auto --spec-type draft-mtp --spec-draft-model <MTP head> --spec-draft-ngl auto --no-cache-prompt -c 32768`
  (on the GB10 without `-c`). On the RTX A4000 from run R-A4000-21 and on the RTX 4070 Ti additionally `--moe-cache-fit`, its
  expert cache for experts kept on the processor; it picks the cache size, load mode, threads and batch size itself.
- **Files:** `unsloth` `Qwen4-35B-A3B-UD-Q4_K_XL.gguf`, two parts of 24,719,106,144 and 11,520,258,240 bytes, and the MTP head
  `mtp-Qwen4-35B-A3B-Q8_0.gguf`, 2,006,805,984 bytes; the same files for both programs (sha256 of the whole files on the GB10:
  `df7f699db92f4950ec820c89925eb40d912ea6a4c3f0388610b37ffe8a9421e6`, `419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4`,
  `397b01d27efe1fc0f3f53bafb33f9d4f065cb1c22d7e4b5d042823e03b571f89`). On the machines with the RTX PRO 6000 and the RTX 4070 Ti the three
  files had the same sizes and the same sha256 of their first 16 MiB.
- **Machines:** GX10 with NVIDIA GB10 (121 GiB memory shared by processor and graphics, 20 cores, Ubuntu 24.04.5 LTS, driver
  580.196.07). The Windows machine of section 1 with driver 621.40: RTX 5090 at 400 W with the display connected, PCIe Gen5
  x16; RTX A4000 at 140 W in a PCIe x4 slot, without a display. On Windows both programs ran on logical processors 16 to 31.
  A Linux machine with AMD Ryzen Threadripper PRO 9965WX (24 cores), 246 GiB RAM, Ubuntu 26.04.1 LTS, driver 620.73.04 and two
  RTX PRO 6000, one of them used (400 W as set on the machine, PCIe Gen5 x16, no display); both programs could use all 48
  logical processors. A Linux machine with AMD Ryzen 9 5900X (12 cores), 121 GiB RAM, Ubuntu 26.04.1 LTS, driver 620.73.04 and the
  RTX 4070 Ti (12 GB, 285 W, PCIe Gen4 x16); both programs could use all 24 logical processors.
- **Tasks:** four cells: prefill 2K and 16K, writing after a prompt of 1K and 8K. Each prompt is fixed program code as
  context followed by the request to write only a small Python function `add(a, b)`; a suffix with a random value per run
  makes every prompt unique, so nothing can come from a cache. Seed 42, temperature 0.7, top_p 0.8, at most 256 tokens,
  thinking off, `cache_prompt` off.
- **Procedure:** per card and program one freshly started server, one warm-up request, then the four cells twice each,
  one request at a time. Delta first, then llama.cpp. Every answer was checked: status 200, not empty, natural end, no
  cached tokens, and the function was run with four pairs of numbers. On the RTX PRO 6000 both programs then ran a second
  time, with 60 s rest between the server being ready and the first request (control run).
- **Evaluation:** prefill speed as reported by the server for the prompt (`prompt_per_second`), writing speed as reported
  for the answer (`predicted_per_second`); per cell the mean of the two runs and the ratio Delta to llama.cpp. With two runs
  there is no confidence range: a row counts as ahead only if both runs of one program are faster than both runs of the other.
- **Limits:** the answers are short (13 to 18 tokens), so the writing speed rests on few tokens; llama.cpp used its default
  draft length. Both make the writing rows preliminary. On the RTX A4000 the model does not fit on the card; Delta switched
  its draft off there by its own rule. On the Windows machine the Delta run on the RTX A4000 overlapped with the runs on the
  RTX 5090 (same processors); see [RUNS](benchmarks/v0.1.0-beta.13/RUNS.md). In the first runs on the RTX A4000
  (R-A4000-09 to -12) llama.cpp kept part of the experts on the processor without its expert cache, which is not its fastest
  way to read the prompt there; the table uses the runs with `--moe-cache-fit` instead. Writing on the RTX A4000 is faster for
  llama.cpp without the cache; the table compares with both. llama.cpp's split of cache misses between processor and card
  (`--moe-cache-cpu-share`) was not tuned. On the RTX PRO 6000 Delta's writing rate scattered strongly in the normal run; the writing rows
  there come from the control run.
- **Table and conditions of each run:** [benchmarks for 0.1.0-beta.13](benchmarks/v0.1.0-beta.13/README.md) and
  [RUNS](benchmarks/v0.1.0-beta.13/RUNS.md).
- **Individual runs:** as CSV next to the table: [GB10](benchmarks/v0.1.0-beta.13/qwen4-gb10.csv),
  [RTX 5090](benchmarks/v0.1.0-beta.13/qwen4-rtx-5090.csv), [RTX A4000](benchmarks/v0.1.0-beta.13/qwen4-rtx-a4000.csv),
  [RTX PRO 6000](benchmarks/v0.1.0-beta.13/qwen4-rtx-pro-6000.csv), [RTX 4070 Ti](benchmarks/v0.1.0-beta.13/qwen4-rtx-4070-ti.csv).
