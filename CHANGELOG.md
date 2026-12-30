# Changelog

[Deutsch](CHANGELOG.de.md)

All notable changes to Delta-HydraGen, newest first. Dates are release dates.

### 0.1.0-beta.13 (2026-12-30)

Pre-release with a new server (included, version under “About Delta HydraGen”).

**New**

- **Another computer as your AI server (sharing on the home network):** on the computer that should do the computing,
  turn on “Share this PC as an AI server” under Settings → Models → “Sharing on the home network”. It then appears on your
  PC under “Servers on the home network”; “Connect to …” asks there once for permission. The computers find each other
  (mDNS), the connection is encrypted (TLS 1.3, one certificate per device), and only allowed devices get answers. The app
  opens the firewall only for itself and only on the home network, and closes it again when sharing is turned off.
- **Intel Arc Pro B70 (Linux):** the app detects the card and starts Delta-HydraGen directly on it. Qwen4-35B-A3B
  UD-IQ3_XXS writes with the DFlash draft by default and understands images (about 1 s per image).
- **NVIDIA DGX Spark (Linux on ARM):** its own app as `.deb` and AppImage for aarch64, e.g. for the ASUS Ascent GX10.
- **Use a Delta server on another computer:** under Settings → Models → “Server” you choose “On this computer” or
  “Remote server” with its address. “Test connection” shows the version, the model and what the server can do (or why it
  cannot be reached). In remote mode the app never starts a server on this computer and never falls back to it without
  asking; starting models is only possible locally, downloading and deleting stay available. The status bar shows
  “Remote” and the values of the remote server; on an NVIDIA DGX Spark, which has no separate graphics memory, it shows the
  name of the card.
- **Profiles:** save, load and delete your settings as profiles. A profile now also keeps where the app computes (this
  computer or a remote server with its address), the model, the context, “Chats on the SSD” and the memory for earlier
  answers. The active profile is shown in the status bar, with “changed” if your settings differ from it; loading a
  profile switches to its server or starts its model.
- **FP4 variant:** if a folder with NVIDIA's FP4 files of a model lies next to the GGUF file (for example
  `nvidia-FP4-Local` for Qwen4-35B-A3B), the model line and the profiles offer “FP4” as an explicit choice. GGUF stays the
  default, and the app never switches by itself. The FP4 variant writes more slowly than GGUF on large cards; details
  under [Known](RELEASE_NOTES_0.1.0-beta.13.md#known).
- **Chats on the SSD, on by default:** the server keeps the state of your chats on the SSD, so that a chat continues
  quickly after a restart. The app now manages this through the server: “Delete saved states” deletes all of them;
  deleting a chat, moving it to another project or changing a project's instructions or knowledge deletes its state in
  the background. Switching it off applies from the next start and deletes nothing.
- **One chat by default, with the full context:** the app now starts every model with one chat instead of two. If you
  want more chats at once, set it yourself.
- **Repetition guard:** if the model keeps repeating itself, in the answer or in its thinking, the app stops the answer
  there and keeps it without the repetition.
- **Without an NVIDIA driver or an NVIDIA card:** models that run on the included llama.cpp now start on the processor.
  Models for Delta's own server stay locked. The app names the reason in each case.

**Fixed**

- **Many large images no longer lock a chat:** every message sends all images of the chat again, and the server accepts
  at most 32 MiB per request. Until now a chat could be locked after about two times eight large photos, even for plain
  text. Now the oldest images are left out first, then those from the project knowledge; the newest eight are always
  sent.

**Server (included)**

- **Chats on the SSD take less space:** a saved state now refers to the state it continues and only adds its own pages;
  branches share their common beginning. In addition, a state is saved every 4,096 tokens. A chat restored from such a chain computes
  bit for bit as from a whole state. Deleting single chats and shutting down quickly and safely are new.
- **Gemma 4 E2B and E4B on RTX 30 and RTX A-series cards:** two small speed-ups with the same results bit for bit; in our
  measurements on an RTX A4000 each of them made writing 1 to 2.5 % faster.
- **Muse Glimmer 1.5 30B with images:** until now Delta ran this model with text only. The server now computes the model's
  image part itself, on the card or streamed from system memory; images are on by default. Checked on an RTX A4000 and an
  RTX 5090.
- **FP4 for Qwen4-35B-A3B:** the server can take the routed experts from NVIDIA's FP4 files (`--experten-nvfp4`); this is
  the FP4 variant of the app. Further FP4 parts are only available as server switches for testing and are off by default.

**Speed**

- **Measured against llama.cpp `3e9bf4a` at its best setting (30 Dec 2026):** Qwen4-35B-A3B, the same files for both
  programs, one chat, code and prose separately; for llama.cpp each cell counts its fastest draft length (3, 5 or 7) and on
  NVIDIA the faster `-ub` (512 or 2048). RTX 5090 (600 W): prefill 2K 1.85× (code) and 1.89× (prose), prefill 16K 1.70×,
  writing 1.59× (code) and 1.65× (prose). RTX PRO 6000 (400 W): prefill 1.28× to 1.49×. NVIDIA DGX Spark: prefill 1.44× to
  1.58×, writing 1.29× and 1.34×. Intel Arc Pro B70 (UD-IQ3_XXS, against
  llama.cpp with SYCL): prefill 2.71× to 2.74×, writing with DFlash draft 1.39× (code) and 1.58× (prose).
  DFlash is on by default there; without a draft Delta-HydraGen writes code at 0.85× and prose at 1.33×. Muse Glimmer 1.5 30B on the RTX 5090:
  prefill 1.02× to 1.13×, llama.cpp is ahead when writing (0.88× and 0.90×). An earlier short comparison on the RTX 4070 Ti and
  the RTX A4000 ran llama.cpp with `-ub 512`; it is shown without factors in the benchmark
  table until it is measured again with the best setting. All values and conditions: [Benchmarks in the README](README.md#benchmarks)
  and [benchmark table](benchmarks/v0.1.0-beta.13/README.md).

**Known**

- **Intel Arc Pro B70:** Gemma 4 E2B and E4B do not run there yet; Gemma 4 31B only fits up to about 22,500 tokens of context.
- **Sharing on the home network:** IPv4 only. If sharing was still on when uninstalling, the firewall rule for
  Delta-HydraGen stays.
- **FP4 variant:** on the RTX 5090 it writes at 0.44× the speed of the GGUF and reads the prompt at 0.79× to 0.85×; on
  an RTX PRO 6000 it writes at 0.44× and on the NVIDIA DGX Spark at 0.74×. On the RTX A4000 (16 GB) it wrote faster (1.28×),
  because more of its smaller experts fit on the card. Its answers differ from those of the GGUF. Measured on 29 Dec 2026
  with a development build.
- **Qwen4-35B-A3B on cards where it does not fit, such as the RTX A4000:** Delta writes without draft there and is then
  slower than llama.cpp with draft (see Speed).
- **Muse Glimmer 1.5 30B:** if llama.cpp takes over the model instead of Delta, it runs without images.
- **Deleting a model** can leave its saved chat states on disk; delete them with “Delete saved states” in the settings.
- **Windows:** uninstalling leaves a small, harmless registry entry with the old installation folder and can leave
  downloaded cuBLAS files behind. They contain no chat data.
- All known limitations: [Known limitations](KNOWN_LIMITATIONS.md).

### 0.1.0-beta.12 (2026-12-24)

Pre-release with a new server (included, version under “About Delta HydraGen”).

**New**

- **Muse Glimmer 1.5 30B runs on Delta:** the model is now in the model list, and Delta's own server computes it.
  - **Files:** UD-Q4_K_XL for cards with 24 GB or more. For cards with 16 GB there are two smaller files, see the next
    item. All are from unsloth, Apache-2.0.
  - **Writes faster with the drafter:** Delta predicts several tokens and the model checks each of them. This is fastest
    with the DFlash-2 drafter, an extra file of 1.9 GB. For UD-Q4_K_XL you download it with one click in the model's line.
    If the file or the room on the card is missing, Delta uses a simpler method without an extra file (n-gram) and writes
    more slowly.
  - **Text only:** the model cannot understand images in Delta-HydraGen yet; the app shows “Without images”. If you
    switch “Thinking” off, it uses its lowest thinking level; thinking cannot be switched off completely.
  - **If it does not work with Delta:** on Windows, the model then starts with the included llama.cpp; the app says so.
  - **Speed against llama.cpp:**
    - RTX 5090 (UD-Q4_K_XL, with display): Delta reads prompts 1.02–1.04× as fast. We will measure writing and the whole
      answer again: llama.cpp ran only with at most 7 tokens per suggestion, and shorter suggestions may be faster.
    - RTX A4000 with 16 GB (UD-IQ3_XXS, without display): Muse Glimmer now runs here on Delta's own server. We will
      measure how fast that is against llama.cpp at its best setting and add it to the benchmark table.
    - Measured with one chat, without randomness (temperature 0) and with 256 tokens per answer, averaged over eight
      texts. Both programs had the same model file and the DFlash-2 drafter; llama.cpp was b13050.
    - All disciplines, the conditions of each run and the raw data: [section
      1.10](BENCHMARKS.md#110-muse-glimmer-15-30b--rtx-5090-and-rtx-a4000) and [benchmark
      table](benchmarks/v0.1.0-beta.12/README.md).
- **Muse Glimmer 1.5 30B on cards with 16 GB:** there are two files to choose from.
  - **UD-IQ3_XXS (13.1 GB), recommended:** the DFlash-2 drafter fits on the card next to this file if almost nothing
    else uses graphics memory. With the drafter, the model writes much faster. If a display is connected to the card,
    this space is missing and the model writes more slowly (calculated, not measured; more under [Known](RELEASE_NOTES_0.1.0-beta.12.md#known)). The
    app downloads the drafter together with the model (1.9 GB); you can deselect it.
  - **UD-Q3_K_XL (14.1 GB):** this file is more accurate, but on 16 GB it always runs without the drafter.
  - **A start that suits the card:** if the drafter only fits with a single chat, Delta starts UD-IQ3_XXS with one
    chat and a context of 32,768 tokens. The model line says so before the start. If you set the number of chats, the
    context or drafting yourself, your choice applies.
  - **Further questions in the same chat start quickly:** Delta keeps the state of up to eight chats in system memory,
    if enough of it is free, and only reads what is new when you ask the next question. On our RTX A4000 with
    UD-IQ3_XXS and the drafter, the first character appears after about 0.4 seconds in chats with about 5500 to
    7000 tokens. If Delta had to read the whole chat again, it would take 7 to 9 seconds there, and more in longer
    chats.
- **Write faster using earlier answers:** Delta suggests matching passages from earlier answers to the model. This
  helps mainly when answers are similar, for example when you repeat or vary a task; otherwise you will hardly notice
  it.
  - **Good to know:** for this, Delta keeps earlier answers and the end of your questions in RAM until the model is
    unloaded or you quit the app completely. Closing the window is not enough if Delta keeps running in the
    notification area. When you delete a chat, this memory is cleared, for all chats. Nothing is written to disk for
    this.
  - In the app it is on by default. You can turn it off in the settings under “Models”. If you start the server
    without the app, it is off.
- **Draft shown:** when a model drafts with n-gram or DFlash-2, its line shows the kind of draft and how much of it the
  model accepts. The metrics of an answer name the drafter as well.
- **New MTP head for Qwen4-35B-A3B:** on 7 December 2026 Qwen replaced the part of the model that predicts several tokens at
  once. Delta checks whether your files still contain the old head and then recommends “Download new head”. The new head is
  stored as a separate file next to the model, checked, and used from the next start; the model file stays unchanged. If an
  old head is already there as a separate file, Delta asks first and deletes it only after the new one has been downloaded
  and checked. New downloads already contain the new head.
- **Deleting a model also removes its extra files:** a downloaded MTP head or drafter that belongs only to this model is
  deleted with it. The confirmation lists these files with their size.
- **“Start with llama.cpp” where Delta does not fit:** if a model does not fit on the card with Delta's server but
  llama.cpp can start it, the app now offers this on Windows and names the context. If it fits with Delta and a smaller
  context, that option comes first. Before, “Start” stayed locked.
- **Note when the graphics card is in use:** if other programs use a lot of graphics memory, the first start and the
  model list now say so next to the recommendation. If a model gets less context because of this, its line says so.
  Once the card is free again, the line of a running model says if a new start would get much more context.
- **Light mode with softer colours:** the light mode has tinted surfaces instead of plain white, and coloured text is darker
  and easier to read (contrast of at least 4.5:1). A fresh start still opens in dark mode.

**Fixed**

- **Switching “Thinking” off with long chat templates:** for models with a chat template longer than 4096 bytes, this
  had no effect. The template is now read in full.
- **Memory shown in the model list:** the “… GiB of … GiB” line now uses the same context as the start.
- **Tight graphics memory:** if a model starts with a smaller context, its line says so and names the context it really runs
  with.
- **Context of a running model:** the line names the context the model is running with. If you have changed the settings
  since, it also says what a new start would get.
- **A context of 32,768 tokens set by you:** the settings now check it like any other value. Before, they could show a
  different context than the start.
- **Context set too large:** if the context you set does not fit on the card, Delta now shortens the context first and
  then checks whether two chats at a time are possible. Before, one chat was dropped right away, or the line said
  “Doesn't fit” although the model starts.
- **Same verdict before and after the download:** a model could be shown as “Fits” before the download and “Fits,
  tight” afterwards, only because the start uses more context. In this case it now stays “Fits”.
- **Rounded memory figures:** messages such as “needs at least 14.1 GiB, 14.1 are free” no longer appear. If both
  numbers would round to the same value, two decimal places are shown.
- **More accurate memory estimate for models on llama.cpp:** the line and the start use the same calculation. If a model does
  not fit entirely on the card, the line says that llama.cpp still starts it, with how much context, and that it then runs
  much slower.
- **Smaller file suggested:** the suggestion “smaller file on small cards” now works for every model that has one, not only
  for the first.
- **Model list:** rows marked “Not supported yet” or “Cannot start” no longer show suitability tags.
- **“Check a local model”:** when the app cannot name a speed (“–”), it now says why here as well.
- **Unknown image part next to a model file:** if the included llama.cpp cannot load an `mmproj` file, the model now starts
  without images and shows “Without images”.
- **Folders with many model files:** every file now gets the server's verdict (“Optimized” or “Not optimized”). Before, the
  check could take too long, and the app then judged by the file name only.
- **llama.cpp and long runs of letters:** with some models a message with about 200 letters without a space (for example
  Thai, Chinese without punctuation, DNA sequences, Base64) or with several thousand line breaks was rejected (“Failed
  to process regex”), and the chat could not be continued. On Windows, this is fixed.

**Other**

- **Benchmarks corrected:** the details are at the top of the [benchmarks](BENCHMARKS.md).
  - **RTX 4070 Ti, withdrawn:** all comparisons with llama.cpp on this card under Linux no longer apply. Both programs
    could use only a small part of the processors there, and llama.cpp ran without its expert cache. This cache keeps
    frequently used parts of the model on the card; in llama.cpp it is off by default. The stated lead was therefore far
    too large. We measured four of these comparisons again with all processors and with the expert cache, all with
    Qwen4-35B-A3B ([table 1.2](BENCHMARKS.md#12-qwen4-35b-a3b-ud-q4_k_xl--rtx-4070-ti-12-gb-linux)). With UD-Q3_K_XL on
    8 GB, both are level for reading and for prose, and llama.cpp is ahead for code. With UD-Q3_K_XL on 12 GB, Delta
    reads prompts faster and writes faster, narrowly for code (1.09×), more clearly for prose (1.28×). On 10 GB, and
    with UD-Q4_K_XL on 12 GB, Delta reads prompts faster, both are level for prose, and llama.cpp is ahead for code, on
    10 GB only slightly. With a draft (MTP), we measured llama.cpp with 1, 2, 3, 4, 5 and 7 tokens per suggestion; its
    fastest setting counts.
  - **RTX A4000, withdrawn:** the comparisons with llama.cpp in table 1.7 (Gemma 4 26B-A4B with experts in system
    memory) no longer apply either. llama.cpp ran there without its expert cache and without a draft. Delta's own values
    with one chat stay; we are measuring the comparison again.
  - **RTX 5090, withdrawn:** table 1.3 (Qwen3.8-27B) and three single comparisons with llama.cpp no longer apply either:
    32 agents 1.8×, warm load 2.1× and the uncensored build by dealignai 1.5–1.6×. As far as known, both programs had
    only 4 or 12 logical processors there. For warm load (2.51×), the value of 18 Dec 2026 in table 1.1 applies; we are
    measuring the rest again.
  - **Qwen4-35B-A3B in table 1.1:** we measured writing with one agent again, with llama.cpp also at 2 instead of only 3
    tokens per suggestion: 1.91× instead of 1.94×. The two rows with a 64K prompt (2.15× and 1.71×) are struck through
    until we have measured them again. With the server of 0.1.0-beta.12, we also measured the finished answer after a
    16K prompt (1.87× instead of 1.94×) and 8 agents (1.78× instead of 1.81×) again. For 8 agents, as before, only the
    time in which all of them write at once counts. Over the whole time, from sending to the last answer, it was 1.64×.
    In a further run with other texts it was, over the whole time, 1.45× with 8 and 1.40× with 16 agents. For 16 agents,
    the table therefore shows 1.40× instead of 1.80× as a preliminary value. We have not measured 32 agents (1.78×)
    again; that row is struck through.
  - **Comparisons for writing, withdrawn:** in tables 1.4, 1.5 and 1.9 (Gemma 4), the comparisons with llama.cpp for
    writing and for the finished answer no longer apply; in tables 1.6 (the app's default model) and 1.8 (Gemma 4
    26B-A4B on two cards), those for writing. In 1.6, 1.8 and 1.9 (E4B and E2B), llama.cpp ran without speculative
    decoding for writing, while Delta used it (MTP), so this is not a like-for-like comparison. Tables 1.6 and 1.8 did
    not say so, or not clearly, and table 1.6 called it llama.cpp's “best setting”, which is not proven. In 1.4 and 1.5,
    llama.cpp suggested at most 3 tokens at once with a draft. It may be faster with longer drafts: in a first
    measurement on an RTX PRO 6000, it wrote the 31B faster with 7 tokens per suggestion than with 3. We will measure
    all of them again.
  - **Accuracy of Qwen4-35B-A3B:** our statement was too general. For the distance to the original model, there is no
    measurable difference from llama.cpp with the four files tested (128 texts of 512 tokens each). For the most likely
    next token, Delta agrees with the original slightly less often than llama.cpp with one of these files, and slightly
    more often with another.
  - **Accuracy of Gemma 4 31B:** table 1.4 showed values from the first 16 of 128 texts (distance to the original 0.1367
    vs. 0.1762, same first word 94.58 vs. 93.28%). With all 128 texts, Delta and llama.cpp are level: 0.125 vs. 0.126,
    and 93.7% each.
  - **Accuracy of Gemma 4 26B-A4B:** until now, Delta was ahead in table 1.5 (distance to the original 0.3376 vs.
    0.3591, same first word 85.705 vs. 85.214%). These values came from a development build of 12 Dec 2026. Measured
    again with a build of 0.1.0-beta.12, one slot and 128 texts, no difference is proven: 0.355 vs. 0.359 and 85.0 vs.
    85.2%.
  - **One more value of Gemma 4:** for the 31B, cold load is level instead of 1.11× faster, because the ranges of the
    runs overlap (table 1.4).
  - **32 agents:** in the measurement of [table 1.1](BENCHMARKS.md#11-qwen4-35b-a3b-ud-q4_k_xl--rtx-5090-windows),
    Delta ran without draft (a footnote said with draft).
  - **Gemma 4, older speed values:** these values were measured with the faster path of earlier versions and do not
    apply to 0.1.0-beta.12: 26B-A4B with several chats in tables 1.5 and 1.7.

**Server (included)**

- **Muse Glimmer 1.5 on its own path:** the server computes the model itself by default. Its answers are therefore not
  character for character those of llama.cpp. How accurate Delta is with this model compared with llama.cpp is something
  we are still checking with the finished package.
- **Gemma 4 12B and 26B-A4B with one slot (one request at a time):** one calculation step takes less time.
- **Gemma 4 with temperature:** the server picks the next token faster. This also applies to normal chat in the app.
- **Gemma 4 26B-A4B with several slots, different path:** until now, Delta used a faster path there, that is, when the
  server can accept several requests at once. In our measurement for code, it was on average about 7% further from the
  unrounded calculation per text than llama.cpp (b13050) with the same file; for prose there is no proven difference
  (RTX 5090, 8 chats, 128 texts each; llama.cpp read the texts in one go). On the other path it was about 4% for code;
  this difference is not proven. Compared with the other path, the faster one is probably slightly less accurate for
  code, but this is not proven. It is now off by default. Answers can therefore differ from 0.1.0-beta.11, even while
  only one chat is running. With several chats at once, Delta may be slower here than in 0.1.0-beta.11. With one slot,
  the compute path does not change. The app starts the file from its model list with one slot.
- **Gemma 4 E2B, E4B, 12B and 31B with a draft or several slots, that is, when the server can accept several requests at
  once:** even without randomness, the same question can get different words than with one slot and no draft, even while
  only one chat is running. Delta uses a faster path there that rounds slightly differently. This was already the case
  in 0.1.0-beta.11. Measured on 31B, there is no proven difference in accuracy between the two paths at 512 tokens. For
  code with 31B, however, a disadvantage of the faster path cannot be ruled out. For 31B at 8K tokens (16 texts each,
  last 512 tokens scored), no difference between the two paths is proven: code +1.1% on average (95% range −13.1 to
  +17.5%), prose −1.2% on average (95% range −11.3 to +10.1%). Plus means that the faster path is further from the
  unrounded calculation. For 12B, our measurements are not conclusive yet: on an RTX A4000, the faster path was on
  average about 8% further from the unrounded calculation per text than the other path for prose; this did not show for
  code or on an RTX 5090 (128 texts each). On an RTX A4000, in one of 16 difficult test texts 12B on the faster path
  wrote “momoin” instead of “moin”; the other path did not. The same error can occur in 0.1.0-beta.11. In these texts,
  both paths and llama.cpp (b13050) wrote wrong words. Clear errors overall, which includes endless repetitions,
  appeared in 12 of the 16 texts on the faster path, in 10 on the other path and in 9 with llama.cpp. We counted them
  while reading, mostly without knowing which program had written the text. This does not prove that the faster path is
  worse overall for 12B. New: before the first chat, the server finishes measuring how many tokens to suggest at once,
  and often picks different numbers than before. The wording can therefore also differ from 0.1.0-beta.11.
- **Qwen4-35B-A3B on the RTX 5090 when other programs use a lot of graphics memory:** with one chat, the server now
  usually suggests a context of at least 32,768 tokens. Before, it could be as low as 4096. In return, part of the
  model is kept in system memory and it writes somewhat more slowly.
- **Memory need measured instead of estimated:** at start, the server measures how much extra graphics memory a model
  needs, remembers the value for each model and uses it the next time.
- **Suggested context with tight graphics memory:** the server sometimes rejected a context it had suggested itself
  because a few MiB were missing. The suggestion now leaves a little room free, so it can be slightly smaller than
  before.
- **Qwen3.8-27B (UD-Q4_K_XL) with a draft:** the same question can get a different text than in 0.1.0-beta.11, even
  without randomness. In our check on an RTX 5090, this was the case in all seven test cases. The compute path is not
  the reason: with the same measured values, 0.1.0-beta.11 wrote exactly the same as 0.1.0-beta.12. The server now
  finishes measuring how many tokens it suggests at once before the first chat, and often chooses other amounts than
  before. With this model the wording depends on that, because Delta checks several suggested tokens on a path that
  rounds slightly differently. For this reason, 0.1.0-beta.11 already did not always write the same text for the same
  question. Reading the differing answers, we found no garbled words. We have not measured whether they are better or
  worse.
- **Qwen4-35B-A3B, Qwen3.6-35B-A3B and Qwen3.6-27B:** in our checks on an RTX 5090, all three answer as in 0.1.0-beta.11
  with one chat (same questions, without randomness; Qwen3.6-27B with n-gram drafting).
- **Server package:** version 0.1.0-beta.12, commit a93799c9. It runs on RTX 30, RTX 40 and RTX 50 and on the
  professional cards of these generations (compute capability 8.6, 8.9 and 12.0). The app includes the server, so you do
  not need to download the package separately. Both archives are about 126 MB; the Windows one is about 294 MB unpacked.
  sha256:
  - Windows: `5e691fd6bc0c867574551b9f88fd1c1384ad52b159c54d2f2da1116b34b52b86`
  - Linux: `136f00fa71571ee8a86b2fe5ac5e6476fff8dc283de4ee6f0830437bd088e5f5`

**Known**

**Muse Glimmer 1.5 30B**

- **Text only:** neither Delta's server nor the included llama.cpp can load the image part.
- **Thinking limit:** the “Thinking limit (tokens)” in Settings does not work for this model yet, neither with Delta nor
  with llama.cpp, even though the app says it does. The model can therefore think for longer than the limit you set. In
  our runs it stopped on its own and then gave a complete answer. After very long thinking, however, the answer may be
  cut off or missing. If it takes too long, stop the answer or switch “Thinking” off; the model then uses its lowest
  reasoning effort.
- **Tools:** tools and web search are not approved yet for this model and are therefore off in the chat. In Expert
  mode, it works with “Try tools anyway”.
- **Cards with 12 GB or less:** Delta does not start the model itself there, and the app does not suggest it on these
  cards. If you downloaded the smaller file UD-IQ2_M yourself, it starts with the included llama.cpp on Windows. It does
  not fit entirely on a 12 GB card: part of it is kept in system memory, and the model writes much more slowly.
- **Cards with 16 GB and a connected display:** there is no room for the DFlash-2 drafter next to the model. The model
  starts without it and therefore writes more slowly. This is calculated: we have not measured it with a display
  connected to a 16 GB card. The same applies if other programs use the card as well.
- **Drafter on cards with 16 GB without a display:** DFlash-2 was only measured on an RTX A4000 on Windows, without a
  display and with almost no other programs using the card. According to our calculation, for now it usually does not
  fit on RTX 40 and RTX 50 cards with 16 GB even without a display, and on Linux it does not fit on any 16 GB card.
  You do not need to change any settings. If your model starts without it, you can turn off “Include the drafter” when
  downloading and save 1.9 GB.
- **Before the first start on 16 GB:** the app then only says that the model is faster if the drafter fits on the
  card. Whether it is really running is shown in the model line after the start.
- **Further questions with little system memory:** on 16 GB cards, the quick start needs about 9 GB of free system
  memory when the model starts, up to about 10.5 GB with a very long context, and correspondingly more for several
  chats. With less, the model still runs, but it reads the whole chat again for every further question. In a chat with
  about 5500 tokens, the first character on our RTX A4000 then came after almost 7 seconds instead of 0.4 seconds;
  longer chats take longer. This version does not show a note about it. Close other programs and restart the model.
- **Short pause while writing:** with long prompts on 16 GB cards, an answer pauses once for about 0.2 seconds after about
  128 tokens (measured with 5500 to 8400 tokens) while Delta saves the state of the chat. Shorter
  answers, including the thinking part, do not pause as long as only one chat is running.
- **Long prompts:** the model sometimes copies the long text instead of solving the task. We saw the same with llama.cpp. It
  helps to state the task before and after the long text.
- **Same question, slightly different answer:** the wording can change slightly even without randomness, for example
  because the start of the chat had already been read or because Delta checks several tokens at once. On RTX 40 cards
  this also applies when several chats run at the same time.

**Other models and system**

- **Qwen4-35B-A3B on the RTX 5090 with many programs open:** with the suggested context, part of the model can move to system
  memory. It then writes more slowly.
- **First start of a model with a draft:** it takes longer than in 0.1.0-beta.11 because the server first measures how
  many tokens to suggest at once. By default, a draft is on when Delta runs on a graphics card, even without a separate
  draft file. For Gemma 4 12B on an RTX A4000 it was about 17 instead of 5.5 seconds. This happens once per model,
  graphics card, driver and setting.
- **Tight graphics memory at the start:** if other programs take up noticeably more memory during the start, the
  server can reject the suggested context and name a smaller one. The app then restarts once.
- **Updating from 0.1.0-beta.10 or older:** if “Update now” stops with an error, choose “Check now” under Settings →
  General → Updates or restart the app, then choose “Update now” again. From 0.1.0-beta.11 on, this is no longer
  needed.
- **Gemma 4 26B-A4B on slowly connected cards:** with several chats at once llama.cpp is faster after a short prompt.
  After a long prompt we have not measured it with this version yet.
- **Gemma 4 computes with rounded inputs:** for these models, Delta rounds the intermediate values to 8 bits before the
  large calculation steps, as it already did in 0.1.0-beta.10 (12B, 26B-A4B and 31B) and in 0.1.0-beta.11 (also E2B and
  E4B). In some places there can therefore be a different word than the model writes without this rounding. Turning the
  draft off or using only one chat does not help. Compared with llama.cpp (b13050) and the same file, there is no proven
  difference in accuracy for 12B and 31B (RTX 5090, code and prose, 64 texts of 512 tokens each). For 31B at 8K tokens
  (16 texts each, last 512 tokens scored), no difference from llama.cpp is proven: code −4.6% on average (95% range
  −23.5 to +19.0%), prose +0.4% on average (95% range −11.6 to +14.1%). Plus means that Delta is further from the
  unrounded calculation. We have not compared 12B on texts this long. The distance (KL) says how strongly a model is
  affected: how far the probabilities for the next token are on average from the unrounded calculation of the same file;
  0 means equal. Measured on an RTX 5090 with 128 texts each of code and prose, 512 tokens long (E2B: 64 each).
  - **E2B:** hardly affected. Distance (KL): code 0.0027, prose 0.0041
  - **E4B:** hardly affected. Distance (KL): code 0.0015, prose 0.0018
  - **12B:** affected. Distance (KL): code 0.117, prose 0.180
  - **26B-A4B:** affected. Distance (KL): code 0.478, prose 0.674 (measured with 8 chats; on the same texts llama.cpp
    gets 0.469 and 0.647, no proven difference)
  - **31B:** affected. Distance (KL): code 0.121, prose 0.148
- **Gemma 4 with an image on cards with little graphics memory:** the first word comes slightly later than with
  llama.cpp. With E4B and E2B on an RTX A4000 and 0.1.0-beta.11, it came 0.93–0.96× as fast after a large image (section
  1.9 of the benchmarks).
- **Speed of Gemma 4 26B-A4B with several chats:** it may be slower than in 0.1.0-beta.11; we have not measured it yet.
- **Linux, no llama.cpp included:** in 0.1.0-beta.12, the app includes llama.cpp only on Windows. On Linux, only models
  that Delta's own server can compute will start.
- **Linux:** license keys and tokens need a keyring (Secret Service, for example `gnome-keyring`).
- **Second graphics card:** experimental and off by default; with two cards only checked on Windows.

### 0.1.0-beta.11 (2026-12-20)

Pre-release with a new server (included, version under “About Delta HydraGen”).

**New**

- **Gemma 4 E4B and E2B on Delta:** the two small Gemma 4 models are now in the model list and run on Delta's own
  server, with images on by default. Against llama.cpp on an RTX A4000 with one chat (Delta by default with MTP
  draft, llama.cpp without): writing at least 1.13× as fast, finished answer at least 1.19×, prefill 1.03–1.17×; the first
  word after a large image comes slightly later (0.93–0.96×). Measurements in [section 1.9](BENCHMARKS.md#19-gemma-4-e4b-and-e2b-against-llamacpp--rtx-a4000).
- **Second graphics card (experimental, off by default, Windows):** with several chats at once the second card now also
  helps when the first card has a bit more room (its own limit for wide rounds); for a single chat the limit stays as
  before.
- **Experts on the CPU:** Delta now uses one thread per core instead of all threads by default.
- **Images prepared faster:** preparing an image on the processor is faster, with the same result.
- **Signed installer building blocks:** the NSIS plugins and the language selection of the Windows installer are now
  signed as well.

**Fixed**

- **Updating across two versions:** if you are two versions behind (for example 0.1.0-beta.9), the update is now
  offered directly.
- **“of which image part” for Gemma 4:** now shows the room the image part needs on the card (Gemma 4 12B: 0.3 instead
  of 0.8 GiB); what “images off” saves is shown separately.
- **Context shown for Gemma 4 12B and 31B:** the value shown before the start now counts the draft (MTP) like the
  server; before, it often showed a smaller context without draft.
- **Linux:** the server part (server package, `.deb`, AppImage) now also contains the license text (EULA 1.0) instead
  of a placeholder.
- **usage:** the number of written tokens is now correct (inserted tokens were missing before).

**Server (included)**

- Gemma 4 E2B and E4B compute on Delta instead of llama.cpp (text and images); their answers are therefore no longer
  bit for bit those of llama.cpp, but equally good in the checks. All other text paths compute bit for bit as in
  0.1.0-beta.10.

**Known**

- Linux needs a keyring (Secret Service, for example `gnome-keyring`) to store license keys and tokens.
- Second graphics card: experimental and off by default; with two cards only checked on Windows.
- Gemma 4 26B-A4B on slowly connected cards: with several chats at once llama.cpp is faster after a short prompt.
- With Gemma 4 and an image on cards with little graphics memory the first word comes slightly later than with
  llama.cpp; the whole answer is as fast or faster. With E4B and E2B on an RTX A4000 the first word after a
  large image comes at 0.93–0.96× the speed; writing afterwards is faster (section 1.9).

### 0.1.0-beta.10 (2026-12-20)

Pre-release with a new server (included, version under “About Delta HydraGen”).

**New**

- **Gemma 4 on Delta:** all Gemma 4 models (12B, 26B-A4B and 31B) now run on Delta's own server in the app instead of
  llama.cpp. Gemma 4 now also understands images in Delta (12B, 26B-A4B, 31B). Measured values for 31B and 26B-A4B: [Benchmarks](BENCHMARKS.md), sections 1.4 and 1.5.
- **Experts in system memory computed on the CPU (Gemma 4 26B-A4B):** when not all experts fit on the card,
  Delta now computes the experts in system memory on the processor instead of copying them to the card for every
  token. It switches on by default when the connection to the graphics card is slower than 5 GB/s (for example
  PCIe 3.0 x4); otherwise copying stays. Same answers as before. Measured on an RTX A4000 (PCIe 3.0 x4), one chat,
  Delta with MTP draft, llama.cpp without draft:
  - with 16 GiB 1.24–1.35× faster than before <s>and 1.06–1.46× as fast as llama.cpp</s>;
  - limited to 10 GB 4.4–5.1× faster than before (36.8 instead of 7.2 tok/s after a 1K prompt) <s>and up to 1.19× as fast
    as llama.cpp</s>;
  - <s>with 16 GiB and four chats at once after a short prompt llama.cpp is ahead (0.62×); we are working on it.</s>

  **Withdrawn on 23 Dec 2026:** the comparisons with llama.cpp in this item. llama.cpp ran here without expert cache and
  without a draft. The comparison is withdrawn and will be measured again.

  Details in [Benchmarks](BENCHMARKS.md#17-gemma-4-26b-a4b-with-experts-in-system-memory--rtx-a4000). On an RTX 5090
  (PCIe 5.0 x16) copying is faster, so there it stays off.
- **Second graphics card (experimental, off by default, Windows):** Gemma 4 26B-A4B can place experts on
  a second card; switch it on under Settings → Models → Server with “Use a second graphics card (experimental)”. This
  helps when the first card has very little room; otherwise Delta stays with one card. Answers stay the same. Not tested with two cards on
  Linux yet. Measured on Windows (RTX 5090 + RTX A4000, 1 chat, Delta with MTP draft, llama.cpp without draft): 1.41× as fast as
  llama.cpp on the same two cards after a 1K prompt (132.4 against 93.6 tok/s) and 1.14× after 8K (103.1 against
  90.7); against one card alone no proven gain yet. Details and conditions in
  [Benchmarks](BENCHMARKS.md#18-gemma-4-26b-a4b-on-two-graphics-cards--rtx-5090--rtx-a4000).
- **Signed Windows programs:** app, installers, uninstaller, server and the
  included llama.cpp are signed with a code signing certificate.
- **Version in the status bar:** the version is shown on the right of the status bar; a click opens Settings → General
  → Updates.
- **License text in the app:** the license (EULA, version 1.0 of 19 Dec 2026) is now included in the app and the
  installers: on the license page of the installers, under “About Delta HydraGen” → “License” and as the file `LICENSE`. Notices on third-party
  software are included as `THIRD_PARTY_NOTICES`.

**Fixed**

- **“Graphics memory tight” only for a real shortage:** the warning now only appears when the context had to be
  shortened. That the server reserves the card's memory for itself is normal; fewer parallel chats or a draft that
  is not loaded are shown as a neutral note.
- **License:** badge and text show the valid business license, for example “Business – Micro” instead of “Private”.
  The “Customer” field shows the e-mail address when no name is on file.
- **Server version:** “Previous version: none” now says when there will be one.
- **Check for Gemma 4 26B-A4B on a very tight card:** the check sometimes promised slightly more expert slots than
  the server set up; now never more than the server. Answers unchanged.
- **Linux:** when no keyring (Secret Service) is available, the app no longer fails silently. Settings without secrets
  are saved; for license key and tokens it shows what to install (for example `sudo apt install gnome-keyring`) and a
  “Try again” button. Secrets are never written to a file.

**Server**

- **Check and start agree:** with very tight graphics memory the server starts without the draft (MTP); the check now
  says so correctly beforehand. For Gemma 4 31B the context recommendation matches the actual start.
- **Faster with long prompts:** the finished answer after a 16,000-token prompt arrives about 3 % sooner on the RTX 5090 (Qwen4-35B-A3B with vision part, NVFP4 experts, 16K prompt).
- **Gemma 4 26B-A4B on slowly connected cards:** no longer switches to llama.cpp; it stays on Delta, with the CPU
  path where the connection is slower than 5 GB/s. On cards with 16 GB the recommended context is therefore larger.
- Answers unchanged.

### 0.1.0-beta.9 (2026-12-19)

Pre-release with a new server (included, version under “About Delta HydraGen”).

**New**

- Web search and “Read page” are much quieter: you can allow a website once with “Allow ‹website› in this chat”, even
  after the chat has read files. Addresses from search results and from pages already read no longer need a
  confirmation. Addresses the model puts together itself are not fetched.
- More reliable search: identical searches come from the cache for 15 minutes, each provider gets a minimum gap, and
  when a provider hits its limit the same search goes to the next one in line. The settings show the order and whether a
  provider is currently throttling; your own key (for example Brave or Tavily) makes search more reliable.
- Language: on first start the app uses your system language if it is one of the ten languages, otherwise English. You
  can change it in the settings as before.
- Updates: the app checks for updates at startup and then every hour (can be switched off as before).

**Fixed**

- Faster llama.cpp fallback: when a model runs on llama.cpp, the app now puts more experts on cards with little graphics
  memory (the embedding table of some Qwen4 files no longer counts). This writes noticeably faster than before.
- Starting next to other programs on the card: if the server refuses the requested context, the app restarts once with
  the context the server suggests and tells you.
- “Read page” no longer gives up on large PDFs after 10 seconds; it uses the time of the tool.
- After a missing page (404) the model no longer guesses other addresses on the same website; after three failed
  attempts in one answer it stops.
- Searches per answer are limited (two per step, four per answer) so no provider runs into its limit.

**Server**

- Starting next to other programs on the card: with memory already in use, the server now places the experts the same
  way the check does and starts where it used to refuse from about 10 GB of foreign load.
- With memory already in use, the check now calculates like the server and suggests a context that fits when the
  requested one is too large.
- Answers unchanged.

### 0.1.0-beta.8 (2026-12-18)

Pre-release with a new server (included, version under “About Delta HydraGen”).

**New**

- Delta-HydraGen knows what it is: the model knows the app, the model it is currently running on, your computer, its
  tools and your MCP servers, and tells you where to change what. It can be switched off in expert mode.
- Tools for almost all models: Qwen4-35B-A3B in the compact build (Q3), Qwen3.8-27B, Gemma 4 31B and 26B-A4B,
  Qwen3.6-35B-A3B as well as Qwen3.5-9B, -4B and -2B can now search the web and use the other tools. Only Qwen3.6-12B
  stays without tools.
- Save text as a file: the model creates .txt, .md, .csv and .json files, in a project in its outputs, without a
  project in your “Downloads” folder. The card offers “Open”, “Show in folder” and “Undo”.
- MCP servers from the chat: if you paste an “mcpServers” block into the chat, the app offers “Import as MCP servers”
  with the same preview as in the settings. If only closing brackets are missing, it adds them and says so.
- Fewer confirmations for MCP: plain queries of local servers run without confirmation. New: “Allow for this chat”
  and, per server, “Trust this server”. The confirmation says in plain words what will happen.
- Settings in tabs: General, Models, Tools, Projects & memory, Hardware & benchmark and Expert.
- Updates right in the settings: under “Updates”, “Install update” appears next to “Check now” as soon as an update
  is available, with “What's new” to expand.

**Fixed**

- Tools and web search are now active on first start on cards with 10 to 16 GB as well (in beta.7 only from
  24 GB).
- “Graphics memory tight” only appears when it really has an effect; the texts always say “graphics memory” or
  “system memory”.
- “Web” is disabled and says why when the running model gets no tools.
- First start: speed figures only after the whole measurement; the context before downloading is marked as an
  estimate.
- Model list: model names no longer wrap, the Qwen4 variant is listed with the Qwen4 files, “Running” only once the
  model is ready.
- The measurement line under an answer stays on one line, with the buttons next to it.
- An MCP server with a missing file in its arguments no longer restarts three times but reports the path.
- The sidebar ends above the status bar.
- Server: reports exactly what it had to cut because graphics memory was tight, and why (the basis of the warning in
  the app). Idle desktop memory no longer counts as used; with a heavily used desktop, large models write at full speed
  again. On 16 GB cards Qwen4 models write faster (RTX A4000, Qwen4-35B-A3B in the huihui-ai variant with the app's settings: 29 instead of 23 tokens/s).
- Known: the programs are not signed yet (SmartScreen notice on Windows).

### 0.1.0-beta.7 (2026-12-17)

Pre-release with a new server (included, version under “About Delta HydraGen”).

**New**

- Tools in chat (for now with Qwen4-35B-A3B, see “Known”): the model can search the web and read pages (including PDF), read and edit Word, Excel and
  PowerPoint files, analyse data, run Python in a protected sandbox, remember things (in general and per project),
  show HTML and diagrams in a preview, and connect MCP servers. Web search is on by default and can be switched off
  per chat. The app asks before any of your files is changed; console commands are off by default and ask for each
  command.
- New default model for graphics cards from 24 GB: Qwen4-35B-A3B in a variant without refusals (huihui-ai), fully on
  the graphics card and with images.
- Two slots by default where memory allows: two tasks at the same time, each with a large context. More slots can be
  chosen in the settings.
- More context with the same graphics memory: the context cache now needs only half the space.
- Queue messages: while an answer is running you can keep writing. Messages are answered in order and can be edited
  or deleted before that.
- Formulas in chat are shown as formulas.
- After downloading, the app prepares the model and shows the progress; the first start is faster afterwards.
- The first start shows speed and context per slot.
- Images are on by default when the model has an image part. If memory is not enough, the app says why and offers
  “Reduce slots”.

**Fixed**

- App and server are now only updated together.
- The speed display shows the real value over the whole answer; processing of the input is shown separately.
- Displayed and started context now match, including Gemma 4. A context you set yourself is limited to what fits
  safely on the graphics card.
- “Images on” is the same before and after downloading.
- Llama-family models on your computer start with llama.cpp instead of appearing as “Not supported yet”.
- Model list: one number for “needs at least” everywhere, clear information for unsupported files, “Download” even
  when the graphics card is busy at the moment.
- Linux, graphics cards with 10 GB: Qwen4 in the compact build (Q3) with MTP is as fast as in beta.5 again.

**Known**

- Tools and web search are only active at first start on graphics cards from 24 GB. On cards with 10 to 16 GB, choose
  Qwen4-35B-A3B (huihui-ai) in the model list to get them; it writes more slowly there. More models with tools follow
  with the next update.
- The programs are not signed yet (SmartScreen notice on Windows).

### 0.1.0-beta.6 (2026-12-16)

Pre-release with a new server (included, version under “About Delta HydraGen”).

**New**

- “This is your computer”: the recommendation and “Next” right at the top, plus a computer index from 0 to 100
  with the individual values; larger logo and labelled steps.
- Project folders: choose or create a folder (with Outputs, Artifacts, Notes). Files in it automatically belong to
  the project; files deleted in the folder disappear from the project; removing them in the app asks first.
- Context per model: suggestion and maximum matched to the model and the computer, up to 1 million tokens with
  Qwen4. A note shows where it gets slower; the context applies per conversation.
- Memory requirement also shown as a percentage of the graphics card.
- Better search and recommendations: files in the search are rated like the suggestions, one recommendation per
  model with the reason, accuracy (“compact”, “accurate” …) and generation in plain words, “with MTP” or “without
  MTP” visible, speed shown briefly with its source in the details.
- GGUF files of the same models from other providers (for example “uncensored” builds of Qwen4) run on Delta,
  including an MTP head from a separate file.
- llama.cpp as the fallback runs on the NVIDIA graphics card; the required part is downloaded when needed. If it is
  missing, the app says so clearly.

**Faster**

- The first request after starting no longer waits up to 4 seconds for the setup.
- Linux, graphics cards with 8 GB: Qwen4 in the compact build (Q3) up to 19% faster.

**Fixed**

- Qwen reads numbers in images, such as order numbers, correctly again; the thinking limit also works with Qwen3.5.
- Computer page: honest note when the graphics card was busy during the measurement; content centered on wide
  screens; scale labels no longer overlap; no internal names in the details.
- The same model shows the same numbers on every page; the recommendation no longer jumps after stopping.
- The diagnosis also finds models in subfolders.
- “with MTP” no longer appears when the graphics card's connection is too narrow for it.
- Arabic: number and unit appear in the right order.

**Known**

- The programs are not signed yet (SmartScreen notice on Windows).
- Linux, graphics cards with 10 GB: Qwen4 in the compact build (Q3) with MTP can be somewhat slower than in beta.5.
  A fix will follow in one of the next updates.

### 0.1.0-beta.5 (2026-12-15)

Pre-release for the first testers, with a new server (included, version under “About Delta HydraGen”). Handed out as a
test package, not yet through the update check; test builds from 13 December 2026 onwards carry the same number, this
is the latest state.

**New**

- More models: Gemma 4 31B and Qwen3.8-27B (about 24 GB of graphics memory or more), Gemma 4 26B-A4B (about 10 GB or
  more) and Qwen3.6-12B (without tools).
- Qwen4-35B-A3B also on graphics cards with 10 GB, in the compact build (Q3) with parts of the model in system
  memory.
- First start: the app measures the graphics card, PCIe, system memory and disk and suggests matching models without
  a search, with an estimated speed.
- llama.cpp as a fallback: models that Delta cannot run yet, or that do not fit right now, start with the included
  llama.cpp, slower and clearly marked.
- Images in the chat for models with a vision part.
- Thinking limit in the settings: the most tokens a model may think before it answers.
- Models: on Windows, downloads go to the `Modelle` folder in the installation folder, also on another drive. Models
  can be deleted completely (with a confirmation); uninstalling and updates never delete the `Modelle` folder.
- Updates: anonymous update check through our own update service (can be turned off in the settings).
- “Export diagnostics” (Settings → Help): a file for feedback, without keys, user or computer names.
- License: free for private use, education and non-profits; companies with an annual license. Nothing is locked.
- Ten languages: new are Russian and Arabic.

**Known**

- The programs are not signed yet (SmartScreen notice on Windows).

### 0.1.0-beta.4 (2026-12-13)

Pre-release for trying things out and the first version for testers. It combines the internal test builds of 8 to
10 December 2026 (0.1.0-beta.1 to beta.3), which is why it starts at beta.4.

- Desktop app for Windows 10 and 11 and Linux (x86_64, `.deb` and AppImage); the same interface also in the browser
  (`http://127.0.0.1:40090`). Keeps running in the tray when the window is closed.
- First start: check the driver (a clear message for each case), measure the computer, choose the intended use,
  suggest suitable models, with a recommendation based on free memory.
- Chat with projects, search and pinned chats; streamed answers with cancel; metrics per answer.
- Projects with their own page: inputs (text, images, PDF, Word, Excel and PowerPoint; for documents the model gets
  the extracted text), “always include” for every chat in the project, outputs and a folder per project.
- Documents also as attachments in the chat: token count before sending; if a document does not fit, “Send shortened”
  or “Put in project (stored only)”.
- Models: check GGUF files and folders on your computer, search and download from Hugging Face, shows whether a
  model fits on the graphics card, with an estimated speed.
- Hardware and quick benchmark; status bar with live values; statistics per request with history and CSV export.
- API page: OpenAI- and Anthropic-style interfaces with tool calls (e.g. for Claude Code), guides for Claude Code,
  Python, JavaScript and curl.
- Updates of app and server with signature check and rollback on errors.
- Security: images from external addresses in answers are not loaded but shown as a link (against injected
  instructions that try to send data out); the interface runs with a strict Content Security Policy.
- Eight languages; operable with keyboard and screen reader (WCAG 2.1 AA).
- Known: the programs are not signed yet (SmartScreen notice on Windows). As a pre-release it is not listed as
  “Latest”; the app offers 0.1.0 as the next update.
