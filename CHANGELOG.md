# Changelog

[Deutsch](CHANGELOG.de.md)

All notable changes to Delta HydraGen, newest first. Dates are release dates.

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
  PCIe 3.0 x4); otherwise copying stays. Same answers as before. Measured on an RTX A4000 (PCIe 3.0 x4), one chat:
  - with 16 GiB 1.24–1.35× faster than before and 1.06–1.46× as fast as llama.cpp;
  - limited to 10 GB 4.4–5.1× faster than before (36.8 instead of 7.2 tok/s after a 1K prompt) and up to 1.19× as fast
    as llama.cpp;
  - with 16 GiB and four chats at once after a short prompt llama.cpp is ahead (0.62×); we are working on it.
  Details in [Benchmarks](BENCHMARKS.md#17-gemma-4-26b-a4b-with-experts-in-system-memory--rtx-a4000). On an RTX 5090
  (PCIe 5.0 x16) copying is faster, so there it stays off.
- **Second graphics card (experimental, off by default, Windows):** Gemma 4 26B-A4B can place experts on
  a second card; switch it on under Settings → Models → Server with “Use a second graphics card (experimental)”. This
  helps when the first card has very little room; otherwise Delta stays with one card. Answers stay the same. Not tested with two cards on
  Linux yet. Measured on Windows (RTX 5090 + RTX A4000, 1 chat): 1.41× as fast as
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

- Delta HydraGen knows what it is: the model knows the app, the model it is currently running on, your computer, its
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
