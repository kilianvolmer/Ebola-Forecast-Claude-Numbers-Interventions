# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-09-29** · information cutoff **2026-09-29T06:00Z** · `anchor_date` **2026-09-26** ·
`current_week_ending` **2026-09-27** (epi week 39, Mon 21 Sep → Sun 27 Sep)
Companion CSV: `forecasts/future_underreporting/2026-09-29.csv` (**18 rows = DRC × 2 metrics × 9 quantities**,
full 19-column quantile header).

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (symptom onset)
and deaths (date of death) that truly occurred in **21 → 27 September 2026** *and will eventually be reported as
confirmed*, what fraction was **not** in that week's report, and how much arrives as **late reports** in each of the
four following weekly reports. It is **not** a four-week incidence forecast and it is **not** the permanent-undercount
estimate. "Unreported this week" ≠ "never reported"; never-reported cases and deaths are excluded from the
denominator and are estimated separately (the underreporting task). `still_unreported_fraction` at `+4` is the
bridge to that separate estimate.

**Prior.** `reasoning/2026-09-22_future-underreporting.md` (cohort week 38, 14–20 Sep) and behind it the 2026-09-15 →
2026-07-28 files, used as priors and explicitly scored and revised in §6, not copied. There is no `prior_forecasts/`
mount this run; `forecasts/future_underreporting/2026-09-22.csv` is treated as the mounted previous forecast.

**Four headline changes this round.**

1. **WHO external situation report 19 (data as of 20 September 2026) is in the repo and reconciles with INSP
   exactly on every quantity I can test** — cumulative totals, the 21-day national case count, and the full alert
   cascade. It reports 7,733 cases / 3,732 deaths and "a further 475 confirmed cases and 222 confirmed deaths since
   external situation report 18"; INSP's cumulative differences give **exactly 475 and 222**. It reports 1,633
   confirmed cases over 31 Aug – 20 Sep, −5.0%; my hand computation from the INSP series gives **1,633** and
   **−5.0%** (§3.2). A tenth consecutive week with **no case-side retrospective revision**.
2. **The testing signal reversed sign — the decisive change.** National sample volume rose **374.5 → 417.8 per day
   (+11.6%)** while positivity **fell 18.42% → 13.32% (−5.1 points)** (§3.3). Rising volume at falling yield is the
   signature of *broadening* ascertainment — the exact mirror of last week's contraction, which was the sole reason
   `π_cases` was cut to 0.72. It is restored to **0.74**.
3. **The unverified-alert queue collapsed.** Verification rose **83.0% → 96.2%** and the six-day unverified stock
   fell **2,365 → 499 (−78.9%)**, sizing the implied pending-confirmation pipeline at **≈11 = 3.3% of the week's
   confirmations**, against 19.3% last week (§3.3). Together with the resolution of the 17 September anomaly (point
   4) this is why the `+1` and `+2` case intervals are **narrowed** this round.
4. **The 17 September validated-suspect spike is resolved — as *not* an error that gets corrected.** WHO 19's
   week-38 validated-suspect total (3,687) equals INSP's daily sum **including** the 1,329 of 17 September, and its
   investigated total (3,667) equals INSP's daily sum exactly (§3.2). Also, the **+125 (+4.60%) one-week cascade
   backfill that WHO 18 showed for week 37 did not recur: the measured one-week backfill for week 38 is 0.00%.**

Offsetting these: contact follow-up fell **86.5% → 79.7%**, below the 80% threshold on four of six cohort days; WHO
19 measures 24-hour isolation of investigated suspects down **50.4% → 35.0%**; a burial team was attacked at Beni;
and a new health zone (Dungu, Haut-Uélé) entered, taking the total to 63. Net effect on the headline: **cases flat at
0.917** (longer delay median cancels the higher `π`), **deaths 0.740 → 0.741**.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation, rows to **2026-09-26** (rows 122–129 are 19–26 Sep). Cohort rows 2026-09-20 … 2026-09-26 used throughout §2–§3 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series (`INRB-UMIE/BDBV2026-Data`) `latest_date = 2026-09-21`, `latest_value` **7773** / **3759** / **1935** / **839**, `downloaded_this_run: false`, `used_local_cache: **true**` (last round both were false); `insp_fallback` for **2026-09-26** = SitRep **N°135** (`https://insp.cd/sitrep-n135-mve-bdbv-26-09-2026/`, `report_number 135`, `downloaded_report: false`) carrying **8067 / 3901** with five `missing_columns`; `insp_gap_fallbacks` for 2026-09-20 (N°129, 7733/3732), 2026-09-22 (N°131, 7820/3779/885/1951), 2026-09-23 (N°132, 7890/3799/453/70), 2026-09-24 (N°133, 7946/3833/446/56), 2026-09-25 (N°134, 7989/3852/474/43). `insp_parser_preferred_overrides` still fix 2026-08-08 and 2026-08-25 |
| `data/processed/outdated_INSP_reports.csv` | **now four rows — a new one dated `2026-09-26T00:19:34Z`: `2026-09-22_n131_INSP_report.pdf` superseded by `2026-09-22_INSP_report.pdf`, post URL changing from `…22-09-2026/` to `…22-09-2026-2/`.** First supersession of a *recent* report in this series (the other three are May–July). The republished values match (§2e) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 923): `last_confirmed_case_date "2026-09-26"`, day-by-day narrative for SitReps **N°129 → N°135** (20 → 26 Sep) and **WHO external situation report 19, data as of 20 September 2026 (new this round)**. Ituri province line 1846, North Kivu line 5645, Haut-Uélé line 15697, Sud-Ubangi line 18584; health-zone records (Mongbwalu 2529, Rwampara 3227, Bunia 3945, Katwa 6816, Nizi 7985, Goma 6999, Miti-Murhesa 9119). Uganda country record line 4201 (`status "ended"`, `last_confirmed_case_date "2026-06-21"`) |
| `data/context-summaries/context_summary.json` | line 4447 (revisions / harmonisation / internal inconsistencies, incl. the Ituri death-allocation chain ending at 8 Sep and the onset-curve completeness), 577 (health-worker burden, Tshopo provider infections 22/24/25 Sep), 1655 (bed capacity, Matanda opening 21 Sep), 5391 (contact follow-up 22–26 Sep with denominators), 6145 (point-of-entry completeness and DHIS2 encoding, 21–26 Sep), 8160 (**laboratory positivity 23–26 Sep with provincial samples**; WHO 19's 26-laboratory / >4 700 samples-a-day network), 8564 (mobility/transport constraints 21–26 Sep), 9229 (IPC kit supply), 9822 (alerts escaping / transfer refusals 24 and 26 Sep), 10370 (screening refusals at Nzebi/Pluto), 13036 (bed occupancy 21–26 Sep), 13605 + 14853 (**safe burials and post-mortem swabs 22–26 Sep**), 15502 (points of control non-functional for non-payment), 16164 (point-of-entry traffic), 17423 (ring opening / household decontamination 22–26 Sep), 18371 (North Kivu CFR), 18645 (Ituri community alerts, 10 of 28 zones), 20784 (WHO 18 interpretation; INSP key messages 22 Sep), 23618 (**onset→death median 8 days**), 24332 (Haut-Uélé indicator gaps) |
| `data/npi-summaries/npi_summary.json` | line 793 (**alert cascade 20–26 Sep with verified / validated / investigated / transferred, plus WHO 19's week-38 alert aggregate**), 1775 (contact follow-up 21–22 Sep with denominators), 2603 (**Ituri burial alerts / burials / swabs 21–24 Sep**), 3381 (**national laboratory enumeration 21–26 Sep with per-province samples and positives**; WHO 19 laboratory network), 5555 + 11633 (patients in isolation with provincial split), 8360 + 12888 (ring opening, North Kivu and Ituri), 13466 (**North Kivu burial pillar 21–26 Sep**), 14901 + 9736 (community alerts), 17085 (security escorts for burial teams) |
| `data/pharma-summaries/pharma_summary.json` | line 1152 (**national and provincial patients-in-isolation / bed occupancy, data days 20 → 25 Sep**, recovering the days the CSV lost or corrupted), 2165 (admissions/exits, Ituri data day 26 Sep), 6984 (vaccination) — the last two for context only |

**WHO's newest weekly is external situation report 19, data as of 20 September 2026** (`spread_summary.json`
line 923). A grep for "situation report 20" and "data as of 27 September 2026" across `data/` returns nothing. So
the cohort **week 39 again has no WHO weekly** and rests on INSP dailies N°130–N°135; but the *preceding* week (38 —
last round's cohort) is now fully covered by a WHO weekly that reconciles with INSP to the unit (§3.2). **INSP is
treated as authoritative wherever the two touch; on 20 September they do not disagree anywhere.**

---

## 2. Frame

**a) Calendar.** 2026-09-20 is a Sunday (established last round by day-of-year arithmetic: day 263, 262 mod 7 = 3,
Thursday + 3 = Sunday, and cross-checked against the Uganda dashboard string "Tuesday, 28 July 2026"). Hence
2026-09-27 is a Sunday and 2026-09-29 a Tuesday. `current_week_ending` = the latest Sunday on or before
`forecast_date` = **2026-09-27**. ISO week 39 of 2026 runs Mon **2026-09-21** → Sun **2026-09-27**; that is the
cohort. The pipeline contract's "next four Sundays strictly after 2026-09-29 are 2026-10-04, 10-11, 10-18, 10-25"
matches `current_week_ending + 7k` exactly.

**b) Anchor — one day short again.** The processed CSV and the `insp_fallback` both stop at **2026-09-26**
(SitRep N°135), and the DRC record's `last_confirmed_case_date` is `"2026-09-26"`. The 27 September report (N°136)
is not in the repo. So `anchor_date = 2026-09-26 = current_week_ending − 1 d`: **six of the seven cohort days have
had a reporting opportunity**. `anchor` = **8,067 cumulative confirmed cases** and **3,901 cumulative confirmed
deaths**. Effective publication gap anchor → `forecast_date` = **3 days**, the same as the last three rounds.
Because the anchor is again exactly one day short, the **0.6 A / 0.4 B publication-convention blend is again in
force** (§4.1), so this round is like-for-like with the last three on the blended headline.

**c) Reconstructed daily series for the cohort week** (SitReps N°129–N°135 via `spread_summary.json` line 923, every
value cross-checked against the CSV):

| date | SitRep | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE |
|---|---|---|---|---|---|---|
| Sun 20 Sep | N°129 | 7 733 ✓CSV | 61 (Ituri 34, NK 23, HU 4) | 3 732 ✓CSV | 33 | 22 + 11 |
| Mon 21 Sep | N°130 | 7 773 ✓CSV | **40** (Ituri 19, NK 13, HU 5, Tshopo 3) | 3 759 ✓CSV | **27** | 14 + 13 |
| Tue 22 Sep | N°131 | 7 820 ✓CSV | **47** (Ituri 35, NK 11, Sud Ubangi 1) | 3 779 ✓CSV | **20** | 13 + 7 |
| Wed 23 Sep | N°132 | 7 890 ✓CSV | **70** (Ituri 31, NK 31, HU 6, Bas-Uélé 1, Tshopo 1) | 3 799 ✓CSV | **20** | 11 + 9 |
| Thu 24 Sep | N°133 | 7 946 ✓CSV | **56** (Ituri 35, NK 17, HU 3, Bas-Uélé 1) | 3 833 ✓CSV | **34** | 23 + 11 |
| Fri 25 Sep | N°134 | 7 989 ✓CSV | **43** (Ituri 31, NK 9, HU 3) | 3 852 ✓CSV | **19** | 10 + 9 |
| **Sat 26 Sep** | **N°135** | **8 067** ✓CSV | **78** (Ituri 57, NK 17, HU 3, Bas-Uélé 1) | **3 901** ✓CSV | **49** | **34 + 15** |
| Sun 27 Sep | *(not held)* | — | — | — | — | — |

Province sums per day: 19+13+5+3 = 40 ✓; 35+11+1 = 47 ✓; 31+31+6+1+1 = 70 ✓; 35+17+3+1 = 56 ✓; 31+9+3 = 43 ✓;
57+17+3+1 = 78 ✓. Death splits per day: 14+13 = 27 ✓; 13+7 = 20 ✓; 11+9 = 20 ✓; 23+11 = 34 ✓; 10+9 = 19 ✓;
34+15 = 49 ✓.

Six-day cohort totals: cases 8 067 − 7 733 = **334** (= 40+47+70+56+43+78 ✓); deaths 3 901 − 3 732 = **169**
(= 27+20+20+34+19+49 ✓).

Provincial cross-check over 21–26 Sep, using the province records:
**Ituri** 5 947 → 6 155 = **+208** cases (19+35+31+35+31+57 = 208 ✓) and 2 722 → 2 834 = **+112** deaths;
**North Kivu** 1 425 → 1 523 = **+98** cases (13+11+31+17+9+17 = 98 ✓) and 862 → 906 = **+44** deaths;
**others** 334 − 208 − 98 = **28** cases (8+1+8+4+3+4 = 28 ✓) and 169 − 112 − 44 = **13** deaths.
Ituri still holds 28 of its 36 health zones (77.8%) and North Kivu 16 of 34 (47.1%); nationally **63 affected health
zones**, **Dungu (Haut-Uélé, bordering South Sudan) newly affected** per WHO 19 — so the "no new health zone" streak
of week 38 ended.

**d) Country scope — DRC only, as specified.** Uganda's record (`spread_summary.json` line 4201) still has
`status "ended"` and `last_confirmed_case_date "2026-06-21"`; France and Germany remain imported / medevac-only.
None enters this CSV; cross-border risk is the spillover forecast's business.

**e) Repo-series integrity — three defects found this round, none touching the cohort's cases or deaths.**

| CSV date | CSV cases / deaths / recovered / isolation | narrative | status |
|---|---|---|---|
| 2026-09-20 | 7733 / 3732 / — / — | N°129: 7 733 / 3 732 | clean ✓ (`insp_gap_fallback`) |
| 2026-09-21 | 7773 / 3759 / 1935 / **839** | N°130: 7 773 / 3 759; provincial isolation 432+338+50+11+8 = **839** | clean ✓ (= GitHub `latest_value` on all four columns) |
| 2026-09-22 | 7820 / 3779 / 1951 / **885** | N°131: 7 820 / 3 779; provincial 429+377+56+16+7 = **885** | clean ✓ |
| 2026-09-23 | 7890 / 3799 / — / **453** | N°132: 7 890 / 3 799 | cases/deaths clean ✓; **isolation cell 453 is the day's national laboratory sample count (453 samples, 70 positives), not an isolation stock — parser contamination** |
| 2026-09-24 | 7946 / 3833 / — / **446** | N°133: 7 946 / 3 833 | as above: **446 = the day's samples analysed** |
| 2026-09-25 | 7989 / 3852 / — / **474** | N°134: 7 989 / 3 852 | as above: **474 = the day's samples analysed** |
| 2026-09-26 | 8067 / 3901 / — / — | N°135: 8 067 / 3 901 | clean ✓ (`insp_fallback`, five `missing_columns`) |

Three defects: (i) the **isolation column for 23–25 September carries laboratory sample counts** (453 / 446 / 474
match the national samples-analysed figures in `npi_summary.json` line 3381 exactly), so the true isolation stocks
for those days are taken from the narrative (§3.4); (ii) **row 2026-09-16 has lost its deaths value** — it read 3605
last round and is now blank — a regression that does not touch the cohort; (iii) **`outdated_INSP_reports.csv`
records the 22 September SitRep N°131 being superseded on 26 September** by a republished post. The republished
values (7 820 / 3 779) match both the CSV and the narrative, so no figure moved; but this is the first republication
of a recent report in the series and is carried as an uncertainty (§6.9). Legacy defects unchanged (2026-08-05 blank,
suspect columns ending 2026-08-04 / 2026-07-11, the mislabelled `national_suspected_cases_in_isolation` column).

**f) Horizons.** `+1` **2026-10-04**, `+2` **2026-10-11**, `+3` **2026-10-18**, `+4` **2026-10-25**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 27 Sep + 7 = 34 − 30 = 4 Oct ✓, +14 = 41 − 30 = 11 Oct ✓,
+21 = 48 − 30 = 18 Oct ✓, +28 = 55 − 30 = 25 Oct ✓; all Sundays, and identical to the contract's list).

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments (cumulative differences at Sunday week-ends)

| week ending | cases cum | Δ cases | deaths cum | Δ deaths |
|---|---|---|---|---|
| 2026-07-26 | 3 262 | **839** (272 retrospective) | 1 437 | **470** (174 retrospective) |
| 2026-08-02 | 3 802 | 540 | 1 707 | 270 |
| 2026-08-09 | 4 381 | 579 | 2 011 | 304 |
| 2026-08-16 | 5 021 | 640 | 2 378 | 367 |
| 2026-08-23 | 5 584 | 563 | 2 680 | 302 |
| 2026-08-30 | 6 100 | 516 | 2 950 | 270 |
| 2026-09-06 | 6 686 | 586 | 3 226 | 276 |
| 2026-09-13 | 7 258 | 572 | 3 510 | 284 |
| 2026-09-20 | 7 733 | **475** (realised) | 3 732 | **222** (realised) |
| **2026-09-27 (cohort)** | 8 067 @ 26 Sep | **334 in 6 observed days ⇒ ≈ 380 projected** | 3 901 @ 26 Sep | **169 in 6 observed days ⇒ ≈ 198 projected** |

**Scoring last round's Sunday projection.** It projected ≈ 470 cases and ≈ 221 deaths for w/e 20 Sep from 414 cases
and 189 deaths in six days; the realised week was **475 / 222**, i.e. errors of **−1.1%** and **−0.5%** — the most
accurate of the series (previous rounds: +2.8%/+3.5%, then −2.7%/−6.5%). The measured Sunday 20 September was
**61 cases and 33 deaths**.

Projection of the unobserved Sunday 27 September, using all five measured Sunday-to-week-mean ratios:

    Sun 23 Aug : 70 / (563/7 = 80.43) = 0.870 ;  38 / (302/7 = 43.14) = 0.881
    Sun 30 Aug : 59 / (516/7 = 73.71) = 0.800 ;  39 / (270/7 = 38.57) = 1.011
    Sun  6 Sep : 82 / (586/7 = 83.71) = 0.980 ;  51 / (276/7 = 39.43) = 1.293
    Sun 13 Sep : 58 / (572/7 = 81.71) = 0.710 ;  35 / (284/7 = 40.57) = 0.863
    Sun 20 Sep : 61 / (475/7 = 67.86) = 0.899 ;  33 / (222/7 = 31.71) = 1.041
    mean Sunday factor : cases (0.870+0.800+0.980+0.710+0.899)/5 = 4.259/5 = 0.8518
                         deaths (0.881+1.011+1.293+0.863+1.041)/5 = 5.089/5 = 1.0178

    cases  : S = 0.8518 × (334 + S)/7  ⇒ 7S = 284.50 + 0.8518S ⇒ 6.1482S = 284.50 ⇒ S = 46.3
             ⇒ week 39 ≈ 334 + 46 = 380
    deaths : S = 1.0178 × (169 + S)/7  ⇒ 7S = 172.01 + 1.0178S ⇒ 5.9822S = 172.01 ⇒ S = 28.8
             ⇒ week 39 ≈ 169 + 29 = 198

Central values carried forward: **≈ 380 cases, ≈ 198 deaths** (ranges ≈ 368–395 and ≈ 190–208).

Daily rates and ratios:

    w/e 20 Sep : 475 / 7 = 67.86 cases/day ; 222 / 7 = 31.71 deaths/day
    w/e 27 Sep : 334 / 6 = 55.67 cases/day ; 169 / 6 = 28.17 deaths/day
    week-on-week (projected/realised) : 380 / 475 = 0.8000 (cases) ; 198 / 222 = 0.8919 (deaths)
    like-for-like Mon–Sat windows    : 334 / 414 = 0.8068 (cases) ; 169 / 189 = 0.8942 (deaths)

**Notified cases fell 19.3–20.0% and notified deaths 10.6–10.8% week on week.** WHO 19 again sees a far gentler
national decline:

    WHO 19, 21 days 31 Aug – 20 Sep vs 10–30 Aug : 1 633 cases, −5.0%   (quoted; reproduced below)
    INSP deaths, same windows : (3 732 − 2 950) / (2 950 − 2 011) = 782 / 939 = 0.8328 ⇒ −16.7%
    weekly equivalents : 0.950^(1/3) = 0.9830 (cases) ; 0.8328^(1/3) = 0.9409 (deaths)

Unlike last week, the testing arithmetic now runs *against* the INSP week-on-week fall being an artefact
(volume up, positivity down, §3.3), so the two readings still bracket the growth rate and are carried as such in
§4.1 (uniform occurrence weights) and §5.

### 3.2 Measured retrospective (backfill) magnitudes — zero again, and **WHO 19 reproduces INSP exactly on five separate quantities**

Cases, day by day (stated new vs cumulative difference):

    20 Sep  7733 − 7672 = 61 ; stated 61 ⇒ 0
    21 Sep  7773 − 7733 = 40 ; stated 40 ⇒ 0
    22 Sep  7820 − 7773 = 47 ; stated 47 ⇒ 0
    23 Sep  7890 − 7820 = 70 ; stated 70 ⇒ 0
    24 Sep  7946 − 7890 = 56 ; stated 56 ⇒ 0
    25 Sep  7989 − 7946 = 43 ; stated 43 ⇒ 0
    26 Sep  8067 − 7989 = 78 ; stated 78 ⇒ 0
    ---------------------------------------------------------
    Σ stated (21–26 Sep) 334 = Σ cumulative 334 ; net retrospective 0 (0.00%)

Deaths, day by day (stated = community post-mortem + treatment-centre):

    20 Sep  3732 − 3699 = 33 ; stated 33 (22 + 11) ⇒ 0
    21 Sep  3759 − 3732 = 27 ; stated 27 (14 + 13) ⇒ 0
    22 Sep  3779 − 3759 = 20 ; stated 20 (13 +  7) ⇒ 0
    23 Sep  3799 − 3779 = 20 ; stated 20 (11 +  9) ⇒ 0
    24 Sep  3833 − 3799 = 34 ; stated 34 (23 + 11) ⇒ 0
    25 Sep  3852 − 3833 = 19 ; stated 19 (10 +  9) ⇒ 0
    26 Sep  3901 − 3852 = 49 ; stated 49 (34 + 15) ⇒ 0
    ---------------------------------------------------------
    Σ stated (21–26 Sep) 169 = Σ cumulative 169 ; net retrospective 0 (0.00%)

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 → 0
→ **0**. **Ten consecutive weeks with no case-side dump.** Death side: +15 (week 32) → +3 (w33) → 0 (w34–w39).

**The new corroboration — WHO 19 (data as of 20 September 2026) reproduces INSP on five quantities:**

    (i)   cumulative totals : WHO 7,733 cases / 3,732 deaths   = INSP 20 Sep 7 733 / 3 732            ✓
    (ii)  week-38 increment : WHO "a further 475 confirmed cases and 222 confirmed deaths since
          external situation report 18"; INSP 7 733 − 7 258 = 475 and 3 732 − 3 510 = 222              ✓
    (iii) 21-day national case total : WHO 1,633 cases over 31 Aug – 20 Sep, −5.0%;
          INSP 7 733 − 6 100 = 1 633 ; comparator 6 100 − 4 381 = 1 719 ; 1 633/1 719 − 1 = −5.00%     ✓
    (iv)  alerts 14–20 Sep : WHO 15 668 alerts (avg 2 238/day, "up 14.3% from 13 709 the previous
          week") and 13 285 verified (84.8%);
          INSP dailies 2 022+2 590+2 222+2 819+1 852+2 399+1 764 = 15 668                               ✓
          and 1 568+1 963+1 922+2 507+1 447+2 132+1 746 = 13 285 ; 13 285/15 668 = 84.79%               ✓
    (v)   validated suspects 14–20 Sep : WHO 3 687 validated, 3 667 (99.5%) investigated;
          INSP dailies 413+423+417+1 329+360+427+318 = 3 687                                            ✓
          and 408+423+417+1 329+360+417+313 = 3 667                                                     ✓

Two consequences matter for this forecast.

**(a) The +4.60% one-week cascade backfill measured last round did NOT recur.** WHO 18 carried 2,845 validated
suspects for 7–13 September against INSP's daily sum of 2,720 (+125, +4.60%). For 14–20 September the two agree
**exactly** (3,687 = 3,687), i.e. a measured one-week cascade backfill of **0.00%**. The far tail of the case CDF is
therefore held at F(34) = **.969** rather than being pushed lower.

**(b) The 17 September validated-suspect spike stands.** WHO's total includes the 1,329, so the "transcription error
that will be corrected" reading (a) of last round is ruled out *as far as the published record goes* — nothing was
corrected. It is either a real one-day validation catch-up that the laboratory absorbed later, or an original-source
error that both INSP and WHO carry. Either way, it is no longer a source of *pending* uncertainty about week 39, so
the `+1`/`+2` case intervals that were widened for it last round are narrowed back (§4.4).

*Caveat, unchanged and central:* what these identities prove is that the **notification-date** series is stable. They
say nothing about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives and never
revises; cases with onset in 21–27 September that are not yet confirmed will simply appear in *later* weeks'
notification counts. That is precisely the recoverable delay estimated here, and it is why `unreported_this_week` is
large while measured retrospective revision is zero.

**The death *attribution* backlog: the series has now been dark for 18 days.** Ituri treatment-centre deaths "to be
allocated" by health zone (`context_summary.json` line 4447) ran

    22 Aug 233 → 25 Aug 280 → 29 Aug 314 → 31 Aug 339 → 3 Sep 354 → 4 Sep 361 → 5 Sep 366
         → 7 Sep 387 → 8 Sep 408

and **8 September remains the newest enumeration in the repo**: greps across `data/` for "to be allocated",
"unallocated" and "awaiting classification" return nothing dated 9–26 September. These deaths **are already in the
national cumulative** — what is pending is their *health-zone attribution* — so they do not inflate horizon-0
truncation of the national death count; they are the structural reason the death CDF keeps a heavier far tail than
the case CDF (§4.4).

### 3.3 Confounders: the laboratory expanded while positivity fell; the alert queue collapsed; contact follow-up deteriorated

*Laboratory throughput and positivity — six enumerated national days* (`npi_summary.json` line 3381;
`context_summary.json` line 8160):

| day | Ituri | North Kivu | Haut-Uélé | Tshopo | Bas-Uélé | national samples | national positives |
|---|---|---|---|---|---|---|---|
| 21 Sep | 172 / 19 (11.0%) | 180 / 13 (7.2%) | 27 / 5 (18.5%) | 4 / 3 (75.0%) | 1 / 0 | **384** | **40** |
| 22 Sep | 190 / 35 (18.4%) | 130 / 11 (8.5%) | 2 / 0 | 4 / 0 | 2 / 0 | **328** | **47** |
| 23 Sep | 257 / 31 (12.1%) | 162 / 31 (19.1%) | 26 / 6 (23.1%) | 4 / 1 (25.0%) | 4 / 1 (25.0%) | **453** | **70** |
| 24 Sep | 202 / 35 (17.3%) | 218 / 17 (7.8%) | 12 / 3 (25.0%) | 8 / 0 | 5 / 1 (20.0%) | **446** | **56** |
| 25 Sep | 315 / 31 (9.8%) | 135 / 9 (6.7%) | 10 / 3 (30.0%) | 13 / 0 | 1 / 0 | **474** | **43** |
| 26 Sep | 212 / 57 (26.9%) | 179 / 17 (9.5%) | 9 / 3 (33.3%) | 7 / 0 | 15 / 1 (6.7%) | **422** | **78** |

    cohort week (21–26 Sep, six days)
    Σ samples   = 384 + 328 + 453 + 446 + 474 + 422 = 2 507   ⇒ mean volume 417.83 / day
    Σ positives =  40 +  47 +  70 +  56 +  43 +  78 =   334
    positivity  = 334 / 2 507 = 13.323%  →  13.32%

    comparator : week 38 (14–19 Sep, six days) — 2 247 samples, 414 positives
                 ⇒ 374.50 / day at 414 / 2 247 = 18.42%

    ⇒ volume      374.50 → 417.83 = **+11.6%**
       positivity  18.42% → 13.32% = **−5.10 points**
       positives/day 69.0 → 55.7  = −19.3%

**This reverses last week's decisive confounder.** Sample volume rose while yield per sample *fell* — the classic
signature of *broadening* ascertainment: the marginal test is now being spent on a lower-prior suspect, which means
the week's ~19% fall in confirmations understates, rather than overstates, the improvement in case-finding. It is the
arithmetic that restores `π_cases` from 0.72 to 0.74 (§4.1). It also means the observed 19–20% week-on-week fall in
confirmations is more likely to be a genuine transmission signal than a testing artefact — but that is the numbers
task's problem, not this one's.

**The laboratory-to-report step still adds no delay.** The day's national positives equal the day's national
confirmations on **all six cohort days**: 40, 47, 70, 56, 43, 78 against stated new cases 40, 47, 70, 56, 43, 78.
(On 22 September the 47 positives include one from Sud Ubangi analysed outside the five enumerated provincial
laboratories.) WHO 19 keeps the network at **26 active laboratories** — ten open RT-PCR, 16 RadiOne near-point-of-care
— with a reported combined capacity of **more than 4 700 samples per day** and further laboratories planned, while
listing reliable supplies, equipment and training among the constraints (`context_summary.json` line 8160). Nominal
capacity 4 700/day against an actual 417.8/day = **8.9% utilisation**. The binding constraint remains unambiguously
**upstream of the laboratory** — alert verification, specimen collection and transport — which supports a **fast
1–2-week catch-up once specimens do move** and argues against a long 3–4-week laboratory drag.

*Alert cascade: verification transformed, volume down, investigation high* (`npi_summary.json` line 793):

| day | alerts | verified | % | validated | investigated | transferred |
|---|---|---|---|---|---|---|
| 21 Sep | 1 898 | 1 872 | **98.6** | 359 | 355 (98.9%) | 212 |
| 22 Sep | 2 806 | 2 687 | 95.8 | 449 | 427 (95.1%) | 195 |
| 23 Sep | 2 173 | 2 133 | 98.2 | 353 | 342 (96.9%) | 165 |
| 24 Sep | 1 877 | 1 851 | 98.6 | 300 | 290 (96.7%) | 175 |
| 25 Sep | 1 924 | 1 892 | 98.3 | 321 | 315 (98.1%) | 170 |
| 26 Sep | 2 340 | 2 084 | **89.1** | 355 | 338 (95.2%) | 172 |

    Σ alerts 13 018 ; Σ verified 12 519 ⇒ mean verification = 12 519 / 13 018 = **96.17%**
        (week 38 six days 82.99% ; week 38 full seven days, WHO 19: 84.79% ; week 37: 82.91%)
    unverified stock = 13 018 − 12 519 = **499**   (week 38 six days: 2 365)  ⇒ **−78.9%**
    alert volume 13 904 → 13 018 over matched six-day windows                 ⇒ −6.4%
    Σ validated 2 137 ⇒ 356.17 / day ; Σ investigated 2 067 ⇒ 96.7% investigated
        (week 38, outlier-excluded: 408.00 / day)  ⇒ −12.7%

**Sizing the queue against the week's incidence** — this is what pins the `+1` bar:

    pending verification over the week             = 499 alerts
    validated-suspect rate among alerts            = 2 137 / 13 018 = 16.42%
    ⇒ suspects implicitly pending                  ≈ 499 × 0.1642 = 81.9  ≈ 82 / 356 = 0.23 days of inflow
    positivity among tested suspects               ≈ 13.32% (§ above)
    ⇒ confirmations implicitly pending             ≈ 81.9 × 0.1332 = 10.9 ≈ **11**
                                                   = 11 / 334 = **3.3% of the week's confirmations**
                                                   (week 38: 80 / 414 = 19.3% ; week 37: 13.0%)

i.e. **the unverified-alert queue at the anchor is now worth only about 3% of a week's confirmations**, a sixth of
last week's. Historically this queue drains in days (the 1 September contacts-to-follow hole refilled 99% within
3 days; the 22 August one in 1–5 days — prior rounds). The queue is therefore no longer an argument for a *large*
`+1` bar; the `+1` bar in this model is now driven almost entirely by the onset→report distribution, which is why its
interval is narrowed rather than its median moved.

**WHO 19 measures one component of the cascade getting distinctly worse.** For 14–20 September it reports that
3,667 of 3,687 validated suspected cases (**99.5%**, up from 95.6%) were investigated, but that **only 1,284 of
those investigated (35.0%, down from 50.4%) were isolated and transferred to a treatment centre within 24 hours**
(`npi_summary.json` line 793). So about two thirds of investigated suspects now take **more than 24 hours** to reach
isolation — a directly measured, and sharply worsening, component of the validation→confirmation delay. This is the
main brake on `π_cases` and the reason the `+1` bar's median is not raised.

*Contact follow-up: rate fell below the national threshold* (`npi_summary.json` line 1775; `context_summary.json`
line 5391):

| day | seen / to follow | rate |
|---|---|---|
| 21 Sep | 26 707 / 31 612 | 84.5% |
| 22 Sep | 25 652 / 32 745 | 78.3% |
| 23 Sep | 26 980 / 32 342 | 83.4% |
| 24 Sep | 23 392 / 29 542 | 79.2% |
| 25 Sep | 23 364 / 30 018 | 77.8% |
| 26 Sep | 23 187 / 31 034 | **74.7%** |

    mean rate = (84.5+78.3+83.4+79.2+77.8+74.7)/6 = 477.9 / 6 = **79.65%**   (week 38: 86.53% ; week 37: 87.60%)
    mean base = (31 612+32 745+32 342+29 542+30 018+31 034)/6 = 187 293 / 6 = 31 215.5   (week 38: 32 087.7, −2.7%)
    Ituri, the epicentre, recorded the weakest coverage on 25 and 26 September (75.7% and 73.2%)

Four of the six cohort days fall **below the 80% national threshold**, against one of six last week. This is the
strongest single argument against raising `π_cases` further than 0.74.

*Ring opening and decontamination: mixed, with a persistent kit failure* (`npi_summary.json` lines 8360, 12888;
`context_summary.json` line 17423):

    North Kivu rings : 83/103 (80.6%) 21 Sep ; 26/36 (72.2%) 22 Sep ; 26/38 (68.4%) 25 Sep ; 21/25 (84.0%) 26 Sep
    Ituri rings      : 51.2% 21 Sep ; 16/44 (36.4%) 22 Sep
    household decontamination : 36/95 (37.9%) 21 Sep ; 12/41 (29.3%) 22 Sep ; 15/42 (35.7%) 23 Sep ;
                                14/40 (35.0%) 25 Sep ; 7/22 (31.8%) 26 Sep
    IPC kits : 0 of 15 case households in North Kivu on 23 Sep ; 0 of 14 on 25 Sep ; 0 of 7 on 26 Sep
    IPC scorecard means : 32% (21 Sep) → 18.4% (22 Sep) → 30.4% (23 Sep)

*Post-mortem ascertainment: Ituri up slightly, North Kivu still near-complete, swab-failure clusters*
(`npi_summary.json` lines 2603 and 13466; `context_summary.json` lines 13605, 14853):

| day | Ituri alerts | Ituri burials | Ituri swabbed | North Kivu |
|---|---|---|---|---|
| 21 Sep | 98 (incl. 4 carried over) | 76 of 94 (80.9%) | 68 | 52 alerts (+23 carried over), 58 burials, **52 swabbed** |
| 22 Sep | 104 (incl. 8 carried over) | 76 (73.1%) | 71; **19 bodies (18.3%) unswabbed** at Fataki and Mandima for want of inputs and teams, and family refusal | 54 alerts, 55 burials, **54 swabbed**, no failure |
| 23 Sep | 91 (incl. 9 carried over) | 55 (60.4%) | 66; **25 swab failures**, 11 alerts postponed | 55 alerts (+22 carried over), 60 burials, **55 swabbed**, no failure |
| 24 Sep | 72 (incl. 11 carried over) | 54 (75.0%) | 52; **9 swab failures** at Mandima and elsewhere | burial team **attacked at the Paida cemetery (Beni)**, warning shots fired |
| 25 Sep | *(not published)* | — | — | 54 alerts, 51 burials, **50 swabbed**, 4 failures at Beni after the Katula cemetery incident |
| 26 Sep | *(not published)* | — | — | 40 alerts, 35 burials (87.5%), **39 swabbed**, one failure at Katwa (strong community resistance) |

    Ituri swab coverage (four published days) = (68+71+66+52) / (98+104+91+72) = 257 / 365 = **70.41%**
        (week 38: 251 / 365 = 68.77%)   ⇒ +1.64 points
    North Kivu swab coverage (five published days) = (52+54+55+50+39) / (52+54+55+54+40) = 250 / 255 = **98.04%**
        ⇒ take 0.98   (week 38: 98.6%)

    death-weighted national post-mortem coverage, using the cohort week's death shares (§2c)
        Ituri 112/169 = 0.6627 ; North Kivu 44/169 = 0.2604 ; others 13/169 = 0.0769
        = 0.6627 × 0.7041 + 0.2604 × 0.98 + 0.0769 × 0.60
        = 0.46661 + 0.25519 + 0.04614 = 0.76794  →  **0.768**   (week 38: 0.762 ; week 37: 0.793)

*Other reporting gaps in the cohort week*: point-of-entry reporting completeness fell to **44.4%** on 22 September
and only **16 of Bas-Uélé's 41 point-of-control sites (39%)** were activated with none of its 11 points of entry
reinforced, INSP again flagging "a weak encoding of alerts in the DHIS2 Tracker" in Ituri (`context_summary.json`
line 6145); six points of control of the Nia-Nia health zone were **non-functional for want of payment** on
23 September (line 15502); **46% of travellers refused screening at the Nzebi point of control and 32% at Pluto** on
25 September (line 10370); a validated live alert **escaped** at the Poipo point of control on 24 September and a
confirmed case had to be recovered with security support after being released from CH Soccer at Nyankunde (line
9822); on 26 September only one of Ituri's two validated live alerts was transferred (50.0%) after a refusal at
Mabakese; Ituri's community-engagement pillar reported from **10 of 28 health zones (35.7%)** on 23 September (line
18645) and North Kivu's community actors notified only **134 of 650 expected alerts (20.6%)** on 26 September
(`npi_summary.json` line 14901); a lifeless body intercepted at Ituri's Kasenyi point of entry on 23 September and
two more at Mudzibala and Sans Plainte on 24 September **were buried without being swabbed**; insufficiency of
transport for the IPC and burial teams of Kilo, Nia-Nia, Mandima and Fataki persisted on every day 22–26 September
(line 8564).

### 3.4 Laboratory / isolation leg by Little's law

Total patients in isolation, from the CSV for 21–22 September and from `pharma_summary.json` line 1152 /
`context_summary.json` line 13036 for 23–26 September (the CSV cells for 23–25 Sep are corrupted, §2e). The pharma
entries are labelled "(reported X September)" and carry the data of X − 1, which is confirmed on 21 and 22 September
where the provincial sums reproduce the CSV exactly:

| day | national | provincial split |
|---|---|---|
| 21 Sep | **839** (CSV) | Ituri 432, NK 338, HU 50, Tshopo 11, Bas-Uélé 8 ⇒ 839 ✓ |
| 22 Sep | **885** (CSV) | Ituri 429, NK 377, HU 56, Tshopo 16, Bas-Uélé 7 ⇒ 885 ✓ |
| 23 Sep | **893** (narrative) | Ituri 440, NK 369, HU 62, Tshopo 16, Bas-Uélé 6 ⇒ 893 ✓ |
| 24 Sep | **848** (narrative) | Ituri 394, NK 365, HU 66, Tshopo 15, others 8 ⇒ 848 ✓ |
| 25 Sep | **828** (narrative) | Ituri 385, NK 351, HU 69, Tshopo 17, Bas-Uélé 6 ⇒ 828 ✓ |
| 26 Sep | **≈790** (provincial sum) | Ituri 380, NK 328, HU 60, Bas-Uélé 5, Tshopo ≈17 ⇒ ≈790 |

Suspect-only stock, using the suspect shares measured in mid-August and carried since (Ituri **0.60**, North Kivu
**0.82**, Haut-Uélé **0.32**, Tshopo 0.60, Bas-Uélé ≈ **0.90**):

    21 Sep : 432×.60=259.2 + 338×.82=277.2 + 50×.32=16.0 + 11×.60=6.6 + 8×.90=7.2  = 566.2
    22 Sep : 429×.60=257.4 + 377×.82=309.1 + 56×.32=17.9 + 16×.60=9.6 + 7×.90=6.3  = 600.3
    23 Sep : 440×.60=264.0 + 369×.82=302.6 + 62×.32=19.8 + 16×.60=9.6 + 6×.90=5.4  = 601.4
    24 Sep : 394×.60=236.4 + 365×.82=299.3 + 66×.32=21.1 + 15×.60=9.0 + 8×.90=7.2  = 573.0
    25 Sep : 385×.60=231.0 + 351×.82=287.8 + 69×.32=22.1 + 17×.60=10.2 + 6×.90=5.4 = 556.5
    26 Sep : 380×.60=228.0 + 328×.82=269.0 + 60×.32=19.2 + 17×.60=10.2 + 5×.90=4.5 = 530.9

    mean suspect stock over the six cohort days = 3 428.3 / 6 = 571.38
    mean daily inflow (validated suspects, §3.3)                = 356.17

    mean residence = 571.38 / 356.17 = 1.6042 d  ⇒ take **1.60 d**
        (prior rounds 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → **1.60**)

**The lab/isolation leg lengthened by 0.08 d**, and for a reason worth naming: the *inflow* fell 12.7%
(408.0 → 356.2 validated suspects/day) while the suspect *stock* fell only 7.8% (619.5 → 571.4). Note that this
round the laboratory is no longer the binding constraint — throughput (417.8/day) now **exceeds** the validated-
suspect arrival rate (356.2/day), where last week it fell short (374.5 vs 408.0). Using throughput as the service
rate would give 571.38 / 417.83 = **1.37 d**. On 26 September INSP publishes North Kivu's own confirmed/suspect
split (97 confirmed, 231 suspects ⇒ suspect share **0.704**, not the 0.82 convention); repeating the calculation with
0.704 for North Kivu throughout gives a mean stock of 530.25 and **1.49 d**. Honest range **1.45–1.70 d**; I keep
**1.60 d** for comparability with the prior rounds' convention and flag the alternatives in §6.6.

North Kivu's structural stress eased materially: the Matanda treatment centre at Katwa was officially opened on
21 September and the ITAV centre and laboratory at Butembo handed over, raising standards-compliant capacity
**228 → 308 → 354 beds**; occupancy ran 66.2%, 90.9%, 81.2%, 81.5%, 70.9%, 63.0% over 21–26 September, with no bed
available at Butembo or Katwa on most days and **18.9–32.2% of the province's patients still cared for outside the
dedicated structures** (`context_summary.json` lines 1655, 13036). Ituri ran 37.4–43.5% of 1 015 beds throughout.

### 3.5 Right-truncation flags, explicit

- **WHO 19's own framing of the current period** (`spread_summary.json` line 923): over 31 August – 20 September
  **1,633 confirmed cases, −5.0%** on the preceding 21 days, "with declines in Ituri (−25.8%) and Haut-Uélé (−18.3%)
  offset by a sharp increase in Nord-Kivu (+72.7%) and an increase in Tshopo (from 10 to 20 cases)", and
  **the outbreak "has expanded further, with Dungu health zone in Haut-Uélé Province … the latest affected, bringing
  the total number of health zones affected to 63 in seven provinces"**. Within the provinces WHO 19 records
  Mongbwalu +79.5% (44 → 79), Butembo +35.9% (64 → 87), against Rwampara −45.3% (190 → 104), Bunia −29.5%
  (376 → 265) and Nizi −48.6% (183 → 94); **49 of the 63 affected health zones (77.8%) reported at least one case in
  the last 21 days**.
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4447, carried since WHO 17):
  a modest national decline "should be interpreted cautiously given **reporting delays and retrospective data
  reconciliation**", and "where fatal infections are more consistently ascertained than non-fatal ones, a reduction
  in reported cases without a corresponding reduction in deaths … may reflect differences in case ascertainment,
  reporting delays or the lag between case detection and death rather than a true decline in transmission." This
  round's numbers fit that pattern exactly: cases −19.3% week on week, deaths only −10.8%.
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve "again being shaded as potentially incomplete" (line 4447).
- **Onset-date completeness of the curve, unchanged and still the newest reading:** **2 567 / 3 360 = 76.4%** at
  27 July (line 14390) and **3 066** confirmed cases with vital status and date of onset at 3 August, of 3 874
  = **79.1%** (line 4447). Roughly **one confirmed case in five still never acquires an onset date**. The mortality
  pyramid stood at **864 of the confirmed deaths (58.1% of the 1 487 at 27 July)** — the structural reason death
  *attribution* drags behind death *confirmation*.
- **Onset→death median 8 days** (WHO, `context_summary.json` line 23618, still the newest such figure in the repo):
  "a median interval of eight days from symptom onset to death, with almost half of deaths occurring within the
  first week of illness."

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the six observed cohort days = 169 / 334 = 0.5060   (week 38 six days 0.4565)
    incremental CFR on full weeks : 52.3% (w/e 16 Aug) → 53.6% → 52.3% → 47.1% → 46.7% (w/e 20 Sep)
                                    → ≈52.1% (w/e 27 Sep, 198/380)
    cumulative CFR : 48.26% (12 Sep) → 48.26% (20 Sep, 3 732/7 733) → 48.36% (26 Sep, 3 901/8 067) — flat

Community-death share of confirmed deaths, national, 21–26 September (§2c):

    community : 14 + 13 + 11 + 23 + 10 + 34 = 105
    total     : 27 + 20 + 20 + 34 + 19 + 49 = 169
    share     : 105 / 169 = 0.6213  ⇒ take **0.621**   (prior rounds 0.603 → 0.683 → 0.68 → 0.62 → 0.59)

The share rose 1.8 points, and this time *alongside* a small improvement in post-mortem coverage (0.762 → 0.768), so
it is more likely to be real than a coverage artefact.

    community deaths / day (six-day windows) : week 38  114/6 = 19.0  →  week 39  105/6 = 17.5   (−7.9%)
    intra-CTE deaths / day                   : week 38   75/6 = 12.5  →  week 39   64/6 = 10.7   (−14.7%)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds):

    post-mortem-confirmed (community deaths)         : 105 / 334 = 0.3144   (prior round 0.2754)
    confirmed alive, then died in a treatment centre :  64 / 334 = 0.1916   (prior round 0.1812)
    confirmed alive and surviving                    : 165 / 334 = 0.4940   (prior round 0.5435)
                                                       (0.3144 + 0.1916 + 0.4940 = 1.0000 ✓)

Weight moved back into the longest (post-mortem) pathway, which *lengthens* the average case pathway — the opposite
of last round.

Legs, all traceable in-repo:

- **onset → death: median 8 days** (§3.5).
- **death → swab ≈ 1.15 d**, a *death-weighted provincial blend* (Ituri 112 deaths = 66.27%, North Kivu 44 = 26.04%,
  others 13 = 7.69%). Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒ 1.0 d, so
  slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.3746 d per unit coverage**.

      Ituri      , coverage 0.7041 : 1.4 − 1.3746×(0.7041 − 0.549) = 1.4 − 0.2132 = 1.187 d
      North Kivu , coverage 0.980  : 1.4 − 1.3746×(0.980 − 0.549)  = 1.4 − 0.5925 = 0.808 → floored at 0.90 d
                                     (outside the calibration range; a same-day-plus-transport floor)
      others     , coverage ≈0.60  : 1.4 − 1.3746×0.051 = 1.330 d
      blend : 0.6627×1.187 + 0.2604×0.90 + 0.0769×1.330 = 0.7866 + 0.2344 + 0.1023 = 1.123 d
      ⇒ take **1.15 d** (nudged up 0.03 for the North Kivu extrapolation, as in prior rounds)  [prior round 1.16 d]

- **swab → national report = 1.60 d** (§3.4).
- **contact-derived detection share ≈ 0.24**, **held unchanged**. For: alert verification 83.0% → 96.2% with the
  unverified stock down 78.9%; validated-suspect investigation at 96.7% (and 99.5% on WHO 19's week-38 measure);
  sample volume +11.6% at falling positivity; North Kivu bed capacity 228 → 354 with the Matanda centre opened.
  Against: contact follow-up down to 79.65% with Ituri weakest at 73.2–75.7%; **WHO 19's 24-hour isolation rate
  down 50.4% → 35.0%**; community alert notification at 20.6% of expectation in North Kivu on 26 September and
  reporting from 10 of 28 Ituri health zones; three point-of-entry bodies buried unswabbed; a live alert escaping
  and a confirmed case released; Africa CDC's standing cumulative linkage estimate of 15–20% with "transmission
  largely occurring outside known contact chains". The two sides are close enough that holding is the honest call.

Weighted mean occurrence(onset) → national-report for **cases** (the contact-derived and late-presenter legs each
embed the lab leg, so both lengthen by the +0.08 d of §3.4: 4.25 → 4.33 and 8.625 → 8.705):

    0.3144 × 10.75 d  (community death: 8.0 onset→death + 1.15 to swab + 1.60 lab)     = 3.3798
  + 0.1916 ×  8.33 d  (late admission ≈ 6.73 d after onset, + 1.60 lab)                = 1.5960
  + 0.4940 ×  7.655 d (0.24 × 4.33 contact-derived + 0.76 × 8.705 late presenter)      = 3.7816
  = **8.76 days**       (prior round 8.55 d)

Decomposition of the +0.21 d: longer lab leg (+0.08 d at weight ≈1 ⇒ +0.080); shorter death→swab leg
(−0.01 × 0.314 ⇒ −0.003); **post-mortem weight up 0.0390 at ≈2.1 d above the mean ⇒ +0.082**; surviving weight down
0.0495 in favour of the longer pathways ⇒ ≈ +0.05. Sum ≈ +0.21; the exact weighted sum above is 8.7574.

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~62% of them, and near-simultaneous
for the treatment-centre fraction:

    core mean = 0.621 × (1.15 swab + 1.60 lab + 1.0 provincial aggregation) + 0.379 × 1.80
              = 0.621 × 3.75 + 0.379 × 1.80 = 2.3288 + 0.6822 = **3.01 d**   (prior round 2.90 d)

That 3.01 d is the mean of the *modal, fast* pathway, not of the whole distribution. Applying the same offset used in
the last four rounds (median − core mean = +1.20 d) places the distribution's median at **≈ 4.21 d** (prior round
4.10 d). The far tail stays heavy: the Ituri health-zone allocation block stood at 408 with zero clearance when it
was last published on 8 September and has not been enumerated for **18 days**; 19 of 104 Ituri bodies went unswabbed
on 22 September, 25 swab failures were notified on 23 September and nine on 24 September; a burial team was attacked
at Beni and swabs failed at Katwa on community resistance; the mortality pyramid stands at 58.1% against 79.1% for
the onset curve; and the historical record contains 174 retrospective deaths in w/e 26 Jul, +15 late on 8 August and
nine North Kivu deaths "attached retrospectively".

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that
are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness
of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, blended 0.6 / 0.4 — in force, as in the last three rounds.** The anchor (Sat 26 Sep)
falls one day short of the cohort week-end (Sun 27 Sep), so "this week's report" is ambiguous:

- **A — anchor-limited, weight 0.6** (what the repo actually holds): cut-offs **26 Sep, 3, 10, 17, 24 Oct**.
  Sunday 27 September has had *no* reporting opportunity at all, so `F(−1) = 0` for it.
- **B — week-end convention, weight 0.4** (the week's report deemed to close on Sunday 27 September, published on
  28 September as N°137): cut-offs **27 Sep, 4, 11, 18, 25 Oct**.

Days available (occurrence day → days to each cut-off):

| occurrence day | A: h=0 | A:+1 | A:+2 | A:+3 | A:+4 | | B: h=0 | B:+1 | B:+2 | B:+3 | B:+4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 21 Sep | 5 | 12 | 19 | 26 | 33 | | 6 | 13 | 20 | 27 | 34 |
| Tue 22 Sep | 4 | 11 | 18 | 25 | 32 | | 5 | 12 | 19 | 26 | 33 |
| Wed 23 Sep | 3 | 10 | 17 | 24 | 31 | | 4 | 11 | 18 | 25 | 32 |
| Thu 24 Sep | 2 | 9 | 16 | 23 | 30 | | 3 | 10 | 17 | 24 | 31 |
| Fri 25 Sep | 1 | 8 | 15 | 22 | 29 | | 2 | 9 | 16 | 23 | 30 |
| Sat 26 Sep | 0 | 7 | 14 | 21 | 28 | | 1 | 8 | 15 | 22 | 29 |
| Sun 27 Sep | −1 | 6 | 13 | 20 | 27 | | 0 | 7 | 14 | 21 | 28 |

The `horizon_week_ending` recorded in the CSV is always `current_week_ending + 7k` (4, 11, 18, 25 Oct), i.e. the
convention-B calendar; convention A shifts the *evaluation* cut-off one day earlier within each of those weeks.

**Within-week occurrence weights — uniform again.** The INSP week-on-week case ratio is **0.8000** (like-for-like
six-day, 0.8068) while WHO 19's 21-day comparison gives a weekly equivalent of **0.9830**. Uniform weights are the
neutral compromise and import no growth assumption:

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

With uniform weights the weighted sum is just the arithmetic mean of the seven `F` values.

**`π`.** `π_cases = 0.74` (**up two points**, reversing last round's cut) and `π_deaths = 0.86` (**up one point**).

`π_cases` is restored because the single piece of arithmetic that forced the cut has reversed sign:

- For: **sample volume +11.6% (374.5 → 417.8/day) with positivity down 18.42% → 13.32%** — ascertainment broadening
  (§3.3); **alert verification 83.0% → 96.2% with the unverified stock down 78.9% to 499**, sizing the implied
  pending queue at only **3.3% of the week's confirmations** (was 19.3%); validated-suspect investigation at 96.7%
  daily and 99.5% on WHO 19's week-38 measure (up from 95.6%); **WHO 19 reproducing INSP on five separate quantities
  including the full alert cascade**, and the week-37 +4.6% cascade backfill **not recurring**; the day's laboratory
  positives equalling the day's national confirmations on all six days; North Kivu bed capacity 228 → 354 with the
  Matanda centre opened and occupancy relieved from saturation to 63–91%; zero retrospective additions on both
  metrics on all seven days (tenth consecutive week on cases).
- Against: **contact follow-up down to 79.65%, below the 80% threshold on four of six days, and weakest in Ituri
  (73.2% on 26 September)**; **WHO 19 measuring 24-hour isolation of investigated suspects down 50.4% → 35.0%**;
  verification collapsing to 89.1% on 26 September (a 256-alert one-day gap); **a new health zone (Dungu) entering**,
  taking the total to 63, and WHO's standing judgement that case identification in newly reporting health zones "may
  reflect previously undetected transmission rather than recent introduction"; insecurity and refusal events
  multiplying (burial team attacked at Beni, swab failure at Katwa on community resistance, 46%/32% screening
  refusals at Nzebi/Pluto, a live alert escaping at Poipo, a confirmed case released at Nyankunde); zero IPC kits to
  case households on three days; point-of-entry completeness at 44.4% on 22 September and Bas-Uélé at 39% of control
  sites; six Nia-Nia points of control non-functional for non-payment; onset-date completeness still 79.1%.

Net: 0.74, i.e. back to the level of rounds 2026-09-15 and earlier, not higher.

`π_deaths` is raised one point on the death-weighted post-mortem swab coverage, which improved:

    Ituri 112 deaths (66.3%) at 70.41% coverage ; North Kivu 44 (26.0%) at ≈98.0% ; others 13 (7.7%) at ≈60%
    death-weighted national coverage = 0.6627×0.7041 + 0.2604×0.98 + 0.0769×0.60 = 0.768
    (week 38: 0.762 ; week 37: 0.793 ; week 36: 0.751)

reinforced by the community-death share rising (0.603 → 0.621) *while* coverage also rose — the reverse of last
week's ambiguous pattern — and tempered by the 19 unswabbed Ituri bodies of 22 September, the 25 swab failures of
23 September and the Beni/Katwa security incidents.

Implied true CFR = 48.36% × 0.74 / 0.86 = **41.6%** (prior rounds 40.8%, 41.5%, 41.5%, 41.5%, 42.0%, 41.9%, 40.8%).
INSP's own reading — high lethality "compatible with late detection of cases and under-notification of less severe
forms" — is why `π_deaths > π_cases`.

**Case CDF (DRC), median 8.76 d, `π = 0.74`** (the prior round's CDF time-*stretched* by 8.76/8.554 = 1.02408, i.e.
`F_new(d) = F_old(0.97649 d)`, which preserves its shape; the far tail is restored to F(34) = **.969** because the
measured one-week cascade backfill went 4.60% → 0.00%, §3.2, with d = 29…34 smoothed to land there):
F(0)=.012 F(1)=.033 F(2)=.069 F(3)=.124 F(4)=.181 F(5)=.240 F(6)=.306 F(7)=.377 F(8)=.450 F(9)=.515 F(10)=.575
F(11)=.627 F(12)=.672 F(13)=.710 F(14)=.743 F(15)=.773 F(16)=.799 F(17)=.821 F(18)=.840 F(19)=.857 F(20)=.872
F(21)=.886 F(22)=.898 F(23)=.908 F(24)=.917 F(25)=.925 F(26)=.932 F(27)=.939 F(28)=.945 F(29)=.951 F(30)=.956
F(31)=.960 F(32)=.964 F(33)=.967 F(34)=.969.
(Median: 8 + (.500 − .450)/(.515 − .450) = 8 + .050/.065 = **8.769 d** ✓; unimodal density, mode at d = 8, peak
increment .073.)

**Death CDF (DRC), median 4.21 d, `π = 0.86`, far tail F(34) = .958** (prior CDF time-stretched by 4.21/4.104 =
1.02583, i.e. `F_new(d) = F_old(0.97483 d)`, with F(4) and F(5) smoothed by +.004/+.001 to land the median exactly):
F(0)=.043 F(1)=.140 F(2)=.263 F(3)=.379 F(4)=.486 F(5)=.553 F(6)=.608 F(7)=.654 F(8)=.692 F(9)=.726 F(10)=.753
F(11)=.777 F(12)=.798 F(13)=.816 F(14)=.832 F(15)=.846 F(16)=.859 F(17)=.870 F(18)=.880 F(19)=.890 F(20)=.897
F(21)=.904 F(22)=.911 F(23)=.917 F(24)=.923 F(25)=.929 F(26)=.933 F(27)=.937 F(28)=.941 F(29)=.945 F(30)=.948
F(31)=.951 F(32)=.954 F(33)=.956 F(34)=.958.
(Median: 4 + (.500 − .486)/(.553 − .486) = 4 + .014/.067 = **4.209 d** ✓; mode at d = 2, peak increment .123;
F(34) = .958 against .969 for cases — the deliberately heavier far tail forced by the 18-day silence on the Ituri
health-zone allocation block and the swab-failure clusters, only partly offset by the improved coverage.)

### 4.2 Worked arithmetic — DRC cases

Convention **A** (cut-offs 26 Sep, 3, 10, 17, 24 Oct; Sunday 27 Sep contributes F = 0 at h = 0):

    h=0 (d = 5,4,3,2,1,0,−1) : .240+.181+.124+.069+.033+.012+0     = 0.659 ⇒ 0.0941429
    +1  (d = 12…6)           : .672+.627+.575+.515+.450+.377+.306  = 3.522 ⇒ 0.5031429
    +2  (d = 19…13)          : .857+.840+.821+.799+.773+.743+.710  = 5.543 ⇒ 0.7918571
    +3  (d = 26…20)          : .932+.925+.917+.908+.898+.886+.872  = 6.338 ⇒ 0.9054286
    +4  (d = 33…27)          : .967+.964+.960+.956+.951+.945+.939  = 6.682 ⇒ 0.9545714

Convention **B** (cut-offs 27 Sep, 4, 11, 18, 25 Oct):

    h=0 (d = 6…0)            : .306+.240+.181+.124+.069+.033+.012  = 0.965 ⇒ 0.1378571
    +1  (d = 13…7)           : .710+.672+.627+.575+.515+.450+.377  = 3.926 ⇒ 0.5608571
    +2  (d = 20…14)          : .872+.857+.840+.821+.799+.773+.743  = 5.705 ⇒ 0.8150000
    +3  (d = 27…21)          : .939+.932+.925+.917+.908+.898+.886  = 6.405 ⇒ 0.9150000
    +4  (d = 34…28)          : .969+.967+.964+.960+.956+.951+.945  = 6.712 ⇒ 0.9588571

Blend 0.6 A + 0.4 B:

    h=0 : 0.6×0.0941429 + 0.4×0.1378571 = 0.0564857 + 0.0551429 = 0.1116286
    +1  : 0.6×0.5031429 + 0.4×0.5608571 = 0.3018857 + 0.2243429 = 0.5262286
    +2  : 0.6×0.7918571 + 0.4×0.8150000 = 0.4751143 + 0.3260000 = 0.8011143
    +3  : 0.6×0.9054286 + 0.4×0.9150000 = 0.5432571 + 0.3660000 = 0.9092571
    +4  : 0.6×0.9545714 + 0.4×0.9588571 = 0.5727429 + 0.3835429 = 0.9562857

Multiply by `π = 0.74` to get cumulative completeness of the cohort:

    h=0 : 0.1116286 × .74 = 0.0826052  ⇒ unreported = 1 − 0.0826 = **0.917**
    +1  : 0.5262286 × .74 = 0.3894092
    +2  : 0.8011143 × .74 = 0.5928246
    +3  : 0.9092571 × .74 = 0.6728503
    +4  : 0.9562857 × .74 = 0.7076514

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.3894092 − 0.0826052 = 0.3068040 → **0.307**
    +2 : 0.5928246 − 0.3894092 = 0.2034154 → **0.203**
    +3 : 0.6728503 − 0.5928246 = 0.0800257 → **0.080**
    +4 : 0.7076514 − 0.6728503 = 0.0348011 → **0.035**
    Σ late = 0.625 ; residual at +4 = 0.917 − 0.625 = **0.292**
    (model value 1 − 0.7076514 = 0.2923 ✓; the CSV carries the coherent chain)

    still_unreported : +1 0.917 − 0.307 = 0.610 ; +2 0.917 − 0.510 = 0.407 ;
                       +3 0.917 − 0.590 = 0.327 ; +4 0.917 − 0.625 = 0.292

Of the 0.292: `1 − π = 0.260` is the permanent component and ≈**0.032** is still in the pipeline beyond four weeks.

**Convention decomposition of the headline.** On convention B alone the horizon-0 figure would be
1 − 0.74 × 0.1378571 = **0.898**; on convention A alone, 1 − 0.74 × 0.0941429 = **0.930**. All four recent rounds sit
on the same 0.6/0.4 blend with a one-day-short anchor, so the headline **0.917 → 0.917 is genuinely like-for-like**:
the longer case median (8.55 → 8.76 d, which alone would have *worsened* completeness by ≈0.004) is exactly
cancelled by the two-point restoration of `π_cases`.

### 4.3 Worked arithmetic — DRC deaths

Convention **A**:

    h=0 (d = 5…0, −1) : .553+.486+.379+.263+.140+.043+0     = 1.864 ⇒ 0.2662857
    +1  (d = 12…6)    : .798+.777+.753+.726+.692+.654+.608  = 5.008 ⇒ 0.7154286
    +2  (d = 19…13)   : .890+.880+.870+.859+.846+.832+.816  = 5.993 ⇒ 0.8561429
    +3  (d = 26…20)   : .933+.929+.923+.917+.911+.904+.897  = 6.414 ⇒ 0.9162857
    +4  (d = 33…27)   : .956+.954+.951+.948+.945+.941+.937  = 6.632 ⇒ 0.9474286

Convention **B**:

    h=0 (d = 6…0)     : .608+.553+.486+.379+.263+.140+.043  = 2.472 ⇒ 0.3531429
    +1  (d = 13…7)    : .816+.798+.777+.753+.726+.692+.654  = 5.216 ⇒ 0.7451429
    +2  (d = 20…14)   : .897+.890+.880+.870+.859+.846+.832  = 6.074 ⇒ 0.8677143
    +3  (d = 27…21)   : .937+.933+.929+.923+.917+.911+.904  = 6.454 ⇒ 0.9220000
    +4  (d = 34…28)   : .958+.956+.954+.951+.948+.945+.941  = 6.653 ⇒ 0.9504286

Blend 0.6 A + 0.4 B, then × `π = 0.86`:

    h=0 : 0.6×0.2662857 + 0.4×0.3531429 = 0.3010285 → ×.86 = 0.2588845 ⇒ unreported = **0.741**
    +1  : 0.6×0.7154286 + 0.4×0.7451429 = 0.7273142 → ×.86 = 0.6254902
    +2  : 0.6×0.8561429 + 0.4×0.8677143 = 0.8607714 → ×.86 = 0.7402634
    +3  : 0.6×0.9162857 + 0.4×0.9220000 = 0.9185714 → ×.86 = 0.7899714
    +4  : 0.6×0.9474286 + 0.4×0.9504286 = 0.9486285 → ×.86 = 0.8158205

    late : +1 0.6254902 − 0.2588845 = 0.3666057 → **0.367**
           +2 0.7402634 − 0.6254902 = 0.1147732 → **0.115**
           +3 0.7899714 − 0.7402634 = 0.0497080 → **0.050**
           +4 0.8158205 − 0.7899714 = 0.0258491 → **0.026**
    Σ late = 0.558 ; residual at +4 = 0.741 − 0.558 = **0.183**
    (model value 1 − 0.8158205 = 0.1842; the CSV carries the coherent chain, 0.183)

    still_unreported : +1 0.741 − 0.367 = 0.374 ; +2 0.741 − 0.482 = 0.259 ;
                       +3 0.741 − 0.532 = 0.209 ; +4 0.741 − 0.558 = 0.183

Of the 0.183: 0.140 permanent (`1 − π`) + ≈**0.043** slow pipeline.
Convention decomposition: B alone gives 1 − 0.86 × 0.3531429 = **0.696**; A alone gives
1 − 0.86 × 0.2662857 = **0.771**. **Death-side completeness of the newest cohort is essentially flat week on week**
(0.740 → 0.741), the longer death median (4.10 → 4.21 d) cancelling the one-point rise in `π_deaths`.

### 4.4 Uncertainty: scenarios, the assumed dependence, and how the quantiles are generated

**Scenario structure.** Every sample path is characterised by two things:

- a **level** `U` — the fraction of the cohort not reported by `current_week_ending`; and
- a **speed profile** `c = (c1, c2, c3, c4)` — the *shares of `U`* that arrive in weeks +1…+4, with `Σc ≤ 1`.

Then, identically on every path,

    late_+k  = U · c_k                        and        still_+k = U · (1 − Σ_{j≤k} c_j) ,

so `unreported_this_week = Σ_k late_+k + still_+4` and `still_+k = unreported_this_week − Σ_{j≤k} late_+j` hold
exactly, path by path, and `still` is automatically non-increasing in k and ≤ `U`.

**Assumed dependence.** `U` and the speed profile are taken as **independent**; within the profile, the four shares
are driven by one common speed factor plus bar-specific noise. Independence is the honest reading: the level is
driven mainly by the occurrence-vs-notification convention, by the A/B publication convention and by `π`, whereas
the speed is driven by the pipeline (alert verification, specimen transport, swab coverage, security). Assuming them
comonotone instead would artificially *narrow* the late bars, because level and share variation would cancel.

**Median profile** (read off §4.2/§4.3 by dividing the late bars by `U`):

    cases  : c = (0.335, 0.221, 0.087, 0.038) , Σ = 0.681 , residual share s4 = 0.319
             check 0.917 × (0.335, 0.221, 0.087, 0.038, 0.319) = (0.307, 0.203, 0.080, 0.035, 0.292) ✓
    deaths : c = (0.495, 0.155, 0.067, 0.035) , Σ = 0.753 , residual share s4 = 0.247
             check 0.741 × (0.495, 0.155, 0.067, 0.035, 0.247) = (0.367, 0.115, 0.050, 0.026, 0.183) ✓

**Fast / slow speed scenarios** (the 5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.485, 0.230, 0.050, 0.020) , s4 = 0.215
           SLOW : c = (0.205, 0.175, 0.130, 0.068) , s4 = 0.422
    deaths FAST : c = (0.620, 0.160, 0.040, 0.018) , s4 = 0.162
           SLOW : c = (0.370, 0.140, 0.095, 0.055) , s4 = 0.340

The FAST case rests on: the laboratory at 8.9% of nominal capacity with throughput now exceeding suspect arrivals;
verification at 96.2% and the unverified queue worth only 3.3% of a week; the historical 1–5-day refill of comparable
queues; three WHO reports in a row reproducing INSP exactly. The SLOW case rests on: WHO 19's 24-hour isolation rate
at 35.0%; contact follow-up below 80% on four of six days; the Ituri allocation block dark for 18 days; swab-failure
clusters and the Beni/Katwa security incidents; transport shortages at Kilo, Nia-Nia, Mandima and Fataki.
Bar-specific marginals are widened a little beyond the pure speed factor (e.g. case `c1` to [0.205, 0.485],
`c2` to [0.148, 0.300], `c3` to [0.046, 0.148], `c4` to [0.017, 0.074]).

**Level ranges.** Cases `U` 90% CI **[0.828, 0.965]**; deaths `U` 90% CI **[0.610, 0.853]**. The lower tails are
deliberately stretched towards the *notification-date* reading of the cohort (under which horizon-0 truncation would
collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the published quantity is defined on
occurrence. The upper tails are bounded by 1.

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors I combine the log-spreads
in quadrature, separately on each side of the median: with `σ = ln(ratio)/1.645`,

    σ(U_cases)  : down ln(0.917/0.828)/1.645 = 0.10209/1.645 = 0.0621 ; up ln(0.965/0.917)/1.645 = 0.05101/1.645 = 0.0310
    σ(U_deaths) : down ln(0.741/0.610)/1.645 = 0.19454/1.645 = 0.1183 ; up ln(0.853/0.741)/1.645 = 0.14076/1.645 = 0.0856

Worked example, **case `late_+1`**: median 0.917 × 0.335 = 0.3072;
σ_down(c1) = ln(0.335/0.205)/1.645 = 0.49112/1.645 = 0.2986, σ_up(c1) = ln(0.485/0.335)/1.645 = 0.37002/1.645 = 0.2249;
σ_down(late) = √(0.0621² + 0.2986²) = √0.09299 = 0.3049, σ_up = √(0.0310² + 0.2249²) = √0.05156 = 0.2271;
lo90 = 0.3072 · e^(−1.645×0.3049) = 0.3072 × 0.6055 = **0.186**;
hi90 = 0.3072 · e^(+1.645×0.2271) = 0.3072 × 1.4528 = **0.446**.
The same two lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.828 | 0.917 | 0.965 |
| cases | late +1 / +2 / +3 / +4 | 0.186 / 0.134 / 0.042 / 0.015 | 0.307 / 0.203 / 0.080 / 0.035 | 0.446 / 0.276 / 0.136 / 0.068 |
| cases | still +1 / +2 / +3 / +4 | 0.463 / 0.258 / 0.204 / 0.181 | 0.610 / 0.407 / 0.327 / 0.292 | 0.734 / 0.571 / 0.465 / 0.414 |
| deaths | unreported_this_week | 0.610 | 0.741 | 0.853 |
| deaths | late +1 / +2 / +3 / +4 | 0.250 / 0.071 / 0.025 / 0.011 | 0.367 / 0.115 / 0.050 / 0.026 | 0.492 / 0.164 / 0.087 / 0.049 |
| deaths | still +1 / +2 / +3 / +4 | 0.253 / 0.143 / 0.122 / 0.104 | 0.374 / 0.259 / 0.209 / 0.183 | 0.496 / 0.373 / 0.315 / 0.284 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on the
standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6298 | lo80/hi80 (10th/90th) 0.7793 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median − w_X · (median − lo90)      hi_X = median + w_X · (hi90 − median)

e.g. case `unreported_this_week`: median − lo90 = 0.089, hi90 − median = 0.048, so
lo50 = 0.917 − 0.4100×0.089 = 0.881 and hi50 = 0.917 + 0.4100×0.048 = 0.937; every other CSV cell is the same two
multiplications. Quantiles do not add, so the identities hold exactly only on the underlying paths and approximately
for the medians (they hold exactly for the medians here by construction, §4.2/§4.3); the non-increasing-in-k and
`≤ unreported_this_week` conditions were checked cell by cell across all 19 quantile levels (§7).

**What changed relative to last round's intervals.** Case `late_+1` narrows from 90% CI [0.156, 0.476] to
[0.186, 0.446] and `late_+2` from [0.096, 0.312] to [0.134, 0.276]; the case headline narrows from [0.820, 0.967] to
[0.828, 0.965] and the death headline from [0.601, 0.855] to [0.610, 0.853]. The narrowing is earned by three things:
the 17 September validated-suspect anomaly is resolved (WHO 19 carries it unchanged, so it is no longer a live
unknown about *pending* work), the unverified-alert queue fell to 3.3% of a week's confirmations, and WHO has now
reconciled with INSP on three consecutive weeklies.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.741) than for cases (0.917) because for ~62% of confirmed deaths the
death itself is the ascertainment trigger (post-mortem swab + a 1.60-day laboratory leg) and for the other ~38% the
death occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date is symptom
onset, ~8.8 days before it reaches the national count. But *relative to what is still missing*, death attribution
still drags longer: once the permanent floor is removed, **0.043 of the 0.183 death residual (23%)** is live pipeline
against **0.032 of the 0.292 case residual (11%)**, and the death CDF reaches only 0.958 at 34 days against 0.969 for
cases. The forcing evidence is the last published state of the Ituri allocation block (**408 unallocated
treatment-centre deaths, zero clearance, +42 in the last three days for which it was published, nothing since
8 September**), the 19 unswabbed Ituri bodies of 22 September and 25 swab failures of 23 September, the burial-team
attack at Beni and the Katwa refusal, and a mortality pyramid 58.1% complete against 79.1% for the onset curve.

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** Weekly absolute delay PMF `q = (0.083, 0.307, 0.203, 0.080, 0.035, ≈0.032 beyond)`; `Σ q = 0.740 = π` ✓,
with `1 − π = 0.260` never reported. Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth of the
true series, and `Report_t ≈ 380` (§3.1, six observed days plus the projected Sunday).

    g = 0.8000 (INSP week-on-week, §3.1):
        Σ q_k g^−k = 0.083 + 0.307(1.25000) + 0.203(1.56250) + 0.080(1.95313) + 0.035(2.44141) + 0.032(3.05176)
                   = 0.083 + 0.38375 + 0.31719 + 0.15625 + 0.08545 + 0.09766 = 1.12329
        ⇒ N_cases ≈ 380 / 1.1233 = 338

    g = 0.9830 (WHO 19's −5.0% over 21 days ⇒ 0.950^(1/3)):
        Σ q_k g^−k = 0.083 + 0.307(1.01729) + 0.203(1.03489) + 0.080(1.05279) + 0.035(1.07099) + 0.032(1.08951)
                   = 0.083 + 0.31231 + 0.21008 + 0.08422 + 0.03748 + 0.03486 = 0.76196
        ⇒ N_cases ≈ 380 / 0.7620 = 499

    geometric-mean g = √(0.8000 × 0.9830) = 0.88679 :
        Σ q_k g^−k = 0.083 + 0.34620 + 0.25814 + 0.11471 + 0.05659 + 0.05835 = 0.91699
        ⇒ N_cases ≈ 380 / 0.9170 = 414

    ⇒ central **N_cases(21–27 Sep) ≈ 415**, plausible range **340–500**.

| DRC cases | fraction | ≈ count (N ≈ 415) |
|---|---|---|
| in this week's report | 0.083 | ~34 |
| late at +1 (w/e 4 Oct) | 0.307 | ~127 |
| late at +2 (w/e 11 Oct) | 0.203 | ~84 |
| late at +3 (w/e 18 Oct) | 0.080 | ~33 |
| late at +4 (w/e 25 Oct) | 0.035 | ~15 |
| **still missing after +4** | **0.292** | **~121** (~108 permanent + ~13 pipeline) |

Sum check: 34 + 127 + 84 + 33 + 15 + 121 = 414 ≈ 415 ✓. Note the week's *report* carried ~380 confirmations while
only ~34 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That
is the whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.

**Deaths.** `q = (0.259, 0.367, 0.115, 0.050, 0.026, ≈0.043 beyond)`; `Σ q = 0.860 = π` ✓. `Report_t ≈ 198`.

    g = 0.8919 (INSP week-on-week): Σ q_k g^−k = 0.259 + 0.41149 + 0.14457 + 0.07048 + 0.04109 + 0.07619 = 1.00281
        ⇒ N ≈ 198 / 1.0028 = 197
    g = 0.9409 (INSP deaths −16.7% over 21 days ⇒ 0.8328^(1/3)):
        Σ q_k g^−k = 0.259 + 0.39005 + 0.12990 + 0.06003 + 0.03317 + 0.05831 = 0.93046
        ⇒ N ≈ 198 / 0.9305 = 213
    geometric-mean g = √(0.8919 × 0.9409) = 0.91607 : Σ = 0.96528 ⇒ N ≈ 198 / 0.9653 = 205
    Cross-check via the ascertainment-corrected CFR: 41.6% applied to a cohort roughly one week earlier
    (week 38 re-solved with this round's q and g_geo: 475 / 0.91699 ≈ 518) gives 0.416 × 518 ≈ 216.
    Take **N_deaths ≈ 205 (range 195–216)**.

Then on-time ~53; late +1 ~75, +2 ~24, +3 ~10, +4 ~5 (~114 late in total); still missing after +4 ~38
(~29 permanent + ~9 pipeline). Sum check: 53 + 75 + 24 + 10 + 5 + 38 = 205 ✓.

**Note against the prior round.** Last week's file gave a central `N_cases(14–20 Sep) ≈ 540` (range 455–630) from a
projected 470 notifications. The week actually closed at **475** notifications (the Sunday projection was 1.1% low),
and re-solving it with this round's `q` and `g_geo = 0.88679` gives 475 / 0.91699 ≈ **518** — so the prior central
was ≈4% high, a large improvement on the ≈19% error of the round before, because the two growth signals moved back
towards each other (0.800 vs 0.983 this round, against 0.822 vs 0.979 last). None of these count columns is a
forecast; they are order-of-magnitude context only and remain sensitive to `g`.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the mounted previous forecast (2026-09-22, cohort week 38) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| Week 38 notifications projected ≈ 470 cases / ≈ 221 deaths | realised **475 / 222** (errors −1.1% / −0.5%) | Sunday-projection device retained unchanged; a fifth ratio added (0.899 cases, 1.041 deaths) |
| "The report-date series is not being retrospectively revised at all" | **confirmed a third time**: WHO 19 reproduces cumulative totals, the week-38 increment, the 21-day case total and the whole alert cascade exactly | case far tail restored to F(34) = .969 |
| A measured **+4.60%** one-week backfill of validated suspects (WHO 18 vs INSP, week 37) | **did not recur**: WHO 19's 3,687 validated = INSP's daily sum exactly (0.00%) | removed as an argument for a heavier case tail |
| The **17 September 1,329 validated suspects** flagged as possibly a transcription error, with `+1`/`+2` intervals widened for it | **WHO 19 carries the figure**; nothing was corrected | `+1`/`+2` case intervals narrowed (90% CI 0.156–0.476 → 0.186–0.446) |
| `π_cases` cut 0.74 → 0.72 on a 19.6% fall in sample volume at rising positivity | **volume +11.6% at falling positivity** — the signal reversed | `π_cases` restored to 0.74 |
| `π_deaths` cut 0.86 → 0.85 on falling death-weighted swab coverage (0.793 → 0.762) | coverage **recovered to 0.768** | `π_deaths` restored to 0.86 |
| Ituri allocation block last enumerated at 408 on 8 September | **still nothing newer** — now 18 days dark | death far tail kept heavy (F(34) = .958) |
| Repo integrity "third consecutive clean round" | **three new defects**: isolation column corrupted 23–25 Sep, 16 Sep deaths value lost, SitRep N°131 republished | documented in §2e; isolation stocks taken from the narrative |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes
counts by *notification* date, never by occurrence date, and never revises them, so the occurrence-week cohort's
fill-in is not visible in the repo at any lag. Everything scoreable above is a test of the *inputs* to the estimate
(revision behaviour, cascade backfill, testing direction, swab coverage), not of the estimate itself. That is
uncertainty 1 and it dominates all the others.

### 6.1–6.11 Main uncertainties

1. **Occurrence-date convention remains the largest structural driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). WHO 19 now proves on a third independent week that the
   *notification*-date series is not revised (§3.2). If the cohort were defined by notification/detection date —
   what INSP actually tabulates day to day — horizon-0 truncation would collapse to the aggregation leg alone
   (≈0.10–0.16 for both metrics). The lower 90% tails are deliberately stretched towards that reading (cases lo90
   0.828, deaths lo90 0.610) but not all the way.
2. **The A/B convention blend contributes ±0.016 to the case headline** (0.898 on B alone, 0.930 on A alone) and
   ±0.037 to the death headline (0.696 / 0.771). It does *not* contaminate the round-on-round comparison, because
   all four recent rounds sit on the same 0.6/0.4 blend with a one-day-short anchor. The 0.6/0.4 weighting itself
   remains a judgement inherited from earlier rounds.
3. **The testing reversal could be a supply effect or a demand effect.** Volume +11.6% at positivity −5.1 points is
   consistent with (a) genuinely broader case-finding — in which case `π_cases` might deserve more than +0.02 — or
   (b) the same underlying suspects being tested more than once, or testing shifting to lower-yield contexts while
   the hardest-to-reach cases stay unreached. The 26 September day is a warning for (b): 422 samples but verification
   down to 89.1%. This judgement moves the case headline by roughly ±0.01 and the `+4` residual by ±0.02.
4. **WHO 19's 24-hour isolation collapse (50.4% → 35.0%) is the single most adverse new datum and is not fully priced
   in.** It measures exactly the step this model calls the validation→confirmation leg. I have held the
   contact-derived detection share at 0.24 and let the lengthening show up only through the Little's-law leg
   (1.52 → 1.60 d). If the 24-hour figure is a genuine capacity failure rather than a definitional change, the case
   median is understated by perhaps 0.3–0.5 d and the `+1` bar is 0.02–0.03 too large.
5. **Ten quiet weeks for case-side harmonisation is a very long run, now externally corroborated three times.**
   22 July released 272 cases and 174 deaths at once; then −4, 0, +1, +2, 0, 0, 0, 0, 0. WHO 17, 18 and 19 have
   between them reproduced weeks 31–38 exactly. The residual worry is geographic: Bas-Uélé, Tshopo, South Kivu and
   Sud-Ubangi transmit thinly, and a backlog accruing there would be invisible in a national aggregate that WHO also
   computes from the same national aggregate.
6. **The lab/isolation leg (1.60 d) is the least stable input this round.** The mid-August suspect shares (Ituri
   0.60, NK 0.82, HU 0.32) are now six weeks old, and the one day on which INSP publishes North Kivu's own split
   (26 September: 97 confirmed, 231 suspects ⇒ 0.704) contradicts the 0.82 convention; using 0.704 throughout gives
   **1.49 d** and would shorten the case median to ≈8.65 d, cutting horizon-0 case truncation by ≈0.002. Using
   laboratory throughput as the service rate instead of validated-suspect arrivals gives **1.37 d**. Honest range
   **1.45–1.70 d**. I kept 1.60 d for comparability and flag that it is the input most likely to be revised next
   round.
7. **`π` is inferred from testing/verification arithmetic, not from a capture–recapture study.** 0.74 / 0.86 rest on
   the six-day laboratory enumeration, WHO 19's 26-laboratory network, a death-weighted swab coverage of 0.768,
   96.2% alert verification with a 499-alert unverified stock and zero measured revision — set against contact
   follow-up at 79.65%, the 35.0% 24-hour isolation rate, and a new health zone. They set most of the `+4` residual
   (0.260 of 0.292 for cases, 0.140 of 0.183 for deaths). **The `+4` residual is the bridge to the separately
   estimated permanent undercount and should be reconciled against it, not read as an independent estimate of it.**
   The implied true CFR of 41.6% remains very high even for Bundibugyo and is still a warning that
   `π_deaths / π_cases` may be too close to 1.
8. **The death→swab leg depends on a provincial blend whose North Kivu term is extrapolated.** The 1.15 d used in
   §3.6 weights Ituri's 1.187 d (70.4% coverage) against a North Kivu value floored at 0.90 d, the linear fit having
   returned 0.81 d at 98% coverage — outside the range on which the slope was estimated. Using an Ituri-only
   convention would give 1.187 d and add ≈+0.002 to horizon-0 death truncation.
9. **Three new repo-integrity defects, one of them novel in kind.** (i) The CSV isolation column for 23–25 September
   carries laboratory sample counts (453/446/474), not isolation stocks — caught only because those three numbers
   match `npi_summary.json`'s samples-analysed figures exactly; the Little's-law calculation of §3.4 uses the
   narrative stocks instead. (ii) 2026-09-16 lost its deaths value (3605 last round, blank now). (iii)
   `outdated_INSP_reports.csv` records **SitRep N°131 (22 September) being superseded on 26 September** by a
   republished post — the first supersession of a recent report in this series. The republished cumulatives match, so
   nothing moved that I can see, but it establishes that INSP *does* occasionally reissue a day's report, which
   weakens (slightly) the "zero revision" inference of §3.2.
10. **The Ituri health-zone death-allocation series has been dark for 18 days**, last published at 408 on
    8 September after growing 42 in three days with zero clearance. I have held the death CDF's far tail at
    F(34) = .958 on the assumption that the block is still growing. If it was instead cleared in a bulk release, the
    death `+3`/`+4` bars are understated and a large *provincial* revision is pending.
11. **The Sunday projection.** 46 of the cohort week's ≈380 cases and 29 of its ≈198 deaths are projected, not
    observed, from five measured Sunday ratios (0.870, 0.800, 0.980, 0.710, 0.899 for cases; 0.881, 1.011, 1.293,
    0.863, 1.041 for deaths) whose spread is wide, especially for deaths. This affects only §5's implied counts — the
    fractions in §4 are computed from the CDFs and `π` and are independent of it. The device's last five errors are
    −2.7%/−6.5%, +2.8%/+3.5%, −1.1%/−0.5%, so it is roughly unbiased.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from a
  single median and a monotone weight ladder, §4.4).
- **Cases:** Σ late = 0.307 + 0.203 + 0.080 + 0.035 = 0.625; 0.917 − 0.625 = 0.292 = `still_+4` ✓.
  `still` = 0.610 / 0.407 / 0.327 / 0.292 = 0.917 − cumulative late (0.307 / 0.510 / 0.590 / 0.625) ✓, non-increasing ✓.
- **Deaths:** Σ late = 0.367 + 0.115 + 0.050 + 0.026 = 0.558; 0.741 − 0.558 = 0.183 = `still_+4` ✓.
  `still` = 0.374 / 0.259 / 0.209 / 0.183 = 0.741 − cumulative late (0.367 / 0.482 / 0.532 / 0.558) ✓, non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest case: deaths `still_+1` hi90 0.496 against deaths
  `unreported_this_week` hi90 0.853 ✓; cases `still_+1` hi90 0.734 against 0.965 ✓.
- Horizon week-endings 2026-10-04 / 10-11 / 10-18 / 10-25 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays,
  matching the pipeline contract's list of the next four Sundays strictly after `forecast_date`).
- `anchor_date` 2026-09-26 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (8 067 / 3 901) ✓. `current_week_ending` 2026-09-27 is the latest Sunday on or before
  `forecast_date` 2026-09-29 ✓.
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/npi-summaries/npi_summary.json` or `data/pharma-summaries/pharma_summary.json`, with line references in §1
  and §3. No remembered or externally sourced delay distribution was used; no laboratory, clinical or other
  operational-protocol material was used or reproduced — only population-level surveillance aggregates (counts,
  coverage rates, turnaround-relevant volumes).
