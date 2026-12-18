# Delta HydraGen

[Deutsch](README.de.md)

> [!IMPORTANT]
> **Embargo until 20 Dec 2026, 12:00 CET (11:00 UTC).** Please publish reviews, videos and numbers (for example
> benchmark results) about Delta HydraGen no earlier than that.

> [!NOTE]
> **Pre-release 0.1.0-beta.8.** This version is for testing before the release of 0.1.0. Some things are still
> missing, and there may be bugs: [Known limitations](BEKANNTE_GRENZEN.md).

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
  <source media="(prefers-color-scheme: dark)" srcset="bilder/projektseite-en-dunkel.png">
  <img alt="Project page with chats, outputs and inputs" src="bilder/projektseite-en-hell.png" width="800">
</picture>

## System requirements

| | |
| --- | --- |
| Operating system | Windows 10 or 11, 64-bit (x64). Linux x86_64; installation checked on Ubuntu 22.04, 24.04 and 26.04. No macOS. |
| Graphics card | NVIDIA GeForce RTX 30, RTX 40 or RTX 50 (compute capability 8.6, 8.9 or 12.0) and the professional cards of the same generations (e.g. RTX A4000, RTX 6000 Ada). Not supported are e.g. RTX 20, A100, H100 and GB10. Without a suitable card the app starts, but no model does. |
| Graphics driver | NVIDIA 580.88 or newer (Windows) or 580.65.06 or newer (Linux), i.e. driver branch 580 or newer. You do not need a CUDA Toolkit. The app checks the driver and tells you what to do. |
| Graphics memory | Depends on the model. Small models (Qwen3.5-2B to 9B) already run on cards with 8 GB. The large Qwen4-35B-A3B runs on smaller cards in the compact build (Q3). Qwen3.8-27B and Gemma 4 31B need about 24 GB. The app calculates for every file whether it fits. |
| System memory | 16 GB is enough for small models. For Qwen4-35B-A3B 32 GB: parts of the model are then kept in system memory. Full speed from about 26 GiB free; with 22 to 26 GiB free about a quarter slower. |
| Disk | 1.3 GB (Qwen3.5-2B) to about 37 GB (Qwen4-35B-A3B with image part) per model. Plus the program: on Windows about 380 MB, and about 550 MB for llama.cpp, which the app downloads in the background after installation. An SSD loads models much faster. |
| Internet | For model downloads, searching Hugging Face, web search in the chat, the update check and, on Windows 10, once for WebView2. Chats themselves do not need the internet. |

## Download and install

The repository is private: accept the invitation (email from GitHub), sign in to GitHub and open
[Releases](../../releases) → “Delta HydraGen 0.1.0-beta.8” (pre-release). Only the programs are published here, no
source code.

| System | File |
| --- | --- |
| Windows 10 and 11 | `Delta-HydraGen_0.1.0-beta.8_x64-setup.exe` (recommended; installs for your own user, no admin rights). The MSI files (`…_de-DE.msi`, `…_en-US.msi`) are only for deployment with admin rights. |
| Linux x86_64 | `delta-hydragen_0.1.0-beta.8_amd64.deb` or `delta-hydragen_0.1.0-beta.8_amd64.AppImage` |
| all | `SHA256SUMS` with the checksums of all files |

The app brings its own server; you do not need to download the server packages in the release separately.

**Checksum (optional).** Windows, PowerShell in the download folder:
`Get-FileHash .\Delta-HydraGen_0.1.0-beta.8_x64-setup.exe -Algorithm SHA256`. Linux:
`sha256sum -c --ignore-missing SHA256SUMS`. The value must match the line in `SHA256SUMS`.

**Windows.**

1. If the browser warns while downloading, keep the file with “Keep” in the “…” menu of the download list.
2. Double-click the file. The programs are not signed yet, so Windows shows “Windows protected your PC”. Click
   **“More info”**, then **“Run anyway”**.
3. Choose a language, read and accept the license page.
4. Installation folder: the default (`%LOCALAPPDATA%\Delta HydraGen`) usually fits. **Important:** models you download
   in the app go into the subfolder `Modelle` of this folder and need a lot of space (up to about 37 GB per model). If
   drive C: has little space, choose another drive here.
5. Finish; the box to start the app is ticked. On Windows 10 without WebView2 the installer downloads it (internet
   required).

**Linux.**

- `.deb` (with an entry in the application menu): `sudo apt install ./delta-hydragen_0.1.0-beta.8_amd64.deb`, then
  start “Delta HydraGen” from the application menu.
- AppImage (no installation): `chmod +x delta-hydragen_0.1.0-beta.8_amd64.AppImage`, then start it. If it reports a
  FUSE error: `sudo apt install libfuse2t64` (Ubuntu 24.04 and newer) or `libfuse2` (22.04), or start it with
  `--appimage-extract-and-run`.
- On Linux, models are stored in `~/modelle`.

Details, also for uninstalling: [Guide](ANLEITUNG.md).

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
  <source media="(prefers-color-scheme: dark)" srcset="bilder/erster-start-en-dunkel.png">
  <img alt="First start: models for this computer" src="bilder/erster-start-en-hell.png" width="800">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bilder/chat-en-dunkel.png">
  <img alt="Chat with an answer and metrics" src="bilder/chat-en-hell.png" width="800">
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

More in the [Guide](ANLEITUNG.md#7-tools-and-mcp-servers).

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

[Delta HydraGen compared](MESSWERTE.md): measurements against llama.cpp with the same model file, with the exact
versions and parameters. How we measured is in [MESSPROTOKOLL.md](MESSPROTOKOLL.md). The comparisons were measured on
an RTX 5090 limited to 400 W. **Absolute values for the RTX 5090 at full power will follow.** Before the public launch on 20 Dec 2026, the whole table will be measured again with the current release, including absolute values for the RTX 5090 at full power.

## Known limitations

The most important ones; the full list is in [Known limitations](BEKANNTE_GRENZEN.md).

- The Windows programs are not signed yet, hence the SmartScreen warning during installation.
- Only NVIDIA cards of the RTX 30, 40 and 50 series (and the professional cards of these generations); no macOS.
- Delta holds one model at a time; switching restarts the server.
- Models marked “Not optimized” run on llama.cpp and are slower than optimized ones. Gemma 4 currently runs on
  llama.cpp in the app.
- Only Qwen3.6-12B has no tools.
- The speed in the model lists is an estimate from the measurement at first start.
- The languages other than English and German were translated by an AI model; hints about awkward wording help.

## Planned

- If the system language is not one the app offers, the app will start in English instead of German. (Today you can already choose the language, or "Same as system", in the settings.)
- Absolute benchmark values for the RTX 5090 at full power ([Benchmarks](#benchmarks)).

## Documents, license, contact

- [Guide](ANLEITUNG.md): installation, first start, models, chats, projects, tools and MCP, Claude Code and other
  programs, updates, data, uninstalling
- [Known limitations](BEKANNTE_GRENZEN.md)
- [Feedback](RUECKMELDUNG.md): where and how to report bugs and wishes
- [Benchmarks](MESSWERTE.md) and [measurement protocol](MESSPROTOKOLL.md)
- [Changelog](CHANGELOG.md)
- [License](LICENSE)

**License.** See [LICENSE](LICENSE). Models are not included; their own licenses apply. Third-party components and
their licenses are listed in the app under “About Delta HydraGen”.

**Contact.** Bugs and wishes preferably as an issue ([Feedback](RUECKMELDUNG.md)). Otherwise by email to
[swissgiant@deltahydragen.com](mailto:swissgiant@deltahydragen.com).
