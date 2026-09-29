# Turning-point / regime-change forecast — 2026 Bundibugyo outbreak, DR Congo

**forecast_date:** 2026-09-29 (pipeline runtime contract)
**Information cutoff:** 2026-09-29T06:00Z — nothing published after this time is used.
**Output CSV:** `forecasts/turning_points/2026-09-29.csv` (40 rows = 1 country x 2 metrics x 5 events x 4 horizons)
**Scope:** **DRC only.** Other countries enter this pipeline only through the separate spillover forecast and
carry no row here (this supersedes the two-country layout of earlier rounds).
**Prior companion (mounted in-repo, not copied):** `reasoning/2026-09-22_turning-point-forecast.md` and
`forecasts/turning_points/2026-09-22.csv`.
**Round:** tenth (previous rounds 2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22).

This forecast estimates the **probability that the shape of the curve of new reported confirmed cases (and,
separately, new confirmed deaths) changes** at four point-in-time weekly snapshots. It is a regime
classification, not a count forecast; the weekly counts below are scaffolding for the regime bands, not
predictions to be read off.

**Headline change from last round.** Last round I called an 18% national fall "roughly half genuine and half
detection", flagged Ituri's 38.8% collapse in laboratory throughput as the single largest artifact risk, and
held `reacceleration` above `peak_decline` at +1 and +2. **The week since has resolved that ambiguity
decisively in favour of a real decline.** Ituri's laboratory volume rose 22.6% and its positivity fell 7.7
points; North Kivu's volume rose 7.8% and positivity fell to 9.8%; nationally, samples analysed rose 11.6%
per day while positivity fell from 18.4% to 13.3% and confirmations fell 19.3%. **More testing, lower yield,
fewer cases, in both major provinces at once** — the artifact-resistant signature of a genuine decline. I
have therefore cut `reacceleration` (0.21-0.24 → 0.15-0.18 for cases) and raised `peak_decline` at the long
horizons. Cutting the other way, and why `any_substantial_change` still rises to 0.69 by +4: the decline
**decelerated** in the last five days (trailing-7 375 on 25 Sep → 395 on 26 Sep), and **26 September produced
78 confirmed cases — the highest daily count since 14 September — driven by a new Mandima (Ituri) cluster of
25 cases against nine the day before (+177.8%), 74.1% of them ascertained as post-mortem community deaths**,
while national contact follow-up slid to **74.7%**, its worst recent value.

---

## 1. Sources actually read this round

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC national cumulative confirmed cases / deaths / recoveries, daily, 2026-05-14 → **last row 2026-09-26 (8,067 / 3,901)**. All weekly arithmetic below is built from this single series. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub INRB-UMIE/BDBV2026-Data cache runs to **2026-09-21 (7,773 / 3,759 / 1,935 recovered / 839 isolation)**; **2026-09-22 → 2026-09-26 are `insp_gap_fallbacks` / `insp_fallback` PDF parses of SitRep N°131-135**. Standing `parser_preferred_overrides` at 2026-08-08 and 2026-08-25 unchanged. **Parser artifact found — see §2.3.** |
| `data/spread-summaries/spread_summary.json` | DRC national record (line 923, INSP SitRep-by-SitRep through **N°135, reporting day 26 Sep**, plus **WHO weekly external situation report 19, data as of 20 Sep**); Ituri (1846), North Kivu (5645), Rwampara (3227), Bunia (3945), Mongbwalu (2529), Nizi (7985), Katwa (6816), Butembo (6203), Beni (10309), Komanda (11171), Lita (11659), Mangala (12102), Nia-Nia (13798), Goma (6999), Aru (9292), Aungba (10670), Kambala (13104), Miti-Murhesa (9119). |
| `data/npi-summaries/npi_summary.json` | **Laboratory record (3381) — the load-bearing series this round**: daily provincial samples analysed and positives to 26 Sep. Alert cascade (793), contact follow-up (1775), Ituri safe burial (2603), treatment/isolation census (5555), logistics (6318), points of entry (7166), North Kivu decontamination rings (8360), Ituri community engagement (9736), triage units (11305), risk communication (15920, 18261, 18911), MHPSS (19841), PSEA (20686). |
| `data/context-summaries/context_summary.json` | Laboratory-positivity interpretation record (8160), contact-follow-up record (5391), case-management/bed record (13036), safe-burial records (13605, 14853), Ituri IPC-kit record (2249), point-of-entry records (6145, 8564, 8913, 9822, 10370, 16164), Tshopo front-line-provider records (577, 30701), Bas-Uélé capacity (1655, 11654), North Kivu interpretation (18371), **WHO/INSP interpretation record (20784) including INSP key messages for 20-26 Sep**, partner support (6822), North Kivu IPC kits (9229). |
| `data/pharma-summaries/pharma_summary.json` | Case-management capacity (1152), admissions/exits and recoveries (2165), Tshopo continuity of care (3619), North Kivu CTE opening (4246), clinical-research record (4576, 4828), vaccine-development record (5922), **North Kivu vaccination-preparation record (6706)**, vaccination-coverage record (6981), Tshopo/Bas-Uélé compassionate vaccination (6984). |
| `data/context-summaries/screened_reports.json` | Report calendar: INSP decks for reporting days through **2026-09-26** (screened 2026-09-29, i.e. today) and **`2026-09-20_afro_who_reports.pdf`** (= WHO external situation report 19). Nothing later than the cutoff. |
| `data/processed/outdated_INSP_reports.csv` | Superseded-report register; checked, no effect this round. |
| `reasoning/2026-09-22_turning-point-forecast.md`, `forecasts/turning_points/2026-09-22.csv` | Prior, used for calibration (§6), and as the source of the 7-10 Sep laboratory baselines quoted for context. |

**Authority rule.** INSP daily situation reports are authoritative for the daily series; WHO AFRO weeklies are
authoritative for weekly and 21-day accounting. No WHO-weekly figure is mixed with a daily figure inside any
ratio. Where the two are used together it is only as an independent cross-check (§2.2).

**Safety boundary.** Only population-level surveillance counts, testing *volumes and positivity rates*,
bed/patient census totals, and high-level intervention status (a treatment centre opened; a vaccination
campaign launched or not yet started; a trial exists) are used. No laboratory, clinical, diagnostic, sample-
handling, treatment, dosing or experimental-design detail is retrieved, restated or inferred, and none is
needed for the forecast. Where a source mixes such material with epidemiological findings, only the
high-level finding is used.

---

## 2. Anchor, reconciliation and data integrity

### 2.1 Anchor

The latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths
is the last row of `DRC_numerical_data_daily.csv`:

> **anchor_date = 2026-09-26; anchor = 8,067 cumulative confirmed cases and 3,901 cumulative confirmed
> deaths** (crude case fatality 3,901/8,067 = **48.36%**).

Unlike the last two rounds, the anchor equals the last CSV row: the qualitative record's most recent INSP
report (N°135, published 27 Sep) is *for* the reporting day of 26 September and agrees with the CSV exactly
(8,067 / 3,901, with 2,070 recoveries and 773 patients in isolation). There is no newer reporting day in the
repository.

**Horizons** (first four Sundays strictly after forecast_date 2026-09-29, a Tuesday; WHO weeklies dated
09-06, 09-13 and 09-20 confirm Sunday week-endings):

| horizon | horizon_date | days_from_anchor (from 2026-09-26) | ISO week ending |
|---|---|---|---|
| +1 | 2026-10-04 | 4 (to 30 Sep) + 4 = **8** | W40, 28 Sep - 4 Oct |
| +2 | 2026-10-11 | **15** | W41, 5-11 Oct |
| +3 | 2026-10-18 | **22** | W42, 12-18 Oct |
| +4 | 2026-10-25 | **29** | W43, 19-25 Oct |

### 2.2 Four-way reconciliation — exact on every one of the last seven days

Reporting-day series 19-26 Sep (cumulative cases / cumulative deaths), from the CSV:
19 Sep 7,672/3,699 · 20 Sep 7,733/3,732 · 21 Sep 7,773/3,759 · 22 Sep 7,820/3,779 · 23 Sep 7,890/3,799 ·
24 Sep 7,946/3,833 · 25 Sep 7,989/3,852 · **26 Sep 8,067/3,901**.

Published daily new confirmations 20-26 Sep (SitRep N°129-135): **61, 40, 47, 70, 56, 43, 78**.
Published daily confirmed deaths 20-26 Sep: **33, 27, 20, 20, 34, 19, 49**.

* Cases: 61+40+47+70+56+43+78 = **395**, and 8,067 − 7,672 = **395**. Exact.
* Deaths: 33+27+20+20+34+19+49 = **202**, and 3,901 − 3,699 = **202**. Exact.
* **Provincial sums close on every day:** 20 Sep Ituri 34 + NK 23 + Haut-Uélé 4 = 61 ✓; 21 Sep 19+13+5+Tshopo 3 = 40 ✓;
  22 Sep 35+11+Sud Ubangi 1 = 47 ✓; 23 Sep 31+31+6+Bas-Uélé 1+Tshopo 1 = 70 ✓; 24 Sep 35+17+3+Bas-Uélé 1 = 56 ✓;
  25 Sep 31+9+3 = 43 ✓; 26 Sep Ituri 57 + NK 17 + Haut-Uélé 3 + Bas-Uélé 1 = **78** ✓.
* **Community / intra-CTE death splits close on every day:** (22+11), (14+13), (13+7), (11+9), (23+11),
  (10+9), (34+15) = 33, 27, 20, 20, 34, 19, 49 = **202** ✓.
* **Each province's daily laboratory positives equal its daily new confirmations on every day** (§3.3), so
  there is no re-sampling inflation and no cross-provincial mis-assignment.
* **WHO external situation report 19 (data as of 20 September) cross-validates the series exactly on four
  independent quantities:** cumulative **7,733 cases / 3,732 deaths** at 20 September (identical to the CSV
  row); "a further **475** confirmed cases and **222** confirmed deaths since report 18" (my hand-computed
  W38 is 7,733 − 7,258 = **475** and 3,732 − 3,510 = **222**); 21-day national total 31 Aug - 20 Sep =
  **1,633** (from the series, 7,733 − 6,100 = **1,633**); and "**a decrease of 5.0%** on the preceding 21
  days" (preceding 21 days 10-30 Aug = 6,100 − 4,381 = **1,719**; 1,633/1,719 = 0.94997 = **−5.0%**). Exact
  on all four.

**There is no reconciliation batch anywhere in W38 or W39.** The 22 July harmonisation (+272 cases / +174
deaths) remains the only such event in the outbreak.

### 2.3 A demonstrable parser mis-assignment in the auxiliary columns (cases and deaths unaffected)

The CSV's `national_suspected_cases_in_isolation` reads **885 (22 Sep), 453 (23 Sep), 446 (24 Sep), 474
(25 Sep)**. The INSP laboratory record gives **453, 446 and 474 new samples analysed** on 23, 24 and 25
September respectively — an exact three-for-three match. The narrative meanwhile reports **893** patients in
isolation/ETC on 23 Sep, **848** on 24 Sep, **828** on 25 Sep and **773** on 26 Sep. The metadata's fallback
parse for the same three days also records `national_cumulative_recovered_cases` of **70, 56, 43**, which are
exactly that day's **laboratory positives** (70, 56, 43) — the combined CSV correctly blanked those, but
retained the mis-parsed isolation figures.

**Consequence:** the isolation column is unusable for 23-25 September and I do not use it; I use the narrative
census instead. **Cases and deaths are unaffected** — they reconcile exactly on all seven days and against WHO
report 19 — so the anchor is sound. The 2026-09-16 deaths cell is blank in the CSV; SitRep N°125 gives
**3,605**, which I use only inside the trailing-7 death calculation and flag where used.

---

## 3. Growth read — new confirmed cases

### 3.1 Weekly (Mon-Sun) confirmed cases and the W39 projection

| ISO week | Dates | Cases (from cumulative series) | WoW ratio |
|---|---|---|---|
| W33 | 10-16 Aug | 5,021 − 4,381 = **640** | 1.105 |
| W34 | 17-23 Aug | 5,584 − 5,021 = **563** | 0.880 |
| W35 | 24-30 Aug | 6,100 − 5,584 = **516** | 0.917 |
| W36 | 31 Aug-6 Sep | 6,686 − 6,100 = **586** | 1.136 |
| W37 | 7-13 Sep | 7,258 − 6,686 = **572** | 0.976 |
| W38 | 14-20 Sep | 7,733 − 7,258 = **475** (WHO report 19 confirms 475) | **0.830** |
| **W39** | **21-27 Sep (6 of 7 days = 334)** | **projected 380 (range 369-395)** | **0.800** |

**W39 projection arithmetic.** Six observed days (21-26 Sep) total 40+47+70+56+43+78 = **334** (mean
55.67/day). Sunday factor = Sunday value ÷ that week's daily mean, over six observed Sundays:
76/(640/7=91.43) = 0.831 (16 Aug); 70/80.43 = 0.870 (23 Aug); 59/73.71 = 0.800 (30 Aug); 82/83.71 = 0.980
(6 Sep); 58/81.71 = 0.710 (13 Sep); **61/(475/7=67.86) = 0.899 (20 Sep)**. Sum 5.090, mean **f = 0.8483**.
With T the week total and weekly mean m = T/7, the six weekday days are 7m − f·m = 6.1517m = 334, so
m = **54.29/day**, Sunday 27 Sep ≈ 0.8483 × 54.29 = **46**, and **T = 7m = 380**. Naive 7/6 scaling gives
334 × 7/6 = **390**; a low Sunday (35) gives 369, a high one (61, as on 20 Sep) gives 395. I use **380** and
carry the 369-395 range into the bands.

**Rolling non-overlapping 7-day windows (ISO-alignment-free, observation only, no projection):**
Aug 23-29 = 6,041 − 5,514 = **527** · Aug 30-Sep 5 = 6,604 − 6,041 = **563** · Sep 6-12 = 7,200 − 6,604 =
**596** · Sep 13-19 = 7,672 − 7,200 = **472** · **Sep 20-26 = 8,067 − 7,672 = 395**.
Ratios 1.068, 1.059, **0.792**, **0.837**.

**Trailing 7-day total, day by day (cum(D) − cum(D−7)):** 19 Sep **472**, 20 Sep **475**, 21 Sep **428**,
22 Sep **416**, 23 Sep **415**, 24 Sep **405**, 25 Sep **375**, **26 Sep 395**. Eleven of the last thirteen
daily readings are below the one before, but **the last reading turned up** and the fall has been slowing:
from 428 (21 Sep) to 395 (26 Sep) is r = ln(0.9229)/5 = −0.016048/day, a weekly ratio of exp(−0.1123) =
**0.894**, against 0.800-0.837 for the full-week comparisons. Equivalently, the last four days (23-26 Sep,
**247**) exceed the preceding four (19-22 Sep, **206**).

### 3.2 Growth rates and Rt proxies, cases

r = ln(ratio)/n days; **Rt proxy = exp(r × Tg) with Tg = 14 days**. Tg = 14 d is the convention I have used
in every round of this series for Bundibugyo-virus Ebola disease; it is a modelling convention, not a
measurement, and the sensitivity is given in §7.

| Window | Ratio | ln(ratio) | r (/day) | halving | **Rt proxy** |
|---|---|---|---|---|---|
| 1 week, ISO (475 → 380) | 0.80000 | −0.22314 | **−0.031878** | 21.7 d | **0.64** |
| 1 week, rolling (472 → 395) | 0.83686 | −0.17810 | −0.025443 | 27.2 d | **0.70** |
| 2 weeks (572 → 380) | 0.66434 | −0.40897 | −0.029212 | 23.7 d | **0.66** |
| 3 weeks (586 → 380) | 0.64846 | −0.43316 | −0.020627 | 33.6 d | **0.75** |
| 4 weeks (516 → 380) | 0.73643 | −0.30587 | −0.010924 | 63.4 d | **0.86** |
| 14-day non-overlapping (1,159 → 867) | 0.74806 | −0.29027 | −0.020734 | 33.4 d | **0.75** |
| WHO 21-day (1,719 → 1,633) | 0.94997 | −0.05132 | −0.002444 | 283.7 d | **0.97** |

(14-day windows: Aug 30-Sep 12 = 7,200 − 6,041 = **1,159**; Sep 13-26 = 8,067 − 7,200 = **867**. The WHO
21-day window ends 20 September and therefore contains only the *first* week of the decline; it is a lagging
check, not a confirmation of W39.)

**Read: the reported national case curve is in the second week of a clear, broad-based decline of roughly
17-20% per week, with a halving time of about 22-27 days on the one- and two-week views.** Every look-back
window from one to four weeks now sits below 1; the fortnightly view has gone from +5.8% two rounds ago to
−2.0% last round to **−25.2%** now. The one qualification that matters is that the decline **decelerated in
the last five days** (implied weekly ratio 0.894) and the newest day is the highest in twelve days.

### 3.3 Provincial decomposition — the two epicentres are now declining together

Like-for-like Monday-Saturday windows (14-19 Sep against 21-26 Sep; Sundays excluded on both sides so the
comparison is calendar-matched):

| Province | 14-19 Sep | /day | 21-26 Sep | /day | ratio | r (/day) | Rt proxy | share (21-26) |
|---|---|---|---|---|---|---|---|---|
| Ituri | 254 | 42.33 | **208** | **34.67** | **0.819** | −0.028542 | **0.67** | **62.3%** |
| North Kivu | 121 | 20.17 | **98** | **16.33** | **0.810** | −0.030118 | **0.66** | **29.3%** |
| Haut-Uélé | 26 | 4.33 | 20 | 3.33 | 0.769 | −0.037481 | 0.59 | 6.0% |
| Tshopo | 11 | 1.83 | 4 | 0.67 | 0.364 | — | — | 1.2% |
| Bas-Uélé | 2 | 0.33 | 3 | 0.50 | 1.500 | — | — | 0.9% |
| Sud Ubangi | 0 | 0.00 | 1 | 0.17 | — | — | — | 0.3% |
| **Total** | **414** | **69.00** | **334** | **55.67** | **0.807** | −0.030673 | **0.65** | 100% |

**This is the structural change of the round.** Last round Ituri was flat (ratio 1.016, Rt proxy 1.03) while
North Kivu halved (0.526) — a configuration I judged internally inconsistent and therefore unstable. This
round the two provinces are declining at almost exactly the same rate (0.819 and 0.810) and Haut-Uélé with
them. A coherent, multi-province decline is a far more persistent configuration than last round's.

**WHO report 19 (21-day windows 10-30 Aug vs 31 Aug-20 Sep) describes the handover that has since completed:**
national **1,719 → 1,633 (−5.0%)**; **Ituri 1,255 → 931 (−25.8%)**, deaths 654 → 448 (−31.5%), share of newly
reported cases 73.0% → 57.0%, with seven Ituri zones (Adja, Aru, Ariwara, Aungba, Boga, Kambala, Mahagi)
reporting no case in the 21 days; **North Kivu 341 → 589 (+72.7%)**, deaths 228 → 296 (+29.8%), share 19.8%
→ 36.1%, described as "continued broad-based intensification, **reaching its highest incidence in mid-September
before an apparent decline in the most recent days**" across Katwa, Beni, Butembo and Musienene; Haut-Uélé
−18.3%; Tshopo 10 → 20; Bas-Uélé 3; Sud Ubangi 1. Health-zone level: **Beni +130.6% (62 → 143)**, Mongbwalu
+79.5% (44 → 79), Komanda +91.7% (36 → 69), Butembo +35.9%, Katwa −4.3%, against Rwampara −45.3%, Nizi
−48.6%, Bunia −29.5%, Mangala −30.0%, Nia-Nia −29.9%. **49 of 63 affected health zones (77.8%) reported at
least one case in the 21 days and 14 (22.2%) reported none** — up from 13 of 62 the week before; eight zones
have passed the 21-day threshold (Miti-Murhesa 46 d, Gety 45, Kalunguta 42, Goma 41, Mambasa 33, Aru 31,
Vuhovi 24, Mabalako 22), Mabalako and Vuhovi having crossed it during the week. WHO's own words: North Kivu's
apparent decline "in the most recent days" is exactly what the INSP dailies then confirmed.

### 3.4 The decisive test — testing volume against positivity

Daily samples analysed and positives, from the INSP laboratory record, Monday-Saturday like-for-like:

| | 14-19 Sep | 21-26 Sep | change |
|---|---|---|---|
| National samples analysed | 409, 362, 447, 377, 360, 292 = **2,247** (374.5/day) | 384, 328, 453, 446, 474, 422 = **2,507** (417.8/day) | **+11.6% per day** |
| National positives | **414** | **334** | −19.3% |
| **National positivity** | **18.42%** | **13.32%** | **−5.10 points** |
| Ituri samples | 203, 177, 204, 165, 200, 151 = **1,100** (183.3/day) | 172, 190, 257, 202, 315, 212 = **1,348** (224.7/day) | **+22.6% per day** |
| Ituri positives | **254** | **208** | −18.1% |
| **Ituri positivity** | **23.09%** | **15.43%** | **−7.66 points** |
| North Kivu samples | 151, 160, 217, 171, 116, 116 = **931** (155.2/day) | 180, 130, 162, 218, 135, 179 = **1,004** (167.3/day) | **+7.8% per day** |
| North Kivu positives | **121** | **98** | −19.0% |
| **North Kivu positivity** | **13.00%** | **9.76%** | **−3.24 points** |

Every provincial daily positives count equals that province's daily new confirmations, so positivity here is
a clean case-finding yield, not a re-sampling artifact.

**This reverses last round's central worry.** A week ago Ituri was testing 38.8% less at 61% higher
positivity — under-ascertainment. It is now testing 22.6% more at 7.7 points lower positivity —
over-ascertainment relative to last week, i.e. the fall in confirmations is happening *despite* a wider
detection window. North Kivu's positivity has now fallen across three successive periods: **24.40% (7-10 Sep)
→ 13.00% (14-19 Sep) → 9.76% (21-26 Sep)** on rising volume. That is as clean a real-decline signal as this
surveillance system can produce.

**The residual qualification.** Ituri's 224.7 samples/day is still **26.5% below** the 305.8/day it managed on
7-10 September. If Ituri's throughput returned to ~306/day at its current 15.43% yield, Ituri alone would
report 306 × 7 × 0.1543 ≈ **330 cases/week** against the ~243 implied by the current six-day run — enough on
its own to lift the national weekly total from ~380 back to ~467. **A reported jump of that kind would be
detection catch-up, not new transmission, and it would land in the `reacceleration` bucket.** This is the
single largest remaining artifact risk and it now works *upward*.

### 3.5 Corroborating non-laboratory indicators

*Supporting a real decline:*
* **Patient census falling.** Ituri 439 (19 Sep) → 442 → 432 → 429 → 440 → 394 → 385 → **380 (26 Sep)** on
  1,015 beds, occupancy 43.3% → **37.4%**, with exits exceeding or matching admissions on most days (26 Sep:
  73 admissions, 77 exits including 14 recoveries). North Kivu 376 (19 Sep) → **328 (26 Sep)**. National
  patients in isolation/ETC 893 (23 Sep) → 848 → 828 → **773 (26 Sep)**; WHO put it at 821 on 20 Sep across
  49 treatment centres/units with 1,535 active beds (59.1% national occupancy).
* **North Kivu's capacity crisis has eased materially.** The **Matanda treatment centre (Katwa) opened on
  21 September**; the province's standards-compliant bed base rose **228 → 308 → 354**; occupancy fell from
  **95.6% on 228 beds (19 Sep)** to **63.0% on 354 beds (26 Sep)**; the share of patients managed outside
  Ebola treatment centres fell from 42-45% a fortnight ago to 18.9-32.2%.
* **Validated suspected cases per day are down**: 351-427 across W38 (13-19 Sep) against **300, 321, 353,
  355, 359, 449** in W39 — a lower central level on similar alert volume (1,764-2,806/day).
* **No new health zone since Dungu on 18 September.** The national count has held at **63 of 167 affected
  health zones (37.7%)** and 246 of 3,104 health areas (7.9%) on every one of the last seven reporting days.
* **Recoveries broadly holding**: 1,726 (13 Sep) → 1,902 (20 Sep) → **2,070 (26 Sep)**, i.e. 176 then 168 per
  week.

*Supporting a stall or a rebound:*
* **The Mandima cluster.** INSP's key messages for 26 September record an **83.9% rise in notified confirmed
  cases in Ituri**, "very marked in **Mandima health zone (25 confirmed cases against nine, +177.8%)**, which
  concentrates **43.9% of the province's new confirmed cases and 74.1% of its community deaths**". Ituri's
  26 September total of 57 came from Mandima 25, Rwampara 8, Nia-Nia 7, Nizi 6, Bunia 5, Komanda 4, Kilo 1,
  Lita 1. Mandima had been running 1-5 cases/day all month. A cluster whose cases are ~80% post-mortem
  community deaths is a chain that was transmitting undetected.
* **Contact follow-up is deteriorating steadily**: 84.5% (21 Sep) → 78.3 → 83.4 → 79.2 → 77.8 → **74.7%
  (26 Sep)** on 31,034 contacts, with **Ituri at 73.2%** (from 94.0% on 18 Sep) and North Kivu 75.7%. INSP
  itself calls the rate "fluctuating and slightly down" and no province followed up all its contacts on any
  day of the week.
* **Post-mortem ascertainment keeps failing in Ituri**: safe-burial alerts 98 (21 Sep), 104 (22), 91 (23),
  72 (24) with **19 bodies unswabbed on 22 Sep at Fataki and Mandima for want of inputs**, 25 swab failures
  on 23 Sep and nine on 24 Sep; safe-burial reporting was **incomplete on 25 and 26 September**; a swab
  failed at Katwa on 26 Sep for strong community resistance. **Ituri's decontamination on 24 September was
  carried out with no hygiene kits supplied to households and no IPC kits to health establishments.**
* **Border and point-of-control leakage**: a lifeless body from Uganda intercepted at Dele (Rwampara) on
  26 Sep; two intercepted bodies unswabbed on 24 Sep; a validated live alert escaped at Poipo (Mongbwalu)
  and a confirmed case had to be recovered with security support after being released; **46% of travellers
  refused screening at the Nzebi point of control and 32% at Pluto on 25 September**; only one of Ituri's two
  validated live alerts was transferred on 26 Sep (50.0%).
* **North Kivu remains the structurally weakest large province**: **no bed available at Butembo or Katwa** on
  24 and 25 September, 32.0% of hospitalized patients outside standards, intra-treatment-centre mortality
  **39%**, no IPC kits to case households on 25 September (0 of 14).
* **Tshopo's own workforce is infected**: six of 15 patients in isolation there on 24 September are confirmed
  front-line providers (~40%), and the provisional closure of one health establishment was recommended on
  22 September. WHO's 21-day count for Tshopo doubled (10 → 20).
* **Bas-Uélé has no ambulance at all** and holds confirmed and suspected patients in non-compliant transit
  centres (Limba, Poko, Buta); INSP's 26 September messages call for **strengthened cross-border surveillance
  with South Sudan** (Dungu borders it) and for preparedness in the Fluvial Corridor provinces.

### 3.6 Intervention effects the evidence supports inside the forecast window

* **Case-management capacity (supports decline, already acting).** The Matanda opening and the 228 → 354 bed
  expansion in North Kivu are datable to 21-25 September and have demonstrably relieved the isolation
  backlog. Effect plausible from +1 onward.
* **Laboratory throughput (supports decline, already acting).** National capacity up 11.6%/day. Effect on the
  *reported* curve is immediate and, this week, downward-on-positivity.
* **Vaccination (weak and asymmetric inside the window).** ERVEBO vaccination of front-line providers was
  **launched at Bunia (Ituri) on 19 September**, and is under way in Tshopo, Bas-Uélé (from 16 September),
  Haut-Uélé and Sud Ubangi. **In North Kivu it had still not started as of 26 September** — cold-chain
  equipment only just received, 36,070 providers identified, INSP listing non-start among the pillar's
  challenges on three consecutive days. This is front-line-worker vaccination, not ring vaccination of
  contacts. I credit it with a modest downward contribution in Ituri and the small provinces at +3/+4 and
  **none in North Kivu**.
* **Therapeutics/prophylaxis trials.** WHO reports the PARTNERS trial had enrolled 515 participants across
  five treatment centres as of 20 September with preliminary results expected in roughly 4-6 weeks. At
  population level, no change in the reported curve or in crude case fatality (flat at 48.2-48.4%) is
  attributable to it within this window, and I price no effect. No methodological or clinical detail is used.
* **Community engagement and IPC.** Two-sided: real activity (9,937 home visits reaching 35,228 people in
  Ituri on 26 September; 280 community alerts including 28 deaths notified) against documented kit shortages,
  refusals and escapes. Net effect on the *reported* curve is ambiguous, which is part of why `plateau`
  carries meaningful weight.

---

## 4. Growth read — new confirmed deaths

### 4.1 Weekly confirmed deaths and the W39 projection

| ISO week | Deaths | WoW ratio |
|---|---|---|
| W34 | 2,680 − 2,378 = **302** | 0.823 |
| W35 | 2,950 − 2,680 = **270** | 0.894 |
| W36 | 3,226 − 2,950 = **276** | 1.022 |
| W37 | 3,510 − 3,226 = **284** | 1.029 |
| W38 | 3,732 − 3,510 = **222** (WHO report 19 confirms 222) | **0.782** |
| **W39** | **21-27 Sep (6 of 7 days = 169)** | **projected 198 (range 188-209)** | **0.892** |

**W39 death projection.** Six observed days (21-26 Sep) total 27+20+20+34+19+49 = **169** (mean 28.17/day).
Sunday death factors (Sunday ÷ that week's daily mean): 53/(367/7 = 52.43) = 1.011 (16 Aug); 38/43.14 = 0.881;
39/38.57 = 1.011; 51/39.43 = 1.293; 35/40.57 = 0.863; **33/(222/7 = 31.71) = 1.041 (20 Sep)**. Sum 6.100,
mean **f = 1.0167**. Solving 6.9833m... precisely: 7m − 1.0167m = 5.9833m = 169 → m = **28.24/day**, Sunday
27 Sep ≈ **29**, **T = 198**. Naive 7/6 scaling gives 197. I use **198**.

**Rolling non-overlapping 7-day death windows:** Aug 23-29 = **269** · Aug 30-Sep 5 = **264** · Sep 6-12 =
3,475 − 3,175 = **300** · Sep 13-19 = 3,699 − 3,475 = **224** · **Sep 20-26 = 3,901 − 3,699 = 202**.
Ratios 0.981, 1.136, **0.747**, **0.902**.

**Trailing 7-day death totals:** 20 Sep **222**, 21 Sep **214**, 22 Sep **202**, 23 Sep **194** (uses the
narrative 3,605 for 16 Sep, §2.3), 24 Sep **194**, 25 Sep **176**, **26 Sep 202**. As with cases, the fall
stalled and the last reading jumped — **49 confirmed deaths on 26 September, the highest daily total since
10 September**, of which **34 were community deaths confirmed post-mortem**.

### 4.2 Growth rates and Rt proxies, deaths

| Window | Ratio | ln(ratio) | r (/day) | halving | **Rt proxy** |
|---|---|---|---|---|---|
| 1 week, ISO (222 → 198) | 0.89189 | −0.11441 | −0.016344 | 42.4 d | **0.80** |
| 1 week, rolling (224 → 202) | 0.90179 | −0.10338 | −0.014769 | 46.9 d | **0.81** |
| 2 weeks (284 → 198) | 0.69718 | −0.36078 | −0.025770 | 26.9 d | **0.70** |
| 3 weeks (276 → 198) | 0.71739 | −0.33221 | −0.015820 | 43.8 d | **0.80** |
| 4 weeks (270 → 198) | 0.73333 | −0.31016 | −0.011077 | 62.6 d | **0.86** |
| 14-day non-overlapping (525 → 426) | 0.81143 | −0.20900 | −0.014928 | 46.4 d | **0.81** |
| 21-day, WHO windows (939 → 782) | 0.83280 | −0.18289 | −0.008709 | 79.6 d | **0.89** |

(14-day death windows: Aug 30-Sep 12 = 3,475 − 2,950 = **525**; Sep 13-26 = 3,901 − 3,475 = **426**. 21-day
windows on WHO's dates: 10-30 Aug = 2,950 − 2,011 = **939**; 31 Aug-20 Sep = 3,732 − 2,950 = **782**, i.e.
**−16.7%** — my own hand computation from the series on WHO's window, not a quoted WHO figure.)

### 4.3 Composition, lethality and lag

* **Weekly deaths ÷ weekly cases:** W37 284/572 = 49.7%; W38 222/475 = 46.7%; W39 198/380 = **52.1%**. The
  rise is what a lag produces in a declining epidemic (this week's deaths are drawn from last week's larger
  case pool), not a lethality shift.
* **Crude cumulative case fatality is flat:** 48.21% (19 Sep), 48.26, 48.36, 48.32, 48.15, 48.24, 48.22,
  **48.36% (26 Sep)**.
* **Composition, like-for-like Mon-Sat:** community deaths confirmed by post-mortem swab **114 (14-19 Sep) →
  105 (21-26 Sep), −7.9%**; intra-CTE deaths **75 → 64, −14.7%**; total 189 → 169, **−10.6%**. This is the
  *reverse* of last round's split (community −32.9%, intra-CTE −5.1%) and it matters: the swab-dependent
  component has stopped falling while the facility-ascertained component keeps falling. **62.1% of W39's
  confirmed deaths are community deaths**, so the death series remains the more ascertainment-coupled of the
  two metrics, and the single day that broke the trend (26 Sep, 49 deaths) was 69% community deaths.
* **Case-to-death lag assumed.** I use **7-14 days** from confirmation to confirmed death, justified from this
  series rather than from literature: the death curve turned in the same week as the case curve (both in
  W38), and deaths/cases has oscillated 46.7-52.1% over three weeks, which is what a short (≈1 week) effective
  lag produces when a large share of deaths are ascertained post-mortem *at the same time as* the case is
  first confirmed — in this outbreak a community death and its confirmation are frequently the same event.
  The practical implication is that deaths inherit the case decline quickly: a mechanical projection
  deaths(t) ≈ 0.48 × cases(t−1 week) gives W40 ≈ 0.48 × 380 = **182** and W41 ≈ 0.48 × 329 = **158**, i.e. a
  continued −8% to −13% per week.

**Read: the death curve is also declining, but more slowly than cases and with a markedly decelerating
profile (−21.8% in W38, −10.8% in W39), and it is closer to its plateau boundary than the case curve is.**
One- and 14-day-window Rt proxies sit at 0.80-0.81, the two-week at 0.70, the four-week at 0.86.

---

## 5. Regime definitions applied this round

The anchor trajectory against which every horizon is judged is:

> **the second week of a broad-based reported decline — weekly confirmed cases 586 (W36) → 572 (W37) → 475
> (W38) → ~380 (W39), i.e. −17.0% then −20.0% week-on-week and −20.8% then −16.3% on the observation-only
> rolling windows; 1-week Rt proxy 0.64-0.70, 2-week 0.66, 3-week 0.75, 4-week 0.86; Ituri (62.3% of current
> incidence) and North Kivu (29.3%) both at ratio ~0.81-0.82 with Rt proxies 0.66-0.67; corroborated by
> national testing volume up 11.6%/day at positivity down 5.1 points, by falling patient census in both
> epicentres and by no new health zone in nine days — but decelerating over the last five days (implied
> weekly ratio 0.894) and disturbed by a 78-case day on 26 September driven by a new Mandima cluster.
> Deaths: 284 (W37) → 222 (W38) → ~198 (W39), −21.8% then −10.8%, 62% of them community deaths.**

Bands (net change at the horizon endpoint versus this anchor; paths that fall then rebound, or rise then
fall back, net to `plateau`):

* **`continued_trend`** — the present decline persists at broadly its present pace and no more: weekly ratio
  at the horizon week in about **[0.78, 0.92]**. Indicative case levels **+1 ≈ 296-350, +2 ≈ 235-320,
  +3 ≈ 185-290, +4 ≈ 145-265**; deaths **+1 ≈ 155-186, +2 ≈ 125-172, +3 ≈ 100-158, +4 ≈ 80-145**.
* **`plateau`** — the fall **stops**: weekly ratio within about **±6% of 1.0** and a level within ~±10% of the
  current one, i.e. **cases ~345-420** (deaths ~185-212) at the horizon. Net near-zero change versus now. This
  is where "provincial declines are exactly offset by the Mandima cluster and by degrading follow-up" lands,
  and also where a long, slow Ebola tail lands.
* **`peak_decline`** — a clear peak (W36, 586) followed by a **consolidated, steepening, sustained** decline
  decisively below the continuation path: at least two consecutive weekly ratios **≤ 0.72** (Rt proxy ≤ ~0.52)
  and a level **≥ 25% below** the simple continuation path — indicatively **cases ≤ ~250 at +2, ≤ ~185 at +3,
  ≤ ~155 at +4**; deaths **≤ ~130 at +3, ≤ ~105 at +4** — with the decline visible in *positivity on stable or
  rising volume* in Ituri and North Kivu together and with the silent-health-zone count still rising.
* **`reacceleration`** — a substantial upward change: the horizon week is **≥10% above the current ~380**
  (deaths ≥ ~220, i.e. back above W38) **with an upward trajectory at that point**, or two consecutive weeks
  each ≥ +12%. Concrete mechanisms priced: an Ituri laboratory-throughput recovery toward ~300 samples/day at
  ~15% yield (worth ~+90 cases/week on its own); expansion of the Mandima cluster; a North Kivu resurgence at
  Beni/Mabalako/Butembo; a Tshopo, Haut-Uélé/Dungu or Bas-Uélé/Sud Ubangi breakout; or an eighth province.

**What would *not* count.** Reallocation of the unallocated Ituri treatment-centre deaths across health zones
is an attribution exercise inside a total already counted nationally — an artifact, not a regime change — and
is not priced into `reacceleration`. Nor is a further parser mis-assignment in the auxiliary columns (§2.3),
which does not touch cases or deaths.

### 5.1 Central mixture projection (sanity check on the bands)

Apportioning W39 ≈ 380 by observed 21-26 Sep shares — Ituri 237, North Kivu 111, Haut-Uélé 23, Tshopo 5,
Bas-Uélé 3, Sud Ubangi 1 — and applying weekly factors:

* *Central (A)* — Ituri ×0.88 (province declining, Mandima partly offsetting), North Kivu ×0.80, Haut-Uélé
  ×0.95, others ×1.0 → 209 + 89 + 22 + 9 = **329**, ratio **0.866**: `continued_trend`. Iterating the same
  factors gives **286** at +2, **249** at +3 and **217** at +4 — the central path stays inside
  `continued_trend` at every horizon while drifting toward the `plateau` boundary as the small provinces
  become a larger share.
* *Stall (B)* — Ituri ×1.00, North Kivu ×0.95, others ×1.0 → 237 + 105 + 23 + 9 = **374**, ratio **0.98**:
  `plateau`.
* *Accelerated burnout (C)* — Ituri ×0.65, North Kivu ×0.60, Haut-Uélé ×0.70, others ×0.70 → 154 + 67 + 16 +
  6 = **243**, ratio **0.64**: `peak_decline`.
* *Rebound (D)* — Ituri ×1.25 (Mandima expands and/or laboratory volume recovers), North Kivu ×0.85,
  Haut-Uélé ×1.10, others ×1.0 → 296 + 94 + 25 + 9 = **424**, ratio **1.12**: `reacceleration`.

The four mixtures span **243-424 at +1**, centred **329**.

### 5.2 How the four scenarios become probabilities at +1

Scenario weights at +1, from the balance of forces in §3.5-3.6: **A 0.50, B 0.22, C 0.13, D 0.15.** A carries
half the mass because the decline is now two weeks old, laboratory-corroborated and present in both
epicentres. B is large because the last five days decelerated visibly and follow-up is degrading. C is small
at eight days because nothing in the data is *accelerating* downward. D is non-trivial because of Mandima and
the 26.5% testing shortfall still outstanding in Ituri.

Each scenario is then blended with weekly reporting noise (log-ratio sd ≈ 0.12, estimated from the observed
weekly ratios 1.105, 0.880, 0.917, 1.136, 0.976, 0.830, 0.800):

| Scenario (weight) | → continued | → plateau | → peak_decline | → reaccel |
|---|---|---|---|---|
| A decline continues (0.50) | 0.70 → 0.350 | 0.14 → 0.070 | 0.11 → 0.055 | 0.05 → 0.025 |
| B stall (0.22) | 0.25 → 0.055 | 0.55 → 0.121 | 0.03 → 0.007 | 0.17 → 0.037 |
| C burnout (0.13) | 0.35 → 0.046 | 0.05 → 0.007 | 0.58 → 0.075 | 0.02 → 0.003 |
| D rebound (0.15) | 0.15 → 0.023 | 0.25 → 0.038 | 0.02 → 0.003 | 0.58 → 0.087 |
| **Total** | **0.474** | **0.236** | **0.140** | **0.152** |

Rounded to **0.47 / 0.24 / 0.14 / 0.15**, giving `any_substantial_change` = **0.53**.

---

## 6. Calibration against the mounted previous forecast

`forecasts/turning_points/2026-09-22.csv` anchored on 2026-09-19 (7,672 / 3,699) with horizons +1 2026-09-27,
+2 2026-10-04, +3 2026-10-11, +4 2026-10-18. **Only +1 (2026-09-27) has now passed**, and it is observable to
within one projected Sunday.

* **Point projections were accurate.** Last round projected **W38 = 470** (range 459-489) against an actual
  **475** — 1.1% low — and **W38 deaths = 221** against an actual **222**. The Sunday-factor method is working.
* **The +1 regime call verified.** Last round's `continued_trend` band for cases at +1 was "weekly ratios in
  about [0.80, 0.94], i.e. roughly 375-440 cases". Observed W39 ≈ **380** at ratio **0.800** — inside the band
  at its lower edge, so **`continued_trend` realised**, and it was the modal bucket at 0.45. For deaths the
  band was 175-210; observed W39 ≈ **198** — inside, and `continued_trend` was modal at 0.51. Neither
  `plateau` (would need ~445-520 cases), `peak_decline` (would need ratio ≤0.75 twice, or ≤300 by +2) nor
  `reacceleration` (would need ~560) was realised.
* **But the *reasoning* behind the number was half wrong, in a way I have now corrected.** I priced the W38
  fall as "approximately half genuine and half detection" and identified the Ituri laboratory contraction as
  the dominant artifact, expecting a detection rebound to show up as `reacceleration` at +2. Ituri's
  laboratory *did* rebound (183.3 → 224.7 samples/day, +22.6%) — **and positivity fell anyway** (23.09% →
  15.43%) and cases fell with it (254 → 208). The decline was more real than I credited. I also expected Ituri
  to stay flat and North Kivu's implausible 7.6-day halving to decelerate; instead **both converged on the
  same ~0.81 weekly ratio**, which is the coherent outcome I had assigned to `plateau`-adjacent paths.
* **Changes made as a result:**
  1. `reacceleration` for cases cut from 0.21/0.24/0.23/0.21 to **0.15/0.17/0.18/0.17**, because its principal
     stated mechanism (an Ituri detection rebound producing a reported jump) has now partly happened *without*
     producing one. The residual weight reflects the remaining 26.5% throughput gap and the new Mandima
     mechanism, which did not exist last round.
  2. `peak_decline` raised at the long horizons (0.25 → 0.28 at +3, 0.31 → 0.33 at +4) because the decline is
     now two weeks old, positivity-corroborated and present in both epicentres, with the silent-zone count
     rising from 13/62 to 14/63 and two more North Kivu zones crossing the 21-day threshold.
  3. `plateau` raised at +1 and +2 (0.19 → 0.24 and 0.19 → 0.22) because the *new* evidence of deceleration is
     concrete: trailing-7 turned up on 26 September, the last four days exceed the preceding four, and the
     five-day implied weekly ratio is 0.894 against 0.800 for the week.
  4. `continued_trend` at +1 nudged up (0.45 → 0.47), reflecting a regime that is now internally consistent
     rather than internally contradictory.
  5. **Methodological:** I have again given primacy to *positivity against volume* over short-run provincial
     exponentials — the discipline adopted after the 09-15 round's error — and this round it was the indicator
     that resolved the ambiguity correctly. I have added a standing check that the auxiliary CSV columns
     reconcile against the narrative (§2.3), after finding three days of mis-parsed isolation values.

---

## 7. Probabilities and their justification

### 7.1 Cases

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | **any** |
|---|---|---|---|---|---|---|---|
| +1 | 2026-10-04 | 8 | **0.47** | 0.24 | 0.14 | 0.15 | **0.53** |
| +2 | 2026-10-11 | 15 | **0.39** | 0.22 | 0.22 | 0.17 | **0.61** |
| +3 | 2026-10-18 | 22 | **0.34** | 0.20 | 0.28 | 0.18 | **0.66** |
| +4 | 2026-10-25 | 29 | **0.31** | 0.19 | 0.33 | 0.17 | **0.69** |

* **`continued_trend` is modal at +1 and +2 and falls to 0.31 by +4.** Simple persistence of a −8% to −22%
  weekly glide is the single most likely individual outcome at short lead: the central mixture (329, ratio
  0.866) sits squarely inside the band, two consecutive weekly ratios (0.830, 0.800) are already inside it,
  and the mechanism is corroborated at the laboratory bench in both epicentres. It decays with horizon for the
  ordinary reason that a fixed-rate glide is a measure-zero path over four weeks: by +4 the continuation path
  is ~217 cases/week, a level at which stochastic effects, a residual plateau of hard-to-reach chains, and
  single clusters like Mandima all bite proportionally harder.
* **`peak_decline` climbs 0.14 → 0.33 and becomes the largest change bucket at +3 and +4.** Evidence: national
  positivity 18.42% → 13.32% on 11.6% more samples per day; Ituri 23.09% → 15.43% on 22.6% more; North Kivu
  24.40% → 13.00% → **9.76%** across three periods; Ituri census 439 → 380 and North Kivu 376 → 328; the
  North Kivu bed base 228 → 354 with the Matanda centre opened and occupancy down to 63.0%; WHO's independent
  21-day accounting already −5.0% nationally with Ituri −25.8% and its deaths −31.5%; 14 of 63 zones silent
  over 21 days with Mabalako and Vuhovi newly crossing; no new health zone in nine days; and ERVEBO
  front-line vaccination now running in Ituri, Tshopo, Bas-Uélé, Haut-Uélé and Sud Ubangi. It is deliberately
  low at +1 (0.14) because at eight days it would need the curve to fall a further ≥28% from a level it has
  just reached, and the last five days went the other way. It is capped at 0.33 at +4 because a *consolidated*
  national decline needs Ituri — 62% of incidence — to keep falling while its contact follow-up is at 73.2%,
  its burial swabbing is failing 9-25 bodies a day, and a fresh cluster has just surfaced in Mandima.
* **`plateau` runs 0.24 / 0.22 / 0.20 / 0.19 and is the largest change bucket at +1.** This is the home of the
  visible deceleration: trailing-7 375 → 395, the last four days above the preceding four, the five-day
  implied weekly ratio 0.894, plus the two offsetting forces already in the data (provincial declines against
  Mandima plus a 74.7% follow-up rate). It is also the shape of the long Ebola tail once the large urban
  chains are broken and the residue is in Mandima, Komanda, Beni, Mabalako, Dungu and Buta. It eases slightly
  with horizon as the distribution widens in both directions.
* **`reacceleration` runs 0.15 / 0.17 / 0.18 / 0.17 — cut from last round but not eliminated.** Four concrete
  mechanisms: (i) **Mandima** — 25 cases on 26 September against nine the day before, 74.1% of Ituri's
  community deaths, in a zone that had been notifying 1-5 a day, i.e. a chain discovered late; (ii) an **Ituri
  laboratory recovery** from 224.7 to ~306 samples/day at the current 15.43% yield, worth roughly +90
  cases/week nationally as pure detection catch-up; (iii) **North Kivu's unresolved structure** — Beni
  +130.6% and Butembo +35.9% over WHO's 21 days, no bed at Butembo or Katwa, intra-CTE mortality 39%, no IPC
  kits to case households, and **front-line-worker vaccination still not started**; (iv) **new foci** — Tshopo
  with 40% of its isolated patients being its own responders, Dungu on the South Sudan border, Bas-Uélé with
  no ambulance, Sud Ubangi notifying sporadically. It peaks at +3 rather than +1 because a Mandima-type
  cluster takes one to two generations to show in the weekly total. It does not fall much by +4 because the
  geographic residue is exactly the kind that produces late flares.
* Non-monotonicity is permitted and used: `continued_trend` falls monotonically, `peak_decline` rises,
  `plateau` eases, and `reacceleration` rises then eases.

### 7.2 Deaths

| Horizon | date | days from anchor | continued | plateau | peak_decline | reaccel | **any** |
|---|---|---|---|---|---|---|---|
| +1 | 2026-10-04 | 8 | **0.51** | 0.22 | 0.11 | 0.16 | **0.49** |
| +2 | 2026-10-11 | 15 | **0.43** | 0.21 | 0.19 | 0.17 | **0.57** |
| +3 | 2026-10-18 | 22 | **0.38** | 0.19 | 0.26 | 0.17 | **0.62** |
| +4 | 2026-10-25 | 29 | **0.35** | 0.18 | 0.31 | 0.16 | **0.65** |

`any_substantial_change` is below the case value at every horizon (0.49 < 0.53, 0.57 < 0.61, 0.62 < 0.66,
0.65 < 0.69), as the lag and the smaller weekly counts require.

* **`continued_trend` is more strongly modal than for cases at +1 (0.51 vs 0.47).** The death series has two
  independent sources of downward momentum: its own two-week decline (222 → ~198) and the mechanical inheritance
  of the case decline of W38-W39 through the 7-14 day interval of §4.3, which maps to W40 ≈ 182 and W41 ≈ 158
  — both inside the `continued_trend` band. Weekly death counts are also roughly half the case counts, so a
  single noisy day moves the ratio more, which widens the band's effective coverage.
* **`peak_decline` climbs 0.11 → 0.31 but stays below the case value at every horizon.** Supporting: intra-CTE
  deaths fell 14.7% Mon-Sat while cases fell 19.3%; the two-week Rt proxy is 0.70 and the 14-day 0.81; WHO's
  21-day windows give Ituri deaths −31.5% (654 → 448) and my hand computation gives national deaths −16.7%
  (939 → 782); crude case fatality is flat at 48.2-48.4% so nothing in the fall is a lethality artifact; and
  North Kivu's bed expansion plus the fall in out-of-standard care should reduce intra-CTE mortality from its
  current 39%. Held low at +1 because the death decline *decelerated* from −21.8% to −10.8% in the week just
  ended.
* **`reacceleration` is held at 0.16-0.17, essentially level across horizons, and remains above `peak_decline`
  until +3.** The reason is the composition: **62.1% of W39's confirmed deaths are community deaths ascertained
  by post-mortem swab**, and that component has stopped falling (−7.9% against intra-CTE −14.7%) while Ituri
  is failing to swab 9-25 bodies a day for want of inputs and teams, safe-burial reporting was incomplete on
  25 and 26 September, and a swab failed at Katwa on 26 September for community resistance. A backlog of
  unswabbed community deaths that is later cleared shows up as a step in the reported death curve with no
  change in mortality — and **26 September already produced exactly that shape: 34 community deaths in one
  day, the highest single-day death total since 10 September**, 74.1% of Ituri's concentrated in Mandima.
  Secondary: contact follow-up at 74.7%, and the mechanical feed of W37-W38 cases (572 and 475) into W40.
* **`plateau` runs 0.22 / 0.21 / 0.19 / 0.18** — the "deaths settle at roughly 185-215 a week" reading. It is
  the largest change bucket at +1 and +2 for deaths, reflecting that the death ratio (0.892) is already much
  closer to 1.0 than the case ratio (0.800).

---

## 8. Leading indicators to watch (would revise these numbers fastest)

1. **Ituri laboratory volume against Ituri positivity — still the single most informative pair.** 224.7
   samples/day at 15.43% (21-26 Sep) against 183.3/day at 23.09% (14-19 Sep) and 305.8/day at 14.15%
   (7-10 Sep). **Positivity below ~12% on ≥250 samples/day would push `peak_decline` above 0.35 at +2/+3.
   A return to ≥300 samples/day at ≥15% would push `reacceleration` above 0.25 and should be read as detection
   catch-up, not new transmission.**
2. **Mandima health zone.** 25 confirmed cases on 26 September against nine the day before (+177.8%), 43.9% of
   Ituri's day and 74.1% of its community deaths; 19 bodies went unswabbed at Fataki and Mandima on
   22 September for want of inputs. **Three more days above ~15 cases would move mass decisively from
   `continued_trend` to `reacceleration`; a fall back to ≤5/day within a week would confirm a one-off
   detection of a closed chain.**
3. **North Kivu positivity against volume.** 9.76% on 167.3 samples/day, down from 13.00% and 24.40%. Two
   weeks below 10% on ≥160 samples/day would essentially settle the province and is the strongest single
   argument for `peak_decline` at +3/+4.
4. **Contact follow-up.** 84.5% → 78.3 → 83.4 → 79.2 → 77.8 → **74.7%** on 31,034 contacts, Ituri 73.2%. A
   recovery sustained above 85% would make the observed decline much more credible; a slide below 70% would
   mean the curve is being read through a narrowing window and would raise both `plateau` and `reacceleration`.
5. **The community-death versus intra-CTE split.** −7.9% against −14.7% Mon-Sat, with 62.1% of deaths now
   community. A one-week surge in community deaths on flat burial alerts is a laboratory/swab backlog
   clearing, not a mortality change.
6. **Ituri safe-burial alerts and swab failures.** 98, 104, 91, 72 on 21-24 September with 19, 25 and 9 swab
   failures, and reporting incomplete on 25-26 September. Rising alerts with falling confirmed community
   deaths would mean ascertainment, not epidemiology, is moving the death curve.
7. **Patient census and beds.** Ituri 439 → 380 (37.4% of 1,015 beds); North Kivu 376 → 328 with the bed base
   at 354 after the Matanda opening and occupancy 63.0%. A census that stops falling while confirmations keep
   falling would be the first sign the decline is detection-side again.
8. **Vaccination reaching North Kivu.** Front-line-provider vaccination **had still not started there on
   26 September** (36,070 identified, cold chain arriving). Its start, or any move from front-line-worker to
   ring vaccination of contacts anywhere, would raise `peak_decline` at +3/+4.
9. **The silent-zone count and new health zones.** 14 of 63 zones (22.2%) silent for 21 days, up from 13 of
   62; no new zone since Dungu on 18 September. A 64th zone — particularly in Sud Ubangi, Bas-Uélé or on the
   South Sudan border at Dungu — would raise `reacceleration`.
10. **Tshopo and Bas-Uélé.** Tshopo doubled over WHO's 21 days (10 → 20) and 40% of its isolated patients are
    its own front-line providers; Bas-Uélé has no ambulance and non-compliant transit centres. Either is a
    plausible source of a new-focus `reacceleration`.
11. **WHO external situation report 20 (data as of 27 September).** Report 19 cross-validated the series
    exactly on four quantities but its 21-day window ends 20 September and contains only the first week of the
    decline. Report 20 will be the first independent weekly confirmation of W39.

---

## 9. Key uncertainties

* **The dominant uncertainty has inverted again — this time toward the upside.** Last round the question was
  how much of a fall was a laboratory contraction; that has been answered (mostly not). This round the
  question is **whether the Mandima cluster is a closed chain being mopped up or the leading edge of a new
  Ituri focus**. Twenty-five cases in a day, ~80% of them post-mortem community deaths, is consistent with
  either. I have split the difference by lifting `plateau` at short lead and keeping `reacceleration` at
  0.15-0.18 rather than pushing it higher.
* **W39 rests on a projected Sunday.** 380 comes from six observed days plus a Sunday factor of 0.8483 derived
  from six Sundays ranging 0.710-0.980; naive 7/6 scaling gives 390. The *direction* (ratio 0.80-0.82 against
  W38) is robust across that whole range and is corroborated by the observation-only rolling windows
  (472 → 395, ratio 0.837); the magnitude is not.
* **Right-truncation with a history of upward revision.** The five most recent rows (22-26 September) are PDF
  fallback parses of SitRep N°131-135, and the same parse run mis-assigned three days of the isolation column
  and three of the recovered column (§2.3). Cases and deaths reconcile exactly against daily counts,
  provincial splits, community/intra-CTE splits and provincial laboratory positives, so I treat them as sound;
  but a later upward revision would make the fall look smaller.
* **Ituri's testing is still 26.5% below its early-September level.** The decline is corroborated *relative to
  last week*; it is not corroborated relative to 7-10 September, when Ituri was running 305.8 samples/day.
  Some of the level shift between early and late September may still be a narrower detection window.
* **The deaths metric is the more fragile of the two.** With 62.1% of confirmed deaths ascertained by
  post-mortem swab, documented daily swab failures, and incomplete burial reporting on the anchor's last two
  days, the death curve can step in either direction for purely operational reasons. This is why its
  `reacceleration` (0.16-0.17) is not far below its case counterpart despite the stronger mechanical case for
  decline.
* **One-day spikes.** 26 September gave both the highest case count since 14 September (78) and the highest
  death count since 10 September (49), and national positivity jumped 9.1% → 18.5% in a day. A single day
  cannot establish a regime, but it is the newest information available and it is pointed the wrong way for a
  clean decline, which is the main reason `any_substantial_change` at +1 (0.53) is not lower.
* **Generation-time convention.** Tg = 14 d. With Tg = 12 d the two-week national case Rt proxy is
  exp(−0.029212×12) = **0.70**; with Tg = 16 d it is **0.63**. Ituri's weekly proxy ranges 0.71 (Tg=12) to
  0.63 (Tg=16), North Kivu's 0.70 to 0.62. The qualitative read — national Rt clearly below 1 on reported
  counts, both epicentres below 1 by a similar margin — is robust across that range.
* **The anchor trajectory has been redefined again** (growth → plateau → decline → plateau-with-handover →
  first week of decline → **established two-week broad-based decline**). Each redefinition has been forced by
  the data. It means this round's `continued_trend` is not the same object as last round's, and the
  `continued_trend`/`peak_decline` boundary is necessarily fine when the current regime is itself a decline;
  I have resolved it, as in the last two rounds, by requiring `peak_decline` to mean a *consolidated,
  steepening, positivity-corroborated* fall decisively below the simple continuation path.
* **Insecurity, resistance and resourcing remain two-sided.** Screening refusals of 46% and 32% at two Ituri
  points of control, an escaped alert and a released confirmed case, a swab refused at Katwa, no hygiene kits
  to Ituri households on 24 September, 25 kg of chlorine and 80 litres of fuel left in Bas-Uélé. These sustain
  transmission while suppressing reported counts, so a deterioration could move the reported curve either way
  — which is a further reason `plateau` carries 0.18-0.24 throughout.

---

## 10. Self-check

* `continued_trend + any_substantial_change = 1` at all 8 (metric, horizon) cells:
  cases 0.47+0.53, 0.39+0.61, 0.34+0.66, 0.31+0.69; deaths 0.51+0.49, 0.43+0.57, 0.38+0.62, 0.35+0.65. **OK**
* `any_substantial_change = plateau + peak_decline + reacceleration` at all 8 cells (exact):
  cases 0.24+0.14+0.15 = 0.53, 0.22+0.22+0.17 = 0.61, 0.20+0.28+0.18 = 0.66, 0.19+0.33+0.17 = 0.69;
  deaths 0.22+0.11+0.16 = 0.49, 0.21+0.19+0.17 = 0.57, 0.19+0.26+0.17 = 0.62, 0.18+0.31+0.16 = 0.65. **OK**
* All probabilities in [0.11, 0.69]; none outside [0, 1]; no 0.00 and no 1.00. **OK**
* Every regime is read as the **net change in new cases (or new deaths) at the endpoint versus now**; no
  monotonicity forced across horizons (`continued_trend` falls, `peak_decline` rises, `plateau` eases,
  `reacceleration` rises then eases). **OK**
* Death `any_substantial_change` below case `any_substantial_change` at every horizon
  (0.49<0.53, 0.57<0.61, 0.62<0.66, 0.65<0.69), consistent with the case-to-death lag of §4.3. **OK**
* **40 rows** plus header; header exactly
  `forecast_date,anchor_date,days_from_anchor,country,metric,event,horizon,horizon_date,probability`;
  `country` = `DRC` on every row. **OK**
* Horizon dates are the first four Sundays strictly after forecast_date 2026-09-29 (a Tuesday): 2026-10-04,
  2026-10-11, 2026-10-18, 2026-10-25, matching the runtime contract; Sunday week-endings verified against the
  WHO weekly calendar (09-06, 09-13, 09-20). **OK**
* `days_from_anchor` measured from 2026-09-26: 8, 15, 22, 29 (26 Sep → 30 Sep = 4 days, + 4 = 8 to 4 Oct).
  **OK**
* Every current-outbreak figure traces to a file read this round: `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/spread-summaries/spread_summary.json`,
  `data/context-summaries/context_summary.json`, `data/context-summaries/screened_reports.json`,
  `data/npi-summaries/npi_summary.json`, `data/pharma-summaries/pharma_summary.json`, or (explicitly labelled
  where used, namely the 7-10 September laboratory baselines) the prior companion
  `reasoning/2026-09-22_turning-point-forecast.md`. All arithmetic above is done by hand and shown. **OK**
