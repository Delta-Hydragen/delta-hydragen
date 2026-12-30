# Known limitations

[Deutsch](KNOWN_LIMITATIONS.de.md)

Delta-HydraGen 0.1.0-beta.13 is a pre-release. The following is known; feedback on it still helps
([Feedback](FEEDBACK.md)).

## Hardware and system

- Locally supported are NVIDIA graphics cards with compute capability 8.6, 8.9 or 12.0 (RTX 30, RTX 40, RTX 50 and
  the professional cards of these generations). Under Linux the Intel Arc Pro B70 (x86_64) and the NVIDIA DGX Spark
  (aarch64, with its own app) are supported too; other Intel cards are not approved yet. On Windows without a supported local card, models that run on the included llama.cpp start on the processor. AMD is planned, see
  [Outlook](#outlook).
- **Intel Arc Pro B70:** the app for Linux x86_64 recognises the card and starts Delta's server for Intel itself (it is also
  in the server package for Linux x86_64, `DELTA_DEVICE=intel`, see its `ANLEITUNG.md`). It needs Intel's Level Zero runtime,
  and the whole model must fit on the card. Images only with Qwen4-35B-A3B (image part on by default); other model families
  run on Intel without image part. Not checked there yet: images above 1024 image tokens, several images in one request,
  long conversations with images and several chats. Gemma 4 E2B and E4B do not run on the B70 yet, and Gemma 4 31B only
  fits there up to about 22,500 tokens of context. Qwen4 writes with a DFlash draft by default (1.39× and 1.58× as fast as
  llama.cpp with its draft, in a separate run); without a draft llama.cpp writes code faster (0.85×, see the
  [benchmark table](benchmarks/v0.1.0-beta.13/README.md)).
- **NVIDIA DGX Spark (e.g. ASUS Ascent GX10):** graphics and system memory are shared; the app counts the memory once, as
  graphics memory. Before the first speed test the model list shows no speed for the DGX Spark.
- Only Windows (x64) and Linux (x86_64, and aarch64 for the NVIDIA DGX Spark); macOS not yet – planned, see [Outlook](#outlook).
  On Linux the installation is checked on Ubuntu 22.04, 24.04 and 26.04, not on other distributions; the aarch64 app on an
  ASUS Ascent GX10 with Ubuntu 24.04.
- Computers with several cards: the calculation of whether a model fits uses the largest card, not necessarily the one
  the model starts on.
- The speed in the model lists is an estimate from the measured memory bandwidth or the datasheet. If more than 4 GiB
  are already used on the card, the benchmark does not measure it.
- If other programs use a lot of graphics memory, the server starts with a smaller context; the app then restarts once
  with the server's suggestion. With very tight graphics memory the server starts without the fast drafting (MTP); the check
  now says so correctly beforehand.

- On Linux, license key and tokens are stored only in a keyring (Secret Service, for example `gnome-keyring`).
  Without one the app saves the other settings and says what to install.
## Installation and updates

- The Windows programs are signed. For a newly signed program Windows can still show the SmartScreen warning until
  it knows the program ([guide](USER_GUIDE.md#1-installing-on-windows)).
- The MSI and the `.deb` do not update themselves; they show a link to the new version.
- Updating from 0.1.0-beta.10 or older: if “Update now” stops with an error, choose “Check now” under Settings → General →
  Updates or restart the app, then choose “Update now” again. From 0.1.0-beta.11 on, this is no longer needed.
- Windows: uninstalling leaves a small registry entry with the old installation folder
  (`HKEY_CURRENT_USER\Software\delta\Delta HydraGen`). It does no harm; a new installation overwrites it. A later
  version removes it.
- Windows: if cuBLAS was downloaded for llama.cpp, its DLLs can remain in the `llama-cublas` folder in the app's data
  folder after uninstalling. They contain no chat data and can be deleted after uninstalling. A later version removes
  them too.

## Models

- GGUF files only. The app marks architectures that Delta does not support.
- One model at a time; switching restarts the server.
- Models marked “Not optimized” run on the included llama.cpp on Windows and are slower than optimized ones. Gemma 4 runs on Delta;
  Gemma 4 now also understands images in Delta (E2B, E4B, 12B, 26B-A4B, 31B).
- **Linux, no llama.cpp included:** in 0.1.0-beta.13, the app includes llama.cpp only on Windows. On Linux, only models
  that Delta's own server can compute will start.
- Qwen3.8-27B and Gemma 4 31B need about 24 GB of graphics memory.
- Qwen3.6-12B and Muse Glimmer 1.5 30B get no tools; all other models in the catalog do.
- With a very large number of requests at the same time, drafting costs more than it gains. A single chat is not affected.
- A context you set yourself is limited to what fits safely on the graphics card. If the system memory is not enough
  for the configured context, Delta starts with a smaller context and says so.
- Only models with an image part understand images (“Reads images”). On cards with about 16 GB (e.g. RTX 4080,
  RTX 5080, RTX A4000) a model with draft (MTP) writes about a third slower with images turned on; the model list offers
  “Images on” or “Images off” there.
- The very first start with a new model file takes longer because Delta checks the file once for flipped bits: for
  Qwen4-35B-A3B on the RTX 5090 about 20 s instead of about 5 s. From the second start on this no longer applies.
- So that Delta can write similar answers faster, it keeps earlier answers and the end of your questions in a memory in
  RAM (at most 32,768 tokens in total) until the model is unloaded or you quit the app completely. When you delete a
  chat, this memory is cleared. Nothing is written to disk for this. You can turn it off in the settings (“Write
  faster using earlier answers”).
- Qwen4-35B-A3B on the RTX 5090 with many programs open: with the suggested context, part of the model can move to system
  memory. It then writes more slowly.
- If a model fills the card almost completely, the app may choose a smaller context at startup than it suggested. It then starts
  the model a second time on its own and shows how many tokens of context it runs with.
- Stopping and switching models on Windows takes about 5 seconds longer than needed if the model runs on Delta, and so does
  quitting the app. There is nothing you need to do. We will fix this in a later version.
- In the first seconds after start, Delta fills its expert store in the background on cards with less than 32 GB. A
  very long prompt sent during this time shows its first word later than usual. After about 15 seconds the store is
  full.
- **FP4 variant (new in 0.1.0-beta.13):** if a folder with NVIDIA's FP4 files of a model (ModelOpt, for example
  `nvidia-FP4-Local` for Qwen4-35B-A3B) lies next to the GGUF file, the model line and the profiles offer “FP4” as an
  explicit choice. GGUF stays the default; the app never switches by itself. Delta then takes the routed experts from the
  FP4 files and everything else from the GGUF, so the answers differ from those of the GGUF. Measured on 29 Dec 2026
  with a development build (Qwen4-35B-A3B, one chat): on the RTX 5090 the FP4 variant writes at 0.44× the speed of the
  GGUF (197.8 against 452.1 tok/s) and reads the prompt at 0.79× to 0.85×; on an RTX PRO 6000 it writes at 0.44× and on
  the NVIDIA DGX Spark at 0.74×. On the RTX A4000 (16 GB) it wrote faster (1.28×), because more of its smaller experts fit
  on the card and the draft stays on.
- **Qwen4-35B-A3B on cards where it does not fit (for example the RTX A4000 with 16 GB):** if less than 45 % of the
  experts fit on the card and the connection to system memory is slow, Delta switches its draft off, because every
  checking round would fetch experts over PCIe. It then writes more slowly than llama.cpp with draft (table 1.11 of the
  [benchmarks](BENCHMARKS.md): 0.67× on the RTX A4000). With the draft forced on, the answers stay the same, but on the RTX A4000 Delta
  was clearly slower with long prompts (prefill 16K and writing after 8K); the automatic switch-off therefore stays
  (control runs R-A4000-13 to R-A4000-20 in the [benchmark table](benchmarks/v0.1.0-beta.13/RUNS.md)). On the RTX 4070 Ti (12 GB)
  Delta also wrote without draft at a context of 32,768 tokens, because the draft heads (937 MiB) did not fit into the memory plan.
- Gemma 4 26B-A4B on slowly connected cards: with several chats at once after a
  short prompt llama.cpp is faster <s>(RTX A4000, 4 chats, with an earlier server: 56.6 against 91.3 tok/s)</s>; the comparison will be measured again. With a very large context on cards
  with 16 GB or less, more experts are in system memory and Delta writes more slowly.
- With Gemma 4 and an image on cards with little graphics memory the first word comes slightly later than with llama.cpp.
- Gemma 4 12B, 26B-A4B and 31B: Delta rounds intermediate values to 8 bits. In some places there can therefore be a
  different word than the model writes without this rounding. Turning the draft off or using only one chat does not
  help. Compared with llama.cpp (b13050) and the same file, there is no proven difference in accuracy for 12B and 31B
  (RTX 5090, code and prose, 64 texts of 512 tokens each). For 31B at 8K tokens (16 texts each, last 512 tokens scored),
  no difference from llama.cpp is proven: code −4.6% on average (95% range −23.5 to +19.0%), prose +0.4% on average (95%
  range −11.6 to +14.1%). Plus means that Delta is further from the unrounded calculation. We have not compared 12B on
  texts this long.
- Gemma 4 26B-A4B with several slots (several requests possible at once): the faster path is off by default; in our
  measurement it was less accurate for code than llama.cpp; with several slots Delta-HydraGen uses the older, more
  accurate path. With one slot nothing changes.
- **Deleting a model:** if you delete a model in the app, a small server file with memory values stays behind (less than 1 KB per model, graphics card and driver version). Its name contains the model's file name and your graphics card's ID. It contains nothing from your chats. You can delete it by hand: on Windows in `%LOCALAPPDATA%\Delta\server\messwerte_alle`, on Linux in `~/.cache/delta/server/messwerte_alle`. A later version is meant to delete it too.

- Deleting a model can leave its saved chat states (folder `kv_platte` in Delta's data folder) on disk. They take up
  space until you delete them with “Delete saved states” in the settings (while a model is loaded); your chats stay. A
  later version deletes them together with the model.

### Muse Glimmer 1.5 30B

- **Writing speed:** on the RTX 5090 at 600 W, llama.cpp with the same DFlash-2 drafter and 7 draft tokens per round writes
  faster than Delta (0.90× for code, 0.88× for prose); Delta reads the prompt faster at 2K (1.12× and 1.13×) and is level at
  16K ([benchmark table](benchmarks/v0.1.0-beta.13/README.md)).
- **Images:** Delta-HydraGen now computes the model's image part (the `mmproj` file next to the model) itself, on the card or
  streamed from system memory; images are on by default. We checked this with the server on an RTX A4000 and an RTX 5090.
  If llama.cpp takes over the model instead of Delta (for example when the chosen file does not fit on the card for Delta),
  the app starts it without the image part. With “Thinking” switched off, the model uses its lowest reasoning effort.
- **Thinking limit:** the “Thinking limit (tokens)” in Settings does not work for this model yet, neither with Delta nor
  with llama.cpp, even though the app says it does. The model can therefore think for longer than the limit you set. In
  our runs it stopped on its own and then gave a complete answer. After very long thinking, however, the answer may be
  cut off or missing. If it takes too long, stop the answer or switch “Thinking” off; the model then uses its lowest
  reasoning effort.
- **Tools and web search** are not approved for this model yet and are therefore off in chats. In Expert mode, it works with
  “Try tools anyway”.
- **Drafter on cards with 16 GB:** the DFlash-2 drafter only fits there next to UD-IQ3_XXS, and only if almost nothing else uses
  graphics memory. We have measured this only on an RTX A4000 on Windows without a display. According to our calculation, for now the
  model usually starts without it on RTX 40 and RTX 50 cards with 16 GB as well, and on Linux on any 16 GB card. You do not need to change any
  settings. In these cases you can turn off “Include the drafter” when you download the model and save 1.9 GB.
- **Cards with 16 GB and a connected display:** there is no room for the DFlash-2 drafter next to the model. The model starts
  without it and therefore writes more slowly. This is calculated: we have not measured it with a display connected to a 16 GB
  card. The same applies if other programs use the card as well.
- **Further questions with little system memory:** for further questions to start quickly on 16 GB cards, Delta needs at least
  about 9 GB of free system memory when the model starts, up to about 10.5 GB with a very long context, and correspondingly more
  for several chats. With less, the model still runs, but it reads the whole chat again for every further question. In a chat with
  about 5500 tokens, the first character on our RTX A4000 then came after almost 7 seconds instead of 0.4 seconds; longer chats
  take longer. This version does not show a note about it. Close other programs and restart the model.
- **Short pause while writing:** with long prompts on 16 GB cards, an answer pauses once for about 0.2 seconds after about 128
  tokens while Delta saves the state of the chat. Shorter answers, including the thinking part, do not pause as long as only
  one chat is running.
- **Cards with 12 GB or less:** Delta does not start the model itself there, and the app does not suggest it. If you downloaded the
  smaller file UD-IQ2_M yourself, on Windows it starts with the included llama.cpp. Part of it is then kept in system memory, and the model
  writes much more slowly than if it were entirely on the card.

## Benchmarks

- Tables 1.11 and 1.12 (0.1.0-beta.13) are a short comparison: two runs per cell, short answers (13 to 18 tokens) and
  llama.cpp at its default draft length; their writing rows are preliminary. On the RTX 5090 a run on the second card of the
  same machine overlapped with the measurement; for the RTX 5090 the comparison at 600 W for both programs replaces these rows. On the RTX A4000 and the RTX 4070 Ti llama.cpp ran with its expert cache as
  `--moe-cache-fit` chose it, without further tuning; on the RTX A4000 it writes faster without the cache, the table shows both. On the RTX PRO 6000 the writing rows come from a
  control run with 60 s rest after start.
- The earlier comparisons in the [benchmarks](BENCHMARKS.md) were measured on an RTX 5090 limited to 400 W; the 0.1.0-beta.13
  comparison on the RTX 5090 (Qwen4-35B-A3B and Muse Glimmer 1.5 30B) ran at 600 W for both programs
  ([benchmark table](benchmarks/v0.1.0-beta.13/README.md)). Delta's own values for
  the RTX 5090 at full power (600 W) are in section 4 of the benchmarks, without factors against other programs.

## Tools and MCP

- Web search sends search queries and fetched addresses to the chosen search provider. Providers without a key may
  have a limit per internet connection.
- MCP servers: local programs and Streamable HTTP are supported, not the old “SSE” transport. Addresses without
  `https://` only work for this computer and your own network.
- An MCP server receives everything the model passes along in a call. Only add servers you trust.
- Console commands are off by default and ask for each command.

## Chats and projects

- PDF and Word: the model only receives the extracted text, no images and no layout.
- PDF: the text follows the order in which it is stored in the file. On multi-column pages from some programs it can
  jump between the columns. With rotated or vertical text, lines and spacing are not always right.
- Scanned PDFs without a text layer: no text recognition; Delta reports that there is no text.
- Password-protected PDFs are not read (only those that open without a password). The message then says the file could
  not be read; it does not mention the password.
- Word: `.docx` only. The main text is read, not headers, footers, footnotes or comments.
- Excel (`.xlsx`, `.xls`, `.ods`): one table per sheet with the stored values (for formulas the last calculated
  result), no charts and no formatting; at most 50 sheets, 20,000 rows and 200,000 cells per file; beyond that the
  text says what was left out.
- PowerPoint: `.pptx` only; please save an old `.ppt` as `.pptx`. Text, tables and notes are read per slide, no images
  and no charts.
- Excel, PowerPoint and documents in the chat have only been tested with recreated test files, not yet with real
  everyday Office files. Feedback on this helps a lot.
- Audio and video are not read yet.
- A document in the chat that does not fit into the free space can only be sent shortened (“Send shortened”) or stays
  in the project (“Put in project (stored only)”, only in a chat in a project).
- Limits per project: at most 64 files and 32 MiB; documents (PDF, Word, Excel, PowerPoint) at most 32 MiB each,
  extracted text at most 2 MiB. The project knowledge must fit into the context; Delta does not cut silently but
  refuses.
- A whole project cannot be exported yet. Chats can be exported one by one (Markdown, JSON).

## API and Claude Code

- The app's API is reachable from this computer only (127.0.0.1) and has no keys. With sharing on the home network the
  app also answers over an encrypted access point, but only to devices you have allowed.
- Sharing on the home network: IPv4 only. The firewall rule stays after uninstalling if sharing was still on; it applies
  to Delta-HydraGen only. Turn sharing off before uninstalling.
- With one slot, Delta handles one request after another: while Claude Code is working, the chat waits. Each further
  slot needs its own memory for the context. On cards up to 12 GB the number of slots is limited.
- Only Qwen4-35B-A3B is tested with Claude Code.

## Languages and accessibility

- French, Italian, Spanish, Portuguese (Brazil), Japanese, Chinese, Russian and Arabic were translated by an AI model;
  native speakers have not reviewed them yet. English and German are the source.
- Screen readers: tested automatically (axe, WCAG 2.1 AA), not yet by hand with NVDA.

## Not well tested yet

Feedback is especially welcome here:

- Dragging files from Explorer or a file manager into the window.
- “Choose folder…” and “Open folder” in the installed app, on Linux on a real desktop.

- **Second graphics card (Gemma 4 26B-A4B):** experimental and off by default, switch in the app. It helps
  when the first card has little room for the experts, with several chats also with a bit more room; otherwise Delta
  stays with one card. Tested on Windows only.

## Outlook

- If the system language is not one the app offers, the app will start in English instead of German. (Today you can already choose the language, or "Same as system", in the settings.)
- Faster FP4 for the RTX 50 and the NVIDIA DGX Spark follows after 0.1.0; today the FP4 variant is an explicit choice and
  writes more slowly than GGUF on large cards (see [Models](#models)).
- Apple Silicon (Mac) and AMD graphics cards are planned, with no date yet. Further Intel Arc cards are in testing, see the [README](README.md#planned).
