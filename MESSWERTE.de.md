# Delta HydraGen im Vergleich – Messwerte

[English](MESSWERTE.md) · [Messprotokoll](MESSPROTOKOLL.de.md) · [Rohdaten](ROHDATEN.md)

> [!IMPORTANT]
> **Sperrfrist bis 20.12.2026, 12:00 Uhr MEZ (11:00 UTC).** Bitte Tests, Videos und Zahlen (zum Beispiel
> Messwerte) zu Delta HydraGen frühestens dann veröffentlichen.

> **Stand 18.12.2026, für Delta HydraGen 0.1.0-beta.8.**
> - Alle Vergleiche sind mit der RTX 5090 bei einer Leistungsgrenze von **400 W** gemessen.
> - **Absolute Werte bei voller Leistung folgen.**
> - Vor dem öffentlichen Start am 20.12.2026 wird die ganze Tafel mit dem aktuellen Release neu gemessen, auch die absoluten Werte der RTX 5090 bei voller Leistung.
> - Gemessen wurde am 14.12.2026 und am 12.12.2026 mit den Delta-Servern dieser Tage (siehe «Gemessener Server»). Der
>   Server, der mit 0.1.0-beta.8 ausgeliefert wird, ist für diese Tabelle noch nicht gemessen.
> - Zeilen mit «vorläufig» (je Zelle ein Lauf) werden durch eine volle Messung ersetzt.

## Kurzfassung

- **Qwen4-35B-A3B (MoE) auf der RTX 5090, dieselbe Datei wie llama.cpp:** Delta HydraGen ist in allen Zellen mit Wert
  vorn, von 1,18× (Prefill 512) bis 2,34× (Laden warm). Schreiben mit einem Agent: 470,8 statt 243,3 Tokens/s (1,93×).
  Bei 32 Agents gibt es keinen Delta-Wert (Fussnote ³).
- **Qwen4-35B-A3B auf der RTX 4070 Ti (12 GB, Linux):** 1,69× bis 3,89×. **Hinten** liegt Delta beim ersten Token,
  wenn direkt nach dem Start ein sehr langer Prompt kommt (13,5 s statt 7,8 s); die fertige Antwort kommt trotzdem
  früher (19,8 s statt 32,9 s).
- **Weitere Modelle** (Gemma 4, Qwen3.8-27B): noch keine vergleichbare veröffentlichte Messung; folgt.
- **Im Vergleich mit Basalt:** wird nachgeführt (Abschnitt 2).

## Bedingungen

- **Rechner:** AMD Ryzen 9 9950X3D2 (16 Kerne), 189 GB RAM, Windows 11 Pro (Build 26300).
- **Karte:** NVIDIA GeForce RTX 5090 (32 GB), **Leistungsgrenze 400 W**, Treiber 621.40. **Die Anzeige läuft auf
  derselben Karte** (wie bei den meisten Nutzern; fremde Belegung je Zelle 1,3–2,2 GB am 12.12., 1,6–1,8 GB am 14.12.).
- **Gemessener Server:**
  - «Delta-Server vom 14.12.2026»: Server von Delta HydraGen 0.1.0-beta.5, gemessen am 14.12.2026.
  - «Delta-Server vom 14.12.2026, Abendstand» (nur die Zeile «8 Agents»): neuerer Stand desselben Tages, gemessen am
    14.12.2026. Er hält bei 8 Agents den Entwurf (MTP), auch wenn der Bildschirm an derselben Karte hängt.
  - «Delta-Server vom 12.12.2026»: Server-Paket von Delta HydraGen 0.1.0-beta.1, gemessen am 12.12.2026.
  - Vorgaben, keine Schalter (Ausnahme: Fussnote ²).
- **Im Vergleich mit:** llama.cpp, Version b13050 (veröffentlicht am 7.12.2026, eigener Bau mit CUDA), mit derselben
  Datei. Schalter und volles Verfahren: [MESSPROTOKOLL.de.md](MESSPROTOKOLL.de.md).
- **Verfahren:** Prompts und Ablauf für beide Programme gleich; Messungen auf reservierten CPU-Kernen; ungültige Läufe
  wurden wiederholt; gewertet sind nur gültige Läufe.
  - Zeilen mit dem Delta-Server vom 14.12.2026 (auch Abendstand): Median aus 3 Läufen je Programm, beide Programme
    abwechselnd gemessen, alle Läufe gültig.
  - Zeilen mit dem Delta-Server vom 12.12.2026: je Zelle ein Lauf («vorläufig»).
- **Faktor > 1 heisst Delta vorn** (Tokens/s: Delta HydraGen ÷ llama.cpp; Zeiten: llama.cpp ÷ Delta HydraGen),
  gerechnet aus den ungerundeten Werten.

## 1 Delta HydraGen im Vergleich mit llama.cpp (dieselbe GGUF-Datei)

llama.cpp b13050 mit
`-ngl 999 -fa on -ctk f16 -ctv f16 --cache-ram 0 --ctx-checkpoints 0 --lazy-mode auto -ot per_layer_token_embd=CPU -ub 4096 -b 4096`.
Für «Schreiben, 1 Agent» (auch nach 64K-Prompt) und «fertige Antwort 16K» mit MTP (`--spec-type draft-mtp`). Bei
«fertige Antwort 64K» und bei mehreren Agents zählt der bessere Arm von llama.cpp (mit oder ohne Entwurf); hier war es
jeweils der Arm ohne Entwurf (fertige Antwort 64K mit Entwurf: 9,43 s). Laden und Prefill ohne Entwurf.

### 1.1 Qwen4-35B-A3B, unsloth UD-Q4_K_XL – RTX 5090, Windows

Dieselbe Datei für beide Programme (2 Teile, 36 239 364 384 Bytes).

| Zelle | Delta HydraGen | llama.cpp | Faktor | Gemessen am |
|---|---:|---:|---:|---|
| Laden kalt bis erste Antwort (s) ¹ | 5,58 | 11,28 | 2,02 | 12.12.2026, vorläufig |
| Laden warm bis erste Antwort (s) | 3,81 | 8,89 | 2,34 | 12.12.2026, vorläufig |
| Prefill 512 Tokens (Tok/s) | 10 249 | 8 673 | 1,18 | 14.12.2026 |
| Prefill 2K (Tok/s) | 18 179 | 13 370 | 1,36 | 14.12.2026 |
| Prefill 8K (Tok/s) | 18 361 | 12 683 | 1,45 | 14.12.2026 |
| Prefill 16K (Tok/s) | 17 519 | 12 065 | 1,45 | 14.12.2026 |
| Prefill 16K, Zeit bis zum ersten Token (ms) | 956 | 1 379 | 1,44 | 14.12.2026 |
| Prefill 16K, neuer Text (Tok/s) | 17 578 | 11 680 | 1,50 | 14.12.2026 |
| Prefill 16K nach Neustart, Datei nicht im Cache (Tok/s) | 10 078 | 7 230 | 1,39 | 12.12.2026, vorläufig |
| … Start bis Antwort (s) | 7,19 | 13,57 | 1,89 | 12.12.2026, vorläufig |
| Prefill 64K (Tok/s) | 15 702 | 10 874 | 1,44 | 14.12.2026 |
| Prefill 128K (Tok/s) | 15 148 | 10 445 | 1,45 | 12.12.2026, vorläufig |
| Fertige Antwort 16K → 1024 Tokens (s) | 2,81 | 5,03 | 1,79 | 14.12.2026 |
| Fertige Antwort 64K → 512 Tokens (s) | 5,31 | 8,89 | 1,67 | 14.12.2026 |
| Schreiben, 1 Agent (Tok/s, mit Entwurf) ⁴ | 470,8 | 243,3 | 1,93 | 14.12.2026 |
| Schreiben, 1 Agent, nach 64K-Prompt (Tok/s, mit Entwurf) | 452,7 | 212,6 | 2,13 | 14.12.2026 |
| 8 Agents gleichzeitig (Tok/s) ⁵ | 1 297 | 736 | 1,76 | 14.12.2026, Abendstand |
| 16 Agents gleichzeitig (Tok/s) ² | 1 478 (ohne Entwurf) | 918 | 1,61 | 14.12.2026 |
| 32 Agents gleichzeitig (Tok/s) ³ | – | 1 037 | – | 12.12.2026, vorläufig |

¹ Ab dem zweiten Start mit derselben Datei (Prüfsummen schon abgelegt). Der allererste Start mit einer neuen Datei
dauert länger (gemessen 20,4 s statt 11,0 s), weil Delta die Datei einmal gegen gekippte Bits prüft.
² Delta schreibt bei 16 Agents mit Anzeige auf der Karte ohne Entwurf (der MTP-Entwurf weicht bei 1,7–2 GB fremder
Belegung); gemessen ist darum Delta ohne Entwurf.
³ Delta bedient bei 32 Agents mit Anzeige auf der Karte nur 24 von 32 Anfragen gleichzeitig (für alle fehlen ≈ 1,9 GB);
nach den Regeln der Tafel ohne Wert.
⁴ Faktor aus den ungerundeten Medianen: 470,76 ÷ 243,34 = 1,9346.
⁵ **Delta mit den Standardeinstellungen**, der Entwurf (MTP) bleibt an, obwohl der Bildschirm an derselben Karte hängt.
llama.cpp in seiner besten Einstellung, hier ohne Entwurf (mit Entwurf 628,7 Tok/s). Median aus 3 Läufen, beide
Programme abwechselnd gemessen, alle Läufe gültig: 1 297,0 gegen 735,7 Tok/s = 1,763.

Abweichungen vom Verfahren vom 12.12.2026 (Zeilen vom 14.12.2026): Prefill 2K aus dem Messblock für 512/2K/8K;
«Prefill 16K, neuer Text» je Lauf mit anderen Textabschnitten; die 64K-Zeilen mit Kontext 66 560 Tokens (`-c 66560`).

### 1.2 Qwen4-35B-A3B, unsloth UD-Q4_K_XL – RTX 4070 Ti (12 GB), Linux

Linux (Ubuntu), 122 GB RAM; Delta-Server vom 12.12.2026 für Linux; gemessen am 12.12.2026, Median aus 3 Läufen, alle
gültig; dieselbe Datei, `-c 20480`, 1 Platz. Delta: `--entwurf mtp --reserve 256`. llama.cpp b13050 mit derselben
Datei: `-ngl 99 -fa on -b 2048 -ub 2048 --spec-type draft-mtp --n-cpu-moe 29` (Experten teils auf der CPU, weil die
Karte zu klein ist). Delta legt die Experten, die nicht auf die Karte passen, in den Arbeitsspeicher.

| Zelle | Delta HydraGen | llama.cpp | Faktor |
|---|---:|---:|---:|
| Laden kalt bis erste Antwort (s) | 5,1 | 11,2 | 2,20 |
| Laden warm bis erste Antwort (s) | 2,9 | 4,9 | 1,69 |
| Prefill 512 (Tok/s) | 1 032 | 470 | 2,20 |
| Prefill 2K (Tok/s) | 2 638 | 1 337 | 1,97 |
| Prefill 8K (Tok/s) | 3 423 | 1 899 | 1,80 |
| Prefill 16K (Tok/s) | 3 964 | 2 035 | 1,95 |
| Schreiben, 1 Agent (Tok/s) | 98,4 | 29,9 | 3,29 |
| Fertige Antwort 2K → 512 (s) | 5,81 | 22,58 | 3,89 |
| Fertige Antwort 16K → 1024 (s) | 14,70 | 50,02 | 3,40 |

**Schnellstart auf der RTX 4070 Ti** (kalt):
- Delta ist nach 3,1 s bereit und antwortet nach 5,1 s (llama.cpp 10,0 / 11,2 s).
- Danach füllt Delta seinen Expertenspeicher im Hintergrund; ohne Last ist er nach ≈ 11 s voll (mit Speichergrenze und
  kalter Datei ≈ 15 s).
- **Hier liegt Delta hinten:** Kommt direkt nach dem Start ein sehr langer Prompt (16 228 Tokens, Speichergrenze
  31 GB), erscheint das erste Token bei Delta nach 13,5 s, bei llama.cpp nach 7,8 s. Die fertige Antwort (512 Tokens)
  hat Delta trotzdem nach 19,8 s, llama.cpp nach 32,9 s (1,66×). Nach 30 s Leerlauf kommt das erste Token bei Delta
  nach 5,0 s (llama.cpp 7,8 s).

**Arbeitsspeicher (RTX 4070 Ti, Speichergrenze je Prozess, kalt):** Schreiben in Tok/s bei 40 / 31 / 28 / 26 / 24 /
22 / 16 GB: 98,3 / 97,4 / 96,6 / 96,5 / 74,7 / 68,0 / 30,5 (llama.cpp ≈ 25–30 in allen Stufen). Volle Geschwindigkeit
ab 26 GB freiem Arbeitsspeicher; darunter langsamer, bei 16 GB noch über llama.cpp.

### 1.3 Weitere Modelle

Gemma 4 (26B-A4B, 31B) und Qwen3.8-27B: noch keine vergleichbare veröffentlichte Messung (dieselbe Datei, dieselben
Schalter). Zahlen folgen.

## 2 Delta HydraGen im Vergleich mit Basalt

**Wird nachgeführt.** Dieser Abschnitt erscheint mit Zahlen, sobald alle Zellen gemessen sind und Delta HydraGen in
jeder Zelle mindestens gleichauf ist; gemessen auf demselben Rechner und derselben Karte wie Abschnitt 1, mit genauer
Version von Basalt.

## 3 Absolute Werte der RTX 5090 bei voller Leistung

**Absolute Werte bei voller Leistung folgen.** Alle Werte oben sind mit einer Leistungsgrenze von 400 W gemessen. Vor dem öffentlichen Start am 20.12.2026 wird die ganze Tafel mit dem aktuellen Release neu gemessen, auch die absoluten Werte der RTX 5090 bei voller Leistung.

## Was diese Zahlen nicht sagen

- Zeilen vom 14.12.2026: Median aus 3 Läufen; Zeilen vom 12.12.2026: je Zelle ein Lauf; RTX 4070 Ti: Median aus
  3 Läufen. Abweichungen von einigen Prozent zwischen Läufen sind normal.
- Andere Karten, Treiber, Leistungsgrenzen und Modelle können anders ausfallen.

## Eigene Messungen vergleichbar machen

- Unter jeder Antwort im Chat stehen Tokens/s und die Zeit bis zum ersten Token; aufgeklappt alle Messwerte.
- Die Seite «Statistik» zeigt jede Anfrage mit allen Werten, auch Anfragen anderer Programme; Export als CSV.
- Ladezeiten ab dem zweiten Start mit derselben Datei messen (Fussnote ¹).
- Zu jeder Zahl gehören: Karte, Leistungsgrenze, Treiber, System, Modell und Datei, Kontext, Plätze, Version von App
  und Delta-Server-Paket.
