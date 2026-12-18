# Delta HydraGen 0.1.0-beta.8 – release notes

[Deutsch](RELEASE_NOTES_0.1.0-beta.8.de.md)

Pre-release, 18 December 2026. App and server are updated together; the included server version is shown under
“About Delta HydraGen”. All changes since the first test version are in the [changelog](CHANGELOG.md).

## New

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

## Fixed

- Tools and web search are now active on first start on cards with 10 to 16 GB as well (in beta.7 only from 24 GB).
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

## Server (included)

- Reports exactly what it had to cut because graphics memory was tight, and why (the basis of the warning in the app).
- Idle desktop memory no longer counts as used; with a heavily used desktop, large models write at full speed again.
- More Qwen4 files run directly on Delta.
- On 16 GB cards Qwen4 models write faster (RTX A4000, Qwen4-35B-A3B in the huihui-ai variant with the app's
  settings: 29 instead of 23 tokens/s).

## Known

- The programs are not signed yet (SmartScreen notice on Windows).
- This is a pre-release for testing. Until the launch with version 0.1.0, the placeholder in [LICENSE](LICENSE)
  applies.

## Feedback

swissgiant@deltahydragen.com
