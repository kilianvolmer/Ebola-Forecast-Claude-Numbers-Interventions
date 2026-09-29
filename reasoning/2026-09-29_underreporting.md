# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak, DRC

`forecast_date` = **2026-09-29** (pipeline runtime contract). Information cutoff = **2026-09-29T06:00Z**; only in-repo material published at or before that time is used.

**Estimand.** Of all true BDBV cases (by symptom onset) or deaths (by date of death) in **DRC** up to `anchor_date`, whether or not they were ever tested, the fraction **ever** reported as a *confirmed* case or *confirmed* death — including reports that arrive after the anchor. This is a **present-state nowcast keyed to the anchor**. It is **not** a +1..+4-week forecast of counts, regime or spillover, and it is **not** reporting delay: counts still queued in the DHIS2/INSP harmonisation pipeline are *not* underreporting here (they are the late-reporting task). The target is cases and deaths that will **never** enter the confirmed count — bodies buried unswabbed, mild cases never tested, deaths never alerted.

**Scope change from previous rounds.** DRC only (`country = DRC`). Uganda rows, carried in the nine previous rounds for continuity, are dropped per the current spec — Uganda's outbreak was declared over on 28 July 2026 and `spread_summary`'s Uganda record is `status: "ended"` with last confirmed case 21 June 2026, so it is not a currently affected country and enters only through the spillover forecast. The header is also the full 19-quantile schema, superseding the older `median,lo50,hi50,lo90,hi90` header of the prior CSVs.

Mounted previous forecast (in-repo, not under `prior_forecasts/`): `forecasts/underreporting/2026-09-22.csv` + `reasoning/2026-09-22_underreporting.md` (anchor 19 Sep, 7 672 / 3 699). Read and used as a **prior, not copied**; §8 documents every move.

---

## 1. Sources actually read this run (all in-repo, no internet)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases / deaths / recovered / suspected-in-isolation. Rows to **2026-09-26** (**8 067 / 3 901**). Read rows 2026-09-05 → 2026-09-26 in full |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub INRB-UMIE/BDBV2026-Data series `latest_date` **2026-09-21** (7 773 / 3 759 / 1 935 recovered / 839 in isolation); `insp_fallback` for **2026-09-26** → **INSP SitRep n°135** (`insp.cd/sitrep-n135-mve-bdbv-26-09-2026/`, `SitRep_MVEBDB_135_26_09_2026.pdf`) giving **8 067 / 3 901**; `insp_gap_fallbacks` for 20, 22, 23, 24, 25 September (SitReps n°129, 131, 132, 133, 134); `insp_parser_preferred_overrides` for 8 and 25 August; `github_parser_conflicts` list |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 923: `status: active`, last confirmed case **2026-09-26**, SitReps n°129–n°135 day by day with the community / intra-CTE death split, plus **WHO external situation report 19**); province records — Ituri (1846), North Kivu (5645), Haut-Uélé (15697), Tshopo (16203), Bas-Uélé (18584), South Kivu (8713), Sud Ubangi (19134); health-zone records (Mongbwalu 2529, Rwampara 3227, Bunia 3945, Nyankunde 4742, Katwa 6816, Bambu 7392, Nizi 7985, Kilo 8163, Oicha 9470, Beni 10309, Damas 10532, Komanda 11171, Lita 11659, Tchomia 12976, Nia-Nia 13798, Mandima 14891, Wamba 15164, Pawa 17140, Kalunguta 17969, Mabalako 18707, Viadana 18813, Mutwanga 18885) |
| `data/npi-summaries/npi_summary.json` | National alert funnel 20–26 Sep and WHO's 14–20 Sep aggregate (793); contact follow-up with denominators (1775); **Ituri burial pillar day by day (2603)**; laboratory throughput and positivity (3381); bed capacity/occupancy (5555); IPC rings — North Kivu (8360), Ituri (12888), Haut-Uélé (18676), Bas-Uélé (20029); **North Kivu burial pillar (13466)**; NK IPC/provider briefings (13910); risk communication Ituri (9736) and NK (14901); triage/screening (11305); security pillar (17085); points of entry/control (7166); logistics (6318); MHPSS (19841); PSEAH (20686) |
| `data/context-summaries/context_summary.json` | Health-worker cohort (577); harmonisation and unallocated deaths (4447); CFR drivers and "under-notification of less severe forms" (18371); **WHO 14–20 Sep community-death and onset-to-death block (23618)**; WHO safe-burial coverage and the Fataki/Mandima failure rates (14853); contact follow-up day by day (5391); Africa CDC contact-elicitation note (27173); points of entry and unswabbed intercepted bodies (6145, 8913, 13605); abscondments (9822); screening refusals (10370); NK transfer refusals (19132); treatment-capacity expansion (1655); WHO risk assessment (10726); accountability gap (26722); Bas-Uélé/Haut-Uélé constraints (2249, 8564) |
| `data/pharma-summaries/pharma_summary.json` | Vaccination — Tshopo, Bas-Uélé, the Ituri PPL launch and the WHO national total (6706, 6984) |
| `data/{context,npi,spread,pharma}-summaries/screened_reports.json` | Newest screened sources: **`2026-09-26_INSP_report.pdf`** (screened **2026-09-29**, i.e. today), `2026-09-25_INSP_report.pdf` (28 Sep), `2026-09-24_INSP_report.pdf` (27 Sep); newest AfroWHO = **`2026-09-20_afro_who_reports.pdf`** (screened 2026-09-23; external situation report 19); newest Africa CDC = `2026-09-21_bundibugyo_sitrep.pdf` (screened 2026-09-25) |
| `forecasts/underreporting/2026-09-22.csv`, `reasoning/2026-09-22_underreporting.md` | Previous round (prior, not copied) |

### 1a. Anchor determination and reconciliation

`anchor_date` = the latest date on or before the cutoff on which the DRC series reports a cumulative confirmed case or death count = **2026-09-26**. Anchor values: **8 067 cumulative confirmed cases, 3 901 confirmed deaths** (last row of `DRC_numerical_data_daily.csv`; source INSP SitRep n°135 for the reporting day of 26 September 2026, screened today). Unlike the last two rounds the anchor is **not** newer than the processed CSV — the CSV itself now carries the anchor day.

**Crude national CFR at the anchor** = 3 901/8 067. 8 067 × 0.4835 = 3 900.39; remainder 0.61/8 067 = 0.000076 → **0.483576 = 48.358%** (48.214% at the previous anchor, **+0.14 points**).

**Provincial reconciliation at the anchor (seven provinces, exact).**

- cases: Ituri 6 155 + North Kivu 1 523 + Haut-Uélé 331 + Tshopo 43 + Bas-Uélé 10 + South Kivu 3 + Sud Ubangi 2. 6 155+1 523 = 7 678; +331 = 8 009; +43 = 8 052; +10 = 8 062; +3 = 8 065; +2 = **8 067** = national ✔
- deaths: Ituri 2 834 + North Kivu 906 + Haut-Uélé 139 + Tshopo 16 + Bas-Uélé 4 + South Kivu 1 + Sud Ubangi 1. 2 834+906 = 3 740; +139 = 3 879; +16 = 3 895; +4 = 3 899; +1 = 3 900; +1 = **3 901** = national ✔

(Ituri 6 155 / 2 834 and North Kivu 1 523 / 906 and Haut-Uélé 331 / 139 and Bas-Uélé 10 / 4 are published directly in the 26 September province records; Tshopo is 43 / 16 — 43 / 15 published for 23 September, CFR 34.9%, plus the single Tshopo intra-CTE death of 24 September; South Kivu 3 / 1 and Sud Ubangi 2 / 1 are unchanged/one added case on 22 September. The seven-province sums close to the unit on both metrics, which validates the residuals.)

Provincial crude CFRs: Ituri 2 834/6 155 = **46.04%**, North Kivu 906/1 523 = **59.49%**, Haut-Uélé 139/331 = **41.99%**, Tshopo 16/43 = 37.2%, Bas-Uélé 4/10 = 40.0%, South Kivu 1/3, Sud Ubangi 1/2. INSP's own headline Ituri share checks: 6 155/8 067 = **76.30%** against INSP's published 76.3% ✔

**Direct WHO ↔ INSP reconciliation on a matching date.** WHO's **external situation report 19, data as of 20 September 2026**, publishes **7 733 cumulative confirmed cases and 3 732 confirmed deaths** (crude case fatality 48.3%) for DRC — *identical* to the processed CSV row for 2026-09-20 (7 733 / 3 732). This is the **fourth consecutive round** in which the two authoritative sources agree exactly on a matching date (report 18 matched 13 September at 7 258 / 3 510; report 17 matched 6 September; report 15 matched 23 August). Africa CDC is used only where it corroborates INSP, never as a primary.

### 1b. Internal validation of the anchor window (20–26 Sep) and data-quality defects

Daily national notifications from SitReps n°129–n°135 (`spread_summary` 923):

| Reporting day | new confirmed cases | community deaths (post-mortem swab) | intra-CTE deaths | deaths of the day |
|---|---|---|---|---|
| 20 Sep | 61 (Ituri 34, NK 23, HU 4) | 22 | 11 | 33 |
| 21 Sep | 40 (Ituri 19, NK 13, HU 5, Tshopo 3) | 14 | 13 | 27 |
| 22 Sep | 47 (Ituri 35, NK 11, Sud Ubangi 1) | 13 | 7 | 20 |
| 23 Sep | 70 (Ituri 31, NK 31, HU 6, BU 1, Tshopo 1) | 11 | 9 | 20 |
| 24 Sep | 56 (Ituri 35, NK 17, HU 3, BU 1) | 23 | 11 | 34 |
| 25 Sep | 43 (Ituri 31, NK 9, HU 3) | 10 | 9 | 19 |
| 26 Sep | 78 (Ituri 57, NK 17, HU 3, BU 1) | 34 | 15 | 49 |
| **Total** | **395** | **127** | **75** | **202** |

Arithmetic: cases 61+40 = 101; +47 = 148; +70 = 218; +56 = 274; +43 = 317; +78 = **395**, and 8 067 − 7 672 = **395** ✔. Community 22+14 = 36; +13 = 49; +11 = 60; +23 = 83; +10 = 93; +34 = **127**; intra-CTE 11+13 = 24; +7 = 31; +9 = 40; +11 = 51; +9 = 60; +15 = **75**; 127+75 = **202**, and 3 901 − 3 699 = **202** ✔. Cumulative increments equal the reported daily notifications **to the unit on all seven days — no retrospective additions at all, for the fifth consecutive week**.

Provincial case sums also close: Ituri 34+19+35+31+35+31+57 = **242** = 6 155 − 5 913 ✔; NK 23+13+11+31+17+9+17 = **121** = 1 523 − 1 402 ✔; HU 4+5+0+6+3+3+3 = **24** = 331 − 307 ✔; Tshopo 3+1 = 4 ✔; Bas-Uélé 1+1+1 = 3 ✔; Sud Ubangi 1 ✔. 242+121 = 363; +24 = 387; +4 = 391; +3 = 394; +1 = **395** ✔

**Independent laboratory cross-check, all seven days.** The day's province positives equal the day's national new confirmations on every day: 20 Sep 34+23+4+0+0 = **61** ✔; 21 Sep 19+13+5+3+0 = **40** ✔; 22 Sep 35+11+0+0+0 = 46 **+1 Sud Ubangi positive not routed through a provincial laboratory = 47** ✔; 23 Sep 31+31+6+1+1 = **70** ✔; 24 Sep 35+17+3+0+1 = **56** ✔; 25 Sep 31+9+3+0+0 = **43** ✔; 26 Sep 57+17+3+0+1 = **78** ✔. Province case increments over the window equal the province lab positives in all five reporting provinces (Ituri 242, NK 121, HU 24, Tshopo 4, Bas-Uélé 3).

**Defects, none used in arithmetic.** (i) The CSV's **death cell for 2026-09-16 is blank** (a parse gap; the value is recoverable from the GitHub series but is outside the anchor window and unused). (ii) **Recoveries are unusable after 22 September**: the metadata's parsed `national_cumulative_recovered_cases` for 23, 24 and 25 September are "70", "56" and "43" — exactly the *new confirmed cases* of those days, an obvious column mis-pick, correctly left blank in the combined CSV and discarded here; the last reliable cumulative recovery figure is **1 951 at 22 September**. (iii) `national_suspected_cases_in_isolation` drops from 885 (22 Sep) to 453 / 446 / 474 (23–25 Sep), a discontinuity of unknown cause, not used. (iv) **The Ituri burial pillar published no alert/burial/swab figures for 25 or 26 September**; the **North Kivu burial pillar published no alert/swab totals for 24 September** (only a narrative of four confirmed-case burials, two community swabs and an attack on a burial team); **Ituri ring-opening data exist only for 20–24 September**; the **North Kivu ring series is missing 24 September**. (v) INSP labels the alert table "the six reporting provinces" on 22–26 September, i.e. one of the seven provinces is absent each day.

## 2. Frame

- **Country: DRC only.** `spread_summary`'s DRC record is `status: active` with last confirmed case **2026-09-26**. Geographic extent is unchanged across the whole window: **63 of 167 health zones (37.7%)** and **246 of 3 104 health areas (7.9%)** across seven provinces (Ituri 28/36, North Kivu 16/34, Haut-Uélé 7/13, Tshopo 7/23, Bas-Uélé 3/11, South Kivu 1/34, Sud Ubangi 1/16). WHO report 19 records **14 of the 63 affected zones (22.2%)** with no new confirmed case in the 21 days to 20 September and 49 (77.8%) with at least one.
- **Anchor:** `anchor_date` = **2026-09-26**; anchors **8 067** confirmed cases and **3 901** confirmed deaths.
- No `+1..+4` horizons and no `horizon` / `days_from_anchor` columns: the estimate is for the present state at the anchor.
- Uganda, France, Germany and the readiness neighbours are out of scope this round (see the scope note above).

---

## 3. DRC — deaths

Mechanism: a death enters the confirmed count only if (a) it occurs in a designated treatment/transit centre in an already-confirmed patient, or (b) it is alerted, reached by a burial team, **post-mortem swabbed**, and the swab is positive and reported.

### Signal D1 — where confirmed deaths occur (the pool at risk of being missed) — **slightly worse**

National, 20–26 Sep (table in §1b): community **127**, intra-CTE **75**, total **202** → community share **127/202 = 62.87%**.

Series to date: 69.0% (3–5 Aug) → 58.2% (12–15 Aug) → 58.4% (16–22 Aug) → 60.7% (23–30 Aug) → 76.0% (31 Aug–5 Sep) → 68.3% (7–12 Sep) → 61.2% (13–19 Sep) → **62.9%**. The two-window decline has stalled; +1.7 points.

**WHO's independent measure agrees in level and direction** (`context_summary` 23618, 14–20 Sep): weekly confirmed deaths fell 21.8%, **community deaths 193 → 136 (−29.5%)** and deaths in treatment facilities 91 → 86 (−5.5%), so the community share fell **68.0% → 61.3%**, continuing the decline from the **peak of 75.0% (31 Aug–6 Sep)**, "although nearly two thirds of confirmed deaths still occurred in the community". WHO also records a shift in *where* community mortality occurs: **Ituri's contribution rose to 58.8% and North Kivu's fell to 33.8%**.

**Province decomposition.**

- **Ituri**: splits published on six of seven days (21–26 Sep) — community 4, 10, 7, 15, 5, 27 and intra-CTE 11, 4, 6, 5, 5, 13. Community 4+10 = 14; +7 = 21; +15 = 36; +5 = 41; +27 = **68**; intra-CTE 11+4 = 15; +6 = 21; +5 = 26; +5 = 31; +13 = **44**; 68+44 = **112**. Cumulative-death ladder 2 703 → 2 722 → 2 737 → 2 751 → 2 764 → 2 784 → 2 794 → **2 834**, increments 19, 15, 14, 13, 20, 10, 40 = **131** ✔, and 131 − 112 = 19 = the 20 September total, for which INSP published no split. Community share on the six published days **68/112 = 60.71%** (60.42% last window) — flat.
- **North Kivu**: splits published on four days (23–26 Sep) — community 4, 8, 4, 4 = **20**; intra-CTE 3, 4, 1, 1 = **9**; total 29. Community share **20/29 = 68.97%**, up from 64.06%. Provincial cumulative deaths 850 → **906** (+56) over the window, of which 29 are split-published; the 20–22 September split is not recoverable from the repo.
- **Other provinces**: Haut-Uélé +13 deaths (of which at least 6 intra-CTE: 1 on 22, 1 on 24, 3 on 25, 1 on 26 Sep), Tshopo +2 (one an intra-CTE death on 24 Sep), Bas-Uélé, South Kivu and Sud Ubangi +0.

**The WHO facility split is retained** (labelled: single stated figure, week to 20–26 July, `context_summary` 23618, **still not refreshed**): "operationally, community deaths include all deaths occurring outside designated treatment facilities even though **approximately 30% of them occur in non-designated health facilities rather than in the community**". A body in a health facility or morgue is far more likely to be alerted and swabbed than a body in a household. Corroboration at the anchor: North Kivu on 26 September had **328 patients of whom 223 in Ebola treatment centres**, i.e. **105/328 = 32.0% managed outside standard structures** — a real but narrowing stratum (42.0% last round, 49% the round before).

### Signal D2 — post-mortem swab coverage of death alerts — **Ituri flat, North Kivu near-complete**

**Ituri burial pillar** (`npi_summary` 2603; published on five of the seven days):

| Date | death alerts | safe burials | swabs | swabs/alerts | failures noted |
|---|---|---|---|---|---|
| 20 Sep | 78 (6 carried) | 61 (78.2%) | 52 | 66.67% | 13 bodies not swabbed |
| 21 Sep | 98 (4 carried) | 76 of 94 (80.9%) | 68 | 69.39% | — |
| 22 Sep | 104 (8 carried) | 76 (73.1%) | 71 | 68.27% | **19 bodies (18.3%) unswabbed** — Fataki and Mandima for lack of inputs/teams, elsewhere family refusals |
| 23 Sep | 91 (9 carried) | 55 (60.4%) | 66 | 72.53% | 25 swab failures; 11 alerts carried to the next day |
| 24 Sep | 72 (11 carried) | 54 (75.0%) | 52 | 72.22% | 9 swab failures — lack of inputs/teams at Mandima, family refusals |
| 25, 26 Sep | *not published* | — | — | — | — |

Window arithmetic: alerts 78+98 = 176; +104 = 280; +91 = 371; +72 = **443**. Swabs 52+68 = 120; +71 = 191; +66 = 257; +52 = **309**. **309/443 = 69.75%**, against 305/433 = 70.44% for 13–19 Sep — essentially flat (−0.7 points). Burials 61+76+76+55+54 = **322**; 322/443 = **72.69%** of alerts received a safe and dignified burial, down sharply from 81.52%. Swabbing and safe burial are partly decoupled (on 23 September 66 bodies were swabbed against only 55 burials), and the swab ratio is the measure that bears directly on death ascertainment.

Historical Ituri swab series: 68.2% (2–7 Aug) → 65.9% (9–14 Aug) → 63.1% (17–21 Aug) → 71.4% (23–30 Aug) → 58.6% (31 Aug–5 Sep) → 66.9% (7–12 Sep) → 70.4% (13–19 Sep) → **69.75%**. Eight-window mean: previous seven-window sum 464.5 + 69.75 = 534.25; /8 = **66.78%**. Two-window (14-day) view: **(305+309)/(433+443) = 614/876 = 70.09%**.

**WHO's national burial measure, new this round** (`context_summary` 14853, 14–20 Sep): safe-burial coverage "remained relatively high overall at **86.5% (1 176 safe and dignified burials following 1 359 death alerts)**", but **176 death alerts did not result in a safe burial**, eight burials were conducted more than 24 hours after notification, and there were "important localized gaps — the **Fataki and Mandima health zones of Ituri recording failure rates of 53.7% and 4.3%**", with six community burial teams trained and deployed in Fataki to close the gap. The Fataki figure is the single worst locality-level burial failure documented anywhere in the repo.

Directly measured stratum gradient (**12 August, still the only day INSP splits burial completion by setting**): households 43 of 59 = 72.9%, non-designated health facilities 7 of 8 = 87.5%, treatment centres 20 of 21 = 95.2% (facility/household ratio = 87.5/72.9 = **1.200**); on 14 August the 69 swabs were 64 in households and 5 in health-care establishments, so ~88% of non-ETC alerts are household deaths. Solving overall coverage `q` into strata with that mix and gradient: `0.88·h + 0.12·(1.20h) = q → h = q/1.024`.

- at q = 0.6975: **h = 0.681152**, facility = 1.20 × 0.681152 = **0.817382**
- at q = 0.7009: **h = 0.684473**, facility = **0.821368**

**North Kivu is at essentially complete post-mortem swabbing** (`npi_summary` 13466): 20 Sep 50 alerts (+19 carried), 47 burials, **50 swabbed**; 21 Sep 52 alerts (+23), 58 burials, **52 swabbed**; 22 Sep 54 alerts (+23), 55 burials, **54 swabbed without failure**; 23 Sep 55 alerts (+22), 60 burials, **55 swabbed without failure**; 24 Sep no totals published; 25 Sep 54 alerts, 51 burials, **50 swabbed** (4 failures at Beni after the previous day's Katula cemetery incident); 26 Sep 40 alerts, 35 burials (87.5%), **39 swabbed** (1 failure at Katwa from strong community resistance). Window: alerts 50+52 = 102; +54 = 156; +55 = 211; +54 = 265; +40 = **305**; swabs 50+52 = 102; +54 = 156; +55 = 211; +50 = 261; +39 = **300**. **300/305 = 98.36%**, against 267/275 = 97.09% — the highest recorded. NK death alerts remain structurally easier to swab because they are dominated by facility deaths (**37 of 49 alerts on 12 Aug, 75.5%, in health-care establishments; 37 : 8 of non-ETC alerts = 82.2%** — still the only measured split).

**Against North Kivu**: a **safe-and-dignified-burial team was attacked at the Paida cemetery (Beni health zone) on 24 September** during the burial of a confirmed case — warning shots fired, the vehicle stoned, **one death among the population and injuries among the security agents** — with "insecurity of the safe and dignified burial teams at Beni" listed as a constraint; the security pillar escorted burial and IPC teams on 20, 21, 22, 23, 24 and 26 September.

**Haut-Uélé and Bas-Uélé**: Haut-Uélé opened only **2 of 6 expected rings (33.3%) on 24 September**, decontaminated 19 of 30 households (63.3%) and visited 6 of 10 health-care establishments; its Isiro laboratory returned 24 positives on 99 samples over the window. Bas-Uélé opened both Viadana rings on 24 and 26 September and **swabbed six bodies on 26 September**, though with no safe burial carried out that day, and its newly confirmed Viadana case had to be transferred to Isiro (Haut-Uélé) for lack of a compliant centre.

**Points of entry — a new, specific ascertainment leak.** Intercepted bodies went unswabbed repeatedly: **0 of 1 in Ituri on 23 September** (a lifeless body en route from Kampala to the Nyakasanza morgue in Bunia — the alert was validated and the burial carried out but the body was not swabbed); **0 of 2 in Ituri on 24 September** against 100% in North Kivu, for a national 50% (2 of 4); another body from Uganda intercepted at the Dele point of control on 26 September.

**Coverage caveat that keeps the interval wide:** no burial-pillar health-zone reporting-completeness figure newer than **13 of Ituri's 32 health zones (40.6%) on 3 August** appears in the repo, and reporting gaps at the anchor are numerous — the **Ituri burial pillar published nothing for 25 or 26 September** (the anchor day itself), **North Kivu nothing usable for 24 September**, and INSP's alert table covers only **six of the seven provinces** on 22–26 September. The swab ratios are internally consistent but may come from the better-performing reporting minority.

### Signal D3 — deaths that never generate an alert — **mixed, net slightly better**

- Burial-pillar **alert reporting rate of 40% (11 of 25)** in Ituri, 15 July — still the only such measurement in the repo.
- Mongbwalu retrospective (18 May): 256 patient records for 1 Apr – 14 May found 57 hospital deaths, while a meeting with five health-area nurses **surfaced a further 45 community deaths never notified** → 45/102 = **44.1% invisible at outbreak start**. This is the anchor for how bad the earliest, most heavily weighted period was.
- **The national alert funnel improved markedly on verification** (`npi_summary` 793):

| Day | alerts | verified | validated suspected | investigated | transferred |
|---|---|---|---|---|---|
| 20 Sep | 1 764 | 1 746 (99.0%) | 318 | 313 (98.4%) | 127 |
| 21 Sep | 1 898 | 1 872 (98.6%) | 359 | 355 (98.9%) | 212 |
| 22 Sep | 2 806 | 2 687 (95.8%) | 449 | 427 (95.1%) | 195 |
| 23 Sep | 2 173 | 2 133 (98.2%) | 353 | 342 (96.9%) | 165 |
| 24 Sep | 1 877 | 1 851 (98.6%) | 300 | 290 (96.7%) | 175 |
| 25 Sep | 1 924 | 1 892 (98.3%) | 321 | 315 (98.1%) | 170 |
| 26 Sep | 2 340 | 2 084 (89.1%) | 355 | 338 (95.2%) | 172 |
| **Total** | **14 782** | **14 265 (96.50%)** | **2 455** | **2 380 (96.95%)** | **1 216** |

Arithmetic: alerts 1 764+1 898 = 3 662; +2 806 = 6 468; +2 173 = 8 641; +1 877 = 10 518; +1 924 = 12 442; +2 340 = **14 782**. Verified 1 746+1 872 = 3 618; +2 687 = 6 305; +2 133 = 8 438; +1 851 = 10 289; +1 892 = 12 181; +2 084 = **14 265**; 14 265/14 782 = 0.96503. Against the prior round: **verification 83.84% → 96.50% (+12.7 points)**, on alert volume 2 267/day → **2 111.7/day (−6.9%)**. WHO's own weekly measure (14–20 Sep) moves the same way: **15 668 alerts (2 238/day, up 14.3% from 13 709)**, verification **82.9% → 84.8% (13 285/15 668)** and validated-suspect investigation **95.6% → 99.5% (3 667/3 687)**.
- **But WHO's timely-isolation measure collapsed.** WHO reports that **only 1 284 of those investigated (35.0%) were isolated and transferred to treatment centres within 24 hours, down sharply from 50.4%**, "the widening gap between investigation and timely isolation and referral remaining a critical weakness of the alert-management cascade". INSP's own (untimed) transfer count is roughly flat: 1 216 of 2 455 validated = **49.53%**, against 47.89% last window. The two measure different things — WHO's is a *timeliness* measure that belongs mostly to the late-reporting story, INSP's to capture — but a person who never reaches care is also a person whose eventual death is more likely to be a community death.
- **Ituri's death-alert base improved relative to its deaths.** Death alerts 443/5 = **88.6/day** against 86.6/day last window (**+2.3%**), while Ituri's confirmed deaths fell from 20.6/day (144/7) to **18.7/day (131/7), −9.2%**: **4.74 death alerts per confirmed death, up from 4.21**. The net is widening faster than the death burden is falling.
- **WHO's earlier finding on epicentre alert investigation stands and has still not been refreshed**: alert-investigation performance 98–100% in North Kivu, Tshopo and Haut-Uélé against only **67% in Ituri** (23 August). INSP's headline percentages are of *validated suspected cases*, a much narrower denominator than all alerts.
- Refusal / insecurity / leakage drag at the anchor: the **Paida cemetery attack (24 Sep)**; a **swab refused at Katwa from strong community resistance (26 Sep)** and four failures at Beni (25 Sep); **19 Ituri bodies (18.3%) unswabbed on 22 September** and 25 swab failures on 23 September; **Fataki's 53.7% burial failure rate**; intercepted bodies unswabbed at Ituri's points of control (23 and 24 Sep); a validated live alert that **escaped before transfer at the Poipo point of control (Mongbwalu) on 24 September**, and a confirmed case **released from the CH Soccer at Nyankunde with the complicity of nursing staff**, recovered only with security support; a **refusal of transfer at the Mabakese point of control (Mambasa) on 26 September** (1 of 2 validated live suspects transferred); **46% and 32% of travellers refusing screening at the Nzebi and Pluto points of control on 25 September**; refusals of transfer by suspected cases at Butembo on 20–23 September.
- Counterweights: **North Kivu ring opening 76.28%** (209 of 274 over six days: 17/26, 83/103, 26/36, 36/46, 26/38, 21/25 — 17+83 = 100; +26 = 126; +36 = 162; +26 = 188; +21 = **209**; 26+103 = 129; +36 = 165; +46 = 211; +38 = 249; +25 = **274**), up from 65.9%; NK standards-compliant bed capacity raised **228 → 308 on 21 September** (Matanda ETC opened at Katwa, ITAV Butembo handed over) and **354 by 26 September**, with only 32.0% of patients outside standard structures.

Adopted `P(alert raised & reached | true household Ebola death)` in Ituri = **0.89** (held for a fifth round): the improved alert-per-death ratio and the jump in verification are offset by WHO's unrefreshed 67% Ituri alert-investigation finding, the Fataki 53.7% failure rate, the two missing burial-pillar days at the anchor and the unswabbed intercepted bodies. For non-designated facility deaths, `P(alert) = 0.95` (unchanged).

### Combining (DRC deaths) — arithmetic

Strata: ETC (`e`), non-designated facility (`f`), household (`c`), true shares summing to 1, stratum ascertainments `a_e`, `a_f`, `a_c`. The observed confirmed share of stratum *i* is `a_i x_i / S` with `S = Σ a_j x_j` the overall ascertainment, so `x_i = (observed_i / a_i)·S` and `Σ x_i = 1` gives **`S = 1 / Σ (observed_i / a_i)`**.

**Ituri — basis A (latest window: community share 0.6071, swab coverage 0.6975).** `a_e = 0.98`, `a_f = 0.95 × 0.817382 = 0.776513`, `a_c = 0.89 × 0.681152 = 0.606225`; observed shares `e = 0.3929`, `f = 0.6071 × 0.30 = 0.18213`, `c = 0.6071 × 0.70 = 0.42497`:

- `0.3929/0.98 = 0.400918`
- `0.18213/0.776513 = 0.234548`
- `0.42497/0.606225 = 0.701010`
- sum = 1.336476 → **S = 1/1.336476 = 0.748236**

Sensitivity to the contested WHO facility split (all 0.6071 treated as household): `0.400918 + 0.6071/0.606225 = 0.400918 + 1.001443 = 1.402361` → **S = 0.713083**. Midpoint (0.748236, 0.713083) = 0.730660 → **basis A gives a_Ituri = 0.731**.

**Ituri — basis B (14-day window: community share (87+68)/(144+112) = 155/256 = 0.6055, swab coverage 614/876 = 0.7009).** `a_f = 0.95 × 0.821368 = 0.780300`, `a_c = 0.89 × 0.684473 = 0.609181`; observed shares `e = 0.3945`, `f = 0.18165`, `c = 0.42385`:

- `0.3945/0.98 = 0.402551`
- `0.18165/0.780300 = 0.232795`
- `0.42385/0.609181 = 0.695770`
- sum = 1.331116 → **S = 0.751250**; no-split variant `0.402551 + 0.6055/0.609181 = 0.402551 + 0.993957 = 1.396508` → **S = 0.716072**. Midpoint = 0.733661 → **basis B gives a_Ituri = 0.734**.

Two-basis midpoint = (0.731 + 0.734)/2 = **0.7325** — identical to last round's, i.e. the current-period Ituri picture is unchanged.

**Adopted `a_Ituri = 0.678`, far below the current-period 0.7325.** Rationale: the estimand is the **cumulative** undercount, and the last seven days contributed only 131 of Ituri's 2 834 confirmed deaths (**4.6%**) while the last fourteen contributed 275 (**9.7%**); a cumulative rate is a death-weighted average of period-specific rates and cannot jump to the latest window's value. Explicit death-weighted update from the prior round's cumulative estimate (0.675 through 19 September on 2 703 deaths) with the new period at basis A (0.731 on 131 deaths):

`a_Ituri(26 Sep) = (2 703 × 0.675 + 131 × 0.731)/2 834 = (1 824.525 + 95.761)/2 834 = 1 920.286/2 834 = 0.677589` → **0.678**.

No upward nudge is applied this round (last round I rounded 0.6736 up to 0.675 because swab coverage had recovered). Swab coverage is flat, **burial coverage fell 81.5% → 72.7%**, WHO documented a **53.7% burial failure rate at Fataki**, and the pillar published nothing for the two days ending at the anchor. The early outbreak was demonstrably worse than any measured window (Mongbwalu, 18 May: 45 of 102 deaths, 44.1%, never notified; burial-pillar alert reporting 40% in July), which is why the cumulative value stays ~0.055 below the current-period value.

**North Kivu.** Observed composition on the four days with published splits: community 0.6897, CTE 0.3103. Because ~82.2% of NK's non-CTE death alerts arise in health-care establishments (37 : 8 on 12 Aug), corroborated by 32.0% of its patients being cared for outside standard structures, split 0.6897 as `f = 0.6897 × 0.822 = 0.566933`, `c = 0.6897 × 0.178 = 0.122767`, `e = 0.3103` (sum = 1.000000 ✔). With `a_e = 0.98`, `a_f = 0.97 × 0.9836 = 0.954092`, `a_c = 0.80 × 0.9836 = 0.786880` (the 0.9836 being the measured 98.36% swab coverage):

- `0.3103/0.98 = 0.316633`
- `0.566933/0.954092 = 0.594213`
- `0.122767/0.786880 = 0.156018`
- sum = 1.066864 → S = **0.937327**

Discounted to **a_NK = 0.90** (prior 0.89) for: the **attack on the burial team at Paida cemetery** and insecurity of burial teams at Beni; the Katwa swab refusal and the four Beni failures; **household decontamination still only 29.3–42.9% across the window with zero IPC kits provided to the households of cases on 23, 25 and 26 September**; contact follow-up 75.7–84.1%, below INSP's 85% threshold and far below WHO's 95% target; refusals of transfer by suspected cases at Butembo; and the province's continued intensification (WHO report 19: cases **+72.7%, 341 → 589** between the 21-day periods). Counterweights that lift it above last round: swab coverage **98.36%**, ring opening **76.28%** (up from 65.9%), standards-compliant beds **228 → 354** with only **32.0%** of patients outside standard structures (was 42%), positivity falling again (12.15% → **9.81%**) on higher volume, 121 providers briefed on IPC on 26 September, and continuous security escort of burial and IPC teams.

**Haut-Uélé: 0.63** (prior 0.62). Improving: cases 307 → **331** (+7.8%) and deaths 126 → **139** (+10.3%) with CFR easing 41.0% → **42.0%** (essentially flat); the Isiro laboratory returned **24 positives on 99 samples** across the window; five of the ten UNICEF decontamination vehicles received (25 Sep); 19 of 30 identified households decontaminated (63.3%, 24 Sep) and both concerned health-care establishments decontaminated. Still weak: **only 2 of 6 expected rings opened (33.3%) on 24 September**; contact follow-up 75.7–81.4%, the weakest of the large provinces; only 6 of 10 health-care establishments visited and 2 of 7 supplied with IPC kits.

**Tshopo: 0.58** (prior 0.57). Improving: vaccination reached **3 774 TPL/PPL, 32% of the 11 703 target**, by 21 September (106% of pre-registered persons, reflecting adherence after sensitisation); contact follow-up 77.5–92.7%; 47 samples analysed over the window. Against: the **Kawaki clinic's triage area found not effective (23 Sep)**; point-of-entry reporting completeness 44.4% (eight of 18) on 22 September; **6 of the 15 patients in isolation are confirmed frontline providers (24 Sep)**, i.e. the province is detecting mainly its own workforce.

**Bas-Uélé: 0.49** (prior 0.47). Improving: cases 7 → **10** and deaths 4; contact follow-up consistently **81.0–86.6%**; both Viadana rings opened on 24 and 26 September with both households decontaminated (100%, 26 Sep); **six bodies swabbed on 26 September**; the Buta transit centre bio-cleaned (21 Sep); **987 PPL vaccinated** (550 Buta, 324 Ganga, 71 Poko, 42 Viadana). Against: five to seven patients still held in the **non-compliant transit centres of Ganga, Poko, Limba and Buta** on 22, 25 and 26 September; the new Viadana case had to be sent to Isiro; **only 16 of 41 point-of-control sites activated (39%)** and none of the 11 points of entry reinforced; chlorine stock down to 25 kg and 120 litres; no PPL vaccination micro-plan in the six priority zones.

**South Kivu: 0.78** (unchanged). Record `status: ended`, no case since 29 May.

**Sud Ubangi: 0.46** (prior 0.45). Two cases, one death; contact follow-up **88.8–94.9%**, the best in the country, though on a base of ~98 contacts.

| Province | reported deaths R | ascertainment a | implied true T = R/a |
|---|---|---|---|
| Ituri | 2 834 | 0.678 | 4 179.94 |
| North Kivu | 906 | 0.90 | 1 006.67 |
| Haut-Uélé | 139 | 0.63 | 220.64 |
| Tshopo | 16 | 0.58 | 27.59 |
| Bas-Uélé | 4 | 0.49 | 8.16 |
| South Kivu | 1 | 0.78 | 1.28 |
| Sud Ubangi | 1 | 0.46 | 2.17 |
| **Total** | **3 901** | — | **5 446.45** |

Arithmetic: 2 834/0.678 = 4 179.94 (0.678 × 4 180 = 2 834.04); 906/0.90 = 1 006.667; 139/0.63 = 220.635; 16/0.58 = 27.586; 4/0.49 = 8.163; 1/0.78 = 1.282; 1/0.46 = 2.174. 4 179.94+1 006.667 = 5 186.607; +220.635 = 5 407.242; +27.586 = 5 434.828; +8.163 = 5 442.991; +1.282 = 5 444.273; +2.174 = **5 446.447**.

National death reporting rate = 3 901/5 446.447 = **0.716246** → factor 1.40. Tempered to a median of **0.706** because:

1. `a_Ituri` rests on assumed stratum ascertainments and on WHO's single-stated 30% facility figure, itself now **two months old and unrefreshed**;
2. **WHO measures Ituri's alert-investigation performance at only 67%** against INSP's headline ~97% of validated suspects, and that figure has still not been refreshed;
3. **WHO finds only 35.0% of investigated suspected cases isolated and transferred within 24 hours, down sharply from 50.4%** — even read as mostly a delay signal, it means the system loses sight of people it has itself validated;
4. **408 confirmed deaths that occurred in Ituri treatment centres were still "to be allocated" by health zone on 8 September**, the last figure in the repo — 408/2 834 = **14.4%** of the province's confirmed deaths cannot be attributed to a zone, and the figure is now **eighteen days stale**;
5. the **Ituri burial pillar published nothing for 25 or 26 September** (the anchor day itself), **North Kivu nothing usable for 24 September**, Ituri ring data stop at 24 September, and INSP's alert table covers six of seven provinces on five of the seven days;
6. new adverse specifics: **Fataki's 53.7% burial failure rate**, Ituri burial coverage **81.5% → 72.7%**, **19 unswabbed bodies (18.3%) on 22 September and 25 swab failures on 23 September**, **intercepted bodies unswabbed at Ituri's points of control on 23 and 24 September**, and the **armed attack on a burial team at Paida cemetery**;
7. the cumulative-vs-current mismatch — the last seven days contributed 202 of 3 901 deaths (**5.2%**) and the last fourteen 426 (**10.9%**), so ~89–95% of the cumulative count comes from earlier, worse-ascertained periods.

Offsetting considerations that stop the tempering going deeper: **national alert verification 83.84% → 96.50%** and WHO's 82.9% → 84.8% on higher volume, validated-suspect investigation **95.6% → 99.5%**, **North Kivu post-mortem swabbing at 98.36%**, and the continuing **geographic redistribution toward the better-ascertained province** — North Kivu's share of cumulative confirmed deaths rose 850/3 699 = 22.98% → **906/3 901 = 23.22%**, and WHO report 19 records NK cases **+72.7%** against Ituri **−25.8% (1 255 → 931)** between 21-day periods. Because NK's death ascertainment (0.90) is far higher than Ituri's (0.678), that drift raises the national blend.

**Adopted DRC deaths: `reporting_rate` median 0.706** (factor 1.42), 90% **[0.540, 0.858]**.

**Interval construction.** The 90% bounds are stressed-input corners of the same estimator, adjusted downward/inward for the cumulative estimand:

- **hi90 0.858** — best case: Ituri community share at 0.48 (below the window mean of 60.7% but above the best published day, 21 Sep at 4/15 = 26.7%) so `e = 0.52`, `f = 0.144`, `c = 0.336`; swab coverage 0.82 (above the window's best day, 72.5% on 23 Sep, reflecting North Kivu's demonstrated attainability) → `h = 0.82/1.024 = 0.800781`, facility = 0.960938; `a_c = 0.95 × 0.800781 = 0.760742`, `a_f = 0.97 × 0.960938 = 0.932110`, `a_e = 0.98`: `0.530612 + 0.154488 + 0.441675 = 1.126775` → a_Ituri = 0.887487. With NK 0.97, HU 0.79, Tshopo 0.73, Bas-Uélé 0.66, SK 0.90, Sud Ubangi 0.65: T = 3 193.28 + 934.02 + 175.95 + 21.92 + 6.06 + 1.11 + 1.54 = 4 333.88, r = 3 901/4 333.88 = **0.9001** → hi90 set at **0.858**, below the raw corner (the same proportional haircut, ×0.953, as last round) because it compounds the best value of every input while ~95% of the cumulative deaths come from earlier, demonstrably worse periods.
- **lo90 0.540** — worst case: Ituri community share at its observed window high **0.750** (24 Sep, 15/20), no facility split, swab coverage at the worst observed day **0.667** (52 of 78 on 20 Sep) → `h = 0.6667/1.024 = 0.651074`, `a_c = 0.75 × 0.651074 = 0.488306`, `a_e = 0.95`: `0.25/0.95 = 0.263158`, `0.75/0.488306 = 1.535921`, sum 1.799079 → a_Ituri = 0.555840. With NK 0.79, HU 0.45, Tshopo 0.39, Bas-Uélé 0.32, SK 0.62, Sud Ubangi 0.31: T = 5 098.60 + 1 146.84 + 308.89 + 41.03 + 12.50 + 1.61 + 3.23 = 6 612.70, r = **0.5899** → lo90 set at **0.540**, *below* the raw corner because this corner is built only from the latest window's worst days, whereas the estimand is cumulative and the earliest phase is documented as far worse than anything measured since (Mongbwalu, 18 May: 44.1% of deaths never notified; Ituri burial-pillar alert reporting 40% in July), and ~95% of cumulative deaths occurred before this window.

The interval is essentially as wide as last round's ([0.535, 0.855] on a median of 0.702), shifted up by 0.004: nothing this round narrowed the fundamental uncertainty — the Ituri burial pillar again missed two days, WHO's 30% facility split and 67% Ituri alert-investigation figures remain unrefreshed, and the 24-hour isolation rate collapsed.

**Intermediate quantiles** are a Gaussian shape mapped onto the two half-widths `L = 0.706 − 0.540 = 0.166` and `U = 0.858 − 0.706 = 0.152`. The fraction of the 90% half-width at each percentile is `z_p/z_0.05` with `z_0.05 = 1.6449`:

| percentile | 10th | 15th | 20th | 25th | 30th | 35th | 40th | 45th |
|---|---|---|---|---|---|---|---|---|
| `z` | 1.2816 | 1.0364 | 0.8416 | 0.6745 | 0.5244 | 0.3853 | 0.2533 | 0.1257 |
| fraction | 0.77914 | 0.63006 | 0.51164 | **0.41005** | 0.31880 | 0.23424 | 0.15399 | 0.07642 |

(The 25th-percentile fraction **0.41005** reproduces the "0.410 shape rule" used in all nine previous rounds for `lo50`/`hi50`, so the method is unchanged and merely extended to the finer grid.)

Deaths `reporting_rate`, lower side (`median − fraction × 0.166`):
`lo80 = 0.706 − 0.77914×0.166 = 0.706 − 0.129337 = 0.577`; `lo70 = 0.706 − 0.104590 = 0.601`; `lo60 = 0.706 − 0.084932 = 0.621`; `lo50 = 0.706 − 0.068068 = 0.638`; `lo40 = 0.706 − 0.052921 = 0.653`; `lo30 = 0.706 − 0.038884 = 0.667`; `lo20 = 0.706 − 0.025562 = 0.680`; `lo10 = 0.706 − 0.012686 = 0.693`.
Upper side (`median + fraction × 0.152`): `hi10 = 0.706 + 0.011616 = 0.718`; `hi20 = 0.706 + 0.023406 = 0.729`; `hi30 = 0.706 + 0.035604 = 0.742`; `hi40 = 0.706 + 0.048458 = 0.754`; `hi50 = 0.706 + 0.062328 = 0.768`; `hi60 = 0.706 + 0.077769 = 0.784`; `hi70 = 0.706 + 0.095769 = 0.802`; `hi80 = 0.706 + 0.118429 = 0.824`.

**Implied true deaths (context only):** median **5 526** (3 901/0.706 = 5 525.5); 50% 5 079–6 114 (3 901/0.768 = 5 079.4; 3 901/0.638 = 6 114.4); 90% 4 547–7 224 (3 901/0.858 = 4 546.6; 3 901/0.540 = 7 224.1).

## 4. DRC — cases

### Signal C1 — apparent CFR vs a repo-derived expected CFR

Observed crude CFR across the window: 48.26% (20 Sep) → 48.36% (21) → 48.32% (22) → 48.15% (23) → 48.24% (24) → 48.22% (25) → **48.358% at the anchor** (3 901/8 067). Essentially flat, **+0.14 points** from the previous anchor's 48.214%. WHO (report 19 / `context_summary` 23618) continues to attribute the level to late detection, not to increased severity — a **median interval of eight days from symptom onset to death, with almost half of deaths in the first week of illness**, and "the continued predominance of deaths outside designated treatment centres suggests that many patients are still being detected late in the course of illness or after death". INSP calls the high lethality compatible with "late detection of cases and **under-notification of less severe forms**". Direction: an elevated apparent CFR ⇒ the mild/moderate tail of cases is missing.

**Allowance for deaths not yet occurred or reported.** The estimand is cases by onset and deaths by date of death, so a rising cohort of recent cases whose deaths lie in the future would *deflate* the observed CFR, not inflate it — the bias runs the wrong way to explain a 48% CFR. With the outbreak's 21-day trajectory now mildly declining nationally and the onset-to-death interval a median of eight days, the censoring correction to the observed CFR is small and negative; it is absorbed inside the wide expected-CFR band below rather than applied as a point adjustment.

**Benchmark (labelled: in-repo derived, uncertain; not an external literature value).** No external or historical BDBV CFR band appears anywhere in this repo — WHO states only that this is the largest BDBV outbreak ever recorded — so none is used. The expected-true-CFR band is built from the best-ascertained in-repo observations, each of which is itself an *upper* bound on the true CFR (each population also misses mild cases), except Uganda's closed count which is a *lower* anchor:

| In-repo anchor | value at the anchor | movement since last round |
|---|---|---|
| **Uganda, final (closed count)** | 2/20 = **10.0%** confirmed-only; 3/21 = **14.3%** with WHO's probable | unchanged — **floor** |
| **Damas HZ (Ituri)** | 9/40 = **22.50%** | unchanged |
| **Bambu HZ (Ituri)** | 46/201 = **22.89%** | 20.21% → 22.89% ↑ |
| INSP 2–4 Jul, 392 recorded deaths | in-hospital case fatality **24.4%** vs community 31.9% | unchanged (stale) |
| **WHO health-worker cohort** | 167 infections, 47 deaths = **28.14%** | unchanged — **not refreshed**; WHO reports six further HCW infections in the week to 20 Sep |
| **Nyankunde HZ (Ituri)** | 36/127 = **28.35%** | 28.57% → 28.35% ↓ |
| **National in-facility resolved outcomes (17–22 Sep)** | 71 intra-CTE deaths vs 153 recoveries → **31.70%** | 33.51% → 31.70% ↓ |
| **Kalunguta HZ (North Kivu)** | 16/51 = **31.37%** | new this round |
| **Bunia HZ (Ituri)** | 543/1 697 = **32.00%** | 31.26% → 32.00% ↑ |
| **Tchomia HZ (Ituri)** | 25/76 = **32.89%** | 33.33% → 32.89% ↓ |
| **Rwampara HZ (Ituri)** | 363/1 078 = **33.67%** | 33.65% → 33.67% ~ |
| **Mabalako HZ (North Kivu)** | 11/31 = **35.48%** | new this round |
| **Nizi HZ (Ituri)** | 277/771 = **35.93%** | 36.34% → 35.93% ↓ |
| **Wamba HZ (Haut-Uélé)** | 40/109 = **36.70%** | 34.34% → 36.70% ↑ |
| North Kivu intra-CTE mortality | **42%** (third week of August; **still not refreshed**) | unchanged |
| **Mongbwalu HZ (index zone)** | 326/697 = **46.77%** | 46.50% → 46.77% ↑ |
| Haut-Uélé in-hospital lethality | Pawa **82.4%**, Isiro **51%** (stale) | unchanged — extreme upper end |

Arithmetic for the moved/new anchors: 46/201 = 0.228856; 36/127 = 0.283465; 16/51 = 0.313725; 543/1 697 = 0.319976; 25/76 = 0.328947; 363/1 078 = 0.336735; 11/31 = 0.354839; 277/771 = 0.359274; 40/109 = 0.366972; 326/697 = 0.467719. National in-facility resolved: intra-CTE deaths 17–22 Sep = 18+12+10+11+13+7 = **71**; recoveries 1 951 (22 Sep) − 1 798 (16 Sep) = **153**; 71/(71+153) = 71/224 = **0.316964**.

**Adopted expected-true-CFR band 0.200–0.335, central 0.255** (from 0.195–0.335, central 0.255). Only the lower bound moves, and only because **Bambu — the lowest sizeable-zone anchor — rose from 20.21% to 22.89%**, so nothing in the repo now sits below ~22.5% except Uganda's closed 10.0–14.3% floor. The centre is unchanged because the refreshed anchors moved both ways and cancel: up Bambu (+2.68), Wamba (+2.36), Bunia (+0.74), Mongbwalu (+0.27); down in-facility resolved (−1.81), Tchomia (−0.44), Nizi (−0.41), Nyankunde (−0.22); flat Rwampara, health-worker cohort, Damas. The centre stays well below the best-ascertained DRC anchors (health-worker cohort 28.1%, Nyankunde 28.4%, Kalunguta 31.4%, in-facility resolved 31.7%, Bunia 32.0%), all of which are themselves upper bounds, and well above Uganda's floor.

Arithmetic, from `C_rep/C_true = (D_rep/D_true) × (CFR_true/CFR_obs)` with `CFR_obs = 3 901/8 067 = 0.483576`:

- central: `0.255/0.483576 = 0.527318` (check: 0.483576 × 0.527318 = 0.255000 ✔); `r_C = 0.706 × 0.527318 = **0.372287**` (factor 2.69)
- `CFR_true 0.335, r_D 0.858` → `0.692756 × 0.858 = 0.594385`
- `CFR_true 0.200, r_D 0.540` → `0.413580 × 0.540 = 0.223333`

Upper bound on the bias, for context: among **resolved** confirmed cases only, at the last matched date at which recoveries are reliable (22 September: 3 779 deaths, 1 951 recoveries) the apparent CFR = 3 779/5 730 = **65.95%** (66.72% last round); this is inflated by right-censoring (recovery needs two negative controls), so the cumulative 48.36% is used as the central observed CFR and 66.0% only as evidence that the recovering tail is badly under-captured.

### Signal C2 — cases arising outside known transmission chains (net: **slightly negative**, still the largest case-side gap)

- WHO (5 Jul): only **32.4%** of confirmed cases were detected through contact follow-up; INSP (12 Jul): cumulatively only **15–20%** of cases are linked to a registered contact. No later national figure exists in the repo; carried forward qualitatively.
- Contact follow-up (`npi_summary` 1775 / `context_summary` 5391), 20–26 Sep: 81.4% (20 Sep, five provinces listed), 26 707/31 612 = 84.5% (21), 25 652/32 745 = 78.3% (22), 26 980/32 342 = 83.4% (23), 23 392/29 542 = 79.2% (24), 23 364/30 018 = 77.8% (25), **23 187/31 034 = 74.7% (26 Sep, the anchor day and the window's worst)**. Aggregate over the six days with published denominators: seen 26 707+25 652 = 52 359; +26 980 = 79 339; +23 392 = 102 731; +23 364 = 126 095; +23 187 = **149 282**; denominators 31 612+32 745 = 64 357; +32 342 = 96 699; +29 542 = 126 241; +30 018 = 156 259; +31 034 = **187 293**; **149 282/187 293 = 79.70%**, against 85.53% last round — **down 5.8 points** and below INSP's own 85% threshold on six of seven days. INSP states explicitly on 21, 22, 23, 24, 25 and 26 September that **no province followed up all of its contacts**. Provincial detail at the anchor: Sud Ubangi 88.8% (87/98), Bas-Uélé 86.6% (123/142), Haut-Uélé 79.1% (778/984), North Kivu 75.7% (11 819/15 611), Ituri 73.2% (9 829/13 424).
- **WHO's target is far higher than INSP's, and the workload exploded.** WHO (14–20 Sep): **an average of 32 292 contacts requiring daily follow-up, up 22.4% from 26 373**, with follow-up performance **85.6% → 85.8%**, still below its **95% operational target**.
- **Contact elicitation, the deeper deficit — still improving.** Africa CDC's note (`context_summary` 27173, briefs to mid-August — **still not refreshed**) states the follow-up rate "measures follow-up of already listed contacts only"; with about **eight contacts listed per confirmed case against a target of 40–60, actual contact-tracing coverage was 17.7–26.5%** of expected contacts. Repeating that calculation on anchor data: cases in the 21 days to 26 Sep = 8 067 − 6 604 (5 Sep) = **1 463**, against **31 034 contacts to follow = 21.21 contacts listed per recent case**, i.e. 21.21/60 = **35.4%** to 21.21/40 = **53.0%** of target — up from 33.7–50.5% last round and 26.5–39.8% the round before. The register is still ~2× too small but is filling. (Caveat: my denominator convention is Africa CDC's but the register also carries contacts of older cases, so 21.2 is an upper estimate.)
- **Ring opening: Ituri fell back, North Kivu improved.** Ituri (published 20–24 Sep only): 13/41 (31.7%), 21/41 (51.2%), 16/44 (36.4%), 15/30 (50.0%), 16/27 (59.3%) → opened 13+21 = 34; +16 = 50; +15 = 65; +16 = **81** of 41+41 = 82; +44 = 126; +30 = 156; +27 = **183** = **44.26%**, against 53.55% last round; gaps in ring opening persisted at Komanda, Mangala and Mandima. Household decontamination in Ituri remained high (96.3%, 100%, 95.3%, 96.2%, 100%). **North Kivu opened 209 of 274 (76.28%)** over six days, up from 65.9%.
- Net: still the single largest case-side gap — roughly half of identified Ituri rings go unopened, the contact register is ~2× too small, WHO's 95% follow-up target is missed by ~9 points and INSP's measured follow-up fell 5.8 points — but North Kivu's ring gain and the filling register partly offset, so the direction is **slightly negative**.

### Signal C3 — testing breadth / positivity (net: **clearly better**, the round's largest reversal)

- **National testing volume rose and national positivity fell sharply.** From `npi_summary` 3381: 20 Sep Ituri 116 (34 pos), NK 229 (23), HU 13 (4), Tshopo 7 (0), Bas-Uélé 30 (0) = **395 samples, 61 positives**; 21 Sep 172 (19), 180 (13), 27 (5), 4 (3), 1 (0) = **384, 40**; 22 Sep **328, 47** (Ituri 190/35, NK 130/11, HU 2, Tshopo 4, BU 2); 23 Sep **453, 70** (257/31, 162/31, 26/6, 4/1, 4/1); 24 Sep **446, 56** (202/35, 218/17, 12/3, 8/0, 5/1); 25 Sep **474, 43** (315/31, 135/9, 10/3, 13/0, 1/0); 26 Sep **422, 78** (212/57, 179/17, 9/3, 7/0, 15/1). Seven-day totals: 395+384 = 779; +328 = 1 107; +453 = 1 560; +446 = 2 006; +474 = 2 480; +422 = **2 902 samples** at **414.6/day**, with **395 positives = 13.61%**. Against the prior window's **376.3 samples/day at 17.92%**: **volume +10.2%, positivity −4.3 points**.
- **Ituri, last round's problem, reversed.** Window **242 positives of 1 464 samples = 16.53%** at **209.1 samples/day**, against 298/1 311 = 22.73% at 187.3/day — **volume +11.6% and positivity down 6.2 points**, while daily confirmations were roughly flat (34.6/day vs 42.6/day, i.e. falling). A widening net against falling incidence is the opposite of the rationing signature that drove last round's downward tilt.
- **North Kivu continued to widen**: 121 positives of **1 233 samples = 9.81%** at 176.1/day, against 133/1 095 = 12.15% at 156.4/day, even as the province's confirmed cases rose 72.7% over 21 days.
- Haut-Uélé 24 of **99 samples (24.24%)** at 14.1/day; Tshopo 4 of 47; Bas-Uélé 3 of 58.
- **Capacity is not the binding constraint.** WHO (20 Sep) reports the laboratory network has grown from two laboratories at onset to **26 active laboratories** — ten open RT-PCR platforms and 16 near-point-of-care platforms — for a reported combined capacity of **more than 4 700 samples per day**. The country analysed **414.6 samples/day**, ~9% of installed capacity. What limits case ascertainment is who gets referred and sampled, not laboratory throughput.
- Alert **verification rose 83.84% → 96.50%** (WHO's own measure 82.9% → 84.8%) and validated-suspect investigation **95.6% → 99.5%**.
- Against: **WHO's 24-hour isolation-and-transfer rate collapsed 50.4% → 35.0%**; INSP's untimed transfer ratio is roughly flat at 49.5% of validated suspects.

### Signal C4 — cases entering the count only at death (net: **worse**, Ituri-driven)

Nationally, community deaths confirmed by post-mortem swab against new confirmations, 20–26 Sep: **127/395 = 32.15%**, against 137/472 = 29.03% for 13–19 Sep. Ituri (six published days): 68 community deaths against the 208 confirmations of those days (19+35+31+35+31+57) = **32.69%**, against 29.19%. **North Kivu (four published days): 20 against 74 = 27.03%, against 30.83%** — improved. So the share of new confirmations that enter the count only as corpses rose by three points nationally, driven wholly by Ituri and heavily by a single outlier day (26 September: 34 community deaths among 78 new confirmations, 43.6%).

### Signal C5 — care-seeking and access barriers (net: roughly neutral, faint positive)

Improvements: Ituri's treatment capacity is now comfortable — **380–385 patients for 1 015 installed beds (37.4–37.9% occupancy)** on 25 and 26 September, with 71–73 new admissions per day; **773 patients in isolation or in treatment centres nationally** at the anchor; **North Kivu's capacity expanded materially** — standards-compliant beds **228 → 308 on 21 September** (Matanda ETC opened in Katwa, ITAV treatment centre and laboratory handed over in Butembo) and **354 by 26 September**, with 223 of 328 patients in ETCs, i.e. **32.0% outside standard structures, down from 42.0%**; construction continuing on the Musienene (NK), Bafwasende (Tshopo) and Buta (Bas-Uélé) structures; WHO records **14 screening stations established in health-care facilities** in the week to 20 September; the customary chiefs of Komanda and Lolwa publicly committed to supporting the response (21 Sep).

Deteriorations: **abscondment and leakage in Ituri** — a validated live alert escaped before transfer at the Poipo point of control (24 Sep) and a confirmed case was released from the CH Soccer at Nyankunde with the complicity of nursing staff and had to be recovered under security escort; **refusal of transfer at the Mabakese point of control (26 Sep)**, only 1 of 2 validated live suspects transferred; **46% and 32% of travellers refusing screening at the Nzebi and Pluto points of control (25 Sep)**; refusals of transfer by suspected cases at Butembo (20–23 Sep); Bas-Uélé patients still in non-compliant transit centres with 39% of point-of-control sites activated; insufficiency of mobility for point-of-entry work at Rwampara, Nizi and Bunia and of transport for IPC and burial teams at Kilo, Nia-Nia, Mandima and Fataki (23–25 Sep); no IPC kit provided to the households of cases in North Kivu on 23, 25 or 26 September; WHO's risk assessment for DRC remains **very high** (20 Sep), citing sustained transmission, continued geographic expansion, high mortality, population mobility, insecurity and persistent response challenges.

**No vaccine-driven mild-breakthrough correction is applied.** WHO (20 Sep) puts cumulative ERVEBO vaccination at **4 944 people across 12 active health zones in five provinces** — Tshopo 3 774 (32% of its 11 703 target) and Bas-Uélé 987 dominate, and Tshopo plus Bas-Uélé hold **53 of 8 067 cumulative cases (0.66%)**. **Ituri's frontline-provider vaccination launched at Bunia on 19 September and had reached 30 people by 20 September**; North Kivu's had **still not started** as of 26 September. ERVEBO use for BDBV remains within a research context and the repo makes no claim about cross-protection against Bundibugyo virus. The programme is therefore far too small and too recent to have created a detectable mild-breakthrough pool at the anchor. To be revisited.

### Signal C6 — count harmonisation / backfill (reduces the *permanent* undercount, but no help again)

Cumulative increments track the daily notifications **exactly** across all seven days of the window (395 = 395 cases, 202 = 202 deaths), with **no retrospective additions whatsoever, for the fifth consecutive week**. Standing incompleteness: **408 Ituri treatment-centre deaths still "to be allocated" by health zone as of 8 September** — the last figure published in the repo, now eighteen days stale — and INSP labelling its alert table "the six reporting provinces" on five of the seven days.

**Treatment:** backfill is *not* permanent undercount, and the anchor counts already contain what has been absorbed — so it **reduces** the estimated permanent undercount. But with zero batch reconciliation for five consecutive weeks, essentially none of the missing mass was newly captured, which argues against pushing the case reporting rate up on this signal.

### Signals the permitted evidence does not let me assess

- Any serosurvey, household survey or capture–recapture study of unascertained infection: **none exists in this repo**, for DRC or for BDBV generally.
- The true mild/asymptomatic fraction of BDBV infection: no in-repo estimate; the whole case-side correction therefore runs through the CFR ratio and is only as good as the expected-CFR band.
- Whether the ~50–65% of validated suspects never transferred were later confirmed, reclassified or lost: the repo does not say.
- Whether the 408 unallocated Ituri treatment-centre deaths are already inside the national cumulative (they appear to be, since province sums close exactly) or partially outside it: only the health-zone attribution is documented as missing.
- Post-mortem swab *sensitivity* and any laboratory/sample-handling detail: deliberately out of scope under the safety boundary; only the high-level population coverage ratios (swabs ÷ death alerts) are used.

### Combining (DRC cases)

Central: `r_C = r_D(0.706) × CFR_true(0.255) / CFR_obs(0.483576) = 0.706 × 0.527318 = **0.372287**`. Adjustments: **C2 slightly negative** (follow-up 85.5% → 79.7%, Ituri rings 53.6% → 44.3%, against NK rings 65.9% → 76.3% and contacts/recent case 20.2 → 21.2); **C3 clearly positive** (national positivity 17.92% → 13.61% on +10.2% volume; **Ituri positivity 22.73% → 16.53% on +11.6% volume**, reversing last round's single worst signal; verification 83.8% → 96.5%; investigation 95.6% → 99.5% — partly offset by WHO's 24-hour isolation 50.4% → 35.0%); **C4 negative** (national 29.0% → 32.2%, Ituri 29.2% → 32.7%, though NK improved and one outlier day carries much of it); **C5 faintly positive** (NK beds 228 → 354 and outside-structure share 42% → 32%, against abscondments, transfer refusals and 46%/32% screening refusals); **C6 offers nothing** again. Net: a **slight positive tilt** — C3's reversal is the best-measured single move of the round and bears directly on case (not death) ascertainment, while C4's deterioration is partly an artefact of 26 September — so the median is set just **above** the C1 central value.

**Adopted DRC cases: `reporting_rate` median 0.375** (factor 2.67), 90% **[0.237, 0.563]**.

The 90% bounds are the joint spread of `CFR_true ∈ [0.200, 0.335]` and `r_D ∈ [0.540, 0.858]`, giving raw corners **0.2233 / 0.5944**, damped inward using the same proportional damping as the nine previous rounds (×0.632, ×1.500 about the median) because the two inputs are **not independent** — both are driven by the same community-death and late-detection dynamics, so the raw corners double-count. Arithmetic: 0.375 × 0.632 = 0.237000 → **0.237**; 0.375 × 1.500 = 0.5625 → **0.563**. Both damped values sit inside the raw corners (0.2233 < 0.237; 0.563 < 0.5944) ✔.

**Intermediate quantiles** use the identical Gaussian fractions, with `L = 0.375 − 0.237 = 0.138` and `U = 0.563 − 0.375 = 0.188`:
`lo80 = 0.375 − 0.77914×0.138 = 0.375 − 0.107521 = 0.267`; `lo70 = 0.375 − 0.086948 = 0.288`; `lo60 = 0.375 − 0.070606 = 0.304`; `lo50 = 0.375 − 0.056587 = 0.318`; `lo40 = 0.375 − 0.043994 = 0.331`; `lo30 = 0.375 − 0.032325 = 0.343`; `lo20 = 0.375 − 0.021251 = 0.354`; `lo10 = 0.375 − 0.010546 = 0.364`.
`hi10 = 0.375 + 0.07642×0.188 = 0.375 + 0.014367 = 0.389`; `hi20 = 0.375 + 0.028950 = 0.404`; `hi30 = 0.375 + 0.044037 = 0.419`; `hi40 = 0.375 + 0.059934 = 0.435`; `hi50 = 0.375 + 0.077089 = 0.452`; `hi60 = 0.375 + 0.096188 = 0.471`; `hi70 = 0.375 + 0.118451 = 0.493`; `hi80 = 0.375 + 0.146478 = 0.521`.
(The raw 50% corners from the CFR formula, `r_D ∈ [0.638, 0.768]` × `CFR_true ∈ [0.225, 0.290]`, are 0.2969 / 0.4606 — bracketing the damped 0.318 / 0.452, as intended.)

**Implied true cases (context only):** median **21 512** (8 067/0.375 = 21 512.0); 50% 17 847–25 368 (8 067/0.452 = 17 847.3; 8 067/0.318 = 25 368.0); 90% 14 329–34 038 (8 067/0.563 = 14 328.6; 8 067/0.237 = 34 037.9). Implied true CFR = 5 525.5/21 512.0 = **25.69%** (equivalently 0.483576 × 0.375/0.706 = 0.256857), sitting inside the adopted 0.200–0.335 benchmark band just above its 0.255 centre — the small excess being exactly the deliberate positive tilt applied for C3.

## 5. Why cases and deaths differ

| metric | median `reporting_rate` | why |
|---|---|---|
| **deaths** | **0.706** (factor 1.42) | Deaths are actively hunted. **North Kivu post-mortem-swabbed 98.36% of its death alerts** and Ituri 69.75%, with WHO putting national safe-burial coverage at 86.5% (1 176 of 1 359 alerts); **~37% of confirmed deaths now occur inside designated centres** and a further ~19% in non-designated facilities, where capture is good; 2 380 of 2 455 validated suspects (97.0%) were investigated and national alert verification reached 96.5%. The residual loss is concentrated in household deaths in a handful of zones (Fataki 53.7% burial failure), in bodies refused for swabbing, and in the demonstrably worse earliest phase of the outbreak, which carries ~90% of the cumulative count. |
| **cases** | **0.375** (factor 2.67) | Cases require a living person to present *and* be tested. On the anchor day the system confirmed **78 cases from 422 analysed samples and 2 340 alerts**, with **68–85% of cases arising outside known contact chains**, ~21 contacts listed per recent case against a 40–60 target, **only 81 of 183 identified Ituri rings opened (44.3%)**, national contact follow-up at **74.7% on the anchor day** against WHO's 95% target, **only 35.0% of investigated suspects isolated within 24 hours**, and **32.2% of new confirmations arriving only as corpses**. The mild and moderate tail never enters the count at all — which is precisely what a 48.4% apparent CFR against a 20–33.5% best-ascertained benchmark implies. |

The ratio 0.706/0.375 = 1.88: for every confirmed death there are, on this estimate, about 1.9 times fewer "missing" deaths than "missing" cases in proportional terms. The two are estimated jointly (the case rate is derived from the death rate through the CFR ratio), so they move together, but their gap is set entirely by the CFR evidence and is the largest single judgment in this file.

## 6. Main uncertainties

1. **The expected-true-CFR benchmark dominates the case estimate and is not an external value.** Nothing of that kind exists in this repo. It is built from in-repo best-ascertainment observations (Uganda 10.0%/14.3%; Damas 22.50%; Bambu 22.89%; INSP in-hospital 24.4%; WHO health-worker cohort 28.14%; Nyankunde 28.35%; in-facility resolved 31.70%; Kalunguta 31.37%; Bunia 32.00%; Tchomia 32.89%; Rwampara 33.67%; Mabalako 35.48%; Nizi 35.93%; Wamba 36.70%; NK intra-CTE 42%; Mongbwalu 46.77%; Haut-Uélé Pawa 82.4% / Isiro 51%). Every DRC anchor over-estimates the true CFR and Uganda's under-estimates it for DRC care conditions, so the adopted **0.200–0.335** band brackets them rather than resolving them. **Labelled uncertain.** If the band's centre were 0.235 the case reporting rate would fall to **0.343**; at 0.275 it would rise to **0.402**.
2. **Ituri's swab coverage has plateaued near 70% but the pillar stopped reporting at the anchor.** Coverage went 71.4% → 58.6% → 66.9% → 70.4% → **69.75%** across five windows, eight-window mean 66.78%. The 69.75% rests on five days; **no Ituri burial-pillar figures at all were published for 25 or 26 September**, the two days closest to the anchor. The adopted `a_Ituri = 0.678` is a death-weighted cumulative update, not the current-period value (0.731), precisely because ~95% of Ituri's cumulative deaths occurred earlier.
3. **Ituri's burial coverage fell 8.8 points (81.5% → 72.7%) while its swab coverage held.** I have treated the swab ratio as the binding measure because it is the direct mechanism by which a death becomes a *confirmed* death, and because on 23 September swabs (66) exceeded burials (55). If instead the burial fall signals a genuine loss of reach into households, `a_Ituri` is too high.
4. **North Kivu's community-death share rose 5 points (64.1% → 69.0%) on only four published days**, while its swab coverage rose to 98.36% and WHO records NK's *contribution* to national community mortality falling to 33.8%. These pull in opposite directions; adopted `a_NK = 0.90`, below the raw model output of 0.9373.
5. **WHO's timely-isolation measure collapsed from 50.4% to 35.0% and I have only partly priced it.** If two thirds of people the system itself validates as suspects are not brought into care within a day, both metrics are worse than stated — but the repo does not say what became of them, and the measure is partly about *delay* (the separate late-reporting task) rather than permanent loss. Treated as a directional discount on the national blend, not as a multiplier.
6. **Points-of-entry swabbing of intercepted bodies is a documented, unquantified leak.** Ituri swabbed 0 of 1 intercepted bodies on 23 September and 0 of 2 on 24 September (national 2 of 4), with a further body from Uganda intercepted on 26 September. The numbers are tiny but the mechanism — cross-border repatriation of bodies without post-mortem ascertainment — is one the repo has flagged repeatedly since July and cannot be sized.
7. **The contact-register deficit remains the largest unquantified case-side gap, but it keeps closing.** Africa CDC's note (≈8 contacts per case against a 40–60 target ⇒ 17.7–26.5% true coverage) has **not been refreshed since mid-August**; my anchor recomputation (31 034 contacts / 1 463 cases in the previous 21 days ≈ 21.2 per case ⇒ 35.4–53.0% of target) is my own arithmetic on two in-repo numbers and uses a register that also contains contacts of older cases, so it is an upper estimate. Taken literally either version would imply a lower case reporting rate than 0.375; both are treated as directional signals, not multipliers, because contacts missed are not the same as cases missed.
8. **Ituri's testing reversal may be an artefact of composition.** Samples rose 187.3 → 209.1/day (+11.6%) while positivity fell 22.73% → 16.53%. That is the signature of a widening net — but Ituri's incidence also fell 25.8% over 21 days, so part of the positivity fall is mechanical. It drove the small upward tilt of the case median off the C1 value and is the main reason the case median moved up rather than down.
9. **Backfill vs permanent undercount cannot be cleanly separated, and for a fifth week there was none.** Every increment across the seven-day window equals the day's notifications exactly. Less of the missing mass was newly captured (worse ascertainment), but also less risk that these estimates count as "never captured" what is merely queued. **408 Ituri treatment-centre deaths remain unallocated by health zone** on the last figure in the repo (8 September), now eighteen days stale — 14.4% of the province's confirmed deaths.
10. **Missing data at the anchor is not trivial.** Recoveries are unusable after 22 September (the 23–25 September values are mis-parsed new-case counts); the suspected-in-isolation series jumps discontinuously from 885 to 453; the **Ituri burial pillar reported nothing for 25 or 26 September**, **North Kivu nothing usable for 24 September**; **Ituri ring data stop at 24 September** and **North Kivu's are missing for 24 September**; INSP's alert table covers **six of seven provinces** on five of the seven days; and the 20 September Ituri community/intra-CTE death split was not published, so Ituri's community share is computed on six of seven days.
11. **The cumulative-vs-current mismatch is intrinsic.** The estimand is a cumulative undercount, but almost every measured input (swab coverage, community share, alert funnel, positivity, follow-up) is a 5–7-day flow. The last seven days contributed 5.2% of cumulative deaths and 4.9% of cumulative cases; ~95% of deaths occurred earlier, and the earliest period was almost certainly the worst-ascertained (Mongbwalu, 18 May: 45 of 102 deaths, 44.1%, never notified). This asymmetry is why the death median (0.706) sits ~0.01 below the model output and ~0.03 below the current-period Ituri value, and why the interval is wider on the low side.
12. **Geographic redistribution is doing real work in the estimate.** WHO report 19 records Ituri cases **−25.8%** and North Kivu **+72.7%** between 21-day periods; NK's share of cumulative confirmed deaths rose to 23.22%. Because NK's death ascertainment (0.90) is far above Ituri's (0.678), continued drift raises the national blend mechanically. If NK's swabbing advantage erodes under the Beni/Katwa insecurity documented this round, that support disappears.
13. **Vaccination is still too small to matter, but Ituri has now started.** Cumulative ERVEBO vaccination is **4 944** (WHO, 20 Sep) across 12 health zones in five provinces, concentrated in Tshopo (3 774) and Bas-Uélé (987), which together hold 0.66% of cumulative cases; **Ituri had vaccinated 30 frontline providers** by 20 September and **North Kivu had not started** by 26 September. No mild-breakthrough correction is applied. If Ituri's campaign scales, a growing vaccinated-but-infected mild tail could depress ascertainment further; revisit next round.

## 7. Change from the prior round (2026-09-22)

| metric | prior median | this round | net direction and why |
|---|---|---|---|
| **DRC deaths** | 0.702 | **0.706** | ↑ slightly. Improving: **national alert verification 83.84% → 96.50%** (WHO's own 82.9% → 84.8%) and validated-suspect investigation 95.6% → 99.5%; **North Kivu swab coverage 97.09% → 98.36%** and ring opening 65.9% → **76.28%**; NK standards-compliant beds **228 → 354** with patients outside standard structures 42% → **32%**; Ituri's death-alert volume rose 2.3% while its deaths fell 9.2% (4.21 → **4.74 alerts per confirmed death**); WHO's first national burial-coverage figure, **86.5%**; continued redistribution toward the better-ascertained province (NK share of cumulative deaths 22.98% → **23.22%**; WHO report 19: Ituri cases −25.8%, NK +72.7%). Deteriorating: **WHO's 24-hour isolation rate 50.4% → 35.0%**; **Ituri burial coverage 81.5% → 72.7%** and **Fataki's 53.7% burial failure rate**; 19 unswabbed Ituri bodies (18.3%) on 22 Sep and 25 swab failures on 23 Sep; **the Ituri burial pillar published nothing for 25 or 26 September**; the **armed attack on a burial team at Paida cemetery (Beni)**; intercepted bodies unswabbed at Ituri's points of control; the national community-death share edged back up 61.2% → 62.9%. Ituri's current-period estimate is unchanged (two-basis midpoint 0.7325 both rounds) and the death-weighted cumulative value moves 0.675 → **0.678**; `a_NK` 0.89 → 0.90, HU 0.62 → 0.63, Tshopo 0.57 → 0.58, Bas-Uélé 0.47 → 0.49, Sud Ubangi 0.45 → 0.46. The seven-province model gives **0.7162** (vs 0.7114 last round); tempered to 0.706. Interval re-cut to 90% **[0.540, 0.858]** (from [0.535, 0.855]) — same width, shifted with the median. |
| **DRC cases** | 0.369 | **0.375** | ↑ slightly, and the sign of the tilt flips. Two reinforcing moves: `r_D` rose 0.702 → 0.706 (+0.6%) while the benchmark band's centre held at **0.255** (lower bound 0.195 → **0.200** because Bambu, the lowest sizeable-zone anchor, rose 20.21% → 22.89%; the refreshed anchors otherwise cancel). C1 then gives 0.3723 against 0.3713 last round. The median is set just **above** C1 — reversing last round's downward tilt — because the case-side adjustments now tilt positive: **C3 clearly better (Ituri positivity 22.73% → 16.53% on +11.6% volume, national 17.92% → 13.61% on +10.2% volume, verification 83.8% → 96.5%, investigation 95.6% → 99.5%)**, C5 faintly better (NK beds +55%, outside-structure share 42% → 32%), against **C2 slightly worse** (follow-up 85.5% → 79.7%, Ituri rings 53.6% → 44.3%, offset by NK rings 65.9% → 76.3% and contacts/case 20.2 → 21.2) and **C4 worse** (national 29.0% → 32.2%, Ituri 29.2% → 32.7%, though NK improved and 26 September is an outlier), with C6 offering nothing for a fifth week. |
| **Uganda rows** | present (0.895 cases / 0.695 deaths) | **dropped** | Spec change: DRC only. Uganda's outbreak is `ended` (declared over 28 July 2026, last confirmed case 21 June 2026, now 97 days before the anchor), so it is not a currently affected country; it enters only through the spillover forecast. No Ugandan evidence arrived this round either. |
| **Schema** | `median,lo50,hi50,lo90,hi90` | full 19-quantile header | Spec change. The previous `lo50`/`hi50` were placed at the Gaussian shape fraction **0.410** of each half-width; that same fraction is now the 25th/75th percentile of the extended grid, so the finer quantiles are a strict extension of the earlier method, not a new one. |
| **Anchor** | 19 Sep (7 672 / 3 699) | **26 Sep (8 067 / 3 901)** | +395 cases and +202 deaths in seven reporting days; CFR 48.214% → **48.358%**; affected health zones unchanged at **63 of 167** across seven provinces; Ituri's share of cumulative cases 77.07% → **76.30%**, North Kivu's 18.27% → **18.88%**; the anchor is now carried by the processed CSV itself (previous two rounds had to take it from a SitRep one day newer); and **WHO external situation report 19 reconciles exactly with the CSV on 20 September (7 733 / 3 732)**. |

**How the previous forecast compared with what has since been observed.** The prior round's estimates are not directly falsifiable — no ground truth on unascertained cases or deaths exists or will exist — but its *inputs* can be checked against the week that followed, and three of its stated expectations were tested. (i) It flagged Ituri's 39% testing contraction as "the round's clearest adverse signal" whose interpretation was "not settled", between rationing and rational narrowing. The following week Ituri's volume rose 11.6% and positivity fell 6.2 points on falling incidence — consistent with narrowing-then-rewidening rather than sustained rationing, so the small downward tilt applied to the case median last round was, in hindsight, slightly over-drawn; that is why the tilt is reversed this round rather than merely removed. (ii) It expected the Ituri swab-coverage recovery to be real but oscillating, with a seven-window mean of 66.4%; the new observation (69.75%) sits between the mean and the last value, vindicating the decision to anchor `a_Ituri` on a death-weighted cumulative rather than on the current window. (iii) It said the vaccination question "must be revisited next round, when Ituri will have a week of vaccination behind it"; Ituri had vaccinated **30** people by 20 September and North Kivu none by 26 September, so the no-correction decision is confirmed and carried. The one thing it under-anticipated is the **collapse of WHO's 24-hour isolation rate to 35.0%**, which it had tracked as a slow slide (53.2% → 50.4%); that is now an explicit tempering term in §3.

## 8. Self-check performed

- All 6 rows: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. ✔ (largest `reporting_rate` = 0.858; no row uses 1.0)
- **Cross-quantity coherence per metric, median and all eighteen bounds** (the three quantities are the same distribution under the monotone transforms `u = 1 − r` and `f = 1/r`, with the bounds swapping sides):
  - **DRC cases**, `1 − r`: 1−0.563 = 0.437 ✔; 1−0.521 = 0.479 ✔; 1−0.493 = 0.507 ✔; 1−0.471 = 0.529 ✔; 1−0.452 = 0.548 ✔; 1−0.435 = 0.565 ✔; 1−0.419 = 0.581 ✔; 1−0.404 = 0.596 ✔; 1−0.389 = 0.611 ✔; 1−0.375 = 0.625 ✔; 1−0.364 = 0.636 ✔; 1−0.354 = 0.646 ✔; 1−0.343 = 0.657 ✔; 1−0.331 = 0.669 ✔; 1−0.318 = 0.682 ✔; 1−0.304 = 0.696 ✔; 1−0.288 = 0.712 ✔; 1−0.267 = 0.733 ✔; 1−0.237 = 0.763 ✔.
  - **DRC cases**, `1/r`: 1/0.563 = 1.7762 → 1.78 ✔; 1/0.521 = 1.9194 → 1.92 ✔; 1/0.493 = 2.0284 → 2.03 ✔; 1/0.471 = 2.1231 → 2.12 ✔; 1/0.452 = 2.2124 → 2.21 ✔; 1/0.435 = 2.2989 → 2.30 ✔; 1/0.419 = 2.3866 → 2.39 ✔; 1/0.404 = 2.4752 → 2.48 ✔; 1/0.389 = 2.5707 → 2.57 ✔; 1/0.375 = 2.6667 → 2.67 ✔; 1/0.364 = 2.7473 → 2.75 ✔; 1/0.354 = 2.8249 → 2.82 ✔; 1/0.343 = 2.9155 → 2.92 ✔; 1/0.331 = 3.0211 → 3.02 ✔; 1/0.318 = 3.1447 → 3.14 ✔; 1/0.304 = 3.2895 → 3.29 ✔; 1/0.288 = 3.4722 → 3.47 ✔; 1/0.267 = 3.7453 → 3.75 ✔; 1/0.237 = 4.2194 → 4.22 ✔.
  - **DRC deaths**, `1 − r`: 1−0.858 = 0.142 ✔; 1−0.824 = 0.176 ✔; 1−0.802 = 0.198 ✔; 1−0.784 = 0.216 ✔; 1−0.768 = 0.232 ✔; 1−0.754 = 0.246 ✔; 1−0.742 = 0.258 ✔; 1−0.729 = 0.271 ✔; 1−0.718 = 0.282 ✔; 1−0.706 = 0.294 ✔; 1−0.693 = 0.307 ✔; 1−0.680 = 0.320 ✔; 1−0.667 = 0.333 ✔; 1−0.653 = 0.347 ✔; 1−0.638 = 0.362 ✔; 1−0.621 = 0.379 ✔; 1−0.601 = 0.399 ✔; 1−0.577 = 0.423 ✔; 1−0.540 = 0.460 ✔.
  - **DRC deaths**, `1/r`: 1/0.858 = 1.1655 → 1.17 ✔; 1/0.824 = 1.2136 → 1.21 ✔; 1/0.802 = 1.2469 → 1.25 ✔; 1/0.784 = 1.2755 → 1.28 ✔; 1/0.768 = 1.3021 → 1.30 ✔; 1/0.754 = 1.3263 → 1.33 ✔; 1/0.742 = 1.3477 → 1.35 ✔; 1/0.729 = 1.3717 → 1.37 ✔; 1/0.718 = 1.3928 → 1.39 ✔; 1/0.706 = 1.4164 → 1.42 ✔; 1/0.693 = 1.4430 → 1.44 ✔; 1/0.680 = 1.4706 → 1.47 ✔; 1/0.667 = 1.4993 → 1.50 ✔; 1/0.653 = 1.5314 → 1.53 ✔; 1/0.638 = 1.5674 → 1.57 ✔; 1/0.621 = 1.6103 → 1.61 ✔; 1/0.601 = 1.6639 → 1.66 ✔; 1/0.577 = 1.7331 → 1.73 ✔; 1/0.540 = 1.8519 → 1.85 ✔.
- Tail direction carried through consistently: the upper tail of `reporting_rate` is the lower tail of `underreporting_rate` and `underreporting_factor` (e.g. `reporting_rate` hi90 → `underreporting_factor` lo90). ✔
- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds strictly on every row. ✔
- Case/death difference justified from the evidence (§5) and traced to the CFR-ratio construction. ✔
- **6 rows**; header exactly `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`; no `horizon` / `days_from_anchor` columns; `country` = `DRC` on every row; rates to 3 dp, factors to 2 dp. ✔
- Anchor arithmetic independently validated: provincial cases and deaths sum exactly to the national totals across **seven** provinces at the anchor (8 067 / 3 901); cumulative increments equal the sum of the reported daily notifications (395) and of the daily community + intra-CTE death splits (202) with zero residual across all seven days; **the laboratory pillar's province positives equal the day's national confirmations on all seven days** (with one Sud Ubangi positive on 22 September routed outside the provincial laboratories); provincial case increments over the window equal the provincial lab positives in all five reporting provinces; and **WHO external situation report 19 (data as of 20 September) publishes 7 733 / 3 732, identical to the processed CSV's 20 September row**. ✔
- Every figure traceable to a file listed in §1; no external, remembered or outside numbers used; the one applied benchmark (expected true CFR 0.200–0.335, central 0.255) is labelled as repo-derived and uncertain, and the WHO "≈30% of community deaths in non-designated facilities" figure is labelled as a single stated in-repo observation from the week 20–26 July that has not been refreshed. ✔
- Safety boundary respected: only population-level surveillance ratios (post-mortem swabs ÷ death alerts, samples analysed, positivity, alert-funnel and contact-follow-up denominators, bed counts, burial coverage) are used. No laboratory method, sample-handling, diagnostic, clinical-treatment, dosing or experimental-design detail is retrieved, restated or reconstructed; where in-repo sources mix such material with epidemiological findings, only the high-level population figure is taken. ✔
