# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo

**forecast_date:** 2026-10-06 (from the pipeline runtime contract)
**Information cutoff:** 2026-10-06T06:00Z
**Output CSV:** `forecasts/numbers/2026-10-06.csv` (first run for this date — no `_v*` suffix)
**Scope:** DRC only. 16 rows = metric {cases, deaths} × type {new, cumulative} × horizon {+1…+4}.
**Quantity forecast:** reported **laboratory-confirmed** cases and confirmed deaths, i.e. `national_cumulative_confirmed_cases` and `national_cumulative_confirmed_deaths` in `data/processed/DRC_numerical_data_daily.csv`. Suspected and probable cases are excluded. This is a forecast of *reported counts only* — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline.** The three-week decline that drove my last two rounds has **stopped and partially reversed**. Reported confirmed cases per Sunday-week ran 586 → 572 → 475 → 383 and are now running at **≈452** for the week ending 2026-10-04 (326 observed Mon–Fri plus an estimated weekend). The matched Monday–Friday window is **256 → 326, a 27% rise**. Critically this is **not** a testing artefact in the usual direction: national samples analysed *fell* ~6% week-on-week while pooled positivity *rose* from 12.3% to 16.7% (20.4% on 2 October). The rise is broad — Ituri Mon–Fri 151 → 188, North Kivu 81 → 116 with a newly affected health zone (Alimbongo) and ten zones reporting on 2 October — and the Mandima flare that dominated last round has in fact *decelerated*. I therefore abandon the declining median and carry a **near-plateau** path: weekly ratios ≈1.01, 0.99, 0.97, 0.96 (four-week geometric **0.985**), which is deliberately *between* the one-week 1.18 and the log-linear 0.912, because my worst errors in ten rounds have all come from extrapolating the most recent week's direction. Deaths are carried at a marginal CFR of **0.490 rising to 0.496**, a touch below the latest weeks because North Kivu's rising share (CFR ~60%) is offset by Ituri's easing marginal (~46%) and by the lag effect of a rising case curve. Bands are **materially wider than last round** at every horizon, because the direction of the curve is now genuinely contested.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases and deaths, 2026-05-14 → **2026-10-02**. Every day 2026-08-20 → 2026-10-02 is present for both cases and deaths. Last row `DRC,2026-10-02,8442,4080,2213,,,846,` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. The GitHub confirmed-case and confirmed-death feeds both run to **2026-10-02** with `latest_value` **8442** and **4080** (ll. 14–15, 24–25), matching the CSV. `insp_fallback` for 2026-10-01 → SitRep **N°141** (`insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`) with `grid_indicators_found` for confirmed cases and deaths. The `national_cumulative_recovered_cases` parse failures of 09-23/24/25 flagged last round have been **corrected** in this pull (1966 / 2001 / 2033), as has the missing 2026-09-16 death cell (now 3,605) |
| `data/spread-summaries/screened_reports.json` | Newest documents in repo (ll. 1412–1466): **INSP through reporting day 2026-10-01** (`2026-10-01_n141_INSP_report.pdf`, screened 2026-10-05) and **Africa CDC through 2026-10-02** (screened 2026-10-06) |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 945 ff., narrative at l. 953) with the daily provincial split for SitReps **N°136 → N°141** (reporting days 27 September – 2 October); Ituri (l. 1898), North Kivu (l. 5832), Mandima (l. 15401), Bunia (l. 4087), Rwampara (l. 3339), Mongbwalu (l. 2611), Nizi (l. 8275), Butembo (l. 6420), Katwa (l. 7066), Nyankunde (l. 4899), Bambu (l. 7652). Newest WHO weekly remains **external situation report 19, data as of 2026-09-20** |
| `data/npi-summaries/npi_summary.json` | **Laboratory volume and positivity, national and by province, 27 September – 2 October (l. 3501)** — the single most important new evidence; alerts and verification (l. 823); contact follow-up (l. 1835); safe burials and post-mortem swabs in Ituri (l. 2693); isolation-bed occupancy (l. 5720); ring/household decontamination in North Kivu (l. 8615); community engagement in Ituri (l. 10021); points of entry (l. 7391) |
| `data/context-summaries/context_summary.json` | INSP key messages 28 September – 2 October (l. 21259); North Kivu IPC coverage and community refusals (ll. 9414, 17763, 19557); North Kivu lethality (l. 18781); North Kivu community-alert capture (l. 23513); Beni morgue incident (l. 28166); Fluvial Corridor preparedness (l. 31132); Dungu / South Sudan cross-border (l. 32206); contact-follow-up reporting consistency (l. 32039) |
| `data/pharma-summaries/pharma_summary.json` | Treatment-centre admissions and occupancy (l. 2245); Bas-Uélé CTE and ambulance gap (l. 6749); **ERVEBO front-line-worker / compassionate vaccination status and totals (l. 7216)**; Tshopo CTE works (ll. 7870, 8012) |
| `reasoning/2026-09-29_numbers-forecast.md` + `forecasts/numbers/2026-09-29.csv` | My previous round, used as a prior and scored in §8 |

Latest authoritative report in repo: **INSP SitRep N°141, reporting day 2026-10-02**. Latest WHO weekly: **SR19, data as of 2026-09-20**. Latest Africa CDC: **2026-10-02**.

**Safety boundary.** I used only population-level surveillance aggregates — counts, positivity percentages, alert volumes, follow-up and burial coverage rates, bed occupancy, vaccination head-counts — and the high-level statement that no pharmaceutical intervention capable of bending the national curve is in force. I did not retrieve, restate, transform or reconstruct any laboratory, sampling, diagnostic, clinical-treatment, dosing or trial-protocol detail; where repository sources mixed such material with surveillance content I used only the surveillance aggregate.

## 2. Frame

**Day-of-week.** 2026-01-01 is a Thursday (2024-01-01 Monday; 2024 leap → 2025-01-01 Wednesday; → 2026-01-01 Thursday). Day-of-year for 2026-10-02 = 31+28+31+30+31+30+31+31+30+2 = 275; (275−1) mod 7 = 274 mod 7 = 1; Thu+1 = **Friday**. doy(10-04) = 277; 276 mod 7 = 3; Thu+3 = **Sunday** ✓. doy(11-01) = 305; 304 mod 7 = 3 → **Sunday** ✓, so 10-11, 10-18, 10-25, 11-01 are all Sundays, exactly as the runtime contract states.

*Noted discrepancy:* the contract labels `forecast_date` 2026-10-06 "(a Monday)"; by this calendar doy(10-06) = 279, 278 mod 7 = 5, Thu+5 = **Tuesday** (consistent with last round, which verified 2026-09-29 as a Tuesday). The label does not change anything: the first four Sundays strictly after 2026-10-06 are 10-11, 10-18, 10-25 and 11-01 on either reading, and I use the contract's horizon dates.

**Anchor.** `anchor_date` = **2026-10-02**, the latest date on or before the cutoff on which the DRC series reports cumulative confirmed cases or deaths. Anchors: **8,442 confirmed cases** and **4,080 confirmed deaths**.

The CSV is *not* behind the newest screened sitrep: the last CSV row (10-02) and the newest INSP report in the repo (N°141, reporting day 10-02, Africa CDC echo screened 10-06) are the same day. Cross-check against the narrative (`spread_summary.json` l. 953): SitRep N°141 records **66 new confirmed cases** and **38 confirmed deaths of the day**; 8,376 + 66 = **8,442** ✓ and 4,042 + 38 = **4,080** ✓. Reported cumulative CFR 4,080/8,442 = **48.33%**, matching the "48.3%" INSP prints.

**Horizons.**

| horizon | horizon_date | days_from_anchor | what `new` covers |
|---|---|---|---|
| +1 | 2026-10-11 | **9** | 10-03 … 10-11 inclusive — a **bridging interval of 9 days**: Sat 10-03 + Sun 10-04 (which close the current, partly observed reporting week) plus the complete week 10-05…10-11 |
| +2 | 2026-10-18 | 16 | the 7 days 10-12 … 10-18 |
| +3 | 2026-10-25 | 23 | the 7 days 10-19 … 10-25 |
| +4 | 2026-11-01 | 30 | the 7 days 10-26 … 11-01 |

`cumulative` = the reported cumulative count on `horizon_date`.

## 3. Pipeline closure and provincial reconciliation

Every day 2026-09-27 → 2026-10-02 is present in the CSV with a matching INSP narrative (`spread_summary.json` l. 953).

| day | SitRep | cum. cases | new | Ituri | N. Kivu | H.-Uélé | Tshopo | cum. deaths | new (community + intra-CTE) |
|---|---|---|---|---|---|---|---|---|---|
| 09-27 (Sun) | N°136 | 8,116 | 49 | 27 | 18 | 4 | 0 | 3,924 | 23 (18+5) |
| 09-28 (Mon) | N°137 | 8,171 | 55 | 36 | 12 | 5 | 2 | 3,954 | 30 (17+13) |
| 09-29 | N°138 | 8,224 | 53 | 32 | 17 | 4 | 0 | 3,982 | 28 (22+6) |
| 09-30 | N°139 | 8,300 | 76 | 43 | 31 | 2 | 0 | 4,018 | 36 (28+8) |
| 10-01 | N°140 | 8,376 | 76 | 49 | 23 | 3 | 1 | 4,042 | 24 (19+5) |
| 10-02 (Fri) | N°141 | 8,442 | 66 | 28 | 33 | 3 | 2 | 4,080 | 38 (22+16) |

Every daily split sums to its national total (09-27: 27+18+4 = 49 ✓; 09-30: 43+31+2 = 76 ✓; 10-01: 49+23+3+1 = 76 ✓; 10-02: 28+33+3+2 = 66 ✓). Six-day totals: cases 49+55+53+76+76+66 = **375**, and 8,442 − 8,067 = **375** ✓ exact. Deaths 23+30+28+36+24+38 = **179**, and 4,080 − 3,901 = **179** ✓ exact.

Provincial six-day totals 09-27…10-02: Ituri 27+36+32+43+49+28 = **215**; North Kivu 18+12+17+31+23+33 = **134**; Haut-Uélé 4+5+4+2+3+3 = **21**; Tshopo 0+2+0+0+1+2 = **5**. Sum 215+134+21+5 = **375** ✓.

Cross-checked against the cumulative provincial totals INSP prints: Ituri **6,370** cases and **2,933** deaths on 02 October (`spread_summary.json` l. 1906) and 6,155 + 215 = 6,370 ✓, 2,834 + 99 = 2,933 ✓; North Kivu **1,657** cases and **979** deaths (l. 5840) and 1,523 + 134 = 1,657 ✓, 906 + 73 = 979 ✓. Provincial six-day deaths therefore: Ituri **99**, North Kivu **73**, remainder **7**; 99 + 73 + 7 = 179 ✓.

Health-zone detail reconciles too: on 10-02 North Kivu's 33 cases split Beni 9, Katwa 8, **Alimbongo 4 (newly affected)**, Mabalako 3, Butembo/Kalunguta/Kayna 2 each, Kyondo/Lubero/Musienene 1 each = 33 ✓ (l. 5840); Ituri's 28 split Rwampara 7, Bunia 5, Mandima 4, Nia-Nia 4, Komanda 3, Bambu/Lita/Mongbwalu/Nizi/Nyankunde 1 each = 28 ✓ (l. 1906). The national affected-health-zone counter moves **63 of 167 → 64 of 167** on 10-02 on Alimbongo's account.

WHO SR19 (data to 09-20) is unchanged from last round and still reproduces my weekly decomposition exactly (national 21-day total 1,633 = my 586+572+475); there is no SR20 in the repo, so no newer independent weekly cross-check exists for the period that matters here.

## 4. Reporting artefacts identified and how they were handled

**4.1 The current reporting week is 5/7 observed.** 10-02 is a Friday, so the week ending Sunday 2026-10-04 is observed only Monday–Friday (**326 cases, 156 deaths**). I never compare that partial against a full week; it is compared only against **matched Monday–Friday** windows.

**4.2 Weekend (Sat+Sun) factor, estimated on four complete weeks.** Mon–Fri and Sat+Sun splits, all derived from the CSV:

| week ending | total | Mon–Fri | Sat+Sun | weekend ÷ Mon–Fri |
|---|---|---|---|---|
| 09-06 | 586 | 6,522−6,100 = **422** | 164 | 0.389 |
| 09-13 | 572 | 7,113−6,686 = **427** | 145 | 0.340 |
| 09-20 | 475 | 7,614−7,258 = **356** | 119 | 0.334 |
| 09-27 | 383 | 7,989−7,733 = **256** | 127 | 0.496 |
| 10-04 | ? | 8,442−8,116 = **326** | ? | — |

Pooled ratio = 555/1,461 = **0.3799**. So **Sat 10-03 + Sun 10-04 ≈ 326 × 0.3799 = 124 cases**, and the week to 10-04 ≈ 326 + 124 = **450**. Two cross-checks: the trailing-7 at the anchor is 8,442 − 7,989 = **453**; and shifting that window two days later at a weekly rate near 1.0 leaves it essentially unchanged. **I adopt a week-to-10-04 level of 452** (midpoint of 450 and 453–455).
For deaths the pooled weekend ratio is 293/681 = **0.4303** → weekend ≈ 156 × 0.4303 = **67**, week to 10-04 ≈ **223**; trailing-7 deaths = 4,080 − 3,852 = **228**. **I adopt 225.**
*Calibration.* Last round the same family of estimators put the week to 09-27 at 380; realised **383** (0.8% low), and the round before at 470 against 475 (1.1% low). The weekly-level estimator has been within ~3% four rounds running. The two-day weekend estimate is noisier than last round's single-Sunday estimate (ratio range 0.334–0.496), which is one reason the +1 band is wider than last round's.

**4.3 The re-acceleration is NOT a testing artefact — the laboratory says the opposite.** From `npi_summary.json` l. 3501, national samples analysed and positives by day: 09-27 **270** (49 pos, 18.1%); 09-28 **380** (55, 14.5%); 09-29 **328** (53, 16.2%); 09-30 **474** (76, 16.0%); 10-01 **452** (76, 16.8%); 10-02 **323** (66, 20.4%).
- Matched **Mon–Fri**: 09-28…10-02 = **1,957 samples, 326 positives = 16.66%**; 09-21…09-25 = 384+328+453+446+474 = **2,085 samples, 256 positives = 12.28%**. **Volume down 6.1%, positivity up 4.4 points, confirmed cases up 27.3%.**
- *Ituri*: 137, 200, 175, 209, 291, 171 = **1,183 samples / 215 positives = 18.2%** over 09-27…10-02, against 116+172+190+257+202+315 = 1,252 samples / 185 positives = **14.8%** over 09-20…09-25. Volume −5.5%, positives +16%, positivity +3.4 points.
- *North Kivu*: 109, 140, 124, 230, 142, 116 = **861 samples / 134 positives = 15.6%**, against 229+180+130+162+218+135 = 1,054 samples / 104 positives = **9.9%**. Volume −18.3%, positives +28.8%, positivity +5.7 points; 10-02 alone was 33 positives on 116 samples (**28.4%**).
- In both major provinces the positives reconcile exactly with the reported confirmed cases (Ituri 215 = 215 ✓; North Kivu 134 = 134 ✓), so no laboratory batch is waiting to land.

Two readings are possible and both point the same way for *reported counts*: either incidence is genuinely rising, or testing has become the binding constraint while demand rises. The second reading implies **unmet testing demand**, i.e. confirmations pushed into the following days — an upside risk for the +1 window. Neither reading supports extrapolating the previous three weeks of decline.

**4.4 The detection funnel is expanding, not contracting.** Alerts notified (`npi_summary.json` l. 823): 1,812 (09-27), 2,621, 1,971, 2,688, 2,402, 2,340→2,493 (10-02); six-day mean **2,331/day** against ~2,112/day the previous week (**+10%**). Verification was near-total on five of six days (98.2%, 96.9%, 100%, 99.6%, 99.96%) with one shortfall on 09-30 (1,556 of 2,688 = 57.9%). Alerts up 10% while samples analysed fell 6% is itself consistent with a laboratory bottleneck rather than a surveillance collapse.

**4.5 Contact follow-up is stable-to-improving.** 75.x% (09-27), 82.0% (09-28, 24,717/30,159), 78.7% (09-29, 24,206/30,751), 80.6% (09-30, 26,089/32,363), 81.3% (10-01, 25,277/31,092), 73.1% (10-02, 23,876/32,654) (`npi_summary.json` l. 1835). Last round's deterioration to 74.7% has partly unwound. Note the **denominator is growing** (30,159 → 32,654 contacts under follow-up in five days), which is itself a transmission signal.

**4.6 North Kivu's community-alert capture improved sharply — part of its rise may be better ascertainment.** On 2 October, **466 of 650 expected community alerts (71.7%)** were notified in North Kivu (`context_summary.json` l. 23513), against the 17.6%–30.9% recorded on 20–21 September. Of North Kivu's 33 confirmations on 10-02, **16 were community deaths confirmed by post-mortem swab**. Better post-mortem ascertainment raises confirmed cases *and* confirmed deaths and also raises measured positivity. I cannot separate this from genuine transmission growth; I treat it as a reason the North Kivu rise is real **in the reported series** (which is what I forecast) while remaining agnostic about how much is true incidence. It is also a reason not to credit the full 1.38 provincial week-on-week ratio forward.

**4.7 Community post-mortem ascertainment remains the majority route, and Ituri swab coverage is unimproved.** Of the 179 confirmed deaths in the window, **128 (71.5%) were community deaths confirmed by post-mortem swab** and 51 intra-CTE (sum of the daily splits in §3). Ituri burials (`npi_summary.json` l. 2693): 60 of 87 alerts with 59 swabbed and **19 bodies unswabbed** (09-27); 58 of 82 (70.7%) on 09-28; 60 of 82 (73.2%) on 09-29; 54 of 76 (71.1%) on 09-30; 57 of 92 (62.0%) on 10-01; 49 of 69 (71.0%) on 10-02. Because a community post-mortem confirmation is simultaneously a new *case* and a new *death*, unswabbed bodies remove units from both series; the effect on reported counts is downward and on the marginal CFR roughly neutral.

**4.8 Last round's parse artefacts have been corrected.** `national_cumulative_recovered_cases` now reads 1,966 / 2,001 / 2,033 for 09-23/24/25 (monotonic) instead of 70 / 56 / 43, and the previously blank deaths cell for 2026-09-16 is populated (3,605). `national_suspected_cases_in_isolation` for 09-23/24/25 (893 / 848 / 828) no longer duplicates the samples-analysed figures. `national_cumulative_suspected_cases` remains empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11; neither is forecast.

**4.9 No dump or harmonisation in the window.** Nothing in `spread_summary.json` or `npi_summary.json` for 09-27 → 10-02 records a reclassification, backlog release or database integration; daily and provincial closure is exact; the last recorded laboratory backlog clearance is July. The precedent for a discrete release is 2026-07-22 (+369 confirmed cases, +236 deaths in one day); it is carried only in the upper tail.

**4.10 Three days of the +1 window have already happened but are unreported here.** The anchor is 10-02 and the forecast date is 10-06, so sitreps for reporting days 10-03, 10-04 and 10-05 exist in the world but are not in this repository and are outside the information cutoff in practice. I have no information on them. This is a real blind spot: a third of the +1 bridging window is already determined and unobserved, which argues for keeping the +1 band wide rather than treating +1 as nearly settled.

## 5. Case dynamics (arithmetic)

### 5.1 Sunday-ending national weekly confirmed cases

| week ending | cum. cases | weekly new | ratio vs previous |
|---|---|---|---|
| 08-16 | 5,021 | 640 | 1.137 ← peak week |
| 08-23 | 5,584 | 563 | 0.880 |
| 08-30 | 6,100 | 516 | 0.917 |
| 09-06 | 6,686 | 586 | 1.136 |
| 09-13 | 7,258 | 572 | 0.976 |
| 09-20 | 7,733 | **475** | 0.830 |
| 09-27 | 8,116 | **383** | 0.806 |
| 10-04 | *(8,566 est.)* | **≈452 est.** (326 observed Mon–Fri + 124) | **≈1.180** |

The load-bearing comparison, free of the weekend estimate, is the **matched Monday–Friday window**: 09-14…09-18 = 356; 09-21…09-25 = 256; **09-28…10-02 = 326**. Ratios **256/356 = 0.719** then **326/256 = 1.273**. Two-week geometric mean = (326/356)^(1/2) = **0.957**. On this matched measure the Mon–Fri level has fallen only 8.4% in a fortnight.

Trailing 7-day totals, day by day through the window: 395 (to 09-26), 383, 398, 404, 410, 430, **453 (to 10-02)** — a monotone rise of 18% in six days.

### 5.2 Top-down rate estimators (to the adopted level 452)

Log-linear fit to the last **five** weekly totals (586, 572, 475, 383, 452; x = 0…4). ln values 6.3733, 6.3491, 6.1633, 5.9481, 6.1136; mean 6.18948; Sxx = 10; Sxy = (−2)(0.18382)+(−1)(0.15962)+0+(1)(−0.24138)+(2)(−0.07588) = −0.92040; slope = **−0.09204** → **r = 0.9121**; fitted current level e^(6.37356 − 0.36816) = e^6.00540 = **406**.
Log-linear on the last **four** (572, 475, 383, 452; x = 0…3): mean 6.143525; Sxx = 5; Sxy = −0.46085; slope **−0.09217** → **r = 0.9120**; fitted current level e^(6.28178 − 0.27651) = **406**. The two fits agree to three decimals.
Geometric rates to the 452 level: two-week (452/475)^(1/2) = **0.975**; three-week (452/572)^(1/3) = **0.925**; four-week (452/586)^(1/4) = **0.937**; one-week 452/383 = **1.180**.
Matched Mon–Fri two-week: **0.957**.
Residual scatter about the five-week log-linear: residuals −0.0003, +0.0676, −0.0262, −0.1493, +0.1082; Σ² = 0.03926; ÷3 = 0.01309; σ ≈ **0.114** in logs. Week-to-week log-sd of the *ratio* itself over the last seven weeks is **0.148** — this series is genuinely volatile at weekly resolution.

So the top-down estimators now span **r ≈ 0.91–1.18**, a far wider and more contested range than last round's 0.80–0.92. The 21-day aggregate still falls: weeks to 09-20/09-27/10-04 = 475+383+452 = **1,310** against the preceding 21 days 516+586+572 = **1,674**, i.e. **−21.7%**.

### 5.3 Provincial decomposition — the rise is broad, and Mandima is no longer the story

Converting Mon–Fri to full weeks with the pooled factor 1/0.7247 = 1.3799:

| province | wk 09-13 | wk 09-20 | wk 09-27 | 5 d to 09-25 | **5 d to 10-02** | matched ratio | wk to 10-04 est. | cum. 10-02 |
|---|---|---|---|---|---|---|---|---|
| Ituri | 294 | 288 | 235 | 151 | **188** | **1.245** | ≈259 | 6,370 |
| North Kivu | 242 | 144 | 116 | 81 | **116** | **1.432** | ≈160 | 1,657 |
| Haut-Uélé | 28 | 30 | 24 | 17 | **17** | 1.000 | ≈23 | — |
| Tshopo | 6 | 11 | 4 | 4 | **5** | 1.250 | ≈7 | — |
| Bas-Uélé / S. Ubangi | 1 / 1 | 2 / 0 | 3 / 1 | 3 | **0** | — | ≈3 | — |
| **total** | **572** ✓ | **475** ✓ | **383** ✓ | **256** ✓ | **326** ✓ | **1.273** | **≈452** | **8,442** ✓ |

(Week-ending-09-27 provincial totals from the daily splits: Ituri 19+35+31+35+31+57+27 = 235; North Kivu 13+11+31+17+9+17+18 = 116; Haut-Uélé 24; Tshopo 4; Bas-Uélé 3; Sud Ubangi 1; sum 383 ✓.)

**Mandima has decelerated.** Cumulative confirmed cases (`spread_summary.json` l. 15401 plus last round's figures): 93 (09-25), 118 (09-26), 120 (09-27), 131 (09-28), 137 (09-29), 138 (09-30), 152 (10-01), **156 (10-02)**. Its six days 09-27→10-02 add **38** cases (6.3/day) against roughly **56** in the seven days to 09-26 (8.0/day). Mandima contributed only **4 of Ituri's 28** cases on 10-02. So the zone I built last round's upside around is cooling, and **the national rise is coming from elsewhere** — rest-of-Ituri Mon–Fri went from ~121 to ~152 (+26%) on the same arithmetic, and North Kivu from 81 to 116 (+43%).

**North Kivu is the new driver, and it is spreading.** On 10-02 it reported from **ten health zones** including the **newly affected Alimbongo** (4 cases, 2 deaths) and the Lubero-axis zones Kayna, Kyondo, Lubero and Musienene, alongside the established Beni / Mabalako / Butembo / Katwa foci. Supporting context: only **7 of 30 identified case households decontaminated** on 10-02 and no household received an IPC kit (`context_summary.json` l. 9414); **15 of 25 expected rings opened (60%)** on 10-02 (`npi_summary.json` l. 8615); a decontamination refusal at Katwa (l. 19557); a family attempting to remove a body by force from the Beni hospital morgue on 10-01 (l. 28166); and the province's cumulative CFR remains the highest at **59.1%** (979/1,657).

**Elsewhere:** Haut-Uélé is flat (17 → 17 Mon–Fri) with the Dungu/South Sudan border front still open; INSP records a **"lull" in Tshopo** on 30 September and 1 October (`context_summary.json` l. 21259); Bas-Uélé still has no standardised treatment centre or ambulance (`pharma_summary.json` l. 6749); Sud Ubangi notified nothing in the window but is flagged for Fluvial-Corridor preparedness (l. 31132).

### 5.4 Forward build and chosen central path

**Provincial build** from the week-to-10-04 estimates (Ituri 259, North Kivu 160, Haut-Uélé 23, Tshopo 7, others 3):
- **Ituri at 0.98, 0.96, 0.95, 0.94** → 254, 244, 232, 218. Its own estimators disagree: one-week 1.10, two-week (259/288)^½ = 0.948, four-week (259/349)^¼ = 0.928. I sit just below 1.0, i.e. nearer the multi-week estimators than the latest week, because Mandima — the specific engine of the last fortnight — is decelerating and because Ituri's isolation capacity is no longer saturated (bed occupancy 37–39% through the window, `npi_summary.json` l. 5720).
- **North Kivu at 1.08, 1.05, 1.02, 1.00** → 173, 182, 186, 186. Measured one-week is 1.38; its five-week history (203, 242, 144, 116, 160) has no trend and a mean of 173. I carry near-term momentum decaying to a plateau: a new health zone, four Lubero-axis zones active, ERVEBO front-line vaccination **not yet started** in the province, decontamination coverage 23–41% and documented refusals all argue against a turn inside four weeks; the measured 1.38 is not extrapolated because part of it is the step-change in community-alert capture (§4.6), which is a level effect, not a growth rate.
- **Haut-Uélé at ≈0.97** → 22, 22, 21, 20. **Tshopo** 6, 6, 5, 5 (INSP's "lull"). **Bas-Uélé + Sud Ubangi + residual** 3 each week.

Provincial build totals for the weeks ending 10-11 / 10-18 / 10-25 / 11-01:
254+173+22+6+3 = **458**; 244+182+22+6+3 = **457**; 232+186+21+5+3 = **447**; 218+186+20+5+3 = **432**.

**Top-down path** from level 452 at r = 1.00, 0.98, 0.96, 0.95: 452, 443, 425, 404.

**Blend** (simple average of the two, rounded): **455, 450, 436, 418**.
Implied weekly ratios against the 452 base: 455/452 = 1.007, 450/455 = 0.989, 436/450 = 0.969, 418/436 = 0.959; four-week geometric (418/452)^(1/4) = **0.981**.

**Convert the first step to the 9-day +1 window:** Sat 10-03 + Sun 10-04 (**124**, §4.2) + week to 10-11 (**455**) = **579**.

**Median new cases: 579 (9 days), 450, 436, 418.**
**Median cumulative: 8,442 → 9,021 → 9,471 → 9,907 → 10,325.**

Cross-checks:
- Per-day: 579/9 = 64.3; 450/7 = 64.3; 436/7 = 62.3; 418/7 = 59.7, against the anchor trailing-7 of **64.7/day**. The +1 window runs at 99% of the current rate, +4 at 92%.
- Total +4 increment 1,883 over 30 days = **62.8/day = 97%** of the anchor rate.
- On the 21-day metric WHO uses: my next 21 days (455+450+436 = **1,341**) against the most recent 21 days (**1,310**) is **+2.4%** — i.e. I am forecasting that the −21.7% of the last three weeks flattens to roughly zero, not that it reverses into growth.
- Two-component sanity: Ituri at 0.95 with North Kivu at 0.95 would give a four-week total of ~1,610; Ituri at 1.05 with North Kivu at 1.15 would give ~2,480. My 1,883 sits between, nearer the lower scenario.

**Why a plateau and not a continued decline.** Four instruments now point the same way for the latest week: matched Mon–Fri +27%; trailing-7 up 18% in six days; national positivity 12.3% → 16.7% on 6% *fewer* samples; alerts +10% with the contact-follow-up denominator up 8%. Treating that as noise would require believing all four moved together by chance while the laboratory independently corroborated the direction.

**Why not the measured 1.18.** (i) The 383 week was a trough; part of the 1.273 Mon–Fri ratio is reversion, and the two-week matched rate is only 0.957. (ii) Part of North Kivu's rise is a one-off improvement in community-alert capture (18–31% → 72%), which raises the *level* once, not the growth rate. (iii) The weekly ratio in this series has a log-sd of 0.148, so a single week's ratio is a weak estimate of a sustained rate. (iv) My bias record (§8) is unambiguous that extrapolating the most recent week's direction is my dominant failure mode. A sustained 1.18 is not excluded — it sits around my `hi70`–`hi80` at +4.

## 6. Deaths (arithmetic)

### 6.1 Weekly deaths and the marginal CFR

| week ending | cum. deaths | weekly new | ratio | marginal CFR (deaths ÷ cases of the same week) |
|---|---|---|---|---|
| 08-30 | 2,950 | 270 | 0.894 | 270/516 = 52.3% |
| 09-06 | 3,226 | 276 | 1.022 | 276/586 = 47.1% |
| 09-13 | 3,510 | 284 | 1.029 | 284/572 = 49.7% |
| 09-20 | 3,732 | 222 | 0.782 | 222/475 = 46.7% |
| 09-27 | 3,924 | **192** | 0.865 | 192/383 = **50.1%** |
| 10-04 | *(4,147 est.)* | **≈225 est.** (156 observed + 67) | ≈1.172 | 225/452 = **≈49.8%** |

Realised six days 09-27…10-02: **179/375 = 47.7%**. Trailing-7 at the anchor: 228/453 = **50.3%**. Pooled over the last three weeks (222+192+225)/(475+383+452) = 639/1,310 = **48.8%**. Mean of the last five weekly marginals = **48.7%**. Cumulative reported CFR at the anchor **48.33%**.

Provincial marginal CFR over the six days to 10-02: **Ituri 99/215 = 46.0%** (its cumulative is 2,933/6,370 = **46.0%**); **North Kivu 73/134 = 54.5%** (its cumulative is 979/1,657 = **59.1%**, the highest of the affected provinces, `context_summary.json` l. 18781); the small provinces **7/26 = 26.9%**.

**Drivers, both directions.**
*Upward:* North Kivu's share of national cases rises from 116/383 = 30% to a forecast 160/452 = 35% and ~43% by +4, and it carries a ~55–60% marginal; 71.5% of the window's deaths were community post-mortem confirmations; decontamination and ring coverage in North Kivu are 23–60%; Bas-Uélé still has no standardised treatment centre or ambulance.
*Downward:* Ituri — still 57% of cases — is running at 46.0% with bed occupancy only 37–39%, so patients are being admitted rather than turned away; a *rising* case curve mechanically depresses the same-week marginal ratio because intra-CTE deaths lag admissions by roughly a week; unswabbed bodies (19 on 09-27 in Ituri alone) remove deaths from the numerator.

A composition calculation (Ituri 46%, North Kivu 60%, small provinces 18%, at my forecast shares) gives 49.8% at +1 rising to 50.3% at +4. Pooled history gives 48.7–48.8%. I take marginal CFRs of **0.490, 0.492, 0.494, 0.496** — between the two, rising gently with North Kivu's share, and a little below last round's 0.500 because the realised six days printed 47.7% and because the case curve is now rising rather than falling.

579 × 0.490 = 283.7 → **284**; 450 × 0.492 = 221.4 → **221**; 436 × 0.494 = 215.4 → **215**; 418 × 0.496 = 207.3 → **207**.

**Median new deaths: 284 (9 days), 221, 215, 207.**
**Median cumulative deaths: 4,080 → 4,364 → 4,585 → 4,800 → 5,007.**

Cross-check in 7-day-equivalent terms: 284 × 7/9 = 221, then 221, 215, 207 — ratios against the 225 estimate of 0.982, 1.000, 0.973, 0.963, i.e. a death path flat then declining at ~0.97/week against a case path at ~0.98/week. For a curve whose cases are turning up and whose deaths lag by about a week, a death path that is flat at +1/+2 and eases later is the right relation.

Implied cumulative reported CFR: 4,364/9,021 = **48.38%**; 4,585/9,471 = **48.41%**; 4,800/9,907 = **48.45%**; 5,007/10,325 = **48.49%** — a shade above the anchor's 48.33%, as it must be while the marginal rate (~49%) exceeds the cumulative rate. Every value stays inside the observed weekly marginal range (46.7%–52.3% since late August) and far below the resolved-outcome ratio 4,080/(4,080+2,213) = **64.8%** at 10-02.

## 7. Interval construction and the dependence assumed

### 7.1 The joint model

I derive `new` and `cumulative` from **one joint predictive distribution over the four weekly increments**, parameterised as

&nbsp;&nbsp;&nbsp;&nbsp;ln N_k = ln m_k + σ_L·ξ + k·σ_r·ε + σ_obs·η_k,  k = 1…4

with m_k the medians of §5.4/§6.1, and three independent standard-normal shocks:
- **ξ, σ_L = 0.08** (up from 0.06 last round) — uncertainty in the *current level* (452/week), shared identically by all four horizons. Sources: the **two-day** weekend estimate for 10-03/10-04 (historical ratio range 0.334–0.496 → roughly ±20% on 124, i.e. ±4% on the +1 window), the unobserved reporting days 10-03…10-05 (§4.10), and the possibility that the latest week is partly a catch-up level shift.
- **ε, σ_r = 0.095** (up from 0.08) — uncertainty in the *sustained weekly growth factor*, which **compounds with k**. A 90% interval on r of 0.98 × exp(±1.645×0.095) = **[0.84, 1.15]**, which brackets the log-linear 0.912, the three-week 0.925, the two-week 0.975 and a continuation of growth short of the measured 1.18.
- **η_k, σ_obs = 0.10** (up from 0.09) — independent week-to-week observation noise, sized from the 0.114 log residual scatter about the five-week trend (§5.2), of which part is trend curvature already captured by ε.

**The dependence this encodes:** the increments are **strongly positively correlated**, because the dominant term (k·σ_r·ε) is a single shared rate error that grows with horizon. The correlation between the +1 and +4 log-increments is about (0.0064 + 1×4×0.009025)/(0.1595×0.4010) ≈ 0.66 in logs at the model σ, rising to ~0.9 between +3 and +4. Practically: a path that is high at +1 is very likely high at +4; only σ_obs diversifies. This is the same dependence structure as last round, with a larger shared-rate component — appropriate now that the direction of the curve, not just its speed, is in question.

Per-horizon log-sd for `new`, σ_k = √(σ_L² + (k σ_r)² + σ_obs²), with σ_L² + σ_obs² = 0.0164:
k=1 √0.025425 = **0.1595**; k=2 √0.0525 = **0.2291**; k=3 √0.097625 = **0.3125**; k=4 √0.1608 = **0.4010**.

For the cumulative increment I_k = Σ_{j≤k} N_j, with weights w_j = m_j/Σm:
σ_cum = √(σ_L² + (Σ w_j·j)²σ_r² + (Σ w_j²)σ_obs²).
- +2: w = (0.5627, 0.4373); Σw·j = 1.4373; Σw² = 0.5079 → √(0.0064+0.022776+0.005079) = **0.1736**
- +3: w = (0.3952, 0.3072, 0.2976); Σw·j = 1.9024; Σw² = 0.3391 → √(0.0064+0.032663+0.003391) = **0.2060**
- +4: w = (0.3075, 0.2390, 0.2316, 0.2220); Σw·j = 2.3683; Σw² = 0.2546 → √(0.0064+0.050620+0.002546) = **0.2441**

I then inflate every σ by **1.12** for model misspecification, and use σ_hi = 1.08 × σ_lo to give a **right-skewed** distribution (upside risks — a second North Kivu axis, a backlog release, unmet testing demand landing late — remain fatter than downside ones, though less asymmetric than last round because the downside case, a resumption of the 0.91 decline, is now a live scenario rather than a tail). Final σ:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| cases `new`, σ_lo / σ_hi | 0.1786 / 0.1929 | 0.2566 / 0.2771 | 0.3500 / 0.3780 | 0.4491 / 0.4850 |
| cases `cumulative` increment, σ_lo / σ_hi | 0.1786 / 0.1929 | 0.1944 / 0.2099 | 0.2308 / 0.2493 | 0.2734 / 0.2953 |

Quantiles are m·exp(∓z_p σ) with z = 1.6449, 1.2816, 1.0364, 0.8416, 0.6745, 0.5244, 0.3853, 0.2533, 0.1257 for the 5/10/15/20/25/30/35/40/45th percentiles. Worked example (cases `new` +4, m = 418): lo90 = 418·exp(−1.6449×0.4491) = 418×0.47772 = **200**; lo50 = 418·exp(−0.6745×0.4491) = 418×0.73866 = **309**; hi50 = 418·exp(0.6745×0.4850) = 418×1.38699 = **580**; hi90 = 418·exp(1.6449×0.4850) = 418×2.22060 = 928, then bumped to **970** (below). Implied sustained rates at the 5th/95th: (200/452)^(1/4) = **0.82**/week and (928/452)^(1/4) = **1.20**/week — the honest outer bounds given the current evidence.

**The hi90 bump.** At every horizon the strict lognormal 95th percentile is raised by ~4–6% to carry the *discrete* upside events the lognormal does not: a backlog or database-integration release on the scale of 2026-07-22 (+369 cases, +236 deaths in one day), a second Lubero-axis or Fluvial-Corridor ignition, or a batch of confirmations released when the current laboratory bottleneck (§4.3) clears. Cases `new`: 795→**820**, 710→**735**, 812→**845**, 928→**970**. Cases `cumulative` increment: 1,453→**1,510**, 2,208→**2,295**, 3,061→**3,180** (the +1 cumulative uses the same 820).

### 7.2 Coherence checks on the dependence

Because `cumulative` = anchor + Σ `new` on every path, the cumulative quantiles must lie **inside** the comonotone (perfectly correlated) bound — i.e. cumulative lo_p ≥ Σ(new lo_p) and cumulative hi_p ≤ Σ(new hi_p). Verified at every horizon and quantile; the binding cases:

| check at +4 | Σ of `new` quantiles | `cumulative` increment | OK |
|---|---|---|---|
| cases lo90 | 432+295+245+200 = 1,172 | **1,201** | ✓ ≥ |
| cases lo50 | 513+378+344+309 = 1,544 | **1,566** | ✓ ≥ |
| cases lo10 | 566+436+417+395 = 1,814 | **1,819** | ✓ ≥ |
| cases hi10 | 593+466+457+444 = 1,960 | **1,954** | ✓ ≤ |
| cases hi50 | 659+542+563+580 = 2,344 | **2,298** | ✓ ≤ |
| cases hi90 | 820+735+845+970 = 3,370 | **3,180** | ✓ ≤ |
| deaths lo10 | 277+214+205+195 = 891 | **894** | ✓ ≥ |
| deaths hi10 | 292+229+226+220 = 967 | **964** | ✓ ≤ |
| deaths lo90 | 207+142+119+97 = 565 | **574** | ✓ ≥ |
| deaths hi90 | 415+372+426+488 = 1,701 | **1,620** | ✓ ≤ |

The margin is a few units at the inner quantiles (1,814 vs 1,819; 891 vs 894) and large at the outer ones — exactly the signature of near-comonotone increments with a small independent noise component, which is the dependence I intend. The same check passes at +2 and +3 (e.g. cases +3: Σ lo10 = 1,419 ≤ 1,423; Σ hi10 = 1,516 ≥ 1,512).

At **+1** the cumulative quantile equals anchor + the matching `new` quantile **exactly**, at all nineteen quantiles, by construction (8,442 + 432 = 8,874 … 8,442 + 820 = 9,262; 4,080 + 207 = 4,287 … 4,080 + 415 = 4,495).

### 7.3 Deaths

Death bands compound the case-path uncertainty with **marginal-CFR uncertainty**, added in quadrature: σ_CFR = 0.070 (+1), 0.080 (+2), 0.090 (+3), 0.100 (+4) on the low side and 0.078 / 0.089 / 0.100 / 0.111 on the high side. That corresponds to a 90% range on the marginal CFR of about **0.437–0.557 at +1** widening to **0.421–0.595 at +4** — against an observed weekly range of 46.7%–52.3% since late August, a realised six-day 47.7%, and provincial marginals of 46.0% (Ituri), 54.5% (North Kivu, cumulative 59.1%) and 26.9% (small provinces) in the latest window. Combined σ:

| | +1 | +2 | +3 | +4 |
|---|---|---|---|---|
| deaths `new`, σ_lo / σ_hi | 0.1918 / 0.2081 | 0.2688 / 0.2910 | 0.3614 / 0.3910 | 0.4601 / 0.4975 |
| deaths `cumulative` increment, σ_lo / σ_hi | 0.1918 / 0.2081 | 0.2102 / 0.2280 | 0.2477 / 0.2686 | 0.2911 / 0.3155 |

The hi90 bump for deaths: 400→**415**, 357→**372**, 409→**426**, 469→**488** on `new`; 735→**765**, 1,120→**1,165**, 1,558→**1,620** on the cumulative increment.

Implied cumulative reported CFR at matched corners (low deaths with low cases, high with high — weekly case and death errors are strongly correlated, so these are the coherent joint scenarios): +1 **48.31%–48.53%**; +2 **48.28%–48.68%**; +3 **48.27%–48.85%**; +4 **48.26%–49.05%**. The whole grid sits within three-quarters of a point of the anchor's 48.33%, inside the observed weekly marginal range, and well below the 64.8% resolved-outcome ratio. Mismatched corners (low deaths with high cases → 40.0%) are *not* intended as joint scenarios.

### 7.4 How the widths change across horizons, and why

Cases, 90% band widths: `new` **388 → 440 → 600 → 770**; `cumulative` **388 → 763 → 1,293 → 1,979**. As fractions of the median: `new` 0.67 → 0.98 → 1.38 → 1.84; `cumulative` increment 0.67 → 0.74 → 0.88 → 1.05. Deaths, 90% `new` widths: **208 → 230 → 307 → 391**.

- **+1 is the tightest**, both absolutely and relatively, because six consecutive clean reporting days have closed exactly against the sitrep narratives (daily and provincially), the laboratory positives reconcile to the unit with the case counts (so no batch is pending in the figures I can see), and most of the confirmations that will land in the next nine days come from infections that have already occurred. It is nonetheless **wider than last round's +1** (0.67 of the median against 0.60), because the window is **9 days** rather than 8, because two of those days are a weekend estimated from a factor with a historical range of 0.334–0.496, and because three of the nine days have already elapsed unobserved (§4.10).
- **Widening from +2 to +4 is driven almost entirely by the compounding rate term k·σ_r·ε**, and that term is larger than last round because the disagreement is larger. The estimators now span 0.912 (log-linear), 0.925 (three-week), 0.957 (matched Mon–Fri two-week), 0.975 (two-week) and 1.180 (one-week). Four weeks of the extremes is a factor of (1.18/0.91)⁴ = 2.83, and my +4 90% band spans a factor of 970/200 = 4.85 once observation noise and the discrete-event bump are included.
- **Materially wider than last round at every horizon.** Last round's +4 `cumulative` increment had a 90% width of 1,053 on a median of 1,222 (0.86); this round it is 1,979 on 1,883 (1.05). The widening is earned, not reflexive: last round three instruments agreed the curve was falling and the laboratory corroborated it; this round the one-week signal and the multi-week trend point in opposite directions, and the laboratory corroborates the *rise*. Narrow bands would not be honest about that.

## 8. Scoring the previous round

`forecasts/numbers/2026-09-29.csv` was issued from anchor **2026-09-26 (8,067 / 3,901)** with horizon +1 = **2026-10-04** over 8 days. The repo now runs to 10-02, so **six of the eight days are realised**: cases **+375**, deaths **+179** (cumulative 8,442 / 4,080). Adding the weekend estimates of §4.2 (124 cases, 67 deaths) gives an estimated realisation of **≈499 cases / ≈246 deaths**, cumulative ≈8,566 / ≈4,147.

| target | prior median | prior 50% | prior 90% | realised (6 d) | est. full 8 d | verdict |
|---|---|---|---|---|---|---|
| DRC new cases, 09-26→10-04 | 391 | 353–438 | 305–540 | **375** | **≈499** | **outside 80%, inside 90%** (≈p91) |
| DRC cases cumulative 10-04 | 8,458 | 8,420–8,505 | 8,372–8,607 | 8,442 | **≈8,566** | **outside 80%, inside 90%** |
| DRC new deaths, 09-26→10-04 | 196 | 175–222 | 149–280 | **179** | **≈246** | **inside 80%**, near its top (≈p89) |
| DRC deaths cumulative 10-04 | 4,097 | 4,076–4,123 | 4,050–4,181 | 4,080 | **≈4,147** | **inside 80%**, near its top |
| Marginal CFR call (0.500 at +1) | — | — | — | 179/375 = **47.7%** | ≈0.493 | ~2 pp too high |
| Week to 09-27 (estimated at 380) | — | — | — | **383** | — | 0.8% low ✓ |
| Week to 10-04 (implied ≈345) | — | — | — | — | **≈452** | **24% low** |

**The round failed low by ~22% on cases** — outside the 80% band, inside the 90%, near its upper edge — while the **death call was closer** (inside the 80% band at ≈p89), because two errors partly cancelled: the case path was too low and the CFR slightly too high. Percentile arithmetic: ln(499/391) = 0.2438; divided by the prior σ_hi of 0.169 gives z = 1.44, Φ(1.44) ≈ 0.925 under the raw lognormal, ≈p91 against the tabulated row. For deaths ln(246/196) = 0.2272; ÷0.185 → z = 1.23, ≈p89.

**Diagnosis.** The level estimate was excellent (380 against a realised 383) and the pipeline reconciliation was exact. The failure was entirely in the **forward rate**: I carried 0.908 for the first forward week when the realisation was ≈1.18. Two specific judgments went wrong:
1. I treated **three consecutive declining weeks plus falling positivity** as establishing a sustained declining regime. It was not sustained: positivity reversed from 13.6% to 16.7% within one week and the case count with it. Three weeks of decline in a series whose weekly log-ratio has sd 0.148 is weaker evidence than I treated it as.
2. I built the upside around **Mandima** and discounted **North Kivu**, carrying the province at 0.88–0.90. Mandima decelerated (8.0 → 6.3 cases/day) and North Kivu rose 43% on the matched window with a new health zone and four new Lubero-axis zones. I identified the right *type* of risk (a sub-provincial flare) but attached it to the wrong unit — and I explicitly noted North Kivu's unpaid community-engagement workforce and 18–31% alert capture as risks, then damped the province anyway.

**Round-by-round bias record:** 07-28, 08-04, 08-11 low; 08-18 high; 08-25 high; 09-01 low; 09-08 inside the 50% band on every target; 09-15 high ~22%; 09-22 high ~17%; 09-29 **low ~22%**. Ten rounds, and the pattern is now unmistakable: **I over-extrapolate the most recent week's direction, and the sign of my error flips whenever the curve does.** Eight of ten rounds missed the 50% band; the one clean round (09-08) was the one in which I sat near the multi-week average rather than the latest week.

**What I changed as a result.**
- **I no longer extrapolate the latest week's direction at all.** The median forward rate is **0.981/week**, which is between the one-week 1.180 and the log-linear 0.912 and close to the matched two-week 0.957 — a deliberate shrink to the multi-week centre rather than a momentum call in either direction. Had I applied this rule last round, my forward rate would have been ~0.95 rather than 0.908 and the miss would have been ~19% instead of 22%; had I applied it two rounds ago it would have cut the high miss too.
- **σ_r rises from 0.08 to 0.095 and σ_L from 0.06 to 0.08**, widening the 90% band on the sustained rate from [0.79, 1.03] to **[0.84, 1.15]** and the +4 `new` 90% width from 0.60× to 1.84× the median. Last round's bands were too narrow for a series that can move ±25% in a week.
- **The skew factor falls from 1.12 to 1.08.** A resumption of the 0.91 decline is now a genuine downside scenario, not a thin tail, so the distribution should be less lopsided.
- **The provincial narrative is rebuilt around North Kivu** rather than Mandima, and in particular around its geographic expansion (Alimbongo newly affected; Kayna, Kyondo, Lubero, Musienene active) rather than its headline rate, because the headline rate is contaminated by the step-change in community-alert capture.
- **The marginal CFR falls** from 0.500/0.495/0.490/0.485 to 0.490/0.492/0.494/0.496, following the realised 47.7%, and now *rises* across horizons rather than falling, because North Kivu's high-CFR share is growing.

## 9. Key assumptions

- INSP continues to publish daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28–29 Jul; consolidated totals absorbed every gap, so gaps shift timing not level. The last six reporting windows (08-31 → 10-02) have closed exactly, daily and provincially; I assume that continues.
- **8,442 / 4,080 belongs to reporting day 2026-10-02** (SitRep N°141), verified three ways: the CSV row, the metadata `latest_value` fields for both GitHub feeds, and the narrative's 66 new cases and 38 new deaths against the 10-01 row.
- **The reporting week ending 2026-10-04 is 5/7 observed.** The Sat 10-03 + Sun 10-04 estimate of 124 cases / 67 deaths rests on a pooled factor of 0.380 estimated from four weeks spanning 0.334–0.496. If the weekend comes in at 105 or 160, the +1 median is wrong by about ∓19/+36 — inside the 50% band, which is 146 wide.
- **Three days of the +1 window (10-03 … 10-05) have already occurred and are not in the repository.** I have no information on them and have not sought any outside the cutoff. This is carried as variance, not as a median adjustment.
- All provinces continue to be counted inside the national total as they are at the anchor. South Kivu contributes nothing (WHO SR19: Miti-Murhesa reported no case in 31 Aug – 20 Sep).
- Positive re-samplings continue to be excluded from "new confirmed cases".
- **No pharmaceutical intervention capable of bending the national curve operates inside the window.** The ERVEBO campaign in the repository is a **front-line-worker and compassionate** campaign: WHO recorded 4,944 health-care and front-line workers vaccinated across 12 health zones in 5 provinces as of 20 September, and INSP's provincial cumulatives at 1–2 October are Tshopo 4,953 (42% of target, with the **ERVEBO stock exhausted**), Bas-Uélé 1,147 of a 13,202 target (8.7%), Ituri 817 with **vaccination and research activities temporarily halted** on a stock-out, and **North Kivu not started** — a national cumulative reported around 6,897 persons (`pharma_summary.json` l. 7216). On population-level arithmetic alone, under seven thousand vaccinated front-line workers — none of them in the province that is driving the current rise — cannot shift a ~450-case/week national curve within four weeks. I record this as a **null effect on reported counts within the window**, not as an assumption that such interventions are absent or ineffective.
- **Non-pharmaceutical effects are supported and already embedded in the observed level**, not added on top: Ituri's isolation capacity is no longer saturated (occupancy 37–39% on a growing bed base, with 74–100 admissions a day against 72–108 exits); treatment-centre works continue at Buta (Bas-Uélé), Bafwasende and Kongakonga (Tshopo); points of entry are 100% functional in Ituri, North Kivu and Tshopo; North Kivu's community-alert capture improved to 71.7%. Because these were already in force during the observed week, their contribution is inside the measured level and I do not credit them again.
- Working against them, and also embedded: North Kivu decontaminated only 7 of 30 identified case households on 10-02 and provided no IPC kits; 15 of 25 expected rings were opened; Ituri left 19 bodies unswabbed on 09-27 and ran 62–73% burial-swab coverage; Bas-Uélé still lacks a standardised treatment centre and an ambulance. These are the reason my median is above the multi-week declining fit rather than at it.
- The medevacked case in Europe stays excluded.

## 10. Where the data were too thin for a defensible forecast

- **Whether the week ending 10-04 is a level shift or a one-week overshoot.** This is the dominant uncertainty and it is not resolvable from five observed days. The two readings — "the decline stalled" and "the decline resumed after a catch-up week" — differ by roughly 20% at +4 and I have placed the median between them rather than choosing.
- **How much of North Kivu's +43% is transmission and how much is ascertainment.** Community-alert capture went from 17.6–30.9% on 20–21 September to 71.7% on 2 October, and 16 of its 33 confirmations on 10-02 were post-mortem community deaths. A step-change in capture raises the level once; sustained transmission raises the rate. I cannot separate them and have carried the province at 1.08 decaying to 1.00 as a compromise.
- **Whether the laboratory is now the binding constraint.** Alerts rose 10% while samples analysed fell 6% and positivity rose 4.4 points. If there is unmet testing demand, some confirmations are being deferred rather than lost, which is an upside risk to the +1 and +2 windows that I carry in the upper tail and not in the median.
- **Whether Alimbongo and the Lubero-axis zones (Kayna, Kyondo, Lubero, Musienene) are a new front or sporadic notifications.** One day of data per zone is not enough to tell. It is a named, dated component of the upper tail.
- **The Sat 10-03 + Sun 10-04 estimate**, which carries directly into the +1 median (§4.2), and the three unobserved days 10-03…10-05 (§4.10).
- **Haut-Uélé's and the small provinces' true activity.** Haut-Uélé has had only a minority of its health zones reporting regularly; Bas-Uélé and Sud Ubangi notify sporadically; the boundary between "no case" and "no report" is not observable. Together they are ~6% of the national count, so the error is bounded.
- **Ancillary columns of the reference series.** `national_cumulative_suspected_cases` has been empty since 2026-08-04 and `national_cumulative_suspected_deaths` since 2026-07-11. Neither is forecast. The previously corrupted recovered-cases and isolation values have been corrected in this pull.
- **Sub-national forecasts.** The provincial and health-zone decomposition is used to build the national path; no sub-national number is published.
- **Suspected and probable cases.**
- **True incidence and true CFR.** With 71.5% of the window's confirmed deaths ascertained post-mortem in the community, Ituri burial-swab coverage at 62–73%, contact follow-up at 73–82% against a growing denominator, and North Kivu decontamination coverage at 23%, reported counts remain a lower bound on infections and the reported CFR (48.33% cumulative; 64.8% among resolved outcomes) is inflated by death-biased ascertainment. Only the **reported** series is forecast here.

## 11. Self-check

- Ordering within every row: `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` — verified for all 16 rows. All values non-negative integers.
- `new` at **+1 covers the 9-day bridging interval** 2026-10-03 … 2026-10-11 (`days_from_anchor` = 9); `new` at +2/+3/+4 covers the 7 days ending each horizon (`days_from_anchor` = 16 / 23 / 30).
- Cumulative quantiles ≥ anchor (8,442 cases, 4,080 deaths) at every quantile and horizon; non-decreasing across horizons at every one of the 19 quantiles — checked column by column (tightest: cases hi10 9,035 → 9,499 → 9,954 → 10,396; deaths lo90 4,287 → 4,437 → 4,559 → 4,654).
- **+1 cumulative = anchor + +1 new at every quantile**: cases 8,442+432 = 8,874 … 8,442+820 = 9,262; deaths 4,080+207 = 4,287 … 4,080+415 = 4,495.
- Cumulative quantiles lie inside the comonotone bound implied by the `new` rows at every horizon and quantile (§7.2).
- 16 rows; header matches the specification exactly; `country` = DRC on every row; `metric` ∈ {cases, deaths}; `type` ∈ {new, cumulative}; `horizon` ∈ {+1, +2, +3, +4}.
- Every current-outbreak figure used above traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or the four `data/*-summaries/` JSON files, each of which was read this run and is cited with its line reference in §1. All arithmetic was done by hand; no code was run.
