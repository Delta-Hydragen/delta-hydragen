# Runs 0.1.0-beta.13 – conditions per run

[Deutsch](RUNS.de.md)

The method is described in [MEASUREMENT_PROTOCOL.md](../../MEASUREMENT_PROTOCOL.md), section 12. This page lists only the conditions per run.

**Run IDs.** Every row of the tables in [README.md](README.md) names the run it comes from. An ID is made of `R`, the card and a two-digit number per card. It is fixed: it is never renumbered or reused, and a withdrawn run keeps its ID with a note. The numbers continue those of 0.1.0-beta.12 (last R-5090-12 and R-A4000-08); the DGX Spark starts at R-GB10-01, the RTX PRO 6000 at R-PRO6000-01; the RTX 4070 Ti continues at R-4070TI-13.

**Command lines** (without paths, host and port; both programs read the same two-part GGUF file, the first part is named):

- Delta-HydraGen, RTX 5090, RTX A4000, RTX PRO 6000 and RTX 4070 Ti: `delta-hydragen-server serve --model Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf -np 1 --entwurf-mtp mtp-Qwen4-35B-A3B-Q8_0.gguf -c 32768 --alias model`
- llama.cpp, RTX 5090, RTX A4000 and RTX PRO 6000: `llama-server -m Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf -np 1 -ngl auto --spec-type draft-mtp --spec-draft-model mtp-Qwen4-35B-A3B-Q8_0.gguf --spec-draft-ngl auto --no-cache-prompt -c 32768 --alias model`
- llama.cpp, RTX A4000 from R-A4000-21 and RTX 4070 Ti: the same plus `--moe-cache-fit` (its expert cache).
- On the DGX Spark the same, without `-c 32768` (both programs with their default context).

## Runs

### R-GB10-01

Prefill 2K · NVIDIA DGX Spark (GB10) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 2036/2035 tokens, a different one per run (sha256 run 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, run 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 3,237 / 3,308 (mean 3,273); llama.cpp 2,113 / 2,096 (mean 2,105); factor 1.56×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 21/28, llama.cpp 26/30.
- Time (CET, the whole run of each program over all four cells): Delta 00:06:33–00:07:27, llama.cpp 00:07:33–00:08:26.
- Disturbances: none known; both programs ran alone on the machine, one after the other. The measurement started about one minute after building had finished (load average 4.8 at the start, 1.9 at the end).
- Raw data: [qwen4-gb10.csv](qwen4-gb10.csv), rows with `run` = `R-GB10-01` (2 runs × 2 programs).

### R-GB10-02

Prefill 16K · NVIDIA DGX Spark (GB10) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 16041/16038 tokens, a different one per run (sha256 run 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, run 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 3,862 / 3,854 (mean 3,858); llama.cpp 2,358 / 2,405 (mean 2,381); factor 1.62×.
- Answers: output tokens Delta 13/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 16/28, llama.cpp 25/33.
- Time (CET, the whole run of each program over all four cells): Delta 00:06:33–00:07:27, llama.cpp 00:07:33–00:08:26.
- Disturbances: none known; both programs ran alone on the machine, one after the other. The measurement started about one minute after building had finished (load average 4.8 at the start, 1.9 at the end).
- Raw data: [qwen4-gb10.csv](qwen4-gb10.csv), rows with `run` = `R-GB10-02` (2 runs × 2 programs).

### R-GB10-03

Writing after 1K · NVIDIA DGX Spark (GB10) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 1080 tokens, a different one per run (sha256 run 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, run 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 124.8 / 123.6 (mean 124.2); llama.cpp 96.4 / 94.2 (mean 95.3); factor 1.30×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 22/24, llama.cpp 26/30.
- Time (CET, the whole run of each program over all four cells): Delta 00:06:33–00:07:27, llama.cpp 00:07:33–00:08:26.
- Disturbances: none known; both programs ran alone on the machine, one after the other. The measurement started about one minute after building had finished (load average 4.8 at the start, 1.9 at the end).
- Raw data: [qwen4-gb10.csv](qwen4-gb10.csv), rows with `run` = `R-GB10-03` (2 runs × 2 programs).

### R-GB10-04

Writing after 8K · NVIDIA DGX Spark (GB10) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 8038 tokens, a different one per run (sha256 run 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, run 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 88.5 / 90.9 (mean 89.7); llama.cpp 81.1 / 93.6 (mean 87.3); factor 1.03×.
- Answers: output tokens Delta 13/18, llama.cpp 13/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 16/28, llama.cpp 21/27.
- Time (CET, the whole run of each program over all four cells): Delta 00:06:33–00:07:27, llama.cpp 00:07:33–00:08:26.
- Disturbances: none known; both programs ran alone on the machine, one after the other. The measurement started about one minute after building had finished (load average 4.8 at the start, 1.9 at the end).
- Raw data: [qwen4-gb10.csv](qwen4-gb10.csv), rows with `run` = `R-GB10-04` (2 runs × 2 programs).

### R-5090-13

Prefill 2K · RTX 5090 · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 2036/2035 tokens, a different one per run (sha256 run 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, run 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 11,956 / 12,896 (mean 12,426); llama.cpp 5,607 / 5,790 (mean 5,698); factor 2.18×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 19/29, llama.cpp 26/30.
- Time (CET, the whole run of each program over all four cells): Delta 00:07:42–00:08:54, llama.cpp 00:09:15–00:09:56.
- Disturbances: the Delta run on the RTX A4000 in the same machine (00:07:44–00:10:01) overlapped with both programs' runs on this card, on the same processors 16 to 31. During the Delta run, other programs used up to about 4 logical processors of the machine (mainly the Windows shell).
- Raw data: [qwen4-rtx-5090.csv](qwen4-rtx-5090.csv), rows with `run` = `R-5090-13` (2 runs × 2 programs).

### R-5090-14

Prefill 16K · RTX 5090 · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 16041/16038 tokens, a different one per run (sha256 run 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, run 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 16,143 / 16,842 (mean 16,492); llama.cpp 7,691 / 7,743 (mean 7,717); factor 2.14×.
- Answers: output tokens Delta 13/13, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 13/23, llama.cpp 24/33.
- Time (CET, the whole run of each program over all four cells): Delta 00:07:42–00:08:54, llama.cpp 00:09:15–00:09:56.
- Disturbances: the Delta run on the RTX A4000 in the same machine (00:07:44–00:10:01) overlapped with both programs' runs on this card, on the same processors 16 to 31. During the Delta run, other programs used up to about 4 logical processors of the machine (mainly the Windows shell).
- Raw data: [qwen4-rtx-5090.csv](qwen4-rtx-5090.csv), rows with `run` = `R-5090-14` (2 runs × 2 programs).

### R-5090-15

Writing after 1K · RTX 5090 · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 1080 tokens, a different one per run (sha256 run 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, run 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 488.1 / 486.0 (mean 487.1); llama.cpp 237.2 / 232.0 (mean 234.6); factor 2.08×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 21/27, llama.cpp 25/30.
- Time (CET, the whole run of each program over all four cells): Delta 00:07:42–00:08:54, llama.cpp 00:09:15–00:09:56.
- Disturbances: the Delta run on the RTX A4000 in the same machine (00:07:44–00:10:01) overlapped with both programs' runs on this card, on the same processors 16 to 31. During the Delta run, other programs used up to about 4 logical processors of the machine (mainly the Windows shell).
- Raw data: [qwen4-rtx-5090.csv](qwen4-rtx-5090.csv), rows with `run` = `R-5090-15` (2 runs × 2 programs).

### R-5090-16

Writing after 8K · RTX 5090 · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 8038 tokens, a different one per run (sha256 run 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, run 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 395.3 / 368.7 (mean 382.0); llama.cpp 223.0 / 198.6 (mean 210.8); factor 1.81×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 19/29, llama.cpp 24/33.
- Time (CET, the whole run of each program over all four cells): Delta 00:07:42–00:08:54, llama.cpp 00:09:15–00:09:56.
- Disturbances: the Delta run on the RTX A4000 in the same machine (00:07:44–00:10:01) overlapped with both programs' runs on this card, on the same processors 16 to 31. During the Delta run, other programs used up to about 4 logical processors of the machine (mainly the Windows shell).
- Raw data: [qwen4-rtx-5090.csv](qwen4-rtx-5090.csv), rows with `run` = `R-5090-16` (2 runs × 2 programs).

### R-A4000-21

Prefill 2K · RTX A4000 (16 GB) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length and its expert cache (`--moe-cache-fit`). Same model files.
- Prompt: 2036/2035 tokens, a different one per run (sha256 run 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, run 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 462 / 505 (mean 483); llama.cpp 404 / 433 (mean 418); factor 1.16×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 0/0, llama.cpp 26/30.
- Time (CET, the whole run of each program over all four cells): Delta 04:02:33–04:04:12, llama.cpp 04:04:26–04:05:54.
- Disturbances: none on the cards; both programs through the card queue, one after the other, no other queue run at the same time. Windows Defender used up to about 3 logical processors of the machine during the runs (the queue judged both runs valid).
- Draft: Delta wrote without draft in this run (0 proposed). The model does not fit on the card; Delta kept 3,829 of 10,240 experts (37 %) on the card at 1.7 GB/s from system memory and switches the draft off by its own rule in that case.
- llama.cpp setting: `--moe-cache-fit` chose all experts on the processor (`-cmoe`), a cache of 7,270 MiB on the card (45 % of the experts), load mode none, 16 threads, batch 8,192.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-21` (2 runs × 2 programs).

### R-A4000-22

Prefill 16K · RTX A4000 (16 GB) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length and its expert cache (`--moe-cache-fit`). Same model files.
- Prompt: 16041/16038 tokens, a different one per run (sha256 run 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, run 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 1,253 / 1,551 (mean 1,402); llama.cpp 1,337 / 1,357 (mean 1,347); factor 1.04×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 0/0, llama.cpp 22/36.
- Time (CET, the whole run of each program over all four cells): Delta 04:02:33–04:04:12, llama.cpp 04:04:26–04:05:54.
- Disturbances: none on the cards; both programs through the card queue, one after the other, no other queue run at the same time. Windows Defender used up to about 3 logical processors of the machine during the runs (the queue judged both runs valid).
- Draft: Delta wrote without draft in this run (0 proposed). The model does not fit on the card; Delta kept 3,829 of 10,240 experts (37 %) on the card at 1.7 GB/s from system memory and switches the draft off by its own rule in that case.
- llama.cpp setting: `--moe-cache-fit` chose all experts on the processor (`-cmoe`), a cache of 7,270 MiB on the card (45 % of the experts), load mode none, 16 threads, batch 8,192.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-22` (2 runs × 2 programs).

### R-A4000-23

Writing after 1K · RTX A4000 (16 GB) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length and its expert cache (`--moe-cache-fit`). Same model files.
- Prompt: 1080 tokens, a different one per run (sha256 run 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, run 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 42.1 / 42.2 (mean 42.1); llama.cpp 35.2 / 39.2 (mean 37.2); factor 1.13×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 0/0, llama.cpp 24/30.
- Time (CET, the whole run of each program over all four cells): Delta 04:02:33–04:04:12, llama.cpp 04:04:26–04:05:54.
- Disturbances: none on the cards; both programs through the card queue, one after the other, no other queue run at the same time. Windows Defender used up to about 3 logical processors of the machine during the runs (the queue judged both runs valid).
- Draft: Delta wrote without draft in this run (0 proposed). The model does not fit on the card; Delta kept 3,829 of 10,240 experts (37 %) on the card at 1.7 GB/s from system memory and switches the draft off by its own rule in that case.
- llama.cpp setting: `--moe-cache-fit` chose all experts on the processor (`-cmoe`), a cache of 7,270 MiB on the card (45 % of the experts), load mode none, 16 threads, batch 8,192.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-23` (2 runs × 2 programs).

### R-A4000-24

Writing after 8K · RTX A4000 (16 GB) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length and its expert cache (`--moe-cache-fit`). Same model files.
- Prompt: 8038 tokens, a different one per run (sha256 run 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, run 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 37.3 / 39.2 (mean 38.3); llama.cpp 38.1 / 43.3 (mean 40.7); factor 0.94×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 0/0, llama.cpp 25/30.
- Time (CET, the whole run of each program over all four cells): Delta 04:02:33–04:04:12, llama.cpp 04:04:26–04:05:54.
- Disturbances: none on the cards; both programs through the card queue, one after the other, no other queue run at the same time. Windows Defender used up to about 3 logical processors of the machine during the runs (the queue judged both runs valid).
- Draft: Delta wrote without draft in this run (0 proposed). The model does not fit on the card; Delta kept 3,829 of 10,240 experts (37 %) on the card at 1.7 GB/s from system memory and switches the draft off by its own rule in that case.
- llama.cpp setting: `--moe-cache-fit` chose all experts on the processor (`-cmoe`), a cache of 7,270 MiB on the card (45 % of the experts), load mode none, 16 threads, batch 8,192.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-24` (2 runs × 2 programs).

## Earlier runs on the RTX A4000 (llama.cpp without expert cache; no longer in the table)

Measured at 00:07 with the Delta server of 29 Dec 2026. Replaced in the table by R-A4000-21 to R-A4000-24 (llama.cpp with its expert cache). The llama.cpp writing values of R-A4000-11 and R-A4000-12 are the comparison with llama.cpp without the cache (README, footnote ⁴); the Delta values are the reference for the control runs below.

### R-A4000-09

Prefill 2K · RTX A4000 (16 GB) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 2036/2035 tokens, a different one per run (sha256 run 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, run 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 465 / 506 (mean 485); llama.cpp 204 / 208 (mean 206); factor 2.35×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 0/0, llama.cpp 26/30.
- Time (CET, the whole run of each program over all four cells): Delta 00:07:44–00:10:01, llama.cpp 00:10:01–00:13:59.
- Disturbances: the Delta run overlapped with both programs' runs on the RTX 5090 in the same machine (same processors 16 to 31); the llama.cpp run ran alone.
- Draft: Delta wrote without draft in this run (0 proposed). The model does not fit on the card; Delta kept 3,829 of 10,240 experts (37 %) on the card at 3.1 GB/s from system memory and switches the draft off by its own rule in that case.
- llama.cpp setting: with `-ngl auto` it kept part of the experts on the processor, without its expert cache (`--moe-cache-mib`, off unless set). For reading the prompt that is not its fastest setting on this card; these runs are therefore no longer in the table.
- In the table: no.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-09` (2 runs × 2 programs).

### R-A4000-10

Prefill 16K · RTX A4000 (16 GB) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 16041/16038 tokens, a different one per run (sha256 run 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, run 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 1,254 / 1,547 (mean 1,401); llama.cpp 295 / 295 (mean 295); factor 4.75×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 0/0, llama.cpp 24/33.
- Time (CET, the whole run of each program over all four cells): Delta 00:07:44–00:10:01, llama.cpp 00:10:01–00:13:59.
- Disturbances: the Delta run overlapped with both programs' runs on the RTX 5090 in the same machine (same processors 16 to 31); the llama.cpp run ran alone.
- Draft: Delta wrote without draft in this run (0 proposed). The model does not fit on the card; Delta kept 3,829 of 10,240 experts (37 %) on the card at 3.1 GB/s from system memory and switches the draft off by its own rule in that case.
- llama.cpp setting: with `-ngl auto` it kept part of the experts on the processor, without its expert cache (`--moe-cache-mib`, off unless set). For reading the prompt that is not its fastest setting on this card; these runs are therefore no longer in the table.
- In the table: no.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-10` (2 runs × 2 programs).

### R-A4000-11

Writing after 1K · RTX A4000 (16 GB) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 1080 tokens, a different one per run (sha256 run 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, run 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 42.1 / 41.6 (mean 41.9); llama.cpp 67.4 / 58.1 (mean 62.8); factor 0.67×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 0/0, llama.cpp 24/33.
- Time (CET, the whole run of each program over all four cells): Delta 00:07:44–00:10:01, llama.cpp 00:10:01–00:13:59.
- Disturbances: the Delta run overlapped with both programs' runs on the RTX 5090 in the same machine (same processors 16 to 31); the llama.cpp run ran alone.
- Draft: Delta wrote without draft in this run (0 proposed). The model does not fit on the card; Delta kept 3,829 of 10,240 experts (37 %) on the card at 3.1 GB/s from system memory and switches the draft off by its own rule in that case.
- llama.cpp setting: with `-ngl auto` it kept part of the experts on the processor, without its expert cache (`--moe-cache-mib`, off unless set). For reading the prompt that is not its fastest setting on this card; these runs are therefore no longer in the table.
- In the table: no; its llama.cpp values are in the row «Writing after 1K, llama.cpp without expert cache».
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-11` (2 runs × 2 programs).

### R-A4000-12

Writing after 8K · RTX A4000 (16 GB) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 29 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 8038 tokens, a different one per run (sha256 run 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, run 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 37.3 / 39.2 (mean 38.3); llama.cpp 65.3 / 49.9 (mean 57.6); factor 0.66×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 0/0, llama.cpp 24/33.
- Time (CET, the whole run of each program over all four cells): Delta 00:07:44–00:10:01, llama.cpp 00:10:01–00:13:59.
- Disturbances: the Delta run overlapped with both programs' runs on the RTX 5090 in the same machine (same processors 16 to 31); the llama.cpp run ran alone.
- Draft: Delta wrote without draft in this run (0 proposed). The model does not fit on the card; Delta kept 3,829 of 10,240 experts (37 %) on the card at 3.1 GB/s from system memory and switches the draft off by its own rule in that case.
- llama.cpp setting: with `-ngl auto` it kept part of the experts on the processor, without its expert cache (`--moe-cache-mib`, off unless set). For reading the prompt that is not its fastest setting on this card; these runs are therefore no longer in the table.
- In the table: no; its llama.cpp values are in the row «Writing after 8K, llama.cpp without expert cache».
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-12` (2 runs × 2 programs).

## Control runs on the RTX A4000 (Delta only)

On the RTX A4000 Delta switched its draft off by its own rule (table, footnote ³). These runs check that rule: R-A4000-13 to R-A4000-16 with the draft forced on, R-A4000-17 to R-A4000-20 a repeat of the automatic setting with Delta alone on the machine. Same build, model files, prompts and sampling as R-A4000-09 to R-A4000-12; the answers of all three Delta runs were the same, character for character.

### R-A4000-13

Prefill 2K · RTX A4000 (16 GB) · 30 Dec 2026 · draft forced on

- Delta-HydraGen: same build as R-A4000-09 to R-A4000-12 (Delta server of 29 Dec 2026), default settings plus `--mtp-weichen aus` (the draft stays on although the model does not fit on the card).
- Prompts: the same as in R-A4000-09, not cached (cached tokens: 0).
- Values (tok/s, prefill): 411 / 458 (mean 434); Delta with the automatic setting of the same build (R-A4000-09): 485; ratio 0.89×.
- Answers: output tokens 18/18; status 200 and natural stop 2/2; function correct 2/2. Draft accepted/proposed: 22/24.
- Time (CET, the whole run over all four cells): 00:16:14–00:18:57.
- Disturbances: none on the cards; nothing else ran on the RTX 5090 apart from the display.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-13` (2 runs).

### R-A4000-14

Prefill 16K · RTX A4000 (16 GB) · 30 Dec 2026 · draft forced on

- Delta-HydraGen: same build as R-A4000-09 to R-A4000-12 (Delta server of 29 Dec 2026), default settings plus `--mtp-weichen aus` (the draft stays on although the model does not fit on the card).
- Prompts: the same as in R-A4000-10, not cached (cached tokens: 0).
- Values (tok/s, prefill): 979 / 1,183 (mean 1,081); Delta with the automatic setting of the same build (R-A4000-10): 1,401; ratio 0.77×.
- Answers: output tokens 18/18; status 200 and natural stop 2/2; function correct 2/2. Draft accepted/proposed: 19/32.
- Time (CET, the whole run over all four cells): 00:16:14–00:18:57.
- Disturbances: none on the cards; nothing else ran on the RTX 5090 apart from the display.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-14` (2 runs).

### R-A4000-15

Writing after 1K · RTX A4000 (16 GB) · 30 Dec 2026 · draft forced on

- Delta-HydraGen: same build as R-A4000-09 to R-A4000-12 (Delta server of 29 Dec 2026), default settings plus `--mtp-weichen aus` (the draft stays on although the model does not fit on the card).
- Prompts: the same as in R-A4000-11, not cached (cached tokens: 0).
- Values (tok/s, writing): 37.5 / 40.5 (mean 39.0); Delta with the automatic setting of the same build (R-A4000-11): 41.9; ratio 0.93×.
- Answers: output tokens 18/18; status 200 and natural stop 2/2; function correct 2/2. Draft accepted/proposed: 22/24.
- Time (CET, the whole run over all four cells): 00:16:14–00:18:57.
- Disturbances: none on the cards; nothing else ran on the RTX 5090 apart from the display.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-15` (2 runs).

### R-A4000-16

Writing after 8K · RTX A4000 (16 GB) · 30 Dec 2026 · draft forced on

- Delta-HydraGen: same build as R-A4000-09 to R-A4000-12 (Delta server of 29 Dec 2026), default settings plus `--mtp-weichen aus` (the draft stays on although the model does not fit on the card).
- Prompts: the same as in R-A4000-12, not cached (cached tokens: 0).
- Values (tok/s, writing): 22.6 / 27.6 (mean 25.1); Delta with the automatic setting of the same build (R-A4000-12): 38.3; ratio 0.66×.
- Answers: output tokens 18/18; status 200 and natural stop 2/2; function correct 2/2. Draft accepted/proposed: 19/30.
- Time (CET, the whole run over all four cells): 00:16:14–00:18:57.
- Disturbances: none on the cards; nothing else ran on the RTX 5090 apart from the display.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-16` (2 runs).

### R-A4000-17

Prefill 2K · RTX A4000 (16 GB) · 30 Dec 2026 · repeat alone, automatic setting

- Delta-HydraGen: same build and command line as R-A4000-09 to R-A4000-12 (automatic setting: draft off on this card).
- Prompts: the same as in R-A4000-09, not cached (cached tokens: 0).
- Values (tok/s, prefill): 330 / 503 (mean 417); Delta with the automatic setting of the same build (R-A4000-09): 485; ratio 0.86×.
- Answers: output tokens 18/18; status 200 and natural stop 2/2; function correct 2/2. Draft accepted/proposed: 0/0.
- Time (CET, the whole run over all four cells): 00:22:22–00:24:08 (the first attempt at 00:18:57 was invalid because of other load on the measuring processors and was repeated automatically).
- Disturbances: none on the cards; nothing else ran on the RTX 5090 apart from the display.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-17` (2 runs).

### R-A4000-18

Prefill 16K · RTX A4000 (16 GB) · 30 Dec 2026 · repeat alone, automatic setting

- Delta-HydraGen: same build and command line as R-A4000-09 to R-A4000-12 (automatic setting: draft off on this card).
- Prompts: the same as in R-A4000-10, not cached (cached tokens: 0).
- Values (tok/s, prefill): 1,449 / 1,580 (mean 1,514); Delta with the automatic setting of the same build (R-A4000-10): 1,401; ratio 1.08×.
- Answers: output tokens 18/18; status 200 and natural stop 2/2; function correct 2/2. Draft accepted/proposed: 0/0.
- Time (CET, the whole run over all four cells): 00:22:22–00:24:08 (the first attempt at 00:18:57 was invalid because of other load on the measuring processors and was repeated automatically).
- Disturbances: none on the cards; nothing else ran on the RTX 5090 apart from the display.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-18` (2 runs).

### R-A4000-19

Writing after 1K · RTX A4000 (16 GB) · 30 Dec 2026 · repeat alone, automatic setting

- Delta-HydraGen: same build and command line as R-A4000-09 to R-A4000-12 (automatic setting: draft off on this card).
- Prompts: the same as in R-A4000-11, not cached (cached tokens: 0).
- Values (tok/s, writing): 29.9 / 37.3 (mean 33.6); Delta with the automatic setting of the same build (R-A4000-11): 41.9; ratio 0.80×.
- Answers: output tokens 18/18; status 200 and natural stop 2/2; function correct 2/2. Draft accepted/proposed: 0/0.
- Time (CET, the whole run over all four cells): 00:22:22–00:24:08 (the first attempt at 00:18:57 was invalid because of other load on the measuring processors and was repeated automatically).
- Disturbances: none on the cards; nothing else ran on the RTX 5090 apart from the display.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-19` (2 runs).

### R-A4000-20

Writing after 8K · RTX A4000 (16 GB) · 30 Dec 2026 · repeat alone, automatic setting

- Delta-HydraGen: same build and command line as R-A4000-09 to R-A4000-12 (automatic setting: draft off on this card).
- Prompts: the same as in R-A4000-12, not cached (cached tokens: 0).
- Values (tok/s, writing): 30.8 / 34.4 (mean 32.6); Delta with the automatic setting of the same build (R-A4000-12): 38.3; ratio 0.85×.
- Answers: output tokens 18/18; status 200 and natural stop 2/2; function correct 2/2. Draft accepted/proposed: 0/0.
- Time (CET, the whole run over all four cells): 00:22:22–00:24:08 (the first attempt at 00:18:57 was invalid because of other load on the measuring processors and was repeated automatically).
- Disturbances: none on the cards; nothing else ran on the RTX 5090 apart from the display.
- Raw data: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), rows with `run` = `R-A4000-20` (2 runs).

## Runs on the RTX PRO 6000 (Delta server of 30 Dec 2026)

### R-PRO6000-01

Prefill 2K · RTX PRO 6000 · 30 Dec 2026 · normal run

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 2036/2035 tokens, a different one per run (sha256 run 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, run 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 17,628 / 16,626 (mean 17,127); llama.cpp 8,283 / 8,935 (mean 8,609); factor 1.99×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 21/29, llama.cpp 26/30.
- Time (CET, the whole run of each program over all four cells): Delta 03:22:00–03:22:12, llama.cpp 03:22:12–03:22:24.
- Disturbances: none known; before the runs both cards of the machine were idle (no compute processes). Delta and llama.cpp ran one after the other on the first card.
- In the table: yes.
- Raw data: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), rows with `run` = `R-PRO6000-01` (2 runs × 2 programs).

### R-PRO6000-02

Prefill 16K · RTX PRO 6000 · 30 Dec 2026 · normal run

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 16041/16038 tokens, a different one per run (sha256 run 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, run 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 18,753 / 18,249 (mean 18,501); llama.cpp 10,185 / 10,269 (mean 10,227); factor 1.81×.
- Answers: output tokens Delta 18/13, llama.cpp 13/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 16/27, llama.cpp 20/30.
- Time (CET, the whole run of each program over all four cells): Delta 03:22:00–03:22:12, llama.cpp 03:22:12–03:22:24.
- Disturbances: none known; before the runs both cards of the machine were idle (no compute processes). Delta and llama.cpp ran one after the other on the first card.
- In the table: yes.
- Raw data: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), rows with `run` = `R-PRO6000-02` (2 runs × 2 programs).

### R-PRO6000-03

Writing after 1K · RTX PRO 6000 · 30 Dec 2026 · normal run

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 1080 tokens, a different one per run (sha256 run 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, run 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 613.7 / 253.8 (mean 433.8); llama.cpp 366.7 / 316.5 (mean 341.6); factor 1.27×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 22/25, llama.cpp 24/33.
- Time (CET, the whole run of each program over all four cells): Delta 03:22:00–03:22:12, llama.cpp 03:22:12–03:22:24.
- Disturbances: none known; before the runs both cards of the machine were idle (no compute processes). Delta and llama.cpp ran one after the other on the first card.
- In the table: no (see footnote ⁵ in [README.md](README.md)).
- Raw data: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), rows with `run` = `R-PRO6000-03` (2 runs × 2 programs).

### R-PRO6000-04

Writing after 8K · RTX PRO 6000 · 30 Dec 2026 · normal run

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 8038 tokens, a different one per run (sha256 run 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, run 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 227.7 / 430.8 (mean 329.2); llama.cpp 365.3 / 366.0 (mean 365.7); factor 0.90×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 19/32, llama.cpp 26/30.
- Time (CET, the whole run of each program over all four cells): Delta 03:22:00–03:22:12, llama.cpp 03:22:12–03:22:24.
- Disturbances: none known; before the runs both cards of the machine were idle (no compute processes). Delta and llama.cpp ran one after the other on the first card.
- In the table: no (see footnote ⁵ in [README.md](README.md)).
- Raw data: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), rows with `run` = `R-PRO6000-04` (2 runs × 2 programs).

### R-PRO6000-05

Prefill 2K · RTX PRO 6000 · 30 Dec 2026 · control run, 60 s rest after start

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 2036/2035 tokens, a different one per run (sha256 run 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, run 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 17,697 / 15,025 (mean 16,361); llama.cpp 8,630 / 8,868 (mean 8,749); factor 1.87×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 21/29, llama.cpp 26/30.
- Time (CET, the whole run of each program over all four cells): Delta 03:23:37–03:25:07, llama.cpp 03:25:07–03:26:19.
- Disturbances: none known; before the runs both cards of the machine were idle (no compute processes). Delta and llama.cpp ran one after the other on the first card.
- Procedure: as in the normal run, but both programs waited 60 s after the server was ready before the first request.
- In the table: no (see footnote ⁵ in [README.md](README.md)).
- Raw data: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), rows with `run` = `R-PRO6000-05` (2 runs × 2 programs).

### R-PRO6000-06

Prefill 16K · RTX PRO 6000 · 30 Dec 2026 · control run, 60 s rest after start

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 16041/16038 tokens, a different one per run (sha256 run 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, run 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 18,290 / 18,157 (mean 18,224); llama.cpp 10,279 / 10,316 (mean 10,298); factor 1.77×.
- Answers: output tokens Delta 18/13, llama.cpp 13/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 16/27, llama.cpp 20/30.
- Time (CET, the whole run of each program over all four cells): Delta 03:23:37–03:25:07, llama.cpp 03:25:07–03:26:19.
- Disturbances: none known; before the runs both cards of the machine were idle (no compute processes). Delta and llama.cpp ran one after the other on the first card.
- Procedure: as in the normal run, but both programs waited 60 s after the server was ready before the first request.
- In the table: no (see footnote ⁵ in [README.md](README.md)).
- Raw data: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), rows with `run` = `R-PRO6000-06` (2 runs × 2 programs).

### R-PRO6000-07

Writing after 1K · RTX PRO 6000 · 30 Dec 2026 · control run, 60 s rest after start

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 1080 tokens, a different one per run (sha256 run 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, run 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 621.4 / 540.5 (mean 581.0); llama.cpp 368.5 / 317.0 (mean 342.8); factor 1.69×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 22/25, llama.cpp 24/33.
- Time (CET, the whole run of each program over all four cells): Delta 03:23:37–03:25:07, llama.cpp 03:25:07–03:26:19.
- Disturbances: none known; before the runs both cards of the machine were idle (no compute processes). Delta and llama.cpp ran one after the other on the first card.
- Procedure: as in the normal run, but both programs waited 60 s after the server was ready before the first request.
- In the table: yes.
- Raw data: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), rows with `run` = `R-PRO6000-07` (2 runs × 2 programs).

### R-PRO6000-08

Writing after 8K · RTX PRO 6000 · 30 Dec 2026 · control run, 60 s rest after start

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length. Same model files.
- Prompt: 8038 tokens, a different one per run (sha256 run 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, run 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 374.8 / 476.1 (mean 425.4); llama.cpp 360.1 / 366.9 (mean 363.5); factor 1.17×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 19/32, llama.cpp 26/30.
- Time (CET, the whole run of each program over all four cells): Delta 03:23:37–03:25:07, llama.cpp 03:25:07–03:26:19.
- Disturbances: none known; before the runs both cards of the machine were idle (no compute processes). Delta and llama.cpp ran one after the other on the first card.
- Procedure: as in the normal run, but both programs waited 60 s after the server was ready before the first request.
- In the table: yes.
- Raw data: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), rows with `run` = `R-PRO6000-08` (2 runs × 2 programs).

## Runs on the RTX 4070 Ti (Delta server of 30 Dec 2026)

### R-4070TI-13

Prefill 2K · RTX 4070 Ti (12 GB) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length and its expert cache (`--moe-cache-fit`). Same model files.
- Prompt: 2036/2035 tokens, a different one per run (sha256 run 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, run 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 2,053 / 2,191 (mean 2,122); llama.cpp 1,682 / 1,704 (mean 1,693); factor 1.25×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 0/0, llama.cpp 26/30.
- Time (CET, the whole run of each program over all four cells): Delta 03:59:31–04:00:09, llama.cpp 04:00:09–04:00:52.
- Disturbances: none known; before the runs the card had 9 MiB in use and no compute processes, load average 0.00; the two programs ran one after the other.
- Draft: Delta wrote without draft in this run (0 proposed): with the draft heads (937 MiB), 89 MiB were missing in its memory plan at a context of 32,768 tokens. The experts were held in system memory with a cache of 2,750 of 10,240 on the card, PCIe 25.8 GB/s.
- llama.cpp setting: `--moe-cache-fit` chose all experts on the processor (`-cmoe`), a cache of 3,729 MiB on the card (28 % of the experts), load mode none, 12 threads, batch 8,192.
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-13` (2 runs × 2 programs).

### R-4070TI-14

Prefill 16K · RTX 4070 Ti (12 GB) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length and its expert cache (`--moe-cache-fit`). Same model files.
- Prompt: 16041/16038 tokens, a different one per run (sha256 run 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, run 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, prefill): Delta 3,770 / 3,952 (mean 3,861); llama.cpp 3,406 / 3,412 (mean 3,409); factor 1.13×.
- Answers: output tokens Delta 18/18, llama.cpp 13/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 0/0, llama.cpp 19/30.
- Time (CET, the whole run of each program over all four cells): Delta 03:59:31–04:00:09, llama.cpp 04:00:09–04:00:52.
- Disturbances: none known; before the runs the card had 9 MiB in use and no compute processes, load average 0.00; the two programs ran one after the other.
- Draft: Delta wrote without draft in this run (0 proposed): with the draft heads (937 MiB), 89 MiB were missing in its memory plan at a context of 32,768 tokens. The experts were held in system memory with a cache of 2,750 of 10,240 on the card, PCIe 25.8 GB/s.
- llama.cpp setting: `--moe-cache-fit` chose all experts on the processor (`-cmoe`), a cache of 3,729 MiB on the card (28 % of the experts), load mode none, 12 threads, batch 8,192.
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-14` (2 runs × 2 programs).

### R-4070TI-15

Writing after 1K · RTX 4070 Ti (12 GB) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length and its expert cache (`--moe-cache-fit`). Same model files.
- Prompt: 1080 tokens, a different one per run (sha256 run 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, run 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 84.9 / 83.4 (mean 84.2); llama.cpp 79.4 / 71.9 (mean 75.6); factor 1.11×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 0/0, llama.cpp 24/33.
- Time (CET, the whole run of each program over all four cells): Delta 03:59:31–04:00:09, llama.cpp 04:00:09–04:00:52.
- Disturbances: none known; before the runs the card had 9 MiB in use and no compute processes, load average 0.00; the two programs ran one after the other.
- Draft: Delta wrote without draft in this run (0 proposed): with the draft heads (937 MiB), 89 MiB were missing in its memory plan at a context of 32,768 tokens. The experts were held in system memory with a cache of 2,750 of 10,240 on the card, PCIe 25.8 GB/s.
- llama.cpp setting: `--moe-cache-fit` chose all experts on the processor (`-cmoe`), a cache of 3,729 MiB on the card (28 % of the experts), load mode none, 12 threads, batch 8,192.
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-15` (2 runs × 2 programs).

### R-4070TI-16

Writing after 8K · RTX 4070 Ti (12 GB) · 30 Dec 2026

- Delta-HydraGen: development build of 0.1.0-beta.13 (Delta server of 30 Dec 2026), default settings with the MTP draft. llama.cpp `3e9bf4a` with the MTP draft at its default draft length and its expert cache (`--moe-cache-fit`). Same model files.
- Prompt: 8038 tokens, a different one per run (sha256 run 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, run 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), not cached (cached tokens: Delta 0, llama.cpp 0); seed 42, temperature 0.7, top_p 0.8, at most 256 tokens, thinking off.
- Values (tok/s, writing): Delta 80.9 / 81.1 (mean 81.0); llama.cpp 84.4 / 83.7 (mean 84.0); factor 0.96×.
- Answers: output tokens Delta 18/18, llama.cpp 18/18; status 200 and natural stop 2/2 and 2/2; function correct 2/2 and 2/2. Draft accepted/proposed: Delta 0/0, llama.cpp 26/30.
- Time (CET, the whole run of each program over all four cells): Delta 03:59:31–04:00:09, llama.cpp 04:00:09–04:00:52.
- Disturbances: none known; before the runs the card had 9 MiB in use and no compute processes, load average 0.00; the two programs ran one after the other.
- Draft: Delta wrote without draft in this run (0 proposed): with the draft heads (937 MiB), 89 MiB were missing in its memory plan at a context of 32,768 tokens. The experts were held in system memory with a cache of 2,750 of 10,240 on the card, PCIe 25.8 GB/s.
- llama.cpp setting: `--moe-cache-fit` chose all experts on the processor (`-cmoe`), a cache of 3,729 MiB on the card (28 % of the experts), load mode none, 12 threads, batch 8,192.
- Raw data: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), rows with `run` = `R-4070TI-16` (2 runs × 2 programs).

## Measured again with llama.cpp's best setting (30 Dec 2026)

These runs belong to the section "Measured again with llama.cpp's best setting" in [README.md](README.md) and to table 1.13
in BENCHMARKS. Per run and program a fresh server, 20 s rest after start (RTX 5090), two unscored warm-up requests, then the
scored requests. One chat (`-np 1`), context 32768, no prompt cache (`--no-cache-prompt`, `cache_prompt: false`), seed 42,
temperature 0.7, top_p 0.8. Only requests with status 200, 0 cached tokens, a prompt length within range and at least 256
answer tokens when writing count as valid; all scored requests were valid.

**Command lines** (without paths, host and port):

- Delta-HydraGen, NVIDIA: `delta-hydragen-server serve --model … -np 1 --entwurf-mtp mtp-Qwen4-35B-A3B-Q8_0.gguf -c 32768` (Glimmer with the DFlash-2 draft Q8_0)
- Delta-HydraGen, Intel Arc Pro B70: `delta-hydragen-server-xe serve -m … --kerne … -np 1 -c 32768`, without a draft
- llama.cpp: `llama-server -m … -np 1 -ngl auto --spec-type draft-mtp --spec-draft-model … --spec-draft-ngl auto --spec-draft-n-max 3|5|7 --no-cache-prompt -c 32768`, on the RTX 5090 also `-ub 512|1024|2048`, on the B70 also `--ctx-checkpoints 0` and also without a draft

### R-5090-17

Qwen4-35B-A3B UD-Q4_K_XL with MTP Q8_0 · RTX 5090, power limit 600 W · 30 Dec 2026, 10:43–10:57 CET

- Delta-HydraGen server 9ba83ccee (K/V int8, default); llama.cpp `3e9bf4a` (K/V f16, default) in four settings: draft 3 with `-ub 512` and `-ub 2048`, draft 5 and 7 with `-ub 2048`.
- Per program and setting 8 code and 8 prose tasks, each with about 2K and 16K prompt tokens, 2 passes = 64 requests; answers up to 384 tokens (2K) or 32 tokens (16K).
- Machine: Windows PC, AMD Ryzen 9 9950X3D2, Windows 11, display on the same card, no other run on the machine. Before the runs other programs (Explorer, Defender) put 23–30 % load on logical processors 16–31.
- Raw data: [qwen4-glimmer-rtx-5090-600w.csv](qwen4-glimmer-rtx-5090-600w.csv), rows with `model` = `qwen4`.

### R-5090-18

Muse Glimmer 1.5 30B UD-Q4_K_XL with DFlash-2 Q8_0 · RTX 5090, power limit 600 W · 30 Dec 2026, 11:11–11:44 CET

- As R-5090-17, K/V f16 on both sides, `reasoning_effort: low`, fixed date in the template. llama.cpp in five settings: draft 3 with `-ub 512`, `1024` and `2048`, draft 5 and 7 with `-ub 2048`.
- Glimmer thinks briefly before answering on both sides; the tok/s include the thinking part. All 2K answers end at the 384-token limit.
- A first pass with 2K prompts that were too long is not scored.
- Raw data: [qwen4-glimmer-rtx-5090-600w.csv](qwen4-glimmer-rtx-5090-600w.csv), rows with `model` = `glimmer`.

### R-GB10-05

Qwen4-35B-A3B UD-Q4_K_XL with MTP Q8_0, writing only · NVIDIA DGX Spark (ASUS Ascent GX10) · 30 Dec 2026, 10:35–10:49 CET

- Delta-HydraGen server 9ba83ccee; llama.cpp `3e9bf4a` with draft length 3, 5 and 7. Ubuntu 24.04, driver 580.196.07, no settable power limit.
- 4 code and 4 prose tasks with about 2K prompt tokens, 2 passes, answers of 512 tokens.
- Delta-HydraGen ran last, on the warmest machine (start at 60 °C, llama.cpp at 45 °C).
- Raw data: [qwen4-gb10-writing.csv](qwen4-gb10-writing.csv).

### R-B70-01

Qwen4-35B-A3B UD-IQ3_XXS · Intel Arc Pro B70, power limit 312 W · 30 Dec 2026, 10:44–11:17 CET

- Delta-HydraGen Xe server 5a89e4e3f, without a draft (there is none for Qwen4 on the B70 yet), K/V int8. llama.cpp `3e9bf4a` with SYCL (oneAPI 2026.2) and Vulkan (Mesa 26.2.4), each with draft length 3, 5, 7 and without a draft, K/V f16.
- Machine: Linux PC, AMD Threadripper PRO 9965WX, Ubuntu 26.04.1, xe driver.
- 4 code and 4 prose tasks, 2 passes, each with about 2K (answer 512 tokens) and 16K prompt tokens; one run per setting. For llama.cpp, prefill 16K is measured with draft length 3 only.
- A SYCL run during which another test briefly ran on the same card is not scored and was repeated alone.
- IAIS does not read GGUF files and is therefore not measured.
- Raw data: [qwen4-intel-b70.csv](qwen4-intel-b70.csv).

### R-B70-02

Qwen4-35B-A3B UD-IQ3_XXS with DFlash-2 Q8_0, writing after 2K only · Intel Arc Pro B70, power limit 312 W · 30 Dec 2026, 13:34–13:35 CET

- Delta-HydraGen Xe server 5a89e4e3f as in R-B70-01, plus only `--entwurf dflash` (DFlash-2 Q8_0, verify width 4 as the server default), K/V int8. DFlash is on by default for Qwen4 on the B70 (app and server, from 0.1.0-beta.13).
- Reference: llama.cpp `3e9bf4a` with SYCL and MTP draft length 3 from R-B70-01 (fastest arm), not measured again. DFlash in llama.cpp was not measured.
- The same 4 code and 4 prose tasks, 2 passes, answers of 512 tokens, 16 of 16 valid, nothing from the cache. One run.
- Result: code 188.7 tok/s (per request 172.0 to 207.8), prose 136.7 (121.0 to 157.1); 51 % (code) and 31 % (prose) of the proposed tokens accepted.
- Raw data: [qwen4-intel-b70.csv](qwen4-intel-b70.csv), run `delta_dflash`.

### R-PRO6000-09

Qwen4-35B-A3B UD-Q4_K_XL with MTP Q8_0, prefill only · RTX PRO 6000, power limit 400 W (factory setting 600 W) · 30 Dec 2026, 13:16–13:21 CET

- Delta-HydraGen: 0.1.0-beta.13 package for Linux x86_64 (922ec491f), defaults (K/V int8). llama.cpp `3e9bf4a` with `-ub` 512, 1024 and 2048 (K/V f16); `-ub 2048` was fastest in every cell.
- Machine: Linux PC, AMD Threadripper PRO 9965WX, Ubuntu 26.04.1; the second card in the machine stayed idle.
- 8 code and 8 prose tasks (the same texts as R-5090-17), each with about 2K and 16K prompt tokens, 2 passes; answers of 32 tokens, not scored.
- Delta-HydraGen ran first, on the cooler card (at most 58 °C, llama.cpp 69–73 °C).
- Raw data: [qwen4-prefill-pro6000-gb10.csv](qwen4-prefill-pro6000-gb10.csv), rows with the RTX PRO 6000.

### R-GB10-06

Qwen4-35B-A3B UD-Q4_K_XL with MTP Q8_0, prefill only · NVIDIA DGX Spark (ASUS Ascent GX10) · 30 Dec 2026, 13:18–13:39 CET

- Delta-HydraGen: 0.1.0-beta.13 package for Linux ARM (22879dde9), defaults (K/V int8). The CUDA server is the same in 22879dde9, 922ec491f and 9ba83ccee. llama.cpp `3e9bf4a` with `-ub` 512, 1024 and 2048 (K/V f16); `-ub 2048` was fastest in every cell.
- Texts and procedure as R-PRO6000-09. Delta-HydraGen ran first.
- Disturbances: before the start and at times during the runs there was foreign processor load (source not found), strongest during the `-ub 1024` arm. One Delta-HydraGen value (16K code, one text, pass 1) stalled for 27 s; the median is unaffected.
- Raw data: [qwen4-prefill-pro6000-gb10.csv](qwen4-prefill-pro6000-gb10.csv), rows with the NVIDIA DGX Spark.
