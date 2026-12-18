# Feedback

[Deutsch](RUECKMELDUNG.de.md)

Thank you for testing. Bugs, questions and wishes about Delta HydraGen 0.1.0-beta.8:

Please report them as an [issue](../../issues), one issue per topic. Check first whether the topic already exists; if
so, add to it. Everything you write there is visible to everyone invited to this repository.

Otherwise you can reach the project at [swissgiant@deltahydragen.com](mailto:swissgiant@deltahydragen.com).

## What a good report contains

| Detail | Where to find it |
| --- | --- |
| Version of app and server | Settings → General, “About Delta HydraGen”: version of the app and of the Delta HydraGen Server. Or tray menu → “About Delta HydraGen”. |
| System | Windows 10 or 11 with build (`winver`), or Linux distribution and version; on Linux also `.deb` or AppImage |
| Graphics card, driver, system memory | “Bench” page (Hardware and benchmark) or `nvidia-smi` |
| Model | Name and file, e.g. `Qwen4-35B-A3B-UD-Q4_K_XL`; downloaded in the app or your own file |
| Steps | What you did, what you expected, what happened. Precise enough that someone can reproduce it. |
| Screenshot | For error messages, with “Details” expanded |
| Server log | Settings → turn on “Expert mode” → tab “Expert” → “Server log” → copy. Helpful when a model does not start, stops or hangs. |
| With tools or MCP servers | Which tool or which MCP server (program or address, without keys), and the server's “Log” from Settings → Tools → “MCP servers” |
| With Claude Code or other programs | Program and version, the environment variables you set and, if possible, the program's error message |

Template to copy:

```text
Version app / server:
System:
Graphics card, driver, system memory:
Model (file):
Steps:
Expected:
Happened:
```

**Check before sending:** the log and screenshots can show paths with your user name, file names and content from
chats. Cut what nobody should see, never include keys or tokens, and do not attach confidential files.
