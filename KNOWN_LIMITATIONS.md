# Known limitations

[Deutsch](KNOWN_LIMITATIONS.de.md)

Delta HydraGen 0.1.0-beta.11 is a pre-release. The following is known; feedback on it still helps
([Feedback](FEEDBACK.md)).

## Hardware and system

- Only NVIDIA graphics cards with compute capability 8.6, 8.9 or 12.0 (RTX 30, RTX 40, RTX 50 and the professional
  cards of these generations). Without a suitable card the app starts, but no model does. AMD and Intel graphics
  cards are not supported yet – planned, see [Outlook](#outlook).
- Only Windows (x64) and Linux (x86_64); macOS not yet – planned, see [Outlook](#outlook). On Linux the installation is checked on Ubuntu 22.04, 24.04 and
  26.04, not on other distributions.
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

## Models

- GGUF files only. The app marks architectures that Delta does not support.
- One model at a time; switching restarts the server.
- Models marked “Not optimized” run on the included llama.cpp and are slower than optimized ones. Gemma 4 runs on Delta;
  Gemma 4 now also understands images in Delta (E2B, E4B, 12B, 26B-A4B, 31B).
- Qwen3.8-27B and Gemma 4 31B need about 24 GB of graphics memory.
- Qwen3.6-12B gets no tools; all other models in the catalog do.
- A context you set yourself is limited to what fits safely on the graphics card. If the system memory is not enough
  for the configured context, Delta starts with a smaller context and says so.
- Only models with an image part understand images (“Reads images”). On cards with about 16 GB (e.g. RTX 4080,
  RTX 5080, RTX A4000) a model with draft (MTP) writes about a third slower with images turned on; the model list offers
  “Images on” or “Images off” there.
- The very first start with a new model file takes longer because Delta checks the file once for flipped bits: for
  Qwen4-35B-A3B on the RTX 5090 about 20 s instead of about 5 s. From the second start on this no longer applies.
- In the first seconds after start, Delta fills its expert store in the background on cards with less than 32 GB. A
  very long prompt sent during this time shows its first word later than usual. After about 15 seconds the store is
  full.
- If the same card also drives the display, Delta can turn off the draft (MTP) with many requests at once so that
  everything fits on the card; several agents at once then write more slowly in total. A single chat is not affected.
  Figures are in the [benchmarks](BENCHMARKS.md).
- The app does not offer Delta's NVFP4 line for the RTX 50 yet, see [Outlook](#outlook).
- Gemma 4 26B-A4B on slowly connected cards: with several chats at once after a
  short prompt llama.cpp is faster (RTX A4000, 4 chats: 56.6 against 91.3 tok/s). With a very large context on cards
  with 16 GB or less, more experts are in system memory and Delta writes more slowly.
- With Gemma 4 and an image on cards with little graphics memory the first word comes slightly later than with llama.cpp; the answer as a whole is as fast or faster.

## Benchmarks

- The comparisons in the [benchmarks](BENCHMARKS.md) were measured on an RTX 5090 limited to 400 W. Delta's own values for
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

- The API is reachable from this computer only (127.0.0.1) and has no keys; access from the network is not available
  yet.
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
- NVFP4 for the RTX 50 follows after 0.1.0.
- Apple Silicon (Mac), AMD graphics cards and Intel graphics cards are planned, with no date yet.
