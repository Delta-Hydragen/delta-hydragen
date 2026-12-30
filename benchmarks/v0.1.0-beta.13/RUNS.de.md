# Läufe 0.1.0-beta.13 – Bedingungen je Lauf

[English](RUNS.md)

Das Vorgehen steht in [MEASUREMENT_PROTOCOL.de.md](../../MEASUREMENT_PROTOCOL.de.md), Abschnitt 12. Diese Seite nennt nur die Bedingungen je Lauf.

**Lauf-Kennungen.** Jede Zeile der Tabellen in [README.de.md](README.de.md) nennt den Lauf, aus dem sie stammt. Eine Kennung besteht aus `R`, der Karte und einer zweistelligen Nummer je Karte. Sie ist fest: Sie wird nie neu nummeriert oder wiederverwendet, und ein zurückgezogener Lauf behält seine Kennung mit einem Vermerk. Die Nummern setzen die von 0.1.0-beta.12 fort (zuletzt R-5090-12 und R-A4000-08); die DGX Spark beginnt bei R-GB10-01, die RTX PRO 6000 bei R-PRO6000-01; die RTX 4070 Ti setzt bei R-4070TI-13 fort.

**Befehlszeilen** (ohne Pfade, Host und Port; beide Programme lesen dieselbe zweiteilige GGUF-Datei, genannt ist der erste Teil):

- Delta-HydraGen, RTX 5090, RTX A4000, RTX PRO 6000 und RTX 4070 Ti: `delta-hydragen-server serve --model Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf -np 1 --entwurf-mtp mtp-Qwen4-35B-A3B-Q8_0.gguf -c 32768 --alias model`
- llama.cpp, RTX 5090, RTX A4000 und RTX PRO 6000: `llama-server -m Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf -np 1 -ngl auto --spec-type draft-mtp --spec-draft-model mtp-Qwen4-35B-A3B-Q8_0.gguf --spec-draft-ngl auto --no-cache-prompt -c 32768 --alias model`
- llama.cpp, RTX A4000 ab R-A4000-21 und RTX 4070 Ti: dasselbe mit `--moe-cache-fit` (sein Expertencache).
- Auf der DGX Spark dasselbe ohne `-c 32768` (beide Programme mit ihrem vorgegebenen Kontext).

## Läufe

### R-GB10-01

Prefill 2K · NVIDIA DGX Spark (GB10) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 2036/2035 Tokens, je Lauf ein eigener (sha256 Lauf 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, Lauf 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 3 237 / 3 308 (Mittel 3 273); llama.cpp 2 113 / 2 096 (Mittel 2 105); Faktor 1,56×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 21/28, llama.cpp 26/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 00:06:33–00:07:27, llama.cpp 00:07:33–00:08:26.
- Störungen: keine bekannt; beide Programme liefen allein auf dem Rechner, nacheinander. Die Messung begann gut eine Minute nach dem Ende des Bauens (Last 4,8 zu Beginn, 1,9 am Ende).
- Rohdaten: [qwen4-gb10.csv](qwen4-gb10.csv), Zeilen mit `run` = `R-GB10-01` (2 Läufe × 2 Programme).

### R-GB10-02

Prefill 16K · NVIDIA DGX Spark (GB10) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 16041/16038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, Lauf 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 3 862 / 3 854 (Mittel 3 858); llama.cpp 2 358 / 2 405 (Mittel 2 381); Faktor 1,62×.
- Antworten: Ausgabetokens Delta 13/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 16/28, llama.cpp 25/33.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 00:06:33–00:07:27, llama.cpp 00:07:33–00:08:26.
- Störungen: keine bekannt; beide Programme liefen allein auf dem Rechner, nacheinander. Die Messung begann gut eine Minute nach dem Ende des Bauens (Last 4,8 zu Beginn, 1,9 am Ende).
- Rohdaten: [qwen4-gb10.csv](qwen4-gb10.csv), Zeilen mit `run` = `R-GB10-02` (2 Läufe × 2 Programme).

### R-GB10-03

Schreiben nach 1K · NVIDIA DGX Spark (GB10) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 1080 Tokens, je Lauf ein eigener (sha256 Lauf 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, Lauf 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 124,8 / 123,6 (Mittel 124,2); llama.cpp 96,4 / 94,2 (Mittel 95,3); Faktor 1,30×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 22/24, llama.cpp 26/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 00:06:33–00:07:27, llama.cpp 00:07:33–00:08:26.
- Störungen: keine bekannt; beide Programme liefen allein auf dem Rechner, nacheinander. Die Messung begann gut eine Minute nach dem Ende des Bauens (Last 4,8 zu Beginn, 1,9 am Ende).
- Rohdaten: [qwen4-gb10.csv](qwen4-gb10.csv), Zeilen mit `run` = `R-GB10-03` (2 Läufe × 2 Programme).

### R-GB10-04

Schreiben nach 8K · NVIDIA DGX Spark (GB10) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 8038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, Lauf 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 88,5 / 90,9 (Mittel 89,7); llama.cpp 81,1 / 93,6 (Mittel 87,3); Faktor 1,03×.
- Antworten: Ausgabetokens Delta 13/18, llama.cpp 13/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 16/28, llama.cpp 21/27.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 00:06:33–00:07:27, llama.cpp 00:07:33–00:08:26.
- Störungen: keine bekannt; beide Programme liefen allein auf dem Rechner, nacheinander. Die Messung begann gut eine Minute nach dem Ende des Bauens (Last 4,8 zu Beginn, 1,9 am Ende).
- Rohdaten: [qwen4-gb10.csv](qwen4-gb10.csv), Zeilen mit `run` = `R-GB10-04` (2 Läufe × 2 Programme).

### R-5090-13

Prefill 2K · RTX 5090 · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 2036/2035 Tokens, je Lauf ein eigener (sha256 Lauf 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, Lauf 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 11 956 / 12 896 (Mittel 12 426); llama.cpp 5 607 / 5 790 (Mittel 5 698); Faktor 2,18×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 19/29, llama.cpp 26/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 00:07:42–00:08:54, llama.cpp 00:09:15–00:09:56.
- Störungen: Der Delta-Lauf auf der RTX A4000 im selben Rechner (00:07:44–00:10:01) überlappte mit den Läufen beider Programme auf dieser Karte, auf denselben Prozessoren 16 bis 31. Während des Delta-Laufs belegten andere Programme bis etwa 4 logische Prozessoren des Rechners (vor allem die Windows-Oberfläche).
- Rohdaten: [qwen4-rtx-5090.csv](qwen4-rtx-5090.csv), Zeilen mit `run` = `R-5090-13` (2 Läufe × 2 Programme).

### R-5090-14

Prefill 16K · RTX 5090 · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 16041/16038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, Lauf 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 16 143 / 16 842 (Mittel 16 492); llama.cpp 7 691 / 7 743 (Mittel 7 717); Faktor 2,14×.
- Antworten: Ausgabetokens Delta 13/13, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 13/23, llama.cpp 24/33.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 00:07:42–00:08:54, llama.cpp 00:09:15–00:09:56.
- Störungen: Der Delta-Lauf auf der RTX A4000 im selben Rechner (00:07:44–00:10:01) überlappte mit den Läufen beider Programme auf dieser Karte, auf denselben Prozessoren 16 bis 31. Während des Delta-Laufs belegten andere Programme bis etwa 4 logische Prozessoren des Rechners (vor allem die Windows-Oberfläche).
- Rohdaten: [qwen4-rtx-5090.csv](qwen4-rtx-5090.csv), Zeilen mit `run` = `R-5090-14` (2 Läufe × 2 Programme).

### R-5090-15

Schreiben nach 1K · RTX 5090 · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 1080 Tokens, je Lauf ein eigener (sha256 Lauf 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, Lauf 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 488,1 / 486,0 (Mittel 487,1); llama.cpp 237,2 / 232,0 (Mittel 234,6); Faktor 2,08×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 21/27, llama.cpp 25/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 00:07:42–00:08:54, llama.cpp 00:09:15–00:09:56.
- Störungen: Der Delta-Lauf auf der RTX A4000 im selben Rechner (00:07:44–00:10:01) überlappte mit den Läufen beider Programme auf dieser Karte, auf denselben Prozessoren 16 bis 31. Während des Delta-Laufs belegten andere Programme bis etwa 4 logische Prozessoren des Rechners (vor allem die Windows-Oberfläche).
- Rohdaten: [qwen4-rtx-5090.csv](qwen4-rtx-5090.csv), Zeilen mit `run` = `R-5090-15` (2 Läufe × 2 Programme).

### R-5090-16

Schreiben nach 8K · RTX 5090 · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 8038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, Lauf 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 395,3 / 368,7 (Mittel 382,0); llama.cpp 223,0 / 198,6 (Mittel 210,8); Faktor 1,81×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 19/29, llama.cpp 24/33.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 00:07:42–00:08:54, llama.cpp 00:09:15–00:09:56.
- Störungen: Der Delta-Lauf auf der RTX A4000 im selben Rechner (00:07:44–00:10:01) überlappte mit den Läufen beider Programme auf dieser Karte, auf denselben Prozessoren 16 bis 31. Während des Delta-Laufs belegten andere Programme bis etwa 4 logische Prozessoren des Rechners (vor allem die Windows-Oberfläche).
- Rohdaten: [qwen4-rtx-5090.csv](qwen4-rtx-5090.csv), Zeilen mit `run` = `R-5090-16` (2 Läufe × 2 Programme).

### R-A4000-21

Prefill 2K · RTX A4000 (16 GB) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge und mit seinem Expertencache (`--moe-cache-fit`). Dieselben Modelldateien.
- Prompt: 2036/2035 Tokens, je Lauf ein eigener (sha256 Lauf 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, Lauf 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 462 / 505 (Mittel 483); llama.cpp 404 / 433 (Mittel 418); Faktor 1,16×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 0/0, llama.cpp 26/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 04:02:33–04:04:12, llama.cpp 04:04:26–04:05:54.
- Störungen: keine auf den Karten; beide Programme über die Kartenschlange, nacheinander, kein anderer Lauf der Schlange zur selben Zeit. Windows Defender belegte während der Läufe bis etwa 3 logische Prozessoren des Rechners (die Schlange führte beide Läufe als gültig).
- Entwurf: Delta schrieb in diesem Lauf ohne Entwurf (0 vorgeschlagen). Das Modell passt nicht auf die Karte; Delta hielt 3829 von 10 240 Experten (37 %) auf der Karte bei 1,7 GB/s aus dem Hauptspeicher und schaltet den Entwurf in diesem Fall nach eigener Regel ab.
- Einstellung von llama.cpp: `--moe-cache-fit` wählte alle Experten auf dem Prozessor (`-cmoe`), einen Cache von 7270 MiB auf der Karte (45 % der Experten), Lademodus none, 16 Fäden, Stück 8192.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-21` (2 Läufe × 2 Programme).

### R-A4000-22

Prefill 16K · RTX A4000 (16 GB) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge und mit seinem Expertencache (`--moe-cache-fit`). Dieselben Modelldateien.
- Prompt: 16041/16038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, Lauf 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 1 253 / 1 551 (Mittel 1 402); llama.cpp 1 337 / 1 357 (Mittel 1 347); Faktor 1,04×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 0/0, llama.cpp 22/36.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 04:02:33–04:04:12, llama.cpp 04:04:26–04:05:54.
- Störungen: keine auf den Karten; beide Programme über die Kartenschlange, nacheinander, kein anderer Lauf der Schlange zur selben Zeit. Windows Defender belegte während der Läufe bis etwa 3 logische Prozessoren des Rechners (die Schlange führte beide Läufe als gültig).
- Entwurf: Delta schrieb in diesem Lauf ohne Entwurf (0 vorgeschlagen). Das Modell passt nicht auf die Karte; Delta hielt 3829 von 10 240 Experten (37 %) auf der Karte bei 1,7 GB/s aus dem Hauptspeicher und schaltet den Entwurf in diesem Fall nach eigener Regel ab.
- Einstellung von llama.cpp: `--moe-cache-fit` wählte alle Experten auf dem Prozessor (`-cmoe`), einen Cache von 7270 MiB auf der Karte (45 % der Experten), Lademodus none, 16 Fäden, Stück 8192.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-22` (2 Läufe × 2 Programme).

### R-A4000-23

Schreiben nach 1K · RTX A4000 (16 GB) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge und mit seinem Expertencache (`--moe-cache-fit`). Dieselben Modelldateien.
- Prompt: 1080 Tokens, je Lauf ein eigener (sha256 Lauf 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, Lauf 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 42,1 / 42,2 (Mittel 42,1); llama.cpp 35,2 / 39,2 (Mittel 37,2); Faktor 1,13×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 0/0, llama.cpp 24/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 04:02:33–04:04:12, llama.cpp 04:04:26–04:05:54.
- Störungen: keine auf den Karten; beide Programme über die Kartenschlange, nacheinander, kein anderer Lauf der Schlange zur selben Zeit. Windows Defender belegte während der Läufe bis etwa 3 logische Prozessoren des Rechners (die Schlange führte beide Läufe als gültig).
- Entwurf: Delta schrieb in diesem Lauf ohne Entwurf (0 vorgeschlagen). Das Modell passt nicht auf die Karte; Delta hielt 3829 von 10 240 Experten (37 %) auf der Karte bei 1,7 GB/s aus dem Hauptspeicher und schaltet den Entwurf in diesem Fall nach eigener Regel ab.
- Einstellung von llama.cpp: `--moe-cache-fit` wählte alle Experten auf dem Prozessor (`-cmoe`), einen Cache von 7270 MiB auf der Karte (45 % der Experten), Lademodus none, 16 Fäden, Stück 8192.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-23` (2 Läufe × 2 Programme).

### R-A4000-24

Schreiben nach 8K · RTX A4000 (16 GB) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge und mit seinem Expertencache (`--moe-cache-fit`). Dieselben Modelldateien.
- Prompt: 8038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, Lauf 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 37,3 / 39,2 (Mittel 38,3); llama.cpp 38,1 / 43,3 (Mittel 40,7); Faktor 0,94×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 0/0, llama.cpp 25/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 04:02:33–04:04:12, llama.cpp 04:04:26–04:05:54.
- Störungen: keine auf den Karten; beide Programme über die Kartenschlange, nacheinander, kein anderer Lauf der Schlange zur selben Zeit. Windows Defender belegte während der Läufe bis etwa 3 logische Prozessoren des Rechners (die Schlange führte beide Läufe als gültig).
- Entwurf: Delta schrieb in diesem Lauf ohne Entwurf (0 vorgeschlagen). Das Modell passt nicht auf die Karte; Delta hielt 3829 von 10 240 Experten (37 %) auf der Karte bei 1,7 GB/s aus dem Hauptspeicher und schaltet den Entwurf in diesem Fall nach eigener Regel ab.
- Einstellung von llama.cpp: `--moe-cache-fit` wählte alle Experten auf dem Prozessor (`-cmoe`), einen Cache von 7270 MiB auf der Karte (45 % der Experten), Lademodus none, 16 Fäden, Stück 8192.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-24` (2 Läufe × 2 Programme).

## Frühere Läufe auf der RTX A4000 (llama.cpp ohne Expertencache; nicht mehr in der Tabelle)

Gemessen um 00:07 mit dem Delta-Server vom 29.12.2026. In der Tabelle ersetzt durch R-A4000-21 bis R-A4000-24 (llama.cpp mit seinem Expertencache). Die Schreibwerte von llama.cpp aus R-A4000-11 und R-A4000-12 sind der Vergleich mit llama.cpp ohne Cache (README, Fussnote ⁴); die Delta-Werte sind der Bezug der Kontrollläufe unten.

### R-A4000-09

Prefill 2K · RTX A4000 (16 GB) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 2036/2035 Tokens, je Lauf ein eigener (sha256 Lauf 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, Lauf 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 465 / 506 (Mittel 485); llama.cpp 204 / 208 (Mittel 206); Faktor 2,35×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 0/0, llama.cpp 26/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 00:07:44–00:10:01, llama.cpp 00:10:01–00:13:59.
- Störungen: Der Delta-Lauf überlappte mit den Läufen beider Programme auf der RTX 5090 im selben Rechner (dieselben Prozessoren 16 bis 31); der llama.cpp-Lauf lief allein.
- Entwurf: Delta schrieb in diesem Lauf ohne Entwurf (0 vorgeschlagen). Das Modell passt nicht auf die Karte; Delta hielt 3829 von 10 240 Experten (37 %) auf der Karte bei 3,1 GB/s aus dem Hauptspeicher und schaltet den Entwurf in diesem Fall nach eigener Regel ab.
- Einstellung von llama.cpp: Mit `-ngl auto` hielt es einen Teil der Experten auf dem Prozessor, ohne seinen Expertencache (`--moe-cache-mib`, aus, solange er nicht gesetzt ist). Zum Lesen des Prompts ist das auf dieser Karte nicht seine schnellste Einstellung; diese Läufe stehen deshalb nicht mehr in der Tabelle.
- In der Tabelle: nein.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-09` (2 Läufe × 2 Programme).

### R-A4000-10

Prefill 16K · RTX A4000 (16 GB) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 16041/16038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, Lauf 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 1 254 / 1 547 (Mittel 1 401); llama.cpp 295 / 295 (Mittel 295); Faktor 4,75×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 0/0, llama.cpp 24/33.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 00:07:44–00:10:01, llama.cpp 00:10:01–00:13:59.
- Störungen: Der Delta-Lauf überlappte mit den Läufen beider Programme auf der RTX 5090 im selben Rechner (dieselben Prozessoren 16 bis 31); der llama.cpp-Lauf lief allein.
- Entwurf: Delta schrieb in diesem Lauf ohne Entwurf (0 vorgeschlagen). Das Modell passt nicht auf die Karte; Delta hielt 3829 von 10 240 Experten (37 %) auf der Karte bei 3,1 GB/s aus dem Hauptspeicher und schaltet den Entwurf in diesem Fall nach eigener Regel ab.
- Einstellung von llama.cpp: Mit `-ngl auto` hielt es einen Teil der Experten auf dem Prozessor, ohne seinen Expertencache (`--moe-cache-mib`, aus, solange er nicht gesetzt ist). Zum Lesen des Prompts ist das auf dieser Karte nicht seine schnellste Einstellung; diese Läufe stehen deshalb nicht mehr in der Tabelle.
- In der Tabelle: nein.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-10` (2 Läufe × 2 Programme).

### R-A4000-11

Schreiben nach 1K · RTX A4000 (16 GB) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 1080 Tokens, je Lauf ein eigener (sha256 Lauf 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, Lauf 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 42,1 / 41,6 (Mittel 41,9); llama.cpp 67,4 / 58,1 (Mittel 62,8); Faktor 0,67×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 0/0, llama.cpp 24/33.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 00:07:44–00:10:01, llama.cpp 00:10:01–00:13:59.
- Störungen: Der Delta-Lauf überlappte mit den Läufen beider Programme auf der RTX 5090 im selben Rechner (dieselben Prozessoren 16 bis 31); der llama.cpp-Lauf lief allein.
- Entwurf: Delta schrieb in diesem Lauf ohne Entwurf (0 vorgeschlagen). Das Modell passt nicht auf die Karte; Delta hielt 3829 von 10 240 Experten (37 %) auf der Karte bei 3,1 GB/s aus dem Hauptspeicher und schaltet den Entwurf in diesem Fall nach eigener Regel ab.
- Einstellung von llama.cpp: Mit `-ngl auto` hielt es einen Teil der Experten auf dem Prozessor, ohne seinen Expertencache (`--moe-cache-mib`, aus, solange er nicht gesetzt ist). Zum Lesen des Prompts ist das auf dieser Karte nicht seine schnellste Einstellung; diese Läufe stehen deshalb nicht mehr in der Tabelle.
- In der Tabelle: nein; die Werte von llama.cpp stehen in der Zeile «Schreiben nach 1K, llama.cpp ohne Expertencache».
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-11` (2 Läufe × 2 Programme).

### R-A4000-12

Schreiben nach 8K · RTX A4000 (16 GB) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 29.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 8038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, Lauf 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 37,3 / 39,2 (Mittel 38,3); llama.cpp 65,3 / 49,9 (Mittel 57,6); Faktor 0,66×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 0/0, llama.cpp 24/33.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 00:07:44–00:10:01, llama.cpp 00:10:01–00:13:59.
- Störungen: Der Delta-Lauf überlappte mit den Läufen beider Programme auf der RTX 5090 im selben Rechner (dieselben Prozessoren 16 bis 31); der llama.cpp-Lauf lief allein.
- Entwurf: Delta schrieb in diesem Lauf ohne Entwurf (0 vorgeschlagen). Das Modell passt nicht auf die Karte; Delta hielt 3829 von 10 240 Experten (37 %) auf der Karte bei 3,1 GB/s aus dem Hauptspeicher und schaltet den Entwurf in diesem Fall nach eigener Regel ab.
- Einstellung von llama.cpp: Mit `-ngl auto` hielt es einen Teil der Experten auf dem Prozessor, ohne seinen Expertencache (`--moe-cache-mib`, aus, solange er nicht gesetzt ist). Zum Lesen des Prompts ist das auf dieser Karte nicht seine schnellste Einstellung; diese Läufe stehen deshalb nicht mehr in der Tabelle.
- In der Tabelle: nein; die Werte von llama.cpp stehen in der Zeile «Schreiben nach 8K, llama.cpp ohne Expertencache».
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-12` (2 Läufe × 2 Programme).

## Kontrollläufe auf der RTX A4000 (nur Delta)

Auf der RTX A4000 schaltete Delta den Entwurf nach eigener Regel ab (Tabelle, Fussnote ³). Diese Läufe prüfen die Regel: R-A4000-13 bis R-A4000-16 mit erzwungenem Entwurf, R-A4000-17 bis R-A4000-20 eine Wiederholung der automatischen Einstellung mit Delta allein auf dem Rechner. Bau, Modelldateien, Prompts und Ziehen wie R-A4000-09 bis R-A4000-12; die Antworten aller drei Delta-Läufe waren Zeichen für Zeichen gleich.

### R-A4000-13

Prefill 2K · RTX A4000 (16 GB) · 30.12.2026 · Entwurf erzwungen

- Delta-HydraGen: derselbe Bau wie R-A4000-09 bis R-A4000-12 (Delta-Server vom 29.12.2026), Vorgaben plus `--mtp-weichen aus` (der Entwurf bleibt an, obwohl das Modell nicht auf die Karte passt).
- Prompts: dieselben wie in R-A4000-09, nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: 0).
- Werte (Tok/s, Prefill): 411 / 458 (Mittel 434); Delta mit der automatischen Einstellung desselben Baus (R-A4000-09): 485; Verhältnis 0,89×.
- Antworten: Ausgabetokens 18/18; Status 200 und natürliches Ende 2/2; Funktion richtig 2/2. Entwurf angenommen/vorgeschlagen: 22/24.
- Zeit (MEZ, der ganze Lauf über alle vier Zellen): 00:16:14–00:18:57.
- Störungen: keine auf den Karten; auf der RTX 5090 lief ausser der Anzeige nichts.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-13` (2 Läufe).

### R-A4000-14

Prefill 16K · RTX A4000 (16 GB) · 30.12.2026 · Entwurf erzwungen

- Delta-HydraGen: derselbe Bau wie R-A4000-09 bis R-A4000-12 (Delta-Server vom 29.12.2026), Vorgaben plus `--mtp-weichen aus` (der Entwurf bleibt an, obwohl das Modell nicht auf die Karte passt).
- Prompts: dieselben wie in R-A4000-10, nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: 0).
- Werte (Tok/s, Prefill): 979 / 1 183 (Mittel 1 081); Delta mit der automatischen Einstellung desselben Baus (R-A4000-10): 1 401; Verhältnis 0,77×.
- Antworten: Ausgabetokens 18/18; Status 200 und natürliches Ende 2/2; Funktion richtig 2/2. Entwurf angenommen/vorgeschlagen: 19/32.
- Zeit (MEZ, der ganze Lauf über alle vier Zellen): 00:16:14–00:18:57.
- Störungen: keine auf den Karten; auf der RTX 5090 lief ausser der Anzeige nichts.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-14` (2 Läufe).

### R-A4000-15

Schreiben nach 1K · RTX A4000 (16 GB) · 30.12.2026 · Entwurf erzwungen

- Delta-HydraGen: derselbe Bau wie R-A4000-09 bis R-A4000-12 (Delta-Server vom 29.12.2026), Vorgaben plus `--mtp-weichen aus` (der Entwurf bleibt an, obwohl das Modell nicht auf die Karte passt).
- Prompts: dieselben wie in R-A4000-11, nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: 0).
- Werte (Tok/s, Schreiben): 37,5 / 40,5 (Mittel 39,0); Delta mit der automatischen Einstellung desselben Baus (R-A4000-11): 41,9; Verhältnis 0,93×.
- Antworten: Ausgabetokens 18/18; Status 200 und natürliches Ende 2/2; Funktion richtig 2/2. Entwurf angenommen/vorgeschlagen: 22/24.
- Zeit (MEZ, der ganze Lauf über alle vier Zellen): 00:16:14–00:18:57.
- Störungen: keine auf den Karten; auf der RTX 5090 lief ausser der Anzeige nichts.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-15` (2 Läufe).

### R-A4000-16

Schreiben nach 8K · RTX A4000 (16 GB) · 30.12.2026 · Entwurf erzwungen

- Delta-HydraGen: derselbe Bau wie R-A4000-09 bis R-A4000-12 (Delta-Server vom 29.12.2026), Vorgaben plus `--mtp-weichen aus` (der Entwurf bleibt an, obwohl das Modell nicht auf die Karte passt).
- Prompts: dieselben wie in R-A4000-12, nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: 0).
- Werte (Tok/s, Schreiben): 22,6 / 27,6 (Mittel 25,1); Delta mit der automatischen Einstellung desselben Baus (R-A4000-12): 38,3; Verhältnis 0,66×.
- Antworten: Ausgabetokens 18/18; Status 200 und natürliches Ende 2/2; Funktion richtig 2/2. Entwurf angenommen/vorgeschlagen: 19/30.
- Zeit (MEZ, der ganze Lauf über alle vier Zellen): 00:16:14–00:18:57.
- Störungen: keine auf den Karten; auf der RTX 5090 lief ausser der Anzeige nichts.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-16` (2 Läufe).

### R-A4000-17

Prefill 2K · RTX A4000 (16 GB) · 30.12.2026 · Wiederholung allein, automatische Einstellung

- Delta-HydraGen: derselbe Bau und dieselbe Befehlszeile wie R-A4000-09 bis R-A4000-12 (automatische Einstellung: Entwurf auf dieser Karte aus).
- Prompts: dieselben wie in R-A4000-09, nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: 0).
- Werte (Tok/s, Prefill): 330 / 503 (Mittel 417); Delta mit der automatischen Einstellung desselben Baus (R-A4000-09): 485; Verhältnis 0,86×.
- Antworten: Ausgabetokens 18/18; Status 200 und natürliches Ende 2/2; Funktion richtig 2/2. Entwurf angenommen/vorgeschlagen: 0/0.
- Zeit (MEZ, der ganze Lauf über alle vier Zellen): 00:22:22–00:24:08 (der erste Versuch ab 00:18:57 war wegen fremder Last auf den Messkernen ungültig und wurde selbsttätig wiederholt).
- Störungen: keine auf den Karten; auf der RTX 5090 lief ausser der Anzeige nichts.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-17` (2 Läufe).

### R-A4000-18

Prefill 16K · RTX A4000 (16 GB) · 30.12.2026 · Wiederholung allein, automatische Einstellung

- Delta-HydraGen: derselbe Bau und dieselbe Befehlszeile wie R-A4000-09 bis R-A4000-12 (automatische Einstellung: Entwurf auf dieser Karte aus).
- Prompts: dieselben wie in R-A4000-10, nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: 0).
- Werte (Tok/s, Prefill): 1 449 / 1 580 (Mittel 1 514); Delta mit der automatischen Einstellung desselben Baus (R-A4000-10): 1 401; Verhältnis 1,08×.
- Antworten: Ausgabetokens 18/18; Status 200 und natürliches Ende 2/2; Funktion richtig 2/2. Entwurf angenommen/vorgeschlagen: 0/0.
- Zeit (MEZ, der ganze Lauf über alle vier Zellen): 00:22:22–00:24:08 (der erste Versuch ab 00:18:57 war wegen fremder Last auf den Messkernen ungültig und wurde selbsttätig wiederholt).
- Störungen: keine auf den Karten; auf der RTX 5090 lief ausser der Anzeige nichts.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-18` (2 Läufe).

### R-A4000-19

Schreiben nach 1K · RTX A4000 (16 GB) · 30.12.2026 · Wiederholung allein, automatische Einstellung

- Delta-HydraGen: derselbe Bau und dieselbe Befehlszeile wie R-A4000-09 bis R-A4000-12 (automatische Einstellung: Entwurf auf dieser Karte aus).
- Prompts: dieselben wie in R-A4000-11, nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: 0).
- Werte (Tok/s, Schreiben): 29,9 / 37,3 (Mittel 33,6); Delta mit der automatischen Einstellung desselben Baus (R-A4000-11): 41,9; Verhältnis 0,80×.
- Antworten: Ausgabetokens 18/18; Status 200 und natürliches Ende 2/2; Funktion richtig 2/2. Entwurf angenommen/vorgeschlagen: 0/0.
- Zeit (MEZ, der ganze Lauf über alle vier Zellen): 00:22:22–00:24:08 (der erste Versuch ab 00:18:57 war wegen fremder Last auf den Messkernen ungültig und wurde selbsttätig wiederholt).
- Störungen: keine auf den Karten; auf der RTX 5090 lief ausser der Anzeige nichts.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-19` (2 Läufe).

### R-A4000-20

Schreiben nach 8K · RTX A4000 (16 GB) · 30.12.2026 · Wiederholung allein, automatische Einstellung

- Delta-HydraGen: derselbe Bau und dieselbe Befehlszeile wie R-A4000-09 bis R-A4000-12 (automatische Einstellung: Entwurf auf dieser Karte aus).
- Prompts: dieselben wie in R-A4000-12, nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: 0).
- Werte (Tok/s, Schreiben): 30,8 / 34,4 (Mittel 32,6); Delta mit der automatischen Einstellung desselben Baus (R-A4000-12): 38,3; Verhältnis 0,85×.
- Antworten: Ausgabetokens 18/18; Status 200 und natürliches Ende 2/2; Funktion richtig 2/2. Entwurf angenommen/vorgeschlagen: 0/0.
- Zeit (MEZ, der ganze Lauf über alle vier Zellen): 00:22:22–00:24:08 (der erste Versuch ab 00:18:57 war wegen fremder Last auf den Messkernen ungültig und wurde selbsttätig wiederholt).
- Störungen: keine auf den Karten; auf der RTX 5090 lief ausser der Anzeige nichts.
- Rohdaten: [qwen4-rtx-a4000.csv](qwen4-rtx-a4000.csv), Zeilen mit `run` = `R-A4000-20` (2 Läufe).

## Läufe auf der RTX PRO 6000 (Delta-Server vom 30.12.2026)

### R-PRO6000-01

Prefill 2K · RTX PRO 6000 · 30.12.2026 · normaler Lauf

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 2036/2035 Tokens, je Lauf ein eigener (sha256 Lauf 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, Lauf 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 17 628 / 16 626 (Mittel 17 127); llama.cpp 8 283 / 8 935 (Mittel 8 609); Faktor 1,99×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 21/29, llama.cpp 26/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 03:22:00–03:22:12, llama.cpp 03:22:12–03:22:24.
- Störungen: keine bekannt; vor den Läufen waren beide Karten des Rechners frei (keine Rechenprozesse). Delta und llama.cpp liefen nacheinander auf der ersten Karte.
- In der Tabelle: ja.
- Rohdaten: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), Zeilen mit `run` = `R-PRO6000-01` (2 Läufe × 2 Programme).

### R-PRO6000-02

Prefill 16K · RTX PRO 6000 · 30.12.2026 · normaler Lauf

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 16041/16038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, Lauf 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 18 753 / 18 249 (Mittel 18 501); llama.cpp 10 185 / 10 269 (Mittel 10 227); Faktor 1,81×.
- Antworten: Ausgabetokens Delta 18/13, llama.cpp 13/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 16/27, llama.cpp 20/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 03:22:00–03:22:12, llama.cpp 03:22:12–03:22:24.
- Störungen: keine bekannt; vor den Läufen waren beide Karten des Rechners frei (keine Rechenprozesse). Delta und llama.cpp liefen nacheinander auf der ersten Karte.
- In der Tabelle: ja.
- Rohdaten: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), Zeilen mit `run` = `R-PRO6000-02` (2 Läufe × 2 Programme).

### R-PRO6000-03

Schreiben nach 1K · RTX PRO 6000 · 30.12.2026 · normaler Lauf

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 1080 Tokens, je Lauf ein eigener (sha256 Lauf 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, Lauf 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 613,7 / 253,8 (Mittel 433,8); llama.cpp 366,7 / 316,5 (Mittel 341,6); Faktor 1,27×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 22/25, llama.cpp 24/33.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 03:22:00–03:22:12, llama.cpp 03:22:12–03:22:24.
- Störungen: keine bekannt; vor den Läufen waren beide Karten des Rechners frei (keine Rechenprozesse). Delta und llama.cpp liefen nacheinander auf der ersten Karte.
- In der Tabelle: nein (siehe Fussnote ⁵ in [README.de.md](README.de.md)).
- Rohdaten: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), Zeilen mit `run` = `R-PRO6000-03` (2 Läufe × 2 Programme).

### R-PRO6000-04

Schreiben nach 8K · RTX PRO 6000 · 30.12.2026 · normaler Lauf

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 8038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, Lauf 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 227,7 / 430,8 (Mittel 329,2); llama.cpp 365,3 / 366,0 (Mittel 365,7); Faktor 0,90×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 19/32, llama.cpp 26/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 03:22:00–03:22:12, llama.cpp 03:22:12–03:22:24.
- Störungen: keine bekannt; vor den Läufen waren beide Karten des Rechners frei (keine Rechenprozesse). Delta und llama.cpp liefen nacheinander auf der ersten Karte.
- In der Tabelle: nein (siehe Fussnote ⁵ in [README.de.md](README.de.md)).
- Rohdaten: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), Zeilen mit `run` = `R-PRO6000-04` (2 Läufe × 2 Programme).

### R-PRO6000-05

Prefill 2K · RTX PRO 6000 · 30.12.2026 · Kontrolllauf, 60 s Ruhe nach dem Start

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 2036/2035 Tokens, je Lauf ein eigener (sha256 Lauf 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, Lauf 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 17 697 / 15 025 (Mittel 16 361); llama.cpp 8 630 / 8 868 (Mittel 8 749); Faktor 1,87×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 21/29, llama.cpp 26/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 03:23:37–03:25:07, llama.cpp 03:25:07–03:26:19.
- Störungen: keine bekannt; vor den Läufen waren beide Karten des Rechners frei (keine Rechenprozesse). Delta und llama.cpp liefen nacheinander auf der ersten Karte.
- Ablauf: wie im normalen Lauf, aber beide Programme warteten 60 s, nachdem der Server bereit war, bis zur ersten Anfrage.
- In der Tabelle: nein (siehe Fussnote ⁵ in [README.de.md](README.de.md)).
- Rohdaten: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), Zeilen mit `run` = `R-PRO6000-05` (2 Läufe × 2 Programme).

### R-PRO6000-06

Prefill 16K · RTX PRO 6000 · 30.12.2026 · Kontrolllauf, 60 s Ruhe nach dem Start

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 16041/16038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, Lauf 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 18 290 / 18 157 (Mittel 18 224); llama.cpp 10 279 / 10 316 (Mittel 10 298); Faktor 1,77×.
- Antworten: Ausgabetokens Delta 18/13, llama.cpp 13/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 16/27, llama.cpp 20/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 03:23:37–03:25:07, llama.cpp 03:25:07–03:26:19.
- Störungen: keine bekannt; vor den Läufen waren beide Karten des Rechners frei (keine Rechenprozesse). Delta und llama.cpp liefen nacheinander auf der ersten Karte.
- Ablauf: wie im normalen Lauf, aber beide Programme warteten 60 s, nachdem der Server bereit war, bis zur ersten Anfrage.
- In der Tabelle: nein (siehe Fussnote ⁵ in [README.de.md](README.de.md)).
- Rohdaten: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), Zeilen mit `run` = `R-PRO6000-06` (2 Läufe × 2 Programme).

### R-PRO6000-07

Schreiben nach 1K · RTX PRO 6000 · 30.12.2026 · Kontrolllauf, 60 s Ruhe nach dem Start

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 1080 Tokens, je Lauf ein eigener (sha256 Lauf 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, Lauf 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 621,4 / 540,5 (Mittel 581,0); llama.cpp 368,5 / 317,0 (Mittel 342,8); Faktor 1,69×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 22/25, llama.cpp 24/33.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 03:23:37–03:25:07, llama.cpp 03:25:07–03:26:19.
- Störungen: keine bekannt; vor den Läufen waren beide Karten des Rechners frei (keine Rechenprozesse). Delta und llama.cpp liefen nacheinander auf der ersten Karte.
- Ablauf: wie im normalen Lauf, aber beide Programme warteten 60 s, nachdem der Server bereit war, bis zur ersten Anfrage.
- In der Tabelle: ja.
- Rohdaten: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), Zeilen mit `run` = `R-PRO6000-07` (2 Läufe × 2 Programme).

### R-PRO6000-08

Schreiben nach 8K · RTX PRO 6000 · 30.12.2026 · Kontrolllauf, 60 s Ruhe nach dem Start

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge. Dieselben Modelldateien.
- Prompt: 8038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, Lauf 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 374,8 / 476,1 (Mittel 425,4); llama.cpp 360,1 / 366,9 (Mittel 363,5); Faktor 1,17×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 19/32, llama.cpp 26/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 03:23:37–03:25:07, llama.cpp 03:25:07–03:26:19.
- Störungen: keine bekannt; vor den Läufen waren beide Karten des Rechners frei (keine Rechenprozesse). Delta und llama.cpp liefen nacheinander auf der ersten Karte.
- Ablauf: wie im normalen Lauf, aber beide Programme warteten 60 s, nachdem der Server bereit war, bis zur ersten Anfrage.
- In der Tabelle: ja.
- Rohdaten: [qwen4-rtx-pro-6000.csv](qwen4-rtx-pro-6000.csv), Zeilen mit `run` = `R-PRO6000-08` (2 Läufe × 2 Programme).

## Läufe auf der RTX 4070 Ti (Delta-Server vom 30.12.2026)

### R-4070TI-13

Prefill 2K · RTX 4070 Ti (12 GB) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge und mit seinem Expertencache (`--moe-cache-fit`). Dieselben Modelldateien.
- Prompt: 2036/2035 Tokens, je Lauf ein eigener (sha256 Lauf 1 `6cfbfb8fd0c728a99bb17afb52bd1182c369aeaefbf8af7242469f6affae8c38`, Lauf 2 `d20f4ae13032b81d5f320ee383a46c28ba01807d071e92c662db7169bd3fb125`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 2 053 / 2 191 (Mittel 2 122); llama.cpp 1 682 / 1 704 (Mittel 1 693); Faktor 1,25×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 0/0, llama.cpp 26/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 03:59:31–04:00:09, llama.cpp 04:00:09–04:00:52.
- Störungen: keine bekannt; vor den Läufen 9 MiB auf der Karte belegt und keine Rechenprozesse, Last 0,00; die beiden Programme liefen nacheinander.
- Entwurf: Delta schrieb in diesem Lauf ohne Entwurf (0 vorgeschlagen): Mit den Entwurfsköpfen (937 MiB) fehlten im Speicherplan bei einem Kontext von 32 768 Tokens 89 MiB. Die Experten lagen im Hauptspeicher, 2750 von 10 240 im Cache auf der Karte, PCIe 25,8 GB/s.
- Einstellung von llama.cpp: `--moe-cache-fit` wählte alle Experten auf dem Prozessor (`-cmoe`), einen Cache von 3729 MiB auf der Karte (28 % der Experten), Lademodus none, 12 Fäden, Stück 8192.
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-13` (2 Läufe × 2 Programme).

### R-4070TI-14

Prefill 16K · RTX 4070 Ti (12 GB) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge und mit seinem Expertencache (`--moe-cache-fit`). Dieselben Modelldateien.
- Prompt: 16041/16038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `e0d7903b0b512b5b3f043296c13d9c9bbf2f9390452395e0a1a1354cc08a7a60`, Lauf 2 `b28178efc5050923d401156ca563a0b2990501acdaa58274808df97f9549e76e`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Prefill): Delta 3 770 / 3 952 (Mittel 3 861); llama.cpp 3 406 / 3 412 (Mittel 3 409); Faktor 1,13×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 13/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 0/0, llama.cpp 19/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 03:59:31–04:00:09, llama.cpp 04:00:09–04:00:52.
- Störungen: keine bekannt; vor den Läufen 9 MiB auf der Karte belegt und keine Rechenprozesse, Last 0,00; die beiden Programme liefen nacheinander.
- Entwurf: Delta schrieb in diesem Lauf ohne Entwurf (0 vorgeschlagen): Mit den Entwurfsköpfen (937 MiB) fehlten im Speicherplan bei einem Kontext von 32 768 Tokens 89 MiB. Die Experten lagen im Hauptspeicher, 2750 von 10 240 im Cache auf der Karte, PCIe 25,8 GB/s.
- Einstellung von llama.cpp: `--moe-cache-fit` wählte alle Experten auf dem Prozessor (`-cmoe`), einen Cache von 3729 MiB auf der Karte (28 % der Experten), Lademodus none, 12 Fäden, Stück 8192.
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-14` (2 Läufe × 2 Programme).

### R-4070TI-15

Schreiben nach 1K · RTX 4070 Ti (12 GB) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge und mit seinem Expertencache (`--moe-cache-fit`). Dieselben Modelldateien.
- Prompt: 1080 Tokens, je Lauf ein eigener (sha256 Lauf 1 `2f40f0fa462aa661a97e108750e7da835a223a596edb5636817351508c12e1fa`, Lauf 2 `270ab7f3f99218ba7a0d5e87c6dd36ca8c576277e529ca2cff95aaab36b4ae29`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 84,9 / 83,4 (Mittel 84,2); llama.cpp 79,4 / 71,9 (Mittel 75,6); Faktor 1,11×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 0/0, llama.cpp 24/33.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 03:59:31–04:00:09, llama.cpp 04:00:09–04:00:52.
- Störungen: keine bekannt; vor den Läufen 9 MiB auf der Karte belegt und keine Rechenprozesse, Last 0,00; die beiden Programme liefen nacheinander.
- Entwurf: Delta schrieb in diesem Lauf ohne Entwurf (0 vorgeschlagen): Mit den Entwurfsköpfen (937 MiB) fehlten im Speicherplan bei einem Kontext von 32 768 Tokens 89 MiB. Die Experten lagen im Hauptspeicher, 2750 von 10 240 im Cache auf der Karte, PCIe 25,8 GB/s.
- Einstellung von llama.cpp: `--moe-cache-fit` wählte alle Experten auf dem Prozessor (`-cmoe`), einen Cache von 3729 MiB auf der Karte (28 % der Experten), Lademodus none, 12 Fäden, Stück 8192.
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-15` (2 Läufe × 2 Programme).

### R-4070TI-16

Schreiben nach 8K · RTX 4070 Ti (12 GB) · 30.12.2026

- Delta-HydraGen: Entwicklungsbau von 0.1.0-beta.13 (Delta-Server vom 30.12.2026), Vorgaben mit Entwurf MTP. llama.cpp `3e9bf4a` mit Entwurf MTP in seiner vorgegebenen Entwurfslänge und mit seinem Expertencache (`--moe-cache-fit`). Dieselben Modelldateien.
- Prompt: 8038 Tokens, je Lauf ein eigener (sha256 Lauf 1 `eeef5853e0e3891777929f3011eedfb7199dcd8c0ebc2b2ea7abb63fcd211b5f`, Lauf 2 `04d38aef4cb927ea5368b883f40e1d925d9ad7ba8d7ede4cb8d9434401ef6860`), nicht zwischengespeichert (Tokens aus dem Zwischenspeicher: Delta 0, llama.cpp 0); Seed 42, Temperatur 0,7, top_p 0,8, höchstens 256 Tokens, Denken aus.
- Werte (Tok/s, Schreiben): Delta 80,9 / 81,1 (Mittel 81,0); llama.cpp 84,4 / 83,7 (Mittel 84,0); Faktor 0,96×.
- Antworten: Ausgabetokens Delta 18/18, llama.cpp 18/18; Status 200 und natürliches Ende 2/2 bzw. 2/2; Funktion richtig 2/2 bzw. 2/2. Entwurf angenommen/vorgeschlagen: Delta 0/0, llama.cpp 26/30.
- Zeit (MEZ, der ganze Lauf je Programm über alle vier Zellen): Delta 03:59:31–04:00:09, llama.cpp 04:00:09–04:00:52.
- Störungen: keine bekannt; vor den Läufen 9 MiB auf der Karte belegt und keine Rechenprozesse, Last 0,00; die beiden Programme liefen nacheinander.
- Entwurf: Delta schrieb in diesem Lauf ohne Entwurf (0 vorgeschlagen): Mit den Entwurfsköpfen (937 MiB) fehlten im Speicherplan bei einem Kontext von 32 768 Tokens 89 MiB. Die Experten lagen im Hauptspeicher, 2750 von 10 240 im Cache auf der Karte, PCIe 25,8 GB/s.
- Einstellung von llama.cpp: `--moe-cache-fit` wählte alle Experten auf dem Prozessor (`-cmoe`), einen Cache von 3729 MiB auf der Karte (28 % der Experten), Lademodus none, 12 Fäden, Stück 8192.
- Rohdaten: [qwen4-rtx-4070-ti.csv](qwen4-rtx-4070-ti.csv), Zeilen mit `run` = `R-4070TI-16` (2 Läufe × 2 Programme).

## Nachmessung mit der besten Einstellung von llama.cpp (30.12.2026)

Diese Läufe gehören zum Abschnitt «Nachmessung mit der besten Einstellung von llama.cpp» in [README.de.md](README.de.md) und
zu Tabelle 1.13 in BENCHMARKS. Je Lauf und Programm ein frischer Server, 20 s Ruhe nach dem Start (RTX 5090), zwei nicht
gewertete Aufwärmfragen, dann die gewerteten Anfragen. Ein Chat (`-np 1`), Kontext 32768, kein Prompt-Cache
(`--no-cache-prompt`, `cache_prompt: false`), Startwert 42, Temperatur 0,7, top_p 0,8. Gültig sind nur Anfragen mit Status
200, 0 Tokens aus dem Zwischenspeicher, Prompt-Länge im Rahmen und mindestens 256 Antwort-Tokens beim Schreiben; alle
gewerteten Anfragen waren gültig.

**Befehlszeilen** (ohne Pfade, Host und Port):

- Delta-HydraGen, NVIDIA: `delta-hydragen-server serve --model … -np 1 --entwurf-mtp mtp-Qwen4-35B-A3B-Q8_0.gguf -c 32768` (Glimmer mit dem DFlash-2-Entwurf Q8_0)
- Delta-HydraGen, Intel Arc Pro B70: `delta-hydragen-server-xe serve -m … --kerne … -np 1 -c 32768`, ohne Entwurf
- llama.cpp: `llama-server -m … -np 1 -ngl auto --spec-type draft-mtp --spec-draft-model … --spec-draft-ngl auto --spec-draft-n-max 3|5|7 --no-cache-prompt -c 32768`, auf der RTX 5090 dazu `-ub 512|1024|2048`, auf der B70 dazu `--ctx-checkpoints 0` und auch ohne Entwurf

### R-5090-17

Qwen4-35B-A3B UD-Q4_K_XL mit MTP Q8_0 · RTX 5090, Leistungsgrenze 600 W · 30.12.2026, 10:43–10:57 MEZ

- Delta-HydraGen Server 9ba83ccee (K/V int8, Vorgabe); llama.cpp `3e9bf4a` (K/V f16, Vorgabe) in vier Einstellungen: Entwurf 3 mit `-ub 512` und `-ub 2048`, Entwurf 5 und 7 mit `-ub 2048`.
- Je Programm und Einstellung 8 Code- und 8 Fliesstext-Aufgaben, je mit rund 2K und 16K Prompt-Tokens, 2 Durchgänge = 64 Anfragen; Antworten bis 384 Tokens (2K) bzw. 32 Tokens (16K).
- Rechner: Windows-PC, AMD Ryzen 9 9950X3D2, Windows 11, Anzeige an derselben Karte, kein anderer Lauf auf dem Rechner. Vor den Läufen 23–30 % Last auf den logischen Prozessoren 16–31 durch andere Programme (Explorer, Defender).
- Rohdaten: [qwen4-glimmer-rtx-5090-600w.csv](qwen4-glimmer-rtx-5090-600w.csv), Zeilen mit `model` = `qwen4`.

### R-5090-18

Muse Glimmer 1.5 30B UD-Q4_K_XL mit DFlash-2 Q8_0 · RTX 5090, Leistungsgrenze 600 W · 30.12.2026, 11:11–11:44 MEZ

- Wie R-5090-17, K/V auf beiden Seiten f16, `reasoning_effort: low`, festes Datum in der Vorlage. llama.cpp in fünf Einstellungen: Entwurf 3 mit `-ub 512`, `1024` und `2048`, Entwurf 5 und 7 mit `-ub 2048`.
- Glimmer denkt auf beiden Seiten kurz vor der Antwort; die Tok/s zählen den Denkteil mit. Alle 2K-Antworten enden an der Grenze von 384 Tokens.
- Ein erster Durchlauf mit zu langen 2K-Prompts ist nicht gewertet.
- Rohdaten: [qwen4-glimmer-rtx-5090-600w.csv](qwen4-glimmer-rtx-5090-600w.csv), Zeilen mit `model` = `glimmer`.

### R-GB10-05

Qwen4-35B-A3B UD-Q4_K_XL mit MTP Q8_0, nur Schreiben · NVIDIA DGX Spark (ASUS Ascent GX10) · 30.12.2026, 10:35–10:49 MEZ

- Delta-HydraGen Server 9ba83ccee; llama.cpp `3e9bf4a` mit Entwurfslänge 3, 5 und 7. Ubuntu 24.04, Treiber 580.196.07, keine einstellbare Leistungsgrenze.
- 4 Code- und 4 Fliesstext-Aufgaben mit rund 2K Prompt-Tokens, 2 Durchgänge, Antworten 512 Tokens.
- Delta-HydraGen lief als letztes Programm, auf der wärmsten Maschine (Start bei 60 °C, llama.cpp bei 45 °C).
- Rohdaten: [qwen4-gb10-writing.csv](qwen4-gb10-writing.csv).

### R-B70-01

Qwen4-35B-A3B UD-IQ3_XXS · Intel Arc Pro B70, Leistungsgrenze 312 W · 30.12.2026, 10:44–11:17 MEZ

- Delta-HydraGen Server Xe 5a89e4e3f, ohne Entwurf (für Qwen4 gibt es auf der B70 noch keinen), K/V int8. llama.cpp `3e9bf4a` mit SYCL (oneAPI 2026.2) und Vulkan (Mesa 26.2.4), je mit Entwurfslänge 3, 5, 7 und ohne Entwurf, K/V f16.
- Rechner: Linux-PC, AMD Threadripper PRO 9965WX, Ubuntu 26.04.1, Treiber xe.
- 4 Code- und 4 Fliesstext-Aufgaben, 2 Durchgänge, je mit rund 2K (Antwort 512 Tokens) und 16K Prompt-Tokens; ein Lauf je Einstellung. Prefill 16K ist bei llama.cpp nur mit Entwurfslänge 3 gemessen.
- Ein SYCL-Lauf, während dem ein anderer Test kurz auf derselben Karte lief, ist nicht gewertet und wurde allein wiederholt.
- IAIS liest keine GGUF-Dateien und ist darum nicht gemessen.
- Rohdaten: [qwen4-intel-b70.csv](qwen4-intel-b70.csv).

### R-B70-02

Qwen4-35B-A3B UD-IQ3_XXS mit DFlash-2 Q8_0, nur Schreiben nach 2K · Intel Arc Pro B70, Leistungsgrenze 312 W · 30.12.2026, 13:34–13:35 MEZ

- Delta-HydraGen Server Xe 5a89e4e3f wie in R-B70-01, dazu nur `--entwurf dflash` (DFlash-2 Q8_0, Prüfbreite 4 als Vorgabe des Servers), K/V int8. Ab Werk ist DFlash für Qwen4 auf der B70 an (App und Server, ab 0.1.0-beta.13).
- Gegenwert: llama.cpp `3e9bf4a` mit SYCL und MTP-Entwurfslänge 3 aus R-B70-01 (schnellster Arm), nicht neu gemessen. DFlash bei llama.cpp ist nicht gemessen.
- Dieselben 4 Code- und 4 Fliesstext-Aufgaben, 2 Durchgänge, Antworten 512 Tokens, 16 von 16 gültig, nichts aus dem Cache. Ein Lauf.
- Ergebnis: Code 188,7 Tok/s (je Anfrage 172,0 bis 207,8), Fliesstext 136,7 (121,0 bis 157,1); angenommen 51 % (Code) und 31 % (Fliesstext) der vorgeschlagenen Tokens.
- Rohdaten: [qwen4-intel-b70.csv](qwen4-intel-b70.csv), Lauf `delta_dflash`.

### R-PRO6000-09

Qwen4-35B-A3B UD-Q4_K_XL mit MTP Q8_0, nur Prefill · RTX PRO 6000, Leistungsgrenze 400 W (Werkseinstellung 600 W) · 30.12.2026, 13:16–13:21 MEZ

- Delta-HydraGen: Paket von 0.1.0-beta.13 für Linux x86_64 (922ec491f), Vorgaben (K/V int8). llama.cpp `3e9bf4a` mit `-ub` 512, 1024 und 2048 (K/V f16); `-ub 2048` war in jeder Zelle am schnellsten.
- Rechner: Linux-PC, AMD Threadripper PRO 9965WX, Ubuntu 26.04.1; die zweite Karte im Rechner blieb leer.
- 8 Code- und 8 Fliesstext-Aufgaben (dieselben Texte wie R-5090-17), je mit rund 2K und 16K Prompt-Tokens, 2 Durchgänge; Antworten 32 Tokens, nicht ausgewertet.
- Delta-HydraGen lief zuerst, auf der kälteren Karte (höchstens 58 °C, llama.cpp 69–73 °C).
- Rohdaten: [qwen4-prefill-pro6000-gb10.csv](qwen4-prefill-pro6000-gb10.csv), Zeilen mit der RTX PRO 6000.

### R-GB10-06

Qwen4-35B-A3B UD-Q4_K_XL mit MTP Q8_0, nur Prefill · NVIDIA DGX Spark (ASUS Ascent GX10) · 30.12.2026, 13:18–13:39 MEZ

- Delta-HydraGen: Paket von 0.1.0-beta.13 für Linux ARM (22879dde9), Vorgaben (K/V int8). Der CUDA-Server ist in 22879dde9, 922ec491f und 9ba83ccee gleich. llama.cpp `3e9bf4a` mit `-ub` 512, 1024 und 2048 (K/V f16); `-ub 2048` war in jeder Zelle am schnellsten.
- Texte und Ablauf wie R-PRO6000-09. Delta-HydraGen lief zuerst.
- Störungen: Vor dem Start und zeitweise während der Läufe fremde Last auf dem Prozessor (Quelle nicht ermittelt), am stärksten beim Arm `-ub 1024`. Ein Delta-HydraGen-Wert (16K Code, ein Text, Durchgang 1) hielt 27 s an; der Median ist davon unberührt.
- Rohdaten: [qwen4-prefill-pro6000-gb10.csv](qwen4-prefill-pro6000-gb10.csv), Zeilen mit der NVIDIA DGX Spark.
