# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak, DRC

`forecast_date` = **2026-10-27** (pipeline runtime contract). Information cutoff = everything committed in this repository at that time; only in-repo material published at or before it is used. No internet; all arithmetic done by hand and shown below.

**Estimand.** Of all true BDBV cases (by symptom onset) or deaths (by date of death) in **DRC** up to `anchor_date`, whether or not they were ever tested, the fraction **ever** reported as a *confirmed* case or *confirmed* death — including reports that arrive after the anchor. This is a **present-state nowcast keyed to the anchor**. It is **not** a +1..+4-week forecast of counts, regime or spillover, and it is **not** reporting delay: counts still queued in the INSP/DHIS2 pipeline are *not* underreporting here (that is the late-reporting task). The target is the mass that will **never** enter the confirmed count — bodies buried unswabbed, mild cases never tested, deaths never alerted.

**Scope.** DRC only (`country = DRC`). Uganda and the readiness neighbours enter only through the spillover forecast.

**Prior.** No `prior_forecasts/` mount this run; per the runtime contract the previous round in-repo — `forecasts/underreporting/2026-10-20.csv` + `reasoning/2026-10-20_underreporting.md` (anchor 18 Oct, 9 552 / 4 602; deaths 0.713 [0.531, 0.871]; cases 0.386 [0.244, 0.579]) — is the prior. It is used as a **prior, not copied**; §7 documents every move and how its stated expectations fared.

---

## 1. Sources actually read this run (all in-repo, no internet)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recovered / suspected-in-isolation. Rows now run to **2026-10-24** (**9 964 / 4 841 / 2 670 recovered / 1 008 in isolation**). Rows 2026-10-17 → 2026-10-24 read in full |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub INRB-UMIE/BDBV2026-Data series `latest_date` **2026-10-21** (9 765 / 4 727); `insp_fallback` + `insp_gap_fallbacks` supply **2026-10-20 (9 704 / 4 687)**, **2026-10-22 (9 816 / 4 757)**, **2026-10-23 (9 876 / 4 803)** and **2026-10-24 (9 964 / 4 841)** from INSP SitReps n°159, n°161, n°162 and **n°163**; `github_parser_conflicts` still records the 11 October one-unit case conflict and the old "4 / 2" parse defect for 7 and 8 October |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 1068: SitReps n°158–n°163 day by day with the community / intra-CTE death split and the daily sample/positivity line; **66 of 178 health zones (37.1%) affected across eight provinces — Ituri 28/36, Nord-Kivu 17/34, Haut-Uélé 7/13, Tshopo 7/23, Bas-Uélé 4/11 (revised up from 3/11 on 24 October), Sud-Kivu 1/34, Sud-Ubangi 1/16, Nord-Ubangi 1/11**); province records — Ituri (2131), North Kivu (6420), Haut-Uélé (18142), Tshopo (18743); health-zone records — Mongbwalu (2874), Rwampara (3692), Bunia (4545), Nyankunde (5377), Butembo (7088), Katwa (7826), Bambu (8447), Nizi (9150), Aru (10517), Oicha (10800), Kyondo (11181), Beni (11814), Lita (13334), Mangala (13842), Mambasa (14335), Tchomia (14841), Nia-Nia (15798), Musienene (16542), Mandima (17111), Wamba (17479), Pawa (19831), Isiro (20342), Kalunguta (20835), Kabondo (21010) |
| `data/npi-summaries/npi_summary.json` | National alert funnel (938); contact follow-up with denominators (2070); **Ituri burial pillar (3043)**; laboratory throughput and positivity by province (3966); **North Kivu burial pillar (15261)**; IPC rings and decontamination (9530, 14553, 19058); NK IPC/WASH scoring (16343); NK RCCE (17031); escorts / security (19455); Tshopo burial and IPC (20421, 19861); Haut-Uélé (21582, 22436); Bas-Uélé (23481); case-management / treatment-centre construction (12785, 15780) |
| `data/context-summaries/context_summary.json` | **Health-worker cohort refreshed (692): WHO key figures for 19 October 2026 — 301 health-worker cases and 48 health-worker deaths in DRC**; WHO weekly mortality split and the ~30% non-designated-facility statement (26156); alert funnel and verification collapse (33726, 34323); contact follow-up (5806); Ituri burial pillar (14795, 16143); Tshopo swabbing refusals (29324), absconded confirmed cases (30514), violence against teams (33366); Haut-Uélé swab/burial refusals (30356), absconding (29467), IPC gaps (31031, 31115); Bas-Uélé (31409, 32868, 32434); North Kivu burial resistance and backlog (30824), reporting gaps (25381), care outside treatment centres (28529); South Kivu (33869); Nord-Ubangi (28245, 8780); points of entry and screening refusals (6700, 11225, 17594); bed occupancy (14161); WHO situation interpretation of 19 October (3988, 22901, 34355); Sud-Ubangi (34993); ambulances (12614, 26400); psychosocial coverage (25011); reporting-completeness defects (32311) |
| `data/pharma-summaries/pharma_summary.json` | Vaccination of frontline providers — **North Kivu 472 of a 7 105 Beni sub-target (6.6%) on 20 October** (7459); Ituri frontline-provider vaccination briefly suspended then resumed at Bunia and Mongbwalu (4997, 5314); clinical-trial entries noted only as "continuing" |
| `data/{context,spread,npi,pharma}-summaries/screened_reports.json` | Newest screened sources: INSP `2026-10-19` … **`2026-10-24_INSP_report.pdf`**, and — new this round — **`2026-10-19_afro_who_reports.pdf`** (the first WHO refresh in two rounds). The newest Africa CDC remains `2026-10-02_bundibugyo_sitrep.pdf`, so Africa CDC-derived quantities are **22 days stale at the anchor** |
| `forecasts/underreporting/2026-10-20.csv`, `reasoning/2026-10-20_underreporting.md` | Previous round (prior, not copied) |

### 1a. Anchor determination and reconciliation

`anchor_date` = the latest date on or before the cutoff on which the DRC series reports a cumulative confirmed case or death count = **2026-10-24**. Anchor values: **9 964 cumulative confirmed cases, 4 841 confirmed deaths** (last row of `DRC_numerical_data_daily.csv`, sourced from the INSP SitRep n°163 fallback recorded in the metadata; `spread_summary`'s DRC record carries the same figures — "Cumulative national totals reach 9964 confirmed cases and 4841 confirmed deaths (case fatality 48.6%)").

**Crude national CFR at the anchor** = 4 841/9 964. 9 964 × 0.485 = 4 832.54; 4 841 − 4 832.54 = 8.46; 8.46/9 964 = 0.000849 → **0.485849 = 48.585%** (48.178% at the previous anchor, **+0.41 points**). This is the first clear rise in six weeks; it ran 48.21% (19 Oct) → 48.30% → 48.41% → 48.46% → 48.63% → 48.59% (24 Oct).

**Provincial reconciliation at the anchor (eight provinces, exact).**

- cases: Ituri 7 179 + North Kivu 2 251 + Haut-Uélé 436 + Tshopo 77 + Bas-Uélé 13 + South Kivu 3 + Sud Ubangi 2 + Nord-Ubangi 3. 7 179+2 251 = 9 430; +436 = 9 866; +77 = 9 943; +13 = 9 956; +3 = 9 959; +2 = 9 961; +3 = **9 964** = national ✔
- deaths: Ituri 3 355 + North Kivu 1 262 + Haut-Uélé 190 + Tshopo 27 + Bas-Uélé 4 + South Kivu 1 + Sud Ubangi 1 + Nord-Ubangi 1. 3 355+1 262 = 4 617; +190 = 4 807; +27 = 4 834; +4 = 4 838; +1 = 4 839; +1 = 4 840; +1 = **4 841** = national ✔

(Ituri 7 179 / 3 355, North Kivu 2 251 / 1 262, Haut-Uélé 436 / 190 and Tshopo 77 / 27 are published directly in the 24 / 23 October province records; Bas-Uélé 13 / 4 is unchanged since 9 October; South Kivu 3 / 1, Sud Ubangi 2 / 1 and Nord-Ubangi 3 / 1 are residuals, and the eight-province sums close to the unit on **both** metrics.)

Provincial crude CFRs: Ituri 3 355/7 179 = **46.73%** (7 179 × 0.467 = 3 352.6; 2.4/7 179 = 0.00033 → 0.46733; was 46.22%), North Kivu 1 262/2 251 = **56.06%** (2 251 × 0.56 = 1 260.56; 1.44/2 251 = 0.00064 → 0.56064; was 56.43%), Haut-Uélé 190/436 = **43.58%** (was 42.65%), Tshopo 27/77 = **35.06%** (was 34.25%), Bas-Uélé 4/13 = 30.77%. Ituri's share of cumulative cases 7 179/9 964 = **72.05%** (72.86%); North Kivu's 2 251/9 964 = **22.59%** (21.82%); North Kivu's share of cumulative **deaths** 1 262/4 841 = **26.07%** (25.55%).

**Source agreement.** INSP SitRep n°163 and the processed CSV agree exactly (9 964 / 4 841). A **new WHO report (19 October) was screened this round**, so the WHO-derived community-death split, alert-volume series, laboratory-capacity statement and health-worker cohort are now **5 days stale at the anchor** against 14 last round. Africa CDC was not refreshed (2 October, 22 days stale).

### 1b. Internal validation of the anchor window (19–24 Oct) and data-quality defects

Daily national notifications from SitReps n°158–n°163 (`spread_summary` 1068):

| Reporting day | new confirmed cases | community deaths (post-mortem swab) | intra-CTE deaths | deaths of the day | samples (positives) |
|---|---|---|---|---|---|
| 19 Oct (n°158) | 85 (Ituri 43, NK 33, HU 6, Tshopo 2, N-Ubangi 1) | 29 | 15 | 44 | 514 (85) |
| 20 Oct (n°159) | 67 (Ituri 37, NK 29, Tshopo 1) | 23 | 18 | 41 | 462 (67) |
| 21 Oct (n°160) | 71 (Ituri 40, NK 27, HU 4) | 23 | 18 | 41 | 580 (71) |
| 22 Oct (n°161) | 51 (Ituri 27, NK 20, HU 4) | 12 | 18 | 30 | 545 (51) |
| 23 Oct (n°162) | 60 (NK 29, Ituri 28, HU 2, Tshopo 1) | 31 | 15 | 46 | 450 (60) |
| 24 Oct (n°163) | 88 (Ituri 44, NK 39, HU 5) | 26 | 12 | 38 | 512 (88) |
| **Total** | **422** | **144** | **96** | **240** | **3 063 (422)** |

Arithmetic: cases 85+67 = 152; +71 = 223; +51 = 274; +60 = 334; +88 = **422**. Community 29+23 = 52; +23 = 75; +12 = 87; +31 = 118; +26 = **144**; intra-CTE 15+18 = 33; +18 = 51; +18 = 69; +15 = 84; +12 = **96**; 144+96 = **240** ✔. Samples 514+462 = 976; +580 = 1 556; +545 = 2 101; +450 = 2 551; +512 = **3 063**.

**Series increments.** Cases: 9 637−9 552 = 85 ✔; 9 704−9 637 = 67 ✔; 9 765−9 704 = **61** (vs 71 notified ✗); 9 816−9 765 = 51 ✔; 9 876−9 816 = 60 ✔; 9 964−9 876 = 88 ✔; total 9 964 − 9 552 = **412** against 422 notified. Deaths: 44 ✔, 41 ✔, **40** (vs 41 ✗), 30 ✔, 46 ✔, 38 ✔; total 4 841 − 4 602 = **239** against 240 notified.

**The whole discrepancy is North Kivu, 21 October.** NK cumulative moves 2 146 → 2 163 (**+17**) and 1 199 → 1 210 (**+11**) while SitRep n°160 narrates 27 new confirmed cases ("the province's highest recent daily level") and 8 community + 4 intra-CTE = 12 deaths; the provincial laboratory line for the same day reports 278 samples at Beni and Butembo with **27 positives (9.7%)**. Ituri (+40) and Haut-Uélé (+4) close exactly on that day, and 40+17+4 = **61** = the national increment ✔. So the national cumulative is internally consistent and the narrative over-states NK by 10 cases and 1 death. **Flagged, not adjusted**; it is a fresh count-harmonisation defect and it feeds the interval, not the point estimate.

**Provincial window increments close exactly.** Ituri cases 43+37+40+27+28+44 = **219** = 7 179 − 6 960 ✔; Ituri deaths 25+29+27+18+22+17 = **138** = 3 355 − 3 217 ✔, of which community 15+15+13+5+13+11 = **72** and intra-CTE 10+14+14+13+9+6 = **66** (72+66 = 138 ✔). NK cases 33+29+27+20+29+39 = 177 against the cumulative **167**; NK deaths 15+8+12+11+21+20 = 87 against the cumulative **86**; both gaps are the 21 October item above. NK community 11+7+8+6+17+14 = **63**, intra-CTE 4+1+4+5+4+6 = **24**. National residual for Haut-Uélé + Tshopo + Nord-Ubangi: cases 412 − 219 − 167 = **26** = HU 21 + Tshopo 4 + Nord-Ubangi 1 ✔; deaths 239 − 138 − 86 = **15** = HU 13 + Tshopo 2 ✔, and the community/intra residuals 144 − 72 − 63 = 9 and 96 − 66 − 24 = 6 sum to the same 15 ✔.

**Independent laboratory cross-check.** The laboratory pillar's living/dead split reproduces the provinces' community-death counts exactly on the two days it is published at that granularity: Ituri 15 deaths on 19 October and 15 on 20 October (province record 15 and 15 ✔); North Kivu 11 and 7 (province record 11 and 7 ✔). Province positives also reproduce the provinces' notified confirmations on every published day (Ituri 43, 37, 40, 27, 28, 44 = 219 ✔; NK 33, 29, 27, 20, 29, 39 = 177, carrying the same 21 October overstatement).

**Defects, none used in arithmetic.** (i) The **national alert table covered only 6, 7, 5, 5, 5 and 4 of the eight affected provinces** on the six days — **four on the anchor day**, with Bas-Uélé, Sud-Ubangi and Tshopo all carrying their alert indicators as "not available". (ii) **Alert verification collapsed on 23 October**: only 3 427 of 4 068 alerts (84.2%) were verified, North Kivu carrying **626 unverified of 2 074 including 972 alerts carried over from the previous day**. (iii) **Ituri published no swab figure for 22 October** (burials only). (iv) Ituri's community-engagement reporting completeness ran at **9/28 (32.1%), 13/28 (46.4%), 11/28, 12/28 (42.9%) and 10/28** health zones; Haut-Uélé transmitted IPC data from only four of seven health zones on most days and no case-management data at all on 24 October; Bas-Uélé transmitted no alert data on 19 or 24 October. (v) **Ituri's treatment-centre deaths "to be allocated" by health zone were not refreshed** and stand at the 16 October figure of **493** (15.5% of the province's confirmed deaths at that date). (vi) The 7 and 8 October cumulative cells remain blank through the known parser defect.

## 2. Frame

- **Country: DRC only.** The national count is **66 of 178 affected health zones** across **eight** provinces (66 of 178 across eight at the previous anchor; Bas-Uélé was revised from 3/11 to 4/11 and North Kivu from 16/34 to 17/34 while Haut-Uélé and others held).
- **Anchor:** `anchor_date` = **2026-10-24**; anchors **9 964** confirmed cases and **4 841** confirmed deaths.
- No `+1..+4` horizons and no `horizon` / `days_from_anchor` columns: the estimate is for the present state at the anchor.

---

## 3. DRC — deaths

Mechanism: a death enters the confirmed count only if (a) it occurs in a designated treatment/transit centre in an already-confirmed patient, or (b) it is alerted, reached by a burial team, **post-mortem swabbed**, and the swab is positive and reported.

### Signal D1 — where confirmed deaths occur (the pool at risk of being missed) — **clearly improved, and corroborated by a fresh WHO reading**

National, 19–24 Oct (table in §1b): community **144**, intra-CTE **96**, total **240** → community share **144/240 = 60.00%**.

Series to date: 69.0% (3–5 Aug) → 58.2% → 58.4% → 60.7% → 76.0% → 68.3% → 61.2% (13–19 Sep) → 62.9% (20–26 Sep) → 70.4% (27 Sep–2 Oct) → 64.4% (4–10 Oct) → 64.7% (11–18 Oct) → **60.0% (19–24 Oct)**. A **4.7-point improvement** and the lowest multi-day reading since mid-September.

**WHO corroboration, refreshed for the first time in two rounds** (`context_summary` 26156, report of 19 October): weekly confirmed deaths fell **5.2%** between 5–11 and 12–18 October, **community deaths falling 14.0% (157 → 135)** while **deaths in treatment facilities rose 13.2% (76 → 86)**, so the community proportion **fell from 67.4% to 61.1%**. WHO nevertheless stresses that more than six in ten confirmed deaths still occur in the community. The INSP window reading for the following six days (60.0%) sits just below WHO's 61.1%, exactly as in previous rounds.

**Province decomposition.**

- **Ituri**: splits published on all six days. Community **72**, intra-CTE **66**, total 138 → community share **72/138 = 52.17%** (138 × 0.52 = 71.76; 0.24/138 = 0.00174), against 62.94% last window — **−10.8 points, the lowest Ituri reading of the outbreak**.
- **North Kivu**: community **63**, intra-CTE **24**, total 87 → community share **63/87 = 72.41%** (87 × 0.72 = 62.64; 0.36/87 = 0.00414), against 72.28% — **flat, and still the worst in the country**. NK's deaths are 86/239 = 36.0% of the window's confirmed deaths against 167/412 = 40.5% of its cases.
- **Haut-Uélé / Tshopo**: +15 deaths, of which **9 community and 6 intra-CTE** (60.0% community, against 40.9% last window) — this group has flipped from facility-dominated to community-dominated.

**The WHO facility split was NOT refreshed and is now about thirteen weeks old** (labelled: single stated figure, week to 20–26 July, `context_summary` 26156): community deaths operationally include all deaths outside designated treatment facilities even though **approximately 30% of them occur in non-designated health facilities rather than in the community**. Retained with the usual sensitivity.

**North Kivu's directly measured facility split was also not refreshed**: the 14–15 October measurement — 27 of 49 (55.1%) and 36 of 57 (63.2%) notified deaths in non-dedicated health-care establishments, combined **63/106 = 59.43%** — remains the latest, and is retained.

### Signal D2 — post-mortem swab coverage of death alerts — **Ituri gave back last round's record; North Kivu fell below 100% for the first time in five rounds**

**Ituri burial pillar** (`npi_summary` 3043, `context_summary` 14795/16143; swabs published on five of six days):

| Date | burial alerts (incl. carried) | safe burials | swabs | bodies denominator | failures noted |
|---|---|---|---|---|---|
| 19 Oct | 115 (6 carried) | 85 (73.9%) | 86 | of 104 (82.7%) | 21 burials failed; 18 of 104 (17.3%) unswabbable |
| 20 Oct | 86 (9 carried) | 54 (62.8%) | 53 | of 71 (74.6%) | 22 failed; 18 of 71 (25.4%) unswabbable; 10 carried |
| 21 Oct | 87 | 51 (58.6%) | 50 | of 70 (71.4%) | 23 failed; 20 of 70 (28.6%) unswabbable; 13 carried |
| 22 Oct | 76 (13 carried) | 47 (61.8%) | not published | — | 13 postponed |
| 23 Oct | 71 (11 carried) | 47 (66.2%) | 47 | — | — |
| 24 Oct | 78 (8 carried) | 56 (71.8%) | 56 | — | 22 of 78 (28.2%) unperformed; resistance at Bambu, Mangala, Fataki, Mandima |

Window arithmetic on the five days with swabs published: alerts 115+86 = 201; +87 = 288; +71 = 359; +78 = **437**. Swabs 86+53 = 139; +50 = 189; +47 = 236; +56 = **292**. **292/437 = 66.82%** (437 × 0.66 = 288.42; 3.58/437 = 0.00819), against 544/754 = 72.15% last window — **−5.3 points**. Burials over all six days 85+54+51+47+47+56 = **340** of 115+86+87+76+71+78 = **513** alerts = **66.28%** (513 × 0.66 = 338.58; 1.42/513 = 0.00277), against 68.44% — −2.2 points.

Historical Ituri swab series: 68.2% → 65.9% → 63.1% → 71.4% → 58.6% → 66.9% → 70.4% → 69.75% → 67.21% → 69.60% → 72.15% → **66.82%**. Twelve-window mean: previous eleven-window sum 743.21 + 66.82 = 810.03; /12 = **67.50%** — the latest observation sits **0.68 points below** the long-run mean, i.e. essentially at it, and last round's record high has been fully given back. Two-window (14-day) view: **(544+292)/(754+437) = 836/1 191 = 70.19%** (1 191 × 0.70 = 833.7; 2.3/1 191 = 0.00193).

Body-level coverage (swabs ÷ bodies actually reached), three days: 86+53+50 = **189** of 104+71+70 = **245** → **189/245 = 77.14%** (245 × 0.77 = 188.65; 0.35/245 = 0.00143), against 80.40% last round — **−3.3 points**.

Directly measured stratum gradient (**12 August, still the only day INSP splits burial completion by setting**): households 43 of 59 = 72.9%, non-designated health facilities 7 of 8 = 87.5%, treatment centres 20 of 21 = 95.2% (facility/household ratio 87.5/72.9 = **1.200**); on 14 August ~88% of non-ETC alerts were household deaths. Solving overall coverage `q` into strata with that mix and gradient: `0.88·h + 0.12·(1.20h) = q → h = q/1.024`.

- at q = 0.668192: **h = 0.652531** (1.024 × 0.652531 = 0.652531 + 0.015661 = 0.668192 ✔), facility = 1.20 × 0.652531 = **0.783037**
- at q = 0.701931 (14-day): **h = 0.685479** (1.024 × 0.685479 = 0.685479 + 0.016451 = 0.701930 ✔), facility = **0.822575**

**North Kivu burial pillar** (`npi_summary` 15261; published on all six days, under a changed reporting format that now gives "alerts received", burials and bodies swabbed):

| Date | new alerts | burials | swabs | notes |
|---|---|---|---|---|
| 19 Oct | 53 (+40 carried) | 48 | **52** | 44 burials carried forward; one body unswabbable at Vuhovi (community resistance) |
| 20 Oct | 67 | 53 | **66** | 57 carried forward; one body unswabbable at Musienene (family resistance) |
| 21 Oct | 76 | 64 | **64** | 45 carried forward |
| 22 Oct | 61 | 61 | **59** | — |
| 23 Oct | 64 | 57 | **60** | 29 of 51 expected IPC rings opened (56.9%) |
| 24 Oct | 61 | 53 | **61** | **50 burials carried over for want of the families' agreement**; 14 of 22 rings (63.6%) |

New alerts 53+67 = 120; +76 = 196; +61 = 257; +64 = 321; +61 = **382**. Swabs 52+66 = 118; +64 = 182; +59 = 241; +60 = 301; +61 = **362**. **362/382 = 94.76%** (382 × 0.94 = 359.08; 2.92/382 = 0.00764), against **381/381 = 100.0%** last round — the first time in five rounds that North Kivu has not swabbed every new death alert. Burials 48+53+64+61+57+53 = **336**; 336/382 = **87.96%** of new alerts received a safe and dignified burial, but **50 burials were still pending for want of family agreement at the anchor** (40 last round).

**Haut-Uélé**: adverse — on 19 October **two families refused the safe and dignified burial and the swab at Isiro and a body was removed by the family at the Libiki hospital centre after a refusal of the swab**; on 21 October **one body could not be swabbed at Wamba because of resistance**; on 22 October **two safe and dignified burials could not be carried out at all because of community resistance (Boma Mangbetu, Legu)**; a **confirmed case which had escaped from Isiro died in the Bala health area of Rungu**; IPC kits are lacking, IPC supervisors are not activated in four health zones, facility IPC scores ran as low as 4.8–13%, only four of seven health zones transmitted IPC data on most days and no case-management data reached the national report on 24 October. Offsetting: all nine Boma Mangbetu households decontaminated and 57 providers briefed (21 Oct); 95 community alerts and two death alerts notified with all 15 feedbacks resolved within 48 hours (22 Oct).

**Tshopo**: the clearest provincial deterioration of the round. On **20 October, of six burial alerts only one burial was carried out and two bodies swabbed, while nine bodies could not be swabbed in the absence of the families and the body of the province's 71st confirmed case was recovered by the family before the safe and dignified burial**; on **21 October no safe and dignified burial at all was carried out (six deferrals) and four bodies could not be swabbed**; one further body could not be swabbed on 23 October; **assaults and threats against the teams persisted at Bafwasende and extended to PK 15 on the Buta road, where the house of a community relay was burnt down**, giving rise to advocacy with the FARDC; **four to five confirmed cases remained wandering in the community or lost to view at Bafwasende throughout the window**; only 25 kg of chlorine was available against a requirement of 1 800 kg; the province's alert indicators were "not available" on 24 October. Offsetting: all 16 health establishments followed up and 201 providers briefed on 21 October; vehicles, motorcycles and an ambulance received; the Bafwasende treatment centre and the Meteo extension under construction.

**Bas-Uélé**: **no safe and dignified burial was carried out on 19, 20, 21 or 22 October**; no alert data transmitted on 19 or 24 October; two swab failures at Ganga on 22 October; 92–118 suspected cases isolated in ordinary health establishments with no nutritional support and still no standards-compliant treatment centre; 16 of 20 priority facilities without functional triage and only 130 of 632 providers (20.6%) trained. Offsetting: bodies were swabbed at Buta, Ganga and Agri-Uele; seven burial alerts notified on 23 October; the province recorded the country's **highest contact-follow-up rate (95.5–99.5%)** and notified 13 of the 18 national point-of-entry alerts on 24 October; its affected health-zone count was revised upward 3/11 → 4/11.

**South Kivu**: point-of-entry reporting completeness stuck at **55.6% (five of nine)**, the lowest nationally, with no isolation arrangement at Kavimvira, Kalundu Port SNCC or Baraka, and **none of the three lifeless bodies notified at the Kavimvira crossing on 20 October was swabbed**. Its own outbreak is closed (1 case, 1 death, nothing since 29 May), so this affects interception rather than its cumulative count.

**Nord-Ubangi**: alert indicators carried as "not available"; **210 of the 213 alerts left without definitive classification nationally on 20 October were in Nord-Ubangi**; confirmation depends on shipping samples to the Gbadolite laboratory (12 in transit on 24 October).

**Coverage caveat that keeps the interval wide:** no burial-pillar health-zone reporting-completeness figure newer than **13 of Ituri's 32 health zones (40.6%) on 3 August** appears in the repo; Ituri missed one of six swab days; the national alert table covered only four of eight provinces on the anchor day.

### Signal D3 — deaths that never generate an alert — **mixed, with one clearly adverse new measurement**

- Burial-pillar **alert reporting rate of 40% (11 of 25)** in Ituri, 15 July — still the only such measurement in the repo.
- Mongbwalu retrospective (18 May): 256 patient records for 1 Apr – 14 May found 57 hospital deaths, while a meeting with five health-area nurses **surfaced a further 45 community deaths never notified** → 45/102 = **44.1% invisible at outbreak start**. Still the anchor for how bad the earliest, most heavily weighted period was.
- **National alert funnel** (`npi_summary` 938; `context_summary` 33726, 34323):

| Day | alerts (provinces reporting) | validated suspected | investigated | transferred |
|---|---|---|---|---|
| 19 Oct | 3 184 (6) — all verified (100.0%) | 556 (17.5%) | 533 (95.9%) | 272 (51.0%) |
| 20 Oct | 3 856 (7) — 213 left unclassified | 663 (17.5%) | 656 (98.9%) | 293 (44.7%) |
| 21 Oct | 3 210 (5) | 481 (15.0%) | 469 (97.5%) | 255 (54.4%) |
| 22 Oct | 3 104 (5) | 451 (14.5%) | 410 (90.9%) | 261 (63.7%) |
| 23 Oct | 4 068 (5) — **3 427 verified (84.2%)** | 549 (13.5%) | 449 (81.8%) | 236 (52.6%) |
| 24 Oct | 3 023 (4) | 424 (14.0%) | 375 (88.4%) | 237 (55.9%) |
| **Total** | **20 445** | **3 124 (15.28%)** | **2 892 (92.57%)** | **1 554 (49.74%)** |

Arithmetic: alerts 3 184+3 856 = 7 040; +3 210 = 10 250; +3 104 = 13 354; +4 068 = 17 422; +3 023 = **20 445** (3 407.5/day, **+5.7%** on last round's 3 223.9/day). Validated 556+663 = 1 219; +481 = 1 700; +451 = 2 151; +549 = 2 700; +424 = **3 124**; 3 124/20 445 = 0.15280. Investigated 533+656 = 1 189; +469 = 1 658; +410 = 2 068; +449 = 2 517; +375 = **2 892**; 2 892/3 124 = 0.925736 → **92.57%** (97.97% last round, **−5.4 points**; the uninvestigated residue is named as 23, 12, 41, **100 (85 in North Kivu)** and **49 (34 in North Kivu, 15 in Ituri)**). Transferred 272+293 = 565; +255 = 820; +261 = 1 081; +236 = 1 317; +237 = **1 554**; 1 554/3 124 = 0.497439 → **49.74%** (46.59% last round, **+3.2 points**). WHO's own reading for 12–18 October: **23 290 alerts, 3 327/day, +26.1% on the preceding week, verification 99.1%**, but it judges that the increase "was not matched by timely isolation and referral, which remain a critical weakness of the alert-management cascade".
- **Ituri's death-alert base narrowed sharply relative to its deaths.** Death alerts 513/6 = **85.5/day** against 94.25/day last window (−9.3%), while Ituri's confirmed deaths rose from 17.9/day to **23.0/day**: **513/138 = 3.72 death alerts per confirmed death, down from 5.27 and 5.69**. Part of the denominator move is the arrival of previously pending deaths rather than new mortality, so the ratio is noisy — but it is the sharpest narrowing of the series.
- **Community-alert notification against expectation.** North Kivu notified **191 of 650 expected community alerts (29.4%)** on 19 October, 383 (58.9%) on 20 October and 445 (68.5%) on 23 October — improving but still short. Ituri notified 312 community alerts including 139 deaths (19 Oct), 571 including 128 deaths (23 Oct) and 406 including 213 deaths (24 Oct), from only 9–13 of its 28 affected health zones.
- Refusal / insecurity / access drag at the anchor: 21–23 Ituri burial failures a day with **17.3–28.6% of reached bodies unswabbable** and resistance named at Bambu, Mangala, Fataki and Mandima; **insecurity in 17 health areas of Mambasa and Mandima (21 Oct)**; a **decontamination team narrowly escaped an assault at the PS Kitaviro (Musienene, North Kivu) on 22 October**; Tshopo's assaults, threats and burnt relay house; Haut-Uélé's swab and burial refusals; **none of the decontaminated households in North Kivu received a kit on any day**; NK ring opening 40.9–63.6%; six NK health zones have no ambulance at all.
- Counterweights: alert volume +5.7% and transfers +3.2 points; **Ituri household decontamination strong (87.2%, 75.0%, 88.0% of identified households; all health establishments on 19 and 24 October) with 29 of 38 rings opened (76.3%) on 19 October**; NK's care-outside-treatment-centre overflow fell from 34.8% to 29.7%; contact follow-up recovered 5.6 points (§4, C2).

Adopted `P(alert raised & reached | true household Ebola death)` in Ituri = **0.88** (0.89 for the previous eight rounds): cut by 0.01 because the alerts-per-confirmed-death ratio fell 5.27 → 3.72, 17.3–28.6% of reached bodies could not be swabbed on the three days it is measured, and community-engagement reporting came from only 32–46% of the province's health zones; held above a larger cut because household decontamination and ring opening were the best of the outbreak and the province transmitted alert and contact data on all six days. For non-designated facility deaths, `P(alert) = 0.95` (unchanged).

### Combining (DRC deaths) — arithmetic

Strata: ETC (`e`), non-designated facility (`f`), household (`c`), true shares summing to 1, stratum ascertainments `a_e`, `a_f`, `a_c`. The observed confirmed share of stratum *i* is `a_i x_i / S` with `S = Σ a_j x_j`, so `x_i = (observed_i / a_i)·S` and `Σ x_i = 1` gives **`S = 1 / Σ (observed_i / a_i)`**.

**Ituri — basis A (latest window: community share 0.521739, swab coverage 0.668192).** `a_e = 0.98`, `a_f = 0.95 × 0.783037 = 0.743885`, `a_c = 0.88 × 0.652531 = 0.574227`; observed shares `e = 0.478261`, `f = 0.521739 × 0.30 = 0.156522`, `c = 0.521739 × 0.70 = 0.365217`:

- `0.478261/0.98 = 0.488021`
- `0.156522/0.743885 = 0.210411`
- `0.365217/0.574227 = 0.636015`
- sum = 1.334447 → **S = 1/1.334447 = 0.749375**

Sensitivity to the contested WHO facility split (all 0.521739 treated as household): `0.488021 + 0.521739/0.574227 = 0.488021 + 0.908594 = 1.396615` → **S = 0.716020**. Midpoint (0.749375, 0.716020) = 0.732698 → **basis A gives a_Ituri = 0.733**.

**Ituri — basis B (14-day window: community share (172+144)/(266+240) = 316/506 = 0.624506, swab coverage 836/1 191 = 0.701931).** `a_f = 0.95 × 0.822575 = 0.781446`, `a_c = 0.88 × 0.685479 = 0.603222`; observed shares `e = 0.375494`, `f = 0.187352`, `c = 0.437154`:

- `0.375494/0.98 = 0.383157`
- `0.187352/0.781446 = 0.239750`
- `0.437154/0.603222 = 0.724707`
- sum = 1.347614 → **S = 0.742052**; no-split variant `0.383157 + 0.624506/0.603222 = 0.383157 + 1.035284 = 1.418441` → **S = 0.705000**. Midpoint = 0.723526 → **basis B gives a_Ituri = 0.724**.

Two-basis midpoint = (0.733 + 0.724)/2 = **0.729**, against 0.734 last round — the current-period Ituri picture is 0.5 points worse, because swab coverage fell 5.3 points while the province's community-death share fell 10.8 points (the two nearly cancel).

**Adopted `a_Ituri = 0.685`.** The estimand is the **cumulative** undercount, and the last six days contributed only 138 of Ituri's 3 355 confirmed deaths (**4.1%**); a cumulative rate is a death-weighted average of period-specific rates and cannot jump to the latest window's value. Explicit death-weighted update from the prior round's cumulative estimate (0.683 through 18 October on 3 217 deaths) with the new period at basis A (0.733 on 138 deaths):

`a_Ituri(24 Oct) = (3 217 × 0.683 + 138 × 0.733)/3 355 = (2 197.211 + 101.154)/3 355 = 2 298.365/3 355 = 0.685057` → **0.685**.

(3 217 × 0.68 = 2 187.56; 3 217 × 0.003 = 9.651; sum 2 197.211. 138 × 0.733 = 101.154. 3 355 × 0.685 = 2 298.175; 2 298.365 − 2 298.175 = 0.190; 0.190/3 355 = 0.0000566.) No further nudge. The early outbreak was demonstrably worse than any measured window (Mongbwalu, 18 May: 45 of 102 deaths never notified; burial-pillar alert reporting 40% in July), which is why the cumulative value stays ~0.044 below the current-period value.

**North Kivu.** Observed composition over the window: community 0.724138 (63/87), CTE 0.275862 (24/87). Using the measured **59.43% non-dedicated-facility share of notified deaths (63/106, 14–15 October, not refreshed)**: `f = 0.724138 × 0.5943 = 0.430355`, `c = 0.724138 × 0.4057 = 0.293783`, `e = 0.275862` (sum = 1.000000 ✔). With `a_e = 0.98`, `a_f = 0.97 × 0.95 = 0.9215`, `a_c = 0.80 × 0.95 = 0.76` (the 0.95 being the measured 94.76% swab coverage of new alerts, rounded):

- `0.275862/0.98 = 0.281492`
- `0.430355/0.9215 = 0.467015`
- `0.293783/0.76 = 0.386557`
- sum = 1.135064 → S = **0.881010**

Sensitivity on the facility share: at 50% `0.281492 + 0.362069/0.9215 + 0.362069/0.76 = 0.281492 + 0.392913 + 0.476407 = 1.150812` → S = **0.868950**; at 70% `0.281492 + 0.550078 + 0.285843 = 1.117413` → S = **0.894925**.

Adopted **a_NK = 0.87** (prior 0.89; raw model 0.8810; sensitivity 0.869–0.895). Cut by 0.02 because: swab coverage of new alerts fell from **100% to 94.76%**; **50 burials were pending for want of family agreement at the anchor** (40 last round); **626 of 2 074 alerts were left unverified on 23 October, including 972 carried over**; **85 of the 100 and 34 of the 49 suspected cases left uninvestigated nationally on 23 and 24 October were in North Kivu**; the province recorded the **country's lowest contact-follow-up rate (82.4%)** with Kayna (0/330) and Manguredjipa (0/71) at zero; ring opening ran 40.9–63.6%; no decontaminated household received a kit on any day; a decontamination team narrowly escaped an assault at Kitaviro; its community-death share stayed the worst in the country at 72.4%; and it transmitted no vaccination data on three days. Held **above** the 0.869 sensitivity because burials still reached 88.0% of new alerts, community-alert notification recovered 29.4% → 68.5%, the care-outside-treatment-centre overflow fell 34.8% → 29.7%, and the provincial CFR fell again (56.43% → 56.06%).

**Haut-Uélé: 0.62** (prior 0.64). Two families refused burial and swab at Isiro, a body was removed by a family at Libiki after a refusal of the swab, one body was unswabbable at Wamba, two burials were defeated by resistance at Boma Mangbetu and Legu, a confirmed case absconded from Isiro and died at Rungu, IPC kits are lacking with supervisors unactivated in four health zones, and only four of seven health zones reported on most days. Offset only partially by complete household decontamination at Boma Mangbetu and same-day feedback resolution.

**Tshopo: 0.50** (prior 0.55). Nine bodies unswabbed for absence of families on 20 October, four more on 21 October with no burial at all, one on 23 October; a body recovered by the family before burial; assaults, threats and a burnt community-relay house; four to five confirmed cases wandering in the community for the whole window; chlorine at 25 kg against a 1 800 kg requirement; alert indicators "not available" on the anchor day.

**Bas-Uélé: 0.45** (unchanged). Four consecutive days with no safe and dignified burial and two days with no alert data at all, against swabs performed at Buta, Ganga and Agri-Uele, the country's best contact follow-up, seven burial alerts on 23 October and an upward revision of its affected health-zone count. The two sides cancel; it carries 4 of 4 841 deaths, so the choice is immaterial.

**South Kivu: 0.78** (unchanged; closed outbreak). **Sud Ubangi: 0.46** (unchanged). **Nord-Ubangi: 0.42** (prior 0.45) — alert indicators "not available", 210 alerts left unclassified on 20 October, confirmation dependent on shipping samples out of the province.

| Province | reported deaths R | ascertainment a | implied true T = R/a |
|---|---|---|---|
| Ituri | 3 355 | 0.685 | 4 897.81 |
| North Kivu | 1 262 | 0.87 | 1 450.57 |
| Haut-Uélé | 190 | 0.62 | 306.45 |
| Tshopo | 27 | 0.50 | 54.00 |
| Bas-Uélé | 4 | 0.45 | 8.89 |
| South Kivu | 1 | 0.78 | 1.28 |
| Sud Ubangi | 1 | 0.46 | 2.17 |
| Nord-Ubangi | 1 | 0.42 | 2.38 |
| **Total** | **4 841** | — | **6 723.55** |

Arithmetic: 3 355/0.685 — 0.685 × 4 897 = 3 354.445; 3 355 − 3 354.445 = 0.555; 0.555/0.685 = 0.81 → **4 897.81**. 1 262/0.87 — 0.87 × 1 450 = 1 261.50; 0.50/0.87 = 0.57 → 1 450.57. 190/0.62 — 0.62 × 306 = 189.72; 0.28/0.62 = 0.45 → 306.45. 27/0.50 = 54.00; 4/0.45 = 8.89; 1/0.78 = 1.28; 1/0.46 = 2.17; 1/0.42 = 2.38. Sum: 4 897.81+1 450.57 = 6 348.38; +306.45 = 6 654.83; +54.00 = 6 708.83; +8.89 = 6 717.72; +1.28 = 6 719.00; +2.17 = 6 721.17; +2.38 = **6 723.55**.

National death reporting rate = 4 841/6 723.55 = **0.720007** (6 723.55 × 0.72 = 4 840.956; 0.044/6 723.55 = 0.0000065) → factor 1.39. Tempered to a median of **0.710** (the same −0.010 temper as the last two rounds) because:

1. **Ituri's swab coverage gave back last round's record** (72.15% → 66.82%, now 0.68 points *below* the twelve-window mean) and its body-level coverage fell 80.4% → 77.1%, with up to **28.6% of reached bodies unswabbable**;
2. **North Kivu stopped swabbing every new death alert** (100% → 94.76%) and ended the window with **50 burials pending for want of family consent**;
3. alert-funnel **quality** fell again on two of three measures: verification collapsed to **84.2% on 23 October** (626 unverified in North Kivu, 972 carried over) and investigation fell 97.97% → **92.57%**, with 100 and then 49 suspects left uninvestigated;
4. the **alert table covered only four of eight provinces on the anchor day**, the thinnest coverage of the series;
5. **Ituri's death alerts per confirmed death fell 5.27 → 3.72**;
6. the **WHO facility split (~30%) was not refreshed** and is ~13 weeks old; **Ituri's 493 unallocated treatment-centre deaths were not refreshed either**;
7. adverse provincial specifics — Tshopo's fourteen unswabbed bodies across three days with assaults and a burnt relay house and four to five confirmed cases wandering; Haut-Uélé's swab and burial refusals and an absconded confirmed case dying at Rungu; Bas-Uélé's four burial-free days; South Kivu's three unswabbed bodies at Kavimvira; WHO's own 19 October judgement that **escalating insecurity, population displacement and restricted humanitarian access threaten to further undermine surveillance and response operations**;
8. the cumulative-vs-current mismatch — the last six days contributed 239 of 4 841 deaths (**4.94%**) and the last fourteen 505 (**10.43%**), so ~90–95% of the cumulative count comes from earlier, worse-ascertained periods.

Offsetting considerations that keep the temper at −0.010 rather than larger: the **national community-death share fell 4.7 points to 60.0%**, the lowest multi-day reading since mid-September, and this is **corroborated by a fresh WHO report** (community proportion 67.4% → 61.1% between the weeks of 5–11 and 12–18 October, with facility deaths rising 13.2% while community deaths fell 14.0%); **Ituri's own community-death share fell 10.8 points to 52.17%**, the lowest of the outbreak; **transfers of validated suspects recovered 46.59% → 49.74%**; alert volume rose a further 5.7%; **Ituri household decontamination (75–88%) and ring opening (76.3%) were the best of the outbreak**; and North Kivu's care-outside-treatment-centre overflow fell 34.8% → 29.7%.

**Adopted DRC deaths: `reporting_rate` median 0.710** (factor 1.41), 90% **[0.530, 0.875]**.

**Interval construction.** The 90% bounds are stressed-input corners of the same estimator, then adjusted for the cumulative estimand. Both stressed inputs are taken on a **two-day basis** so that neither bound is driven by a single thin day.

- **hi90 0.875** — best case: Ituri community share at the **best two observed days combined**, (5+13)/(18+27) = 18/45 = **0.400000** (22 and 21 October) so `e = 0.60`, `f = 0.12`, `c = 0.28`; swab coverage 0.85 (above Ituri's best two days combined, (86+56)/(115+78) = 142/193 = 73.58%, and consistent with North Kivu's demonstrated attainability — 61 of 61 on 24 October) → `h = 0.85/1.024 = 0.830078`, facility = 0.996094; `a_c = 0.95 × 0.830078 = 0.788574`, `a_f = 0.97 × 0.996094 = 0.966211`, `a_e = 0.98`: `0.612245 + 0.124195 + 0.355071 = 1.091511` → a_Ituri = 0.916166. With NK 0.96, HU 0.78, Tshopo 0.66, Bas-Uélé 0.62, SK 0.90, Sud Ubangi 0.65, Nord-Ubangi 0.58: T = 3 662.01 + 1 314.58 + 243.59 + 40.91 + 6.45 + 1.11 + 1.54 + 1.72 = 5 271.91, r = 4 841/5 271.91 = **0.918264** → hi90 set at **0.875** after the same proportional haircut as the last five rounds (×0.953: 0.918264 × 0.953 = 0.875106), because the corner compounds the best value of every input while ~95% of the cumulative deaths come from earlier, demonstrably worse periods.
- **lo90 0.530** — worst case: Ituri community share at the **worst two observed days combined**, (11+15)/(17+25) = 26/42 = **0.619048** (24 and 19 October), no facility split; swab coverage at the **worst two observed days combined**, (50+53)/(87+86) = 103/173 = **0.595376** (21 and 20 October) → `h = 0.595376/1.024 = 0.581422`, `a_c = 0.75 × 0.581422 = 0.436067`, `a_e = 0.95`: `0.380952/0.95 = 0.401002`, `0.619048/0.436067 = 1.419623`, sum 1.820625 → a_Ituri = 0.549262. With NK 0.74, HU 0.43, Tshopo 0.30, Bas-Uélé 0.27, SK 0.62, Sud Ubangi 0.31, Nord-Ubangi 0.26: T = 6 108.18 + 1 705.41 + 441.86 + 90.00 + 14.81 + 1.61 + 3.23 + 3.85 = 8 368.95, r = 4 841/8 368.95 = **0.578448** → lo90 set at **0.530** after the same proportional adjustment as the last four rounds (×0.9154: 0.578448 × 0.9154 = 0.529511), *below* the raw corner because the corner is built only from the latest window's worst days whereas the estimand is cumulative and the earliest phase is documented as far worse than anything measured since.

The 90% interval is **0.345** wide against last round's 0.340 — a marginal widening, justified by the 10-case North Kivu cumulative/notification discrepancy on 21 October, the collapse of alert verification to 84.2%, the four-of-eight-province alert table on the anchor day and Ituri's missing 22 October swab line; partly offset by the arrival of a fresh WHO report, which is the reason it did not widen further.

**Intermediate quantiles** are a Gaussian shape mapped onto the two half-widths `L = 0.710 − 0.530 = 0.180` and `U = 0.875 − 0.710 = 0.165`. The fraction of the 90% half-width at each percentile is `z_p/z_0.05` with `z_0.05 = 1.6449`:

| percentile | 10th | 15th | 20th | 25th | 30th | 35th | 40th | 45th |
|---|---|---|---|---|---|---|---|---|
| `z` | 1.2816 | 1.0364 | 0.8416 | 0.6745 | 0.5244 | 0.3853 | 0.2533 | 0.1257 |
| fraction | 0.77914 | 0.63006 | 0.51164 | **0.41005** | 0.31880 | 0.23424 | 0.15399 | 0.07642 |

(The 25th-percentile fraction **0.41005** reproduces the "0.410 shape rule" used in every previous round for `lo50`/`hi50`, so the method is unchanged.)

Deaths `reporting_rate`, lower side (`median − fraction × 0.180`):
`lo80 = 0.710 − 0.77914×0.180 = 0.710 − 0.140245 = 0.570`; `lo70 = 0.710 − 0.113411 = 0.597`; `lo60 = 0.710 − 0.092095 = 0.618`; `lo50 = 0.710 − 0.073809 = 0.636`; `lo40 = 0.710 − 0.057384 = 0.653`; `lo30 = 0.710 − 0.042163 = 0.668`; `lo20 = 0.710 − 0.027718 = 0.682`; `lo10 = 0.710 − 0.013756 = 0.696`.
Upper side (`median + fraction × 0.165`): `hi10 = 0.710 + 0.012609 = 0.723`; `hi20 = 0.710 + 0.025408 = 0.735`; `hi30 = 0.710 + 0.038650 = 0.749`; `hi40 = 0.710 + 0.052602 = 0.763`; `hi50 = 0.710 + 0.067658 = 0.778`; `hi60 = 0.710 + 0.084421 = 0.794`; `hi70 = 0.710 + 0.103960 = 0.814`; `hi80 = 0.710 + 0.128558 = 0.839`.

**Implied true deaths (context only):** median **6 818** (4 841/0.710 = 6 818.3); 50% 6 222–7 612 (4 841/0.778 = 6 222.4; 4 841/0.636 = 7 611.6); 90% 5 533–9 134 (4 841/0.875 = 5 532.6; 4 841/0.530 = 9 134.0).

## 4. DRC — cases

### Signal C1 — apparent CFR vs a repo-derived expected CFR

Observed crude CFR across the window: 48.21% (19 Oct) → 48.30% (20) → 48.41% (21) → 48.46% (22) → 48.63% (23) → **48.585% at the anchor** (4 841/9 964). A **+0.41-point rise** on the previous anchor, the first clear rise in six weeks. It is driven by the composition of the window: 412 cases over six days (68.7/day, against 71.75/day) with 239 deaths (39.8/day, against 33.25/day).

WHO (19 October) continues to attribute the level to late detection rather than increased severity — a **median interval of eight days from symptom onset to death**, with almost half of deaths in the first week of illness, and the continued predominance of deaths outside designated treatment centres indicating that "many patients are still being detected only late in illness or after death".

**Allowance for deaths not yet occurred or reported.** The estimand is cases by onset and deaths by date of death, so a rising cohort of recent cases whose deaths lie in the future would *deflate* the observed CFR. This window ran the other way: confirmations fell slightly while deaths rose, i.e. deaths of earlier cases were catching up, so if anything the 48.585% is mildly *inflated* by cohort composition rather than deflated. WHO's 19 October analysis records national daily incidence rebounding (**1 466 confirmed cases 29 September–19 October against 1 328 in the preceding 21 days**, with the seven-day moving average modestly up), which argues the other way again. With an eight-day median onset-to-death interval these two effects are of similar small size; the censoring correction is therefore absorbed inside the wide expected-CFR band rather than applied as a point adjustment.

**Benchmark (labelled: in-repo derived, uncertain; not an external literature value).** No external or historical BDBV CFR band appears anywhere in this repo — WHO states only that this is the largest BDBV outbreak ever recorded — so none is used. The band is built from the best-ascertained in-repo observations, each of which is itself an *upper* bound on the true CFR (each population also misses mild cases), except Uganda's closed count which is a *lower* anchor:

| In-repo anchor | value at this anchor | movement since last round |
|---|---|---|
| **Uganda, final (closed count)** | 2/20 = **10.0%** confirmed-only; 3/21 = **14.3%** with WHO's probable | unchanged — **floor** |
| **Health-worker cohort, DRC (WHO key figures, 19 Oct)** | **48/301 = 15.95%** | **REFRESHED, 19.18% → 15.95%, −3.2 points** |
| Africa CDC health-worker cohort | 270 (266 DRC) at 29 Sep–2 Oct | not refreshed (22 days stale) |
| **Kabondo HZ (Tshopo)** | 2/11 = **18.18%** | new this round (tiny denominator) |
| **Bambu HZ (Ituri)** | 48/218 = **22.02%** | 22.22% → 22.02% ↓ |
| **Damas HZ (Ituri)** | 10/41 = **24.39%** | carried (no new line) |
| INSP 2–4 Jul, 392 recorded deaths | in-hospital case fatality **24.4%** vs community 31.9% | unchanged (stale) |
| **Aru HZ (Ituri)** | 6/23 = **26.09%** | new this round |
| **Vuhovi HZ (North Kivu)** | **29.09%** | carried |
| **Nyankunde HZ (Ituri)** | 42/135 = **31.11%** | 29.32% → 31.11% ↑ |
| **Manguredjipa HZ (North Kivu)** | **31.25%** | carried |
| **Tchomia HZ (Ituri)** | 27/85 = **31.76%** | 32.89% → 31.76% ↓ |
| **Wamba HZ (Haut-Uélé)** | 53/163 = **32.52%** | 34.23% → 32.52% ↓ |
| **Biena HZ (North Kivu)** | **33.33%** | carried |
| **Bunia HZ (Ituri)** | 661/1 941 = **34.06%** | 33.40% → 34.06% ↑ |
| **Rwampara HZ (Ituri)** | 417/1 183 = **35.25%** | 34.53% → 35.25% ↑ |
| **Nizi HZ (Ituri)** | 306/839 = **36.47%** | 36.03% → 36.47% ↑ |
| **National in-facility resolved outcomes (19–24 Oct)** | 96 intra-CTE deaths vs 120 recoveries → **44.44%** | 32.64% → 44.44% ↑↑ (14-day view 190/504 = **37.70%**) |
| **Kalunguta HZ (North Kivu)** | 36/90 = **40.00%** | 37.97% → 40.00% ↑ |
| North Kivu intra-CTE mortality | **42%** (third week of August; still not refreshed) | unchanged |
| **Mangala / Oicha / Mambasa / Kyondo / Musienene / Isiro / Lita / Mandima / Pawa / Butembo / Nia-Nia / Katwa / Beni** | 43.52% / 45.45% / 45.68% / 46.67% / 46.79% / 46.79% / 50.47% / 53.79% / 56.88% / 58.23% / 58.28% / 61.00% / 67.75% | the worst-ascertained zones; weak upper bounds only |
| Haut-Uélé in-hospital lethality | Pawa **82.4%**, Isiro **51%** (stale) | unchanged — extreme upper end |

Arithmetic for the moved/new anchors: 48/301 = 0.159468; 48/218 = 0.220183; 6/23 = 0.260870; 42/135 = 0.311111; 27/85 = 0.317647; 53/163 = 0.325153; 661/1 941 = 0.340546; 417/1 183 = 0.352494; 306/839 = 0.364720; 36/90 = 0.400000; 2/11 = 0.181818. National in-facility resolved: intra-CTE deaths 19–24 Oct = 15+18+18+18+15+12 = **96**; recoveries 2 670 (24 Oct) − 2 550 (18 Oct) = **120**; 96/(96+120) = 96/216 = **0.444444**. Two-window (11–24 Oct): (94+96)/((94+96)+(194+120)) = 190/504 = **0.376984**.

**Adopted expected-true-CFR band 0.195–0.330, central 0.252 — shifted down by 0.005–0.006 for the first time in five rounds.** The reason is specific and traceable: **the single best-ascertained large DRC cohort in the repo was refreshed and moved down by 3.2 points** — WHO's key figures for 19 October give **301 health-worker cases and 48 health-worker deaths (15.95%)** against 245/47 (19.18%) on 4 October, i.e. **56 further infections with one further death**. Health workers are identified, tested and followed, so their apparent CFR is the closest thing in this repo to a well-ascertained denominator; its steady fall (31.3% in July → 29.8% → 19.18% → 15.95%) is consistent with progressively better capture of mild and moderate illness. It now sits **below** the band's lower bound, which is why the bound moves from 0.200 to 0.195. Uganda's closed 10.0%/14.3% floor is unchanged. Against the downward move: the in-facility resolved-outcome anchor jumped to **44.44%**, the highest reading of its series, though it is the most censoring-contaminated anchor in the table (recovery resolves later than death) and oscillates violently (35.98% → 32.64% → 44.44%, 14-day 37.70%); and the zone anchors drifted mixed (Nyankunde +1.79, Kalunguta +2.03, Rwampara +0.72, Bunia +0.66, Nizi +0.44 against Wamba −1.71, Tchomia −1.13, Bambu −0.20). The net is a small downward shift of both ends and the centre, not a re-basing. The newly published high-CFR zones (Beni 67.8%, Katwa 61.0%, Nia-Nia 58.3%) are **not** used to raise the band: those are the worst-ascertained zones and bound the true CFR from above only very weakly.

Arithmetic, from `C_rep/C_true = (D_rep/D_true) × (CFR_true/CFR_obs)` with `CFR_obs = 4 841/9 964 = 0.485849`:

- central: `0.252/0.485849 = 0.518683` (check: 0.485849 × 0.5 = 0.242925; 0.485849 × 0.018683 = 0.009077; sum 0.252002 ✔); `r_C = 0.710 × 0.518683 = **0.368265**` (factor 2.72)
- `CFR_true 0.330, r_D 0.875` → `0.679221 × 0.875 = 0.594318`
- `CFR_true 0.195, r_D 0.530` → `0.401358 × 0.530 = 0.212720`

Upper bound on the bias, for context: among **resolved** confirmed cases only (24 October: 4 841 deaths, 2 670 recoveries) the apparent CFR = 4 841/7 511 = **64.45%** (64.35% last round); this is inflated by right-censoring, so the cumulative 48.585% is used as the central observed CFR and 64.5% only as evidence that the recovering tail is badly under-captured.

### Signal C2 — cases arising outside known transmission chains (net: **slightly positive**, still the largest case-side gap)

- WHO (5 Jul): only **32.4%** of confirmed cases were detected through contact follow-up; INSP (12 Jul): cumulatively only **15–20%** of cases are linked to a registered contact. No later national figure exists in the repo; carried forward qualitatively.
- Contact follow-up (`npi_summary` 2070; `context_summary` 5806), 19–24 Oct: 24 679/31 725 (19 Oct, 77.8%), 24 017/30 130 (20, 79.7%), 28 615/33 736 (21, 84.8%), 25 005/28 067 (22, 89.1%), 32 023/36 218 (23, 88.4%), 32 697/37 552 (24, 87.1%). Aggregate: seen 24 679+24 017 = 48 696; +28 615 = 77 311; +25 005 = 102 316; +32 023 = 134 339; +32 697 = **167 036**; denominators 31 725+30 130 = 61 855; +33 736 = 95 591; +28 067 = 123 658; +36 218 = 159 876; +37 552 = **197 428**; **167 036/197 428 = 84.61%** (197 428 × 0.84 = 165 839.5; 1 196.5/197 428 = 0.00606), against 79.03% last round — **+5.6 points**, but below INSP's 95% threshold on every day. Five to seven of the eight provinces transmitted contact data each day; North Kivu was lowest (82.4%) with **Kayna (0/330) and Manguredjipa (0/71) at zero** and Bunia collapsing to 38.8% on 19 October.
- **Contact elicitation, the deeper deficit.** Africa CDC's note (briefs to mid-August, **still not refreshed**) states the follow-up rate "measures follow-up of already listed contacts only"; with about **eight contacts listed per confirmed case against a target of 40–60, actual contact-tracing coverage was 17.7–26.5%** of expected contacts. Repeating that calculation on anchor data: cases in the 21 days to 24 Oct = 9 964 − 8 544 (3 Oct) = **1 420**, against **37 552 contacts to follow on 24 October (the largest day) = 26.45 contacts listed per recent case** (1 420 × 26 = 36 920; 632/1 420 = 0.445), i.e. 26.45/60 = **44.1%** to 26.45/40 = **66.1%** of target — **up from 40.8–61.2% last round**, the register having grown 8.0% while the recent-case denominator fell 1.1%. The register is still ~1.5–2.3× too small. (Caveat: the register also carries contacts of older cases, so 26.45 is an upper estimate.)
- **Ring opening and decontamination.** Ituri opened **29 of 38 expected rings (76.3%) on 19 October** with household decontamination at **87.2% (34/39), 75.0% (21/28) and 88.0% (44/50)** and all health establishments decontaminated on 19 and 24 October — the best readings of the outbreak. North Kivu opened 9/22 (40.9%), 13/21, 29/51 (56.9%) and 14/22 (63.6%) with household decontamination 53.3%, 40.0%, 33.3% and 47.1%, and **none of its decontaminated households received a kit on any day**.
- Net: still the single largest case-side gap — the register is ~2× too small and follow-up misses the threshold every day — but follow-up rose 5.6 points, the register grew 8.0%, and Ituri's ring and decontamination performance was the best of the outbreak. **Slightly positive.**

### Signal C3 — testing breadth / positivity (net: **clearly positive**, the round's largest favourable case-side move)

- **National testing volume rose and national positivity fell sharply.** From `npi_summary` 3966: 19 Oct **514 samples, 85 positives (16.5%)**; 20 Oct **462, 67 (14.5%)**; 21 Oct **580, 71 (12.3%)**; 22 Oct **545, 51 (9.4%)**; 23 Oct **450, 60 (13.3%)**; 24 Oct **512, 88 (17.2%)**. Six-day totals: **3 063 samples** at **510.5/day**, with **422 positives = 13.78%** (3 063 × 0.1378 = 422.08). Against the prior window's **446.25 samples/day at 16.05%**: **volume +14.4%, positivity −2.3 points**. (The 422 positives match the notified confirmations exactly, carrying the same 10-case North Kivu overstatement of 21 October.)
- **Ituri tested far more and found a much smaller share positive**: samples 278, 227, 272, 232, 225, 257 = **1 491** (248.5/day, **+17.1%** on 212.25/day) with **219 positives = 14.69%** (1 491 × 0.1469 = 219.0), against 18.96% — **−4.3 points**.
- **North Kivu expanded sharply with a small yield fall**: samples 199, 209, 278, 278, 179, 229 = **1 372** (228.7/day, **+26.6%**) with **177 positives = 12.90%** (1 372 × 0.129 = 177.0), against 13.91% — **−1.0 point**.
- Haut-Uélé analysed 5–24 samples a day, Tshopo 5–13, Bas-Uélé 1–13, Nord-Ubangi 4 (with 12 further samples in transit to Gbadolite on 24 October).
- **Capacity is still not the binding constraint, on a refreshed denominator.** WHO (19 Oct) reports diagnostic capacity increasing from two laboratories at outbreak onset to **22 active laboratories supported by 42 point-of-care PCR and nine RT-PCR platforms with capacity exceeding 3 036 samples per day**, with new capacity at Buta, Butembo and Durba. (This supersedes, and is lower than, the earlier in-repo statement of 26 laboratories and >4 700 samples/day; the discrepancy is flagged, and the newer figure used.) The country analysed **510.5 samples/day**, ~**16.8%** of installed capacity — a higher utilisation than the ~9.5% computed last round on the older denominator, but still leaving ~83% of capacity idle. What limits case ascertainment is who gets referred and sampled, not laboratory throughput.
- Net: the series has now gone 13.61% → 16.84% → 15.37% → 16.05% → **13.78%** on volumes of +11.6% → −10.5% → +8.7% → +10.6% → **+14.4%**. The 2.3-point fall on a 14.4% volume increase, with Ituri's own positivity down 4.3 points on +17.1% volume, is the clearest widening-net signature of the series. The series does oscillate, so this is weighted as **clearly positive but not decisive**.

### Signal C4 — cases entering the count only at death (net: **clearly negative**, reversing last round's largest favourable move)

Nationally, community deaths confirmed by post-mortem swab against new confirmations, 19–24 Oct: **144/422 = 34.12%** on the notified basis (144/412 = 34.95% on the cumulative basis), against 172/575 = 29.91% for 11–18 Oct — a **4.2-point deterioration** and the loss of last round's first-ever sub-30% reading. **Ituri 72/219 = 32.88%** (27.95% last round — a **4.9-point deterioration**). **North Kivu 63/177 = 35.59%** notified (63/167 = 37.72% cumulative; 36.32% last round — roughly flat). The daily national share of new confirmations that were community deaths ran 34.1% (19 Oct), 34.3% (20), 32.4% (21), 23.5% (22), 51.7% (23) and 29.5% (24). Roughly one in three new confirmations still arrives as a corpse, and in Ituri the one-week improvement has been given back.

### Signal C5 — care-seeking and access barriers (net: **clearly negative**)

Improvements: **Ituri's reception capacity remained comfortable** — 431, 452, 499, 499, 397 and 422 patients at bed occupancy **38–49%**, with WHO putting national bed occupancy at **66.9% (1 539 beds for 1 029 active cases)** on 19 October; **North Kivu's care outside treatment and transit centres fell from 34.8% to 29.7%** of its patients (177/509 → 147/495); a **new transit centre became operational at Bafwambaya (Nia-Nia) on 22 October**; construction continued on the Buta and Bafwasende treatment centres and the Meteo extension; points of entry carried 313 576–317 301 travellers a day at 98% screening with reporting completeness at 94–95% in most provinces; frontline-provider vaccination reached **472 of a 7 105 Beni sub-target (6.6%)** in North Kivu.

Deteriorations: **mass refusals of screening appeared at Ituri's crossings — 969 of 3 247 travellers (29.8%) refused at the Pluto point of control in Mongbwalu on 23 October and 921 of 2 354 (39.1%) at Nzebi on 24 October**, both listed by INSP among the province's challenges; only **half of Ituri's validated point-of-entry suspects were transferred on 20 and 24 October** (a refusal at Mabakese, then an alert that could not be moved for want of an ambulance); **Tshopo had four to five confirmed cases wandering in the community for the whole window**; a **confirmed case absconded from Isiro and died at Rungu**; **North Kivu's treatment and transit centres ran at 80.7–84.9% overall occupancy with suspect beds at 90.1–97.9%** (188 of 192 on the anchor day); **six North Kivu health zones have no ambulance at all** and its fleet was repeatedly underused; **Bas-Uélé isolated 92–118 suspected cases in ordinary health establishments with no nutritional support, and a patient escaped on 23 October explicitly for want of food**; blood was listed as insufficient in Ituri on every day of the window; psychosocial coverage reached only 48.6–78.6% of Ituri's recent confirmed cases in 15 of its 28 affected health zones.

**No vaccine-driven mild-breakthrough correction is applied.** Vaccination remains a **frontline-provider** programme: North Kivu 472 of a 7 105 Beni sub-target within a 36 070 provincial target; Ituri's frontline-provider vaccination was briefly put on hold pending research-committee validation and then resumed at Bunia and Mongbwalu, with the target population of traditional practitioners and frontline personnel still to be redefined so that coverage "cannot be calculated against a reliable denominator"; Haut-Uélé and Bas-Uélé unchanged. The repo makes no claim about cross-protection against Bundibugyo virus. The programme is far too small and too narrowly targeted to have created a detectable mild-breakthrough pool. Clinical-trial entries in `pharma_summary` are noted only as "continuing"; nothing about their design or conduct is taken.

### Signal C6 — count harmonisation / backfill (net: **neutral to mildly negative**)

Cumulative increments equal the day's notifications on **five of six days for deaths** (240 notified vs 239 cumulative) and **five of six for cases** (422 vs 412), the entire discrepancy sitting on **North Kivu, 21 October**, where the narrative and the provincial laboratory line both report 27 new confirmed cases while the provincial cumulative advances only 17. Bas-Uélé's affected health-zone count was revised upward 3/11 → 4/11 on 24 October without any change to its case count. There is still **no retrospective epidemiological addition, for the ninth consecutive week**; the 7–8 October cumulative cells remain blank; and Ituri's 493 unallocated treatment-centre deaths were not refreshed.

**Treatment:** backfill is *not* permanent undercount, and the anchor counts already contain what has been absorbed — so it would **reduce** the estimated permanent undercount. With zero batch reconciliation for a ninth week, essentially none of the missing mass was newly captured, and the new 10-case discrepancy is a fresh harmonisation defect, so this signal argues mildly for a wider interval rather than for moving the point estimate.

### Signals the permitted evidence does not let me assess

- Any serosurvey, household survey or capture–recapture study of unascertained infection: **none exists in this repo**, for DRC or for BDBV generally.
- The true mild/asymptomatic fraction of BDBV infection: no in-repo estimate; the whole case-side correction therefore runs through the CFR ratio and is only as good as the expected-CFR band.
- Whether the ~50% of validated suspects never transferred, and the 49–100 suspects left uninvestigated on individual days, were later confirmed, reclassified or lost: the repo does not say.
- Whether the 493 unallocated Ituri treatment-centre deaths are already inside the national cumulative (they appear to be, since province sums close exactly) or partially outside it.
- Whether the 10 North Kivu cases narrated on 21 October but absent from the cumulative are a narrative error, a duplicate removal or a pending reconciliation: the repo does not resolve it.
- The current national split of community deaths between households and non-designated health facilities: measured for **North Kivu only** (59.4%, 14–15 October) and for Ituri only once, on 12 August. WHO's national ~30% figure is thirteen weeks old and was again not refreshed.
- Post-mortem swab *sensitivity* and any laboratory, sample-handling, diagnostic, therapeutic or trial-design detail: deliberately out of scope under the safety boundary; only high-level population coverage ratios (swabs ÷ death alerts, samples analysed, positivity, alert-funnel and contact-follow-up denominators, bed counts, burial coverage, vaccination headcounts) are used.

### Combining (DRC cases)

Central: `r_C = r_D(0.710) × CFR_true(0.252) / CFR_obs(0.485849) = 0.710 × 0.518683 = **0.368265**`. Adjustments: **C3 clearly positive** (volume +14.4% with national positivity down 2.3 points and Ituri's down 4.3 points on +17.1% volume — the best-measured widening-net signature of the series); **C2 slightly positive** (follow-up 79.0% → 84.6%, register 24.5 → 26.5 contacts per recent case, Ituri rings 76.3% and decontamination 75–88%); **C4 clearly negative** (confirmations arriving only as corpses 29.9% → 34.1% nationally, Ituri 28.0% → 32.9%); **C5 clearly negative** (mass screening refusals at Ituri's crossings, half of point-of-entry suspects untransferred, North Kivu suspect beds at 97.9%, confirmed cases wandering in Tshopo, an absconded case dead at Rungu, a patient escaping Bas-Uélé isolation for want of food); **C6 neutral to mildly negative**. The two strongest moves (C3 up, C4 down) largely cancel, and C2 up is largely offset by C5 down; a **small positive tilt of +0.5%** is retained because C3 is the better-measured of the pair and C2 moved with it: `0.368265 × 1.005 = 0.370106` → **0.370**.

**Adopted DRC cases: `reporting_rate` median 0.370** (factor 2.70), 90% **[0.234, 0.555]**.

Decomposition of the move from last round's 0.386: `r_D` 0.713 → 0.710 contributes −0.42%; the CFR ratio 0.535511 → 0.518683 contributes **−3.14%** (observed CFR up 0.41 points *and* band centre down 0.006); the tilt +1.0% → +0.5% contributes −0.50%. Total ≈ −4.04%; 0.386 × 0.9596 = 0.3704 ✔.

The 90% bounds are the joint spread of `CFR_true ∈ [0.195, 0.330]` and `r_D ∈ [0.530, 0.875]`, giving raw corners **0.2127 / 0.5943**, damped inward using the same proportional damping as all thirteen previous rounds (×0.632, ×1.500 about the median) because the two inputs are **not independent** — both are driven by the same community-death and late-detection dynamics, so the raw corners double-count. Arithmetic: 0.370 × 0.632 = 0.233840 → **0.234**; 0.370 × 1.500 = 0.555 → **0.555**. Both damped values sit inside the raw corners (0.2127 < 0.234 ✔; 0.555 < 0.5943 ✔).

**Intermediate quantiles** use the identical Gaussian fractions, with `L = 0.370 − 0.234 = 0.136` and `U = 0.555 − 0.370 = 0.185`:
`lo80 = 0.370 − 0.77914×0.136 = 0.370 − 0.105963 = 0.264`; `lo70 = 0.370 − 0.085688 = 0.284`; `lo60 = 0.370 − 0.069583 = 0.300`; `lo50 = 0.370 − 0.055767 = 0.314`; `lo40 = 0.370 − 0.043357 = 0.327`; `lo30 = 0.370 − 0.031857 = 0.338`; `lo20 = 0.370 − 0.020943 = 0.349`; `lo10 = 0.370 − 0.010393 = 0.360`.
`hi10 = 0.370 + 0.07642×0.185 = 0.370 + 0.014138 = 0.384`; `hi20 = 0.370 + 0.028488 = 0.398`; `hi30 = 0.370 + 0.043334 = 0.413`; `hi40 = 0.370 + 0.058978 = 0.429`; `hi50 = 0.370 + 0.075859 = 0.446`; `hi60 = 0.370 + 0.094653 = 0.465`; `hi70 = 0.370 + 0.116561 = 0.487`; `hi80 = 0.370 + 0.144141 = 0.514`.
(Consistency check: the raw 50% corners from the CFR formula, `r_D ∈ [0.636, 0.778]` × `CFR_true ∈ [0.2286, 0.2840]` — the 25th/75th percentiles of the band under the same Gaussian shape — are 0.2992 / 0.4530, bracketing the damped 0.314 / 0.446, as intended.)

**Implied true cases (context only):** median **26 930** (9 964/0.370 = 26 929.7); 50% 22 341–31 733 (9 964/0.446 = 22 340.8; 9 964/0.314 = 31 732.5); 90% 17 953–42 581 (9 964/0.555 = 17 953.2; 9 964/0.234 = 42 581.2). Implied true CFR = 6 818.3/26 929.7 = **25.32%** (equivalently 0.485849 × 0.370/0.710 = 0.253185), sitting inside the adopted 0.195–0.330 benchmark band just above its 0.252 centre — the small excess being exactly the deliberate +0.5% tilt.

## 5. Why cases and deaths differ

| metric | median `reporting_rate` | why |
|---|---|---|
| **deaths** | **0.710** (factor 1.41) | Deaths are actively hunted. North Kivu post-mortem-swabbed **362 of 382 new death alerts (94.8%)** on all six days, Ituri swabbed **292 of 437 alerts (66.8%)** and **77.1% of the bodies its teams actually reached**, and ~40% of confirmed deaths now occur inside designated centres with a further ~18% in non-designated facilities, where capture is good; 2 892 of 3 124 validated suspects were investigated on 20 445 alerts. The residual loss is concentrated in household deaths in a handful of Ituri zones (Bambu, Mangala, Fataki, Mandima), in bodies refused for swabbing (17.3–28.6% of those reached), in Tshopo's fourteen unswabbed bodies and assaulted teams, in Haut-Uélé's burial and swab refusals, in Bas-Uélé's four burial-free days, and in the demonstrably worse earliest phase of the outbreak, which carries ~90% of the cumulative count. |
| **cases** | **0.370** (factor 2.70) | Cases require a living person to present *and* be tested. On the anchor day the system confirmed **88 cases from 512 analysed samples and 3 023 alerts (from four of eight provinces)**, with **68–85% of cases arising outside known contact chains**, ~26.5 contacts listed per recent case against a 40–60 target, national contact follow-up at **84.6%** against the 95% threshold, **34.1% of new confirmations arriving only as corpses**, only **49.7%** of validated suspects transferred, ~83% of installed laboratory capacity idle, and **29.8–39.1% of travellers refusing screening at two Ituri crossings**. The mild and moderate tail never enters the count at all — which is precisely what a 48.6% apparent CFR against a 19.5–33.0% best-ascertained benchmark implies. |

The ratio 0.710/0.370 = 1.92: in proportional terms about twice as much of the true case burden is missed as of the true death burden. The two are estimated jointly (the case rate is derived from the death rate through the CFR ratio), so they move together, but their gap is set entirely by the CFR evidence and is the largest single judgment in this file.

## 6. Main uncertainties

1. **The expected-true-CFR benchmark dominates the case estimate and is not an external value.** It is built from in-repo best-ascertainment observations (Uganda 10.0%/14.3%; **health workers 15.95%**; Bambu 22.02%; Damas 24.39%; INSP in-hospital 24.4%; Aru 26.09%; Vuhovi 29.09%; Nyankunde 31.11%; Manguredjipa 31.25%; Tchomia 31.76%; Wamba 32.52%; Biena 33.33%; Bunia 34.06%; Rwampara 35.25%; Nizi 36.47%; in-facility resolved 44.44%/37.70%; Kalunguta 40.00%; NK intra-CTE 42%; Mangala 43.52% … Beni 67.75%; Pawa 82.4%/Isiro 51%). Every DRC anchor over-estimates the true CFR and Uganda's under-estimates it for DRC care conditions, so the adopted **0.195–0.330** band brackets them rather than resolving them. **Labelled uncertain.** If the band's centre were 0.235 the case reporting rate would fall to **0.345**; at 0.270 it would rise to **0.397**.
2. **The health-worker anchor moved a lot on a short interval and may be censored.** 245 → 301 cases with 47 → 48 deaths means 56 further infections and one further death; with an eight-day median onset-to-death interval most should have resolved, but not all. If the 56 new cases eventually carry the cohort's earlier 19.2% CFR the cumulative would return to ~17.6% rather than 15.95%. The band was therefore shifted only 0.005–0.006, not re-based.
3. **The in-facility resolved-outcome anchor is now the most volatile item in the table**: 35.98% → 32.64% → **44.44%** on the window, 14-day 37.70%. Recoveries slowed to 20/day from 24.25/day while intra-CTE deaths rose to 16/day from 11.75/day. This pulls the band the opposite way to the health-worker anchor; the two are left to offset rather than being reconciled.
4. **North Kivu's 21 October discrepancy is unresolved.** The narrative and the provincial laboratory line report 27 new confirmed cases and 12 deaths while the provincial cumulative advances 17 and 11. The national cumulative is self-consistent, so the point estimate uses it, but a 10-case narrative/cumulative gap in a single province-day is the first count-harmonisation defect of this kind in several rounds and widens the interval.
5. **Alert-funnel quality fell sharply at the end of the window.** Verification collapsed to **84.2% on 23 October** with North Kivu carrying 626 unverified alerts including 972 carried over; investigation fell to 81.8% that day and 88.4% on the anchor day; and the alert table covered only **four of eight provinces** on 24 October. A net that is wider but less completely worked is not unambiguously better for ascertainment.
6. **Ituri's swab coverage gave back last round's record exactly as the prior round warned it might.** 72.15% → 66.82%, i.e. back to the twelve-window mean of 67.50%. Anchoring `a_Ituri` on a death-weighted cumulative (0.685) rather than on the current window (0.729) was again the right call; the cumulative is creeping up ~0.002 a week.
7. **North Kivu's structural inputs are now stale in both directions.** The 59.4% facility split (14–15 October) was not refreshed, and the province's swab discipline fell below 100% for the first time in five rounds. If the true facility share were 50% the provincial estimate would fall to 0.869; at 70% it would rise to 0.895.
8. **The WHO ~30% non-designated-facility split is thirteen weeks old** even though a new WHO report arrived. The sensitivity between "30% of community deaths in facilities" and "none" moves `a_Ituri` by about 0.033 on basis A, and the midpoint of the two is what is used.
9. **Security and access are degrading, and WHO says so explicitly.** Its 19 October interpretation warns that **escalating insecurity, population displacement and restricted humanitarian access threaten to further undermine surveillance and response operations**. Concretely: assaults and threats in Tshopo with a burnt community-relay house, insecurity in 17 health areas of Mambasa and Mandima, a decontamination team narrowly escaping assault at Musienene, and mass screening refusals at two Ituri crossings.
10. **The contact-register deficit remains the largest unquantified case-side gap.** The register grew 8.0% (24.5 → 26.5 contacts per recent case, 44.1–66.1% of the 40–60 target) and follow-up of those already listed rose 5.6 points to 84.6%, but Africa CDC's underlying note (≈8 contacts per case ⇒ 17.7–26.5% true coverage) has **not been refreshed since mid-August**, and my recomputation uses a register that also contains contacts of older cases.
11. **The testing signal oscillates.** National positivity has gone 13.61% → 16.84% → 15.37% → 16.05% → 13.78% on volumes of +11.6% → −10.5% → +8.7% → +10.6% → +14.4%. This round's fall is the largest and is corroborated province by province, which is why C3 carries the tilt; but a single window is not a trend, hence a +0.5% tilt rather than more.
12. **The cumulative-vs-current mismatch is intrinsic.** The last six days contributed 4.94% of cumulative deaths and 4.13% of cumulative cases; ~95% occurred earlier, and the earliest period was almost certainly the worst-ascertained (Mongbwalu, 18 May: 45 of 102 deaths, 44.1%, never notified). This asymmetry is why the death median (0.710) sits 0.010 below the model output and 0.019 below the current-period Ituri-weighted blend, and why the interval is wider on the low side.
13. **Vaccination is still too small and too narrowly targeted to matter**, and Ituri's coverage denominator is explicitly unreliable ("the target population of the traditional practitioners and of the front-line personnel remains to be redefined"). No mild-breakthrough correction is applied; revisit next round.

## 7. Change from the prior round (2026-10-20)

| metric | prior median | this round | net direction and why |
|---|---|---|---|
| **DRC deaths** | 0.713 [0.531, 0.871] | **0.710 [0.530, 0.875]** | ↓ very slightly, interval 0.005 wider. Improving: **national community-death share 64.7% → 60.0%**, corroborated by a **fresh WHO report** (67.4% → 61.1% between the weeks of 5–11 and 12–18 October, facility deaths +13.2% while community deaths −14.0%); **Ituri's own community-death share 62.94% → 52.17%**, the lowest of the outbreak; transfers of validated suspects 46.59% → **49.74%**; alert volume +5.7%; Ituri household decontamination 75–88% with 76.3% of rings opened; NK care-outside-treatment-centres 34.8% → 29.7%. Deteriorating: **Ituri swab coverage 72.15% → 66.82%** (back to the twelve-window mean) with body-level coverage 80.4% → 77.1% and **17.3–28.6% of reached bodies unswabbable**; **North Kivu swabbed 94.76% of new death alerts, not 100%**, and ended with **50 burials pending for want of family consent**; **alert verification collapsed to 84.2% on 23 October** and investigation fell 97.97% → 92.57%; the alert table covered only **four of eight provinces on the anchor day**; **Ituri alerts per confirmed death 5.27 → 3.72**; Tshopo's fourteen unswabbed bodies, assaults and burnt relay house; Haut-Uélé's burial and swab refusals and an absconded case dead at Rungu; Bas-Uélé's four burial-free days. Province parameters: `a_Ituri` 0.683 → **0.685** (death-weighted update with the new period at 0.733), `a_NK` 0.89 → **0.87**, Haut-Uélé 0.64 → **0.62**, Tshopo 0.55 → **0.50**, Nord-Ubangi 0.45 → **0.42**, Bas-Uélé 0.45, South Kivu 0.78, Sud Ubangi 0.46 (held). The eight-province model gives **0.7200** (0.7227 last round); tempered by −0.010 to **0.710**. |
| **DRC cases** | 0.386 [0.244, 0.579] | **0.370 [0.234, 0.555]** | ↓ by 0.016, the largest single-round move since early September. Three causes, all traceable: (i) the **observed CFR rose 48.178% → 48.585%**, the first clear rise in six weeks; (ii) the **expected-CFR band was shifted down to 0.195–0.330, central 0.252**, because the only refreshed best-ascertained anchor — **WHO's health-worker cohort, 48/301 = 15.95% on 19 October against 47/245 = 19.18% on 4 October** — fell 3.2 points and now sits below the old lower bound; (iii) `r_D` fell 0.713 → 0.710. C1 therefore gives 0.3683 against 0.3818. The tilt above C1 was halved from +1.0% to **+0.5%**: **C3 improved decisively** (positivity 16.05% → 13.78% on +14.4% volume, Ituri 18.96% → 14.69% on +17.1%) and **C2 improved** (follow-up 79.0% → 84.6%, register +8.0%), but **C4 reversed** (29.91% → 34.12%) and **C5 worsened** (mass screening refusals at Ituri's crossings, NK suspect beds at 97.9%, confirmed cases wandering in Tshopo). |
| **Anchor** | 18 Oct (9 552 / 4 602) | **24 Oct (9 964 / 4 841)** | +412 cases and +239 deaths over six reporting days; CFR 48.178% → **48.585%**; affected health zones **66 of 178** across eight provinces (Bas-Uélé revised 3/11 → 4/11, North Kivu 16/34 → 17/34); Ituri's share of cumulative cases 72.86% → **72.05%**, North Kivu's 21.82% → **22.59%**, and NK's share of cumulative deaths 25.55% → **26.07%**; recoveries 2 550 → 2 670; INSP n°163 and the processed CSV agree exactly; provincial sums close to the unit on both metrics; deaths reconcile on five of six days and cases on five of six, the whole gap being North Kivu, 21 October. |

**How the previous forecast compared with what has since been observed.** The prior round's estimates are not directly falsifiable — no ground truth on unascertained cases or deaths exists or will exist — but its *inputs* can be checked against the week that followed, and six of its stated expectations were tested. (i) It warned that Ituri's record 72.15% swab coverage sat 4.6 points above the eleven-window mean and that the cumulative `a_Ituri` should not be moved to the current-window value; coverage duly fell to **66.82%**, 0.68 points *below* the now-twelve-window mean, so the death-weighted anchoring was vindicated for a second consecutive round. (ii) It read **C4 as the round's decisive favourable move** (confirmations arriving only as corpses 32.95% → 29.91%) and used it to justify a +1.0% case tilt; **C4 reversed to 34.12%**, so that tilt was over-read — this round the tilt is halved and carried by C3 and C2 instead. (iii) Its leading complaint — "no new WHO or Africa CDC report arrived, so every WHO-derived quantity is 14 days stale" — was **partly resolved**: a WHO report of 19 October refreshed the weekly community-death split (61.1%), the alert-volume series (23 290 alerts, 3 327/day, verification 99.1%), the laboratory-capacity statement (22 laboratories, >3 036 samples/day) and, decisively, the **health-worker cohort**. Africa CDC remains stale at 2 October. (iv) It called the national community-death share "flat at 64.7%"; it fell 4.7 points, and WHO's independent weekly series fell 6.3 points, so the flat call was superseded by a genuine improvement — the first death-side improvement in this outbreak corroborated by two independent sources in the same round. (v) It treated **North Kivu's 100% swabbing as the strongest death-side positive** and haircut it only to 0.99; NK fell to 94.76%, so the haircut was too generous and the swab factor is now set at the measured 0.95. (vi) It flagged the health-worker cohort as the key unrefreshed anchor; it was refreshed and moved down 3.2 points, which is the proximate cause of this round's downward band shift and of most of the case-side move. The four things it under-anticipated are the **10-case North Kivu cumulative/notification discrepancy**, the **collapse of alert verification to 84.2%**, the **mass refusals of screening at Ituri's crossings (29.8% and 39.1%)**, and **Ituri's death alerts per confirmed death falling to 3.72**.

## 8. Self-check performed

- All 6 rows: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. ✔ (largest `reporting_rate` = 0.875; no row uses 1.0)
- **Cross-quantity coherence per metric, median and all eighteen bounds** (the three quantities are the same distribution under the monotone transforms `u = 1 − r` and `f = 1/r`, with the bounds swapping sides):
  - **DRC cases**, `1 − r`: 1−0.555 = 0.445 ✔; 1−0.514 = 0.486 ✔; 1−0.487 = 0.513 ✔; 1−0.465 = 0.535 ✔; 1−0.446 = 0.554 ✔; 1−0.429 = 0.571 ✔; 1−0.413 = 0.587 ✔; 1−0.398 = 0.602 ✔; 1−0.384 = 0.616 ✔; 1−0.370 = 0.630 ✔; 1−0.360 = 0.640 ✔; 1−0.349 = 0.651 ✔; 1−0.338 = 0.662 ✔; 1−0.327 = 0.673 ✔; 1−0.314 = 0.686 ✔; 1−0.300 = 0.700 ✔; 1−0.284 = 0.716 ✔; 1−0.264 = 0.736 ✔; 1−0.234 = 0.766 ✔.
  - **DRC cases**, `1/r`: 1/0.555 = 1.8018 → 1.80 ✔; 1/0.514 = 1.9455 → 1.95 ✔; 1/0.487 = 2.0534 → 2.05 ✔; 1/0.465 = 2.1505 → 2.15 ✔; 1/0.446 = 2.2422 → 2.24 ✔; 1/0.429 = 2.3310 → 2.33 ✔; 1/0.413 = 2.4213 → 2.42 ✔; 1/0.398 = 2.5126 → 2.51 ✔; 1/0.384 = 2.6042 → 2.60 ✔; 1/0.370 = 2.7027 → 2.70 ✔; 1/0.360 = 2.7778 → 2.78 ✔; 1/0.349 = 2.8653 → 2.87 ✔; 1/0.338 = 2.9586 → 2.96 ✔; 1/0.327 = 3.0581 → 3.06 ✔; 1/0.314 = 3.1847 → 3.18 ✔; 1/0.300 = 3.3333 → 3.33 ✔; 1/0.284 = 3.5211 → 3.52 ✔; 1/0.264 = 3.7879 → 3.79 ✔; 1/0.234 = 4.2735 → 4.27 ✔.
  - **DRC deaths**, `1 − r`: 1−0.875 = 0.125 ✔; 1−0.839 = 0.161 ✔; 1−0.814 = 0.186 ✔; 1−0.794 = 0.206 ✔; 1−0.778 = 0.222 ✔; 1−0.763 = 0.237 ✔; 1−0.749 = 0.251 ✔; 1−0.735 = 0.265 ✔; 1−0.723 = 0.277 ✔; 1−0.710 = 0.290 ✔; 1−0.696 = 0.304 ✔; 1−0.682 = 0.318 ✔; 1−0.668 = 0.332 ✔; 1−0.653 = 0.347 ✔; 1−0.636 = 0.364 ✔; 1−0.618 = 0.382 ✔; 1−0.597 = 0.403 ✔; 1−0.570 = 0.430 ✔; 1−0.530 = 0.470 ✔.
  - **DRC deaths**, `1/r`: 1/0.875 = 1.1429 → 1.14 ✔; 1/0.839 = 1.1919 → 1.19 ✔; 1/0.814 = 1.2285 → 1.23 ✔; 1/0.794 = 1.2594 → 1.26 ✔; 1/0.778 = 1.2853 → 1.29 ✔; 1/0.763 = 1.3106 → 1.31 ✔; 1/0.749 = 1.3351 → 1.34 ✔; 1/0.735 = 1.3605 → 1.36 ✔; 1/0.723 = 1.3831 → 1.38 ✔; 1/0.710 = 1.4085 → 1.41 ✔; 1/0.696 = 1.4368 → 1.44 ✔; 1/0.682 = 1.4663 → 1.47 ✔; 1/0.668 = 1.4970 → 1.50 ✔; 1/0.653 = 1.5314 → 1.53 ✔; 1/0.636 = 1.5723 → 1.57 ✔; 1/0.618 = 1.6181 → 1.62 ✔; 1/0.597 = 1.6750 → 1.68 ✔; 1/0.570 = 1.7544 → 1.75 ✔; 1/0.530 = 1.8868 → 1.89 ✔.
- Tail direction carried through consistently: the upper tail of `reporting_rate` is the lower tail of `underreporting_rate` and `underreporting_factor` (e.g. `reporting_rate` hi90 → `underreporting_factor` lo90). ✔
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds strictly on every row. ✔
- Case/death difference justified from the evidence (§5) and traced to the CFR-ratio construction. ✔
- **6 rows**; header exactly `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`; no `horizon` / `days_from_anchor` columns; `country` = `DRC` on every row; rates to 3 dp, factors to 2 dp. ✔
- Anchor arithmetic independently validated: provincial cases and deaths sum exactly to the national totals across **eight** provinces at the anchor (9 964 / 4 841); cumulative death increments equal the sum of the reported daily notifications on five of six days and cumulative case increments on five of six, the entire residual (10 cases, 1 death) being traceable to North Kivu's 21 October report, where the narrative and the provincial laboratory line both give 27 new confirmed cases while the provincial cumulative advances 17 — Ituri (+40) and Haut-Uélé (+4) close exactly on that day and 40+17+4 = 61 equals the national increment; Ituri's provincial death increments and their community/intra splits close exactly (138 = 72+66); the laboratory pillar's living/dead split reproduces Ituri's and North Kivu's community-death counts exactly on both days it is published at that granularity (15/15 and 11/7); and INSP SitRep n°163 matches the processed CSV at the anchor. ✔
- Every figure traceable to a file listed in §1; no external, remembered or outside numbers used; the one applied benchmark (expected true CFR 0.195–0.330, central 0.252) is labelled as repo-derived and uncertain; the WHO "≈30% of community deaths in non-designated facilities" figure is labelled as a single stated in-repo observation (20–26 July) that has again not been refreshed; the North Kivu facility share (63/106, 14–15 October) is labelled as a direct but now ten-day-old measurement; and the laboratory-capacity figure is labelled as the newer of two conflicting in-repo WHO statements. ✔
- Safety boundary respected: only population-level surveillance ratios (post-mortem swabs ÷ death alerts, samples analysed, positivity, alert-funnel and contact-follow-up denominators, bed counts, burial coverage, vaccination headcounts, traveller-screening counts) are used. No laboratory method, sample-handling, diagnostic, clinical-treatment, dosing, therapeutic-regimen or trial-design detail is retrieved, restated or reconstructed; where in-repo sources mix such material with epidemiological findings (for example the clinical-trial entries in `pharma_summary`, which are noted only as "continuing"), only the high-level population figure is taken or the passage is left out entirely. ✔
