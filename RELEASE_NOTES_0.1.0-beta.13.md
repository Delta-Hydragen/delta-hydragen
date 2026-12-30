# Delta-HydraGen 0.1.0-beta.13 – Release notes

[Deutsch](RELEASE_NOTES_0.1.0-beta.13.de.md)

Pre-release. App and server are updated together; the included server version is shown under “About Delta HydraGen”. All
changes since the first test version are in the [changelog](CHANGELOG.md).

## New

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
  under [Known](#known).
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

## Fixed

- **Many large images no longer lock a chat:** every message sends all images of the chat again, and the server accepts
  at most 32 MiB per request. Until now a chat could be locked after about two times eight large photos, even for plain
  text. Now the oldest images are left out first, then those from the project knowledge; the newest eight are always
  sent.

## Server (included)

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

## Speed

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

## Known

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

## Feedback

swissgiant@deltahydragen.com
