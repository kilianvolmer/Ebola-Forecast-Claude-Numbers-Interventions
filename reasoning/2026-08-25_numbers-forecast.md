# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC; Uganda closed but retained)

**forecast_date:** 2026-08-25 (Tuesday; from the run context, no clock available)
**Output CSV:** `forecasts/numbers/2026-08-25.csv` (first run for this date — no `_v*` suffix)
**Prior companions:** `reasoning/2026-08-18_numbers-forecast.md` + `forecasts/numbers/2026-08-18.csv`, and the 2026-08-11 / 08-04 / 07-28 rounds. Used as priors and scored in §8, not copied. Schema, column names and row structure identical to all four prior rounds.

Basis: **reported laboratory-confirmed** cases and confirmed deaths (the INSP / WHO / Africa CDC headline series). Suspected and probable cases are excluded. This forecasts *reported counts* only — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline change from the prior round: the upward break has stalled and the first genuine decline signal has appeared.** The trailing 7-day confirmed-case total peaked at **656 on 2026-08-17** and fell to **569 on 08-22**; Ituri test positivity fell from 30.9% (08-15) to 15.9–20.2% (08-21/22) on *rising* sample volume (248 → 389/day); WHO's own 21-day comparison in SR14 is only **+7.4% cases and +2.7% deaths**. I therefore replace the prior round's damped-**growth** median with a **plateau-just-past-peak, mild-decline** median (~0.95–0.96/week), and hold the marginal CFR at ~0.54 falling to 0.52. This is the first round in which I impose a turning point, and I do it only because four independent indicators moved together (§5.3).

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series, 2026-05-14 → last row `DRC,2026-08-22,2642,,1200,...`. Rows 08-16, 08-18, 08-21, 08-22 are column-shifted / incomplete (§4.1) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance and the extraction faults: `insp_fallback` for **2026-08-22** → SitRep **N°0100** (`insp.cd/sitrep-n0100-mvebdb-22-08-2026/`, only 2 of 7 grid indicators found); `insp_gap_fallbacks` for 08-16 (N°094), 08-18 (N°096), 08-21 (N°099), 08-22 (N°0100) each with only `confirmed_cases` + `recovered_cases` recovered, and the still-uncorrected 08-05 (N°083) / 08-06 (N°084) / 08-12–14 (N°090–092) failures. GitHub column feeds stop at **2026-08-20** (cases 5375, deaths 2557, recovered 1167) |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 723, narrative through reporting day **2026-08-22**, SitRep N°0100); Ituri (l. 1446); North Kivu (l. 4460); Haut-Uélé (l. 12092); Tshopo (l. 12467); Bas Uélé (l. 14073); Uganda (l. 3234-3242, `"status": "ended"`); health-zone records for Bunia (l. 2995), Rwampara (l. 2462), Nizi (l. 6155), Katwa (l. 5301), Butembo (l. 4853), Beni (l. 8119), Isiro (l. 13485), Mabalako (l. 14126) etc. |
| `data/spread-summaries/screened_reports.json` | Newest documents in repo: INSP reports for **2026-08-16 … 2026-08-22** (screened 08-21 → 08-24); AfroWHO **2026-08-16** = external situation report **14**; Africa CDC **2026-08-16** = brief **No. 91** |
| `data/npi-summaries/npi_summary.json` | Laboratory volume and positivity (l. 2506); alerts (l. 588); contact follow-up (l. 1310); safe burials (l. 1918, 10555); case-management saturation (l. 3437); bed capacity / occupancy (l. 4280); points of entry (l. 5451); decontamination / IPC rings (l. 6405, 10182); community feedback (l. 6755, 7551); strikes and non-payment (l. 13073); IPC briefings (l. 2959, 10899) — all through 22 August 2026 |
| `data/pharma-summaries/pharma_summary.json` | Bed capacity and occupancy series (l. 927, 1635); Haut-Uélé CTE insufficiency and Isiro/Wamba over-occupancy (l. 4219); Ituri CTE saturation (l. 3985, 4366); PARTNERS trial now **60 participants** (l. 3886); EBO-PEP (l. 4093); Tshopo safe-blood gap (l. 3167) |
| `data/context-summaries/context_summary.json` | Contact-follow-up denominators (l. 4631); unallocated Ituri CTE deaths (l. 3987, 12277); absconding and isolation refusals (l. 8335); screening refusals (l. 8838); strikes / non-payment (l. 13073, 19869); occupancy (l. 11033); community-death share (l. 19721); provincial CFRs (l. 15541); Haut-Uélé weakness (l. 20224); Tshopo constraints (l. 20581); ambulance gaps (l. 10001); community engagement coverage (l. 16350) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` + `..._numerical_values.csv` + `..._metadata.json` | Uganda series ends **2026-07-28**; dashboard `as_of` 2026-07-28, **"Updated 28 days ago"**; 20 confirmed cases, 2 deaths, 18 recoveries, 0 admissions, **0 contacts under follow-up**, 831 contacts listed / 821 completed 21 d, 3,525 tested, 5,465 travellers screened |

Latest authoritative report in repo: **INSP SitRep N°0100, reporting day 2026-08-22**. Latest WHO weekly: **external situation report 14, data as of 2026-08-16** — a real improvement on the prior round, where WHO was 13 days stale; WHO now independently validates the level six days behind my anchor. Latest Africa CDC: **brief No. 91, reporting date 2026-08-16**.

## 2. Reporting-week convention (re-verified)

2026-01-01 is a Thursday (2024-01-01 Mon; +2 for leap 2024 → Wed 2025; +1 → Thu 2026). Day-of-year for 2026-08-30 = 31+28+31+30+31+30+31+30 = 242; (242−1) mod 7 = 241 mod 7 = 3; Thu+3 = **Sunday** ✓. doy(08-25) = 237, 236 mod 7 = 5 → Thu+5 = **Tuesday** ✓ (matches the run context). doy(09-20) = 263, 262 mod 7 = 3 → **Sunday** ✓.

Independently confirmed by the WHO AFRO ladder: SR11 data as of **07-26**, SR12 **08-02**, SR13 **08-09** (implied — SR14 quotes the previous CFR as 45.9%, which is the 08-09 value), SR14 **08-16**. A strict Sunday ladder.

Next four Sunday week-endings **on/after** forecast_date 2026-08-25: **2026-08-30 (+1), 2026-09-06 (+2), 2026-09-13 (+3), 2026-09-20 (+4)**. Note 2026-08-23 falls *before* the round date and is therefore not a horizon; it enters the +1 increment instead.

`days_from_anchor`: DRC 8 / 15 / 22 / 29; Uganda 33 / 40 / 47 / 54. Horizon +0 = `anchor_date`, so cumulative = anchor + running sum of the "new" medians (verified in §7). The DRC `+1` "new" row is an **8-day** increment (08-23 → 08-30); `+2`…`+4` are clean 7-day weeks. Prior rounds used the same convention.

## 3. Anchors

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-08-22** | **5,514** | **2,642** | INSP SitRep N°0100, reporting day 22 August 2026, via `spread_summary.json` l. 723. Deaths 2,642 also appear (mislabelled) in the `national_cumulative_confirmed_cases` cell of the CSV's 08-22 row and in `..._metadata.json` `insp_fallback`; **cases 5,514 are not in the CSV at all** and come from the sitrep narrative |
| Uganda | **2026-07-28** | **20** | **2** | `numerical_data_uganda_numerical_values.csv` row 2026-07-28 (MoH dashboard as-of date), `..._metadata.json` "Updated 28 days ago"; re-confirmed by `spread_summary.json` l. 3242 (Africa CDC retains 20 / 2 / 18 recoveries as historical totals) |

**Provincial reconciliation of the DRC anchor** (all from `spread_summary.json`, reporting day 2026-08-22):
Cases: Ituri 4,607 + North Kivu 714 + Haut-Uélé 173 + Tshopo 15 + South Kivu 3 + Bas Uélé 2 = **5,514** ✓ exact.
Deaths: Ituri 2,065 + North Kivu 490 + Haut-Uélé 77 + Tshopo 8 + South Kivu 1 + Bas Uélé 1 = **2,642** ✓ exact.
(Tshopo 8 deaths is recovered from the provincial CFR of **53.3%** printed for 08-20 in `context_summary.json` l. 15541: 8/15 = 53.33%; South Kivu 33.3% = 1/3; Bas Uélé 1 death of 2 cases, `spread_summary.json` l. 14073.)
Anchor CFR: 2,642 / 5,514 = **47.91%** — matches the 47.9% printed by INSP ✓. Ituri share 4,607/5,514 = 83.55%, matching INSP's printed 83.6% ✓.

**Independent WHO validation of the level.** WHO SR14 (data as of 08-16) gives **5,021 cases / 2,378 deaths, CFR 47.4%**, identical to INSP N°094 and to my 08-16 series point. WHO also reports 1,759 confirmed cases and 941 confirmed deaths in 27 Jul–16 Aug against 1,638 and 916 in the preceding 21 days. Both reproduce exactly from my cumulative-difference series: 5,021 − 3,262 = 1,759 ✓; 3,262 − 1,624 = 1,638 ✓; 2,378 − 1,437 = 941 ✓; 1,437 − 521 = 916 ✓. That is a full external audit of the arithmetic method used below.

**Scope.** DRC is the only country with active transmission — six affected provinces, **57 of 151 health zones** at 08-22 (up from 55 at 08-16), last confirmed case 2026-08-22. Uganda's MoH declared its outbreak over on 2026-07-28; `spread_summary.json` records Uganda `"status": "ended"`, last confirmed case 2026-06-21. I keep Uganda in the CSV with a **median of zero and cumulative frozen at 20 / 2**, for continuity with the four prior rounds and because the honest quantity there is a **re-introduction hazard**, which WHO rates high (§7). The medevacked aid worker in Europe (12 July) stays excluded as a recovered medevac-only case with no local transmission.

## 4. Reporting artefacts identified and how they were handled

**4.1 The pipeline column shifts flagged in the run context.** The CSV columns are `cases, deaths, recovered`. Resolution is forced by monotonicity plus the sitrep narratives:

| CSV row | as written | correct reading | evidence |
|---|---|---|---|
| 2026-08-06 | `5, 53, 3` | 4,120 / 1,887 / 810 | N°084 narrative; the literal row is a "new cases in 24 h" grid mis-scrape |
| 2026-08-12/13/14 | deaths 634 / 749 / 777, recovered 2,184 / 2,214 / 2,272 | deaths **2,184 / 2,214 / 2,272**, recovered unknown | N°090/091/092 narratives; deaths must lie between 2,128 (08-11) and 2,325 (08-15) |
| 2026-08-16 | `5021, (blank), 1061` | cases 5,021, deaths **2,378**, recovered 1,061 | labels correct as written; deaths from N°094 / WHO SR14 |
| 2026-08-18 | `5208, (blank), 2476` | cases 5,208, deaths **2,476**, recovered unknown | recovered was 1,091 on 08-17, so 2,476 cannot be recovered; N°096 confirms 2,476 deaths |
| 2026-08-21 | `2606, (blank), 5458` | cases **5,458**, deaths **2,606** | both columns shifted one place; N°099 confirms 5,458 / 2,606 |
| 2026-08-22 | `2642, (blank), 1200` | deaths **2,642**, recovered 1,200, **cases absent** | 2,606 → 2,642 (+36) and 1,167 → 1,200 (+33) are both monotone; N°0100 supplies the missing **cases 5,514** |

Anyone reading the CSV columns as labelled would compute an 84-case *fall* on 08-21 and a 2,816-case fall on 08-22. **All arithmetic below uses the sitrep-derived series**, cross-checked by the exact provincial reconciliation in §3 and by WHO SR14.

**4.2 08-22 is an incomplete reporting day, not a low-incidence day.** This is the single most important artefact this round, because it sits on the anchor. Five independent completeness indicators collapse on 08-22 and recover nothing:
- Ituri samples analysed **173** (08-22) against 389 (08-21), 344 (08-20), 307 (08-18) — `npi_summary.json` l. 2506.
- National alerts recorded **1,164** against 1,656 (08-21) and 1,588 (08-20) — l. 588.
- Ituri contact-follow-up denominator **6,940** against 13,629 (08-21) and 13,844 (08-20), with INSP stating **"eight health zones of Ituri not having transmitted contact follow-up data"** — l. 1310; national denominator 17,127 against 23,492 — `context_summary.json` l. 4631.
- North Kivu IPC reporting covered only **7 of 12** health zones — l. 7843/14673.
- Haut-Uélé point-of-entry reporting completeness fell to **45%** (five of 11 reports) — l. 20224.

So the reported 55/56 new cases on 08-22 (Ituri 35) understate the day. Complete-day mean for 08-17…08-21 is (84+103+82+85+83)/5 = 437/5 = **87.4**; I impute **85** for 08-22, i.e. a shortfall of **29 cases** and ~**9 deaths** that will surface in later cumulatives. That catch-up is carried explicitly inside the +1 increment (§5.6) — it is *not* removed from the anchor, which stays at the published 5,514 / 2,642.

**4.3 Testing volume rose while positivity fell** — the opposite of last round. Ituri samples/positives: 336/93 = 27.7% (08-14), 288/89 = 30.9% (08-15), 248/63 = 25.4% (08-16), 287/52 = 18.1% (08-17), 307/82 = 26.7% (08-18), 265/56 = 21.1% (08-19), 344/63 = 18.3% (08-20), 389/62 = **15.9% (08-21)**, 173/35 = 20.2% (08-22). Seven-day pooled 413/2,013 = **20.5%**, against a ~25–31% level in the preceding fortnight. North Kivu 11.4–15.8%; Haut-Uélé 25–53% on 11–30 samples (tiny denominators). Falling positivity on rising volume is the cleanest available evidence that the *underlying* signal, not just the count, has turned.

**4.4 Retrospective additions continue, small.** Tshopo's cumulative was harmonised upward by 1 on 08-19 (14 → 15) and Haut-Uélé by 1 on 08-22 (so the cumulative rises 56 while 55 new cases are reported). Reported-new vs cumulative-difference therefore diverge by 1 on 08-19 (81 vs 82) and by 1 on 08-22 (55 vs 56). **I use cumulative differences throughout** — they are what a cumulative forecast is scored against.

**4.5 Unallocated deaths grew.** Ituri carries **206 (08-19: 187) → 223 → 233** treatment-centre deaths still "to be allocated" by health zone (`context_summary.json` l. 3987, 12277). They sit inside the national total, so they do not bias national arithmetic, but they cap any provincial death split.

**4.6 Right-truncation.** Two days (08-23, 08-24) are unobserved at the round date, and Sunday 08-23 completes the week ending 08-23. I estimate that day rather than assume it away (§5.4).

**4.7 Weekend dip persists.** Sundays: 07-26 62, 08-02 54, 08-09 87, 08-16 76. Ratios to the preceding Monday-Saturday daily mean: 62/84.2 = 0.736 (de-dumped), 54/81.0 = 0.667, 87/82.0 = 1.061, 76/94.0 = 0.809; mean **0.818**. The observed 08-17…08-22 window is Monday-Saturday, i.e. the *high* six days, so naïve ×7/6 scaling would overstate the week.

## 5. DRC — case dynamics (arithmetic)

### 5.1 The daily series since the last anchor (sitrep-derived, cumulative differences)

| day | SitRep | cum. cases | new | cum. deaths | new |
|---|---|---|---|---|---|
| 08-15 | N°093 | 4,945 | +102 | 2,325 | +53 |
| 08-16 | N°094 | 5,021 | +76 | 2,378 | +53 |
| 08-17 | N°095 | 5,105 | +84 | 2,420 | +42 |
| 08-18 | N°096 | 5,208 | +103 | 2,476 | +56 |
| 08-19 | N°097 | 5,290 | +82 | 2,516 | +40 |
| 08-20 | N°098 | 5,375 | +85 | 2,557 | +41 |
| 08-21 | N°099 | 5,458 | +83 | 2,606 | +49 |
| 08-22 | N°0100 | 5,514 | +56 *(incomplete, §4.2)* | 2,642 | +36 |

Sum 08-17…08-22 = 84+103+82+85+83+56 = **493** = 5,514 − 5,021 ✓. Deaths 42+56+40+41+49+36 = **264** = 2,642 − 2,378 ✓.

### 5.2 Weekly (Sunday-ending) national confirmed cases

| week ending | cum. cases | weekly new (raw) | de-dumped | ratio vs prev. |
|---|---|---|---|---|
| 07-05 | 1,624 | 317 | 317 | 1.224 |
| 07-12 | 1,963 | 339 | 339 | 1.069 |
| 07-19 | 2,423 | 460 | 460 | 1.357 |
| 07-26 | 3,262 | 839 | **567** (= 839 − 272 WHO retro) | 1.233 |
| 08-02 | 3,802 | 540 | 540 | **0.952** |
| 08-09 | 4,381 | 579 | 579 | 1.072 |
| 08-16 | 5,021 | **640** | 640 | **1.105** ← peak week |
| 08-23 | *~5,614 est.* | *~593* | *~593* | ***~0.927*** |

Estimate of the week ending 08-23 (§5.4): complete-basis 08-17…08-22 = 437 + 85 (imputed 08-22) = **522**, plus Sunday 08-23 ≈ 71 → **593**. On the reported basis (08-22 taken literally at 56) it would be 493 + 70 = 563, ratio 0.880. **The truth is between 0.88 and 0.93; both are declines.**

### 5.3 Four independent indicators that the epidemic has stopped growing

**(a) Trailing 7-day totals peaked and turned.** 651 (08-15), 640 (08-16), **656 (08-17, peak)**, 642 (08-18), 625 (08-19), 648 (08-20), 615 (08-21), 569 (08-22; 598 on the complete basis). Last round this same estimator was rising monotonically for eight consecutive days at 1.19/week; it has now rolled over.

**(b) Monday-Saturday, like-for-like** (removes the Sunday effect entirely): 07-27…08-01 = 486; 08-03…08-08 = 492 (×1.012); 08-10…08-15 = 564 (×1.146); 08-17…08-22 = **493 reported / 522 complete** (×0.874 / ×**0.926**).

**(c) Ituri test positivity fell ~20% relative on ~15% higher sample volume** (§4.3): 25–31% in the week to 08-16 → pooled **20.5%** in the week to 08-22, with the two highest-volume days (344 and 389 samples) returning the two lowest positivities (18.3%, 15.9%). This is the strongest signal because it is a ratio and therefore not driven by reporting completeness.

**(d) WHO's own 21-day comparison has nearly flattened.** SR14: 1,759 cases and 941 deaths in 27 Jul–16 Aug against 1,638 and 916 in the preceding 21 days — **+7.4% and +2.7%**, against +16.6% / +18.8% in SR12 and +24.3% / +38.2% in SR11. Deaths have essentially stopped growing at the three-week scale.

Supporting, non-case: Ituri bed occupancy is flat at **46–57% of 965 beds** across 08-18…08-22 with admissions (70–138/day) roughly matched by exits (87–129/day), against seven simultaneously saturated CTEs a week earlier; only Nizi and Bambu remain saturated for confirmed cases at 08-22. National contact follow-up **recovered to 84–85%** (Ituri 89.3% on 08-20, 87.6% on 08-21) even as denominators grew to 23,492. The community-death share of confirmed deaths fell to **43.9% (18 of 41) on 08-20** from 62–66% in mid-August — earlier detection of living cases, which mechanically lowers the marginal CFR.

**Counter-signals that keep me from a steep decline.** Geographic expansion has *not* stopped: **Viadana (Bas Uélé) newly affected 08-18** and **Mutwanga (North Kivu) 08-21**, taking 55 → 57 of 151 health zones in five days, and WHO SR14 states the outbreak "has not entered a clear declining phase", with the risk of further internal spread **very high**. Haut-Uélé is still rising (§5.5) with 61–78% contact follow-up, seven insufficiently equipped CTEs, Isiro at 120–216% occupancy for confirmed cases, no ambulance in Bas Uélé, and **five to six points of control on strike for non-payment** on 08-20…08-22. North Kivu holds a 68.6% provincial CFR at 81–99.5% bed occupancy. Absconding continues (14 escapes from Ituri CTEs on 08-21, ten of them at Sota for want of food); a burial team was chased with machetes at Kilo; 2,820 travellers (3%) refused screening in Ituri on 08-22; IPC ring opening in Ituri ran at only 24.6–32.7% of expected rings. There is still **no licensed vaccine** — `pharma_summary.json` records only PARTNERS (MBP134 + remdesivir; **60 participants**, 40 at CTE CME and 20 at CTE Elikya) and EBO-PEP. Sixty participants against ~600 cases/week cannot bend the curve inside four weeks.

### 5.4 Estimating the unobserved Sunday 08-23

Day-of-week ratio (§4.7) mean **0.818**, applied to the complete-basis 08-17…08-22 daily mean of 522/6 = 87.0 → **71.2**. Cross-check: Sunday levels 62 → 54 → 87 → 76, held roughly flat at a declining trend → ~72. I take **71**. Deaths equivalent: 0.818 × (273/6 = 45.5) ≈ **37**.

### 5.5 Provincial decomposition — the decisive read

Provincial cumulatives from the six province records; the 08-17→08-22 column is 6 days as reported.

| province | cum. 08-16 | cum. 08-22 | wk to 08-16 | 08-17→08-22 (6 d) | 7-d equiv. to 08-23 | direction |
|---|---|---|---|---|---|---|
| Ituri | 4,257 | **4,607** | **496** | 350 (378 complete) | ~**432** | **turning down, ×0.87** |
| North Kivu | 607 | **714** | 112 | 107 | ~**122** | flat-to-up, ×1.09 |
| Haut-Uélé | 139 | **173** | 26 | 34 | ~**38** | **rising, ×1.46** |
| Tshopo | 14 | **15** | ~1 | 1 (harmonisation) | ~**2** | quiescent |
| Bas Uélé | 1 | **2** | 1 | 1 (Viadana, 08-18) | ~**2** | new zone, tiny |
| South Kivu | 3 | **3** | 0 | 0 | **0** | closed |
| **total** | **5,021** ✓ | **5,514** ✓ | **640** ✓ | **493** ✓ | ~**596** | **flat-to-declining** |

Closure at the anchor is exact (§3), so the decomposition is reliable. Ituri's national share fell 84.8% → 84.4% → 84.3% → 84.1% → 83.9% → 83.8% → **83.6%** over 08-16…08-22 — the epicentre is now shrinking *relative* to the rest as well as absolutely, with the residual growth in Haut-Uélé and North Kivu.

Forward province build (used to cross-check the top-down path):
- Ituri 432 × 0.95 / 0.94 / 0.93 / 0.92 → 410 / 385 / 358 / 330
- North Kivu 122 → 120 / 118 / 115 / 110 (flat; Mutwanga added, 206 beds ~85% full)
- Haut-Uélé 38 → 42 / 44 / 44 / 42 (Isiro cluster, no adequate CTE, 61–78% follow-up)
- Tshopo 2 / 2 / 2 / 2; Bas Uélé 2 / 2 / 2 / 2; South Kivu 0
- retrospective-harmonisation allowance +12/week
Sums: **588 / 563 / 533 / 498**.

### 5.6 Chosen central path

Top-down weekly factors **0.961, 0.956, 0.945, 0.942** applied to the 593 baseline of §5.2 — i.e. I accept the turn but damp it, because (i) the sharpest part of the apparent fall is the incomplete 08-22 (§4.2), (ii) two new health zones were added in the last five days, (iii) Haut-Uélé and North Kivu are not turning, (iv) response degradation (strikes, non-payment, absconding, 24.6% ring opening) argues against a fast decline, and (v) this series produced a down-week (0.952 to 08-02) and then two up-weeks, so one down-week is not proof of a trend.

- wk to 08-30: 593 × 0.961 = 570
- wk to 09-06: 570 × 0.956 = 545
- wk to 09-13: 545 × 0.945 = 515
- wk to 09-20: 515 × 0.942 = 485

These sit ~3% below the province build (588/563/533/498), which is the direction I want given (i) above is a genuine level effect and the build double-counts part of it.

**The +1 row is an 8-day increment** (08-23 → 08-30): the 08-22 catch-up **29** (§4.2) + Sunday 08-23 **71** (§5.4) + the week ending 08-30 **570** = **670**. Cross-check: 8 days × 84/day = 672 ✓ (complete-basis recent mean 87.4/day, declining ~1%/day).

Cumulative cases: 5,514 → **6,184 / 6,729 / 7,244 / 7,729**.

**Why not continued growth as the median.** The trailing-7 estimator that drove last round's growth call has rolled over; positivity fell on rising volume; WHO's 21-day growth is +7.4% for cases and +2.7% for deaths; Ituri's absolute weekly count and national share both fell; bed occupancy is flat at ~55%; contact follow-up recovered above 84%. Sustaining 1.10/week to +4 gives ~3,127 of new cases — that is my hi90 region, not my median.

**Why not a fast decline as the median.** Two new health zones in five days; Haut-Uélé up 46%; North Kivu flat with a 68.6% CFR; strikes at points of control; 233 Ituri deaths unallocated; WHO explicitly says the outbreak "has not entered a clear declining phase" and rates further internal spread very high; no vaccine. A sustained 0.80/week to +4 gives ~1,500 — that is my lo50/lo90 region.

## 6. DRC — CFR / deaths (arithmetic)

Cumulative reported CFR: 44.1% (07-26) → 44.9% (08-02) → 45.9% (08-09) → 47.4% (08-16) → **47.91% (08-22)**. Weekly increments +0.8, +1.0, +1.5, +0.5 pp (the last over six days) — **decelerating**.

Marginal (weekly) reported deaths ÷ weekly reported cases — raw, i.e. including retrospective additions, which is the correct operator for projecting *reported* cumulative deaths:

- to 08-02: 270/540 = 50.0%
- to 08-09: 304/579 = 52.5%
- to 08-16: 367/640 = **57.3%**
- 08-17→08-22 (6 d, reported): 264/493 = **53.5%**
- week to 08-23 (complete basis): (273 + 37)/593 = 310/593 = **52.3%**
- pooled last three weeks: (304 + 367 + 310)/(579 + 640 + 593) = 981/1,812 = **54.1%**

The marginal CFR has peaked with the cases and is easing. Mix reasons it stays high: **North Kivu at 68.6%** with ~20% of national weekly cases; **Haut-Uélé** with seven insufficiently equipped CTEs and Isiro over capacity; community deaths still 44–64% of confirmed deaths daily. Reasons it eases: the community-death share fell to 43.9% on 08-20; Ituri now detects far more living than deceased cases (45 alive vs 17 deaths on 08-21; 23 vs 12 on 08-22); Ituri bed occupancy is only ~55% of 965 beds; recoveries reached **1,200 at 08-22** (1,040 at 08-15, 1,061 at 08-16), i.e. ~160/week.

I take **0.54, 0.53, 0.52, 0.52** — the pooled recent value with a mild decline, and 0.54 rather than 0.52 for +1 because **deaths lag cases**: the +1 window resolves cases confirmed in the higher-incidence weeks to 08-16 and 08-23.

670 × 0.54 = 362 → 360; 545 × 0.53 = 289 → 290; 515 × 0.52 = 268 → 270; 485 × 0.52 = 252 → 250.

**Median new deaths: 360, 290, 270, 250.** Cross-check on +1: 8 days × 43/day + 9 catch-up = 353 ✓ (complete-basis observed mean 45.5/day, easing).
Cumulative: 2,642 → **3,002 / 3,292 / 3,562 / 3,812**.

Implied cumulative reported CFR: 3,002/6,184 = 48.55%; 3,292/6,729 = 48.92%; 3,562/7,244 = 49.17%; 3,812/7,729 = **49.32%** — extending the observed 44.1 → 44.9 → 45.9 → 47.4 → 47.9 trajectory at a decelerating +0.64, +0.37, +0.25, +0.15 pp/week, and bounded above by the resolved-outcome ratio 2,642/(2,642+1,200) = **68.8%**. Implied marginal CFRs on the median path are 53.7 / 53.2 / 52.4 / 51.5% — all inside the observed 50.0–57.3% band of the last five weeks.

## 7. Interval construction

Bands are placed on the **cumulative increment** from the anchor, so cumulative ≥ anchor by construction, and the median cumulative path is exactly anchor + running sum of the "new" medians:
5,514 + 670 = 6,184; + 545 = 6,729; + 515 = 7,244; + 485 = 7,729 ✓
2,642 + 360 = 3,002; + 290 = 3,292; + 270 = 3,562; + 250 = 3,812 ✓

Cumulative bounds are quantiles of the **total** increment, not sums of per-week bounds (summing bounds would over-widen). I parameterise scenarios by a sustained weekly factor *r* applied to the 593 baseline plus the fixed 100 of 08-23-plus-catch-up: T(r) = 100 + 593·(r + r² + r³ + r⁴).

- **lo90 at +4 = +1,120** ⇒ r ≈ 0.69 (T = 1,152 at r = 0.70) — a genuine post-peak collapse: Ituri's positivity fall proving to be the leading edge of a real break in transmission chains, Haut-Uélé's Isiro cluster closed, and/or a reporting interruption. Cumulative counts cannot fall, so this is a floor on the *increment*, not a decline in the total.
- **lo50 at +4 = +1,830** ⇒ r ≈ 0.877 (T = 1,841 at r = 0.88) — the decline consolidating at ~12%/week, i.e. the reported-basis reading of the last week (0.88) holding.
- **median +2,215** ⇒ r ≈ 0.955, the damped path of §5.6.
- **hi50 at +4 = +2,650** ⇒ r ≈ 1.03 (T = 2,655) — the turn proving to be an artefact of the incomplete 08-22 plus a low-volume weekend, and the plateau at ~600/week resuming, with Haut-Uélé and Bas Uélé compensating for Ituri.
- **hi90 at +4 = +3,520** ⇒ r ≈ 1.10 sustained (T = 3,127) **plus ~400 of harmonisation dumps** — Haut-Uélé/Bas Uélé/Tshopo becoming genuine second fronts along the Isiro–Gombari–Buta–Viadana axis while Bunia and Katwa re-accelerate, and/or another 272-scale database integration. The upper tail is deliberately right-skewed: every large artefact of this outbreak has pushed reported counts *up*, and the two most recent artefacts (the death-column swap, the incomplete 08-22) both corrupted the series *downward*.

90% cumulative-case widths: 430 → 880 → 1,550 → 2,400. 50% widths: 170 → 310 → 510 → 820. "New"-row 90% widths: 430 → 480 → 540 → 595; 50%: 170 → 195 → 215 → 235. All monotonically widening.

Death bands compound case uncertainty with a marginal-CFR range of ~0.50–0.575 applied corner-to-corner (against an observed weekly range of 50.0–57.3% over the last five weeks) and allow an extra death-only harmonisation stream. 90% cumulative-death widths: 280 → 570 → 960 → 1,430; 50%: 105 → 200 → 315 → 495. "New"-row 90%: 280 → 290 → 335 → 370; 50%: 105 → 115 → 125 → 135.

Implied cumulative CFR at the band corners, pairing lo-with-lo and hi-with-hi (weekly case and death errors are strongly correlated): +1 48.08–49.22%, +2 48.17–50.21%, +3 48.23–50.87%, +4 48.27–51.27%. The whole grid lies in **48.1% – 51.3%**, bounded below by the anchor 47.91% (the cumulative CFR has risen monotonically since June) and above by the recent marginal 52.3–57.3%. Mismatched corners (lo deaths with hi cases → 35.4%) are *not* intended as joint scenarios and fall below anything observed since 20 June.

Intervals are **narrower than the prior round's** on the case side (+4 90% width 2,400 against 3,900) and on the death side (1,430 against 2,085), for three reasons: (a) WHO SR14 now independently validates the level to 08-16, six days behind the anchor, against a 13-day gap last round, and reproduces my method exactly (§3); (b) a plateau/turn is intrinsically easier to pin than a growth rate — last round's three growth estimators disagreed by 1.09 vs 1.19, this round's decline estimators agree at 0.88–0.93; (c) the provincial decomposition closes exactly on both cases and deaths. They remain wide in absolute terms because the turn rests on one week, the anchor day itself is incomplete, and the repo cannot apportion the positivity fall between real transmission decline and shifting test-referral thresholds.

### Uganda

Outbreak declared over 2026-07-28; last confirmed case 2026-06-21; 0 contacts under follow-up with 821 of 831 contacts having completed 21-day follow-up; the MoH dashboard has not moved in **28 days**; Africa CDC retains 20 / 2 as historical totals only. Median **0** new cases and 0 new deaths at every horizon; cumulative frozen at **20 / 2**. The entire forecast lives in the upper tail as a **re-introduction hazard**.

Hazard estimate from in-repo data. Weekly new confirmed cases in `numerical_data_uganda_cases.csv` by Sunday week-ending: 1, 3, 5, 10, 0, 1, 0, 0, 0, 0, 0 — and, with the dashboard and Africa CDC both frozen at 20/2, **zero for 65 consecutive days (9.29 weeks)** from 2026-06-21 to forecast_date. Two estimators:
- Jeffreys/Gamma(0.5, 9.29) posterior on 0 events: mean 0.5/9.29 = **5.4%/week**; median ≈ 0.227/9.29 = **2.4%/week**.
- Rate-ratio test: in its first ~5 weeks Uganda imported 15 cases while DRC's cumulative reached 1,048 (≈1.4%). Since 06-21 DRC has added 5,514 − 1,048 = **4,466** cases; at 1.4% that predicts ~64 importations against **0 observed**, so the effective import ratio has collapsed by >98%.

I take **≈4.5%/week** — slightly below last round's 5% because another week of zeros has accrued, because WHO SR14 places **Ariwara and Adja (Ituri)** among the eight health zones with no confirmed case in 21 days, and because Ituri's incidence is now falling; but above the Jeffreys median because WHO states Uganda "remains at high risk of reintroduction because of the ongoing outbreak in the neighbouring Democratic Republic of the Congo", Mahagi remains affected, and the June importation came via a **truck driver on the DRC–Uganda international route**, a channel unaffected by the westward drift of the epidemic.

At 0.71 / 1.71 / 2.71 / 3.71 weeks beyond forecast_date, P(no confirmed case) = exp(−0.045 t) ≈ **0.968 / 0.926 / 0.885 / 0.846** — all comfortably above 0.75, so the 25th *and* 75th percentiles are both 0 at every horizon. That is the calibrated answer, not a degenerate one. P(≥1 importation) = 3.2% / 7.4% / 11.5% / 15.4%.

The 95th percentile is set from that hazard times Uganda's own cluster experience (15 imported → 5 local, ≈0.33 secondary cases per importation, with a fat tail — the May Kampala cluster produced four health-worker cases). Cumulative case hi90 = **21 / 22 / 23 / 24**; "new" case hi90 = 1 / 1 / 2 / 2. At +1 and +2 the strict 95th percentile is 20 (P(0) > 0.95 at +1; P(cum ≤ 21) ≈ 0.98 at +2); I publish 21 and 22 because the hazard estimate is itself uncertain and a near-zero median must not collapse the upper bound to zero. Death hi90 tracks Uganda's observed CFR of 2/20 = 10.0% with room for a pre-admission community death: cumulative **2 / 3 / 3 / 4**, i.e. 4/24 = 16.7% at the +4 corner — above Uganda's 10% but near WHO's confirmed-plus-probable 3/21 = 14.3%, and defensible at a 95th percentile given that importations are detected late. At +1 a death requires both an importation and a fatal outcome, a joint probability under 2%, so cumulative deaths hi90 stays at 2.

Uganda's hi90 is identical to the prior round's at each horizon *number* despite horizons being seven days longer, because the extra week of zeros and the quiescence of Ariwara/Adja offset the longer window. Integer granularity makes the Uganda bands non-decreasing rather than strictly widening; that is the tightest widening achievable on integers.

## 8. Scoring the prior round

`forecasts/numbers/2026-08-18.csv` horizon +1 targeted 2026-08-23 from anchor 08-15 (8 days). Realised, using the sitrep-derived series through 08-22 plus the estimated Sunday 08-23 (§5.4) and the 08-22 catch-up (§4.2): cases ≈ 5,514 + 29 + 71 − 4,945 = **~669** (reported basis ~640); deaths ≈ 2,642 + 9 + 37 − 2,325 = **~363** (reported basis ~354).

| target | prior median | prior 50% | prior 90% | **realised / est.** | verdict |
|---|---|---|---|---|---|
| DRC new cases, 08-16→08-23 | 785 | 665-900 | 480-1,090 | **~640-670** | **below lo50**, inside 90% |
| DRC cases cumulative 08-23 | 5,730 | 5,610-5,845 | 5,425-6,035 | **~5,585-5,614** | **below lo50**, inside 90% |
| DRC new deaths, 08-16→08-23 | 425 | 350-415* | 255-670 | **~354-363** | inside 50% (near lo50) |
| DRC deaths cumulative 08-23 | 2,750 | 2,675-2,825 | 2,580-2,995 | **~2,679-2,688** | at/just above lo50 |
| Uganda cases / deaths cumulative | 20 / 2 | 20 / 2 | 20-22 / 2-3 | **20 / 2** | on median |
| WHO 08-16 level (audit) | — | — | — | 5,021 / 2,378 = my series exactly | ✓ |

\* the prior CSV row was 350-500; the realised value sits at its lower edge.

**The prior round's growth call was wrong in the opposite direction to the three before it.** Rounds 07-28, 08-04 and 08-11 all failed *low* (assumed growth then plateau while the series ran hot); round 08-18 accepted the acceleration and failed *high* (the series turned in the week the forecast was made). Its date arbitration and anchor (4,945/2,325 at 08-15) were right and are confirmed by WHO SR14 and INSP N°094's 08-16 continuation. Its marginal-CFR call of 0.54 was **right**: realised for the week to 08-16 was 57.3% and for the week to 08-23 ~52.3%, pooling to 54.1%.

The lesson I apply: the reported series has now overshot in both directions from a single-week trend read, so this round's median is deliberately a *damped* version of the observed turn (0.95–0.96/week against an observed 0.88–0.93), with the plateau scenario at hi50 rather than excluded.

## 9. Key assumptions

- INSP keeps publishing daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28-29 Jul; consolidated totals absorbed every gap, so gaps shift timing not level. Separately, the **repo's extraction pipeline** produced column shifts on 08-16, 08-18, 08-21, 08-22 and remains broken for 08-05/06 and 08-12-14; I assume the reports themselves stay available and are reconciled retrospectively.
- 5,514 / 2,642 belongs to reporting day **2026-08-22** (SitRep N°0100), with cases taken from the sitrep narrative because the CSV cell is corrupted, and verified by the exact provincial reconciliation (§3).
- The 08-22 reporting day is **incomplete, not low-incidence** (§4.2), and the ~29 missing cases and ~9 missing deaths surface inside the +1 window. If instead 08-22 were complete and the drop real, my median is ~5% too high — that scenario sits between lo50 and the median.
- Haut-Uélé, Tshopo, Bas Uélé and South Kivu continue to be counted **inside** the national total as they are at the anchor.
- South Kivu contributes nothing (last case 26 May 2026).
- Positive re-samplings continue to be excluded from "new confirmed cases".
- No licensed vaccine becomes available inside the window; PARTNERS (60 participants) and EBO-PEP remain trials of tens of participants.
- Uganda's border measures and point-of-entry screening remain in place; nothing in `npi_summary.json` records their lifting after the end-of-outbreak declaration.
- The medevacked aid worker in Europe (12 July) stays excluded.

## 10. Where the data were too thin for a defensible forecast

- **The anchor day is the least reliable day in the series.** Five completeness indicators collapse on 08-22 (§4.2). I imputed the shortfall from the five preceding days, but the imputation (85 against a reported 56) is a model, not an observation, and it moves the +1 median by ~30 cases and the whole path by ~5%.
- **Whether the turn is real or a weekend/incompleteness artefact.** This is the single largest source of error. The reported-basis last week is 0.88, the complete-basis 0.93, and the trailing-7 peak-to-trough (656 → 569) is partly the same artefact. The 90% band spans 0.69–1.10 weekly growth precisely because one week cannot settle it.
- **Positivity vs referral thresholds.** Ituri positivity fell from ~27% to ~20.5% while volume rose ~15%. That is consistent with declining transmission, but also with a widening of who gets tested (more low-risk suspects per confirmed case). The repo does not let me separate them.
- **No WHO weekly newer than SR14 (data as of 2026-08-16).** WHO validates the level but not the turn: SR14's own text says transmission "has not entered a clear declining phase", and it predates the 08-20/08-21 positivity minima. There is no independent weekly reconciliation of 08-17…08-22.
- **Sub-national forecasts.** I used the provincial decomposition to build the national path but publish no provincial numbers. Haut-Uélé's cumulative has been revised repeatedly and gained a retrospective case on 08-22; Tshopo gained one on 08-19; **233 Ituri treatment-centre deaths remain unallocated by health zone**; Bas Uélé has two cases in two zones; North Kivu's IPC reporting covered only 7 of 12 zones on 08-20/08-22.
- **The Sunday 08-23 value** is estimated from the day-of-week pattern (0.818 × 87.0 = 71), not read from a report. Its four source ratios span 0.67–1.06, so it carries roughly ±20 of uncertainty on its own. It enters only the +1 increment (~71 of 670).
- **Suspected/probable cases.** The suspected series in `DRC_numerical_data_daily.csv` is non-monotonic and definitionally unstable; `national_cumulative_suspected_deaths` has been empty since 11 July and `national_cumulative_suspected_cases` / `..._under_investigation` since 04 August. Not forecast.
- **Uganda's central path** carries essentially no information beyond "zero, and the outbreak is closed". The published upper bounds are a stated importation hazard, not an extrapolation, and should be read as such.
- **True incidence and true CFR.** With Ituri positivity at 15.9–20.2%, national contact follow-up at 83–85% but 51–78% in Haut-Uélé and Bas Uélé, only 24.6–32.7% of Ituri's expected IPC rings opened, 2,820 screening refusals in one day, 14 absconding patients in one day, and 44–64% of confirmed deaths ascertained post-mortem in the community, reported counts are a lower bound on infections and the reported CFR (47.9% cumulative; 2,642/3,842 = 68.8% among resolved outcomes) is inflated by death-biased ascertainment. Only the *reported* series is forecast.
