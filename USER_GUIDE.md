# Guide

[Deutsch](USER_GUIDE.de.md)

Delta-HydraGen 0.1.0-beta.13 (pre-release). Overview and system requirements: [README](README.md).

1. [Installing on Windows](#1-installing-on-windows)
2. [Installing on Linux](#2-installing-on-linux)
3. [First start](#3-first-start)
4. [Models](#4-models)
5. [Chats](#5-chats)
6. [Projects](#6-projects)
7. [Tools and MCP servers](#7-tools-and-mcp-servers)
8. [Claude Code and other programs](#8-claude-code-and-other-programs)
9. [Updates, data, uninstalling](#9-updates-data-uninstalling)
10. [Using another computer as your AI server](#10-using-another-computer-as-your-ai-server)

## 1 Installing on Windows

The files are under [Releases](../../releases):

| File | Purpose |
| --- | --- |
| `Delta-HydraGen_0.1.0-beta.13_x64-setup.exe` | recommended: installs for your own user, no admin rights |
| `Delta-HydraGen_0.1.0-beta.13_x64_de-DE.msi`, `…_en-US.msi` | deployment in companies, with admin rights |
| `SHA256SUMS` | checksums of all files |

The app brings its own server; you do not need the server packages in the release.

**If Windows warns you:** the programs are signed with a code signing certificate (publisher: Kohler Consulting).
For a newly signed program Windows can still show the SmartScreen warning until it knows the program. If you want to be sure
the file is unmodified, compare the checksum first (step 1).

1. Optional: compare the checksum. In PowerShell, in the download folder:

   ```powershell
   Get-FileHash .\Delta-HydraGen_0.1.0-beta.13_x64-setup.exe -Algorithm SHA256
   ```

   The value must match the line for this file in `SHA256SUMS` (upper and lower case do not matter).
2. If the browser warns while downloading, keep the file with “Keep” in the “…” menu of the download list.
3. Double-click the file. If “Windows protected your PC” appears, click **“More info”**, then **“Run anyway”**.
4. Choose a language, read and accept the license page.
5. Installation folder: the default (`%LOCALAPPDATA%\Delta HydraGen`) usually fits. Models you download in the app go
   into its subfolder `Modelle` and need a lot of space (up to about 37 GB per model). If drive C: has little space,
   choose another drive here.
6. Finish; the box to start the app is ticked. On Windows 10 without WebView2 the installer downloads it (internet
   required).

On Windows, after installation the app downloads the part of llama.cpp it needs in the background (about 550 MB).

## 2 Installing on Linux

Installation checked on Ubuntu 22.04, 24.04 and 26.04 (x86_64). For the NVIDIA DGX Spark (Linux on ARM, checked on
Ubuntu 24.04) the same steps apply with the files `…_arm64.deb` and `…_arm64.AppImage`. Checksums, in the folder of the downloaded files:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

**.deb** (with an entry in the application menu):

```bash
sudo apt install ./delta-hydragen_0.1.0-beta.13_amd64.deb
```

Then start “Delta HydraGen” from the application menu; the package does not open the app by itself.

**AppImage** (no installation):

```bash
chmod +x delta-hydragen_0.1.0-beta.13_amd64.AppImage
./delta-hydragen_0.1.0-beta.13_amd64.AppImage
```

If the AppImage reports a FUSE error: `sudo apt install libfuse2` (22.04) or `sudo apt install libfuse2t64` (24.04 and
newer), or start without FUSE with `--appimage-extract-and-run`.

## 3 First start

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/first-start-en-dark.png">
  <img alt="First start: models for this computer" src="images/first-start-en-light.png">
</picture>

The app opens a window. If you close it, Delta keeps running in the tray so that other programs can reach the API
(can be turned off in the settings: “Keep running in the background”). To quit completely: tray icon → “Quit”.

1. **“This is your computer”:** Delta checks the graphics driver and the card. If something is wrong, it says what to
   do (e.g. install a new driver from nvidia.com or restart the computer), with “Check again”. Until that is fixed, the
   benchmark and starting models are blocked; chats, projects and settings keep working. Delta measures the computer
   briefly (memory bandwidth of the card, PCIe, system memory and disk; without a model, a few seconds) and shows a
   computer index from 0 to 100 with the individual values. The recommendation and “Next” are at the top.
2. **“What would you like to use Delta for?”:** Conversations, Programming (also with Claude Code), Long documents or
   Several programs. The recommendation follows from this.
3. **“Models for this computer”:** the start selection, calculated for this computer, with a status (e.g.
   “Recommended”, “Not recommended” with a reason), the estimated speed and the context per slot. “Download” downloads
   the model from Hugging Face; after downloading, the app prepares the model and shows the progress, then “Start”. A
   model that is not recommended can still be downloaded after a confirmation.

Already have models on your computer? “I already have models” finds files from LM Studio, the Hugging Face cache and
Ollama; “Check a local model” checks a single file or a folder.

The first load after switching on the computer takes longer because the file comes from disk (Qwen4-35B-A3B: about
36 GB). Delta is ready when “Ready” is shown at the top left. During “Warming up” you can already write; the first
answers are a little slower then, because Delta is still loading parts of the model into system memory.

## 4 Models

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/models-en-dark.png">
  <img alt="Models: files on this computer with fit indicator" src="images/models-en-light.png">
</picture>

“Models” page in the sidebar, with three tabs:

- **“On this computer”:** the model files with the calculation of whether they fit the card and system memory (also
  as a percentage of the graphics card), and “Start”. “Running” appears once the model is ready.
- **“Hugging Face”:** search with filters (e.g. “Reads images”); for each file the fit indicator and “Download”. Gated
  models need a Hugging Face token; Delta keeps it in the system's credential store.
- **“Downloads”:** progress, pause, resume (also after restarting the app), cancel. At the end Delta checks the
  checksum.

Models marked “Optimized” run on Delta-HydraGen's own server; other models start on Windows with the included llama.cpp (“Not optimized”) and run slower. GGUF files of the same models from other providers (for example builds of Qwen4 without
refusals) also run on Delta. On graphics cards with 24 GB or more, the default model is Qwen4-35B-A3B in a variant
without refusals (huihui-ai), fully on the graphics card and with images.

**Muse Glimmer 1.5 30B** runs with text only. With the DFlash-2 drafter, an extra file of 1.9 GB, it writes faster if the
drafter fits on the card next to the model. If you delete the model, the app deletes its drafter as well.

- **Cards with 24 GB or more:** take UD-Q4_K_XL. You download the drafter in the model's line.
- **Cards with 16 GB:** there are two files to choose from. UD-IQ3_XXS (13.1 GB) is recommended, because the drafter fits next
  to it if almost nothing else uses graphics memory. The app downloads the drafter together with the model; you can turn this off
  with “Include the drafter”. UD-Q3_K_XL (14.1 GB) is more accurate, but always runs without the drafter there.

If a model does not fit with Delta but llama.cpp can start it, the app offers “Start with llama.cpp” on Windows.

**Write faster using earlier answers** (settings, “Models”) is on by default. Delta then suggests passages from earlier answers
to the model. What stays in memory for this is described under “Data and privacy”.

Delta holds one model at a time; switching restarts the server with the new model. Where memory allows, Delta uses two
slots by default: two tasks at the same time, each with its own context. The context is suggested per model and
computer (with Qwen4 up to 1 million tokens); a note shows where it gets slower.

Model folder: by default the folder `Modelle` in the installation folder (Windows with `setup.exe`, e.g.
`%LOCALAPPDATA%\Delta HydraGen\Modelle`), with the MSI `%USERPROFILE%\Delta\Modelle`, on Linux `~/modelle`; can be
changed in the settings. Uninstalling and updating never delete this folder. To delete a model: “Models” → “On this
computer” → “Delete”; the app says how much space was freed.

## 5 Chats

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/chat-en-dark.png">
  <img alt="Chat with an answer and metrics" src="images/chat-en-light.png">
</picture>

- “New chat” at the top of the sidebar. The running model is shown in the input field; click it to choose another.
- “Send” sends the message. While an answer is coming you can keep writing: further messages are answered in order and
  can be edited or deleted before that. Esc stops the current answer.
- Below every answer: tokens/s and time to first token; expanded, all metrics. Plus copy, “Answer again” and “Edit
  message”.
- “Thinking” applies per message: the model thinks before it answers.
- Formulas are shown as formulas.
- **Images:** via the paper clip, with Ctrl+V or by dragging into the window, only with models that have an image part
  (“Reads images”). Images are on by default when the model has an image part; if memory is not enough, the app says
  why and offers “Fewer parallel requests”. Text files (e.g. .txt, .md, .csv, .json, source code up to 256 KB) work
  with every model.
- **Documents** (PDF, Word `.docx`, Excel `.xlsx`, `.xls`, `.ods`, PowerPoint `.pptx`) go into the chat like text
  files, with every model. The model receives the extracted text, not the file; the attachment offers “Download
  original”.
  - Before sending, the attachment shows the number of tokens (“≈ N tokens”).
  - If the document no longer fits into the chat, Delta says how many tokens are still free and asks: **“Send
    shortened”** or **“Put in project (stored only)”** (only in a chat in a project). Without a choice nothing is sent;
    Delta never cuts silently.
  - Delta does not accept an old PowerPoint file (`.ppt`): “Please save it as .pptx.”
- Menu of a chat in the sidebar: rename, pin, move to project, export (Markdown, JSON), delete. The search at the top
  also finds chats in projects.
- Delta does not load images from external addresses in answers; they are shown as a link. This protects against
  injected instructions that try to send data out.

## 6 Projects

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/project-page-en-dark.png">
  <img alt="Project page with chats, outputs and inputs" src="images/project-page-en-light.png">
</picture>

- **Create:** in the sidebar under “Projects” → “New project”: a name and, if you like, instructions for all chats.
  Clicking the project name opens the project page.
- **Project page:** at the top name, description, “Edit”, “Open folder” and “New chat in project”. On the left the
  chats and the outputs, on the right the inputs.
- **Inputs:** “Add files…”, “Paste text…”, drag and drop or Ctrl+V. Text, Markdown, code, PDF, Word (.docx), Excel
  (.xlsx, .xls, .ods), PowerPoint (.pptx) and images are accepted.
  - With **“Always include”** the input is project knowledge: it comes first in every chat of the project.
  - Without it, the entry shows **“stored only”**: the file is kept in the project and goes to no model.
  - For PDF, Word, Excel and PowerPoint, Delta extracts the text (Excel as a table per sheet, PowerPoint per slide with
    notes). The model receives this text, not the file; the preview shows exactly this text. Delta reports a scanned
    PDF without a text layer.
  - The bar “Project knowledge uses … of … tokens” shows how much of the context is used. If it no longer fits, the chat
    refuses instead of cutting silently: increase the context length in the settings or turn inputs off.
- **Outputs:** in a chat, “Save to project” on an answer or a code block. The file then appears under “Outputs”. If the
  name already exists, Delta asks: “Replace” or save under a new name (`…-2`).
- **Project folder:** at first the files are in Delta's storage. With “Choose your own folder…” you choose an existing
  folder or create a new one; everything in it (including subfolders) then belongs to the project, and Delta creates
  the subfolders “Ausgaben” (outputs), “Artefakte” (artifacts) and “Notizen” (notes). Files from an existing folder join
  the project as “stored only” until you turn on “Always include”. Removing a file in the app asks first.
- **Folder for projects:** Settings → “Folder for projects” → “Choose folder…”; Delta then moves all project folders
  there.
- **Delete:** the chats of the project stay (afterwards under “Chats”), and so does the folder with the files.

## 7 Tools and MCP servers

**Tools in the chat.** Qwen4-35B-A3B (also in the compact build Q3), Qwen3.8-27B, Gemma 4 31B and 26B-A4B,
Qwen3.6-35B-A3B and Qwen3.5-9B, -4B and -2B can use tools; only Qwen3.6-12B stays without tools. For Muse Glimmer 1.5 30B they are not
approved yet and therefore off; in Expert mode, it works with “Try tools anyway”. With tools, the model
can:

- search the web and read pages (including PDF);
- read and edit Word, Excel and PowerPoint files;
- analyse data and run Python in a protected sandbox;
- remember things, in general and per project;
- show HTML and diagrams in a preview;
- save text as a file (`.txt`, `.md`, `.csv`, `.json`): in a project in its outputs, without a project in your
  “Downloads” folder; the card offers “Open”, “Show in folder” and “Undo”;
- use your MCP servers.

The app asks before any of your files is changed. Console commands are off by default and ask for each command.

**Web search.** In a chat you switch it on and off with the globe, per chat. Settings → Tools → “Tools and web search”:
“Turn on web search in new chats”, the search provider (some without a key and without an account, others with your
own key) and “Check connection”. Only search queries and fetched addresses leave your computer. If the running model
gets no tools, “Web” is disabled and says why.

**MCP servers.** Settings → Tools → “MCP servers”:

- **“Add server”:** a name, the type (local program with command, arguments and environment variables, or an address
  via HTTP with headers). Values of environment variables and headers are kept in your system's credential store and
  are not shown again.
- **“Import from Claude”:** “Search this computer” reads the settings of Claude Desktop, Claude Code, Cursor and
  LM Studio (the files are only read). Or paste an entry: JSON with “mcpServers”, for example from a server's
  instructions. Imported servers are switched off at first; switch them on one by one.
- **From the chat:** if you paste an “mcpServers” block into the chat, the app offers “Import as MCP servers” with the
  same preview. If only closing brackets are missing, it adds them and says so.
- **Per tool:** “Off”, “Ask every time” or “Always allow”. Per server: “Trust this server” (tools then run without
  asking, except those the server marks as destructive), “Reconnect”, “Log” and “Remove”. A server can be limited to
  the chats of certain projects.
- **Confirmations:** tools of a server on this computer that, according to the server, only read and run nothing, run
  without asking. Otherwise the confirmation says in plain words what will happen, with “Allow for this chat”.
- If a program needed by a server is missing (e.g. Node.js, uv, Python, Docker), the app says which one to install. A
  server with a missing file in its arguments reports the path.

Only add servers you trust: an MCP server is someone else's program or service and receives everything the model
passes along in a call.

**Delta knows what it is.** The model knows the app, the model it is running on, your computer, its tools and your MCP
servers, and tells you where to change what. It can be switched off in expert mode.

## 8 Claude Code and other programs

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/api-claude-code-en-dark.png">
  <img alt="API page: Claude Code with Delta" src="images/api-claude-code-en-light.png">
</picture>

“API” page in the sidebar. The Delta server is reachable from this computer only, at the address shown on the “API”
page (usually `http://127.0.0.1:40080`). 40080 is only the default: if the port is taken, Delta uses the next free
one. So always take the port from the “API” page; the examples below use the default. No key is needed; if a program
asks for one, enter `delta`. Every model name leads to the model that is running.

**Claude Code**

1. Start a model. Qwen4-35B-A3B is recommended (tested with Claude Code). Other models are not tested with Claude Code;
   Qwen3.6-12B does not call tools.
2. “API” page → “Claude Code” tab. Delta checks the Anthropic interface including tools; then “Claude Code with Delta”
   shows the lines for Windows (PowerShell) and Linux, already with the address and the model. Copy them and run them
   in a terminal; the last line starts `claude`.

   This is what the lines look like (example with Qwen4-35B-A3B and the default address). If you type them yourself,
   take the port for `ANTHROPIC_BASE_URL` from the “API” page:

   ```powershell
   $env:ANTHROPIC_BASE_URL = "http://127.0.0.1:40080"
   $env:ANTHROPIC_AUTH_TOKEN = "delta"
   $env:ANTHROPIC_MODEL = "Qwen4-35B-A3B"
   $env:ANTHROPIC_DEFAULT_SONNET_MODEL = "Qwen4-35B-A3B"
   $env:ANTHROPIC_DEFAULT_OPUS_MODEL = "Qwen4-35B-A3B"
   $env:ANTHROPIC_DEFAULT_HAIKU_MODEL = "Qwen4-35B-A3B"
   $env:CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC = "1"
   $env:CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS = "1"
   claude
   ```

   ```bash
   export ANTHROPIC_BASE_URL="http://127.0.0.1:40080"
   export ANTHROPIC_AUTH_TOKEN="delta"
   export ANTHROPIC_MODEL="Qwen4-35B-A3B"
   export ANTHROPIC_DEFAULT_SONNET_MODEL="Qwen4-35B-A3B"
   export ANTHROPIC_DEFAULT_OPUS_MODEL="Qwen4-35B-A3B"
   export ANTHROPIC_DEFAULT_HAIKU_MODEL="Qwen4-35B-A3B"
   export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC="1"
   export CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS="1"
   claude
   ```

   The lines apply to this terminal only. `delta` is a placeholder; Delta does not check the token.
3. **Chat and Claude Code at the same time:** this needs at least 2 slots. Where memory allows, Delta already uses two
   slots by default. With one slot, Delta handles one request after another; while Claude Code is working, the chat
   waits. To change it: Settings → turn on “Expert mode” → tab “Expert” → under “Engine” set “Parallel requests”. The
   server restarts for this, and each slot needs its own memory for the context. On cards up to 12 GB the number of
   slots is limited.
4. **Context:** Claude Code already sends about 20,000 tokens with its first request (in our tests with
   Qwen4-35B-A3B). The “API” page shows the context per slot; if it is not enough, increase the context length in the
   settings.

**OpenAI clients** (Python, JavaScript, curl, agents): the base address is the address shown on the “API” page
(usually `http://127.0.0.1:40080`) followed by `/v1`; key `delta`, model `delta` (any name works). The “API” page shows
ready-made examples for Python, JavaScript and curl, already with the right port.

```bash
OPENAI_BASE_URL=http://127.0.0.1:40080/v1
OPENAI_API_KEY=delta
```

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:40080/v1", api_key="delta")
answer = client.chat.completions.create(
    model="delta",
    messages=[{"role": "user", "content": "Say in one sentence who you are."}],
)
print(answer.choices[0].message.content)
```

**Programs with an Anthropic interface:** base address without `/v1`, i.e. the address shown on the “API” page
(usually `http://127.0.0.1:40080`; path `/v1/messages`), any key.

“Send test request” on the “API” page sends a short question and shows the answer. Requests from other programs appear
in “Statistics” as rows of their own.

## 9 Updates, data, uninstalling

**Updates**

- Delta checks for updates at start and once a day (Settings → General → “Updates” → “Anonymous update check”, on by
  default). It sends the version, the system, the graphics card class (rough), a random ID, license yes/no and company
  note yes/no; no names, no files, and the IP address is not stored. Off: no automatic check; “Check now” always works
  and then sends only the version and the system.
- When there is an update, “Update available” appears at the top left, and under “Updates” “Install update” appears
  next to “Check now”, with “What's new” to expand. The app and the server update together and only after your click;
  models, chats and settings stay. Every update is signed; Delta rejects modified files. If a new server does not
  start, Delta returns to the previous version by itself; under “Server version” you can also switch back to the
  previous version yourself (“Use previous version”).
- The Windows installation with `setup.exe` and the AppImage update themselves. The MSI and the `.deb` show a link to the
  new version; install it as above.
- You can also install a new version by hand over the existing one.

**Data and privacy**

Chats, projects, models and settings stay on your computer. Delta only connects to the internet for the update check,
for searching and downloading on Hugging Face, for web search and fetching pages when tools are used, for MCP servers
on the network that you add, and when you attach an image to a chat by its address. Tokens and keys are kept only in
the system's credential store.

So that Delta can write similar answers faster, it keeps earlier answers and the end of your questions in a memory in RAM until
the model is unloaded or you quit the app completely. Closing the window is not enough if Delta keeps running in the
notification area. When you delete a chat, this memory is cleared, for all chats. Nothing is written to disk for this.

| What | Windows | Linux |
| --- | --- | --- |
| Settings, chats, statistics | `%APPDATA%\Delta` | `~/.local/share/delta` |
| Models (default) | `Modelle` in the installation folder (`setup.exe`); MSI: `%USERPROFILE%\Delta\Modelle` | `~/modelle` |
| Projects (default) | `Documents\Delta HydraGen\Projekte` | documents folder, `Delta HydraGen/Projekte` |

**Uninstalling**

- Quit the app first: tray icon → “Quit”.
- Windows: Settings → Apps → Installed apps → “Delta HydraGen” → Uninstall.
- Linux: `sudo apt remove delta-hydragen`, or delete the AppImage file.
- Your own data (settings, chats, models in the folder `Modelle`, project folders) stays and can be deleted by hand.

## 10 Using another computer as your AI server

[<img alt="Drawing from the video: your PC and the AI server on your home network, connected and encrypted" src="images/remote-sharing.png" width="720">](https://youtu.be/w7sXRtY12Kk)

A PC with a strong graphics card, a Linux machine or an NVIDIA DGX Spark can compute for your PC. For this the app runs on
both computers on the same home network.

1. On the computer that should do the computing: start a model, then turn on Settings → Models → “Sharing on the home
   network” → “Share this PC as an AI server”. The app asks once for rights for the firewall (Windows: private networks
   only; Linux: ufw or firewalld, if active).
2. On your PC: in the same place under “Servers on the home network”, choose the computer and “Connect to …”.
3. On the computer that should do the computing: “Allow”. Both show the same ID.

The computers find each other, the connection is encrypted (TLS 1.3), and only allowed devices get answers. Under
“Allowed devices” you remove a device again, under “Paired servers” you forget a server. When you turn sharing off, the
app closes the firewall again. For your own network only, IPv4 only. Video: [Remote](https://youtu.be/w7sXRtY12Kk)

**Contact**

Please report bugs and wishes as an issue ([Feedback](FEEDBACK.md)). Otherwise you can reach the project at
[swissgiant@deltahydragen.com](mailto:swissgiant@deltahydragen.com).
