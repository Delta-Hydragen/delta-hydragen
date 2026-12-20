# Delta HydraGen 0.1.0-beta.11 – Release notes

[Deutsch](RELEASE_NOTES_0.1.0-beta.11.de.md)

Pre-release, 20 December 2026. App and server are updated together; the included server version is shown under
“About Delta HydraGen”. All changes since the first test version are in the [changelog](CHANGELOG.md).

## New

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

## Fixed

- **Updating across two versions:** if you are two versions behind (for example 0.1.0-beta.9), the update is now
  offered directly.
- **“of which image part” for Gemma 4:** now shows the room the image part needs on the card (Gemma 4 12B: 0.3 instead
  of 0.8 GiB); what “images off” saves is shown separately.
- **Context shown for Gemma 4 12B and 31B:** the value shown before the start now counts the draft (MTP) like the
  server; before, it often showed a smaller context without draft.
- **Linux:** the server part (server package, `.deb`, AppImage) now also contains the license text (EULA 1.0) instead
  of a placeholder.
- **usage:** the number of written tokens is now correct (inserted tokens were missing before).

## Server (included)

- Gemma 4 E2B and E4B compute on Delta instead of llama.cpp (text and images); their answers are therefore no longer
  bit for bit those of llama.cpp, but equally good in the checks. All other text paths compute bit for bit as in
  0.1.0-beta.10.

## Known

- Linux needs a keyring (Secret Service, for example `gnome-keyring`) to store license keys and tokens.
- Second graphics card: experimental and off by default; with two cards only checked on Windows.
- Gemma 4 26B-A4B on slowly connected cards: with several chats at once llama.cpp is faster after a short prompt.
- With Gemma 4 and an image on cards with little graphics memory the first word comes slightly later than with
  llama.cpp; the whole answer is as fast or faster. With E4B and E2B on an RTX A4000 the first word after a
  large image comes at 0.93–0.96× the speed; writing afterwards is faster (section 1.9).

## Feedback

swissgiant@deltahydragen.com
