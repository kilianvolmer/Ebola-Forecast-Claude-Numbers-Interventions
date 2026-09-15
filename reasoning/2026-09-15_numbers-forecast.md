# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC; Uganda closed but retained)

**forecast_date:** 2026-09-15 (Tuesday; from the run context, no clock available)
**Output CSV:** `forecasts/numbers/2026-09-15.csv` (first run for this date — no `_v*` suffix)
**Prior companion:** `reasoning/2026-09-08_numbers-forecast.md` + `forecasts/numbers/2026-09-08.csv`, and the 09-01 / 08-25 / 08-18 / 08-11 / 08-04 / 07-28 rounds. Used as priors and scored in §8, not copied. Schema, column names and row structure identical to all seven prior rounds.

Basis: **reported laboratory-confirmed** cases and confirmed deaths (the INSP / WHO / Africa CDC headline series). Suspected and probable cases are excluded. This forecasts *reported counts* only — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline change from the prior round: the two-epidemic reading is now confirmed by an independent authoritative source, the national curve is a genuine plateau, and the handover from Ituri to North Kivu has accelerated.** WHO's external situation report **17 (data as of 2026-09-06)** landed in the repo this week and reconciles *exactly*, week for week, with the INSP daily series: nationally **1,665 confirmed cases in 17 Aug – 6 Sep against 1,759 in 27 Jul – 16 Aug (−5.3%)**, of which **Ituri 1,356 → 1,108 (−18.3%)**, **North Kivu 293 → 432 (+47.4%)**, Haut-Uélé 100 → 114, Tshopo 8, Bas-Uélé 3. My own weekly sums reproduce every one of those five numbers to the unit (§5.4). So the divergence I built last round's median on is no longer an inference from six days of provincial data — it is measured. Since the anchor, Ituri has fallen further (matched six days ×0.806, laboratory positivity 17.3% → 14.1%) while North Kivu has grown further (×1.402, positivity 17.1% → **24.4% on lower sample volume**, bed occupancy **150%** with **no bed at all in Butembo or Katwa**). The national weekly total has now printed 563, 516, **586**, **≈587 est** — a flat line about 4% above the level I built from last week. I therefore set the median to a **flat-to-very-slightly-rising path (~605–625 confirmed cases a week)**, impose **no turning point**, and keep the bands wide. The marginal CFR is nudged up from ~0.47 to **~0.485**, because the realised week came in at 47.1% and the trailing seven days at the anchor at 50.3%.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series, 2026-05-14 → **2026-09-12** (`DRC,2026-09-12,7200,3475,,,,,`). Every day 08-31 → 09-12 present with cases and deaths populated and in the correct columns; recovered runs to 09-10 (1,671) and is blank for 09-11/09-12. No column-shifted rows anywhere in the last three weeks |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub column feeds run to **2026-09-10** (confirmed cases 7,022; confirmed deaths 3,398; recovered 1,671; suspected in isolation 837). `insp_fallback` for 2026-09-12 → SitRep **N°121** (`insp.cd/sitrep-n121-mvebdb-12-09-2026/`, PDF `SitRep_MVEBDB_121_12_09_2026.pdf`), 3 of 7 grid indicators found, cases 7,200 / deaths 3,475; `insp_gap_fallbacks` also carries 2026-09-11 → SitRep **N°120**, cases 7,113 / deaths 3,437. The fallback's `national_cumulative_recovered_cases: "7"` for 09-12 is an obvious parse failure and is (correctly) not written into the CSV — I use 1,671 at 09-10 as the latest recovered figure. Suspected-case columns remain dead (`..._suspected_cases` last populated 2026-08-04, `..._suspected_deaths` 2026-07-11) |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 843, daily narratives through reporting day **2026-09-12**, SitRep N°121, plus **WHO external situation report 17, data as of 2026-09-06**); Ituri (l. 1686); North Kivu (l. 5165); Haut-Uélé (l. 14217); Tshopo (l. 14673); Bas-Uélé; South Kivu (l. 7971); **Sud Ubangi — new seventh province (l. 17092–17100)**; Uganda (l. 3817, `"episode remains ended"`); health-zone records for Bunia (l. 3555), Mongbwalu (l. 2294), Rwampara (l. 2912), Butembo (l. 5663), Katwa (l. 6216), Beni (l. 9409), Damas (l. 9627), Komanda (l. 10196), Lita (l. 10614), Mangala (l. 10997), Tchomia (l. 11816), Masereka (l. 12082), Nia-Nia (l. 12533), Musienene (l. 13137), Mandima (l. 13526), Mangobo (l. 15184), Boma Mangbetu (l. 15608), Kalunguta (l. 16184), Vuhovi (l. 16459), Bafwasende (l. 16570), Mutwanga (l. 16905), Biena (l. 16994), Goma (l. 6384) |
| `data/spread-summaries/screened_reports.json` | Newest documents in repo: **INSP through 2026-09-12** (N°121, screened 2026-09-15, l. 1277-1280) and 2026-09-11 (N°120, screened 2026-09-15); **AfroWHO 2026-09-06 = SR17**, screened 2026-09-09 (l. 1228-1231) — two weeks newer than last round's SR15, and only 6 days behind the anchor; Africa CDC through **2026-09-08** (screened 2026-09-15); a backfilled AfroWHO SR13 (data as of 08-09) screened 2026-09-13 |
| `data/npi-summaries/npi_summary.json` | Alerts (l. 713); contact follow-up (l. 1610); safe burials and post-mortem swabs, Ituri (l. 2368) and North Kivu (l. 12466); **laboratory volume and positivity by province, 7–10 September (l. 3066)**; patients in isolation / bed occupancy (l. 5130); points of entry (l. 6586); decontamination and IPC rings, North Kivu (l. 7700); community engagement, Ituri (l. 8991) and North Kivu (l. 13726); triage, Tshopo/Bas-Uélé (l. 10490); IPC ring opening, Ituri (l. 11953); IPC scorecards, North Kivu (l. 13253); IPC inputs, Tshopo (l. 5823, 16000) — all through 12 September 2026 |
| `data/pharma-summaries/pharma_summary.json` | Bed capacity/occupancy by province (l. 1047); Ituri admissions/exits/recoveries (l. 1955); Haut-Uélé CTE Isiro gaps (l. 4704); PARTNERS trial (l. 4301); EBO-PEP trial (l. 4543); **ERVEBO vaccination pillar (l. 6456)**; Tshopo experimental treatment / PEP (l. 6011); Bas-Uélé compassionate prophylaxis (l. 6841); **CTE Meteo, Tshopo, officially launched (l. 6963)**; CTE Bafwasende construction (l. 7004); **Oxford ChAdOx1 BDBV Phase I, 50 healthy adults, ~620,000 doses stockpiled at Serum Institute of India of which 4,000 investigational; Moderna mRNA-1469 Phase 1 in Canada from 2026-08-04; WHO guidance that licensed ERVEBO should not be used programmatically for Bundibugyo (l. 5617)** |
| `data/context-summaries/context_summary.json` | Ituri IPC input stock-outs and burial resistances (l. 2139); contact-follow-up denominators (l. 5181); point-of-entry completeness and **bodies passing controls unswabbed (l. 5840)**; decontamination-team gaps (l. 8129); **patient transfers completed, Ituri 42–52% (l. 11106)**; **North Kivu over-saturation 139% → 150%, no beds in Butembo/Katwa (l. 12338, 23919)**; North Kivu ring opening and IPC scores (l. 16460); Ituri resistances (l. 17601); **North Kivu community alerts notified 38.6–53.5% of expected (l. 18028)**; psychosocial coverage (l. 21389); Haut-Uélé point-of-entry and contact-follow-up collapse (l. 22873); Tshopo blood/technical-platform gaps (l. 23335); Haut-Uélé CTE gaps (l. 24253); North Kivu absconding (l. 25162); Bas-Uélé/Sud Ubangi non-reporting (l. 25687, 26137); Tshopo ERVEBO vaccination (l. 25944); Bas-Uélé isolation gap (l. 26368) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` + `..._numerical_values.csv` + `..._metadata.json` | Uganda series ends **2026-07-28**; dashboard `as_of` 2026-07-28, **"Updated 49 days ago"** (49 days before 2026-09-15 = 2026-07-28 ✓); 20 confirmed cases, 2 deaths, 15 imported / 5 local, 18 recoveries, 0 admissions, **0 active contacts under follow-up**, 831 contacts listed / 821 completed 21 d, 3,525 tested, 5,465 travellers screened; daily case rows 2026-06-22…2026-07-28 all `0,20` |

Latest authoritative report in repo: **INSP SitRep N°121, reporting day 2026-09-12** — the anchor date. Latest Africa CDC: reporting date **2026-09-08**. Latest WHO weekly: **SR17, data as of 2026-09-06**, only 6 days behind the anchor (it was 13 days behind last round). SR17 is the single most valuable document of this round: it is the first independent weekly reconciliation of the 08-23, 08-30 and 09-06 weeks, and it closes to the unit against INSP (§5.4).

## 2. Reporting-week convention (re-verified)

2026-01-01 is a Thursday (2024-01-01 Mon; +2 for leap 2024 → Wed 2025; +1 → Thu 2026). Day-of-year for 2026-09-15 = 31+28+31+30+31+30+31+31+15 = 258; (258−1) mod 7 = 257 mod 7 = 5; Thu+5 = **Tuesday** ✓ (matches the run context). doy(09-12) = 255; 254 mod 7 = 2; Thu+2 = **Saturday** ✓. doy(09-20) = 263; 262 mod 7 = 3 → **Sunday** ✓. doy(09-27) = 270; 269 mod 7 = 3 → **Sunday** ✓. doy(10-04) = 277; 276 mod 7 = 3 → **Sunday** ✓. doy(10-11) = 284; 283 mod 7 = 3 → **Sunday** ✓.

Independently confirmed by the WHO AFRO ladder, now seven links long: SR11 data as of **07-26**, SR12 **08-02**, SR13 **08-09**, SR14 **08-16**, SR15 **08-23**, SR16 **08-30**, SR17 **09-06** — a strict Sunday ladder. SR17 states it records "586 confirmed cases and 276 confirmed deaths more than in report 16", and 6,686 − 6,100 = **586** and 3,226 − 2,950 = **276** against the CSV's 08-30 and 09-06 rows ✓, which pins SR16 to 08-30 and SR17 to 09-06 arithmetically.

Next four Sunday week-endings **on/after** forecast_date 2026-09-15: **2026-09-20 (+1), 2026-09-27 (+2), 2026-10-04 (+3), 2026-10-11 (+4)**. Note that 2026-09-13 is a Sunday but falls *before* forecast_date, so it is not a horizon; its week is instead absorbed into the +1 window.

`days_from_anchor`: DRC 8 / 15 / 22 / 29; Uganda 54 / 61 / 68 / 75. Horizon +0 = `anchor_date`, so cumulative = anchor + running sum of the "new" medians (verified in §7).

**The +1 window is 8 days, not 7**, because the anchor day 2026-09-12 is a Saturday: the increment 09-12 → 09-20 covers 09-13 (the Sunday that closes the current, partly-observed reporting week) plus the complete week 09-14…09-20. Increments +2, +3 and +4 are clean 7-day Monday-to-Sunday weeks. This is handled explicitly in §5.5 by adding an estimated Sunday-09-13 term to a full projected week, and it is the reason the +1 "new" median (678) is larger than the +2 median (620) despite the underlying path being flat — per-day the medians are 84.8, 88.6, 89.3, 88.9.

## 3. Anchors

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-09-12** | **7,200** | **3,475** | INSP SitRep N°121, reporting day 12 September 2026, via `spread_summary.json` l. 843: *"records 87 new confirmed cases nationally, including 28 community deaths confirmed by post-mortem swab, together with 10 confirmed intra-CTE deaths, bringing the national cumulative total to 7,200 confirmed cases and 3,475 confirmed deaths (case fatality 48.3%). The new cases were notified in Ituri (44), North Kivu (37), Haut-Uélé (3) and Tshopo (3)"*; identical to `DRC_numerical_data_daily.csv` row 2026-09-12 and to `..._metadata.json` `insp_fallback` values |
| Uganda | **2026-07-28** | **20** | **2** | `numerical_data_uganda_numerical_values.csv` row 2026-07-28 (MoH dashboard as-of date), `..._metadata.json` "Updated 49 days ago"; re-confirmed by `spread_summary.json` l. 3817 (WHO SR17, data as of 09-06: status **ended**, no new confirmed case and no new confirmed death in the last seven days, 20 confirmed cases and 2 confirmed deaths, plus 1 probable case and 1 probable death) |

**Pipeline health — the best in this series so far.** All 13 days 08-31 → 09-12 are present with cases and deaths in the correct columns, and every one matches its sitrep narrative. Daily closure over the anchor week and the one before:

| day | SitRep | cum. cases | new | cum. deaths | new (comm. + CTE) |
|---|---|---|---|---|---|
| 09-05 | N°114 | 6,604 | +82 | 3,175 | +41 (32+9) |
| 09-06 | N°115 | 6,686 | +82 | 3,226 | +51 |
| 09-07 | N°116 | 6,757 | +71 | 3,267 | +41 (31+10) |
| 09-08 | N°117 | 6,843 | +86 | 3,310 | +43 (19+24) |
| 09-09 | N°118 | 6,942 | +99 | 3,349 | +39 (29+10) |
| 09-10 | N°119 | 7,022 | +80 | 3,398 | +49 (31+18) |
| 09-11 | N°120 | 7,113 | +91 | 3,437 | +39 (32+7) |
| 09-12 | N°121 | 7,200 | +87 | 3,475 | +38 (28+10) |

Reported new cases 09-07…09-12 = 71+86+99+80+91+87 = **514**, and 7,200 − 6,686 = **514** ✓ exact. Reported new deaths = 41+43+39+49+39+38 = **249**, and 3,475 − 3,226 = **249** ✓ exact. Three consecutive clean windows with **zero retrospective harmonisation**.

**Provincial reconciliation of the DRC anchor** (all from `spread_summary.json`, reporting day 2026-09-12):
Cases: Ituri 5,615 (l. 1686) + North Kivu 1,269 (l. 5165) + Haut-Uélé 279 (l. 14217) + Tshopo 28 (l. 14673) + Bas-Uélé 5 + South Kivu 3 + **Sud Ubangi 1** (l. 17100) = **7,200** ✓ exact.
Deaths: 2,559 + 786 + 115 + 10 + 3 + 1 + 1 = **3,475** ✓ **exact** — the one-death residual carried in the last two rounds has closed.
Cumulative reported CFR 3,475/7,200 = **48.26%**, matching the "case fatality 48.3%" INSP prints ✓.
Ituri share 5,615/7,200 = **78.0%**, down from 80.6% at 09-05; North Kivu 1,269/7,200 = **17.6%**, up from 15.1%.

**Scope.** DRC is the only country with active transmission — now **seven** affected provinces, **62 of 167 health zones (37.1%)** and 246 of 3,104 health areas (7.9%) at 09-12, last confirmed case 2026-09-12. (The health-zone denominator moved from 151 to 167 as more provinces came into scope; the *number* affected rose 61 → 62 in the week, the only new zone being **Bulu, Sud Ubangi, on 09-10**.) **Sud Ubangi is a new seventh province**: a single case, a 23-year-old man who had left South Kivu on 10 July 2026 and was recorded as a **community death confirmed by post-mortem swab**, the province's one sample returning positive (`spread_summary.json` l. 17092–17100). It is a long-range travel-associated importation, not an established chain, and it enters my median as ~1 case/week in the "other provinces" term. South Kivu remains counted among the affected provinces with no active transmission (WHO SR17: "no recent transmission is evident in Sud-Kivu"; its only zone, Miti-Murhesa, is among the nine zones nationally with no case in 17 Aug – 6 Sep). Uganda's MoH declared its outbreak over on 2026-07-28; `spread_summary.json` l. 3817 records the episode as **ended**, last confirmed case 2026-06-21. I keep Uganda in the CSV with a **median of zero and cumulative frozen at 20 / 2**, for continuity with the seven prior rounds and because the honest quantity there is a **re-introduction hazard** (§7). The medevacked case in Europe stays excluded as a recovered medevac-only case with no local transmission.

## 4. Reporting artefacts identified and how they were handled

**4.1 No right-truncation of the observed data, but the current reporting week is only 6/7 observed.** Every day 09-06 → 09-12 is present and complete. But 09-12 is a **Saturday**, so the reporting week ending Sunday 2026-09-13 is observed for six of its seven days (514 cases, 249 deaths). I do **not** treat this as a completed week. Where a weekly figure for the week to 09-13 is needed I estimate it explicitly and label it (§4.2), and the six-day partial is compared only against the **matched six days** of the previous week (08-31…09-05, also Mon–Sat), never against a full week.

**4.2 Sunday day-of-week factor, re-estimated on four Sundays.** Sundays: 08-16 76, 08-23 70, 08-30 59, **09-06 82**. Sunday as a share of its own week: 76/640 = 11.9%, 70/563 = 12.4%, 59/516 = 11.4%, 82/586 = 14.0% — mean **12.4%**. Equivalently, Sunday against the mean of the preceding six days of the same week: 76/94.0 = 0.809, 70/82.2 = 0.852, 59/76.2 = 0.774, 82/84.0 = 0.976 — mean **0.853**. The current six-day mean is 514/6 = 85.67/day, so the expected **Sunday 09-13 ≈ 0.853 × 85.67 = 73 cases**, hence a week to 09-13 of 514 + 73 = **587**, or equivalently 514/0.876 = **587** ✓ (the two estimators agree to the unit). Last round the same procedure predicted Sunday 09-06 at 68 and the week to 09-06 at 572; the realised values were **82** and **586**, i.e. the Sunday term was 21% low and the weekly total 2.4% low — the estimator is biased slightly low, which I do not correct because one observation is not a bias estimate, but it is one reason the +1 median sits at the upper end of the mechanical build.
For deaths, Sunday shares were 53/367 = 14.4%, 38/302 = 12.6%, 39/270 = 14.4%, 51/276 = 18.5% — mean **15.0%** — giving **Sunday 09-13 ≈ 44 deaths** and a week to 09-13 of 249/0.850 = **293**.

**4.3 The provincial divergence is not a testing artefact, and in both directions the laboratory data run the same way as the case data.** From `npi_summary.json` l. 3066:
*Ituri* — 09-07 41/279 = 14.7%; 09-08 55/338 = 16.3%; 09-09 47/312 = 15.1%; 09-10 30/294 = 10.2%. Pooled **173/1,223 = 14.1% on 306 samples/day**, against last round's pooled 08-31…09-05 of **310/1,789 = 17.3% on 298 samples/day**. Positivity down 3.2 points on *higher* volume — Ituri's case decline is real, not a testing withdrawal.
*North Kivu* — 09-07 27/174 = 15.5%; 09-08 27/137 = 19.7%; 09-09 46/139 = 33.1%; 09-10 43/136 = 31.6%. Pooled **143/586 = 24.4% on 146.5 samples/day**, against 09-02…09-04 of **81/475 = 17.1% on 158 samples/day**. Positivity up 7.3 points on *lower* volume, for the second consecutive week. A scale-up cannot produce that; it is under-detected transmission surfacing, and it is the strongest single piece of evidence in this round.
*Haut-Uélé* — on 09-10, **236 samples with 6 positive (2.5%)**, a very large one-day investigation effort returning almost nothing. Consistent with Haut-Uélé easing.

**4.4 Alert throughput is high but stable, so the ascertainment component of the national level has stopped growing.** `npi_summary.json` l. 713: 1,923 alerts on 09-11 (1,658 = 86.2% verified) and 1,978 on 09-12 (1,801 = 91.1% verified), against 1,628 (09-05), 2,144 (09-04) and 2,610 (09-02). All 372 and all 445 alerts validated as suspected cases were investigated (100%) on both days. Compared with last round, where alert volume was running 15–40% *above* late August and I could not separate detection from incidence, throughput is now roughly flat week-on-week. I therefore attribute the flat national case count to incidence rather than to a further ascertainment gain.

**4.5 Deaths are still majority community-ascertained, but less so, and the intra-CTE component has doubled.** Of the 249 confirmed deaths in the six days, **170 (68.3%)** were community deaths confirmed by post-mortem swab (31+19+29+31+32+28) and **79 (31.7%)** were intra-CTE deaths (10+24+10+18+7+10), against 76.0% / 24.0% in the previous window. Intra-CTE deaths rose from 54 to 79 in matched six-day windows — the delayed mortality of the high-incidence weeks of late August working through the treatment centres. Because a post-mortem community confirmation is simultaneously a new case and a new death, roughly two-thirds of the death series remains contemporaneous with the case series and only the growing intra-CTE third is genuinely lagged; the lag correction applied to the marginal CFR is correspondingly modest (§6), but larger than last round.

**4.6 Post-mortem swab coverage improved in aggregate but remains leaky at the points of control.** Ituri (`npi_summary.json` l. 2368): 09-11 — 82 death alerts, 66 safe and dignified burials (80.5%), **56 bodies swabbed**; 09-12 — 92 death alerts, 74 burials (80.4%), **63 swabbed**, nine swabs failing. That is far better than the 30 bodies unswabbable on 09-05 that fattened last round's tail, but 92 alerts against 63 swabs still leaves ~29 deaths a day unconfirmed in Ituri alone. North Kivu (l. 12466): 09-11 — 48 alerts, 47 burials (97.9%), 44 swabbed, four swabs failing at Kalunguta and Vuhovi; 09-12 — 61 alerts, 56 burials, **59 swabbed**, two failing. And `context_summary.json` l. 5840 records that on 09-12, of five bodies intercepted at Ituri points of control, **three passed with no swab document — only 40% of intercepted bodies in Ituri and 50% nationally were swabbed or secured**. Net: a modest *upward* pressure on reported deaths relative to last round (more swabbing) with a persistent residual downward bias.

**4.7 Response-completeness indicators improved materially in Ituri and at the borders, and deteriorated sharply in North Kivu's case management.** Better: national contact follow-up **87.5% (23,416/26,763)** on 09-11 and **88.0–91.3% (24,476/26,816)** on 09-12, comfortably above the 85% threshold and above the 85.7% of 09-05 (`npi_summary.json` l. 1610); **all strategic points of entry functional (100%)** with 97.7–97.9% of 261,000–270,000 daily travellers screened, against **one of eleven** Ituri strategic crossings functional a week ago (l. 6586); IPC ring opening in Ituri recovered from 29–30% to **36.6% (26/71) and 42.4% (28/66)**, and in North Kivu from 33% to **63.3% (31/49) and 64.6% (31/48)** (l. 7700, 11953); a new **CTE Meteo in Tshopo officially launched and scored 90.3% on IPC assessment** (`pharma_summary.json` l. 6963); all validated suspected cases investigated (100%) on both days.
Worse: **North Kivu's treatment centres are over-saturated at 139.0% (317 patients) on 09-11 and 150.0% (342 patients) on 09-12, with 49% of the province's patients cared for outside Ebola treatment centres, no bed at all available in the Butembo and Katwa centres on 09-12, and three ambulance calls that could not be honoured** (`context_summary.json` l. 12338, 23919); North Kivu IPC facility assessments returned a **mean score of 32.3%** (l. 16460) and only **174–241 of 450 expected community alerts (38.6–53.5%)** were notified (l. 18028); in Ituri only **14 of 33 (42.4%) and 17 of 33 (51.5%) organised patient transfers were completed** (l. 11106); Haut-Uélé's contact follow-up **fell from 86.3% to 70.7%** and five of its crossings failed to report (l. 22873); resistances to safe and dignified burials at Bambu, Komanda, Nizi, Mambasa and Rwampara, and IPC input stock-outs at Mandima and Nizi (l. 2139, 17601); Bas-Uélé still has no treatment or transit centre and no ambulance (l. 26368); Sud Ubangi transmitted no alert data at all (l. 26137).
Net read: Ituri's response is tightening (consistent with its decline); North Kivu's is being overrun (consistent with its growth). The asymmetry is the reason I keep North Kivu growing in the median.

**4.8 Ituri's unallocated deaths.** SitRep N°117 explicitly records 21 of the day's Ituri deaths as *"inside Ebola treatment centres pending allocation by health zone"*. As before, these sit inside the national total, so they do not bias national arithmetic, but they cap any provincial death split and are why I publish no sub-national numbers.

**4.9 No dump in the window.** No harmonisation, reclassification or database-integration event is recorded anywhere in `spread_summary.json` for 09-06 → 09-12. The 514 (and the 586 of the week to 09-06) are ordinary notifications. WHO SR17's independent totals equal the INSP cumulatives to the unit at 09-06, which also rules out a pending reconciliation between the two sources.

**4.10 The new ERVEBO vaccination pillar is not a curve-bending intervention inside this window.** `pharma_summary.json` l. 6456 and `context_summary.json` l. 25944: 3,000 ERVEBO doses received in Tshopo of 11,000 expected; **2,153 of 11,703 targeted front-line and priority personnel vaccinated (18.4%)** by 09-11; vaccination of front-line personnel **planned to start 15 September 2026 at Bunia** (Ituri) with vaccinators just trained; PPL/TPL vaccination **suspended at Buta for an ERVEBO stock-out**. Crucially, `pharma_summary.json` l. 5617 records WHO's standing guidance that **"the licensed ERVEBO vaccine should not be used programmatically for Bundibugyo virus disease, as available evidence is insufficient to establish meaningful cross-protection"**. So this is a health-worker protection measure of contested efficacy against BDBV, reaching ~2,000 people, largely outside the two provinces that supply 96% of cases. It does not move my median; it contributes a little to the lower tail at +3/+4.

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
| 09-06 | 6,686 | **586** | 586 | **1.136** |
| 09-13 | *(7,273 est.)* | **≈587 est.** | ≈587 | **≈1.002** |

Last round's estimate of the week to 09-06 was 572; the realised figure was **586**. The load-bearing comparison for the current week is again the **matched six-day window**: 08-31…09-05 = 86+64+92+94+86+82 = **504**; 09-07…09-12 = 71+86+99+80+91+87 = **514**. Ratio **514/504 = 1.020**. Matched by day of week: Mon 86→71 (−17%), Tue 64→86 (+34%), Wed 92→99 (+8%), Thu 94→80 (−15%), Fri 86→91 (+6%), Sat 82→87 (+6%). Four of six matched days up, mean of ratios 1.036 — a flat week with substantial day-level noise.

Trailing 7-day totals, day by day: 563 (to 09-05), 586, 571, 593, 600, 586, 591, **596 (to 09-12)**. The estimator has oscillated in a band of 571–600 for eight consecutive days with no trend. The anchor's trailing-7 of **596 (85.1/day)** is the level I build forward from; the last four weekly totals average 563 and the last two average 586.

### 5.2 Weekly deaths

| week ending | cum. deaths | weekly new | ratio | marginal CFR |
|---|---|---|---|---|
| 08-02 | 1,707 | 270 | — | 270/540 = 50.0% |
| 08-09 | 2,011 | 304 | 1.126 | 304/579 = 52.5% |
| 08-16 | 2,325 | **367** | 1.207 | 367/640 = **57.3%** ← peak |
| 08-23 | 2,680 | 302 | 0.823 | 302/563 = 53.6% |
| 08-30 | 2,950 | 270 | 0.894 | 270/516 = 52.3% |
| 09-06 | 3,226 | **276** | 1.022 | 276/586 = **47.1%** |
| 09-13 | *(3,768 est.)* | **≈293 est.** | ≈1.062 | ≈293/587 = **49.9%** |

Matched six-day windows: deaths 08-31…09-05 = **225**; 09-07…09-12 = **249**. Ratio 1.107 — deaths up 11% while cases were up 2%, which is why the marginal CFR rose back. Trailing-7 deaths: 264 (to 09-05) → 276 → 260 → 271 → 277 → 303 → 303 → **300 (to 09-12)**. Trailing-7 marginal CFR at the anchor = 300/596 = **50.3%**. Cumulative reported CFR: 48.36% (08-30) → 48.08% (09-05) → **48.26% (09-12)** — last round's downward turn was a one-week wobble, and the cumulative CFR is essentially flat at 48.1–48.4%.

### 5.3 Provincial decomposition — the whole story is here

Provincial daily new cases are given in each INSP national narrative, so the decomposition closes exactly. Reconstructing back through the six observed days from the anchor cumulatives:
Ituri 09-07…09-12 = 41+55+47+30+33+44 = **250**, and 5,615 − 5,365 = 250 ✓ (Ituri at 09-06 = 5,406 − 41 = 5,365).
North Kivu = 27+27+46+43+50+37 = **230**, so North Kivu at 09-06 = 1,269 − 230 = **1,039**.
Haut-Uélé = 3+2+6+6+6+3 = **26**, so 09-06 = 279 − 26 = **253**.
Tshopo = 0+2+0+0+1+3 = **6** (09-06 = 22); Bas-Uélé = **1** (09-06 = 4); Sud Ubangi = **1** (09-06 = 0).
Sum = 250+230+26+6+1+1 = **514** ✓ exact. And the 09-06 day itself = Ituri 39 + North Kivu 39 + Haut-Uélé 4 = **82** = 6,686 − 6,604 ✓ exact.

| province | wk 08-23 | wk 08-30 | wk 09-06 | **6 d to 09-05** | **6 d to 09-12** | matched ratio | cum. 09-12 |
|---|---|---|---|---|---|---|---|
| Ituri | 398 | 361 | **349** | 310 | **250** | **0.806** | 5,615 |
| North Kivu | 121 | 108 | **203** | 164 | **230** | **1.402** | 1,269 |
| Haut-Uélé | 42 | 41 | **31** | 27 | **26** | **0.963** | 279 |
| Tshopo | 1 | 4 | **3** | 3 | **6** | 2.00 | 28 |
| Bas-Uélé | 1 | 2 | **0** | 0 | **1** | — | 5 |
| Sud Ubangi | 0 | 0 | **0** | 0 | **1** | new | 1 |
| South Kivu | 0 | 0 | **0** | 0 | **0** | closed | 3 |
| **total** | **563** ✓ | **516** ✓ | **586** ✓ | **504** ✓ | **514** ✓ | **1.020** | **7,200** ✓ |

Provincial deaths over the seven days 09-05 → 09-12: Ituri 2,398 → 2,559 = **161** (marginal CFR 161/289 = **55.7%**); North Kivu 659 → 786 = **127** (127/269 = **47.2%**); Haut-Uélé 105 → 115 = **10** (10/30 = 33.3%); Tshopo 8 → 10 = 2; Sud Ubangi 1. Total ≈ 300 ✓ (7-day national 3,475 − 3,175 = 300).

**The composition has flipped further.** Ituri is now 48.6% of the current six days' cases (was 61.5%) and falling at ~0.81/week; North Kivu is 44.7% (was 32.5%) and growing at ~1.40/week; Haut-Uélé is 5.1% and flat-to-down. North Kivu's *cumulative* CFR fell from 65.9% to **61.9%** while its *marginal* CFR was 47.2% — its surge is bringing in living cases through earlier detection rather than only post-mortem community confirmations, which is the single most important input to the CFR call in §6.

### 5.4 WHO SR17 (data as of 2026-09-06) reconciles to the unit and confirms the redistribution

`spread_summary.json` l. 843: *"Nationally 1 665 confirmed cases were reported in that period against 1 759 in the preceding 21 days (−5.3%), a modest decline that masks a redistribution of transmission away from Ituri (1 356 to 1 108 cases) towards North Kivu (293 to 432) and Haut-Uele (100 to 114), with 8 cases in Tshopo and 3 in Bas-Uele and no recent transmission in Sud-Kivu."*

Every one of those figures is reproduced exactly by summing my Sunday weeks:
- National 17 Aug – 6 Sep = 563 + 516 + 586 = **1,665** ✓; 27 Jul – 16 Aug = 540 + 579 + 640 = **1,759** ✓; ratio 0.947 = **−5.3%** ✓
- Ituri = 398 + 361 + 349 = **1,108** ✓ (previous 1,356; −18.3% ✓)
- North Kivu = 121 + 108 + 203 = **432** ✓ (previous 293; +47.4% ✓)
- Haut-Uélé = 42 + 41 + 31 = **114** ✓ (previous 100)
- Tshopo = 1 + 4 + 3 = **8** ✓; Bas-Uélé = 1 + 2 + 0 = **3** ✓
- Shares: Ituri 1,108/1,665 = **66.5%** ✓ (from 77.1%); North Kivu 432/1,665 = **25.9%** ✓ (from 16.7%)
- Deaths: Ituri 671 → **548**; North Kivu 224 → **253** (+12.9%); 548 + 253 = 801 against my national 21-day death total of 302 + 270 + 276 = 848, leaving 47 for the four small provinces — and 895 against 941 in the prior window, leaving 46. Consistent ✓

This is the first time in eight rounds that an independent authoritative source has reproduced my weekly decomposition exactly. It removes essentially all doubt about the *measured* history and confines the uncertainty entirely to the forward rates.

Other SR17 content used: Ituri's 18.3% decline is **not uniform** — renewed or increasing transmission in **Bunia, Nizi, Mangala, Bambu, Komanda, Lita and Mandima** (l. 1686, 3555, 6742, 7260) — while **Mongbwalu** is a previously prominent hotspot now declining (l. 2294). North Kivu shows "a marked and sustained increase", "reached its highest incidence since the start of the outbreak" and "has now surpassed 1 000 cumulative confirmed cases", driven by **strong resurgence in the established hotspots of Katwa, Beni and Butembo** (l. 5165, 5663, 6216). Affected health zones rose 60 → 61; **52 of 61 (85.2%) reported at least one case in the last 21 days**; the nine that did not are Adja, Kambala and Mahagi (Ituri), Goma (North Kivu), Lubunga, Tshopo and Wanie-Rukula (Tshopo), Miti-Murhesa (South Kivu) and Buta (Bas-Uélé). WHO assesses the risk of further spread as **very high within the country and high for neighbouring countries**, and the outbreak remains a PHEIC.

### 5.5 Forward build and chosen central path

**Provincial build**, from the estimated week to 09-13 (obtained by grossing each province's six-day figure by 1/0.876 per §4.2): Ituri ≈285, North Kivu ≈263, Haut-Uélé ≈30, Tshopo ≈7, Bas-Uélé ≈1, Sud Ubangi ≈1; total ≈587.

- **Ituri at 0.93/week.** Its own realised weekly ratios are 0.907, 0.967 and then ≈0.817 for the current partial week (matched six-day 0.806); the geometric mean of the three is 0.895. WHO's independent 21-day measurement is −18.3%, i.e. **0.935/week** compounded. Laboratory positivity fell 17.3% → 14.1% on higher volume (§4.3), bed occupancy is 43.9–46.9% against 1,007–1,015 beds with slack all week, and Mongbwalu is explicitly declining. I take 0.93, i.e. closer to WHO's smoothed 21-day rate than to the noisy single-week 0.81, because the week contained two unusually low Ituri days (30 on 09-10, 33 on 09-11) followed by a rebound to 44, and because WHO names **seven** Ituri health zones with renewed or increasing transmission — Bunia alone took 14 cases on 09-12 and stands at 1,564 cumulative. → 285 → **265, 247, 230, 214**
- **North Kivu at 1.18, 1.11, 1.05, 1.00.** This is a substantial *deceleration* of a measured trend, not an extrapolation of one. North Kivu's realised path is 306 cumulative (07-25) → 1,269 (09-12), i.e. ×4.15 in seven weeks = **1.22/week average**; its last three weekly totals are 108 → 203 → ≈263 (a two-week geometric ratio of **1.56**); its matched six-day ratio is 1.402; WHO's smoothed 21-day figure is +47.4%, i.e. **1.138/week**. My chosen path totals 1,376 new cases over four weeks, which is what a sustained **≈1.12/week** would give — below every estimator except WHO's smoothed one. I damp because a 1.4–1.56 weekly rate is not sustainable and part of it is the one-off surfacing of previously undetected chains. I do not damp further because: positivity rose to 24.4% on falling sample volume for a second consecutive week; WHO calls it "marked and sustained" and at its "highest incidence since the start"; the epidemic sits in the dense, highly connected Butembo–Katwa–Beni urban corridor (Katwa 523 cumulative, Butembo 236, Beni 222, all still growing daily); the province's contact denominator grew from 11,823 to 12,310 in a single day; its treatment centres are at **150% occupancy with no bed at all in Butembo or Katwa**, 49% of patients managed outside CTEs and ambulance calls going unanswered; only 38.6–53.5% of expected community alerts are being notified; IPC facility scores average 32.3%; and a confirmed patient escape is still listed among the province's persistent challenges. → 263 → **310, 344, 361, 361**
- **Haut-Uélé at 0.97/week** from 30 → **29, 28, 27, 26**. WHO's 21-day figure is +14% (100 → 114) but the weekly path within that window is 42 → 41 → 31 and the matched six days are 27 → 26, so the province is easing; 236 samples on 09-10 returned only 6 positives (2.5%). Held from declining faster by the collapse of contact follow-up to 70.7%, five non-reporting crossings, and the Isiro CTE still lacking space, water and permanent electricity.
- **Tshopo + Bas-Uélé + Sud Ubangi ≈ 8, 9, 9, 10/week**, slowly rising. Tshopo has doubled its six-day count (3 → 6), stands at 28 cases across 7 of 23 health zones, and has a newly opened CTE Meteo (IPC score 90.3%) that will increase detection; it still lacks safe blood and has triage coverage problems. Bas-Uélé has no CTE, no ambulance and no compliant triage in its 20 hotspot facilities. Sud Ubangi has one imported case and transmitted no alert data at all.

Build totals for the weeks ending 09-20 / 09-27 / 10-04 / 10-11: 265+310+29+8 = **612**; 247+344+28+9 = **628**; 230+361+27+9 = **627**; 214+361+26+10 = **611**.

**Top-down cross-check.** Log-linear fit to the last five completed-or-estimated weekly totals (640, 563, 516, 586, 587; x = 0…4): mean log = 6.3578, Sxx = 10, Sxy = −0.1330, slope = −0.0133/week → **r = 0.987**, fitted current level e^(6.3578 − 0.0266) = **562**. On the last four (563, 516, 586, 587; x = 0…3): mean log = 6.3319, Sxx = 5, Sxy = +0.1262, slope = +0.0252 → **r = 1.026**, fitted current level **583**. On the last three (516, 586, 587): geometric r = (587/516)^½ = **1.067**. So the top-down estimators bracket **r ≈ 0.99–1.07** with a current level of **562–587**. Taking r = 1.02 from a base of 587 gives weeks of 599, 611, 623, 635.

**Blend.** Averaging the provincial build (612, 628, 627, 611) with the top-down path (599, 611, 623, 635) gives **605, 620, 625, 623**. I adopt **605, 620, 625, 622** and convert the first to the 8-day +1 window:

**+1 (8 days, 09-13…09-20)** = Sunday 09-13 (**73**, §4.2) + week to 09-20 (**605**) = **678**.
**Median weekly-new / 8-day-new: 678, 620, 625, 622.** Cumulative: 7,200 → **7,878 / 8,498 / 9,123 / 9,745**.

Cross-checks:
- Per-day: 678/8 = **84.8**, 620/7 = 88.6, 625/7 = 89.3, 622/7 = 88.9, against the anchor's trailing-7 of **85.1/day**. The median is "the current rate, plus ~4%".
- Total +4 increment 2,545 over 29 days = **87.8/day**, i.e. 103% of the anchor rate.
- Independently: 08-04 → 09-12 observed 8-day increments were 645 (08-29→09-06) and **678 (09-04→09-12)** — the +1 median is exactly the most recent realised 8-day increment.
- Normalising +1 to a 7-day equivalent (678 × 7/8 = 593), the implied weekly factors are 593 → 620 → 625 → 622, i.e. 1.046, 1.008, 0.995.
- Two-component sanity: with Ituri at 0.93 and North Kivu held at a *constant* 1.15, the four-week total would be 2,585; at a constant 1.10, 2,417. My 2,545 sits between them, nearer the upper.

**Why a flat-to-slightly-rising median and no turning point.** The national weekly series has printed 563, 516, 586, ≈587 — no trend in four weeks, and the two most recent weeks are the two highest of the four. WHO's freshest published judgement, only six days behind the anchor, is a **−5.3%** national 21-day change described as "a modest decline that masks a redistribution", with the risk of further spread assessed as **very high**. The growth engine (North Kivu) is measured as accelerating by three independent instruments — case counts, laboratory positivity and bed saturation — and its response is being overrun, while the declining engine (Ituri) is shrinking at a well-measured but moderate ~0.93/week from a base that is now only 48.6% of national cases. Arithmetically a 0.93 decline on 48.6% of the curve cannot outrun a 1.12–1.40 rise on 44.7% of it: at my chosen rates the crossover is at +2, after which North Kivu is the larger province. Imposing a turning point would require assuming North Kivu's growth stops in the same week its treatment centres ran out of beds.

**Why not sustained growth as the median.** The national total has been flat, not rising, for four weeks; Ituri's decline is independently measured at −18.3% over 21 days and is corroborated by falling positivity on rising volume; Haut-Uélé has turned down; nine previously affected health zones went 21 days with no case; only one new health zone was affected in the week (and it was a single travel-associated import); the IPC ring, contact-follow-up and points-of-entry indicators all improved sharply; and a new CTE opened in Tshopo. Extrapolating North Kivu's 1.40 with a flat Ituri would give a +4 increment near 3,400 — that is close to my `hi90`, not my median.

## 6. DRC — CFR / deaths (arithmetic)

Marginal (weekly) reported deaths ÷ weekly reported cases: **50.0%** (to 08-02), **52.5%**, **57.3%** (peak, to 08-16), **53.6%**, **52.3%** (to 08-30), **47.1%** (to 09-06), and **48.4%** on the matched six days to 09-12 (249/514) or **≈49.9%** for the estimated week to 09-13 (293/587). Trailing-7 at the anchor: 300/596 = **50.3%**. Pooled: last two weeks (276+293)/(586+587) = 569/1,173 = **48.5%**; last three weeks (270+276+293)/(516+586+587) = 839/1,689 = **49.7%**.

Provincial marginal CFR on the seven days 09-05 → 09-12: **Ituri 161/289 = 55.7%** (against 40.0% the week before; its cumulative is 45.6%); **North Kivu 127/269 = 47.2%** (its cumulative is 61.9%, down from 65.9%); **Haut-Uélé 10/30 = 33.3%** (cumulative 41.2%).

**Mix drivers, in both directions.**
*Upward:* Ituri's case curve is falling while its deaths are not yet — its marginal CFR jumped from 40.0% to 55.7% in a week, which is the standard signature of a declining incidence curve with a lagged death stream, and it will persist for another one to two weeks. Intra-CTE deaths rose from 54 to 79 in matched six-day windows (§4.5). North Kivu's *cumulative* lethality is still 61.9%, its centres are at 150% with no beds in Butembo or Katwa and 49% of patients outside CTEs, and its IPC facility scores average 32.3% — poor case management raises realised lethality.
*Downward:* North Kivu's *marginal* CFR is only 47.2% and its cumulative CFR is falling (65.9% → 61.9%), i.e. its surge is being detected earlier and among the living, so its rising weight no longer pulls the national mix up as hard as it did. Ituri's cumulative CFR is 45.6% and its case management is improving (43.9–46.9% occupancy, 82–131 admissions a day against 77–104 exits, 94–97% of inpatients fed). Post-mortem swab coverage improved (§4.6). Haut-Uélé sits at 33.3%. The national cumulative CFR has been essentially flat at 48.1–48.4% for three weeks.

I take marginal CFRs of **0.490, 0.485, 0.480, 0.475**.

Mix check at +2: weights Ituri 247/620 = 39.8%, North Kivu 344/620 = 55.5%, other 4.7%. Applying Ituri at 0.48 (between its 43.6% in the week to 09-06 and its 53.2% in the six days to 09-12), North Kivu at 0.48 (its observed marginal 47.2%) and the small provinces at 0.33 gives 0.398×0.48 + 0.555×0.48 + 0.047×0.33 = 0.191 + 0.266 + 0.016 = **0.473**; adding ~1 pp for the lagged intra-CTE stream out of Ituri's declining curve gives **≈0.485** ✓. The +1 value is set 0.5 pp higher because Ituri's lag effect is strongest immediately (its six-day marginal is already 53.2%) and the trailing-7 national rate at the anchor is 50.3%; the subsequent easing to 0.475 tracks North Kivu's low marginal rate coming to dominate a larger share.

678 × 0.490 = 332; 620 × 0.485 = 301; 625 × 0.480 = 300; 622 × 0.475 = 295.

**Median new deaths: 332, 301, 300, 295.** Cumulative: 3,475 → **3,807 / 4,108 / 4,408 / 4,703**.

Cross-check against the death series in its own right: weekly deaths 367 → 302 → 270 → 276 → ≈293 (ratios 0.823, 0.894, 1.022, 1.062 — a decline that has bottomed and turned back up). My path in 7-day-equivalent terms is 332 × 7/8 = 291, then 301, 300, 295 → ratios against the 293 estimate of 0.99, 1.03, 1.00, 0.98, i.e. deaths plateau at 290–300/week. That is the right shape for a case curve that is itself flat.

Implied cumulative reported CFR: 3,807/7,878 = **48.32%**; 4,108/8,498 = **48.34%**; 4,408/9,123 = **48.32%**; 4,703/9,745 = **48.26%** — flat at the anchor's 48.26% and at the 48.3% INSP and WHO both print. Bounded above by the resolved-outcome ratio 3,475/(3,475 + 1,671) = **67.5%** (recovered as of 09-10, the latest available) and below by the lowest weekly marginal rate observed since July (47.1%).

## 7. Interval construction

Bands are placed on the **cumulative increment** from the anchor, so cumulative ≥ anchor by construction, and the median cumulative path is exactly anchor + running sum of the "new" medians:
7,200 + 678 = 7,878; + 620 = 8,498; + 625 = 9,123; + 622 = 9,745 ✓
3,475 + 332 = 3,807; + 301 = 4,108; + 300 = 4,408; + 295 = 4,703 ✓

Cumulative bounds are quantiles of the **total** increment, not sums of per-week bounds (summing bounds would over-widen). I parameterise scenarios by a sustained weekly factor *r* applied to the estimated current weekly level of 587, plus the fixed Sunday-09-13 term of 73: T(r) = 73 + 587·(r + r² + r³ + r⁴).

| r | T(r) at +4 | scenario |
|---|---|---|
| 0.80 | 1,459 | |
| **0.83** | **~1,580** | **lo90**: North Kivu's surge proves to have been a one-off surfacing and turns over immediately, Ituri resumes 0.81, Haut-Uélé keeps easing; or a reporting interruption |
| 0.90 | 1,890 | |
| **0.94** | **~2,090** | **lo50**: North Kivu plateaus at its current level rather than growing, Ituri holds 0.93 |
| 0.987 | ~2,270 | the five-week log-linear fit, sustained |
| **1.02** | **2,541** | **median** (provincial build gives 2,551; top-down gives 2,541) |
| 1.05 | 2,730 | |
| **1.09** | **~3,000** | **hi50**: North Kivu holds ~1.20/week for a further two weeks and Ituri flattens rather than declining |
| 1.15 | 3,444 | |
| **1.19 + dump** | **~4,050** | **hi90**: North Kivu becomes a second full urban epidemic across the Butembo–Katwa–Beni corridor (its own realised rate, 1.40, held with a flat Ituri gives ~3,490), Tshopo and Sud Ubangi establish chains, and/or a 272-scale database integration lands |

**Case grid (cumulative increment from 7,200):**

| h | median | lo50 | hi50 | lo90 | hi90 |
|---|---|---|---|---|---|
| +1 | 678 | 600 | 760 | 505 | 900 |
| +2 | 1,298 | 1,155 | 1,450 | 975 | 1,720 |
| +3 | 1,923 | 1,645 | 2,200 | 1,310 | 2,800 |
| +4 | 2,545 | 2,090 | 3,000 | 1,580 | 4,050 |

90% cumulative-case widths: 395 → 745 → 1,490 → 2,470. 50% widths: 160 → 295 → 555 → 910. "New"-row 90% widths: 395 → 460 → 590 → 730; 50%: 160 → 190 → 240 → 295. All monotonically widening. The +1 "new" band of 505–900 over 8 days corresponds to 63–113 cases/day against a recent daily range of 71–99 and observed 8-day increments of 645 and 678 — wide enough for one window of daily noise plus a partial dump, and its lower end requires an immediate return to a ~0.80/week national decline that no province except Ituri is currently showing.

Death bands compound case uncertainty with a marginal-CFR range of **~0.40–0.58** applied corner-to-corner (against an observed weekly range of 47.1–57.3% over the last six weeks, Ituri's seven-day marginal of 55.7%, North Kivu's of 47.2% with a 61.9% cumulative, and Haut-Uélé's 33.3%), plus an extra death-only stream in the upper tail for North Kivu's bed shortfall and the unswabbed-body residual. 90% cumulative-death widths: 295 → 545 → 1,030 → 1,665; 50%: 119 → 225 → 405 → 650. "New"-row 90%: 295 → 325 → 405 → 485; 50%: 119 → 140 → 170 → 200.

Implied cumulative CFR at the band corners, pairing lo-with-lo and hi-with-hi (weekly case and death errors are strongly correlated):
+1 47.96–49.26%, +2 47.71–49.83%, +3 47.47–50.70%, +4 47.15–51.60%. The whole grid lies in **47.2% – 51.6%**, straddling the anchor's 48.26%, inside the observed weekly marginal range of 47.1–57.3%, and far below the resolved-outcome ratio of 67.5%. Mismatched corners (lo deaths with hi cases → 36.8%) are *not* intended as joint scenarios and fall below anything observed since June.

**Intervals are marginally narrower than last round's at +1 and +2 and marginally wider at +3 and +4** (+1 case 90% width 395 against 410; +4 2,470 against 2,300). The near-horizon narrowing is earned: WHO SR17 closed the independent-verification gap that drove last round's widening, reconciling three consecutive weeks to the unit, and it arrived only six days behind the anchor rather than thirteen; three consecutive clean data windows with exact provincial closure; alert throughput has stopped climbing, so the ascertainment confound is smaller; and swab coverage recovered. The far-horizon widening is also earned: the national aggregate is now a near-balanced difference of two large opposing trends (Ituri 48.6% at ~0.93, North Kivu 44.7% at ~1.12–1.40), so by +3 and +4 a small error in either provincial rate produces a large national error, and the crossover between them falls inside the window. Additional far-tail width comes from North Kivu's 150% bed saturation and 38.6% community-alert notification (large unmeasured under-detection that could surface), from Tshopo's new CTE raising detection, and from the arrival of a seventh province.

### Uganda

Outbreak declared over 2026-07-28; last confirmed case 2026-06-21; 0 active contacts under follow-up with 821 of 831 contacts having completed 21-day follow-up; the MoH dashboard has not moved in **49 days**; WHO SR17 (data as of 09-06) lists the outbreak status as **ended**, with no new confirmed case and no new confirmed death in the last seven days and cumulative totals unchanged at **20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable death** (21 cases, 3 deaths, CFR 14.3%). I forecast the **confirmed** series, so the anchor is 20 / 2; the probable pair is noted and enters only the death upper tail. Median **0** new cases and 0 new deaths at every horizon; cumulative frozen at **20 / 2**. The entire forecast lives in the upper tail as a **re-introduction hazard**.

Hazard estimate from in-repo data. `numerical_data_uganda_cases.csv` records `0,20` for every day from 2026-06-22 to 2026-07-28 and the dashboard has not moved since, giving **86 consecutive days (12.29 weeks) of zeros** from 2026-06-21 to forecast_date. Two estimators:
- Jeffreys/Gamma(0.5, 12.29) posterior on 0 events: mean 0.5/12.29 = **4.07%/week**; median ≈ 0.2275/12.29 = **1.85%/week**.
- Rate-ratio: in its first ~5 weeks Uganda imported 15 cases while DRC's cumulative reached 1,048 (≈1.4%). Since 06-21 DRC has added 7,200 − 1,048 = **6,152** cases; at 1.4% that predicts ~86 importations against **0 observed**, so the effective import ratio has collapsed by >98%.

I hold **≈4.0%/week**, unchanged from last round, as the net of two offsetting moves: another week of zeros and fully closed contact follow-up push the hazard down, but **the growth engine of the DRC outbreak is now decisively in North Kivu**, whose Butembo–Beni–Kasindi corridor sits directly on the Ugandan border, whose treatment centres have no beds so 49% of patients are managed outside them, and where **Mutwanga** — the health zone on the Uganda border below Mount Rwenzori — is now affected with 6 cases (`spread_summary.json` l. 16905). Uganda's June importation came via a **truck driver on the DRC–Uganda international route**, precisely that channel, and WHO SR17 assesses cross-border risk to neighbouring countries as **high**.

Posterior-predictive (negative-binomial, integrating the Gamma(0.5, 12.29) posterior) P(no confirmed case) = (12.29/(12.29+t))^0.5 at t = 0.714 / 1.714 / 2.714 / 3.714 weeks beyond forecast_date = **0.972 / 0.937 / 0.905 / 0.876**. So P(≥1 importation) = 2.8% / 6.3% / 9.5% / 12.4% — all far below 25%, so the 25th *and* 75th percentiles are both 0 at every horizon. That is the calibrated answer, not a degenerate one.

The 95th percentile is set from that hazard times Uganda's own cluster experience (15 imported → 5 local, ≈0.33 secondary cases per importation, with a fat tail — the May Kampala cluster produced four health-worker cases). The strict posterior-predictive 95th percentile of *cumulative* cases is 20 / 21 / 22 / 22. I publish **21 / 22 / 23 / 24** ("new" case hi90 1 / 1 / 2 / 2): one unit above the strict percentile at +1, +2 and +4, because the hazard estimate is itself uncertain (the 90th percentile of the Gamma posterior is 11%/week, nearly three times the mean), because the dashboard has been static for 49 days so I cannot distinguish "no cases" from "no updates" from Ugandan data alone, and because a near-zero median must not collapse the upper bound to zero. Death hi90 tracks Uganda's observed confirmed CFR of 2/20 = 10.0% with room for a pre-admission community death: cumulative **2 / 3 / 3 / 4**, i.e. 4/24 = 16.7% at the +4 corner — above Uganda's 10% but close to WHO's confirmed-plus-probable 3/21 = **14.3%**, and defensible at a 95th percentile because importations are detected late and a fatal index case is over-represented among detected re-introductions. At +1 a death requires both an importation and a fatal outcome, a joint probability under 1%, so cumulative deaths hi90 stays at 2. Integer granularity makes the Uganda bands non-decreasing rather than strictly widening; that is the tightest widening achievable on integers.

## 8. Scoring the prior round

`forecasts/numbers/2026-09-08.csv` horizon +1 targeted **2026-09-13** from anchor 09-05 (8 days). The repo ends at 09-12, so seven of the eight days are realised: **cases +596, deaths +300** (cumulative 7,200 / 3,475). Adding the estimated Sunday-09-13 terms of §4.2 gives an estimated realisation of **+669 cases / +344 deaths** (cumulative ≈7,273 / ≈3,519). Horizon +2 targeted 09-20 and is not yet scorable.

| target | prior median | prior 50% | prior 90% | realised (7 d) | est. full 8 d | verdict |
|---|---|---|---|---|---|---|
| DRC new cases, 09-06→09-13 | 638 | 560–725 | 470–880 | **596** | **≈669** | **inside 50%**, very near median |
| DRC cases cumulative 09-13 | 7,242 | 7,164–7,329 | 7,074–7,484 | **7,200** | **≈7,273** | **inside 50%**, near median |
| DRC new deaths, 09-06→09-13 | 303 | 249–370 | 200–500 | **300** | **≈344** | **inside 50%** |
| DRC deaths cumulative 09-13 | 3,478 | 3,424–3,545 | 3,375–3,675 | **3,475** | **≈3,519** | **inside 50%** |
| Uganda cases / deaths cumulative | 20 / 2 | 20 / 2 | 20–21 / 2 | **20 / 2** | 20 / 2 | on median |
| Marginal CFR call (0.475 for +1) | — | — | — | 300/596 = **50.3%** | ≈0.514 | ~3–4 pp too low |
| Week to 09-06 (estimated at 572) | — | — | — | **586** | — | 2.4% low |

This is by a wide margin the **best round of the eight**: every DRC target landed inside the 50% band, the case median was 4.6% low on the estimated 8-day window and the death median 12% low, and the direction of both errors was the same (low), so the CFR was the smaller error. The structural call — a national plateau produced by a shrinking Ituri offset by a growing North Kivu — was correct and has since been confirmed by WHO SR17.

Two residual errors worth naming:
1. **I under-damped Ituri's decline and over-damped North Kivu's growth in the same direction.** I assumed Ituri 0.96 and North Kivu 1.10/1.05/1.02/1.00. Realised: Ituri ≈0.81 and North Kivu ≈1.40. Both errors were large; they happened to cancel at the national level, which is luck, not skill. This round I anchor Ituri on WHO's smoothed 21-day rate (0.935) rather than on either the noisy single week or my own prior, and I raise North Kivu's first-step factor from 1.10 to 1.18 while keeping the same deceleration shape.
2. **The CFR call was low because I read the falling community-death share as purely dilutive.** Community deaths fell from 76.0% to 68.3% of confirmed deaths, i.e. the *lagged* intra-CTE component grew from 24% to 32% — which pushes the marginal CFR *up* when the preceding weeks were higher-incidence, exactly what happened. §6 now sizes the lagged component explicitly and applies it to the declining-Ituri stream where it belongs.

**Round-by-round bias record:** 07-28, 08-04, 08-11 failed **low**; 08-18 failed **high**; 08-25 failed **high**; 09-01 failed **low** (by ~20% at +1); 09-08 landed **inside the 50% band on every target, ~5% low**. The seven-round pattern — "I lag the true inflection by about one round, and my errors are largest when I let one aggregate trend stand in for a heterogeneous set of provincial ones" — was broken by building strictly bottom-up from provincial rates. I keep that method and tighten it by using WHO's 21-day provincial measurements as the smoothed prior for each provincial rate, with the noisy weekly data setting only the level.

## 9. Key assumptions

- INSP keeps publishing daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28-29 Jul; consolidated totals absorbed every gap, so gaps shift timing not level. The extraction pipeline has now produced three consecutive clean windows (08-31 → 09-12) with exact daily and provincial closure; I assume it stays clean, and that the still-broken 08-05/06 and 08-12–14 rows continue not to matter because consolidated cumulatives absorb them.
- **7,200 / 3,475 belongs to reporting day 2026-09-12** (SitRep N°121), verified four ways: the CSV row, the metadata `insp_fallback`, the sitrep narrative, and an **exact** provincial reconciliation in both cases and deaths, plus exact daily closure over six days.
- **The reporting week ending 2026-09-13 is 6/7 observed.** The Sunday-09-13 estimate of 73 cases / 44 deaths rests on a day-of-week factor from four prior Sundays, one of which (09-06, factor 0.976) is a clear outlier; if Sunday 09-13 comes in at 50 or 95, the +1 median is wrong by ±23, well inside the 50% band (160 wide).
- All seven provinces, including the newly affected **Sud Ubangi**, continue to be counted **inside** the national total as they are at the anchor. The health-zone denominator change (151 → 167) is an administrative rebase and does not affect case counts.
- South Kivu contributes nothing (last case 29 May 2026; WHO SR17: "no recent transmission is evident in Sud-Kivu"; Miti-Murhesa among the nine zones with no case in 17 Aug – 6 Sep).
- Positive re-samplings continue to be excluded from "new confirmed cases".
- No licensed or effective vaccine or therapeutic becomes available inside the window. The ERVEBO campaign now running in Tshopo (2,153 of 11,703 targeted) and starting in Bunia on 2026-09-15 targets front-line personnel with a vaccine **WHO explicitly says should not be used programmatically for Bundibugyo**; PARTNERS (MBP134 + remdesivir) and EBO-PEP (obeldesivir) remain trials; Oxford's ChAdOx1 BDBV and Moderna's mRNA-1469 remain Phase I with 4,000 investigational doses released from a 620,000-dose stockpile. Nothing here can bend a ~620-case/week curve inside four weeks.
- The Matanda CTE (North Kivu), the Isiro CTE (Haut-Uélé) and the Bafwasende CTE (Tshopo) all remain under construction or gap-ridden at the anchor; I assume none adds decisive North Kivu capacity inside the +1 or +2 weeks. The CTE Meteo (Tshopo) opened on 09-11 and is assumed to raise Tshopo detection modestly, which is in the Tshopo term.
- Uganda's border measures and point-of-entry screening remain in place; nothing in `npi_summary.json` records their lifting after the end-of-outbreak declaration.
- The medevacked case in Europe stays excluded.

## 10. Where the data were too thin for a defensible forecast

- **Whether North Kivu's growth holds, decelerates or breaks.** This remains the single largest uncertainty and it drives the whole band; the crossover at which North Kivu overtakes Ituri falls inside the forecast window at +2. The evidence that the growth is real is now strong and triangulated (case counts, positivity 17.1% → 24.4% on falling volume, WHO's independent +47.4%, bed saturation 115% → 150%), but the *rate* is estimated from at most four weekly points and four Africa CDC laboratory days, and the province is simultaneously reporting only 38.6–53.5% of expected community alerts, so its true incidence is materially above its reported incidence by an amount I cannot size.
- **The Ituri rate.** The single-week estimate (0.81) and WHO's smoothed 21-day estimate (0.935) differ by 12 percentage points a week, which compounds to a ~180-case difference at +4. I chose 0.93; nothing in the repo resolves which is right, and WHO names seven Ituri health zones with *renewed or increasing* transmission inside a province measured as declining 18.3%.
- **Alert throughput versus incidence.** Alert volumes are high (1,923–1,978/day) and stable, so I attribute the flat national level to incidence — but I cannot rule out that a flat detection effort on a rising true curve is producing a flat reported curve.
- **Post-mortem swab leakage.** Ituri logged 92 death alerts against 63 swabs on 09-12, and only 40% of bodies intercepted at Ituri points of control were swabbed. I cannot convert bodies-not-swabbed into confirmations-not-made, so this sits in the interval rather than the median.
- **The Sunday-09-13 estimate.** Four prior Sundays, one an outlier, and it carries directly into the +1 median.
- **Sud Ubangi.** One case, a community death, in a province 1,500 km from the epicentre that transmitted no alert data on either 09-11 or 09-12. It could be a dead end or the seed of a new focus; I carry it at ~1 case/week inside the "other provinces" term and note that it fattens the upper tail rather than moving the median.
- **Sub-national forecasts.** I used the provincial decomposition to build the national path but publish no provincial numbers. Ituri treatment-centre deaths are still being carried "pending allocation by health zone" (21 on 09-08 alone), Bas-Uélé transmits no logistics data and only 38% of its case-management data, and Tshopo's provincial data have repeatedly been flagged as under revision.
- **Suspected/probable cases.** The suspected series in `DRC_numerical_data_daily.csv` is non-monotonic and definitionally unstable; `national_cumulative_suspected_deaths` has been empty since 11 July and `national_cumulative_suspected_cases` / `..._under_investigation` since 04 August. Not forecast.
- **Recovered cases after 09-10.** The 09-12 fallback returned `national_cumulative_recovered_cases: "7"`, an evident parse failure, and the CSV leaves 09-11 and 09-12 blank. The resolved-outcome CFR bound (67.5%) therefore uses the 09-10 value of 1,671 and is slightly stale.
- **Uganda's central path** carries essentially no information beyond "zero, and the outbreak is closed". The published upper bounds are a stated importation hazard, not an extrapolation, and should be read as such. The dashboard has been static for **49 days**, so Ugandan data alone cannot distinguish "no cases" from "no updates" — though WHO SR17's independent confirmation of zero new confirmed cases and deaths as of 06 September makes the former far more likely.
- **True incidence and true CFR.** With 68.3% of the window's confirmed deaths ascertained post-mortem in the community, three of five bodies passing Ituri points of control unswabbed, North Kivu's centres at 150% with 49% of patients outside them and only 38.6% of expected community alerts notified, IPC ring opening at 36–42% in Ituri, IPC facility scores averaging 32.3% in North Kivu, burial resistances at five Ituri health zones, and a confirmed patient escape still unresolved in North Kivu, reported counts are a lower bound on infections and the reported CFR (48.26% cumulative; 67.5% among resolved outcomes) is inflated by death-biased ascertainment. Only the *reported* series is forecast.
