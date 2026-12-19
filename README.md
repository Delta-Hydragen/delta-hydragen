<p align="center">
  <img alt="Delta HydraGen" src="delta-hydragen-logo.svg" width="480">
</p>

# Delta HydraGen

[Deutsch](README.de.md)

> [!IMPORTANT]
> **Embargo until 20 Dec 2026, 12:00 CET (11:00 UTC).** Please publish reviews, videos and numbers (for example
> benchmark results) about Delta HydraGen no earlier than that.

> [!NOTE]
> **Pre-release 0.1.0-beta.10.** This version is for testing before the release of 0.1.0. Some things are still
> missing, and there may be bugs: [Known limitations](KNOWN_LIMITATIONS.md).

> [!TIP]
> **Videos** on the YouTube channel Delta-HydraGen: [real-time comparison with llama.cpp](https://youtu.be/qtUHvmyrl28) ·
> [overview (46 s)](https://youtu.be/CiFihmaVOeI) · [explainer: model too big for the graphics card](https://youtu.be/-hrjBAUqE28)

1. [What is Delta HydraGen?](#what-is-delta-hydragen)
2. [System requirements](#system-requirements)
3. [Download and install](#download-and-install)
4. [First start](#first-start)
5. [Tools and MCP servers](#tools-and-mcp-servers)
6. [Updates](#updates)
7. [Benchmarks](#benchmarks)
8. [Known limitations](#known-limitations)
9. [Planned](#planned)
10. [Documents, license, contact](#documents-license-contact)

## What is Delta HydraGen?

Delta HydraGen is a desktop app for Windows and Linux. It runs language models (AI models such as Qwen or Gemma) on
your own NVIDIA graphics card. Chats, projects and models stay on your computer; a chat does not need the internet.

- **First start:** the app checks the graphics driver and the card, measures the computer briefly and suggests models
  that fit.
- **Models:** for every model file the app calculates whether it fits the graphics card and system memory and roughly
  how fast it writes. You download models from Hugging Face in the app, or use files you already have (also from
  LM Studio, the Hugging Face cache or Ollama).
- **Own server:** models marked “Optimized” run on the fast paths of Delta HydraGen's own server. Other models start
  with the included llama.cpp and run slower (“Not optimized”).
- **Chat:** answers with metrics (tokens per second, time to first token), images with models that have an image part,
  documents (PDF, Word, Excel, PowerPoint) as text.
- **Tools:** almost all models in the catalog can search the web, read pages, work with Office files, analyse data,
  run Python in a protected sandbox, save text as a file and use your MCP servers. The app asks before any of your
  files is changed.
- **Knows what it is:** the model knows the app, the model it is running on, your computer, its tools and your MCP
  servers, and tells you where to change what. It can be switched off in expert mode.
- **Projects:** a page per project with inputs (text, images, PDF, Word, Excel, PowerPoint) that can be included in
  every chat of the project, saved outputs and an optional folder of your own.
- **For other programs:** OpenAI- and Anthropic-style interfaces, for example for Claude Code; reachable from your own
  computer only.
- Hardware page with benchmark, status bar with live values, statistics per request with CSV export, ten languages.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/project-page-en-dark.png">
  <img alt="Project page with chats, outputs and inputs" src="images/project-page-en-light.png" width="800">
</picture>

## What's new in 0.1.0-beta.10

- **Gemma 4 on Delta:** all Gemma 4 models now run on Delta's own server in the app; Gemma 4 now also understands images in Delta (12B, 26B-A4B, 31B).
- **Gemma 4 26B-A4B on slowly connected cards:** experts that do not fit on the card are
  computed on the processor instead of being copied for every token; same answers. RTX A4000 (PCIe 3.0 x4), one chat:
  1.06–1.46× as fast as llama.cpp, limited to 10 GB 4.4–5.1× faster than before. With four chats after a short prompt
  llama.cpp is ahead (0.62×). Off on fast connections such as the RTX 5090.
- **Second graphics card (Windows):** experimental, off by default, switch in the app; helps only when the
  first card has very little room for the experts.
- **Fewer false alarms:** “Graphics memory tight” only appears when the context really had to be shortened.
- **Linux:** a keyring (for example `gnome-keyring`) is now required to store license key and tokens; the app says
  what to install.
- All changes: [release notes](RELEASE_NOTES_0.1.0-beta.10.md).

## System requirements

| | |
| --- | --- |
| Operating system | Windows 10 or 11, 64-bit (x64). Linux x86_64; installation checked on Ubuntu 22.04, 24.04 and 26.04. On Linux a keyring (Secret Service, for example `gnome-keyring`) is needed to store license key and tokens. No macOS yet, see [Planned](#planned). |
| Graphics card | NVIDIA GeForce RTX 30, RTX 40 or RTX 50 (compute capability 8.6, 8.9 or 12.0) and the professional cards of the same generations (e.g. RTX A4000, RTX 6000 Ada). Not supported are e.g. RTX 20, A100, H100 and GB10. Without a suitable card the app starts, but no model does. |
| Graphics driver | NVIDIA 580.88 or newer (Windows) or 580.65.06 or newer (Linux), i.e. driver branch 580 or newer. You do not need a CUDA Toolkit. The app checks the driver and tells you what to do. |
| Graphics memory | Depends on the model. Small models (Qwen3.5-2B to 9B) already run on cards with 8 GB. The large Qwen4-35B-A3B runs on smaller cards in the compact build (Q3). Qwen3.8-27B and Gemma 4 31B need about 24 GB. The app calculates for every file whether it fits. |
| System memory | 16 GB is enough for small models. For Qwen4-35B-A3B 32 GB: parts of the model are then kept in system memory. Full speed from about 26 GiB free; with 22 to 26 GiB free about a quarter slower. |
| Disk | 1.3 GB (Qwen3.5-2B) to about 37 GB (Qwen4-35B-A3B with image part) per model. Plus the program: on Windows about 380 MB, and about 550 MB for llama.cpp, which the app downloads in the background after installation. An SSD loads models much faster. |
| Internet | For model downloads, searching Hugging Face, web search in the chat, the update check and, on Windows 10, once for WebView2. Chats themselves do not need the internet. |

## Planned

- **More platforms, no date yet:** Apple Silicon (Mac), AMD graphics cards and Intel graphics cards are planned.
  Today Delta HydraGen runs on NVIDIA RTX 30, 40 and 50 under Windows and Linux.
- **We're working on (models), no date and no measurements yet:**
  - **Muse Glimmer 1.5** (Meta, 30B dense, Apache 2.0, released 18 December 2026): a dedicated Delta path based on
    Gemma 4 is in progress; until then the model runs on llama.cpp (fallback).
  - **Mistral NemoChonk Nano 95B-A7B Preview** (MoE, 6.7B active, about 59 GiB, MXFP4 experts): in progress; the
    goal is the RTX 5090 with experts in system memory.
- If the system language is not one the app offers, the app will start in English instead of German. (Today you can already choose the language, or "Same as system", in the settings.)

## Download and install

The repository is private: accept the invitation (email from GitHub), sign in to GitHub and open
[Releases](../../releases) → “Delta HydraGen 0.1.0-beta.10” (pre-release). Only the programs are published here, no
source code.

| System | File |
| --- | --- |
| Windows 10 and 11 | `Delta-HydraGen_0.1.0-beta.10_x64-setup.exe` (recommended; installs for your own user, no admin rights). The MSI files (`…_de-DE.msi`, `…_en-US.msi`) are only for deployment with admin rights. |
| Linux x86_64 | `delta-hydragen_0.1.0-beta.10_amd64.deb` or `delta-hydragen_0.1.0-beta.10_amd64.AppImage` |
| all | `SHA256SUMS` with the checksums of all files |

The app brings its own server; you do not need to download the server packages in the release separately.

**Checksum (optional).** Windows, PowerShell in the download folder:
`Get-FileHash .\Delta-HydraGen_0.1.0-beta.10_x64-setup.exe -Algorithm SHA256`. Linux:
`sha256sum -c --ignore-missing SHA256SUMS`. The value must match the line in `SHA256SUMS`.

**Windows.**

1. If the browser warns while downloading, keep the file with “Keep” in the “…” menu of the download list.
2. Double-click the file. The programs are signed (publisher: Kohler Consulting). If Windows still shows
   “Windows protected your PC”, click **“More info”**, then **“Run anyway”**.
3. Choose a language, read and accept the license page.
4. Installation folder: the default (`%LOCALAPPDATA%\Delta HydraGen`) usually fits. **Important:** models you download
   in the app go into the subfolder `Modelle` of this folder and need a lot of space (up to about 37 GB per model). If
   drive C: has little space, choose another drive here.
5. Finish; the box to start the app is ticked. On Windows 10 without WebView2 the installer downloads it (internet
   required).

**Linux.**

- `.deb` (with an entry in the application menu): `sudo apt install ./delta-hydragen_0.1.0-beta.10_amd64.deb`, then
  start “Delta HydraGen” from the application menu.
- AppImage (no installation): `chmod +x delta-hydragen_0.1.0-beta.10_amd64.AppImage`, then start it. If it reports a
  FUSE error: `sudo apt install libfuse2t64` (Ubuntu 24.04 and newer) or `libfuse2` (22.04), or start it with
  `--appimage-extract-and-run`.
- On Linux, models are stored in `~/modelle`.

Details, also for uninstalling: [Guide](USER_GUIDE.md).

## First start

1. **“This is your computer”:** the app checks the graphics driver and the card and measures the computer briefly
   (without a model, a few seconds): memory bandwidth of the card, PCIe, system memory and disk. Below that is a
   recommendation for your computer. If something is wrong with the driver, it says what to do (for example install a
   new driver from nvidia.com). Then “Next”.
2. **“What would you like to use Delta for?”:** Conversations, Programming (also with Claude Code), Long documents or
   Several programs. The recommendation follows from this.
3. **“Models for this computer”:** the start selection, calculated for your computer, with an estimated speed and a
   status. Click **“Download”** on the model you want; you see the progress under “Models” → “Downloads”. Already have
   models? “I already have models” finds files from LM Studio, the Hugging Face cache and Ollama.
4. **Chat:** when “Ready” is shown at the top left, you can write. Below every answer are the tokens per second and
   the time to first token.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/first-start-en-dark.png">
  <img alt="First start: models for this computer" src="images/first-start-en-light.png" width="800">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/chat-en-dark.png">
  <img alt="Chat with an answer and metrics" src="images/chat-en-light.png" width="800">
</picture>

If you close the window, Delta keeps running in the tray so that other programs can reach the interface (can be turned
off in the settings). To quit completely: tray icon → “Quit”.

## Tools and MCP servers

- **Tools in the chat:** Qwen4-35B-A3B (also in the compact build Q3), Qwen3.8-27B, Gemma 4 31B and 26B-A4B,
  Qwen3.6-35B-A3B and Qwen3.5-9B, -4B and -2B can use tools. Only Qwen3.6-12B stays without tools. Web search is
  switched on and off per chat with the globe; the default for new chats and the search provider are under
  **Settings → Tools → “Tools and web search”**. If the running model gets no tools, “Web” is disabled and says why.
- **Save text as a file:** the model creates `.txt`, `.md`, `.csv` and `.json` files, in a project in its outputs,
  without a project in your “Downloads” folder. The card offers “Open”, “Show in folder” and “Undo”.
- **MCP servers:** **Settings → Tools → “MCP servers”**. “Add server” for a local program or an address (HTTP);
  “Import from Claude” reads the settings of Claude Desktop, Claude Code, Cursor and LM Studio on this computer, or
  takes a pasted entry with “mcpServers”. Imported servers are switched off at first; switch them on one by one.
- **MCP from the chat:** if you paste an “mcpServers” block into the chat, the app offers “Import as MCP servers” with
  the same preview.
- **Confirmations:** plain queries of local servers run without confirmation. Otherwise the app asks, with “Allow for
  this chat”; per server there is “Trust this server”. Only add servers you trust: an MCP server receives everything
  the model passes along in a call.

More in the [Guide](USER_GUIDE.md#7-tools-and-mcp-servers).

## Updates

- Delta checks for new versions at start and once a day (**Settings → General → “Updates”**, “Anonymous update
  check”, can be turned off). It sends the version, the system, a rough graphics card class, a random ID, license
  yes/no and company note yes/no; no names, no files, and the IP address is not stored. “Check now” always works.
- When there is a new version, “Update available” appears at the top left, and under “Updates” “Install update”
  appears next to “Check now”, with “What's new” to expand. The app and the server update together and only after
  your click. Every update is signed; Delta rejects modified files. If a new server does not start, Delta returns to
  the previous version by itself.
- The installation with `setup.exe` and the AppImage update themselves. The MSI and the `.deb` show a link to the new
  version; install it like the first one.
- You can also install a new version by hand at any time, over the existing installation.
- Models, chats, projects and settings stay with every update.

## Benchmarks

Delta HydraGen against llama.cpp with the same model file, and for Qwen4 in NVFP4 against Basalt in its own format.
The tables show selected rows. All 69 rows measured on the RTX 5090 alone, with every footnote, the RTX 4070 Ti (12 GB, Linux) and
all highlights are in [Benchmarks](BENCHMARKS.md), the procedure in the [measurement protocol](MEASUREMENT_PROTOCOL.md).

- RTX 5090 with a power limit of 400 W under Windows 11, the display on the same card; llama.cpp version b13050.
- Measurement machines: Windows with AMD Ryzen 9 9950X3D2 (16 cores) and 192 GB RAM (RTX 5090); Linux with
  AMD Ryzen 9 5900X (12 cores) and 128 GB RAM (RTX 4070 Ti). Details: [measurement protocol](MEASUREMENT_PROTOCOL.md).
- Qwen4-35B-A3B against llama.cpp (the first two tables) and against Basalt (the last table): measured on 18 Dec 2026
  with the server of 0.1.0-beta.8 (0.1.0-beta.9 and 0.1.0-beta.10 ship newer servers; answers unchanged). The other tables: measured between 12 and 18 Dec 2026 with the
  Delta servers of those days.
- Factor > 1 means Delta ahead (tokens/s: Delta ÷ other program; times and KL distance: other program ÷ Delta).
  "preliminary": not final yet.
- Delta's own values for the RTX 5090 at full power (600 W) are in [Benchmarks](BENCHMARKS.md), section 4: Delta
  only, without factors against other programs.

**Qwen4-35B-A3B UD-Q4_K_XL** (RTX 5090)

Server of 0.1.0-beta.8, measured on 18 Dec 2026, RTX 5090 at 400 W, llama.cpp b13050 with the same file, same CPU
half (16 logical cores), median of 3 runs, measured alternately. All rows valid.

**2.51×** warm load · **2.23×** prefill 16K strictly cold · **2.15×** writing after a 64K prompt · **1.94×** finished answer 16K

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-qwen4-factors-en-dark.svg">
  <img alt="Bar chart: factor of Delta HydraGen over llama.cpp with the same file, Qwen4-35B-A3B UD-Q4_K_XL on the RTX 5090 at 400 W. All 11 bars are above 1×, from 1.42× to 2.51× (Warm load to first answer (s))." src="chart-qwen4-factors-en-light.svg" width="100%">
</picture>

🟢 Delta ahead · ⚪ level · 🔴 the other program ahead

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Warm load to first answer (s)</td><td align="right"><b>3.41</b></td><td align="right">8.55</td><td align="right">🟢 <b>2.51×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>19,379</b></td><td align="right">13,606</td><td align="right">🟢 <b>1.42×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><b>17,790</b></td><td align="right">12,258</td><td align="right">🟢 <b>1.45×</b></td></tr>
<tr><td align="left">Prefill 16K: time to first token (ms)</td><td align="right"><b>945</b></td><td align="right">1,360</td><td align="right">🟢 <b>1.44×</b></td></tr>
<tr><td align="left">Prefill 128K (tok/s) ¹</td><td align="right"><b>15,455</b></td><td align="right">10,581</td><td align="right">🟢 <b>1.46×</b></td></tr>
<tr><td align="left">Prefill 16K strictly cold, after restart (tok/s)</td><td align="right"><b>15,076</b></td><td align="right">6,750</td><td align="right">🟢 <b>2.23×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s) ²</td><td align="right"><b>477.7</b></td><td align="right">246.7</td><td align="right">🟢 <b>1.94×</b></td></tr>
<tr><td align="left">Finished answer 16K → 1,024 tokens (s)</td><td align="right"><b>2.54</b></td><td align="right">4.94</td><td align="right">🟢 <b>1.94×</b></td></tr>
<tr><td align="left">Writing after a 64K prompt (tok/s) ² ³</td><td align="right"><b>458.0</b></td><td align="right">212.5</td><td align="right">🟢 <b>2.15×</b></td></tr>
<tr><td align="left">8 agents at once (tok/s) ²</td><td align="right"><b>1,321</b></td><td align="right">730.6</td><td align="right">🟢 <b>1.81×</b></td></tr>
<tr><td align="left">32 agents at once (tok/s) ²</td><td align="right"><b>1,892</b></td><td align="right">1,064</td><td align="right">🟢 <b>1.78×</b></td></tr>
</tbody>
</table>

¹ 2,560 MiB of GPU memory occupied by ballast for both programs.

² Delta with draft (MTP); llama.cpp the better of its two arms (with or without draft). At 32 agents all 32 requests are served at once, with draft.

³ Factor from the unrounded values (2.1548).

**Default model of the app: Qwen4-35B-A3B Uncensored by huihui-ai, UD-IQ4_XS** (RTX 5090)

Delta started the way the app starts it (2 slots, context 360,448 per slot, K/V int8, MTP draft, with vision part),
llama.cpp b13050 in its best setting (same file with vision part, 1 slot with context 360,448). Server of
0.1.0-beta.8, measured alternately on 18 Dec 2026, RTX 5090 at 400 W; median of 2 runs (Delta) and 3 runs
(llama.cpp), all valid.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp, best setting</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Warm load to first answer (s) ¹</td><td align="right"><b>3.76</b></td><td align="right">9.98</td><td align="right">🟢 <b>2.66×</b></td></tr>
<tr><td align="left">Chat, 1 conversation (tok/s)</td><td align="right"><b>474.9</b></td><td align="right">200.6</td><td align="right">🟢 <b>2.37×</b></td></tr>
</tbody>
</table>

¹ Factor from the unrounded values.

**Qwen3.8-27B UD-Q4_K_XL** (RTX 5090)

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Warm load to first answer (s)</td><td align="right"><b>3.53</b></td><td align="right">6.33</td><td align="right">🟢 <b>1.79×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>3,965.6</b></td><td align="right">3,773.4</td><td align="right">🟢 <b>1.05×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><b>3,525.3</b></td><td align="right">3,308.8</td><td align="right">🟢 <b>1.07×</b></td></tr>
<tr><td align="left">Same beginning again: time to first token (ms)</td><td align="right"><b>47.4</b></td><td align="right">696.3</td><td align="right">🟢 <b>14.69×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s)</td><td align="right"><b>203.1</b></td><td align="right">158.2</td><td align="right">🟢 <b>1.28×</b></td></tr>
<tr><td align="left">Finished answer 2K → 512 tokens (s)</td><td align="right"><b>2.42</b></td><td align="right">3.3</td><td align="right">🟢 <b>1.36×</b></td></tr>
<tr><td align="left">8 agents at once (tok/s)</td><td align="right"><b>755.4</b></td><td align="right">664.6</td><td align="right">🟢 <b>1.14×</b></td></tr>
<tr><td align="left">32 agents at once (tok/s) ¹</td><td align="right"><b>1,107.3</b></td><td align="right">860.0</td><td align="right">🟢 <b>1.29×</b></td></tr>
<tr><td align="left">Largest context for 1 agent on the card (tokens) ² <i>(preliminary)</i></td><td align="right"><b>131,072</b></td><td align="right">131,072</td><td align="right">⚪ <b>1.00×</b></td></tr>
</tbody>
</table>

¹ Delta without draft.

² 1 agent, context filled; counts only while writing is at most 25 % slower.

**Gemma 4 31B** (RTX 5090). Since 0.1.0-beta.10 the app runs Gemma 4 on Delta; Gemma 4 now also understands images in Delta (12B, 26B-A4B, 31B).

Note on both Gemma 4 tables: the speed rows were measured again on 19 Dec 2026 with the server of 0.1.0-beta.9, after
the correction of the measuring tool of 18 Dec 2026 (llama.cpp on 16 instead of 4 cores). All rows with their ranges:
[Benchmarks](BENCHMARKS.md), sections 1.4 and 1.5.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>2,953.3</b></td><td align="right">2,505.9</td><td align="right">🟢 <b>1.18×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s) ¹</td><td align="right"><b>2,614.8</b></td><td align="right">2,554.5</td><td align="right">⚪ <b>1.02×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s)</td><td align="right"><b>157.2</b></td><td align="right">138.5</td><td align="right">🟢 <b>1.14×</b></td></tr>
<tr><td align="left">Finished answer 2K → 512 tokens (s)</td><td align="right"><b>2.89</b></td><td align="right">4.00</td><td align="right">🟢 <b>1.39×</b></td></tr>
<tr><td align="left">8 agents at once (tok/s) ²</td><td align="right"><b>377.4</b></td><td align="right">373.8</td><td align="right">⚪ <b>1.01×</b></td></tr>
<tr><td align="left">Distance to the original (KL, 512-token set)</td><td align="right"><b>0.1367</b></td><td align="right">0.1762</td><td align="right">🟢 <b>1.29×</b></td></tr>
</tbody>
</table>

¹ Level: the lead is under 3 %.

² llama.cpp in the better of its two settings (here with draft). Level: the ranges of the runs overlap.

**Gemma 4 26B-A4B** (RTX 5090)

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s) ¹</td><td align="right"><b>9.19</b></td><td align="right">9.16</td><td align="right">⚪ <b>1.00×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>16,008.5</b></td><td align="right">11,463.9</td><td align="right">🟢 <b>1.40×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s)</td><td align="right"><b>383.2</b></td><td align="right">345.0</td><td align="right">🟢 <b>1.11×</b></td></tr>
<tr><td align="left">Finished answer 2K → 512 tokens (s)</td><td align="right"><b>1.526</b></td><td align="right">1.613</td><td align="right">🟢 <b>1.06×</b></td></tr>
<tr><td align="left">8 agents at once (tok/s) ²</td><td align="right"><b>759.9</b></td><td align="right">744.7</td><td align="right">⚪ <b>1.02×</b></td></tr>
<tr><td align="left">Distance to the original (KL, 512-token set) ³ <i>(preliminary)</i></td><td align="right"><b>0.3376</b></td><td align="right">0.3591</td><td align="right">🟢 <b>1.06×</b></td></tr>
</tbody>
</table>

¹ Level: the ranges of the runs overlap.

² llama.cpp in its faster setting (without draft). Level: the ranges of the runs overlap.

³ Accuracy check with 128 texts; the 16K part will follow.

**Qwen4 with vision part against Basalt** in its own format (bf16 with NVFP4 experts, K/V int8). The app does not
offer Delta's NVFP4 line for the RTX 50 yet ([Known limitations](KNOWN_LIMITATIONS.md)).

Conditions: Basalt commit 9c51e137 (`v0.6.2-560-g9c51e137`, 4 Dec 2026, from github.com/jesdga95/basalt, built
ourselves on Windows); Qwen4-35B-A3B as a Basalt package from the bf16 weights with Basalt's own NVFP4 experts,
K/V int8, MTP draft as default. Delta: server of 0.1.0-beta.8 on the same line with NVFP4 experts. RTX 5090 with a
power limit of 400 W, PCIe Gen5 x16, driver 621.40, Windows; both programs on the same CPU half (16 logical cores).
Measured alternately on 18 Dec 2026, median of 3 runs, all rows valid. Across all 17 rows Delta is ahead in 15, level in two (prefill 128K; finished answer 16K, measured again on 19 Dec 2026 for 0.1.0-beta.10).

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta HydraGen</th><th align="right" width="140">Basalt</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Warm load to first answer (s)</td><td align="right"><b>4.57</b></td><td align="right">10.81</td><td align="right">🟢 <b>2.37×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>19,246</b></td><td align="right">12,972</td><td align="right">🟢 <b>1.48×</b></td></tr>
<tr><td align="left">Prefill 128K (tok/s) ¹</td><td align="right"><b>17,373</b></td><td align="right">16,901</td><td align="right">⚪ <b>1.03×</b></td></tr>
<tr><td align="left">Prefill 16K strictly cold, after restart (tok/s)</td><td align="right"><b>16,132</b></td><td align="right">7,811</td><td align="right">🟢 <b>2.07×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s)</td><td align="right"><b>540.3</b></td><td align="right">521.3</td><td align="right">🟢 <b>1.04×</b></td></tr>
<tr><td align="left">Finished answer 16K → 1,024 tokens (s) ²</td><td align="right"><b>2.064</b></td><td align="right">2.065</td><td align="right">⚪ <b>1.00×</b></td></tr>
<tr><td align="left">8 agents at once, with draft (tok/s)</td><td align="right"><b>1,373</b></td><td align="right">1,037</td><td align="right">🟢 <b>1.32×</b></td></tr>
</tbody>
</table>

¹ Level: the ranges of the three runs overlap, so there is no proven difference. For both programs 2,560 MiB of GPU memory were occupied by other processes.

² Level: 2.064 against 2.065 s (factor 1.00×); the ranges of the three runs overlap (Delta 2.042–2.077, Basalt 2.063–2.069 s). Measured again on 19 Dec 2026 with a development build of the 0.1.0-beta.10 server, same procedure; on 18 Dec 2026 with the server of 0.1.0-beta.8 Basalt was ahead (2.06 against 2.14 s, 0.96×).

### ⚡ Full power · 600 W

Delta HydraGen only: the RTX 5090 without a power limit (600 W) against the same measurement at 400 W, measured on
18 Dec 2026 with the server of 0.1.0-beta.8, median of 3 runs. The comparisons with llama.cpp and Basalt above apply
at 400 W.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-full-power-en-dark.svg">
  <img alt="Bar chart: how much faster Delta HydraGen is on the RTX 5090 at 600 W than at 400 W, Delta only. From +2 % (Writing, 1 agent, with draft (tok/s)) to +27 % (Prefill 64K (tok/s))." src="chart-full-power-en-light.svg" width="100%">
</picture>

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">600 W</th><th align="right" width="140">400 W</th><th align="right" width="140">Gain</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><b>21,348</b></td><td align="right">17,790</td><td align="right"><b><code>███████░░░</code> +20 %</b></td></tr>
<tr><td align="left">Prefill 16K: time to first token (ms)</td><td align="right"><b>790</b></td><td align="right">945</td><td align="right"><b><code>███████░░░</code> +20 %</b></td></tr>
<tr><td align="left">Prefill 64K (tok/s)</td><td align="right"><b>19,966</b></td><td align="right">15,729</td><td align="right"><b><code>█████████░</code> +27 %</b></td></tr>
<tr><td align="left">Prefill 128K (tok/s)</td><td align="right"><b>18,709</b></td><td align="right">15,455</td><td align="right"><b><code>███████░░░</code> +21 %</b></td></tr>
<tr><td align="left">Finished answer 64K → 512 tokens (s)</td><td align="right"><b>4.38</b></td><td align="right">5.18</td><td align="right"><b><code>██████░░░░</code> +18 %</b></td></tr>
<tr><td align="left">16 agents at once (tok/s)</td><td align="right"><b>1,887</b></td><td align="right">1,706</td><td align="right"><b><code>████░░░░░░</code> +11 %</b></td></tr>
<tr><td align="left">32 agents at once (tok/s)</td><td align="right"><b>2,107</b></td><td align="right">1,892</td><td align="right"><b><code>████░░░░░░</code> +11 %</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s)</td><td align="right"><b>485.1</b></td><td align="right">477.7</td><td align="right"><b><code>█░░░░░░░░░</code> +2 %</b></td></tr>
</tbody>
</table>

Gain = how much faster at 600 W than at 400 W; for times (ms, s) the 400 W time divided by the 600 W time.
Full power pays off above all in prefill (+5 to +27 %) and with many agents (+11 %); one agent and 8 agents gain only
1 to 2 %. Loading is shown at 400 W only. All 19 rows: [Benchmarks, section 4](BENCHMARKS.md#4-absolute-values-of-the-rtx-5090-at-full-power).

**New**

- **Default model fully on the GPU: ≈ 450 tok/s.** Qwen4-35B-A3B Uncensored by huihui-ai (UD-IQ4_XS) on an RTX 5090
  (400 W), measured the way the app starts it (17 Dec 2026).
- **Tools with the default model: 9 of 9.** Live tool test through the app on an RTX A4000 (Windows) and on an
  RTX 4070 Ti (Linux) (17 Dec 2026).
- **Default model on 12 GB under Linux: 120.6 tok/s.** RTX 4070 Ti with MTP (17 Dec 2026).
- **Checked against the original weights: as accurate as llama.cpp.** KL distance to the BF16 original never worse
  than llama.cpp (17 Dec 2026).

**Highlights**

- **Qwen4 with only 10 GB: 5.2×.** UD-Q3_K_XL on an RTX 4070 Ti limited to 10,240 MiB (Linux): 113.8 instead of
  22.0 tok/s with llama.cpp and the same file.
- **Qwen4 on 12 GB: 5.0×.** UD-Q3_K_XL on an RTX 4070 Ti with 12 GB (Linux): 119.9 instead of 23.8 tok/s.
- **Gemma 4 26B on real 8 and 10 GB GPUs: 1.7×.** RTX 4070 Ti limited to 8,192 or 10,240 MiB (Linux): 39.6 or
  46.4 instead of 22.8 or 31.1 tok/s.
- **Drafting without side effects: 24 of 24.** With MTP drafting, answers at T 0 are identical to those without
  drafting (llama.cpp: 12 of 24).
- **Not just Blackwell: RTX 30, 40, 50.** Basalt runs only on NVIDIA Blackwell; Delta also runs on RTX 30 and 40,
  tested on RTX A4000 and RTX 4070 Ti, on Windows and Linux.

More highlights, each with its conditions: [Benchmarks](BENCHMARKS.md).

## Known limitations

The most important ones; the full list is in [Known limitations](KNOWN_LIMITATIONS.md).

- Only NVIDIA cards of the RTX 30, 40 and 50 series (and the professional cards of these generations). macOS, AMD
  and Intel not yet – planned (see [Planned](#planned)).
- Delta holds one model at a time; switching restarts the server.
- Models marked “Not optimized” run on llama.cpp and are slower than optimized ones. Gemma 4 runs on Delta;
  Gemma 4 now also understands images in Delta (12B, 26B-A4B, 31B).
- Only Qwen3.6-12B has no tools.
- The speed in the model lists is an estimate from the measurement at first start.
- The languages other than English and German were translated by an AI model; hints about awkward wording help.

## Documents, license, contact

- [Guide](USER_GUIDE.md): installation, first start, models, chats, projects, tools and MCP, Claude Code and other
  programs, updates, data, uninstalling
- [Known limitations](KNOWN_LIMITATIONS.md)
- [Feedback](FEEDBACK.md): where and how to report bugs and wishes
- [Benchmarks](BENCHMARKS.md) and [measurement protocol](MEASUREMENT_PROTOCOL.md)
- [Changelog](CHANGELOG.md)
- [License](LICENSE)

**License.** Free of charge for private, non-commercial use, for research and teaching, and for non-profit
organisations in their non-commercial work; any commercial use needs a license (swissgiant@deltahydragen.com).
The terms are in [LICENSE](LICENSE). Models are not included; their own licenses apply. Third-party components and
their licenses are listed in the app under “About Delta HydraGen”.

**Contact.** Bugs and wishes preferably as an issue ([Feedback](FEEDBACK.md)). Otherwise by email to
[swissgiant@deltahydragen.com](mailto:swissgiant@deltahydragen.com).
