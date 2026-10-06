# Cross-border spillover forecast — Ebola (Bundibugyo virus, BDBV), 2026 outbreak

**forecast_date:** 2026-10-06 (pipeline runtime contract)
**Information cutoff:** 2026-10-06T06:00Z (shared issue time). Nothing published after this time is used.
**anchor_date / anchor:** **2026-10-02** — DRC national cumulative **8,442 laboratory-confirmed cases** and **4,080 confirmed deaths** (crude CFR 48.3%), INSP situation report **N°141**.
**source_countries:** `DRC` (single source country; see §2.1).
**Neighbour set (9):** Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia.
**Output:** `forecasts/spread/2026-10-06.csv` — 9 neighbours × 2 events × 4 horizons = 72 rows + 8 `ANY_NEIGHBOUR` rows = **80 rows**.

This file forecasts **spillover risk to neighbours only**. It contains no forecast for the DRC itself, and the DRC never appears as a `neighbour_country`.

All arithmetic below was done by hand (series expansions shown); no code was executed and no network was used.

---

## 1. Sources actually read in this repository

| File | What was taken from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series. Rows used this round: 7,113/3,437 (09-11), 7,614/3,676 (09-18), 7,989/3,852 (09-25), 8,067/3,901 (09-26), 8,116/3,924 (09-27), 8,171/3,954 (09-28), 8,224/3,982 (09-29), 8,300/4,018 (09-30), 8,376/4,042 (10-01), **8,442/4,080 (10-02 — last row, the anchor)**. Also 6,522/3,134 (09-04) for the four-week rate comparison |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date` **2026-10-02** for confirmed cases (**8,442**), confirmed deaths (**4,080**), recovered (2,213) and suspected-in-isolation (846); `insp_fallback` for 2026-10-01, report **N°141**, `insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`. Known parse artefacts re-confirmed and **not used**: the 2026-08-05/06 rows, `suspected_cases` frozen since 2026-08-04, `suspected_deaths` since 2026-07-11 |
| `data/spread-summaries/spread_summary.json` | **81 location records** (was 80). Country records are still exactly four: **DRC** (active, last case **2026-10-02**), **Uganda** (**ended**, last case 2026-06-21), **France** (ended), **Germany**. **No neighbour has acquired a country record.** Carries INSP situation reports through **N°141 (reporting day 2 October 2026)**; newest WHO AFRO weekly product remains **external situation report 19 (data as of 20 September 2026)**. Decisive new facts this round: (i) the single new location record is **Alimbongo (North Kivu), first and last confirmed case 2026-10-02, 4 confirmed / 2 deaths** — a zone named on WHO's 20 September invasion-risk list; (ii) **Mutwanga (the Kasindi crossing health zone) advances to 15 confirmed / 3 deaths, last case 2026-10-01**; (iii) **Sud Ubangi / Bulu last confirmed case is still 2026-09-22** (no third case); (iv) **Dungu last confirmed case is still 2026-09-18** (no second case); (v) **Bas Uélé last confirmed case is still 2026-09-26**; (vi) **Goma `ended` 2026-05-25**, **South Kivu `ended` 2026-05-29** |
| `data/spread-summaries/screened_reports.json`, `data/context-summaries/screened_reports.json` | Ingest inventory. Newest screened items: INSP daily sitreps to reporting day **2026-10-01 (N°141)** screened 2026-10-05, and **Africa CDC Bundibugyo sitreps for 27 September, 29 September, 1 October and 2 October 2026** screened 2026-10-06. **No WHO AFRO weekly report newer than 2026-09-20 has been ingested** |
| `data/context-summaries/context_summary.json` | WHO's risk assessment **as of 20 September 2026** (unchanged); WHO's two-week **invasion-risk forecast of 20 September** (19 remaining at-risk zones, including **Alimbongo**, **Poko**, **Kamango**, **Rutshuru/Nyiragongo/Karisimbi/Kirotshe/Rwanguba/Kibirizi**); the **13 September priority re-categorisation** (still the newest tiering) and the 55% → 61% repeat-readiness score for ten of eleven high-priority countries; INSP's daily key messages on **cross-border surveillance with South Sudan** (18 September → **2 October**) and on the **Fluvial Corridor, now naming Sud Ubangi explicitly** (11 September → **2 October**); Africa CDC's identical calls to action; laboratory positivity by day to **20.4% on 2 October**; Bas-Uélé and Tshopo system constraints; Africa CDC's record that the national report's PoE traveller components do not reconcile and that the active-health-zone count was omitted from reports N°136 and N°140 |
| `data/npi-summaries/npi_summary.json` | Point-of-entry operations on the anchor day (**100% strategic-point functionality in Ituri, North Kivu and Tshopo; 268,489 travellers; 97.0% screened; 97.9% hand-washing; 8 PoE alerts**) and for 30 September (264,294) and 1 October (275,103); alert/validation/transfer series to 2 October (**2,493 alerts, 99.9% verified, 405 validated, 100% investigated, 207 transferred = 51.1%**); national contact follow-up 73.1% on 2 October; North Kivu community-alert notification **42.6% (30 Sep), 39.4% (1 Oct), 71.7% (2 Oct)** of 650 expected; Bas-Uélé still **without a standards-compliant treatment centre and without an ambulance** (1 October); **Uganda's border measures — the 27 May 2026 closure of official DRC crossings still has no source newer than 19 July 2026** |
| `data/pharma-summaries/pharma_summary.json` | **No licensed BDBV vaccine.** ERVEBO to be used for BDBV **only within a research protocol** (SAGE conclusion of 19 August 2026); Oxford ChAdOx1 and Moderna mRNA-1469 remain **Phase 1**; WHO 20 September records continuing evaluation of BDBV-specific candidates |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv`, `..._cases.csv`, `..._metadata.json` | Uganda snapshots 2026-07-21 and 2026-07-28: **20 confirmed, 2 deaths, 15 imported / 5 local**, 0 active contacts, 821 of 831 contacts completed 21-day follow-up, 18 recoveries, 5,465 travellers screened, **3,525 persons tested**. Case series 2026-05-15 → 2026-07-28, **last new case 2026-06-21**, zero every day since. Metadata: dashboard as-of "Tuesday, 28 July 2026", "**Updated 70 days ago**" (see §2.4) |
| `reasoning/2026-09-29_spread-forecast.md`, `forecasts/spread/2026-09-29.csv` (and the nine earlier rounds) | **Prior** round, used as a prior and scored in §3. Every λ below is re-derived from this round's evidence |

**Safety boundary observed.** Only population-level surveillance figures, published epidemiological summaries and forecasting method are used. Where repository sources contain laboratory, sampling, diagnostic, clinical-management or other protocol-level material, only the high-level public-health finding (e.g. "a laboratory network reported N positives among M samples", "no licensed BDBV vaccine exists", "a province lacks a compliant treatment centre") has been used. No operational or implementation detail has been retrieved, restated, reconstructed or inferred, and nothing has been filled in from memory or analogy.

---

## 2. Frame

### 2.1 Source country = DRC only

`spread_summary.json` still holds exactly four country records. **DRC** is active with its last confirmed case on the anchor day. **Uganda** is `ended` (last case 21 June 2026; outbreak declared over 28 July 2026), its cumulative totals unchanged at 20 confirmed cases and 2 confirmed deaths, and Africa CDC's 2 October continental brief still carries Uganda only in the historical totals, from a dashboard rather than current national reporting. **France** is ended (1 imported case, no secondary transmission); **Germany** holds a single medevac with no secondary transmission.

So `source_countries = DRC`, and **Uganda is a neighbour, not a source**. For Uganda, `imported_case` means at least one *new* laboratory-confirmed BDBV case — a **re-introduction against a cleared baseline**; its historical 20 cases do not count. `local_transmission` means ≥1 onward generation from such a re-introduction.

### 2.2 Neighbour set — nine countries

The task specifies DRC's land-border neighbours: **Angola, Burundi, Central African Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, Uganda, Zambia**. Unchanged from last round.

- **France and Germany are excluded** — isolated imported/medevac cases with no border adjacency. They are used only as evidence that international exportation is realized and that rapid isolation prevented onward spread in both.
- **Kenya and Ethiopia are excluded** — no land border with the DRC.
- **No neighbour has a case.** After **20.1 weeks** there is still no confirmed BDBV case in any of the eight non-Uganda land neighbours, and none in Uganda for **103 days**.

### 2.3 Anchor and its reconciliation

**Anchor = 2026-10-02; 8,442 cumulative confirmed cases and 4,080 cumulative confirmed deaths (CFR 48.3%).** This is the latest date on or before the cutoff on which the DRC series reports either cumulative confirmed cases or deaths.

Three independent checks:

1. **The series row itself.** `DRC_numerical_data_daily.csv` last row: `DRC,2026-10-02,8442,4080,2213,,,846,`.
2. **Metadata provenance.** `latest_date` = 2026-10-02 with `latest_value` 8442 for confirmed cases and 4080 for confirmed deaths, both downloaded this run.
3. **Arithmetic closure against the qualitative record.** `spread_summary.json` narrates N°141 for 2 October: **66 new confirmed cases** (North Kivu 33, Ituri 28, Haut-Uélé 3, Tshopo 2), including **22 community deaths confirmed post mortem**, plus **16 further confirmed deaths in treatment centres**. From the 10-01 row: 8,376 + 66 = **8,442** ✔ and 4,042 + (22+16) = 4,042 + 38 = **4,080** ✔.

**Provincial closure at the anchor.** Ituri **6,370 / 2,933** (CFR 46.0%), North Kivu **1,657 / 979** (CFR 59.1%, 17 of 34 zones), Haut-Uélé **352 / 146**, Tshopo **48 / 16**, Bas-Uélé **10 / 4**, Sud Ubangi **2 / 1**, South Kivu **3 / 1** (`ended`).
Cases: 6,370 + 1,657 = 8,027; + 352 = 8,379; + 48 = 8,427; + 10 = 8,437; + 2 = 8,439; + 3 = **8,442** ✔ (exact).
Deaths: 2,933 + 979 = 3,912; + 146 = 4,058; + 16 = 4,074; + 4 = 4,078; + 1 + 1 = **4,080** ✔ (exact).
National count of historically affected health zones: **64 of 167 (38.3%)** in seven provinces after Alimbongo was added on the anchor day.

**Disagreements noted, as instructed.**
- **Timing.** WHO's newest weekly product is still external situation report 19 with **data as of 20 September 2026**, now twelve days behind the anchor. Where the two could last be compared they agreed to the unit (WHO's 7,733 / 3,732 for 20 September equals the repo's CSV row for 2026-09-20). No level disagreement exists this round because no new WHO data were published before the cutoff.
- **Africa CDC vs INSP, documented in the repo.** Africa CDC records that for 27 September the provincial point-of-entry traveller components **do not reconcile** with the global traveller total in the same national report, so it reproduces only the global figure; that the count of *active* health zones (≥1 confirmed case in 42 days) was **omitted** from reports N°136 and N°140, so it carries forward **56 active health zones in six provinces** from report N°138 of 29 September; and that the cumulative infected-health-worker count was **not reported at all** in N°141. These are completeness problems in the surrounding indicators, not in the case/death series. **The DRC series in `data/processed/` is treated as the reference for all counts**, and the 56-active-zone figure is used only qualitatively alongside INSP's 64 historically affected zones (different definitions — active-in-42-days versus ever-affected).

### 2.4 Horizon grid — and a declared discrepancy in the runtime contract

The pipeline contract gives `forecast_date` = 2026-10-06 and the four horizon Sundays explicitly as **2026-10-11, 2026-10-18, 2026-10-25, 2026-11-01**. I use those dates exactly.

The contract also labels 2026-10-06 "a Monday". The repository evidence says otherwise and is self-consistent with the horizon dates: `numerical_data_uganda_metadata.json` gives the dashboard as-of text "**Tuesday, 28 July 2026**" and the scrape as "**Updated 70 days ago**"; 70 = 10 × 7, so the scrape day is a **Tuesday**, i.e. 2026-10-06 is a Tuesday. (Last round the same field read "63 days ago", which fixed 2026-09-29 as a Tuesday, matching that round's contract.) Only on a Tuesday are 10-11, 10-18, 10-25 and 11-01 the first four Sundays strictly after the forecast date; on a Monday they would be 10-12 … 11-02. **I treat the explicit horizon dates as authoritative and the weekday label as a typographical slip**, and I flag it here rather than silently reconciling it. Nothing in the computation depends on the weekday name — only on the dates.

| horizon | horizon_date | days_from_anchor (2026-10-02 →) | exposure window from the **cutoff** (2026-10-06T06:00Z → end of horizon_date) | w_k = days/7 |
|---|---|---|---|---|
| +1 | 2026-10-11 | 9 | **5.75 d** | 0.82142857 |
| +2 | 2026-10-18 | 16 | **12.75 d** | 1.82142857 |
| +3 | 2026-10-25 | 23 | **19.75 d** | 2.82142857 |
| +4 | 2026-11-01 | 30 | **26.75 d** | 3.82142857 |

The event is defined as a case **reported after the information cutoff** and by `horizon_date`, so the exposure window for the hazard is measured from the cutoff, not from the anchor (the convention adopted last round and retained). The CSV still records `days_from_anchor` = 9/16/23/30 as the specification requires. The w_k are numerically identical to last round's, so λ changes this round are pure epidemiology, not convention.

Probabilities are **cumulative**: the chance the event is observed at least once in the window, including in countries that have had cases before (Uganda).

---

## 3. Scoring the previous round (`forecasts/spread/2026-09-29.csv`, `reasoning/2026-09-29_spread-forecast.md`)

### 3.1 Outcome

| what was forecast for the week ending 2026-10-04 (+1) | what happened |
|---|---|
| `ANY_NEIGHBOUR` `imported_case` **+1 = 0.218** | **No event.** `spread_summary.json` still contains exactly four country records; the only new location record in the whole repository is **Alimbongo, a DRC health zone**. No INSP report through reporting day 2 October, and no Africa CDC brief through 2 October, reports a confirmed case in any neighbour. The 78.2% "no event" branch realized (observable through 2 October; the 3–4 October tail is not yet in the repo) |
| Uganda `imported_case` +1 = 0.087 | No event. Uganda's dashboard still shows 20 confirmed / 3,525 tested; last case 21 June |
| South Sudan +1 = 0.066 | No event |
| CAR +1 = 0.036, RoC +1 = 0.027 | No event |

**Cumulative scoring context.** Across ten issued rounds, **no neighbour event has ever occurred**. Over the whole outbreak the eight non-Uganda land neighbours have accumulated 20.14 weeks × 8 = **161.1 country-weeks with zero events**; Uganda has run **14.71 weeks** with zero since its last case. Under last round's λ set the nine neighbours carried an aggregate hazard Λ ≈ 0.336/week; over the last eight weeks that implies P(≥1) = 1 − e^(−2.68) ≈ 0.93, and observing zero sits in the lower tail. This remains a consistent one-sided miss and is the main reason the sheet as a whole is not pushed upward even though the source-side picture worsened.

### 3.2 My own stated triggers, checked one by one

| trigger set on 2026-09-29 | fired? | evidence |
|---|---|---|
| **1. Sud Ubangi third case** (would push λ_CAR → 0.055, λ_RoC → 0.042) | **No.** Bulu's last confirmed case is still **2026-09-22**, ten days before the anchor; INSP records "Sud Ubangi notified no confirmed case in the last 24 hours" on 29, 30 September and 1, 2 October | My stated caveat — "if no third case appears, the rise will have been too large" — applies. **λ_CAR and λ_RoC trimmed** |
| **2. Dungu second case, or Aba/Doruma** (would push λ_SS → 0.095) | **No.** Dungu `first_case_date = last_confirmed_case_date = 2026-09-18`, fourteen days on | Second consecutive round in which this trigger failed to fire |
| **3. Haut-Uélé resumes PoE reporting** | **No.** The PoE table on 30 September, 1 October and 2 October again covers only **Ituri, North Kivu and Tshopo** | The South Sudan-fronting province remains invisible in national border surveillance |
| **4. Mutwanga/Kasindi fifth week** (would move λ_Uganda → 0.115) | **YES.** Mutwanga went 12/2 (26 Sep) → **15/3**, with confirmed cases on **30 September and 1 October** — a fifth consecutive week in the Kasindi crossing health zone | **λ_Uganda raised to 0.115, exactly as pre-committed** |
| **5. North Kivu community-alert collapse persists** | **Partly.** Notification ran 42.6%, 39.4%, 71.7% of 650 expected on 30 Sep / 1 Oct / 2 Oct, against 20.6% on 26 September and 81.1% on 25 September | Not a sustained collapse, but detection on that frontier is clearly degraded from the 81% level. Used as a modest upward offset, not as a λ driver in its own right |
| **6. Third consecutive national weekly decline** (would justify cutting the sheet) / **renewed rise** (would justify raising it) | **The curve rebounded.** Clean 7-day windows: 09-04→09-11 **+591**, 09-11→09-18 **+501**, 09-18→09-25 **+375**, **09-25→10-02 +453**. That is **+20.8%** on the week after −25.1% and −15.2%. Deaths +228 against +176 | **The decline did not become a trend.** This is the single largest change of the round |
| **7. Any of WHO's 19 invasion-risk zones realized** | **YES — Alimbongo (North Kivu)**, confirmed on 2 October with **4 cases including 2 community deaths confirmed post mortem**, taking North Kivu to 17 of 34 zones (50.0%) | First realization since Dungu. Alimbongo is a Rwanda-direction/Butembo-axis zone on the WHO list |
| **8. Bas-Uélé gets a compliant treatment centre and an ambulance** | **No** (still absent on 1 October), but the Buta treatment-centre works continued, Buta's three triage points reached 100% functionality on 2 October, and surveillance teams deployed to Ganga and Viadana | Keeps CAR's conditional onward-transmission factor high but no longer rising |
| **9. Isolation/transfer gap closes** | **No.** 207 of 405 investigated suspected cases transferred on 2 October = **51.1%**, against 50.9% on 26 September. INSP also records two confirmed cases leaving the Mangobo treatment centre without authorisation and remaining at home (29 September) | Unchanged structural driver |
| **10. PoE network holds** | **YES.** 100% strategic-point functionality on 30 September, 1 October and 2 October; **268,489 travellers** on the anchor day with **97.0%** screened; PoE alerts rose from 4 to **8** | The main countervailing fact of the round is intact |
| **11. WHO weekly report 20 / re-tiering** | **Not issued before the cutoff.** WHO's newest remains report 19 (data as of 20 September) and the 13 September tiering | No new authoritative ceiling or floor |

### 3.3 What I changed as a result

1. **λ_Uganda raised 0.105 → 0.115**, honouring the pre-committed trigger (fifth Mutwanga week) and reinforced by Beni's acceleration and the national rebound.
2. **λ_Rwanda raised 0.031 → 0.035** — the first realization of a WHO invasion-risk zone in six weeks (**Alimbongo**) plus the southward advance of North Kivu (Kayna 3/2 with a case on the anchor day; Lubero 22/11).
3. **λ_CAR trimmed 0.044 → 0.040** and **λ_RoC trimmed 0.033 → 0.031**, applying my own stated correction condition after Sud Ubangi produced no third case in ten days and Bas-Uélé produced none in six.
4. **λ_South Sudan held at 0.080** — Dungu's two-week silence against fifteen consecutive days of INSP/Africa CDC cross-border key messages and a continuing PoE blackout in Haut-Uélé.
5. **λ_Angola trimmed 0.0033 → 0.0032**; Burundi, Tanzania and Zambia held.
6. **Method unchanged** (cutoff-based exposure window, φ = 0.15 positive-dependence mixture, 3-decimal reporting). Keeping the method fixed is deliberate: last round changed two conventions at once, and this round's movement should be attributable to evidence alone.

Net effect: Λ (the summed log-hazard) moves 0.335519 → **0.344550**, i.e. **+2.7%**, concentrated entirely on the two North Kivu-facing frontiers.

---

## 4. Evidence driving the export hazard (all traced to §1 files)

### 4.1 Source-side pressure: the decline reversed, and the engine moved to the Uganda-facing province

- **Confirmed cases on clean 7-day windows:** 09-04 6,522 → 09-11 **7,113** (+591) → 09-18 **7,614** (+501) → 09-25 **7,989** (+375) → **10-02 8,442 (+453, 64.7/day)**. The two consecutive declines reported last round (−15.2%, then −25.1% measured on these windows) were followed by a **+20.8% rebound**. Daily increments behind it: 09-26 **78**, 09-27 **49**, 09-28 **55**, 09-29 **53**, 09-30 **76**, 10-01 **76**, 10-02 **66** (sum 453 ✔).
- **Deaths +228** on the week (3,852 → 4,080) against +176 the week before. Crude CFR 4,080/8,442: 8,442 × 0.48 = 4,052.2, residual 27.8, 27.8/8,442 = 0.0033 → **48.3%**, essentially flat.
- **The provincial mix inverted.** On 26 September Ituri supplied 57 of 78 daily cases (73%) and North Kivu 17 (22%). On the anchor day **North Kivu supplied 33 of 66 (50%) and Ituri 28 (42%)**. Over the six days 09-26 → 10-02, Ituri rose 6,155 → 6,370 (**+215**) while **North Kivu rose 1,523 → 1,657 (+134)** from a base a quarter the size — i.e. North Kivu grew at roughly **8.8%/week** against Ituri's **4.1%/week**.
- **Alimbongo** became the only newly affected health zone of the period, confirming **4 cases including 2 community deaths detected post mortem** on a single day — a pattern consistent with transmission that was already running undetected. North Kivu now has **17 of its 34 health zones (50.0%)** historically affected; the country has **64 of 167 (38.3%)** in seven provinces.
- **Laboratory positivity remains high and rose on the anchor day** to **20.4% nationally (66 of 323)**, with **North Kivu at 28.4% (33 of 116)**, Tshopo 22.2%, Ituri 16.4%, Haut-Uélé 15.0%. Africa CDC flags high positivity explicitly as an indicator that testing is reaching only a fraction of infections.
- **The isolation/transfer gap persists:** on the anchor day 2,493 alerts, 2,492 verified (99.9%), 405 validated as suspected cases, all investigated (100%), and **207 transferred (51.1%)**. National contact follow-up 23,876 of 32,654 (**73.1%**).
- Patients in isolation 846 nationally on 2 October (Ituri 378, 37.x% occupancy).

### 4.2 Uganda-facing front: fifth week at the Kasindi health zone, and Beni re-accelerating

Upward:
- **Mutwanga — the Kasindi crossing health zone — is now 15 confirmed / 3 deaths**, with confirmed cases on **30 September** (2) and **1 October** (1, a community death confirmed post mortem). Trajectory 2/2 (31 Aug) → 8/2 (19 Sep) → 12/2 (26 Sep) → **15/3 (1 Oct)**: a **fifth consecutive week** of confirmations in the health zone that fronts the Beni–Kasindi corridor, which WHO names as a cross-border spread route.
- **Beni 376 / 252 (CFR 67.0%)**, up from 329/220 on 26 September — **+47 in six days**, with 9 cases on the anchor day of which 5 were community deaths confirmed post mortem.
- **Mabalako 41/15** (3 cases on the anchor day); **Kalunguta 59/21** (2, both community deaths); **Oicha, Kyondo, Butembo, Katwa, Musienene** all confirming within the last two days.
- **North Kivu's community-alert notification is still degraded**: 42.6%, 39.4% and 71.7% of 650 expected on 30 September, 1 October and 2 October, against 81.1% on 25 September.
- **Uganda's border posture is unverified.** The repository's record of the 27 May closure of official DRC crossings still has **no source newer than 19 July 2026 — 75 days before the anchor**.

Downward:
- **The point-of-entry network is at full strength.** All strategic points of entry and control **100% functional** in Ituri, North Kivu and Tshopo on each of 30 September, 1 October and 2 October; **268,489 travellers** on the anchor day with **97.0% screened**, 97.9% hand-washing, 99.0% sensitized.
- **The West Nile axis remains cold**: Mahagi `ended` (last case 2026-07-27, 67 days), **Ariwara last case 2026-08-17 (`silent`, 46 days)**, **Aru last case 2026-08-28 (`silent`, 35 days)**.
- **Uganda has now run 103 days (14.71 weeks) with zero importations** while operating the most sensitive detection in the set (3,525 persons tested, 0 active contacts, 821 of 831 contacts having completed 21-day follow-up) and holding a completed repeat readiness assessment.

**Net: λ_Uganda raised 0.105 → 0.115/wk (+9.5%),** the move I pre-committed to on a fifth Mutwanga week. Likelihood check: λ = 0.115 implies P(0 importations in 14.71 weeks) = e^(−0.1221676 × 14.714) = e^(−1.7972) = **0.166** — the observed zero is unsurprising at this level, so the level is not rejected; but it is also why Uganda is not pushed to 0.13 despite the frontier evidence.

### 4.3 Rwanda-facing districts: a WHO invasion-risk zone realized, and the southward tip advancing

Upward:
- **Alimbongo confirmed on 2 October with 4 cases including 2 community deaths.** Alimbongo was on **WHO's 20 September list of 19 health zones still at elevated invasion risk** — the first of those 19 to be realized in the twelve days since. The remaining list still names **Rutshuru, Nyiragongo, Karisimbi, Kirotshe, Rwanguba and Kibirizi**, all on the Goma/Rwanda axis.
- **The southward tip is advancing.** **Kayna** (Lubero territory, on the road toward Rutshuru) stands at **3 confirmed / 2 deaths** with 2 cases on the anchor day, both community deaths confirmed post mortem; **Lubero 22/11** with a case on the anchor day; **Biena** last case 29 September.
- North Kivu at **1,657 / 979 across 17 of 34 zones (50.0%)**, now supplying half the national daily total, with positivity of 28.4% on the anchor day and community alerting below half of expected on two of the last three days.

Downward:
- **Goma's last confirmed case remains 25 May — 130 days — and its record is `ended`**; **South Kivu is `ended` with its last case 29 May (126 days)**.
- Rwanda holds **Priority 1B**, a completed repeat readiness assessment, a shared contingency plan and standing **entry restrictions** on travellers who had been in DRC/Uganda/South Sudan; it is **not** on WHO's 16 August named "particularly high risk of importation" list. AFC/M23 movement restrictions cut precisely the Goma corridor.
- No case has yet occurred in any of the six Rwanda-facing zones on the invasion-risk list.

**Net: λ_Rwanda raised 0.031 → 0.035/wk (+13%).** The realization of a listed zone plus a measurable southward advance is exactly the evidence I said last round was missing ("nothing on the 19-zone invasion list has been realized"). It stops at 0.035 because Alimbongo and Kayna are inland Lubero-territory zones, not frontier zones, and because the two provinces that actually touch Rwanda's border zone of concern (Goma's zone, South Kivu) are formally closed.

### 4.4 South Sudan-facing front: institutionally escalated, epidemiologically still stalled

Upward:
- **INSP has carried "pursue cross-border surveillance with South Sudan" in its daily key messages continuously from 18 September to 2 October** — fifteen consecutive reporting days — and **Africa CDC repeats the same call to action** in its executive briefs.
- **Haut-Uélé is still absent from the national point-of-entry table** on 30 September, 1 October and 2 October. The province that fronts South Sudan is invisible in DRC border surveillance.
- **Haut-Uélé grew 331 → 352 (+21 in six days ≈ +7.4%/week)**, slightly faster than the national +5.7%/week, with confirmations across **Pawa, Wamba, Rungu, Boma Mangbetu and Isiro**; provincial positivity 15.0% on the anchor day and 37.5% on 1 October (on only eight samples).
- WHO's 20 September statement stands: Dungu "borders South Sudan … this geographic expansion heightens concern about further spread towards international borders".

Downward:
- **Dungu has produced no second case in fourteen days** (`first_case_date = last_confirmed_case_date = 2026-09-18`). The explicit trigger I set two rounds running has not fired; its 42-day clock would run to 2026-10-30, inside the +4 window.
- The **Ariwara–Aru–Mahagi corridor** that links the epicentre to Uganda's West Nile and onward to Eastern Equatoria is cold (35–67 days since last case in each zone).
- South Sudan holds **Priority 1B**, a completed repeat readiness assessment, two assessed treatment units, ongoing regional deployment and the Bangui cross-border framework of 14–15 August.
- 20.1 weeks with zero regional importations.

**Net: λ_South Sudan held at 0.080/wk.** Dungu's continued silence argues for a trim; fifteen days of daily institutional escalation, a frontier province growing faster than the nation and a continuing PoE blackout argue for a rise. I judge these to offset, and I decline to trim a second time on the same datum that I already trimmed for last round.

### 4.5 CAR-facing front: both frontier provinces went quiet

Downward (the dominant movement):
- **Sud Ubangi produced no third case.** Bulu's last confirmed case is **2026-09-22**; INSP records "Sud Ubangi notified no confirmed case in the last 24 hours" on each of 29, 30 September and 1, 2 October. The province stands at **2 confirmed / 1 death in 1 of 16 health zones**, ten days silent at the anchor.
- **Bas-Uélé produced no case in six days.** The province stands at **10 confirmed / 4 deaths**, unchanged since 26 September, after growing 7 → 10 (+42.9%) the week before. Viadana's last case is 26 September.
- **Response capacity improved at the margin**: Buta's three triage points reached **100% functional** on 2 October (75% on 1 October); all **10 health-care establishments of Viadana, Buta and Ganga were followed up (100%)** with 54 providers and 10 hygienists briefed; surveillance teams deployed to Ganga and Viadana; the Buta treatment-centre works continued; Haut-Uélé referral hospitals received IPC kits from UNICEF.

Upward (still standing):
- **Bas-Uélé still has neither a standards-compliant treatment centre nor an ambulance** (INSP, 1 October) — the structural weakness that keeps CAR's conditional onward-transmission factor the highest in the set.
- **Poko** (Bas-Uélé) remains on WHO's 19-zone invasion-risk list; CAR holds **Priority 1B** and remains on WHO's 16 August named list of countries at "particularly high risk of importation".
- INSP's Fluvial Corridor key message now names **Sud Ubangi explicitly** on 27 September and 30 September, 1 and 2 October, asking for active case finding, contact follow-up and inputs.

**Net: λ_CAR trimmed 0.044 → 0.040/wk (−9%).** Last round I raised CAR 16% on the single Bulu second case while stating explicitly that "if no third case appears, the rise will have been too large". No third case appeared, and the other frontier province also fell silent. I unwind about three-fifths of that rise rather than all of it, because Bas-Uélé's structural gaps are unchanged and the institutional attention has if anything sharpened.

### 4.6 The Republic of the Congo: the river corridor is being watched, not activated

Downward:
- The same **ten-day Sud Ubangi silence** on the Ubangi frontier that RoC shares.
- **Tshopo is in a described lull.** The province went 43/15 (23 September) → **48/16 (2 October)**, i.e. **+11.6% over nine days (≈ +8.9%/week)** against +39.3% three weeks ago; all five of the last-reported cases are in **Makiso-Kisangani** and the last two were living cases. INSP's anchor-day narrative says explicitly that the country shows "a lull in Tshopo compared with the previous 72 hours".
- RoC holds **Priority 1B**, a completed repeat readiness assessment and attended the Bangui framework; Kinshasa reports no cases.

Upward:
- **INSP's Fluvial-Corridor key message has now run every reporting day from 11 September to 2 October** — twenty-two days — asking that preparedness and response be strengthened in the Fluvial Corridor provinces and surrounding areas, **notably in Sud Ubangi**.
- The **ERVEBO stock-out in Tshopo persisted** (28 September), with exposed front-line providers neither vaccinated nor under prophylaxis, zero frozen stock at the provincial hub and 47 thawed doses; Africa CDC called for supply to be restored.

**Net: λ_RoC trimmed 0.033 → 0.031/wk (−6%).** Same logic as CAR, applied more gently because the Tshopo deceleration was already priced in last round.

### 4.7 Burundi-facing front: the only bordering province remains formally closed

- Burundi's only DRC land border is with **South Kivu**, whose record is **`ended`** with a last confirmed case of **29 May 2026 — 126 days** before the anchor. INSP records "South Kivu notified no confirmed case in the last 24 hours" on each of the last four reporting days.
- Offsetting: South Kivu's point-of-entry network remains the country's weakest and the province is absent from the national PoE table; the Sud Ubangi index case remains the standing demonstration that a South Kivu resident could travel ~1,500 km by river and be detected only post mortem, 62 days after departure. The southward drift of North Kivu (Kayna, Alimbongo) is a watch item for this corridor but has not reached it.
- Burundi holds **Priority 1B**, a completed repeat readiness assessment and continuing regional deployments; PSEAH briefings were being delivered in Miti-Murhesa and Katana as late as 2 October, indicating the province is still being actively covered.

**Net: λ_Burundi held at 0.015/wk.**

### 4.8 The far neighbours

- **Tanzania.** Borders the DRC only across Lake Tanganyika, facing **South Kivu (`ended`, 126 days)** and Tanganyika (never affected), plus Uganda, Rwanda, Burundi and Zambia, none affected. WHO **Priority 2** with a completed repeat readiness assessment. **λ held at 0.0075.**
- **Zambia.** Borders Haut-Katanga/Lualaba; **no confirmed case in any Katanga-region province at any point** across the 81 spread records. The mechanism is the mining/trucking circuit, whose epicentre **Nia-Nia** remains active and supplied **4 of Ituri's 28 cases on the anchor day** — a larger share than its 21-day trend would suggest, but the circuit still terminates well short of the Katanga frontier. WHO **Priority 2** with a completed repeat readiness assessment. **λ held at 0.0052.**
- **Angola.** Borders Kongo Central / Kwango / Lunda — none affected; the greatest distance from active transmission in the set. The Congo River axis terminates in Kinshasa and Kongo Central on Angola's frontier, but **Kinshasa remains unaffected**, Tshopo is in a lull and the Ubangi frontier has been silent for ten days. WHO **Priority 2** with a completed repeat readiness assessment. **λ trimmed 0.0033 → 0.0032.**

### 4.9 Authoritative overall risk levels (the calibration ceiling and floor)

- PHEIC declared 16 May 2026: **low globally, high regionally**. Africa CDC Public Health Emergency of Continental Security, 18 May. The second IHR Emergency Committee of 18 August 2026 found the outbreak "remains far from controlled" and continues to constitute a PHEIC.
- **WHO's risk assessment as of 20 September 2026 — still the newest formal statement in the repo — is unchanged:** "the risk of further spread remains **very high within the Democratic Republic of the Congo** … **high for neighbouring countries sharing land borders with it** and **low elsewhere in Africa and globally**."
- **WHO priority tiers (13 September 2026, still current):** **1A** DRC; **1B** Uganda, Central African Republic, South Sudan, Republic of the Congo, Burundi, Rwanda; **2** Angola, Ethiopia, Tanzania, Kenya, Zambia.
- WHO, 16 August 2026 (still the newest **named-country** statement): **Uganda, South Sudan and the Central African Republic remain at particularly high risk of importation**.
- Readiness: **ten of eleven high-priority countries** hold completed repeat readiness assessments, average score **55% → 61%**; regional technical deployments continue in CAR, DRC and Uganda.
- Named corridors: **Ariwara–Aru–Mahagi** → Uganda's West Nile and onward to Eastern Equatoria (South Sudan); **Bunia–Nizi–Mahagi**; **Bunia–Tchomia (Lake Albert)**; **Beni–Kasindi**; internally **Bunia–Mongbwalu–Wamba–Isiro**, **Bunia–Komanda–Mambasa–Nia-Nia–Kisangani** and **Butembo–Beni–Goma**; plus INSP's **Fluvial Corridor**, **cross-border surveillance with South Sudan at Dungu**, and Africa CDC's **Ubangi River** corridor.
- **No usable BDBV vaccine.** ERVEBO is to be used for BDBV **only within a research protocol** (SAGE, 19 August); Oxford ChAdOx1 and Moderna mRNA-1469 remain **Phase 1**. **A neighbour cannot ring-vaccinate around an importation** — this raises P(local | imported) but not P(imported).

### 4.10 Realized importation precedent — still the strongest single dampener

- **Uganda: 15 imported and 5 local confirmed cases**, five documented pathways including a long-haul truck driver on the DRC–Uganda international route. Importations clustered ~11 May – 19 June and then **stopped**: zero importations in the **103 days (14.71 weeks)** from 21 June to 2 October, while DRC border-zone transmission continued throughout and Uganda kept testing.
- **Zero** confirmed importations into any of the other eight land neighbours over the **20.14 weeks** from 14 May to 2 October ≈ **161.1 country-weeks with 0 events**. A rule-of-three bound puts the 95% upper limit on the *average* per-country weekly hazard at ≈ 3/161.1 ≈ **0.019**, with a central value well below 0.01.
- **France** 1 imported case, no secondary transmission (ended); **Germany** 1 medevac, no secondary transmission. **No new country has reported a case since Germany on 12 July — 82 days before the anchor.**

---

## 5. Method and the numbers, worked by hand

### 5.1 Imported case

For each neighbour I set a **constant weekly hazard λ** of a *detected, laboratory-confirmed* BDBV case being **reported** in that country, and accumulate over the exposure window measured from the information cutoff (§2.4):

> **P(imported by +k) = 1 − (1 − λ)^{w_k} = 1 − exp(−L·w_k)**, with **L = −ln(1 − λ)** and w_k = 0.82142857, 1.82142857, 2.82142857, 3.82142857.

L is expanded as L = λ + λ²/2 + λ³/3 + λ⁴/4 + … and every exponential is evaluated by combining a tabulated value with a short series; all terms are shown.

**Calibration of the λ scale (evidence, not memory):**
1. **Floor:** 0 detected importations in ≈161.1 country-weeks for the eight non-Uganda land neighbours → rule-of-three 95% bound on the *average* per-country weekly rate ≈ 0.019, central value well under 0.01.
2. **Uganda's own record:** 15 importations in ~6 weeks with an open/closing border, then **0 in 14.71 weeks** with screening and testing running. λ_Uganda = 0.115 gives P(0 in 14.71 weeks) = e^(−1.797) = 0.166 — consistent but not comfortable, which is why 0.115 is treated as a ceiling for this frontier rather than a waypoint.
3. **Ceiling:** WHO's assessment **as of 20 September 2026** keeping neighbour risk **high**, the 16 August "particularly high risk of importation" naming for Uganda, South Sudan and CAR, and the 13 September Priority 1B set.
4. Everything between is scaled by (a) WHO's tiering and named-risk statements, (b) whether the DRC province across that border has active transmission and how it is moving on the series' own weekly metric, (c) days since the last case in the nearest affected health zone and whether a *frontier* zone is affected, (d) the measured movement volume through that frontier, and (e) evidenced PoE functionality and readiness on both sides.

### 5.2 Local transmission

> **P(local by +k) = P(imported by +k) × c_k**

where c_k is the probability that, given a detected importation reported inside the window, at least one **onward generation** is also established and detected inside the same window. c_k rises with k because a further serial interval (BDBV incubation up to 21 days — inferred from the repo's 21-day contact-follow-up and 42-day "twice the maximum incubation period" conventions — plus a confirmation delay) must fit inside the window.

**Baseline c = 0.08 / 0.16 / 0.22 / 0.27**, unchanged from last round because the window lengths (5.75 / 12.75 / 19.75 / 26.75 days) are identical. At +1 only 5.75 days are available, which essentially requires the onward case to be already incubating at the time of the index report.

c is adjusted **up** for weak-detection / weak-IPC neighbours (CAR, South Sudan) and **down** for neighbours with assessed isolation capacity and entry controls (Rwanda, Tanzania). The empirical anchor is the contrast in §4.10: Uganda's importations generated 5 local cases in a weak-IPC setting, whereas France and Germany generated none. **c_k is a structural prior** — no in-repo estimate exists. WHO's reiteration that ERVEBO may be used for BDBV only within a research protocol, with candidates still at Phase 1, is why c is not pushed lower at +3/+4.

### 5.3 Per-neighbour derivation

**1. Uganda — λ = 0.115/wk** *(prior λ 0.105 → raised 9.5%; drivers §4.2)*
L = 0.115 + 0.0066125 + 0.000506958 + 0.0000437252 + 0.0000040227 + 0.000000386 + 0.000000038 + 0.000000004 = **0.1221676**
*(check: e^(−0.1221676) = 0.8869204 × 0.9978347 = 0.885000 = 1 − λ ✔)*
L·w: 0.100351957 / 0.222519557 / 0.344687157 / 0.466854757
e^(−L·w): 0.904519 / 0.800499 / 0.708442 / 0.626971
P(imported) = **0.095481 / 0.199501 / 0.291558 / 0.373029** → **0.095 / 0.200 / 0.292 / 0.373**
c = 0.08 / 0.16 / 0.22 / 0.27 (baseline: strong national detection, but a realized 15-imported/5-local record including onward spread in a private clinic)
P(local) = 0.007638 / 0.031920 / 0.064143 / 0.100718 → **0.008 / 0.032 / 0.064 / 0.101**

**2. South Sudan — λ = 0.080/wk** *(prior λ 0.080; held; drivers §4.4)*
L = 0.08 + 0.0032 + 0.000170667 + 0.00001024 + 0.000000655 + 0.0000000437 + 0.000000003 = **0.0833816**
L·w: 0.068492028 / 0.151873628 / 0.235255228 / 0.318636828
e^(−L·w): 0.933801 / 0.859097 / 0.790369 / 0.727140
P(imported) = **0.066199 / 0.140903 / 0.209631 / 0.272860** → **0.066 / 0.141 / 0.210 / 0.273**
c = 0.11 / 0.21 / 0.29 / 0.35 (raised: weak peripheral IPC in the Equatorias and the continuing Haut-Uélé PoE blackout on the DRC side; partly offset by Juba capacity, two assessed treatment units and the Bangui framework)
P(local) = 0.007282 / 0.029590 / 0.060793 / 0.095501 → **0.007 / 0.030 / 0.061 / 0.096**

**3. Central African Republic — λ = 0.040/wk** *(prior λ 0.044 → trimmed 9%; drivers §4.5)*
L = 0.04 + 0.0008 + 0.0000213333 + 0.00000064 + 0.0000000205 + 0.0000000007 = **0.0408220**
L·w: 0.033532357 / 0.074354357 / 0.115176357 / 0.155998357
e^(−L·w): 0.967024 / 0.928343 / 0.891209 / 0.855561
P(imported) = **0.032976 / 0.071657 / 0.108791 / 0.144439** → **0.033 / 0.072 / 0.109 / 0.144**
c = 0.13 / 0.24 / 0.32 / 0.38 (highest in the set: Bas-Uélé still has no compliant treatment centre and no ambulance; held rather than raised because Buta's triage points reached 100%, all 10 facilities of Viadana/Buta/Ganga were followed up and surveillance teams deployed)
P(local) = 0.004287 / 0.017198 / 0.034813 / 0.054887 → **0.004 / 0.017 / 0.035 / 0.055**

**4. Republic of the Congo — λ = 0.031/wk** *(prior λ 0.033 → trimmed 6%; drivers §4.6)*
L = 0.031 + 0.0004805 + 0.0000099303 + 0.00000023088 + 0.0000000057 = **0.0314907**
L·w: 0.025867361 / 0.057358061 / 0.088848761 / 0.120339461
e^(−L·w): 0.974464 / 0.944256 / 0.914984 / 0.886619
P(imported) = **0.025536 / 0.055744 / 0.085016 / 0.113381** → **0.026 / 0.056 / 0.085 / 0.113**
c = 0.10 / 0.18 / 0.24 / 0.29
P(local) = 0.002554 / 0.010034 / 0.020404 / 0.032880 → **0.003 / 0.010 / 0.020 / 0.033**

**5. Rwanda — λ = 0.035/wk** *(prior λ 0.031 → raised 13%; drivers §4.3)*
L = 0.035 + 0.0006125 + 0.0000142917 + 0.000000375 + 0.0000000105 = **0.0356272**
L·w: 0.029265200 / 0.064892400 / 0.100519600 / 0.136146800
e^(−L·w): 0.971159 / 0.937168 / 0.904367 / 0.872715
P(imported) = **0.028841 / 0.062832 / 0.095633 / 0.127285** → **0.029 / 0.063 / 0.096 / 0.127**
c = 0.06 / 0.13 / 0.18 / 0.23 (lowest: Priority 1B, shared contingency plan, entry restrictions on travellers from DRC/Uganda/South Sudan, completed repeat readiness assessment)
P(local) = 0.001730 / 0.008168 / 0.017214 / 0.029276 → **0.002 / 0.008 / 0.017 / 0.029**

**6. Burundi — λ = 0.015/wk** *(prior λ 0.015; held; drivers §4.7)*
L = 0.015 + 0.0001125 + 0.000001125 + 0.0000000127 = **0.0151136**
L·w: 0.012414743 / 0.027528343 / 0.042641943 / 0.057755543
e^(−L·w): 0.987662 / 0.972847 / 0.958254 / 0.943881
P(imported) = **0.012338 / 0.027153 / 0.041746 / 0.056119** → **0.012 / 0.027 / 0.042 / 0.056**
c = 0.10 / 0.18 / 0.25 / 0.30
P(local) = 0.001234 / 0.004888 / 0.010437 / 0.016836 → **0.001 / 0.005 / 0.010 / 0.017**

**7. Tanzania — λ = 0.0075/wk** *(prior λ 0.0075; held; drivers §4.8)*
L = 0.0075 + 0.000028125 + 0.000000141 + 0.0000000008 = **0.0075283**
L·w: 0.006183961 / 0.013712261 / 0.021240561 / 0.028768861
e^(−L·w): 0.993835 / 0.986381 / 0.978983 / 0.971641
P(imported) = **0.006165 / 0.013619 / 0.021017 / 0.028359** → **0.006 / 0.014 / 0.021 / 0.028**
c = 0.07 / 0.14 / 0.19 / 0.23
P(local) = 0.000432 / 0.001907 / 0.003993 / 0.006523 → **0.001 / 0.002 / 0.004 / 0.007**

**8. Zambia — λ = 0.0052/wk** *(prior λ 0.0052; held; drivers §4.8)*
L = 0.0052 + 0.00001352 + 0.0000000469 = **0.0052136**
L·w: 0.004282600 / 0.009496200 / 0.014709800 / 0.019923400
e^(−L·w): 0.995727 / 0.990549 / 0.985398 / 0.980274
P(imported) = **0.004273 / 0.009451 / 0.014602 / 0.019726** → **0.004 / 0.009 / 0.015 / 0.020**
c = 0.10 / 0.18 / 0.24 / 0.29
P(local) = 0.000427 / 0.001701 / 0.003504 / 0.005721 → **0.001 / 0.002 / 0.004 / 0.006**

**9. Angola — λ = 0.0032/wk** *(prior λ 0.0033 → trimmed; drivers §4.8)*
L = 0.0032 + 0.00000512 + 0.0000000109 = **0.0032051**
L·w: 0.002632761 / 0.005837861 / 0.009042961 / 0.012248061
e^(−L·w): 0.997371 / 0.994179 / 0.990998 / 0.987827
P(imported) = **0.002629 / 0.005821 / 0.009002 / 0.012173** → **0.003 / 0.006 / 0.009 / 0.012**
c = 0.10 / 0.18 / 0.24 / 0.29
P(local) = 0.000263 / 0.001048 / 0.002160 / 0.003530 → **0.001 / 0.001 / 0.002 / 0.004**

**Declared display floor.** Reporting is to 3 decimals. Three `local_transmission` values (Tanzania +1 = 0.000432, Zambia +1 = 0.000427, Angola +1 = 0.000263) round to 0.000. None of these events is impossible, so a **floor of 0.001** is applied to them and declared here. Every other value in the CSV is the arithmetic rounding of the unrounded number shown above. `ANY_NEIGHBOUR` is computed from the **unrounded** values, never from the floored ones.

---

## 6. `ANY_NEIGHBOUR` aggregate and the dependence assumption

### 6.1 Dependence assumption — stated and justified

Independence is rejected; a **positive-dependence** assumption is applied, because the drivers really are shared:

- a further **North Kivu** intensification raises Uganda and Rwanda together (this round it did exactly that);
- a **Fluvial Corridor / Ubangi** extension raises the Republic of the Congo, CAR and (weakly) Angola together;
- a **Haut-Uélé / Uele** extension raises South Sudan and, via Poko, CAR;
- a first importation anywhere raises regional alertness and therefore the *detected* hazard everywhere.

I model this as a **common-shock mixture**: with weight φ the nine frontiers move together (in which case "≥1 neighbour" reduces to the single largest marginal), and with weight 1 − φ they are independent:

> **ANY = (1 − φ)·[1 − ∏ᵢ(1 − pᵢ)] + φ·maxᵢ pᵢ**, with **φ = 0.15** (unchanged from last round).

φ = 0.15 is a judgement, not a measurement: the nine frontiers are geographically distinct and served by different corridors (Rwenzori/Kasindi, West Nile, Uele, Ubangi, Kivu, Tanganyika, Katanga, lower Congo), so most of the variation is frontier-specific; but source-side epidemic intensity, the DRC's PoE posture and regional detection sensitivity are common to all of them. This construction automatically satisfies **maxᵢ pᵢ ≤ ANY ≤ min(1, Σᵢ pᵢ)** because maxᵢ pᵢ ≤ ANY_indep ≤ Σᵢ pᵢ.

### 6.2 `imported_case`

Because every pᵢ has the form 1 − (1 − λᵢ)^{w_k}, ∏ᵢ(1 − pᵢ(+k)) = exp(−Λ·w_k) with **Λ = Σᵢ Lᵢ**:

Λ = 0.1221676 + 0.0833816 + 0.0408220 + 0.0356272 + 0.0314907 + 0.0151136 + 0.0075283 + 0.0052136 + 0.0032051
Running sum: 0.2055492 → 0.2463712 → 0.2819984 → 0.3134891 → 0.3286027 → 0.3361310 → 0.3413446 → **Λ = 0.3445497**

*Cross-check by direct multiplication of (1 − λᵢ):* 0.885 × 0.920 = 0.814200; × 0.960 = 0.781632; × 0.965 = 0.754275; × 0.969 = 0.730892; × 0.985 = 0.719929; × 0.9925 = 0.714530; × 0.9948 = 0.710814; × 0.9968 = 0.708539. And e^(−0.3445497) = 0.740818221 × 0.956428066 = 0.708539 ✔ (agrees to 6 dp).

| horizon | Λ·w_k | ∏(1−pᵢ) = e^(−Λ·w_k) | ANY_indep | maxᵢ pᵢ | ANY = 0.85·indep + 0.15·max | **reported** |
|---|---|---|---|---|---|---|
| +1 | 0.283022968 | 0.753502 | 0.246498 | 0.095481 | 0.209523 + 0.014322 = 0.223845 | **0.224** |
| +2 | 0.627572668 | 0.533886 | 0.466114 | 0.199501 | 0.396197 + 0.029925 = 0.426122 | **0.426** |
| +3 | 0.972122368 | 0.378279 | 0.621721 | 0.291558 | 0.528463 + 0.043734 = 0.572197 | **0.572** |
| +4 | 1.316672068 | 0.268026 | 0.731974 | 0.373029 | 0.622178 + 0.055954 = 0.678132 | **0.678** |

Bounds check against the **reported 3-dp CSV values** (so the check is reproducible from the CSV alone):
Σᵢ pᵢ = 0.274 / 0.588 / 0.879 / 1.146; maxᵢ pᵢ = 0.095 / 0.200 / 0.292 / 0.373 —
0.095 ≤ 0.224 ≤ 0.274 ✔  0.200 ≤ 0.426 ≤ 0.588 ✔  0.292 ≤ 0.572 ≤ 0.879 ✔  0.373 ≤ 0.678 ≤ min(1, 1.146) = 1.000 ✔

**Decomposition of the change from last round's +4 value of 0.666.** The window lengths are identical, so the whole move is λ re-setting: Λ went 0.3355191 → 0.3445497 (+2.7%), which at w₄ = 3.821429 lifts Λ·w₄ from 1.282162 to 1.316672 and ANY_indep from 0.722563 to 0.731974; the max term rises from 0.345522 to 0.373029 as Uganda's λ rises. Combined: 0.666 → **0.678 (+0.012)**. **The headline barely moved because two frontiers were raised and three trimmed**; the composition changed much more than the total.

### 6.3 `local_transmission`

These are not powers of a common base (c_k varies with k), so each horizon is computed separately. ∏(1 − pᵢ) is evaluated as exp(−Σ[pᵢ + pᵢ²/2 + pᵢ³/3 + …]) with the higher-order terms carried explicitly. Order: UG, SS, CF, RW, CG, BI, TZ, ZM, AO.

| horizon | unrounded pᵢ | Σpᵢ | Σpᵢ²/2 | Σpᵢ³/3 (+ higher) | −ln∏ | ∏(1−pᵢ) | ANY_indep | maxᵢ | **ANY reported** |
|---|---|---|---|---|---|---|---|---|---|
| +1 | .007638 .007282 .004287 .001730 .002554 .001234 .000432 .000427 .000263 | 0.025847 | 0.000071 | ≈0.000000 | 0.025918 | 0.974415 | 0.025585 | 0.007638 | 0.85(0.025585)+0.15(0.007638) = 0.022893 → **0.023** |
| +2 | .031920 .029590 .017198 .008168 .010034 .004888 .001907 .001701 .001048 | 0.106453 | 0.001195 | 0.000022 | 0.107670 | 0.897924 | 0.102076 | 0.031920 | 0.086765 + 0.004788 = 0.091553 → **0.092** |
| +3 | .064143 .060793 .034813 .017214 .020404 .010437 .003993 .003504 .002160 | 0.217461 | 0.004938 | 0.000190 | 0.222590 | 0.800443 | 0.199557 | 0.064143 | 0.169623 + 0.009621 = 0.179244 → **0.179** |
| +4 | .100718 .095501 .054887 .029276 .032880 .016836 .006523 .005721 .003530 | 0.345871 | 0.012293 | 0.000762 | 0.358925 | 0.698427 | 0.301573 | 0.100718 | 0.256337 + 0.015108 = 0.271445 → **0.271** |

Worked example for +4: Σp = 0.345871; Σp² = 0.024586 → /2 = 0.012293; Σp³ = 0.002124 → /3 = 0.000708; Σp⁴ = 0.000197 → /4 = 0.0000493; Σp⁵/5 ≈ 0.0000038; Σp⁶/6 ≈ 0.0000003 → −ln∏ = 0.358925 → ∏ = e^(−0.358925) = 0.704688 × 0.991114 = 0.698427 → ANY_indep = 0.301573 → ANY = 0.85 × 0.301573 + 0.15 × 0.100718 = **0.271445**.

Bounds check against the reported CSV values: Σᵢ pᵢ = 0.028 / 0.107 / 0.217 / 0.348; maxᵢ pᵢ = 0.008 / 0.032 / 0.064 / 0.101 —
0.008 ≤ 0.023 ≤ 0.028 ✔  0.032 ≤ 0.092 ≤ 0.107 ✔  0.064 ≤ 0.179 ≤ 0.217 ✔  0.101 ≤ 0.271 ≤ 0.348 ✔
Also ANY(local) ≤ ANY(imported) at every horizon: 0.023 ≤ 0.224; 0.092 ≤ 0.426; 0.179 ≤ 0.572; 0.271 ≤ 0.678 ✔

### 6.4 Change table versus the prior round

Two comparisons are given because the horizon calendar moved forward a week. The **λ column** is the like-for-like epidemiological comparison. The **2026-10-25 column** compares the two sheets on the one calendar date they share (last round's +4, this round's +3); it falls for every neighbour simply because a week of event-free observation has elapsed and only 19.75 days of exposure now remain to that date instead of 26.75.

| neighbour | prior λ | this λ | prior P(imported by 2026-10-25) | this P(imported by 2026-10-25) | this +4 (2026-11-01) | driver of the change |
|---|---|---|---|---|---|---|
| **Uganda** | 0.105 | **0.115 ↑** | 0.346 | 0.292 | **0.373** | **Fifth consecutive week of confirmations in Mutwanga (Kasindi health zone), 12/2 → 15/3 with cases on 30 Sep and 1 Oct** — the trigger I pre-committed to; plus **Beni 329 → 376 (+47 in six days, CFR 67.0%)**, Mabalako/Kalunguta/Oicha all confirming, **North Kivu supplying half the national daily total**, and the **national curve rebounding +20.8%**. Capped by PoE at 100%/97.0% with 268,489 travellers, a cold West Nile axis and **103 days** of zero importations |
| **South Sudan** | 0.080 | **0.080 =** | 0.273 | 0.210 | **0.273** | **Dungu stayed at one case for 14 days** — the trigger failed for a second round — and the West Nile corridor is 35–67 days cold; offset by **15 consecutive days** of INSP/Africa CDC cross-border key messages, **Haut-Uélé still absent from the PoE table** on three consecutive days, and provincial growth (+7.4%/wk) slightly above national. Held |
| **Central African Republic** | 0.044 | **0.040 ↓** | 0.158 | 0.109 | **0.144** | **Sud Ubangi produced no third case in 10 days** (my own stated correction condition) and **Bas-Uélé produced none in 6 days**, holding at 10/4 after +42.9% the week before; Buta triage 75% → **100%**, all 10 Viadana/Buta/Ganga facilities followed up, surveillance teams deployed. Floor held by the continuing absence of a compliant treatment centre and an ambulance, Poko on the invasion-risk list, and Priority 1B |
| **Republic of the Congo** | 0.033 | **0.031 ↓** | 0.120 | 0.085 | **0.113** | Same Sud Ubangi silence, plus **INSP describing "a lull in Tshopo"** with the province at +8.9%/wk and its last cases living cases in Makiso-Kisangani; partly offset by the **Fluvial Corridor key message running 22 consecutive days now naming Sud Ubangi** and the **ERVEBO stock-out in Tshopo** |
| **Rwanda** | 0.031 | **0.035 ↑** | 0.113 | 0.096 | **0.127** | **Alimbongo — a zone on WHO's 20 September invasion-risk list — confirmed on 2 October with 4 cases including 2 post-mortem community deaths**, the first of the 19 to be realized; **Kayna 3/2 and Lubero 22/11** both confirming on the anchor day, i.e. the southward tip advancing; North Kivu at **50% of its health zones**. Capped by **Goma 130 days clean and `ended`**, **South Kivu `ended` 126 days**, Rwanda's entry restrictions and completed repeat readiness assessment |
| Burundi | 0.015 | **0.015 =** | 0.056 | 0.042 | **0.056** | South Kivu `ended`, 126 days; southward drift of North Kivu is a watch item but has not reached the Kivu frontier. Held |
| Tanzania | 0.0075 | **0.0075 =** | 0.028 | 0.021 | **0.028** | Frontier unchanged; South Kivu closed. Held |
| Zambia | 0.0052 | **0.0052 =** | 0.020 | 0.015 | **0.020** | Nia-Nia still active (4 of Ituri's 28 anchor-day cases) but the mining circuit still stops well short of Katanga; no Katanga-region case at any point. Held |
| Angola | 0.0033 | **0.0032 ↓** | 0.013 | 0.009 | **0.012** | The Ubangi frontier is silent 10 days, Tshopo is in a lull and Kinshasa remains unaffected, so the river-corridor argument is marginally weaker |
| **ANY_NEIGHBOUR** | Λ 0.3355 | **Λ 0.3445 ↑** | 0.666 | 0.572 | **0.678** | +2.7% on the aggregate log-hazard: two frontiers raised (Uganda, Rwanda), three trimmed (CAR, RoC, Angola), four held. §6.2 |

---

## 7. Leading indicators to watch (would trigger a re-issue)

1. **Whether Mutwanga confirms a sixth week and whether a case occurs at the Kasindi point of entry itself.** Mutwanga has now confirmed for five consecutive weeks (2 → 6 → 8 → 12 → 15). A sixth week, or a confirmed case at the Kasindi crossing itself, would push λ_Uganda to 0.130. Conversely 42 days of silence from 1 October (i.e. 12 November) would take it back toward 0.09.
2. **Whether North Kivu's rebound continues, and whether Beni holds above 40 cases/week.** North Kivu supplied 50% of anchor-day cases, grew ~8.8%/week and now has 50% of its health zones affected, with 28.4% laboratory positivity on the anchor day. A second consecutive week at that pace would push λ_Uganda and λ_Rwanda together; a renewed fall would justify unwinding both of this round's rises.
3. **Whether a second Rwanda-facing invasion-risk zone is realized.** Alimbongo was the first of the 19 to fall. **Rutshuru, Nyiragongo, Karisimbi, Kirotshe, Rwanguba or Kibirizi** confirming would move λ_Rwanda toward 0.050; **Kamango** would move λ_Uganda.
4. **Whether Sud Ubangi produces a third case.** Bulu has been silent 10 days. A third case, or a case in a second Sud Ubangi health zone, would re-raise λ_CAR toward 0.050 and λ_RoC toward 0.038; silence to **3 November** (42 days from 22 September) would take both to the floor.
5. **Whether Bas-Uélé breaks its silence.** Six days at 10/4. A new Viadana, Ganga or Buta case would restore λ_CAR; silence to **7 November** would close the province.
6. **Whether Dungu produces a second case, or Aba/Doruma confirm.** Dungu has been a single case for 14 days; its 42-day clock runs to **30 October**, inside the +4 window. A second case would push λ_South Sudan toward 0.095; reaching 30 October silent would take it toward 0.060.
7. **Whether Haut-Uélé resumes point-of-entry reporting.** The province fronting South Sudan has now been absent from the national PoE table on at least six reporting days. Restored reporting would be a genuine dampener.
8. **Whether North Kivu's community alerting recovers to the 80% band.** 20.6% → 42.6% → 39.4% → 71.7% over four days. A sustained return above 80% would be a real detection improvement on the Uganda/Rwanda-facing front; a relapse below 40% would offset any national deceleration.
9. **Whether the isolation/transfer gap closes.** 51.1% of investigated suspected cases transferred on the anchor day, and two confirmed cases left the Mangobo treatment centre and remained at home. Infectious people not in isolation near a border is the direct mechanism for both events.
10. **Whether the point-of-entry network holds.** 100% strategic-point functionality with ~268,000 travellers/day and 97.0% screening is the single biggest countervailing fact of the round; its loss would remove the main dampener. The jump from 4 to 8 PoE alerts is worth watching as either better sensitivity or more leakage.
11. **WHO's weekly report 20 and any re-issue of the priority tiering or invasion-risk forecast.** WHO's newest data are twelve days behind the anchor and the tiering is unchanged since 13 September. A report that confirms North Kivu's rebound on WHO's own 21-day metric, or that adds the Republic of the Congo to the 16 August "particularly high risk of importation" named list, would move several neighbours at once.
12. **Whether Uganda's border posture has changed.** The record of the 27 May closure has no source newer than 19 July — 75 days before the anchor. Any evidence of reopening would push λ_Uganda up sharply.

---

## 8. Key uncertainties and labelled structural priors

**Structural priors (not evidenced by any in-repo figure — flagged as such):**
- *Corridor volumes and geography.* That Goma–Gisenyi, Uvira–Bujumbura, Kasumbalesa, Kigoma–Kalemie and the Brazzaville–Kinshasa pair are high-volume crossings, and that Congo-River barge transit from Kisangani to Kinshasa is slow, is treated as static border geography. What **is** evidenced is that Dungu borders South Sudan (INSP), that Sud-Ubangi borders CAR and the Republic of the Congo (WHO), the WHO-named corridors, the realized trucking-route importation into Uganda, the Kasindi alert and body movements, Africa CDC's Ubangi River corridor and the measured per-day traveller volumes.
- *Where Alimbongo, Kayna, Lubero, Biena and Manguredjipa sit relative to the Rwanda frontier.* The repo evidences only that they are North Kivu health zones, that Alimbongo was on WHO's invasion-risk list alongside six Rwanda-facing zones, and that North Kivu now has 17 of 34 zones affected. That Alimbongo and Kayna are inland Lubero-territory zones rather than frontier zones is static geography and is the main reason λ_Rwanda stops at 0.035 rather than 0.05.
- *Where Ganga, Buta, Viadana, Limba and Bulu sit relative to the CAR/RoC frontier.* The repo evidences only that the first four are Bas-Uélé health zones and that Bulu is one of Sud Ubangi's 16, and that both provinces adjoin CAR (and Sud Ubangi also RoC).
- *Conditional onward-transmission probability c_k.* No in-repo estimate exists; anchored qualitatively on the Uganda (5 local cases) versus France/Germany (none) contrast, on the absence of any usable BDBV vaccine, and on a BDBV serial interval inferred from the repo's 21-day contact-follow-up and 42-day conventions.
- *Relative national detection/response capacity.* That Rwanda and Tanzania detect and contain faster than CAR and peripheral South Sudan is inferred from WHO's recorded readiness activities plus a structural prior; the repo gives country-level priority tiers and a pooled 55% → 61% readiness score, not country-by-country scores.
- *Effect of Uganda's border posture.* Assumed to persist through the window; the newest dated record is 75 days old.
- *The dependence weight φ = 0.15.* A judgement about how much of the "≥1 neighbour" risk is a common shock. Nothing in the repo measures it.

**Uncertainties and things I could not assess:**
- **Ten rounds, zero events.** The strongest single argument against every number here is that ~161 country-weeks have passed with no importation into any neighbour. It is the main reason the eight non-Uganda neighbours stay at or below 0.273 at +4 despite WHO's "particularly high risk" language for three of them and a regional risk level of **high**.
- **The rebound is one week.** The +20.8% weekly rise rests on a single clean 7-day window and is partly composition (North Kivu up, Ituri down). If it is noise, λ_Uganda at 0.115 and λ_Rwanda at 0.035 will both prove too high — the mirror image of the Dungu and Bulu errors of the two previous rounds, which I am explicitly trying not to repeat by capping both rises well short of what the raw signal would support.
- **Alimbongo is four cases on one day with no history.** Treating it as evidence of an invasion-risk frontier advancing is a judgement; it could equally be a single retrospectively detected cluster. It is used to justify a 13% rise in λ_Rwanda, not more.
- **Trimming CAR and RoC on silence is symmetric but risky.** Ten days of Sud Ubangi silence and six of Bas-Uélé silence are short relative to a 21-day incubation period; the trims are deliberately partial (about three-fifths of last round's rise unwound for CAR, two-fifths for RoC).
- **WHO's data are twelve days behind the anchor.** No independent 21-day trend metric exists this round to corroborate or contradict the series' weekly rebound. The judgement that North Kivu is re-accelerating rests on INSP daily reporting alone.
- **Africa CDC documents completeness failures in the surrounding indicators** — unreconcilable PoE traveller components, an omitted active-health-zone count in two of the last six reports, an omitted health-worker count in N°141, and Uganda's totals carried from a dashboard. None of these touch the case/death series, which is the reference, but they limit how much weight the PoE and health-zone indicators can bear.
- **Contact-follow-up figures remain unreliable.** The national denominator moved between 31,092 and 32,654 across 30 September – 2 October. Follow-up is read qualitatively only.
- **Detection, not arrival, defines the event.** The Sud Ubangi index case travelled on 10 July and was confirmed on 10 September — a 62-day gap. National laboratory positivity of 16–20% is itself flagged by Africa CDC as evidence that testing reaches only a fraction of infections. All of this truncates `imported_case` and, more strongly, `local_transmission`.
- **Border closure is double-edged.** Uganda's closure plausibly explains the 14.7-week zero-importation run, but WHO repeatedly notes displacement to informal crossings — so it may be shifting importation from *detected* to *undetected*, depressing `imported_case` while raising `local_transmission` conditional on arrival.
- **Drivers I could not assess at all:** each neighbour's *internal* surveillance sensitivity in its own border districts (no in-repo country-level indicators beyond priority tier and the pooled readiness score); current traffic volumes at any crossing on the neighbour side; the security situation inside South Sudan's Western Equatoria opposite Dungu; whether any neighbour has changed its entry measures since mid-July; and whether the DRC's PoE network covers Haut-Uélé at all at present.
- **Interior values by design.** No probability is 0.000 or 1.000 (the three floored values are declared in §5.3). Both ends of the sheet carry substantial epistemic uncertainty, and the whole set would shift materially on any single confirmed importation.

---

## 9. Self-check performed

- All 80 probabilities ∈ [0,1], reported to **3 decimals**. ✔
- **Non-decreasing across +1 → +4** for all 10 `neighbour_country` values × 2 events, checked row by row, including the low end (Angola `local_transmission` 0.001 → 0.001 → 0.002 → 0.004; Tanzania 0.001 → 0.002 → 0.004 → 0.007; Zambia 0.001 → 0.002 → 0.004 → 0.006). ✔
- **`local_transmission` ≤ `imported_case`** at every neighbour × horizon (largest ratio is CAR at +4: 0.055 vs 0.144, i.e. c = 0.38). ✔
- **`ANY_NEIGHBOUR`**: maxᵢ pᵢ ≤ ANY ≤ min(1, Σᵢ pᵢ) for both events at all four horizons, verified in §6.2 and §6.3 against the **reported** CSV values, not the unrounded ones. ✔ ANY(local) ≤ ANY(imported) at every horizon. ✔
- **Row count:** 9 neighbours × 2 events × 4 horizons = 72, plus 8 aggregate rows = **80 rows** + header; **8 rows per neighbour**. ✔
- Header exactly `forecast_date,anchor_date,days_from_anchor,source_countries,neighbour_country,event,horizon,horizon_date,probability`. ✔
- The DRC appears only in `source_countries`, never as `neighbour_country`; France, Germany, Ethiopia and Kenya absent; Uganda appears only as a `neighbour_country` (justified in §2.1). ✔
- `forecast_date` = 2026-10-06 for all rows; `anchor_date` = 2026-10-02 for all rows; `days_from_anchor` = 9/16/23/30; `horizon_date` = 2026-10-11, 2026-10-18, 2026-10-25, 2026-11-01 exactly as given in the runtime contract (weekday-label discrepancy declared in §2.4). ✔
- Anchor reconciled three ways (§2.3): the CSV row itself; the metadata `latest_date`/`latest_value`; arithmetic closure 8,376 + 66 = 8,442 and 4,042 + 38 = 4,080. Provincial totals sum to 8,442 and 4,080 exactly. ✔
- Every current-outbreak figure cited traces to a file listed in §1; no internet was used, no code was executed, and all arithmetic is shown above. ✔
- Safety boundary: only population-level epidemiological and preparedness findings used; no laboratory, sampling, diagnostic, clinical-treatment, pathogen-handling or other protocol-level detail retrieved, restated or inferred, and nothing reconstructed from memory or analogy. ✔
