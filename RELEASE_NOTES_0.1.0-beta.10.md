# Delta HydraGen 0.1.0-beta.10 – release notes

[Deutsch](RELEASE_NOTES_0.1.0-beta.10.de.md)

Pre-release, 20 December 2026. App and server are updated together; the included server version is shown under
“About Delta HydraGen”. All changes since the first test version are in the [changelog](CHANGELOG.md).

## New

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

  **Withdrawn on 23 Dec 2026:** the comparisons with llama.cpp in this item. llama.cpp ran here without expert cache and without a draft. The comparison is withdrawn and will be measured again.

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

## Fixed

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

## Server (included)

- **Check and start agree:** with very tight graphics memory the server starts without the draft (MTP); the check now
  says so correctly beforehand. For Gemma 4 31B the context recommendation matches the actual start.
- **Faster with long prompts:** the finished answer after a 16,000-token prompt arrives about 3 % sooner on the RTX 5090 (Qwen4-35B-A3B with vision part, NVFP4 experts, 16K prompt).
- **Gemma 4 26B-A4B on slowly connected cards:** no longer switches to llama.cpp; it stays on Delta, with the CPU
  path where the connection is slower than 5 GB/s. On cards with 16 GB the recommended context is therefore larger.
- Answers unchanged.

## Known

- Linux needs a keyring (Secret Service, for example `gnome-keyring`) to store license key and tokens.
- Second graphics card: experimental and off by default; with two cards tested on Windows only.
- Gemma 4 26B-A4B on slowly connected cards: with several chats at once after a short prompt llama.cpp is faster
  (RTX A4000, 4 chats: 56.6 against 91.3 tok/s). With a very large context on cards with 16 GB or less, more experts are
  in system memory and Delta writes more slowly.
- With Gemma 4 and an image on cards with little graphics memory the first word comes slightly later than with llama.cpp; the answer as a whole is as fast or faster.
- If you are two versions behind (for example 0.1.0-beta.8): first choose “Check now” under Settings → General →
  Updates or restart the app, then “Update now”. Fixed in 0.1.0-beta.11.

## Feedback

swissgiant@deltahydragen.com
