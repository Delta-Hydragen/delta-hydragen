# Delta HydraGen 0.1.0-beta.9 – release notes

[Deutsch](RELEASE_NOTES_0.1.0-beta.9.de.md)

Pre-release, 19 December 2026. App and server are updated together; the included server version is shown under
“About Delta HydraGen”. All changes since the first test version are in the [changelog](CHANGELOG.md).

## New

- Web search and “Read page” are much quieter: you can allow a website once with “Allow ‹website› in this chat”, even
  after the chat has read files. Addresses from search results and from pages already read no longer need a
  confirmation. Addresses the model puts together itself are not fetched.
- More reliable search: identical searches come from the cache for 15 minutes, each provider gets a minimum gap, and
  when a provider hits its limit the same search goes to the next one in line. The settings show the order and whether a
  provider is currently throttling; your own key (for example Brave or Tavily) makes search more reliable.
- Language: on first start the app uses your system language if it is one of the ten languages, otherwise English. You
  can change it in the settings as before.
- Updates: the app checks for updates at startup and then every hour (can be switched off as before).

## Fixed

- Faster llama.cpp fallback: when a model runs on llama.cpp, the app now puts more experts on cards with little graphics
  memory (the embedding table of some Qwen4 files no longer counts). This writes noticeably faster than before.
- Starting next to other programs on the card: if the server refuses the requested context, the app restarts once with
  the context the server suggests and tells you.
- “Read page” no longer gives up on large PDFs after 10 seconds; it uses the time of the tool.
- After a missing page (404) the model no longer guesses other addresses on the same website; after three failed
  attempts in one answer it stops.
- Searches per answer are limited (two per step, four per answer) so no provider runs into its limit.

## Server (included)

- Starting next to other programs on the card: with memory already in use, the server now places the experts the same
  way the check does and starts where it used to refuse from about 10 GB of foreign load.
- With memory already in use, the check now calculates like the server and suggests a context that fits when the
  requested one is too large.
- Answers unchanged.

## Known

- The programs are not signed yet (SmartScreen notice on Windows).
- Gemma 4 still runs on llama.cpp in the app.
- This is a pre-release for testing. Until the launch with version 0.1.0, the placeholder in [LICENSE](LICENSE)
  applies.

## Feedback

swissgiant@deltahydragen.com
