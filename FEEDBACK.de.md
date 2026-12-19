# Rückmeldung

[English](FEEDBACK.md)

Danke fürs Testen. Fehler, Fragen und Wünsche zu Delta HydraGen:

Bitte als [Issue](../../issues) melden, ein Issue je Thema. Schau vorher kurz, ob es das Thema schon gibt; dann dort
ergänzen. Alles, was du dort schreibst, sehen alle.

Sonst erreichst du das Projekt unter [swissgiant@deltahydragen.com](mailto:swissgiant@deltahydragen.com).

## Diskussionen

Für alles, was kein Fehler ist, gibt es die [Diskussionen](../../discussions):

| Kategorie | Wofür |
| --- | --- |
| [Announcements](../../discussions/categories/announcements) | Neue Versionen und Neuigkeiten des Projekts (hier schreibt nur das Projekt). |
| [Q&A](../../discussions/categories/q-a) | Fragen zur Installation und Bedienung. |
| [Ideas](../../discussions/categories/ideas) | Wünsche und Vorschläge für neue Funktionen. |
| [Show and tell](../../discussions/categories/show-and-tell) | Was du mit Delta HydraGen gebaut oder gemessen hast. |

Sicherheitslücken gehören weder in Issues noch in Diskussionen: siehe [SECURITY.de.md](SECURITY.de.md).

## Was in eine gute Meldung gehört

| Angabe | Wo du sie findest |
| --- | --- |
| Version von App und Server | Einstellungen → Allgemein, «Über Delta HydraGen»: Version der App und des Delta HydraGen Servers. Oder Menü im Infobereich → «Über Delta HydraGen». |
| System | Windows 10 oder 11 mit Build (`winver`) bzw. Linux-Distribution und Version; bei Linux dazu `.deb` oder AppImage |
| Grafikkarte, Treiber, Arbeitsspeicher | Seite «Bench» (Hardware und Benchmark) oder `nvidia-smi` |
| Modell | Name und Datei, z. B. `Qwen4-35B-A3B-UD-Q4_K_XL`; in der App geladen oder eigene Datei |
| Schritte | Was du getan hast, was du erwartet hast, was passiert ist. So genau, dass es jemand nachstellen kann. |
| Bildschirmfoto | Bei Fehlermeldungen mit aufgeklappten «Einzelheiten» |
| Protokoll des Servers | Einstellungen → «Expertenmodus» einschalten → Reiter «Experten» → «Protokoll des Servers» → Kopieren. Hilfreich, wenn ein Modell nicht startet, abbricht oder hängt. |
| Bei Werkzeugen oder MCP-Servern | Welches Werkzeug bzw. welcher MCP-Server (Programm oder Adresse, ohne Schlüssel), dazu das «Protokoll» des Servers unter Einstellungen → Werkzeuge → «MCP-Server» |
| Bei Claude Code oder anderen Programmen | Programm und Version, die gesetzten Umgebungsvariablen und, wenn möglich, die Fehlermeldung des Programms |

Vorlage zum Kopieren:

```text
Version App / Server:
System:
Grafikkarte, Treiber, Arbeitsspeicher:
Modell (Datei):
Schritte:
Erwartet:
Passiert:
```

**Vor dem Senden ansehen:** Protokoll und Bildschirmfotos können Pfade mit deinem Benutzernamen, Dateinamen und
Inhalte aus Chats zeigen. Kürze, was niemand sehen soll, schick nie Schlüssel oder Tokens mit und hänge keine
vertraulichen Dateien an.
