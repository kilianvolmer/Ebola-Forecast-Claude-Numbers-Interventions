# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-12-01 (Tuesday; from the pipeline runtime contract)
**Information cutoff:** 2026-12-01T00:00Z — only material already committed in this repository at that moment
**Output CSV:** `forecasts/numbers/2026-12-01.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This forecasts *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline — the turn I called last round did not happen, and I am reversing most of it.** Last round I cut the base level to 420/week and steepened the weekly factor to 0.9387 on the strength of two low days (43 and 39 confirmations on 11-19 and 11-20) and a positivity collapse. The nine days that followed printed **604** confirmed cases against my median of 510 (+18.4%, ≈82nd percentile of my own band): 59, 65, 69, 66, 68, 87, 78, 64, 48. The dip was an artefact. What the completed data now show is a **flat national curve with a provincial recomposition underneath it**: eight consecutive Sunday-aligned weeks in the range 442–508 (mean 470.4, log-linear residual sd 4.4%), with **Ituri declining ~6%/week** (227 → 199 → 185 over the last three weeks) and **North Kivu rising** (169 → 227 → 255) to become, for the first time, the larger contributor (255 of 480 = 53.1% of the anchor week). I therefore set the base level at **470/week** and carry a gentle **−1.3%/week** median drift, giving 464, 458, 451, 442. On deaths I also reverse last round's error in the opposite direction: I had raised the marginal CFR to 56.0% and the realised nine-day ratio was **50.8%**; the pooled windows now sit in a tight **51.4–52.9%** band, and I carry **≈52.1%**, flat. Uncertainty narrows on the level (σ_L 0.070 → 0.045) and on week-to-week noise (σ_obs 0.095 → 0.075) because the anchor week is fully published, reconciles exactly on three channels and the weekly series is unusually stable; σ_r is only slightly reduced (0.092 → 0.085) because whether North Kivu's rise continues is a genuine open question. The Ituri death-harmonisation point mass is cut again, 0.05 → **0.04**.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | The reference series. DRC daily cumulative confirmed cases and deaths through **2026-11-29** (last row `DRC,2026-11-29,12366,6082,3421,,,1194,`). **Every day 11-21 … 11-29 has a row** — a third consecutive gap-free week, and no gap since 11-03 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub feeds all four live columns with `latest_date: 2026-11-29` (cases **12,366**, deaths **6,082**, recovered 3,421, isolation 1,194); the `insp_fallback` block names **SitRep N°199** (`insp.cd/sitrep-n199-mve-bdbv-29-11-2026/`) for 2026-11-29. `github_parser_conflicts` records **no new conflict after 2026-11-06**; the 2026-10-30 entry still shows github 5,058 retained over parser 5,372 (the withdrawn Ituri harmonisation) |
| `data/spread-summaries/screened_reports.json` | Newest documents in the repo: INSP daily reports for reporting days **2026-11-21 … 2026-11-29** (screened 11-25 … 12-01). Newest WHO AFRO file is dated **2026-11-15**; newest Africa CDC sitrep **2026-11-17** — both now stale relative to the anchor |
| `data/spread-summaries/spread_summary.json` (DRC national record) | Day-by-day INSP narrative for SitReps **N°191–N°199** (each day's national new cases and deaths, the community/treatment-centre death split, the provincial split, samples analysed and positivity), plus the WHO AFRO external situation report with data as of 15 November 2026 |
| `data/npi-summaries/npi_summary.json` (national laboratory record) | **Daily national sample volume and positivity for 21–29 November** with provincial breakdowns, laboratory functionality (Ituri 15/15 vs 13/15, Haut-Uélé 3 of 13, Tshopo transport disruption, Bas-Uélé non-conformity rate), and received-versus-tested gaps in Ituri |
| `data/pharma-summaries/pharma_summary.json` (treatment- and isolation-capacity record) | Population-level care-capacity head-counts only: national bed capacity and occupancy to **7 November 2026** (890 of 1,792 beds, 49.7%), provincial occupancy spread, the share of North Kivu patients managed outside dedicated centres, and the absence of a functional centre in Bas-Uélé. Head-counts and bed counts only |
| `data/context-summaries/context_summary.json` (national points-of-entry surveillance record) | Traveller screening volumes, reporting completeness by province and the persistent failure of alert referral and post-mortem ascertainment at crossings, through **29 November 2026** |
| `forecasts/numbers/2026-11-24.csv`, `reasoning/2026-11-24_numbers-forecast.md` | My previous round, used as a prior and scored in §8. **No `prior_forecasts/` mount this session**; the prior is in-repo |

Latest authoritative report in repo: **INSP SitRep N°199, reporting day 2026-11-29**. The latest independent cross-check (WHO AFRO, data as of 15 November 2026) is two weeks older than the anchor and is used only as a check on the mid-November level, not on the anchor.

**Files I did not read this run, and the consequence.** I did not read the remaining ~40 sub-national and thematic records in `spread_summary.json`, `npi_summary.json`, `context_summary.json` or `pharma_summary.json` (the files are single-line JSON blobs of 30k–70k tokens per record). Every provincial number used below is therefore derived by hand from the national daily narrative, not taken from a provincial record. I deliberately did **not** open the pharma record whose `location` field describes a treatment-centre-based clinical programme, because such a record is likely to mix population-level context with clinical and protocol material; I use only the fact, visible in the `location` field itself, that the programme's geography extended from Ituri to Beni (North Kivu) "as reported by WHO as of 15 November 2026", and nothing else about it.

**Safety boundary.** I used only population-level surveillance aggregates — case and death counts, numbers of samples analysed and the resulting positivity percentages, counts of operational laboratories and points of entry, traveller and alert head-counts, reporting-completeness percentages, bed counts and occupancy rates. Where `npi_summary.json` and `pharma_summary.json` mix those aggregates with laboratory, sampling, diagnostic, pathogen-handling, clinical-care, dosing or study-design material, I used only the aggregate throughput, positivity, functionality and occupancy figures and ignored the rest; I did not retrieve, restate, transform, store or reconstruct any protocol-like implementation detail, and I did not use memory, analogy or background knowledge to fill any such detail in. Where safe separation was not possible — specifically the therapeutic-programme record — I left the record unread.

## 2. Frame

**Day-of-week check (by hand).** 2026-01-01 is a Thursday and 2026 is not a leap year. Cumulative days to end-October = 31+28+31+30+31+30+31+31+30+31 = **304**; to end-November = **334**.
- 2026-11-29 → day-of-year 304+29 = 333; (333−1) mod 7 = 332 mod 7; 7×47 = 329, so 332−329 = **3**; Thu+3 = **Sunday** ✓ (the anchor is a Sunday this round).
- 2026-12-01 → day 335; 334 − 329 = 5; Thu+5 = **Tuesday** ✓ (matches the contract).
- 2026-12-06 → day 340; 339 − 336 (7×48) = 3 → **Sunday** ✓. 12-13 → day 347; 346 − 343 = 3 → Sunday ✓. 12-20 → day 354; 353 − 350 = 3 → Sunday ✓. 12-27 → day 361; 360 − 357 = 3 → **Sunday** ✓.

The first four Sundays strictly after 2026-12-01 are therefore **12-06, 12-13, 12-20, 12-27**.

**Anchor.** `anchor_date` = **2026-11-29** — the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. Anchors: **12,366 confirmed cases** and **6,082 confirmed deaths**.

Verified three ways: the CSV row `DRC,2026-11-29,12366,6082,3421,,,1194,`; the metadata `github` blocks (`latest_date 2026-11-29`, `latest_value` 12366 / 6082 / 3421 / 1194) plus the `insp_fallback` pointer to SitRep N°199; and the N°199 narrative in `spread_summary.json` — *"situation report N°199 for the reporting day of 29 November 2026 records 48 new confirmed cases and 26 confirmed deaths (14 community deaths and 12 deaths in treatment centres) in three provinces — Ituri (16), Nord-Kivu (31) and Tshopo (1) — a 25% decrease on the previous day, for cumulative national totals of 12,366 confirmed cases and 6,082 confirmed deaths (case fatality 49.2%); of 419 samples analysed, 48 (11.4%) were positive."* Reported cumulative CFR 6,082/12,366 = **49.183%**, matching INSP's printed 49.2% ✓. Provincial split 16+31+1 = **48** ✓; death split 14+12 = **26** ✓.

**Horizons.** The anchor is a Sunday, so for the first time in this series there is **no bridging irregularity**: every window is exactly seven days.

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-12-06 | **7** | the 7 days 11-30 … 12-06 |
| +2 | 2026-12-13 | 14 | the 7 days 12-07 … 12-13 |
| +3 | 2026-12-20 | 21 | the 7 days 12-14 … 12-20 |
| +4 | 2026-12-27 | 28 | the 7 days 12-21 … 12-27 |

`cumulative` = the reported cumulative count on `horizon_date`. Because the +1 window is a clean week, no 9/7 or 8/7 scaling is applied anywhere this round and the extra σ I carried for bridge length in the last six rounds is removed.

**No day-of-week adjustment**, as in every previous round. The five most recent Sundays printed 65 (11-01), 70 (11-08), 56 (11-15), 65 (11-22) and 48 (11-29) against weekly means of 67.4, 65.4, 63.1, 64.9 and 68.6 — ratios 0.96, 1.07, 0.89, 1.00 and 0.70. Only the last is clearly low, and it coincides with the lowest sample volume of the week (419 against a weekly mean of 524.1), so it is a throughput effect rather than a stable weekday pattern. Weekly totals are built Sunday-to-Sunday and need no weekday weight.

## 3. Pipeline closure — a third complete week, reconciling exactly

The INSP narrative gives national new confirmed cases and deaths for **every** reporting day 11-21 → 11-29. Combined with the CSV cumulatives and the laboratory positives:

| day | SitRep | new cases (narrative, provincial split) | cum. cases (CSV) | implied daily | lab samples / positives | new deaths (community + CTE) | cum. deaths (CSV) | implied daily |
|---|---|---|---|---|---|---|---|---|
| 11-20 (Fri) | N°190 | 39 | 11,762 | — | 625 / 39 | 23 (17+6) | 5,775 | — |
| 11-21 (Sat) | N°191 | 59 (Ituri 24, NK 32, HU 3) | 11,821 | **59** ✓ | 752 / 59 ✓ | 35 (23+12) | 5,810 | **35** ✓ |
| 11-22 (Sun) | N°192 | 65 (Ituri 28, NK 29, HU 8) | 11,886 | **65** ✓ | 310 / 65 | 22 (18+4) | 5,832 | **22** ✓ |
| 11-23 (Mon) | N°193 | 69 (Ituri 34, NK 34, HU 1) | 11,955 | **69** ✓ | 505 / 69 ✓ | 35 (22+13) | 5,867 | **35** ✓ |
| 11-24 (Tue) | N°194 | 66 (Ituri 26, NK 31, HU 7, Tshopo 2) | 12,021 | **66** ✓ | 514 / 66 | 37 (18+19) | 5,904 | **37** ✓ |
| 11-25 (Wed) | N°195 | 68 (Ituri 20, NK 36, HU 9, Tshopo 3) | 12,089 | **68** ✓ | 369 / 68 | 39 (25+14) | 5,943 | **39** ✓ |
| 11-26 (Thu) | N°196 | 87 (Ituri 27, NK 54, HU 3, Tshopo 3) | 12,176 | **87** ✓ | 750 / 87 | 35 (25+10) | 5,978 | **35** ✓ |
| 11-27 (Fri) | N°197 | 78 (Ituri 32, NK 43, HU 3) | 12,254 | **78** ✓ | 566 / 78 | 47 (32+15) | 6,025 | **47** ✓ |
| 11-28 (Sat) | N°198 | 64 (Ituri 30, NK 26, HU 7, Tshopo 1) | 12,318 | **64** ✓ | 546 / 64 ✓ | 31 (21+10) | 6,056 | **31** ✓ |
| 11-29 (Sun) | N°199 | 48 (Ituri 16, NK 31, Tshopo 1) | 12,366 | **48** ✓ | 419 / 48 ✓ | 26 (14+12) | 6,082 | **26** ✓ |

Checks, all by hand:
- **Provincial splits sum to the national figure every day:** 24+32+3 = 59; 28+29+8 = 65; 34+34+1 = 69; 26+31+7+2 = 66; 20+36+9+3 = 68; 27+54+3+3 = 87; 32+43+3 = 78; 30+26+7+1 = 64; 16+31+1 = 48 ✓.
- **Nine-day case total (series):** 12,366 − 11,762 = **604**. Narrative sum: 59+65 = 124; +69 = 193; +66 = 259; +68 = 327; +87 = 414; +78 = 492; +64 = 556; +48 = **604** ✓ — exact.
- **Nine-day death total (series):** 6,082 − 5,775 = **307**. Narrative sum: 35+22 = 57; +35 = 92; +37 = 129; +39 = 168; +35 = 203; +47 = 250; +31 = 281; +26 = **307** ✓ — exact. **This is the first week of the whole series with no reconciliation failure on either metric.** (Last round carried a 2-death discrepancy on 11-16; nothing of the kind recurs.)
- **Laboratory cross-check.** The daily positive counts in the narrative equal the daily new confirmed cases on all nine days; the *printed percentages* reconcile with samples/positives exactly on 11-21 (59/752 = 7.8%), 11-23 (69/505 = 13.66% vs 13.6%), 11-28 (64/546 = 11.72% vs 11.7%) and 11-29 (48/419 = 11.46% vs 11.4%), but not on 11-22 (65/310 = 21.0% against a printed 17.1%), 11-25 (68/369 = 18.4% against 13.5%), 11-26 (87/750 = 11.6% against 10.9%) or 11-27 (78/566 = 13.8% against 12.1%). On those days the printed denominator and the printed percentage are mutually inconsistent, almost certainly because the percentage is computed over a wider denominator (the same reports describe new samples, control re-samples and post-mortem samples being counted and reported separately). **I use the counts, which reconcile exactly with the series, and I use sample volume only in aggregate.** I note the disagreement rather than reconciling it.
- **Trailing-7 case total at the anchor:** 12,366 − 11,886 (11-22) = **480**. Trailing-7 deaths: 6,082 − 5,832 = **250**.
- **Cumulative CFR** 6,082/12,366 = 49.18%, up from 49.10% at 11-20 — a drift of +0.084 points in nine days, i.e. **+0.065 points/week**.

## 4. Reporting artefacts identified and how they were handled

**4.1 The 11-19/11-20 dip was an artefact — the central finding of this round.** The two days that drove last round's turn call (43 and 39 confirmations, 5.7% and 6.2% positivity on 753 and 625 samples) were immediately followed by 59, 65, 69, 66, 68, 87, 78 — a nine-day mean of 67.1/day against the 63.7/day trailing mean at the old anchor. There was no rebound *spike* either; the series simply resumed its prior level. The correct reading of 11-19/11-20 in hindsight is a two-day processing trough, not a change in transmission. **The operational lesson is explicit: a two-day signal, however internally consistent, is not evidence of a regime change in a series whose weekly totals have a residual sd of 4.4%.** This is the same failure mode as my 11-10 round, and the second time it has cost me.

**4.2 Sample volume fell while counts and positivity rose — which this time points up, not down.** National samples analysed (`spread_summary.json`, daily):

| week | samples | per day | positives | aggregate positivity |
|---|---|---|---|---|
| 11-09 … 11-15 (WHO week 46) | 3,975 | 567.9 | 444 | 11.2% |
| 11-16 … 11-22 | 488+668+643+753+625+752+310 = **4,239** | 605.6 | 454 | **10.71%** |
| 11-23 … 11-29 | 505+514+369+750+566+546+419 = **3,669** | 524.1 | 480 | **13.08%** |

Arithmetic: 488+668 = 1,156; +643 = 1,799; +753 = 2,552; +625 = 3,177; +752 = 3,929; +310 = **4,239**. And 505+514 = 1,019; +369 = 1,388; +750 = 2,138; +566 = 2,704; +546 = 3,250; +419 = **3,669**.

Volume fell **13.5%** week on week while counts rose **5.7%** (454 → 480) and aggregate positivity rose **2.4 points**. Under the rule I set two rounds ago — *positivity is informative about transmission only when the denominator is stable or moving against the positivity signal, and only when the reported counts move the same way* — both conditions hold, and the signal points **upward**. It is a weak upward signal, because the denominator fall is itself partly explained by operational disruption (§4.5), but it is the opposite of what I assumed last round.

**4.3 A pending-sample backlog in Ituri defers some confirmations into the +1 window.** On three days the Ituri narrative distinguishes samples received from samples tested: 11-25 (232 received, 107 tested), 11-27 (231 received, 166 analysed, 65 under analysis) and 11-29 (193 received, 149 tested). The three gaps are 125, 65 and 44 samples = **234 untested at the week's close**. At Ituri's own new-sample positivity of roughly 15% that is of the order of **35 deferred confirmations**, about half a day of national counts. Small, but it is a one-directional upward pressure on the first forecast week and is one reason I do not shade the +1 median below the trailing-14 daily rate.

**4.4 Geographic footprint expanded once, in North Kivu.** N°192 (11-22) records **Kibirizi, North Kivu**, newly affected, taking the national count from **68 to 69 of 178 health zones (38.8%)** and health areas from **248 to 249**. No new zone on any other day of the window. This is the first new zone since Watsa (Haut-Uélé) on 11-11, and it is in the province that is growing — a mild corroboration of scenario C below.

**4.5 Operational disruptions that suppress or displace counts.** From the national laboratory record: Ituri ran **13 of 15 laboratories on 11-25** (Nizi and Lita suspended for security, having been 14 of 15 on 11-24 with Nizi disrupted) before returning to **15 of 15 on 11-28**; **Haut-Uélé operated only 3 of its 13 laboratories (23%) throughout**; **Tshopo's sample-transport circuit was seriously disrupted on 11-22 and 11-23 by the unplanned withdrawal of the dedicated vehicle**; **Bas-Uélé declared 26 of 50 samples non-compliant on 11-26 (52%)**; Nord-Ubangi analysed only 4–21 samples a day. From the points-of-entry record: on 11-29 **neither of the two bodies intercepted at Haut-Uélé's crossings was swabbed or secured**, a gap INSP itself flags; Ituri transferred only one of three investigated suspected cases; reporting completeness at crossings ran 56% in South Kivu, 57–71% in Haut-Uélé and 80–82% in Bas-Uélé on 11-21 … 11-23. **Net direction: these suppress reported counts.** They are carried in σ_obs and in the asymmetry of the bands, not in the median.

**4.6 The withdrawn Ituri harmonisation is now thirty reporting days old and has not returned.** The 29 October exercise (printed Ituri death step 3,436 → 3,750) was reversed within 24 hours; the consolidated feed resolved 2026-10-30 to **5,058** (github retained over parser 5,372) and `github_parser_conflicts` records **no new conflict after 2026-11-06** — twenty-three further reporting days clean (11-07 … 11-29). **I cut the probability of a ≈+280 national death step inside the window from 0.05 to 0.04** (§7.3), keeping it non-zero because such reconciliations have recurred repeatedly (June DHIS2; 22 July provincial databases; the August North Kivu and Haut-Uélé death harmonisations; the 29 October Ituri exercise).

**4.7 The isolation column breaks on 11-23 and is not a case signal.** `national_suspected_cases_in_isolation` reads 2,036 (11-20), 2,208, 2,124, then **1,161** (11-23), 1,092, 1,248, 1,183, 1,160, 1,222, 1,194 — a 45% step down in one day with no corresponding movement in confirmed cases, confirmed deaths or recoveries. That is a definitional change or a database clean-up, not an epidemiological event. I forecast nothing from it, and I note it only so that a reader does not mistake it for a contraction signal.

**4.8 Ascertainment tilt eased slightly.** Community post-mortem confirmations over the anchor week (11-23 … 11-29): 22+18+25+25+32+21+14 = 22+18 = 40; +25 = 65; +25 = 90; +32 = 122; +21 = 143; +14 = **157**, i.e. **157 of 480 = 32.7%**, down from 158/454 = **34.8%** the week before. Treatment-centre deaths 13+19+14+10+15+10+12 = **93 over 7 days = 13.29/day**, up from 83/7 = 11.86/day. Check: 157 + 93 = **250** = the series' weekly death total exactly ✓. So the death-biased tilt narrowed a little and in-centre deaths rose — the mixture behind the marginal CFR in §6.

**4.9 Right-truncation at the last day.** 11-29 printed 48 cases on 419 samples, the lowest volume of the week. Sunday volumes were 435 (11-15), 310 (11-22) and 419 (11-29) against weekly means of 568, 606 and 524, so Sunday throughput is systematically below average. The anchor's *cumulative* value is not provisional — the INSP series is a reported cumulative and is not revised except by harmonisation — but the anchor *week* total of 480 is mildly depressed by its terminal Sunday. I do not correct for this in the median (the same is true of every previous Sunday-aligned week in the comparison set) but it is a further reason not to shade the level below 470.

## 5. Case dynamics (arithmetic)

### 5.1 Sunday-aligned weekly totals — the anchor is a Sunday, so weeks align cleanly

Weekly new confirmed cases, cum(d) − cum(d−7), from the CSV:

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 10-11 | 9,066 | 9,066 − 8,603 = 463 | — |
| 10-18 | 9,552 | 9,552 − 9,066 = 486 | 1.050 |
| 10-25 | 10,060 | 10,060 − 9,552 = 508 | 1.045 |
| 11-01 | 10,532 | 10,532 − 10,060 = 472 | 0.929 |
| 11-08 | 10,990 | 10,990 − 10,532 = 458 | 0.970 |
| 11-15 | 11,432 | 11,432 − 10,990 = 442 | 0.965 |
| 11-22 | 11,886 | 11,886 − 11,432 = 454 | 1.027 |
| 11-29 | **12,366** | **480** | **1.057** |

Sum of the eight: 463+486 = 949; +508 = 1,457; +472 = 1,929; +458 = 2,387; +442 = 2,829; +454 = 3,283; +480 = **3,763**; mean **470.4**; range 442–508, i.e. ±7% around the mean. **This is the flattest stretch of the outbreak.**

Block estimators at the anchor, as weekly rates:
- trailing-7 = **480**
- trailing-14: (12,366 − 11,432)/2 = 934/2 = **467.0**
- trailing-21: (12,366 − 10,990)/3 = 1,376/3 = **458.67**
- trailing-28: (12,366 − 10,532)/4 = 1,834/4 = **458.5**
- trailing-35: (12,366 − 10,060)/5 = 2,306/5 = **461.2**
- trailing-56: (12,366 − 8,603)/8 = 3,763/8 = **470.4**

Daily counts, 11-23 → 11-29: 69, 66, 68, 87, 78, 64, 48. Last 7 = 480/7 = **68.57/day**; last 14 = 934/14 = **66.71/day**; last 21 = 1,376/21 = **65.52/day**; last 28 = 1,834/28 = **65.50/day**. **Last 3 days = 190/3 = 63.33/day; last 4 = 277/4 = 69.25/day.**

### 5.2 Top-down rate estimators (all by hand)

**Log-linear fit to the eight Sunday weeks** (463, 486, 508, 472, 458, 442, 454, 480; x = 0…7). Natural logs: 6.137726, 6.186208, 6.230481, 6.156979, 6.126869, 6.091310, 6.118097, 6.173786. Sum = 49.221456, mean **6.152682**. x̄ = 3.5; Sxx = 2(12.25+6.25+2.25+0.25) = **42**.
Deviations: −0.014956, +0.033526, +0.077799, +0.004297, −0.025813, −0.061372, −0.034585, +0.021104 (sum = 0.000000 ✓).
Sxy = (−3.5)(−0.014956) + (−2.5)(0.033526) + (−1.5)(0.077799) + (−0.5)(0.004297) + (0.5)(−0.025813) + (1.5)(−0.061372) + (2.5)(−0.034585) + (3.5)(0.021104)
= +0.052346 − 0.083815 − 0.116699 − 0.002149 − 0.012907 − 0.092058 − 0.086463 + 0.073864 = **−0.267881**.
slope = −0.267881/42 = **−0.0063781/week** → r = e^−0.0063781 = **0.99364/week**.
Fitted level at x = 7 = e^(6.152682 − 0.0063781×3.5) = e^(6.152682 − 0.022323) = e^6.130359 = **459.6**.
Residuals: −0.037279, +0.017581, +0.068232, +0.001108, −0.022624, −0.051805, −0.018640, +0.043427 (sum = 0 ✓); Σ² = 0.001390+0.000309+0.004656+0.000001+0.000512+0.002684+0.000347+0.001886 = **0.011785** on 6 df → s = √0.0019642 = **0.0443** in logs. **A 4.4% weekly residual sd is remarkably small** and is the empirical basis for cutting σ_obs this round.

**Step and geometric estimators.** Last step 480/454 = **1.0573**; two-step (480/442)^½ = √1.085973 = **1.0421**; three-step (480/458)^⅓ = e^(ln 1.048035/3) = e^(0.046918/3) = e^0.015639 = **1.0158**; four-step (480/472)^¼ = e^(0.016807/4) = **1.0042**; seven-step (480/463)^(1/7) = e^(0.036062/7) = **1.0052**.

**Block-on-block steps.** 14 d/14 d: 934 (11-16…11-29) vs 900 (11-02…11-15, = 11,432 − 10,532) → (934/900)^½ = √1.037778 = **1.0187/week**. 21 d/21 d: 1,376 vs 1,438 (= 10,990 − 9,552) → (0.956885)^⅓ = e^(−0.044069/3) = **0.98542/week**. 28 d/28 d: 1,834 vs 1,929 (= 10,532 − 8,603) → (0.950752)^¼ = e^(−0.050497/4) = **0.98746/week**.

**Independent estimate (WHO AFRO, data as of 15 November).** Weeks 44–46 (26 Oct – 15 Nov) 1,369 confirmed cases against weeks 41–43 (5–25 Oct) 1,468, −6.7% over three weeks → **0.9770/week**. The series' own version over the same calendar windows: 11,432 − 10,060 = **1,372** against 10,060 − 8,603 = **1,457**, −5.8% → **0.9802/week**. The two agree to within 0.3 points per week — but both stop on 15 November, before the two rising weeks, so **they understate the current rate** and are used only as a check on the mid-November level.

The estimators span **r ≈ 0.985 to 1.057**, with the eight-week fit at 0.9936 and the medium-length blocks at 0.985–1.019. **There is no estimator below 0.985.** Last round I carried 0.9387 — below every estimator then available except one. That was the error.

### 5.3 Provincial decomposition — Ituri falling, North Kivu rising, and the crossover has happened

Provincial weekly totals summed by hand from the daily narratives (Sunday-aligned):

Anchor week 11-23 … 11-29:
- **Ituri** 34+26+20+27+32+30+16 = 34+26 = 60; +20 = 80; +27 = 107; +32 = 139; +30 = 169; +16 = **185**
- **North Kivu** 34+31+36+54+43+26+31 = 34+31 = 65; +36 = 101; +54 = 155; +43 = 198; +26 = 224; +31 = **255**
- **Haut-Uélé** 1+7+9+3+3+7+0 = **30**
- **Tshopo** 0+2+3+3+0+1+1 = **10**
- Periphery (Nord-Ubangi, Bas-Uélé, Sud-Ubangi, Sud-Kivu) **0**
Check: 185 + 255 + 30 + 10 = **480** = the series' trailing-7 ✓

Week 11-16 … 11-22: Ituri 30+35+33+26+23+24+28 = **199**; NK 36+71+28+16+15+32+29 = **227**; HU 6+2+6+1+1+3+8 = **27**; Tshopo 0+1+0+0+0+0+0 = **1**. Check 199+227+27+1 = **454** ✓
Week 11-09 … 11-15: Ituri 30+44+37+25+40+28+23 = **227**; NK 17+24+41+26+7+25+29 = **169**; HU 5+3+5+4+13+2+3 = **35**; Tshopo 0+0+0+2+2+5+1 = **10**; Nord-Ubangi 1. Check 227+169+35+10+1 = **442** ✓
Week ending 11-08 is incomplete in the narrative (no SitRep for the reporting day 11-02, whose 74 cases are absorbed in the 11-03 cumulative). The six published days 11-03 … 11-08 give Ituri 23+30+28+47+24+40 = **192** and NK 36+36+32+24+12+23 = **163**, i.e. weekly equivalents of **224** and **190** at ×7/6.
Earlier Ituri weeks, summed the same way: 266 (to 10-18), 251 (to 10-25), 220 (to 11-01). Earlier North Kivu: 173 (to 10-18), 235 (to 10-25), 209 (to 11-01).

| province | 10-18 | 10-25 | 11-01 | 11-08 (×7/6) | 11-15 | 11-22 | 11-29 | implied weekly factor |
|---|---|---|---|---|---|---|---|---|
| **Ituri** | 266 | 251 | 220 | ~224 | 227 | 199 | **185** | (185/266)^(1/6) = e^(−0.363086/6) = **0.9413** |
| **North Kivu** | 173 | 235 | 209 | ~190 | 169 | 227 | **255** | (255/173)^(1/6) = e^(0.387760/6) = **1.0668**; from the 10-25 peak, (255/235)^(1/5) = **1.0165** |
| **Haut-Uélé** | — | — | — | — | 35 | 27 | **30** | flat |
| **Tshopo** | — | — | — | — | 10 | 1 | **10** | erratic, mean ≈7 |
| **national** | 486 | 508 | 472 | 458 | 442 | 454 | **480** | 0.9936 (8-week fit) |

- **Ituri's decline is the most reliable signal in the data**: six consecutive weeks from 266 to 185, a 30% fall, at 0.9413/week, with only one upward step (220 → 227). Its share of national confirmations fell from 68.3% at 11-20 to 185/480 = **38.5%** in the anchor week.
- **North Kivu has crossed Ituri**: 255 of 480 = **53.1%** of the anchor week, against 227/454 = 50.0% and 169/442 = 38.2% in the two preceding weeks. Its six-week geometric rate is 1.0668/week, but that is inflated by starting at a local trough; measured from its October peak of 235 it is only 1.0165/week. The province's weekly history swings ±25–45% routinely (173, 235, 209, ~190, 169, 227, 255), so neither the 1.34 nor the 1.12 of the last two steps can be extrapolated. The 11-26 day of **54 North Kivu cases on 750 national samples** — the second-highest volume of the week — has a partial batch signature and is why the North Kivu base below is set under the raw 255.
- **Haut-Uélé is flat** at 27–35/week with only 3 of 13 laboratories operating; **Tshopo** oscillates (10, 1, 10); the remaining periphery contributed **0** confirmations in the anchor week.

### 5.4 Forward build and chosen central path

**Base level L.** Candidates at the anchor: raw trailing-7 = 480; trailing-14 = 467.0; trailing-21 = 458.7; trailing-28 = 458.5; trailing-56 = 470.4; eight-week log-linear fitted endpoint = 459.6; last-3-day rate ×7 = 443.3; last-4-day rate ×7 = 484.8.

Two corrections, in opposite directions:
1. **Centring.** The trailing-7 is centred ~3 days before the anchor; at r ≈ 1.02/week that is 480 × e^(ln(1.02) × 3/7) = 480 × e^(0.019803 × 0.428571) = 480 × e^0.008487 = 480 × 1.008523 = **484.1**. At r = 0.99 it is 480 × e^(−0.010050 × 0.428571) = 480 × 0.995702 = **477.9**. Centring is almost neutral when the curve is flat.
2. **Terminal-Sunday depression.** The week closes on its lowest-volume day (§4.9), which pulls 480 down relative to a day-of-week-balanced level. The trailing-14 (467.0) and the fit (459.6) are balanced estimators and sit below 480 — but they also contain the artefactual 11-19/11-20 trough.

**I do not use the within-week daily log-linear fit this round.** On the anchor week (69, 66, 68, 87, 78, 64, 48; x = 0…6) it gives, by hand: Σln = 29.495971, mean 4.213710; Sxx = 28; Sxy = (−3)(0.020397)+(−2)(−0.024055)+(−1)(0.005798)+0+(1)(0.142999)+(2)(−0.054827)+(3)(−0.342509) = −0.061191+0.048110−0.005798+0.142999−0.109654−1.027527 = **−1.013061**; slope = −0.0361808/day, which annualises to 0.776/week, and a fitted endpoint of e^(4.213710 − 0.108542) = e^4.105168 = 60.65/day = **424.6/week**. The identical calculation on the *previous* week produced an endpoint of 346/week and a slope of 0.62/week, and was decisively wrong. **A seven-point daily fit terminating on a low-throughput Sunday is not an estimator of the level; it is an estimator of the weekday pattern.** I record it and discard it.

I therefore carry **L = 470/week (67.14/day)** — the eight-week mean, essentially the trailing-14 (467) and the fitted endpoint (460), 2.1% below the raw trailing-7 and 2.5% above the trailing-28.

**Scenario mixture (top-down).** Three coherent stories about the *sustained* weekly factor from L = 470:

| scenario | weight | r path | W1, W2, W3, W4 |
|---|---|---|---|
| A. **Ituri's decline wins and the national curve resumes falling.** Ituri 266 → 185 over six weeks at 0.9413/week, the most consistent provincial trend in the data; the eight-week national fit slope is −0.64%/week; the 21-day and 28-day block steps are 0.9854 and 0.9875; WHO AFRO's 21-day comparison to 15 November was −6.7%; Haut-Uélé flat with a shrinking laboratory base; the periphery contributed nothing | **0.32** | 0.95, 0.94, 0.93, 0.92 | 446.5, 419.7, 390.3, 359.1 |
| B. **Flat plateau.** Eight consecutive Sunday weeks in 442–508 with a 4.4% residual sd; the trailing-14/21/28 all within 459–467; the bottom-up provincial build (below) gives −1%/week because North Kivu's growth almost exactly offsets Ituri's decline; WHO AFRO has repeatedly described a seven-day average sitting in a narrow band since the beginning of October with no downward trend | **0.46** | 1.00, 0.99, 0.99, 0.98 | 470.0, 465.3, 460.6, 451.4 |
| C. **North Kivu drives a renewed rise.** NK 169 → 227 → 255 over two weeks and now 53.1% of national confirmations; Kibirizi newly affected on 11-22, the national zone count 68 → 69 and health areas 248 → 249; a 54-case NK day on 11-26; positivity rising 10.7% → 13.1% on a 13.5% smaller denominator; ~234 Ituri samples untested at the week's close; laboratory and transport disruptions in Ituri, Haut-Uélé, Tshopo and Bas-Uélé suppressing counts that will resurface | **0.22** | 1.06, 1.05, 1.04, 1.03 | 498.2, 523.1, 544.0, 560.3 |

Arithmetic of the paths: A: 470×0.95 = 446.5; ×0.94 = 419.7; ×0.93 = 390.3; ×0.92 = 359.1. B: 470×1.00 = 470.0; ×0.99 = 465.3; ×0.99 = 460.6; ×0.98 = 451.4. C: 470×1.06 = 498.2; ×1.05 = 523.1; ×1.04 = 544.0; ×1.03 = 560.3.

Weighted means: W1 = 0.32(446.5)+0.46(470.0)+0.22(498.2) = 142.880+216.200+109.604 = **468.68**; W2 = 134.304+214.038+115.082 = **463.42**; W3 = 124.896+211.876+119.680 = **456.45**; W4 = 114.912+207.644+123.266 = **445.82**. For a right-skewed mixture the median sits below the mean, by about 1.0% at +1 widening to 2.5% at +4: 468.68×0.990 = 464.0; 463.42×0.985 = 456.5; 456.45×0.980 = 447.3; 445.82×0.975 = 434.7 → **≈464, 457, 447, 435**.

**Provincial build (bottom-up)**, from the exact weekly totals of §5.3:
- **Ituri** base **185** (the measured anchor week) at r = 0.95, 0.95, 0.94, 0.94 → 175.8, 167.0, 157.0, 147.6. I carry 0.95 rather than the six-week geometric 0.9413 or the last step 0.9296, because Ituri's decline has stalled twice already (220 → 227) and because its 16-case Sunday is the single lowest provincial day of the week.
- **North Kivu** base **240** (below the raw 255, discounting part of the 54-case day of 11-26) at r = 1.04, 1.03, 1.02, 1.01 → 249.6, 257.1, 262.2, 264.9. I do not extrapolate either the 1.12 of the last step or the 1.0668 six-week geometric; the path flattens because a province cannot sustain 6%/week growth for a month without the national curve breaking out of the 442–508 band, and I have no evidence for such a break.
- **Haut-Uélé** 30 → **29, 28, 28, 27** (flat at 27–35 for three weeks; only 3 of 13 laboratories operating, which caps both detection and growth)
- **Tshopo** 10 → **8, 7, 7, 7** (last three weeks 10, 1, 10; transport circuit disrupted twice in the window)
- **Nord-Ubangi + Bas-Uélé + Sud-Ubangi + Sud-Kivu together** → **1, 1, 1, 1** (zero confirmations in the anchor week; one Nord-Ubangi positive on 11-28)

Build totals: 175.8+249.6+29+8+1 = **463.4**; 167.0+257.1+28+7+1 = **460.1**; 157.0+262.2+28+7+1 = **455.2**; 147.6+264.9+27+7+1 = **447.5** → **463, 460, 455, 448**.

**Blend** (simple average of the two routes): (464+463)/2 = 463.5 → **464**; (457+460)/2 = 458.5 → **458**; (447+455)/2 = **451**; (435+448)/2 = 441.5 → **442**.

**Median new cases: +1 = 464, +2 = 458, +3 = 451, +4 = 442.**
**Median cumulative cases: 12,366 → 12,830 → 13,288 → 13,739 → 14,181.**

Implied weekly factors from L = 470: 464/470 = 0.9872; 458/464 = 0.9871; 451/458 = 0.9847; 442/451 = 0.9800. Geometric mean (442/470)^(1/4) = e^(ln(0.940426)/4) = e^(−0.061419/4) = e^−0.015355 = **0.98476/week**, i.e. **−1.5%/week**. Measured instead from the raw trailing-7 of 480, (442/480)^(1/4) = e^(−0.082471/4) = **0.97959**, i.e. −2.0%/week.

Cross-checks:
- Per-day at +1: 464/7 = **66.3/day**, against the anchor trailing-7 of 68.57/day (**96.7%**), the trailing-14 of 66.71/day (**99.4%**) and the last-3-day rate of 63.33/day (**104.7%**). The +1 median is essentially persistence of the trailing-14 daily rate ✓.
- Consistency with L and r: the +1 window is centred 3.5 days after the anchor; 67.14/day × e^(ln(0.98476) × 3.5/7) = 67.14 × e^(−0.015355 × 0.5) = 67.14 × 0.992345 = 66.63/day → ×7 = 466.4. My 464 is 0.5% below that ✓.
- Total +4 increment 464+458+451+442 = **1,815** over 28 days = **64.8/day = 94.5%** of the anchor daily rate.
- Observed 28-day increment ending 11-29 = 12,366 − 10,532 (11-01) = **1,834**; my forward 28 days is 1,815, i.e. **−1.0%**.
- Sanity bracket: four weeks flat at 480 = 1,920; at the eight-week fit factor 0.9936 from 470 = 467.0+464.0+461.1+458.1 = 1,850; at 0.95/week from 470 = 446.5+424.2+403.0+382.8 = 1,656; at 1.03/week from 470 = 484.1+498.6+513.6+529.0 = 2,025. My 1,815 sits between the fit path and the 0.95 path, nearer the fit — a *mild* downward tilt, not a turn.

## 6. Deaths (arithmetic)

### 6.1 The marginal CFR has reverted to ≈52%

Sunday-aligned weekly confirmed deaths, cum(d) − cum(d−7):

| week ending | cum. deaths | weekly new |
|---|---|---|
| 10-11 | 4,381 | 4,381 − 4,148 = 233 |
| 10-18 | 4,602 | 221 |
| 10-25 | 4,887 | 285 |
| 11-01 | 5,126 | 239 |
| 11-08 | 5,354 | 228 |
| 11-15 | 5,593 | 239 |
| 11-22 | 5,832 | 239 |
| 11-29 | **6,082** | **250** |

Mean of the last four = (228+239+239+250)/4 = 956/4 = **239.0**. Block rates: trailing-7 = **250**; trailing-14 = 489/2 = **244.5**; trailing-21 = 728/3 = **242.67**; trailing-28 = 956/4 = **239.0**.

Pooled marginal CFRs at the anchor:

| window ending 2026-11-29 | deaths | cases | marginal CFR |
|---|---|---|---|
| trailing 7 d | 6,082−5,832 = **250** | 480 | **52.08%** |
| trailing 14 d | 6,082−5,593 = **489** | 934 | **52.36%** |
| trailing 21 d | 6,082−5,354 = **728** | 1,376 | **52.91%** |
| trailing 28 d | 6,082−5,126 = **956** | 1,834 | **52.13%** |
| trailing 56 d | 6,082−4,148 = **1,934** | 3,763 | **51.40%** |
| cumulative | 6,082 | 12,366 | **49.18%** |

The pooled marginals sit in a **1.5-point band, 51.4%–52.9%**, centred on **≈52.3%** — the tightest such band in the series. The nine days actually covered by last round's +1 window gave 307/604 = **50.83%**. The weekly sequence of contemporaneous marginals is 50.6% (11-01), 49.8% (11-08), 54.1% (11-15), 52.6% (11-22), **52.1% (11-29)**: oscillating around 52%, with no trend. **Last round I forecast 56.0%, above every pooled window then measured, and was 5.2 points high. The lesson is not to chase the ratio.**

Direction-of-bias note: with cases flat the contemporaneous ratio is nearly unbiased; a mild forecast decline in cases biases it upward only slightly, because treatment-centre deaths lag by one to two weeks. The community post-mortem share fell 34.8% → 32.7% while in-centre deaths rose 11.86 → 13.29/day (§4.8), which is a shift *toward* the lagging component and argues for a marginal that is flat rather than rising.

**Independent death cross-check.** WHO AFRO (data as of 15 November) reports week 46 (9–15 Nov) at **442 confirmed cases and 239 confirmed deaths**, exactly matching the series' 11-15 week (442 and 5,593 − 5,354 = 239) ✓ — a clean external confirmation of both metrics at the mid-November cut. No later independent source exists in the repo.

**Population-level care context**, used only as high-level context for a reported-count forecast: as of 7 November 2026 the repository records **890 of 1,792 beds occupied nationally (49.7%)** across 90 reporting treatment and isolation facilities, with occupancy ranging from 8.8% in Tshopo and 22.5% in Haut-Uélé to 41.0% in Ituri, 70.2% in North Kivu and 79.4% in Bas-Uélé, North Kivu's dedicated beds close to saturation and a substantial share of its patients managed outside dedicated centres, and Bas-Uélé still without a functional centre. These are the most recent bed figures in the repo and are **three weeks older than the anchor**, so I use them only as a statement that care capacity remained tightest in the province that is now growing — consistent with a marginal CFR that is flat rather than falling. No clinical, treatment or protocol detail is used or reconstructed.

### 6.2 Chosen death path

Two routes, reconciled rather than one trusted:

- **Level route.** Base **D = 243/week (34.71/day)** — between the trailing-14 weekly rate (244.5) and the trailing-21 (242.7), below the trailing-7 (250) and above the trailing-28 (239) — decaying slightly more slowly than cases at 0.99, 0.99, 0.985, 0.98: 243×0.99 = 240.6; ×0.99 = 238.2; ×0.985 = 234.6; ×0.98 = 229.9 → **241, 238, 235, 230**.
- **Structural route (post-mortem + treatment-centre decomposition).** At the anchor week, community post-mortem confirmations ran 157/week (32.7% of the 480 confirmations) and treatment-centre deaths 93/week (13.29/day); 157 + 93 = **250** = the series' weekly total ✓. Post-mortem deaths are *simultaneously* new cases and scale **contemporaneously** with the case forecast at 32.7%; treatment-centre deaths lag by roughly one to two weeks and scale with living confirmations (67.3% of cases) one window earlier.
  +1: pm = 0.327 × 464 = 151.7; living confirmations in the anchor week = 480 × 0.673 = 323/week = 46.1/day, so cte ≈ 13.29 × 7 = 93.0 → **244.7 ≈ 245**.
  +2: pm = 0.327 × 458 = 149.8; living in +1 = 464 × 0.673/7 = 44.6/day → cte/day = 13.29 × (44.6/46.1) = 12.86 → ×7 = 90.0 → **239.8 ≈ 240**.
  +3: pm = 0.327 × 451 = 147.5; living in +2 = 458 × 0.673/7 = 44.0/day → cte/day = 13.29 × 0.954 = 12.68 → ×7 = 88.8 → **236.3 ≈ 236**.
  +4: pm = 0.327 × 442 = 144.5; living in +3 = 451 × 0.673/7 = 43.4/day → cte/day = 13.29 × 0.941 = 12.51 → ×7 = 87.6 → **232.1 ≈ 232**.

Blending the two routes 0.5/0.5 gives 243, 239, 236, 231, implying marginal CFRs of 52.4%, 52.2%, 52.3%, 52.3%. I shade the path marginally toward the realised nine-day marginal of 50.8% — the most recent evidence, and the one window that actually resolved against a forecast this round:

**Median new deaths: 242, 238, 235, 231.**
**Median cumulative deaths: 6,082 → 6,324 → 6,562 → 6,797 → 7,028.**

Cross-checks:
- Implied marginal CFRs: 242/464 = **52.16%**; 238/458 = **51.97%**; 235/451 = **52.11%**; 231/442 = **52.26%** — inside the 51.4–52.9% pooled band at every horizon, and within 0.2 points of the anchor's trailing-7 of 52.08% ✓.
- Per-day: 242/7 = **34.57/day** at +1, against the anchor trailing-7 of 35.71/day (96.8%) and the trailing-14 of 34.93/day (99.0%) ✓.
- Implied sustained weekly death factor: (231/242)^(1/3) = e^(ln(0.954545)/3) = e^(−0.046520/3) = e^−0.015507 = **0.98461/week**, against (442/464)^(1/3) = e^(−0.048577/3) = **0.98394/week** for cases. Deaths decline about 0.07 points/week more slowly than cases — the correct ordering given the treatment-centre lag, and far smaller than last round's lag term because the case path is now nearly flat ✓.
- Total +4 death increment 242+238+235+231 = **946** on 1,815 cases = **52.12%** ✓ consistent with the chosen marginals.
- Observed 28-day death increment ending 11-29 = 6,082 − 5,126 = **956**; my forward 28 days is 946, i.e. **−1.0%**, against −1.0% for cases ✓.
- Implied cumulative reported CFR: 6,324/12,830 = **49.29%**; 6,562/13,288 = **49.38%**; 6,797/13,739 = **49.47%**; 7,028/14,181 = **49.56%** — drifting up ~0.09 points/week from the anchor's 49.18%. The mechanical rate implied by a 52.2% marginal is (52.2 − 49.18) × (464/12,830) = 3.02 × 0.03617 = 0.109 points/week ✓. The realised drift over the last nine days was +0.065 points/week, which corresponds to the realised 50.8% marginal; my slightly faster drift is the direct arithmetic consequence of choosing 52.2% over 50.8%, and is the one place where my median sits above the most recent single observation. Every value lies far below the resolved-outcome ratio 6,082/(6,082+3,421) = 6,082/9,503 = **64.00%** at the anchor.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

`new` and `cumulative` are derived from **one joint predictive distribution over the four forward intervals**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k,&nbsp;&nbsp; k = 1…4

with m_k the medians of §5.4/§6.2 and three independent standard-normal shocks:

- **ξ, σ_L = 0.045** — uncertainty in the *current level* (470/week), shared identically by all four horizons. **Cut from 0.070.** The anchor week is fully published, has no gap, and reconciles **exactly** on three channels (narrative daily sums = CSV increments = laboratory positive counts, and the provincial splits sum to the national figure on all nine days) — the first clean week of the series. The level candidates now span only 458.5–480 (a 4.7% range) and I chose 470 in the middle rather than, as last round, outside the range of the backward estimators. A 90% interval of ±1.645 × 0.045 × 1.10 = ±0.081428 in logs is 470 × [0.9218, 1.0848] = **[433, 510]**, which comfortably covers every block estimator (458.5, 459.6, 461.2, 467.0, 470.4, 480) and the last-4-day rate (485).
- **ε, σ_r = 0.085** — uncertainty in the *sustained weekly growth factor*, which **compounds with k**. **Cut only slightly from 0.092**, even though my median no longer departs from the estimator consensus, because the genuine uncertainty has moved from "is the level right?" to "does North Kivu keep growing?". NK's two-week rate is 1.23/week and its six-week rate 1.067/week against Ituri's 0.941/week; the national outcome depends on which dominates, and I cannot resolve it from eight weekly points. A 90% interval on r of 0.98476 × exp(±1.645 × 0.085 × 1.10) = 0.98476 × exp(±0.153808) = 0.98476 × [0.857437, 1.166266] = **[0.844, 1.148]**, which brackets every estimator in §5.2 (0.985, 0.987, 0.994, 1.004, 1.005, 1.016, 1.019, 1.042, 1.057) with substantial room on both sides.
- **η_k, σ_obs = 0.075** — independent week-to-week observation noise. **Cut from 0.095.** The eight-week log-linear residual sd is **0.0443** (§5.2), which is the total realised weekly noise including rate wobble; 0.075 is 1.7× that, which leaves room for the model error the fit cannot see (batch days, the 52% non-conformity rate in Bas-Uélé, the Tshopo transport failures, Ituri's two suspended laboratories, the ~234 untested Ituri samples) without pretending the series is noisier than it has been. The +1 window is also a clean seven days this round, so the extra variance I carried for 8- and 9-day bridges is removed.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error that grows with horizon. With σ_L² = 0.002025, σ_r² = 0.007225, σ_obs² = 0.005625, the correlation between the +1 and +4 log-increments is (σ_L² + 1×4×σ_r²)/(σ₁σ₄) = (0.002025 + 0.028900)/(0.121963 × 0.351070) = 0.030925/0.042818 ≈ **0.72**, rising to (0.002025 + 12×0.007225)/(0.269583 × 0.351070) = 0.088725/0.094638 ≈ **0.94** between +3 and +4. In words: a path that is high at +1 is very likely still high at +4; only σ_obs diversifies. I assume **no mean reversion inside the forecast window** — a week that comes in high does not make the next week more likely to come in low. That is deliberately band-widening and it is the right choice: the open question is a *sustained* provincial recomposition, and if I have the balance between Ituri and North Kivu wrong, the error persists across all four horizons.

Per-horizon log-sd for `new` (cases), σ_k = √(σ_L² + (k σ_r)² + σ_obs²), with σ_L² + σ_obs² = **0.007650**:
- k=1: √(0.007650 + 0.007225) = √0.014875 = **0.121963**
- k=2: √(0.007650 + 0.028900) = √0.036550 = **0.191181**
- k=3: √(0.007650 + 0.065025) = √0.072675 = **0.269583**
- k=4: √(0.007650 + 0.115600) = √0.123250 = **0.351070**

For the `cumulative` increment, with weights w_k = m_k/Σm over the horizons included, σ_cum = √(σ_L² + (Σ w_k k)² σ_r² + (Σ w_k²) σ_obs²):
- +2 (m = 464, 458; Σ = 922; w = 0.503253, 0.496747): Σwk = 1.496747, squared 2.240251; Σw² = 0.500022 → √(0.002025 + 0.016186 + 0.002813) = √0.021024 = **0.144996**
- +3 (Σ = 1,373; w = 0.337947, 0.333576, 0.328478): Σwk = 1.990533, squared 3.962221; Σw² = 0.333379 → √(0.002025 + 0.028627 + 0.001875) = √0.032527 = **0.180353**
- +4 (Σ = 1,815; w = 0.255647, 0.252342, 0.248485, 0.243526): Σwk = 2.479890, squared 6.149855; Σw² = 0.250082 → √(0.002025 + 0.044433 + 0.001407) = √0.047865 = **0.218780**
- +1 is identical to `new`.

Every σ is then inflated by **1.10** for model misspecification (σ_lo), and σ_hi = 1.10 × σ_lo (i.e. 1.21 × base) gives a **right-skewed** distribution (upside risks — a laboratory catch-up on the ~234 untested Ituri samples, a batch release of the 11-17 kind, a consolidation step, continued North Kivu expansion from Kibirizi, the resolution of the Tshopo and Bas-Uélé disruptions — are fatter than downside ones). Final σ for cases:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.134159 / 0.147575 | 0.210299 / 0.231329 | 0.296541 / 0.326195 | 0.386177 / 0.424795 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.134159 / 0.147575 | 0.159496 / 0.175445 | 0.198388 / 0.218227 | 0.240658 / 0.264724 |

Quantiles are m·exp(∓z_p σ) with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked examples:
- **cases `new` +1, m = 464**: lo90 = 464 × exp(−1.6449 × 0.134159) = 464 × exp(−0.220666) = 464 × 0.801988 = 372.1 → **372**; lo50 = 464 × exp(−0.090490) = 464 × 0.913484 = 423.9 → **424**; hi50 = 464 × exp(0.099539) = 464 × 1.104662 = 512.6 → **513**; hi90 strict = 464 × exp(0.242727) = 464 × 1.274725 = 591.5 → 592, then bumped to **619**.
- **cases `new` +4, m = 442**: lo90 = 442 × exp(−1.6449 × 0.386177) = 442 × exp(−0.635221) = 442 × 0.529818 = 234.2 → **234**; median **442**; hi90 strict = 442 × exp(0.698751) = 442 × 2.011216 = 889.0 → 889, bumped to **942**.
- **cases `cumulative` +3 increment, m = 1,373**: lo90 = 1,373 × exp(−1.6449 × 0.198388) = 1,373 × exp(−0.326320) = 1,373 × 0.721581 = 990.7 → 991, so cumulative = 12,366 + 991 = **13,357**; median 12,366 + 1,373 = **13,739**.

**The hi90 bump (cases).** At every horizon the strict lognormal 95th percentile is raised by **4.5% (+1), 5.0% (+2), 5.5% (+3), 6.0% (+4)** to carry *discrete* upside events the lognormal cannot: a laboratory catch-up of the ~234 Ituri samples untested at the anchor; a batch release of the 11-17 kind (109 cases in a day, 71 in one province); a consolidation release of the 2026-07-22 kind (+369 cases and +236 deaths in one day); a further North Kivu ignition of the Kibirizi kind. Cases `new`: 592→**619**, 670→**704**, 771→**813**, 889→**942**. Cases `cumulative` increment: 1,231→**1,293**, 1,966→**2,074**, 2,805→**2,973** (the +1 cumulative uses the same 619). The bump is 0.5 points smaller at each horizon than last round because the lognormal bands are themselves narrower and the batch risk is unchanged in absolute terms.

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and quantile; the binding cases:

| check | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 at +2 | 372+324 = 696 | **709** | ✓ ≥ |
| cases lo10 at +2 | 456+446 = 902 | **904** | ✓ ≥ |
| cases median at +2 | 464+458 = 922 | **922** | ✓ = |
| cases hi10 at +2 | 473+471 = 944 | **943** | ✓ ≤ |
| cases hi50 at +2 | 513+535 = 1,048 | **1,038** | ✓ ≤ |
| cases lo90 at +3 | 696+277 = 973 | **991** | ✓ ≥ |
| cases lo10 at +3 | 902+434 = 1,336 | **1,339** | ✓ ≥ |
| cases hi10 at +3 | 944+470 = 1,414 | **1,411** | ✓ ≤ |
| cases lo90 at +4 | 973+234 = 1,207 | **1,222** | ✓ ≥ |
| cases lo10 at +4 | 1,336+421 = 1,757 | **1,761** | ✓ ≥ |
| cases median at +4 | 464+458+451+442 = 1,815 | **1,815** | ✓ = |
| cases hi10 at +4 | 1,414+466 = 1,880 | **1,876** | ✓ ≤ |
| cases hi90 at +4 | 619+704+813+942 = 3,078 | **2,973** | ✓ ≤ |
| deaths lo90 at +2 | 190+165 = 355 | **361** | ✓ ≥ |
| deaths lo10 at +2 | 238+231 = 469 | **470** | ✓ ≥ |
| deaths hi10 at +2 | 247+245 = 492 | **492** | ✓ ≤ (equal) |
| deaths hi90 at +2 | 330+374 = 704 | **689** | ✓ ≤ |
| deaths lo10 at +3 | 469+226 = 695 | **696** | ✓ ≥ |
| deaths hi10 at +3 | 492+245 = 737 | **736** | ✓ ≤ |
| deaths lo10 at +4 | 695+220 = 915 | **916** | ✓ ≥ |
| deaths hi10 at +4 | 737+244 = 981 | **980** | ✓ ≤ |
| deaths hi90 at +4 | 330+374+433+502 = 1,639 | **1,584** | ✓ ≤ |

The margin is 1–3 units at the inner quantiles and 6–105 at the outer ones — the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend.

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (12,366 + 372 = 12,738 … 12,366 + 619 = 12,985; 6,082 + 190 = 6,272 … 6,082 + 330 = 6,412).

### 7.3 Deaths — lognormal part plus a smaller harmonisation point mass

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = **0.055 (+1), 0.065, 0.075, 0.085 (+4)** for `new`, and 0.055, 0.060, 0.065, 0.070 for the `cumulative` increment (the CFR error averages across weeks). **Cut from 0.062/0.072/0.082/0.092.** The reason is that my chosen marginal of ≈52.1% now sits in the middle of a 1.5-point pooled band (51.4–52.9%) rather than, as last round, 1.5 points above the top of a 2.9-point band; the weekly sequence 50.6, 49.8, 54.1, 52.6, 52.1 has a spread of about ±2 points around 52, which ±1.645×0.055×1.10 = ±9.95% in logs reproduces. The resulting 90% range on the +1 marginal is roughly **0.472–0.576** around 0.522 — covering the realised nine-day 0.508 and the trailing-21 0.529 — and about **0.33–0.80** at +4.

Combined base σ for deaths `new` = √(σ_case,k² + σ_CFR,k²): √(0.014875+0.003025) = √0.017900 = 0.133791 (+1); √(0.036550+0.004225) = √0.040775 = 0.201929 (+2); √(0.072675+0.005625) = √0.078300 = 0.279821 (+3); √(0.123250+0.007225) = √0.130475 = 0.361213 (+4). For the cumulative increment: 0.133791 (+1); √(0.021024+0.003600) = √0.024624 = 0.156921 (+2); √(0.032527+0.004225) = √0.036752 = 0.191708 (+3); √(0.047865+0.004900) = √0.052765 = 0.229706 (+4). Then ×1.10 (σ_lo) and ×1.21 (σ_hi):

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.147170 / 0.161887 | 0.222122 / 0.244334 | 0.307803 / 0.338583 | 0.397334 / 0.437068 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.147170 / 0.161887 | 0.172613 / 0.189874 | 0.210879 / 0.231967 | 0.252677 / 0.277944 |

Worked example (deaths `new` +1, m = 242): lo90 = 242 × exp(−1.6449 × 0.147170) = 242 × exp(−0.242104) = 242 × 0.784985 = 190.0 → **190**; lo50 = 242 × exp(−0.099266) = 242 × 0.905503 = 219.1 → **219**; hi50 = 242 × exp(0.109193) = 242 × 1.115378 = 269.9 → **270**; hi80 = 242 × exp(0.207475) = 242 × 1.230562 = 297.8 → **298**; strict lognormal hi90 = 242 × exp(0.266288) = 242 × 1.305118 = 315.8 → 316.

**The harmonisation point mass, reduced again, and now dominated by the generic bump.** On top of the lognormal I mix in a discrete jump of **+280 confirmed deaths**, representing re-application of the Ituri data-harmonisation of 29 October (printed Ituri death step 3,436 → 3,750; sized at 280 to allow for a partial or phased re-application). **I cut the total probability from 0.05 to 0.04 across the window**, because the step has stayed withdrawn for thirty reporting days and the consolidated feed shows no new conflict after 2026-11-06. Per horizon: **p₁ = p₂ = p₃ = p₄ = 0.01**; the cumulative-increment rows use the running sums 0.01, 0.02, 0.03, 0.04.

At p = 0.01 the mixture's 95th percentile is **below** the generic-bump value at every horizon, so the bump governs and the point mass is fully absorbed inside it. Solving P(X > x) = 0.05 for the mixture by hand gives, for `new`: +1, P(L > x) = (0.05 − 0.01)/0.99 = 0.040404 → z = 1.7466 → x = 242 × exp(1.7466 × 0.161887) = 242 × 1.326779 = **321**, against the bumped 316 × 1.045 = **330**; +2, 238 × exp(1.7466 × 0.244334) = 238 × 1.532165 = **365**, against 356 × 1.05 = **374**; +3, with ln(150/235) = −0.448566 → z = −1.4573 → P(L > 150) = 0.9275, so P(L>x) = (0.05 − 0.009275)/0.99 = 0.041136 → z = 1.7384 → x = 235 × exp(0.588551) = **423**, against 410 × 1.055 = **433**; +4, with ln(220/231) = −0.048790 → z = −0.1228 → P(L > 220) = 0.5489, so P(L>x) = (0.05 − 0.005489)/0.99 = 0.044960 → z = 1.6951 → x = 231 × exp(0.740870) = **485**, against 474 × 1.06 = **502**. The same holds for the cumulative increments: +2 mixture 678 vs bumped **689**; +3 mixture 1,064 vs bumped **1,105**; +4 mixture 1,507 vs bumped **1,584**. **I take the larger construction at each cell, i.e. the generic bump throughout.** The visible consequence is that the hi80→hi90 gap on the death rows (298 → 330 at +1) is now of the same relative size as on the case rows, where two rounds ago it was conspicuously larger — the correct response to thirty clean days.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **49.24%–49.38%**; +2 **49.28%–49.57%**; +3 **49.32%–49.77%**; +4 **49.35%–49.98%**. The whole grid sits within about 0.8 points of the anchor's 49.18%, below every pooled marginal measured this round (51.4–52.9%) and far below the 64.00% resolved-outcome ratio. Mismatched corners (low deaths with high cases → ~44%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **247 → 380 → 536 → 708**; `cumulative` increment **247 → 584 → 1,083 → 1,751**. As fractions of the median: `new` 0.53 → 0.83 → 1.19 → 1.60; `cumulative` increment 0.53 → 0.63 → 0.79 → 0.96. Deaths, 90% `new` widths: **140 → 209 → 291 → 382**; as fractions of the median 0.58 → 0.88 → 1.24 → 1.65.

- **Cases are narrower than last round at every horizon** (0.53 vs 0.65 at +1; 1.60 vs 1.80 at +4), because σ_L fell 0.070 → 0.045 and σ_obs fell 0.095 → 0.075 while σ_r fell only 0.092 → 0.085. That is the right response to three things that all happened at once: the anchor week reconciled exactly on three channels for the first time, the +1 window is a clean seven days instead of a nine-day bridge, and my median now sits inside the range of the backward estimators instead of below all of them. It is **not** a claim that the outbreak is better understood — it is a claim that the *measurement* at the anchor is unusually clean.
- **+1 is the tightest** because most confirmations landing in the next seven days come from infections that have already occurred, because the window is a whole week with no weekday imbalance, and because the realised weekly scatter of this series is 4.4%. It is not tighter still because ~234 Ituri samples were untested at the anchor, because laboratory and transport disruptions in four provinces can shift counts by a day or two, and because a single batch day can add 40 cases.
- **Deaths are relatively wider than cases at +1** (0.58 vs 0.53) because of σ_CFR and the hi90 bump; the lognormal-only death width at +1 is 0.52, essentially the same as cases.
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε.** The honest disagreement is about the *sustained* rate: 0.985 (21-day block step) against 1.057 (last weekly step), and underneath it Ituri at 0.941/week against North Kivu at 1.017–1.067/week. Four weeks of that disagreement is a factor of (1.057/0.985)⁴ = 1.33; my +4 `new` 90% band spans a factor of 942/234 = **4.03** once observation noise and the discrete-event bump are added.

## 8. Scoring the previous round

`forecasts/numbers/2026-11-24.csv` was issued from anchor **2026-11-20 (11,762 / 5,775)** with horizon +1 = **2026-11-29** over 9 days (11-21…11-29). **That horizon has now fully resolved**, and so has the first part of +2.

| target | prior quantiles (+1, 9 d) | realised | verdict |
|---|---|---|---|
| DRC new cases, 11-21→11-29 | median **510**; 50% band 456–576; 90% band 389–721; hi60 594, hi70 615 | **604** | **+18.4% above the median**, at about the **82nd percentile** — inside the 70% and 90% bands, outside the 60% band |
| DRC new deaths, 11-21→11-29 | median **286**; 50% band 254–326; 90% band 213–413; hi20 301, hi30 308 | **307** | **+7.3% above the median**, at about the **64th percentile** — comfortably inside the central 30% band |
| DRC cumulative cases at 11-29 | median **12,272**; 90% band 12,151–12,483 | **12,366** | inside; +0.77% on the median |
| DRC cumulative deaths at 11-29 | median **6,061**; 90% band 5,988–6,188 | **6,082** | inside; +0.35% on the median |
| Marginal CFR call (0.5608 at +1) | — | 307/604 = **50.83%** | **5.2 points too high** — the opposite error to the two rounds before, and the larger of the two |
| Base weekly level (420) | — | realised Sunday week **480**, trailing-14 rate **467** | **12.5% too low** |
| Sustained weekly factor (0.9387) | — | realised step 454 → 480 = **1.057**; eight-week fit **0.9936** | **far too steep**; no estimator now sits below 0.985 |
| Harmonisation point mass (+280 at p = 0.05) | — | step **did not recur**; no new conflict after 11-06 | **correctly kept out of the median; probability cut again** |

**Verdict: a clear directional miss on cases, a near-miss on deaths, and both errors came from over-reacting to two days.** The case median was 18% low and the death median 7% high, which means the *ratio* error (−5.2 points of CFR) partly cancelled the level error in the death row — a coincidence, not a success.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 central; 09-15 high ~22%; 09-22 high ~17%; 09-29 low ~22%; 10-06 central; 10-13 low ~17%; 10-20 cases near-exact, deaths low ~15–20%; 10-27 central; 11-03 high ~10% cases / ~17% deaths; 11-10 low ~4% cases / ~13% deaths; 11-17 near-exact (+0.7% cases, +4.2% deaths); **11-24 low ~18% cases, high ~7% deaths**. Of seventeen scored rounds, eight low, five high, four central — still no systematic directional bias, but the two recurrent failure modes are unchanged: **lagging a genuine regime change by one round** and **over-reacting to a single short window that looks like one**. The 11-24 round was the second instance of the second failure mode in six weeks.

**What I changed as a result.**
- **Raised the base level 420 → 470** (+11.9%), back inside the range of the backward estimators (458.5–480) and to the eight-week mean.
- **Flattened the sustained weekly case factor 0.9387 → 0.98476** and the death factor 0.9371 → 0.98461.
- **Cut the marginal CFR 0.560 → ≈0.521**, to the centre of the pooled band rather than above it. I keep the structural post-mortem/treatment-centre decomposition (§6.2) because it reconciles exactly with the series (157 + 93 = 250), but I now blend it 50/50 with a level route and shade toward the most recently resolved observation instead of away from it.
- **Adopted a standing rule against short-window turn calls:** *do not move the base level by more than ~5% on fewer than five reporting days of evidence, and never below the lowest backward block estimator, unless an independent source confirms.* Last round violated both halves; this round the level sits inside the estimator range and the median factor sits within 1.5 points of the slowest-declining block step.
- **Narrowed σ_L (0.070 → 0.045) and σ_obs (0.095 → 0.075)** on the strength of the first exactly-reconciling week of the series, the clean 7-day +1 window and the 4.4% eight-week residual sd, while cutting σ_r only 0.092 → 0.085 because the *provincial* uncertainty is real and growing.
- **Rebuilt the provincial decomposition around the Ituri/North Kivu crossover**, which last round's Friday-aligned weeks obscured: North Kivu is now the majority contributor (53.1%) and its trajectory, not Ituri's, drives the national rate.
- **Retired the within-week daily log-linear fit** as a level estimator. It produced 346/week last round and 425/week this round and was badly wrong both times, for the same reason both times: it terminates on a low-throughput weekend day.
- **Cut the harmonisation point mass** from p = 0.05 to **p = 0.04**, and documented that at p = 0.01 per horizon it is entirely absorbed inside the generic hi90 bump.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul, 3 Oct and 2 Nov; consolidated totals absorbed every gap, so gaps shift timing not level. **There has been no gap since 2 November**, and the anchor week 11-23…11-29 is complete.
- **12,366 / 6,082 belongs to reporting day 2026-11-29**, verified three ways (CSV row; metadata `github` latest values and the `insp_fallback` pointer to SitRep N°199; the N°199 narrative's 48 new cases and 26 new deaths against the 11-28 cumulative, with the printed CFR of 49.2% matching 6,082/12,366 = 49.183%).
- **The anchor week reconciles exactly on all three channels on all nine published days.** Nothing in this round rests on an imputed day. The only internal inconsistencies are in the *printed positivity percentages* on four days (§3), which I do not use.
- **The +1 window is a clean seven days.** No bridge scaling, no weekday adjustment, and the bridge-length component of σ is removed.
- **The 29 October Ituri death harmonisation is treated as rejected.** The series governs; 2026-10-30 remains 5,058. The probability that the ≈+280 step returns is carried explicitly in §7.3 at 0.04 and is absorbed inside the hi90 bump, not in the median.
- **The 11-19/11-20 trough is treated as a reporting artefact, now confirmed by nine subsequent days.** The level and rate are set from the eight-week Sunday series, not from any sub-week window.
- **Testing volume is treated as falling while yield rises.** 605.6 → 524.1 samples/day week on week (−13.5%) with aggregate positivity 10.71% → 13.08% and counts 454 → 480. Under my positivity rule both conditions for an informative signal hold and it points mildly upward. If volume falls much further — the Haut-Uélé 3-of-13 laboratory base, the Tshopo transport failure and the Bas-Uélé non-conformity rate are all live risks — reported counts will fall with it for reasons unrelated to transmission; that risk is in σ_obs and is the main reason scenario A retains a 0.32 weight.
- **The marginal-CFR level is a reported-series phenomenon**, driven by the degree of post-mortem ascertainment, the lag between confirmation and death, and the state of the care pipeline — not by an inference about true lethality. I forecast reported counts only.
- All eight provinces continue to be counted inside the national total as at the anchor; Nord-Ubangi, Bas-Uélé, Sud-Ubangi and Sud-Kivu together contributed **zero** confirmations in the anchor week and are carried at ~1/week.
- Control and follow-up re-samplings continue to be excluded from "new confirmed cases" (the laboratory record reports new samples, control re-samples and post-mortem samples separately, with different positivity, on most days of the window).
- 2026-10-07 and 2026-10-08 remain blank in the series; their contribution is fully captured by the 10-09 cumulative, and they lie outside every window used to set the base level or the CFR.
- **No pharmaceutical intervention capable of bending the national curve operates inside the window.** The pharmaceutical material I read this run is the treatment- and isolation-capacity record: 890 of 1,792 beds occupied nationally (49.7%) across 90 reporting facilities as of 7 November 2026, occupancy 8.8%–79.4% across provinces, North Kivu's dedicated beds close to saturation with a substantial share of patients managed outside them, and Bas-Uélé without a functional centre. Treatment and isolation capacity affects where patients are cared for and how deaths are classified; at these levels it does not change the number of *confirmations* reported nationally inside four weeks. A treatment-centre-based clinical programme recorded in the repository extended its geography from Ituri to Beni (North Kivu) as of 15 November 2026 — a fact I take from the record's `location` field alone, with no clinical, protocol or design content — and is too recent and too localised to show in a national marginal CFR that has sat at 50–54% for five weeks. I record a **null measurable effect on reported counts within the window** — not an assumption that such interventions are absent or ineffective, only that the evidence in the sources I read does not support a measurable effect at these horizons.
- **Non-pharmaceutical effects are supported, mixed in sign, and already embedded in the observed data.** Working downward: Ituri's six-week decline from 266 to 185/week; all 15 Ituri laboratories operational again by 11-28; traveller screening at ~97% of several hundred thousand daily passages; the periphery at zero. Working upward: North Kivu's two-week rise and the newly affected Kibirizi zone; ~234 Ituri samples untested at the week's close; Haut-Uélé operating 3 of 13 laboratories; Tshopo's sample-transport circuit withdrawn on 11-22 and 11-23; a 52% sample non-conformity rate in Bas-Uélé on 11-26; two Ituri laboratories suspended for security on 11-25; post-mortem ascertainment failing completely at Haut-Uélé's crossings on 11-29 and alert referral at crossings running at 0–50% on most days. I do not credit or debit any of these a second time on top of the observed data; together they are why my median is a *flat-to-slightly-declining* path rather than either a turn or a rise.
- The medevacked cases in Europe (France, the United Kingdom) and the Kenyan and Nigerian importations stay excluded from the DRC series.

## 10. Where the data were too thin for a defensible forecast

- **Whether North Kivu's rise continues.** This is now the whole forecast. NK went 169 → 227 → 255 and is 53.1% of national confirmations; its six-week geometric rate is 1.067/week but its rate from the October peak is only 1.017/week, and its weekly history swings ±25–45%. I carry 1.04 → 1.01 from a base of 240. If 255 is the true level and 1.06/week is the true rate, my +4 is about 20% low; if the last two weeks were a rebound from a trough, my +4 is about 10% high. σ_r = 0.085 is sized to say so.
- **Whether Ituri's decline continues.** Six weeks at 0.9413/week is the most consistent trend in the data, but it stalled once already (220 → 227) and the anchor week's Ituri figure is pulled down by a 16-case Sunday. I carry 0.95 and can defend neither 0.93 nor 0.97 against it.
- **The 11-26 day of 87 cases (54 in North Kivu) on 750 samples.** It has a partial batch signature, like 11-17's 109, but I cannot verify it. If it is genuine, my North Kivu base of 240 is 6% low.
- **The printed positivity percentages.** Four of nine days do not reconcile with their own printed sample counts (§3). I use counts and aggregate volumes only. If the true denominators are those implied by the printed percentages, the week's volume was closer to 4,300 than 3,669 and the volume-versus-yield argument of §4.2 weakens considerably.
- **The marginal CFR.** I forecast 52.1% when the pooled windows read 51.4–52.9% and the most recently resolved nine-day window read 50.8%. The structural argument (a 32.7% post-mortem share plus a one-to-two-week treatment-centre lag on a flat case curve) supports flatness; the *level* is a judgement within about ±2 points, and σ_CFR of 0.055–0.085 is what I can defend.
- **Haut-Uélé.** 35 → 27 → 30 per week with only 3 of its 13 laboratories operating. The reported level is as much a function of laboratory coverage as of transmission; I carry 30 → 27 and that is a guess.
- **Tshopo.** 10, 1, 10 over three weeks with the dedicated sample-transport vehicle withdrawn on two of them. I carry 7–8/week; that is a guess within a factor of two.
- **The isolation column break on 11-23** (2,124 → 1,161). I cannot tell from the repository whether this is a definitional change, a clean-up or a reporting change, and I forecast nothing from it.
- **Care-capacity data are three weeks stale.** The most recent bed figures in the repo are dated 7 November. Bed occupancy has been a useful leading indicator in previous rounds (it flagged the North Kivu surge in mid-November), and I have none for the anchor week.
- **No independent cross-check exists after 15 November.** The newest WHO AFRO file in the repo is dated 2026-11-15 and the newest Africa CDC sitrep 2026-11-17. Everything in the last two weeks rests on INSP alone.
- **Whether the Ituri death harmonisation returns.** Still the largest single discrete risk, now much reduced. I chose p = 0.04 over four weeks and a size of 280. I can defend the order of magnitude and not the number.
- **Sub-national forecasts.** The provincial decomposition builds the national path; no sub-national number is published in the CSV.
- **Suspected and probable cases.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.
- **True incidence and true CFR.** With 32.7% of confirmations arriving post-mortem, post-mortem swabbing failing completely at some crossings, alert referral at 0–50% on most days, a 52% sample non-conformity rate in one province and a third of North Kivu's patients managed outside dedicated centres, reported counts remain a lower bound on infections, and the reported CFR (49.18% cumulative; 64.00% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values are non-negative integers.
- `new` at **+1 covers the 7 days** 2026-11-30 … 2026-12-06 (`days_from_anchor` = 7); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 14 / 21 / 28). No window is shorter or longer than a week this round.
- Cumulative quantiles ≥ anchor (12,366 cases, 6,082 deaths) at every quantile and horizon — the minima are 12,738 and 6,272 — and non-decreasing across horizons at every one of the 19 quantiles, checked column by column (cases lo90 12,738 ≤ 13,075 ≤ 13,357 ≤ 13,588; cases lo10 12,822 ≤ 13,270 ≤ 13,705 ≤ 14,127; cases median 12,830 ≤ 13,288 ≤ 13,739 ≤ 14,181; cases hi80 12,927 ≤ 13,520 ≤ 14,182 ≤ 14,914; cases hi90 12,985 ≤ 13,659 ≤ 14,440 ≤ 15,339; deaths lo90 6,272 ≤ 6,443 ≤ 6,587 ≤ 6,706; deaths median 6,324 ≤ 6,562 ≤ 6,797 ≤ 7,028; deaths hi90 6,412 ≤ 6,771 ≤ 7,187 ≤ 7,666).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 12,366+372 = 12,738 … 12,366+619 = 12,985; deaths 6,082+190 = 6,272 … 6,082+330 = 6,412.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 data rows; header matches the specification exactly; `country` = DRC on every row; `forecast_date` = 2026-12-01 and `anchor_date` = 2026-11-29 on every row.
- No file from a previous round was overwritten: `forecasts/numbers/2026-12-01.csv` and `reasoning/2026-12-01_numbers-forecast.md` are new paths.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or one of the four `data/*-summaries/` JSON records listed in §1, each of which was read this run. All arithmetic in §3–§7 was done by hand and is shown; no script was written or run.
