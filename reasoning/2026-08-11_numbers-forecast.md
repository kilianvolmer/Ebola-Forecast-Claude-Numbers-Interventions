# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC; Uganda closed but retained)

**forecast_date:** 2026-08-11 (Tuesday; from the run context, no clock available)
**Output CSV:** `forecasts/numbers/2026-08-11.csv` (first run for this date — no `_v*` suffix)
**Prior companions:** `reasoning/2026-08-04_numbers-forecast.md` + `forecasts/numbers/2026-08-04.csv`, and `forecasts/numbers/2026-07-28.csv`. Used as priors and scored in §9, not copied. Schema, column names and row structure are identical to both prior rounds.

Basis: **reported laboratory-confirmed** cases and confirmed deaths (the INSP / WHO / Africa CDC headline series). Suspected and probable cases are excluded. This forecasts *reported counts* only — not true incidence, not under-ascertainment, not curve shape, not spillover.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recoveries / suspected-in-isolation / suspected-under-investigation, 2026-05-14 → last row `DRC,2026-08-08,4209,1916,828,,,595,` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance and, decisively, the extraction failures of early August: `insp_fallback` for **2026-08-07** points at SitRep **N°085** (`insp.cd/sitrep-n085-mvebdb-07-08-2026/`); `insp_gap_fallbacks` show 2026-08-05 (N°083) yielded only `under_investigation` and 2026-08-06 (N°084) yielded the garbage row `5 / 53 / 3 / 4 / 2` |
| `data/processed/uganda/numerical_data_uganda_cases.csv` + `..._numerical_values.csv` + `..._metadata.json` | Uganda series ends **2026-07-28**; dashboard `as_of` 2026-07-28, "Updated 10 days ago"; 20 confirmed cases, 2 deaths, 18 recoveries, 0 admissions, **0 contacts under follow-up**, 831 contacts listed / 821 completed 21 d, 2,482 tested, 5,465 travellers screened |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 615-624, through reporting day **2026-08-07**); Ituri (l. 1238-1247); North Kivu (l. 3912-3920); Haut-Uélé (l. 10536); Tshopo (l. 10826); Uganda (l. 2829-2837); zone records for Katwa, Beni, Musienene, Bunia, Rwampara, Mongbwalu, Nizi, Bambu, Fataki, Nia-Nia, Lita, Komanda, Aru, Pawa, Boma Mangbetu |
| `data/spread-summaries/screened_reports.json` | Newest documents in repo (screened 2026-08-11): INSP `2026-08-05`, `2026-08-06`, `2026-08-07` reports; AfricaCDC `2026-08-04` … `2026-08-07` briefs; newest AfroWHO `2026-08-02_afro_who_reports.pdf` |
| `data/context-summaries/context_summary.json` | Surveillance / data-quality record (l. 3703-3707) — every harmonisation and internal inconsistency through 6 August; Uganda risk-assessment record (l. 4796) — "high risk of reintroduction" |
| `data/pharma-summaries/pharma_summary.json` | Bed capacity and occupancy record (l. 797, l. 1380, l. 2617) through 7 August; PARTNERS / EBO-PEP trial record (l. 3501, l. 3672) |
| `data/npi-summaries/npi_summary.json` | Alerts (l. 478), contact follow-up (l. 1085), safe burials (l. 1588), laboratory positivity (l. 2071), case-management capacity (l. 2882, l. 3585), points of entry (l. 4536), decontamination (l. 5380), community feedback (l. 5700), triage (l. 7659) — all through 7 August 2026 |

Latest authoritative report in repo: **INSP SitRep N°085, reporting day 2026-08-07**. Latest Africa CDC brief: No. 82, reporting date **2026-08-07**. Latest WHO AFRO weekly: external situation report **12**, data as of **2026-08-02**.

## 2. Reporting-week convention (re-verified)

2026-01-01 is a Thursday (2024-01-01 Mon; +2 for leap 2024 → Wed 2025; +1 → Thu 2026). Day-of-year for 2026-08-02 = 31+28+31+30+31+30+31+2 = 214; (214−1) mod 7 = 213 mod 7 = 3; Thu+3 = **Sunday**. WHO AFRO data-as-of dates run 05-18, 05-24, 05-31, …, 07-26, **08-02** — a strict Sunday ladder. Confirmed, unchanged from the prior round. 2026-08-07 is therefore a **Friday** and 2026-08-11 a **Tuesday**.

Next four Sunday week-endings **on/after** forecast_date 2026-08-11: **2026-08-16 (+1), 2026-08-23 (+2), 2026-08-30 (+3), 2026-09-06 (+4)**. Note 2026-08-09 falls *before* the round date and is therefore not a horizon; the whole grid shifts one week later than the 2026-08-04 round.

`days_from_anchor`: DRC 9 / 16 / 23 / 30; Uganda 19 / 26 / 33 / 40. Horizon +0 = `anchor_date`, so cumulative = anchor + running sum of the "new" medians (verified in §7). The DRC `+1` "new" row is therefore a **9-day** increment (08-08 → 08-16), not a 7-day one; `+2`…`+4` are clean 7-day weeks. The 2026-07-28 (8-day +1) and 2026-08-04 (12-day Uganda +1) rounds used the same convention.

## 3. Anchors — and the one-day dating conflict I had to arbitrate

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-08-07** | **4,209** | **1,916** | INSP SitRep N°085 via `spread_summary.json` l. 623; Africa CDC brief No. 82; value also present in `DRC_numerical_data_daily.csv` |
| Uganda | **2026-07-28** | **20** | **2** | `numerical_data_uganda_numerical_values.csv` row 2026-07-28 (MoH dashboard as-of date); re-confirmed by Africa CDC brief No. 82 for reporting date 2026-08-07 |

**The conflict.** `DRC_numerical_data_daily.csv` carries `4209 / 1916` on the row dated **2026-08-08**. But `spread_summary.json` (read from the PDF) says "INSP's situation report **N°085 for the reporting day of 7 August 2026** records 4,209 cumulative confirmed cases and 1,916 confirmed deaths (case fatality 45.5%) … 89 new confirmed cases and 29 deaths", and Africa CDC's brief **No. 82, "for the reporting date of 7 August 2026"**, reports the identical 4,209 / 1,916 / 828 recoveries. The metadata's `insp_fallback` block independently names 2026-08-07 → N°085. Two report-derived sources beat one aggregator date label, so I take the **value 4,209 / 1,916 as the 2026-08-07 reporting day**. Consequence: +1 spans 9 days rather than 8. If the CSV label is in fact right, my +1 median is ~1 day of incidence (~78 cases) too high — comfortably inside the 50% band (lo50 620 vs median 700), so the ambiguity is contained.

**Provincial reconciliation of the DRC anchor** (all from `spread_summary.json`, reporting day 2026-08-07):
Cases: Ituri 3,636 + North Kivu 470 + Haut-Uélé 91 + Tshopo 9 + South Kivu 3 = **4,209** ✓ exact.
Deaths: Ituri 1,551 + North Kivu 315 + Haut-Uélé 44 + Tshopo 5 + South Kivu 1 = **1,916** ✓ exact.
Anchor CFR: 1,916 / 4,209 = **45.52%** — matches the 45.5% printed by both INSP and Africa CDC ✓.

**Source reconciliation.** WHO SR12 (data as of 2026-08-02) gives 3,802 / 1,707 and "an additional 540 confirmed cases and 270 confirmed deaths … since report 11" — identical to INSP's 2 August line in the CSV and to my weekly arithmetic. Africa CDC briefs No. 79-82 reproduce INSP exactly for 4-7 August. Two small discrepancies arbitrated in favour of INSP's own tables: Africa CDC gives 1,851 deaths on 5 August where INSP's key indicators and health-zone table give **1,850** (`context_summary.json` l. 3707 records the internal split 1,851 provincial table vs 1,850 elsewhere); and INSP's 6 August report "announces 15 new confirmed deaths on its cover and 42 in its key messages" while its cumulative advances 1,850 → 1,887 (**+37**) — I use the cumulative difference throughout.

**Scope.** DRC is the only country with active transmission (WHO SR12: "still in an expansion phase"). Uganda's MoH declared its outbreak over on 2026-07-28; `spread_summary.json` records Uganda `"status": "ended"`, last confirmed case 2026-06-21, and Africa CDC brief No. 82 "states that Uganda's figures (20 confirmed cases and 2 deaths) are retained" as historical totals. I nevertheless keep Uganda in the CSV with a **median of zero and cumulative frozen at 20 / 2**, for continuity with the prior two rounds and because the honest quantity there is now a **re-introduction hazard** — which WHO SR12 explicitly rates high (§8). The medevacked aid worker in Europe (12 July) stays excluded as a recovered medevac-only case with no local transmission.

## 4. Reporting artefacts identified and how they were handled

1. **The pipeline broke on 5-6 August; the reports did not.** `DRC_numerical_data_daily.csv` has a blank row for 2026-08-05 and a **corrupt** row for 2026-08-06 (`5, 53, 3, 4, 2` — not cumulative, not daily-new, internally impossible: 5 cases with 53 deaths). The metadata confirms both are failed `insp_gap_fallbacks`. I therefore rebuilt 5-7 August from `spread_summary.json`, which reads the PDFs: **08-05 4,053 / 1,850** (N°083), **08-06 4,120 / 1,887** (N°084), **08-07 4,209 / 1,916** (N°085). Each is corroborated by an Africa CDC brief (No. 80, 81, 82). *Anyone using the CSV rows alone would compute a 4-day gap and mis-estimate the week.*
2. **No large retrospective dump this period.** WHO SR12 attributes "the markedly lower proportional increases of the week (16.6% in cumulative confirmed cases and 18.8% in confirmed deaths) to **the absence of the large retrospective data reconciliation** that had inflated the previous week's rise". The 2026-07-22 database integration (+369 cases / +236 deaths in one day against 97 / 62 notified) and WHO's quantification of 272 cases + 174 deaths of the week to 26 July as batch reporting remain the reference dumps; both weeks since have been clean. Small corrections continue: on 4 August the national death cumulative advanced by only 50 against 52 reported deaths "because the North Kivu provincial total published the previous day exceeded the sum of its health zones by two units" — a *downward* correction, the first of the outbreak.
3. **Positive re-samplings are still excluded from "new confirmed cases".** Ituri returned 6 re-samples on 3 August and 6 on 4 August (91 positives for 85 new confirmations). The daily figures I use are new confirmations, not positives; using positives would inflate the trend by ~7-25%.
4. **Right-truncation.** Three days (8-10 August) are unobserved at the round date, and 2026-08-08/09 complete the week ending 08-09. I estimate those two days rather than assume them away (§5).
5. **Weekend dip is real and stable.** Recent Saturdays 07-18 77, 07-25 125, 08-01 74; recent Sundays 07-19 79, 07-26 62, 08-02 58. The observed window 08-03…08-07 is Monday-Friday, i.e. the *high* five days, so a naïve ×7/5 scaling would overstate the week by ~4%.
6. **Missing reporting days 2026-07-28 and 2026-07-29** (imputed at ~86/day from the 3-day cumulative difference) still affect only the July arithmetic, not the anchor.
7. **Persistent internal inconsistencies**, all documented in `context_summary.json` l. 3707 and none large enough to move a weekly total: divergent community-death shares on 3 August (30/44 vs 28/44), North Kivu deaths 288 vs 290 in the same report, a 5 August mapping section denying geographic extension while its own highlights report two new health zones, and Africa CDC on 6 August carrying contact and health-worker denominators forward for want of an update.

## 5. DRC — case dynamics (arithmetic)

Cumulative confirmed cases at Sunday week-endings (2026-06-28 from WHO, the only source for that day):

| week ending | cum. cases | weekly new (raw) | de-dumped | ratio vs prev. |
|---|---|---|---|---|
| 06-21 | 1,048 | 240 | 240 | — |
| 06-28 | 1,307 (WHO) | 259 | 259 | 1.079 |
| 07-05 | 1,624 | 317 | 317 | 1.224 |
| 07-12 | 1,963 | 339 | 339 | 1.069 |
| 07-19 | 2,423 | 460 | 460 | 1.357 |
| 07-26 | 3,262 | 839 | **567** (= 839 − 272) | 1.233 |
| 08-02 | 3,802 | **540** | 540 | **0.952** |
| 08-09 | *~4,348 est.* | *~546* | *~546* | *~1.011* |

Observed daily new confirmations since the anchor week began (cumulative differences, INSP reporting days): 08-03 **+72**, 08-04 **+99**, 08-05 **+80**, 08-06 **+67**, 08-07 **+89**. Sum 08-03…08-07 = **407** over five days = **81.4/day**. Cross-check: 4,209 − 3,802 = 407 ✓.

Completing the week ending 08-09 with the day-of-week pattern of §4.5 (Sat ≈ 77, Sun ≈ 62 as medians of the last three of each): 407 + 139 = **~546**.

Independent 7-day-window check, which avoids the imputation entirely: 4,209 (08-07) − 3,674 (07-31) = **535**; 3,674 (07-31) − 3,075 (07-24) = **599**; 3,802 (08-02) − 3,262 (07-26) = **540**. The level has sat in **535-599** for three consecutive weeks.

**Read: a genuine plateau at ~540-560/week (~78/day), now three weeks old, but with a shifting composition.** Weekly ratios of underlying notifications: 1.357 → 1.233 → 0.952 → ~1.011. Geometric mean of the last two = (0.952 × 1.011)^(1/2) = (0.9625)^(1/2) = **0.981**, i.e. ≈ −2%/week. The prior round's call of a plateau is confirmed; its downward drift was very slightly too steep.

**Provincial decomposition — this is the decisive read** (provincial cumulatives from the four province records; de-dumping applied only to Ituri, whose 22 July jump was 2,248 → 2,595 = +347 against 73 notified, i.e. 274 retrospective):

| province | wk to 07-19 | wk to 07-26 (de-dumped) | wk to 08-02 | 08-03→08-07 (5 d) | direction |
|---|---|---|---|---|---|
| Ituri | 388 | 467 | 416 | **319** (58+85+61+42+73) | flat / drifting down |
| North Kivu | 62 | 75 | 100 | **56** (12+10+11+11+12) | eased off its peak |
| Haut-Uélé | 9 | 23 | 22 | **30** (2+4+7+13+4) | **accelerating, ~×1.9** |
| Tshopo | 1 | 0 | 2 | **2** | creeping up |
| South Kivu | 0 | 0 | 0 | **0** | closed (57 d) |
| **total** | **460** ✓ | **565** ≈ 567 ✓ | **540** ✓ | **407** ✓ | **plateau, re-composing** |

The decomposition closes to the national figure in every window (319+56+30+2+0 = 407 ✓), so it is reliable. Ituri's share of the national cumulative has fallen monotonically: 88.9% (07-26) → 87.2% (08-02) → 86.9% (08-05) → 86.5% (08-06) → **86.4% (08-07)**.

**Geographic expansion has resumed — the single biggest change since the prior round.** Affected health zones: 48 (07-26) → **51** (08-02: Kabondo and Wanie-Rukula in Tshopo, Lubero in North Kivu, per WHO SR12) → **53** (08-05: Gombari in Haut-Uélé and Bafwasende in Tshopo, which INSP itself calls "a geographic diffusion after several days of stability") → 53 (08-07). The 2026-08-04 round recorded expansion as "nearly stopped"; that is no longer true, and WHO SR12 describes the outbreak as "still in an **expansion phase** with continued geographic expansion along major internal and cross-border mobility corridors".

Corroborating non-case indicators, read against the prior round:
- **Ituri occupancy stopped falling and turned up**: 63.8% (30 Jul) → 58.0% (1 Aug) → 57.0% (2 Aug) → 56.5% (3 Aug) → 56.2% (4 Aug) → **59% (6 Aug: 488 of 833 beds)** → **69.2% (7 Aug: 595 of 860)**. Capacity itself grew 833 → 840 → 860 beds, with extensions *requested* at Bambu, Nizi and Logo "in the face of saturation" and three-to-four Ituri CTEs above 100% for confirmed cases on any given day (Nizi 272% on 3 Aug, 233% on 4 Aug; ISTM 140-147%; Rwampara).
- **Test positivity remains high, so testing is not saturating demand**: Ituri 70/297 = 23.6% (5 Aug), 42/202 = **20.8%** (6 Aug); national 89/326 = **27.3%** (7 Aug). Rising national positivity alongside a flat case count is *not* a signal of control.
- **Recoveries steady**: 727 (2 Aug) → 749 → 776 → 793 → 810 → **828** (7 Aug) = +101 in 5 days ≈ 141/week, matching the 144/week of the prior week.
- **Patients in isolation fell** (707 on 2 Aug → 674 on 4 Aug → 595 on 7 Aug), but the pharma record shows the 7 August "595" is the *Ituri* CT/CTE figure (595 of 860 beds), while nationally 721 patients were in isolation on 6 August. I therefore do **not** treat the fall to 595 as evidence of falling prevalence; the series is not like-for-like.
- **Response quality is deteriorating in the growing provinces**: contact follow-up 83.4% nationally on 7 August but **50.1% in Haut-Uélé** and 77.1% in North Kivu; points of entry activated 100/144 nationally but **9/38 in Haut-Uélé (23.7%)** and 4-6/19 in Tshopo; Haut-Uélé still has **no standard treatment centre in any of its six affected health zones** (N°085); Ituri decontaminated only 20 of 66 case households on 7 August; safe-burial reporting completeness in Ituri was 10 of 29 health zones (34%); and INSP reports "demotivation of response actors caused by non-payment for more than two months in North Kivu" (7 Aug). Community denial is explicit in the new provinces ("the disease does not exist", "you are fabricating cases" in Tshopo; denial and opposition to safe burial at Isiro, Haut-Uélé).

**Chosen central path: plateau with a mild downward drift, built province by province** (weeks ending 08-16, 08-23, 08-30, 09-06):

- **Ituri**: 467 → 416 → ~415 observed-equivalent. Project **405, 395, 385, 375** (≈ −2.5%/week). Three weeks at or below 467, a falling national share, and 84% of the province still concentrated in Bunia (967 cases), Rwampara (708), Mongbwalu (561), Nizi (437), Lita and Nyankunde, which WHO SR12 calls the principal transmission corridor at "nearly 55% of all newly reported confirmed cases". A steeper decline is not supported: 08-04 (85) and 08-07 (73) were high days and occupancy has turned back up.
- **North Kivu**: 62 → 75 → 100 → ~78 (56 in 5 days). Project **88, 90, 92, 92**, essentially flat. The prior round's 115/124/131/136 was too high and is corrected. NK cannot grow much in *detected* cases: 141 beds against 196-205 patients (139-145% occupancy), only 38.1% of its health facilities with a unidirectional triage circuit, and a provincial CFR of **67.0-67.9%** that is itself the signature of detection at or after death.
- **Haut-Uélé**: 9 → 23 → 22 → ~40 (30 in 5 days, including a 13-case day on 6 August). This is the fastest-growing focus, now 6 of 13 zones with the new Gombari, no standard CTE anywhere, 50.1% contact follow-up and 23.7% of points of entry activated. Damped growth: **45, 50, 54, 56** (factors ~1.13, 1.11, 1.08, 1.04). I damp rather than extrapolate the near-doubling because the 13-on-6-Aug / 4-on-7-Aug pattern looks partly like a batch, and because part of the level is new ascertainment (testing there began 21 July).
- **Tshopo**: 2 → ~3, now 6 of 23 zones (Makiso-Kisangani, Lubunga, Mangobo, Kabondo, Wanie-Rukula, Bafwasende). Project **4, 5, 6, 7**. Kisangani's size keeps the upside in the tail, not the median.
- **South Kivu**: **0** throughout (Miti-Murhesa >57 days without a case).
- **Retrospective-harmonisation allowance (case side): +20, +20, +25, +25.** Small, because two consecutive weeks have been dump-free; the risk of another 272-scale event sits in the upper tail.

Sums: 405+88+45+4+0+20 = 562; 395+90+50+5+20 = 560; 385+92+54+6+25 = 562; 375+92+56+7+25 = 555.

**Median full-week new cases: 560, 558, 555, 550** (≈ 80/day, against 78/day observed) — a continued plateau, with Ituri's slow decline almost exactly offset by Haut-Uélé and Tshopo.

**The +1 row is a 9-day increment**: the two unobserved days completing the week ending 08-09 (~139, §4.5) plus the week ending 08-16 (560) = 699 → **700**. Cross-check: 9 days × 78/day = 702 ✓.

Cumulative: 4,209 → **4,909 / 5,467 / 6,022 / 6,572**.

**Why not a turning point as the median.** Three flat weeks are a plateau, not a peak: no week has yet fallen materially below the one before (0.952 then 1.011), geographic expansion *resumed* (48 → 53 zones in twelve days), national test positivity rose to 27.3%, Ituri bed occupancy turned back up on expanding capacity, and there is **no licensed Bundibugyo vaccine** — `pharma_summary.json` records only the PARTNERS therapeutic trial (MBP134 + remdesivir), with **60 participants** as of 5 August (40 at CTE CME, 20 at CTE Elikya), and EBO-PEP (obeldesivir PEP). Sixty participants against ~550 cases/week cannot bend the curve inside the window. There is no ring-vaccination brake of the kind that bent DRC's Zaire-virus curves.

**Why not renewed growth as the median.** Ituri, at 86% of the burden, has been flat-to-down for three weeks; North Kivu came off its peak and is capacity-capped; the two growing provinces are small in absolute terms (Haut-Uélé 91 cases cumulative, Tshopo 9). Their growth is visible but cannot lift the national total quickly.

## 6. DRC — CFR / deaths (arithmetic)

Cumulative reported CFR: 39.9% (19 Jul) → 44.1% (26 Jul) → 44.9% (2 Aug) → 45.7% (5 Aug) → 45.8% (6 Aug) → **45.5% (7 Aug)**. The climb has decelerated to roughly **+0.6 pp/week** (from +4.2 pp in the week to 26 July).

Marginal (weekly) reported deaths ÷ weekly reported cases — raw, i.e. including retrospective additions, which is the correct operator for projecting *reported* cumulative deaths:

- to 07-12: 198/339 = 58.4%; to 07-19: 248/460 = 53.9%
- to 07-26: 470/839 = **56.0%** (de-dumped (470−174)/567 = 52.2%)
- to 08-02: 270/540 = **50.0%**
- 08-03→08-07: (1,916 − 1,707)/(4,209 − 3,802) = 209/407 = **51.4%**
- pooled last two full weeks + partial: (270+209)/(540+407) = 479/947 = **50.6%**
- pooled last three weeks raw: (470+270+209)/(839+540+407) = 949/1,786 = **53.1%**

Daily death increments over the observed window: 08-03 +44, 08-04 +50, 08-05 +49, 08-06 +37, 08-07 +29 = 209 (41.8/day).

**The marginal CFR has stopped falling.** The prior round assumed 0.49 → 0.46; realised is 51.4%. I correct that and hold it roughly flat, because the case mix is moving *toward* high-CFR settings:
- North Kivu CFR **67.0-67.9%** and rising, with late detection an explicit standing concern;
- Haut-Uélé CFR **48.4-50.6%** with no standard CTE in any affected zone, and its weekly share doubling;
- Ituri community deaths still 66.7% (3 Aug) and 74.5% (4 Aug) of daily confirmed deaths;
- offsetting only mildly: recoveries at ~141/week, PARTNERS scaling from 22 to 60 participants, Ituri bed capacity 860.

I take **0.51, 0.50, 0.50, 0.49**.
700 × 0.51 = 357; 558 × 0.50 = 279; 555 × 0.50 = 278; 550 × 0.49 = 270.

**Median new deaths: 360, 280, 275, 270.** Cumulative: 1,916 → **2,276 / 2,556 / 2,831 / 3,101**.

Implied cumulative reported CFR: 2276/4909 = 46.4%; 2556/5467 = 46.8%; 2831/6022 = 47.0%; 3101/6572 = **47.2%** — extending the observed 44.1 → 44.9 → 45.5 trajectory at a decelerating ~+0.4 pp/week. At the interval bounds paired lo-with-lo and hi-with-hi (weekly case and death errors are strongly correlated): the whole grid lies in **45.8% – 48.0%**, bounded below by the anchor 45.5% and above by the recent marginal 50-53%. Implied marginal CFRs on the median path are 51.4 / 50.2 / 49.5 / 49.1% — all inside the observed 50.0-56.0% band of the last four weeks.

## 7. Interval construction

Bands are placed on the **cumulative increment** from the anchor, so cumulative ≥ anchor by construction, and the median cumulative path is exactly anchor + running sum of the "new" medians:
4,209 + 700 = 4,909; + 558 = 5,467; + 555 = 6,022; + 550 = 6,572 ✓
1,916 + 360 = 2,276; + 280 = 2,556; + 275 = 2,831; + 270 = 3,101 ✓

Cumulative bounds are quantiles of the **total** increment, not sums of per-week bounds (summing bounds would over-widen).

Case bands, expressed as the implied sustained weekly growth from the observed ~546 (against the 0.95-1.36 range actually seen week to week):
- **lo90 at +4 = +1,400** ⇒ ~0.80/week — a fast genuine turnaround (Ituri's decline steepening while Haut-Uélé is contained) and/or a reporting interruption. Cumulative counts cannot fall, so this is the floor, not a decline in the total.
- **lo50 at +4 = +1,950** ⇒ ~0.92/week.
- **median +2,363** ⇒ ~0.98/week.
- **hi50 at +4 = +2,800** ⇒ ~1.08/week.
- **hi90 at +4 = +4,000** ⇒ ~1.20/week sustained (≈3,655) **plus ~350 of harmonisation dumps** — i.e. Haut-Uélé/Tshopo turning into a genuine second front along the Nia-Nia axis into Kisangani, and/or another 272-scale database integration. The upper tail is deliberately right-skewed: every large artefact of this outbreak bar one two-unit correction has pushed counts *up*.

90% cumulative-case widths: 450 → 910 → 1,550 → 2,600. 50% widths: 170 → 320 → 520 → 850. "New"-row 90% widths: 450 → 550 → 650 → 750; 50%: 170 → 190 → 225 → 260. All monotonically widening.

Death bands compound case uncertainty with a marginal-CFR range of ~0.42-0.62 (observed weekly raw range 31-58%) and allow an extra death-only harmonisation stream, which is why the death hi90 is proportionally wider: the +1 new-death hi90 of 540 is above the largest weekly reported death increment yet observed (470 in the week to 26 July, of which 174 was retrospective) because +1 spans nine days. 90% cumulative-death widths: 305 → 510 → 820 → 1,190; 50%: 105 → 170 → 280 → 415.

Intervals are wider than the prior round's at matching horizon numbers, despite three weeks of a stable level, because (a) the composition is changing — a flat total is now the sum of a declining epicentre and two growing peripheries, which is less stable than a uniformly flat epidemic; (b) geographic expansion resumed; (c) the data pipeline demonstrably failed on two of the last five days, so a reporting-gap scenario is live.

**Uganda.** Outbreak declared over 2026-07-28; last confirmed case 2026-06-21; 0 contacts under follow-up, 821 of 831 contacts having completed 21-day follow-up; the MoH dashboard has not moved in 10 days; Africa CDC brief No. 82 (7 August) still carries 20 / 2. Median 0 new cases and 0 new deaths at every horizon; cumulative frozen at **20 / 2**. The entire forecast lives in the upper tail as a **re-introduction hazard**.

Hazard estimate from in-repo data. Weekly new confirmed cases by Sunday week-ending in `numerical_data_uganda_cases.csv`: 1, 3, 5, 10, 0, 1, 0, 0, 0, 0, 0 — and, extending with the Africa CDC confirmations of 20/2 through 7 August, **zero for 47 consecutive days (≈6.7 weeks)** under the current regime. Two estimators:
- Jeffreys posterior on 0 events in 6.7 weeks: mean 0.5/6.7 = **7.5%/week**, median ≈ 5%/week.
- Rate-ratio test: in the first ~5 weeks Uganda imported 15 cases while DRC's cumulative reached 1,048 (~1.4%). Over the last 6.7 weeks DRC added ~3,160 cases; at 1.4% that would predict ~45 importations against **0 observed**. The border regime (measures from 27 May, 32 points of entry, mobile labs at Bwera and Arua) plus the outbreak's westward drift toward Haut-Uélé/Tshopo have cut the ratio by well over 95%.

I take **≈5%/week**, so P(no confirmed case by +k) ≈ 0.87 / 0.83 / 0.79 / 0.75 across horizons at ~2.7, 3.7, 4.7 and 5.7 weeks from the anchor — all at or above 0.75, so the 25th *and* 75th percentiles are both 0 at every horizon. At +4 that is a knife-edge (0.747 vs the 0.750 threshold); I resolve it to 0 because the hazard estimate is itself uncertain and the Jeffreys prior biases it upward. That is the calibrated answer, not a degenerate one.

The 95th percentile is set from P(≥1 importation) crossing 13-25% across the window, times Uganda's own cluster experience (15 imported → 5 local, ≈0.33 secondary cases per importation, but with a fat tail — the May Kampala cluster produced four health-worker cases). Cumulative case hi90 = **22 / 23 / 24 / 25**; "new" case hi90 = 2 / 2 / 3 / 3. Death hi90 tracks Uganda's observed CFR of 2/20 = 10.0% with room for a pre-admission community death: cumulative **3 / 3 / 4 / 4**, i.e. 4/25 = 16.0% at the corner — above Uganda's 10% but near WHO's confirmed-plus-probable 3/21 = 14.3%, so defensible at a 95th percentile. Integer granularity makes the Uganda bands non-decreasing rather than strictly widening; that is the tightest widening achievable on integers.

Uganda's hi90 is again **lower** than the prior round's at the same horizon count (25 vs 26 cases at +4) *despite* horizons being seven days longer, because another full week of zeros has accrued with all chains closed. It stays firmly positive because WHO SR12 states that "Uganda nevertheless remains at **high risk of reintroduction** because of the ongoing outbreak in the neighbouring Democratic Republic of the Congo", the border-adjacent Ituri zones Mahagi, Aru, Ariwara and Tchomia remain affected (**Aru reported a new case on 5 August**, its sixth, all six fatal), and DRC's weekly incidence is roughly double what it was when Uganda last imported a case.

## 8. Scoring the prior round

`forecasts/numbers/2026-08-04.csv` horizon +1 targeted 2026-08-09, which is not yet fully observed; +2 targeted 2026-08-16, this round's +1. Best available check is the reconstructed week ending 08-09:

| target | prior median | prior lo50 | prior hi50 | prior 90% | **realised / est.** | verdict |
|---|---|---|---|---|---|---|
| DRC new cases, wk to 08-09 | 555 | 490 | 625 | 380-830 | **~546** (407 obs + ~139) | on median, well inside 50% |
| DRC new deaths, wk to 08-09 | 270 | 232 | 315 | 170-470 | **~289** (209 obs + ~80) | inside 50%, slightly low |
| DRC cases cumulative 08-09 | 4,357 | 4,292 | 4,427 | 4,182-4,632 | **~4,348** | on median |
| DRC deaths cumulative 08-09 | 1,977 | 1,939 | 2,022 | 1,877-2,177 | **~1,996** | inside 50% |
| Uganda cases / deaths cumulative | 20 / 2 | 20 / 2 | 20 / 2 | 20-22 / 2-3 | **20 / 2** | on median |

The prior round's abandonment of the "still-growing" path in favour of a plateau was correct and is retained. Two corrections carry into this round: its **weekly downward drift (−4%/week on Ituri) was slightly too steep**, and its **declining marginal CFR (0.49 → 0.46) was wrong** — the realised marginal CFR was 51.4%, so I hold it at ~0.50. The 2026-07-28 round, by contrast, assumed 1.16/week growth and failed low on its 50% interval for both DRC metrics; that error is not repeated.

## 9. Key assumptions

- INSP keeps publishing daily and the confirmed-case definition is unchanged. It has now missed 12 and 26 Jun, 2 and 16 Jul, and 28-29 Jul; consolidated totals absorbed every gap, so gaps shift timing not level. Separately, the **repo's extraction pipeline** failed on 5-6 August; I assume the reports themselves remain available and that the series is reconciled retrospectively.
- The 4,209 / 1,916 figure belongs to reporting day **2026-08-07** (§3). If it belongs to 08-08, every median is ~1 day of incidence high — inside the 50% band.
- Haut-Uélé and Tshopo continue to be counted **inside** the national total as they are at the anchor (verified by the exact provincial reconciliation in §3).
- South Kivu contributes nothing (Miti-Murhesa >57 days without a case).
- Positive re-samplings continue to be excluded from "new confirmed cases".
- No licensed vaccine becomes available inside the window; PARTNERS (60 participants) and EBO-PEP remain small trials.
- Uganda's border measures and point-of-entry screening remain in place; nothing in `npi_summary.json` records their lifting after the end-of-outbreak declaration.
- The medevacked aid worker in Europe (12 July) stays excluded.

## 10. Where the data were too thin for a defensible forecast

- **Sub-national forecasts.** I used the provincial decomposition to build the national path but publish no provincial numbers. North Kivu's series is repeatedly re-based (288 vs 290 deaths in the same 3 August report; a −2 correction on 4 August); Haut-Uélé was revised 7 → 14 → 22 → 16 → 38 in a fortnight, only began testing on 21 July and reports no case-management table on some days; Tshopo has 9 cases and had a zone (Wanie-Rukula) outside the cumulative counts for a week pending harmonisation.
- **The 5-7 August daily values** come from `spread_summary.json` (PDF-derived) because the numerical CSV is blank or corrupt for two of those days. They are corroborated by Africa CDC briefs No. 80-82, but they are one processing step further from the source than the rest of the series.
- **The 08-08 and 08-09 daily values** are estimated from the day-of-week pattern, not read from a report. They enter only the +1 increment (~139 of 700), and the week ending 08-09 is not itself a horizon.
- **Whether the Ituri plateau is a peak.** Three flat weeks with a known weekend dip, a symptom-onset curve WHO and INSP both shade as incomplete in its most recent week, occupancy that fell for a week and then rebounded, and national test positivity rising to 27.3%. This is the single largest source of error in the median and is why the +4 90% band spans 0.80-1.20 weekly growth.
- **Suspected/probable cases.** The suspected series in `DRC_numerical_data_daily.csv` is non-monotonic and definitionally unstable; `national_cumulative_suspected_deaths` has been empty since 11 July; and `national_suspected_cases_in_isolation` is not like-for-like across early August (the 7 August "595" is an Ituri bed-occupancy figure). Not forecast.
- **Uganda's central path** carries essentially no information beyond "zero, and the outbreak is closed". The published upper bounds are a stated importation hazard, not an extrapolation, and should be read as such.
- **True incidence and true CFR.** With national test positivity at 20-27%, contact follow-up at 83.4% nationally but 50.1% in the fastest-growing province, and most confirmed deaths occurring in the community, reported counts are a lower bound on infections and the reported CFR (45.5% cumulative; 1,916/2,744 = 69.8% among resolved outcomes) is inflated by death-biased ascertainment. Only the *reported* series is forecast.
