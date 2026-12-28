# When space drops cache

*Prompt-Cache-Ökonomie der Kontext-Komprimierung in einer lang laufenden Agenten-Sitzung.*

Sanitisierte Engineering-Fallstudie, 27.12.2026. Nur aggregierte Zähler - keine Prompts, kein
Nachrichtentext, keine Session-IDs, keine Pfade, keine Zugangsdaten.
Siehe [DISCLAIMER.md](../DISCLAIMER.md) und [SECURITY.md](../SECURITY.md).

---

## 1. Die Sitzung, die teuer wurde

Ein einzelner Operator betreibt eine Flotte langlebiger Agenten-Profile auf einer Maschine: einen
Hauptchat, mehrere Spezialisten-Profile, delegierte Unter-Sitzungen und geplante Jobs. Alle Profile
sprechen über ein Gateway mit Modellanbietern. Der Anbieter rechnet **gecachte Prompt-Tokens zu
einem Bruchteil des vollen Input-Preises** ab, und der Agent ist darauf gebaut: System-Prompt, Tools
und Konversation gehen als stabiler Prefix raus, damit der Anbieter ihn wiederverwenden kann.

Die Flotte lief tagelang mit **automatischer Kontext-Komprimierung**: Sobald eine Sitzung eine
Token-Schwelle überschritt, ersetzte der Agent die Mitte des Transkripts durch eine vom Modell
geschriebene Zusammenfassung und machte weiter. Über acht Tage lief der Kompressor **714 Mal**.

Im selben Zeitraum lag die Cache-Trefferquote gewöhnlicher Calls bei 92,1 %. Die Calls des
Kompressors lagen bei 9,9 % - und erzeugten ein Drittel aller Output-Tokens. Das ist die
Beobachtung, um die es hier geht.

![Prefix-Cache vor und nach der Kompaktion](diagrams/prefix-cache.svg)

## 2. Wie die Zahlen entstanden sind

**Quelle.** Lokale SQLite-State-Datenbanken der Agenten-Runtime, Tabelle `session_model_usage`: die
Datenbank des Default-Profils für alle Zeilen außer einer, dazu die Datenbank eines
Spezialisten-Profils für die eine Zeile in Abschnitt 6 (in `data/split-2026-12-26.csv` als
`in_day_total = no` gekennzeichnet). Jede Zeile aggregiert eine Sitzung, ein Modell und eine
Task-Klasse (`''` für gewöhnliche Turns,
`'compression'` für Zusammenfassungen, dazu kleine Hilfsklassen wie Titel-Erzeugung). Genutzte
Spalten: `api_call_count`, `input_tokens` (ungecachte Prompt-Tokens), `cache_read_tokens`,
`output_tokens`, `estimated_cost_usd`, `first_seen`.

**Fenster.** `2026-12-20 00:00` bis `2026-12-27 01:30` Ortszeit - acht Kalendertage: sieben volle
Tage plus die ersten 90 Minuten des achten. Der 27.12. ist ein Teil-Tag und als solcher
gekennzeichnet. Die Vorher-Werte sind ein Snapshot vom 2026-12-27; das Nachher-Fenster
(2026-12-27 01:30 bis 2026-12-28 14:13) wurde am 2026-12-28 14:13 aus derselben Tabelle gelesen
(`data/post-change-2026-12-28.csv`). Weil Zeilen nach `first_seen` geschlüsselt sind, liefert ein
späteres Ablesen größere Zahlen für alte Eimer - jedes Fenster behält deshalb die Werte des
Zeitpunkts, an dem es gelesen wurde.

**Definitionen.**

- `cache_hit_share = cache_read_tokens / (input_tokens + cache_read_tokens)`. Die Runtime speichert
  ungecachte Prompt-Tokens in `input_tokens`, der Nenner ist also der ganze Prompt.
- *Kompression* = Zeilen mit `task = 'compression'`; *Nicht-Kompression* = alle anderen Task-Klassen.
- *Hauptchat* (in der Tages-Tabelle) = Zeilen mit leerer Task-Klasse.
- Kosten = die Schätzung des Clients, die pro Zeile gespeichert ist, aufsummiert. **Keine
  Rechnung**; die Preistabelle der Runtime auf die Token-Zahlen angewandt. Preis-Snapshots des
  Anbieters können abweichen.
- Zeilen sind pro Sitzung und Task, nicht pro Call: es gibt keine Zeitstempel pro Call, deshalb
  entstehen Stundenwerte durch Bündeln der aggregierten Zeilen nach ihrer Erst-Sichtung. Als
  indikativ lesen.

**Sanitisierung.** Session-IDs wurden durch Rang-Labels ersetzt (`S01`...`S27`), Profil- und
Bot-Namen werden nicht veröffentlicht, Modellnamen bleiben, weil Preis und Cache-Verhalten von
ihnen abhängen. Die Datendateien in `data/` liegen im Repository; jede Tabelle hier lässt sich
daraus nachrechnen (Trefferquote, Pro-Call-Mittel und Break-Even sind Arithmetik auf den Dateien).
Zwei Dateien tragen nur abgeleitete Quoten: `data/hourly-2026-12-26.csv` und
`data/split-2026-12-26.csv` haben keine Token-Spalten. `prompt_tokens_total` in
`data/per-call-2026-12-26.csv` ist `uncached + cache_read`.

## 3. Die neutralen Vergleichswerte

Wichtig ist nicht eine einzelne Zahl, sondern eine faire Basis. Drei Vergleiche sind ohne
Zusatzannahmen möglich: nach Task-Klasse über das ganze Fenster, pro Tag, und pro Modell innerhalb
eines Tages.

### 3.1 Task-Klasse, acht Tage

| Klasse | Calls | Uncached Input | Cache-Read | Trefferquote | Output | Gesch. Kosten |
|---|---:|---:|---:|---:|---:|---:|
| Alle Calls | 15.214 | 93.441.171 | 975.300.795 | **91,3 %** | 19.944.236 | 27,84 $ |
| Nicht-Kompression | 14.500 | 83.448.375 | 974.199.238 | **92,1 %** | 13.616.303 | 24,74 $ |
| Kompression | 714 | 9.992.796 | 1.101.557 | **9,9 %** | 6.327.933 | 3,10 $ |
| *Anteil der Kompression* | *4,7 %* | *10,7 %* | *0,1 %* | | *31,7 %* | *11,1 %* |

Kompression ist ein kleiner Anteil der Calls und ein großer Anteil von allem, was teuer ist: mehr
als jeder zehnte ungecachte Input-Token, fast jeder dritte Output-Token und 11,1 % der Ausgaben.
Ihr gecachter Anteil ist vernachlässigbar (0,1 %).

### 3.2 Tag für Tag (gleiche Rechnung, keine Modell-Mix-Korrektur)

| Datum | Calls | Treffer | Hauptchat | Kompressions-Calls | Kompression |
|---|---:|---:|---:|---:|---:|
| 2026-12-20 | 1.661 | 92,9 % | 94,1 % | 69 | 5,6 % |
| 2026-12-21 | 2.272 | 91,9 % | 93,1 % | 89 | 6,7 % |
| 2026-12-22 | 1.321 | 87,7 % | 88,2 % | 31 | 4,7 % |
| 2026-12-23 | 1.835 | 90,7 % | 91,5 % | 66 | 6,8 % |
| 2026-12-24 | 748 | 93,5 % | 94,1 % | 27 | 9,8 % |
| 2026-12-25 | 3.216 | 93,3 % | 93,9 % | 113 | 7,6 % |
| 2026-12-26 | 3.857 | 88,7 % | 89,4 % | 319 | 16,2 % |
| 2026-12-27 (00:00-01:30) | 304 | 97,6 % | 97,4 % | 0 | n/a |

Zwei Beobachtungen überleben das Rauschen:

- Die Trefferquote des Kompressors liegt **an jedem der sieben vollen Tage zwischen 4,7 % und
  16,2 %**; der Hauptchat liegt an jedem Tag bei 88-97 %. Diese Lücke hängt nicht davon ab, welchen
  Tag man wählt.
- Der Tag mit den meisten Kompressions-Calls (26.12. mit 319) ist auch der Tag mit der
  zweitniedrigsten Gesamt-Trefferquote der sieben vollen Tage (88,7 %), hinter dem 22.12. (87,7 %)
  mit nur 31 Kompressions-Calls. Über acht Tage trägt die Korrelation also **nicht** - was die
  Zahl sonst noch bewegt, steht in Abschnitt 6.

### 3.3 Gleicher Tag, gleiches Modell (2026-12-26)

Modell-Identität ist Teil des Cache-Keys und Preise unterscheiden sich pro Modell, deshalb hält
der sauberste Vergleich das Modell fest:

| Modell | Klasse | Calls | Uncached Input | Cache-Read | Trefferquote | Gesch. Kosten |
|---|---|---:|---:|---:|---:|---:|
| deepseek/deepseek-v4.1-flash-1214 | Nicht-Kompression | 1.022 | 7.865.219 | 55.687.604 | 87,6 % | 1,225 $ |
| deepseek/deepseek-v4.1-flash-1214 | Kompression | 115 | 1.176.559 | 181.096 | 13,3 % | 0,119 $ |
| xiaomi/mimo-v2.6-flash | Nicht-Kompression | 2.516 | 19.613.219 | 183.139.981 | 90,3 % | 5,082 $ |
| xiaomi/mimo-v2.6-flash | Kompression | 204 | 1.900.591 | 412.158 | 17,8 % | 0,571 $ |

Die Lücke hält in beiden Modellen. Sie ist kein Modell-Mix-Artefakt.

### 3.4 Streuung über die Sitzungen am 2026-12-26

Die 319 Kompressions-Calls jenes Tages verteilten sich auf 27 Sitzungen; die vier stärksten allein
trugen 161 (die vollständige Liste steht in `data/compression-sessions-2026-12-26.csv`):

| Sitzung | Kompressions-Calls | Uncached Input | Cache-Read | Trefferquote | Output | Gesch. Kosten |
|---|---:|---:|---:|---:|---:|---:|
| S01 | 53 | 482.623 | 84.224 | 14,9 % | 405.364 | 0,052 $ |
| S02 | 37 | 517.745 | 34.816 | 6,3 % | 249.618 | 0,142 $ |
| S03 | 37 | 452.853 | 81.016 | 15,2 % | 202.443 | 0,114 $ |
| S04 | 34 | 357.769 | 53.888 | 13,1 % | 271.232 | 0,035 $ |

Dreiundfünfzig Kompaktionen an einem Tag in einer einzigen Sitzung sind das Muster "zu viel, zu
früh" in Reinform: jede von ihnen hat dieselbe Konversation erneut neu geschrieben.

### 3.5 Gegenrechnung auf denselben Zeilen

Die Kompressions-Requests bewegten **11.094.353** Prompt-Tokens (ungecacht + gecacht). Wären sie
mit der gemessenen Basis von 91,3 % Cache-Treffern aller Calls bedient worden, wären davon nur
**965.209** Tokens zum Vollpreis angefallen. Bezahlt wurden **9.992.796** - Faktor **10,4**, also
9.027.587 ungecachte Input-Tokens, die ein warmer Prefix vermieden hätte. Das ist Arithmetik auf
den gemessenen Token-Zahlen; sie unterstellt, dass die Basis-Trefferquote die richtige Referenz
ist - genau das kann ein Kompressor-Request strukturell nicht haben (Abschnitt 4).

## 4. Warum Komprimierung cache-feindlich ist

Drei Mechanismen, jeder in Quellcode und Doku des Agenten belegt:

1. **Prefix-Matching.** Cache-Treffer verlangen einen passenden Prefix. *"Adding or removing
   messages in the middle invalidates the cache for everything after"* (Doku, Abschnitt
   "Cache-aware design patterns"). Genau das tut eine Kompaktion: sie ersetzt eine Spanne von
   Nachrichten durch eine Zusammenfassung. Dieselbe Doku hält fest, dass der System-Prompt-Breakpoint
   überlebt und das rollierende Fenster den Cache innerhalb von ein bis zwei Turns wieder aufbaut -
   deshalb liegt der Hauptchat weiter bei 88-97 % und fällt nicht auf null.
2. **System-Prompt-Neuaufbau.** `agent/system_prompt.py` baut den Prompt einmal pro Sitzung und nur
   bei Kontext-Komprimierung neu; der Modul-Docstring nennt den Grund: *"so the upstream prefix cache
   stays warm"*. Jede Kompaktion rendert damit auch die volatile Schicht (Skills-Index, Memory,
   Zeitstempel-Zeile) neu - eine zweite Änderung am Prefix.
3. **Die Zusammenfassung ist ein One-Shot-Request.** `is_one_shot_request()` im Cache-Modul liefert
   wahr für Requests, die *"no later call can read back from cache: no tools, no assistant/tool
   turns, at most one user turn (compression summaries, titles, MoA synthesis)"*. Ein Cache-Marker
   dort *"only buys a cache write ... that nothing ever reads"*. Kompression wird dort ausdrücklich
   genannt.

Eine Kompaktion kostet also dreifach: sie zahlt den Vollpreis für die Spanne, die sie
zusammenfasst, sie schreibt die Zusammenfassung als Output-Tokens, und das umgeschriebene
Transkript ist für den nächsten Turn ein kalter Prefix.

## 5. Zu früh, zu oft - die Rechnung

Gemessen am 2026-12-26 (319 Kompressions-Calls; Rohsummen und Pro-Call-Mittel in
`data/per-call-2026-12-26.csv`):

| | Kompressions-Call | Gewöhnlicher Hauptchat-Call |
|---|---:|---:|
| Prompt-Tokens pro Call | 11.506 | 77.286 |
| Output-Tokens pro Call | 6.278 | 2.152 |

Der Kompressor ist kurz und output-lastig, der gewöhnliche Turn lang und input-lastig. Deshalb ist
eine Kompaktion pro Call billig und pro Ereignis teuer, sobald der Prefix neu aufgebaut werden muss.

Break-Even-Illustration. Eine Kompaktion eines Kontexts von `C` Tokens kostet `C * P_in` (der
Zusammenfasser liest die Spanne) plus `S * P_out` (die Zusammenfassung) plus `C_r * P_in` (der
umgeschriebene Prefix ist im nächsten Turn kalt). Jeder folgende Turn spart
`(C - C_r) * P_cache_read`. Nach wie vielen Turns ist das bezahlt?

`turns = (C * P_in + S * P_out + C_r * P_in) / ((C - C_r) * P_cache_read)`

Mit `C = 64.000` (konfigurierte Schwelle), `C_r = 12.800` (20 % von `C`, konfiguriertes
Ziel-Verhältnis), `S = 6.278` - gerechnet mit 6.300 (gemessener Mittelwert Output pro
Kompressions-Call, siehe `data/per-call-2026-12-26.csv`), Preise pro 1M Tokens:

| Preis-Szenario | Input | Cache-Read | Output | Verhältnis | Break-Even |
|---|---:|---:|---:|---:|---:|
| A: Listenpreis eines günstigen Modells | 0,14 | 0,0028 | 0,28 | 50:1 | **87 Turns** |
| B: konservativ 4:1 auf dem günstigen Modell | 0,14 | 0,035 | 0,28 | 4:1 | **7 Turns** |

Szenario A stimmt für `xiaomi/mimo-v2.6-flash` exakt (der Listenpreis reproduziert die gespeicherten
Kosten an jenem Tag auf die letzte Stelle). Szenario B ist die bewusst konservative Untergrenze:
kostete ein gecachter Read ein Viertel eines frischen Input-Tokens statt 1/50, schrumpft der
Break-Even auf 7 Turns. Ein Fit an die gespeicherten deepseek-Kosten ergab ebenfalls ein
Verhältnis von 4:1; er steht nicht als eigenes Szenario im Text, weil der Fehler pro Zeile zu groß
ist (mittlerer relativer Fehler 37 % über 106 Zeilen), um eine Tagessumme zu tragen.
Die ehrliche Lesart: **der Break-Even liegt zwischen etwa sieben und fast neunzig Turns.** Eine Sitzung, die alle 10 bis 30 Turns komprimiert, erreicht ihn nie, und jede Kompaktion davor ist
ein Nettoverlust gegenüber dem einfachen Weiterführen des gecachten Kontexts. Die gemessene
Konfiguration (`threshold_tokens: 64000`, `target_ratio: 0.20`) verspricht das Gegenteil: bei 5-8k
neuen Tokens pro Turn erreicht eine lange Sitzung den nächsten Trigger in etwa zehn Turns.

## 6. Was die Zahl sonst noch bewegt hat

Zuordnung am 2026-12-26 aus denselben Zeilen, getrennt nach Sitzungsart (Hauptchat-Sitzungen haben
IDs mit lokalem Prefix, delegierte Kind-Sitzungen nicht; `data/split-2026-12-26.csv`):

| Sitzungsart | Calls | Trefferquote | Gesch. Kosten |
|---|---:|---:|---:|
| Lokale (Hauptchat-)Sitzungen | 2.859 | 90,5 % | 3,43 $ |
| Delegierte Kind-Sitzungen | 998 | 84,5 % | 3,57 $ |

**Der größte Einzeltreiber des Cache-Einbruchs an diesem Tag war nicht die Kompression - es war
die Delegation.** Jede Kind-Sitzung startet mit frischem Prefix: sie muss ihren Cache erst
schreiben und zahlt den System-Prompt zum Vollpreis, bevor sie überhaupt einen Treffer bekommt.
Knapp 1.000 Calls zu 84,5 % kosteten mehr als die 714 Kompressions-Calls über acht Tage.

Ein Spezialisten-Bot-Profil, das an diesem Tag viel lief, ist **kein** Cache-Problem: 913 Calls,
95,0 % Trefferquote, 1,10 $ (`data/split-2026-12-26.csv`, dritte Zeile - eigene State-Datenbank,
nicht Teil der Default-Profil-Tagessumme). Das ist Volumen, nicht Cache.

Die ehrliche Aussage lautet daher: Kompression ist die **mit Abstand cache-teuerste Klasse** (9,9 %
gegen 92,1 % über acht Tage, in beiden Modellen, an jedem der sieben vollen Tage) und sie ist
**einer von zwei**
Prefix-neu-schreibenden Treibern; Delegation ist der andere und war am Spitzentag größer. Sauber
trennen lassen sich die beiden in aggregierten Zählern nicht - eine Kind-Sitzung, die komprimiert,
zählt einmal als Kind und einmal als Kompression. Abschnitt 8 hält das als Grenze fest, statt es
zu verstecken.

Stundenwerte am 2026-12-26 (alle Tasks, Bündelung nach Erst-Sichtung; alle 18 Stunden mit Calls,
Summe = 3.857 Calls und 319 Kompressions-Calls des Tages; `data/hourly-2026-12-26.csv`):

| Stunde | Calls | Trefferquote | Kompressions-Calls |
|---|---:|---:|---:|
| 00 | 86 | 93,6 % | 0 |
| 01 | 534 | 91,8 % | 37 |
| 03 | 6 | 99,9 % | 0 |
| 04 | 10 | 93,2 % | 0 |
| 05 | 45 | 88,0 % | 4 |
| 06 | 2 | 100,0 % | 0 |
| 08 | 6 | 74,6 % | 0 |
| 11 | 815 | 94,8 % | 8 |
| 12 | 43 | 54,1 % | 34 |
| 14 | 139 | 90,9 % | 0 |
| 15 | 141 | 92,0 % | 13 |
| 16 | 226 | 92,1 % | 10 |
| 17 | 209 | 84,4 % | 24 |
| 18 | 490 | 82,5 % | 27 |
| 19 | 142 | 86,2 % | 60 |
| 21 | 779 | 85,1 % | 87 |
| 22 | 32 | 89,5 % | 0 |
| 23 | 152 | 86,3 % | 15 |

Der klarste Wert ist 12:00: 43 Calls, davon 34 Kompressions-Calls, 54,1 % Trefferquote. Die
stärkste Stunde, 11:00 (815 Calls), liegt bei 94,8 % mit nur 8 Kompressions-Calls, und 21:00
kombiniert 87 Kompressions-Calls mit 779 Calls bei 85,1 % - ebenfalls konsistent mit Delegation.
Stundenwerte entstehen aus der Erst-Sichtung aggregierter Zeilen und sind indikativ; diese Tabelle
ist Kontext, kein Beleg.

## 7. Was geändert wurde

- **Auto-Komprimierung aus** in der lokalen Konfiguration: `compression.enabled: false`. Die
  Schwelle (`threshold_tokens: 64000`) bleibt in der Datei, wirkt aber nicht, solange der Schalter
  aus ist. Neue Sitzungen übernehmen die Einstellung; eine laufende behält das alte Verhalten bis
  zum Neustart.
- **Sitzungsschnitt von Hand stattdessen.** Eine knappe Starter-Datei (Auftrag, Probleme -> Lösungen,
  offene Punkte, letzte Antwort wörtlich) eröffnet die nächste Sitzung, das alte Transkript bleibt
  in der Sitzungsliste und lässt sich fortsetzen. Das tauscht ein verlustbehaftetes In-Place-Rewrite
  gegen eine bewusste Grenze mit bekanntem, kleinem Prefix.
- **Wie die ersten 90 Minuten aussehen:** 2026-12-27 00:00-01:30, 304 Calls, 0 Kompressions-Calls,
  97,6 % Trefferquote, 0,564 $. Das ist ein Teil-Tag und enthält die Sitzung, die die Änderung
  gemacht hat - ein Messwert, kein kontrolliertes Vorher/Nachher-Experiment.
- **Das Folge-Fenster.** Aus derselben Tabelle am 2026-12-28 14:13 gelesen, beginnend wo der
  90-Minuten-Messwert endet (2026-12-27 01:30), etwa 37 Stunden:

  | Fenster | Calls | Uncached Input | Cache-Read | Trefferquote | Output | Geschätzte Kosten | Kompressions-Calls |
  |---|---:|---:|---:|---:|---:|---:|---:|
  | 2026-12-27 01:30-24:00 | 1.903 | 11.187.897 | 287.092.666 | **96,2 %** | 1.765.849 | 4,93 $ | 0 |
  | 2026-12-28 00:00-14:13 | 1.233 | 4.962.808 | 280.034.176 | **98,3 %** | 905.475 | 5,23 $ | 0 |
  | **Gesamt** | **3.136** | **16.150.705** | **567.126.842** | **97,2 %** | **2.671.324** | **10,16 $** | **0** |

  Hauptchat 97,5 % über 2.851 Calls, delegierte Kind-Sitzungen 94,2 % über 311 Calls; das Fenster
  war zu 100 % `deepseek/deepseek-v4.1-flash-1214`. Rohwerte:
  `data/post-change-2026-12-28.csv`. Warum das ein Messwert und kein Experiment bleibt: die Last
  unterscheidet sich von den Vorher-Tagen (kein Delegations-Spitzentag, 311 Kind-Calls in diesen
  37 Stunden gegen 998 allein am Spitzentag 2026-12-26), Sitzungen werden von Hand statt
  automatisch geschnitten, und Zeilen werden nach `first_seen` gebündelt - ein Call nach der
  Umstellung aus einer vorher eröffneten Sitzung bleibt im alten Eimer. Die Vorher-Tabellen sind
  ein Snapshot vom 2026-12-27; ein späteres Ablesen aus einer lebenden Datenbank liefert größere
  Zahlen für dieselben Eimer (die 00:00-01:30-Scheibe las beim 2026-12-28-Snapshot schon 452 Calls,
  nicht 304), deshalb werden sie nicht neu berechnet.

![Prefix-Cache vor und nach der Kompaktion](diagrams/prefix-cache.svg)

## 8. Evidenz-Status

| Aussage | Beleg in diesem Repository | Stärke |
|---|---|---|
| Kompressions-Calls haben eine weit niedrigere Trefferquote als andere Calls | `data/reference-classes.csv`, `data/daily.csv`, `data/by-model-2026-12-26.csv` | gemessen (8 Tage, zwei Modelle) |
| Kompression trägt einen überproportionalen Anteil an ungecachtem Input, Output und Kosten | `data/reference-classes.csv` | gemessen |
| Kompression bewegt Prompt-Tokens 10,4x häufiger zum Vollpreis als die Basis | Arithmetik auf `data/reference-classes.csv` | Arithmetik, basisabhängig |
| Eine Kompaktion invalidiert den Cache hinter der umgeschriebenen Spanne | Agenten-Doku, Abschnitt "Cache-aware design patterns" (zitiert in Abschnitt 4) | dokumentiertes Verhalten, hier nicht nachgemessen |
| Der System-Prompt wird nur bei Kompression neu gebaut | Modul-Docstring des System-Prompt-Builders (zitiert in Abschnitt 4) | Quellcode-Aussage |
| Kompressions-Requests sind als One-Shot / nicht aus dem Cache lesbar klassifiziert | `is_one_shot_request` im Cache-Modul (zitiert in Abschnitt 4) | Quellcode-Aussage |
| Eine Kompaktion zahlt sich erst nach 7 bis 87 weiteren Turns aus | Break-Even-Formel in Abschnitt 5 mit zwei Preis-Szenarien | illustrative Rechnung, Annahmen benannt |
| Kompression hat den Einbruch der Tages-Trefferquote verursacht | Abschnitt 6 | **nicht belegt** - Delegation war an dem Tag größer |
| Das Abschalten der Auto-Komprimierung verbessert die Trefferquote | Abschnitt 7: 90 Minuten (304 Calls) und ein 37-Stunden-Fenster, gelesen am 2026-12-28 (3.136 Calls, 0 Kompressions-Calls, 97,2 %) | schwach (zwei Messwerte, konfundiert: andere Last, ein Modell, Erst-Sichtungs-Eimer) |
| Kompression senkt die Cache-Trefferquote in einem randomisierten Vergleich | Abschnitt 10, `data/rct-2026-12-28.csv` | gemessen (24 Läufe, 72,9 % gegen 92,0 %, p < 0,00001) |
| Kompression senkt die Sitzungskosten zum erfassten Preis dieses Modells (Cache-Read 90 % des Inputs) | Abschnitt 10, `data/rct-2026-12-28.csv`, `data/rct-price-sensitivity.csv` | gemessen für diese Workload, preisabhängig |
| Kompression senkt Kosten generell | Abschnitt 10, Sensitivitätstabelle | nicht behauptet - bei 50:1-Cachepreis kippt das Vorzeichen |
| Die Ergebnisse gelten über diese Flotte hinaus | - | nicht behauptet |

## 9. Nachrechnen

Die CSVs in `data/` sind der vollständige Datensatz hinter jeder Tabelle oben (Trefferquote,
Pro-Call-Mittel und Break-Even sind Arithmetik auf den Dateien). Zum Neuaufbau aus einer lokalen
State-Datenbank `session_model_usage` nach Tag und Task-Klasse aggregieren:

```sql
select strftime('%Y-%m-%d', first_seen, 'unixepoch', 'localtime') as day,
       sum(api_call_count)            as calls,
       sum(input_tokens)              as uncached_input,
       sum(cache_read_tokens)         as cache_read,
       round(100.0 * sum(cache_read_tokens) /
             (sum(input_tokens) + sum(cache_read_tokens)), 1) as hit_share_pct,
       sum(output_tokens)             as output,
       round(sum(estimated_cost_usd), 3) as cost_usd
from session_model_usage
where first_seen >= strftime('%s', '2026-12-20 00:00', 'utc')
  and first_seen <= strftime('%s', '2026-12-27 01:30', 'utc')
group by day
order by day;
```

Verwandte Lektüre in derselben Reihe: das ADR zu Prompt-Caching und Modell-Routing in
`scopesfrank/ai-system-architecture`, das die Kostenseite desselben Mechanismus dokumentiert
(95,6 % Cache-Trefferquote, Blended-Kosten 0,02 $ pro 1M Tokens über 30 Tage). Diese Fallstudie ist
das Gegenbeispiel: wie derselbe Cache aussieht, wenn ein Prozess den Prefix immer wieder neu
schreibt.

## 10. Ein randomisierter Test: identische Arbeit, Kompression an und aus

Die Vorher/Nachher-Messwerte aus Abschnitt 7 sind Beobachtungen. Für eine kausale Antwort wurde
dieselbe Arbeit am 2026-12-28 24-mal in frischen Sitzungen ausgeführt, randomisiert zwischen
Kompression an und aus.

**Design.** Einheit: eine frische Subagenten-Sitzung in dem Profil, das die Kompressionshistorie
der Flotte trägt. Workload: ein fester Audit über 12 englische Dokumentationsdateien (661.107
Bytes, rund 165k Tokens), jede vollständig gelesen, mit fünf deterministischen Kennzahlen je
Datei und einer kurzen Zusammenfassung - derselbe Brief, dieselben Dateien (per sha256 gepinnt),
jedes Mal dasselbe Modell (`deepseek/deepseek-v4.1-flash-1214`). Arm A: `compression.enabled:
true` mit `threshold_tokens: 64000` (die in Abschnitt 3 gemessene Einstellung); Arm B:
`compression.enabled: false`. 24 Läufe in 6 Blöcken à 4 mit je 2 A und 2 B, Armreihenfolge je
Block gemischt (Seed festgehalten). Ein Lauf zählt nur, wenn sein Ergebnis zu den erwarteten
Werten für die 12 Dateien passt.

**Ergebnis.** Alle 24 gültigen Läufe lieferten korrekte Antworten; Arm A hatte 4 bis 10
Kompressions-Calls je Sitzung, Arm B keinen. Ein zusätzlicher A-Lauf lief in die Iterationsgrenze
und lieferte keinen Report; er ist als ungültig vermerkt und wurde wiederholt - seine Kosten
stehen in der Sensitivitätszeile unten.

| Endpunkt (je Sitzung) | A (Kompression an) | B (aus) | Differenz A - B [95 %-KI] |
|---|---:|---:|---:|
| Kosten, USD | 0,0368 +/- 0,0124 | 0,0558 +/- 0,0114 | **-0,0190 [-0,0284; -0,0093]** (p = 0,0014) |
| Cache-Trefferquote | 72,9 % +/- 6,3 | 92,0 % +/- 1,6 | -19,1 Punkte [-22,9; -15,5] (p < 0,00001) |
| Uncached Input | 430.566 | 230.636 | +199.930 |
| Cache-Read | 1.280.427 | 2.775.136 | -1.494.709 |
| Output | 51.007 | 12.398 | +38.610 |
| API-Calls | 36,1 | 20,1 | +16,0 |
| Kompressions-Calls | 6,7 (4-10) | 0 | |

(Mittelwert +/- SD über 12 Sitzungen je Arm; KI per Bootstrap, p aus dem exakten
Permutationstest über alle Zuteilungen.)

**Die Richtung ist die Gegenrichtung der Hypothese.** Kompression kostete die Sitzung 34 %
weniger, nicht mehr - obwohl die Trefferquote genau wie in Abschnitt 3 beschrieben einbrach und
obwohl die Sitzung 80 % mehr API-Calls machte, viermal so viele Output-Tokens und 1,9-mal so
viele uncached Input-Tokens.

**Warum.** Jede Kompaktion schneidet den Kontext auf etwa ein Fünftel. Die gesparten
Cache-Reads sind mehr wert als der zusätzliche uncached Input und der Summary-Output - zu
diesem Cache-Preis des Anbieters. Die gespeicherte Kostenschätzung bepreist einen Cache-Read
mit 0,018 $ pro 1M Tokens gegen 0,020 $ für frischen Input: 10 % Rabatt, ein Verhältnis von
1,1 : 1. Gecachte Tokens sind also fast so teuer wie ungecachte, und die treibende Größe ist das
gesamte Prompt-Volumen, nicht die Trefferquote. Mit den Katalogpreisen der Szenarien aus
Abschnitt 5 kippt dieselbe Tokenzahl das Ergebnis:

| Cache-Read-Preis, $ pro 1M (% des Input-Preises) | Kosten A | Kosten B | A - B |
|---|---:|---:|---:|
| 0,018 (90 %) - für dieses Modell erfasst | 0,0368 | 0,0558 | -34 % |
| 0,00526 (26 %) - Break-even | 0,0204 | 0,0204 | 0 % |
| 0,0028 (14 %) - das 4:1-Szenario aus Abschnitt 5 | 0,0173 | 0,0136 | +27 % |
| 0,0004 (2 %) - das 50:1-Szenario aus Abschnitt 5 | 0,0142 | 0,0070 | +104 % |

Die kausale Aussage, die das trägt: Bei flachem Cache-Rabatt, in einer begrenzten Sitzung mit
vielen Turns nach der Kompaktion, bezahlt sich die Kompaktion; bei steilem Cache-Rabatt nicht.
Das ist die Arithmetik aus Abschnitt 5 - gemessen statt illustriert.

Rechnet man den bezahlten, aber unbrauchbaren A-Lauf (0,0615 $) gegen den Arm: Kosten je
gültigem Report 0,0419 $ für A gegen 0,0558 $ für B (-25 %); je Versuch 0,0387 gegen 0,0558
(-31 %, p = 0,0039). Abbruch: 1 von 13 A-Läufen gegen 0 von 12 B-Läufen.

**Grenzen.** Ein Workload, ein Modell, eine Schwelle, Subagenten-Sitzungen (kurzlebig, 13-54
Calls) - nicht der langlebige Hauptchat, aus dem die Acht-Tage-Daten stammen. Kosten sind die
Schätzung des Clients aus dem veröffentlichten Preis des Anbieters für das Modell. Ob
Kompression in einem langlebigen Gespräch mit einem Menschen im Loop Geld spart oder kostet,
bleibt nicht gemessen.

**Namenshinweis.** Der Desktop-Client beschriftet die laufende Kompression mit „Summarizing
thread"; der manuelle Befehl `/compact` treibt denselben Kompressor an. Beide sind die eine
Task-Klasse `compression` in der Abrechnung - es gibt keinen separaten Zusammenfassungs-Call.
