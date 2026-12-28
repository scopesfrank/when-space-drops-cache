# When space drops cache

[![when-space-drops-cache docs](https://github.com/scopesfrank/when-space-drops-cache/actions/workflows/when-space-drops-cache-docs.yml/badge.svg)](https://github.com/scopesfrank/when-space-drops-cache/actions/workflows/when-space-drops-cache-docs.yml)

**Eine sanitisierte Engineering-Fallstudie darüber, was Kontext-Komprimierung in einer lang
laufenden, prompt-gecachten Agenten-Sitzung kostet.** Sie dokumentiert anhand gemessener
Vergleichswerte, wie zu frühes und zu häufiges Komprimieren genau das ausgibt, was die Sitzung
billig gemacht hat: ein warmer Prompt-Cache-Prefix.

> **Status: sanitisierte Referenz-Fallstudie.** Nur aggregierte Zähler. Keine Prompts, keine
> Nachrichteninhalte, keine Session-IDs, keine Dateipfade, keine Zugangsdaten, keine Kontodaten.
> Siehe [DISCLAIMER.md](DISCLAIMER.md) und [SECURITY.md](SECURITY.md).

## Die Ein-Satz-Version

Kontext-Platz freizugeben verlagert die Kosten auf den Cache: Über das Fenster von acht
Kalendertagen (sieben volle Tage plus die ersten 90 Minuten des achten) waren die Requests
des Kompressors **4,7 % aller API-Calls, aber 10,7 % der ungecachten Input-Tokens, 31,7 % der
Output-Tokens und 11,1 % der Ausgaben - bei 9,9 % Cache-Trefferquote gegen 92,1 % bei allem
anderen.**

## Die neutralen Vergleichswerte

Alle Zeilen stammen aus derselben Quelle (`session_model_usage` in der lokalen State-Datenbank des
Agenten), demselben Acht-Tage-Fenster (`2026-12-20 00:00` bis `2026-12-27 01:30`, Ortszeit),
derselben Definition der Cache-Trefferquote (`cache_read / (uncached_input + cache_read)`) und
derselben Kostenrechnung (die Schätzung des Clients, keine Rechnung).

| Klasse | Calls | Uncached Input | Cache-Read | Trefferquote | Output | Geschätzte Kosten |
|---|---:|---:|---:|---:|---:|---:|
| Alle Calls | 15.214 | 93.441.171 | 975.300.795 | **91,3 %** | 19.944.236 | 27,84 $ |
| Nicht-Kompressions-Calls | 14.500 | 83.448.375 | 974.199.238 | **92,1 %** | 13.616.303 | 24,74 $ |
| Kompressions-Calls | 714 | 9.992.796 | 1.101.557 | **9,9 %** | 6.327.933 | 3,10 $ |
| *Anteil der Kompression* | *4,7 %* | *10,7 %* | *0,1 %* | | *31,7 %* | *11,1 %* |

Derselbe Vergleich Tag für Tag, ohne Modellgenerationen zu mischen:

| Datum | Alle Calls | Hauptchat | Kompressions-Calls | Kompression |
|---|---:|---:|---:|---:|
| 2026-12-20 | 92,9 % | 94,1 % | 69 | 5,6 % |
| 2026-12-21 | 91,9 % | 93,1 % | 89 | 6,7 % |
| 2026-12-22 | 87,7 % | 88,2 % | 31 | 4,7 % |
| 2026-12-23 | 90,7 % | 91,5 % | 66 | 6,8 % |
| 2026-12-24 | 93,5 % | 94,1 % | 27 | 9,8 % |
| 2026-12-25 | 93,3 % | 93,9 % | 113 | 7,6 % |
| 2026-12-26 | 88,7 % | 89,4 % | 319 | 16,2 % |
| 2026-12-27 (00:00-01:30) | 97,6 % | 97,4 % | 0 | n/a |

Modell-kontrolliert, gleicher Tag (2026-12-26):

| Modell | Klasse | Calls | Trefferquote |
|---|---|---:|---:|
| deepseek/deepseek-v4.1-flash-1214 | Nicht-Kompression | 1.022 | 87,6 % |
| deepseek/deepseek-v4.1-flash-1214 | Kompression | 115 | 13,3 % |
| xiaomi/mimo-v2.6-flash | Nicht-Kompression | 2.516 | 90,3 % |
| xiaomi/mimo-v2.6-flash | Kompression | 204 | 17,8 % |

Gegenrechnung auf denselben Zeilen: Die Kompressions-Requests bewegten 11.094.353 Prompt-Tokens.
Bei der gemessenen Basis von 91,3 % wären davon nur 965.209 zum Vollpreis angefallen - bezahlt
wurden 9.992.796, ein Faktor von **10,4** (9.027.587 ungecachte Input-Tokens).

Rohwerte: [data/reference-classes.csv](data/reference-classes.csv),
[data/daily.csv](data/daily.csv), [data/by-model-2026-12-26.csv](data/by-model-2026-12-26.csv),
[data/compression-sessions-2026-12-26.csv](data/compression-sessions-2026-12-26.csv),
[data/per-call-2026-12-26.csv](data/per-call-2026-12-26.csv),
[data/split-2026-12-26.csv](data/split-2026-12-26.csv),
[data/hourly-2026-12-26.csv](data/hourly-2026-12-26.csv) und für das Nachher-Fenster
[data/post-change-2026-12-28.csv](data/post-change-2026-12-28.csv).

## Warum Platz den Cache kostet

- Prompt-Caching ist **Prefix-Matching**: eine geänderte Nachricht in der Mitte invalidiert den
  Cache für alles dahinter (die Agenten-Dokumentation sagt das wörtlich).
- In diesem Agenten wird der System-Prompt einmal pro Sitzung gebaut und **nur bei
  Kontext-Komprimierung** neu gebaut - der Code-Kommentar nennt genau das als Grund, warum der
  Prefix-Cache warm bleibt.
- Der Kompressions-Request selbst ist ein **One-Shot-Request**: keine Tools, ein User-Turn; die
  Cache-Logik klassifiziert ihn ausdrücklich als etwas, das kein späterer Call wieder lesen kann
  (`is_one_shot_request` im Cache-Modul).
- Die Zusammenfassung muss als **Output** bezahlt werden. Am 26.12. erzeugte der Kompressor
  2.002.813 Output-Tokens in 319 Calls - 21,8 % des Tages-Outputs.

## Was geändert wurde

Die Auto-Komprimierung ist in der lokalen Konfiguration aus (`compression.enabled: false`,
Schwelle bleibt bei `64000` ohne Wirkung). Eine Sitzung wird von Hand geschnitten: eine knappe
Starter-Datei (Probleme -> Lösungen plus die letzte Antwort wörtlich) eröffnet die nächste Sitzung,
das alte Transkript bleibt in der Sitzungsliste. Der letzte Kompressions-Call in den Daten ist der
26.12. um 23:57; umgestellt wurde am 27.12. um 00:34.

Die ersten 90 Minuten nach der Umstellung (27.12. 00:00-01:30): 304 Calls, 0 Kompressions-Calls,
97,6 % Trefferquote. Das Folge-Fenster beginnt, wo dieser Messwert endet, und läuft bis zum
Zeitpunkt des Ablesens aus derselben Tabelle (28.12. 14:13), also etwa 37 Stunden:

| Fenster | Calls | Uncached Input | Cache-Read | Trefferquote | Output | Geschätzte Kosten | Kompressions-Calls |
|---|---:|---:|---:|---:|---:|---:|---:|
| 27.12. 01:30-24:00 | 1.903 | 11.187.897 | 287.092.666 | **96,2 %** | 1.765.849 | 4,93 $ | 0 |
| 28.12. 00:00-14:13 | 1.233 | 4.962.808 | 280.034.176 | **98,3 %** | 905.475 | 5,23 $ | 0 |
| **Nachher gesamt** | **3.136** | **16.150.705** | **567.126.842** | **97,2 %** | **2.671.324** | **10,16 $** | **0** |

Hauptchat 97,5 % über 2.851 Calls; delegierte Kind-Sitzungen 94,2 % über 311 Calls. Das Fenster war
zu 100 % `deepseek/deepseek-v4.1-flash-1214` - ein einziges Modell, was den Messwert brauchbar
macht, aber kein kontrolliertes Experiment: die Last ist anders (kein Delegations-Spitzentag),
Sitzungen werden von Hand statt automatisch geschnitten, und Zeilen werden nach Erst-Sichtung
gebündelt - Calls, die nach der Umstellung aus einer vorher eröffneten Sitzung kommen, bleiben im
alten Eimer. Rohwerte:
[data/post-change-2026-12-28.csv](data/post-change-2026-12-28.csv).

## Ein randomisierter Test (2026-12-28)

24 frische Subagenten-Sitzungen, identische Arbeit (12 Dokumentationsdateien, 661 KB, vollständig
gelesen), Kompression an oder aus in 6 ausgewogenen Blöcken. Kompression **senkte die
Trefferquote** von 92,0 % auf 72,9 % genau wie in den Acht-Tage-Daten - und **senkte die
Sitzungskosten um 34 %** (0,0368 $ gegen 0,0558 $, p = 0,0014, 12 + 12 Läufe). Der Haken ist der
Cache-Preis: Der erfasste Preis für dieses Modell setzt einen Cache-Read bei 90 % des
Input-Preises an (0,018 zu 0,020 $ pro 1M), ein warmer Cache spart also fast nichts, und das
gesamte Prompt-Volumen entscheidet. Beim 50:1-Cachepreis des Szenarios aus Abschnitt 5 kippt
dieselbe Tokenzahl das Vorzeichen (+104 %). Design, Grenzen und Preistabelle stehen in der
Fallstudie, Abschnitt 10. Rohwerte: [data/rct-2026-12-28.csv](data/rct-2026-12-28.csv),
[data/rct-price-sensitivity.csv](data/rct-price-sensitivity.csv).

## Die vollständige Fallstudie

| Teil | EN | DE |
|---|---|---|
| Vollständiges Dokument | [docs/case-study.md](docs/case-study.md) | [docs/case-study.de.md](docs/case-study.de.md) |

Die Fallstudie ergänzt den Mechanismus, die Break-Even-Rechnung (eine Kompaktion zahlt sich erst
nach 7 bis 87 weiteren Turns aus, je nach Cache-Preis), die ehrliche Zuordnung (delegierte
Kind-Sitzungen waren der größte Einzeltreiber an diesem Tag), einen randomisierten Test mit
Preissensitivität (Abschnitt 10) und eine Evidenz-Tabelle für jede Aussage.

## Repository-Aufbau

```text
.
├── README.md / README.de.md
├── DISCLAIMER.md                   # was das hier ist und was nicht
├── SECURITY.md                     # Redaktionsregeln für den Snapshot
├── CHANGELOG.md
├── LICENSE                         # MIT
├── docs/
│   ├── case-study.md / .de.md
│   └── diagrams/prefix-cache.svg
├── data/
│   ├── reference-classes.csv
│   ├── daily.csv
│   ├── by-model-2026-12-26.csv
│   ├── compression-sessions-2026-12-26.csv
│   ├── per-call-2026-12-26.csv
│   ├── split-2026-12-26.csv
│   ├── hourly-2026-12-26.csv
│   ├── post-change-2026-12-28.csv
│   ├── rct-2026-12-28.csv
│   └── rct-price-sensitivity.csv
└── .github/workflows/when-space-drops-cache-docs.yml + .github/validate.py
```

## Ehrliche Grenzen

Ein Operator, eine Flotte, acht Kalendertage (sieben volle Tage plus die ersten 90 Minuten des
achten) für den Vorher-Vergleich, dazu ein 37-Stunden-Messwert nach der Umstellung mit anderer Last
und einem einzigen Modell, dazu ein randomisierter Vergleich aus 24 Läufen kurzer
Subagenten-Sitzungen auf einer festen Workload - nicht der langlebige Hauptchat. Die Zähler
tragen keine Zeitstempel pro Call, und Zeilen sind nach
`first_seen` geschlüsselt; eine Differenz "vor und nach der Kompaktion" lässt sich daher nicht aus
der Stunden-Aggregation isolieren, und ein erneutes Ablesen desselben Fensters aus einer lebenden
Datenbank liefert heute größere Zahlen für alte Eimer - die Vorher-Werte sind ein Snapshot vom
27.12.2026 und werden nicht aus späteren Ablesungen neu berechnet. Kind-Sitzungen mit frischem
Prefix ziehen dieselben Zahlen nach unten. Die Kosten sind eine Client-Schätzung. Nichts hier
beweist, dass Komprimierung immer falsch ist - es zeigt, wann sie sich nicht bezahlt.

## Entwicklung & Provenienz

Isolierte lokale Entwicklung; sanitisierter Public-Snapshot ohne private History; Secrets vor der
Veröffentlichung entfernt; keine History-Rewrites, keine Rückdatierung. Erstellt 2026-12-27;
Nachher-Snapshot und randomisierter Test am 2026-12-28 aus derselben Quelle ergänzt.
