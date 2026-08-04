# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-08-04

One coherent pass covering reported case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting. Repository data only.
The companion `reasoning/2026-07-28_all-forecast.md` was read as a prior and is explicitly
scored against below (§3.2); it was not copied — two of its central judgements are reversed.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths, recoveries, daily suspected cases, suspects in isolation, suspects under investigation, 2026-05-14 → **2026-08-02** |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → 2026-07-28 (flat at 20 since 2026-06-21) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot 2026-07-21 and 2026-07-28, both identical: 20 confirmed, 2 deaths, 18 recoveries, 0 admissions, 0 contacts under follow-up, 831 listed / 821 completed, 15 imported + 5 local, 594 alerts verified, 2 482 persons tested, 5 465 travellers screened |
| `data/spread-summaries/spread_summary.json` | Country/province/health-zone records with `status`, `first_case_date`, `last_confirmed_case_date`: DRC country (line 560-568, status **active**, last case 2026-08-02), **Uganda country (2629-2637, status `ended`)**, Ituri (1128), North Kivu (3647), South Kivu (5588, `ended`), Haut-Uélé (9813), Tshopo (10043), Goma/Kalunguta/Mabalako/Vuhovi/Gety/Kambala/Miti-Murhesa (ended or silent), new zones Wanie-Rukula (11065), Lubero (11112), Vuhovi re-introduction (11133), France (9390) and Germany (10976) medevac records; INSP sitrep N°077-N°080 daily numbers |
| `data/context-summaries/context_summary.json` | Epidemic-trajectory record (line 15025, INSP/WHO/Africa CDC assessments through 2 Aug), community-death and CFR record (16899), contact-route/detection record (16928), laboratory & positivity record (5870, through 2 Aug), Haut-Uélé surveillance (17277), Tshopo surveillance (17759), IPC readiness 947 facilities (17827), Bas-Uele preparedness (17844), 21-day-silence caution (16111), regional readiness/priority tiers (4543), South Sudan readiness (14326), Kenya readiness (17810), cross-border mobility Ituri↔Uganda/South Sudan (2790), Kisangani/Tshopo hub (17138), DHIS2 partial extracts (10571, 7701), spread-cause research pillar (17861) |
| `data/npi-summaries/npi_summary.json` | Alert management (line 448, through 2 Aug), contact follow-up (1020, through 2 Aug), safe burials/post-mortem swabs in Ituri (1493), testing throughput (1946), IPC training (2359), bed capacity (2702), isolation occupancy (3370) |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS trial (3361) and EBO-PEP (3517): **cumulative 22 participants** followed up as of 1 Aug 2026 (19 on product/placebo, 3 on remdesivir); no licensed BDBV vaccine; ETC/bed build-out records (757, 2702) |
| `data/context-summaries/screened_reports.json`, `data/*-summaries/screened_reports.json` | Report inventory: INSP dailies to 2026-08-02 (screened 08-04); Africa CDC briefs to 2026-08-01; **latest AfroWHO weekly = 2026-07-26** — all AfroWHO weeklies fall on Sundays, verifying the Sunday reporting week |
| `forecasts/all/*/2026-07-28.csv`, `reasoning/2026-07-28_all-forecast.md` | Prior round, used for calibration scoring only |

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-08-04** (run context; no clock available).
* **Affected set = {DRC} only.** This is the single biggest change from the prior round.
  Uganda's episode is `status: "ended"` in `spread_summary.json`: Africa CDC executive brief
  No. 71 (reporting date 27 July, published 28 July) records that **Uganda's Ministry of Health
  declared the outbreak over on 28 July 2026**, repeated in briefs No. 74, 75 and 76 (30, 31 July
  and 1 August) which state the country's figures "are retained only as historical cumulative
  totals for continental reporting", with no patient in isolation and no contact under follow-up.
  Last Ugandan confirmed case 2026-06-21; 831/831 contacts completed 21-day follow-up; 2 482
  persons tested for 20 cases (0.81% positivity). The Step-2 rule reads "a contained-but-not-closed
  chain still counts" — Uganda's chain is now **closed**, so it leaves the affected set, and the
  curated record states explicitly that "any later confirmed case in the country would constitute
  a re-introduction". Source ranking: WHO's latest in-repo weekly (data as of 26 July) had Uganda
  on Day 10 of its 42-day countdown, i.e. it predates the declaration; there is no in-repo WHO
  statement after 28 July, so there is no genuine same-date conflict and the national MoH
  declaration (relayed four times) stands as the latest information.
  France (imported responder, 2026-06-24, silent) and Germany (medevacked aid worker, 12 July)
  remain excluded as medevac-only imports.
* Consequence: **numbers, turning points, underreporting and late reporting cover DRC only**
  (16 / 40 / 6 / 18 rows). Uganda's risk is carried in exactly one place — the spillover file,
  where it becomes the **highest-probability neighbour**. This avoids the double count that would
  arise if Uganda appeared both as an affected country in `numbers` and as a neighbour in `spread`.
  The instruction's "adjust if the affected set changes" is applied minimally: nothing is deleted
  from the mandated neighbour list, Uganda is **added** to it, giving 10 neighbours.
* `anchor_date` = **2026-08-02** — last INSP consolidated daily figure in the repo (INSP situation
  report N°080), and also a Sunday week-ending.
  * DRC anchor: **3 802 cumulative confirmed cases, 1 707 confirmed deaths** (CFR 44.9%),
    727 recoveries, 51 of 140 health zones affected across five provinces, 707 patients in isolation.
    Cross-checked: INSP N°080 states 58 new confirmed cases (Ituri 39, North Kivu 18, Haut-Uélé 1),
    37 confirmed deaths and 19 recoveries in 24 h, "taking the national cumulative to 3,802
    confirmed cases and 1,707 confirmed deaths (case fatality 44.9%)" — identical to the CSV row.
* Reporting week ends **Sunday**: verified again from the AfroWHO weekly series
  (05-24, 05-31, 06-07, 06-14, 06-21, 06-28, 07-05, 07-12, 07-19, 07-26 — all 7 days apart, all
  Sundays; 2026-08-02 is the next Sunday, day-of-year 214, 2026-01-01 being a Thursday).
* Horizons (next four Sunday week-endings on/after `forecast_date`), `days_from_anchor` from 08-02:
  **+1 2026-08-09 (7 d), +2 2026-08-16 (14 d), +3 2026-08-23 (21 d), +4 2026-08-30 (28 d)**.
  `+0` = `anchor_date`, so cumulative = anchor + running sum of weekly-new.
* `current_week_ending` = **2026-08-02** (epidemiological week 31, 27 July – 2 August; all seven
  days are covered by the cumulative series, so unlike the prior round no report day is missing).
* Neighbour set (10) = mandated set + Uganda: **Uganda, South Sudan, Rwanda, Central African
  Republic, Burundi, Kenya, Republic of the Congo, Tanzania, Zambia, Angola**, plus `ANY_NEIGHBOUR`.
  `source_countries` = `DRC`.

## 3. Numbers (`forecasts/all/numbers/2026-08-04.csv`)

### 3.1 Weekly (Sunday) series rebuilt from the daily file

Cumulative differences on Sunday week-endings (28 June taken from WHO, absent from the daily file):

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 05-31 | 22 | 321 | 48 | 216 | 38 | 0.18 |
| 06-07 | 23 | 550 | 101 | 229 | 53 | 0.23 |
| 06-14 | 24 | 808 | 192 | 258 | 91 | 0.35 |
| 06-21 | 25 | 1 048 | 267 | 240 | 75 | 0.31 |
| 06-28 | 26 | 1 307 (WHO) | 377 (WHO) | 259 | 110 | 0.42 |
| 07-05 | 27 | 1 624 | 521 | 317 | 144 | 0.45 |
| 07-12 | 28 | 1 963 | 719 | 339 | 198 | 0.58 |
| 07-19 | 29 | 2 423 | 967 | 460 | 248 | 0.54 |
| 07-26 | 30 | 3 262 | 1 437 | **839** | **470** | 0.56 |
| **08-02** | **31** | **3 802** | **1 707** | **540** | **270** | **0.50** |

### 3.2 Artifact separation — and it now runs the *other* way

Week 30 (20–26 July) is inflated by one database event: on 22 July the cumulative rose
2 536 → 2 905 (**+369**) and 1 033 → 1 269 (**+236**) against 97 notified cases and 62 notified
deaths, the Ituri/North Kivu harmonised-database integration. Excess = **+272 cases, +174 deaths**.
Clean week 30 = 839 − 272 = **567** cases and 470 − 174 = **296** deaths.

Week 31 (27 July – 2 August) is, by contrast, almost pure current notification. INSP's stated
national daily new confirmations reconcile with the cumulative differences day by day:
* N°077, 30 July: 73 new; N°078, 31 July: 69 new (cum 3 674 − 3 605 = **69** ✓, deaths 34 ✓);
  N°079, 1 Aug: 74 new (cum 3 748 − 3 674 = **74** ✓, deaths 36 ✓); N°080, 2 Aug: 58 new
  (cum +54, i.e. −4 net reclassification).
* Sum of notified days: 98 (27 Jul) + 172 (28–29 Jul, from the 3-day block 3 360 → 3 605 minus
  30 July's 73) + 73 + 69 + 74 + 58 = **544** against the 540 cumulative change.
* Deaths in week 31 do carry backfill: on 2 Aug 37 deaths were notified but the cumulative rose
  50, i.e. **+13 retrospective** (Katwa provincial reclassification +6 cases/+14 deaths;
  Haut-Uélé harmonisation 30 → 34 deaths). Clean week 31 deaths ≈ **257**.

So on a like-for-like notification basis the sequence is **460 → 567 → 544** cases and
**248 → 296 → 257** deaths. The prior round read week 30 as growth and forecast +875 new cases for
the week ending 08-02 with a 90% interval of 630–1 250 on the increment; the realised increment was
**602 over 8 days**, i.e. just **below** the prior's 5th percentile. That miss is recorded here and
drives two changes: the central path is flattened, and the intervals are widened by roughly 40%.

### 3.3 Growth, doubling time, Rt proxy

* 1-week (clean): 544/567 = **0.959** → r = ln(0.959)/7 = **−0.0060/day** (halving 116 d).
* 2-week (clean): (544/460)^(1/2) = **1.088/week** → r = **+0.0119/day**, doubling 58 d.
* 3-week (clean): (544/339)^(1/3) = **1.171/week** → r = **+0.0225/day**, doubling 31 d.
* WHO log-linear fit (12 July): 2.3%/day (95% CI 2.0–2.5%) — now clearly stale relative to the
  two most recent weeks.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = 2.78, θ = 5.4):
  Rt = (1 + rθ)^k. At r = +0.0119 → (1 + 0.0643)^2.78 = **1.19**; at r = −0.0060 → **0.91**;
  at the 3-week r = +0.0225 → **1.37**. So Rt now straddles 1.
* Blend used for the central path: **r ≈ −0.002 to −0.005/day, i.e. ≈ ×0.98/week at the anchor.**

Independent corroboration that the flattening is real and not a reporting artifact:
1. **Ituri apparent test positivity fell while sample volume rose.** 20–27 July: 37.2, 34.8, 33.0,
   32.9, 36.3, 51.3, 28.4, 42.2% on 186–224 samples/day. 30 July – 2 Aug: 25.7, 27.1, 23.1, 25.2%
   on 210–290 samples/day. Mean positivity ≈ 37% → ≈ 25% (−32%) on ~15% *more* samples.
2. **Ituri ETC occupancy 57.0% on 2 Aug**, against 83.8–94.2% in late June / early July.
   National isolation load 773 (25 Jul) → 748, 760, 690, **707** (2 Aug).
3. **Ituri's share of daily confirmations collapsed**: 88.6–92.0% through 26 July → 88.8% (27 Jul)
   → 71.2, 76.8, 66.2, **67.2%** (30 Jul – 2 Aug).
4. **INSP's own wording changed.** Through 20 July every report said "confirmed cases are
   increasing from one week to the next"; from 21 July onward it says only "sustained transmission
   phase with a high level of viral circulation", curve "over weeks 26 to 31".
5. **Alert investigation and contact follow-up improved**: 24-h alert investigation 78.7% (31 Jul)
   → 87.2% (1 Aug) → 92.0% (2 Aug); contact follow-up 75.3 → 78.0 → 80.1 → 79.2% on 17 500–18 500
   contacts. So the lower case counts are *not* the product of weaker case-finding.

Offsetting evidence pushing the other way — the reason the median is a plateau, not a decline:
* **North Kivu is accelerating.** 2 Aug: 18 of 58 national confirmations (31.0%), province passes
  400 cases, **12th affected health zone of 34** (Lubero first case, a death), Vuhovi and Kalunguta
  re-introductions, positivity up 7.0% (26 Jul) → 11.0 → 10.2 → 9.4 → 14.4 → **13.6%**, ETC
  occupancy **131.9%**, CFR 68.8% against Ituri's 41.7% — a 27-point gap INSP reads as very late
  detection, with 48% of the day's validated suspects being community deaths.
* **Geographic extension continues**: affected health zones 48 (25–27 Jul) → 49 (30 Jul – 1 Aug)
  → **51** (2 Aug); Wanie-Rukula (Tshopo) first listed 2 Aug and still "under harmonisation".
* **Haut-Uélé nearly blind**: 61 cases / 34 deaths (CFR 55.7%) across 5 of 13 zones, up from 38
  cases on 25 July; **only 1 of its 13 planned laboratories operational**; 0.0% of 60 alerts
  investigated within 24 h on 26 July; contact follow-up 60–66.7%; no alert-management slide 1 Aug.
* **No pharmaceutical effect**: PARTNERS (MBP134 + remdesivir) and EBO-PEP (obeldesivir PEP)
  together had **22 cumulative participants** as of 1 August against 3 802 cases — 0.6%. There is
  no licensed BDBV vaccine. Any decline in the forecast is therefore attributed to surveillance,
  isolation, burial and IPC operations, never to a product.
* **IPC still critically weak**: mean score 38.0% (median 37.1%) across 947 facilities in four
  provinces on 26 July against the 80% threshold, 705 (74%) classified low.

### 3.4 Central path — component model (Ituri down, North Kivu up)

Ituri daily new: 52, 53, 49, 39 (30 Jul – 2 Aug) ≈ **48/day ⇒ 336/week**; a week earlier ≈ 69/day
(≈ 483/week, derived from the clean week-30 notifications with Ituri at 73–92% of each day), i.e.
×0.70/week. Declines decelerate, so ×0.85, 0.87, 0.89, 0.90 → **286, 249, 222, 200**.
North Kivu daily new: 15, 12, 22, 18 ≈ **17/day ⇒ 119/week**; ≈ 50/week two weeks earlier
(×1.54/week). Damped for ETC saturation and reclassification content: ×1.28, 1.22, 1.16, 1.10
→ **152, 186, 216, 237**. Extension provinces (Haut-Uélé 1–6/day, Tshopo ≈ 0, South Kivu 0)
≈ 25/week → **27, 29, 31, 32**.
Component totals (notification basis): **465, 464, 469, 469**.

Recurring retrospective backfill allowance **+45/week**. Documented case backfills 17 June – 2 Aug:
DHIS2 clean-up (17 June), WHO reallocation of 77 cases (5 July), +272 (22 July), Haut-Uélé 16 → 38
(25 July), Katwa +6 (2 Aug) ≈ 355+ over ~6.5 weeks ≈ 55/week, trimmed to 45 because the large
Ituri/North Kivu harmonisation has now been absorbed.

⇒ reported weekly new ≈ 510, 509, 514, 514. Top-down cross-check at ×0.97/week from 540:
524, 508, 493, 478. The two converge within 4%. **Adopted medians: 515, 505, 500, 495.**
Cumulative: 3 802 + 515 = **4 317**; **4 822**; **5 322**; **5 817**.
No turning point is *imposed*: §4 gives peak_decline only 0.19 at +1, and the median path is
classified as a plateau (ratios to the current 540: 0.954, 0.935, 0.926, 0.917).

### 3.5 Deaths (data-estimated CFR, lagging cases)

Weekly deaths ÷ weekly new cases, clean basis: 0.539 (wk 29), 0.522 (wk 30), 0.472 (wk 31);
reported basis 0.539, 0.560, 0.500. Cumulative CFR 28.8% (28 Jun) → 32.1 → 36.6 → 39.9 → 44.1
(WHO, 26 Jul) → **44.9%** (2 Aug). Known-outcome CFR = 1 707/(1 707 + 727) = **70.1%**.
Incident death:case ratios by province on 2 Aug: Ituri 23/39 = 0.59, and 0.47, 0.47, 0.38 on the
three preceding days (mean ≈ 0.47); North Kivu 9/18 = 0.50. North Kivu's *cumulative* 68.8% is
inflated by retrospective death additions (Katwa +14 in one day), so its incident ratio ≈ 0.5, and
the rising North Kivu share therefore keeps the national weekly ratio flat rather than lifting it.

Path: **0.49, 0.48, 0.48, 0.47** → new deaths **252, 242, 240, 233**; cumulative
**1 959, 2 201, 2 441, 2 674**; cumulative CFR **45.4 → 45.6 → 45.9 → 46.0%** — a decelerating
continuation of the observed rise, consistent with WHO's attribution of the rise to late detection
(which is easing slightly: alert investigation 92%, Ituri positivity down, 19 laboratories) and not
to severity, and with no therapeutic effect.

### 3.6 Intervals

Bands are placed on the cumulative **increment** (so every cumulative quantile ≥ anchor and is
monotone in horizon) and widened materially versus the prior round, for three reasons: the prior
round's +1 90% interval excluded the realised value; we sit at a probable turning point, where
directional uncertainty is maximal; and `unreported_this_week` = 0.520 (§7) means the anchor week
itself may be revised upward.
Increment multipliers — 90%: [0.62, 1.55], [0.55, 1.65], [0.48, 1.78], [0.42, 1.92];
50%: [0.86, 1.15], [0.81, 1.20], [0.77, 1.25], [0.73, 1.31].
Weekly-new legs compound week-on-week ratio uncertainty (observed clean range 0.93–1.36, plus the
0.64 and 1.82 reported-basis extremes produced by backfill), giving e.g. +4 weekly new cases
180–1 030: a genuine sustained decline sits inside the lower 90% leg and a North-Kivu-driven
rebound inside the upper.
Death bands combine the case bands with a weekly death:case range of 0.36–0.62. Implied cumulative
CFR at matching quantile pairs: +4 lo90 2 094/4 648 = 45.1%, lo50 45.2%, median 46.0%, hi50 46.8%,
hi90 3 622/7 671 = 47.2% — in band at every horizon and inside 40–58% overall.

## 4. Turning points (`forecasts/all/turning_points/2026-08-04.csv`)

**Operational classification** (endpoint of +k, not the extreme touched), on weekly reported new
confirmed cases W(+k) against the current W(0) = 540:
* `reacceleration`: W(+k) > 1.25 × W(0) and rising at the endpoint (net upward / rebound).
* `continued_trend`: W(+k) ∈ [0.95, 1.25] × W(0) **and still rising at the endpoint** — the
  established high-level sustained-transmission regime persists.
* `plateau`: W(+k) ∈ [0.85, 1.25] × W(0) with growth stopped / turned over at the endpoint, and
  no sustained decline — this is where up-then-down paths land.
* `peak_decline`: W(+k) < 0.85 × W(0) with the decline sustained over the final ≥ 2 weeks.

Current regime read: growth has **just stopped**. Rt proxy straddles 1 (0.91 on the last week,
1.19 on two weeks); Ituri positivity −32% on more samples; Ituri ETC occupancy 57%; INSP has
dropped "increasing from one week to the next". Against that, WHO's most recent published weekly
(26 July) still says the outbreak "continued to intensify… remains uncontrolled", North Kivu is
accelerating with 131.9% ETC occupancy, and two new health zones appeared on 2 August. So the
probability mass sits mostly on plateau and, with horizon, on peak_decline.

Artifact vs real turn: the 22 July +272/+174 step is a database event and does **not** raise
`reacceleration`; symmetrically, the week-31 dip is **not** taken at face value — it is corroborated
by positivity, occupancy and Ituri's share before being allowed to move the regime probabilities.

DRC cases: continued_trend 0.33 / 0.26 / 0.21 / 0.18; plateau 0.35 / 0.32 / 0.27 / 0.23;
peak_decline 0.19 / 0.28 / 0.37 / 0.42; reacceleration 0.13 / 0.14 / 0.15 / 0.17
(each set sums to 1.00; any_substantial_change 0.67 / 0.74 / 0.79 / 0.82).

Quantitative tie to §3.6 — the two files were fitted against each other:
* P(W(+4) < 0.85 × 540 = 459): the +4 weekly-new 25th percentile is 350 and the median 495, so
  interpolation gives ≈ 0.42 — exactly the peak_decline mass at +4.
* P(W(+1) < 459): +1 25th percentile 443 ⇒ ≈ 0.28. peak_decline at +1 is set lower, 0.19, because
  a single low week is not a *sustained* decline; the residual ≈ 0.09 is booked as plateau.
* P(W(+1) > 1.25 × 540 = 675): +1 75th percentile 592, 95th 798 ⇒ ≈ 0.14; reacceleration 0.13 ✓.
* P(W(+4) > 675): +4 75th percentile 665 ⇒ ≈ 0.24; reacceleration 0.17 after imposing the
  "and rising at the endpoint" requirement ✓.

DRC deaths lag cases (onset-to-death interval, plus retrospective death harmonisation), so every
death `any_substantial_change` is set strictly below the case value at the same horizon:
0.58 / 0.66 / 0.72 / 0.76 versus 0.67 / 0.74 / 0.79 / 0.82. Allocation: continued_trend
0.42 / 0.34 / 0.28 / 0.24; plateau 0.33 / 0.32 / 0.29 / 0.26; peak_decline 0.13 / 0.21 / 0.30 / 0.36;
reacceleration 0.12 / 0.13 / 0.13 / 0.14. All values interior, none 0.00 or 1.00; series are
point-in-time and are not required to be monotone (continued_trend falls, peak_decline rises).

Uganda has no rows here: with the outbreak declared over on 28 July and zero contacts under
follow-up, there is no regime to change. Its re-introduction hazard lives entirely in §5.

## 5. Spillover (`forecasts/all/spread/2026-08-04.csv`)

`source_countries = DRC`. Ten neighbours + `ANY_NEIGHBOUR`. Ranking drivers, all in-repo:

* **Uganda (highest, new to this list)** — realized precedent: 20 confirmed cases, 15 of them
  imported, most recently a DRC–Uganda truck driver symptomatic 15 June, entering 19 June,
  isolated 20 June. WHO (26 July) states Uganda "remains at high risk of reintroduction because of
  the ongoing outbreak in the neighbouring DRC and of sustained transmission along the
  Ariwara-Aru-Mahagi corridor towards its West Nile region and along the Bunia-Nizi-Mahagi,
  Bunia-Tchomia (Lake Albert) and Beni-Kasindi routes" — and every one of those DRC zones is
  active (Mahagi last case 27 July, Aru 22 July, Ariwara 20 July, Tchomia 2 August, Beni 2 August).
  Africa CDC repeats on 30, 31 July and 1 August that sustained mobility in Mahagi/Aru/Ariwara
  keeps regional preparedness needs high. Against that: six weeks with zero importations while
  DRC incidence roughly doubled; 32 points of entry screening; two mobile laboratories at Bwera and
  Arua with <24 h turnaround; the joint Kasenyi cross-border laboratory inaugurated 24 July;
  26 very-high-risk + 18 high-risk districts assessed; 819 facilities assessed.
  Base rate: 0 events in 6 weeks under current conditions ⇒ Jeffreys posterior mean weekly hazard
  0.5/7 = 0.071 ⇒ 1 − 0.929⁴ = 0.255 over four weeks; lifted marginally for the larger DRC epidemic
  and border-zone activity, trimmed for hardened controls ⇒ **P(imported by +4) = 0.280**.
  P(local | imported) ≈ 0.40 (5 local cases followed 15 imports, four of them health workers, but
  contact tracing is now demonstrably complete) ⇒ local 0.112.
* **South Sudan (second)** — WHO reiterates on 26 July that South Sudan, with Uganda, "remains at
  high risk of importation". Haut-Uélé, which borders it, went 38 → **61** cases in eight days,
  has 1 of 13 planned laboratories operating, 0.0% of 60 alerts investigated within 24 h on
  26 July and 60–66.7% contact follow-up; Ariwara was flagged by WHO (12 July) as northward
  expansion toward the South Sudan and Uganda borders. Offsets: Priority 1B, tabletop exercise
  13 June, two treatment units assessed, ToT for 80+ health workers in Juba, and one of only three
  high-priority countries to have completed a repeat readiness assessment with a significant
  improvement (19 July). **0.150 imported / 0.055 local.**
* **Rwanda 0.075** — borders North Kivu, which is the accelerating province (12 of 34 zones, ETC
  occupancy 131.9%), but the Rwanda-adjacent Goma zone ended (last case 25 May) while the active
  cluster sits on the Beni–Butembo–Kasindi axis; Priority 1B.
* **Central African Republic 0.048** — one province removed from the escalating Uélé axis; the
  joint INSP/COUSP–WHO preparedness mission to Buta (Bas-Uele, 26 July) shows the authorities
  treat that corridor as at risk; Priority 2.
* **Burundi 0.042** — Priority 1B, but its adjacent province South Kivu is `ended` (3 cases, last
  29 May, 3 positives of 296 samples = 1.0%).
* **Kenya 0.028** — no DRC land border; exposure is via the Mombasa–Kampala corridor and air
  travel, and Uganda is now case-free; designated isolation units assessed and SOPs finalised
  (12 July). Retained in the list rather than dropped, since removing it would be a larger
  adjustment than the affected-set change requires.
* **Republic of the Congo 0.028** — mechanism is the Kisangani/Tshopo riverine-urban hub
  (INSP treats Tshopo as an epidemic zone for its strategic position and large-scale-spread risk);
  but Tshopo has only 7 cases and 51 cumulative tests, and its indicators are frequently blank.
* **Tanzania 0.020, Zambia 0.013, Angola 0.011** — no affected zone adjacent; Tanzania and Angola
  completed improved repeat readiness assessments (19 July).

Hazards are accumulated with linear weights **0.25 / 0.50 / 0.75 / 1.00** (linear rather than the
prior round's back-loaded weights, because the national epidemic is no longer growing, even though
the border-adjacent Haut-Uélé and North Kivu components are).
`ANY_NEIGHBOUR = 1 − Π(1 − pᵢ)`: imported **0.164 / 0.305 / 0.428 / 0.533**
(Σpᵢ = 0.175 / 0.349 / 0.522 / 0.695; max pᵢ = 0.070 / 0.140 / 0.210 / 0.280 — bounds hold at every
horizon); local **0.066 / 0.127 / 0.185 / 0.241** (Σpᵢ = 0.068 / 0.134 / 0.200 / 0.266).
Every series is non-decreasing, local ≤ imported for each neighbour and for the aggregate, and all
probabilities are interior. Readiness-based dampening is evidence-based (Priority tiers, 58%
average readiness score, named country assessments); the assumed *sensitivity of neighbour
detection* — which sets the local:imported ratio at ≈ 0.40 for Uganda and ≈ 0.37 elsewhere — is
flagged as a **structural prior**, not a claim about any specific neighbour laboratory.

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-08-04.csv`)

Signals triangulated for DRC at 2026-08-02:
1. **Observed-vs-plausible CFR.** Reported 1 707/3 802 = 44.9%; Ituri (best-ascertained: most
   decentralised laboratories, most ETC beds, 82.1% contact follow-up) 41.7%; North Kivu 68.8%;
   Haut-Uélé 55.7%; Tshopo 71.4%. Taking a true CFR of ≈ 36% and death ascertainment 0.70:
   true deaths = 1 707/0.70 = 2 439, true cases = 2 439/0.36 = 6 775, case reporting rate =
   3 802/6 775 = **0.561**. At 0.65 / 38% the same arithmetic gives 0.550.
2. **Detection route.** Only 32.4% of confirmed cases were found through contact follow-up
   (WHO, 5 July); INSP/Africa CDC put the cumulative figure at 15–20%; 0 of 27 new Ituri cases on
   12 July were listed contacts. Contact follow-up itself is 79.2% of 18 276 contacts against the
   95% threshold (North Kivu 75.1%, Haut-Uélé 66.7%).
3. **Testing saturation.** Ituri apparent positivity 23.1–27.1% on 210–290 samples/day (30 Jul –
   2 Aug); Haut-Uélé analysed 4 samples on 2 August with 1 of 13 laboratories running; Tshopo has
   done **51 tests in total** for 7 positives; proximity laboratories still missing at Rwampara,
   Fataki, Bambu-mine, Boga and Mambasa with INSP's own stated impact "long confirmation delays
   and undetected transmission".
4. **Community deaths / post-mortem detection.** 60.9% of Ituri's confirmed deaths on 2 August were
   community deaths; 209 of North Kivu's 285 cumulative confirmed deaths (73.3%) occurred in the
   community; WHO's 20–26 July week: 186 of 296 (62.8%). Community deaths were 33.9–44.7% of all
   validated suspects on 31 July – 2 August.
5. **Post-mortem swab coverage is the sharpest death-side number.** Ituri recorded 71 death alerts
   and took 34 swabs on 1 August (48%), and 99 alerts / 60 swabs on 2 August (61%), with only
   13–16 of 32 health zones reporting burial data (41–50%).
6. **Measured backlog.** 22 July: +272 cases (+10.7% of the then-standing cumulative) and +174
   deaths (+16.8%) already occurred. 2 August: Katwa +6 cases/+14 deaths, Haut-Uélé deaths 30 → 34,
   Wanie-Rukula's case "under harmonisation and not yet integrated". INSP's own analytical curves
   rest on partial DHIS2 extracts (2 931 of 3 360 cases with vital status and notification date on
   27 July, 87.2%).
7. **Access/refusal.** Refusals of safe burial and post-mortem sampling continue; insecurity
   targets burial teams (Muchanga bridge attack, paralysis at Nyankunde); mean IPC score 38.0%
   across 947 facilities.

⇒ **DRC cases reporting_rate 0.565** (50% 0.480–0.650; 90% 0.360–0.775) ⇒ underreporting_rate
0.435 and factor **1.77** (1.54–2.08; 1.29–2.78). This is a small improvement on the prior round's
0.550, justified by the concrete gains: 19 laboratories versus 16, Ituri positivity halved at
higher throughput (testing has partly caught up with demand), 24-h alert investigation 92.0%.
**DRC deaths reporting_rate 0.700** (0.610–0.780; 0.480–0.880) ⇒ 0.300 and factor **1.43**
(1.28–1.64; 1.14–2.08) — better than cases because deaths are frequently the detection event and
are actively swabbed post mortem, but capped well below 1 by signals 5 and 6.

Implied true CFR = (1 707/0.700)/(3 802/0.565) = 2 438/6 729 = **36.2%** against the reported
44.9% — the case-vs-death ascertainment gap accounts for the 8.7-point excess, and it is the same
gap that generates the 45.4 → 46.0% reported-CFR path in §3.5.

Uganda has no rows here (no active transmission), so the "Uganda ≤ DRC" constraint is vacuous this
round. Had it been applied, the prior round's reading would have continued to hold: Uganda's
underreporting (≈0.10) is far below DRC's, since Uganda tested 2 482 persons for 20 cases (0.81%
positivity) and completed 831/831 contact follow-ups.

## 7. Late reporting for the 2026-08-02 cohort (`forecasts/all/future_underreporting/2026-08-04.csv`)

Right-truncation for epidemiological week 31 (27 July – 2 August) as seen on 4 August is **smaller
than last round's**: all seven days of the week are covered by the cumulative series (last round,
one of seven report days was missing), and the daily notified counts reconcile with the cumulative
differences to within 4 cases. What is still outstanding:
* the **WHO weekly consolidation for the week ending 2 August is absent from the repo** (latest
  AfroWHO weekly = 26 July), and WHO consolidations have previously reallocated cases (77 on 5 July);
* explicitly pending items: Wanie-Rukula's case "under harmonisation and not yet integrated";
  Haut-Uélé's laboratory/alert slides empty on 1 August; Tshopo reported no specimen for 1 August;
  Ituri's 2 August breakdown "not tallying" with its own total; 5 North Kivu analyses still under way;
* the standing confirmation pipeline: 1 of 13 Haut-Uélé laboratories operational, proximity
  laboratories still missing at Rwampara, Fataki, Bambu-mine, Boga and Mambasa;
* the demonstrated habit of episodic retrospective block additions (+272/+174 on 22 July;
  Katwa +6/+14 and Haut-Uélé +4 deaths on 2 August).

⇒ visible share of the week's *eventual reported* total ≈ **0.85 for cases** and ≈ **0.80 for
deaths** (deaths lower because retrospective additions are proportionally heavier — +16.8% versus
+10.7% on 22 July, and +13 retrospective on 37 notified on 2 August).

**Cases.** Eventual reported share of truth = 0.565 (§6) ⇒ visible now = 0.85 × 0.565 = 0.480 ⇒
`unreported_this_week` = **0.520**. Recoverable within four weeks = 0.079, back-filled fast then
tailing (laboratory catch-up and the missing province slides first, the WHO weekly consolidation at
+1/+2, episodic harmonisation later): **0.040 / 0.022 / 0.011 / 0.006**. Residual
0.480 / 0.458 / 0.447 / **0.441**, against the permanent 0.435 of §6 — the 0.006 gap is backfill
expected to arrive after +4. Identity: 0.040 + 0.022 + 0.011 + 0.006 + 0.441 = 0.520 ✓.

**Deaths.** Eventual reported share = 0.700 ⇒ visible now = 0.80 × 0.700 = 0.560 ⇒
`unreported_this_week` = **0.440**. Recoverable = 0.130: **0.062 / 0.037 / 0.020 / 0.011**;
residual 0.378 / 0.341 / 0.321 / **0.310** against the permanent 0.300 ✓.
Identity: 0.062 + 0.037 + 0.020 + 0.011 + 0.310 = 0.440 ✓.

`still_unreported_fraction` is non-increasing in the median and in every quantile leg; all
fractions lie in [0, 1]; bands are wide (cases `unreported_this_week` 90% 0.330–0.700).

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The medians flatten (515 → 495/week, ratios 0.954 → 0.917 against
   the current 540), so `continued_trend` is *not* modal at any horizon (0.33 → 0.18) and
   `plateau` + `peak_decline` carry the mass (0.54 at +1 rising to 0.65 at +4). The link is
   quantitative, not narrative: the peak_decline probabilities were read off the weekly-new lower
   legs (P(W(+4) < 459) ≈ 0.42 = peak_decline at +4) and the reacceleration probabilities off the
   upper legs (P(W(+1) > 675) ≈ 0.14 ≈ 0.13). **Changed:** the first draft of the numbers kept the
   prior round's growing path; it was flattened once the turning-point evidence (positivity −32%,
   Ituri ETC occupancy 57%, INSP's wording change) was assembled, and the intervals were widened
   because the prior round's +1 90% interval failed to contain the realised value.
2. **Numbers ↔ underreporting.** A 90% reporting-rate band of 0.360–0.775 (factor 1.29–2.78) is
   why the numbers' 90% intervals are wide and right-skewed (+4 cumulative cases 4 648–7 671): the
   same surveillance instability that hides cases also moves the reported series. The forecast CFR
   path (45.4 → 46.0% cumulative, 0.47–0.49 weekly) is the direct reported-CFR consequence of the
   0.565 case / 0.700 death reporting-rate pair, whose implied true CFR is 36.2%; a flat-44.9% CFR
   path would have contradicted that pair. **Changed:** the death:case ratio path was first drafted
   as a steeper decline (0.49 → 0.46); it was flattened to 0.49 → 0.47 after the incident
   provincial ratios (Ituri ≈ 0.47, North Kivu ≈ 0.50) showed that North Kivu's rising share does
   not lift the national ratio the way its 68.8% *cumulative* CFR naively suggests.
3. **Late reporting ↔ underreporting.** `still_unreported_+4` (cases 0.441, deaths 0.310) sits just
   above the permanent `underreporting_rate` (0.435, 0.300) — same order, and ≥ as instructed. The
   recoverable backfill (0.079 cases, 0.130 deaths) is counted once, as delay, never as permanent
   undercount; the residual is constructed to converge on §6 by design.
4. **Late reporting ↔ numbers.** `unreported_this_week` = 0.520 for cases means the anchor week is
   not read at face value: (i) the +272/+174 harmonisation was stripped out of week 30 before any
   growth rate was estimated, (ii) the week-31 dip was only allowed to move the central path after
   three independent corroborations (positivity, ETC occupancy, Ituri share), (iii) the base level
   carries a +45/week backfill allowance so that what is forecast is the *reported* series, and
   (iv) the near-term intervals are deliberately wide and right-skewed (+1 weekly new 319–798).
5. **Spillover ↔ the rest.** Same affected set, same anchor, same hotspot reads. The three
   deliverables agree on *where* the epidemic is moving: Ituri down, North Kivu up, Haut-Uélé
   extending — so Uganda (Ariwara-Aru-Mahagi, Bunia-Tchomia, Beni-Kasindi, all active on 2 August)
   and South Sudan (Haut-Uélé 38 → 61 cases with 1 of 13 laboratories) are lifted, Rwanda is lifted
   modestly by North Kivu's acceleration despite Goma being closed, and Burundi is held down by
   South Kivu's `ended` status. Because the national numbers are flat rather than growing, the
   hazard weights were changed from the prior round's back-loaded 0.24/0.48/0.73/1.00 to linear
   0.25/0.50/0.75/1.00. Uganda is now a **neighbour**, not a source, and appears in no other
   deliverable, so its re-introduction risk is counted exactly once.
6. **Affected-set change propagated everywhere.** `source_countries` = `DRC` in `spread`; DRC is the
   only country in `numbers`, `turning_points`, `underreporting` and `future_underreporting`; the
   neighbour list gained Uganda. No file carries a Uganda row in an affected-country role.

## 9. Self-check

* Row counts: numbers 16 (16/country, one country); turning_points 40 (40/country);
  spread 88 (8 × 10 neighbours + 8 ANY_NEIGHBOUR); underreporting 6 (6/country);
  future_underreporting 18 (18/country).
* Headers byte-identical to the prior round's for all five targets.
* Interval ordering lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90 verified in all four interval files.
* Numbers: cumulative = anchor + running Σ weekly-new (3 802 + 515 + 505 + 500 + 495 = 5 817;
  1 707 + 252 + 242 + 240 + 233 = 2 674); every cumulative quantile ≥ anchor and monotone in
  horizon; all values non-negative integers; implied CFR 45.1–47.2% at matching quantile pairs.
* Turning points: {continued_trend, plateau, peak_decline, reacceleration} sums to 1.00 at all
  eight country-metric-horizon cells; any_substantial_change = 1 − continued_trend exactly;
  death change < case change at every horizon; no 0.00 or 1.00.
* Spillover: non-decreasing across +1..+4 for all 20 series; local ≤ imported for every neighbour
  and for ANY_NEIGHBOUR; max pᵢ ≤ ANY ≤ Σ pᵢ at all four horizons for both events; all interior.
* Underreporting: underreporting_rate = 1 − reporting_rate and factor = 1/reporting_rate at every
  quantile with legs correctly mirrored (1/0.775 = 1.29 is the *lo90* of the factor).
* Late reporting: unreported_this_week = Σ late_report_+k + still_unreported_+4 exactly for both
  metrics; still_unreported non-increasing in every quantile leg; all fractions in [0, 1].
* Shared-frame columns identical across every CSV that carries them: forecast_date 2026-08-04,
  anchor_date 2026-08-02, days_from_anchor 7/14/21/28, horizon_date 2026-08-09/16/23/30,
  current_week_ending 2026-08-02.
* Every figure above traces to one of the files listed in §1; no external or remembered numbers.
