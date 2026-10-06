# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak, DRC

`forecast_date` = **2026-10-06** (pipeline runtime contract). Information cutoff = **2026-10-06T06:00Z**; only in-repo material published at or before that time is used.

**Estimand.** Of all true BDBV cases (by symptom onset) or deaths (by date of death) in **DRC** up to `anchor_date`, whether or not they were ever tested, the fraction **ever** reported as a *confirmed* case or *confirmed* death — including reports that arrive after the anchor. This is a **present-state nowcast keyed to the anchor**. It is **not** a +1..+4-week forecast of counts, regime or spillover, and it is **not** reporting delay: counts still queued in the DHIS2/INSP harmonisation pipeline are *not* underreporting here (they belong to the late-reporting task). The target is cases and deaths that will **never** enter the confirmed count — bodies buried unswabbed, mild cases never tested, deaths never alerted.

**Scope.** DRC only (`country = DRC`). Uganda's outbreak is `ended` and enters only through the spillover forecast.

**Previous round (in-repo, no `prior_forecasts/` mount this round):** `forecasts/underreporting/2026-09-29.csv` + `reasoning/2026-09-29_underreporting.md` (anchor 26 Sep, 8 067 / 3 901; medians 0.375 cases, 0.706 deaths). Read and used as a **prior, not copied**; §7 documents every move and §7a states how it compared with what was then observed.

---

## 1. Sources actually read this run (all in-repo, no internet)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recovered / suspected-in-isolation. Rows now run to **2026-10-02** (**8 442 / 4 080 / 2 213 recovered / 846 in isolation**). Rows 2026-09-15 → 2026-10-02 read in full |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub INRB-UMIE/BDBV2026-Data series `latest_date` **2026-10-02** for confirmed cases (8 442), confirmed deaths (4 080), recovered (2 213) and suspected-in-isolation (846); `insp_fallback` for 2026-10-01 → **INSP SitRep n°141** (`insp.cd/sitrep-n141-mve-bdbv-01-10-2026/`); the older `insp_gap_fallbacks`, `insp_parser_preferred_overrides` (8 and 25 Aug) and `github_parser_conflicts` lists |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 945: `status: active`, last confirmed case **2026-10-02**, SitReps n°136–n°141 day by day with the community / intra-CTE death split); province records — Ituri (1898), North Kivu (5834), Haut-Uélé (16246), Tshopo, Bas-Uélé, South Kivu, Sud Ubangi; health-zone records (Mongbwalu 2611, Rwampara 3339, Bunia 4089, Nyankunde 4901, Butembo 6422, Katwa 7060, Bambu 7646, Nizi 8269, Kyondo 10125, Beni 10648, Damas 10877, Komanda 11535, Lita 12043, Tchomia 13396, Nia-Nia 14247, Musienene 14936, Mandima 15395, Wamba 15683, Kalunguta 18640, Mabalako 19418, Oicha 9780) |
| `data/npi-summaries/npi_summary.json` | National alert funnel 27 Sep–2 Oct (817); **Ituri burial pillar day by day (2693)**; **North Kivu burial pillar (13846)**; laboratory throughput and positivity (3501); contact follow-up with denominators (1835); bed capacity/occupancy and patients outside standard structures (5720); IPC rings — North Kivu (8615), Ituri (13243), Haut-Uélé (19276), Bas-Uélé (20759); NK IPC/provider briefings (14315); risk communication Ituri (10021) and NK (15346); radio (16385); MHPSS (20546); PSEAH (21481, 22060) |
| `data/context-summaries/context_summary.json` | Health-worker/frontline cohort (622); harmonisation and unallocated Ituri treatment-centre deaths (4522, 14650); contact follow-up day by day (5521); points of entry, intercepted bodies and transfer refusals (6320); abscondments (10012); case-management capacity and patients outside standards-compliant structures (13281, 26291); **Ituri post-mortem swab refusals/resistance at the turn of the month (13865)**; **cross-provincial safe-burial performance (15118)**; strike/insecurity effects on IPC and burial (15772, 17105); points of entry traveller volumes (16459); nutrition gap (16776); **death-based ascertainment (18142)**; provincial CFR and "under-notification of less severe forms" (18781); NK community resistance and community-alert notification (19557, 23513); Ituri community-feedback completeness (19911); key messages (21259); South Kivu absent from the alert table (21617); NK security cover (22274); MHPSS coverage (23213); **WHO onset-to-death and late-detection block (24223)**; Haut-Uélé reporting weakness (24967); Tshopo (25570); Bas-Uélé laboratory dependence (26414); **Africa CDC contact-elicitation note (28049)**; WHO safe-burial coverage and Fataki/Mandima failure rates (15118, 32280) |
| `data/pharma-summaries/pharma_summary.json` | Vaccination — Ituri, Bas-Uélé, Tshopo, Sud Ubangi and the WHO national total (7213, 7216); case-management/bed detail (2245, 6749) |
| `data/{context,npi,spread,pharma}-summaries/screened_reports.json` | Newest screened sources: **`2026-10-01_n141_INSP_report.pdf`** (screened 2026-10-05), `2026-10-01_INSP_report.pdf` and `2026-09-30_INSP_report.pdf` (3 Oct), `2026-09-29`/`2026-09-28_INSP_report.pdf` (2 Oct); Africa CDC `2026-10-02_bundibugyo_sitrep.pdf`, `2026-10-01`, `2026-09-29`, `2026-09-27` (all screened **2026-10-06**, i.e. today); **newest AfroWHO is still `2026-09-20_afro_who_reports.pdf`** (external situation report 19, screened 2026-09-23) — **no new WHO external situation report this round** |
| `forecasts/underreporting/2026-09-29.csv`, `reasoning/2026-09-29_underreporting.md` | Previous round (prior, not copied) |

### 1a. Anchor determination and reconciliation

`anchor_date` = the latest date on or before the cutoff on which the DRC series reports a cumulative confirmed case or death count = **2026-10-02**. Anchor values: **8 442 cumulative confirmed cases, 4 080 confirmed deaths** (last row of `DRC_numerical_data_daily.csv`; source INSP SitRep n°141 for the reporting day of 2 October 2026). For the second consecutive round the processed CSV itself carries the anchor day.

**Crude national CFR at the anchor** = 4 080/8 442. 8 442 × 0.48 = 4 052.16; 8 442 × 0.003 = 25.326 → 4 077.486; 8 442 × 0.000298 = 2.516 → 4 080.00, so CFR = **0.483298 = 48.330%** (48.358% at the previous anchor, **−0.03 points** — flat).

**Provincial reconciliation at the anchor (seven provinces, exact).** Published at 2 Oct: Ituri **6 370 / 2 933** (CFR 46.0%), North Kivu **1 657 / 979** (CFR 59.1%, "above the national average"), Haut-Uélé **352 / 146**. Tshopo is 43 + 5 new cases over the window (2 on 28 Sep, 1 on 1 Oct, 2 on 2 Oct) = **48 / 16**; Bas-Uélé **10 / 4**, South Kivu **3 / 1**, Sud Ubangi **2 / 1** (all unchanged, no new case or death).

- cases: 6 370 + 1 657 = 8 027; +352 = 8 379; +48 = 8 427; +10 = 8 437; +3 = 8 440; +2 = **8 442** = national ✔
- deaths: 2 933 + 979 = 3 912; +146 = 4 058; +16 = 4 074; +4 = 4 078; +1 = 4 079; +1 = **4 080** = national ✔

Provincial crude CFRs: Ituri 2 933/6 370 = **46.04%**, North Kivu 979/1 657 = **59.08%**, Haut-Uélé 146/352 = **41.48%**, Tshopo 16/48 = 33.3%, Bas-Uélé 4/10, South Kivu 1/3, Sud Ubangi 1/2. INSP's own headline Ituri share: 6 370/8 442 = **75.46%** against INSP's published 75.5% ✔

**Geographic extent.** The outbreak reached a **64th affected health zone** at the anchor — **Alimbongo (North Kivu)**, 4 confirmed cases including 2 deaths — taking the national count to **64 of 167 health zones (38.3%)** across seven provinces, with Ituri 28/36 (77.8%) and **North Kivu now 17/34 (50.0%)**.

**WHO ↔ INSP reconciliation.** No new WHO external situation report was screened this round; report 19 (data as of 20 September, 7 733 / 3 732) remains the last, and it matched the processed CSV's 20 September row exactly. Africa CDC's daily briefs through 2 October (screened today) corroborate INSP's patient-in-isolation and vaccination figures and are used only as corroboration, never as a primary.

### 1b. Internal validation of the anchor window (27 Sep – 2 Oct, six days) and data-quality defects

Daily national notifications from SitReps n°136–n°141 (`spread_summary` 945):

| Reporting day | new confirmed cases | community deaths (post-mortem swab) | intra-CTE deaths | deaths of the day |
|---|---|---|---|---|
| 27 Sep (n°136) | 49 (Ituri 27, NK 18, HU 4) | 18 | 5 | 23 |
| 28 Sep (n°137) | 55 (Ituri 36, NK 12, HU 5, Tshopo 2) | 17 | 13 | 30 |
| 29 Sep (n°138) | 53 (Ituri 32, NK 17, HU 4) | 22 | 6 | 28 |
| 30 Sep (n°139) | 76 (Ituri 43, NK 31, HU 2) | 28 | 8 (Ituri 6, NK 2) | 36 |
| 1 Oct (n°140) | 76 (Ituri 49, NK 23, HU 3, Tshopo 1) | 19 | 5 (Ituri 4, NK 1) | 24 |
| 2 Oct (n°141) | 66 (NK 33, Ituri 28, HU 3, Tshopo 2) | 22 | 16 | 38 |
| **Total** | **375** | **126** | **53** | **179** |

Arithmetic: cases 49+55 = 104; +53 = 157; +76 = 233; +76 = 309; +66 = **375**, and 8 442 − 8 067 = **375** ✔. Community 18+17 = 35; +22 = 57; +28 = 85; +19 = 104; +22 = **126**; intra-CTE 5+13 = 18; +6 = 24; +8 = 32; +5 = 37; +16 = **53**; 126+53 = **179**, and 4 080 − 3 901 = **179** ✔. Cumulative increments equal the reported daily notifications **to the unit on all six days — no retrospective additions at all, for the sixth consecutive week**.

Provincial case sums close: Ituri 27+36+32+43+49+28 = **215** = 6 370 − 6 155 ✔; NK 18+12+17+31+23+33 = **134** = 1 657 − 1 523 ✔; HU 4+5+4+2+3+3 = **21** = 352 − 331 ✔; Tshopo 2+1+2 = **5** = 48 − 43 ✔. 215+134 = 349; +21 = 370; +5 = **375** ✔
Provincial death sums close: Ituri 2 933 − 2 834 = **99**; NK 979 − 906 = **73**; HU 146 − 139 = **7**; 99+73+7 = **179** ✔

**Independent laboratory cross-check, all six days** (`npi_summary` 3501). National samples/positives: 27 Sep 270/49; 28 Sep 380/55; 29 Sep 328/53; 30 Sep 474/76; 1 Oct 452/76; 2 Oct 323/66. Positives 49+55 = 104; +53 = 157; +76 = 233; +76 = 309; +66 = **375** = the window's national confirmations ✔. Province positives also equal province case increments: Ituri 27+36+32+43+49+28 = **215** ✔; NK 18+12+17+31+23+33 = **134** ✔; HU 4+5+4+2+3+3 = **21** ✔; Tshopo 0+2+0+0+1+2 = **5** ✔.

**Data-quality changes, all favourable this round.** (i) The **blank death cell for 2026-09-16 has been repaired** (3 605). (ii) **Recoveries are usable again**: the 23–25 September mis-parse is gone and the series runs cleanly to **2 213 at 2 October** (26 Sep 2 070; increments 18, 17, 16, 41, 20, 31 = **143**). (iii) The **Ituri burial pillar published figures on all six days** of the window (it missed two days last round), and the **North Kivu burial pillar published alert totals on five of six** days and swab totals on three. **Remaining defects:** INSP still labels the alert table "the six reporting provinces", and `context_summary` 21617 names the absentee at the anchor — **South Kivu transmitted no alert data at all for 2 October**, appearing neither in the provincial alert table nor in the contact-follow-up list; Ituri's community-engagement reporting completeness covered only **eight to nine of its 28 affected health zones (~32%)**; Haut-Uélé reported IPC activities from only **four of its seven affected health zones** on 2 October.

## 2. Frame

- **Country: DRC only.** `spread_summary`'s DRC record is `status: active`, last confirmed case **2026-10-02**; INSP's assessment for 2 October is that active and sustained community transmission continues in **Ituri, North Kivu and Haut-Uélé**, with no confirmed case in Sud Ubangi in the previous 24 hours and a lull in Tshopo.
- **Anchor:** `anchor_date` = **2026-10-02**; anchors **8 442** confirmed cases and **4 080** confirmed deaths.
- No `+1..+4` horizons and no `horizon` / `days_from_anchor` columns: the estimate is for the present state at the anchor.

---

## 3. DRC — deaths

Mechanism: a death enters the confirmed count only if (a) it occurs in a designated treatment/transit centre in an already-confirmed patient, or (b) it is alerted, reached by a burial team, **post-mortem swabbed**, and the swab is positive and reported.

### Signal D1 — where confirmed deaths occur (the pool at risk of being missed) — **clearly worse, North-Kivu-driven**

National, 27 Sep – 2 Oct (table in §1b): community **126**, intra-CTE **53**, total **179** → community share **126/179 = 70.39%** (179 × 0.70 = 125.3; 0.7/179 = 0.0039 → 0.70391).

Series to date: 69.0% (3–5 Aug) → 58.2% (12–15 Aug) → 58.4% (16–22 Aug) → 60.7% (23–30 Aug) → 76.0% (31 Aug–5 Sep) → 68.3% (7–12 Sep) → 61.2% (13–19 Sep) → 62.9% (20–26 Sep) → **70.4%**. **+7.5 points**, the worst value since the early-September peak.

**Province decomposition shows the rise is entirely North Kivu's.**

- **Ituri**: splits published on all six days — community 10, 9, 13, 11, 12, 5 and intra-CTE 4, 11, 4, 6, 4, 10. Community 10+9 = 19; +13 = 32; +11 = 43; +12 = 55; +5 = **60**; intra-CTE 4+11 = 15; +4 = 19; +6 = 25; +4 = 29; +10 = **39**; 60+39 = **99** = the province's death increment ✔. Community share **60/99 = 60.61%** (60.71% last window) — **flat**.
- **North Kivu**: splits published on all six days — community 7, 7, 8, 17, 7, 16 = **62**; intra-CTE 1, 1, 1, 2, 1, 5 = **11**; total **73** = the province's death increment ✔. Community share **62/73 = 84.93%**, against 68.97% last round (which rested on only four published days). NK also carried **73 of the window's 179 deaths (40.8%)**, up from 56 of 202 (27.7%).
- **Haut-Uélé**: +7 deaths, of which at least 3 intra-CTE (1 on 28 Sep, 1 on 29 Sep, 1 on 2 Oct).

**WHO's independent measure was not refreshed** (last: 14–20 Sep, community deaths 193 → 136, community share 68.0% → 61.3%, Ituri's contribution 58.8% and North Kivu's 33.8%). The INSP data now contradict the direction of that last WHO reading, which is why D1 is scored adverse.

**The WHO facility split is retained** (labelled: single stated figure, week of 20–26 July, `context_summary` 24223-adjacent block, **still not refreshed after ~10 weeks**): "community deaths include all deaths occurring outside designated treatment facilities even though **approximately 30% of them occur in non-designated health facilities rather than in the community**". Corroboration at the anchor: North Kivu on 2 October had **364 hospitalised patients of whom 261 in standards-compliant structures**, i.e. **103/364 = 28.3% managed outside standard structures** (29.2% on 1 Oct, 28.9% on 30 Sep) — down from 32.0% last round and 42.0% the round before, so the non-designated-facility stratum is real and still narrowing.

### Signal D2 — post-mortem swab coverage of death alerts — **Ituri down, North Kivu still near-complete, Haut-Uélé newly measurable**

**Ituri burial pillar** (`npi_summary` 2693; published on **all six** days):

| Date | death alerts | safe burials | swabs | swabs/alerts | failures noted |
|---|---|---|---|---|---|
| 27 Sep | 87 | 60 | 59 | 67.82% | 19 bodies not swabbed |
| 28 Sep | 82 (8 carried) | 58 (70.7%) | 58 | 70.73% | 19 bodies not swabbed |
| 29 Sep | 82 (5 carried) | 60 (73.2%) | 55 | 67.07% | 15 unswabbed — lack of inputs/teams at Mandima, family refusals |
| 30 Sep | 76 (5 carried) | 54 (71.1%) | 55 | 72.37% | unswabbed bodies, same causes |
| 1 Oct | 92 (4 carried) | 57 (62.0%) | 63 | 68.48% | **27 bodies unswabbed** — worst single day of the outbreak in the repo |
| 2 Oct | 69 (8 carried) | 49 (71.0%) | 38 | 55.07% | 10 unswabbed; resistance at Bambu, Rwampara, Mangala, Fataki; burial teams lacked transport |

Window arithmetic: alerts 87+82 = 169; +82 = 251; +76 = 327; +92 = 419; +69 = **488**. Swabs 59+58 = 117; +55 = 172; +55 = 227; +63 = 290; +38 = **328**. **328/488 = 67.21%** (488 × 0.67 = 326.96; 1.04/488 = 0.00213 → 0.67213), against 309/443 = 69.75% for 20–26 Sep — **down 2.5 points**. Burials 60+58+60+54+57+49 = **338**; 338/488 = **69.26%** (488 × 0.69 = 336.72; 1.28/488 = 0.00262), down from 72.69%.

Historical Ituri swab series: 68.2% → 65.9% → 63.1% → 71.4% → 58.6% → 66.9% → 70.4% → 69.75% → **67.21%**. Nine-window mean: previous eight-window sum 534.25 + 67.21 = 601.46; /9 = **66.83%**. Two-window (13-day) view: **(309+328)/(443+488) = 637/931 = 68.42%** (931 × 0.684 = 636.8; 0.2/931 = 0.000215).

Directly measured stratum gradient (**12 August, still the only day INSP splits burial completion by setting**): households 43 of 59 = 72.9%, non-designated health facilities 7 of 8 = 87.5%, treatment centres 20 of 21 = 95.2% (facility/household ratio 87.5/72.9 = **1.200**); on 14 August the 69 swabs were 64 in households and 5 in health-care establishments, so ~88% of non-ETC alerts are household deaths. Solving overall coverage `q` into strata with that mix and gradient: `0.88·h + 0.12·(1.20h) = q → h = q/1.024`.

- at q = 0.6721: **h = 0.656348** (1.024 × 0.656348 = 0.672100 ✔), facility = 1.20 × 0.656348 = **0.787618**
- at q = 0.684210: **h = 0.668173** (1.024 × 0.668173 = 0.684209 ✔), facility = **0.801808**

**North Kivu remains at near-complete post-mortem swabbing** (`npi_summary` 13846): 27 Sep 39 burials (no alert/swab totals); 28 Sep 38 burials of 56 alerts (no swab total); 29 Sep 47 alerts, 61 burials, **45 swabbed**; 30 Sep 45 alerts, 33 burials, **43 swabbed (95.6%)**; 1 Oct not published; 2 Oct **51 alerts, all 51 burials carried out (100%) and 51 bodies swabbed**. Window swab ratio on the three days with both figures: (45+43+51)/(47+45+51) = **139/143 = 97.20%**, against 300/305 = 98.36% — down 1.2 points but still the best in the country, and 100% on the anchor day itself. NK death alerts remain structurally easier to swab because they are dominated by facility deaths (**37 of 49 alerts on 12 Aug, 75.5%, in health-care establishments; 37 : 8 of non-ETC alerts = 82.2%** — still the only measured split).

**Haut-Uélé now has a usable burial series** (`npi_summary` 19276): 28 Sep 5 alerts / 2 burials / 2 swabs; 29 Sep 5 / 3 / 3 (two failures at Boma Mangbetu); 30 Sep 6 / 5 / 5; 1 Oct 6 / 5 / 5; 2 Oct 7 / 6 / 6. Alerts 5+5 = 10; +6 = 16; +6 = 22; +7 = **29**; swabs 2+3 = 5; +5 = 10; +5 = 15; +6 = **21**; **21/29 = 72.4%** — better than Ituri. `context_summary` 15118 confirms the cross-provincial ordering on the anchor day: **North Kivu 51 of 51 alerts (100%) with 51 swabs, Haut-Uélé 6 of 7 (85.7%) with 6 swabs, Ituri 49 of 69 (71.0%) with 38 swabs**, Bas-Uélé 2 of 3.

**WHO's national burial measure is unchanged and now stale** (14–20 Sep: safe-burial coverage **86.5%**, 1 176 burials on 1 359 alerts, 176 alerts without a safe burial, **Fataki 53.7% and Mandima 4.3% failure rates**, insecurity constraining Mandima).

**Coverage caveat that keeps the interval wide:** no burial-pillar health-zone reporting-completeness figure newer than **10 of Ituri's 29 health zones (34%) on 7 August** appears in the repo. The swab ratios are internally consistent but may come from the better-performing reporting minority.

### Signal D3 — deaths that never generate an alert — **mixed, net roughly neutral**

- Burial-pillar **alert reporting rate of 40% (11 of 25)** in Ituri, 15 July — still the only such measurement in the repo.
- Mongbwalu retrospective (18 May): 256 patient records for 1 Apr – 14 May found 57 hospital deaths, while a meeting with five health-area nurses **surfaced a further 45 community deaths never notified** → 45/102 = **44.1% invisible at outbreak start**. This remains the anchor for how bad the earliest, most heavily weighted period was.
- **National alert funnel** (`npi_summary` 817):

| Day | alerts | verified | validated suspected | investigated | transferred |
|---|---|---|---|---|---|
| 27 Sep | 1 812 | 1 779 (98.2%) | 283 | 283 (100%) | 115 |
| 28 Sep | 2 621 | 2 539 (96.9%) | 420 | 416 (99.0%) | 241 |
| 29 Sep | 1 971 | 1 971 (100%) | 334 | 334 (100%) | 218 |
| 30 Sep | 2 688 | 1 556 (57.9%) | 425 | 407 (95.8%) | 213 |
| 1 Oct | 2 402 | 2 393 (99.6%) | 514 | 514 (100%) | 255 |
| 2 Oct | 2 493 | 2 492 (99.9%) | 405 | 405 (100%) | 207 |
| **Total** | **13 987** | **12 730 (91.01%)** | **2 381** | **2 359 (99.08%)** | **1 249 (52.46%)** |

Arithmetic: alerts 1 812+2 621 = 4 433; +1 971 = 6 404; +2 688 = 9 092; +2 402 = 11 494; +2 493 = **13 987**. Verified 1 779+2 539 = 4 318; +1 971 = 6 289; +1 556 = 7 845; +2 393 = 10 238; +2 492 = **12 730**; 12 730/13 987 = 0.910131. Validated 283+420 = 703; +334 = 1 037; +425 = 1 462; +514 = 1 976; +405 = **2 381**. Investigated 283+416 = 699; +334 = 1 033; +407 = 1 440; +514 = 1 954; +405 = **2 359**; 2 359/2 381 = 0.990760. Transferred 115+241 = 356; +218 = 574; +213 = 787; +255 = 1 042; +207 = **1 249**; 1 249/2 381 = 0.524570.

Read: **alert volume rose 2 111.7 → 2 331.2/day (+10.4%)**; **validated-suspect investigation 96.95% → 99.08%**; **transfer ratio 49.53% → 52.46%**. Headline verification fell 96.50% → 91.01%, but the fall is **entirely the single 30 September reading of 57.9%** — excluding that day, (12 730 − 1 556)/(13 987 − 2 688) = 11 174/11 299 = **98.89%**. I treat 30 September as a reporting artefact, not a collapse, and therefore score the funnel **positive on balance**.
- **Ituri's death-alert base relative to its deaths kept widening.** Death alerts 488/6 = **81.3/day** against 88.6/day (−8.2%), while Ituri's confirmed deaths fell from 18.7/day to **16.5/day (−11.8%)**: **4.93 death alerts per confirmed death, up from 4.74**.
- **A new, direct community-detection deficit in North Kivu** (`context_summary` 23513): only **277 of the 650 expected community alerts (42.6%) were notified on 30 September, 256 (39.4%) on 1 October and 466 (71.7%) on 2 October**. On most days the province notifies well under half of the community alerts its own planning expects — a mechanism by which household deaths never reach the burial pillar at all. Ituri's community-engagement reporting covers only **eight to nine of 28 health zones (~32%)**, with 94, 85 and 106 of its daily community alerts concerning deaths.
- **WHO's two unrefreshed warnings stand**: alert-investigation performance 98–100% in North Kivu, Tshopo and Haut-Uélé against only **67% in Ituri** (23 August), and **only 35.0% of investigated suspected cases isolated and transferred within 24 hours, down from 50.4%** (20 September). INSP's headline percentages are of *validated suspected cases*, a much narrower denominator than all alerts.
- Refusal / insecurity / leakage drag at the anchor: **27 unswabbed Ituri bodies on 1 October and 19 on each of 27 and 28 September**; **resistance at Bambu, Rwampara, Mangala and Fataki** and burial teams lacking transport on 2 October; **a strike of the Bunia teams on 2 October** explicitly cited by INSP as the cause of insufficient ring opening in the provincial capital; **IPC and safe-burial activities suspended at Nizi for insecurity on 28 September**; transport shortages for IPC and burial teams at **Kilo, Nia-Nia, Mandima, Damas and Fataki** (2 Oct); a validated live suspect **refused transfer at the Mankoko 2 point of control (Mambasa) on 2 October** (6 of 7 Ituri point-of-entry alerts transferred, 85.7%); NK security escorts still needed — covering two burials and three Katwa swabs on 30 September and **restoring order at the Beni general referral hospital morgue on 1 October**; a refusal of decontamination at Katwa (2 Oct).
- Counterweights: **Ituri ring opening 44.26% → 55.40%** (118 of 213: 23/37, 14/33, 19/34, 23/41, 18/29, 21/39 — opened 23+14 = 37; +19 = 56; +23 = 79; +18 = 97; +21 = **118**; expected 37+33 = 70; +34 = 104; +41 = 145; +29 = 174; +39 = **213**); **Haut-Uélé ring opening 33.3% → 80.0%** (12 of 15) with 86–100% household decontamination; Ituri household decontamination 70.3–97.5%; **NK patients outside standards-compliant structures 32.0% → 28.3%**.

Adopted `P(alert raised & reached | true household Ebola death)` in Ituri = **0.89** (held for a sixth round): the improved alert-per-death ratio, the near-perfect investigation rate and the large ring-opening gain are offset by WHO's unrefreshed 67% Ituri alert-investigation finding, the 27 unswabbed bodies of 1 October, the Bunia strike and the Nizi suspension. For non-designated facility deaths, `P(alert) = 0.95` (unchanged).

### Combining (DRC deaths) — arithmetic

Strata: ETC (`e`), non-designated facility (`f`), household (`c`), true shares summing to 1, stratum ascertainments `a_e`, `a_f`, `a_c`. The observed confirmed share of stratum *i* is `a_i x_i / S` with `S = Σ a_j x_j` the overall ascertainment, so `x_i = (observed_i / a_i)·S` and `Σ x_i = 1` gives **`S = 1 / Σ (observed_i / a_i)`**.

**Ituri — basis A (latest window: community share 0.6061, swab coverage 0.6721).** `a_e = 0.98`, `a_f = 0.95 × 0.787618 = 0.748237`, `a_c = 0.89 × 0.656348 = 0.584150`; observed shares `e = 0.3939`, `f = 0.6061 × 0.30 = 0.181830`, `c = 0.6061 × 0.70 = 0.424270`:

- `0.3939/0.98 = 0.401939`
- `0.181830/0.748237 = 0.242984`
- `0.424270/0.584150 = 0.726304`
- sum = 1.371227 → **S = 1/1.371227 = 0.729274**

Sensitivity to the contested WHO facility split (all 0.6061 treated as household): `0.401939 + 0.6061/0.584150 = 0.401939 + 1.037576 = 1.439515` → **S = 0.694678**. Midpoint (0.729274, 0.694678) = 0.711976 → **basis A gives a_Ituri = 0.712**.

**Ituri — basis B (13-day window: community share (68+60)/(112+99) = 128/211 = 0.606635, swab coverage 637/931 = 0.684210).** `a_f = 0.95 × 0.801808 = 0.761718`, `a_c = 0.89 × 0.668173 = 0.594674`; observed shares `e = 0.393365`, `f = 0.181991`, `c = 0.424645`:

- `0.393365/0.98 = 0.401393`
- `0.181991/0.761718 = 0.238920`
- `0.424645/0.594674 = 0.714078`
- sum = 1.354391 → **S = 0.738340**; no-split variant `0.401393 + 0.606635/0.594674 = 0.401393 + 1.020113 = 1.421506` → **S = 0.703550**. Midpoint = 0.720945 → **basis B gives a_Ituri = 0.721**.

Two-basis midpoint = (0.712 + 0.721)/2 = **0.7165**, against 0.7325 last round: **the current-period Ituri picture deteriorated by 1.6 points**, driven by the swab-coverage fall.

**Adopted `a_Ituri = 0.679`, far below the current-period 0.7165.** Rationale: the estimand is the **cumulative** undercount, and the last six days contributed only 99 of Ituri's 2 933 confirmed deaths (**3.4%**) while the last thirteen contributed 230 (**7.8%**); a cumulative rate is a death-weighted average of period-specific rates and cannot jump to the latest window's value. Explicit death-weighted update from the prior round's cumulative estimate (0.678 through 26 September on 2 834 deaths) with the new period at basis A (0.712 on 99 deaths):

`a_Ituri(2 Oct) = (2 834 × 0.678 + 99 × 0.712)/2 933 = (1 921.452 + 70.488)/2 933 = 1 991.940/2 933 = 0.679147` → **0.679**.

Note that this rises by 0.001 even though the current-period value fell, because 0.712 still exceeds the cumulative 0.678 — the correct behaviour for a cumulative estimand. The early outbreak was demonstrably worse than any measured window (Mongbwalu, 18 May: 45 of 102 deaths, 44.1%, never notified; burial-pillar alert reporting 40% in July), which is why the cumulative value stays ~0.038 below the current-period value.

**North Kivu.** Observed composition on the six published days: community 0.849315 (62/73), CTE 0.150685. Because ~82.2% of NK's non-CTE death alerts arise in health-care establishments (37 : 8 on 12 Aug), corroborated by 28.3% of its patients being cared for outside standard structures, split `f = 0.849315 × 0.822 = 0.698137`, `c = 0.849315 × 0.178 = 0.151178`, `e = 0.150685` (sum = 1.000000 ✔). With `a_e = 0.98`, `a_f = 0.97 × 0.9720 = 0.942840`, `a_c = 0.80 × 0.9720 = 0.777600` (the 0.9720 being the measured 97.20% swab coverage):

- `0.150685/0.98 = 0.153760`
- `0.698137/0.942840 = 0.740461`
- `0.151178/0.777600 = 0.194415`
- sum = 1.088636 → S = **0.918580**

Discounted to **a_NK = 0.89** (prior 0.90) for: the **community-death share jumping 68.97% → 84.93%** on a full six days of data (the prior round's 68.97% rested on four days); NK now carrying **40.8% of national confirmed deaths**; **community-alert notification at only 39.4–71.7% of expectation**; **testing volume down 18.5% with positivity up 5.7 points while incidence rose** (§C3); household decontamination at 14.3–28.6% with **no IPC kit provided to any case household on 28, 29 Sep or 2 Oct**; ring opening 76.28% → 71.96%; contact follow-up falling to **60.2% on the anchor day** (8 793/14 595), the worst province; continued need for security escorts and order to be restored at the Beni hospital morgue. Counterweights: swab coverage still **97.20%** with **100% on the anchor day**, and patients outside standard structures 32.0% → **28.3%**.

**Haut-Uélé: 0.65** (prior 0.63). Improving markedly: **ring opening 33.3% → 80.0% (12 of 15)**, households decontaminated 86–100%, all concerned health-care establishments decontaminated, the **first usable burial series (21 swabs on 29 alerts, 72.4%)**, contact follow-up 77.6–87.0%, cases 331 → 352 and deaths 139 → 146 with CFR easing 42.0% → **41.5%**, the Isiro laboratory returning 21 positives on 108 samples, 15 health-care establishments supervised and 64 providers briefed (2 Oct), and the Pawa, Isiro and Wamba general referral hospitals receiving IPC support. Still weak: **Pawa and Wamba have no standards-compliant treatment centre**; weak data reporting from Pawa and Boma Mangbetu; only four of seven health zones reported IPC on 2 October; two swab failures at Boma Mangbetu.

**Tshopo: 0.59** (prior 0.58). Improving: contact follow-up 83.2–87.3%; all 18 health establishments followed in six health zones monitored on 2 October with 186 providers briefed; integrated training of 150 frontline providers of Makiso-Kisangani's private establishments completed; point-of-entry reporting completeness **100% (18 of 18)** on 2 October; the Meteo treatment centre extended to 30 beds and the Bafwasende centre and Kongakonga isolation unit under construction. Against: the Makiso-Kisangani incinerator still broken; IPC input shortages; the ERVEBO stock exhausted in the province.

**Bas-Uélé: 0.50** (prior 0.49). Improving: the **Buta laboratory analysed samples locally on 2 October** (7 samples) after sending 18 to Isiro on 1 October; vaccination reached **1 147** with compassionate vaccination started at Aketi (1 Oct) and Viadana (2 Oct); bodies swabbed on four of six days. Against: the province **still has neither a standards-compliant treatment centre nor an ambulance**, named by INSP as a major operational challenge on 30 September, 1 and 2 October, with **16 suspected patients** held in non-compliant structures; burial failures at Koteli (29 Sep) and in the Triangle health area of Buta (2 Oct); several days with no safe burial carried out at all.

**South Kivu: 0.78** (unchanged). Record `status: ended`, no case since 29 May; **transmitted no alert data at all on the anchor day**.

**Sud Ubangi: 0.47** (prior 0.46). Two cases, one death, none new; contact follow-up 93.9% on 28–30 September, then 87.2% and 77.3% on a base of 39–44 contacts.

| Province | reported deaths R | ascertainment a | implied true T = R/a |
|---|---|---|---|
| Ituri | 2 933 | 0.679 | 4 319.59 |
| North Kivu | 979 | 0.89 | 1 100.00 |
| Haut-Uélé | 146 | 0.65 | 224.62 |
| Tshopo | 16 | 0.59 | 27.12 |
| Bas-Uélé | 4 | 0.50 | 8.00 |
| South Kivu | 1 | 0.78 | 1.28 |
| Sud Ubangi | 1 | 0.47 | 2.13 |
| **Total** | **4 080** | — | **5 682.73** |

Arithmetic: 2 933/0.679 — 0.679 × 4 300 = 2 919.70, remainder 13.30/0.679 = 19.588 → **4 319.59**; 979/0.89 = **1 100.00** exactly (0.89 × 1 100 = 979); 146/0.65 = **224.615** (0.65 × 224 = 145.60; 0.40/0.65 = 0.615); 16/0.59 = **27.119**; 4/0.50 = **8.000**; 1/0.78 = **1.282**; 1/0.47 = **2.128**. Sum 4 319.59+1 100.00 = 5 419.59; +224.615 = 5 644.205; +27.119 = 5 671.324; +8.000 = 5 679.324; +1.282 = 5 680.606; +2.128 = **5 682.734**.

National death reporting rate = 4 080/5 682.734 = **0.717965** (5 682.734 × 0.7179 = 4 079.63; remainder 0.37/5 682.734 = 0.000065) → factor 1.39. Tempered to a median of **0.705** because:

1. `a_Ituri` rests on assumed stratum ascertainments and on WHO's single-stated 30% facility figure, now **about ten weeks old and unrefreshed**;
2. **WHO measures Ituri's alert-investigation performance at only 67%** (23 August) against INSP's headline ~99% of validated suspects, and that figure has still not been refreshed;
3. **WHO finds only 35.0% of investigated suspected cases isolated and transferred within 24 hours** (20 September), unrefreshed — even read as mostly a delay signal, it means the system loses sight of people it has itself validated;
4. **408 confirmed deaths that occurred in Ituri treatment centres were still "to be allocated" by health zone on 8 September**, the last figure in the repo — 408/2 933 = **13.9%** of the province's confirmed deaths cannot be attributed to a zone, and the figure is now **24 days stale**;
5. the national **community-death share rose 62.9% → 70.4%**, Ituri's **swab coverage fell 69.75% → 67.21%** and its burial coverage 72.69% → **69.26%**, with **27 bodies unswabbed on 1 October**, a **strike of the Bunia teams on 2 October** and **IPC/safe-burial activities suspended at Nizi for insecurity on 28 September**;
6. **North Kivu notified only 39.4–71.7% of its expected community alerts** and its community-death share jumped 16 points on a fuller denominator, so the province that carries the model's highest ascertainment is the one whose newest evidence is most adverse;
7. the cumulative-vs-current mismatch — the last six days contributed 179 of 4 080 deaths (**4.4%**) and the last thirteen 381 (**9.3%**), so ~91–96% of the cumulative count comes from earlier, worse-ascertained periods;
8. national testing narrowed (§C3): **−10.5% volume with positivity +3.2 points**, which reduces confidence that the post-mortem swab pipeline is capturing all the bodies it reaches.

Offsetting considerations that stop the tempering going deeper: **validated-suspect investigation 99.08%** and verification 98.89% excluding the 30 September artefact; **transfer ratio 49.5% → 52.5%**; **North Kivu post-mortem swabbing at 97.20% and 100% on the anchor day**; **Ituri ring opening 44.3% → 55.4% and Haut-Uélé 33.3% → 80.0%**; the **Ituri burial pillar reported on all six days** (it missed two last round) and recoveries and the 16 September death cell were repaired; and the continuing **geographic redistribution toward the better-ascertained province** — North Kivu's share of cumulative confirmed deaths rose 906/3 901 = 23.22% → **979/4 080 = 23.99%**. Because NK's death ascertainment (0.89) is far higher than Ituri's (0.679), that drift raises the national blend.

The tempering haircut is 0.7180 − 0.705 = **0.013**, marginally deeper than last round's 0.0102, because the model moved up only 0.002 while the newest flow measures are net adverse.

**Adopted DRC deaths: `reporting_rate` median 0.705** (factor 1.42), 90% **[0.538, 0.856]**.

**Interval construction.** The 90% bounds are stressed-input corners of the same estimator, adjusted for the cumulative estimand:

- **hi90 0.856** — best case: Ituri community share at 0.48 (below the window mean of 60.6% but above the best published day, 2 Oct at 5/15 = 33.3%) so `e = 0.52`, `f = 0.144`, `c = 0.336`; swab coverage 0.82 (above the window's best day, 72.4% on 30 Sep, reflecting North Kivu's and Haut-Uélé's demonstrated attainability) → `h = 0.82/1.024 = 0.800781`, facility = 0.960938; `a_c = 0.95 × 0.800781 = 0.760742`, `a_f = 0.97 × 0.960938 = 0.932110`, `a_e = 0.98`: `0.530612 + 0.154488 + 0.441675 = 1.126775` → a_Ituri = 0.887487. With NK 0.97, HU 0.80, Tshopo 0.74, Bas-Uélé 0.67, SK 0.90, Sud Ubangi 0.66: T = 3 304.83 + 1 009.28 + 182.50 + 21.62 + 5.97 + 1.11 + 1.52 = 4 526.83, r = 4 080/4 526.83 = **0.9013** → hi90 set at **0.856** (haircut ×0.950, slightly deeper than last round's ×0.953) because it compounds the best value of every input while ~96% of the cumulative deaths come from earlier, demonstrably worse periods, and because this round's flow news is adverse.
- **lo90 0.538** — worst case, computed two ways. (i) Using the window's **worst day** (2 Oct: swab coverage 38/69 = 55.07%, a day INSP attributes partly to the Bunia strike) with Ituri's observed community-share high **0.765** (29 Sep, 13/17) and no facility split: `h = 0.5507/1.024 = 0.537793`, `a_c = 0.75 × 0.537793 = 0.403345`, `a_e = 0.95`: `0.235/0.95 = 0.247368`, `0.765/0.403345 = 1.896667`, sum 2.144035 → a_Ituri = 0.466411; with NK 0.78, HU 0.46, Tshopo 0.40, BU 0.33, SK 0.62, SU 0.32: T = 6 288.43 + 1 255.13 + 317.39 + 40.00 + 12.12 + 1.61 + 3.13 = 7 917.81, r = **0.5153**. (ii) Using the window's **second-worst day** (29 Sep: 55/82 = 67.07%) on the same other assumptions: `h = 0.654980`, `a_c = 0.491235`, `0.247368 + 1.557293 = 1.804661` → a_Ituri = 0.554122; T = 5 293.05 + 1 629.38 = 6 922.43, r = **0.5894**. Midpoint of the two corners = 0.5524. **lo90 is set at 0.538**, just below that midpoint: variant (i) over-states the pessimism because it treats a single strike-affected day as a permanent regime, while variant (ii) under-states it because the earliest phase of the outbreak is documented as far worse than anything measured since (Mongbwalu, 18 May: 44.1% of deaths never notified; Ituri burial-pillar alert reporting 40% in July) and ~96% of cumulative deaths occurred before this window.

The interval width is essentially unchanged from last round ([0.540, 0.858] on 0.706; now [0.538, 0.856] on 0.705): the Ituri burial pillar's return to full daily reporting and the repaired recoveries series narrow the data-quality uncertainty, but the 16-point jump in North Kivu's community-death share, the 30 September verification anomaly and the continued staleness of every WHO structural figure offset that gain exactly.

**Intermediate quantiles** are a Gaussian shape mapped onto the two half-widths `L = 0.705 − 0.538 = 0.167` and `U = 0.856 − 0.705 = 0.151`. The fraction of the 90% half-width at each percentile is `z_p/z_0.05` with `z_0.05 = 1.6449`:

| percentile | 10th | 15th | 20th | 25th | 30th | 35th | 40th | 45th |
|---|---|---|---|---|---|---|---|---|
| `z` | 1.2816 | 1.0364 | 0.8416 | 0.6745 | 0.5244 | 0.3853 | 0.2533 | 0.1257 |
| fraction | 0.77914 | 0.63007 | 0.51164 | **0.41005** | 0.31880 | 0.23424 | 0.15399 | 0.07642 |

(The 25th-percentile fraction **0.41005** reproduces the "0.410 shape rule" used in all ten previous rounds for `lo50`/`hi50`, so the method is unchanged and merely extended to the finer grid.)

Deaths `reporting_rate`, lower side (`median − fraction × 0.167`):
`lo80 = 0.705 − 0.77914×0.167 = 0.705 − 0.130116 = 0.575`; `lo70 = 0.705 − 0.105222 = 0.600`; `lo60 = 0.705 − 0.085444 = 0.620`; `lo50 = 0.705 − 0.068478 = 0.637`; `lo40 = 0.705 − 0.053240 = 0.652`; `lo30 = 0.705 − 0.039118 = 0.666`; `lo20 = 0.705 − 0.025716 = 0.679`; `lo10 = 0.705 − 0.012762 = 0.692`.
Upper side (`median + fraction × 0.151`): `hi10 = 0.705 + 0.011539 = 0.717`; `hi20 = 0.705 + 0.023252 = 0.728`; `hi30 = 0.705 + 0.035370 = 0.740`; `hi40 = 0.705 + 0.048139 = 0.753`; `hi50 = 0.705 + 0.061918 = 0.767`; `hi60 = 0.705 + 0.077258 = 0.782`; `hi70 = 0.705 + 0.095141 = 0.800`; `hi80 = 0.705 + 0.117650 = 0.823`.

**Implied true deaths (context only):** median **5 787** (4 080/0.705 = 5 787.2); 50% 5 319–6 405 (4 080/0.767 = 5 319.4; 4 080/0.637 = 6 405.0); 90% 4 766–7 584 (4 080/0.856 = 4 766.4; 4 080/0.538 = 7 583.6).

## 4. DRC — cases

### Signal C1 — apparent CFR vs a repo-derived expected CFR

Observed crude CFR across the window: 48.35% (27 Sep) → 48.39% (28) → 48.42% (29) → 48.41% (30) → 48.26% (1 Oct) → **48.330% at the anchor** (4 080/8 442). Essentially flat, **−0.03 points** from the previous anchor's 48.358%. WHO (`context_summary` 24223) continues to attribute the level to late detection, not increased severity — "delayed case detection and delayed access to specialised treatment remain major contributors to mortality; recent analyses indicate a **median interval of eight days from symptom onset to death, with almost half of deaths occurring within the first week of illness**". INSP calls the high lethality compatible with "late detection of cases and **under-notification of less severe forms**". Direction: an elevated apparent CFR ⇒ the mild/moderate tail of cases is missing.

**Allowance for deaths not yet occurred or reported.** The estimand is cases by onset and deaths by date of death, so a rising cohort of recent cases whose deaths lie in the future would *deflate* the observed CFR, not inflate it — the bias runs the wrong way to explain a 48% CFR. With the median onset-to-death interval at eight days and national incidence roughly flat (375 cases in six days vs 395 in seven), the censoring correction to the observed CFR is small and negative; it is absorbed inside the wide expected-CFR band below rather than applied as a point adjustment.

**Benchmark (labelled: in-repo derived, uncertain; not an external literature value).** No external or historical BDBV CFR band appears anywhere in this repo — WHO states only that this is the largest BDBV outbreak ever recorded — so none is used. The expected-true-CFR band is built from the best-ascertained in-repo observations, each of which is itself an *upper* bound on the true CFR (each population also misses mild cases), except Uganda's closed count and the frontline-worker cohort which are *lower* anchors:

| In-repo anchor | value at the anchor | movement since last round |
|---|---|---|
| **Uganda, final (closed count)** | 2/20 = **10.0%** confirmed-only; 3/21 = **14.3%** with WHO's probable | unchanged — **floor** |
| **Africa CDC frontline/health-worker cohort, DRC** | 49 deaths / 266 infections = **18.42%** (49/254 = 19.29% on 24–29 Sep) | **new as an explicit anchor**; 254 → 266 infections 29 Sep → 1 Oct, deaths unchanged at 49. Africa CDC states frontline health-worker deaths "require reconciliation", so the numerator is probably incomplete — treated as a soft lower anchor |
| **Damas HZ (Ituri)** | 9/40 = **22.50%** | unchanged |
| **Bambu HZ (Ituri)** | 46/203 = **22.66%** | 22.89% → 22.66% ↓ |
| INSP 2–4 Jul, 392 recorded deaths | in-hospital case fatality **24.4%** vs community 31.9% | unchanged (stale) |
| **National in-facility resolved outcomes (27 Sep–2 Oct)** | 53 intra-CTE deaths vs 143 recoveries → **27.04%** | 31.70% → 27.04% ↓↓ (largest move of the set) |
| **WHO health-worker cohort** | 167 infections, 47 deaths = **28.14%** | unchanged — **not refreshed** |
| **Nyankunde HZ (Ituri)** | 37/130 = **28.46%** | 28.35% → 28.46% ↑ |
| **Bunia HZ (Ituri)** | 574/1 759 = **32.63%** | 32.00% → 32.63% ↑ |
| **Tchomia HZ (Ituri)** | 25/76 = **32.89%** | unchanged |
| **Rwampara HZ (Ituri)** | 376/1 104 = **34.06%** | 33.67% → 34.06% ↑ |
| **Kalunguta HZ (North Kivu)** | 21/59 = **35.59%** | 31.37% → 35.59% ↑ |
| **Nizi HZ (Ituri)** | 281/784 = **35.84%** | 35.93% → 35.84% ~ |
| **Mabalako HZ (North Kivu)** | 15/41 = **36.59%** | 35.48% → 36.59% ↑ |
| **Wamba HZ (Haut-Uélé)** | 42/114 = **36.84%** | 36.70% → 36.84% ~ |
| North Kivu intra-CTE mortality | **42%** (third week of August; **still not refreshed**) | unchanged |
| **Mongbwalu HZ (index zone)** | 333/706 = **47.17%** | 46.77% → 47.17% ↑ |
| Haut-Uélé in-hospital lethality | Pawa **82.4%**, Isiro **51%** (stale) | unchanged — extreme upper end |

Arithmetic for the moved/new anchors: 49/266 = 0.184211; 46/203 = 0.226601; 37/130 = 0.284615; 574/1 759 = 0.326322 (1 759 × 0.326 = 573.43; 0.57/1 759 = 0.000324); 376/1 104 = 0.340580; 21/59 = 0.355932; 281/784 = 0.358418; 15/41 = 0.365854; 42/114 = 0.368421; 333/706 = 0.471671. National in-facility resolved: intra-CTE deaths 27 Sep–2 Oct = 5+13+6+8+5+16 = **53**; recoveries 2 213 (2 Oct) − 2 070 (26 Sep) = **143**; 53/(53+143) = 53/196 = **0.270408**.

**Adopted expected-true-CFR band 0.195–0.335, central 0.252** (from 0.200–0.335, central 0.255).
- The **lower bound returns to 0.195** because two independent anchors moved down into that region: the national **in-facility resolved CFR fell 31.70% → 27.04%** (the best-measured single move of the round, on 196 resolved outcomes), and Africa CDC's **frontline/health-worker cohort now implies 18.42%** on a DRC-only denominator; Bambu also edged down to 22.66%.
- The **centre falls 0.255 → 0.252**. The downward moves are large and well-measured (in-facility resolved −4.66 points; the frontline cohort); the upward moves are concentrated in **small North Kivu zones (Kalunguta +4.22, Mabalako +1.11)** whose case counts are dominated by post-mortem-swab confirmations and which are therefore strongly biased *upward* as CFR estimators, plus small drifts in Bunia (+0.63), Mongbwalu (+0.40), Rwampara (+0.39), Nyankunde (+0.11) and Wamba (+0.14). Net: a small downward nudge of 0.003.
- The upper bound is unchanged at 0.335; the best-ascertained large Ituri zones (Rwampara 34.06%, Nizi 35.84%) sit just at or below it.

Arithmetic, from `C_rep/C_true = (D_rep/D_true) × (CFR_true/CFR_obs)` with `CFR_obs = 4 080/8 442 = 0.483298`:

- central: `0.252/0.483298 = 0.521417` (check: 0.483298 × 0.52 = 0.251315; 0.483298 × 0.001417 = 0.000685; sum 0.252000 ✔); `r_C = 0.705 × 0.521417 = **0.367599**` (factor 2.72)
- `CFR_true 0.335, r_D 0.856` → `0.693152 × 0.856 = 0.593338`
- `CFR_true 0.195, r_D 0.538` → `0.403477 × 0.538 = 0.217071`

Upper bound on the bias, for context: among **resolved** confirmed cases only (2 October: 4 080 deaths, 2 213 recoveries) the apparent CFR = 4 080/6 293 = **64.83%** (65.95% last round); this is inflated by right-censoring, so the cumulative 48.33% is used as the central observed CFR and 64.8% only as evidence that the recovering tail is badly under-captured.

### Signal C2 — cases arising outside known transmission chains (net: **slightly positive**, but still the largest case-side gap)

- WHO (5 Jul): only **32.4%** of confirmed cases were detected through contact follow-up; INSP (12 Jul): cumulatively only **15–20%** of cases are linked to a registered contact. No later national figure exists in the repo; carried forward qualitatively.
- Contact follow-up (`npi_summary` 1835 / `context_summary` 5521), 27 Sep – 2 Oct: 75.9% (27 Sep, reported as the previous-day comparator, denominator not published), 24 717/30 159 = 82.0% (28), 24 206/30 751 = 78.7% (29), 26 089/32 363 = 80.6% (30), 25 277/31 092 = 81.3% (1 Oct), **23 876/32 654 = 73.1% (2 Oct, the anchor day and the window's worst)**. Aggregate over the five days with published denominators: seen 24 717+24 206 = 48 923; +26 089 = 75 012; +25 277 = 100 289; +23 876 = **124 165**; denominators 30 159+30 751 = 60 910; +32 363 = 93 273; +31 092 = 124 365; +32 654 = **157 019**; **124 165/157 019 = 79.08%** (157 019 × 0.79 = 124 045; 120/157 019 = 0.000764), against 79.70% last round — **flat (−0.6 points)** and below INSP's own 95% stated threshold every day. Provincial detail at the anchor: Bas-Uélé 94.6% (175/185), Haut-Uélé 87.0% (1 631/1 874), Tshopo 86.0% (583/678), Ituri 82.9% (12 660/15 275), Sud Ubangi 77.3% (34/44), **North Kivu 60.2% (8 793/14 595)**.
- **Contact elicitation, the deeper deficit — still improving.** Africa CDC's note (`context_summary` 28049, briefs to mid-August — **still not refreshed**) states the follow-up rate "measures follow-up of already listed contacts only"; with about **eight contacts listed per confirmed case against a target of 40–60, actual contact-tracing coverage was 12–18% (later 17.7–26.5%)** of expected contacts. Repeating that calculation on anchor data: cases in the 21 days to 2 Oct = 8 442 − 7 113 (11 Sep) = **1 329**, against **32 654 contacts to follow = 24.57 contacts listed per recent case** (1 329 × 24 = 31 896; 758/1 329 = 0.570), i.e. 24.57/60 = **40.9%** to 24.57/40 = **61.4%** of target — up from 35.4–53.0% last round and 26.5–39.8% two rounds ago. The register is still roughly half the size it should be but keeps filling. (Caveat: my denominator convention is Africa CDC's but the register also carries contacts of older cases, so 24.6 is an upper estimate.)
- **Ring opening improved sharply in two of three provinces.** **Ituri 118 of 213 = 55.40%** (23/37, 14/33, 19/34, 23/41, 18/29, 21/39), against 44.26% last round, despite the Bunia strike on 2 October and team shortages at Komanda, Mangala and Mandima; **Haut-Uélé 12 of 15 = 80.0%**, against 33.3%; **North Kivu 77 of 107 = 71.96%** on the four published days (30/36, 20/27, 12/19, 15/25), against 76.28%. Ituri household decontamination stayed high (70.3–97.5%).
- Against: **North Kivu notified only 39.4–71.7% of its expected community alerts**; NK household decontamination 14.3–28.6% with **zero IPC kits to case households** on three of the six days; Ituri's community-feedback reporting covers ~32% of its affected health zones.
- Net: **slightly positive** — the ring-opening gains and the filling contact register outweigh the flat follow-up rate and North Kivu's community-alert deficit, but roughly two thirds to four fifths of cases still arise outside registered chains and this remains the largest case-side gap.

### Signal C3 — testing breadth / positivity (net: **clearly negative**, the round's largest reversal)

- **National testing volume fell and national positivity rose.** From `npi_summary` 3501: 27 Sep **270 samples, 49 positives (18.1%)**; 28 Sep **380, 55 (14.5%)**; 29 Sep **328, 53 (16.2%)**; 30 Sep **474, 76 (16.0%)**; 1 Oct **452, 76 (16.8%)**; 2 Oct **323, 66 (20.4%)**. Six-day totals: 270+380 = 650; +328 = 978; +474 = 1 452; +452 = 1 904; +323 = **2 227 samples** at **371.2/day**, with **375 positives = 16.84%** (2 227 × 0.168 = 374.1; 0.9/2 227 = 0.0004). Against the prior window's **414.6 samples/day at 13.61%**: **volume −10.5%, positivity +3.2 points**.
- **North Kivu is the problem.** Window **134 positives of 861 samples = 15.56%** at **143.5 samples/day**, against 121/1 233 = 9.81% at 176.1/day — **volume −18.5% and positivity up 5.7 points**, while the province's daily confirmations *rose* from 17.3/day to 22.3/day (+29%). A narrowing net against rising incidence is the rationing signature, and it is occurring in the province that now carries 40.8% of national deaths.
- **Ituri also narrowed, mildly**: **215 positives of 1 183 samples = 18.17%** at 197.2/day, against 242/1 464 = 16.53% at 209.1/day — volume −5.7%, positivity +1.6 points, on confirmations that were essentially flat (34.6/day → 35.8/day).
- Haut-Uélé 21 of **108 samples (19.44%)** at 18.0/day; Tshopo 5 of 47; Bas-Uélé 0 of 26 analysed locally, with 18 further samples sent to Isiro on 1 October.
- **Capacity is not the binding constraint.** WHO (20 Sep) reports **26 active laboratories** — ten open RT-PCR platforms and 16 near-point-of-care platforms — for a reported combined capacity of **more than 4 700 samples per day**. The country analysed **371.2 samples/day**, about **8% of installed capacity**. What limits case ascertainment is who gets referred and sampled, not laboratory throughput.
- Partially offsetting: validated-suspect investigation **96.95% → 99.08%**, verification 98.89% excluding the 30 September artefact, transfer ratio **49.5% → 52.5%**, and the Buta (Bas-Uélé) laboratory beginning local analysis on 2 October.
- Against: **WHO's 24-hour isolation-and-transfer rate of 35.0% (20 September) was not refreshed**.

### Signal C4 — cases entering the count only at death (net: **slightly worse**, wholly North-Kivu-driven)

Nationally, community deaths confirmed by post-mortem swab against new confirmations, 27 Sep – 2 Oct: **126/375 = 33.60%**, against 127/395 = 32.15% for 20–26 Sep (+1.45 points). **Ituri: 60/215 = 27.91%**, against 32.69% — *improved* by 4.8 points. **North Kivu: 62/134 = 46.27%**, against 20/74 = 27.03% — worse by 19 points. INSP's own parallel measure (`context_summary` 18142) puts **24.9–28.7% of all nationally validated suspected cases as deaths** across the window (122/425 on 30 Sep, 128/514 on 1 Oct, 115/405 on 2 Oct), and **106 of Ituri's 389 community alerts on 2 October (27.2%) concerned deaths**.

### Signal C5 — care-seeking and access barriers (net: roughly neutral)

Improvements: Ituri's treatment capacity is comfortable — **378–398 patients at 37.2–39.2% bed occupancy** on ~1 016 installed beds across the window, with 74–100 new admissions per day; **846 patients in isolation or in treatment centres nationally** at the anchor; **North Kivu's patients outside standards-compliant structures fell to 28.3%** (103 of 364) from 32.0%; Tshopo's Meteo treatment centre extended to 30 beds, the Bafwasende centre and Kongakonga isolation unit under construction, the Buta transit centre works continuing; **point-of-entry reporting completeness 93.9% nationally (93 of 99)** on 2 October with Tshopo at 100% and Ituri at 96.7%; screening coverage 97.0–97.9% on 264 000–275 000 travellers a day; 150 private-sector frontline providers trained at Makiso-Kisangani.

Deteriorations: **Bas-Uélé still has neither a standards-compliant treatment centre nor an ambulance**, with 16 suspected patients held in non-compliant structures (named a major operational challenge on 30 Sep, 1 and 2 Oct); **Pawa and Wamba (Haut-Uélé) still have no standards-compliant treatment centre**; a validated live suspect **refused transfer at the Mankoko 2 point of control (Mambasa) on 2 October**; **North Kivu's point-of-entry reporting completeness fell to 81.0% (17 of 21)**; a confirmed case from Mambasa chose to continue care at Mangina (North Kivu) rather than transfer to the Mambasa treatment centre; the **Bunia team strike (2 Oct)** and **insecurity suspending IPC and safe burial at Nizi (28 Sep)**; nutritional support still incomplete in Ituri (336 of 359 hospitalised patients receiving hot meals, 93.6%); a temporary **ERVEBO stock-out halted vaccination in Ituri on 30 September**.

**No vaccine-driven mild-breakthrough correction is applied.** INSP/Africa CDC put Ituri's cumulative ERVEBO vaccination at **817 by 30 September** (from 536 on 26 September, with an MSF-supported campaign and a stock-out on 30 September), Bas-Uélé at **1 147 by 2 October** (8% of its 13 202 target), Tshopo at about **4 953** with its stock exhausted, Sud Ubangi starting at Bulu with 300 doses, and the national cumulative at about **6 900–7 000** (WHO's last published national figure: 4 944 across 12 health zones in five provinces at 20 September). **North Kivu's PPL vaccination had still not started.** Tshopo plus Bas-Uélé hold **58 of 8 442 cumulative cases (0.69%)**. ERVEBO use for BDBV remains within a research context and the repo makes no claim about cross-protection against Bundibugyo virus. The programme is therefore still far too small, too recent and too badly matched to the case burden to have created a detectable mild-breakthrough pool at the anchor. To be revisited.

### Signal C6 — count harmonisation / backfill (reduces the *permanent* undercount, but no help again)

Cumulative increments track the daily notifications **exactly** across all six days of the window (375 = 375 cases, 179 = 179 deaths), with **no retrospective additions whatsoever, for the sixth consecutive week**. Standing incompleteness: **408 Ituri treatment-centre deaths still "to be allocated" by health zone as of 8 September** — the last figure published in the repo, now 24 days stale — and **South Kivu absent from the alert table and the contact-follow-up list on the anchor day**.

**Treatment:** backfill is *not* permanent undercount, and the anchor counts already contain what has been absorbed — so it **reduces** the estimated permanent undercount. But with zero batch reconciliation for six consecutive weeks, essentially none of the missing mass was newly captured, which argues against pushing the case reporting rate up on this signal. The data-quality repairs this round (the 16 September death cell filled, recoveries restored through 2 October) are parser fixes, not epidemiological backfill, and change no count.

### Signals the permitted evidence does not let me assess

- Any serosurvey, household survey or capture–recapture study of unascertained infection: **none exists in this repo**, for DRC or for BDBV generally.
- The true mild/asymptomatic fraction of BDBV infection: no in-repo estimate; the whole case-side correction therefore runs through the CFR ratio and is only as good as the expected-CFR band.
- Whether the ~47.5% of validated suspects never transferred were later confirmed, reclassified or lost: the repo does not say.
- Whether the 408 unallocated Ituri treatment-centre deaths are already inside the national cumulative (they appear to be, since province sums close exactly) or partially outside it: only the health-zone attribution is documented as missing.
- Whether Africa CDC's frontline-worker death count (49, unchanged while infections rose 254 → 266) is complete: Africa CDC itself says these deaths "require reconciliation", so the cohort CFR of 18.4% may be too low.
- Post-mortem swab *sensitivity* and any laboratory/sample-handling detail: deliberately out of scope under the safety boundary; only the high-level population coverage ratios (swabs ÷ death alerts) are used.

### Combining (DRC cases)

Central: `r_C = r_D(0.705) × CFR_true(0.252) / CFR_obs(0.483298) = 0.705 × 0.521417 = **0.367599**`. Adjustments: **C2 slightly positive** (Ituri rings 44.3% → 55.4%, Haut-Uélé rings 33.3% → 80.0%, contacts/recent case 21.2 → 24.6, against follow-up flat at 79.1%, NK rings 76.3% → 72.0% and NK community-alert notification at 39–72% of expectation); **C3 clearly negative** (national volume −10.5% with positivity +3.2 points; **North Kivu volume −18.5% with positivity +5.7 points against +29% incidence**; Ituri volume −5.7% with positivity +1.6 points — a full reversal of last round's single best signal); **C4 slightly negative** (national 32.2% → 33.6%, NK 27.0% → 46.3%, though Ituri improved 32.7% → 27.9%); **C5 neutral**; **C6 offers nothing** for a sixth week. Net: a **slight negative tilt** — C3's reversal is the best-measured single move of the round and bears directly on case (not death) ascertainment, while C2's gain is in ring opening, which bears more on forward transmission than on the capture of cases already occurred. The median is therefore set just **below** the C1 central value: 0.367599 − 0.0026 → **0.365**.

**Adopted DRC cases: `reporting_rate` median 0.365** (factor 2.74), 90% **[0.231, 0.548]**.

The 90% bounds are the joint spread of `CFR_true ∈ [0.195, 0.335]` and `r_D ∈ [0.538, 0.856]`, giving raw corners **0.2171 / 0.5933**, damped inward using the same proportional damping as all ten previous rounds (×0.632, ×1.500 about the median) because the two inputs are **not independent** — both are driven by the same community-death and late-detection dynamics, so the raw corners double-count. Arithmetic: 0.365 × 0.632 = 0.230680 → **0.231**; 0.365 × 1.500 = 0.5475 → **0.548**. Both damped values sit inside the raw corners (0.2171 < 0.231; 0.548 < 0.5933) ✔.

**Intermediate quantiles** use the identical Gaussian fractions, with `L = 0.365 − 0.231 = 0.134` and `U = 0.548 − 0.365 = 0.183`:
`lo80 = 0.365 − 0.77914×0.134 = 0.365 − 0.104405 = 0.261`; `lo70 = 0.365 − 0.084429 = 0.281`; `lo60 = 0.365 − 0.068560 = 0.296`; `lo50 = 0.365 − 0.054947 = 0.310`; `lo40 = 0.365 − 0.042719 = 0.322`; `lo30 = 0.365 − 0.031388 = 0.334`; `lo20 = 0.365 − 0.020635 = 0.344`; `lo10 = 0.365 − 0.010240 = 0.355`.
`hi10 = 0.365 + 0.07642×0.183 = 0.365 + 0.013985 = 0.379`; `hi20 = 0.365 + 0.028180 = 0.393`; `hi30 = 0.365 + 0.042866 = 0.408`; `hi40 = 0.365 + 0.058340 = 0.423`; `hi50 = 0.365 + 0.075039 = 0.440`; `hi60 = 0.365 + 0.093630 = 0.459`; `hi70 = 0.365 + 0.115303 = 0.480`; `hi80 = 0.365 + 0.142583 = 0.508`.
(The raw 50% corners from the CFR formula, `r_D ∈ [0.637, 0.767]` × `CFR_true ∈ [0.222, 0.288]`, are 0.2927 / 0.4568 — bracketing the damped 0.310 / 0.440, as intended.)

**Implied true cases (context only):** median **23 129** (8 442/0.365 = 23 128.8); 50% 19 186–27 232 (8 442/0.440 = 19 186.4; 8 442/0.310 = 27 232.3); 90% 15 405–36 545 (8 442/0.548 = 15 405.1; 8 442/0.231 = 36 545.4). Implied true CFR = 5 787.2/23 128.8 = **25.02%** (equivalently 0.483298 × 0.365/0.705 = 0.250217), sitting inside the adopted 0.195–0.335 benchmark band just below its 0.252 centre — the small shortfall being exactly the deliberate negative tilt applied for C3.

## 5. Why cases and deaths differ

| metric | median `reporting_rate` | why |
|---|---|---|
| **deaths** | **0.705** (factor 1.42) | Deaths are actively hunted. **North Kivu post-mortem-swabbed 97.2% of its death alerts over the window and 100% on the anchor day**, Haut-Uélé 72.4% and Ituri 67.2%; WHO's last national safe-burial coverage figure is 86.5%; **~30% of confirmed deaths now occur inside designated centres** and a further ~21% in non-designated facilities, where capture is good; 2 359 of 2 381 validated suspects (99.1%) were investigated. The residual loss is concentrated in household deaths in a handful of zones (Fataki 53.7% burial failure; 27 unswabbed Ituri bodies on 1 October), in bodies refused for swabbing, and in the demonstrably worse earliest phase of the outbreak, which carries ~96% of the cumulative count. |
| **cases** | **0.365** (factor 2.74) | Cases require a living person to present *and* be tested. On the anchor day the system confirmed **66 cases from 323 analysed samples and 2 493 alerts**, with **68–85% of cases arising outside known contact chains**, ~24.6 contacts listed per recent case against a 40–60 target, **only 118 of 213 identified Ituri rings opened (55.4%)**, national contact follow-up at **73.1% on the anchor day** against INSP's own 95% threshold, **North Kivu notifying only 39–72% of its expected community alerts**, only 35.0% of investigated suspects isolated within 24 hours (WHO, 20 Sep), and **33.6% of new confirmations arriving only as corpses**. National testing ran at ~8% of installed laboratory capacity while positivity rose to 16.8%. The mild and moderate tail never enters the count at all — which is precisely what a 48.3% apparent CFR against a 19.5–33.5% best-ascertained benchmark implies. |

The ratio 0.705/0.365 = 1.93: for every confirmed death there are, on this estimate, about 1.9 times fewer "missing" deaths than "missing" cases in proportional terms. The two are estimated jointly (the case rate is derived from the death rate through the CFR ratio), so they move together, but their gap is set entirely by the CFR evidence and is the largest single judgment in this file.

## 6. Main uncertainties

1. **The expected-true-CFR benchmark dominates the case estimate and is not an external value.** Nothing of that kind exists in this repo. It is built from in-repo best-ascertainment observations (Uganda 10.0%/14.3%; Africa CDC frontline cohort 18.42%; Damas 22.50%; Bambu 22.66%; INSP in-hospital 24.4%; in-facility resolved 27.04%; WHO health-worker cohort 28.14%; Nyankunde 28.46%; Bunia 32.63%; Tchomia 32.89%; Rwampara 34.06%; Kalunguta 35.59%; Nizi 35.84%; Mabalako 36.59%; Wamba 36.84%; NK intra-CTE 42%; Mongbwalu 47.17%; Haut-Uélé Pawa 82.4% / Isiro 51%). Every DRC zone anchor over-estimates the true CFR and the Uganda/frontline anchors under-estimate it for DRC care conditions, so the adopted **0.195–0.335** band brackets them rather than resolving them. **Labelled uncertain.** If the band's centre were 0.232 the case reporting rate would fall to **0.336**; at 0.272 it would rise to **0.394**.
2. **The two new low anchors may both be artefacts.** The in-facility resolved CFR (53 deaths vs 143 recoveries) is sensitive to discharge policy and to the recovery series having only just been repaired in the parser; the Africa CDC frontline-cohort CFR has a numerator Africa CDC itself says "requires reconciliation" (49 deaths unchanged while infections rose 254 → 266 in two reporting days). Together they moved the band centre by only 0.003 for exactly that reason.
3. **Ituri's swab coverage oscillates around two thirds and fell again.** 71.4% → 58.6% → 66.9% → 70.4% → 69.75% → **67.21%** across six windows, nine-window mean 66.83%. The anchor day itself was the worst value recorded in the window (55.07%, 38 of 69), which INSP links in part to a strike of the Bunia teams. The adopted `a_Ituri = 0.679` is a death-weighted cumulative update, not the current-period value (0.7165), precisely because ~96% of Ituri's cumulative deaths occurred earlier.
4. **North Kivu's community-death share jumped 16 points on a fuller denominator and is the single biggest input change of the round.** Last round's 68.97% rested on four published days; this round all six days are published and give 84.93%. If that is the true level and not a composition artefact of the province's rapid growth, `a_NK = 0.89` may still be too high — the raw model gives 0.9186 only because NK's swab coverage is near-complete. If instead the 84.9% reflects a backlog of community bodies being swabbed faster than living cases are found, the ascertainment implication is milder than the share suggests.
5. **The testing contraction is the clearest adverse signal and its interpretation is not settled.** National volume fell 10.5% and positivity rose 3.2 points; North Kivu's volume fell 18.5% while its incidence rose 29%. That is the rationing signature. But last round I read the opposite move in Ituri as a genuine widening and tilted the case median up; the series has now reversed twice in two rounds. I therefore treat C3 as **noisy rather than directional** and apply only a small negative tilt (−0.0026), the mirror image of last round's +0.0027.
6. **Every WHO structural figure is stale.** The 30% non-designated-facility share of community deaths (week of 20–26 July), the 67% Ituri alert-investigation rate (23 August), the 35.0% 24-hour isolation rate and the 86.5% national safe-burial coverage with Fataki at 53.7% (14–20 September) have all gone unrefreshed, and **no new WHO external situation report was screened this round**. The last WHO ↔ INSP cross-check remains 20 September, where the two agreed exactly (7 733 / 3 732).
7. **The contact-register deficit remains the largest unquantified case-side gap, but it keeps closing.** Africa CDC's note (≈8 contacts per case against a 40–60 target ⇒ 12–26.5% true coverage) has **not been refreshed since mid-August**; my anchor recomputation (32 654 contacts / 1 329 cases in the previous 21 days ≈ 24.6 per case ⇒ 40.9–61.4% of target) is my own arithmetic on two in-repo numbers and uses a register that also contains contacts of older cases, so it is an upper estimate. Taken literally either version would imply a lower case reporting rate than 0.365; both are treated as directional signals, not multipliers, because contacts missed are not the same as cases missed.
8. **The 30 September verification reading (57.9%) is either a data error or a real one-day collapse, and I have treated it as the former.** Including it, national verification is 91.01%; excluding it, 98.89%. If it is real, the alert funnel is materially leakier than scored and both metrics should sit lower.
9. **Backfill vs permanent undercount cannot be cleanly separated, and for a sixth week there was none.** Every increment across the six-day window equals the day's notifications exactly. Less of the missing mass was newly captured (worse ascertainment), but also less risk that these estimates count as "never captured" what is merely queued. **408 Ituri treatment-centre deaths remain unallocated by health zone** on the last figure in the repo (8 September), now 24 days stale — 13.9% of the province's confirmed deaths.
10. **Reporting completeness is uneven at the anchor.** South Kivu transmitted no alert data at all on 2 October; Ituri's community-engagement reporting covered only nine of its 28 affected health zones (32.1%); Haut-Uélé's IPC reporting covered four of seven; North Kivu's point-of-entry completeness fell to 81.0%; the North Kivu burial pillar published no swab totals for 27, 28 September or 1 October; Ituri's ring and burial data are complete but its burial-pillar health-zone completeness has not been published since 7 August (10 of 29, 34%).
11. **The cumulative-vs-current mismatch is intrinsic.** The estimand is a cumulative undercount, but almost every measured input (swab coverage, community share, alert funnel, positivity, follow-up) is a 5–7-day flow. The last six days contributed 4.4% of cumulative deaths and 4.4% of cumulative cases; ~96% occurred earlier, and the earliest period was almost certainly the worst-ascertained (Mongbwalu, 18 May: 45 of 102 deaths, 44.1%, never notified). This asymmetry is why the death median (0.705) sits ~0.013 below the model output and ~0.012 below the current-period Ituri value, and why the interval is wider on the low side.
12. **Geographic redistribution is doing real work in the estimate, and its sign is now ambiguous.** North Kivu's share of cumulative confirmed deaths rose 23.22% → **23.99%** and it added a 17th affected health zone (Alimbongo). Because NK's death ascertainment (0.89) is far above Ituri's (0.679), that drift mechanically raises the national blend — but NK is also the province whose newest evidence (community-death share, testing volume, community-alert notification, contact follow-up) is the most adverse. If NK's swabbing advantage erodes, this support disappears quickly.
13. **Vaccination is still too small and too badly matched to matter.** Ituri reached 817 vaccinated by 30 September (with a stock-out that day), Bas-Uélé 1 147 by 2 October, Tshopo ~4 953 with its stock exhausted, and **North Kivu had not started**; the two provinces carrying the programme hold 0.69% of cumulative cases. No mild-breakthrough correction is applied. Revisit when Ituri's campaign scales or North Kivu starts.

## 7. Change from the prior round (2026-09-29)

| metric | prior median | this round | net direction and why |
|---|---|---|---|
| **DRC deaths** | 0.706 | **0.705** | ↓ marginally. The seven-province model actually rose (**0.7162 → 0.7180**), because `a_HU` improved 0.63 → 0.65, `a_Tshopo` 0.58 → 0.59, `a_BU` 0.49 → 0.50, `a_SU` 0.46 → 0.47 and North Kivu's weight in cumulative deaths rose to 23.99%, while `a_Ituri` edged up 0.678 → **0.679** on the death-weighted cumulative update. But `a_NK` was **cut 0.90 → 0.89** and the tempering haircut deepened 0.0102 → **0.013**, because the newest flow evidence is net adverse: **national community-death share 62.9% → 70.4%**, **North Kivu's community share 69.0% → 84.9% on a full six days**, **Ituri swab coverage 69.75% → 67.21%** and burial coverage 72.7% → 69.3%, **27 unswabbed Ituri bodies on 1 October**, a **Bunia team strike on 2 October**, **IPC/safe burial suspended at Nizi for insecurity on 28 September**, **North Kivu notifying only 39–72% of its expected community alerts**, and national testing volume −10.5% with positivity +3.2 points. Improving: validated-suspect investigation 97.0% → **99.1%**, transfer ratio 49.5% → **52.5%**, alert volume +10.4%, **Ituri rings 44.3% → 55.4%** and **Haut-Uélé rings 33.3% → 80.0%**, NK patients outside standard structures 32.0% → **28.3%**, NK swabbing still 97.2% with **100% on the anchor day**, Haut-Uélé's first usable burial series (72.4%), and the Ituri burial pillar reporting on **all six days** after missing two last round. Interval re-cut to 90% **[0.538, 0.856]** (from [0.540, 0.858]) — same width, shifted with the median. |
| **DRC cases** | 0.375 | **0.365** | ↓, and the sign of the tilt flips back. Three reinforcing moves: `r_D` fell 0.706 → 0.705; the benchmark band's **centre fell 0.255 → 0.252** and its **lower bound 0.200 → 0.195** (in-facility resolved CFR 31.70% → **27.04%**, Africa CDC's frontline cohort at **18.42%**, Bambu 22.89% → 22.66%, against upward drifts concentrated in small, post-mortem-dominated North Kivu zones); and `CFR_obs` barely moved (48.358% → 48.330%). C1 then gives **0.3676** against 0.3723 last round. The median is set just **below** C1 — reversing last round's upward tilt — because **C3 turned clearly negative** (national samples −10.5% with positivity +3.2 points; **North Kivu −18.5% with positivity +5.7 points against +29% incidence**; Ituri −5.7% with positivity +1.6 points) and **C4 worsened** (33.6% nationally, NK 46.3%), against **C2 slightly positive** (Ituri rings +11.1 points, Haut-Uélé rings +46.7 points, contacts/case 21.2 → 24.6, follow-up flat) and C5 neutral, with C6 offering nothing for a sixth week. |
| **Anchor** | 26 Sep (8 067 / 3 901) | **2 Oct (8 442 / 4 080)** | +375 cases and +179 deaths in six reporting days; CFR 48.358% → **48.330%**; affected health zones **63 → 64 of 167 (38.3%)** with **Alimbongo (North Kivu)** newly affected and NK now **17 of 34 zones (50.0%)**; Ituri's share of cumulative cases 76.30% → **75.46%**, North Kivu's 18.88% → **19.63%**; NK's share of cumulative deaths 23.22% → **23.99%**. Data quality improved: the blank 16 September death cell was repaired and the recoveries series is usable again through 2 October. |
| **Schema** | full 19-quantile header | unchanged | Same header, same 0.410 shape rule, same ×0.632/×1.500 case damping — method unchanged. |

### 7a. How the previous forecast compared with what has since been observed

The prior round's estimates are not directly falsifiable — no ground truth on unascertained cases or deaths exists or will exist — but its *inputs* can be checked against the week that followed, and four of its stated expectations were tested.

1. **Its reversal of the case-side tilt was premature.** Last round I read Ituri's testing rebound (volume +11.6%, positivity −6.2 points) as "narrowing-then-rewidening rather than sustained rationing" and set the case median *above* the C1 value for the first time. In the following six days national volume fell 10.5% and positivity rose 3.2 points, with North Kivu contracting 18.5% while its incidence grew 29%. The series has now reversed twice in two rounds. **Change made:** I reverse the tilt to negative, but hold it to the same small magnitude (−0.0026 against +0.0027), and I now explicitly classify C3 as a **noisy** signal rather than a directional one (§6.5) so that it cannot drive large swings in either direction.
2. **Its `a_NK = 0.90` rested on too thin a denominator.** The 68.97% community-death share used last round came from four published days. With all six days published this round the share is **84.93%**. **Change made:** `a_NK` cut to 0.89, and §6.4 flags this as the biggest single input change of the round.
3. **Its treatment of the two missing Ituri burial-pillar days as a reporting gap rather than a collapse was vindicated.** The pillar published all six days this round and the swab ratio (67.21%) sits close to the nine-window mean (66.83%), between the previous value and the mean — exactly as the oscillation hypothesis predicted. **Change made:** none; the death-weighted cumulative anchoring of `a_Ituri` is retained, and the data-quality component of the interval is narrowed slightly (offset by §6.4).
4. **Its vaccination call was confirmed.** Last round expected to revisit once Ituri had a week of vaccination behind it. Ituri reached **817** by 30 September (with a stock-out that day) and **North Kivu had still not started**; the two provinces carrying the programme hold 0.69% of cumulative cases. **Change made:** none — no mild-breakthrough correction, carried again.

The one thing the prior round did not anticipate is the **seven-point rise in the national community-death share (62.9% → 70.4%)**, which it had tracked as a stalling decline; that is now the leading term in §3's tempering.

## 8. Self-check performed

- All 6 rows: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. ✔ (largest `reporting_rate` = 0.856; no row uses 1.0; smallest `underreporting_factor` = 1.17)
- **Cross-quantity coherence per metric, median and all eighteen bounds** (the three quantities are the same distribution under the monotone transforms `u = 1 − r` and `f = 1/r`, with the bounds swapping sides):
  - **DRC cases**, `1 − r`: 1−0.548 = 0.452 ✔; 1−0.508 = 0.492 ✔; 1−0.480 = 0.520 ✔; 1−0.459 = 0.541 ✔; 1−0.440 = 0.560 ✔; 1−0.423 = 0.577 ✔; 1−0.408 = 0.592 ✔; 1−0.393 = 0.607 ✔; 1−0.379 = 0.621 ✔; 1−0.365 = 0.635 ✔; 1−0.355 = 0.645 ✔; 1−0.344 = 0.656 ✔; 1−0.334 = 0.666 ✔; 1−0.322 = 0.678 ✔; 1−0.310 = 0.690 ✔; 1−0.296 = 0.704 ✔; 1−0.281 = 0.719 ✔; 1−0.261 = 0.739 ✔; 1−0.231 = 0.769 ✔.
  - **DRC cases**, `1/r`: 1/0.548 = 1.8248 → 1.82 ✔; 1/0.508 = 1.9685 → 1.97 ✔; 1/0.480 = 2.0833 → 2.08 ✔; 1/0.459 = 2.1786 → 2.18 ✔; 1/0.440 = 2.2727 → 2.27 ✔; 1/0.423 = 2.3641 → 2.36 ✔; 1/0.408 = 2.4510 → 2.45 ✔; 1/0.393 = 2.5445 → 2.54 ✔; 1/0.379 = 2.6385 → 2.64 ✔; 1/0.365 = 2.7397 → 2.74 ✔; 1/0.355 = 2.8169 → 2.82 ✔; 1/0.344 = 2.9070 → 2.91 ✔; 1/0.334 = 2.9940 → 2.99 ✔; 1/0.322 = 3.1056 → 3.11 ✔; 1/0.310 = 3.2258 → 3.23 ✔; 1/0.296 = 3.3784 → 3.38 ✔; 1/0.281 = 3.5587 → 3.56 ✔; 1/0.261 = 3.8314 → 3.83 ✔; 1/0.231 = 4.3290 → 4.33 ✔.
  - **DRC deaths**, `1 − r`: 1−0.856 = 0.144 ✔; 1−0.823 = 0.177 ✔; 1−0.800 = 0.200 ✔; 1−0.782 = 0.218 ✔; 1−0.767 = 0.233 ✔; 1−0.753 = 0.247 ✔; 1−0.740 = 0.260 ✔; 1−0.728 = 0.272 ✔; 1−0.717 = 0.283 ✔; 1−0.705 = 0.295 ✔; 1−0.692 = 0.308 ✔; 1−0.679 = 0.321 ✔; 1−0.666 = 0.334 ✔; 1−0.652 = 0.348 ✔; 1−0.637 = 0.363 ✔; 1−0.620 = 0.380 ✔; 1−0.600 = 0.400 ✔; 1−0.575 = 0.425 ✔; 1−0.538 = 0.462 ✔.
  - **DRC deaths**, `1/r`: 1/0.856 = 1.1682 → 1.17 ✔; 1/0.823 = 1.2151 → 1.22 ✔; 1/0.800 = 1.2500 → 1.25 ✔; 1/0.782 = 1.2788 → 1.28 ✔; 1/0.767 = 1.3038 → 1.30 ✔; 1/0.753 = 1.3280 → 1.33 ✔; 1/0.740 = 1.3514 → 1.35 ✔; 1/0.728 = 1.3736 → 1.37 ✔; 1/0.717 = 1.3947 → 1.39 ✔; 1/0.705 = 1.4184 → 1.42 ✔; 1/0.692 = 1.4451 → 1.45 ✔; 1/0.679 = 1.4728 → 1.47 ✔; 1/0.666 = 1.5015 → 1.50 ✔; 1/0.652 = 1.5337 → 1.53 ✔; 1/0.637 = 1.5699 → 1.57 ✔; 1/0.620 = 1.6129 → 1.61 ✔; 1/0.600 = 1.6667 → 1.67 ✔; 1/0.575 = 1.7391 → 1.74 ✔; 1/0.538 = 1.8587 → 1.86 ✔.
- Tail direction carried through consistently: the upper tail of `reporting_rate` is the lower tail of `underreporting_rate` and `underreporting_factor` (e.g. `reporting_rate` hi90 → `underreporting_factor` lo90). ✔
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds strictly on every row. ✔
- Case/death difference justified from the evidence (§5) and traced to the CFR-ratio construction. ✔
- **6 rows**; header exactly `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`; no `horizon` / `days_from_anchor` columns; `country` = `DRC` on every row; rates to 3 dp, factors to 2 dp. ✔
- Anchor arithmetic independently validated: provincial cases and deaths sum exactly to the national totals across **seven** provinces at the anchor (8 442 / 4 080); cumulative increments equal the sum of the reported daily notifications (**375**) and of the daily community + intra-CTE death splits (**179**) with zero residual across all six days; **the laboratory pillar's national positives equal the window's national confirmations (375) and its province positives equal every province's case increment** (Ituri 215, NK 134, HU 21, Tshopo 5); provincial death increments sum to 179 (Ituri 99, NK 73, HU 7). ✔
- Every figure traceable to a file listed in §1; no external, remembered or outside numbers used; the one applied benchmark (expected true CFR 0.195–0.335, central 0.252) is labelled as repo-derived and uncertain, the WHO "≈30% of community deaths in non-designated facilities" figure is labelled as a single stated in-repo observation from the week 20–26 July that has not been refreshed, and the Africa CDC frontline-cohort CFR is labelled as having a numerator Africa CDC itself says requires reconciliation. ✔
- Safety boundary respected: only population-level surveillance ratios (post-mortem swabs ÷ death alerts, samples analysed, positivity, alert-funnel and contact-follow-up denominators, bed counts, burial coverage, vaccination totals) are used. No laboratory method, sample-handling, diagnostic, clinical-treatment, dosing or experimental-design detail is retrieved, restated or reconstructed; where in-repo sources mix such material with epidemiological findings, only the high-level population figure is taken. ✔
