<p align="center">
  <img alt="Delta-HydraGen" src="delta-hydragen-logo.svg" width="480">
</p>

# Delta-HydraGen

[Deutsch](README.de.md)

> [!NOTE]
> **Pre-release 0.1.0-beta.13.** This version is for testing before the release of 0.1.0. Some things are still
> missing, and there may be bugs: [Known limitations](KNOWN_LIMITATIONS.md).

> [!IMPORTANT]
> **Muse Glimmer 1.5 30B runs directly on Delta-HydraGen, with text and images.** UD-Q4_K_XL runs on cards with 24 GB
> or more; on 16 GB use UD-IQ3_XXS (recommended) or UD-Q3_K_XL. Tools are not approved for this model yet. On cards with
> 12 GB or less, Delta does not start it by default.
>
> **New measurements against llama.cpp `3e9bf4a` at its best setting:** Qwen4-35B-A3B on the RTX 5090 (600 W) reads
> prompts 1.85× and writes 1.59× (code) or 1.65× (prose) as fast. The full table, including the cases where llama.cpp is
> ahead, is under [Benchmarks](#benchmarks).
>
> **New: Intel Arc Pro B70 and NVIDIA DGX Spark:** the app detects both cards and starts Delta-HydraGen directly on the
> computer, the B70 under Linux, the DGX Spark (e.g. ASUS Ascent GX10) with its own ARM package. On the B70,
> Qwen4-35B-A3B writes with the DFlash draft by default and also understands images. See [Intel Arc Pro B70](#intel-arc-pro-b70).
>
> **New: another computer as your AI server.** Install the app on two computers on your home network: a PC with a
> strong graphics card, a Linux machine or an NVIDIA DGX Spark then computes the answers, and your PC stays free for other
> work. The computers find each other, the connection is encrypted, and each device needs your permission once. See
> [Using another computer as your AI server](#using-another-computer-as-your-ai-server).
>
> Videos: [New in beta.13](https://youtu.be/I-jbKL9f51Y) · [Remote](https://youtu.be/w7sXRtY12Kk)
>
> **Gemma 4 runs directly on Delta-HydraGen:** Delta's own server computes E2B, E4B, 12B, 26B-A4B and 31B, with text and
> images. This applies to files in Q4_K, Q5_K, Q6_K and Q8_0; on Windows, the app starts smaller ones (Q3, Q2) with
> llama.cpp. Known: for 12B, 26B-A4B and 31B, Delta rounds intermediate values to 8 bits, so in some places there can be
> a different word. With several chats, 26B-A4B still uses the older, more accurate path.

**Accuracy compared with llama.cpp**

Delta-HydraGen and llama.cpp (b13050) run the same model file; both are compared with a more exact reference, named below
the table. **KL:** distance to the reference, lower is better. **Top-1:** how often the most likely next token is the same.

| Model file | KL Delta-HydraGen | KL llama.cpp | Top-1 Delta-HydraGen | Top-1 llama.cpp |
|---|---:|---:|---:|---:|
| Qwen4-35B-A3B UD-Q4_K_XL (unsloth) | 0.0730 | 0.0737 | 90.14 % | 90.33 % |
| Qwen4-35B-A3B Uncensored UD-IQ4_XS (huihui-ai) | 0.1245 | 0.1255 | 87.73 % | 88.01 % |
| Qwen4-35B-A3B Q4_K_M (dealignai) | 0.1538 | 0.1529 | 86.53 % | 86.19 % |
| Qwen4-35B-A3B IQ3_XXS (Heretic) | 0.4238 | 0.4257 | 77.62 % | 77.61 % |

Compared with the original BF16 weights of Qwen4-35B-A3B; 128 text sections of 512 tokens, code and prose not separated.
RTX 5090, Delta-HydraGen as of 17 Dec 2026 (before beta.12) on its default path with K/V int8, llama.cpp with its
default K/V f16. Three of the four files (huihui-ai, dealignai, Heretic) come from modified versions of the model. Their
distance to the original includes that modification, equally for both programs. For none of the four files is a
difference in KL distance proven. In Top-1 two differences exceed the measurement spread: llama.cpp is ahead by 0.28
points with UD-IQ4_XS, Delta by 0.34 points with Q4_K_M.

**Muse Glimmer 1.5 30B:** How accurate Delta is with this model compared with llama.cpp is something we are still checking with the finished package.

1. [What is Delta-HydraGen?](#what-is-delta-hydragen)
2. [System requirements](#system-requirements)
3. [Download and install](#download-and-install)
4. [First start](#first-start)
5. [Tools and MCP servers](#tools-and-mcp-servers)
6. [Updates](#updates)
7. [Benchmarks](#benchmarks)
8. [Known limitations](#known-limitations)
9. [Planned](#planned)
10. [Documents, license, contact](#documents-license-contact)

## What is Delta-HydraGen?

Delta-HydraGen is a desktop app for Windows and Linux. It runs language models (AI models such as Qwen or Gemma) on
your own NVIDIA graphics card. Chats, projects and models stay on your computer; a chat does not need the internet.

- **First start:** the app checks the graphics driver and the card, measures the computer briefly and suggests models
  that fit.
- **Models:** for every model file the app calculates whether it fits the graphics card and system memory and roughly
  how fast it writes. You download models from Hugging Face in the app, or use files you already have (also from
  LM Studio, the Hugging Face cache or Ollama).
- **Own server:** models marked “Optimized” run on the fast paths of Delta-HydraGen's own server. Other models start
  on Windows with the included llama.cpp and run slower (“Not optimized”).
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

## What's new in 0.1.0-beta.13

- **The models in focus:** Muse Glimmer 1.5 30B now also computes its image part in Delta-HydraGen, Gemma 4 with text
  and images, Qwen4-35B-A3B with MTP drafting.
- **Optional FP4 variant for Qwen4-35B-A3B:** available when NVIDIA's FP4 files are present; GGUF remains the default.
- **Sharing on the home network:** a computer with the app serves others as their AI server, encrypted and with a
  one-time permission per device ([guide](#using-another-computer-as-your-ai-server)). A server can still also be chosen
  by hand via its address.
- **Settings profiles:** save, load or delete the complete settings as a profile.
- **Chats on the SSD, on by default:** saved states use checkpoint chains and restore chats after a restart. In the
  measured history they needed 25 to 48 % less space than whole states ([benchmark table](benchmarks/v0.1.0-beta.13/README.md#chats-on-the-ssd-space-with-checkpoint-chains)). Individual chats or all saved states can be deleted.
- **Repetition guard and one chat with full context by default.** On Windows without a supported NVIDIA card, models that run
  on the included llama.cpp start on the processor.
- All changes: [release notes](RELEASE_NOTES_0.1.0-beta.13.md).

## System requirements

| | |
| --- | --- |
| Operating system | Windows 10 or 11, 64-bit (x64). Linux x86_64; installation checked on Ubuntu 22.04, 24.04 and 26.04. Linux ARM (aarch64) for the NVIDIA DGX Spark, checked on Ubuntu 24.04. On Linux a keyring (Secret Service, for example `gnome-keyring`) is needed to store license key and tokens. No macOS yet, see [Planned](#planned). |
| Graphics card | NVIDIA GeForce RTX 30, RTX 40 or RTX 50 (compute capability 8.6, 8.9 or 12.0) and the professional cards of the same generations (e.g. RTX A4000, RTX PRO 6000). Intel Arc Pro B70 (Linux) and NVIDIA DGX Spark (e.g. ASUS Ascent GX10, Linux on ARM). Other Intel cards are not approved. Without a supported local card, models that use llama.cpp can run on the processor. |
| Graphics driver | NVIDIA 580.88 or newer (Windows) or 580.65.06 or newer (Linux), i.e. driver branch 580 or newer. You do not need a CUDA Toolkit. The app checks the driver and tells you what to do. |
| Graphics memory | Depends on the model. Small models (Qwen3.5-2B to 9B) already run on cards with 8 GB. The large Qwen4-35B-A3B runs on smaller cards in the compact build (Q3). Muse Glimmer 1.5 30B runs from 16 GB (UD-IQ3_XXS or UD-Q3_K_XL); UD-Q4_K_XL needs 24 GB. Qwen3.8-27B and Gemma 4 31B need about 24 GB. The app calculates for every file whether it fits. |
| System memory | 16 GB is enough for small models. For Qwen4-35B-A3B 32 GB: parts of the model are then kept in system memory. Full speed from about 26 GiB free; with 22 to 26 GiB free about a quarter slower. |
| Disk | 1.3 GB (Qwen3.5-2B) to about 37 GB (Qwen4-35B-A3B with image part) per model. Plus the program: on Windows about 380 MB, and about 550 MB for llama.cpp (Windows only), which the app downloads in the background after installation. An SSD loads models much faster. |
| Internet | For model downloads, searching Hugging Face, web search in the chat, the update check and, on Windows 10, once for WebView2. Chats themselves do not need the internet. |

## Planned

- **More Intel cards:** Arc A750/A770 and the other Battlemage cards still need their hardware approval; they are not
  released as supported cards.
- **More platforms, no date yet:** Apple Silicon (Mac) and AMD graphics cards are planned.
- **We're working on (models), no date and no measurements yet:**
  - **Mistral NemoChonk Nano 95B-A7B Preview** (MoE, 6.7B active, about 59 GiB, MXFP4 experts): in progress; the
    goal is the RTX 5090 with experts in system memory.
- If the system language is not one the app offers, the app will start in English instead of German. (Today you can already choose the language, or "Same as system", in the settings.)

## Download and install

Open [Releases](../../releases) → “Delta-HydraGen 0.1.0-beta.13” (pre-release) and download the file for your
system. You don't need an invitation or a GitHub account. Only the programs are published here, no source code.

| System | File |
| --- | --- |
| Windows 10 and 11 | `Delta-HydraGen_0.1.0-beta.13_x64-setup.exe` (recommended; installs for your own user, no admin rights). The MSI files (`…_de-DE.msi`, `…_en-US.msi`) are only for deployment with admin rights. |
| Linux x86_64 | `delta-hydragen_0.1.0-beta.13_amd64.deb` or `delta-hydragen_0.1.0-beta.13_amd64.AppImage` |
| Linux ARM (aarch64), e.g. NVIDIA DGX Spark | `delta-hydragen_0.1.0-beta.13_arm64.deb` or `delta-hydragen_0.1.0-beta.13_arm64.AppImage` |
| all | `SHA256SUMS` with the checksums of all files |

The app brings its own server; you do not need to download the server packages in the release separately.

**Checksum (optional).** Windows, PowerShell in the download folder:
`Get-FileHash .\Delta-HydraGen_0.1.0-beta.13_x64-setup.exe -Algorithm SHA256`. Linux:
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

- `.deb` (with an entry in the application menu): `sudo apt install ./delta-hydragen_0.1.0-beta.13_amd64.deb`, then
  start “Delta HydraGen” from the application menu.
- AppImage (no installation): `chmod +x delta-hydragen_0.1.0-beta.13_amd64.AppImage`, then start it. If it reports a
  FUSE error: `sudo apt install libfuse2t64` (Ubuntu 24.04 and newer) or `libfuse2` (22.04), or start it with
  `--appimage-extract-and-run`.
- On Linux, models are stored in `~/modelle`.

Details, also for uninstalling: [Guide](USER_GUIDE.md).

The pictures below come from a test run of the pre-release: freshly installed, real server, real model. The test computer
had a card with 10 GB of graphics memory and 32 GB of system memory in a narrow slot (PCIe 3.0 ×4); that is why “Test
card” appears at the bottom right. On your computer nothing appears there.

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
4. **Start the model:** under “Models” → “On this computer” you find the downloaded model with the same calculation as
   before and the button **“Start”**. The first load takes a little longer because the file comes from the disk.
5. **Chat:** when “Ready” is shown at the top left, you can write. Below every answer are the tokens per second and
   the time to first token.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/first-start-en-dark.png">
  <img alt="First start: models for this computer" src="images/first-start-en-light.png" width="800">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/models-en-dark.png">
  <img alt="Models, On this computer: downloaded model with the Start button" src="images/models-en-light.png" width="800">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/chat-en-dark.png">
  <img alt="Chat with an answer and metrics" src="images/chat-en-light.png" width="800">
</picture>

If you close the window, Delta keeps running in the tray so that other programs can reach the interface (can be turned
off in the settings). To quit completely: tray icon → “Quit”.

## Using another computer as your AI server

[<img alt="Drawing from the video: your PC and the AI server on your home network, connected and encrypted" src="images/remote-sharing.png" width="720">](https://youtu.be/w7sXRtY12Kk)

The app can let another computer in your own network do the computing, for example a PC with a strong graphics card, a
Linux machine or an NVIDIA DGX Spark. Your PC then stays free. To do this, install the app on both computers.

1. **On the computer that should do the computing:** start a model and, under Settings → Models → “Sharing on the home
   network”, turn on “Share this PC as an AI server”. The app opens the firewall only for Delta-HydraGen and only on the
   home network, and asks once for the rights to do so (Windows: private networks only; Linux: ufw or firewalld, if active).
2. **On your PC:** the computer appears in the same place under “Servers on the home network”. Choose “Connect to …”.
3. **On the computer that should do the computing:** confirm the request with “Allow”. Both sides show the same ID, so
   you can see that it is the right device.

From then on the app computes on the other computer, with the model running there. You need no address and no code: the
computers find each other on the home network (mDNS). The connection is encrypted (TLS 1.3 with one certificate per
device), and only devices you have allowed get answers. Allowed devices are listed and can be removed; when you turn
sharing off, the app also closes the firewall again. Sharing is meant for your own network, not for the internet.

Video: [Remote](https://youtu.be/w7sXRtY12Kk)


## Tools and MCP servers

- **Tools in the chat:** Qwen4-35B-A3B (also in the compact build Q3), Qwen3.8-27B, Gemma 4 31B and 26B-A4B,
  Qwen3.6-35B-A3B and Qwen3.5-9B, -4B and -2B can use tools. Only Qwen3.6-12B stays without tools; for Muse Glimmer 1.5 30B they are not approved yet and therefore off. Web search is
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

**Qwen4-35B-A3B on the RTX 5090 (600 W): prefill 2K 1.85× · writing 1.59× (code) and 1.65× (prose)** against
llama.cpp `3e9bf4a` at its best measured setting.

All measurements of 30 Dec 2026 with the same model and draft files in Delta-HydraGen and llama.cpp `3e9bf4a`
(master of 29 Dec 2026): one chat, no prompt cache, code and prose separately. Each cell shows
**Delta-HydraGen / llama.cpp = factor** in tok/s; a factor above 1 means Delta-HydraGen is ahead. In every cell llama.cpp
counts with its fastest measured setting (draft length 3, 5 or 7; on NVIDIA also `-ub` 512, 1024 or 2048). Writing means: the
answer after a 2K-token prompt, at least 256 tokens long.

| Card, model | Prefill 2K, code | Prefill 2K, prose | Prefill 16K, code | Writing, code | Writing, prose |
|---|---:|---:|---:|---:|---:|
| RTX 5090 (600 W), Qwen4-35B-A3B UD-Q4_K_XL ¹ | **15,099 / 8,153 = 1.85×** | **15,421 / 8,144 = 1.89×** | **18,776 / 11,035 = 1.70×** | **402.2 / 253.1 = 1.59×** | **334.2 / 202.3 = 1.65×** |
| RTX PRO 6000 (400 W), Qwen4-35B-A3B UD-Q4_K_XL ² | **14,683 / 11,506 = 1.28×** | **14,896 / 11,477 = 1.30×** | **17,946 / 12,224 = 1.47×** | – | – |
| NVIDIA DGX Spark (GB10), Qwen4-35B-A3B UD-Q4_K_XL ² | **3,235 / 2,251 = 1.44×** | **3,277 / 2,257 = 1.45×** | **3,734 / 2,371 = 1.57×** | **100.6 / 77.8 = 1.29×** | **80.5 / 60.1 = 1.34×** |
| Intel Arc Pro B70 (312 W), Qwen4-35B-A3B UD-IQ3_XXS ³ | **5,404 / 1,969 = 2.74×** | **5,404 / 1,991 = 2.71×** | **4,479 / 1,645 = 2.72×** | **188.7 / 135.6 = 1.39×** | **136.7 / 86.7 = 1.58×** |

¹ Windows PC, Windows 11, display on the same card, no other run on the machine. Server 9ba83ccee. Per cell 8 texts ×
2 passes, median. Prefill 16K prose: 18,920 / 10,895 = 1.74×. K/V: Delta-HydraGen int8, llama.cpp f16, each its default.

² Prefill in a separate run: 8 texts × 2 passes per cell, median, llama.cpp with `-ub` 512, 1024 and 2048 (2048 was
fastest everywhere). Prefill 16K prose: RTX PRO 6000 1.49×, DGX Spark 1.58×. RTX PRO 6000 on a Linux PC (Ubuntu 26.04.1),
0.1.0-beta.13 package for Linux x86_64 (922ec491f). DGX Spark on an ASUS Ascent GX10 (Ubuntu 24.04, driver 580.196.07, no settable power
limit), ARM package (22879dde9); the CUDA server is the same in these versions and 9ba83ccee. On the DGX Spark there was
foreign processor load at times. Writing on the DGX Spark: 4 texts × 2 passes per text type, answers of 512 tokens, llama.cpp
fastest with draft length 3. Delta-HydraGen ran first on each machine. K/V: Delta-HydraGen int8, llama.cpp f16.

³ Linux PC, Ubuntu 26.04.1, xe driver. Writing: Delta-HydraGen with the DFlash draft (DFlash-2 Q8_0, verify width 4)
against llama.cpp with its MTP draft (length 3, fastest arm); DFlash in llama.cpp was not measured on the B70.
DFlash is on by default for Qwen4 on the B70. Without a draft Delta-HydraGen writes there at 115.5 (code) and 115.3 (prose)
tok/s, that is 0.85× and 1.33× against llama.cpp with a draft and 1.41× against llama.cpp without one. The DFlash run was one run
with 4 texts × 2 passes per text type; the llama.cpp values come from the morning run of the same day. llama.cpp with
SYCL was faster than with Vulkan in every cell. Per cell 4 texts × 2 passes, one run per setting.
K/V: Delta-HydraGen int8, llama.cpp f16.

### Muse Glimmer 1.5 30B

RTX 5090 (600 W), UD-Q4_K_XL with the DFlash-2 draft (Q8_0) on both sides, same conditions as above:

| | Prefill 2K | Prefill 16K | Writing, code | Writing, prose |
|---|---:|---:|---:|---:|
| Code | **4,430 / 3,936 = 1.13×** | 4,263 / 4,156 = 1.03× | 161.6 / 179.5 = 0.90× | – |
| Prose | **4,413 / 3,929 = 1.12×** | 4,216 / 4,147 = 1.02× | – | 123.3 / 140.6 = 0.88× |

When writing, llama.cpp with draft length 7 is ahead; we are working on it. K/V f16 on both sides. Even with
`reasoning_effort: low`, Glimmer thinks briefly before answering; the tok/s include the thinking part. Values against the
older llama.cpp b13050 are in the [benchmark table 0.1.0-beta.12](benchmarks/v0.1.0-beta.12/README.md).

### Intel Arc Pro B70

The B70 values are in the table above. IAIS (Intel Arc Inference Server) is missing from the comparison: it does not read
GGUF files, so it cannot be measured with the same file. Intel Arc A750/A770 and other Intel cards are not approved.

On the B70, Qwen4-35B-A3B runs in UD-IQ3_XXS, by default with the DFlash draft and with images (one image takes about
1 s). Gemma 4 E2B and E4B do not run on the B70 yet; Gemma 4 31B only fits there up to about 22,500 tokens of context.

### More cards, short comparison of 30 Dec 2026

Qwen4-35B-A3B UD-Q4_K_XL, code prompts only, two runs per cell, mean. **Here llama.cpp ran with `-ub 512`, its
default.** On the RTX 5090, llama.cpp reads about 45 % faster with `-ub 2048`, on the RTX PRO 6000 about 37 %. So only tok/s
are shown here, no factors. Prefill of the RTX PRO 6000 and the DGX Spark is in the table above, measured again.

| Card | Prefill 2K (tok/s) | Prefill 16K (tok/s) | Writing after 1K (tok/s), preliminary ⁴ | Writing after 8K (tok/s), preliminary ⁴ |
|---|---:|---:|---:|---:|
| RTX PRO 6000 (400 W) ⁵ | see above | see above | 581.0 / 342.8 | 425.4 / 363.5 |
| RTX 4070 Ti (12 GB), llama.cpp with MoE cache ⁶ | 2,122 / 1,693 | 3,861 / 3,409 | 84.2 / 75.6 | 81.0 / 84.0 |
| RTX A4000 (16 GB test card, PCIe 3.0 ×4), llama.cpp with MoE cache ⁶ | 483 / 418 | 1,402 / 1,347 | 42.1 / 37.2 | 38.3 / 40.7 |
| RTX A4000, llama.cpp without MoE cache ⁶ | – | – | 42.1 / 62.8 | 38.3 / 57.6 |

⁴ The answers had only 13 to 18 tokens, and llama.cpp ran only at its default draft length. On the RTX 4070 Ti and the
RTX A4000, Delta-HydraGen wrote without a draft, llama.cpp with one.

⁵ Writing values of the RTX PRO 6000 from the control run, in which both programs waited 60 s after start. In the normal
run Delta-HydraGen's writing speed varied a lot (after 1K 1.27×, after 8K 0.90× against llama.cpp); the cause is not
measured.

⁶ The model does not fit on these cards. With its expert cache (`--moe-cache-fit`) llama.cpp reads the prompt faster; on
the RTX A4000 it writes faster without the cache, so the last row shows that path too. Without the cache llama.cpp read
only 206 instead of 418 tok/s on the RTX A4000 (2K). On the RTX 4070 Ti llama.cpp was slower without the cache in all four
cells; those runs are not published.

All conditions, individual runs and raw CSV files: [benchmark table 0.1.0-beta.13](benchmarks/v0.1.0-beta.13/README.md).
Earlier measurements with their own dates and program versions remain in [Benchmarks](BENCHMARKS.md) and below.

### Earlier measurements (0.1.0-beta.12 and older)

Unless stated otherwise: RTX 5090 with a power limit of 400 W under Windows 11 (AMD Ryzen 9 9950X3D2, 192 GB RAM), the
display on the same card, llama.cpp b13050. Factor > 1 means Delta-HydraGen ahead (tokens/s: Delta-HydraGen ÷ other
program; times and KL distance: other program ÷ Delta-HydraGen). “preliminary”: not final yet.

**Qwen4-35B-A3B UD-Q4_K_XL** (RTX 5090)

Server of 0.1.0-beta.8, measured on 18 Dec 2026, RTX 5090 at 400 W, llama.cpp b13050 with the same file, same CPU
half (16 logical cores), median of 3 runs, measured alternately. All rows valid. Three rows were measured again on 23 Dec 2026 with the server of 0.1.0-beta.12 (²), two are struck through.

**2.51×** warm load · **2.23×** prefill 16K strictly cold · **1.91×** writing with one agent

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-qwen4-factors-en-dark.svg">
  <img alt="Bar chart: factor of Delta-HydraGen over llama.cpp with the same file, Qwen4-35B-A3B UD-Q4_K_XL on the RTX 5090 at 400 W. All 9 bars are above 1×, from 1.42× to 2.51× (Warm load to first answer (s))." src="chart-qwen4-factors-en-light.svg" width="100%">
</picture>

🟢 Delta ahead · ⚪ level · 🔴 the other program ahead

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Warm load to first answer (s)</td><td align="right"><b>3.41</b></td><td align="right">8.55</td><td align="right">🟢 <b>2.51×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>19,379</b></td><td align="right">13,606</td><td align="right">🟢 <b>1.42×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><b>17,790</b></td><td align="right">12,258</td><td align="right">🟢 <b>1.45×</b></td></tr>
<tr><td align="left">Prefill 16K: time to first token (ms)</td><td align="right"><b>945</b></td><td align="right">1,360</td><td align="right">🟢 <b>1.44×</b></td></tr>
<tr><td align="left">Prefill 128K (tok/s) ¹</td><td align="right"><b>15,455</b></td><td align="right">10,581</td><td align="right">🟢 <b>1.46×</b></td></tr>
<tr><td align="left">Prefill 16K strictly cold, after restart (tok/s)</td><td align="right"><b>15,076</b></td><td align="right">6,750</td><td align="right">🟢 <b>2.23×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s) ²</td><td align="right"><b>476.4</b> <s>477.7</s></td><td align="right">249.3 <s>246.7</s></td><td align="right">🟢 <b>1.91×</b> <s>1.94×</s></td></tr>
<tr><td align="left">Finished answer 16K → 1,024 tokens (s)</td><td align="right"><b>2.68</b> <s>2.54</s></td><td align="right">5.01 <s>4.94</s></td><td align="right">🟢 <b>1.87×</b> <s>1.94×</s></td></tr>
<tr><td align="left">Writing after a 64K prompt (tok/s) ² ³</td><td align="right"><s>458.0</s></td><td align="right"><s>212.5</s></td><td align="right"><s>2.15×</s></td></tr>
<tr><td align="left">8 agents at once (tok/s) ²</td><td align="right"><b>1,291.9</b> <s>1,321</s></td><td align="right">725.2 <s>730.6</s></td><td align="right">🟢 <b>1.78×</b> <s>1.81×</s></td></tr>
<tr><td align="left">32 agents at once (tok/s) ²</td><td align="right"><s>1,892</s></td><td align="right"><s>1,064</s></td><td align="right"><s>1.78×</s></td></tr>
</tbody>
</table>

**Struck through:** we did not measure these rows again with other draft lengths of llama.cpp before the release. With a length
other than its default of 3 tokens per round, llama.cpp may be faster. We will measure it again.

¹ 2,560 MiB of GPU memory occupied by ballast for both programs.

² Delta with draft (MTP), except at 32 agents: there Delta's default (server of 0.1.0-beta.8) runs without draft, because all 32 requests fit at once only without the MTP heads; all 32 requests are served at once. llama.cpp the better of its two arms (with or without draft); with draft, llama.cpp ran at its default of 3 tokens per round. We measured “writing, 1 agent” again on 23 Dec 2026 in the same setup, with the server of 0.1.0-beta.12, 16 logical processors per side and 3 runs each ([R-5090-09](benchmarks/v0.1.0-beta.12/RUNS.md#r-5090-09)): llama.cpp with 2 tokens per round 249.3 tok/s, with 3 tokens (default) 244.2. The faster one counts. Before, the row showed 477.7 against 246.7 (1.94×). In a preliminary run with other prompts, 5 and 7 tokens per round were slower than 2. We also measured “finished answer 16K” again on 23 Dec 2026, with llama.cpp without draft and with 2, 3, 5 and 7 tokens per round ([R-5090-10](benchmarks/v0.1.0-beta.12/RUNS.md#r-5090-10)). The fastest arm counts, 3 tokens per round. We measured “8 agents” again on 23 Dec 2026 in the same setup as on 18 Dec 2026, 2 runs each ([R-5090-12](benchmarks/v0.1.0-beta.12/RUNS.md#r-5090-12)): 1,291.9 against 725.2 tok/s, llama.cpp without draft. As on 18 Dec 2026, it counts the time in which all requests are writing at once. Over the whole time, from sending to the last answer, it is 1,108 against 676 tok/s (1.64×). With 2, 3, 5 and 7 tokens per round llama.cpp was far slower at 8 agents, measured in a separate run with a different measuring tool ([R-5090-11](benchmarks/v0.1.0-beta.12/RUNS.md#r-5090-11)).

³ Factor from the unrounded values (2.1548).

**Default model of the app: Qwen4-35B-A3B Uncensored by huihui-ai, UD-IQ4_XS** (RTX 5090)

Delta started the way the app starts it (2 slots, context 360,448 per slot, K/V int8, MTP draft, with vision part),
llama.cpp b13050 without draft (same file with vision part, 1 slot with context 360,448); it was not measured here with
the MTP head of the file, so no factor is given for chat. Server of
0.1.0-beta.8, measured alternately on 18 Dec 2026, RTX 5090 at 400 W; median of 2 runs (Delta) and 3 runs
(llama.cpp), all valid.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp, without draft</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Warm load to first answer (s) ¹</td><td align="right"><b>3.76</b></td><td align="right">9.98</td><td align="right">🟢 <b>2.66×</b></td></tr>
<tr><td align="left">Chat, 1 conversation (tok/s)</td><td align="right">474.9</td><td align="right"><s>200.6</s></td><td align="right">–</td></tr>
</tbody>
</table>

¹ Factor from the unrounded values.

**Qwen3.8-27B UD-Q4_K_XL** (RTX 5090)

**Withdrawn on 23 Dec 2026, to be measured again.** In the measurements of 12 Dec 2026, both programs could use only
12 logical processors, but llama.cpp started 16 threads. Whether this slowed llama.cpp down, and by how much, has not
been measured. For the rows of 13 and 14 Dec 2026, the number of processors is not yet known. The previous values are
struck through and do not count until they are measured again. Details:
[benchmarks](BENCHMARKS.md), section 1.3.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Warm load to first answer (s)</td><td align="right"><s>3.53</s></td><td align="right"><s>6.33</s></td><td align="right"><s>1.79×</s></td></tr>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><s>3,965.6</s></td><td align="right"><s>3,773.4</s></td><td align="right"><s>1.05×</s></td></tr>
<tr><td align="left">Prefill 16K (tok/s)</td><td align="right"><s>3,525.3</s></td><td align="right"><s>3,308.8</s></td><td align="right"><s>1.07×</s></td></tr>
<tr><td align="left">Same beginning again: time to first token (ms)</td><td align="right"><s>47.4</s></td><td align="right"><s>696.3</s></td><td align="right"><s>14.69×</s></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s)</td><td align="right"><s>203.1</s></td><td align="right"><s>158.2</s></td><td align="right"><s>1.28×</s></td></tr>
<tr><td align="left">Finished answer 2K → 512 tokens (s)</td><td align="right"><s>2.42</s></td><td align="right"><s>3.3</s></td><td align="right"><s>1.36×</s></td></tr>
<tr><td align="left">8 agents at once (tok/s)</td><td align="right"><s>755.4</s></td><td align="right"><s>664.6</s></td><td align="right"><s>1.14×</s></td></tr>
<tr><td align="left">32 agents at once (tok/s) ¹</td><td align="right"><s>1,107.3</s></td><td align="right"><s>860.0</s></td><td align="right"><s>1.29×</s></td></tr>
<tr><td align="left">Largest context for 1 agent on the card (tokens) ² <i>(preliminary)</i></td><td align="right"><s>131,072</s></td><td align="right"><s>131,072</s></td><td align="right"><s>1.00×</s></td></tr>
</tbody>
</table>

¹ Delta without draft.

² 1 agent, context filled; counts only while writing is at most 25 % slower.

**Gemma 4 31B** (RTX 5090). Since 0.1.0-beta.10 the app runs Gemma 4 on Delta; Gemma 4 now also understands images in Delta (12B, 26B-A4B, 31B).

**Struck through:** With draft, llama.cpp suggested at most 3 tokens at once. In a first measurement on an RTX PRO 6000,
it wrote faster with 7 tokens per suggestion than with 3; we have not measured that on the RTX 5090 yet. The comparisons
for writing, for the finished answer and with 8 agents therefore do not count. We will measure them again.

Note on both Gemma 4 tables: the speed rows were measured again on 19 Dec 2026 with the server of 0.1.0-beta.9, after
the correction of the measuring tool of 18 Dec 2026 (llama.cpp on 16 instead of 4 cores). All rows with their ranges:
[Benchmarks](BENCHMARKS.md), sections 1.4 and 1.5.

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>2,953.3</b></td><td align="right">2,505.9</td><td align="right">🟢 <b>1.18×</b></td></tr>
<tr><td align="left">Prefill 16K (tok/s) ¹</td><td align="right"><b>2,614.8</b></td><td align="right">2,554.5</td><td align="right">⚪ <b>1.02×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s)</td><td align="right"><s>157.2</s></td><td align="right"><s>138.5</s></td><td align="right"><s>1.14×</s></td></tr>
<tr><td align="left">Finished answer 2K → 512 tokens (s)</td><td align="right"><s>2.89</s></td><td align="right"><s>4.00</s></td><td align="right"><s>1.39×</s></td></tr>
<tr><td align="left">8 agents at once (tok/s) ²</td><td align="right"><s>377.4</s></td><td align="right"><s>373.8</s></td><td align="right"><s>1.01×</s></td></tr>
<tr><td align="left">Distance to the original (KL, 512-token set)</td><td align="right">0.125 <s>0.1367</s></td><td align="right">0.126 <s>0.1762</s></td><td align="right">⚪ no proven difference <s>1.29×</s></td></tr>
</tbody>
</table>

¹ Level: the lead is under 3 %.

² llama.cpp in the better of its two settings (here with draft). Level: the ranges of the runs overlap.

**Gemma 4 26B-A4B** (RTX 5090)

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">llama.cpp</th><th align="right" width="140">Factor</th></tr></thead>
<tbody>
<tr><td align="left">Cold load to first answer (s) ¹</td><td align="right"><b>9.19</b></td><td align="right">9.16</td><td align="right">⚪ <b>1.00×</b></td></tr>
<tr><td align="left">Prefill 2K (tok/s)</td><td align="right"><b>16,008.5</b></td><td align="right">11,463.9</td><td align="right">🟢 <b>1.40×</b></td></tr>
<tr><td align="left">Writing, 1 agent, with draft (tok/s)</td><td align="right"><s>383.2</s></td><td align="right"><s>345.0</s></td><td align="right"><s>1.11×</s></td></tr>
<tr><td align="left">Finished answer 2K → 512 tokens (s)</td><td align="right"><s>1.526</s></td><td align="right"><s>1.613</s></td><td align="right"><s>1.06×</s></td></tr>
<tr><td align="left">8 agents at once (tok/s) ²</td><td align="right"><s>759.9</s></td><td align="right"><s>744.7</s></td><td align="right"><s>1.02×</s></td></tr>
<tr><td align="left">Distance to the original (KL, 512-token set) ³</td><td align="right">0.355 <s>0.3376</s></td><td align="right">0.359 <s>0.3591</s></td><td align="right">⚪ no proven difference <s>1.06×</s></td></tr>
</tbody>
</table>

**Struck through:** With draft, llama.cpp suggested at most 3 tokens at once. It may be faster with longer drafts; we
have not measured that here. The comparisons for writing and for the finished answer therefore do not count. We will
measure them again.
The row with 8 agents also does not apply to 0.1.0-beta.12, because the faster path is now off by default for 26B-A4B with several chats. We have not measured how fast it is without it.

¹ Level: the ranges of the runs overlap.

² llama.cpp in its faster setting (without draft). Level: the ranges of the runs overlap.

³ Accuracy check with 128 texts and one slot, the reference is the unrounded calculation of the same file; the 16K part will follow. Corrected on 23 Dec 2026 with the computation of 0.1.0-beta.12: paired per text, Delta minus llama.cpp −0.004 (95%: −0.021 to +0.013), no proven difference. The struck-through values come from a development build of 12 Dec 2026.

**Qwen4 with vision part against Basalt** in its own format (bf16 with NVFP4 experts, K/V int8). The app does not
offer Delta's NVFP4 line for the RTX 50 yet ([Known limitations](KNOWN_LIMITATIONS.md)).

Conditions: Basalt commit 9c51e137 (`v0.6.2-560-g9c51e137`, 4 Dec 2026, from github.com/jesdga95/basalt, built
ourselves on Windows); Qwen4-35B-A3B as a Basalt package from the bf16 weights with Basalt's own NVFP4 experts,
K/V int8, MTP draft as default. Delta: server of 0.1.0-beta.8 on the same line with NVFP4 experts. RTX 5090 with a
power limit of 400 W, PCIe Gen5 x16, driver 621.40, Windows; both programs on the same CPU half (16 logical cores).
Measured alternately on 18 Dec 2026, median of 3 runs, all rows valid. Across all 17 rows Delta is ahead in 15, level in two (prefill 128K; finished answer 16K, measured again on 19 Dec 2026 for 0.1.0-beta.10).

<table>
<thead><tr><th align="left" width="400">Discipline</th><th align="right" width="140">Delta-HydraGen</th><th align="right" width="140">Basalt</th><th align="right" width="140">Factor</th></tr></thead>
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

Delta-HydraGen only: the RTX 5090 without a power limit (600 W) against the same measurement at 400 W, measured on
18 Dec 2026 with the server of 0.1.0-beta.8, median of 3 runs. The comparisons with llama.cpp and Basalt above apply
at 400 W.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-full-power-en-dark.svg">
  <img alt="Bar chart: how much faster Delta-HydraGen is on the RTX 5090 at 600 W than at 400 W, Delta only. From +2 % (Writing, 1 agent, with draft (tok/s)) to +27 % (Prefill 64K (tok/s))." src="chart-full-power-en-light.svg" width="100%">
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

**Earlier single values (17 Dec 2026)**

- **Default model fully on the GPU: ≈ 450 tok/s.** Qwen4-35B-A3B Uncensored by huihui-ai (UD-IQ4_XS) on an RTX 5090
  (400 W), measured the way the app starts it (17 Dec 2026).
- **Tools with the default model: 9 of 9.** Live tool test through the app on an RTX A4000 (Windows) and on an
  RTX 4070 Ti (Linux) (17 Dec 2026).

**Highlights**

- **Qwen4 with only 10 GB.** Comparison withdrawn. Reason and new values: [benchmarks](BENCHMARKS.md), table 1.2. <s>Qwen4 with only 10 GB: 5.2×. UD-Q3_K_XL on an RTX 4070 Ti limited to 10,240 MiB (Linux): 113.8 instead of
  22.0 tok/s with llama.cpp and the same file.</s>
- **Qwen4 on 12 GB.** Comparison withdrawn. Reason and new values: [benchmarks](BENCHMARKS.md), table 1.2. <s>Qwen4 on 12 GB: 5.0×. UD-Q3_K_XL on an RTX 4070 Ti with 12 GB (Linux): 119.9 instead of 23.8 tok/s.</s>
- **Gemma 4 26B on real 8 and 10 GB GPUs.** Comparison withdrawn (reason: [benchmarks](BENCHMARKS.md), table 1.2). <s>Gemma 4 26B on real 8 and 10 GB GPUs: 1.7×. RTX 4070 Ti limited to 8,192 or 10,240 MiB (Linux): 39.6 or
  46.4 instead of 22.8 or 31.1 tok/s.</s>
- **Drafting without side effects: 24 of 24.** With MTP drafting, answers of Qwen4-35B-A3B at T 0 are identical to those without
  drafting (llama.cpp: 12 of 24).
- **Not just Blackwell: RTX 30, 40, 50.** Basalt runs only on NVIDIA Blackwell; Delta also runs on RTX 30 and 40,
  tested on RTX A4000 and RTX 4070 Ti, on Windows and Linux.

More highlights, each with its conditions: [Benchmarks](BENCHMARKS.md).

## Known limitations

The most important ones; the full list is in [Known limitations](KNOWN_LIMITATIONS.md).

- NVIDIA RTX 30, 40 and 50 and their professional cards are supported locally. So are the Intel Arc Pro B70 (Linux) and
  the NVIDIA DGX Spark (Linux on ARM); other Intel cards still need hardware approval. macOS and AMD are
  planned.
- Delta holds one model at a time; switching restarts the server.
- Models marked “Not optimized” run on llama.cpp on Windows and are slower than optimized ones. Gemma 4 and Muse
  Glimmer 1.5 30B understand images in Delta.
- **Linux, no llama.cpp included:** in 0.1.0-beta.13, the app includes llama.cpp only on Windows. On Linux, only models
  that Delta's own server can compute will start.
- Qwen3.6-12B has no tools; for Muse Glimmer 1.5 30B they are not approved yet and therefore off.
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
