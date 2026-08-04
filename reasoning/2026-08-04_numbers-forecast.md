# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC; Uganda now declared over)

**forecast_date:** 2026-08-04 (from run context; no clock available)
**Output CSV:** `forecasts/numbers/2026-08-04.csv` (first run for this date — no `_v*` suffix)
**Prior companion:** `reasoning/2026-07-28_numbers-forecast.md` + `forecasts/numbers/2026-07-28.csv` — used as a prior and explicitly scored below, not copied. Its central growth assumption is **rejected** by the new data.

Basis: **reported laboratory-confirmed** cases and confirmed deaths (the INSP/WHO/Africa CDC headline series). Suspected and probable cases are excluded. This forecasts *reported counts* only — not true incidence, not under-ascertainment, not curve shape, not spillover.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspected-in-isolation / suspected-under-investigation, 2026-05-14 → **2026-08-02** (last row `DRC,2026-08-02,3802,1707,727,275,,707,14466`) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance of the anchor: INSP SitRep **N°080** for reporting day 2026-08-02 (`insp.cd/sitrep-n080-mve-b_02-08-2026/`), values 3802 / 1707 / 727; also documents that the 2026-07-28 and 2026-07-29 reporting days are absent |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-28**; zero new cases on all 37 days from 2026-06-22 to 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Rows for 2026-07-21 and **2026-07-28**: 20 confirmed cases, 2 deaths, 18 recoveries, 0 admissions, 0 contacts under follow-up, 831 contacts listed / 821 completed 21 d, 2,482 tested, 5,465 travellers screened |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 560-568, through reporting day 2026-08-02); Uganda country record (l. 2629-2637); Ituri (l. 1129-1136); North Kivu (l. 3648-3655); Haut-Uélé (l. 9814-9821); Tshopo (l. 10044-10051); `report_history` ladder (l. 8-558) |
| `data/spread-summaries/screened_reports.json` | Newest documents in repo: INSP `2026-08-02_INSP_report.pdf` (screened 2026-08-04), AfricaCDC briefs to 2026-08-01, AfroWHO to `2026-07-26_afro_who_reports.pdf` |
| `data/context-summaries/context_summary.json` | Surveillance/data-quality record (l. 3473-3477) — quantifies every harmonisation event including 2026-08-02; Uganda risk-assessment record (l. 4477-4481) — end-of-outbreak declaration; "infections outside known contact lists" record (l. 16924-16928) |
| `data/pharma-summaries/pharma_summary.json` | ETC/CTE bed-capacity and occupancy record (l. 754-757) through reporting day 2026-08-02; PARTNERS / EBO-PEP trial record (l. 3358-3361) |
| `data/npi-summaries/npi_summary.json` | Uganda contact tracing (l. 4405-4408); Uganda point-of-entry screening (l. 6439-6442); Uganda IPC (l. 6497-6500) |

Latest authoritative report in repo: **INSP SitRep N°080, reporting day 2026-08-02** (published 2026-08-03). Latest Africa CDC brief: reporting day 2026-08-01 (No. 76). Latest WHO AFRO weekly: data as of **2026-07-26** (external situation report 11).

## 2. Reporting-week convention (re-verified)

WHO AFRO data-as-of dates in `report_history`: 2026-05-18, then 05-24, 05-31, 06-07, 06-14, 06-21, 06-28, 07-05, 07-12, 07-19, **07-26** — strict 7-day cadence after the first report. 2026-01-01 is a Thursday (2024-01-01 Mon; +2 for leap 2024 → Wed 2025; +1 → Thu 2026). Day-of-year for 2026-08-02 = 31+28+31+30+31+30+31+2 = 214; (214−1) mod 7 = 3; Thu+3 = **Sunday**. So 2026-08-02 is a Sunday and the whole WHO ladder is Sunday week-endings. Confirmed.

The DRC anchor therefore falls **exactly on** a Sunday week-ending, and `forecast_date` 2026-08-04 is a Tuesday.

Next four Sunday week-endings on/after 2026-08-04: **2026-08-09 (+1), 2026-08-16 (+2), 2026-08-23 (+3), 2026-08-30 (+4)**.
`days_from_anchor`: DRC 7 / 14 / 21 / 28 (clean weeks); Uganda 12 / 19 / 26 / 33.
Horizon +0 = `anchor_date`, so cumulative = anchor + running sum of the weekly-new medians (verified in §7).

## 3. Anchors

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source and cross-check |
|---|---|---|---|---|
| DRC | **2026-08-02** | **3,802** | **1,707** | `DRC_numerical_data_daily.csv` last row = INSP SitRep N°080; `spread_summary.json` DRC record states "3,802 confirmed cases and 1,707 confirmed deaths (case fatality 44.9%)". Check: 1707/3802 = 44.90% ✓ |
| Uganda | **2026-07-28** | **20** | **2** | `numerical_data_uganda_numerical_values.csv` row 2026-07-28; `numerical_data_uganda_cases.csv` cumulative 20 on 2026-07-28; Africa CDC briefs No. 71/74/75/76 all repeat 20 / 2 / 18 recoveries |

**Provincial reconciliation of the DRC anchor** (all from `spread_summary.json` province records, reporting day 2026-08-02):
Ituri 3,317 + North Kivu 414 + Haut-Uélé 61 + Tshopo 7 + South Kivu 3 = **3,802** ✓ exact.
Deaths: Ituri 1,382 + North Kivu 285 + Haut-Uélé 34 + Tshopo 5 + South Kivu 1 = **1,707** ✓ exact.

**Source reconciliation.** No conflicts to arbitrate on the numbers. WHO's weekly report with data as of 2026-07-26 gives 2,423+839 = 3,262 cases and 967+470 = 1,437 deaths, identical to INSP's 26 July line in the CSV. Africa CDC briefs No. 74/75/76 reproduce INSP exactly for 30 and 31 July and 1 August (3,605/1,587; 3,674/1,621; 3,748/1,657). Where INSP's own narrative and tables disagree I take the tables (e.g. 30 July: narrative 77 new vs indicator box and provincial tables 73 — the context record l. 3477 flags this).

**Uganda's status changed since the prior round.** Africa CDC executive brief **No. 71** (reporting date 2026-07-27, published 2026-07-28) reports that **Uganda's Ministry of Health declared the outbreak over on 2026-07-28**; briefs No. 74-76 repeat it and state Uganda's figures are now "retained only as historical cumulative totals". `spread_summary.json` records Uganda `"status": "ended"`, last confirmed case 2026-06-21. This supersedes the prior round's "silent, 42-day countdown to 27 Aug" framing.
There is a genuine internal tension the repo does not resolve: WHO (data as of 2026-07-26) put Uganda on **Day 10 of 42** of the countdown that began 2026-07-16, and Africa CDC's own briefs repeat the 16 July countdown start — yet the declaration came on day 12. I resolve this in favour of the **national MoH declaration relayed by the later source** (a Ministry of Health is authoritative for its own end-of-outbreak declaration), but treat the arithmetic inconsistency as a reason to keep a non-trivial re-introduction tail rather than dropping Uganda.

**Scope decision.** Strictly, "active/ongoing transmission" no longer holds for Uganda: the chain is closed, not contained-but-not-closed. I nevertheless keep Uganda in the CSV, with a **median of zero and cumulative frozen at its historical 20 / 2**, because (a) the task frames the deliverable as DRC + cross-border Uganda and downstream consumers need continuity with the 2026-07-28 round, and (b) the honest quantity to report for Uganda is now a **re-introduction hazard**, which is non-zero and which the DRC forecast is directly relevant to. The Uganda rows must be read as *"outbreak declared over; any case in the window is a new importation"*, not as a continuing epidemic. France (medevacked aid worker, 12 July) stays excluded as a recovered medevac-only case with no local transmission.

## 4. Reporting artefacts identified and how they were handled

1. **2026-07-22 database-integration dump (the big one).** INSP integrated the harmonised Ituri and North Kivu provincial databases: cumulative cases 2,536 → 2,905 (+369) and deaths 1,033 → 1,269 (+236) in one day against only **97 cases and 62 deaths notified** in 24 h. WHO quantifies the same effect over its week: of the 839 cases and 470 deaths added between 19 and 26 July, **272 cases and 174 deaths came from retrospective data reconciliation** and "do not necessarily represent new infections or deaths that occurred during the reporting period". I subtract 272 / 174 when measuring the underlying notification rate for the week ending 2026-07-26.
2. **Missing reporting days 2026-07-28 and 2026-07-29.** No INSP sitrep in the repo for either. The 30 July cumulative absorbs them: 3,360 (27 Jul) → 3,605 (30 Jul) = +245, of which 73 were notified on 30 July, leaving **172 over 28-29 July ≈ 86/day**. Gaps shift timing, not level.
3. **Continuing smaller harmonisations, in both directions.** From `context_summary.json` l. 3477: 27 July North Kivu deaths harmonised **+11**; 30 July seven Haut-Uélé deaths integrated; 2 August North Kivu retrospectively reclassified (**+6 cases, +14 deaths**, mostly Katwa, so its death count advanced 23 while only 14 deaths occurred in 24 h — nine were retrospective) and Haut-Uélé deaths raised 30 → 34 (**+4 retrospective**). Case-side dumps are now small; death-side dumps remain frequent.
4. **Positive re-samplings are not new cases.** Ituri returned 10 positive re-samples on 30 July, 11 on 31 July and 18 on 1 August; INSP counts them separately from new confirmations (1 August: 67 positive results vs 49 new confirmed cases). The daily "new confirmed" figures I use already exclude them — important, because using positive-test counts would inflate the trend by ~25%.
5. **Right-truncation.** Two days (3-4 August) are unobserved. The anchor itself (2 August) is a full published sitrep, not a partial week.
6. **Mild Sunday dip.** Sunday notifications are at or near the weekly low (12 Jul 31, 19 Jul 79, 26 Jul 62, 2 Aug 58). Weekly totals are unaffected, but I discount the "58 on 2 August" as evidence of a steep intra-week decline.
7. **New health-zone counting is internally inconsistent** (49 vs 50 vs 51 of 140 across 31 Jul-2 Aug; Wanie-Rukula in Tshopo pending harmonisation). Not used quantitatively.

## 5. DRC — case dynamics (arithmetic)

Cumulative confirmed cases at Sunday week-endings, from `DRC_numerical_data_daily.csv` (2026-06-28 from WHO, the only source reporting that day):

| week ending | cum. cases | weekly new (raw) | de-dumped | ratio vs prev. |
|---|---|---|---|---|
| 05-24 | 105 | — | — | — |
| 05-31 | 321 | 216 | 216 | — |
| 06-07 | 550 | 229 | 229 | 1.060 |
| 06-14 | 808 | 258 | 258 | 1.127 |
| 06-21 | 1,048 | 240 | 240 | 0.930 |
| 06-28 | 1,307 (WHO) | 259 | 259 | 1.079 |
| 07-05 | 1,624 | 317 | 317 | 1.224 |
| 07-12 | 1,963 | 339 | 339 | 1.069 |
| 07-19 | 2,423 | 460 | 460 | 1.357 |
| 07-26 | 3,262 | 839 | **567** (= 839 − 272) | 1.233 |
| 08-02 | **3,802** | **540** | **540** | **0.952** |

**The growth has stopped.** Weekly ratios of underlying notifications: 1.069 → 1.357 → 1.233 → **0.952**. Geometric mean of the last three = (1.357 × 1.233 × 0.952)^(1/3) = 1.5929^(1/3) = **1.168**; of the last two = (1.233 × 0.952)^(1/2) = **1.083**; last one alone = **0.952**. Daily equivalent: 65.7/day (wk to 19 Jul) → 81.0 → **77.1**.

Daily new confirmations over the anchor week (INSP narrative in the DRC record; 28-29 July imputed as in §4.2): 26 Jul 62, 27 Jul 98, 28 Jul ~86, 29 Jul ~86, 30 Jul 73, 31 Jul 69, 1 Aug 74, 2 Aug 58. Sum 27 Jul-2 Aug = 98+86+86+73+69+74+58 = **544** ≈ the 540 cumulative difference (4-unit residue = the 30 July narrative/table discrepancy).

**Provincial decomposition of weekly new — this is the decisive read.** (Provincial cumulatives from the four province records; de-dumping applied only to Ituri, whose 22 July jump was 2,248 → 2,595 = +347 against 73 notified, i.e. 274 retrospective.)

| province | wk to 07-19 | wk to 07-26 (de-dumped) | wk to 08-02 | direction |
|---|---|---|---|---|
| Ituri | 388 | 467 | **416** | peaked, −11% |
| North Kivu | 62 | 75 | **100** | **accelerating, +33%** |
| Haut-Uélé | 9 | 23 | **22** | flat |
| Tshopo | 1 | 0 | **2** | negligible |
| South Kivu | 0 | 0 | **0** | closed (52 d) |
| **total** | **460** ✓ | **565** ≈ 567 ✓ | **540** ✓ | **plateau** |

The decomposition closes to the national figure in all three weeks, so it is reliable. The national plateau is *not* a uniform slowdown: Ituri (87% of the burden) has turned over and North Kivu is growing 30%/week off a small base.

Corroborating non-case indicators:
- **Ituri ETC occupancy collapsing** while beds expand (`pharma_summary.json` l. 757): Ituri 75-81% (20-25 Jul) → 66.4% (26 Jul) → 63.8% (30 Jul) → 58.0% (1 Aug) → **57.0% (2 Aug)**; national bed capacity 941 (25 Jul) → 1,049 (30 Jul) → 1,050 (1 Aug).
- **Patients in isolation flat**, not rising (`national_suspected_cases_in_isolation`): 773, 723, 733, 748, 760, 690, **707** over 25 Jul-2 Aug. Flat prevalence is consistent with flat incidence.
- **Recoveries accelerating**: 469 (19 Jul) → 583 (26 Jul) → **727 (2 Aug)**, i.e. +114 then +144/week.
- **Geographic expansion nearly stopped**: no newly affected health zone on 26, 27, 28, 30, 31 July or 1 August; one on 2 August (**Lubero, North Kivu** — its 12th zone). WHO (26 Jul) counts 42 of 48 zones with a case in the previous 21 days and six silent >3 weeks.
- Against that: **North Kivu remains saturated** (occupancy 143.3% on 30 Jul, 139.0% on 31 Jul, 128.4% on 1 Aug, **131.9% on 2 Aug** — INSP calls it "the most acute point of tension of the national system"), provincial CFR **68.8%** with 209 of 285 deaths in the community, only 2 of 11 CTEs and none of 36 transit centres built to standard, and Beni sample positivity 18/153 = 14.4% on 1 August. Butembo/Beni/Katwa are dense urban commercial centres.

**Chosen central path: plateau with a mild downward drift, built province by province.**

- Ituri: 416 → **400, 385, 370, 355** (≈ −4%/week; one week of decline plus falling occupancy, but hotspots Bunia/Rwampara/Mongbwalu/Nizi/Lita/Nyankunde still carry ~84% of the province and INSP still describes "sustained transmission over weeks 26 to 31").
- North Kivu: 100 → **115, 124, 131, 136** (damped growth, factors 1.15 / 1.08 / 1.06 / 1.04 — continued growth is well supported, unchecked exponential growth is not, because the province has only ~141 beds and is already over capacity, which caps *detected* cases).
- Haut-Uélé: 22 → **20, 20, 19, 18** (flat-to-slightly-down; testing only started 21 July so part of its level is new ascertainment).
- Tshopo: **2, 2, 2, 2**. South Kivu: **0**.
- Retrospective-harmonisation allowance (case side): **+20, +20, +25, +25**. Small, because the case-side dumps since 22 July have been small (+6 on 2 Aug); the risk of another 272-scale event sits in the upper tail, not the median.

Sums: 400+115+20+2+20 = 557; 385+124+20+2+20 = 551; 370+131+19+2+25 = 547; 355+136+18+2+25 = 536.

**Median weekly-new cases: 555, 550, 545, 535.** Cumulative: 3,802 → **4,357 / 4,907 / 5,452 / 5,987**. Average 546/week against the 540 just observed — an explicit plateau, ~78/day.

**Why not a turning point (a sustained decline) as the median.** The evidence for a peak is one week old and partly offset: Ituri down 11% but North Kivu up 33% and adding a health zone; only 15-32% of cases are detected through contact follow-up (`context_summary.json` l. 16928: WHO 32.4%, INSP 15-20% cumulative and 0 of 27 in Ituri on 12 July); most confirmed deaths still occur in the community (Ituri 56-60% community deaths on 30 Jul-2 Aug; North Kivu 209/285 cumulative); and there is **no licensed Bundibugyo vaccine** — `pharma_summary.json` l. 3361 shows only the PARTNERS therapeutic trial (MBP134 + remdesivir, launched 2 July) and EBO-PEP, with a cumulative **22 participants** enrolled as of 1 August. There is no ring-vaccination brake of the kind that bent DRC's Zaire-virus curves. Imposing a decline would not be supported.

**Why not continued growth as the median.** The prior round assumed 1.16/week and was wrong in the direction that matters (§8). Ituri has peaked, Ituri occupancy is falling on expanding capacity, prevalence in isolation is flat, and expansion into new zones has almost stopped.

## 6. DRC — CFR / deaths (arithmetic)

Cumulative reported CFR: 32.1% (05 Jul) → 36.6% → 39.9% (19 Jul) → 44.1% (26 Jul) → **44.90% (2 Aug)**. The rise has sharply decelerated: +4.2 pp in the week to 26 July, **+0.8 pp** in the week to 2 August — consistent with the recovery stream (+144/week) finally competing with death-biased ascertainment.

Marginal (weekly) reported deaths ÷ weekly reported cases — raw, i.e. including retrospective additions, which is the correct operator for projecting *reported* cumulative deaths:

- to 06-14: 91/258 = 35.3%; to 06-21: 75/240 = 31.3%; to 06-28: 110/259 = 42.5%
- to 07-05: 144/317 = 45.4%; to 07-12: 198/339 = 58.4%; to 07-19: 248/460 = 53.9%
- to 07-26: 470/839 = **56.0%**; to 08-02: 270/540 = **50.0%**
- pooled last three weeks: (248+470+270)/(460+839+540) = 988/1,839 = **53.7%**

Underlying (de-dumped) marginal CFR, subtracting the retrospective death additions identified in §4 (174 in the week to 26 Jul; 11 + 7 + 9 + 4 = 31 in the week to 2 Aug): (470−174)/567 = **52.2%** and (270−31)/540 = **44.3%**. Both routes agree that the marginal CFR has come off its 56-58% peak.

Because most confirmations are of already-dead or dying patients, death reporting is close to synchronous with case reporting, so a marginal ratio is the right operator with no long lag correction. I take **0.49, 0.48, 0.47, 0.46** — anchored just under the last observation of 50.0%, drifting down slowly for the accelerating recovery stream, expanding alive-case detection (Ituri occupancy 57%, so beds are no longer the binding constraint there) and the PARTNERS/EBO-PEP therapeutics reaching a small number of patients, but with no assumption of a step change and no credit taken for North Kivu, whose 68.8% provincial CFR is still rising.

555 × 0.49 = 272; 550 × 0.48 = 264; 545 × 0.47 = 256; 535 × 0.46 = 246.

**Median weekly-new deaths: 270, 265, 255, 245.** Cumulative: 1,707 → **1,977 / 2,242 / 2,497 / 2,742**.

Implied cumulative reported CFR: 1977/4357 = 45.4%; 2242/4907 = 45.7%; 2497/5452 = 45.8%; 2742/5987 = **45.8%** — a continuing but flattening rise from 44.90%, i.e. the trajectory 44.1 → 44.9 → ~45.8 extended. At the interval bounds (paired lo-with-lo, hi-with-hi, since the errors are strongly correlated): lo50 2572/5662 = 45.4%; hi50 2947/6362 = 46.3%; lo90 2297/5112 = **44.9%** (exactly the anchor CFR — cumulative CFR cannot fall much below it in four weeks); hi90 3617/7422 = **48.7%**. The whole grid stays inside **44.9-48.7%**, bounded below by the anchor and above by the recent marginal 50-56%. Nothing outside a data-supported band.

## 7. Interval construction

Bands are placed on the **cumulative increment** from the anchor, so cumulative ≥ anchor by construction, and the median cumulative path is exactly anchor + running sum of the weekly-new medians:
3,802 + 555 = 4,357; + 550 = 4,907; + 545 = 5,452; + 535 = 5,987 ✓
1,707 + 270 = 1,977; + 265 = 2,242; + 255 = 2,497; + 245 = 2,742 ✓

Cumulative bounds are quantiles of the **total** increment, not sums of per-week bounds (weekly errors are strongly correlated; summing bounds would over-widen).

Case bands, expressed as the implied sustained weekly growth from the observed 540 (against the 0.93-1.36 range actually observed week to week):
- **lo90 at +4 = +1,310** ⇒ ~0.80/week (432+346+277+221 = 1,276) — a fast, genuine turnaround plus possible reporting interruption. Cumulative counts cannot fall, so this is the floor scenario, not a decline in the total.
- **lo50 at +4 = +1,860** ⇒ ~0.93/week (502+467+434+404 = 1,807).
- **median +2,185** ⇒ 1.00/week.
- **hi50 at +4 = +2,560** ⇒ ~1.07/week (578+618+661+707 = 2,564).
- **hi90 at +4 = +3,620** ⇒ ~1.18/week sustained (3,323) **plus ~300 of harmonisation dumps** — i.e. North Kivu turning into a second Ituri-scale focus and/or another 272-scale database integration. The upper tail is deliberately right-skewed because every large artefact so far except two small province-level corrections has pushed counts *up*.

90% cumulative-case widths: 450 → 1,000 → 1,630 → 2,310. 50% widths: 135 → 300 → 490 → 700. Weekly-new case 90% widths: 450 → 590 → 710 → 810. All monotonically widening.

Death bands compound case uncertainty with a marginal-CFR range of ~0.44-0.55 (observed weekly raw range 31-58%) and allow an extra death-only harmonisation stream, which is why the death hi90 is proportionally wider than the case hi90: the weekly-new death hi90 at +1 is 470, exactly the largest weekly reported death increment yet observed (week to 26 July, of which 174 was retrospective). 90% cumulative-death widths: 300 → 620 → 960 → 1,320. 50%: 83 → 170 → 265 → 375.

**Uganda.** Outbreak declared over 2026-07-28; last confirmed case 2026-06-21; 0 contacts under follow-up; 37 consecutive zero days in `numerical_data_uganda_cases.csv`. Median 0 new cases and 0 new deaths every week; cumulative frozen at 20 / 2. The entire forecast lives in the upper tail as a **re-introduction hazard**.

Hazard estimate from in-repo data. Weekly new confirmed cases by Sunday week-ending from the Uganda CSV: 1, 3, 5, 10, 0, 1, 0, 0, 0, 0, 0 — five of eleven weeks had ≥1 case, but **zero of the last six**, and the last six weeks are the ones under current conditions (border measures from 27 May, POE screening at 32 points of entry, mobile labs at Bwera and Arua, all contacts closed). A Laplace-style estimate on the recent regime, (0+1)/(6+2) ≈ 12.5%/week, is tempered by the closed chains and the end-of-outbreak declaration and pushed up by the DRC driver — DRC weekly incidence is now ~2× what it was when Uganda last imported a case, and the border-adjacent Ituri zones Mahagi (case 27 Jul), Tchomia (2 cases 2 Aug), Aru and Ariwara remain affected, with WHO (26 Jul) naming the Ariwara-Aru-Mahagi corridor towards West Nile and the Bunia-Nizi-Mahagi, Bunia-Tchomia (Lake Albert) and Beni-Kasindi routes as high-risk. I take **≈10%/week**, so P(no confirmed case by +k) ≈ 0.90 / 0.81 / 0.73 / 0.65 — all above 0.25, so the 25th *and* 75th percentiles are both 0 at every horizon. That is the calibrated answer, not a degenerate one.

The 95th percentile is set from P(≥1 importation) crossing 5-35% across the window plus Uganda's own cluster experience (15 imported → 5 local, i.e. ~0.33 secondary cases per importation, but with a fat tail: the May Kampala cluster produced four health-worker cases). Cumulative case hi90 = **22 / 23 / 25 / 26**; weekly-new case hi90 = 2 / 2 / 3 / 3. Death hi90 tracks Uganda's observed CFR of 2/20 = 10.0% with room for a pre-admission death like its index case: cumulative **3 / 3 / 4 / 4**, i.e. 4/26 = 15.4% at the corner — just above WHO's own confirmed-plus-probable 3/21 = 14.3%, so still in-band. Integer granularity means the Uganda bands are non-decreasing rather than strictly widening; that is the tightest widening achievable on integers.

Uganda's hi90 is **lower** than the prior round's (26 vs 34 cases at +4) because the chain is now formally closed and all contacts have completed follow-up, so a Kampala-scale onward cluster would have to be seeded from scratch.

## 8. Scoring the prior round (why the median moved down)

`forecasts/numbers/2026-07-28.csv` horizon +1 targeted 2026-08-02, which is now observed:

| target | prior median | prior lo50 | prior lo90 | **actual** | verdict |
|---|---|---|---|---|---|
| DRC cases cumulative | 3,990 | 3,870 | 3,650 | **3,802** | below lo50, inside 90% |
| DRC deaths cumulative | 1,805 | 1,715 | 1,585 | **1,707** | just below lo50, inside 90% |
| Uganda cases / deaths cumulative | 20 / 2 | 20 / 2 | 20 / 2 | **20 / 2** | on median |

The prior assumed a starting rate of 90/day and weekly growth of 1.16; realised was ~77/day and 0.952. Its 50% interval failed low on both DRC metrics. The correction here is to abandon the "still-growing" central path in favour of a plateau, and to keep the 50% band wide enough (±12% on the +1 increment) that a one-week 5% miss on the level does not fall outside it.

## 9. Key assumptions

- INSP keeps publishing daily and the confirmed-case definition is unchanged. It has now missed 12 and 26 Jun, 2 and 16 Jul, and 28-29 Jul; consolidated totals absorbed every gap, so gaps shift timing not level.
- Haut-Uélé and Tshopo continue to be counted **inside** the national total as they are at the anchor (verified by the exact provincial reconciliation in §3 — earlier in the outbreak they were counted under Nia-Nia/Ituri instead).
- South Kivu contributes nothing (Miti-Murhesa at 52-53 days without a case).
- Positive re-samplings continue to be excluded from "new confirmed cases".
- No licensed vaccine becomes available inside the window; PARTNERS/EBO-PEP remain small trials.
- Uganda's border measures and POE screening remain in place (nothing in `npi_summary.json` records their lifting; screening confirmed active as of 26 July).
- The medevacked aid worker in Europe (12 July) stays excluded.

## 10. Where the data were too thin for a defensible forecast

- **Sub-national forecasts.** I used the provincial decomposition to build the national path, but I do not publish provincial numbers. North Kivu's own series is repeatedly re-based (366 vs 364 cases and 242 vs 254 deaths in the same 30 July report; +6 cases/+14 deaths retrospectively on 2 August); Haut-Uélé was revised 7 → 14 → 22 → 16 → 38 in a fortnight and only started testing on 21 July; Tshopo has 7 cases and an affected-zone count still awaiting harmonisation (Wanie-Rukula).
- **The 28-29 July daily values** are imputed from the 3-day cumulative difference (172 over two days), not read from a report. The weekly total for the anchor week does not depend on the split.
- **Suspected/probable cases.** The suspected series in `DRC_numerical_data_daily.csv` is non-monotonic and definitionally unstable (516 on 18 May, 1,077 on 26 May, 349 on 28 May, 275 on 2 Aug); `national_cumulative_suspected_deaths` has been empty since 11 July. Not forecast.
- **Whether the Ituri peak is real.** One week of decline (467 → 416) with a known Sunday dip and a symptom-onset curve whose most recent week WHO and INSP both shade as incomplete. This is the single largest source of error in the median and is the reason the +4 90% band spans 0.80-1.18 weekly growth.
- **Uganda's central path** carries essentially no information beyond "zero, and the outbreak is closed". The published numbers there are a stated importation hazard, not an extrapolation, and should be read as such.
- **True incidence and true CFR.** With 15-32% of cases linked to listed contacts and the majority of confirmed deaths occurring in the community, reported counts are a lower bound on infections, and the reported CFR (44.9% cumulative, 1707/2434 = 70.1% among resolved outcomes) is inflated by death-biased ascertainment. Only the *reported* series is forecast.
