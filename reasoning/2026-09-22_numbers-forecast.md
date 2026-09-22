# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC; Uganda closed but retained)

**forecast_date:** 2026-09-22 (Tuesday; from the run context, no clock available)
**Output CSV:** `forecasts/numbers/2026-09-22.csv` (first run for this date — no `_v*` suffix)
**Prior companion:** `reasoning/2026-09-15_numbers-forecast.md` + `forecasts/numbers/2026-09-15.csv`, and the 09-08 / 09-01 / 08-25 / 08-18 / 08-11 / 08-04 / 07-28 rounds. Used as priors and scored in §8, not copied. Schema, column names and row structure identical to all eight prior rounds.

Basis: **reported laboratory-confirmed** cases and confirmed deaths (the INSP / WHO / Africa CDC headline series). Suspected and probable cases are excluded. This forecasts *reported counts* only — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline change from the prior round: the national curve has turned down, and the turn is entirely North Kivu.** Last round I built a flat-to-slightly-rising median (678 over 8 days) on the reading that a declining Ituri was being offset by an accelerating North Kivu. Ituri behaved roughly as expected; **North Kivu did the opposite of what I projected**. Its matched six-day count fell from 230 (09-07…09-12) to **121 (09-14…09-19), a ratio of 0.526**, and its laboratory positivity **halved, 24.4% → 13.0%, on slightly higher sample volume** — a combination a testing artefact cannot produce. The national trailing-7 has fallen on six consecutive days (588 → 561 → 533 → 519 → 501 → **472**). I therefore move the median from "flat" to a **gently declining path (~458 confirmed cases in the first full forward week, easing to ~405 by +4)**, but I explicitly **do not extrapolate North Kivu's one-week collapse**, for exactly the reason last round's error occurred: I over-extrapolated a single extreme provincial week then, and I will not do it in the other direction now. The marginal CFR is nudged down from ~0.485 to **~0.475**, tracking the realised week. The upper tail is kept fat because **Ituri's laboratory throughput fell ~40% (306 → 186 samples/day) while its positivity rose 14.1% → 23.1%**, and INSP itself reports demotivation of Ituri responders over unpaid arrears and "weak upward reporting of data in several health zones" on 16, 18 and 19 September.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series, 2026-05-14 → **2026-09-18** (`DRC,2026-09-18,7614,3676,,,,,`). Every day 08-20 → 09-18 present with cases and deaths in the correct columns; recovered runs to 09-16 (1,798) and is blank for 09-17/09-18; suspected-in-isolation runs to 09-16 (905). Also used to correct a typo in last round's §5.2 table: cumulative deaths at 2026-08-16 are **2,378**, not 2,325 (2,325 is the 08-15 value), so the weekly death figures 367 (to 08-16) and 302 (to 08-23) stand |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub column feeds run to **2026-09-16** (confirmed cases 7,475; confirmed deaths 3,605; recovered 1,798; suspected in isolation 905). `insp_fallback` for 2026-09-18 → SitRep **N°127** (`insp.cd/sitrep-n127-mvebdb-18-09-2026/`), cases 7,614 / deaths 3,676; `insp_gap_fallbacks` also carry 2026-09-17 → SitRep **N°126** (7,541 / 3,639) and 2026-09-14 → **N°123** (7,345 / 3,545). The 09-17 fallback's `national_cumulative_recovered_cases: "7"` is an evident parse failure and is correctly not written into the CSV; latest usable recovered figure is **1,798 at 09-16** |
| `data/spread-summaries/screened_reports.json` | Newest documents in repo: **INSP through 2026-09-19** (screened 2026-09-22, l. 1329-1330), 09-18 and 09-17 (screened 2026-09-20); **AfroWHO 2026-09-13 = SR18**, screened 2026-09-16 (l. 1283-1285); Africa CDC through **2026-09-13** (screened 2026-09-18) |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 875-883, daily narratives through reporting day **2026-09-19**, SitRep **N°128**, plus **WHO external situation report 18, data as of 2026-09-13**); Ituri (l. 1766); North Kivu (l. 5410); Haut-Uélé (l. 14997); Tshopo; Bas-Uélé (l. 17883); South Kivu (l. 8366); Sud Ubangi (l. 18167); **Uganda (l. 4011-4017, `"status": "ended"`, last confirmed case 2026-06-21)**; health-zone records for Mongbwalu (l. 2414), Rwampara (l. 3072), Bunia (l. 3755), Nyankunde (l. 4547), Butembo (l. 5948), Katwa (l. 6526), Goma (l. 6704), Bambu (l. 7082), Nizi (l. 7640), Miti-Murhesa (l. 8759), Beni (l. 9874), Aungba (l. 10230), Komanda (l. 10706), Lita (l. 11159), Mangala (l. 11577), Kambala (l. 12544), Nia-Nia (l. 13198), Musienene (l. 13852), Ariwara (l. 15733), Lubunga (l. 15947), Mahagi (l. 16157), Pawa (l. 16350), Isiro (l. 16791), Adja (l. 16893), Wanie-Rukula (l. 17212), Gombari (l. 17502), Viadana (l. 17883) |
| `data/npi-summaries/npi_summary.json` | Alerts (l. 753); contact follow-up (l. 1690); safe burials and post-mortem swabs (l. 2488); **laboratory volume and positivity by province, 13–19 September (l. 3226)**; patients in isolation / bed occupancy (l. 5345); IPC inputs (l. 6068); points of entry (l. 6876); decontamination (l. 10895, 11188); IPC scorecards North Kivu (l. 13798); vaccination (l. 13380) — all through 19 September 2026 |
| `data/pharma-summaries/pharma_summary.json` | Bed capacity/occupancy by province through 19 September (l. 1097); Ituri admissions/exits/recoveries (l. 2055); Tshopo continuity of care and experimental treatment / PEP (l. 3504, 6227); **Matanda CTE construction, North Kivu (l. 4121)**; **CT of HGR Musienene, North Kivu, works started 14 Sep (l. 6021)**; Isiro CTE (l. 4859); Haut-Uélé IPC/case-management inputs (l. 6135); **North Kivu vaccination cold-chain equipment received 18 Sep (l. 6504)** |
| `data/context-summaries/context_summary.json` | Tshopo front-line exposure (l. 557); Ituri hygiene-kit interruption (l. 2199); **contact follow-up by province, 14–19 September (l. 5291)**; point-of-entry completeness (l. 6000); partner support (l. 6667); **laboratory positivity 13 and 19 September (l. 7970)**; Ituri IPC challenges and unswabbed bodies (l. 8339, 13234); ambulance movements (l. 11373); **Ituri responder demotivation over unpaid arrears and weak upward data reporting, 16/18/19 Sep (l. 11421)**; North Kivu bed saturation (l. 12675); safe burials and swabs (l. 14442); **Nizi decontamination-team strike over non-payment and Nzebi point-of-entry strike (l. 15081)**; travellers screened (l. 15733); North Kivu IPC scorecards (l. 16957); community engagement Ituri (l. 18143) and North Kivu (l. 18605); health-worker exposure assessments (l. 19424); **INSP's own trend statements for 18–19 September (l. 20207)**; South Kivu non-reporting (l. 20560); weak coverage around cases (l. 22051); Ituri accountability gap (l. 25844) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` + `..._numerical_values.csv` + `..._metadata.json` | Uganda series ends **2026-07-28**; dashboard `as_of` 2026-07-28, **"Updated 56 days ago"** (56 days before 2026-09-22 = 2026-07-28 ✓); 20 confirmed cases, 2 deaths, 15 imported / 5 local, 18 recoveries, 0 admissions, **0 active contacts under follow-up**, 831 contacts listed / 821 completed 21 d, 3,525 tested, 5,465 travellers screened |

Latest authoritative report in repo: **INSP SitRep N°128, reporting day 2026-09-19** — the anchor date. Latest WHO weekly: **SR18, data as of 2026-09-13**, six days behind the anchor. Latest Africa CDC: reporting date **2026-09-13**.

## 2. Reporting-week convention (re-verified)

2026-01-01 is a Thursday (2024-01-01 Mon; +2 for leap 2024 → Wed 2025; +1 → Thu 2026). Day-of-year for 2026-09-22 = 31+28+31+30+31+30+31+31+22 = 265; (265−1) mod 7 = 264 mod 7 = 5; Thu+5 = **Tuesday** ✓ (matches the run context). doy(09-19) = 262; 261 mod 7 = 2; Thu+2 = **Saturday** ✓. doy(09-20) = 263; 262 mod 7 = 3 → **Sunday**. doy(09-27) = 270; 269 mod 7 = 3 → **Sunday** ✓. doy(10-04) = 277; 276 mod 7 = 3 → **Sunday** ✓. doy(10-11) = 284; 283 mod 7 = 3 → **Sunday** ✓. doy(10-18) = 291; 290 mod 7 = 3 → **Sunday** ✓.

Independently confirmed by the WHO AFRO ladder, now eight links long: SR11 data as of **07-26**, SR12 **08-02**, SR13 **08-09**, SR14 **08-16**, SR15 **08-23**, SR16 **08-30**, SR17 **09-06**, SR18 **09-13** — a strict Sunday ladder. SR18 states that "since report 17 a further **572** confirmed cases and **284** confirmed deaths were reported, bringing the cumulative national total to **7,258** confirmed cases including **3,510** deaths", and 7,258 − 6,686 = 572 and 3,510 − 3,226 = 284 against the CSV's 09-06 and 09-13 rows ✓, which pins SR18 to 09-13 arithmetically.

Next four Sunday week-endings **on/after** forecast_date 2026-09-22: **2026-09-27 (+1), 2026-10-04 (+2), 2026-10-11 (+3), 2026-10-18 (+4)**. 2026-09-20 is a Sunday but falls *before* forecast_date, so it is not a horizon; its remaining day is absorbed into the +1 window.

`days_from_anchor`: DRC 8 / 15 / 22 / 29; Uganda 61 / 68 / 75 / 82. Horizon +0 = `anchor_date`, so cumulative = anchor + running sum of the "new" medians (verified in §7).

**The +1 window is 8 days, not 7**, because the anchor day 2026-09-19 is a Saturday: the increment 09-19 → 09-27 covers 09-20 (the Sunday that closes the current, partly-observed reporting week) plus the complete week 09-21…09-27. Increments +2, +3 and +4 are clean 7-day Monday-to-Sunday weeks. This is handled explicitly in §5.5 by adding an estimated Sunday-09-20 term to a full projected week, and it is why the +1 "new" median (514) is larger than the +2 median (440) although the underlying weekly path is declining — per-day the medians are 64.3, 62.9, 60.3, 57.9.

## 3. Anchors

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-09-19** | **7,672** | **3,699** | INSP SitRep **N°128**, reporting day 19 September 2026, via `spread_summary.json` l. 883: *"INSP's situation report N°128 for the reporting day of 19 September 2026 records 58 new confirmed cases nationally, including 13 community deaths confirmed by post-mortem swab, together with 10 confirmed intra-CTE deaths, taking the cumulative national total to 7,672 confirmed cases and 3,699 confirmed deaths (case fatality 48.2%). The new cases were notified in Ituri (38), North Kivu (14), Haut-Uélé (5) and Tshopo (1)"* |
| Uganda | **2026-07-28** | **20** | **2** | `numerical_data_uganda_numerical_values.csv` row 2026-07-28 (MoH dashboard as-of date), `..._metadata.json` "Updated 56 days ago"; `spread_summary.json` l. 4011-4017 records the episode as **ended**, last confirmed case 2026-06-21, re-confirmed by WHO SR17 (data as of 09-06: status ended, 20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable death) |

**Why the anchor is 09-19 rather than the CSV's last row (09-18).** The extraction pipeline last ran with GitHub feeds to 09-16 and an INSP fallback to 09-18, so `DRC_numerical_data_daily.csv` ends at 7,614 / 3,676. But `screened_reports.json` records **SitRep N°128 for 2026-09-19 screened on 2026-09-22**, and `spread_summary.json` carries its full narrative. This is the same primary source (INSP) that supplies the CSV's own fallback rows, one day fresher, and it closes exactly against the CSV: 7,614 + 58 = **7,672** ✓ and 3,676 + 13 + 10 = **3,699** ✓. I therefore use 09-19 as the latest reliable cumulative, which also makes the +1 window a clean 8 days.

**Pipeline health — exact daily closure over eight days.** Every day 09-12 → 09-19 is present, with the provincial split given in each narrative:

| day | SitRep | cum. cases | new | Ituri | N. Kivu | H.-Uélé | Tshopo | B.-Uélé | cum. deaths | new (comm. + CTE) |
|---|---|---|---|---|---|---|---|---|---|---|
| 09-12 | N°121 | 7,200 | +87 | 44 | 37 | 3 | 3 | 0 | 3,475 | +38 (28+10) |
| 09-13 | N°122 | 7,258 | +58 | 44 | 12 | 2 | 0 | 0 | 3,510 | +35 (23+12) |
| 09-14 | N°123 | 7,345 | +87 | 57 | 21 | 9 | 0 | 0 | 3,545 | +35 (26+9) |
| 09-15 | N°124 | 7,404 | +59 | 35 | 21 | 0 | 1 | 2 | 3,577 | +32 |
| 09-16 | N°125 | 7,475 | +71 | 41 | 27 | 2 | 1 | 0 | 3,605 | +28 |
| 09-17 | N°126 | 7,541 | +66 | 37 | 20 | 4 | 5 | 0 | 3,639 | +34 (16+18) |
| 09-18 | N°127 | 7,614 | +73 | 46 | 18 | 6 | 3 | 0 | 3,676 | +37 (25+12) |
| 09-19 | N°128 | 7,672 | +58 | 38 | 14 | 5 | 1 | 0 | 3,699 | +23 (13+10) |

Reported new cases 09-13…09-19 = 58+87+59+71+66+73+58 = **472**, and 7,672 − 7,200 = **472** ✓ exact. Reported new deaths = 35+35+32+28+34+37+23 = **224**, and 3,699 − 3,475 = **224** ✓ exact. Every daily provincial split sums to its national total (e.g. 09-14: 57+21+9 = 87 ✓; 09-17: 37+20+4+5 = 66 ✓). **Four consecutive clean windows with zero retrospective harmonisation.**

**Provincial reconciliation of the DRC anchor** (all from `spread_summary.json`, reporting day 2026-09-19):
Cases: Ituri **5,913** (l. 1766) + North Kivu **1,402** (l. 5410) + the five small provinces **357** = **7,672** ✓ exact. Building the small-province total from 09-12 cumulatives and the eight days of splits: Haut-Uélé 279 + 28 = **307**; Tshopo 28 + 11 = **39**; Bas-Uélé 5 + 2 = **7**; South Kivu **3**; Sud Ubangi **1** → 307+39+7+3+1 = **357** ✓.
Independently: Ituri 5,615 + (44+57+35+41+37+46+38) = 5,615 + 298 = **5,913** ✓; North Kivu 1,269 + (12+21+21+27+20+18+14) = 1,269 + 133 = **1,402** ✓.
Deaths: Ituri 2,559 + 144 = **2,703**; North Kivu 786 + 64 = **850**; small provinces 130 + 16 = **146**; total **3,699** ✓ exact.
Cumulative reported CFR 3,699/7,672 = **48.21%**, matching the "case fatality 48.2%" INSP prints ✓.
Ituri share 5,913/7,672 = **77.1%** (78.0% at 09-12); North Kivu 1,402/7,672 = **18.3%** (17.6%).

**Scope.** DRC is the only country with active transmission — **seven** affected provinces, **63 of 167 health zones (37.7%)** at 09-19 (the one new zone in the window being **Dungu, Haut-Uélé, on 09-18**), last confirmed case 2026-09-19. South Kivu remains counted among the affected provinces with no active transmission (WHO SR18: "no recent transmission is evident in Sud-Kivu", its single zone Miti-Murhesa among the 13 reporting no case in 24 Aug – 13 Sep). Uganda's MoH declared its outbreak over on 2026-07-28; I keep Uganda in the CSV with a **median of zero and cumulative frozen at 20 / 2**, for continuity with the eight prior rounds and because the honest quantity there is a **re-introduction hazard** (§7). The medevacked case in Europe stays excluded as a recovered medevac-only case with no local transmission.

## 4. Reporting artefacts identified and how they were handled

**4.1 No right-truncation of the observed data, but the current reporting week is only 6/7 observed.** Every day 09-13 → 09-19 is present and complete. But 09-19 is a **Saturday**, so the reporting week ending Sunday 2026-09-20 is observed for six of its seven days (414 cases, 189 deaths). I do **not** treat this as a completed week; where a weekly figure for the week to 09-20 is needed I estimate it explicitly and label it (§4.2), and the six-day partial is compared only against the **matched six days** of the previous week (09-07…09-12, also Mon–Sat), never against a full week.

**4.2 Sunday day-of-week factor, re-estimated on five Sundays.** Sundays: 08-16 **76**, 08-23 **70**, 08-30 **59**, 09-06 **82**, 09-13 **58**. Sunday as a share of its own week: 76/640 = 11.9%, 70/563 = 12.4%, 59/516 = 11.4%, 82/586 = 14.0%, 58/572 = 10.1% — mean **12.0%**. Equivalently, Sunday against the mean of the preceding six days of the same week: 76/94.0 = 0.809, 70/82.2 = 0.852, 59/76.2 = 0.775, 82/84.0 = 0.976, 58/85.7 = 0.677 — mean **0.818**. The current six-day mean is 414/6 = 69.0/day, so the expected **Sunday 09-20 ≈ 0.818 × 69.0 = 56 cases**, hence a week to 09-20 of 414 + 56 = **470**, or equivalently 414/0.880 = **470** ✓ (the two estimators agree to the unit). Last round the same procedure predicted Sunday 09-13 at 73 and the week to 09-13 at 587; the realised values were **58** and **572**, i.e. the Sunday term was 21% high and the weekly total 2.6% high. Over two rounds the estimator has been 21% low then 21% high — unbiased but noisy, and the residual noise sits inside the +1 interval (±23 against a 50% band 110 wide).
For deaths, Sunday shares were 53/367 = 14.4%, 38/302 = 12.6%, 39/270 = 14.4%, 51/276 = 18.5%, 35/284 = 12.3% — mean **14.4%** — giving **Sunday 09-20 ≈ 32 deaths** and a week to 09-20 of 189/0.856 = **221**.

**4.3 The North Kivu decline is NOT a testing artefact — the laboratory data run the same way as the case data, and harder.** From `npi_summary.json` l. 3226 and `context_summary.json` l. 7970:
*North Kivu* — 09-13 12/164 = 7.3%; 09-14 21/151 = 13.9%; 09-15 21/160 = 13.1%; 09-16 27/217 = 12.4%; 09-17 20/171 = 11.7%; 09-18 18/116 = 15.5%; 09-19 14/116 = 12.1%. Pooled **133/1,095 = 12.1% on 156 samples/day**, against last round's pooled 09-07…09-10 of **143/586 = 24.4% on 146.5 samples/day**. Positivity **halved on higher volume**. The positive counts also reconcile exactly with the case counts (121 positives 09-14…09-19 = 121 new confirmed cases). No scale-down of testing, no backlog: this is a genuine fall in North Kivu incidence, and it is the single most important finding of this round.
*Ituri* — 09-13 44/211 = 20.9%; 09-14 57/203 = 28.1%; 09-15 35/177 = 19.8%; 09-16 41/204 = 20.1%; 09-17 37/165 = 22.4%; 09-18 46/200 = 23.0%; 09-19 38/151 = 25.2%. Pooled 09-14…09-19 **254/1,100 = 23.1% on 183 samples/day**, against 09-07…09-10 of **173/1,223 = 14.1% on 306 samples/day**. **Volume down 40%, positivity up 9 points.** This is the opposite signature and it cuts the other way: Ituri's flat reported count is being produced on a much smaller and more selected testing base, so Ituri's true incidence is plausibly above its reported incidence by an amount I cannot size. It is the principal reason for a fat upper tail (§7) rather than a lower median.
*Haut-Uélé* — 09-16 2/16 = 12.5%; 09-18 6/34 = 17.6%; 09-19 5/19 = 26.3%; small volumes, consistent with a province easing but not closing (and with the newly affected Dungu zone).

**4.4 Alert throughput rose while confirmations fell.** `npi_summary.json` l. 753: 2,022 alerts on 09-14 (1,568 verified), 2,590 on 09-15 (1,963), 2,222 on 09-16 (1,922), 2,819 on 09-17 (2,507), 1,852 on 09-18 (1,447), 2,399 on 09-19 (2,132) — mean **2,317/day**, against roughly 1,900–2,100/day in the previous window (1,628 on 09-05, 1,923 on 09-11, 1,978 on 09-12). Suspected cases in isolation rose from ~825/day (09-07…09-10) to **905–938** (09-13…09-16). So the detection *funnel* widened by ~15% while confirmed cases fell 20% — supporting a genuine fall in incidence at the national level. The one inconsistency is Ituri's 40% fall in samples analysed against rising alerts and rising suspects, which points to a **sampling/laboratory bottleneck specific to Ituri**, not to a fall in Ituri's suspect load.

**4.5 Deaths remain majority community-ascertained.** In the eight days 09-12…09-19 the splits given are 28+10, 23+12, 26+9, 16+18, 25+12, 13+10 for the six days with a published split — community deaths consistently ~60–70% of confirmed deaths. Because a post-mortem community confirmation is simultaneously a new case and a new death, roughly two-thirds of the death series remains contemporaneous with the case series and only the intra-CTE third is genuinely lagged; the lag correction applied to the marginal CFR is correspondingly modest (§6).

**4.6 Post-mortem swab coverage: North Kivu excellent, Ituri leaky.** `context_summary.json` l. 14442: on 09-17 North Kivu conducted 58 burials and swabbed **60 of 61 bodies (98.4%)**, and on 09-18 53 burials with **42 of 44 swabbed (95.5%)**; Ituri on 09-18 recorded 104 safe-burial alerts, carried out 80 burials (76.9%) and swabbed **69 of 80 (86.3%)**; on 09-19 Ituri registered **99 alerts** (nine carried over), carried out 81 of 97 burials (82.0%) and swabbed **67 of 79 bodies, so 12 (15.2%) could not be swabbed**. `npi_summary.json` l. 2488 adds 10 bodies left unswabbed at Fataki and Mandima on 09-15 for want of inputs, teams and family consent. So North Kivu's fall cannot be explained by unswabbed bodies (its swab coverage is near-complete), while Ituri's residual under-confirmation persists.

**4.7 Response-completeness indicators: North Kivu improving, Ituri deteriorating.** Better, North Kivu: bed capacity rebased and expanded — occupancy moved from **145.6% (09-13) and 152.6% (09-14) "over-saturated"** to a standardised 228-bed denominator at **94.7% (09-15), 96.9% (09-16), 95.2% (09-17), 98.2% (09-18), 95.6% (09-19)** described as "close to saturation" (`pharma_summary.json` l. 1097; `context_summary.json` l. 12675); Matanda CTE construction ongoing and the CT of HGR Musienene started on 09-14 (l. 4121, 6021); all 18 ambulance movements completed on 09-18 against Ituri's 17 of 33 (l. 11373); IPC rings opened at 65.9% then 77.5%, facility decontamination 74.2% then 82.8% (l. 16957); IPC/WASH scorecards of 84.9% at Matanda, 83% at the coordination unit and 93.7% at the Katwa treatment centre on 09-19; vaccination cold-chain equipment received on 09-18.
Worse, Ituri: **"demotivation of Ituri's response actors linked to unpaid arrears, together with a weak upward reporting of data in several health zones and an absence of numerical data on the interventions carried out around cases"**, listed among the province's challenges on 16, 18 and 19 September (`context_summary.json` l. 11421); a **strike of the decontamination teams of Nizi health zone over non-payment** on 09-14 and a point-of-entry strike at Nzebi to 09-15 (l. 15081); household hygiene-kit supply interrupted 09-18 and resumed 09-19 (l. 2199); around-case interventions covering **only 10 of Ituri's 28 health zones**, reaching 21 of the last 46 confirmed cases (45.7%) but only 13.7% of confirmed cases under follow-up on 09-19 (l. 22051); national contact follow-up falling to **79.9% on 09-19 from 87.8%, INSP explicitly attributing the retreat to a fall in reporting completeness in several health zones** (l. 5291); Ituri's contact denominator itself falling from 20,930 (09-14) to 15,682 (09-17).
Still unresolved elsewhere: no bed at all available at Butembo or Katwa on every day of the window; North Kivu IPC facility scorecards averaging **17.6% on 09-18**; coverage around the latest North Kivu cases weak in nine health zones; Haut-Uélé point-of-entry functionality falling to 71.4%; South Kivu absent from the 09-18 provincial alert table.
Net read: the Ituri reading is the noisier of the two, and its noise is skewed towards under-reporting.

**4.8 No dump in the window.** No harmonisation, reclassification or database-integration event is recorded anywhere in `spread_summary.json` for 09-13 → 09-19; daily and provincial closure is exact (§3). WHO SR18's independent totals equal the INSP cumulatives to the unit at 09-13, ruling out a pending reconciliation between the two sources.

**4.9 Sud Ubangi has two community deaths pending at INRB.** `npi_summary.json` l. 3226 records that on 09-18 "the samples taken around the two community deaths reported in Sud-Ubangi were sent to the INRB", and `context_summary.json` l. 5291 shows the province's contact follow-up rising from 41.0% (16/39) on 09-14 to 100% (42/42) on 09-19. Its confirmed count is still **1**. Two pending post-mortem results in a province 1,500 km from the epicentre fatten the upper tail; they do not move the median.

**4.10 No curve-bending intervention inside the window.** ERVEBO front-line vaccination officially launched at the Grand Laboratoire in Bunia on 09-19 with MSF support (`context_summary.json` l. 6667), and North Kivu received cold-chain equipment on 09-18 — but WHO's standing guidance (carried in `pharma_summary.json`) is that licensed ERVEBO should not be used programmatically for Bundibugyo virus disease. Tshopo's experimental treatment / PEP reached **146 persons (19 confirmed cases, 127 under post-exposure prophylaxis)** by 09-17 and was unchanged on 09-18 and 09-19. None of this can bend a ~470-case/week national curve inside four weeks.

## 5. DRC — case dynamics (arithmetic)

### 5.1 Weekly (Sunday-ending) national confirmed cases

| week ending | cum. cases | weekly new | de-dumped | ratio vs prev. |
|---|---|---|---|---|
| 07-26 | 3,262 | 839 | **567** (= 839 − 272 retro) | 1.233 |
| 08-02 | 3,802 | 540 | 540 | 0.952 |
| 08-09 | 4,381 | 579 | 579 | 1.072 |
| 08-16 | 5,021 | **640** | 640 | 1.105 ← peak week |
| 08-23 | 5,584 | **563** | 563 | 0.880 |
| 08-30 | 6,100 | **516** | 516 | 0.917 |
| 09-06 | 6,686 | **586** | 586 | 1.136 |
| 09-13 | 7,258 | **572** | 572 | 0.976 |
| 09-20 | *(7,728 est.)* | **≈470 est.** | ≈470 | **≈0.822** |

The load-bearing comparison is the **matched six-day window**: 09-07…09-12 = 71+86+99+80+91+87 = **514**; 09-14…09-19 = 87+59+71+66+73+58 = **414**. Ratio **414/514 = 0.805**. Matched by day of week: Mon 71→87 (+23%), Tue 86→59 (−31%), Wed 99→71 (−28%), Thu 80→66 (−18%), Fri 91→73 (−20%), Sat 87→58 (−33%). Five of six matched days down, and the one up-day is the Monday that follows an unusually low Sunday.

Trailing 7-day totals, day by day: 596 (to 09-12), 572, 588, 561, 533, 519, 501, **472 (to 09-19)**. That is **six consecutive daily falls**, from 588 to 472 — a 19.7% fall over six days, or 0.964/day, which annualises to 0.773/week if held. The anchor's trailing-7 of **472 (67.4/day)** is the level I build forward from; the last four weekly totals average 536 and the last two average 521.

### 5.2 Weekly deaths

| week ending | cum. deaths | weekly new | ratio | marginal CFR |
|---|---|---|---|---|
| 08-09 | 2,011 | 304 | 1.126 | 304/579 = 52.5% |
| 08-16 | 2,378 | **367** | 1.207 | 367/640 = **57.3%** ← peak |
| 08-23 | 2,680 | 302 | 0.823 | 302/563 = 53.6% |
| 08-30 | 2,950 | 270 | 0.894 | 270/516 = 52.3% |
| 09-06 | 3,226 | **276** | 1.022 | 276/586 = 47.1% |
| 09-13 | 3,510 | **284** | 1.029 | 284/572 = **49.7%** |
| 09-20 | *(3,731 est.)* | **≈221 est.** | ≈0.778 | ≈221/470 = **47.0%** |

(The cumulative deaths at 08-16 are **2,378** from the CSV; last round's table mis-transcribed 2,325, which is the 08-15 value. The weekly figures are unaffected.)

Matched six-day windows: deaths 09-07…09-12 = **249**; 09-14…09-19 = **189**. Ratio 0.759 — deaths down 24% while cases were down 20%. Trailing-7 deaths: 300 (to 09-12) → 284 → 278 → 267 → 256 → 241 → 239 → **224 (to 09-19)**, also six consecutive falls. Trailing-7 marginal CFR at the anchor = 224/472 = **47.5%**. Cumulative reported CFR: 48.36% (08-30) → 48.26% (09-12) → **48.21% (09-19)** — flat at 48.2–48.4% for four weeks.

### 5.3 Provincial decomposition — the whole story is North Kivu

| province | wk 08-30 | wk 09-06 | wk 09-13 | **6 d to 09-12** | **6 d to 09-19** | matched ratio | wk 09-20 est. | cum. 09-19 |
|---|---|---|---|---|---|---|---|---|
| Ituri | 361 | 349 | **294** | 250 | **254** | **1.016** | ≈288 | 5,913 |
| North Kivu | 108 | 203 | **242** | 230 | **121** | **0.526** | ≈137 | 1,402 |
| Haut-Uélé | 41 | 31 | **28** | 26 | **26** | 1.000 | ≈30 | 307 |
| Tshopo | 4 | 3 | **6** | 6 | **11** | 1.83 | ≈13 | 39 |
| Bas-Uélé | 2 | 0 | **1** | 1 | **2** | — | ≈2 | 7 |
| Sud Ubangi | 0 | 0 | **1** | 1 | **0** | — | 0 | 1 |
| South Kivu | 0 | 0 | **0** | 0 | **0** | closed | 0 | 3 |
| **total** | **516** ✓ | **586** ✓ | **572** ✓ | **514** ✓ | **414** ✓ | **0.805** | **≈470** | **7,672** ✓ |

Provincial deaths over the seven days 09-12 → 09-19: Ituri 2,559 → 2,703 = **144** (marginal CFR 144/298 = **48.3%**); North Kivu 786 → 850 = **64** (64/133 = **48.1%**); small provinces **16**. Total 224 ✓ (national 3,699 − 3,475 = 224).

**The composition has reversed again.** Ituri is 61.4% of the current six days' cases (was 48.6%) and *flat*; North Kivu is 29.2% (was 44.7%) and falling at ~0.53/week; Haut-Uélé is 6.3% and flat; Tshopo has nearly doubled off a tiny base. The national fall is arithmetically almost exactly North Kivu's: 514 − 414 = 100, and North Kivu alone contributed −109.

Removing the Sunday distortion (Ituri's Sunday 09-13 was an anomalous 44, North Kivu's only 12), **Ituri Mon–Sat** ran 310 (wk to 09-06) → 250 (wk to 09-13) → 254 (current), i.e. 0.806 then 1.016, a two-week geometric mean of **0.905/week**; **North Kivu Mon–Sat** ran 164 → 230 → 121, i.e. 1.402 then 0.526, a two-week geometric mean of **0.859/week**.

### 5.4 WHO SR18 (data as of 2026-09-13) reconciles to the unit

`spread_summary.json` l. 883: *"During the most recent 21 days (24 August - 13 September 2026) 1,674 confirmed cases were reported nationally, 6.1% fewer than the 1,782 of the preceding 21 days, but the national decline masks a pronounced geographic redistribution: cases fell 25.0% in Ituri (1,338 to 1,004) and 16.7% in Haut-Uele (120 to 100) while rising 76.1% in Nord-Kivu (314 to 553), Tshopo rose from 8 to 13 and Bas-Uele from 2 to 3 cases, and one case was reported in the newly affected province of Sud-Ubangi."*

Every one of those figures is reproduced exactly by summing my Sunday weeks:
- National 24 Aug – 13 Sep = 516 + 586 + 572 = **1,674** ✓; 3–23 Aug = 579 + 640 + 563 = **1,782** ✓; ratio 0.9394 = **−6.1%** ✓
- Ituri = 361 + 349 + 294 = **1,004** ✓ (previous 1,338; −25.0% ✓)
- North Kivu = 108 + 203 + 242 = **553** ✓ (previous 314; +76.1% ✓)
- Haut-Uélé = 41 + 31 + 28 = **100** ✓ (previous 120; −16.7% ✓)
- Tshopo = 4 + 3 + 6 = **13** ✓; Bas-Uélé = 2 + 0 + 1 = **3** ✓; Sud Ubangi = **1** ✓
- Cross-total: 1,004 + 553 + 100 + 13 + 3 + 1 = **1,674** ✓
- Deaths: Ituri 706 → **495** (−29.9%); North Kivu 213 → **299** (+40.4%); Haut-Uélé 50 → **31** (−38.0%); 495 + 299 + 31 = 825 against my national 21-day death total of 270 + 276 + 284 = 830, leaving 5 for Tshopo/Bas-Uélé/Sud Ubangi. Consistent ✓

This is the **second consecutive round** in which an independent authoritative source reproduces my weekly provincial decomposition exactly, so all remaining uncertainty is in the forward rates, not the measured history.

Other SR18 content used. Within a province measured at −25.0%, **Ituri is heterogeneous**: Rwampara −58.9% (258 → 106), Nizi −42.9% (210 → 120), Nia-Nia −48.3% (89 → 46), Bunia −25.8% (384 → 285) — but **Komanda +245.5% (22 → 76, the steepest rise in the province)**, Mangala +26.1% (92 → 116), Mongbwalu +22.0% (50 → 61), Lita +16.1% (56 → 65). Within North Kivu the intensification to 09-13 was **broad-based**: Butembo +98.0% (51 → 101), Beni +109.4% (53 → 111), Musienene +70.4% (27 → 46), with Goma the only zone reporting nothing; the province reached "its highest incidence since the start of the outbreak" and 33.0% of newly reported cases and 36.0% of deaths. Haut-Uélé's decline conceals **Pawa +375% (8 → 38)**, while Isiro declined. **49 of 62 affected health zones (79.0%)** reported at least one case in the 21 days and **13 (21.0%) reported none** — up from 9 of 61 in SR17. Sud Ubangi's first case is in Bulu health zone, a province bordering the Central African Republic and the Republic of the Congo, "a geographic expansion that heightens concern about further spread towards international borders".

Note the timing: SR18 measures a window ending 09-13 and therefore **predates the North Kivu turn entirely**. Its +76.1% is an accurate statement about a period that has just ended; it is not a forward rate.

### 5.5 Forward build and chosen central path

**Provincial build**, from the estimated week to 09-20 (each province's six-day figure grossed by 1/0.880 per §4.2): Ituri ≈288, North Kivu ≈137, Haut-Uélé ≈30, Tshopo ≈13, Bas-Uélé ≈2, Sud Ubangi 0; total ≈470 (the provincial sum is 470 against the national estimator's 470 ✓).

- **Ituri at 0.95/week.** Its estimators disagree: the matched six days say 1.016 (flat), the Mon–Sat two-week geometric says 0.905, the four-week weekly geometric (398 → 288) says (288/398)^¼ = **0.922**, and WHO's smoothed 21-day measurement says −25.0% = **0.909/week**. I take **0.95**, above all of them, because the reported flat week was produced on **40% less laboratory volume at 9 points higher positivity** (§4.3), because INSP records responder demotivation and weak upward data reporting in Ituri on three of the last four days (§4.7), and because WHO names four Ituri zones with *rising* transmission including Komanda at +245%. A rate of 0.95 treats roughly half of the measured Ituri decline as real and half as reporting contraction that could unwind. → 288 → **274, 260, 247, 235**
- **North Kivu at 1.06, 0.97, 0.95, 0.95.** This is deliberately *not* an extrapolation of the measured 0.526. Its estimators: the matched six days say 0.526; the Mon–Sat two-week geometric says 0.859; the weekly series 108 → 203 → 242 → ≈137 has a three-week geometric of (137/108)^⅓ = **1.081**; WHO's smoothed 21-day measurement through 09-13 says **+76.1% = 1.207/week**. The realised 137 sits far below the three-week average of 194. I therefore set a small upward reversion at +1 (137 → 145, i.e. 1.06) followed by a gentle decline, giving 145, 140, 133, 126 — a four-week total of 544, which is what a level of ~136/week held flat would give. I damp the collapse because one week of −47% in a province that WHO measured at +76% over the preceding three weeks is not yet a trend, because the province's patient census kept *rising* through the window (332 on 09-13 → 376 on 09-19, `pharma_summary.json` l. 1097), and because Butembo and Katwa still had **no bed at all available on every day of the window** with IPC facility scorecards averaging 17.6% and around-case coverage weak in nine health zones. I do not damp it further — i.e. I do not project renewed growth — because the laboratory evidence is unambiguous: positivity halved on higher volume, swab coverage is 95–98%, and the response genuinely improved (bed capacity rebased, rings at 66–78%, all ambulance movements completed). → 137 → **145, 140, 133, 126**
- **Haut-Uélé at 0.96/week** from 30 → **29, 28, 27, 26**. WHO's 21-day figure is −16.7% (0.941/week) and the matched six days are exactly flat (26 → 26); a new health zone (Dungu) became affected on 09-18 and Pawa is at +375%, which holds it from falling faster.
- **Tshopo + Bas-Uélé + Sud Ubangi ≈ 16, 16, 18, 18/week**, slowly rising. Tshopo's six-day count nearly doubled (6 → 11), INSP explicitly describes "a rebound in Tshopo" on 09-18 (`context_summary.json` l. 20207), its isolation census rose from 6 to 12 patients, and its PEP cohort grew from 112 to 127. Bas-Uélé remains sporadic. Sud Ubangi carries two community deaths pending at INRB.

Build totals for the weeks ending 09-27 / 10-04 / 10-11 / 10-18: 274+145+29+16 = **464**; 260+140+28+16 = **444**; 247+133+27+18 = **425**; 235+126+26+18 = **405**.

**Top-down cross-check.** Log-linear fit to the last five completed-or-estimated weekly totals (563, 516, 586, 572, 470; x = 0…4): mean log = 6.29094, Sxx = 10, Sxy = −0.2580, slope = **−0.0258** → r = **0.9745**, fitted current level e^(6.29094 − 0.0516) = **513**. On the last four (516, 586, 572, 470; x = 0…3): mean log = 6.28035, Sxx = 5, Sxy = −0.1521, slope = −0.0304 → r = **0.9700**, fitted current level **510**. On the last three (586, 572, 470): geometric r = (470/586)^½ = **0.896**. On the last two: 470/572 = **0.822**. So the top-down estimators run **r ≈ 0.82–0.97** with a fitted current level of **510–513** — above the raw 470, i.e. the fits treat part of the 470 as a dip. Taking r = 0.96 from a base of 470 gives weeks of 451, 433, 416, 399.

**Blend.** Averaging the provincial build (464, 444, 425, 405) with the top-down path (451, 433, 416, 399) gives **458, 439, 421, 402**. I adopt **458, 440, 422, 405** and convert the first to the 8-day +1 window:

**+1 (8 days, 09-20…09-27)** = Sunday 09-20 (**56**, §4.2) + week to 09-27 (**458**) = **514**.
**Median weekly-new / 8-day-new: 514, 440, 422, 405.** Cumulative: 7,672 → **8,186 / 8,626 / 9,048 / 9,453**.

Cross-checks:
- Per-day: 514/8 = **64.3**, 440/7 = 62.9, 422/7 = 60.3, 405/7 = 57.9, against the anchor's trailing-7 of **67.4/day**. The median is "the current rate, less 5%, easing to less 14%".
- Total +4 increment 1,781 over 29 days = **61.4/day**, i.e. **91%** of the anchor rate.
- Implied weekly factors, normalising +1 to a 7-day equivalent (514 × 7/8 = 450): 450 → 440 → 422 → 405, i.e. 0.978, 0.959, 0.960 — against the estimated week-to-09-20 level of 470, the first step is 0.974.
- Two-component sanity: with Ituri at 0.95 and North Kivu held *flat* at 137, the four-week total would be 1,556 + 548 + 110 + 68 ≈ 1,790; with Ituri at 0.92 and North Kivu at 0.85, ~1,520; with Ituri at 1.00 and North Kivu at 1.10, ~2,100. My 1,781 sits just above the middle scenario.

**Why a gently declining median and no imposed turning point.** I am not imposing a turn; I am following one that the data have already produced and that three independent instruments corroborate: the national trailing-7 has fallen on six consecutive days (588 → 472); North Kivu's matched six-day count halved with positivity halving on higher volume and near-complete swab coverage; deaths fell in step (300 → 224 trailing-7). What I decline to do is extrapolate the *rate* of that turn: r = 0.822 (the one-week ratio) sustained for four weeks would give a +4 increment of ~1,230, which is close to my `lo90`, not my median. The median is a 0.96–0.98 path, i.e. about a quarter of the measured one-week decline carried forward.

**Why not a flat or rising median.** Ituri is measured flat at best and −25% over 21 days by WHO; Haut-Uélé is flat-to-down; 13 of 62 health zones went 21 days with no case; only one new health zone was affected in the window and it was Dungu, a low-incidence Haut-Uélé zone; North Kivu's laboratory signal is unambiguous; and the national alert funnel widened 15% while confirmations fell 20%. A flat national median would require assuming that all of the last week's fall is reporting artefact, which the North Kivu positivity data contradict.

## 6. DRC — CFR / deaths (arithmetic)

Marginal (weekly) reported deaths ÷ weekly reported cases: **57.3%** (peak, to 08-16), **53.6%**, **52.3%**, **47.1%** (to 09-06), **49.7%** (to 09-13), and **45.7%** on the matched six days to 09-19 (189/414) or **≈47.0%** for the estimated week to 09-20 (221/470). Trailing-7 at the anchor: 224/472 = **47.5%**. Pooled: last two weeks (284+221)/(572+470) = 505/1,042 = **48.5%**; last three weeks (276+284+221)/(586+572+470) = 781/1,628 = **48.0%**.

Provincial marginal CFR on the seven days 09-12 → 09-19: **Ituri 144/298 = 48.3%** (against 55.7% the week before; its cumulative is 2,703/5,913 = **45.7%**); **North Kivu 64/133 = 48.1%** (its cumulative is 850/1,402 = **60.6%**, down from 61.9%); small provinces 16/41 = 39.0%.

**Mix drivers, in both directions.**
*Upward:* both large provinces have declining case curves with lagged intra-CTE death streams, which mechanically raises the marginal ratio for one to two weeks (Ituri's intra-CTE deaths were 18 on 09-17 against 9 on 09-14). Ituri's around-case coverage reaches only 10 of 28 health zones and 13.7% of confirmed cases under follow-up, and 12 of 79 bodies went unswabbed on 09-19 — poor follow-up raises realised lethality among those detected. North Kivu still had no bed at Butembo or Katwa on any day of the window.
*Downward:* both provincial marginal CFRs converged to ~48% from very different directions (Ituri 55.7% → 48.3%, North Kivu's cumulative 61.9% → 60.6%), Haut-Uélé and the small provinces sit near 39%, Ituri's bed occupancy fell to 42–43% with exits running close to admissions and 30 recoveries on 09-18, and the estimated week to 09-20 prints 47.0%.

I take marginal CFRs of **0.480, 0.478, 0.475, 0.472**, i.e. essentially the last three weeks' pooled 48.0% easing gently towards the most recent 47.0–47.5%.

Mix check at +2: weights Ituri 260/440 = 59.1%, North Kivu 140/440 = 31.8%, other 9.1%. Applying Ituri at 0.49 (between its 48.3% seven-day marginal and its 55.7% of the week before), North Kivu at 0.48 (its observed 48.1%) and the small provinces at 0.39 gives 0.591×0.49 + 0.318×0.48 + 0.091×0.39 = 0.290 + 0.153 + 0.035 = **0.478** ✓ exactly the chosen value.

514 × 0.480 = 247; 440 × 0.478 = 210; 422 × 0.475 = 200; 405 × 0.472 = 191.

**Median new deaths: 247, 210, 200, 191.** Cumulative: 3,699 → **3,946 / 4,156 / 4,356 / 4,547**.

Cross-check against the death series in its own right: weekly deaths 302 → 270 → 276 → 284 → ≈221 (ratios 0.894, 1.022, 1.029, 0.778). My path in 7-day-equivalent terms is 247 × 7/8 = 216, then 210, 200, 191 → ratios against the 221 estimate of 0.978, 0.972, 0.952, 0.955, i.e. deaths decline gently from ~220 to ~190/week. That is the right shape for a case curve declining at 0.96–0.98 with a one-week death lag.

Implied cumulative reported CFR: 3,946/8,186 = **48.20%**; 4,156/8,626 = **48.18%**; 4,356/9,048 = **48.14%**; 4,547/9,453 = **48.10%** — flat at the anchor's 48.21% and at the 48.2% INSP and WHO both print. Bounded above by the resolved-outcome ratio 3,605/(3,605 + 1,798) = **66.7%** (using the latest date, 09-16, on which both recovered and deaths are populated) and below by the lowest weekly marginal rate observed since July (47.0%).

## 7. Interval construction

Bands are placed on the **cumulative increment** from the anchor, so cumulative ≥ anchor by construction, and the median cumulative path is exactly anchor + running sum of the "new" medians:
7,672 + 514 = 8,186; + 440 = 8,626; + 422 = 9,048; + 405 = 9,453 ✓
3,699 + 247 = 3,946; + 210 = 4,156; + 200 = 4,356; + 191 = 4,547 ✓

Cumulative bounds are quantiles of the **total** increment, not sums of per-week bounds (summing bounds would over-widen). I parameterise scenarios by a sustained weekly factor *r* applied to the estimated current weekly level of 470, plus the fixed Sunday-09-20 term of 56: T(r) = 56 + 470·(r + r² + r³ + r⁴).

| r | T(r) at +4 | scenario |
|---|---|---|
| 0.75 | 1,020 | |
| **0.80** | **1,166** | **lo90**: the turn is real and steepens — North Kivu keeps falling at ~0.7, Ituri resumes WHO's 0.909, Haut-Uélé and Tshopo stay small; roughly the one-week ratio (0.822) sustained |
| 0.85 | 1,329 | |
| **0.90** | **1,511** | **lo50**: North Kivu continues to fall modestly and Ituri follows its own measured 0.905–0.922 |
| 0.9745 | ~1,800 | the five-week log-linear fit, sustained |
| **0.965** | **1,781** | **median** (provincial build gives 1,738 + Sunday; top-down gives 1,755 + Sunday) |
| 1.00 | 1,936 | |
| **1.06** | **~2,180** | **hi50**: the 470 week proves substantially a reporting dip — Ituri's laboratory throughput recovers to ~300 samples/day at its current 23% positivity, the unpaid-arrears/reporting problem resolves, and the national level reverts to ~520–540 and stays flat |
| 1.10 | 2,455 | |
| **1.18 + dump** | **~3,000** | **hi90**: Ituri's under-testing is fully corrected (306 samples/day × 23.1% ≈ 71 Ituri cases/day against the 42 now reported), North Kivu's fall turns out to be one noisy week inside WHO's measured +76%/21 d and it resumes growth in the Butembo–Katwa–Beni corridor, Tshopo's rebound and Komanda's +245% establish, Sud Ubangi's two pending post-mortems seed a new focus, and/or a 272-scale database integration lands |

**Case grid (cumulative increment from 7,672):**

| h | median | lo50 | hi50 | lo90 | hi90 |
|---|---|---|---|---|---|
| +1 | 514 | 470 | 580 | 420 | 700 |
| +2 | 954 | 845 | 1,105 | 715 | 1,360 |
| +3 | 1,376 | 1,180 | 1,640 | 950 | 2,080 |
| +4 | 1,781 | 1,480 | 2,180 | 1,150 | 3,000 |

90% cumulative-case widths: 280 → 645 → 1,130 → 1,850. 50% widths: 110 → 260 → 460 → 700. "New"-row 90% widths: 280 → 360 → 465 → 570; 50%: 110 → 150 → 190 → 230. All monotonically widening. The +1 "new" band of 420–700 over 8 days corresponds to 53–88 cases/day against a recent daily range of 58–87 and observed 8-day increments of 678 (to 09-12) and **530 (to 09-19)** — wide enough for one window of daily noise plus a partial backlog release.

Death bands compound case uncertainty with a marginal-CFR range of **~0.42–0.57** applied corner-to-corner (against an observed weekly range of 47.0–57.3% over the last seven weeks, Ituri's and North Kivu's converged seven-day marginals of 48.3% and 48.1%, North Kivu's 60.6% cumulative, and the small provinces' 39.0%; the lower corner goes modestly below anything yet observed weekly because a rapid-control scenario is also an earlier-detection scenario). 90% cumulative-death widths: 205 → 455 → 750 → 1,185; 50%: 90 → 190 → 312 → 455. "New"-row 90%: 205 → 245 → 302 → 350; 50%: 88 → 105 → 117 → 136.

Implied cumulative CFR at the band corners, pairing lo-with-lo and hi-with-hi (weekly case and death errors are strongly correlated):
+1 47.94–48.78%, +2 47.68–49.31%, +3 47.54–49.72%, +4 47.37–50.26%. The whole grid lies in **47.4% – 50.3%**, straddling the anchor's 48.21%, inside the observed weekly marginal range of 47.0–57.3%, and far below the resolved-outcome ratio of 66.7%. Mismatched corners (lo deaths with hi cases → 39.2%) are *not* intended as joint scenarios.

**Intervals are wider than last round's at every horizon** (+1 case 90% width 280 against 395 in absolute terms, but **0.545 of the median against 0.583** — narrower relatively at +1; +4 90% width 1,850 against 2,470 absolute and **1.04 of the median against 0.97** — wider relatively). The relative widening at the far horizon is earned: the national curve has just executed a large one-week move whose persistence is genuinely unknown, the two largest provinces are now moving in the *same* direction rather than offsetting (so errors no longer cancel), and Ituri's laboratory throughput has fallen 40% with an unquantifiable effect on ascertainment. The modest relative narrowing at +1 is also earned: four consecutive clean data windows with exact daily and provincial closure, a second consecutive exact WHO reconciliation, near-complete swab coverage in North Kivu, and an anchor only three days behind forecast_date.

### Uganda

Outbreak declared over 2026-07-28; last confirmed case 2026-06-21; 0 active contacts under follow-up with 821 of 831 contacts having completed 21-day follow-up; the MoH dashboard has not moved in **56 days**; `spread_summary.json` l. 4015 carries `"status": "ended"`, and WHO SR17 (data as of 09-06, the most recent WHO statement about Uganda in the repo) lists the outbreak status as **ended**, with cumulative totals unchanged at **20 confirmed cases and 2 confirmed deaths plus 1 probable case and 1 probable death** (21 cases, 3 deaths, CFR 14.3%). I forecast the **confirmed** series, so the anchor is 20 / 2; the probable pair enters only the death upper tail. Median **0** new cases and 0 new deaths at every horizon; cumulative frozen at **20 / 2**. The entire forecast lives in the upper tail as a **re-introduction hazard**.

Hazard estimate from in-repo data. `numerical_data_uganda_cases.csv` records `0,20` for every day from 2026-06-22 to 2026-07-28 and the dashboard has not moved since, giving **93 consecutive days (13.29 weeks) of zeros** from 2026-06-21 to forecast_date. Two estimators:
- Jeffreys/Gamma(0.5, 13.29) posterior on 0 events: mean 0.5/13.29 = **3.76%/week**; median ≈ 0.2275/13.29 = **1.71%/week**.
- Rate-ratio: in its first ~5 weeks Uganda imported 15 cases while DRC's cumulative reached 1,048 (≈1.4%). Since 06-21 DRC has added 7,672 − 1,048 = **6,624** cases; at 1.4% that predicts ~93 importations against **0 observed**, so the effective import ratio has collapsed by >98%.

I hold **≈3.8%/week**, down from 4.0% last round. Two changes both push it down: another week of zeros, and — decisively — **the DRC growth engine nearest the Ugandan border has turned over**. North Kivu, whose Butembo–Beni–Kasindi corridor and the Mutwanga health zone sit directly on the border, halved its weekly confirmed cases with positivity falling from 24.4% to 12.1%. Uganda's June importation came via a truck driver on the DRC–Uganda international route, precisely that channel. Offsetting this only partly: 265,594–291,557 people a day still pass the DRC points of entry and control (96.6–97.8% screened), and WHO continues to assess cross-border risk as high.

Posterior-predictive (negative-binomial, integrating the Gamma(0.5, 13.29) posterior) P(no confirmed case) = (13.29/(13.29+t))^0.5 at t = 0.714 / 1.714 / 2.714 / 3.714 weeks beyond forecast_date = **0.974 / 0.941 / 0.911 / 0.884**. So P(≥1 importation) = **2.6% / 5.9% / 8.9% / 11.6%** — all far below 25%, so the 25th *and* 75th percentiles are both 0 at every horizon. That is the calibrated answer, not a degenerate one.

The 95th percentile follows from that hazard times Uganda's own cluster experience (15 imported → 5 local, ≈0.33 secondary cases per importation, with a fat tail — the May Kampala cluster produced four health-worker cases). The strict posterior-predictive 95th percentile of *cumulative* cases is 20 / 21 / 21 / 21. I publish **21 / 22 / 22 / 23** ("new" case hi90 1 / 1 / 1 / 2): one to two units above the strict percentile, because the hazard estimate is itself uncertain (the 90th percentile of the Gamma posterior is ~10%/week, nearly three times the mean), because the dashboard has been static for 56 days so I cannot distinguish "no cases" from "no updates" from Ugandan data alone, and because a near-zero median must not collapse the upper bound to zero. Death hi90 tracks Uganda's observed confirmed CFR of 2/20 = 10.0% with room for a pre-admission community death: cumulative **2 / 2 / 3 / 3**, i.e. 3/23 = 13.0% at the +4 corner — above Uganda's 10% and just below WHO's confirmed-plus-probable 3/21 = **14.3%**. At +1 and +2 a death requires both an importation and a fatal outcome, a joint probability under 1%, so cumulative deaths hi90 stays at 2. This is a modest tightening from last round's 21/22/23/24 and 2/3/3/4, justified by the further week of zeros and by the North Kivu downturn on the border corridor. Integer granularity makes the Uganda bands non-decreasing rather than strictly widening; that is the tightest widening achievable on integers.

## 8. Scoring the prior round

`forecasts/numbers/2026-09-15.csv` horizon +1 targeted **2026-09-20** from anchor 09-12 (8 days). The repo ends at 09-19, so seven of the eight days are realised: **cases +472, deaths +224** (cumulative 7,672 / 3,699). Adding the estimated Sunday-09-20 terms of §4.2 gives an estimated realisation of **+528 cases / +256 deaths** (cumulative ≈7,728 / ≈3,731). Horizon +2 targeted 09-27 and is not yet scorable.

| target | prior median | prior 50% | prior 90% | realised (7 d) | est. full 8 d | verdict |
|---|---|---|---|---|---|---|
| DRC new cases, 09-12→09-20 | 678 | 600–760 | 505–900 | **472** | **≈528** | **outside 50%, inside 90%** (23 above lo90) |
| DRC cases cumulative 09-20 | 7,878 | 7,800–7,960 | 7,705–8,100 | **7,672** | **≈7,728** | **outside 50%, inside 90%** |
| DRC new deaths, 09-12→09-20 | 332 | 276–395 | 220–515 | **224** | **≈256** | **outside 50%, inside 90%** |
| DRC deaths cumulative 09-20 | 3,807 | 3,751–3,870 | 3,695–3,990 | **3,699** | **≈3,731** | **outside 50%, inside 90%** |
| Uganda cases / deaths cumulative | 20 / 2 | 20 / 2 | 20–21 / 2 | **20 / 2** | 20 / 2 | on median |
| Marginal CFR call (0.490 for +1) | — | — | — | 224/472 = **47.5%** | ≈0.485 | ~0.5 pp too high — very good |
| Week to 09-13 (estimated at 587) | — | — | — | **572** | — | 2.6% high |

The round **failed high by about 22%** on cases and 23% on deaths — outside the 50% band on all four DRC targets but inside the 90% band on all four, near its lower edge. The CFR call was excellent (0.485 realised against 0.490 assumed), so essentially the entire error is the case path.

The single cause is identifiable and was flagged as the largest uncertainty at the time: **I assumed North Kivu at 1.18 / 1.11 / 1.05 / 1.00, taking it from 263 to 310 in the first week; it went to ≈137.** Ituri I assumed at 0.93 (285 → 265); it came in at ≈288, i.e. 9% *above* my projection. So both provincial errors were in the same direction as last round's — I over-projected the growing province and under-projected the declining one — but this time they did not cancel, because the growing province reversed.

**Round-by-round bias record:** 07-28, 08-04, 08-11 failed **low**; 08-18 **high**; 08-25 **high**; 09-01 **low** (by ~20% at +1); 09-08 **inside the 50% band on every target** (~5% low); 09-15 **high** (~22%, inside 90%). The nine-round pattern is now clear and I state it plainly: **my largest errors come from extrapolating the most recent single week of a fast-moving province.** The remedy applied this round is symmetric damping — I did not extrapolate North Kivu's +40% week last time and should not have projected 1.18 either; this round I explicitly refuse to extrapolate its −47% week, setting it at 1.06 then ~0.96, and I raise Ituri above every one of its own estimators (0.95 against 0.905–0.922) because its measured flatness rests on 40% less testing.

## 9. Key assumptions

- INSP keeps publishing daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28-29 Jul; consolidated totals absorbed every gap, so gaps shift timing not level. The extraction pipeline has now produced four consecutive clean windows (08-31 → 09-19) with exact daily and provincial closure; I assume it stays clean.
- **7,672 / 3,699 belongs to reporting day 2026-09-19** (SitRep N°128), verified three ways: the narrative in `spread_summary.json`, exact daily closure against the CSV's 09-18 row (7,614 + 58; 3,676 + 23), and an **exact** provincial reconciliation in both cases and deaths. The CSV itself stops at 09-18 because the pipeline last ran on 09-20; the 09-19 sitrep was screened on 09-22.
- **The reporting week ending 2026-09-20 is 6/7 observed.** The Sunday-09-20 estimate of 56 cases / 32 deaths rests on a day-of-week factor from five prior Sundays with a spread of 0.677–0.976; if Sunday 09-20 comes in at 40 or 75, the +1 median is wrong by ±19, well inside the 50% band (110 wide).
- All seven provinces continue to be counted **inside** the national total as they are at the anchor. The health-zone count moved 62 → 63 with Dungu (Haut-Uélé) on 09-18; the 167 denominator is unchanged.
- South Kivu contributes nothing (WHO SR18: "no recent transmission is evident in Sud-Kivu"; Miti-Murhesa among the 13 zones with no case in 24 Aug – 13 Sep; the province was absent from the 09-18 provincial alert table entirely).
- Positive re-samplings continue to be excluded from "new confirmed cases".
- No licensed or effective vaccine or therapeutic becomes available inside the window. The ERVEBO front-line campaign launched at Bunia on 09-19 and being prepared in North Kivu uses a vaccine WHO explicitly says should not be used programmatically for Bundibugyo virus disease; Tshopo's experimental treatment / PEP cohort of 146 is too small to move a national curve.
- The Matanda CTE (North Kivu), the CT of HGR Musienene (North Kivu), the Isiro CTE (Haut-Uélé) and the Bafwasende CTE (Tshopo) remain under construction at the anchor; I assume none adds decisive capacity inside +1 or +2. North Kivu's bed denominator rebase (from an "over-saturated 152.6%" to a 228-bed standardised capacity at ~96%) is treated as an administrative and capacity change, not as evidence about incidence.
- Uganda's border measures and point-of-entry screening remain in place; nothing in `npi_summary.json` records their lifting.
- The medevacked case in Europe stays excluded.

## 10. Where the data were too thin for a defensible forecast

- **Whether North Kivu's collapse holds, partially reverts, or was a one-week artefact.** This is now the single largest uncertainty and it drives the whole band. The evidence that the fall is real is strong (positivity 24.4% → 12.1% on higher volume; swab coverage 95–98%; response indicators improved) but it rests on **one** week, against WHO's independently measured **+76.1%** over the three weeks immediately before it, and the province's patient census kept rising through the window. I set 1.06 then ~0.96 and put the disagreement in the interval.
- **The Ituri testing contraction.** Samples analysed fell from 306/day to 183/day while positivity rose from 14.1% to 23.1%. If the true testing-adjusted Ituri rate is what the positivity implies, Ituri alone would be running ~70 cases/day rather than 42. I cannot tell how much of the volume fall is a laboratory bottleneck, how much is better-targeted sampling, and how much is a real fall in suspects — the alert and suspected-in-isolation series say suspects are *up*. This sits in `hi50`/`hi90`, not in the median, but it is the reason the median uses Ituri at 0.95 rather than WHO's 0.909.
- **Ituri's reporting completeness.** INSP itself lists "weak upward reporting of data in several health zones" and responder demotivation over unpaid arrears on 16, 18 and 19 September, attributes the 09-19 fall in contact follow-up (87.8% → 79.9%) to reporting completeness, and shows Ituri's contact denominator dropping from 20,930 to 15,682 in three days. I cannot convert any of that into a case-count adjustment.
- **The Sunday-09-20 estimate.** Five prior Sundays with factors spanning 0.677–0.976, and it carries directly into the +1 median.
- **Sud Ubangi.** One confirmed case plus **two community deaths whose samples went to INRB on 09-18** and no result in the repo. It could be a dead end or the seed of a new focus in a province bordering CAR and the Republic of the Congo; it fattens the upper tail rather than moving the median.
- **Tshopo's rebound.** Six-day cases nearly doubled (6 → 11) off a base small enough that the difference is five cases; INSP calls it a rebound; I carry it at ~13–15/week with wide uncertainty.
- **Sub-national forecasts.** I used the provincial decomposition to build the national path but publish no provincial numbers. Around-case interventions cover only 10 of Ituri's 28 health zones, North Kivu's community-engagement reporting covers 11–13 of 28 zones, Bas-Uélé and Sud Ubangi transmit fragmentary data.
- **Suspected/probable cases.** The suspected series in `DRC_numerical_data_daily.csv` is non-monotonic and definitionally unstable; `national_cumulative_suspected_deaths` has been empty since 11 July and `national_cumulative_suspected_cases` since 04 August. Not forecast.
- **Recovered cases after 09-16.** The 09-17 fallback returned `national_cumulative_recovered_cases: "7"`, an evident parse failure, and the CSV leaves 09-17 to 09-19 blank. The resolved-outcome CFR bound (66.7%) therefore uses the 09-16 values and is slightly stale.
- **Uganda's central path** carries essentially no information beyond "zero, and the outbreak is closed". The published upper bounds are a stated importation hazard, not an extrapolation. The dashboard has been static for **56 days**, so Ugandan data alone cannot distinguish "no cases" from "no updates"; WHO SR17's independent confirmation as of 06 September is the newest external check in the repo, and SR18 does not appear to restate Uganda.
- **True incidence and true CFR.** With the majority of confirmed deaths ascertained post-mortem in the community, 12 of 79 Ituri bodies unswabbed on 09-19, Ituri's laboratory volume down 40%, North Kivu's IPC facility scorecards averaging 17.6%, and around-case coverage reaching 10 of 28 Ituri zones, reported counts remain a lower bound on infections and the reported CFR (48.21% cumulative; 66.7% among resolved outcomes) is inflated by death-biased ascertainment. Only the *reported* series is forecast.
