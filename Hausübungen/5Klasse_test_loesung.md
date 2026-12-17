# Praxistest PMM — 5AHWIT — Lösung Aufgabe 1 bis 3

**Test:** 9. Dezember 2026 · 40 Punkte · 80 Minuten
**Grundlage:** `5.Klasse Test.pdf` (Aufgaben 1–3) · Datendatei `teiglinge.csv` aus dem Repository
(`4AHWIT/PMM/PMM_Clara/Schulübungen/Baeckerei/teiglinge.csv` bzw.
`4AHWIT/PMM/GRG-PMM/4ahwit-y/2026-12-11__test/angabe/daten/teiglinge.csv`)

Alle Zahlen unten wurden mit R und Python aus der echten Datei `teiglinge.csv` (400 Zeilen)
nachgerechnet. Es fehlen keine Werte.

---

## Aufgabe 1 — Teiglinge in der Bäckerei (8 P)

### 1.1 Projekt anlegen (2 P)

1. RStudio → **File → New Project → Existing Directory** → den Testordner wählen
   (dort liegen `daten/teiglinge.csv` und die anderen Angabedateien).
2. **File → New File → R Script** → speichern als `analyse.R`.
3. Das Working Directory ist damit automatisch der Projektordner; `"daten/teiglinge.csv"`
   wird relativ dazu gefunden.

### 1.2 Einlesen (2 P)

Die Datei verwendet **`;` als Trennzeichen** und **`,` als Dezimalzeichen**.
Dafür nimmt man `read_csv2()` (bzw. `read.csv2()`):

```r
library(readr)
library(dplyr)

teiglinge <- read_csv2("daten/teiglinge.csv")   # ; Trenner, , Dezimalzeichen
```

**Kontrolle gegen die Datei** — die ersten vier Gewichte in der Datei sind
`79,3 · 79,3 · 79,9 · 79,8`:

```r
head(teiglinge)
str(teiglinge)
summary(teiglinge$gewicht_g)
```

```text
  linie blech gewicht_g
1    L1   201      79.3
2    L1   201      79.3
3    L1   201      79.9
4    L1   201      79.8
...
'data.frame':	400 obs. of  3 variables:
 $ linie    : chr  "L1" "L1" "L1" "L1" ...
 $ blech    : int  201 201 201 201 ...
 $ gewicht_g: num  79.3 79.3 79.9 79.8 80.4 ...
```

✅ Die gelesenen Werte stimmen mit der Datei überein (`79,3` → `79.3`).
`gewicht_g` ist numerisch (`num`), nicht Text (`chr`) — R liest also nichts falsch.
Die Datei hat 400 Zeilen (400 Teiglinge) und die Spalten `linie`, `blech`, `gewicht_g`.

> Falls eine Zahl doch als Text gelesen würde:
> `mutate(gewicht_g = parse_number(gewicht_g, locale = locale(decimal_mark = ",")))`

### 1.3 Spalte `is_ok` (2 P)

Toleranz: **78,5 g bis 81,5 g** (80 g ± 1,5 g). Teiglinge ohne Gewicht werden `NA`.

```r
teiglinge <- teiglinge |>
  mutate(is_ok = case_when(
    is.na(gewicht_g)                      ~ NA_character_,
    gewicht_g >= 78.5 & gewicht_g <= 81.5 ~ "in_Toleranz",
    TRUE                                  ~ "ausserhalb"
  ))

table(teiglinge$is_ok, useNA = "ifany")
```

```text
 ausserhalb in_Toleranz        <NA>
         39         353           8
```

✅ **39 außerhalb**, **353 in Toleranz**, **8 ohne Gewicht (`NA`)** → **392** gültige Teiglinge.

### 1.4 Kreuztabelle und Chi-Quadrat-Test (2 P)

```r
tab <- table(teiglinge$linie, teiglinge$is_ok)
tab
chisq.test(tab)
```

Kreuztabelle Backlinie × `is_ok` (`table()` lässt `NA` automatisch weg):

```text
     ausserhalb in_Toleranz
  L1          6          92
  L2          8          89
  L3          6          93
  L4         19          79
```

Mit Summen (für Aufgabe 2):

| Linie | ausserhalb | in_Toleranz | Zeilensumme |
|---|---:|---:|---:|
| L1 | 6 | 92 | 98 |
| L2 | 8 | 89 | 97 |
| L3 | 6 | 93 | 99 |
| L4 | 19 | 79 | 98 |
| **Spaltensumme** | **39** | **353** | **392** |

Testergebnis in R:

```text
	Pearson's Chi-squared test

data:  tab
X-squared = 13.331, df = 3, p-value = 0.003973
```

**Ergebnis:** X² = **13,331**, df = **3**, p-Wert = **0,003973**.
Es gehen **392** Teiglinge in den Test ein (400 − 8 fehlende Gewichte).
Der p-Wert ist kleiner als 0,05 → H₀ („Backlinie und Toleranz-Ergebnis hängen nicht
zusammen") wird verworfen; es gibt einen signifikanten Unterschied zwischen den Backlinien.

---

## Aufgabe 2 — Dieselbe Auswertung in Excel (12 P)

`baeckerei.xlsx` öffnen → „Bearbeiten aktivieren" → an Ort und Stelle speichern.
Die 8 Teiglinge ohne Gewicht zählen nicht mit; **Gesamtzahl = 392**.

### Schritt 1 — Beobachtete Häufigkeiten und Summen

| Zelle | Linie | B = „ausserhalb" | C = „in_Toleranz" | D = Zeilensumme |
|---|---|---:|---:|---:|
| Zeile 5 | L1 | 6 | 92 | `=SUMME(B5:C5)` → 98 |
| Zeile 6 | L2 | 8 | 89 | `=SUMME(B6:C6)` → 97 |
| Zeile 7 | L3 | 6 | 93 | `=SUMME(B7:C7)` → 99 |
| Zeile 8 | L4 | 19 | 79 | `=SUMME(B8:C8)` → 98 |
| **Zeile 9** | Summe | `=SUMME(B5:B8)` → **39** | `=SUMME(C5:C8)` → **353** | `=SUMME(D5:D8)` → **392** |

### Schritt 2 — Erwartete Häufigkeiten (B13 bis C16)

Formel in **B13**: `=D5*B$9/$D$9`, nach rechts und unten ziehen
(Zeilensumme × Spaltensumme ÷ Gesamtzahl).

| Zeile | Linie | B = „ausserhalb" | C = „in_Toleranz" |
|---|---|---:|---:|
| 13 | L1 | 9,7500 | 88,2500 |
| 14 | L2 | 9,6505 | 87,3495 |
| 15 | L3 | 9,8495 | 89,1505 |
| 16 | L4 | 9,7500 | 88,2500 |

Probe L1/„ausserhalb": 98 · 39 ÷ 392 = **9,75** ✅ (steht so in der Angabe)

### Schritt 3 — Abweichung: beobachtet − erwartet (B20 bis C23)

Formel in **B20**: `=B5-B13`, nach rechts und unten ziehen.

| Zeile | Linie | B = „ausserhalb" | C = „in_Toleranz" |
|---|---|---:|---:|
| 20 | L1 | −3,7500 | 3,7500 |
| 21 | L2 | −1,6505 | 1,6505 |
| 22 | L3 | −3,8495 | 3,8495 |
| 23 | L4 | 9,2500 | −9,2500 |

Probe L1/„ausserhalb": 6 − 9,75 = **−3,75** ✅

### Schritt 4 — Zellbeitrag: Abweichung² ÷ erwartet (B27 bis C30)

Formel in **B27**: `=B20^2/B13`, nach rechts und unten ziehen.

| Zeile | Linie | B = „ausserhalb" | C = „in_Toleranz" |
|---|---|---:|---:|
| 27 | L1 | 1,442308 | 0,159348 |
| 28 | L2 | 0,282284 | 0,031187 |
| 29 | L3 | 1,504501 | 0,166220 |
| 30 | L4 | 8,775641 | 0,969547 |

### X², df und p-Wert

| Zelle | Inhalt | Formel / Wert |
|---|---|---|
| **B32** | X² = Summe aller 8 Zellbeiträge | `=SUMME(B27:C30)` → **13,331036** |
| **B33** | df = (Zeilen−1)·(Spalten−1) | `=(4-1)*(2-1)` → **3** |
| **B34** | p-Wert bei df = 3 | `=CHIVERT(B32;B33)` → **0,003973** |
| B36 | Versuch 1: p-Wert bei df = 1 | `=CHIVERT(B32;1)` → **0,000261** |
| B37 | Versuch 1: p-Wert bei df = 6 | `=CHIVERT(B32;6)` → **0,038070** |

> Hinweis: Je nach Excel-Version/Sprache heißt die Funktion `CHIVERT`, `CHISQ.VERT.RECHTS`
> oder (älter, wie in der Vorlage) `CHIDIST`. Alle drei liefern die rechte
> Chi-Quadrat-Wahrscheinlichkeit; in deutschsprachigem Excel trennt das Semikolon die Argumente.

**Vergleich mit R:** X² = 13,331 und p = 0,003973 stimmen mit der R-Ausgabe überein ✅

---

## Aufgabe 3 — Wie X², df und p-Wert zusammenhängen (8 P)

Ausgangslage: **X² = 13,331**, **df = 3**, **n = 392**.
Grenzwerte aus der Tabelle: df 3 → 7,81 (p<0,05) · 11,34 (p<0,01) · 16,27 (p<0,001).

### 3a — p-Wert bei df = 3, 1 und 6 (2 P)

| Variante | df | p-Wert | Einordnung mit der Grenzwerttabelle |
|---|---:|---:|---|
| Aufgabe 2 (B34) | 3 | **0,003973** | 11,34 < 13,33 < 16,27 → **0,001 < p < 0,01** |
| Versuch 1 (B36) | 1 | **0,000261** | 13,33 > 10,83 → **p < 0,001** |
| Versuch 1 (B37) | 6 | **0,038070** | 12,59 < 13,33 < 16,81 → **0,01 < p < 0,05** |

**Warum ändert sich der p-Wert, obwohl X² gleich bleibt?**
Der p-Wert kommt immer aus **X² und df zusammen**. Der df legt den Maßstab der
Chi-Quadrat-Verteilung fest: Bei kleinem df (1) ist die Verteilung schmal und liegt weit
links — ein X² von 13,33 ist dort extrem unwahrscheinlich, also ist p winzig (0,000261).
Bei größerem df (6) wandert die Verteilung nach rechts und wird breiter — dasselbe X²
von 13,33 ist dort deutlich weniger extrem, also wird p größer (0,0381). Für die echte
Tabelle ist nur **df = 3** richtig; df = 1 und df = 6 dienen nur dem Vergleich.

### 3b — Versuch 2: doppelte Fallzahlen (2 P)

Werden alle acht beobachteten Häufigkeiten verdoppelt, verdoppeln sich auch alle Zeilen-
und Spaltensummen und damit **jeder erwartete Wert**. Deshalb:

- die Abweichung (beobachtet − erwartet) verdoppelt sich,
- ihr Quadrat wird **4-mal** so groß,
- der Nenner (erwartet) wird **2-mal** so groß,
- jeder Zellbeitrag wird also **2-mal** so groß → **X² = 2 · 13,331 = 26,662**.

Der p-Wert sinkt dabei von 0,003973 auf ca. **0,0000069**.

**Sind die Linien dadurch unterschiedlicher?** **Nein.** Die Anteile (Prozentsätze) pro Linie
sind völlig unverändert — nur die Stichprobe ist doppelt so groß. Die Backlinien liefern
also **nicht** unterschiedlichere Ergebnisse; man ist sich nur *sicherer*, dass der kleine
bestehende Unterschied real ist. Merksatz: **X² wächst mit der Fallzahl, die Stärke des
Zusammenhangs nicht.**

### 3c — Zweite Bäckerei: 4 × 2, aber X² = 2,1 (2 P)

df = (4−1)·(2−1) = **3**. Grenzwert für p = 0,05 bei df = 3 ist **7,81**.

2,1 < 7,81 → **p > 0,05** (exakt p ≈ **0,552**).

**Entscheidung:** H₀ („Backlinie und Toleranz-Ergebnis hängen nicht zusammen") wird
**nicht verworfen** — es gibt keinen statistischen Beleg für einen Unterschied zwischen
den vier Linien.

**Was das heißt:** Aus Sicht der Daten sind die vier Linien **nicht unterscheidbar**;
keine Linie kann als besser oder schlechter bezeichnet werden.

**Was es *nicht* heißt:** Es ist **nicht bewiesen**, dass alle vier Linien gleich gut sind.
Ein kleiner Unterschied könnte vorhanden sein, aber die Stichprobe ist zu klein, um ihn
zu zeigen. „Kein Beleg für einen Unterschied" ≠ „kein Unterschied".

### 3d — „4000-mal stärker"? (2 P)

**Nein, das darf man so nicht sagen.** X² ist **kein standardisiertes Maß** für die Stärke
eines Zusammenhangs. Es wird aus zwei Gründen allein durch die Datengröße größer:

1. **Mehr Fälle (größeres n):** Bei gleichen relativen Abweichungen wächst X² (fast)
   proportional zur Fallzahl. 362 000 Studierende gegen 392 Teiglinge sind rund 900-mal
   so viele Fälle — das treibt X² massiv nach oben.
2. **Mehr Zellen / größerer df:** Die Studierenden-Tabelle hat 10 Fachrichtungen × 6 Spalten,
   also 60 Zellen (df = (10−1)·(6−1) = 45) statt 8 Zellen (df = 3). Jede Zelle trägt einen
   eigenen nicht-negativen Beitrag bei, und der Vergleichsmaßstab (df) ist ein anderer.

Um die **Stärke** fair zu vergleichen, normiert man, z. B. mit **Cramérs V**:

$$V = \sqrt{\frac{X^2}{n \cdot (\min(r,c)-1)}}$$

- Bäckerei: V = √(13,331 / (392 · 1)) ≈ **0,18**
- Studierende: V = √(54 500 / (362 000 · 5)) ≈ **0,17**

→ Die Zusammenhänge sind **etwa gleich stark**, nicht 4000-mal verschieden. Das große X²
bei den Studierenden ist im Wesentlichen ein **Effekt der Fallzahl** (und der Tabellengröße),
kein Beleg für einen dramatisch stärkeren Zusammenhang.

---

## Kurzfassung der Ergebnisse

| Kennzahl | Wert |
|---|---|
| Teiglinge gesamt / gültig | 400 / **392** |
| in Toleranz / außerhalb / NA | 353 / 39 / 8 |
| X² | **13,331** |
| df | **3** |
| p-Wert (df = 3) | **0,003973** → H₀ verwerfen, signifikanter Unterschied |
| p-Wert (df = 1 / df = 6) | 0,000261 / 0,038070 |
| X² bei doppelten Zahlen | 26,662 (p ≈ 0,0000069) |
| p-Wert bei X² = 2,1, df = 3 | ≈ 0,552 → H₀ nicht verwerfen |
| Cramérs V Bäckerei / Studierende | ≈ 0,18 / ≈ 0,17 |
