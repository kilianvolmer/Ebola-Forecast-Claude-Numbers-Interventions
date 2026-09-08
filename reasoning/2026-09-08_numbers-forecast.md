# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC; Uganda closed but retained)

**forecast_date:** 2026-09-08 (Tuesday; from the run context, no clock available)
**Output CSV:** `forecasts/numbers/2026-09-08.csv` (first run for this date — no `_v*` suffix)
**Prior companion:** `reasoning/2026-09-01_numbers-forecast.md` + `forecasts/numbers/2026-09-01.csv`, and the 08-25 / 08-18 / 08-11 / 08-04 / 07-28 rounds. Used as priors and scored in §8, not copied. Schema, column names and row structure identical to all six prior rounds.

Basis: **reported laboratory-confirmed** cases and confirmed deaths (the INSP / WHO / Africa CDC headline series). Suspected and probable cases are excluded. This forecasts *reported counts* only — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline change from the prior round: the decline stalled and reversed, and it reversed in one province.** Last round I read two consecutive declining weeks (640 → 563 → 516) and set a median of 0.92/week. The six days since the anchor ran **10% above the matched six days of the previous week** (504 vs 457), and the provincial decomposition is unambiguous: Ituri is flat (317 → 310, ×0.978), Haut-Uélé is down (35 → 27), and **North Kivu is up 64% (100 → 164)** with pooled positivity roughly doubling on *lower* sample volume. So the national curve is not declining and is not accelerating either — it is a **plateau at roughly 560–575 confirmed cases a week** in which a shrinking Ituri epidemic is being offset by a growing North Kivu one. I therefore set the median at an approximately **flat path with ~1.5%/week decay** (weekly-new 563 / 555 / 543 after the 8-day first step), impose **no turning point**, and **widen the bands materially** against last round because the direction of the national curve is now genuinely contested rather than merely uncertain. The marginal CFR is cut hard, from 0.53 to ~0.47, because the observed week came in at 44.6%.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series, 2026-05-14 → **2026-09-05** (`DRC,2026-09-05,6604,3175,1548,,,851,`). **All of last round's column-shifted rows have been repaired**: 08-23 now reads 5584/2680/1215, 08-25 5713/2744/1269, 08-27 5863/2824/1318, 08-29 6041/2911/1366 and 08-30 6100/2950/1383, all matching the sitrep narratives. The 08-31 → 09-05 rows are clean and complete |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub column feeds now run to **2026-09-05** (confirmed cases 6,604; confirmed deaths 3,175; recovered 1,548; suspected in isolation 851). `insp_fallback` for 2026-09-05 → SitRep **N°114** (`insp.cd/sitrep-n114-mvebdb-06-09-2026/`, PDF `SitRep_MVEBDB_114_05_09_2026.pdf`), 4 of 7 grid indicators found; the suspected-case columns remain dead (`national_cumulative_suspected_cases` last populated 2026-08-04, `..._suspected_deaths` 2026-07-11) |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 803, daily narratives through reporting day **2026-09-05**, SitRep N°114); Ituri (l. 1606); North Kivu (l. 4920); Haut-Uélé (l. 13482); Tshopo (l. 13908); Bas Uélé; South Kivu (l. 7591, 7969); Uganda (l. 3612, 3784, `"episode remains ended"`); WHO **external situation report 15, data as of 2026-08-23** (l. 803, 1606, 3612, 4920, 6064, 12688, 13482); health-zone records for Bunia (l. 3360), Mongbwalu (l. 2174), Rwampara (l. 2757), Nyankunde (l. 4137), Butembo (l. 5383), Katwa (l. 5901), Nizi (l. 6885), Beni (l. 8964), Nia-Nia (l. 11913), Kambala (l. 11344) |
| `data/spread-summaries/screened_reports.json` | Newest documents in repo: **INSP through 2026-09-05** (screened 2026-09-08, l. 1222-1226); Africa CDC through **2026-09-04** (screened 2026-09-08); **AfroWHO now 2026-08-23** (SR15, screened 2026-09-05, l. 1187-1190) — a week newer than last round's SR14 |
| `data/npi-summaries/npi_summary.json` | Alerts (l. 673); contact follow-up (l. 1520); safe burials and post-mortem swabs, Ituri (l. 2238) and North Kivu (l. 11916); **laboratory volume and positivity (l. 2906)**; case-management transfers and saturation (l. 3932); patients in isolation (l. 4895); IPC inputs (l. 5548); points of entry (l. 6271); decontamination (l. 7340); community engagement (l. 8581, 13095); triage, Tshopo/Bas Uélé (l. 10030); IPC ring opening (l. 11438) — all through 5 September 2026 |
| `data/pharma-summaries/pharma_summary.json` | Ituri bed capacity/occupancy series (l. 1017); admissions/exits/recoveries (l. 1870); CTE CME saturation (l. 2974); Tshopo blood-bag stock-out (l. 3432); Matanda CTE construction, North Kivu (l. 3881); PARTNERS trial, **60 participants** (l. 4186, 4418); Kigonze / Bambu / Nizi / Lita saturation and delayed extensions (l. 4305, 4761, 4963, 5010); Tshopo CTE construction (l. 5389); **Oxford ChAdOx1 BDBV Phase I, 50 healthy adults, 620,000 doses stockpiled at Serum Institute of India, 4,000 investigational; Moderna mRNA-1469 Phase 1 from 2026-08-04** (l. 5436) |
| `data/context-summaries/context_summary.json` | IPC ring collapse (l. 1087); Mandima IPC stock-out (l. 2059); **Ituri unallocated deaths, 366 at 09-05** (l. 4232); contact-follow-up denominators (l. 5021); point-of-entry functionality (l. 5625, 14188, 21057); refusals of isolation (l. 9020); **refusals of screening/handwashing at points of entry** (l. 9563); ambulances (l. 10771, 21677); **post-mortem swab refusals, 30 bodies on 09-05** (l. 12472); movements through points of entry (l. 14810); food support (l. 15102); North Kivu ring opening (l. 15944); North Kivu lethality (l. 16847); Ituri community resistance (l. 17025); INSP key messages (l. 18954); South Kivu non-reporting (l. 19282); North Kivu absconding (l. 19781); psychosocial coverage (l. 20683); community-death share (l. 21503); North Kivu over-saturation (l. 23083); Tshopo resistance (l. 23586); alert volumes (l. 25566) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` + `..._numerical_values.csv` + `..._metadata.json` | Uganda series ends **2026-07-28**; dashboard `as_of` 2026-07-28, **"Updated 42 days ago"**; 20 confirmed cases, 2 deaths, 18 recoveries, 0 admissions, **0 contacts under follow-up**, 831 contacts listed / 821 completed 21 d, 3,525 tested, 5,465 travellers screened; daily case rows 2026-06-22…2026-07-28 all `0,20` |

Latest authoritative report in repo: **INSP SitRep N°114, reporting day 2026-09-05** — which is the anchor date. Latest Africa CDC: reporting date **2026-09-04**. Latest WHO weekly: **SR15, data as of 2026-08-23**, now 13 days behind the anchor; it advanced one week since last round and is the single most valuable new document in this repo, because its 21-day provincial comparisons independently corroborate the divergence I now build the forecast on (§5.4).

## 2. Reporting-week convention (re-verified)

2026-01-01 is a Thursday (2024-01-01 Mon; +2 for leap 2024 → Wed 2025; +1 → Thu 2026). Day-of-year for 2026-09-08 = 31+28+31+30+31+30+31+31+8 = 251; (251−1) mod 7 = 250 mod 7 = 5; Thu+5 = **Tuesday** ✓ (matches the run context). doy(09-05) = 248; 247 mod 7 = 2; Thu+2 = **Saturday** ✓. doy(09-13) = 256; 255 mod 7 = 3 → **Sunday** ✓. doy(09-20) = 263; 262 mod 7 = 3 → **Sunday** ✓. doy(09-27) = 270 → **Sunday** ✓. doy(10-04) = 277; 276 mod 7 = 3 → **Sunday** ✓.

Independently confirmed by the WHO AFRO ladder: SR11 data as of **07-26**, SR12 **08-02**, SR13 **08-09**, SR14 **08-16**, SR15 **08-23** — a strict Sunday ladder, now five links long.

Next four Sunday week-endings **on/after** forecast_date 2026-09-08: **2026-09-13 (+1), 2026-09-20 (+2), 2026-09-27 (+3), 2026-10-04 (+4)**.

`days_from_anchor`: DRC 8 / 15 / 22 / 29; Uganda 47 / 54 / 61 / 68. Horizon +0 = `anchor_date`, so cumulative = anchor + running sum of the "new" medians (verified in §7).

**The +1 window is 8 days, not 7**, because the anchor day 2026-09-05 is a Saturday: the increment 09-05 → 09-13 covers 09-06 (the Sunday that closes the current, partly-observed reporting week) plus the complete week 09-07…09-13. Increments +2, +3 and +4 are clean 7-day Monday-to-Sunday weeks. This is handled explicitly in §5.5 by adding an estimated Sunday-09-06 term to a full projected week, and it is the reason the +1 "new" median (638) is larger than the +2 median (563) despite the underlying path declining slightly — per-day the medians are 79.8, 80.4, 79.1, 77.6.

## 3. Anchors

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-09-05** | **6,604** | **3,175** | INSP SitRep N°114, reporting day 5 September 2026, via `spread_summary.json` l. 803: *"records 82 new confirmed cases in DRC (32 community deaths confirmed by post-mortem swab and 9 intra-CTE deaths, 41 deaths in the day), notified in Ituri (49), North Kivu (31) and Haut-Uélé (2) … the national cumulative reaches 6,604 confirmed cases and 3,175 confirmed deaths"*; identical to `DRC_numerical_data_daily.csv` row 2026-09-05 and to `..._metadata.json` `latest_value` 6604 / 3175 |
| Uganda | **2026-07-28** | **20** | **2** | `numerical_data_uganda_numerical_values.csv` row 2026-07-28 (MoH dashboard as-of date), `..._metadata.json` "Updated 42 days ago"; re-confirmed by `spread_summary.json` l. 3612 (WHO SR15 as of 08-23: 20 confirmed cases, 2 confirmed deaths, plus 1 probable case and 1 probable death; status "controlled") |

**Pipeline health.** Unlike the last two rounds there is nothing to decode. Every one of the eight days 08-29…09-05 appears in the CSV with all three principal columns populated and in the correct positions, and each matches its sitrep narrative exactly. The corrupted rows I had to reconstruct last round (08-23, 08-25, 08-27, 08-29, 08-30) have been repaired retrospectively, and the repaired values equal the values I derived from the narratives — including 08-25 deaths **2,744**, i.e. the arbitration I made against the CSV's then-printed 2,755 was correct.

**Daily reconciliation, anchor week and the week before (from `spread_summary.json` l. 803 and the CSV):**

| day | SitRep | cum. cases | new | cum. deaths | new (comm. + CTE) |
|---|---|---|---|---|---|
| 08-30 | N°108 | 6,100 | +59 | 2,950 | +39 (19+20) |
| 08-31 | N°109 | 6,186 | +86 | 3,007 | +57 (43+14) |
| 09-01 | N°110 | 6,250 | +64 | 3,039 | +32 (25+7) |
| 09-02 | N°111 | 6,342 | +92 | 3,072 | +33 (24+9) |
| 09-03 | N°112 | 6,436 | +94 | 3,095 | +23 (17+6) |
| 09-04 | N°113 | 6,522 | +86 | 3,134 | +39 (30+9) |
| 09-05 | N°114 | 6,604 | +82 | 3,175 | +41 (32+9) |

Reported new cases 08-31…09-05 = 86+64+92+94+86+82 = **504**, and 6,604 − 6,100 = **504** ✓ exact. Reported new deaths = 57+32+33+23+39+41 = **225**, and 3,175 − 2,950 = **225** ✓ exact. As in the previous eight-day window there is **zero retrospective harmonisation** — reported-new and cumulative-difference agree perfectly. Two consecutive clean windows is the best data quality this series has had.

**Provincial reconciliation of the DRC anchor** (all from `spread_summary.json`, reporting day 2026-09-05):
Cases: Ituri 5,326 (l. 1606) + North Kivu 1,000 (l. 4920) + Haut-Uélé 249 (l. 13482) + Tshopo 22 + Bas Uélé 4 + South Kivu 3 = **6,604** ✓ exact.
Deaths: Ituri 2,398 + North Kivu 659 + Haut-Uélé 105 + Tshopo 8 + Bas Uélé 3 + South Kivu 1 = **3,174**, against the national 3,175 — the same one-death residual as last round, again most plausibly a Tshopo 8 → 9 move. Cases close exactly; deaths close to within 0.03%.
Cumulative reported CFR 3,175/6,604 = **48.08%**, matching the "case fatality 48…%" INSP prints ✓.
Ituri share 5,326/6,604 = **80.6%**, down from 82.2% at 08-30; North Kivu 1,000/6,604 = **15.1%**, up from 13.7%.

**Scope.** DRC is the only country with active transmission — six affected provinces, **61 of 151 health zones (40.4%)** at 09-05 (60 at 08-30; the only newly affected zone in the window was **Kayna, North Kivu, on 09-04**), last confirmed case 2026-09-05. North Kivu is now at **16 of its 34 health zones (47%)**. South Kivu is counted among the six affected provinces but has no active transmission (last case 29 May; WHO SR15 excludes it from the five provinces with active transmission, and it transmitted no data at all for 09-03). Uganda's MoH declared its outbreak over on 2026-07-28; `spread_summary.json` l. 3612 records the episode as **ended**, last confirmed case 2026-06-21, and states that *"any later confirmed case in the country would constitute a re-introduction"*. I keep Uganda in the CSV with a **median of zero and cumulative frozen at 20 / 2**, for continuity with the six prior rounds and because the honest quantity there is a **re-introduction hazard** (§7). The medevacked case in Europe stays excluded as a recovered medevac-only case with no local transmission (WHO SR15 records France at 50 days since discharge and the episode over under the 42-day norm, `spread_summary.json` l. 12688).

## 4. Reporting artefacts identified and how they were handled

**4.1 No right-truncation of the observed data, but the current reporting week is only 6/7 observed.** Every day 08-31 → 09-05 is present and complete. But 09-05 is a **Saturday**, so the reporting week ending Sunday 2026-09-06 is observed for six of its seven days (504 cases, 225 deaths). I do **not** treat this as a completed week. Where a weekly figure for the week to 09-06 is needed I estimate it explicitly and label it (§5.2), and the six-day partial is compared only against the **matched six days** of the previous week, never against a full week.

**4.2 Sunday day-of-week factor, re-estimated.** Sundays: 07-26 62, 08-02 54, 08-09 87, 08-16 76, 08-23 70, 08-30 59. Sunday as a share of its own week: 76/640 = 11.9%, 70/563 = 12.4%, 59/516 = 11.4% — mean **11.9%**. Equivalently, Sunday against the mean of the preceding six days of the same week: 08-16 76/94.0 = 0.809, 08-23 70/82.2 = 0.852, 08-30 59/76.2 = 0.774 — mean **0.812**. Applying that to the current six-day mean of 504/6 = 84.0/day gives an expected **Sunday 09-06 of ≈ 68 cases**, hence a week to 09-06 of 504 + 68 = **572**, or equivalently 504/0.881 = **572** ✓ (the two estimators agree to the unit). For deaths, Sunday shares were 53/367 = 14.4%, 38/302 = 12.6%, 39/270 = 14.4% — mean **13.8%** — giving **Sunday 09-06 ≈ 36 deaths** and a week to 09-06 of 225/0.862 = **261**.

**4.3 The national rise is not a testing artefact, and in North Kivu it is the opposite of one.** Ituri laboratory volume and positivity (`npi_summary.json` l. 2906): 44/311 = 14.1% (08-30), 49/255 = 19.2%, 39/347 = 11.2%, 60/267 = 22.5%, 60/287 = 20.9%, 53/341 = 15.5%, 49/292 = 16.8% (09-05). Pooled 08-31…09-05: **310/1,789 = 17.3% on 298 samples/day**, against the previous pooled window 08-26…08-30 of 266/1,455 = **18.3% on 291 samples/day**. So Ituri positivity is flat-to-marginally-down on flat volume — consistent with Ituri's flat case count.
North Kivu (Africa CDC, same record): 25/110 = 22.7% (09-02), 25/176 = 14.2%, 31/189 = 16.4% (09-04). Pooled **81/475 = 17.1% on 158 samples/day**, against 08-26…08-30 of 22/185, 13/185, 12/185, 28/157, 8/199 = **83/911 = 9.1% on 182 samples/day**. **North Kivu positivity nearly doubled on ~13% lower sample volume.** A testing scale-up cannot produce that; it is the signature of real, under-detected transmission surfacing. This single comparison is the strongest evidence in this round and is what stops me from damping the North Kivu term.

**4.4 Alert volumes rose, which adds a small detection component to the national rise.** `npi_summary.json` l. 673 and `context_summary.json` l. 25566: 2,610 alerts on 09-02, **2,144 on 09-04** (1,955 = 91.2% verified, six provinces), **1,628 on 09-05** (1,369 = 84.1% verified, five provinces — South Kivu not reporting), against 1,628 on 08-30, 1,656 on 08-21 and 1,164 on the low 08-22. So alert throughput in early September is running ~15–40% above late August. Some of the national increment is therefore improved ascertainment rather than incidence. But it cannot be the main driver: Ituri, which supplies about half the alerts, had flat cases and flat positivity, while North Kivu's rise came with *fewer* samples.

**4.5 Deaths are now dominated by same-day community confirmations, so the "CFR lag" is weaker than it looks.** Of the 225 confirmed deaths in the six days, **171 (76.0%)** were community deaths confirmed by post-mortem swab (43+25+24+17+30+32) and only **54 (24.0%)** were intra-CTE deaths (14+7+9+6+9+9). `context_summary.json` l. 21503 records 32 of the 41 deaths of 09-05 (78%) as community deaths. A community death confirmed by swab is simultaneously a new case and a new death, so three-quarters of the death series is contemporaneous with the case series rather than lagged behind it. The lag correction I apply to the marginal CFR is correspondingly small (§6). Intra-CTE deaths fell from ~15/day in the week to 08-30 to **9/day** now, while Ituri discharged 18–28 recoveries a day — genuine improvement in in-facility outcomes.

**4.6 Post-mortem swab refusals spiked, which suppresses the reported counts at the margin.** `context_summary.json` l. 12472: **30 bodies could not be swabbed in Ituri on 09-05** for community resistance (Nyankunde, Rwampara, Nia-Nia, Tchomia, Mangala, Mandima, Fataki), against 7 the previous day, 9 on 09-03 and 11 on 09-02. With 76% of deaths ascertained post-mortem, 30 unswabbed bodies in a single day plausibly represent 10–20 confirmations not made. This is a *downward* bias on reported counts that could reverse, and it is one reason the upper tail is fat.

**4.7 Response-completeness indicators are mixed, tilting worse.** Good: 100% of validated suspected cases investigated on every day 09-02…09-05 (`context_summary.json` l. 18954); national contact follow-up 86.0% (21,909/25,500) on 09-04 and **85.7% (20,459/23,880) on 09-05**, above the 85% threshold; 98%+ screening of 255,000–267,000 daily movements through points of entry; food support to 469 of 485 Ituri inpatients (96%). Deteriorating: **IPC ring opening collapsed to 12 of 41 expected (29%) on 09-04 and 18 of 60 (30%) on 09-05** in Ituri, with the *expected* denominator jumping from 41 to 60 — more chains needing rings and a smaller fraction served; North Kivu opened only **10 of 30 expected rings (33%)** on 09-05, against 19 of 38 (50%) on 09-02; Mandima had **no IPC activity at all for want of inputs** and Ituri distributed only 15 IPC kits (`context_summary.json` l. 2059); **2,581 refusals of screening and 2,998 refusals of handwashing in Ituri plus 228 refusals in Haut-Uélé on 09-05**, explicitly attributed to rumours that the water is poisoned and thermoflash devices harmful (l. 9563); 19 refusals of isolation on 09-05; only **1 of 11 Ituri strategic crossings (9.09%)** functional on 09-02, 09-03 and 09-04; four points of control on strike for want of payment on 09-03; two Ituri ambulances out of order. In North Kivu a confirmed patient escaped from Katwa and a confirmed case in Lubero refused transfer (l. 19781).

**4.8 Ituri's unallocated deaths keep growing.** Confirmed deaths in Ituri treatment centres carried as "to be allocated" by health zone: 233 (08-22) → 314 (08-29) → 329 (08-30) → **366 (09-05)** (`context_summary.json` l. 4232). WHO SR15 independently reports **250 cumulative Ituri deaths unassigned to a health zone as of 08-23** (`spread_summary.json` l. 1606). They sit inside the national total, so they do not bias national arithmetic, but they cap any provincial death split and are why I publish no sub-national numbers.

**4.9 No dump in the window.** No harmonisation, reclassification or database-integration event is recorded anywhere in `spread_summary.json` for 08-31 → 09-05 (the searchable harmonisation events are all dated May–early August, the largest being the ~272-case Ituri/national integration around 22 July and the Katwa +6/+14 reclassification of 02 August). The 504 is therefore an ordinary six days of notifications.

## 5. DRC — case dynamics (arithmetic)

### 5.1 Weekly (Sunday-ending) national confirmed cases

| week ending | cum. cases | weekly new | de-dumped | ratio vs prev. |
|---|---|---|---|---|
| 07-05 | 1,624 | 317 | 317 | 1.224 |
| 07-12 | 1,963 | 339 | 339 | 1.069 |
| 07-19 | 2,423 | 460 | 460 | 1.357 |
| 07-26 | 3,262 | 839 | **567** (= 839 − 272 retro) | 1.233 |
| 08-02 | 3,802 | 540 | 540 | 0.952 |
| 08-09 | 4,381 | 579 | 579 | 1.072 |
| 08-16 | 5,021 | **640** | 640 | 1.105 ← peak week |
| 08-23 | 5,584 | **563** | 563 | 0.880 |
| 08-30 | 6,100 | **516** | 516 | 0.917 |
| 09-06 | *(6,672 est.)* | **≈572 est.** | ≈572 | **≈1.109** |

The week to 09-06 is an estimate (§4.2), so the load-bearing comparison is the **matched six-day window**: 08-24…08-29 = 72+57+81+69+82+96 = **457**; 08-31…09-05 = 86+64+92+94+86+82 = **504**. Ratio **504/457 = 1.103**. Matched by day of week: Mon 72→86 (+19%), Tue 57→64 (+12%), Wed 81→92 (+14%), Thu 69→94 (+36%), Fri 82→86 (+5%), Sat 96→82 (−15%). Five of six matched days up, mean of ratios 1.120. This is not one aberrant day.

Trailing 7-day totals, day by day: 516 (to 08-30), 530, 537, 548, 573, 577, **563 (to 09-05)**. The estimator rose from 516 to a peak of 577 and settled at 563 — an increase of roughly **9%** over six days, now flattening. The anchor's trailing-7 of **563 (80.4/day)** is the level I build forward from.

### 5.2 Weekly deaths

| week ending | cum. deaths | weekly new | ratio | marginal CFR |
|---|---|---|---|---|
| 08-02 | 1,707 | 270 | — | 270/540 = 50.0% |
| 08-09 | 2,011 | 304 | 1.126 | 304/579 = 52.5% |
| 08-16 | 2,325 | **367** | 1.207 | 367/640 = **57.3%** ← peak |
| 08-23 | 2,680 | 302 | 0.823 | 302/563 = 53.6% |
| 08-30 | 2,950 | 270 | 0.894 | 270/516 = 52.3% |
| 09-06 | *(3,211 est.)* | **≈261 est.** | ≈0.967 | ≈261/572 = **45.6%** |

Matched six-day windows: deaths 08-24…08-29 = 35+29+42+38+38+49 = **231**; 08-31…09-05 = **225**. Ratio 0.974 — deaths flat while cases rose 10%, which is exactly why the marginal CFR fell. Cumulative reported CFR: 47.36% (08-16) → 47.99% (08-23) → 48.36% (08-30) → **48.08% (09-05)**. **The cumulative CFR has turned down for the first time in this outbreak**, which is arithmetically forced once the marginal CFR drops below the cumulative one.

### 5.3 Provincial decomposition — the whole story is here

Provincial cumulatives, reconciling exactly to the national total at every date (`spread_summary.json` l. 1606, 4920, 13482, 13908):

| province | 08-23 | 08-30 | 09-05 | wk to 08-23 | wk to 08-30 | **6 d to 08-29** | **6 d to 09-05** | matched ratio |
|---|---|---|---|---|---|---|---|---|
| Ituri | 4,655 | 5,016 | **5,326** | 398 | 361 | 317 | **310** | **0.978** |
| North Kivu | 728 | 836 | **1,000** | 121 | 108 | 100 | **164** | **1.640** |
| Haut-Uélé | 181 | 222 | **249** | 42 | 41 | 35 | **27** | **0.771** |
| Tshopo | 15 | 19 | **22** | 1 | 4 | ~4 | **3** | — |
| Bas Uélé | 2 | 4 | **4** | 1 | 2 | ~1 | **0** | — |
| South Kivu | 3 | 3 | **3** | 0 | 0 | 0 | **0** | closed |
| **total** | **5,584** ✓ | **6,100** ✓ | **6,604** ✓ | **563** ✓ | **516** ✓ | **457** ✓ | **504** ✓ | **1.103** |

Daily closure checks: Ituri 5,016 → 5,065 → 5,104 → 5,164 → 5,224 → 5,277 → 5,326, increments 49+39+60+60+53+49 = **310**, and 5,326 − 5,016 = 310 ✓. North Kivu 836 → 868 → 888 → 913 → 938 → 969 → 1,000, increments 32+20+25+25+31+31 = **164**, and 1,000 − 836 = 164 ✓. Haut-Uélé 222 → 227 → 231 → 236 → 245 → 247 → 249, increments 5+4+5+9+2+2 = **27** ✓. Sum 310+164+27+3 = **504** ✓ exact.

Provincial deaths over the same six days: Ituri 2,274 → 2,398 = **124** (marginal CFR 124/310 = **40.0%**); North Kivu 566 → 659 = **93** (93/164 = **56.7%**); Haut-Uélé 97 → 105 = **8** (8/27 = 29.6%); total 225 ✓.

**This is a two-epidemic outbreak now.** Ituri is 61.5% of the current week's cases and flat; North Kivu is 32.5% (up from 21.9%) and growing fast; Haut-Uélé is 5.4% and falling.

### 5.4 WHO SR15 (data as of 2026-08-23) independently corroborates the divergence

- **Ituri**: confirmed cases **fell 13.4%** between the 21-day periods 13 Jul–2 Aug and 3–23 Aug; provincial share of newly reported cases fell 84.0% → 75.1%; deaths fell 8.8%. Declines concentrated in **Mongbwalu (223 → 50)**, Nizi (292 → 210), Lita (96 → 56), Bunia (411 → 384), Rwampara (271 → 258); increases in **Bambu (33 → 63)** and Mangala (`spread_summary.json` l. 1606).
- **North Kivu**: **"intensifying transmission"**, confirmed cases **up 32.5%** and deaths up 15.1% over the same 21-day periods; share of new cases 12.9% → 17.6%, of deaths 18.7% → 21.9% (l. 4920).
- **Haut-Uélé**: **the sharpest relative growth of any province, cases more than doubling (+122%)** (l. 13482) — but the last six days show it easing (35 → 27), so I treat the +122% as historical.
- **Ten previously affected health zones reported no confirmed case in 3–23 August**, including Goma (North Kivu), Miti-Murhesa (South Kivu, the province's only zone), and four Ituri zones (Adja, Boga, Kambala, Mahagi); six zones were affected for the first time in that window, including Bafwasende and Tshopo (l. 803, 6064, 7591, 11344, 13908, 14030, 14332, 14522).
- WHO's overall judgement is unchanged and now a week fresher: this is *"the largest Bundibugyo virus disease outbreak ever recorded and the second-largest Ebola disease outbreak on record"*, **"transmission has not entered a clear declining phase"**, the risk of further geographic spread within the country is **very high** and cross-border risk remains elevated (l. 803).

WHO's 21-day Ituri figure (−13.4%) and my six-day Ituri figure (−2.2%) are consistent with an Ituri epidemic whose decline is **decelerating toward flat**: Ituri weekly ratios were 0.803 (to 08-23), 0.907 (to 08-30) and ≈0.975 (matched six days to 09-05).

### 5.5 Forward build and chosen central path

**Provincial build**, from the estimated week to 09-06 (Ituri ≈352, North Kivu ≈186, Haut-Uélé ≈31, Tshopo+Bas Uélé ≈3; total 572, obtained by grossing each province's six-day figure by 1/0.881 per §4.2):

- **Ituri at 0.96/week.** Its own observed ratios are 0.803, 0.907, 0.975 — a decelerating decline; 0.96 is a small continued decline, not the 0.89 I assumed last round. Supported by WHO's −13.4%, by Mongbwalu's collapse, by bed slack (44–58% occupancy against 978 beds all week), by 18–28 recoveries a day, and by flat positivity. Held back from anything faster by Bunia (1,483 cumulative at 09-05, the largest 21-day increase in the country at 301 cases, and 31 confirmations in a single day on 09-02), by Bambu and Mangala rising, by 30 unswabbed bodies, by ring opening at 29–30%, and by Mandima having no IPC inputs at all. → 352 → **338, 324, 311, 299**
- **North Kivu at 1.10, 1.05, 1.02, 1.00.** This is a *deceleration*: NK's realised trajectory is 306 cumulative (07-25) → 1,000 (09-05), i.e. ×3.27 in six weeks ≈ **1.22/week average**, and the matched six-day ratio is 1.64. I damp it hard because (a) 1.64 for one week is not a sustainable rate, (b) part of the jump is probably a one-off surfacing of previously undetected chains (82 of 93 NK deaths in the window were community deaths found post-mortem), and (c) the Matanda CTE construction continues. I do not damp it further, because positivity doubled on lower volume (§4.3), because cases are spread across 8–10 health zones a day (Katwa, Butembo, Beni, Musienene, Masereka, Kyondo, Lubero, Mabalako, Biena, Manguredjipa, Vuhovi, Oicha, Kalunguta, Kayna), because this is the dense, highly connected Butembo–Katwa–Beni urban corridor, because the province is **over-saturated at 115% of beds on 09-05** with only 33% of expected rings opened, and because it carries the country's highest lethality at 65.9%. → 186 → **205, 215, 219, 219**
- **Haut-Uélé at 0.95/week** from 31 → **29, 28, 27, 25**. Weekly path 26 → 42 → 41 → ≈31 is now easing, but the province still has no standards-compliant CTE, contact follow-up below target (72%), and a confirmed case who escaped and was found at Nduka refusing to return.
- **Tshopo + Bas Uélé ≈ 4, 4, 5, 5/week**, flat. Tshopo's 20th case had its ring blocked by community resistance on two consecutive days and safe blood has been unavailable for six days; Bas Uélé still has no standards-compliant CTE and no case-management partner, and both Ganga and Viadana referral hospitals lack a triage circuit.

Build totals for the weeks ending 09-13 / 09-20 / 09-27 / 10-04: 338+205+29+4 = **576**; 324+215+28+4 = **571**; 311+219+27+5 = **562**; 299+219+25+5 = **548**. Implied national weekly factors 1.007, 0.991, 0.984, 0.975.

**Top-down cross-check.** Log-linear fit to the last five completed-or-estimated weekly totals (579, 640, 563, 516, 572; x = 0…4): mean log = 6.350, Sxy = −0.239, Sxx = 10, slope = −0.0239/week → **r = 0.976**, with a fitted current level of e^(6.350 + 2×(−0.0239)) = **546**. On the last four weeks r = 0.963; on the last three (563, 516, 572) r = 1.008. So the top-down estimators bracket **r ≈ 0.96–1.01** with a current level of **546–572**. Applying r = 0.985 to the base of 572 gives weeks of 563, 555, 547, 539.

**Blend.** Averaging the provincial build (576, 571, 562, 548) with the top-down path (563, 555, 547, 539) gives **570, 563, 554, 543**. I adopt the latter three verbatim and convert the first to the 8-day +1 window:

**+1 (8 days, 09-06…09-13)** = Sunday 09-06 (**68**, §4.2) + week to 09-13 (**570**) = **638**.
**Median weekly-new / 8-day-new: 638, 563, 554, 543.** Cumulative: 6,604 → **7,242 / 7,805 / 8,359 / 8,902**.

Cross-checks:
- Per-day: 638/8 = **79.8**, 563/7 = 80.4, 554/7 = 79.1, 543/7 = 77.6, against the anchor's trailing-7 of **80.4/day** and the last six days' 84.0/day. The median is therefore "the current rate, decaying ~1.5%/week".
- Total +4 increment 2,298 over 29 days = **79.2/day**, i.e. 98.5% of the anchor rate.
- Normalising +1 to a 7-day equivalent (638 × 7/8 = 558), the implied weekly factors are 558 → 563 → 554 → 543, i.e. 1.009, 0.984, 0.980.

**Why a plateau and not a resumed decline as the median.** Two consecutive declining weeks were followed by a 10% rise that is visible in five of six matched days, in the trailing-7 estimator, and in a doubling of North Kivu positivity on lower sample volume. Ituri's decline has decelerated from 0.80 to 0.98 over three weeks. WHO's freshest published judgement (SR15, 08-23) is explicitly that transmission *has not* entered a clear declining phase. Imposing a turning point now would repeat last round's error in mirror image. A resumed 0.90/week decline gives a +4 increment of 1,838 — that is between my `lo50` and `lo90`.

**Why a plateau and not sustained growth as the median.** Ituri, still 61.5% of cases, is flat-to-down with bed slack, accelerating recoveries and falling-to-flat positivity; Haut-Uélé, which WHO flagged at +122%, has turned down; Mongbwalu fell 223 → 50 in 21 days; ten previously affected health zones went 21 days with no case; only one new health zone was affected in the last six days against three in the preceding eight. Extrapolating North Kivu's 1.64 would give a +4 increment near 3,700 — that is my `hi90`, not my median.

## 6. DRC — CFR / deaths (arithmetic)

Marginal (weekly) reported deaths ÷ weekly reported cases: **50.0%** (to 08-02), **52.5%**, **57.3%** (peak, to 08-16), **53.6%**, **52.3%** (to 08-30), and **44.6%** on the matched six days to 09-05 (225/504) or **≈45.6%** for the estimated week to 09-06 (261/572). Pooled: last two weeks (270+261)/(516+572) = 531/1,088 = **48.8%**; last three weeks 833/1,651 = **50.5%**.

Provincial marginal CFR on the six days: **Ituri 124/310 = 40.0%** (against 186/361 = 51.5% the week before; pooled over the two weeks 310/671 = 46.2%); **North Kivu 93/164 = 56.7%** (cumulative 65.9%); **Haut-Uélé 8/27 = 29.6%** (cumulative 42.2%).

**Mix drivers, in both directions.**
*Upward:* North Kivu's share of national cases rose from 21.9% to 32.5% and it carries by far the highest lethality — INSP's key messages for 09-03 and 09-04 name it the province with the highest lethality of the six, at 66% (`context_summary.json` l. 16847). Its beds are over-saturated at 115%, only 33% of expected rings open, patients abscond, and 82 of its 93 deaths in the window were found post-mortem. Community deaths are **76.0%** of all confirmed deaths (§4.5), so a third of new confirmations are people already dead.
*Downward:* Ituri's marginal CFR fell to 40.0% and its cumulative CFR (45.0%) is the lowest of the large provinces; intra-CTE deaths fell from ~15/day to 9/day; Ituri discharged 18–28 recoveries a day and recoveries went 1,383 (08-30) → **1,548 (09-05)**, i.e. 165 in six days ≈ **193/week**, up from ~165/week; Ituri bed occupancy has slack (44–58%); 96% of Ituri inpatients receive food support. The **cumulative CFR turned down** (48.36% → 48.08%), which is the arithmetic signature of a sustained lower marginal rate.

I take marginal CFRs of **0.475, 0.470, 0.465, 0.460**. The 0.475 at +1 sits above the observed 45.6% for three reasons: one quarter of deaths are lagged intra-CTE deaths that resolve against the higher-incidence week just past (§4.5); North Kivu's rising share mechanically pushes the national mix up (a 32.5% North Kivu weight at 56.7% plus 61.5% Ituri at 42% plus 6% periphery at 30% gives 0.325×0.567 + 0.615×0.420 + 0.060×0.300 = 0.184 + 0.258 + 0.018 = **0.460**, so 0.475 also carries a small lag allowance on top of the pure mix); and 30 unswabbed bodies in one day suppress the observed death count more than the case count. The subsequent easing to 0.460 tracks Ituri's improving case management and the falling cumulative CFR.

638 × 0.475 = 303; 563 × 0.470 = 265; 554 × 0.465 = 258; 543 × 0.460 = 250.

**Median new deaths: 303, 265, 258, 250.** Cumulative: 3,175 → **3,478 / 3,743 / 4,001 / 4,251**.

Cross-check against the death series in its own right: weekly deaths 367 → 302 → 270 → ≈261 (ratios 0.823, 0.894, 0.967 — a decelerating decline). My path in 7-day-equivalent terms is 303 × 7/8 = 265, then 265, 258, 250 → ratios against 261 of 1.015, 1.000, 0.974, 0.969, i.e. deaths plateau near 250–265/week. That is a slightly *slower* decline than deaths have shown, which is the correct conservative direction given the lagged quarter of the series and North Kivu's rising weight.

Implied cumulative reported CFR: 3,478/7,242 = **48.02%**; 3,743/7,805 = **47.96%**; 4,001/8,359 = **47.86%**; 4,251/8,902 = **47.75%** — a slow continuation of the turn just observed (48.36% → 48.08%), at −0.06, −0.10, −0.11 pp/week. Bounded above by the resolved-outcome ratio 3,175/(3,175 + 1,548) = **67.2%** and below by the lowest marginal rate observed since July (44.6%).

## 7. Interval construction

Bands are placed on the **cumulative increment** from the anchor, so cumulative ≥ anchor by construction, and the median cumulative path is exactly anchor + running sum of the "new" medians:
6,604 + 638 = 7,242; + 563 = 7,805; + 554 = 8,359; + 543 = 8,902 ✓
3,175 + 303 = 3,478; + 265 = 3,743; + 258 = 4,001; + 250 = 4,251 ✓

Cumulative bounds are quantiles of the **total** increment, not sums of per-week bounds (summing bounds would over-widen). I parameterise scenarios by a sustained weekly factor *r* applied to the estimated current weekly level of 572, plus the fixed Sunday-09-06 term of 68: T(r) = 68 + 572·(r + r² + r³ + r⁴).

| r | T(r) at +4 | scenario |
|---|---|---|
| 0.75 | 1,241 | |
| **0.82** | **~1,450** | **lo90**: post-peak collapse — Ituri's 0.80–0.90 trend reasserting, North Kivu contained once Matanda opens, Haut-Uélé continuing to ease; or a reporting interruption |
| 0.85 | 1,617 | |
| 0.90 | 1,838 | the resumed-decline scenario I would have made the median a week ago |
| **0.925** | **~1,900** | **lo50**: Ituri resumes ~0.92 and North Kivu's rise proves to be a one-off surfacing of old chains |
| 0.976 | ~2,220 | the five-week log-linear fit, sustained |
| **0.99** | **2,298** | **median** (provincial build gives 2,325; top-down gives 2,272) |
| 1.00 | 2,356 | |
| **1.07** | **~2,730** | **hi50**: North Kivu holds ~1.15/week for a further two weeks and Ituri goes flat rather than declining |
| 1.15 | 3,353 | |
| **1.18 + dump** | **~3,750** | **hi90**: North Kivu becomes a second full urban epidemic in the Butembo–Katwa–Beni corridor, Haut-Uélé re-accelerates on the Isiro–Pawa axis, the 30-bodies-unswabbed backlog is recovered, and/or another 272-scale database integration lands |

**Case grid (cumulative increment from 6,604):**

| h | median | lo50 | hi50 | lo90 | hi90 |
|---|---|---|---|---|---|
| +1 | 638 | 560 | 725 | 470 | 880 |
| +2 | 1,201 | 1,076 | 1,346 | 891 | 1,621 |
| +3 | 1,755 | 1,541 | 2,001 | 1,221 | 2,451 |
| +4 | 2,298 | 1,901 | 2,731 | 1,450 | 3,751 |

90% cumulative-case widths: 410 → 730 → 1,230 → 2,300. 50% widths: 165 → 270 → 460 → 830. "New"-row 90% widths: 410 → 475 → 580 → 680; 50%: 165 → 195 → 245 → 290. All monotonically widening. The +1 "new" band of 470–880 over 8 days corresponds to 58.8–110.0 cases/day against a recent daily range of 56–96 and observed 8-day increments of 586 (08-23→08-30) and 635 (08-16→08-24) — wide enough for one window of daily noise plus a partial dump, and its lower end requires an immediate return to a ~0.80/week decline.

Death bands compound case uncertainty with a marginal-CFR range of **~0.40–0.58** applied corner-to-corner (against an observed weekly range of 44.6–57.3% over the last six weeks, Ituri's marginal 40.0%, North Kivu's marginal 56.7% and its cumulative 65.9%), plus an extra death-only stream in the upper tail for the unswabbed-body backlog. 90% cumulative-death widths: 300 → 545 → 895 → 1,555; 50%: 121 → 205 → 340 → 565. "New"-row 90%: 300 → 335 → 390 → 440; 50%: 121 → 140 → 170 → 195.

Implied cumulative CFR at the band corners, pairing lo-with-lo and hi-with-hi (weekly case and death errors are strongly correlated):
+1 47.70–49.10%, +2 47.36–49.79%, +3 47.03–50.52%, +4 46.80–51.42%. The whole grid lies in **46.8% – 51.4%**, straddling the anchor's 48.08%, inside the observed marginal range of 44.6–57.3%, and far below the resolved-outcome ratio of 67.2%. Mismatched corners (lo deaths with hi cases → 36.4%) are *not* intended as joint scenarios and fall below anything observed since June.

**Intervals are materially wider than last round's** at every horizon (+1 case 90% width 410 against 320; +4 2,300 against 1,750). That is deliberate and is the main methodological change of this round. Last round I narrowed the bands on the strength of two consecutive weekly declines pointing the same way; the third week pointed the other way. The justification for widening now is that the two largest provinces are moving in **opposite** directions with roughly equal force (Ituri ×0.978, North Kivu ×1.640), so the national aggregate is a difference of two large trends rather than one trend plus noise, and small errors in either provincial rate produce large national errors. Additional width comes from: WHO still 13 days behind the anchor with no independent reconciliation of either of the last two weeks; alert throughput up 15–40%, so part of the rise is ascertainment I cannot separate from incidence; 30 unswabbed bodies in a single day, an unquantified suppression that could reverse; ring opening collapsed to 29–33% in both major provinces; and North Kivu's positivity doubling being based on only three Africa CDC lab days.

### Uganda

Outbreak declared over 2026-07-28; last confirmed case 2026-06-21; 0 contacts under follow-up with 821 of 831 contacts having completed 21-day follow-up; the MoH dashboard has not moved in **42 days**; WHO SR15 (data as of 08-23) records **38 consecutive days without a new confirmed case** since the last patient was discharged on 16 July, all contacts completed with no further cases, status **"controlled"**, and 20 confirmed cases / 2 confirmed deaths plus **1 probable case and 1 probable death** (21 cases, 3 deaths, CFR 14.3%). I forecast the **confirmed** series, so the anchor is 20 / 2; the probable pair is noted and enters only the death upper tail. Median **0** new cases and 0 new deaths at every horizon; cumulative frozen at **20 / 2**. The entire forecast lives in the upper tail as a **re-introduction hazard**.

Hazard estimate from in-repo data. `numerical_data_uganda_cases.csv` records `0,20` for every day from 2026-06-22 to 2026-07-28 and the dashboard has not moved since, giving **79 consecutive days (11.29 weeks) of zeros** from 2026-06-21 to forecast_date. Two estimators:
- Jeffreys/Gamma(0.5, 11.29) posterior on 0 events: mean 0.5/11.29 = **4.4%/week**; median ≈ 0.2275/11.29 = **2.0%/week**.
- Rate-ratio: in its first ~5 weeks Uganda imported 15 cases while DRC's cumulative reached 1,048 (≈1.4%). Since 06-21 DRC has added 6,604 − 1,048 = **5,556** cases; at 1.4% that predicts ~78 importations against **0 observed**, so the effective import ratio has collapsed by >98%.

I hold **≈4.0%/week**, unchanged from last round, as the net of two offsetting moves: another week of zeros and fully closed contact follow-up push the hazard down, but **the growth engine of the DRC outbreak has moved to North Kivu**, whose Butembo–Beni–Kasindi corridor sits directly on the Ugandan border, and Uganda's June importation came via a **truck driver on the DRC–Uganda international route** — precisely that channel. WHO SR15 continues to judge Uganda exposed through sustained population movement from eastern DRC, including trucking routes and possible informal movement linked to border closures.

At 0.71 / 1.71 / 2.71 / 3.71 weeks beyond forecast_date, P(no confirmed case) = exp(−0.04 t) ≈ **0.972 / 0.934 / 0.897 / 0.862** — all comfortably above 0.75, so the 25th *and* 75th percentiles are both 0 at every horizon. That is the calibrated answer, not a degenerate one. P(≥1 importation) = 2.8% / 6.6% / 10.3% / 13.8%.

The 95th percentile is set from that hazard times Uganda's own cluster experience (15 imported → 5 local, ≈0.33 secondary cases per importation, with a fat tail — the May Kampala cluster produced four health-worker cases). Cumulative case hi90 = **21 / 22 / 23 / 24**; "new" case hi90 = 1 / 1 / 2 / 2. At +1 the strict 95th percentile is 20 (P(0) = 0.972 > 0.95); I publish 21 because the hazard estimate is itself uncertain and a near-zero median must not collapse the upper bound to zero. Death hi90 tracks Uganda's observed confirmed CFR of 2/20 = 10.0% with room for a pre-admission community death: cumulative **2 / 3 / 3 / 4**, i.e. 4/24 = 16.7% at the +4 corner — above Uganda's 10% but close to WHO's confirmed-plus-probable 3/21 = **14.3%**, and defensible at a 95th percentile because importations are detected late. At +1 a death requires both an importation and a fatal outcome, a joint probability under 1.5%, so cumulative deaths hi90 stays at 2.

Uganda's hi90 numbers are unchanged from the prior round at each horizon despite horizons being seven days longer, because the extra week of zeros offsets the longer window and the North Kivu shift. Integer granularity makes the Uganda bands non-decreasing rather than strictly widening; that is the tightest widening achievable on integers.

## 8. Scoring the prior round

`forecasts/numbers/2026-09-01.csv` horizon +1 targeted **2026-09-06** from anchor 08-30 (7 days). The repo ends at 09-05, so six of the seven days are realised: **cases +504, deaths +225** (cumulative 6,604 / 3,175). Adding the estimated Sunday-09-06 terms of §4.2 gives an estimated realisation of **+572 cases / +261 deaths** (cumulative ≈6,672 / ≈3,211).

| target | prior median | prior 50% | prior 90% | realised (6 d) | est. full week | verdict |
|---|---|---|---|---|---|---|
| DRC new cases, 08-31→09-06 | 475 | 415–545 | 345–665 | **504** | **≈572** | **above hi50**, inside 90% |
| DRC cases cumulative 09-06 | 6,575 | 6,515–6,645 | 6,445–6,765 | **6,604** | **≈6,672** | **above hi50**, inside 90% |
| DRC new deaths, 08-31→09-06 | 252 | 210–300 | 170–390 | **225** | **≈261** | **inside 50%**, near median |
| DRC deaths cumulative 09-06 | 3,202 | 3,160–3,250 | 3,120–3,340 | **3,175** | **≈3,211** | **inside 50%**, near median |
| Uganda cases / deaths cumulative | 20 / 2 | 20 / 2 | 20–22 / 2–3 | **20 / 2** | 20 / 2 | on median |
| Marginal CFR call (0.531 for +1) | — | — | — | 225/504 = **44.6%** | ≈45.6% | **~7.5 pp too high** |

So the round failed **low on cases** (by roughly 20% at +1, landing above `hi50` but inside the 90% band) and was **good on deaths** — but for the wrong reason: the case under-shoot and the CFR over-shoot cancelled almost exactly (475 × 0.531 = 252 against 572 × 0.456 = 261). Two distinct errors:

1. **I extrapolated a two-week national decline without checking whether it was provincially uniform.** It was not. Ituri had declined 0.803 then 0.907; North Kivu had gone 112 → 121 → 108, i.e. flat, and I described it as "genuinely ambiguous" and held it flat as "the least-committal reading". WHO SR15 — screened into the repo on 09-05, four days after I filed — had already measured North Kivu at **+32.5%** over 21 days. Holding a province flat is not least-committal when an independent source says it is growing a third faster; the least-committal reading of a *rising* series is a *rising* projection. Had I put North Kivu at 1.20 and Ituri at 0.96, the build would have given 338 + 130 + 39 + 4 = 511, against 572 realised — still low, but by 11% rather than 20%.
2. **I ignored the death-composition shift when setting the CFR.** I noted that community deaths had risen to 63.3% of confirmed deaths and read that as an upward pressure on the CFR. It is the opposite at the margin: as post-mortem community confirmations grow, the death series becomes more contemporaneous with the case series, so a *rising* case count immediately dilutes the marginal CFR instead of feeding it a week later. The community-death share went on to 76.0% and the marginal CFR fell 6.7 pp. §4.5 and §6 now treat the lag structure explicitly, weighting only the 24% intra-CTE component as lagged.

**Round-by-round bias record:** 07-28, 08-04, 08-11 failed **low** (assumed plateau while the series ran hot); 08-18 failed **high** (accepted acceleration in the week the series turned); 08-25 failed **high** (damped the turn); 09-01 failed **low** (extrapolated the turn). The pattern is unchanged and now six rounds long: **I lag the true inflection by about one round, and my errors are largest when I let one aggregate trend stand in for a heterogeneous set of provincial ones.** The response this round is not to guess the next inflection but to (a) build strictly bottom-up from provincial rates that each match their own observed direction, (b) set the national median to a near-plateau, which is what a difference of two opposing large trends actually implies, and (c) widen the bands rather than narrow them, since the aggregate is now structurally harder to forecast than it was when one province supplied 82% of cases.

## 9. Key assumptions

- INSP keeps publishing daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28-29 Jul; consolidated totals absorbed every gap, so gaps shift timing not level. The repo's extraction pipeline, which was column-shifting rows as recently as last round, has now been repaired for 08-23 through 08-30 and produced eight clean days to 09-05; I assume it stays clean, and that the still-broken 08-05/06 and 08-12–14 rows continue not to matter because consolidated cumulatives absorb them.
- **6,604 / 3,175 belongs to reporting day 2026-09-05** (SitRep N°114), verified three ways: the CSV row, the metadata `latest_value`, and the sitrep narrative, plus an exact provincial case reconciliation and an exact daily closure over the six days.
- **The reporting week ending 2026-09-06 is 6/7 observed.** The Sunday-09-06 estimate of 68 cases / 36 deaths rests on a day-of-week factor of 0.812 estimated from only three prior Sundays; if Sunday 09-06 comes in at, say, 45 or 95, the +1 median is wrong by ±25 in either direction, which is well inside the 50% band (165 wide).
- Haut-Uélé, Tshopo, Bas Uélé and South Kivu continue to be counted **inside** the national total as they are at the anchor.
- South Kivu contributes nothing (last case 29 May 2026; excluded by WHO SR15 from the provinces with active transmission; transmitted no data at all for 09-03).
- Positive re-samplings continue to be excluded from "new confirmed cases" (INSP has flagged them explicitly for Haut-Uélé).
- No licensed vaccine or therapeutic becomes available inside the window. `pharma_summary.json` records PARTNERS (MBP134 + remdesivir, **60 participants**, 40 at CTE CME and 20 at CTE Elikya), EBO-PEP, Oxford's Phase I ChAdOx1 BDBV in **50 healthy adults** in the UK and Canada (first participant 24 July), and Moderna's mRNA-1469 Phase 1 in Canada from 4 August. **620,000 ChAdOx1 BDBV doses are stockpiled at the Serum Institute of India, of which only 4,000 are investigational doses supplied for clinical evaluation** — a stockpile is not a deployment, and nothing here can bend a ~570-case/week curve inside four weeks.
- The Matanda CTE (North Kivu), the Isiro CTE (Haut-Uélé), the Tshopo large-capacity CTE and the Bambu/Nizi extensions all remain under construction or delayed at the anchor; I assume none opens early enough to change the +1 or +2 weeks materially.
- Uganda's border measures and point-of-entry screening remain in place; nothing in `npi_summary.json` records their lifting after the end-of-outbreak declaration.
- The medevacked case in Europe stays excluded (France, 50 days since discharge, episode over).

## 10. Where the data were too thin for a defensible forecast

- **Whether North Kivu's 1.64 six-day ratio is a new growth phase or a one-off surfacing.** This is the single biggest uncertainty in the round and it drives the whole band. The evidence that it is real is strong but thin in one respect: the positivity doubling rests on only **three** Africa CDC laboratory days (09-02, 09-03, 09-04); `npi_summary.json` carries no North Kivu lab line for 08-31, 09-01 or 09-05. A province supplying a third of national cases is being tracked on three data points.
- **No WHO weekly newer than SR15 (data as of 2026-08-23).** WHO is 13 days behind the anchor. Neither the declining week to 08-30 nor the rising week to 09-06 has an independent weekly reconciliation, and WHO's published judgement ("has not entered a clear declining phase") predates both. This is why the +2…+4 bands are wide.
- **Alert throughput rose 15–40% while cases rose 10%.** I cannot separate improved ascertainment from higher incidence at the national level. The Ituri and North Kivu positivity series let me rule testing scale-up out as the *North Kivu* driver, but not as a contributor nationally.
- **Post-mortem swab refusals are an unquantified downward bias with a fat reversal tail.** 30 bodies unswabbed in Ituri on 09-05 against 7 the day before, at a moment when 76% of confirmed deaths are ascertained post-mortem. I cannot convert bodies-not-swabbed into confirmations-not-made, so this sits in the interval rather than the median.
- **The Sunday-09-06 estimate.** Three prior Sundays is a thin basis for the day-of-week factor, and it carries directly into the +1 median.
- **Sub-national forecasts.** I used the provincial decomposition to build the national path but publish no provincial numbers. **366 Ituri treatment-centre deaths remain unallocated by health zone at 09-05** (WHO independently counts 250 unassigned as of 08-23), Bas Uélé has four cases across three zones, and Tshopo's provincial data have repeatedly been flagged as under revision.
- **Provincial death reconciliation closes to within 1** (3,174 vs 3,175), most likely a Tshopo 8 → 9 move; cases close exactly.
- **Suspected/probable cases.** The suspected series in `DRC_numerical_data_daily.csv` is non-monotonic and definitionally unstable; `national_cumulative_suspected_deaths` has been empty since 11 July and `national_cumulative_suspected_cases` / `..._under_investigation` since 04 August. Not forecast.
- **Uganda's central path** carries essentially no information beyond "zero, and the outbreak is closed". The published upper bounds are a stated importation hazard, not an extrapolation, and should be read as such. The dashboard has been static for **42 days**, so I cannot distinguish "no cases" from "no updates" — though WHO SR15's independent confirmation of 38 case-free days as of 23 August makes the former far more likely.
- **True incidence and true CFR.** With 76.0% of the window's confirmed deaths ascertained post-mortem in the community, 30 bodies unswabbable in a single day, 19 refusals of isolation, IPC ring opening at 29–30% in Ituri and 33% in North Kivu, Mandima with no IPC inputs at all, 2,581 refusals of screening and 2,998 refusals of handwashing at Ituri points of entry driven by poisoning rumours, one of eleven Ituri strategic crossings functional, and confirmed patients absconding in Katwa and refusing transfer in Lubero, reported counts are a lower bound on infections and the reported CFR (48.08% cumulative; 67.2% among resolved outcomes) is inflated by death-biased ascertainment. Only the *reported* series is forecast.
