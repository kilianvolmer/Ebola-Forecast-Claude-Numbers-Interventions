# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak, DRC

`forecast_date` = **2026-10-06** (pipeline runtime contract). Information cutoff = **2026-10-06T06:00Z**; only in-repo material published at or before that time is used. No internet; all arithmetic done by hand and shown below.

**Estimand.** Of all true BDBV cases (by symptom onset) or deaths (by date of death) in **DRC** up to `anchor_date`, whether or not they were ever tested, the fraction **ever** reported as a *confirmed* case or *confirmed* death — including reports that arrive after the anchor. This is a **present-state nowcast keyed to the anchor**. It is **not** a +1..+4-week forecast of counts, regime or spillover, and it is **not** reporting delay: counts still queued in the INSP/DHIS2 harmonisation pipeline are *not* underreporting here (that is the late-reporting task). The target is the mass that will **never** enter the confirmed count — bodies buried unswabbed, mild cases never tested, deaths never alerted.

**Scope.** DRC only (`country = DRC`), as in the previous round. Uganda, France, Germany and the readiness neighbours enter only through the spillover forecast.

**Mounted prior.** No `prior_forecasts/` mount this run; per the runtime contract the previous round in-repo — `forecasts/underreporting/2026-09-29.csv` + `reasoning/2026-09-29_underreporting.md` (anchor 26 Sep, 8 067 / 3 901; deaths 0.706 [0.540, 0.858], cases 0.375 [0.237, 0.563]) — is treated as the mounted prior. It is used as a **prior, not copied**; §7 documents every move and how its stated expectations fared.

---

## 1. Sources actually read this run (all in-repo, no internet)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recovered / suspected-in-isolation. Rows now run to **2026-10-02** (**8 442 / 4 080 / 2 213 recovered / 846 in isolation**). Rows 2026-09-11 and 2026-09-20 → 2026-10-02 read in full |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub INRB-UMIE/BDBV2026-Data series `latest_date` **2026-10-02**, `latest_value` **8 442** cases / **4 080** deaths / **2 213** recoveries / **846** in isolation, all downloaded this run; `insp_fallback` record for the n°141 report; `github_parser_conflicts` for 29, 30 Sep and 1 Oct (PDF parser returned the *daily* figures 328/53, 474/76, 4/2 where GitHub carries the cumulative 8 224/3 982, 8 300/4 018, 8 376/4 042 — **GitHub retained in every case**, so these are parse defects, not source disagreements) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 953: `status: active`, last confirmed case **2026-10-02**, SitReps n°136–n°141 day by day with the community / intra-CTE death split); province records — Ituri (1906), North Kivu (5840), Haut-Uélé (16252), Tshopo (16778); health-zone records — Mongbwalu (2619), Rwampara (3347), Bunia (4095), Nyankunde (4907), Butembo (6428), Katwa (7066), Bambu (7652), Nizi (8275), Beni (10654), Damas (10877), Komanda (11541), Lita (12049), Tchomia (13396), Nia-Nia (14253), Mandima (15401), Wamba (15689), Makiso-Kisangani (17190), Kalunguta (18640), Mabalako (19418); Africa CDC corroboration (19975) |
| `data/npi-summaries/npi_summary.json` | National alert funnel (823); contact follow-up with denominators (1835); **Ituri burial pillar day by day (2693)**; laboratory throughput and positivity by province (3501); isolation/bed occupancy (5720); IPC rings — Ituri (13243), North Kivu (8615); **North Kivu burial pillar (13846)**; NK IPC/provider briefings (14315) and scorecards (14773); Tshopo burial/morgue (18300); Haut-Uélé burial and rings (19276); points of entry (7391); logistics (6513); triage (11620); RCCE Ituri (10021) and NK (15346) |
| `data/context-summaries/context_summary.json` | Health-worker cohort (622); harmonisation / unallocated Ituri deaths (4522); contact follow-up narrative (5521); points of entry (6320, 16459); mobility constraints (8744); abscondment / transfer refusal (10012); treatment and transit capacity (1715, 13281); IPC kit gaps Ituri (2324) and NK (9414); unswabbed bodies and refusals (13865); safe-burial cross-province comparison (15118); strike and ring opening (15772); death-based ascertainment share (18142); provincial CFR commentary (18781); NK community resistance (19557); laboratory positivity (32698) |
| `data/pharma-summaries/pharma_summary.json` | Vaccination status at the turn of the month (7213): Ituri 300 ERVEBO doses with vaccination under way in Bulu HZ and a **stock-out temporarily halting Ituri vaccination on 30 September**; compassionate vaccination started at Aketi (Bas-Uélé) on 1 October and at Viadana on 2 October (13 persons) |
| `data/{context,spread,npi,pharma}-summaries/screened_reports.json` | Newest screened sources: INSP **`2026-10-01_n141_INSP_report.pdf`** (screened 2026-10-05), `2026-10-01_INSP_report.pdf` and `2026-09-30_INSP_report.pdf` (3 Oct); Africa CDC **`2026-10-02_bundibugyo_sitrep.pdf`** (screened 2026-10-06); **newest AfroWHO is still `2026-09-20_afro_who_reports.pdf`** (screened 2026-09-23, external situation report 19) — **no WHO weekly report arrived this round** |
| `forecasts/underreporting/2026-09-29.csv`, `reasoning/2026-09-29_underreporting.md` | Previous round (prior, not copied) |

### 1a. Anchor determination and reconciliation

`anchor_date` = the latest date on or before the cutoff on which the DRC series reports a cumulative confirmed case or death count = **2026-10-02**. Anchor values: **8 442 cumulative confirmed cases, 4 080 confirmed deaths** (last row of `DRC_numerical_data_daily.csv`, sourced from the GitHub INRB-UMIE series; the same figures are published in INSP SitRep n°141 for the reporting day of 2 October 2026 as recorded in `spread_summary`). As last round, the processed CSV itself carries the anchor day — no SitRep newer than the CSV is used.

**Crude national CFR at the anchor** = 4 080/8 442. 8 442 × 0.4833 = 4 080.02, so the ratio is a shade under 0.4833: 8 442 × 0.48 = 4 052.16; 4 080 − 4 052.16 = 27.84; 27.84/8 442 = 0.003298 → **0.483298 = 48.330%** (48.358% at the previous anchor, **−0.03 points**). Essentially flat for the fourth consecutive week.

**Provincial reconciliation at the anchor (seven provinces, exact).**

- cases: Ituri 6 370 + North Kivu 1 657 + Haut-Uélé 352 + Tshopo 48 + Bas-Uélé 10 + South Kivu 3 + Sud Ubangi 2. 6 370+1 657 = 8 027; +352 = 8 379; +48 = 8 427; +10 = 8 437; +3 = 8 440; +2 = **8 442** = national ✔
- deaths: Ituri 2 933 + North Kivu 979 + Haut-Uélé 146 + Tshopo 16 + Bas-Uélé 4 + South Kivu 1 + Sud Ubangi 1. 2 933+979 = 3 912; +146 = 4 058; +16 = 4 074; +4 = 4 078; +1 = 4 079; +1 = **4 080** = national ✔

(Ituri 6 370 / 2 933, North Kivu 1 657 / 979, Haut-Uélé 352 / 146 and Tshopo 48 / 16 are published directly in the 2 October province records. Bas-Uélé 10 / 4, South Kivu 3 / 1 and Sud Ubangi 2 / 1 are unchanged — none of the three appears among the case-reporting provinces on any day of the window — and the seven-province sums close to the unit on **both** metrics, which validates those residuals.)

Provincial crude CFRs: Ituri 2 933/6 370 = **46.04%** (INSP publishes 46.0%), North Kivu 979/1 657 = **59.08%** (INSP 59.1%, "above the national average"), Haut-Uélé 146/352 = **41.48%**, Tshopo 16/48 = 33.33%, Bas-Uélé 4/10 = 40.0%. Ituri's share of cumulative cases 6 370/8 442 = **75.46%** (76.30% at the previous anchor); North Kivu's 1 657/8 442 = **19.63%** (18.88%); North Kivu's share of cumulative **deaths** 979/4 080 = **23.99%** (23.22%).

**Source agreement.** INSP SitRep n°141 (2 October) and the processed CSV agree exactly (8 442 / 4 080). Africa CDC's situation report No. 132 for the same reporting day independently confirms Alimbongo (North Kivu) as the single newly affected health zone and the national count of **64 affected health zones**, matching INSP. **No new WHO external situation report** arrived (report 19, data as of 20 September, remains the newest), so every WHO-derived quantity used below is now **12 days stale at the anchor** — this is an explicit uncertainty driver in §3 and §6.

### 1b. Internal validation of the anchor window (27 Sep – 2 Oct) and data-quality defects

Daily national notifications from SitReps n°136–n°141 (`spread_summary` 953):

| Reporting day | new confirmed cases | community deaths (post-mortem swab) | intra-CTE deaths | deaths of the day |
|---|---|---|---|---|
| 27 Sep | 49 (Ituri 27, NK 18, HU 4) | 18 | 5 | 23 |
| 28 Sep | 55 (Ituri 36, NK 12, HU 5, Tshopo 2) | 17 | 13 | 30 |
| 29 Sep | 53 (Ituri 32, NK 17, HU 4) | 22 | 6 | 28 |
| 30 Sep | 76 (Ituri 43, NK 31, HU 2) | 28 | 8 | 36 |
| 1 Oct | 76 (Ituri 49, NK 23, HU 3, Tshopo 1) | 19 | 5 | 24 |
| 2 Oct | 66 (NK 33, Ituri 28, HU 3, Tshopo 2) | 22 | 16 | 38 |
| **Total** | **375** | **126** | **53** | **179** |

Arithmetic: cases 49+55 = 104; +53 = 157; +76 = 233; +76 = 309; +66 = **375**, and 8 442 − 8 067 = **375** ✔. Community 18+17 = 35; +22 = 57; +28 = 85; +19 = 104; +22 = **126**; intra-CTE 5+13 = 18; +6 = 24; +8 = 32; +5 = 37; +16 = **53**; 126+53 = **179**, and 4 080 − 3 901 = **179** ✔. Cumulative increments equal the reported daily notifications **to the unit on all six days — no retrospective additions at all, for the sixth consecutive week**.

Provincial case sums close: Ituri 27+36+32+43+49+28 = **215** = 6 370 − 6 155 ✔; NK 18+12+17+31+23+33 = **134** = 1 657 − 1 523 ✔; HU 4+5+4+2+3+3 = **21** = 352 − 331 ✔; Tshopo 2+1+2 = **5** = 48 − 43 ✔. 215+134 = 349; +21 = 370; +5 = **375** ✔

Provincial death sums close: Ituri 14+20+17+17+16+15 = **99** = 2 933 − 2 834 ✔ (splits: community 10, 9, 13, 11, 12, 5 = **60**; intra-CTE 4, 11, 4, 6, 4, 10 = **39**; 60+39 = 99 ✔). NK 8+8+9+19+8+21 = **73** = 979 − 906 ✔ (community 7, 7, 8, 17, 7, 16 = **62**; intra-CTE 1, 1, 1, 2, 1, 5 = **11**; 62+11 = 73 ✔). National residual 179 − 99 − 73 = **7** = Haut-Uélé's 146 − 139 ✔, and the community/intra residuals 126 − 60 − 62 = 4 and 53 − 39 − 11 = 3 sum to the same 7 ✔.

**Independent laboratory cross-check, all six days.** The day's province positives equal the day's national new confirmations on every day: 27 Sep 27+18+4 = **49** ✔; 28 Sep 36+12+5+2 = **55** ✔; 29 Sep 32+17+4 = **53** ✔; 30 Sep 43+31+2 = **76** ✔; 1 Oct 49+23+3+1 = **76** ✔; 2 Oct 28+33+3+2 = **66** ✔. Province case increments over the window equal the province lab positives exactly (Ituri 215, NK 134).

**Defects, none used in arithmetic.** (i) **Recoveries are usable again** — the mis-parsed 23–25 September column is behind us and the series runs 2 070 (26 Sep) → 2 088 → 2 105 → 2 121 → 2 162 → 2 182 → **2 213** (2 Oct) without a gap; this restores the in-facility resolved-outcome CFR anchor used in §4. (ii) The **North Kivu burial pillar published no alert/swab totals for 27 September (burials only), 28 September (burials and alerts but no swab count) or 1 October**, so its swab ratio rests on three days. (iii) INSP again labels the national alert table "the six reporting provinces" on 27, 28 and 30 September (one of the seven provinces absent). (iv) The **30 September alert line is an outlier**: 1 556 of 2 688 alerts verified (57.9%) against 96.9–100% on the other five days; it is kept in the totals but flagged. (v) North Kivu's IPC reporting promptness/completeness fell to **56.3% (nine of 16 health zones)** on 30 September. (vi) The **408 Ituri treatment-centre deaths "to be allocated" by health zone (8 September)** remain the last such figure in the repo — now **24 days stale**.

## 2. Frame

- **Country: DRC only.** `spread_summary`'s DRC record is `status: active` with last confirmed case **2026-10-02**. Geographic extent widened on the anchor day: **Alimbongo (North Kivu)** became the 64th affected health zone, so the national count is **64 of 167 health zones (38.3%)** across seven provinces (previously 63 of 167 for the whole of the previous window).
- **Anchor:** `anchor_date` = **2026-10-02**; anchors **8 442** confirmed cases and **4 080** confirmed deaths.
- No `+1..+4` horizons and no `horizon` / `days_from_anchor` columns: the estimate is for the present state at the anchor.

---

## 3. DRC — deaths

Mechanism: a death enters the confirmed count only if (a) it occurs in a designated treatment/transit centre in an already-confirmed patient, or (b) it is alerted, reached by a burial team, **post-mortem swabbed**, and the swab is positive and reported.

### Signal D1 — where confirmed deaths occur (the pool at risk of being missed) — **clearly worse**

National, 27 Sep – 2 Oct (table in §1b): community **126**, intra-CTE **53**, total **179** → community share **126/179 = 70.39%** (179 × 0.70 = 125.3; 0.7/179 = 0.0039).

Series to date: 69.0% (3–5 Aug) → 58.2% (12–15 Aug) → 58.4% (16–22 Aug) → 60.7% (23–30 Aug) → 76.0% (31 Aug–5 Sep) → 68.3% (7–12 Sep) → 61.2% (13–19 Sep) → 62.9% (20–26 Sep) → **70.4%**. A **+7.5-point deterioration**, the largest single-window move since early September, and the second-highest value recorded.

**Province decomposition shows the deterioration is entirely North Kivu's.**

- **Ituri**: splits published on all six days. Community **60**, intra-CTE **39**, total 99 → community share **60/99 = 60.61%**, against 60.71% last window — **flat**.
- **North Kivu**: splits published on all six days. Community **62**, intra-CTE **11**, total 73 → community share **62/73 = 84.93%** (73 × 0.849 = 61.98), against 68.97% last window — **+16 points**, and on a full six-day basis rather than the four days available last round. NK's deaths are now 73/179 = 40.8% of all confirmed deaths of the window while its cases are 134/375 = 35.7%.
- **Haut-Uélé**: +7 deaths, of which 4 community and 3 intra-CTE (the 2 October split is 1 community, 1 intra-CTE at Pawa).

**The WHO facility split is retained but is now two and a half months old** (labelled: single stated figure, week to 20–26 July, `context_summary`, **not refreshed and no WHO report arrived this round**): "operationally, community deaths include all deaths occurring outside designated treatment facilities even though **approximately 30% of them occur in non-designated health facilities rather than in the community**". A body in a health facility or morgue is far more likely to be alerted and swabbed than a body in a household. Corroboration at the anchor: North Kivu on 2 October had **364 hospitalised patients of whom 261 in standards-compliant structures**, i.e. **103/364 = 28.3% managed outside standard structures** — still a real stratum but the narrowest yet (32.0% last round, 42.0% the round before, 49% before that).

### Signal D2 — post-mortem swab coverage of death alerts — **Ituri down, North Kivu still near-complete**

**Ituri burial pillar** (`npi_summary` 2693; published on **all six days**, an improvement on last round's five of seven):

| Date | death alerts | safe burials | swabs | swabs/alerts | failures noted |
|---|---|---|---|---|---|
| 27 Sep | 87 | 60 | 59 | 67.82% | 19 bodies not swabbed |
| 28 Sep | 82 (8 carried) | 58 (70.7%) | 58 | 70.73% | 19 bodies not swabbed |
| 29 Sep | 82 (5 carried) | 60 (73.2%) | 55 | 67.07% | 15 bodies not swabbed |
| 30 Sep | 76 (5 carried) | 54 (71.1%) | 55 | 72.37% | unswabbed bodies, lack of inputs/teams at Mandima, family refusals |
| 1 Oct | 92 (4 carried) | 57 (62.0%) | 63 | 68.48% | **27 bodies not swabbed** — the largest single-day count in the repo |
| 2 Oct | 69 (8 carried) | 49 (71.0%) | 38 | **55.07%** | 10 bodies not swabbed |

Window arithmetic: alerts 87+82 = 169; +82 = 251; +76 = 327; +92 = 419; +69 = **488**. Swabs 59+58 = 117; +55 = 172; +55 = 227; +63 = 290; +38 = **328**. **328/488 = 67.21%** (488 × 0.672 = 327.94), against 309/443 = 69.75% for 20–26 Sep — **−2.5 points**. Burials 60+58+60+54+57+49 = **338**; 338/488 = **69.26%** of alerts received a safe and dignified burial, against 72.69% — **−3.4 points**, a second consecutive fall. The swab ratio is the measure that bears directly on death ascertainment and is the one used in the model.

Historical Ituri swab series: 68.2% → 65.9% → 63.1% → 71.4% → 58.6% → 66.9% → 70.4% → 69.75% → **67.21%**. Nine-window mean: previous eight-window sum 534.25 + 67.21 = 601.46; /9 = **66.83%** — the latest observation sits almost exactly on the long-run mean. Two-window (12-day) view: **(309+328)/(443+488) = 637/931 = 68.42%**.

Directly measured stratum gradient (**12 August, still the only day INSP splits burial completion by setting**): households 43 of 59 = 72.9%, non-designated health facilities 7 of 8 = 87.5%, treatment centres 20 of 21 = 95.2% (facility/household ratio = 87.5/72.9 = **1.200**); on 14 August the 69 swabs were 64 in households and 5 in health-care establishments, so ~88% of non-ETC alerts are household deaths. Solving overall coverage `q` into strata with that mix and gradient: `0.88·h + 0.12·(1.20h) = q → h = q/1.024`.

- at q = 0.6721: **h = 0.656348** (1.024 × 0.656348 = 0.672100 ✔), facility = 1.20 × 0.656348 = **0.787618**
- at q = 0.684211 (12-day): **h = 0.668175**, facility = **0.801810**

**North Kivu remains at near-complete post-mortem swabbing** (`npi_summary` 13846): 27 Sep 39 burials (no alert/swab totals); 28 Sep 38 burials of 56 alerts (no swab count); 29 Sep 61 burials, **45 swabs of 47 alerts**; 30 Sep 33 burials, **43 swabs of 45 alerts (95.6%)**; 1 Oct not published; 2 Oct **51 alerts, all 51 burials (100%) and 51 swabs**. On the three days with both numerator and denominator: swabs 45+43+51 = **139**, alerts 47+45+51 = **143**, **139/143 = 97.20%**, against 300/305 = 98.36% last round — a shade lower but still far above Ituri. NK death alerts remain structurally easier to swab because they are dominated by facility deaths (**37 of 49 alerts on 12 Aug, 75.5%, in health-care establishments; 37 : 8 of non-ETC alerts = 82.2%** — still the only measured split, and now increasingly strained by the community-death surge, which is why §3's combination runs a sensitivity on it).

**Haut-Uélé**, newly strong: of six burial alerts on 1 October five were buried (83.3%) and **five swabbed at Isiro and Wamba**; on 2 October **six of seven alerts (85.7%) buried and six bodies swabbed**, both rings opened on 1 October (100%), all nine concerned households decontaminated, and the Boma Mangbetu, Pawa and Wamba general referral hospitals received UNICEF IPC kits. **Tshopo**: only **four of six bodies admitted to the morgues were swabbed on 1 October**, with no safe burial carried out. **Bas-Uélé**: of three death alerts on 2 October (two Ganga, one Buta) **one swab at Ganga and no safe and dignified burial at all**.

**Coverage caveat that keeps the interval wide:** no burial-pillar health-zone reporting-completeness figure newer than **13 of Ituri's 32 health zones (40.6%) on 3 August** appears in the repo; North Kivu's burial pillar missed three of six days and its IPC reporting completeness fell to **56.3% (nine of 16 health zones)** on 30 September; INSP's alert table again covers only six of seven provinces on three days. The swab ratios are internally consistent but may come from the better-reporting minority.

### Signal D3 — deaths that never generate an alert — **mixed, net slightly worse**

- Burial-pillar **alert reporting rate of 40% (11 of 25)** in Ituri, 15 July — still the only such measurement in the repo.
- Mongbwalu retrospective (18 May): 256 patient records for 1 Apr – 14 May found 57 hospital deaths, while a meeting with five health-area nurses **surfaced a further 45 community deaths never notified** → 45/102 = **44.1% invisible at outbreak start**. This remains the anchor for how bad the earliest, most heavily weighted period was.
- **The national alert funnel: volume up, verification down on one bad day, investigation at a record high** (`npi_summary` 823):

| Day | alerts | verified | validated suspected | investigated | transferred |
|---|---|---|---|---|---|
| 27 Sep | 1 812 | 1 779 (98.2%) | 283 | 283 (100%) | 115 |
| 28 Sep | 2 621 | 2 539 (96.9%) | 420 | 416 (99.0%) | 241 |
| 29 Sep | 1 971 | 1 971 (100%) | 334 | 334 (100%) | 218 |
| 30 Sep | 2 688 | **1 556 (57.9%)** | 425 | 407 (95.8%) | 213 |
| 1 Oct | 2 402 | 2 393 (99.6%) | 514 | 514 (100%) | 255 |
| 2 Oct | 2 493 | 2 492 (99.9%) | 405 | 405 (100%) | 207 |
| **Total** | **13 987** | **12 730 (91.01%)** | **2 381** | **2 359 (99.08%)** | **1 249** |

Arithmetic: alerts 1 812+2 621 = 4 433; +1 971 = 6 404; +2 688 = 9 092; +2 402 = 11 494; +2 493 = **13 987** (2 331.2/day, **+10.4%** on last round's 2 111.7). Verified 1 779+2 539 = 4 318; +1 971 = 6 289; +1 556 = 7 845; +2 393 = 10 238; +2 492 = **12 730**; 12 730/13 987 = **0.91013**, against 96.50% — the whole fall is the 30 September outlier (excluding it, 11 174/11 299 = **98.89%**). Validated 283+420 = 703; +334 = 1 037; +425 = 1 462; +514 = 1 976; +405 = **2 381**; investigated 283+416 = 699; +334 = 1 033; +407 = 1 440; +514 = 1 954; +405 = **2 359**; 2 359/2 381 = **99.08%** (96.95% last round — a record). Transferred 115+241 = 356; +218 = 574; +213 = 787; +255 = 1 042; +207 = **1 249**; 1 249/2 381 = **52.46%** of validated suspects (49.53% last round).
- **Ituri's death-alert base thinned with its deaths.** Death alerts 488/6 = **81.3/day** against 88.6/day last window (**−8.2%**), while Ituri's confirmed deaths fell from 18.7/day (131/7) to **16.5/day (99/6), −11.8%**: **4.93 death alerts per confirmed death, up from 4.74** — the net is still widening relative to the death burden.
- **WHO's two adverse national measures are unrefreshed and therefore carried at their 20 September values**: alert-investigation performance 98–100% in North Kivu, Tshopo and Haut-Uélé against only **67% in Ituri**; and only **35.0% of investigated suspected cases isolated and transferred within 24 hours, down from 50.4%**. Both are now 12 days stale; INSP's untimed transfer ratio (52.5%) is the only fresh proxy and it improved.
- Refusal / insecurity / access drag at the anchor: **27 bodies unswabbed in Ituri on 1 October** and 19, 19, 15 and 10 on 27, 28, 29 Sep and 2 Oct, attributed to want of inputs and of teams at Mandima and to family refusals; **persisting resistance at Mangala and Fataki (30 Sep) and at Nizi (1 Oct)**; **IPC activities suspended at Nizi for insecurity (29 Sep)**; a **strike of the IPC teams at Bunia on 2 October**, which INSP names together with a want of teams at Komanda, Mangala and Mandima as the cause of only 53.8% ring opening; an insufficiency of transport for the IPC and burial teams of Kilo, Nia-Nia, Mandima, Damas and Fataki (2 Oct); **no IPC/hygiene kit at all supplied to any household, health establishment or school in Ituri on 30 Sep, 1 Oct or 2 Oct**; in North Kivu only **10 of 24 (41.7%) and 7 of 30 (23.3%) case households decontaminated** on 1 and 2 October with **no kit provided**, INSP attributing this to community resistance plus lack of teams and mobility, and a **refusal of decontamination at Katwa (2 Oct)**; a **validated live suspect refusing transfer at the Mankoko 2 point of control (Mambasa) on 2 October** (6 of 7 Ituri point-of-entry alerts transferred, 85.7%); and **two confirmed cases reported to have left the Mangobo Ebola treatment centre (Tshopo) without authorisation** (Africa CDC, 29 Sep).
- Counterweights: **North Kivu ring opening 73.97%** over all six days (30/36, 20/27, 12/19, 15/21, 16/18, 15/25 — opened 30+20 = 50; +12 = 62; +15 = 77; +16 = 93; +15 = **108**; expected 36+27 = 63; +19 = 82; +21 = 103; +18 = 121; +25 = **146**; 108/146 = 0.73973), against 76.28% last round but now on six published days; NK standards-compliant capacity grew again (261 patients at **63.0% occupancy ⇒ ≈ 414 compliant beds**, from 354); 185–334 health-care establishments followed up per day in NK with 393–628 providers briefed on IPC; intercepted bodies at the points of entry **were** swabbed in the window (a leak that was open in the previous two rounds).

Adopted `P(alert raised & reached | true household Ebola death)` in Ituri = **0.89** (held for a sixth round): the improved alert-per-death ratio, the record investigation rate and the full six-day burial reporting are offset by the unswabbed-body counts, the Mandima input/team failures, the Bunia strike, the Nizi insecurity suspension and WHO's unrefreshed 67% Ituri alert-investigation figure. For non-designated facility deaths, `P(alert) = 0.95` (unchanged).

### Combining (DRC deaths) — arithmetic

Strata: ETC (`e`), non-designated facility (`f`), household (`c`), true shares summing to 1, stratum ascertainments `a_e`, `a_f`, `a_c`. The observed confirmed share of stratum *i* is `a_i x_i / S` with `S = Σ a_j x_j` the overall ascertainment, so `x_i = (observed_i / a_i)·S` and `Σ x_i = 1` gives **`S = 1 / Σ (observed_i / a_i)`**.

**Ituri — basis A (latest window: community share 0.6061, swab coverage 0.6721).** `a_e = 0.98`, `a_f = 0.95 × 0.787618 = 0.748237`, `a_c = 0.89 × 0.656348 = 0.584150`; observed shares `e = 0.3939`, `f = 0.6061 × 0.30 = 0.18183`, `c = 0.6061 × 0.70 = 0.42427`:

- `0.3939/0.98 = 0.401939`
- `0.18183/0.748237 = 0.243011`
- `0.42427/0.584150 = 0.726304`
- sum = 1.371254 → **S = 1/1.371254 = 0.729260**

Sensitivity to the contested WHO facility split (all 0.6061 treated as household): `0.401939 + 0.6061/0.584150 = 0.401939 + 1.037580 = 1.439519` → **S = 0.694680**. Midpoint (0.729260, 0.694680) = 0.711970 → **basis A gives a_Ituri = 0.712**.

**Ituri — basis B (12-day window: community share (68+60)/(112+99) = 128/211 = 0.60664, swab coverage 637/931 = 0.684211).** `a_f = 0.95 × 0.801810 = 0.761720`, `a_c = 0.89 × 0.668175 = 0.594676`; observed shares `e = 0.39336`, `f = 0.181992`, `c = 0.424648`:

- `0.39336/0.98 = 0.401388`
- `0.181992/0.761720 = 0.238923`
- `0.424648/0.594676 = 0.714078`
- sum = 1.354389 → **S = 0.738341**; no-split variant `0.401388 + 0.60664/0.594676 = 0.401388 + 1.020118 = 1.421506` → **S = 0.703480**. Midpoint = 0.720911 → **basis B gives a_Ituri = 0.721**.

Two-basis midpoint = (0.712 + 0.721)/2 = **0.7165**, against 0.7325 last round — the current-period Ituri picture deteriorated by ~1.6 points, driven by the swab-coverage fall.

**Adopted `a_Ituri = 0.679`, far below the current-period 0.7165.** Rationale: the estimand is the **cumulative** undercount, and the last six days contributed only 99 of Ituri's 2 933 confirmed deaths (**3.4%**) while the last twelve contributed 230 (**7.8%**); a cumulative rate is a death-weighted average of period-specific rates and cannot jump to the latest window's value. Explicit death-weighted update from the prior round's cumulative estimate (0.678 through 26 September on 2 834 deaths) with the new period at basis A (0.712 on 99 deaths):

`a_Ituri(2 Oct) = (2 834 × 0.678 + 99 × 0.712)/2 933 = (1 921.452 + 70.488)/2 933 = 1 991.940/2 933 = 0.679148` → **0.679**.

(2 834 × 0.678 = 1 983.8 − 62.348 = 1 921.452; 2 933 × 0.679 = 1 991.507, remainder 0.433/2 933 = 0.000148.) No upward or downward nudge is applied beyond the weighting: the swab coverage sits essentially on its nine-window mean (67.21% vs 66.83%), so the window is neither unusually good nor unusually bad for Ituri. The early outbreak was demonstrably worse than any measured window (Mongbwalu, 18 May: 45 of 102 deaths, 44.1%, never notified; burial-pillar alert reporting 40% in July), which is why the cumulative value stays ~0.038 below the current-period value.

**North Kivu.** Observed composition over all six days: community 0.8493, CTE 0.1507. Using the measured 82.2% facility share of non-CTE alerts (12 Aug), `f = 0.8493 × 0.822 = 0.698125`, `c = 0.8493 × 0.178 = 0.151175`, `e = 0.1507` (sum = 1.000000 ✔). With `a_e = 0.98`, `a_f = 0.97 × 0.9720 = 0.942840`, `a_c = 0.80 × 0.9720 = 0.777600` (the 0.9720 being the measured 97.20% swab coverage):

- `0.1507/0.98 = 0.153776`
- `0.698125/0.942840 = 0.740505`
- `0.151175/0.777600 = 0.194412`
- sum = 1.088693 → S = **0.918532**

Sensitivity on the contested 82.2% facility share, which was measured on 12 August and is strained by a community-death share that has since jumped 16 points: at a 65% facility share `0.153776 + 0.552045/0.942840 + 0.297255/0.777600 = 0.153776 + 0.585503 + 0.382273 = 1.121552` → S = **0.891622**; at 50% `0.153776 + 0.450444 + 0.546104 = 1.150324` → S = **0.869322**.

Discounted to **a_NK = 0.88** (prior 0.90, raw model 0.9185 and 0.87–0.89 under the sensitivity) for: the **community-death share jumping 68.97% → 84.93%**; community deaths now **46.27% of NK's new confirmations** (62/134) against 27.03% last round; laboratory positivity rising **9.81% → 15.56%** on 18.5% fewer samples per day; ring opening 76.28% → 73.97%; household decontamination 23.3–41.7% with no kits and explicit community resistance; a burial failure from community resistance at Kalunguta and a refusal of decontamination at Katwa; contact follow-up 78.5–79.1%; IPC reporting completeness 56.3%; and a newly affected health zone (Alimbongo). Counterweights that keep it high: **97.20% swab coverage, 100% on the anchor day**; compliant beds ≈ 414 with only **28.3%** of patients outside standard structures; 185–334 health-care establishments followed up daily.

**Haut-Uélé: 0.65** (prior 0.63). Improving on every death-ascertainment measure in the window: **five of six burial alerts buried and five bodies swabbed (1 Oct), six of seven buried and six swabbed (2 Oct)**; both expected rings opened on 1 October (100%) and three of four on 2 October; all nine concerned households decontaminated (1 Oct) and 25 of 29 (86.2%, 2 Oct); UNICEF IPC kits to the Boma Mangbetu, Pawa and Wamba referral hospitals; contact follow-up 84.9% and 87.0%. Still weak: Pawa and Wamba have no standards-compliant treatment centre; cases 331 → 352 and deaths 139 → 146.

**Tshopo: 0.58** (unchanged). Improving: all 18 health-care establishments followed up and 186 providers briefed (2 Oct), point-of-entry reporting completeness 100% (18 of 18), contact follow-up 86.0–87.3%. Against: **only four of six bodies admitted to the morgues swabbed on 1 October with no safe burial**; the Zawadi health centre triage found not effective (1 Oct); **two confirmed cases reported to have left the Mangobo treatment centre without authorisation** (29 Sep). Net flat.

**Bas-Uélé: 0.48** (prior 0.49). Against: on 2 October **one of three death alerts led to a swab and no safe and dignified burial was carried out**; still no standards-compliant treatment centre and no ambulance; chlorine limited to 25 kg and diesel out of stock. For: contact follow-up 87.0–94.6%, the strongest in the country; compassionate vaccination started at Aketi (1 Oct) and Viadana (2 Oct).

**South Kivu: 0.78** (unchanged). Record `status: ended`, no case since 29 May. **Sud Ubangi: 0.46** (unchanged). Two cases, one death; contact follow-up 87.2% on a register that has shrunk to 39 contacts.

| Province | reported deaths R | ascertainment a | implied true T = R/a |
|---|---|---|---|
| Ituri | 2 933 | 0.679 | 4 319.59 |
| North Kivu | 979 | 0.88 | 1 112.50 |
| Haut-Uélé | 146 | 0.65 | 224.62 |
| Tshopo | 16 | 0.58 | 27.59 |
| Bas-Uélé | 4 | 0.48 | 8.33 |
| South Kivu | 1 | 0.78 | 1.28 |
| Sud Ubangi | 1 | 0.46 | 2.17 |
| **Total** | **4 080** | — | **5 696.08** |

Arithmetic: 2 933/0.679 = 4 319.59 (0.679 × 4 319 = 2 932.60; 0.40/0.679 = 0.59); 979/0.88 = 1 112.50 (0.88 × 1 112.5 = 979.0); 146/0.65 = 224.615; 16/0.58 = 27.586; 4/0.48 = 8.333; 1/0.78 = 1.282; 1/0.46 = 2.174. 4 319.59+1 112.50 = 5 432.09; +224.615 = 5 656.705; +27.586 = 5 684.291; +8.333 = 5 692.624; +1.282 = 5 693.906; +2.174 = **5 696.080**.

National death reporting rate = 4 080/5 696.08 = **0.716283** (5 696.08 × 0.716 = 4 078.39; 1.61/5 696.08 = 0.000283) → factor 1.40. Tempered to a median of **0.705** because:

1. the **national community-death share rose 7.5 points to 70.4%**, its second-highest value, and the province model absorbs this only through North Kivu's stratum weights — it is also a direct signal that detection is moving later in the course of illness;
2. `a_Ituri` rests on assumed stratum ascertainments and on WHO's single-stated 30% facility figure, now **ten weeks old**;
3. **no WHO report arrived this round**, so WHO's 67% Ituri alert-investigation rate, its 35.0% 24-hour isolation rate and its 86.5% national safe-burial coverage are all **12 days stale at the anchor** — the three measures that most constrain the upper tail are frozen;
4. **408 confirmed deaths that occurred in Ituri treatment centres were still "to be allocated" by health zone on 8 September**, the last figure in the repo — 408/2 933 = **13.9%** of the province's confirmed deaths cannot be attributed to a zone, and the figure is now **24 days stale**;
5. new adverse specifics: Ituri swab coverage **69.75% → 67.21%** and burial coverage **72.69% → 69.26%**, **27 unswabbed bodies on 1 October**, the **Bunia IPC strike**, **IPC suspended at Nizi for insecurity**, zero IPC kits to Ituri households for three straight days, and Tshopo's **four of six** morgue bodies and Bas-Uélé's **one of three** alerts swabbed;
6. the cumulative-vs-current mismatch — the last six days contributed 179 of 4 080 deaths (**4.4%**) and the last twelve 381 (**9.3%**), so ~91–96% of the cumulative count comes from earlier, worse-ascertained periods.

Offsetting considerations that stop the tempering going deeper: **investigation of validated suspects at a record 99.08%** and alert volume up 10.4%; **transfers 49.53% → 52.46%**; **North Kivu post-mortem swabbing at 97.20% and 100% on the anchor day**; the Ituri burial pillar reporting on **all six days** for the first time in a month; Haut-Uélé's clear improvement; intercepted bodies swabbed at the points of entry; and the continuing **geographic redistribution toward the better-ascertained province** — North Kivu's share of cumulative confirmed deaths rose 23.22% → **23.99%** — although that support is weaker than last round because `a_NK` itself was cut from 0.90 to 0.88.

**Adopted DRC deaths: `reporting_rate` median 0.705** (factor 1.42), 90% **[0.512, 0.857]**.

**Interval construction.** The 90% bounds are stressed-input corners of the same estimator, then adjusted for the cumulative estimand:

- **hi90 0.857** — best case: Ituri community share at 0.48 (below the window mean of 60.6% but above the window's best day, 2 Oct at 5/15 = 33.3%) so `e = 0.52`, `f = 0.144`, `c = 0.336`; swab coverage 0.82 (above the window's best day, 72.4% on 30 Sep, reflecting North Kivu's demonstrated attainability) → `h = 0.82/1.024 = 0.800781`, facility = 0.960938; `a_c = 0.95 × 0.800781 = 0.760742`, `a_f = 0.97 × 0.960938 = 0.932110`, `a_e = 0.98`: `0.530612 + 0.154488 + 0.441675 = 1.126775` → a_Ituri = 0.887487. With NK 0.96, HU 0.80, Tshopo 0.73, Bas-Uélé 0.65, SK 0.90, Sud Ubangi 0.65: T = 3 304.83 + 1 019.79 + 182.50 + 21.92 + 6.15 + 1.11 + 1.54 = 4 537.84, r = 4 080/4 537.84 = **0.8991** → hi90 set at **0.857** after the same proportional haircut as the last two rounds (×0.953: 0.8991 × 0.953 = 0.856844), because the corner compounds the best value of every input while ~96% of the cumulative deaths come from earlier, demonstrably worse periods.
- **lo90 0.512** — worst case: Ituri community share at its observed window high **0.765** (29 Sep, 13/17), no facility split, swab coverage at the **worst two observed days combined**, (38+59)/(69+87) = 97/156 = **0.6218** (2 Oct and 27 Sep; the single worst day alone, 2 October's 55.07%, is used only as a check) → `h = 0.6218/1.024 = 0.607227`, `a_c = 0.75 × 0.607227 = 0.455420`, `a_e = 0.95`: `0.235/0.95 = 0.247368`, `0.765/0.455420 = 1.679786`, sum 1.927154 → a_Ituri = 0.518900. With NK 0.77, HU 0.46, Tshopo 0.39, Bas-Uélé 0.31, SK 0.62, Sud Ubangi 0.31: T = 5 652.39 + 1 271.43 + 317.39 + 41.03 + 12.90 + 1.61 + 3.23 = 7 299.98, r = 4 080/7 299.98 = **0.5589** → lo90 set at **0.512** after the same proportional adjustment as last round (×0.9154: 0.5589 × 0.9154 = 0.511617), *below* the raw corner because the corner is built only from the latest window's worst days whereas the estimand is cumulative and the earliest phase is documented as far worse than anything measured since (Mongbwalu, 18 May: 44.1% of deaths never notified; Ituri burial-pillar alert reporting 40% in July). (The single-worst-day variant, swab coverage 0.5507, would give a_Ituri = 0.466 and a raw corner of 0.514 before adjustment; it is not adopted because one day with 69 alerts, eight of them carried over, is too thin a base for a stressed input.)

The 90% interval widens from last round's 0.318 to **0.345**, entirely on the low side (lo90 0.540 → 0.512; hi90 0.858 → 0.857). That widening is deliberate: Ituri's swab and burial coverage both fell for a second week, the national community-death share jumped 7.5 points, and the three WHO measures that discipline the upper tail went a full reporting week without refresh.

**Intermediate quantiles** are a Gaussian shape mapped onto the two half-widths `L = 0.705 − 0.512 = 0.193` and `U = 0.857 − 0.705 = 0.152`. The fraction of the 90% half-width at each percentile is `z_p/z_0.05` with `z_0.05 = 1.6449`:

| percentile | 10th | 15th | 20th | 25th | 30th | 35th | 40th | 45th |
|---|---|---|---|---|---|---|---|---|
| `z` | 1.2816 | 1.0364 | 0.8416 | 0.6745 | 0.5244 | 0.3853 | 0.2533 | 0.1257 |
| fraction | 0.77914 | 0.63006 | 0.51164 | **0.41005** | 0.31880 | 0.23424 | 0.15399 | 0.07642 |

(The 25th-percentile fraction **0.41005** reproduces the "0.410 shape rule" used in every previous round for `lo50`/`hi50`, so the method is unchanged and merely extended to the finer grid.)

Deaths `reporting_rate`, lower side (`median − fraction × 0.193`):
`lo80 = 0.705 − 0.77914×0.193 = 0.705 − 0.150374 = 0.555`; `lo70 = 0.705 − 0.121602 = 0.583`; `lo60 = 0.705 − 0.098747 = 0.606`; `lo50 = 0.705 − 0.079140 = 0.626`; `lo40 = 0.705 − 0.061528 = 0.643`; `lo30 = 0.705 − 0.045208 = 0.660`; `lo20 = 0.705 − 0.029720 = 0.675`; `lo10 = 0.705 − 0.014749 = 0.690`.
Upper side (`median + fraction × 0.152`): `hi10 = 0.705 + 0.011616 = 0.717`; `hi20 = 0.705 + 0.023406 = 0.728`; `hi30 = 0.705 + 0.035604 = 0.741`; `hi40 = 0.705 + 0.048458 = 0.753`; `hi50 = 0.705 + 0.062328 = 0.767`; `hi60 = 0.705 + 0.077769 = 0.783`; `hi70 = 0.705 + 0.095769 = 0.801`; `hi80 = 0.705 + 0.118429 = 0.823`.

**Implied true deaths (context only):** median **5 787** (4 080/0.705 = 5 787.2); 50% 5 319–6 518 (4 080/0.767 = 5 319.4; 4 080/0.626 = 6 517.6); 90% 4 761–7 969 (4 080/0.857 = 4 760.8; 4 080/0.512 = 7 968.8).

## 4. DRC — cases

### Signal C1 — apparent CFR vs a repo-derived expected CFR

Observed crude CFR across the window: 48.35% (27 Sep) → 48.39% (28) → 48.42% (29) → 48.41% (30) → 48.26% (1 Oct) → **48.330% at the anchor** (4 080/8 442). Essentially flat, **−0.03 points** from the previous anchor. WHO (report 19, carried forward) continues to attribute the level to late detection rather than increased severity — a **median interval of eight days from symptom onset to death, with almost half of deaths in the first week of illness** — and INSP calls the high lethality compatible with "late detection of cases and **under-notification of less severe forms**". Direction: an elevated apparent CFR ⇒ the mild/moderate tail of cases is missing.

**Allowance for deaths not yet occurred or reported.** The estimand is cases by onset and deaths by date of death, so a rising cohort of recent cases whose deaths lie in the future would *deflate* the observed CFR, not inflate it — the bias runs the wrong way to explain a 48% CFR. With national incidence roughly flat-to-mildly-declining and the onset-to-death interval a median of eight days, the censoring correction is small and negative; it is absorbed inside the wide expected-CFR band rather than applied as a point adjustment.

**Benchmark (labelled: in-repo derived, uncertain; not an external literature value).** No external or historical BDBV CFR band appears anywhere in this repo — WHO states only that this is the largest BDBV outbreak ever recorded — so none is used. The band is built from the best-ascertained in-repo observations, each of which is itself an *upper* bound on the true CFR (each population also misses mild cases), except Uganda's closed count which is a *lower* anchor:

| In-repo anchor | value at this anchor | movement since last round |
|---|---|---|
| **Uganda, final (closed count)** | 2/20 = **10.0%** confirmed-only; 3/21 = **14.3%** with WHO's probable | unchanged — **floor** |
| **Africa CDC health-worker cohort, DRC** | 49 deaths / 266 infections = **18.42%** | **new/refreshed**; infections 254 (27, 29 Sep) → 266 (1 Oct) while deaths held at 49 — numerator lags, so read as a soft lower anchor |
| **Damas HZ (Ituri)** | 9/40 = **22.50%** | unchanged |
| **Bambu HZ (Ituri)** | 46/203 = **22.66%** | 22.89% → 22.66% ↓ |
| INSP 2–4 Jul, 392 recorded deaths | in-hospital case fatality **24.4%** vs community 31.9% | unchanged (stale) |
| **National in-facility resolved outcomes (27 Sep–2 Oct)** | 53 intra-CTE deaths vs 143 recoveries → **27.04%** | 31.70% → 27.04% ↓↓ |
| **Nyankunde HZ (Ituri)** | 37/130 = **28.46%** | 28.35% → 28.46% ↑ |
| **Bunia HZ (Ituri)** | 574/1 759 = **32.63%** | 32.00% → 32.63% ↑ |
| **Tchomia HZ (Ituri)** | 25/76 = **32.89%** | unchanged (no new case) |
| **Rwampara HZ (Ituri)** | 376/1 104 = **34.06%** | 33.67% → 34.06% ↑ |
| **Kalunguta HZ (North Kivu)** | 21/59 = **35.59%** | 31.37% → 35.59% ↑ |
| **Nizi HZ (Ituri)** | 281/784 = **35.84%** | 35.93% → 35.84% ~ |
| **Mabalako HZ (North Kivu)** | 15/41 = **36.59%** | 35.48% → 36.59% ↑ |
| **Wamba HZ (Haut-Uélé)** | 42/114 = **36.84%** | 36.70% → 36.84% ↑ |
| **Makiso-Kisangani HZ (Tshopo)** | 10/27 = **37.04%** | new this round |
| North Kivu intra-CTE mortality | **42%** (third week of August; **still not refreshed**) | unchanged |
| **Mongbwalu HZ (index zone)** | 333/706 = **47.17%** | 46.77% → 47.17% ↑ |
| **Mandima HZ (Ituri)** | 79/156 = **50.64%** | new this round |
| Haut-Uélé in-hospital lethality | Pawa **82.4%**, Isiro **51%** (stale) | unchanged — extreme upper end |

Arithmetic for the moved/new anchors: 49/266 = 0.184211; 46/203 = 0.226601; 37/130 = 0.284615; 574/1 759 = 0.326322; 376/1 104 = 0.340580; 21/59 = 0.355932; 281/784 = 0.358418; 15/41 = 0.365854; 42/114 = 0.368421; 10/27 = 0.370370; 333/706 = 0.471671; 79/156 = 0.506410. National in-facility resolved: intra-CTE deaths 27 Sep–2 Oct = 5+13+6+8+5+16 = **53**; recoveries 2 213 (2 Oct) − 2 070 (26 Sep) = **143**; 53/(53+143) = 53/196 = **0.270408**.

**Adopted expected-true-CFR band 0.195–0.335, central 0.252** (from 0.200–0.335, central 0.255). Both the lower bound and the centre move down a little, for two reasons that point the same way: (i) the **national in-facility resolved-outcome CFR fell 31.70% → 27.04%** — the single best-ascertained live cohort in the repo and the largest downward move of any anchor; (ii) the refreshed **health-worker cohort now stands at 49/266 = 18.4%**, the lowest DRC-wide anchor yet seen, though its numerator is visibly lagging (deaths static at 49 while infections rose by 12 in two reporting days), so it is treated as a soft lower anchor rather than a central value. Against these, the health-zone anchors drifted **up** almost uniformly (Bunia +0.63, Rwampara +0.39, Kalunguta +4.22, Mabalako +1.11, Wamba +0.14, Mongbwalu +0.40, Nyankunde +0.11; Bambu −0.23 and Nizi −0.09 the only falls), which is why the centre moves only 0.003 and the upper bound is unchanged. The centre stays well below the best-ascertained zone anchors (Nyankunde 28.5%, Bunia 32.6%) and well above Uganda's floor.

Arithmetic, from `C_rep/C_true = (D_rep/D_true) × (CFR_true/CFR_obs)` with `CFR_obs = 4 080/8 442 = 0.483298`:

- central: `0.252/0.483298 = 0.521417` (check: 0.483298 × 0.521417 = 0.252000 ✔); `r_C = 0.705 × 0.521417 = **0.367599**` (factor 2.72)
- `CFR_true 0.335, r_D 0.857` → `0.693152 × 0.857 = 0.594031`
- `CFR_true 0.195, r_D 0.512` → `0.403477 × 0.512 = 0.206580`

Upper bound on the bias, for context: among **resolved** confirmed cases only (2 October: 4 080 deaths, 2 213 recoveries) the apparent CFR = 4 080/6 293 = **64.84%** (65.95% last round); this is inflated by right-censoring (recovery requires two negative controls), so the cumulative 48.33% is used as the central observed CFR and 64.8% only as evidence that the recovering tail is badly under-captured.

### Signal C2 — cases arising outside known transmission chains (net: **slightly positive**, still the largest case-side gap)

- WHO (5 Jul): only **32.4%** of confirmed cases were detected through contact follow-up; INSP (12 Jul): cumulatively only **15–20%** of cases are linked to a registered contact. No later national figure exists in the repo; carried forward qualitatively.
- Contact follow-up (`npi_summary` 1835 / `context_summary` 5521), 27 Sep – 2 Oct: **75.9%** (27 Sep, percentage published but with the previous day's provincial numerators repeated and no national denominator), 24 717/30 159 = 82.0% (28), 24 206/30 751 = 78.7% (29), 26 089/32 363 = 80.6% (30), 25 277/31 092 = 81.3% (1 Oct), **23 876/32 654 = 73.1% (2 Oct, the anchor day and the window's worst)**. Aggregate over the five days with published denominators: seen 24 717+24 206 = 48 923; +26 089 = 75 012; +25 277 = 100 289; +23 876 = **124 165**; denominators 30 159+30 751 = 60 910; +32 363 = 93 273; +31 092 = 124 365; +32 654 = **157 019**; **124 165/157 019 = 79.08%**, against 79.70% last round — **flat (−0.6 points)** and below INSP's own 95% stated threshold on every day. Provincial detail at the anchor: Bas-Uélé 94.6% (175/185), Haut-Uélé 87.0% (1 631/1 874), Tshopo 86.0% (583/678), Ituri 82.9% (12 660/15 275), North Kivu the weakest.
- **Contact elicitation, the deeper deficit — still filling.** Africa CDC's note (`context_summary`, briefs to mid-August, **still not refreshed**) states the follow-up rate "measures follow-up of already listed contacts only"; with about **eight contacts listed per confirmed case against a target of 40–60, actual contact-tracing coverage was 17.7–26.5%** of expected contacts. Repeating that calculation on anchor data: cases in the 21 days to 2 Oct = 8 442 − 7 113 (11 Sep) = **1 329**, against **32 654 contacts to follow = 24.57 contacts listed per recent case** (1 329 × 24 = 31 896; 758/1 329 = 0.57), i.e. 24.57/60 = **40.9%** to 24.57/40 = **61.4%** of target — up from 35.4–53.0% last round and 33.7–50.5% the round before. The register is still ~1.8× too small but has been filling for four consecutive rounds. (Caveat: my denominator convention is Africa CDC's but the register also carries contacts of older cases, so 24.6 is an upper estimate.)
- **Ring opening: Ituri recovered strongly, North Kivu slipped.** Ituri (all six days): 23/37 (62.2%), 14/33 (42.4%), 19/34 (55.9%), 23/41 (56.1%), 18/29 (62.1%), 21/39 (53.8%) → opened 23+14 = 37; +19 = 56; +23 = 79; +18 = 97; +21 = **118** of 37+33 = 70; +34 = 104; +41 = 145; +29 = 174; +39 = **213** = **55.40%**, against 44.26% last round. North Kivu **108 of 146 = 73.97%**, against 76.28%.
- Net: still the single largest case-side gap — roughly 45% of identified Ituri rings go unopened, the contact register is ~1.8× too small, and follow-up misses INSP's own threshold every day — but Ituri's ring recovery (+11.1 points) and the filling register outweigh NK's slip, so the direction is **slightly positive**.

### Signal C3 — testing breadth / positivity (net: **clearly negative**, the round's largest reversal)

- **National testing volume fell and national positivity rose sharply.** From `npi_summary` 3501: 27 Sep **270 samples, 49 positives** (Ituri 137/27, NK 109/18, HU 21/4, Tshopo 1/0, BU 2/0); 28 Sep **380, 55** (200/36, 140/12, 20/5, 10/2, 10/0); 29 Sep **328, 53** (175/32, 124/17, 21/4, 6/0, 2/0); 30 Sep **474, 76** (209/43, 230/31, 18/2, 10/0, 7/0); 1 Oct **452, 76** (291/49, 142/23, 8/3, 11/1; 18 Bas-Uélé samples sent to Isiro, results pending); 2 Oct **323, 66** (171/28, 116/33, 20/3, 9/2, 7/0). Six-day totals: 270+380 = 650; +328 = 978; +474 = 1 452; +452 = 1 904; +323 = **2 227 samples** at **371.2/day**, with **375 positives = 16.84%** (2 227 × 0.1684 = 375.0). Against the prior window's **414.6 samples/day at 13.61%**: **volume −10.5%, positivity +3.2 points**. This reverses last round's single best signal.
- **Ituri**: window **215 positives of 1 183 samples = 18.17%** at **197.2 samples/day**, against 242/1 464 = 16.53% at 209.1/day — **volume −5.7%, positivity +1.6 points**, while daily confirmations fell only slightly (34.6 → 35.8/day). A narrowing net on roughly unchanged incidence is the rationing signature.
- **North Kivu**: **134 positives of 861 samples = 15.56%** at 143.5/day, against 121/1 233 = 9.81% at 176.1/day — **volume −18.5%, positivity +5.8 points**, with 28.4% positivity on the anchor day (33 of 116). The province's confirmed cases rose 8.8% over the window while its testing shrank by a fifth.
- Haut-Uélé 21 of **88 samples (23.9%)**; Tshopo 5 of 47; Bas-Uélé 0 of 28 analysed with 18 pending.
- **Capacity is not the binding constraint.** WHO (20 Sep, carried forward) reports **26 active laboratories** for a combined capacity of **more than 4 700 samples per day**. The country analysed **371.2 samples/day**, ~8% of installed capacity. What limits case ascertainment is who gets referred and sampled, not laboratory throughput — and this round fewer people were sampled.
- Partly offsetting: alert volume **+10.4%** to 2 331.2/day, investigation of validated suspects **99.08%** (a record) and transfers **52.46%**, against verification falling to 91.01% on the 30 September outlier.

### Signal C4 — cases entering the count only at death (net: **worse**, North Kivu-driven)

Nationally, community deaths confirmed by post-mortem swab against new confirmations, 27 Sep – 2 Oct: **126/375 = 33.60%**, against 127/395 = 32.15% for 20–26 Sep. **Ituri 60/215 = 27.91%** (32.69% last round — improved). **North Kivu 62/134 = 46.27%** (27.03% — a 19-point deterioration on six published days). INSP's parallel measure moves the same way: **28.7%, 24.9% and 28.4% of all nationally validated suspected cases on 30 Sep, 1 Oct and 2 Oct were validated among the dead**, and on the anchor day **22 of the 38 confirmed deaths (57.9%)** were community deaths found by post-mortem swab. The share of new confirmations that arrive only as corpses rose by 1.5 points nationally; the whole of the rise and more is North Kivu's.

### Signal C5 — care-seeking and access barriers (net: roughly neutral)

Improvements: Ituri's treatment capacity remains comfortable — **378–394 patients for ~1 015 installed beds (37.2–38.8% occupancy)** on 1 and 2 October, with 74–100 new admissions per day and 93.6% of hospitalised patients receiving hot meals; **846 patients in isolation or in treatment centres nationally** at the anchor; **North Kivu's compliant capacity grew again** (261 of 364 patients in standards-compliant structures at 63.0% occupancy ⇒ ≈ **414 compliant beds**, from 354), so only **28.3%** of its patients are outside standard structures; construction continues at Musienene (NK), Bafwasende and the Meteo extension (Tshopo) and Buta (Bas-Uélé); points of entry carried **264 294–275 103 travellers/day at 97.0–97.9% screening** with 100% functionality in Ituri, North Kivu and Tshopo.

Deteriorations: the **Bunia IPC-team strike (2 Oct)** and want of teams at Komanda, Mangala and Mandima; **IPC activity suspended at Nizi for insecurity (29 Sep)**; insufficient transport for the IPC and burial teams of Kilo, Nia-Nia, Mandima, Damas and Fataki; **zero IPC/hygiene kits supplied anywhere in Ituri on 30 Sep, 1 Oct and 2 Oct**; North Kivu household decontamination at 41.7% and 23.3% with no kits, attributed to community resistance plus lack of teams and mobility, plus a decontamination refusal at Katwa; a **transfer refusal at the Mankoko 2 point of control (2 Oct)**; **two confirmed cases reported to have left the Mangobo treatment centre (Tshopo) without authorisation (29 Sep)**; Bas-Uélé still without a standards-compliant treatment centre or ambulance, with diesel out of stock; Haut-Uélé's Pawa and Wamba zones still without a compliant treatment centre.

**No vaccine-driven mild-breakthrough correction is applied.** Ituri's frontline-provider campaign is now running (**300 ERVEBO doses acquired, vaccination under way in Bulu health zone**) but was **temporarily halted by a stock-out on 30 September**; Bas-Uélé started compassionate vaccination at Aketi on 1 October and at Viadana on 2 October (**13 persons**). The last national cumulative figure in the repo remains WHO's **4 944 people across 12 health zones (20 Sep)**, concentrated in Tshopo and Bas-Uélé, which together hold 58 of 8 442 cumulative cases (0.69%). ERVEBO use for BDBV remains within a research context and the repo makes no claim about cross-protection against Bundibugyo virus. The programme is still far too small to have created a detectable mild-breakthrough pool. To be revisited.

### Signal C6 — count harmonisation / backfill (reduces the *permanent* undercount, but no help again)

Cumulative increments track the daily notifications **exactly** across all six days of the window (375 = 375 cases, 179 = 179 deaths), with **no retrospective additions whatsoever, for the sixth consecutive week**. Standing incompleteness: **408 Ituri treatment-centre deaths still "to be allocated" by health zone as of 8 September** (24 days stale) and INSP's alert table covering only six of seven provinces on half the window.

**Treatment:** backfill is *not* permanent undercount, and the anchor counts already contain what has been absorbed — so it **reduces** the estimated permanent undercount. But with zero batch reconciliation for six consecutive weeks, essentially none of the missing mass was newly captured, which argues against pushing the case reporting rate up on this signal.

### Signals the permitted evidence does not let me assess

- Any serosurvey, household survey or capture–recapture study of unascertained infection: **none exists in this repo**, for DRC or for BDBV generally.
- The true mild/asymptomatic fraction of BDBV infection: no in-repo estimate; the whole case-side correction therefore runs through the CFR ratio and is only as good as the expected-CFR band.
- Whether the ~48% of validated suspects never transferred were later confirmed, reclassified or lost: the repo does not say.
- Whether the 408 unallocated Ituri treatment-centre deaths are already inside the national cumulative (they appear to be, since province sums close exactly) or partially outside it: only the health-zone attribution is documented as missing.
- Post-mortem swab *sensitivity* and any laboratory, sample-handling or diagnostic-procedure detail: deliberately out of scope under the safety boundary; only the high-level population coverage ratios (swabs ÷ death alerts, samples analysed, positivity) are used.

### Combining (DRC cases)

Central: `r_C = r_D(0.705) × CFR_true(0.252) / CFR_obs(0.483298) = 0.705 × 0.521417 = **0.367599**`. Adjustments: **C3 clearly negative** (national positivity 13.61% → 16.84% on −10.5% volume; **North Kivu positivity 9.81% → 15.56% on −18.5% volume**; Ituri 16.53% → 18.17% on −5.7% volume — last round's best signal fully reversed); **C4 negative** (national 32.2% → 33.6%, North Kivu 27.0% → 46.3%, though Ituri improved); **C2 slightly positive** (Ituri rings 44.3% → 55.4%, contacts/recent case 21.2 → 24.6, follow-up flat at 79.1%, NK rings 76.3% → 74.0%); **C5 neutral** (NK compliant beds 354 → ~414 and outside-structure share 32% → 28%, against the Bunia strike, the Nizi insecurity suspension, three days with no IPC kits in Ituri, a transfer refusal and two abscondments); **C6 offers nothing** for a sixth week. Net: a **negative tilt** — C3's reversal is the best-measured single move of the round and bears directly on case (not death) ascertainment, and C4 moved the same way — so the median is set **below** the C1 central value, by the mirror image of last round's upward tilt: `0.367599 × 0.985 = 0.362085` → **0.362**.

**Adopted DRC cases: `reporting_rate` median 0.362** (factor 2.76), 90% **[0.229, 0.543]**.

The 90% bounds are the joint spread of `CFR_true ∈ [0.195, 0.335]` and `r_D ∈ [0.512, 0.857]`, giving raw corners **0.2066 / 0.5940**, damped inward using the same proportional damping as all ten previous rounds (×0.632, ×1.500 about the median) because the two inputs are **not independent** — both are driven by the same community-death and late-detection dynamics, so the raw corners double-count. Arithmetic: 0.362 × 0.632 = 0.228784 → **0.229**; 0.362 × 1.500 = 0.543 → **0.543**. Both damped values sit inside the raw corners (0.2066 < 0.229; 0.543 < 0.5940) ✔.

**Intermediate quantiles** use the identical Gaussian fractions, with `L = 0.362 − 0.229 = 0.133` and `U = 0.543 − 0.362 = 0.181`:
`lo80 = 0.362 − 0.77914×0.133 = 0.362 − 0.103626 = 0.258`; `lo70 = 0.362 − 0.083798 = 0.278`; `lo60 = 0.362 − 0.068048 = 0.294`; `lo50 = 0.362 − 0.054537 = 0.307`; `lo40 = 0.362 − 0.042400 = 0.320`; `lo30 = 0.362 − 0.031154 = 0.331`; `lo20 = 0.362 − 0.020481 = 0.342`; `lo10 = 0.362 − 0.010164 = 0.352`.
`hi10 = 0.362 + 0.07642×0.181 = 0.362 + 0.013832 = 0.376`; `hi20 = 0.362 + 0.027872 = 0.390`; `hi30 = 0.362 + 0.042397 = 0.404`; `hi40 = 0.362 + 0.057703 = 0.420`; `hi50 = 0.362 + 0.074219 = 0.436`; `hi60 = 0.362 + 0.092607 = 0.455`; `hi70 = 0.362 + 0.114041 = 0.476`; `hi80 = 0.362 + 0.141024 = 0.503`.
(The raw 50% corners from the CFR formula, `r_D ∈ [0.626, 0.767]` × `CFR_true ∈ [0.222, 0.288]`, are 0.2875 / 0.4570 — bracketing the damped 0.307 / 0.436, as intended.)

**Implied true cases (context only):** median **23 320** (8 442/0.362 = 23 320.4); 50% 19 362–27 498 (8 442/0.436 = 19 362.4; 8 442/0.307 = 27 498.4); 90% 15 547–36 865 (8 442/0.543 = 15 546.9; 8 442/0.229 = 36 864.6). Implied true CFR = 5 787.2/23 320.4 = **24.82%** (equivalently 0.483298 × 0.362/0.705 = 0.248152), sitting inside the adopted 0.195–0.335 benchmark band just below its 0.252 centre — the small shortfall being exactly the deliberate negative tilt applied for C3 and C4.

## 5. Why cases and deaths differ

| metric | median `reporting_rate` | why |
|---|---|---|
| **deaths** | **0.705** (factor 1.42) | Deaths are actively hunted. **North Kivu post-mortem-swabbed 97.2% of its death alerts (100% on the anchor day)**, Haut-Uélé six of seven, and Ituri 67.2%; **~30% of confirmed deaths occur inside designated centres** and a further ~21% in non-designated facilities, where capture is good; 2 359 of 2 381 validated suspects (99.1%) were investigated on 13 987 alerts. The residual loss is concentrated in household deaths in a handful of Ituri zones (Mandima, Fataki, Mangala, Nizi), in bodies refused for swabbing (27 unswabbed on 1 October alone), and in the demonstrably worse earliest phase of the outbreak, which carries ~91% of the cumulative count. |
| **cases** | **0.362** (factor 2.76) | Cases require a living person to present *and* be tested. On the anchor day the system confirmed **66 cases from 323 analysed samples and 2 493 alerts**, with **68–85% of cases arising outside known contact chains**, ~24.6 contacts listed per recent case against a 40–60 target, **only 118 of 213 identified Ituri rings opened (55.4%)**, national contact follow-up at **73.1% on the anchor day** against the 95% threshold, **33.6% of new confirmations arriving only as corpses**, and testing volume down 10.5% while positivity rose to 16.8%. The mild and moderate tail never enters the count at all — which is precisely what a 48.3% apparent CFR against a 19.5–33.5% best-ascertained benchmark implies. |

The ratio 0.705/0.362 = 1.95: in proportional terms about twice as much of the true case burden is missed as of the true death burden. The two are estimated jointly (the case rate is derived from the death rate through the CFR ratio), so they move together, but their gap is set entirely by the CFR evidence and is the largest single judgment in this file.

## 6. Main uncertainties

1. **The expected-true-CFR benchmark dominates the case estimate and is not an external value.** Nothing of that kind exists in this repo. It is built from in-repo best-ascertainment observations (Uganda 10.0%/14.3%; health workers 18.4%; Damas 22.50%; Bambu 22.66%; INSP in-hospital 24.4%; in-facility resolved 27.04%; Nyankunde 28.46%; Bunia 32.63%; Tchomia 32.89%; Rwampara 34.06%; Kalunguta 35.59%; Nizi 35.84%; Mabalako 36.59%; Wamba 36.84%; Makiso-Kisangani 37.04%; NK intra-CTE 42%; Mongbwalu 47.17%; Mandima 50.64%; Pawa 82.4%/Isiro 51%). Every DRC anchor over-estimates the true CFR (each misses mild cases) and Uganda's under-estimates it for DRC care conditions, so the adopted **0.195–0.335** band brackets them rather than resolving them. **Labelled uncertain.** If the band's centre were 0.235 the case reporting rate would fall to **0.343**; at 0.270 it would rise to **0.394**.
2. **The health-worker anchor is new and its numerator is visibly lagging.** Africa CDC carries 266 DRC health-worker infections against 49 deaths, but the death count has not moved while infections rose by 12 in two reporting days and by 38 since 23 September. Taken literally it would pull the band's centre down several points; it is used only to justify the 0.005 fall in the lower bound.
3. **Ituri's swab coverage fell for a second week and the anchor day was its worst.** Coverage went 71.4% → 58.6% → 66.9% → 70.4% → 69.75% → **67.21%** across six windows, nine-window mean 66.83%; the anchor day itself was **55.07% (38 of 69)**. The adopted `a_Ituri = 0.679` is a death-weighted cumulative update, not the current-period value (0.7165), precisely because ~96% of Ituri's cumulative deaths occurred earlier.
4. **North Kivu's community-death share jumped 16 points to 84.9% while its swab coverage stayed at 97.2%.** These pull in opposite directions, and the 82.2% facility share of NK's non-CTE death alerts — measured once, on 12 August — is the hinge. At 65% the provincial estimate falls to 0.892 and at 50% to 0.869; I adopted **0.88**, below the 0.9185 the 82.2% assumption gives. If NK's community deaths are really household deaths, the national blend is worse than stated.
5. **No WHO report arrived this round.** WHO's 30% facility split, its 67% Ituri alert-investigation rate, its 35.0% 24-hour isolation rate, its 86.5% safe-burial coverage, its 4 944 vaccinations and its laboratory-capacity figures are all frozen at 20 September — 12 days before the anchor. Three of these are the measures that most constrain the upper tail of the death distribution, which is why the interval widened on the low side rather than narrowing.
6. **Ituri's burial coverage fell again (72.7% → 69.3%) while swab coverage fell less.** I treat the swab ratio as the binding measure because it is the direct mechanism by which a death becomes a *confirmed* death. If the burial fall instead signals a genuine loss of reach into households, `a_Ituri` is too high.
7. **The contact-register deficit remains the largest unquantified case-side gap, but it keeps closing.** Africa CDC's note (≈8 contacts per case against a 40–60 target ⇒ 17.7–26.5% true coverage) has **not been refreshed since mid-August**; my anchor recomputation (32 654 contacts / 1 329 cases in the previous 21 days ≈ 24.6 per case ⇒ 40.9–61.4% of target) is my own arithmetic on two in-repo numbers and uses a register that also contains contacts of older cases, so it is an upper estimate. Taken literally either version would imply a lower case reporting rate than 0.362; both are treated as directional signals, not multipliers, because contacts missed are not the same as cases missed.
8. **The testing reversal may be partly compositional.** National volume fell 10.5% while positivity rose 3.2 points; incidence was roughly flat (375 vs 395 confirmations on one fewer reporting day). That is the signature of a narrowing net rather than of falling demand, which is why it drove the negative tilt — but some of the fall is the 2 October reporting day (323 samples) and the Bas-Uélé batch whose 18 results were pending at Isiro.
9. **Backfill vs permanent undercount cannot be cleanly separated, and for a sixth week there was none.** Every increment across the six-day window equals the day's notifications exactly. Less of the missing mass was newly captured (worse ascertainment), but also less risk that these estimates count as "never captured" what is merely queued. **408 Ituri treatment-centre deaths remain unallocated by health zone** on the last figure in the repo (8 September), now 24 days stale — 13.9% of the province's confirmed deaths.
10. **Missing data at the anchor is reduced but not trivial.** The Ituri burial pillar reported on all six days and recoveries are usable again, but **North Kivu's burial pillar gave no swab count for 27 or 28 September and nothing at all for 1 October**, INSP's alert table covered six of seven provinces on three days, the 30 September verification figure (57.9%) is an unexplained outlier, NK's IPC reporting completeness fell to 56.3%, and the 27 September contact-follow-up entry repeats the previous day's provincial numerators with no national denominator.
11. **The cumulative-vs-current mismatch is intrinsic.** The estimand is a cumulative undercount, but almost every measured input (swab coverage, community share, alert funnel, positivity, follow-up) is a 5–7-day flow. The last six days contributed 4.4% of cumulative deaths and 4.4% of cumulative cases; ~95% occurred earlier, and the earliest period was almost certainly the worst-ascertained (Mongbwalu, 18 May: 45 of 102 deaths, 44.1%, never notified). This asymmetry is why the death median (0.705) sits ~0.011 below the model output and ~0.012 below the current-period Ituri-weighted value, and why the interval is far wider on the low side.
12. **Geographic redistribution is doing less work than last round.** North Kivu's share of cumulative confirmed deaths rose 23.22% → **23.99%**, which would normally lift the national blend because NK's death ascertainment exceeds Ituri's — but `a_NK` itself was cut 0.90 → 0.88 this round, so the support is weaker. If NK's community-death surge continues, the drift could start to *lower* the blend.
13. **Vaccination is still far too small to matter.** Ituri's campaign is running on 300 doses in one health zone and was halted by a stock-out on 30 September; Bas-Uélé vaccinated 13 people at Viadana on the anchor day. No mild-breakthrough correction is applied; revisit next round.

## 7. Change from the prior round (2026-09-29)

| metric | prior median | this round | net direction and why |
|---|---|---|---|
| **DRC deaths** | 0.706 [0.540, 0.858] | **0.705 [0.512, 0.857]** | ↓ marginally, with a materially wider low tail. Deteriorating: **national community-death share 62.9% → 70.4%**; **North Kivu community share 69.0% → 84.9%** on six published days; **Ituri swab coverage 69.75% → 67.21%** and burial coverage 72.69% → 69.26%, with **27 bodies unswabbed on 1 October** and 55.07% swab coverage on the anchor day; the **Bunia IPC strike** and **IPC suspended at Nizi for insecurity**; three consecutive days with no IPC kits anywhere in Ituri; Tshopo swabbing four of six morgue bodies and Bas-Uélé one of three alerts; alert verification 96.50% → 91.01% (one outlier day); **no WHO report at all**, freezing the 67% Ituri alert-investigation, 35.0% 24-hour isolation and 86.5% burial-coverage measures at 20 September. Improving: **investigation of validated suspects 96.95% → 99.08%** on 10.4% more alerts; transfers 49.53% → 52.46%; the Ituri burial pillar reporting on **all six days**; Haut-Uélé's burial and ring performance; NK compliant beds 354 → ≈414 with outside-structure share 32.0% → 28.3%; intercepted bodies swabbed at the points of entry. Province parameters: `a_Ituri` 0.678 → **0.679** (death-weighted update with the new period at 0.712), `a_NK` 0.90 → **0.88**, HU 0.63 → **0.65**, Tshopo 0.58 (held), Bas-Uélé 0.49 → **0.48**, SK 0.78 and Sud Ubangi 0.46 (held). The seven-province model gives **0.7163** (0.7162 last round); tempered to **0.705**. Interval re-cut to **[0.512, 0.857]**: the low side widened by 0.028 because of the second consecutive fall in Ituri coverage and the staleness of the WHO constraints. |
| **DRC cases** | 0.375 [0.237, 0.563] | **0.362 [0.229, 0.543]** | ↓, and the sign of the tilt flips back. Two reinforcing moves: `r_D` edged down 0.706 → 0.705 and the benchmark band's centre fell **0.255 → 0.252** (lower bound 0.200 → 0.195), because the **in-facility resolved-outcome CFR fell 31.70% → 27.04%** and a refreshed **health-worker anchor at 18.4%** appeared, only partly offset by near-uniform upward drift in the health-zone anchors. C1 then gives 0.3676 against 0.3723 last round. The median is set **below** C1 — reversing last round's upward tilt — because the case-side adjustments now tilt negative: **C3 clearly worse (national positivity 13.61% → 16.84% on −10.5% volume; NK 9.81% → 15.56% on −18.5% volume; Ituri 16.53% → 18.17%)** and **C4 worse (national 32.2% → 33.6%, NK 27.0% → 46.3%)**, against **C2 slightly better** (Ituri rings 44.3% → 55.4%, contacts/case 21.2 → 24.6, follow-up flat) and **C5 neutral**, with C6 offering nothing for a sixth week. |
| **Anchor** | 26 Sep (8 067 / 3 901) | **2 Oct (8 442 / 4 080)** | +375 cases and +179 deaths in six reporting days; CFR 48.358% → **48.330%**; affected health zones **63 → 64 of 167** (Alimbongo, North Kivu, on the anchor day); Ituri's share of cumulative cases 76.30% → **75.46%**, North Kivu's 18.88% → **19.63%**, and NK's share of cumulative deaths 23.22% → **23.99%**; recoveries usable again (2 213 at the anchor); INSP n°141 and the processed CSV agree exactly, and Africa CDC report No. 132 independently corroborates the 64-zone count. |

**How the previous forecast compared with what has since been observed.** The prior round's estimates are not directly falsifiable — no ground truth on unascertained cases or deaths exists or will exist — but its *inputs* can be checked against the week that followed, and four of its stated expectations were tested. (i) It reversed the case-side tilt to **positive** on the strength of Ituri's testing widening (positivity 22.73% → 16.53% on +11.6% volume), calling it "the best-measured single move of the round". In the six days that followed, Ituri's positivity rose again to 18.17% on 5.7% *lower* volume and national positivity rose 13.61% → 16.84% on 10.5% lower volume: the widening did not persist, so that positive tilt was premature, and it is reversed to a negative tilt here rather than merely removed. (ii) It expected Ituri's swab coverage to oscillate around a mean near 66–67%; the new observation (67.21%) landed almost exactly on the nine-window mean (66.83%), vindicating the decision to anchor `a_Ituri` on a death-weighted cumulative rather than on the current window. (iii) It warned that "if NK's swabbing advantage erodes under the Beni/Katwa insecurity documented this round, that support disappears" — NK's swabbing held at 97.2%, but the support eroded from an unanticipated direction, its community-death share jumping to 84.9%; `a_NK` is cut 0.90 → 0.88 as a result. (iv) It said the vaccination question "must be revisited"; Ituri's campaign started and was halted by a stock-out within ten days, so the no-correction decision is confirmed and carried. The one thing it under-anticipated is the **national community-death share rebounding 7.5 points**, which is now the leading term in the death-side tempering.

## 8. Self-check performed

- All 6 rows: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. ✔ (largest `reporting_rate` = 0.857; no row uses 1.0)
- **Cross-quantity coherence per metric, median and all eighteen bounds** (the three quantities are the same distribution under the monotone transforms `u = 1 − r` and `f = 1/r`, with the bounds swapping sides):
  - **DRC cases**, `1 − r`: 1−0.543 = 0.457 ✔; 1−0.503 = 0.497 ✔; 1−0.476 = 0.524 ✔; 1−0.455 = 0.545 ✔; 1−0.436 = 0.564 ✔; 1−0.420 = 0.580 ✔; 1−0.404 = 0.596 ✔; 1−0.390 = 0.610 ✔; 1−0.376 = 0.624 ✔; 1−0.362 = 0.638 ✔; 1−0.352 = 0.648 ✔; 1−0.342 = 0.658 ✔; 1−0.331 = 0.669 ✔; 1−0.320 = 0.680 ✔; 1−0.307 = 0.693 ✔; 1−0.294 = 0.706 ✔; 1−0.278 = 0.722 ✔; 1−0.258 = 0.742 ✔; 1−0.229 = 0.771 ✔.
  - **DRC cases**, `1/r`: 1/0.543 = 1.8416 → 1.84 ✔; 1/0.503 = 1.9881 → 1.99 ✔; 1/0.476 = 2.1008 → 2.10 ✔; 1/0.455 = 2.1978 → 2.20 ✔; 1/0.436 = 2.2936 → 2.29 ✔; 1/0.420 = 2.3810 → 2.38 ✔; 1/0.404 = 2.4752 → 2.48 ✔; 1/0.390 = 2.5641 → 2.56 ✔; 1/0.376 = 2.6596 → 2.66 ✔; 1/0.362 = 2.7624 → 2.76 ✔; 1/0.352 = 2.8409 → 2.84 ✔; 1/0.342 = 2.9240 → 2.92 ✔; 1/0.331 = 3.0211 → 3.02 ✔; 1/0.320 = 3.1250 → 3.13 ✔; 1/0.307 = 3.2573 → 3.26 ✔; 1/0.294 = 3.4014 → 3.40 ✔; 1/0.278 = 3.5971 → 3.60 ✔; 1/0.258 = 3.8760 → 3.88 ✔; 1/0.229 = 4.3668 → 4.37 ✔.
  - **DRC deaths**, `1 − r`: 1−0.857 = 0.143 ✔; 1−0.823 = 0.177 ✔; 1−0.801 = 0.199 ✔; 1−0.783 = 0.217 ✔; 1−0.767 = 0.233 ✔; 1−0.753 = 0.247 ✔; 1−0.741 = 0.259 ✔; 1−0.728 = 0.272 ✔; 1−0.717 = 0.283 ✔; 1−0.705 = 0.295 ✔; 1−0.690 = 0.310 ✔; 1−0.675 = 0.325 ✔; 1−0.660 = 0.340 ✔; 1−0.643 = 0.357 ✔; 1−0.626 = 0.374 ✔; 1−0.606 = 0.394 ✔; 1−0.583 = 0.417 ✔; 1−0.555 = 0.445 ✔; 1−0.512 = 0.488 ✔.
  - **DRC deaths**, `1/r`: 1/0.857 = 1.1669 → 1.17 ✔; 1/0.823 = 1.2151 → 1.22 ✔; 1/0.801 = 1.2484 → 1.25 ✔; 1/0.783 = 1.2771 → 1.28 ✔; 1/0.767 = 1.3038 → 1.30 ✔; 1/0.753 = 1.3280 → 1.33 ✔; 1/0.741 = 1.3495 → 1.35 ✔; 1/0.728 = 1.3736 → 1.37 ✔; 1/0.717 = 1.3947 → 1.39 ✔; 1/0.705 = 1.4184 → 1.42 ✔; 1/0.690 = 1.4493 → 1.45 ✔; 1/0.675 = 1.4815 → 1.48 ✔; 1/0.660 = 1.5152 → 1.52 ✔; 1/0.643 = 1.5552 → 1.56 ✔; 1/0.626 = 1.5974 → 1.60 ✔; 1/0.606 = 1.6502 → 1.65 ✔; 1/0.583 = 1.7153 → 1.72 ✔; 1/0.555 = 1.8018 → 1.80 ✔; 1/0.512 = 1.9531 → 1.95 ✔.
- Tail direction carried through consistently: the upper tail of `reporting_rate` is the lower tail of `underreporting_rate` and `underreporting_factor` (e.g. `reporting_rate` hi90 → `underreporting_factor` lo90). ✔
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds strictly on every row. ✔
- Case/death difference justified from the evidence (§5) and traced to the CFR-ratio construction. ✔
- **6 rows**; header exactly `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`; no `horizon` / `days_from_anchor` columns; `country` = `DRC` on every row; rates to 3 dp, factors to 2 dp. ✔
- Anchor arithmetic independently validated: provincial cases and deaths sum exactly to the national totals across **seven** provinces at the anchor (8 442 / 4 080); cumulative increments equal the sum of the reported daily notifications (375) and of the daily community + intra-CTE death splits (179) with zero residual across all six days; provincial death increments and their community/intra splits close for Ituri (99 = 60+39) and North Kivu (73 = 62+11) with the residual 7 matching Haut-Uélé exactly; **the laboratory pillar's province positives equal the day's national confirmations on all six days**; and INSP SitRep n°141 matches the processed CSV at the anchor while Africa CDC report No. 132 corroborates the 64-zone count. ✔
- Every figure traceable to a file listed in §1; no external, remembered or outside numbers used; the one applied benchmark (expected true CFR 0.195–0.335, central 0.252) is labelled as repo-derived and uncertain; the WHO "≈30% of community deaths in non-designated facilities" figure and the North Kivu "82.2% of non-CTE death alerts in health-care establishments" figure are both labelled as single stated in-repo observations (20–26 July and 12 August respectively) that have not been refreshed. ✔
- Safety boundary respected: only population-level surveillance ratios (post-mortem swabs ÷ death alerts, samples analysed, positivity, alert-funnel and contact-follow-up denominators, bed counts, burial coverage, vaccination headcounts) are used. No laboratory method, sample-handling, diagnostic, clinical-treatment, dosing or experimental-design detail is retrieved, restated or reconstructed; where in-repo sources mix such material with epidemiological findings, only the high-level population figure is taken. ✔
