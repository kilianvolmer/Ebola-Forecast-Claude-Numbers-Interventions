# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak (DRC)

`forecast_date` **2026-10-06** · information cutoff **2026-10-06T06:00Z** · `anchor_date` **2026-10-02** ·
`current_week_ending` **2026-10-04** (ISO week 40, Mon 28 Sep → Sun 4 Oct)
Companion CSV: `forecasts/future_underreporting/2026-10-06.csv` (**18 rows = DRC × 2 metrics × 9 quantities**,
full 19-column quantile header).

**Scope.** A nowcast of *recoverable* reporting delay for one occurrence-week cohort: of the cases (by symptom
onset) and deaths (by date of death) that truly occurred in **28 September → 4 October 2026** *and will eventually
be reported as confirmed*, what fraction was **not** in that week's report, and how much arrives as **late
reports** in each of the four following weekly reports. It is **not** a four-week incidence forecast and it is
**not** the permanent-undercount estimate. "Unreported this week" ≠ "never reported": never-reported cases and
deaths are excluded from the denominator and are estimated separately (the underreporting task).
`still_unreported_fraction` at `+4` is the bridge to that separate estimate.

**Prior.** `reasoning/2026-09-29_future-underreporting.md` and `forecasts/future_underreporting/2026-09-29.csv`
(cohort week 39, 21–27 Sep), with the 2026-09-22 → 2026-07-28 files behind them. There is no `prior_forecasts/`
mount this round; per the pipeline contract the in-repo 2026-09-29 round is treated as the mounted previous
forecast and is explicitly scored in §6.0, not copied.

**Five headline changes this round.**

1. **The anchor is two days short of the week-end, not one** (Fri 2 Oct vs Sun 4 Oct). Every round since
   2026-09-01 had a one-day gap. The publication-convention blend is therefore re-weighted from **0.6 A / 0.4 B**
   to **0.4 A / 0.6 B** (§4.1); holding the old weights would have imported a two-day truncation artefact worth
   **+0.011 on the case headline and +0.029 on the death headline**. Both numbers are reported in §4.2/§4.3 so the
   round-on-round comparison can be made either way.
2. **The testing signal reversed sign again — for the third week running.** National sample volume fell
   **417.8 → 391.4 per day (−6.3%; −7.8% on matched five-day windows)** while positivity rose
   **13.32% → 16.66% (+3.3 points)** (§3.3). That is the *contraction* signature, the mirror of last round's
   expansion. `π_cases` is cut one point to **0.73** — one point, not two, because the oscillation (0.74 → 0.72 →
   0.74 → 0.73 over four rounds) shows the indicator is noisy and because validated-suspect throughput rose 17.8%.
3. **The Ituri death-allocation block reappeared after 24 dark days — and it has grown, not cleared.** INSP's
   2 October report carries **493 confirmed deaths still to be allocated by health zone** in Ituri, against
   **408** when it was last published on 8 September: **+85 in 24 days (≈3.5/day) with zero clearance** (§3.2).
   Last round held the death far tail heavy on exactly this assumption; it is now measured, so `F(34) = .958` for
   deaths is retained.
4. **The notification series is lumpy at the weekly scale even with zero daily revision**: 475 (w/e 20 Sep) → 383
   (w/e 27 Sep) → **≈455 projected** (cohort week), i.e. −19.4% then +18.8%. Combined with the absence of any new
   WHO weekly this round (WHO external situation report 19, data as of 20 September, is still the newest in the
   repo) and with the unverified-alert queue rebuilding from 3.3% to **10.8%** of a week's confirmations (§3.3),
   this justifies **widening** the `+1`/`+2` intervals that were narrowed last round.
5. **The three repo defects flagged last round have all been repaired in the series, which is itself delay
   evidence.** The isolation column for 23–25 September now carries **893 / 848 / 828** (the narrative stocks)
   instead of the laboratory sample counts 453/446/474; 26 September now carries **773**; 2026-09-16 has its
   deaths value **3605** back; and the recovered column is filled for 20 and 23–26 September (§2e). The processed
   repo backfills *auxiliary* columns on roughly a one-week lag — direct in-repo evidence of a one-week-dominant
   backfill shape in the data pipeline, even though confirmed cases and deaths themselves were **not** revised.

Net effect on the headline: **cases 0.917 → 0.920**, **deaths 0.741 → 0.750**.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / deaths / recovered / isolation, rows to **2026-10-02** (rows 123–135 = 20 Sep → 2 Oct). Cohort rows 2026-09-27 … 2026-10-02 used throughout §2–§3; rows 2026-09-20 … 2026-09-26 re-read to check for revisions against last round |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series (`INRB-UMIE/BDBV2026-Data`) `latest_date = 2026-10-02`, `latest_value` **8442** / **4080** / **2213** / isolation **846**, `downloaded_this_run: **true**`, `used_local_cache: **false**` (last round both were the reverse — the series is freshly pulled, not cached); `insp_fallback` keyed to **2026-10-01** with an **empty `values` block**, `post_url` `https://insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`, `pdf_url` `…/SitRep_MVEBDB_141_02_10_2026.pdf`, `report_number 141`, `downloaded_report: false`; `insp_parser_preferred_overrides` still fix 2026-08-08 and 2026-08-25 |
| `data/processed/outdated_INSP_reports.csv` | **now five rows — a new one dated `2026-10-05T00:19:47Z`: `2026-10-01_INSP_report.pdf` (report 140, post `…sitrep-n140-mve-bdbv-01-10-2026/`) superseded by `2026-10-01_n141_INSP_report.pdf`.** Second supersession of a *recent* report in two rounds (the 22 September N°131 case was the first) |
| `data/spread-summaries/spread_summary.json` | DRC country record (`location_level: country`, line 946; narrative line 953): `last_confirmed_case_date "2026-10-02"`, day-by-day narrative for SitReps **N°136 → N°141** (27 Sep → 2 Oct), and **WHO external situation report 19, data as of 20 September 2026 — still the newest WHO weekly in the repo**. Ituri province record line 1899 (narrative 1906), North Kivu line 5840, health-zone records Mongbwalu 2612/2619, Rwampara 3347, Bunia 4095, Butembo 6428, Katwa 7066, Goma 7249, Nizi 8275. Uganda country record line 4351 |
| `data/context-summaries/context_summary.json` | line 622 (health-worker infections, 258 → 270 continental, indicator not reported on 2 Oct), 1715 (treatment/transit capacity 30 Sep – 2 Oct), 4522 (revisions / harmonisation / WHO's standing reporting-delay cautions / onset-curve completeness), 5521 (**contact follow-up 27 Sep – 2 Oct with denominators and the 95.0% required threshold**), 6320 (point-of-entry completeness and screening 27 Sep – 2 Oct), 8335 (**laboratory positivity**), 8744 (transport constraints, 2 Oct), 9414 (IPC kit supply, 2 Oct), 10012 (transfer refusals, 2 Oct), 13281 (**patients in isolation by province, 27 Sep – 2 Oct**), 13865 (**Ituri post-mortem swab failures and refusals 30 Sep – 2 Oct**), 15118 (provincial safe-burial divergence 2 Oct), 16459 (point-of-entry traffic and inter-provincial movement), 16776 (Ituri case-management), 17105 (**IPC and safe-burial activities suspended at Nizi for insecurity, 28 Sep**), 17763 (North Kivu ring opening / decontamination 1–2 Oct), 18142 (**death-based ascertainment, 2 Oct**), 18781 (North Kivu CFR 59.1%), 19911 (Ituri community-engagement completeness 30 Sep – 2 Oct), 21259 (**INSP key messages 29 Sep – 1 Oct: 100% of validated suspects investigated within 24 hours; national positivity 16.2%**), 22405 + 24223 (**onset→death median 8 days**) |
| `data/npi-summaries/npi_summary.json` | line 823 (**alert cascade 27 Sep – 2 Oct: alerts / verified / validated / investigated / transferred**), 1835 (**contact follow-up 28 Sep – 2 Oct with denominators**), 2693 (**Ituri burial alerts / burials / swabs 27 Sep – 2 Oct**), 3501 (**national laboratory enumeration 27 Sep – 2 Oct with per-province samples and positives**), 4597 (treatment-centre and ambulance gaps), 5720 (**patients in isolation with provincial split, 28 Sep – 2 Oct**), 6513, 7391 (points of entry), 8615 + 13243 + 17763 (ring opening / decontamination), 10021 + 15346 (community alerts, Ituri and North Kivu), 13846 (**North Kivu burial pillar 27 Sep – 2 Oct**), 14773 (IPC scorecards), 18300 (Tshopo morgue swabs) |
| `data/pharma-summaries/pharma_summary.json` | line 2245 (**Africa CDC national patients-in-isolation, data days 27 Sep, 29 Sep, 1 Oct, 2 Oct — 817 / 851 / 869 / 846, matching the CSV exactly**), used only to validate the isolation column |

**No new WHO weekly.** A grep of `data/` for `external situation report [0-9]+` returns a maximum of **19** (data as
of 20 September 2026), and nothing matches "data as of 27 September 2026" or later. So the cohort week (40) *and*
the previous week (39) have no WHO weekly coverage, and the external reconciliation that narrowed last round's
intervals is absent this round. **INSP is authoritative throughout; there is nothing for it to disagree with.**

---

## 2. Frame

**a) Calendar — and one correction to the contract.** Day-of-year arithmetic: 2026-01-01 is a **Thursday**
(2025-01-01 was a Wednesday; 2025 had 365 days). 2026-10-06 is day 273 + 6 = **279**; (279 − 1) mod 7 = 278 mod 7
= 5; Thursday + 5 = **Tuesday**. The pipeline contract's parenthetical "(a Monday)" is therefore a mislabel; the
contract's own list of horizon Sundays (11, 18, 25 Oct, 1 Nov) is consistent with my calendar and is what I use.
2026-10-04 is day 277; (277 − 1) mod 7 = 276 mod 7 = 3; Thursday + 3 = **Sunday** ✓. 2026-10-02 is day 275;
274 mod 7 = 1; Thursday + 1 = **Friday** ✓. Hence `current_week_ending` = the latest Sunday on or before
`forecast_date` = **2026-10-04**, and ISO week 40 (Mon **2026-09-28** → Sun **2026-10-04**) is the cohort. This is
also consistent with last round, which established 2026-09-27 as a Sunday.

**b) Anchor — two days short this round.** The processed CSV ends at **2026-10-02** (and the GitHub series'
`latest_date` is the same), and the DRC record's `last_confirmed_case_date` is `"2026-10-02"`. SitReps for 3 and
4 October (N°142, N°143) are not in the repo. So `anchor_date = 2026-10-02 = current_week_ending − 2 d`: **five of
the seven cohort days have had a reporting opportunity in the repo**. `anchor` = **8,442 cumulative confirmed
cases** and **4,080 cumulative confirmed deaths**. Effective publication gap anchor → `forecast_date` =
**4 days** (3 days in the last four rounds). This is the single biggest frame change and it is handled in §4.1.

**c) Reconstructed daily series for the cohort week** (SitReps N°136–N°141 via `spread_summary.json` line 953,
every value cross-checked against the CSV):

| date | SitRep | cum cases | new cases (provinces) | cum deaths | new deaths | community + intra-CTE |
|---|---|---|---|---|---|---|
| Sun 27 Sep | N°136 | 8 116 ✓CSV | 49 (Ituri 27, NK 18, HU 4) | 3 924 ✓CSV | 23 | 18 + 5 |
| Mon 28 Sep | N°137 | 8 171 ✓CSV | **55** (Ituri 36, NK 12, HU 5, Tshopo 2) | 3 954 ✓CSV | **30** | 17 + 13 |
| Tue 29 Sep | N°138 | 8 224 ✓CSV | **53** (Ituri 32, NK 17, HU 4) | 3 982 ✓CSV | **28** | 22 + 6 |
| Wed 30 Sep | N°139 | 8 300 ✓CSV | **76** (Ituri 43, NK 31, HU 2) | 4 018 ✓CSV | **36** | 28 + 8 |
| Thu 1 Oct | N°140 | 8 376 ✓CSV | **76** (Ituri 49, NK 23, HU 3, Tshopo 1) | 4 042 ✓CSV | **24** | 19 + 5 |
| **Fri 2 Oct** | **N°141** | **8 442** ✓CSV | **66** (NK 33, Ituri 28, HU 3, Tshopo 2) | **4 080** ✓CSV | **38** | **22 + 16** |
| Sat 3 Oct | *(not held)* | — | — | — | — | — |
| Sun 4 Oct | *(not held)* | — | — | — | — | — |

Province sums per day: 36+12+5+2 = 55 ✓; 32+17+4 = 53 ✓; 43+31+2 = 76 ✓; 49+23+3+1 = 76 ✓; 33+28+3+2 = 66 ✓.
Death splits per day: 17+13 = 30 ✓; 22+6 = 28 ✓; 28+8 = 36 ✓; 19+5 = 24 ✓; 22+16 = 38 ✓.

Five-day cohort totals: cases 8 442 − 8 116 = **326** (= 55+53+76+76+66 ✓); deaths 4 080 − 3 924 = **156**
(= 30+28+36+24+38 ✓).

Provincial cross-check over 28 Sep – 2 Oct, using the province records:
**Ituri** 6 182 → 6 370 = **+188** cases (36+32+43+49+28 = 188 ✓) and 2 848 → 2 933 = **+85** deaths;
**North Kivu** 1 541 → 1 657 = **+116** cases (12+17+31+23+33 = 116 ✓) and 914 → 979 = **+65** deaths;
**others** 326 − 188 − 116 = **22** cases (Haut-Uélé 5+4+2+3+3 = 17, Tshopo 2+0+0+1+2 = 5 ✓) and
156 − 85 − 65 = **6** deaths.
Ituri holds 28 of its 36 health zones (77.8%) and North Kivu 17 of 34 (50.0%); nationally **64 of 167 health
zones (38.3%) in seven provinces and 246 of 3 104 health areas (7.9%)**, **Alimbongo (North Kivu) newly affected
on 2 October with 4 confirmed cases including 2 deaths** — the second consecutive week with a new health zone
(Dungu last week). Ituri now holds 75.7% of cumulative confirmed cases (76.9% on WHO 19's data); North Kivu's CFR
is **59.1%**, against **48.3%** nationally (4 080 / 8 442 = 48.33%) and 46.0% in Ituri.

**d) Country scope — DRC only, as specified.** Uganda's record (`spread_summary.json` line 4351) is unchanged
(`status "ended"`, `last_confirmed_case_date "2026-06-21"`); France and Germany remain imported / medevac-only.
None enters this CSV; cross-border risk is the spillover forecast's business.

**e) Repo-series integrity — last round's three defects are repaired; two new items.**

| CSV date | CSV cases / deaths / recovered / isolation | last round | status now |
|---|---|---|---|
| 2026-09-16 | 7475 / **3605** / 1798 / 905 | deaths blank | **repaired** ✓ |
| 2026-09-20 | 7733 / 3732 / **1902** / **821** | recovered and isolation blank | **filled** ✓ |
| 2026-09-23 | 7890 / 3799 / **1966** / **893** | isolation **453** (= that day's laboratory sample count) | **repaired** — 893 is the narrative stock ✓ |
| 2026-09-24 | 7946 / 3833 / **2001** / **848** | isolation **446** (sample count) | **repaired** ✓ |
| 2026-09-25 | 7989 / 3852 / **2033** / **828** | isolation **474** (sample count) | **repaired** ✓ |
| 2026-09-26 | 8067 / 3901 / **2070** / **773** | recovered and isolation blank; narrative estimate ≈790 | **filled**; the prior estimate was 2.2% high ✓ |
| 2026-09-27 … 2026-10-02 | 8116…8442 / 3924…4080 | n/a | clean, all six match the narrative ✓ |

**Cases and deaths for 20–26 September are byte-identical to last round** (7733, 7773, 7820, 7890, 7946, 7989,
8067 and 3732, 3759, 3779, 3799, 3833, 3852, 3901). So **no retrospective revision of the headline series**; what
was revised is the auxiliary columns, on a ≈7–10-day lag. Two new items: (i) `outdated_INSP_reports.csv` records
**SitRep N°140 (1 October) superseded on 5 October by a republished N°141**; (ii) the metadata's `insp_fallback`
labels N°141 as the **2026-10-01** report with an **empty `values` block**, while the narrative assigns N°141 to
the reporting day of **2 October** — and the CSV's 2026-10-02 row (8 442 / 4 080) agrees with the narrative. I
treat the metadata date label as an artefact and the narrative/CSV pairing as correct; this is carried as
uncertainty 9. Legacy defects unchanged (2026-08-05 corrupt, suspect columns ending 2026-08-04 / 2026-07-11, the
mislabelled `national_suspected_cases_in_isolation` column name).

**f) Horizons.** `+1` **2026-10-11**, `+2` **2026-10-18**, `+3` **2026-10-25**, `+4` **2026-11-01**
(= `current_week_ending` + 7 / 14 / 21 / 28 d; 4 Oct + 7 = 11 Oct ✓, +14 = 18 Oct ✓, +21 = 25 Oct ✓,
+28 = 32 − 31 = 1 Nov ✓; all Sundays, and identical to the contract's list).

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments (cumulative differences at Sunday week-ends)

| week ending | cases cum | Δ cases | deaths cum | Δ deaths |
|---|---|---|---|---|
| 2026-07-26 | 3 262 | **839** (272 retrospective) | 1 437 | **470** (174 retrospective) |
| 2026-08-23 | 5 584 | 563 | 2 680 | 302 |
| 2026-08-30 | 6 100 | 516 | 2 950 | 270 |
| 2026-09-06 | 6 686 | 586 | 3 226 | 276 |
| 2026-09-13 | 7 258 | 572 | 3 510 | 284 |
| 2026-09-20 | 7 733 | 475 | 3 732 | 222 |
| 2026-09-27 | 8 116 | **383** (realised) | 3 924 | **192** (realised) |
| **2026-10-04 (cohort)** | 8 442 @ 2 Oct | **326 in 5 observed days ⇒ ≈ 455 projected** | 4 080 @ 2 Oct | **156 in 5 observed days ⇒ ≈ 225 projected** |

**Scoring last round's Sunday projection.** It projected ≈ 380 cases and ≈ 198 deaths for w/e 27 September from
334 cases and 169 deaths in six days; the realised week was **383 / 192**, errors of **−0.8%** and **+3.1%**
(previous rounds: −2.7%/−6.5%, +2.8%/+3.5%, −1.1%/−0.5%). The measured Sunday 27 September was **49 cases and
23 deaths**.

Projection of the two unobserved days, 3 and 4 October. Measured Saturday and Sunday factors (day value ÷ that
week's mean day):

    Saturdays : 29 Aug 96/(516/7=73.714)=1.3023 ; 5 Sep 82/(586/7=83.714)=0.9796 ;
                12 Sep 87/(572/7=81.714)=1.0647 ; 19 Sep 58/(475/7=67.857)=0.8547 ;
                26 Sep 78/(383/7=54.714)=1.4256                 mean = 5.6269/5 = 1.1254 (cases)
                deaths 49/38.571=1.2704 ; 41/39.429=1.0399 ; 38/40.571=0.9366 ; 23/31.714=0.7252 ;
                       49/27.429=1.7864                          mean = 5.7585/5 = 1.1517
    Sundays   : 23 Aug 0.870 ; 30 Aug 0.800 ; 6 Sep 0.980 ; 13 Sep 0.710 ; 20 Sep 0.899 ;
                27 Sep 49/54.714 = 0.8956                        mean = 5.1546/6 = 0.8591 (cases)
                deaths 0.881 ; 1.011 ; 1.293 ; 0.863 ; 1.041 ; 23/27.429 = 0.8386
                                                                 mean = 5.9276/6 = 0.9879

    cases  : T = 326 + (1.1254 + 0.8591)·T/7 = 326 + 0.28350·T ⇒ T = 326/0.71650 = **455.0**
    deaths : T = 156 + (1.1517 + 0.9879)·T/7 = 156 + 0.30566·T ⇒ T = 156/0.69434 = **224.7 ⇒ 225**

Central values carried forward: **≈ 455 cases, ≈ 225 deaths** (ranges ≈ 435–475 and ≈ 212–238). Note the Sat+Sun
factors average (1.1254 + 0.8591)/2 = 0.992, so this is within rounding of simply scaling 326 × 7/5 = 456.

Daily rates and ratios:

    w/e 27 Sep : 383 / 7 = 54.71 cases/day ; 192 / 7 = 27.43 deaths/day
    cohort     : 326 / 5 = 65.20 cases/day ; 156 / 5 = 31.20 deaths/day
    week-on-week (projected/realised) : 455 / 383 = 1.1880 (cases) ; 225 / 192 = 1.1719 (deaths)
    like-for-like Mon–Fri windows     : 326 / 256 = 1.2734 (cases) ; 156 / 120 = 1.3000 (deaths)
        (week 39 Mon–Fri: 40+47+70+56+43 = 256 cases ; 27+20+20+34+19 = 120 deaths)

**Notified cases are up 18.8–27.3% and notified deaths 17.2–30.0% week on week — a complete reversal of the
19–20% fall reported last round.** The 21-day comparison, computed by hand from INSP cumulative values, still
points the other way:

    cases  : 21 d to 27 Sep = 8 116 − 6 686 = 1 430 ; previous 21 d = 6 686 − 5 021 = 1 665
             ⇒ 1 430/1 665 = 0.8589 (−14.1%) ⇒ weekly equivalent 0.8589^(1/3) = 0.9505
    deaths : 3 924 − 3 226 = 698 ; 3 226 − 2 378 = 848 ⇒ 0.8231 (−16.9%) ⇒ weekly 0.8231^(1/3) = 0.9373

The two readings bracket the growth rate very widely (0.95 vs 1.19) and are carried as such in §4.1 (uniform
occurrence weights, importing no growth assumption) and §5. **That 475 → 383 → ≈455 oscillation, with zero daily
retrospective revision, is itself reporting-dynamics evidence: notification is lumpy at the weekly scale even
when no figure is ever restated. It is the main reason the intervals widen this round.**

### 3.2 Measured retrospective (backfill) magnitudes — zero again on the headline series; the Ituri allocation block measured for the first time in 24 days

Cases, day by day (stated new vs cumulative difference):

    27 Sep  8116 − 8067 = 49 ; stated 49 ⇒ 0
    28 Sep  8171 − 8116 = 55 ; stated 55 ⇒ 0
    29 Sep  8224 − 8171 = 53 ; stated 53 ⇒ 0
    30 Sep  8300 − 8224 = 76 ; stated 76 ⇒ 0
     1 Oct  8376 − 8300 = 76 ; stated 76 ⇒ 0
     2 Oct  8442 − 8376 = 66 ; stated 66 ⇒ 0
    -------------------------------------------------------
    Σ stated (28 Sep – 2 Oct) 326 = Σ cumulative 326 ; net retrospective 0 (0.00%)

Deaths, day by day (stated = community post-mortem + treatment-centre):

    27 Sep  3924 − 3901 = 23 ; stated 23 (18 +  5) ⇒ 0
    28 Sep  3954 − 3924 = 30 ; stated 30 (17 + 13) ⇒ 0
    29 Sep  3982 − 3954 = 28 ; stated 28 (22 +  6) ⇒ 0
    30 Sep  4018 − 3982 = 36 ; stated 36 (28 +  8) ⇒ 0
     1 Oct  4042 − 4018 = 24 ; stated 24 (19 +  5) ⇒ 0
     2 Oct  4080 − 4042 = 38 ; stated 38 (22 + 16) ⇒ 0
    -------------------------------------------------------
    Σ stated (28 Sep – 2 Oct) 156 = Σ cumulative 156 ; net retrospective 0 (0.00%)

**Series of case-side retrospective magnitudes:** w/e 26 Jul 272/839 = **32.4%** → −4 → 0 → +1 → +2 → 0 → 0 → 0 →
0 → 0 → 0 → **0**. **Twelve consecutive weeks with no case-side dump.** Death side: +15 (week 32) → +3 (w33) →
0 (w34–w40). Confirming this, the 20–26 September cumulative values are byte-identical to last round (§2e).

**The Ituri death-allocation block: measured at 493, up 85 from 408, with zero clearance.** The series
(`context_summary.json` line 4522, then `spread_summary.json` line 1906) now reads

    22 Aug 233 → 25 Aug 280 → 29 Aug 314 → 31 Aug 339 → 3 Sep 354 → 4 Sep 361 → 5 Sep 366
         → 7 Sep 387 → 8 Sep 408 → [24 days with no enumeration] → 2 Oct **493**

    growth 493 − 408 = 85 over 24 days = 3.54/day, against a cohort-week Ituri death rate of 85/5 = 17.0/day
    ⇒ roughly one Ituri death in five is still entering the national count without a health-zone attribution

These deaths **are already in the national cumulative** — what is pending is their *health-zone* attribution — so
they do not inflate horizon-0 truncation of the national death count. They are the structural reason the death
CDF keeps a heavier far tail than the case CDF (§4.4), and last round's judgement (hold the tail heavy because the
block is probably still growing while dark) is now vindicated rather than overturned.

*Caveat, unchanged and central:* these identities prove only that the **notification-date** series is stable. They
say nothing about the **occurrence-date** cohort. INSP files each confirmation on the day it arrives and never
revises; cases with onset in 28 September – 4 October that are not yet confirmed will simply appear in *later*
weeks' notification counts. That is precisely the recoverable delay estimated here, and it is why
`unreported_this_week` is large while measured retrospective revision is zero.

### 3.3 Confounders: the laboratory contracted while positivity rose; the alert queue rebuilt then drained in a day; contact follow-up flat and far below requirement

*Laboratory throughput and positivity — six enumerated national days* (`npi_summary.json` line 3501;
`context_summary.json` line 8335):

| day | Ituri | North Kivu | Haut-Uélé | Tshopo | Bas-Uélé | national samples | national positives |
|---|---|---|---|---|---|---|---|
| 27 Sep | 137 / 27 (19.7%) | 109 / 18 (16.5%) | 21 / 4 (19.0%) | 1 / 0 | 2 / 0 | **270** | **49** |
| 28 Sep | 200 / 36 (18.0%) | 140 / 12 (8.6%) | 20 / 5 (20.0%) | 10 / 2 (25.0%) | 10 / 0 | **380** | **55** |
| 29 Sep | 175 / 32 (18.3%) | 124 / 17 (13.7%) | 21 / 4 (19.0%) | 6 / 0 | 2 / 0 | **328** | **53** |
| 30 Sep | 209 / 43 (20.6%) | 230 / 31 (13.5%) | 18 / 2 (11.1%) | 10 / 0 | 7 / 0 | **474** | **76** |
| 1 Oct | 291 / 49 (16.8%) | 142 / 23 (16.2%) | 8 / 3 (37.5%) | 11 / 1 (9.1%) | 18* | **452** | **76** |
| 2 Oct | 171 / 28 (16.4%) | 116 / 33 (28.4%) | 20 / 3 (15.0%) | 9 / 2 (22.2%) | 7* | **323** | **66** |

\* the Bas-Uélé entries for 1–2 October are stated as samples with no positives.

    cohort week (28 Sep – 2 Oct, five days)
    Σ samples   = 380 + 328 + 474 + 452 + 323 = 1 957   ⇒ mean volume 391.40 / day
    Σ positives =  55 +  53 +  76 +  76 +  66 =   326
    positivity  = 326 / 1 957 = 16.658%  →  16.66%

    comparator A : week 39, six days (21–26 Sep) — 2 507 samples, 334 positives
                   ⇒ 417.83 / day at 13.323%
    comparator B : matched five-day window (22–26 Sep) — 2 123 samples, 294 positives
                   ⇒ 424.60 / day at 13.849%

    ⇒ volume      417.83 → 391.40 = **−6.3%**   (matched five-day: 424.60 → 391.40 = **−7.8%**)
       positivity  13.32% → 16.66% = **+3.34 points**  (matched: +2.81 points)
       positives/day 55.7 → 65.2  = +17.1%

**This reverses last round's decisive confounder.** Falling sample volume at *rising* yield is the signature of
*narrowing* ascertainment — the marginal test is being spent on a higher-prior suspect, which means the week's
~19–27% rise in confirmations partly reflects concentration of testing on the likeliest cases rather than broader
case-finding alone. It is the arithmetic that cuts `π_cases` from 0.74 to 0.73 (§4.1). Over the last four rounds
this indicator has read contraction → expansion → contraction (0.74 → 0.72 → 0.74 → 0.73), so I move it by one
point, not two.

**The laboratory-to-report step still adds no delay, but the laboratory is binding again.** The day's national
positives equal the day's national confirmations on **all five cohort days**: 55, 53, 76, 76, 66 against stated
new cases 55, 53, 76, 76, 66. However:

    mean validated suspects / day (inflow)        = 419.60   (§ below)
    mean samples analysed / day (service rate)    = 391.40
    ⇒ shortfall 28.2 / day ⇒ ≈ 141 over the five cohort days
    samples per validated suspect : week 39 417.83/356.17 = 1.173 → cohort 391.40/419.60 = **0.933**

Last round throughput *exceeded* validated-suspect arrivals; this round it falls short. Against WHO 19's standing
network figure of **26 active laboratories with a combined capacity of more than 4 700 samples per day**
(nominal utilisation 391.4/4 700 = **8.3%**), the binding constraint is still clearly **upstream of the bench** —
specimen collection, transport and validation — but the gap between validation and testing is new and is the
strongest single argument this round against a very fast `+1` bar.

*Alert cascade: one bad day, repaired within 24 hours* (`npi_summary.json` line 823):

| day | alerts | verified | % | validated | investigated | transferred |
|---|---|---|---|---|---|---|
| 27 Sep | 1 812 | 1 779 | 98.2 | 283 | 283 (100%) | 115 |
| 28 Sep | 2 621 | 2 539 | 96.9 | 420 | 416 (99.0%) | 241 |
| 29 Sep | 1 971 | 1 971 | **100.0** | 334 | 334 (100%) | 218 |
| 30 Sep | 2 688 | 1 556 | **57.9** | 425 | 407 (95.8%) | 213 |
| 1 Oct | 2 402 | 2 393 | 99.6 | **514** | 514 (100%) | 255 |
| 2 Oct | 2 493 | 2 492 | 99.9 | 405 | 405 (100%) | 207 |

    Σ alerts (cohort, five days) 12 175 ; Σ verified 10 951 ⇒ mean verification = 10 951/12 175 = **89.95%**
        (week 39 six days 96.17% ; week 38 full week, WHO 19: 84.79%)
    unverified stock = 12 175 − 10 951 = **1 224**, of which **1 132 (92.5%) fell on 30 September alone**
    alert volume : 13 018/6 = 2 169.7 → 12 175/5 = 2 435.0 per day ⇒ **+12.2%**
    Σ validated 2 098 ⇒ **419.60 / day** (week 39: 356.17) ⇒ **+17.8%**
    Σ investigated 2 076 ⇒ **98.95%** investigated ; INSP's key message of 29 September records
        **100% of validated suspected cases investigated within 24 hours** (`context_summary.json` line 21259)

**Sizing the queue against the week's incidence** — this is what pins the `+1` bar:

    pending verification over the week             = 1 224 alerts
    validated-suspect rate among alerts            = 2 098 / 12 175 = 17.23%
    ⇒ suspects implicitly pending                  ≈ 1 224 × 0.1723 = 210.9  ≈ 211 / 419.6 = 0.50 days of inflow
    positivity among tested suspects               ≈ 16.66% (§ above)
    ⇒ confirmations implicitly pending             ≈ 210.9 × 0.1666 = 35.1 ≈ **35**
                                                   = 35 / 326 = **10.8% of the week's confirmations**
                                                   (week 39: 3.3% ; week 38: 19.3% ; week 37: 13.0%)

i.e. **the unverified-alert queue at the anchor is worth about a tenth of a week's confirmations**, three times
last round's. But the *shape* of the evidence is strongly in favour of fast drainage: the 30 September collapse
(57.9%) was followed on 1 October by 99.6% verification **and the week's highest validated-suspect count (514,
22.5% above the cohort mean)** — a directly observed, one-day catch-up of a 1 132-alert backlog. That is why the
`+1` bar's **median** is essentially held while its **interval** is widened.

*Contact follow-up: flat, and far below the stated requirement* (`npi_summary.json` line 1835;
`context_summary.json` line 5521):

| day | seen / to follow | rate | weakest province |
|---|---|---|---|
| 27 Sep | — | 75.9% | Tshopo 78.0% |
| 28 Sep | 24 717 / 30 159 | 82.0% | Haut-Uélé 78.1% |
| 29 Sep | 24 206 / 30 751 | 78.7% | North Kivu 71.4% |
| 30 Sep | 26 089 / 32 363 | 80.6% | Haut-Uélé 77.6% |
| 1 Oct | 25 277 / 31 092 | 81.3% | North Kivu 78.5% |
| 2 Oct | 23 876 / 32 654 | **73.1%** | — |

    mean rate = (82.0+78.7+80.6+81.3+73.1)/5 = 395.7/5 = **79.14%**   (week 39: 79.65% ; week 38: 86.53%)
    mean base = (30 159+30 751+32 363+31 092+32 654)/5 = 157 019/5 = 31 403.8   (week 39: 31 215.5, +0.6%)

INSP now states the **required threshold as 95.0%** on every day of the cohort week; no day comes close, and two
of five fall below 80%. This is the strongest single argument against raising `π_cases`.

*Post-mortem ascertainment: Ituri down, North Kivu near-complete* (`npi_summary.json` lines 2693 and 13846;
`context_summary.json` lines 13865, 15118):

| day | Ituri alerts | Ituri burials | Ituri swabbed | North Kivu |
|---|---|---|---|---|
| 27 Sep | 87 | 60 | 59 (19 unswabbed) | 39 burials |
| 28 Sep | 82 (incl. 8 carried over) | 58 (70.7%) | 58 (19 unswabbed) | 38 burials of 56 alerts |
| 29 Sep | 82 (incl. 5 carried over) | 60 (73.2%) | 55 (15 unswabbed) | 45 of 47 alerts swabbed (95.7%), 61 burials |
| 30 Sep | 76 (incl. 5 carried over) | 54 (71.1%) | 55 | 43 of 45 alerts swabbed (95.6%), 33 burials |
| 1 Oct | 92 (incl. 4 carried over) | 57 (62.0%) | 63 (**27 unswabbed**) | *(not published)* |
| 2 Oct | 69 (incl. 8 carried over) | 49 (71.0%) | 38 (10 unswabbed) | **51 of 51 alerts swabbed (100%)** |

    Ituri swab coverage (five cohort days) = (58+55+55+63+38)/(82+82+76+92+69) = 269 / 401 = **67.08%**
        (week 39: 70.41% ; week 38: 68.77%)   ⇒ **−3.33 points**
    North Kivu swab coverage (three published days with alert denominators)
        = (45+43+51)/(47+45+51) = 139 / 143 = **97.20%**   (week 39: 98.04%)

    death-weighted national post-mortem coverage, using the cohort week's death shares (§2c)
        Ituri 85/156 = 0.5449 ; North Kivu 65/156 = 0.4167 ; others 6/156 = 0.0385
        = 0.5449 × 0.6708 + 0.4167 × 0.9720 + 0.0385 × 0.60
        = 0.36552 + 0.40503 + 0.02310 = **0.79365  →  0.794**   (week 39: 0.768 ; week 38: 0.762)

**The rise is a composition effect, and a real one:** Ituri's own coverage fell, but the cohort's deaths shifted
sharply towards North Kivu (26.0% → 41.7% of the week's deaths), where post-mortem swabbing is near-complete. It
is the *national death cohort* that this forecast's `π_deaths` describes, so the composition effect counts.

*Other reporting gaps in the cohort week*: **IPC and safe-burial activities were suspended at Nizi (Ituri) for
insecurity on 28 September** (`context_summary.json` line 17105); ring opening in Ituri was defeated on 2 October
by a **strike of the teams at Bunia** and lack of teams at Komanda, Mangala and Mandima (`npi_summary.json`
line 13243); no household, health establishment or school in Ituri received an IPC kit on 30 September, 1 October
or 2 October, and no decontaminated North Kivu household received a kit on either 1 or 2 October (lines 2324,
9414); North Kivu household decontamination ran 41.7% (1 Oct) and 23.3% (2 Oct) with ring opening at 60.0%
(line 17763); Ituri's community-engagement pillar reported from only **8–9 of its 28 affected health zones
(28.6–32.1%)** on 30 September – 2 October (line 19911), and North Kivu's community actors notified 256–466 of
650 expected alerts (39.4–71.7%); point-of-entry reporting completeness nationally was **93.9% (93 of 99)** on
2 October with **North Kivu at 81.0%**, while Haut-Uélé, Bas-Uélé, South Kivu and Sud-Ubangi again transmitted no
point-of-entry report (line 6320/16459); a validated live suspect **refused transfer** at the Mankoko 2 point of
control on 2 October, so only 6 of Ituri's 7 validated point-of-entry alerts were transferred (85.7%)
(line 10012); transport for the IPC and burial teams of Kilo, Nia-Nia, Mandima, Damas and Fataki remained
insufficient (line 8744); and the health-worker-infection indicator **was not reported at all on 2 October** after
stepping 258 → 270 continental in two reporting days (line 622). On the other side, **all strategic points of
entry and control in Ituri, North Kivu and Tshopo were 100% functional on 1 and 2 October with 97.0–97.9% of
268 000–275 000 daily travellers screened** — a marked improvement on week 39's 44.4% completeness day and
46%/32% screening refusals.

### 3.4 Laboratory / isolation leg by Little's law

Total patients in isolation, from the CSV (clean this round, §2e) and cross-checked against Africa CDC's national
figures in `pharma_summary.json` line 2245 and the provincial splits in `npi_summary.json` line 5720 /
`context_summary.json` line 13281:

| day | national (CSV) | Africa CDC | provincial split |
|---|---|---|---|
| 27 Sep | 817 | **817** ✓ | Ituri 368, NK 345, HU 68, Tshopo 13, Bas-Uélé 9 ⇒ 803 (+14 unallocated) |
| 28 Sep | 759 | — | Ituri 381, NK 366, Tshopo 9 ⇒ 756 |
| 29 Sep | 851 | **851** ✓ | Ituri 392, NK 365, Tshopo 13 ⇒ 770 (+81 HU/Bas-Uélé) |
| 30 Sep | 842 | — | Ituri 398, NK 360, HU 69, Tshopo 4, Bas-Uélé 11 ⇒ 842 ✓ |
| 1 Oct | 869 | **869** ✓ | Ituri 394, NK 383 ⇒ 777 (+92) |
| 2 Oct | 846 | **846** ✓ | Ituri 378, NK 364 ⇒ 742 (+104) |

Suspect-only stock, using the suspect shares carried since mid-August (Ituri **0.60**, North Kivu **0.82**,
Tshopo 0.60) and **0.35–0.40** for the Haut-Uélé/Bas-Uélé residual:

    28 Sep : 381×.60=228.6 + 366×.82=300.1 + 9×.60=5.4  + 3×.35=1.1   = 535.2
    29 Sep : 392×.60=235.2 + 365×.82=299.3 + 13×.60=7.8 + 81×.35=28.4 = 570.7
    30 Sep : 398×.60=238.8 + 360×.82=295.2 + 4×.60=2.4  + 80×.35=28.0 = 564.4
     1 Oct : 394×.60=236.4 + 383×.82=314.1              + 92×.40=36.8 = 587.3
     2 Oct : 378×.60=226.8 + 364×.82=298.5              + 104×.40=41.6 = 566.9

    mean suspect stock over the five cohort days = 2 824.5 / 5 = 564.90
    mean validated-suspect inflow (§3.3)                        = 419.60
    mean samples analysed (service rate, §3.3)                  = 391.40

    residence, arrival convention (prior rounds') : 564.90 / 419.60 = **1.346 d**
    residence, throughput convention              : 564.90 / 391.40 = **1.443 d**
    mean service rate (419.60+391.40)/2 = 405.50  : 564.90 / 405.50 = **1.393 d**
    ⇒ take **1.40 d**   (prior rounds 1.45 → 1.34 → 1.24 → 1.47 → 1.52 → 1.39 → 1.44 → 1.52 → 1.60 → **1.40**)

**The lab/isolation leg shortened by 0.20 d**, and for a clear reason: validated-suspect inflow rose 17.8%
(356.2 → 419.6/day) while the suspect stock fell 1.1% (571.4 → 564.9). I take the mid-convention 1.40 d rather
than the pure arrival convention (1.346 d) precisely because the laboratory is binding again this round
(throughput 391.4 < arrivals 419.6), so the arrival rate overstates the service rate. Honest range
**1.35–1.45 d**; this remains the input most likely to be revised (uncertainty 6).

North Kivu's structural stress persisted: 383 hospitalised on 1 October of whom only 271 (70.8%) were in
standardised structures, and 364 on 2 October of whom 261 (71.7%) — i.e. **28–29% of the province's patients
cared for outside dedicated structures** — at 63.0% occupancy of the normed beds (`npi_summary.json` line 5720).
Ituri ran 37.2–39.2% occupancy throughout with 27–39 patients in a critical state.

### 3.5 Right-truncation flags, explicit

- **WHO's latest framing is three weeks stale.** WHO external situation report 19 (data as of 20 September)
  remains the newest in the repo: 7,733 cases / 3,732 deaths, 1,633 confirmed cases over 31 August – 20 September
  (**−5.0%** on the preceding 21 days), 63 affected health zones. Nothing in the repo covers weeks 39 or 40 from
  WHO. **The absence of an independent weekly is itself a reason to widen this round's intervals**: the three
  consecutive WHO/INSP reconciliations that justified last round's narrowing cannot be extended.
- **WHO's standing caution on this very quantity** (`context_summary.json` line 4522, carried since WHO 17):
  a modest national decline "should be interpreted cautiously given **reporting delays and retrospective data
  reconciliation**", and "where fatal infections are more consistently ascertained than non-fatal ones, a
  reduction in reported cases without a corresponding reduction in deaths … may reflect differences in case
  ascertainment, reporting delays or the lag between case detection and death rather than a true decline in
  transmission."
- INSP's standing footnote — the fluctuations of the epidemic curve "must be interpreted with caution because of
  **notification delays and the progressive consolidation of the data**", with the most recent week of the
  symptom-onset curve shaded as potentially incomplete (line 4522). WHO likewise shades the most recent
  epidemiological week of its curve as incomplete because of reporting delays.
- **Onset-date completeness of the curve, unchanged and still the newest reading:** **2 567 / 3 360 = 76.4%** at
  27 July and **3 066 of 3 874 = 79.1%** at 3 August (line 4522). Roughly **one confirmed case in five still never
  acquires an onset date**. The mortality pyramid stood at **864 of the confirmed deaths (58.1% of the 1 487 at
  27 July)** — the structural reason death *attribution* drags behind death *confirmation*.
- **Onset→death median 8 days** (WHO, `context_summary.json` lines 22405/24223, still the newest such figure in
  the repo): "a median interval of eight days from symptom onset to death, with almost half of deaths occurring
  within the first week of illness."
- **Death-based ascertainment is high and rising**: on 2 October **115 of the 405 nationally validated suspects
  (28.4%) were validated among the dead** and **22 of the day's 38 confirmed deaths (57.9%) were community deaths
  detected by post-mortem swab** (`context_summary.json` line 18142).

### 3.6 Composition of the cohort week and the onset→report gap

    deaths / cases in the five observed cohort days = 156 / 326 = 0.4785   (week 39 six days 0.5060)
    incremental CFR on full weeks : 52.3% (w/e 16 Aug) → 53.6% → 52.3% → 47.1% → 46.7% (w/e 20 Sep)
                                    → 50.1% (w/e 27 Sep, 192/383) → ≈49.5% (cohort, 225/455)
    cumulative CFR : 48.26% (20 Sep) → 48.36% (26 Sep) → 48.33% (2 Oct, 4 080/8 442) — flat

Community-death share of confirmed deaths, national, 28 September – 2 October (§2c):

    community : 17 + 22 + 28 + 19 + 22 = 108
    total     : 30 + 28 + 36 + 24 + 38 = 156
    share     : 108 / 156 = 0.6923  ⇒ take **0.692**   (prior rounds 0.603 → 0.683 → 0.68 → 0.62 → 0.621)

The share rose 7.1 points, and again *alongside* an improvement in death-weighted post-mortem coverage
(0.768 → 0.794), so it is more likely real than a coverage artefact.

    community deaths / day : week 39  105/6 = 17.5  →  cohort  108/5 = 21.6   (+23.4%)
    intra-CTE deaths / day : week 39   64/6 = 10.7  →  cohort   48/5 =  9.6   (−10.3%)

**Pathway mix as fractions of the week's CASES** (same stationary convention as prior rounds):

    post-mortem-confirmed (community deaths)         : 108 / 326 = 0.3313   (prior round 0.3144)
    confirmed alive, then died in a treatment centre :  48 / 326 = 0.1472   (prior round 0.1916)
    confirmed alive and surviving                    : 170 / 326 = 0.5215   (prior round 0.4940)
                                                       (0.3313 + 0.1472 + 0.5215 = 1.0000 ✓)

Legs, all traceable in-repo:

- **onset → death: median 8 days** (§3.5).
- **death → swab ≈ 1.13 d**, a *death-weighted provincial blend* (Ituri 85 deaths = 54.49%, North Kivu 65 =
  41.67%, others 6 = 3.85%). Calibration (in-repo, prior rounds): Ituri swab coverage 54.9% ⇒ 1.4 d; ~84% ⇒ 1.0 d,
  so slope = (1.0 − 1.4)/(0.84 − 0.549) = **−1.3746 d per unit coverage**.

      Ituri      , coverage 0.6708 : 1.4 − 1.3746×(0.6708 − 0.549) = 1.4 − 0.1674 = 1.233 d
      North Kivu , coverage 0.972  : 1.4 − 1.3746×(0.972 − 0.549)  = 1.4 − 0.5815 = 0.819 → floored at 0.90 d
                                     (outside the calibration range; a same-day-plus-transport floor)
      others     , coverage ≈0.60  : 1.4 − 1.3746×0.051 = 1.330 d
      blend : 0.5449×1.233 + 0.4167×0.90 + 0.0385×1.330 = 0.6719 + 0.3750 + 0.0512 = 1.098 d
      ⇒ take **1.13 d** (nudged up 0.03 for the North Kivu extrapolation, as in prior rounds)  [prior round 1.15]

- **swab → national report = 1.40 d** (§3.4).
- **contact-derived detection share ≈ 0.24**, **held unchanged** for a fifth round. For: validated-suspect
  investigation at 98.95% daily and 100% within 24 hours on 29 September; verification at 99.6–100% on four of
  six days and the 30 September collapse repaired in one day; validated-suspect inflow +17.8%; points of entry
  100% functional in the three main provinces with 97%+ screening of ~270 000 travellers a day; the day's
  laboratory positives equalling the day's national confirmations on all five days; zero retrospective revision
  for a twelfth week. Against: contact follow-up at 79.14% against a stated 95.0% requirement, 73.1% on 2 October
  and 71.4% in North Kivu on 29 September; sample volume −6.3% at rising positivity, with testing now behind
  validation; Ituri community-engagement completeness at 28.6–32.1% of its affected health zones; IPC/burial
  activity suspended at Nizi for insecurity and a team strike at Bunia; a new health zone (Alimbongo) entering
  with 4 cases **including 2 deaths already**, which is itself a late-detection marker; Africa CDC's standing
  cumulative linkage estimate of 15–20%. The two sides remain close enough that holding is the honest call.

Weighted mean occurrence(onset) → national-report for **cases** (the contact-derived and late-presenter legs each
embed the lab leg, so both shorten by the −0.20 d of §3.4: 4.33 → 4.13 and 8.705 → 8.505):

    0.3313 × 10.53 d  (community death: 8.0 onset→death + 1.13 to swab + 1.40 lab)     = 3.4886
  + 0.1472 ×  8.13 d  (late admission ≈ 6.73 d after onset, + 1.40 lab)                = 1.1967
  + 0.5215 ×  7.455 d (0.24 × 4.13 contact-derived + 0.76 × 8.505 late presenter)      = 3.8878
  = **8.57 days**       (prior round 8.76 d)

Decomposition of the −0.19 d: shorter lab leg (−0.20 d at weight ≈1 ⇒ −0.200); shorter death→swab leg
(−0.02 × 0.331 ⇒ −0.007); pathway reweighting (−0.0444 out of the 8.13 d CTE pathway into the 10.53 d post-mortem
pathway +0.0169 and the 7.455 d surviving pathway +0.0275 ⇒ −0.361 + 0.178 + 0.205 = +0.022). Sum ≈ −0.185; the
exact weighted sum above is 8.5731.

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~69% of them, and
near-simultaneous for the treatment-centre fraction:

    core mean = 0.692 × (1.13 swab + 1.40 lab + 1.0 provincial aggregation) + 0.308 × 1.80
              = 0.692 × 3.53 + 0.308 × 1.80 = 2.4428 + 0.5544 = **3.00 d**   (prior round 3.01 d)

That 3.00 d is the mean of the *modal, fast* pathway, not of the whole distribution. Applying the same offset used
in the last five rounds (median − core mean = +1.20 d) places the distribution's median at **≈ 4.20 d** (prior
round 4.21 d) — within 0.01 d of last round, the shorter laboratory leg being exactly offset by the higher
community-death share. The far tail stays heavy: the Ituri allocation block is now **measured** at 493, up 85 in
24 days with zero clearance (§3.2); 27 Ituri bodies went unswabbed on 1 October and 10 on 2 October; burial and
IPC work was suspended at Nizi for insecurity; the mortality pyramid stands at 58.1% against 79.1% for the onset
curve; and the historical record contains 174 retrospective deaths in w/e 26 July, +15 late on 8 August and nine
North Kivu deaths "attached retrospectively".

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths
that are *ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative
completeness of the cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

**Two publication conventions, re-weighted to 0.4 / 0.6 this round.** The anchor (Fri 2 Oct) falls **two** days
short of the cohort week-end (Sun 4 Oct), where every round since 2026-09-01 was one day short:

- **A — anchor-limited, weight 0.4** (what the repo actually holds): cut-offs **2, 9, 16, 23, 30 Oct**.
  Saturday 3 and Sunday 4 October have had *no* reporting opportunity in the repo, so `F(−1) = F(−2) = 0`.
- **B — week-end convention, weight 0.6** (the week's report deemed to close on Sunday 4 October, published on
  5 October as N°144): cut-offs **4, 11, 18, 25 Oct, 1 Nov**.

**Why the weights moved.** The specification defines horizon 0 as "reported by `current_week_ending`", which is
convention B exactly. Convention A exists only as a hedge for the possibility that the operative "week's report"
is the last one actually published before the deadline. INSP's daily publication cadence is unbroken — the series
has a report for every single day since mid-September, and the 2-day gap here is a **data-mounting lag**
(the metadata shows the GitHub pull succeeded with `latest_date 2026-10-02`), not a reporting failure. Keeping
0.6 A / 0.4 B with a two-day gap would therefore import a two-day truncation artefact that is a property of the
repo rather than of the surveillance system. The effect is quantified in §4.2/§4.3: the old weights would have
given **cases 0.931** and **deaths 0.779** instead of 0.920 and 0.750. Readers wanting strict round-on-round
comparability with the 2026-09-29 file should use those two numbers.

Days available (occurrence day → days to each cut-off):

| occurrence day | A: h=0 | A:+1 | A:+2 | A:+3 | A:+4 | | B: h=0 | B:+1 | B:+2 | B:+3 | B:+4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon 28 Sep | 4 | 11 | 18 | 25 | 32 | | 6 | 13 | 20 | 27 | 34 |
| Tue 29 Sep | 3 | 10 | 17 | 24 | 31 | | 5 | 12 | 19 | 26 | 33 |
| Wed 30 Sep | 2 | 9 | 16 | 23 | 30 | | 4 | 11 | 18 | 25 | 32 |
| Thu 1 Oct | 1 | 8 | 15 | 22 | 29 | | 3 | 10 | 17 | 24 | 31 |
| Fri 2 Oct | 0 | 7 | 14 | 21 | 28 | | 2 | 9 | 16 | 23 | 30 |
| Sat 3 Oct | −1 | 6 | 13 | 20 | 27 | | 1 | 8 | 15 | 22 | 29 |
| Sun 4 Oct | −2 | 5 | 12 | 19 | 26 | | 0 | 7 | 14 | 21 | 28 |

The `horizon_week_ending` recorded in the CSV is always `current_week_ending + 7k` (11, 18, 25 Oct, 1 Nov), i.e.
the convention-B calendar; convention A shifts the *evaluation* cut-off two days earlier within each of those
weeks.

**Within-week occurrence weights — uniform again.** The INSP week-on-week case ratio is **1.188** (like-for-like
five-day, 1.273) while the 21-day comparison gives a weekly equivalent of **0.9505**. Uniform weights are the
neutral compromise and import no growth assumption:

    w_d = 1/7 = 0.1428571 for each of the seven days ; Σ = 7 × 0.1428571 = 1.000000 ✓

With uniform weights the weighted sum is just the arithmetic mean of the seven `F` values.

**`π`.** `π_cases = 0.73` (**down one point**) and `π_deaths = 0.87` (**up one point**).

`π_cases` is cut because the testing arithmetic reversed sign (§3.3): **sample volume −6.3% (417.8 → 391.4/day,
−7.8% on matched five-day windows) with positivity up 13.32% → 16.66%** — the narrowing-ascertainment signature;
testing now runs **behind** validation (391.4 analysed vs 419.6 validated per day, 0.933 samples per validated
suspect against 1.173 last round); verification averaged **89.95%** with a 1 224-alert unverified stock worth
**10.8% of the week's confirmations** (3.3% last round); contact follow-up at **79.14%** against a stated 95.0%
requirement, 73.1% on 2 October; Ituri's post-mortem swab coverage down to 67.1%; a new health zone (Alimbongo)
entering **already carrying 2 deaths among its 4 cases**; IPC/burial work suspended at Nizi for insecurity and a
burial-team strike at Bunia; Ituri community-engagement reporting from 8–9 of 28 affected health zones. Set
against: validated-suspect inflow **+17.8%**, investigation at 98.95% (100% within 24 hours on 29 September), the
30 September verification collapse repaired within one day, points of entry 100% functional with 97%+ screening,
day-positives equal to day-confirmations on all five days, and a twelfth consecutive week with no retrospective
revision. Net: **−0.01, not −0.02**, because this indicator has now oscillated three rounds running.

`π_deaths` is raised one point on the death-weighted post-mortem swab coverage:

    Ituri 85 deaths (54.5%) at 67.08% ; North Kivu 65 (41.7%) at 97.20% ; others 6 (3.8%) at ≈60%
    death-weighted national coverage = 0.5449×0.6708 + 0.4167×0.9720 + 0.0385×0.60 = 0.794
    (week 39: 0.768 ; week 38: 0.762 ; week 37: 0.793)

reinforced by the community-death share rising 0.621 → 0.692 *while* coverage also rose, and by 28.4% of all
nationally validated suspects on 2 October being validated among the dead; tempered by Ituri's own coverage
falling 3.3 points, the 27 unswabbed bodies of 1 October, and the Nizi suspension. **This is a composition
effect** — the cohort's deaths moved towards the province that swabs nearly everything — and would revert if the
Ituri share rebounds (uncertainty 7).

Implied true CFR = 48.33% × 0.73 / 0.87 = **40.6%** (prior rounds 41.6%, 40.8%, 41.5%, 41.5%, 41.5%, 42.0%).
INSP's own reading — high lethality "compatible with late detection of cases and under-notification of less
severe forms" — is why `π_deaths > π_cases`.

**Case CDF (DRC), median 8.57 d, `π = 0.73`** (the prior round's CDF time-*compressed* by 8.57/8.769 = 0.97731,
i.e. `F_new(d) = F_old(1.02322 d)`, which preserves its shape, with d = 30…34 smoothed so that the far tail stays
at F(34) = **.969** — unchanged, because the case side showed zero revision for a twelfth week but gained no new
external corroboration):
F(0)=.012 F(1)=.034 F(2)=.072 F(3)=.128 F(4)=.186 F(5)=.248 F(6)=.316 F(7)=.389 F(8)=.462 F(9)=.528 F(10)=.587
F(11)=.638 F(12)=.683 F(13)=.720 F(14)=.753 F(15)=.782 F(16)=.807 F(17)=.828 F(18)=.847 F(19)=.864 F(20)=.878
F(21)=.892 F(22)=.903 F(23)=.913 F(24)=.921 F(25)=.929 F(26)=.936 F(27)=.943 F(28)=.949 F(29)=.954 F(30)=.959
F(31)=.963 F(32)=.966 F(33)=.968 F(34)=.969.
(Median: 8 + (.500 − .462)/(.528 − .462) = 8 + .038/.066 = **8.576 d** ✓; unimodal density, mode at d = 7–8, peak
increment .073.)

**Death CDF (DRC), median 4.21 d, `π = 0.87`, far tail F(34) = .958 — carried unchanged from the prior round.**
The core calculation gives a median of 4.20 d against the prior CDF's 4.209 d, a difference of 0.009 d which is
below the resolution of this construction, so no restretch is applied:
F(0)=.043 F(1)=.140 F(2)=.263 F(3)=.379 F(4)=.486 F(5)=.553 F(6)=.608 F(7)=.654 F(8)=.692 F(9)=.726 F(10)=.753
F(11)=.777 F(12)=.798 F(13)=.816 F(14)=.832 F(15)=.846 F(16)=.859 F(17)=.870 F(18)=.880 F(19)=.890 F(20)=.897
F(21)=.904 F(22)=.911 F(23)=.917 F(24)=.923 F(25)=.929 F(26)=.933 F(27)=.937 F(28)=.941 F(29)=.945 F(30)=.948
F(31)=.951 F(32)=.954 F(33)=.956 F(34)=.958.
(Median: 4 + (.500 − .486)/(.553 − .486) = 4 + .014/.067 = **4.209 d** ✓; mode at d = 2, peak increment .123;
F(34) = .958 against .969 for cases — the deliberately heavier far tail, now *measured* rather than assumed, by
the allocation block's 408 → 493 growth with zero clearance.)

### 4.2 Worked arithmetic — DRC cases

Convention **A** (cut-offs 2, 9, 16, 23, 30 Oct; Saturday 3 and Sunday 4 October contribute F = 0 at h = 0):

    h=0 (d = 4,3,2,1,0,−1,−2) : .186+.128+.072+.034+.012+0+0        = 0.432 ⇒ 0.0617143
    +1  (d = 11…5)            : .638+.587+.528+.462+.389+.316+.248  = 3.168 ⇒ 0.4525714
    +2  (d = 18…12)           : .847+.828+.807+.782+.753+.720+.683  = 5.420 ⇒ 0.7742857
    +3  (d = 25…19)           : .929+.921+.913+.903+.892+.878+.864  = 6.300 ⇒ 0.9000000
    +4  (d = 32…26)           : .966+.963+.959+.954+.949+.943+.936  = 6.670 ⇒ 0.9528571

Convention **B** (cut-offs 4, 11, 18, 25 Oct, 1 Nov):

    h=0 (d = 6…0)             : .316+.248+.186+.128+.072+.034+.012  = 0.996 ⇒ 0.1422857
    +1  (d = 13…7)            : .720+.683+.638+.587+.528+.462+.389  = 4.007 ⇒ 0.5724286
    +2  (d = 20…14)           : .878+.864+.847+.828+.807+.782+.753  = 5.759 ⇒ 0.8227143
    +3  (d = 27…21)           : .943+.936+.929+.921+.913+.903+.892  = 6.437 ⇒ 0.9195714
    +4  (d = 34…28)           : .969+.968+.966+.963+.959+.954+.949  = 6.728 ⇒ 0.9611429

Blend 0.4 A + 0.6 B:

    h=0 : 0.4×0.0617143 + 0.6×0.1422857 = 0.0246857 + 0.0853714 = 0.1100571
    +1  : 0.4×0.4525714 + 0.6×0.5724286 = 0.1810286 + 0.3434571 = 0.5244857
    +2  : 0.4×0.7742857 + 0.6×0.8227143 = 0.3097143 + 0.4936286 = 0.8033429
    +3  : 0.4×0.9000000 + 0.6×0.9195714 = 0.3600000 + 0.5517429 = 0.9117429
    +4  : 0.4×0.9528571 + 0.6×0.9611429 = 0.3811429 + 0.5766857 = 0.9578286

Multiply by `π = 0.73` to get cumulative completeness of the cohort:

    h=0 : 0.1100571 × .73 = 0.0803417  ⇒ unreported = 1 − 0.0803 = **0.920**
    +1  : 0.5244857 × .73 = 0.3828746
    +2  : 0.8033429 × .73 = 0.5864403
    +3  : 0.9117429 × .73 = 0.6655723
    +4  : 0.9578286 × .73 = 0.6992149

Incremental late-report fractions (successive differences of cumulative completeness):

    +1 : 0.3828746 − 0.0803417 = 0.3025329 → **0.303**
    +2 : 0.5864403 − 0.3828746 = 0.2035657 → **0.204**
    +3 : 0.6655723 − 0.5864403 = 0.0791320 → **0.079**
    +4 : 0.6992149 − 0.6655723 = 0.0336426 → **0.034**
    Σ late = 0.620 ; residual at +4 = 0.920 − 0.620 = **0.300**
    (model value 1 − 0.6992149 = 0.3008 ✓; the CSV carries the coherent chain)

    still_unreported : +1 0.920 − 0.303 = 0.617 ; +2 0.920 − 0.507 = 0.413 ;
                       +3 0.920 − 0.586 = 0.334 ; +4 0.920 − 0.620 = 0.300

Of the 0.300: `1 − π = 0.270` is the permanent component and ≈**0.030** is still in the pipeline beyond four weeks.

**Convention decomposition of the headline.** On convention B alone the horizon-0 figure would be
1 − 0.73 × 0.1422857 = **0.896**; on convention A alone, 1 − 0.73 × 0.0617143 = **0.955**; on last round's
0.6 A / 0.4 B weighting, **0.931**. The move from 0.917 (last round) to 0.920 therefore decomposes as:
+0.014 from the two-day anchor gap and the weight change together, −0.011 from the shorter case median
(8.76 → 8.57 d, which improves same-day completeness), and +0.013 from the one-point cut in `π_cases`
(≈ 0.1101 × 0.01 added to the unreported share plus the interaction with the shorter median).

### 4.3 Worked arithmetic — DRC deaths

Convention **A**:

    h=0 (d = 4,3,2,1,0,−1,−2) : .486+.379+.263+.140+.043+0+0        = 1.311 ⇒ 0.1872857
    +1  (d = 11…5)            : .777+.753+.726+.692+.654+.608+.553  = 4.763 ⇒ 0.6804286
    +2  (d = 18…12)           : .880+.870+.859+.846+.832+.816+.798  = 5.901 ⇒ 0.8430000
    +3  (d = 25…19)           : .929+.923+.917+.911+.904+.897+.890  = 6.371 ⇒ 0.9101429
    +4  (d = 32…26)           : .954+.951+.948+.945+.941+.937+.933  = 6.609 ⇒ 0.9441429

Convention **B**:

    h=0 (d = 6…0)             : .608+.553+.486+.379+.263+.140+.043  = 2.472 ⇒ 0.3531429
    +1  (d = 13…7)            : .816+.798+.777+.753+.726+.692+.654  = 5.216 ⇒ 0.7451429
    +2  (d = 20…14)           : .897+.890+.880+.870+.859+.846+.832  = 6.074 ⇒ 0.8677143
    +3  (d = 27…21)           : .937+.933+.929+.923+.917+.911+.904  = 6.454 ⇒ 0.9220000
    +4  (d = 34…28)           : .958+.956+.954+.951+.948+.945+.941  = 6.653 ⇒ 0.9504286

Blend 0.4 A + 0.6 B, then × `π = 0.87`:

    h=0 : 0.4×0.1872857 + 0.6×0.3531429 = 0.2868000 → ×.87 = 0.2495160 ⇒ unreported = **0.750**
    +1  : 0.4×0.6804286 + 0.6×0.7451429 = 0.7192571 → ×.87 = 0.6257537
    +2  : 0.4×0.8430000 + 0.6×0.8677143 = 0.8578286 → ×.87 = 0.7463109
    +3  : 0.4×0.9101429 + 0.6×0.9220000 = 0.9172571 → ×.87 = 0.7980137
    +4  : 0.4×0.9441429 + 0.6×0.9504286 = 0.9479143 → ×.87 = 0.8246854

    late : +1 0.6257537 − 0.2495160 = 0.3762377 → **0.376**
           +2 0.7463109 − 0.6257537 = 0.1205572 → **0.121**
           +3 0.7980137 − 0.7463109 = 0.0517028 → **0.052**
           +4 0.8246854 − 0.7980137 = 0.0266717 → **0.027**
    Σ late = 0.576 ; residual at +4 = 0.750 − 0.576 = **0.174**
    (model value 1 − 0.8246854 = 0.1753; the CSV carries the coherent chain, 0.174)

    still_unreported : +1 0.750 − 0.376 = 0.374 ; +2 0.750 − 0.497 = 0.253 ;
                       +3 0.750 − 0.549 = 0.201 ; +4 0.750 − 0.576 = 0.174

Of the 0.174: 0.130 permanent (`1 − π`) + ≈**0.044** slow pipeline.
Convention decomposition: B alone gives 1 − 0.87 × 0.3531429 = **0.693**; A alone gives
1 − 0.87 × 0.1872857 = **0.837**; last round's 0.6/0.4 weighting would give **0.779**. The move 0.741 → 0.750 is
therefore **+0.038 from the two-day gap and weight change together, −0.029 from the one-point rise in
`π_deaths`**, with the death median essentially unchanged.

### 4.4 Uncertainty: scenarios, the assumed dependence, and how the quantiles are generated

**Scenario structure.** Every sample path is characterised by two things:

- a **level** `U` — the fraction of the cohort not reported by `current_week_ending`; and
- a **speed profile** `c = (c1, c2, c3, c4)` — the *shares of `U`* that arrive in weeks +1…+4, with `Σc ≤ 1`.

Then, identically on every path,

    late_+k  = U · c_k                        and        still_+k = U · (1 − Σ_{j≤k} c_j) ,

so `unreported_this_week = Σ_k late_+k + still_+4` and `still_+k = unreported_this_week − Σ_{j≤k} late_+j` hold
exactly, path by path, and `still` is automatically non-increasing in k and ≤ `U`.

**Assumed dependence.** `U` and the speed profile are taken as **independent**; within the profile, the four
shares are driven by one common speed factor plus bar-specific noise. Independence is the honest reading: the
level is driven mainly by the occurrence-vs-notification convention, by the A/B publication convention and by `π`,
whereas the speed is driven by the pipeline (alert verification, specimen transport and testing, swab coverage,
security). Assuming them comonotone instead would artificially *narrow* the late bars.

**Median profile** (read off §4.2/§4.3 by dividing the late bars by `U`):

    cases  : c = (0.3293, 0.2217, 0.0859, 0.0370) , Σ = 0.6739 , residual share s4 = 0.3261
             check 0.920 × (0.3293, 0.2217, 0.0859, 0.0370, 0.3261) = (0.303, 0.204, 0.079, 0.034, 0.300) ✓
    deaths : c = (0.5013, 0.1613, 0.0693, 0.0360) , Σ = 0.7679 , residual share s4 = 0.2321
             check 0.750 × (0.5013, 0.1613, 0.0693, 0.0360, 0.2321) = (0.376, 0.121, 0.052, 0.027, 0.174) ✓

**Fast / slow speed scenarios** (the 5th and 95th percentiles of the speed factor):

    cases  FAST : c = (0.470, 0.232, 0.052, 0.021) , s4 = 0.225
           SLOW : c = (0.195, 0.172, 0.132, 0.070) , s4 = 0.431
    deaths FAST : c = (0.625, 0.162, 0.041, 0.019) , s4 = 0.153
           SLOW : c = (0.372, 0.142, 0.097, 0.056) , s4 = 0.333

The FAST case rests on: the 30 September verification collapse (1 132 alerts) being **repaired within one day**,
with the week's highest validated-suspect count (514) the next day; 100% of validated suspects investigated within
24 hours on 29 September and 98.95% across the week; the laboratory at 8.3% of nominal network capacity; day's
positives equal to day's confirmations on all five days; the auxiliary columns of the processed series themselves
backfilling on a ≈1-week lag (§2e); twelve weeks with no retrospective revision. The SLOW case rests on: testing
now running **behind** validation (391.4 vs 419.6 per day); the unverified queue back at 10.8% of a week's
confirmations; contact follow-up at 79.14% against a 95.0% requirement; Ituri swab coverage down to 67.1% with 27
unswabbed bodies on 1 October; the allocation block measured at 493 with zero clearance; IPC/burial suspension at
Nizi and a burial-team strike at Bunia; transport shortages at Kilo, Nia-Nia, Mandima, Damas and Fataki.
Bar-specific marginals are widened a little beyond the pure speed factor (case `c1` to [0.195, 0.490], `c2` to
[0.145, 0.308], `c3` to [0.044, 0.152], `c4` to [0.016, 0.077]; death `c1` to [0.360, 0.640], `c2` to
[0.098, 0.240], `c3` to [0.034, 0.118], `c4` to [0.016, 0.062]).

**Level ranges.** Cases `U` 90% CI **[0.826, 0.967]**; deaths `U` 90% CI **[0.612, 0.862]**. The lower tails are
deliberately stretched towards the *notification-date* reading of the cohort (under which horizon-0 truncation
would collapse to the aggregation leg alone, ≈0.10–0.16), but not all the way, because the published quantity is
defined on occurrence. The upper tails are bounded by the convention-A readings (0.955 cases, 0.837 deaths)
widened for `π` uncertainty (`π_cases` ∈ ≈[0.65, 0.80]; `π_deaths` ∈ ≈[0.80, 0.93]).

**From ranges to 5th/95th percentiles.** For a product of two independent positive factors I combine the
log-spreads in quadrature, separately on each side of the median: with `σ = ln(ratio)/1.645`,

    σ(U_cases)  : down ln(0.920/0.826)/1.645 = 0.107746/1.645 = 0.06550 ;
                  up   ln(0.967/0.920)/1.645 = 0.049816/1.645 = 0.03028
    σ(U_deaths) : down ln(0.750/0.612)/1.645 = 0.203334/1.645 = 0.12361 ;
                  up   ln(0.862/0.750)/1.645 = 0.139182/1.645 = 0.08461

Worked example, **case `late_+1`**: median 0.920 × 0.3293 = 0.3030;
σ_down(c1) = ln(0.3293/0.195)/1.645 = 0.523969/1.645 = 0.31852, σ_up(c1) = ln(0.490/0.3293)/1.645 =
0.397600/1.645 = 0.24170;
σ_down(late) = √(0.06550² + 0.31852²) = √0.105747 = 0.32519, σ_up = √(0.03028² + 0.24170²) = √0.059337 = 0.24359;
lo90 = 0.3030 · e^(−1.645×0.32519) = 0.3030 × 0.58572 = **0.177**;
hi90 = 0.3030 · e^(+1.645×0.24359) = 0.3030 × 1.49284 = **0.452**.
The same two lines are run for every quantity; the resulting (median, lo90, hi90) triples are:

| metric | quantity | lo90 | median | hi90 |
|---|---|---|---|---|
| cases | unreported_this_week | 0.826 | 0.920 | 0.967 |
| cases | late +1 / +2 / +3 / +4 | 0.177 / 0.132 / 0.040 / 0.015 | 0.303 / 0.204 / 0.079 / 0.034 | 0.452 / 0.284 / 0.140 / 0.071 |
| cases | still +1 / +2 / +3 / +4 | 0.460 / 0.270 / 0.223 / 0.204 | 0.617 / 0.413 / 0.334 / 0.300 | 0.746 / 0.584 / 0.463 / 0.398 |
| deaths | unreported_this_week | 0.612 | 0.750 | 0.862 |
| deaths | late +1 / +2 / +3 / +4 | 0.255 / 0.071 / 0.025 / 0.012 | 0.376 / 0.121 / 0.052 / 0.027 | 0.498 / 0.184 / 0.090 / 0.047 |
| deaths | still +1 / +2 / +3 / +4 | 0.255 / 0.153 / 0.123 / 0.109 | 0.374 / 0.253 / 0.201 / 0.174 | 0.498 / 0.374 / 0.299 / 0.256 |

**Intermediate quantiles.** Every other column is generated from the same shared shape — linear interpolation on
the standard-normal deviate between the median and the 5th/95th percentile, with weights `w = z/1.645`:

    lo10/hi10 (45th/55th) w = 0.0764 | lo20/hi20 (40th/60th) 0.1540 | lo30/hi30 (35th/65th) 0.2342
    lo40/hi40 (30th/70th) 0.3188 | lo50/hi50 (25th/75th) 0.4100 | lo60/hi60 (20th/80th) 0.5116
    lo70/hi70 (15th/85th) 0.6298 | lo80/hi80 (10th/90th) 0.7793 | lo90/hi90 (5th/95th) 1.0000

    lo_X = median − w_X · (median − lo90)      hi_X = median + w_X · (hi90 − median)

e.g. case `unreported_this_week`: median − lo90 = 0.094, hi90 − median = 0.047, so
lo50 = 0.920 − 0.4100×0.094 = 0.881 and hi50 = 0.920 + 0.4100×0.047 = 0.939; every other CSV cell is the same two
multiplications. Quantiles do not add, so the identities hold exactly only on the underlying paths and
approximately for the medians (they hold exactly for the medians here by construction, §4.2/§4.3); the
non-increasing-in-k and `≤ unreported_this_week` conditions were checked cell by cell across all 19 quantile
levels (§7).

**What changed relative to last round's intervals — deliberate widening.** Case `late_+1` widens from a 90% CI of
[0.186, 0.446] to **[0.177, 0.452]** and `late_+2` from [0.134, 0.276] to **[0.132, 0.284]**; the case headline
widens from [0.828, 0.965] to **[0.826, 0.967]** and the death headline from [0.610, 0.853] to
**[0.612, 0.862]** (the death interval also shifts up with its median). Three reasons: **no new WHO weekly**, so
the external reconciliation that earned last round's narrowing cannot be extended to weeks 39 or 40; the
unverified-alert queue rebuilt from 3.3% to **10.8%** of a week's confirmations; and the notification series
proved lumpy at the weekly scale (475 → 383 → ≈455) despite zero daily revision.

### 4.5 Why the headline is smaller for deaths but the tail heavier

Horizon-0 truncation is much lower for deaths (0.750) than for cases (0.920) because for ~69% of confirmed deaths
the death itself is the ascertainment trigger (post-mortem swab + a 1.40-day laboratory leg) and for the other
~31% the death occurs inside a treatment centre and is known essentially at once, whereas a case's occurrence date
is symptom onset, ~8.6 days before it reaches the national count. But *relative to what is still missing*, death
attribution still drags longer: once the permanent floor is removed, **0.044 of the 0.174 death residual (25%)**
is live pipeline against **0.030 of the 0.300 case residual (10%)**, and the death CDF reaches only 0.958 at
34 days against 0.969 for cases. The forcing evidence is now **measured rather than assumed**: the Ituri
allocation block at **493 unallocated treatment-centre deaths on 2 October, up 85 from 408 on 8 September with
zero clearance**; 27 unswabbed Ituri bodies on 1 October and 10 on 2 October; burial and IPC activities suspended
at Nizi for insecurity; and a mortality pyramid 58.1% complete against 79.1% for the onset curve.

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** Weekly absolute delay PMF `q = (0.080, 0.303, 0.204, 0.079, 0.034, ≈0.030 beyond)`; `Σ q = 0.730 = π`
✓, with `1 − π = 0.270` never reported. Deconvolution: `Report_t = N_t Σ_k q_k g^{−k}` with `g` the weekly growth
of the true series, and `Report_t ≈ 455` (§3.1, five observed days plus the two projected days).

    g = 1.1880 (INSP week-on-week, §3.1):
        Σ q_k g^−k = 0.080 + 0.303(0.84175) + 0.204(0.70854) + 0.079(0.59642) + 0.034(0.50204) + 0.030(0.42259)
                   = 0.080 + 0.25505 + 0.14454 + 0.04712 + 0.01707 + 0.01268 = 0.55646
        ⇒ N_cases ≈ 455 / 0.5565 = 818

    g = 0.9505 (INSP 21-day comparison, −14.1% ⇒ 0.8589^(1/3)):
        Σ q_k g^−k = 0.080 + 0.303(1.05208) + 0.204(1.10688) + 0.079(1.16451) + 0.034(1.22515) + 0.030(1.28895)
                   = 0.080 + 0.31878 + 0.22580 + 0.09200 + 0.04166 + 0.03867 = 0.79691
        ⇒ N_cases ≈ 455 / 0.7969 = 571

    geometric-mean g = √(0.9505 × 1.1880) = 1.06264 :
        Σ q_k g^−k = 0.080 + 0.28514 + 0.18066 + 0.06584 + 0.02667 + 0.02214 = 0.66044
        ⇒ N_cases ≈ 455 / 0.6604 = 689

    ⇒ central **N_cases(28 Sep – 4 Oct) ≈ 690**, plausible range **570–820**.

| DRC cases | fraction | ≈ count (N ≈ 690) |
|---|---|---|
| in this week's report | 0.080 | ~55 |
| late at +1 (w/e 11 Oct) | 0.303 | ~209 |
| late at +2 (w/e 18 Oct) | 0.204 | ~141 |
| late at +3 (w/e 25 Oct) | 0.079 | ~55 |
| late at +4 (w/e 1 Nov) | 0.034 | ~23 |
| **still missing after +4** | **0.300** | **~207** (~186 permanent + ~21 pipeline) |

Sum check: 55 + 209 + 141 + 55 + 23 + 207 = 690 ✓. Note the week's *report* carried ~455 confirmations while only
~55 of them belong to this week's own occurrence cohort — the rest are late arrivals from earlier cohorts. That is
the whole point of the deconvolution and is why these fractions are not a statement about the size of the epidemic.
**These counts are far more sensitive to `g` than usual this round**, because the two growth readings have diverged
to 0.95 vs 1.19 (they were 0.80 vs 0.98 last round).

**Deaths.** `q = (0.250, 0.376, 0.121, 0.052, 0.027, ≈0.044 beyond)`; `Σ q = 0.870 = π` ✓. `Report_t ≈ 225`.

    g = 1.1719 (INSP week-on-week): Σ q_k g^−k = 0.250 + 0.32082 + 0.08809 + 0.03230 + 0.01431 + 0.01990 = 0.72542
        ⇒ N ≈ 225 / 0.7254 = 310
    g = 0.9373 (INSP deaths −16.9% over 21 days ⇒ 0.8231^(1/3)):
        Σ q_k g^−k = 0.250 + 0.40115 + 0.13772 + 0.06315 + 0.03498 + 0.06082 = 0.94783
        ⇒ N ≈ 225 / 0.9478 = 237
    geometric-mean g = √(0.9373 × 1.1719) = 1.04810 : Σ = 0.82122 ⇒ N ≈ 225 / 0.8212 = 274
    Cross-check via the ascertainment-corrected CFR: 40.6% applied to a cohort roughly one week earlier
    (week 39 re-solved with this round's q and g_geo: 383 / 0.66044 ≈ 580) gives 0.406 × 580 ≈ 235.
    Take **N_deaths ≈ 270 (range 235–310)**.

Then on-time ~68; late +1 ~102, +2 ~33, +3 ~14, +4 ~7 (~156 late in total); still missing after +4 ~47
(~35 permanent + ~12 pipeline). Sum check: 68 + 102 + 33 + 14 + 7 + 47 = 271 ≈ 270 ✓.

**Note against the prior round.** Last week's file gave a central `N_cases(21–27 Sep) ≈ 415` (range 340–500) from
a projected 380 notifications. The week actually closed at **383** notifications (the Sunday projection was 0.8%
low), but re-solving it with this round's `q` and `g_geo = 1.06264` gives 383 / 0.66044 ≈ **580** — so the prior
central was ≈28% low, entirely because the growth input flipped from 0.887 to 1.063. None of these count columns
is a forecast; they are order-of-magnitude context only and remain the most `g`-sensitive numbers in the file.

---

## 6. Scoring the previous forecast, and the main uncertainties

### 6.0 What the previous forecast (2026-09-29, cohort week 39) looks like now

| prior claim | what the newer data show | what I changed |
|---|---|---|
| Week 39 notifications projected ≈ 380 cases / ≈ 198 deaths | realised **383 / 192** (errors −0.8% / +3.1%) | Sunday-projection device retained; a sixth Sunday ratio added (0.8956 cases, 0.8386 deaths) and a five-Saturday ladder added, because two days now need projecting |
| "The report-date series is not being retrospectively revised at all" | **confirmed again**: 20–26 September cases and deaths are byte-identical to last round, and 27 Sep – 2 Oct stated-new equals cumulative difference on every day | case far tail held at F(34) = .969; twelfth quiet week |
| Three repo defects: isolation column corrupted 23–25 Sep, 16 Sep deaths lost, N°131 republished | **all three resolved**: isolation now 893/848/828 (the narrative stocks my Little's-law calculation used), 16 Sep deaths 3605 restored, recovered column filled for 20 and 23–26 Sep | Little's-law inputs validated; the repair lag (≈7–10 days) is cited as evidence for a one-week-dominant backfill shape |
| My narrative estimate of ≈790 patients in isolation on 26 September | series now carries **773** (2.2% high) | provincial-sum fallback kept, with the bias noted |
| `π_cases` restored to 0.74 on volume +11.6% at falling positivity | **signal reversed: volume −6.3% at positivity +3.3 points** | `π_cases` cut to **0.73** — one point only, because the indicator has now oscillated three rounds |
| `π_deaths` restored to 0.86 on swab coverage 0.762 → 0.768 | coverage rose again to **0.794** (composition: deaths shifted to North Kivu, which swabs ~97%) | `π_deaths` raised to **0.87**, flagged as composition-driven |
| Ituri allocation block last enumerated at 408 on 8 September; death far tail held heavy on the assumption it was still growing | **vindicated — 493 on 2 October, +85 in 24 days, zero clearance** | death far tail held at F(34) = .958, now on measured rather than assumed grounds |
| `+1`/`+2` case intervals **narrowed** on WHO corroboration and a 3.3% queue | no new WHO weekly; queue back to **10.8%**; weekly notifications lumpy (475 → 383 → ≈455) | intervals **widened** back out |
| Lab/isolation leg 1.60 d, flagged as the input most likely to be revised | validated-suspect inflow +17.8% while stock fell 1.1% ⇒ **1.35–1.45 d** | leg cut to **1.40 d**, shortening the case median 8.76 → 8.57 d |
| Implied `N_cases(21–27 Sep) ≈ 415` | re-solving with this round's `q` and `g_geo` gives ≈ **580** | the count columns are re-labelled as the most `g`-sensitive numbers in the file |

**What could not be scored, and why.** `unreported_this_week` itself is not directly observable: INSP publishes
counts by *notification* date, never by occurrence date, and never revises them, so the occurrence-week cohort's
fill-in is not visible in the repo at any lag. Everything scoreable above is a test of the *inputs* to the
estimate (revision behaviour, testing direction, swab coverage, queue size, the allocation block), not of the
estimate itself. That is uncertainty 1 and it dominates all the others. The one piece of indirect support is that
week 39 notified only 383 confirmations while its own cohort is estimated at ≈580 true eventually-reported cases,
and the following week notified ≈455 — consistent with substantial late arrivals from earlier cohorts, though not
a test of the split.

### 6.1–6.11 Main uncertainties

1. **Occurrence-date convention remains the largest structural driver.** These fractions are for an
   *occurrence*-week cohort (symptom onset for cases, date of death for deaths). The notification-date series is
   demonstrably unrevised (§3.2). If the cohort were defined by notification/detection date — what INSP actually
   tabulates day to day — horizon-0 truncation would collapse to the aggregation leg alone (≈0.10–0.16 for both
   metrics). The lower 90% tails are deliberately stretched towards that reading (cases lo90 0.826, deaths lo90
   0.612) but not all the way.
2. **The A/B convention blend now contributes ±0.030 to the case headline** (0.896 on B alone, 0.955 on A alone)
   and **±0.072 to the death headline** (0.693 / 0.837) — roughly double last round's spread, because the anchor
   gap doubled. It **does** contaminate the round-on-round comparison this time, which is why the weights were
   moved to 0.4/0.6 and why the old-weight equivalents (cases **0.931**, deaths **0.779**) are published in
   §4.2/§4.3. The weight choice itself is a judgement, resting on INSP's unbroken daily publication cadence and on
   the spec's definition of horizon 0 at `current_week_ending`.
3. **The testing indicator is oscillating and may be over-weighted.** Volume and positivity have now reversed
   sign three rounds running (−19.6%/+, +11.6%/−, −6.3%/+). Each reversal has moved `π_cases` by 1–2 points. If
   the indicator is mostly noise — reagent-delivery cycles, weekend effects, provincial reporting gaps — then
   `π_cases` should simply have been held at 0.74 and the case headline is ≈0.007 too high. If it is signal, the
   cut may be too small. This judgement moves the case headline by roughly ±0.01 and the `+4` residual by ±0.02.
4. **The laboratory is behind validation for the first time in this series** (391.4 analysed vs 419.6 validated
   per day). I have let this show up only through the Little's-law service rate (mid-convention 1.40 d rather than
   the arrival convention's 1.346 d). If the 28/day shortfall is a persistent capacity failure rather than a
   five-day fluctuation, the `+1` bar is perhaps 0.02 too large and the `+2` bar 0.01 too small.
5. **Twelve quiet weeks for case-side harmonisation is a very long run — but it is now unaudited.** 22 July
   released 272 cases and 174 deaths at once; nothing since. WHO 17, 18 and 19 between them reproduced weeks 31–38
   exactly, but weeks 39 and 40 have **no external check at all**. A backlog accruing in Bas-Uélé, Tshopo, South
   Kivu or Sud-Ubangi — all of which transmit thinly and several of which filed no point-of-entry report during
   the cohort week — would be invisible in a national aggregate.
6. **The lab/isolation leg (1.40 d) remains the least stable input.** The suspect shares (Ituri 0.60, NK 0.82) are
   now seven weeks old, and the Haut-Uélé/Bas-Uélé residual had to be assigned a 0.35–0.40 share because the
   provincial split is published for only two or three provinces on most cohort days (and the 28 September split
   leaves only 3 patients for Haut-Uélé and Bas-Uélé combined, against ~70 on neighbouring days — an
   inconsistency I could not resolve). The arrival convention gives 1.346 d and the throughput convention 1.443 d;
   honest range **1.35–1.45 d**, worth ≈±0.004 on the case headline.
7. **`π` is inferred from testing/verification arithmetic, not from a capture–recapture study.** 0.73 / 0.87 rest
   on the five-day laboratory enumeration, the alert cascade, a death-weighted swab coverage of 0.794 and zero
   measured revision — set against contact follow-up at 79.14% against a 95.0% requirement and a 10.8% pending
   queue. They set most of the `+4` residual (0.270 of 0.300 for cases, 0.130 of 0.174 for deaths). **The `+4`
   residual is the bridge to the separately estimated permanent undercount and should be reconciled against it,
   not read as an independent estimate of it.** The implied true CFR of 40.6% remains very high even for
   Bundibugyo and is still a warning that `π_deaths / π_cases` may be too close to 1. The one-point rise in
   `π_deaths` is **composition-driven** (deaths shifting to North Kivu) and would revert if Ituri's share rebounds.
8. **The death→swab leg depends on a provincial blend whose North Kivu term is extrapolated and now carries 42%
   of the weight.** The 1.13 d used in §3.6 weights Ituri's 1.233 d (67.1% coverage) against a North Kivu value
   floored at 0.90 d, the linear fit having returned 0.82 d at 97.2% coverage — outside the range on which the
   slope was estimated. With North Kivu now the second-largest contributor of deaths, this extrapolation matters
   more than in any previous round; an Ituri-only convention would give 1.233 d and add ≈+0.003 to horizon-0
   death truncation.
9. **Two new repo-integrity items.** (i) `outdated_INSP_reports.csv` records **SitRep N°140 (1 October) being
   superseded on 5 October by a republished N°141** — the second republication of a recent report in two rounds,
   which weakens (slightly) the "zero revision" inference of §3.2, since a republication could in principle move a
   figure without leaving a trace in the daily series. (ii) The metadata's `insp_fallback` dates N°141 to
   2026-10-01 with an **empty `values` block**, while the narrative places N°141 on the reporting day of
   2 October; the CSV agrees with the narrative, so I treat the metadata label as an artefact, but a one-day
   mis-dating of the anchor would shift the case headline by ≈0.006.
10. **The Ituri allocation block is 24 days of growth revealed in one reading.** 493 on 2 October against 408 on
    8 September tells me the block grew but not *when*; it could have grown smoothly at 3.5/day or stepped. I have
    assumed smooth growth with zero clearance and held the death far tail at F(34) = .958. If instead a bulk
    reallocation is imminent, the death `+3`/`+4` bars are understated and a large *provincial* revision is
    pending — though, as in every previous round, it would not move the *national* death total.
11. **Two projected days, not one.** 129 of the cohort week's ≈455 cases and 69 of its ≈225 deaths are projected
    rather than observed, from five Saturday ratios (1.3023, 0.9796, 1.0647, 0.8547, 1.4256 for cases) and six
    Sunday ratios whose spread is wide, especially for deaths. The Saturday ratios in particular range 0.85–1.43.
    This affects only §5's implied counts — the fractions in §4 are computed from the CDFs and `π` and are
    independent of it — but it is twice last round's exposure. The projection device's last six errors are
    −2.7%/−6.5%, +2.8%/+3.5%, −1.1%/−0.5%, −0.8%/+3.1%, so it is roughly unbiased.

**What the permitted evidence does not let me assess.** (a) The *actual* occurrence-date fill-in: no in-repo
source tabulates confirmations by symptom-onset or death date at more than one vintage, so the delay CDF is
constructed from pipeline legs rather than fitted to observed backfill. (b) Test turnaround as such: the newest
in-repo turnaround statistic is "94% of samples analysed within the day following collection", from late July; I
use volumes, positivity, stocks and flows only, and infer residence time by Little's law. (c) Any geographic
breakdown of reporting delay outside Ituri and North Kivu: Haut-Uélé, Tshopo, Bas-Uélé, South Kivu and
Sud-Ubangi publish too intermittently (several filed no point-of-entry report at all during the cohort week) to
support a province-specific delay estimate, so they enter only through the "others" terms with assumed coverage
≈0.60. (d) Whether the 30 September verification collapse reflected a reporting failure or an operational one.

---

## 7. Self-check

- **18 rows**; header matches the specified 19-column schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 and no 1.000.
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified on all 18 rows (each row is generated from
  a single median and a monotone weight ladder, §4.4).
- **Cases:** Σ late = 0.303 + 0.204 + 0.079 + 0.034 = 0.620; 0.920 − 0.620 = 0.300 = `still_+4` ✓.
  `still` = 0.617 / 0.413 / 0.334 / 0.300 = 0.920 − cumulative late (0.303 / 0.507 / 0.586 / 0.620) ✓,
  non-increasing ✓.
- **Deaths:** Σ late = 0.376 + 0.121 + 0.052 + 0.027 = 0.576; 0.750 − 0.576 = 0.174 = `still_+4` ✓.
  `still` = 0.374 / 0.253 / 0.201 / 0.174 = 0.750 − cumulative late (0.376 / 0.497 / 0.549 / 0.576) ✓,
  non-increasing ✓.
- `still_unreported` checked cell by cell at all 19 quantile levels: non-increasing in k, and ≤ the corresponding
  `unreported_this_week` cell, for both metrics. Tightest cases: cases `still_+1` hi90 0.746 against
  `unreported_this_week` hi90 0.967 ✓; deaths `still_+1` hi90 0.498 against 0.862 ✓; deaths `still_+3` lo90 0.123
  against `still_+4` lo90 0.109 ✓.
- Horizon week-endings 2026-10-11 / 10-18 / 10-25 / 11-01 = `current_week_ending` + 7/14/21/28 d ✓ (all Sundays,
  matching the pipeline contract's list).
- `anchor_date` 2026-10-02 is the latest date on or before the cutoff on which the DRC series reports cumulative
  confirmed cases or deaths (8 442 / 4 080) ✓. `current_week_ending` 2026-10-04 is the latest Sunday on or before
  `forecast_date` 2026-10-06 ✓ (2026-10-06 is a Tuesday by day-of-year arithmetic, §2a; the contract's
  "(a Monday)" is a mislabel, and its own horizon list confirms 2026-10-04).
- Every current-outbreak figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`,
  `data/spread-summaries/spread_summary.json`, `data/context-summaries/context_summary.json`,
  `data/npi-summaries/npi_summary.json` or `data/pharma-summaries/pharma_summary.json`, with line references in §1
  and §3. No remembered or externally sourced delay distribution was used; no laboratory, clinical or other
  operational-protocol material was used or reproduced — only population-level surveillance aggregates (counts,
  coverage rates, queue sizes and throughput-relevant volumes).
