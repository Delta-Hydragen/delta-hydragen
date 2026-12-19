# Changelog

[Deutsch](CHANGELOG.de.md)

All notable changes to Delta HydraGen, newest first. Dates are release dates.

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
