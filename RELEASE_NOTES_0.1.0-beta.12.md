# Delta HydraGen 0.1.0-beta.12 – Release notes

[Deutsch](RELEASE_NOTES_0.1.0-beta.12.de.md)

Pre-release, 24 December 2026. App and server are updated together; the included server version is shown under “About Delta
HydraGen”. All changes since the first test version are in the [changelog](CHANGELOG.md).

## New

- **Muse Glimmer 1.5 30B runs on Delta:** the model is now in the model list, and Delta's own server computes it.
  - **Files:** UD-Q4_K_XL for cards with 24 GB or more. For cards with 16 GB there are two smaller files, see the next
    item. All are from unsloth, Apache-2.0.
  - **Writes faster with the drafter:** Delta predicts several tokens and the model checks each of them. This is fastest
    with the DFlash-2 drafter, an extra file of 1.9 GB. For UD-Q4_K_XL you download it with one click in the model's line.
    If the file or the room on the card is missing, Delta uses a simpler method without an extra file (n-gram) and writes
    more slowly.
  - **Text only:** the model cannot understand images in Delta HydraGen yet; the app shows “Without images”. If you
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
    this space is missing and the model writes more slowly (calculated, not measured; more under [Known](#known)). The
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

## Fixed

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

## Other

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

## Server (included)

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

## Known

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

## Feedback

swissgiant@deltahydragen.com
