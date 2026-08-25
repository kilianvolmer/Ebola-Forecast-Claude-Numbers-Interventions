# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-08-25

One coherent pass covering reported case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting. Repository data only; no
internet, no code execution; every figure below is traced to a file listed in §1 and every parameter
is derived by hand with the arithmetic shown. The companion `reasoning/2026-08-18_all-forecast.md`
was read as a prior and is explicitly **scored** against the realised data (§3.2), not copied. Its
central judgement — *continued growth with a partly ascertainment-driven component*, weekly medians
700/715/715/695 — is **overturned** by the 16–22 August data: the reported national curve **peaked in
epidemiological week 33 (10–16 August, 640 cases)** and week 34 came in ~11% lower, with the
epicentre (Ituri) now declining while the periphery (North Kivu, Haut-Uélé, Bas Uélé) accelerates.
The forecast this round is a **high plateau tilting into a slow decline**, not continued growth.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → 2026-08-22. New rows this round: 08-16 **5 021 / · / 1 061**, 08-17 **5 105 / 2 420 / 1 091** (isolation 782), 08-18 **5 208 / · / 2 476**, 08-19 **5 290 / 2 516 / 1 152** (837), 08-20 **5 375 / 2 557 / 1 167** (737), 08-21 **2 606 / · / 5 458**, 08-22 **2 642 / · / 1 200** — the last two rows column-shifted (see §2) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub series `latest_date 2026-08-20, latest_value 5 375 cases / 2 557 deaths / 1 167 recoveries / 737 isolation`. `insp_fallback` for **2026-08-22** (INSP SitRep **N°0100**, `sitrep-n0100-mvebdb-22-08-2026`, `100.pdf`) with `grid_indicators_found` = *cases, recoveries only* and values **2 642 / 1 200**; `insp_gap_fallbacks` for **08-21** (N°099, values 2 606 cases / 5 458 recoveries), **08-18** (N°096, 5 208 cases / 2 476 recoveries), **08-16** (N°094, 5 021 cases / 1 061 recoveries), plus the earlier faults at 08-12/13/14 (N°090/091/092), 08-06 (N°084) and 08-05 (N°083). **Column-assignment faults confirmed from the metadata itself**, resolved in §2 |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 715-723, status **active**, last confirmed case **2026-08-22**) carrying the full INSP N°094–N°0100 and WHO SitRep 14 narrative with every daily figure used below; **Uganda country record (l. 3234-3242, status `ended`, last confirmed case 2026-06-21, outbreak declared over 28 July 2026)** and Kampala (3406-3414, `ended`) / Wakiso (9589-9595, `ended`); France (11435, `ended`) and Germany (13637) medevac records; province records Ituri (1438, **08-22**), North Kivu (4452, **08-22**), Haut-Uélé (12084, **08-22**), Tshopo (12459, 08-16), Bas Uélé (14065-14073, **08-18**, 2 cases / 2 health zones), South Kivu (6833, `ended`); health-zone records incl. **Mutwanga (14193-14201, NEW 2026-08-21, North Kivu, Uganda border)**, **Viadana (14172-14178, NEW 2026-08-18, Bas Uélé)**, Tchomia (10143, **08-22**), Beni (8111, 08-22), Butembo (4845, 08-22), Katwa (5293, 08-22), Mabalako (14118, **08-22**, reactivated after 13 June), Isiro (13477, 08-22), Nia-Nia (10735, 08-22), Bunia (2987, 08-22), Rwampara (2454, 08-22), **Ariwara (12699, 08-17 — reactivated from `silent`/20 July)**, Aru (7369, 08-09), Mahagi (13033, 07-27), Kyondo (7798, 08-21), Oicha (7492, 08-17), Musienene (11249, 08-20), Buta (14092, 08-12), Gombari (13943, 08-20), Wamba (11741, 08-20), Boma Mangbetu (13274, 08-20), Pawa (13151, 08-16), Makiso-Kisangani (12781, 08-16), Tshopo HZ (14151, 08-13), Goma (5451, `ended`) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → **2026-07-28**, flat at **20 since 2026-06-21** (37 consecutive zero days). No new rows this round |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and 2026-07-28: 20 confirmed, 2 deaths, 18 recoveries, **0 current admissions, 0 active contacts under follow-up**, 831 listed / 821 completed, 15 imported + 5 local, **persons tested 2 482 → 3 525**, 5 465 travellers screened |
| `data/context-summaries/context_summary.json` | Laboratory/positivity record (l. 6917-6926, daily sample counts and positivity through **20 Aug**); alert-management record (6314-6321, through **20 Aug**); points-of-entry record (5088-5096, through **22 Aug**); regional-readiness record (5348-5354, WHO **16 Aug**, incl. the **14–15 August Bangui meeting**); data-provisionality/harmonisation record (3983-3988, through **20 Aug**, incl. the unallocated-death series); epidemic-trajectory / risk-assessment record (17457-17463, incl. **WHO SitRep 14's 21-day-vs-21-day provincial decomposition** and INSP key messages for 19–20 Aug); South Sudan readiness record (16703-16709); Bunia hub record (3513) |
| `data/npi-summaries/npi_summary.json` | Contact-tracing record (l. 1300-1311, daily national and provincial follow-up through **22 Aug**); isolation/bed record (4270-4281, daily census and occupancy through **22 Aug**); Ituri safe-burial / post-mortem-swab record (1912-1919, through **22 Aug**) |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS trial record (l. 3883-3887): **60 participants on 5 August**, "enrolment continuing across five study sites" (WHO, 16 Aug); MBP134 + remdesivir **therapeutics** only; INSP reports **no vaccination data at all** |
| `data/spread-summaries/screened_reports.json` | Report inventory (l. 990-1082): INSP dailies to **2026-08-22** (screened 24 Aug), Africa CDC briefs to **2026-08-16** (screened 20 Aug), latest **AfroWHO weekly = 2026-08-16** (screened 19 Aug) — all AfroWHO weeklies fall on Sundays, re-verifying the Sunday reporting week |
| `forecasts/all/*/2026-08-18.csv`, `reasoning/2026-08-18_all-forecast.md` | Prior round: schema, row structure, and calibration scoring in §3.2 |

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-08-25** (run context; no clock available). 2026-08-25 is a Tuesday.
* **Affected set = {DRC} only.** The task brief named "DRC and Uganda", but the repository is
  unambiguous and, under the data-discipline rule (WHO / national MoH outranks any other read),
  Uganda has **no active or ongoing transmission and no contained-but-not-closed chain**: its
  country record is `status: ended`, its last confirmed case is **2026-06-21**, the last patient was
  discharged 16 July, **all 831 identified contacts completed 21-day follow-up with none remaining
  under active monitoring**, the Ministry of Health **declared the outbreak over on 28 July 2026**,
  WHO's 2 August weekly records the **full 42 days elapsed**, Africa CDC retains Uganda "only as
  historical continental totals … excluded from DRC operational indicators", and the Uganda CSVs have
  received **no new row since 28 July** (cumulative cases flat at 20 for 37 days).
  Uganda's risk is therefore carried in exactly one place — `spread`, as the **highest-probability
  neighbour** (§5) — so that its re-introduction hazard is counted once and not twice. France
  (`ended`, imported responder) and Germany (medevacked aid worker) stay excluded as medevac-only.
  If a Ugandan re-introduction is confirmed in a later round, Uganda moves into the affected set and
  out of the neighbour set in the same pass.
* `anchor_date` = **2026-08-22**; DRC anchor **5 514 cumulative confirmed cases, 2 642 confirmed
  deaths** (crude CFR 2 642/5 514 = **47.91%**, INSP's stated 47.9% ✓), 1 200 recoveries,
  **6 affected provinces**, **57 of 151 health zones (37.7%)** and 246 of 3 104 health areas (7.9%).

  ### 2.1 In-repo reconciliation of the column-shifted rows (mandated caution, item by item)

  The metadata's `grid_indicators_found` lists show exactly which columns the extractor believed it
  had found, and for the faulty rows it found only *two or three* indicators and mis-assigned them.
  Each row is repaired against (a) monotonicity of the surrounding cumulative series and (b) the INSP
  narrative reproduced verbatim in `spread_summary.json` (national MoH ⇒ most authoritative).

  | Row | CSV as written | Repaired | Evidence |
  |---|---|---|---|
  | **2026-08-05** | all blank except suspected-under-investigation 14 673 | cases/deaths taken from narrative: **4 053 / 1 850** (N°083, CFR 45.7%) | `insp_gap_fallbacks` found only one indicator |
  | **2026-08-06** | cases 5, deaths 53, recov 3, susp 4, isol 2 | **4 120 / 1 887** (N°084, CFR 45.8%) — the CSV row holds the *day's* new-death/new-case fragments, not cumulatives | 1 887/4 120 = 45.80% ✓ |
  | **2026-08-12** | 4 665 / **634** / **2 184** | deaths **2 184**, recoveries discarded | N°090: "4 665 confirmed cases and 2 184 confirmed deaths (46.8%)"; 2 184/4 665 = 46.82% ✓; deaths were 2 128 on 08-11 |
  | **2026-08-13** | 4 727 / **749** / **2 214** | deaths **2 214** | N°091 "4 727 / 2 214 (46.8%)"; 2 214/4 727 = 46.83% ✓ |
  | **2026-08-14** | 4 843 / **777** / **2 272** | deaths **2 272** | N°092 "4 843 / 2 272 (46.9%)"; 2 272/4 843 = 46.91% ✓ |
  | **2026-08-16** | 5 021 / *(blank)* / 1 061 | cases 5 021 ✓, recoveries 1 061 ✓ (1 040 → 1 061 → 1 091 monotone), **deaths 2 378** from narrative | N°094 and **WHO SitRep 14**: "5 021 cumulative confirmed cases and 2 378 confirmed deaths (47.4%)"; 2 378/5 021 = 47.36% ✓ |
  | **2026-08-18** | 5 208 / *(blank)* / **2 476** | cases 5 208 ✓, **deaths 2 476**; the 2 476 cannot be recoveries (1 091 on 08-17, 1 152 on 08-19) but slots exactly between deaths 2 420 and 2 516 | N°096: "5 208 confirmed cases and 2 476 confirmed deaths (47.5%)"; 2 476/5 208 = 47.54% ✓ |
  | **2026-08-21** | **2 606** / *(blank)* / **5 458** | **cases 5 458, deaths 2 606** (labels swapped): 5 458 > 5 375 and 2 606 > 2 557, both monotone; 2 606 is impossible as recoveries (1 167 on 08-20) | N°099: "5 458 confirmed cases and 2 606 confirmed deaths (47.7%)"; 2 606/5 458 = 47.75% ✓ |
  | **2026-08-22** | **2 642** / *(blank)* / **1 200** | **deaths 2 642** (written into the cases column), **recoveries 1 200** ✓, **cases 5 514 recovered from the narrative** — the CSV has *no* case value for 08-22 | N°0100: "the national cumulative total reaches 5 514 confirmed cases and 2 642 confirmed deaths (47.9%)"; 2 642/5 514 = 47.91% ✓; 1 200 > 1 167 ✓ |

  **Rule applied throughout:** where the aggregator's assignment breaks monotonicity of a cumulative
  series, the value is re-assigned to the column in which it *is* monotone, and the assignment is then
  confirmed against the INSP-stated case-fatality ratio (which pins the cases:deaths pair uniquely).
  Every one of the eight repairs closes to within 0.01 percentage point of INSP's published CFR.
  The **only figure not present anywhere in the CSV** is the cumulative case count for 08-22 (5 514);
  it is taken from INSP N°0100 via `spread_summary.json`, and the anchor rests on it.

  Anchor arithmetic closes independently: N°099 5 458 + 55 notified new + **1 retrospective Haut-Uélé
  case** (N°0100 states it explicitly and excludes it from the day's 55) = **5 514** ✓;
  2 606 + 36 = **2 642** ✓.

* Reporting week ends **Sunday**, re-verified: the AfroWHO weekly series runs 05-24, 05-31, 06-07,
  06-14, 06-21, 06-28, 07-05, 07-12, 07-19, 07-26, 08-02, **08-16** (all Sundays, 7 days apart), and
  WHO SitRep 14 carries "data as of 16 August 2026", a Sunday.
* Horizons = next four Sunday week-endings on/after 2026-08-25, `days_from_anchor` counted from 08-22:
  **+1 2026-08-30 (8 d), +2 2026-09-06 (15 d), +3 2026-09-13 (22 d), +4 2026-09-20 (29 d)**.
  `+0` = `anchor_date`, so cumulative = anchor + running sum of the "new" legs. **The +1 leg spans
  8 days** (23–30 August) because the anchor falls on a Saturday; +2, +3, +4 span 7 days each
  (8 + 7 + 7 + 7 = 29 ✓).
* `current_week_ending` = **2026-08-23** (epidemiological week 34, 17–23 August) — the most recent
  reporting week as of the forecast date. **Six of its seven days (17–22 August) are covered by the
  repo; 23 August is absent** (N°0101 would be published ~24 August and screened ~25–26 August).
  That right-truncation, plus a *second*, partial truncation inside 22 August itself, is what §7
  quantifies.
* Neighbour set (10) = the mandated 9 + Uganda (Uganda re-enters because the affected set is DRC
  alone): **Uganda, South Sudan, Rwanda, Central African Republic, Burundi, Kenya, Republic of the
  Congo, Tanzania, Zambia, Angola**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

## 3. Numbers (`forecasts/all/numbers/2026-08-25.csv`)

### 3.1 Weekly (Sunday) series rebuilt from the repaired daily file + INSP/WHO narrative

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 06-28 | 26 | 1 307 (WHO) | 377 (WHO) | 259 | 110 | 0.425 |
| 07-05 | 27 | 1 624 | 521 | 317 | 144 | 0.454 |
| 07-12 | 28 | 1 963 | 719 | 339 | 198 | 0.584 |
| 07-19 | 29 | 2 423 | 967 | 460 | 248 | 0.539 |
| 07-26 | 30 | 3 262 | 1 437 | 839 (clean 567) | 470 (clean 296) | 0.522 |
| 08-02 | 31 | 3 802 | 1 707 | 540 | 270 | 0.500 |
| 08-09 | 32 | 4 381 | 2 011 | 579 | 304 | 0.525 |
| **08-16** | **33** | **5 021** | **2 378** | **640** | **367** | **0.573** |
| **08-23** | **34** | 5 514 *(6 of 7 days)* | 2 642 *(6 of 7 days)* | **493 → ≈572 (7-day)** | **264 → ≈312** | **0.545** |

Week 33 closes exactly: daily notified confirmations 10–16 Aug were 68, 118, 100, 62, 116, 101, 76 =
**641** against a cumulative difference 5 021 − 4 381 = **640** (the 1-case gap is the Makiso-Kisangani
reconciliation footnoted in N°093). Week 33 deaths 2 378 − 2 011 = **367**; daily 50, 67, 56, 30, 58,
53, 53 = 367 ✓ exactly.

Week 34, day by day from INSP N°095–N°0100: 17 Aug **+84** (Ituri 52, NK 26, HU 6), 18 Aug **+103**
(Ituri 82, NK 12, HU 8, Bas Uélé 1 — **new health zone Viadana**), 19 Aug **+81** (Ituri 56, NK 18,
HU 7; **+1 retrospective Tshopo case**), 20 Aug **+85** (Ituri 63, NK 17, HU 5), 21 Aug **+83**
(Ituri 62, NK 18, HU 3; **new health zone Mutwanga, North Kivu**), 22 Aug **+55** (Ituri 35, NK 16,
HU 4; **+1 retrospective Haut-Uélé case**). Sum of notified = 84+103+81+85+83+55 = **491**; cumulative
difference 5 514 − 5 021 = **493**; the 2-case gap is exactly the two documented retrospective
additions ✓. Six-day mean = 493/6 = **82.2 cases/day**.
Deaths, week 34: 42, 56, 40, 41, 49, 36 = **264** = 2 642 − 2 378 ✓ exactly. Six-day mean **44.0/day**.

**Grossing week 34 to seven days.** Three independent routes:
1. Day-sum + a Sunday estimate. Recent Sundays: 2 Aug 54 (cumulative basis), 9 Aug 87, 16 Aug 76;
   Sunday-to-week-mean ratios 54/77 = 0.70, 87/82.7 = 1.05, 76/91.4 = 0.83, mean **0.86**. Week 34's
   six-day mean is 82.2 ⇒ 23 Aug ≈ 0.86 × 82.2 ≈ **71**; rounded up to **75** for the two-per-week
   retrospective trickle ⇒ week 34 ≈ 493 + 75 = **568**.
2. Trailing seven days (16–22 Aug): 5 514 − 4 945 = **569** cases; 2 642 − 2 325 = **317** deaths.
3. Simple 7/6 gross-up: 493 × 7/6 = **575**; 264 × 7/6 = **308**.

The three bracket 568–575 for cases and 308–317 for deaths.
**Week-34 nowcast adopted: 572 cases and 312 deaths** (deaths/cases 312/572 = 0.545).

### 3.2 Scoring the prior round — it over-forecast, and by how much

`reasoning/2026-08-18_all-forecast.md` nowcast week 33 at **655** cases / **365** deaths against the
realised **640 / 367** — within 2.3% and 0.5%, an excellent nowcast. But its *direction* was wrong.
Its +1 leg (16–23 August, 8 days) had median **795** (50% 716–882, 90% 572–1 065). The realised
16–22 August is **569**, and adding an estimated 23 August at ≈75 gives ≈**644** — **below its lo50 of
716** and only just inside its lo90 of 572. Its week-34 component median was 700 against ≈572
realised (−18%). Its `peak_decline` at +1 was 0.06 and its `reacceleration` 0.16; the realised
week was a ~11% *fall*. The lesson carried forward: **the ascertainment-expansion offset the prior
round applied (halving the raw ×1.13 to ×1.065) was in the right direction but far too small**, and
the growth term is cut hard this round.

### 3.3 Artifact separation — what is a real turn and what is a reporting hole

**Real-turn evidence.**
* Week-on-week: 579 → **640** → **572**, i.e. +10.5% then **−10.6%**. Week 33 is the peak so far.
* **The fall is not a testing artifact — positivity fell on flat-to-higher volume.** National samples
  analysed and confirmations: **404 / 76 = 18.8%** (16 Aug), ~**502 / 84 = 16.7%** (17 Aug: Ituri
  287/52 plus North Kivu 192/26 plus Haut-Uélé 6, Bas-Uélé 6 negative, South Kivu 2 negative),
  **425 / 103 = 24.2%** (18 Aug: Ituri 307/82, NK 101/12, HU 15/8, Bas-Uélé 2/1),
  **422 / 81 = 19.2%** (19 Aug: Ituri 265/56, NK 127/18, HU 30/7),
  **477 / 85 = 17.8%** (20 Aug: Ituri 344/63, NK 117/17, HU 16/5).
  Pooled 16–20 Aug: **429 / 2 230 = 19.2%** at a mean **446 samples/day**.
  Pooled 8–11 Aug: (85+87+78+118)/(400+405+376+516) = **368 / 1 697 = 21.7%** at **424 samples/day**.
  So volume is **+5%** while positivity is **−12%** and counts are **−7%** on the daily basis.
  Counts = volume × positivity, so with volume flat the count fall is carried by positivity — a
  transmission-intensity signal, the mirror image of last round, when volume rose 23–58% at a fifth
  lower positivity and the count rise was half measurement.
* **WHO's own 21-day decomposition (SitRep 14, data 16 Aug)**: nationally cases **+7.4%** and deaths
  **+2.7%** against the preceding 21 days — down from +16.6% / +18.8% a fortnight earlier — but the
  distribution shifted: **Ituri declined (cases −4.8%, deaths −12.6%)** while **North Kivu rose
  +72.4% / +82.1%** and **Haut-Uélé +156.4% / +100.0%**. At health-zone level **Mongbwalu −61.5%** and
  **Nizi −34.8%** against **Bunia +24.9%, Rwampara +31.5%, Katwa +71.6%, Wamba +281.8%,
  Fataki +246.7%, Beni +226.7%, Isiro +150.0%**.
* Ituri, 85% of the epidemic, is falling on its own daily series: week 33 = 53+98+67+41+85+89+63 =
  **496**; week 34 (17–22 Aug) = 52+82+56+63+62+35 = **350** in six days ⇒ 7-day ≈ **408**;
  496 → 408 = **−17.7%**.
* Ituri's response has never been better: contact follow-up **93.0%** on 17 Aug (13 171/15 160),
  87.7% (18), 87.6% (19), 89.3% (20), 87.6% (21); bed occupancy **446–551 patients on 965 beds
  (46–57%)**; ambulance and evacuation performance high.

**Reporting-hole evidence (why the fall must be read cautiously).**
* **22 August is demonstrably incomplete.** Its 55 confirmations (Ituri 35) sit at a ratio of
  55/82.2 = **0.67** of the week's six-day mean, far outside anything Saturdays have shown
  (1 Aug 74/77 = 0.96, 8 Aug 85/82.7 = 1.03, 15 Aug 101/91.4 = 1.10). And the mechanism is visible:
  on 22 August **eight Ituri health zones transmitted no contact-follow-up data**, collapsing the
  province's contact denominator from **13 629 (21 Aug) to 6 940**, while point-of-entry reporting
  completeness fell to 45% in Haut-Uélé, 55.5% in South Kivu, 77.3% in Tshopo and **42.1% in
  Bas Uélé**. No laboratory throughput figures are recorded at all for 21 or 22 August. Excluding
  22 August, 17–21 Aug = 436 over 5 days = **87.2/day** ⇒ a 7-day equivalent of **610**, i.e. only
  −4.7% on week 33 rather than −10.6%.
* **The surveillance funnel is not shrinking.** Alerts recorded: 1 067 (16 Aug) → **1 654** (17 Aug)
  → **1 840** (18 Aug, a record, +72.4% in two days) → 1 588 (20 Aug); validated suspected cases
  272, 394, 389, 301. Contacts under follow-up 19 630 → 24 332 → 22 043 → 19 720 → 23 001 → 23 492 →
  17 127. Traveller volumes at the points of entry **208 687 (16 Aug), 303 830 (20 Aug),
  318 703 (21 Aug), 246 466 (22 Aug)** at 97.6–98.6% screening.
* **Clinical load is flat-to-up, not falling.** National patients in isolation or in treatment
  centres: 751 (16 Aug), 782 (17), 730 (18), **837** (19), 737 (20), 798 (21), **808** (22) — against
  704–777 in week 33. North Kivu ran **205 of 206 beds (99.5%)** on 18 Aug and 196 (95.1%) on 19 Aug,
  with suspected cases from Butembo, Masereka, Vuhovi and Kalunguta still isolated in facilities that
  are **not** transit centres (16 and 22 Aug). Haut-Uélé's census rose 49 → 53 → 53 → 69 → **72** as
  its bed stock was expanded 78 → 130.
* **Geographic expansion has not stopped**: two newly affected health zones in the week —
  **Viadana (Bas Uélé, 18 Aug)** and **Mutwanga (North Kivu, 21 Aug)** — taking the country from 55 to
  **57 of 151**, plus **Mabalako reactivated** (last case 22 Aug, previously 13 June).
* **Positivity in the newest foci is exploding, meaning the counts there are floor estimates**:
  Haut-Uélé **53.3% (8 of 15) on 18 Aug**, 23.3% on 19 Aug, **31.2% on 20 Aug**; Bas-Uélé **50.0%
  (1 of 2) on 18 Aug** — against Ituri 18.1–26.7% and North Kivu 11.9–15.0%.
* **WHO's explicit verdict (16 Aug):** the outbreak "has not yet entered a clear declining phase";
  current interventions "are not yet achieving sufficient speed, coverage or intensity to interrupt
  transmission"; the pattern is a "redistribution of transmission alongside continued geographic
  expansion".

**Verdict:** the peak of the *reported* national curve is behind us (week 33), but the decline is
shallow, partly a reporting hole, and offset by a fast-growing, badly-monitored periphery. The
central path is therefore a **plateau tilting into a slow decline**, not a clean peak-and-fall.

### 3.4 Growth, doubling/halving time, Rt proxy

With W(0) = **572** (week-34 nowcast):
* 1-week: 572/640 = **0.8938/week** → r = ln(0.8938)/7 = (−0.11227)/7 = **−0.01604/day**;
  halving time 0.6931/0.01604 = **43.2 d**.
* 2-week (against week 32's 579): (572/579)^(1/2) = (0.98791)^0.5 = **0.99394/week** →
  r = ln(0.99394)/7 = (−0.006078)/7 = **−0.00087/day**.
* 3-week (against clean week 30, 567 — using WHO's 540 for week 31 as the alternative base gives the
  same sign): (572/540)^(1/3) = (1.05926)^(1/3) = **1.01938/week** → r = ln(1.01938)/7 =
  0.019196/7 = **+0.00274/day**.
* Rt proxy (Wallinga–Lipsitch with a gamma generation interval, mean 15 d, sd 9 d ⇒ shape
  k = (15/9)² = 2.7778, scale θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  * r = −0.01604 → (1 − 0.08661)^2.7778 = exp(2.7778 × ln 0.91339) = exp(−0.25162) = **0.78**
  * r = −0.00087 → (1 − 0.00469)^2.7778 = exp(−0.01305) = **0.99**
  * r = +0.00274 → (1 + 0.01481)^2.7778 = exp(0.04083) = **1.04**
  **Rt proxy 0.78–1.04**, straddling 1 with the most recent window clearly below — against
  **1.11–1.29** last round, 1.01–1.16 the round before. On the reported series this is a genuine
  regime change. The artifact-corrected variant (dropping 22 August, W(0) = 610) gives
  610/640 = 0.953 → r = −0.00688/day → Rt = **0.90**, still below 1.

### 3.5 Central path — component model

Weekly components (7-day equivalents) and their forward multipliers:

| Component | wk 32 | wk 33 | wk 34 (est.) | ×wk35 | ×wk36 | ×wk37 | ×wk38 | wk35–38 |
|---|---|---|---|---|---|---|---|---|
| Ituri | ≈446 | **496** | **408** | 0.96 | 0.94 | 0.92 | 0.90 | 392, 368, 339, 305 |
| North Kivu | ≈80 | **112** | **125** | 1.06 | 1.04 | 1.00 | 0.97 | 133, 138, 138, 134 |
| Haut-Uélé | ≈45 | **28** | **38** | 1.15 | 1.12 | 1.08 | 1.04 | 44, 49, 53, 55 |
| Tshopo + Bas Uélé | ≈3 | **4** | **2** | — | — | — | — | 4, 5, 6, 7 |
| **Total (notification basis)** | ≈574 | **640** | **573** | | | | | **573, 560, 536, 501** |

Provincial week-34 arithmetic: North Kivu 17–22 Aug = 26+12+18+17+18+16 = **107** in six days ⇒
7-day ≈ **125** against week 33's 15+18+25+16+19+8+11 = **112** (**+12%**). Haut-Uélé
6+8+7+5+3+4 = **33** in six days ⇒ ≈**38** against week 33's 28 (one missing HU day) (**+37%**).
Ituri 350 in six days ⇒ ≈**408** against 496 (**−17.7%**). The component total 573 lands within 0.2%
of the 572 top-down nowcast ✓.

Multiplier justification. **Ituri down 4–10%/week**: WHO records the province's 21-day cases at
−4.8% and deaths at −12.6%, Mongbwalu −61.5% and Nizi −34.8%, its contact follow-up at the
outbreak's best (up to 93.0%), 414–519 spare beds and near-100% ambulance success — but Bunia
(+24.9%), Rwampara (+31.5%) and Fataki (+246.7%) are still rising inside it, so the decline is
capped at a gentle slope, not a collapse. **North Kivu up then flat**: +72.4% over 21 days, a 13th
health zone (Mutwanga, 21 Aug), Mabalako reactivated, beds at 81–99.5% with suspects held in
non-transit facilities, screening refusals and unpaid providers (only 5 of 18 paid on 19 Aug); but
its follow-up has held at 80.1–82.8% every day of the week and its positivity is the country's lowest
(11.9–15.0%), so the growth decelerates. **Haut-Uélé up sharply**: +156.4% over 21 days, positivity
23–53%, contact follow-up 56.6–77.9%, six points of control on strike 15–22 Aug for want of
remuneration, stockouts of inputs/PPE/water at every activated point, 1 of 13 planned laboratories
operational — the growth is real *and* under-measured, but its bed stock was raised 78 → 130 and its
follow-up recovered to 77.9% on 22 Aug, so the multiplier decays.

**Retrospective backfill allowance +8/week.** Documented case backfills in the last 10 days:
Makiso +1 (15 Aug), Tshopo +1 (19 Aug), Haut-Uélé +1 (22 Aug) = **3 cases in 8 days ≈ +3/week** —
a trickle far below July's episodic rate (DHIS2 clean-up 17 Jun; WHO reallocation of 77 cases 5 Jul;
+272 on 22 Jul; Haut-Uélé 16 → 38 on 25 Jul). The allowance is set at +8/week rather than +3 to carry
the expected catch-up from the eight silent Ituri health zones of 22 August; the residual
possibility of a July-scale batch event (+272) is carried in the upper 90% leg, not in the median.

⇒ weekly path 581, 568, 544, 509. Top-down cross-check from W(0) = 572 at ×1.015, ×0.98, ×0.96,
×0.94: 581, 569, 546, 513. The two converge within 1%.
**Adopted weekly medians: 580, 565, 545, 510.**

Mapping onto the horizons (the +1 leg is 8 days, 23–30 August):
* +1 = residual of week 34 (23 August alone, at the Sunday-adjusted ≈**75**) + week 35 (**580**) =
  **655**.
* +2 = week 36 = **565**; +3 = week 37 = **545**; +4 = week 38 = **510**.
* Daily-rate check: 655/8 = 81.9/day, 565/7 = 80.7, 545/7 = 77.9, 510/7 = 72.9 — against the current
  82.2/day (six-day) or 81.7/day (7-day equivalent). Flat, then a gentle slide.

Cumulative: 5 514 + 655 = **6 169**; + 565 = **6 734**; + 545 = **7 279**; + 510 = **7 789**.
Weekly-equivalent ratios against the current 572: 580/572 = **1.014**, 565/572 = **0.988**,
545/572 = **0.953**, 510/572 = **0.892** — a **near-flat +1 then a 1%, 5% and 11% cumulative
decline**. No hard turning point is imposed; §4 accordingly gives `peak_decline` only 0.09 at +1,
rising to 0.31 at +4, with `plateau` carrying the largest single change-regime mass early.

### 3.6 Deaths (data-estimated CFR, lagging cases)

Weekly deaths ÷ weekly new cases: 0.584 (wk28), 0.539 (29), 0.522 clean (30), 0.500 (31),
**0.525** (32), **0.573** (33), **0.545** (34 est.) — up for three weeks then easing.
Cumulative CFR: 44.1% (26 Jul) → 44.9% (2 Aug) → 45.9% (9 Aug) → **47.4%** (16 Aug) → **47.9%**
(22 Aug); weekly increments **+0.8, +1.0, +1.5, +0.5** points — decelerating in the last week.
Known-outcome CFR = 2 642/(2 642 + 1 200) = 2 642/3 842 = **68.8%**.
Provincial spread (Africa CDC, 7 Aug): South Kivu 33.3% to North Kivu 67.0%; INSP put North Kivu at
68.8% against Ituri 41.7% on 2 August, a 27-point gap it reads as very late detection. Community
deaths remain 43.9–69.0% of each day's confirmed deaths: **30 of 53 (56.6%)** on 16 Aug, 29 of 42
(69.0%) on 17, 35 of 56 (62.5%) on 18, 23 of 40 (57.5%) on 19, 18 of 41 (43.9%) on 20, 27 of 49
(55.1%) on 21, 23 of 36 (63.9%) on 22.

**Path adopted: 0.545, 0.540, 0.535, 0.530** — near-flat with a slight easing.
*Downward pressure:* WHO records Ituri's deaths falling faster than its cases (−12.6% vs −4.8%);
Ituri follow-up up to 93.0% and 414–519 spare beds should shorten presentation delay.
*Upward pressure:* North Kivu's ≈67–69% lethality with its share of national cases rising from
112/640 = 17.5% (wk 33) to 125/572 = 21.9% (wk 34); Haut-Uélé's in-hospital lethality (Pawa 82.4%);
the **206 unallocated Ituri treatment-centre deaths** (see §7); post-mortem swab coverage of Ituri
death alerts falling to 54.4% (18 Aug) and 54.9% (20 Aug). Net: flat, easing marginally.

New deaths: 655 × 0.545 = **357**; 565 × 0.540 = **305**; 545 × 0.535 = **292**;
510 × 0.530 = **270**. Cumulative **2 999, 3 304, 3 596, 3 866**; cumulative CFR
2 999/6 169 = **48.6%** → 3 304/6 734 = **49.1%** → 3 596/7 279 = **49.4%** →
3 866/7 789 = **49.6%** — increments **+0.7, +0.5, +0.3, +0.2** points, a decelerating continuation of
the observed 44.9 → 45.9 → 47.4 → 47.9% rise. The rise is arithmetically forced: the weekly ratio
(0.530–0.545) sits above the cumulative CFR (0.479) and therefore drags it upward.

### 3.7 Intervals

Bands are placed on the cumulative **increment**, so every cumulative quantile is ≥ the anchor and
monotone in horizon. Relative to the prior round they are **wider at +1** — because directional
ambiguity has *returned* (the national curve turned down while WHO says no clear decline and the
periphery accelerates) and because the current week carries **two** truncations rather than one
(the missing 23 August *and* the demonstrably incomplete 22 August) — and of similar width from +2.

Increment multipliers — 90%: [0.66, 1.42], [0.58, 1.56], [0.51, 1.68], [0.45, 1.80];
50%: [0.88, 1.13], [0.83, 1.19], [0.79, 1.24], [0.75, 1.29].
Worked example at +4, where the median case increment is **2 275**:
lo90 = 5 514 + 0.45 × 2 275 = 5 514 + 1 024 = **6 538**; lo50 = 5 514 + 0.75 × 2 275 = **7 220**;
hi50 = 5 514 + 1.29 × 2 275 = **8 449**; hi90 = 5 514 + 1.80 × 2 275 = **9 609**.

Weekly-new legs compound week-on-week ratio uncertainty (observed clean ratios 1.224, 1.069, 1.357,
1.233, 0.952, 1.072, 1.105, **0.894**, plus the reported-basis extremes 1.82 and 0.64 produced by the
July backfill): +4 weekly new cases **240–918**, so both a genuine sustained decline to ~42% of the
current level and a periphery-driven rebound to 1.6× sit inside the 90% band.
Death bands combine the case bands with a weekly death:case range of **0.40–0.65** (90%) and
**0.48–0.60** (50%), and the death *cumulative* multipliers are widened relative to cases
(90%: [0.60, 1.50] → [0.40, 1.88]; 50%: [0.85, 1.17] → [0.72, 1.33]) for the documented death-side
backlog: **84 (12 Aug) → 98 (13 Aug) → 130 (15 Aug) → 187 (19 Aug) → 206 (20 Aug)** confirmed Ituri
treatment-centre deaths still awaiting allocation, and the retrospective death events of 2 Aug (+9
attached retrospectively), 6 Aug (+22) and 8 Aug (+15).
Implied cumulative CFR at matching quantile pairs: **+1** 48.0 / 48.4 / 48.6 / 48.9 / 49.3%;
**+4** lo90 3 132/6 538 = **47.9%**, lo50 48.8%, median 49.6%, hi50 50.5%, hi90 4 943/9 609 =
**51.4%** — in band at every horizon, bracketing the observed 47.9% and comfortably inside the
envelope the outbreak has shown (provincial 33.3–68.8%, known-outcome 68.8%).

## 4. Turning points (`forecasts/all/turning_points/2026-08-25.csv`)

**Operational classification** (endpoint of +k, not the extreme touched; up-then-down → plateau), on
weekly reported new confirmed cases W(+k) against the current W(0) = **572** (week-34 nowcast):

* `continued_trend`: the present regime — **a high plateau in which a declining epicentre is being
  partly offset by an accelerating periphery, net slightly down** — is still running at the endpoint:
  W(+k) ∈ roughly [0.85, 1.15] × 572 = **[486, 658]** with no new direction established.
* `peak_decline`: the week-33 peak is confirmed and a **sustained** decline is established —
  W(+k) < 0.78 × 572 = **446** with ≥ 2 consecutive declining weeks at the endpoint.
* `plateau`: the decline **stalls** and the curve goes flat at or above the current level —
  W(+k) ∈ [0.95, 1.20] × 572 = **[543, 686]** with no sustained trend (this is the "North Kivu +
  Haut-Uélé exactly offset Ituri" scenario, and where up-then-down paths land).
* `reacceleration`: W(+k) > 1.20 × 572 = **686** and rising at the endpoint.

**Current regime read.** Rt proxy **0.78–1.04** (0.90 on the artifact-corrected variant); reported
weekly new cases 579 → 640 → 572; positivity 21.7% → 19.2% on 5% *more* samples; Ituri −17.7% on the
week and −4.8% on WHO's 21-day comparison with Mongbwalu −61.5% and Nizi −34.8%. Against that:
North Kivu +72.4% and Haut-Uélé +156.4% over 21 days, two new health zones (Viadana 18 Aug,
Mutwanga 21 Aug) plus Mabalako reactivated, record alert volume (1 840 on 18 Aug), a rising isolation
census (730–837), Haut-Uélé positivity at 53.3%, and WHO's explicit "not yet a clear declining
phase". So mass migrates out of `continued_trend` with horizon and is split between **`plateau`
(largest change regime early — the redistribution scenario)** and **`peak_decline` (largest at +4)**,
with `reacceleration` held at a meaningful 0.14–0.20 because the *periphery* is itself accelerating.

**Artifact vs real turn.** The 55-case day of **22 August is explicitly treated as a reporting hole,
not a turn** (eight Ituri health zones silent, contact denominator halved 13 629 → 6 940, no
laboratory throughput reported, point-of-entry completeness 42–77% in four provinces); this is why
`peak_decline` at +1 is only **0.09** despite the raw quantile arithmetic supporting more. The two
retrospective case additions (Tshopo 19 Aug, Haut-Uélé 22 Aug) and the 206 unallocated deaths are
database events and do **not** raise `reacceleration`.

**Quantitative tie to §3.7** — probabilities were read off the weekly-new quantile legs, then
discounted for the "sustained" / "rising at the endpoint" qualifiers:
* P(W(+1) > 686 weekly ⇔ 784 over the 8-day leg): legs (0.50, 655), (0.75, 753), (0.95, 917) ⇒
  0.75 + 0.20 × (784−753)/(917−753) = 0.788 ⇒ P = **0.212** → discounted to **0.14** ✓
* P(W(+2) > 686): legs (0.50, 565), (0.75, 684), (0.95, 859) ⇒ 0.75 + 0.20 × 2/175 = 0.752 ⇒
  P = **0.248** → **0.17** ✓
* P(W(+3) > 686): legs (0.50, 545), (0.75, 692) ⇒ 0.50 + 0.25 × 141/147 = 0.740 ⇒ P = **0.260** →
  **0.19** ✓
* P(W(+4) > 686): legs (0.50, 510), (0.75, 678), (0.95, 918) ⇒ 0.757 ⇒ P = **0.243** → **0.20**
  (smoothed upward rather than down, because a periphery-driven rebound needs *time*: Haut-Uélé and
  North Kivu are documented to be accelerating and a rebound is more, not less, plausible at 29 days
  than at 22) ✓
* P(W(+1) < 446 weekly ⇔ 510 over 8 days): legs (0.05, 445), (0.25, 570) ⇒
  0.05 + 0.20 × 65/125 = **0.154** → discounted hard to **0.09**: a single low week — the more so with
  23 August missing and 22 August incomplete — cannot be a *sustained* decline ✓
* P(W(+2) < 446): legs (0.05, 339), (0.25, 463) ⇒ 0.05 + 0.20 × 107/124 = **0.223** → **0.17** ✓
* P(W(+3) < 446): legs (0.25, 425), (0.50, 545) ⇒ 0.25 + 0.25 × 21/120 = **0.294** → **0.24** ✓
* P(W(+4) < 446): legs (0.25, 377), (0.50, 510) ⇒ 0.25 + 0.25 × 69/133 = **0.380** → **0.31** ✓
* `plateau` takes the residual redistribution mass, **0.28 / 0.29 / 0.28 / 0.26**, which is high by
  the standards of the previous rounds precisely because WHO's 16 August analysis describes a
  *redistribution* rather than a decline: Ituri down 4.8% exactly offset by North Kivu up 72.4% and
  Haut-Uélé up 156.4% produced a national **+7.4%**.

**DRC cases:** continued_trend **0.49 / 0.37 / 0.29 / 0.23**; plateau **0.28 / 0.29 / 0.28 / 0.26**;
peak_decline **0.09 / 0.17 / 0.24 / 0.31**; reacceleration **0.14 / 0.17 / 0.19 / 0.20**
(each set sums to 1.00; any_substantial_change **0.51 / 0.63 / 0.71 / 0.77**).

**DRC deaths** lag cases (onset-to-death interval, plus the demonstrated retrospective death
harmonisation and the 206 unallocated treatment-centre deaths), so every death
`any_substantial_change` is set strictly below the case value at the same horizon:
**0.47 / 0.58 / 0.66 / 0.72** versus 0.51 / 0.63 / 0.71 / 0.77. Allocation: continued_trend
**0.53 / 0.42 / 0.34 / 0.28**; plateau **0.26 / 0.27 / 0.26 / 0.24**; peak_decline
**0.09 / 0.16 / 0.23 / 0.30**; reacceleration **0.12 / 0.15 / 0.17 / 0.18**. All values interior; the
series are point-in-time and are not required to be monotone (continued_trend falls, the other three
rise, and case reacceleration is deliberately smoothed against its raw non-monotone reading).

**Uganda has no rows.** With the outbreak declared over on 28 July, the full 42 days elapsed and zero
contacts under follow-up, there is no regime to change; its re-introduction hazard lives entirely in
§5.

## 5. Spillover (`forecasts/all/spread/2026-08-25.csv`)

`source_countries = DRC`. Ten neighbours + `ANY_NEIGHBOUR`. Terminal (+4, 29 days) importation
probabilities and their drivers, all in-repo:

* **Uganda 0.325** (prior round 0.310). Realized precedent: 20 confirmed cases, **15 imported**, most
  recently a DRC–Uganda truck driver symptomatic 15 June, entering 19 June, isolated 20 June. WHO
  (data 2 Aug) states Uganda "remains at high risk of reintroduction because of the ongoing outbreak
  in the neighbouring Democratic Republic of the Congo", naming the Ariwara–Aru–Mahagi corridor
  towards West Nile and the Bunia–Nizi–Mahagi, Bunia–Tchomia (Lake Albert) and Beni–Kasindi routes.
  **Three border-facing changes this round, all upward:** (i) **Mutwanga (North Kivu) became newly
  affected on 21 August** — a health zone on the Uganda border in the Rwenzori/Kasindi–Bwera corridor,
  its single case a community death confirmed by post-mortem swab with no stated route of
  introduction; (ii) **Ariwara reactivated**, its last confirmed case moving from 20 July (`silent`
  last round) to **17 August**, on the very corridor WHO names; (iii) **Tchomia active to 22 August**
  (the Lake Albert/Kasenyi crossing) with Beni, Butembo, Katwa and Mabalako all active to 22 August
  and Kyondo to 21 August. WHO's North Kivu 21-day figures (+72.4% cases, Katwa +71.6%, Beni +226.7%)
  make the Uganda-adjacent province the fastest-growing large province. Detection at the border is
  failing: only **1 of 11 (9.09%)** of Ituri's strategic points of entry functioned without
  interruption on 20, 21 and 22 August, and nationally only **36.0% (9 of 25)** of strategic points
  were functional on 22 August, against traveller volumes of **303 830 (20 Aug), 318 703 (21 Aug),
  246 466 (22 Aug)** at 97.6–98.6% screening yielding **only 1–10 alerts a day** (one alert nationally
  on 20 August); point-of-entry providers are unpaid (only 5 of 18 paid in North Kivu, 19 Aug).
  *Base rate:* 0 events in the 9 weeks since 21 June ⇒ Jeffreys posterior weekly hazard
  0.5/9.5 = 0.0526 ⇒ over 29 d = 4.14 weeks, 1 − 0.9474^4.14 = 1 − exp(−0.2237) = **0.200**; lifted
  for the larger epidemic (5 514 vs 4 945), Mutwanga, Ariwara's reactivation and the point-of-entry
  failure; trimmed for hardened Ugandan controls (**3 525 persons tested for 20 cases = 0.57%
  positivity**, 831/831 contacts completed, 0 under follow-up, mobile laboratories at Bwera and Arua
  under 24 h, the joint Kasenyi cross-border laboratory, participation in the **14–15 August Bangui
  multi-country cross-border framework meeting**) ⇒ **0.325**.
  P(local | imported) ≈ **0.40** (5 local followed 15 imports, against full contact completion)
  ⇒ local **0.130**.
* **South Sudan 0.190** (prior 0.180). Haut-Uélé, which borders it, is now the **fastest-growing
  province in relative terms: +156.4% cases and +100.0% deaths over 21 days (WHO, 16 Aug)**, with
  **Wamba +281.8%** and **Isiro +150.0%**; Isiro active to 22 Aug, Gombari / Boma Mangbetu / Wamba to
  20 Aug, Pawa to 16 Aug, on 6 of 13 health zones. Its **positivity is the country's highest —
  53.3% (8 of 15) on 18 Aug, 23.3% on 19 Aug, 31.2% on 20 Aug** — i.e. transmission is outrunning
  detection. Contact follow-up **56.6–65.2%** on 19–21 Aug (recovering to 77.9% on 22 Aug); only
  **11 of 38 priority points of entry** activated (28.9%, 17 Aug) of which **six (Dusu, Apodo,
  Aungba, PK6 Route Niangara, Gossamu, Magambe) have been on strike for want of remuneration
  continuously from 15 to 22 August**, reporting completeness falling to **45% (5 of 11)** on 22 Aug;
  stockouts of inputs, PPE and water at every activated point; no transport for supervision or
  burials; 1 of 13 planned laboratories operational. *Offsets:* Priority 1B; a repeat readiness
  assessment showing significant improvement; regional deployment ongoing; attendance at the Bangui
  cross-border meeting. Local **0.070**.
* **Central African Republic 0.088** (prior 0.080). **Bas Uélé, which borders CAR, doubled**: a second
  confirmed case and a **second health zone, Viadana, on 18 August** (positivity 50.0%, 1 of 2
  samples), with the province now in the point-of-entry table at **19 planned points and 42.1%
  reporting completeness** and its **strategic-point functionality at 57%**; **three isolated alerts
  absconded at night at Poko on 18 August**; one patient held at the Limba transit centre (Viadana)
  with 3 beds; provincial contact follow-up **18.6–18.9% on 16–18 August**, recovering only to
  **51.3–59.5%** on 19–22 August, INSP attributing the weakness to insufficient response teams and
  community resistance. *Offsets:* CAR completed a repeat readiness assessment (WHO, 16 Aug), has an
  ongoing regional deployment, and **hosted the 14–15 August Bangui meeting** at which CAR, DRC, the
  Republic of the Congo, South Sudan and Uganda identified priority risk corridors and drafted a
  multi-country cross-border collaboration framework — the most concrete preparedness event of the
  round, which is why the lift is smaller than last round's 0.055 → 0.080 step. Local **0.033**.
* **Rwanda 0.082** (prior 0.075). Borders North Kivu, at **+72.4% cases and +82.1% deaths** over
  21 days, now **13 of 34 health zones** after **Mutwanga (21 Aug)** and with **Mabalako reactivated**
  (last case 22 Aug after 13 June). Its isolation ran **205 of 206 beds (99.5%) on 18 August** and
  196 (95.1%) on 19 August, with suspected cases from Butembo, Masereka, Vuhovi and Kalunguta still
  held in facilities that are **not** transit centres (16 and 22 Aug). *Offsets:* the Rwanda-adjacent
  Goma health zone is `ended` (last case 25 May) and Rwanda completed a repeat readiness assessment.
  Local **0.030**.
* **Burundi 0.045** (prior 0.042). Adjacent South Kivu is `ended` (last case 29 May; 3 positives of
  ~300 samples = 1.0%) but its suspected-case load **rose through the week — 14 hospitalised on
  17 Aug, 20 on 18, 25 on 19–20, 27 on 21, 29 on 22 August** — and only 5 of its 9 points of control
  reported on 22 August (55.5%); North Kivu's rise lifts the Bukavu-bound axis marginally. Regional
  deployment ongoing in Burundi; Priority 1B. Local **0.017**.
* **Republic of the Congo 0.041** (prior 0.038). The Tshopo/Kisangani riverine-urban hub: 7 of 23
  health zones, Makiso-Kisangani active to 16 Aug, Tshopo HZ to 13 Aug, Kabondo to 12 Aug; the
  province **transmitted no point-of-entry data at all on 19 August**, has only **17 of 22 points
  activated at 57.1% completeness** (19 and 22 Aug), has **no isolation facility at its points of
  control**, holds only 4–6 patients on 12–14 beds, and lacks means of transport for supervision.
  *Offsets:* RoC completed a repeat readiness assessment (**new this round**) and attended the Bangui
  meeting. Local **0.015**.
* **Kenya 0.030** (prior 0.028). No DRC land border; exposure via the Mombasa–Kampala corridor and
  air travel, and Uganda is case-free; Kenya completed a repeat readiness assessment and had
  designated isolation units assessed with SOPs finalised. Lifted only with the national epidemic.
  Local **0.011**.
* **Tanzania 0.022, Zambia 0.014, Angola 0.012** (prior 0.021 / 0.013 / 0.011). No affected zone
  adjacent (South Kivu `ended`); all three are among the **eight** high-priority countries with
  completed repeat readiness assessments (Angola, CAR, South Sudan, Tanzania, Kenya, Republic of the
  Congo, Rwanda, Zambia — WHO, 16 Aug). Lifted only with the national epidemic.
  Local **0.008 / 0.005 / 0.004**.

Hazards are accumulated with weights **0.26 / 0.50 / 0.76 / 1.00**, i.e. days elapsed from the anchor
(8/15/22/29 → 0.276/0.517/0.759/1.000) shaded slightly down at +1 and +2 because the border-adjacent
components (Mutwanga newly seeded, Ariwara reactivated, Bas Uélé doubled, North Kivu and Haut-Uélé
accelerating) are **growing** rather than constant.

`ANY_NEIGHBOUR = 1 − Π(1 − pᵢ)`: imported **0.204 / 0.361 / 0.503 / 0.613**
(Σpᵢ = 0.222 / 0.426 / 0.645 / 0.849; max pᵢ = 0.085 / 0.163 / 0.247 / 0.325 — the bound
max ≤ ANY ≤ Σ holds at every horizon); local **0.081 / 0.153 / 0.224 / 0.286**
(Σpᵢ = 0.084 / 0.163 / 0.246 / 0.323; max pᵢ = 0.034 / 0.065 / 0.099 / 0.130).
Worked example at +4 imported: Π(1−pᵢ) = 0.675 × 0.810 × 0.912 × 0.918 × 0.955 × 0.959 × 0.970 ×
0.978 × 0.986 × 0.988 = 0.38743 ⇒ ANY = **0.6126 → 0.613**. Every series is non-decreasing,
local ≤ imported for each neighbour and for the aggregate, and all probabilities are interior
(minimum 0.001, maximum 0.613). Readiness-based dampening is **evidence-based** (Priority 1A/1B/2
tiers; 58% average readiness among Priority 1 and 2; 31 of 47 Member States with updated assessments,
66%; eight named repeat assessments; named regional deployments in Burundi, CAR, DRC and South Sudan;
the 14–15 August Bangui multi-country framework). The assumed *sensitivity of neighbour detection*,
which sets the local:imported ratio at **0.40 for Uganda and 0.37 elsewhere**, is flagged as a
**structural prior**; only Uganda's ratio is data-anchored (5 local infections followed 15 imports).

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-08-25.csv`)

Signals triangulated for DRC at **2026-08-22**:

1. **Observed-vs-plausible CFR.** Reported 2 642/5 514 = **47.9%**. The provincial spread runs
   33.3% (South Kivu) to ~67–69% (North Kivu), with **Ituri — the best-ascertained province** (most
   decentralised laboratories, 965 beds at 46–57% occupancy, contact follow-up up to 93.0%) — at
   **41.7%** on 2 August. Taking a true CFR ≈ **36%** and death ascertainment **0.73**:
   true deaths = 2 642/0.73 = **3 619**; true cases = 3 619/0.36 = **10 053**;
   case reporting rate = 5 514/10 053 = **0.549**. At 0.76 / 37%: 3 476 / 9 395 ⇒ **0.587**.
   At 0.70 / 35%: 3 774 / 10 783 ⇒ **0.511**. Central ≈ **0.55–0.59**.
2. **Contact identification remains the binding gap.** Africa CDC (12–15 Aug): the published
   follow-up rate covers only the contacts *already listed*; with about **eight contacts listed per
   confirmed case against a target of 40–60**, true contact-tracing coverage is **17.7–26.5% of the
   78 000–118 000 expected** for the 1 958 cases of the previous three weeks. INSP's ring metric
   corroborates: only **23 of 115 rings** opened in Ituri on 14 August (20.0%) and **21 of 171** on
   15 August (**12.3%**), addresses that could not be found being the stated reason.
3. **Ascertainment has held at its improved level rather than improving further.** Contact follow-up
   **82.2 / 84.1 / 84.0 / 82.9 / 85.5 / 84.4 / 83.4%** on 16–22 August, with **Ituri at 93.0%**
   (13 171/15 160) on 17 August and Tshopo at 99–100% throughout; sample volume flat-to-up at
   **404, ~502, 425, 422, 477** per day on 16–20 August against 400–516 in week 33; alert volume at a
   record **1 840 on 18 August** (+72.4% in two days from 1 067 on 16 August).
4. **Whole provinces and health zones still do not report.** **Eight Ituri health zones transmitted
   no contact-follow-up data on 22 August**, collapsing Ituri's denominator from 13 629 to **6 940**;
   **11 Ituri health zones did not report on 16 August**. **Bas Uélé** contact follow-up
   **18.6–18.9%** on 16–18 August, only 51.3–59.5% on 19–22 August, point-of-entry completeness
   **42.1%** on 22 August. **Haut-Uélé** at 56.6–65.2% follow-up, six points of control on strike
   15–22 August, reporting completeness **45%** on 22 August, 1 of 13 planned laboratories.
   **Tshopo** transmitted **no point-of-entry data at all on 19 August** and reports 57.1%
   completeness.
5. **Positivity in the newest foci proves detection lags transmission there.** Haut-Uélé **53.3%
   (8 of 15) on 18 Aug**, 23.3% on 19 Aug, **31.2% on 20 Aug**; Bas-Uélé **50.0% (1 of 2) on 18 Aug**
   — against Ituri 18.1–26.7% and North Kivu 11.9–15.0%. A province where a third to a half of
   samples are positive is testing only the most obvious cases.
6. **Alert-side ascertainment is capped and volatile.** Of validated suspected cases, **270 of 272
   (99.3%)** were investigated on 16 August but only **291 of 394 (73.9%)** on 17 August — "the
   weakest investigation performance of the period" — then 388 of 389 (99.7%) on 18 August and
   **239 of 301 (79.4%)** on 20 August; alert *verification* was 89.7% (16 Aug), **74.9% (17 Aug)**,
   88.9% (18 Aug) and 84.4% (20 Aug). **685 of the verified alerts were invalidated on 16 August**,
   prompting the creation of teams in Ituri and Tshopo to review invalidated alerts. "Weak escalation
   of alerts" remains a standing surveillance challenge.
7. **Ascertainment at death exceeds ascertainment at case but is demonstrably incomplete — and it
   deteriorated this week.** Ituri death alerts against post-mortem swabs: **85 → 58 (68.2%)** on
   17 Aug, **103 → 56 (54.4%)** on 18 Aug, **82 → 62 (75.6%)** on 19 Aug, **82 → 45 (54.9%)** on
   20 Aug, **93 alerts with 60 of the 76 handled swabbed (78.9%)** on 21 Aug, **12 swab failures** on
   22 Aug — against 76–92% in early August. Safe burials 73 / 79 / 77 / 63 / 72 against those alerts
   (77.4% on 21 Aug). Community deaths remain **43.9–69.0%** of each day's confirmed deaths. Deaths
   are frequently the detection event and are actively swabbed post mortem, which is why death
   ascertainment exceeds case ascertainment — but 20–45% of death alerts go unswabbed, a burial
   vehicle was stoned at Mungamba (19 Aug) and a response team was **chased with machetes at Kilo**
   (22 Aug).
8. **Measured backlog, growing on the death side.** Confirmed Ituri treatment-centre deaths still
   "to be allocated" by health zone: **84 (12 Aug) → 98 (13 Aug) → 130 (15 Aug) → 187 (19 Aug) →
   206 (20 Aug)**. Retrospective case additions: Tshopo +1 (19 Aug), Haut-Uélé +1 (22 Aug).
9. **Access, refusal and security.** **14 refusals of isolation** in the Rwampara, Bunia, Kilo, Damas
   and Mongbwalu health zones and **14 patients absconding** from Ituri centres on 21 August; three
   isolated alerts absconding at night at Poko (Bas Uélé, 18 Aug); two patients absconding from
   Bambu for lack of food (18 Aug); six suspected cases not isolated at Rwampara because of refusal
   (18 Aug); resistance to safe burial recorded in five or six health zones on each day 17–22 August;
   point-of-entry providers unpaid in Ituri and North Kivu (only 5 of 18 paid, 19 Aug) and six
   Haut-Uélé points on strike.

⇒ **DRC cases reporting_rate 0.575** (50% 0.490–0.660; 90% 0.365–0.780) ⇒ underreporting_rate
**0.425** (0.340–0.510; 0.220–0.635) and factor **1.74** (1.52–2.04; 1.28–2.74).
The **median is unchanged** from last round: signal 3 (surveillance denominators still expanding,
follow-up holding above 82%, Ituri touching 93%) is offset by signals 4 and 5 (eight silent Ituri
health zones, Bas Uélé at 18.6%, Haut-Uélé positivity 53.3%). The lower 90% leg is nudged
0.370 → **0.365** for the newly documented Haut-Uélé/Bas-Uélé detection deficit.

**DRC deaths reporting_rate 0.710** (0.625–0.785; 0.495–0.880) ⇒ **0.290** (0.215–0.375;
0.120–0.505) and factor **1.41** (1.27–1.60; 1.14–2.02).
This is a small **deterioration** on last round's 0.715, driven by signal 7 (post-mortem swab
coverage of Ituri death alerts fell to 54.4% on 18 Aug and 54.9% on 20 Aug, against 76–92% in early
August) and signal 8 (**206** unallocated treatment-centre deaths against 130).

Factor legs mirror correctly: 1/0.575 = 1.74 (median), 1/0.660 = **1.52** is the *lo50*,
1/0.490 = **2.04** the *hi50*, 1/0.780 = **1.28** the *lo90*, 1/0.365 = **2.74** the *hi90*; and for
deaths 1/0.710 = 1.41, 1/0.785 = 1.27, 1/0.625 = 1.60, 1/0.880 = 1.14, 1/0.495 = 2.02.

**Arithmetic closure.** Implied true CFR = (2 642/0.710)/(5 514/0.575) = 3 721/9 589 = **38.8%**
against the reported 47.9%; and 0.388 × (0.710/0.575) = 0.388 × 1.2348 = **0.479** — the reported CFR
is exactly the true CFR times the death:case ascertainment ratio. That same **1.235** ratio is what
forces the reported-CFR path of §3.6 to rise rather than sit flat.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast), so the "Uganda ≤ DRC"
constraint is vacuous. Had it applied it would have been **violated**: Uganda tested **3 525 persons
for 20 confirmed cases (0.57% positivity)** by 28 July, completed **831/831** contact follow-ups and
holds 0 contacts under follow-up, implying a reporting rate ≈ **0.90** — far *above* DRC's 0.575.
Emitting no Uganda row is therefore the coherent choice, not an omission.

## 7. Late reporting for the 2026-08-23 cohort (`forecasts/all/future_underreporting/2026-08-25.csv`)

Right-truncation for epidemiological week 34 (17–23 August) as seen on 25 August: the repo's newest
INSP report is **N°0100 for the reporting day of 22 August** (screened 24 August), so **one of the
week's seven days (23 August) is missing** — the same one-day truncation as last round. At the
observed 82.2 cases/day and 44.0 deaths/day, Sunday-adjusted, that day is worth ≈**75 cases** and
≈**45 deaths**. What is outstanding:

* the single missing report day (≈1/7 = 14.3% at face value, ≈13% Sunday-adjusted);
* **22 August is itself demonstrably incomplete** — eight Ituri health zones transmitted no
  contact-follow-up data, Ituri's contact denominator halved (13 629 → 6 940), the day's national
  confirmations fell to **55** (Ituri 35) against a six-day mean of 82.2, point-of-entry reporting
  completeness fell to **45%** (Haut-Uélé), 55.5% (South Kivu), 77.3% (Tshopo) and **42.1%**
  (Bas Uélé), and **no laboratory throughput was reported for either 21 or 22 August**. This second,
  partial truncation on top of the missing day is the single reason `unreported_this_week` is
  **higher** this round than last (0.563 vs 0.540) despite identical day-count truncation;
* **no WHO weekly consolidation for the week ending 23 August** (latest AfroWHO weekly =
  **2026-08-16**, screened 19 August), and WHO consolidations have previously reallocated cases
  (77 on 5 July) and quantified batch reporting (**272 cases and 174 deaths** in the week to 26 July);
* **no Africa CDC brief after the reporting date of 16 August** (brief No. 91, screened 20 August),
  so the last six days rest on INSP alone with no second source to reconcile against;
* explicitly pending items: **206 Ituri treatment-centre deaths still "to be allocated"** by health
  zone on 20 August (84 on 12 Aug, 98 on 13 Aug, 130 on 15 Aug, 187 on 19 Aug); Haut-Uélé's six
  striking points of control (15–22 Aug) and 45% completeness; Bas Uélé contact follow-up at 51–59%
  and point-of-entry completeness 42.1%; Tshopo transmitting no point-of-entry data on 19 August;
* the standing confirmation pipeline: **1 of 13** planned Haut-Uélé laboratories operational;
  proximity laboratories still missing at Rwampara, Fataki, Bambu-mine, Boga and Mambasa; WHO's
  16 August finding of persistent gaps in "specimen transport, the timely return of results,
  laboratory reporting and data integration";
* the demonstrated habit of episodic retrospective additions, **heavier on deaths** (206 unallocated;
  +9 attached retrospectively on 2 Aug, +22 on 6 Aug, +15 on 8 Aug) **than on cases**
  (+1 Makiso 15 Aug, +1 Tshopo 19 Aug, +1 Haut-Uélé 22 Aug).

⇒ visible share of the week's *eventual reported* total ≈ **0.76 for cases** (6/7 = 0.857, trimmed for
the incomplete 22 August, the episodic later additions and the absent WHO/Africa CDC cross-checks)
and ≈ **0.72 for deaths** (the same truncation plus the heavier retrospective death tail and the 206
unallocated treatment-centre deaths).

**Cases.** Eventual reported share of truth = 0.575 (§6) ⇒ visible now = 0.76 × 0.575 = **0.437** ⇒
`unreported_this_week` = **0.563**. Recoverable within four weeks = 0.575 − 0.437 = **0.138**,
arriving front-loaded because the missing daily report and the eight silent Ituri health zones are
mechanical catch-up rather than laboratory delay: **0.095 / 0.026 / 0.010 / 0.004** (Σ = 0.135).
Residual **0.468 / 0.442 / 0.432 / 0.428**, against the permanent 0.425 of §6 — the 0.003 gap is
backfill expected after +4.
Identity: 0.095 + 0.026 + 0.010 + 0.004 + 0.428 = **0.563** ✓

**Deaths.** Eventual reported share = 0.710 ⇒ visible now = 0.72 × 0.710 = **0.511** ⇒
`unreported_this_week` = **0.489**. Recoverable = 0.710 − 0.511 = **0.199**, of which 0.198 within
four weeks: **0.126 / 0.045 / 0.019 / 0.008**; residual **0.363 / 0.318 / 0.299 / 0.291** against the
permanent 0.290 ✓
Identity: 0.126 + 0.045 + 0.019 + 0.008 + 0.291 = **0.489** ✓

`still_unreported_fraction` legs are built by subtracting the same cumulative median backfill path
(cases 0.095/0.121/0.131/0.135; deaths 0.126/0.171/0.190/0.198) from each leg of
`unreported_this_week`, so every leg is non-increasing and the ordering
lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90 is preserved at every horizon; all fractions lie in [0, 1] and the
bands are wide (cases `unreported_this_week` 90% **0.375–0.720**; deaths **0.295–0.665**).

The **rise** from last round's 0.540 to 0.563 for cases and 0.457 to 0.489 for deaths is **almost
entirely the second (partial) truncation inside 22 August** — the visible share falls from 0.80 to
0.76 for cases and 0.76 to 0.72 for deaths — with a small further contribution from the small
deterioration in the permanent death reporting rate (0.715 → 0.710). It is not a claim that the
reporting cadence has slowed: INSP has published every day, and the *number of missing days* is
unchanged at one.

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The medians are near-flat at +1 and then slide
   (weekly-equivalent ratios **1.014, 0.988, 0.953, 0.892** against the current 572), so
   `continued_trend` is **modal at +1** (0.49) but falls fast; `plateau` carries the largest single
   change-regime mass at +1 and +2 (0.28, 0.29) because WHO's own 16 August decomposition describes a
   **redistribution** (Ituri −4.8%, North Kivu +72.4%, Haut-Uélé +156.4% ⇒ national +7.4%) rather than
   a decline; `peak_decline` becomes the largest change regime at +4 (0.31), matching the −11%
   terminal median; and `reacceleration` is held at 0.14–0.20 because the *periphery* is itself
   accelerating. The link is quantitative: `peak_decline` was read off the weekly-new lower legs
   (P(W(+4) < 446) ≈ 0.38, discounted to 0.31) and `reacceleration` off the upper legs
   (P(W(+1) > 784 over 8 days) ≈ 0.21, discounted to 0.14).
   **Changed:** the first draft kept the prior round's growth term at ×1.02/week and gave
   `peak_decline` only 0.06 at +1. Both were revised once the laboratory record was assembled and
   showed **positivity down 12% (21.7% → 19.2%) on 5% more samples** — i.e. the count fall is *not* a
   testing artifact — and once WHO's Ituri decline was found. The growth term was cut to ×1.015 then
   ×0.98/×0.96/×0.94, `peak_decline` was raised to 0.09/0.17/0.24/0.31 and `plateau` was lifted
   throughout. Conversely, the first draft's W(0) of 568 was raised to **572** and the +1 median was
   held *flat* rather than declining, once the 22 August reporting hole (eight silent Ituri health
   zones) was documented — so the two adjustments pull in opposite directions and are both recorded.
2. **Numbers ↔ underreporting.** The case reporting rate is unchanged (0.575) but its 90% band
   remains wide (0.365–0.780, factor 1.28–2.74), which is why the +2..+4 cumulative bands stay wide
   and right-skewed (+4 cases **6 538–9 609**). The death reporting rate **fell** (0.715 → 0.710) on
   the post-mortem-swab and unallocated-death evidence, which is exactly why the **death** cumulative
   multipliers are wider than the case ones ([0.40, 1.88] vs [0.45, 1.80] at +4). The forecast CFR
   path (48.6 → 49.6% cumulative, 0.530–0.545 weekly) is the direct reported-CFR consequence of the
   0.575 case / 0.710 death pair, whose implied true CFR is 38.8%: 0.388 × (0.710/0.575) = **0.479** =
   the observed 47.9% exactly. A flat-47.9% CFR path would contradict that pair.
3. **Late reporting ↔ underreporting.** `still_unreported_+4` (cases **0.428**, deaths **0.291**) sits
   just above the permanent `underreporting_rate` (0.425, 0.290) — same order and ≥, as instructed.
   The recoverable backfill (0.138 cases, 0.199 deaths) is counted once, as delay, never as permanent
   undercount; the residual is constructed to converge on §6 by design. The rise from last round's
   0.540/0.457 is the 22-August-incompleteness arithmetic (visible share 0.80 → 0.76 for cases,
   0.76 → 0.72 for deaths), **not** a change in the permanent undercount, which moved 0.425 → 0.425
   for cases and 0.285 → 0.290 for deaths.
4. **Late reporting ↔ numbers.** `unreported_this_week` = 0.563 for cases is why the +1 leg is built
   explicitly as *(residual of week 34) + (week 35)* = 75 + 580 rather than as one opaque eight-day
   number; why the **55-case day of 22 August is read as a reporting hole and not a turn** (a
   judgement that raised W(0) from 568 to 572, held the +1 median flat, and capped `peak_decline` at
   0.09 at +1); why the +8/week backfill allowance is retained despite the observed trickle of only
   +3/week; and why the near-term interval is **wider** than last round's on the increment scale
   (+1 90% multiplier [0.66, 1.42] against [0.70, 1.38]).
5. **Spillover ↔ the rest.** Same affected set, same anchor, same hotspot reads. The five deliverables
   agree on *where* the epidemic is moving: **Ituri down** (≈408/week, −17.7%), **North Kivu up**
   (≈125/week, +72.4% over 21 days, a 13th health zone, Mabalako reactivated), **Haut-Uélé up
   sharply and badly measured** (≈38/week, +156.4%, positivity 23–53%), **Bas Uélé doubled** (Viadana,
   18 Aug) and **Tshopo quiet** (last case 16 Aug). So Uganda is lifted 0.310 → **0.325** on
   **Mutwanga (21 Aug, a Uganda-border health zone)**, Ariwara's reactivation (20 Jul → 17 Aug) and
   North Kivu's growth; South Sudan 0.180 → **0.190** on Haut-Uélé's +156.4% and its striking points
   of entry; CAR 0.080 → **0.088** on Bas Uélé doubling, the lift trimmed by the 14–15 August Bangui
   framework meeting CAR hosted; Rwanda 0.075 → **0.082** on North Kivu; RoC 0.038 → **0.041** on
   Tshopo's reporting failures, trimmed by its new repeat readiness assessment; Burundi 0.042 →
   **0.045** on South Kivu's rising suspected-case load (14 → 29 hospitalised, 17–22 Aug). The hazard
   weights are kept at 0.26/0.50/0.76/1.00 (back-loaded) because the border-adjacent components are
   still growing even as the *national* curve flattens — the one place where the spillover file
   deliberately does **not** follow the national median down, and the reason is stated: importation
   risk is driven by the border provinces, which are the ones accelerating.
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a
   neighbour, so its re-introduction risk is counted exactly once and the "Uganda ≤ DRC" reporting
   constraint cannot be violated (§6).
7. **Anchor, dates and repairs propagated everywhere.** `anchor_date` = 2026-08-22 and
   `days_from_anchor` = 8/15/22/29 appear identically in `numbers`, `turning_points` and `spread`;
   `underreporting` and `future_underreporting` carry the same `anchor_date` without horizons;
   `horizon_date` = 2026-08-30 / 2026-09-06 / 2026-09-13 / 2026-09-20 is identical in all three files
   that carry it, and `horizon_week_ending` in `future_underreporting` uses the same four Sundays;
   `current_week_ending` = 2026-08-23. The **repaired** series of §2.1 (cases 5 021, 5 105, 5 208,
   5 290, 5 375, 5 458, **5 514**; deaths 2 378, 2 420, 2 476, 2 516, 2 557, 2 606, **2 642**) is used
   identically in §3 (weekly aggregation), §4 (regime classification), §6 (CFR triangulation) and §7
   (truncation).
8. **No pharmaceutical effect anywhere.** The PARTNERS platform trial had **60 participants on
   5 August** — 1.1% of the 5 514 cumulative cases — is a **therapeutics** trial (MBP134, remdesivir),
   and WHO's 16 August report says only that "enrolment continues across five study sites". There is
   no licensed BDBV vaccine and INSP reports **no vaccination data at all**. Nothing in the median
   path, the regime probabilities, the spillover dampening or the underreporting nowcast is
   attributed to a product; the Ituri decline is attributed to non-pharmaceutical response
   performance (follow-up up to 93.0%, 414–519 spare beds, near-100% ambulance success) and to the
   depletion of the Mongbwalu/Nizi foci.

## 9. Self-check

* **Row counts:** numbers **16** (16/country, one country); turning_points **40** (40/country);
  spread **88** (8 × 10 neighbours + 8 `ANY_NEIGHBOUR`); underreporting **6** (6/country);
  future_underreporting **18** (18/country).
* **Headers** byte-identical to the prior round's for all five targets.
* **Interval ordering** lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90 verified in all four interval-bearing
  files, at every row.
* **Numbers:** cumulative = anchor + running Σ new (5 514 + 655 + 565 + 545 + 510 = **7 789** ✓;
  2 642 + 357 + 305 + 292 + 270 = **3 866** ✓); every cumulative quantile ≥ the anchor 5 514 / 2 642
  and monotone in horizon at all five quantile levels (cases lo90 5 946 < 6 222 < 6 414 < 6 538;
  hi90 6 444 < 7 417 < 8 479 < 9 609; deaths lo90 2 856 < 2 986 < 3 071 < 3 132; hi90 3 178 < 3 728 <
  4 321 < 4 943); all values non-negative integers; implied cumulative CFR **47.9–51.4%** at matching
  quantile pairs, bracketing the observed 47.9% and inside the outbreak's 33.3–68.8% envelope; no
  median near zero, and the +4 weekly-new lower 90% leg (240 cases, 96 deaths) is non-zero.
* **Turning points:** {continued_trend, plateau, peak_decline, reacceleration} sums to **1.00** at all
  eight country-metric-horizon cells (0.49+0.28+0.09+0.14 = 1.00; 0.37+0.29+0.17+0.17 = 1.00;
  0.29+0.28+0.24+0.19 = 1.00; 0.23+0.26+0.31+0.20 = 1.00; 0.53+0.26+0.09+0.12 = 1.00;
  0.42+0.27+0.16+0.15 = 1.00; 0.34+0.26+0.23+0.17 = 1.00; 0.28+0.24+0.30+0.18 = 1.00);
  `any_substantial_change` = 1 − `continued_trend` exactly at all eight cells; death change **<** case
  change at every horizon (0.47<0.51, 0.58<0.63, 0.66<0.71, 0.72<0.77); no 0.00 or 1.00; the series
  are point-in-time and non-monotone (continued_trend falls, the other three rise).
* **Spillover:** non-decreasing across +1..+4 for all 22 series; local ≤ imported for every neighbour
  and for `ANY_NEIGHBOUR` at every horizon; `max pᵢ ≤ ANY ≤ Σ pᵢ` at all four horizons for both
  events (+4 imported 0.325 ≤ 0.613 ≤ 0.849; +4 local 0.130 ≤ 0.286 ≤ 0.323; +1 imported
  0.085 ≤ 0.204 ≤ 0.222; +1 local 0.034 ≤ 0.081 ≤ 0.084); all probabilities interior (0.001–0.613).
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` at every quantile, with the legs correctly **mirrored** (1/0.780 = 1.28 is the
  *lo90* of the factor, 1/0.365 = 2.74 the *hi90*; 1/0.880 = 1.14 and 1/0.495 = 2.02 for deaths);
  rates to 3 dp, factors to 2 dp; deaths ≥ cases on reporting_rate as required by the
  detection-at-death logic; Uganda emits no row and the reason is documented (its rate would be
  ≈0.90, above DRC's).
* **Late reporting:** `unreported_this_week` = Σ `late_report_+k` + `still_unreported_+4` exactly for
  both metrics (0.095+0.026+0.010+0.004+0.428 = 0.563; 0.126+0.045+0.019+0.008+0.291 = 0.489);
  `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} `late_report_+j` at every quantile;
  `still_unreported` non-increasing in every leg (cases 0.468 ≥ 0.442 ≥ 0.432 ≥ 0.428; deaths
  0.363 ≥ 0.318 ≥ 0.299 ≥ 0.291); all fractions in [0, 1]; `still_unreported_+4` ≥ the permanent
  `underreporting_rate` of §6 for both metrics.
* **Shared-frame columns identical across every CSV that carries them:** forecast_date **2026-08-25**,
  anchor_date **2026-08-22**, days_from_anchor **8 / 15 / 22 / 29**, horizon_date **2026-08-30 /
  2026-09-06 / 2026-09-13 / 2026-09-20**, current_week_ending **2026-08-23**.
* **Every figure above traces to one of the files listed in §1**; the eight column-shift repairs are
  each justified by monotonicity *and* by INSP's published case-fatality ratio in §2.1; no external
  or remembered numbers are used anywhere.
