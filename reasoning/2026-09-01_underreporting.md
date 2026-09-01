# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DRC + Uganda)

`forecast_date` = **2026-09-01** (run context; no clock available).

Estimand: **present-state permanent undercount** — how far *reported confirmed* counts fall short of the *true* totals as of the anchor. This is **not** a +1..+4-week forecast of counts, regime or spillover, and it is **not** late-reporting backfill: the target is cases/deaths that will **never** enter the confirmed count (bodies buried unswabbed, mild cases never tested, deaths never alerted), not counts still queued in the DHIS2/INSP harmonisation pipeline.

Companion prior: `reasoning/2026-08-25_underreporting.md` + `forecasts/underreporting/2026-08-25.csv` (anchors 22 Aug / 28 Jul). Read and used as a **prior, not copied**; §8 documents every move.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC confirmed case/death/recovered daily series; rows to **2026-08-30** (five of the last eight rows column-shifted — see §1b) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INRB-UMIE/BDBV2026-Data GitHub series (latest GitHub date **2026-08-28**: 5 945 cases / 2 862 deaths / 1 327 recovered / 896 suspected in isolation); `insp_fallback` for **2026-08-30 → INSP SitRep n°108** (`insp.cd/sitrep-n108-mvebdb-30-08-2026/`, `SitRep_MVEBDB_108_30_08_2026.pdf`); `insp_gap_fallbacks` for n°101 (23 Aug), n°105 (27 Aug), n°107 (29 Aug), n°108 (30 Aug) and earlier gaps |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot rows for 2026-07-21 and **2026-07-28**: 20 cases, 2 deaths, 18 recoveries, 15 imported / 5 local, 604 alerts / 594 verified, 831 contacts listed / 821 completed, 0 active contacts, 0 admissions, **3 525 tested**, 5 465 travellers screened |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `..._metadata.json` | Case series flat at 20 to 2026-07-28; dashboard as-of **2026-07-28**, now "**Updated 35 days ago**"; `latest_total_persons_tested` 3 525 (unchanged since 28 July) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 763, `status: active`, last confirmed case **2026-08-30**, SitReps n°101–n°108 day by day); province records — Ituri (1518), North Kivu (4697), Haut-Uélé (12829), Tshopo (13235), South Kivu (7243), Bas Uélé (14947); health-zone records (Bunia 3182, Rwampara 2609, Mongbwalu 2056, Bambu 6094, Nizi 6547, Nyankunde 3954, Mangala 9954, Nia-Nia 11355, Fataki 11636, Wamba 12446, Katwa 5618, Butembo 5130, Beni 8566, Musienene 11909, Komanda 9273, Lolwa 12922); **Uganda country record (3429, `status: "ended"`, last case 21 June 2026)**; France (12095, single imported case); Wakiso/Kampala (Uganda subnational) |
| `data/context-summaries/context_summary.json` | Health-care-worker cohort (527); harmonisation, unallocated deaths and internal inconsistencies (4097); contact follow-up day by day (4821); IPC ring/decontamination narrative (1022, 7529); abscondment and refusals of isolation (8660, 22549); post-mortem swab refusals (11947); ambulance/logistics (10341); points of entry and screening refusals (9173, 13608, 23585); CFR drivers and "under-notification of less severe forms" (16166); provincial/zonal CFR reshaping (18869); the WHO facility split (20557); South Kivu reporting silence (18501); contact-elicitation deficit (23034) |
| `data/npi-summaries/npi_summary.json` | National alert funnel 25–30 Aug (618); contact follow-up and listing (1400); Ituri burial pillar day by day (2063); North Kivu burial pillar (11220); Haut-Uélé IPC/burial (15200); Bas Uélé IPC/burial (16039); Tshopo burial (14571); laboratory throughput and positivity (2676); bed capacity/saturation (3652); ring opening and decontamination (6855, 10792); NK IPC scorecards (11932); security pillar (14208, 16445, 16461); Uganda non-trauma-death surveillance (9852) and Uganda alerts (10049) |
| `data/pharma-summaries/pharma_summary.json` | Installed capacity and occupancy to 30 Aug (992); admissions/exits/recoveries day by day (1780); intra-CTE mortality (1780); Haut-Uélé CTE status (4409, 5745); Bas Uélé capacity (5678); Tshopo CTE construction (5103); **Ervebo arrival (5957) and the start of compassionate vaccination (5823)**; BDBV vaccine pipeline (5145) |
| `data/{context,npi,spread,pharma}-summaries/screened_reports.json` | Newest screened source = **`2026-08-30_INSP_report.pdf`** (screened 2026-09-01); newest Africa CDC = `2026-08-28_bundibugyo_sitrep.pdf`; **newest AfroWHO = `2026-08-16_afro_who_reports.pdf`** (external situation report 14) |

### 1a. Reconciliation of sources on matching dates (INSP / WHO authoritative over Africa CDC)

Provincial totals reconcile **exactly** to the national total at the anchor (30 Aug):

- cases: Ituri 5 016 + North Kivu 836 + Haut-Uélé 222 + Tshopo 19 + Bas Uélé 4 + South Kivu 3 = **6 100** = national ✔
- deaths: Ituri 2 274 + North Kivu 566 + Haut-Uélé 97 + Tshopo 9 + Bas Uélé 3 + South Kivu 1 = **2 950** = national ✔

Tshopo's 19/9 is obtained by subtraction (its province record was last refreshed on 27 Aug at 19/8) and independently corroborated: the same subtraction on the 29 Aug national totals (6 041 / 2 911) with Ituri 4 972/2 247, NK 828/559, HU 216/94, SK 3/1 and Bas Uélé 3/1 also gives Tshopo 19/9, and INSP's 29 Aug health-zone tally lists Tshopo at 7 of 23 affected zones with no new confirmation on 28–30 Aug.

Crude CFRs at the anchor: Ituri 2 274/5 016 = **45.335%** (INSP publishes 45.3%), North Kivu 566/836 = **67.703%** (INSP 67.7%, still the highest mainland province), Haut-Uélé 97/222 = **43.694%** (INSP 43.7%), Tshopo 9/19 = 47.37%, Bas Uélé 3/4 = **75.0%** (INSP 75.0%), South Kivu 1/3 = 33.3%. National 2 950/6 100 = **48.361%** (INSP publishes 48.4%).

**Where sources disagree, INSP is preferred — and this run gives an explicit in-repo reason.** `context_summary` (4097) records that Africa CDC's executive briefs on the data of **25 to 28 August 2026 carry inconsistent report numbers (No. 99, No. 104, No. 101, No. 102) and cite as their source DRC situation reports No. 103, No. 104, No. 104 and No. 106 respectively, "so the provenance of the daily figures they publish cannot be traced reliably"**. WHO's newest weekly (external situation report 14, data as of 16 Aug) is older than the anchor and is used only for the 21-day trend comparison and the facility-split benchmark.

### 1b. Column-shift corrections in the processed CSV (**required again this round**)

| CSV row | As written in the CSV | Diagnosis | Value used |
|---|---|---|---|
| 2026-08-23 | cases **2 680**, deaths blank, recovered 1 215 | the deaths value sits in the cases column; cases (5 584) absent from the CSV | **5 584 / 2 680** / 1 215 |
| 2026-08-24 | 5 656 / 2 715 / 1 245 | correct order | 5 656 / 2 715 / 1 245 |
| 2026-08-25 | 5 713 / **2 755** / 1 269 | cases correct; the **deaths cell conflicts with INSP n°103 (2 744)** — see validation below | 5 713 / **2 744** / 1 269 |
| 2026-08-26 | 5 794 / 2 786 / 1 293 | correct order | 5 794 / 2 786 / 1 293 |
| 2026-08-27 | cases **2 824**, deaths blank, recovered 1 318 | deaths value in the cases column; cases (5 863) absent | **5 863 / 2 824** / 1 318 |
| 2026-08-28 | 5 945 / 2 862 / 1 327 | correct order (also the GitHub series' last date) | 5 945 / 2 862 / 1 327 |
| 2026-08-29 | cases **2 911**, deaths blank, recovered 1 366 | deaths value in the cases column; cases (6 041) absent | **6 041 / 2 911** / 1 366 |
| 2026-08-30 | cases **39**, deaths blank, recovered **6 100** | **worst corruption of the series**: 39 is the day's *confirmed deaths* (19 community + 20 intra-CTE) and 6 100 is the *cumulative confirmed cases* written into the recovered column; the true cumulative deaths (2 950) is absent from the CSV entirely | **6 100 / 2 950** / n.a. |

**Validation of the reconstruction (the strongest internal check available in the repo).** With corrections applied, both cumulative series are monotone and their increments match the reported daily notifications to the unit:

- cases 5 514 → 5 584 → 5 656 → 5 713 → 5 794 → 5 863 → 5 945 → 6 041 → **6 100**; increments **+70, +72, +57, +81, +69, +82, +96, +59 = 586**, and the reported new confirmations of the day are 70, 72, 57, 81, 69, 82, 96, 59 = **586**. 6 100 − 5 514 = 586 ✔ — **no retrospective additions at all this week** (last week there were two).
- deaths 2 642 → 2 680 → 2 715 → 2 744 → 2 786 → 2 824 → 2 862 → 2 911 → **2 950**; increments **+38, +35, +29, +42, +38, +38, +49, +39 = 308**, exactly the sum of (community + intra-CTE) confirmed deaths published for each day: (16+22), (18+17), (11+18), (35+7), (23+15), (24+14), (41+8), (19+20) = 308. 2 950 − 2 642 = 308 ✔
- The reconstruction hits the independent GitHub values for 24, 26 and **28 August (5 945 / 2 862)** exactly.

The chain is internally consistent only with **2 744** on 25 August; the CSV's 2 755 is the single cell that breaks it (2 786 − 2 755 = 31 ≠ 42 = 35+7). The CSV's spurious 2 680 / 2 824 / 2 911 / 39 in the cases column and 6 100 in the recovered column are **excluded from all arithmetic** and used below only as evidence of data quality.

## 2. Frame

**Countries included**

- **DRC** — active transmission. Country record `status: active`, last confirmed case **2026-08-30**; Ituri, North Kivu, Haut-Uélé and Bas Uélé all with last case 30 Aug; Tshopo `active` (last case 27 Aug); South Kivu residual (1 of 34 zones, no case since May). Geographic extent at the anchor: **60 of 151 health zones (39.7%)** and **246 of 3 104 health areas (7.9%)** in six provinces (Ituri 28/36, North Kivu 15/34, Haut-Uélé 6/13, Tshopo 7/23, South Kivu 1/34, Bas Uélé 3/11) — three more health zones than a week ago (Ganga in Bas Uélé, 24 Aug; Biena and Manguredjipa in North Kivu, 26 Aug).
- **Uganda** — included **only for continuity with the previous five rounds**, with an explicit health warning. Uganda's MoH **declared the outbreak over on 28 July 2026**; `spread_summary`'s Uganda record is `status: "ended"` with last confirmed case **21 June 2026** (71 days before the DRC anchor), and the MoH dashboard is frozen ("Updated 35 days ago"). Under the task's own inclusion rule ("countries with active/ongoing reported transmission") Uganda would be **excluded**; its rows here are a **retrospective ascertainment estimate on a final, closed cumulative count** (20 confirmed cases / 2 confirmed deaths), not a nowcast of live transmission.

**Countries excluded** (single imported / medevac-only, no local transmission — noted as instructed):

- **France** — one imported confirmed case (ALIMA physician, confirmed 24 Jun); record `status: ended`, no secondary transmission.
- **Germany** — one humanitarian worker medically evacuated from Bunia to a Frankfurt high-level isolation unit; "international exportation through medical evacuation", no local transmission.
- **Kenya, South Sudan and other neighbours** — preparedness/readiness only, no confirmed case, no country record in `spread_summary`.

**Anchors** (as-of date of the latest reliable reported counts)

- **DRC: 2026-08-30** — **6 100** cumulative confirmed cases, **2 950** confirmed deaths (INSP SitRep n°108, reporting day 30 August 2026). Crude national CFR = 2 950/6 100 = **48.36%**. Cumulative recoveries 1 366 as of 29 Aug (30 Aug value not recoverable from the corrupted row).
- **Uganda: 2026-07-28** — 20 confirmed cases, 2 confirmed deaths (MoH dashboard as-of 28 July, unchanged since 21 June and now 35 days stale). Same day as the end-of-outbreak declaration, so this is the final count. Unchanged anchor from the four previous rounds, which keeps the Uganda series directly comparable.

No `+1..+4` horizons and no `horizon` / `days_from_anchor` columns: the estimate is for the present state at the anchor.

---

## 3. DRC — deaths

Mechanism: a death enters the confirmed count only if (a) it occurs in a designated treatment/transit centre in an already-confirmed patient, or (b) it is alerted, reached by a burial team, **post-mortem swabbed**, and the swab is positive and reported.

### Signal D1 — where confirmed deaths occur (the pool at risk of being missed)

National daily split of confirmed deaths into community deaths (positive post-mortem swab) vs deaths inside treatment centres, from INSP SitReps n°101–n°108 via `spread_summary` line 763:

| Reporting day | community | intra-CTE | total | community share |
|---|---|---|---|---|
| 23 Aug | 16 | 22 | 38 | 42.1% |
| 24 Aug | 18 | 17 | 35 | 51.4% |
| 25 Aug | 11 | 18 | 29 | 37.9% |
| 26 Aug | 35 | 7 | 42 | 83.3% |
| 27 Aug | 23 | 15 | 38 | 60.5% |
| 28 Aug | 24 | 14 | 38 | 63.2% |
| 29 Aug | 41 | 8 | 49 | 83.7% |
| 30 Aug | 19 | 20 | 39 | 48.7% |
| **23–30 Aug** | **187** | **121** | **308** | **60.71%** |

Arithmetic: 16+18+11+35+23+24+41+19 = 187; 22+17+18+7+15+14+8+20 = 121; 187+121 = 308 = 2 950 − 2 642 ✔; 187/308 = 0.60714.

This is **worse** than the prior window (16–22 Aug: 185/317 = 58.36%) — the mix of confirmed deaths shifted back toward community deaths, which are the harder stratum to capture.

**Province decomposition (needed because the two big provinces have diverged sharply).** North Kivu publishes its community count on 25–30 Aug: 9, 14, 9, 7, 13, 5 = **57 of 65 provincial deaths = 87.7% community** (its daily deaths being 512−501=11, 527−512=15, 538−527=11, 546−538=8, 559−546=13, 566−559=7 = 65). Over the same six days the national totals are community 11+35+23+24+41+19 = **153** of 29+42+38+38+49+39 = **235** deaths, and Ituri's deaths are 2 274 − 2 119 = **155** (155 + 65 + 12 Haut-Uélé + 1 Tshopo + 2 Bas Uélé = 235 ✔). Subtracting NK's 57 and the small provinces' community deaths (Haut-Uélé ≥3 of 12 explicitly, Bas Uélé 1 explicitly on 30 Aug, Tshopo ≤1; central assumption 5 + 1.5 + 0.5 = 7) leaves Ituri ≈ 153 − 57 − 7 = **89 community deaths of 155 = 57.4%**. Ituri's four explicitly published days corroborate the level but show its volatility: 0/14 (25 Aug), ~21/26 (26 Aug, by subtraction), 28/35 = 80.0% (29 Aug), 12/27 = 44.4% (30 Aug).

**Adopted Ituri community share 0.57** (essentially flat on last round's 0.58), **adopted North Kivu community share 0.877** (up sharply from 0.76).

**WHO's facility split is retained** (labelled: single stated figure, week to 26 July, `context_summary` 20557): "operationally, community deaths include all deaths occurring outside designated treatment facilities even though **approximately 30% of them occur in non-designated health facilities rather than in the community**". A body in a health facility or morgue is far more likely to be alerted and swabbed than a body in a household.

Adopted Ituri confirmed-death composition: designated treatment centre **0.43**, non-designated health facility 0.57 × 0.30 = **0.171**, household/community 0.57 × 0.70 = **0.399**.

### Signal D2 — post-mortem swab coverage of death alerts

**Ituri burial pillar** (`npi_summary` 2063, `context_summary` 11947):

| Date | death alerts (incl. carry-over) | swabs | burials | swabs/alerts |
|---|---|---|---|---|
| 23 Aug | 83 (14 carried) | 62 (16 failures) | 70 | 74.7% |
| 24 Aug | not published | — (2 failures) | — | — |
| 25 Aug | 86 (10 postponed) | 71 | 82 | 82.6% |
| 26 Aug | 87 | 65 | 78 (5 postponed) | 74.7% |
| 27 Aug | 98 (5 postponed) | 66 | 77 | 67.3% |
| 28 Aug | not published | — | — | — |
| 29 Aug | not published | — | — | — |
| 30 Aug | 83 | 48 (9 failures) | 62 | 57.8% |

Window (23, 25, 26, 27, 30 Aug) = **(62+71+65+66+48)/(83+86+87+98+83) = 312/437 = 71.40%**, against the prior round's 281/445 = 63.15% (17–21 Aug). This is the **largest single improvement of the round**. It is tempered by the anchor day itself being the worst day of the window (57.8%, with **nine bodies that could not be swabbed because of community resistance** and persisting resistance at Bambu, Fataki and Mandima) and by three of eight days publishing no alert/swab totals at all.

Directly measured stratum gradient (12 August, still the only day INSP splits burial completion by setting): households **43 of 59 = 72.9%**, non-designated health facilities **7 of 8 = 87.5%**, treatment centres **20 of 21 = 95.2%**; on 14 August the 69 swabs were 64 in households and 5 in health-care establishments (i.e. **88% of non-ETC alerts are household deaths**). Solving the overall coverage into strata with that mix and gradient: 0.88·h + 0.12·(1.20h) = 0.714 → h(0.88 + 0.144) = 0.714 → **h = 0.714/1.024 = 0.6973**, facility = 1.20 × 0.6973 = **0.8368**. Adopted `P(swab | household death alert)` = **0.70**, `P(swab | non-designated facility death alert)` = **0.84** (last round 0.67 / 0.84 at 0.63 overall coverage).

**North Kivu slipped from near-perfect but stays high**: 23 Aug 36 of 36 alerts swabbed without failure; 24 Aug 44 of 44; 25 Aug 36 of 37 (one failure, refusal of the body bag at Kalunguta); 26 Aug 37 of 54; 27 Aug 52 of 52. Window **23–27 Aug = (36+44+36+37+52)/(36+44+37+54+52) = 205/223 = 91.93%**, against 219/225 = 97.33% last round. On 30 Aug, 56 bodies swabbed and 53 burials (alerts not published). NK death alerts remain structurally easier to swab because they are dominated by facility deaths (**37 of 49 alerts on 12 Aug, 75.5%, in health-care establishments** against 8 in the community and 4 in treatment centres). Counter-evidence at the anchor: the **Bundji cemetery road (Beni) still impassable and insecurity persisting in the burial areas** (28–29 Aug, security pillar escorting the team), NK IPC facility scorecards averaging **53.3% across seven facilities on 30 Aug**, and CTE/CT beds in **over-saturation at 128.2% (282 patients for 220 beds)** on the anchor day.

**Haut-Uélé** now swabs everything it alerts, but on a tiny base: 25 Aug **7 of 7** death alerts swabbed without failure (5 burials); 30 Aug **4 of 4** swabbed (4 burials). Against ~2 deaths/day provincially, an alert base of 4–7/day is thin. **Tshopo**: 30 Aug **9 bodies swabbed and 9 safe and dignified burials**, a marked improvement on 1 of 4 alerts on 21 Aug. **Bas Uélé**: 25 Aug 2 alerts, 2 swabbed; 30 Aug 3 bodies swabbed and IPC inputs received in Bili, Titule and Bondo — but **the index household at Buta still could not be decontaminated because of continued community resistance**.

**Coverage caveat that keeps the interval wide:** no burial-pillar health-zone reporting-completeness figure newer than **10 of Ituri's 29 health zones (34%) on 7 August** appears in the repo; point-of-entry reporting completeness on 27 Aug was 55.6% (South Kivu), 71.4% (Tshopo), 72.7% (Haut-Uélé) with Bas Uélé unavailable, and on 30 Aug **six Haut-Uélé points of control transmitted no data** while **South Kivu transmitted no alert data whatever on 29 and 30 August**. The swab ratios are internally consistent but may come from the better-performing reporting minority.

### Signal D3 — deaths that never generate an alert

- Burial-pillar **alert reporting rate of 40% (11 of 25)** in Ituri, 15 July — still the only such measurement in the repo.
- Mongbwalu retrospective (18 May): a review of 256 patient records for 1 Apr – 14 May found 57 hospital deaths, while a meeting with five health-area nurses **surfaced a further 45 community deaths that had never been notified** → 45/102 = **44.1% invisible at outbreak start**.
- **The alert net widened materially.** National funnel, 25–30 Aug (`npi_summary` 618):

| Day | alerts | verified | validated suspected | investigated | transferred |
|---|---|---|---|---|---|
| 25 Aug | 2 371 | 2 174 (91.7%) | 390 (17.9%) | 390 (**100%**) | 204 |
| 26 Aug | 2 026 | 1 678 (82.8%) | 431 (25.7%) | 431 (**100%**) | 200 |
| 27 Aug | 2 033 | 1 755 (86.3%) | 400 (22.8%) | 400 (**100%**) | 213 |
| 28 Aug | 2 025 | 1 639 (80.9%) | 395 (24.1%) | 395 (**100%**) | 248 |
| 29 Aug | 1 830 | 1 416 (77.4%) | 320 (17.5%) | 320 (**100%**) | 181 |
| 30 Aug | 1 628 | 1 541 (94.7%) | 258 (15.8%) | 258 (**100%**) | 133 |
| **Total** | **11 913** | **10 203 (85.65%)** | **2 194 (18.42%)** | **2 194 (100%)** | **1 179** |

Arithmetic: alerts 2 371+2 026+2 033+2 025+1 830+1 628 = 11 913; verified 2 174+1 678+1 755+1 639+1 416+1 541 = 10 203; 10 203/11 913 = 0.85646. Validated 390+431+400+395+320+258 = 2 194; all investigated on all six days. Against the prior round: **alert volume 1 553/day → 1 986/day (+27.9%)** and **investigation rate 90.3% → 100%**, while verification slipped 87.6% → 85.6% and the validation gate narrowed 21.0% → 18.4%.

- Refusal/insecurity drag at the anchor: **20 refusals of isolation recorded in Ituri on 30 August** (a surge; one on 28 Aug at Nia-Nia), **nine bodies unswabbed for community resistance on 30 August**, refusals of sampling (Nia-Nia) and of swab (Alimasi) persisting through 26–27 Aug, a **refusal of contact listing at Kilo Etat covering 48 contacts (24 Aug)**, a burial-team member killed in a road accident at Bambu and **two team members assaulted at Rwampara (24 Aug)**, refusal of safe and dignified burial in Lolwa (Elake) on 28 Aug, **three escapes of persons deprived of liberty at Isiro (29 Aug), still under active search on 30 Aug**, and **Ituri's ambulance fleet largely immobilised on 30 August — 27 ambulances without fuel across six health zones plus three out of order**.
- Counterweight: the system now sweeps far more broadly — 258–431 validated suspected cases investigated per day (all of them) against 11–41 confirmed community deaths per day.

Adopted `P(alert raised & reached | true household Ebola death)` = **0.89** in Ituri (up from 0.87): the move from a 90.3% to a 100% investigation rate on a 28% larger alert base is a real gain, partly offset by the refusal surge and the fuel crisis on the anchor day.

### Combining (DRC deaths) — arithmetic

Strata: ETC (`e`), non-designated facility (`f`), household (`c`), true shares summing to 1, stratum ascertainments `a_e`, `a_f`, `a_c`. The observed confirmed share of stratum *i* is `a_i x_i / S` with `S = Σ a_j x_j` the overall ascertainment, so `x_i = (observed_i / a_i)·S` and `Σ x_i = 1` gives **`S = 1 / Σ (observed_i / a_i)`**.

**Ituri**, with `a_e = 0.98` (small loss to pre-diagnosis abscondment), `a_f = 0.95 × 0.84 = 0.798`, `a_c = 0.89 × 0.70 = 0.623`:

- `0.43/0.98 = 0.438776`
- `0.171/0.798 = 0.214286`
- `0.399/0.623 = 0.640449`
- sum = 1.293511 → **S = 1/1.293511 = 0.77309**

Sensitivity to the contested WHO facility split (all 0.57 treated as household): `0.43/0.98 + 0.57/0.623 = 0.438776 + 0.914928 = 1.353704` → **S = 0.73872**. Midpoint (0.77309, 0.73872) = 0.75591 → adopted **a_Ituri = 0.75** (up from 0.72, driven almost entirely by swab coverage 63.1% → 71.4%).

**North Kivu**, same formula. Observed composition 25–30 Aug: community 0.877, CTE 0.123. Because ~82% of NK's non-CTE death alerts arise in health-care establishments (75.5 : 16.3 on 12 Aug), split 0.877 as f = 0.877 × 0.822 = **0.7209**, c = 0.877 × 0.178 = **0.1561**, e = **0.123**. With `a_e = 0.98`, `a_f = 0.93` (91.9% swab coverage, near-complete morgue swabbing), `a_c = 0.72`:

- `0.123/0.98 = 0.125510`
- `0.7209/0.93 = 0.775161`
- `0.1561/0.72 = 0.216806`
- sum = 1.117477 → S = **0.89487**

Discounted to **a_NK = 0.86** (prior 0.88) for reporting completeness (IPC facility scorecards from a handful of facilities, 53.3% mean on 30 Aug), the **128.2% CTE over-saturation** at the anchor and the Beni/Bundji insecurity. The province's swab coverage fell 97.3% → 91.9% and its community-death share rose 76% → 88%, both adverse; its contact follow-up improved (82.2% → 84.8%).

**Haut-Uélé: 0.52** (prior 0.50). Improving — burial pillar now swabs 100% of the alerts it receives (7/7 on 25 Aug, 4/4 on 30 Aug), rings opened at Wamba/Pawa, IPC and SDB inputs delivered to Rungu, installation works on the Isiro CTE resumed. Still very weak — **no standards-compliant CTE at Isiro or Wamba** at the anchor, **contact follow-up fell to 57.4% (29 Aug) and 68.5% (30 Aug)** from 77.9% a week earlier, only **1 of the province's rings opened on 30 Aug and 4 of 21 places of stay decontaminated**, three escapes at Isiro, six points of control transmitting no data, point-of-entry reporting completeness 64%; cases 173 → **222 (+28.3%)**, deaths 77 → **97 (+26.0%)**.

**Tshopo: 0.55** (prior 0.50). **9 bodies swabbed and 9 safe and dignified burials on 30 Aug**; vaccination of frontline workers officially launched (122 vaccinated, 27 Aug); two police units assigned to secure the provincial laboratory; isolation sites and a large-capacity CTE under construction. Against: **contact follow-up collapsed to 44% on 29 Aug** (100% on other days on a small register), persistent PPE shortage, untrained providers and a broken incinerator at HGR Makiso-Kisangani (29–30 Aug), IPC assessment scores as low as 17.7%.

**Bas Uélé: 0.40** (prior 0.35). Vaccination started at Buta (20 frontline workers, 26 Aug), rings opened at Buta/Viadana/Ganga, IPC inputs received in three further health zones, 3 bodies swabbed on 30 Aug. Against: **no standards-compliant CTE and no case-management partner**, contact follow-up 48.2% (25 Aug) → 62.6% (29 Aug) → 63.3% (30 Aug), the index household still undecontaminated for resistance, cases 2 → 4 and deaths 1 → 3.

**South Kivu: 0.78** (prior 0.80), marked down only because the province **transmitted no alert data at all on 29 and 30 August** and its point-of-entry completeness was 55.5–55.6%; it has had no case since May.

| Province | reported deaths R | ascertainment a | implied true T = R/a |
|---|---|---|---|
| Ituri | 2 274 | 0.75 | 3 032.0 |
| North Kivu | 566 | 0.86 | 658.1 |
| Haut-Uélé | 97 | 0.52 | 186.5 |
| Tshopo | 9 | 0.55 | 16.4 |
| Bas Uélé | 3 | 0.40 | 7.5 |
| South Kivu | 1 | 0.78 | 1.3 |
| **Total** | **2 950** | — | **3 901.8** |

National death reporting rate = 2 950/3 901.8 = **0.75606** → factor 1.32. Tempered to a median of **0.735** because (i) `a_Ituri` rests on assumed stratum ascertainments and on WHO's single-stated 30% facility figure; (ii) three of the anchor week's eight days published no Ituri alert/swab totals, and **the anchor day itself was the worst of the window (48 of 83 = 57.8%)**; (iii) **the epidemic keeps redistributing toward the weakest provinces** — in eight days North Kivu grew +17.1% in cases and +15.5% in deaths, Haut-Uélé +28.3%/+26.0% and Bas Uélé +100%/+200%, against Ituri's +9.1%/+10.1%; WHO's report 14 already recorded North Kivu +72.4% cases / +82.1% deaths and Haut-Uélé +156.4%/+100.0% over the preceding 21 days; (iv) **329 confirmed deaths that occurred in Ituri treatment centres are still "to be allocated" by health zone** at the anchor (314 on 29 Aug, 280 on 28 Aug, 233 on 22 Aug) — a fast-growing pool of unlocated records.

**Adopted DRC deaths: `reporting_rate` median 0.735** (factor 1.36), 50% [0.649, 0.790], 90% [0.525, 0.870].

Interval construction — the 90% bounds are stressed-input corners of the same estimator, damped; the 50% bounds are then placed at the Gaussian-shape fraction **0.410** of the distance from the median to each 90% bound (the same shape the case-side damping factors imply, see §4), documented and applied identically to all four country × metric pairs.

- **hi90 0.870** — best case: Ituri community share at its observed recent low (0.444, as on 30 Aug) so ETC 0.556, f = 0.1332, c = 0.3108, with `a_c = 0.95 × 0.826 = 0.7847` (0.826 being the best observed Ituri daily swab rate, 71 of 86 on 25 Aug), `a_f = 0.93`, `a_e = 0.98`: `0.567347 + 0.143226 + 0.396075 = 1.106648` → a_Ituri = 0.90363; with NK 0.94, HU 0.68, Tshopo 0.72, Bas Uélé 0.55, SK 0.90: T = 2 516.5 + 602.1 + 142.6 + 12.5 + 5.5 + 1.1 = 3 280.3, r = 2 950/3 280.3 = **0.8993** → hi90 set at **0.870**, below the raw corner because it compounds the single best day of every input.
- **lo90 0.525** — worst case: Ituri community share at its observed high (0.808, as on 26 Aug), no facility split, `a_c = 0.75 × 0.578 = 0.4335` (0.578 being the worst observed Ituri daily swab rate, 48 of 83 on the anchor day), `a_e = 0.95`: `0.192/0.95 = 0.202105`, `0.808/0.4335 = 1.863899`, sum 2.066004 → a_Ituri = 0.48403; with NK 0.74, HU 0.36, Tshopo 0.38, Bas Uélé 0.25, SK 0.65: T = 4 697.7 + 764.9 + 269.4 + 23.7 + 12.0 + 1.5 = 5 769.2, r = **0.5113** → lo90 set at **0.525**, marginally above the raw corner because that corner compounds the worst community share, the worst swab day and the worst provincial values simultaneously while the measured 100% investigation rate and NK's 91.9% swab coverage argue against full compounding.
- 50% bounds: `0.735 − 0.410 × (0.735 − 0.525) = 0.735 − 0.0861 = 0.649`; `0.735 + 0.410 × (0.870 − 0.735) = 0.735 + 0.05535 = 0.790`.

Implied true deaths: median **4 014** (50% 3 734–4 545; 90% 3 391–5 619).

## 4. DRC — cases

### Signal C1 — apparent CFR vs a repo-derived expected CFR

Observed crude CFR among confirmed cases: 47.91% (22 Aug) → 48.0% (23–25 Aug) → 48.1% (26 Aug) → 48.2% (27 Aug) → 48.1% (28 Aug) → 48.19% (29 Aug) → **48.36% at the anchor** (2 950/6 100; INSP publishes 48.4%). Still rising, but the rise is **decelerating sharply**: **+0.45 points in eight reporting days**, against +0.9 points in the previous seven and +1.5 points in the eight before that. WHO (report 14) attributes the rise to "persistent delays in case detection, referral and access to treatment together with the continued predominance of community deaths", not to increased severity; INSP calls the high lethality compatible with "late detection of cases and **under-notification of less severe forms**". Direction: an elevated apparent CFR ⇒ the mild/moderate tail of cases is missing; a decelerating rise ⇒ that tail is being captured a little better.

**Benchmark (labelled: in-repo derived, uncertain; not an external literature value).** No external or historical BDBV CFR band appears anywhere in this repo — WHO states only that this outbreak "is the largest Bundibugyo virus disease outbreak ever recorded and the second-largest Ebola disease outbreak on record", with no CFR for the two earlier BDBV outbreaks — so none is used. The expected-true-CFR band is built from the best-ascertained in-repo observations, each of which is itself an *upper* bound on the true CFR (each population also misses mild cases), except Uganda which is a *lower* anchor:

| In-repo anchor | value at the anchor | movement since last round | why it bounds the true CFR |
|---|---|---|---|
| **Uganda, final** | 2/20 = **10.0%** confirmed-only; 3/21 = **14.3%** with WHO's probable | unchanged | Near-exhaustive case-finding: 3 525 tested for 20 cases (0.57% positivity), 594/604 alerts verified, 831 contacts with 821 completing 21 days. **Floor** |
| INSP 2–4 Jul, 392 recorded deaths | in-hospital case fatality **24.4%** vs community 31.9% | unchanged | in-hospital = cases that reached care |
| **Bambu HZ (Ituri)** | 36/161 = **22.36%** | 22.05% → 22.36% | lowest CFR of any sizeable Ituri zone; own CTE, active burial/ring work |
| Lolwa HZ (Ituri) | 5/22 = 22.7% | new | small zone with its own transit centre |
| **Bunia HZ** | 437/1 397 = **31.28%** | 31.43% → **31.28%** | best-surveilled large DRC focus, most affected health zone of the outbreak |
| Rwampara HZ | 338/950 = **35.58%** | 37.03% → **35.58%** | second-largest Ituri focus |
| **DRC health-care-worker cohort (Africa CDC, 26–28 Aug)** | 170 infections, 49 deaths = **28.82%** | 30.5% → **28.82%** | best-ascertained occupational cohort — screened, tested early, priority care |
| INSP Ituri frontline-personnel register | 142 confirmed, 41 deaths = **28.87%** | corroborates the above | same mechanism, national-source version |
| North Kivu intra-CTE mortality | **34–36%** (third week of August; **not refreshed since**) | unchanged | deaths among confirmed cases actually admitted, against a provincial CFR of 67.7% |
| Haut-Uélé in-hospital lethality | Pawa **82.4%**, Isiro **51%** | unchanged | extreme: with no standards-compliant CTE, essentially only the dying are detected |
| Mongbwalu HZ (index zone) | 285/610 = 46.7% | — | long-running focus, upper end |

Adopted expected-true-CFR band **0.20–0.34, central 0.26 — unchanged**. Three of the best-ascertained anchors drifted *down* this round (HCW cohort 30.5% → 28.8%, Rwampara 37.0% → 35.6%, Bunia 31.4% → 31.3%), which if anything argues for a marginally lower centre and hence a slightly lower case reporting rate; the drift is within noise on a band this wide, so the centre is held and the drift is carried into §7 as an explicit uncertainty. The centre stays well below Bunia (31.3%), the HCW anchor (28.8%) and Rwampara (35.6%), all of which are themselves upper bounds, and well above Uganda's 10.0–14.3% floor.

Arithmetic, from `C_rep/C_true = (D_rep/D_true) × (CFR_true/CFR_obs)` with `CFR_obs = 2 950/6 100 = 0.483607`:

- central: `r_C = 0.735 × 0.26/0.483607 = 0.735 × 0.537631 = **0.39516**` (factor 2.53)
- `CFR_true 0.30, r_D 0.790` → `0.620344 × 0.790 = 0.49007`
- `CFR_true 0.23, r_D 0.649` → `0.475597 × 0.649 = 0.30866`
- `CFR_true 0.34, r_D 0.870` → `0.703057 × 0.870 = 0.61166`
- `CFR_true 0.20, r_D 0.525` → `0.413562 × 0.525 = 0.21712`

Upper bound on the bias, for context: among **resolved** confirmed cases only (2 911 deaths and 1 366 recoveries as of 29 Aug) the apparent CFR = 2 911/4 277 = **68.06%**; this is inflated by right-censoring (recovery needs two negative controls), so the cumulative 48.36% is used as the central observed CFR and 68.1% only as evidence that the recovering tail is badly under-captured.

### Signal C2 — cases arising outside known transmission chains (net: **materially improved**, but still the largest case-side gap)

- WHO (5 Jul): only **32.4%** of confirmed cases were detected through contact follow-up; INSP (12 Jul): **none of Ituri's 27 new confirmed cases that day was a previously listed contact (0%)** and cumulatively only **15–20%** of cases are linked to a registered contact; Africa CDC ranks transmission outside known chains **first** among strategic risks. No later national figure exists in the repo, so this is carried forward qualitatively.
- Contact follow-up at the anchor: **86.3% nationally (21 002 of 24 330 contacts to follow), the first time in this series that the national rate has cleared INSP's 85% threshold** — Ituri 89.4%, Tshopo 100%, North Kivu 84.8%, Haut-Uélé 68.5%, Bas Uélé 63.3%. The week's path: 84.6% (25 Aug, 18 574/21 959) → 84.4% (28 Aug) → 82.4% (29 Aug, 18 520/22 463) → **86.3% (30 Aug)**. Crucially the **denominator recovered from 17 127 (22 Aug, eight Ituri health zones missing) to 24 330**, so this is a real gain, not a reporting artefact.
- **Contact elicitation, the deeper deficit.** Africa CDC's note (`context_summary` 23034, `npi_summary` 1400, briefs to 15 Aug — **not refreshed since**) states the follow-up rate "measures follow-up of already listed contacts only"; with about **eight contacts listed per confirmed case against a target of 40–60, actual contact-tracing coverage was 17.7–26.5% of the 78 000–118 000 contacts expected for the 1 958 cases of the previous three weeks**. Repeating that calculation on anchor data: cases in the 21 days to 30 Aug = 6 100 − 4 381 (9 Aug) = **1 719**, against **24 330 contacts to follow = 14.2 contacts listed per recent case**, i.e. roughly **24–35% of the 40–60 target** rather than 17.7–26.5%. The register is still ~3–4× too small, but it is no longer ~4–6× too small. (Caveat: my denominator convention is Africa CDC's but the register also carries contacts of older cases, so 14.2 is an upper estimate.)
- **Ring opening improved sharply.** Ituri, 23–30 Aug: 18/79 (22.8%), 23/59 (39.0%), 21/101 (20.8%), 31/50 (62.0%), 27/52 (51.9%), 29/33 (87.9%), 33/45 (73.3%), 18/41 (43.9%) → **200/460 = 43.48%**, against roughly 25% last round. Household decontamination: 58/70, 76/98, 165/173, 65/68, 123/141, 122/182, 117/144, 94/120 → **820/996 = 82.33%**, against 47.1–62.7% last round. INSP still attributes the shortfall to insufficient decontamination teams (Fataki, Mangala, Nizi), lack of mobility (Komanda, Bambu, Mangala, Mandima) and the absence of kit provision.
- Net: still the single largest case-side gap — over half of confirmed cases still never have their ring investigated and the contact register is still several-fold too small — but the direction is clearly positive. This is why the case median is nudged **above** the C1 central value rather than below it, reversing last round's adjustment.

### Signal C3 — testing rationing / positivity (net: modestly improved)

- Ituri new-sample positivity: 34.2% (26 Aug, 52/152) → 14.7% (27 Aug, 43/292) → 18.4% (28 Aug, 66/358) → 17.8% (29 Aug, 61/342) → **14.1% (30 Aug, 44/311)**. Window 26–30 Aug = **266/1 455 = 18.28%** at 291 samples/day, against the prior round's 216/1 171 = 18.45% at 293 samples/day — **flat positivity at flat volume**, so no further widening of the Ituri testing net.
- National at the anchor: Ituri 311 + North Kivu 199 + Haut-Uélé 17 + Bas Uélé 1 = **528 samples for 59 new confirmations (11.2%)**; on 29 Aug, 342 + 157 + 31 + 6 + 1 = 537 samples for 96 confirmations (17.9%).
- The genuine improvement is upstream: **alert volume +27.9% (1 553 → 1 986/day) with 100% of validated suspects investigated on every one of six days**. Funnel at the anchor: **1 628 alerts → 1 541 verified (94.7%) → 258 validated suspected (15.8%) → 258 investigated (100%) → 133 transferred → 59 new confirmations.** The validation gate has narrowed to its tightest of the period (15.8%), which cuts both ways: better triage, or a narrower door.
- Residual constraints: Haut-Uélé positivity of **100% on 27 Aug (11 of 11 samples)** and 35.2% on 30 Aug — a textbook signature of testing only those already obviously ill; Tshopo's PPE shortage, untrained providers and broken incinerator; Bas Uélé still routing samples out of province.
- Uganda's contrast: **0.57% positivity (20 cases from 3 525 persons tested)** — roughly **32× more testing per case** than Ituri's 18.28%.

### Signal C4 — cases entering the count only at death (net: flat to slightly worse)

Nationally, community deaths confirmed by post-mortem swab against new confirmations, 23–30 Aug: **187/586 = 31.91%**, against 185/567 = 32.63% for 16–22 Aug. Ituri-specific, where INSP publishes the alive/deceased split of positives: 21/52 (26 Aug), 14/43 (27 Aug), 17/66 (28 Aug), 28/61 (29 Aug), 12/44 (30 Aug) → **92/266 = 34.59%**, worse than last round's Ituri 27–34%. So roughly a third of new confirmations nationally, and over a third in Ituri, still enter the count only as corpses. (Caveat: Ituri returns positive re-samplings on some days, so "new confirmations" is not a perfectly clean denominator.)

### Signal C5 — care-seeking and access barriers (net: flat, with one new positive)

Deteriorations: **20 refusals of isolation in Ituri on the anchor day** (up from one on 28 Aug); **nine bodies unswabbed for community resistance on 30 Aug**; a refusal of contact listing covering **48 contacts at Kilo Etat**; refusals of sampling (Nia-Nia) and swab (Alimasi) persisting; a refusal of safe and dignified burial in Lolwa; **three escapes of persons deprived of liberty at Isiro**; **Ituri's ambulance fleet largely immobilised (27 without fuel, 3 out of order) on 30 August**; **North Kivu CTE/CT beds in over-saturation at 128.2% (282 patients for 220 beds)**; Bambu (confirmed) and Nizi, Kigonze and Lolwa (suspected) saturated in Ituri even at 53.6% provincial occupancy; **no standards-compliant CTE in Haut-Uélé (Isiro, Wamba) or Bas Uélé**, and no case-management partner in Bas Uélé; refusals of screening and handwashing at points of entry (27 Aug); six Haut-Uélé points of control and all of South Kivu transmitting no data on 30 Aug; insecurity persisting on the Bundji cemetery road (Beni).

Improvements: contact follow-up above threshold on a restored denominator; ring opening and household decontamination up sharply; security pillar escorting burial and IPC teams in North Kivu and securing three points of control; two police units assigned to the Tshopo laboratory; **compassionate Ervebo vaccination of frontline workers actually started** — 20 frontline workers at Buta (Bas Uélé) on 26 Aug and **122 people at HGR Makiso-Kisangani (Tshopo) on 27 Aug**, from **2 000 doses deployed** to Makiso-Kisangani, Kabondo, Mangobo and Buta out of the 16 520 (of 50 120 expected) that reached Kinshasa on 21 Aug.

**No vaccine-driven mild-breakthrough correction is applied.** Vaccination has begun, but only for frontline workers, only in the two smallest affected provinces (23 of 6 100 cumulative cases between them), with ~142 people vaccinated in total; and the repo makes no claim about Ervebo's cross-protection against Bundibugyo virus (it separately records that a *dedicated* BDBV vaccine is only in Phase I, first participant vaccinated 24 July 2026). None is assumed.

### Signal C6 — count harmonisation / backfill (reduces the *permanent* undercount, but no help at all this week)

Cumulative increments track the daily notifications **exactly** across all eight days of the anchor window: +70/70, +72/72, +57/57, +81/81, +69/69, +82/82, +96/96, +59/59, total 586 = 586, with **no retrospective additions whatsoever** (last week there were two; the week to 26 July saw a batch reconciliation of +272 cases and +174 deaths). Confirmed-death increments likewise match the day's community + intra-CTE deaths exactly on all eight days. Standing incompleteness: **329 Ituri treatment-centre deaths still "to be allocated" by health zone** at the anchor (up from 233 on 22 Aug), three frontline providers unallocated, the IPC pillar's cumulative 134 infected providers diverging from the surveillance register's 142, and Africa CDC's brief numbering/provenance untraceable.

**Treatment:** this is *backfill*, not permanent undercount, and the anchor counts already contain what has been absorbed — so it **reduces** the estimated permanent undercount. But with zero batch reconciliation in the anchor week, essentially none of the missing mass was newly captured, which argues against pushing the case reporting rate up much.

### Combining (DRC cases)

Central: `r_C = r_D(0.735) × CFR_true(0.26) / CFR_obs(0.483607) = **0.395**`. Adjustments: **C2 improved materially** (contacts listed per recent case ~8 → ~14; ring opening ~25% → 43.5%; household decontamination ~50% → 82.3%; national follow-up above threshold on a restored denominator) and **C3 improved modestly** (alert volume +28%, 100% investigation), both arguing for a slightly higher case reporting rate; against that, **C4 deteriorated slightly** (Ituri deceased-positive share 27–34% → 34.6%), C5 is flat with a refusal surge on the anchor day, and C6 offers no help at all. Net: set the median marginally **above** the C1 central value.

**Adopted DRC cases: `reporting_rate` median 0.400** (factor 2.50), 50% [0.340, 0.482], 90% [0.253, 0.600].

The 90% bounds are the joint spread of `CFR_true ∈ [0.20, 0.34]` and `r_D ∈ [0.525, 0.870]`, giving raw corners **0.2171 / 0.6117**, damped inward using the same proportional damping as the four previous rounds (×0.632, ×1.500 about the median) because the two inputs are **not independent** — both are driven by the same community-death and late-detection dynamics, so the raw corners double-count. Arithmetic: 0.400 × 0.632 = 0.2528 → **0.253**; 0.400 × 1.500 = **0.600**. The 50% bounds use the same Gaussian-shape fraction 0.410 as the death rows: `0.400 − 0.410 × 0.147 = 0.33973 → 0.340`; `0.400 + 0.410 × 0.200 = 0.482`. (The raw 50% corners from the formula, `r_D ∈ [0.649, 0.790]` × `CFR_true ∈ [0.23, 0.30]`, are 0.3087 / 0.4901 — bracketing the damped values, as intended. The damping factors ×0.632/×1.500 themselves imply a lower/upper shape ratio of 0.368/0.500 ≈ 0.41, which is why the same 0.410 is used throughout.)

Implied true cases: median **15 250** (50% 12 656–17 941; 90% 10 167–24 111). Implied true CFR = 4 014/15 250 = **26.3%**, sitting inside the adopted 0.20–0.34 benchmark band and essentially on its 0.26 centre — a good internal coherence check.

## 5. Uganda — cases and deaths

**Status.** Outbreak **declared over on 28 July 2026**; `spread_summary`'s Uganda record is `status: "ended"` with last confirmed case **21 June 2026**; no new case anywhere in the repo through the DRC anchor of 30 August; the MoH dashboard has not been refreshed ("Updated 35 days ago") and its testing counter is frozen at 3 525 (unchanged since 28 July). Seventy-one days have now elapsed since the last case and 34 days since the declaration, silently. The estimate below is a **retrospective ascertainment estimate on a closed count**, not a nowcast of live transmission.

**Direct in-repo arithmetic anchor.** WHO's reconciled Ugandan total is **21 cases (20 confirmed + 1 probable) and 3 deaths (2 confirmed + 1 probable), case fatality 14.3%**, repeated in `spread_summary` from 30 May through the end of the outbreak. The confirmed-only metric therefore misses, by WHO's own count, exactly one case and one death (the same individual):

- cases: 20/21 = **0.9524** → factor 1.05
- deaths: 2/3 = **0.6667** → factor 1.50

The asymmetry is mechanical: a death without a specimen can never be laboratory-confirmed, and with a denominator of only 3 deaths that single unswabbed death costs a third of the count, whereas the same individual costs only 1/21 of the case count.

**Signals raising the Ugandan reporting rate (both metrics)** — **3 525 persons tested for 20 cases (0.567% positivity)**; four laboratories including mobile labs at Bwera and Arua with turnaround <24 h; **594 of 604 alerts verified (98.3%)**; 831 contacts listed with **821 (98.8%) completing 21 days and no new linked case**; enhanced mortality surveillance including swabbing of non-trauma deaths in high-risk border districts and the Kampala Metropolitan Area; all suspected cases reclassified after investigation; outcomes fully resolved (18 recoveries + 2 deaths = 20, 0 admissions, 0 active contacts). New this round, weakly corroborative: Africa CDC's health-worker table for 26–28 August still records **4 Ugandan health-worker infections and zero Ugandan health-worker deaths**, consistent with the 20/2 totals and with no retrospective additions.

**Signals lowering it** — non-specific early presentation (the second confirmed case was **treated for suspected malaria** first); four to five health-worker infections implying unrecognised exposure before recognition; mild/paucisymptomatic infections among the 831 contacts would not have been swabbed unless symptomatic, and "under-notification of less severe forms" is exactly the dominant missing pool in DRC; the non-trauma-death safety net was itself only partly covered (**184 non-trauma deaths recorded with 40 samples collected as of 27–29 May, 21.7%; 456 recorded with 212 samples as of 7 June, 46.5%**); source disagreement on alert verification (`npi_summary`: 804 alerts of which 594 verified as of 17 June = 73.9%, against the dashboard's 604/594 = 98.3% — the dashboard is preferred as the more authoritative source on the matching final date, but the discrepancy widens the interval); the case/death counters are frozen and now 35 days stale.

**Adopted Uganda cases: `reporting_rate` median 0.895** (factor 1.12), 50% [0.834, 0.930], 90% [0.745, 0.980] — **carried unchanged**.
Derivation: 0.9524 from the WHO reconciliation, discounted ~6% for the unsampled mild tail among the 831 monitored contacts (21 × 1.06 ≈ 22.3 true → 20/22.3 = 0.897). **Not** nudged up this round, unlike last round: the testing denominator did **not** move (3 525 on both 21 July and 28 July snapshots and still 3 525 in the metadata), so the only new evidence is another seven days of silence, which is offset by the dashboard growing staler. 90% bounds: 20/0.980 = 20.4 true cases (essentially only WHO's probable was missed) to 20/0.745 = 26.8 (about six further infections never captured). Implied true cases ≈ **22.3**.

**Adopted Uganda deaths: `reporting_rate` median 0.695** (factor 1.44), 50% [0.623, 0.781], 90% [0.520, 0.905] — **carried unchanged** (no new Uganda death evidence this round). Centred slightly above the documented 2/3 = 0.667 because that single probable death is the only documented gap, but held below 0.72 because the non-trauma-death safety net sampled only **212 of 456 recorded non-trauma deaths (46.5%)**. 90% bounds: 2/0.905 = 2.21 true deaths (the probable death being only marginally more likely than not a true BDBV death) to 2/0.520 = 3.85 (one further unrecognised death beyond the probable). Implied true deaths ≈ **2.88**. Implied Uganda true CFR = 2.88/22.3 = **12.9%**, consistent with WHO's 14.3% including the probable. `reporting_rate = 1.0` is deliberately not used for either metric.

## 6. Why the four (country × metric) answers differ

| | cases | deaths | why |
|---|---|---|---|
| **DRC** | 0.400 | 0.735 | Deaths are actively hunted (SDB teams post-mortem-swabbing **71% of Ituri death alerts and 92% of North Kivu's**, 258–431 validated suspects investigated per day at a **100%** investigation rate on a 27.9%-larger alert base) and ~39% of confirmed deaths occur inside designated centres with a further ~18% in non-designated facilities, where capture is good; cases require a living person to present *and* be tested in a system that confirms **59 cases from 1 628 alerts and 528 analysed samples** at the anchor, with 68–85% of cases arising outside known contact chains, ~14 contacts listed per recent case against a 40–60 target, **only 18 of 41 identified rings opened on the anchor day (43% over the week)**, and ~32% of new confirmations arriving only as corpses. |
| **Uganda** | 0.895 | 0.695 | Near-exhaustive case-finding (0.57% positivity on 3 525 tests, 98.3% alert verification, 98.8% contact completion) makes case capture good; the one documented ascertainment failure was a **death** never laboratory-confirmed, the non-trauma-death swabbing net covered only ~47% of recorded non-trauma deaths, and with only 3 true deaths that single miss dominates the ratio. |
| **DRC vs Uganda** | ~2.2× worse | ~1.06× worse | DRC's case gap is driven by scale, insecurity, refusal of post-mortem swabbing, contact-elicitation failure, incomplete ring investigation and rationed testing; Uganda's by small numbers and one probable case. The two death estimates remain close for opposite reasons — DRC misses many deaths out of a large base, Uganda misses one out of three. |

## 7. Main uncertainties

1. **The expected-true-CFR benchmark dominates the DRC case estimate.** It is *not* an external literature value — nothing of that kind exists in this repo (WHO states only that this is the largest BDBV outbreak on record and the second-largest Ebola outbreak in history, without CFRs for the two prior BDBV outbreaks). It is built from in-repo best-ascertainment observations (Uganda 10.0%/14.3%; INSP in-hospital 24.4%; Bambu 22.4%; Lolwa 22.7%; DRC health-care-worker cohort 28.8%; INSP frontline register 28.9%; Bunia 31.3%; NK intra-CTE 34–36%; Rwampara 35.6%; Mongbwalu 46.7%; Haut-Uélé Pawa 82.4% / Isiro 51%). Every DRC anchor over-estimates the true CFR and Uganda's under-estimates it for DRC care conditions, so the adopted 0.20–0.34 band brackets them rather than resolving them. **Labelled uncertain.** If the band's centre were 0.24 the case reporting rate would fall to ~0.365; at 0.28 it would rise to ~0.426. Note that the three best-ascertained anchors all drifted **down** ~1–1.5 points this round; a systematic downward drift, if it continues, would push the case reporting rate lower.
2. **The community share of confirmed deaths is volatile and rose again.** 69.0% (3–5 Aug) → 58.2% (12–15 Aug) → 58.4% (16–22 Aug) → **60.7% (23–30 Aug)**, with daily values from 37.9% (25 Aug) to 83.7% (29 Aug) on denominators of 29–49 deaths. INSP repeats that recent fluctuations must be read with caution because of notification delays and progressive consolidation. The Ituri/NK decomposition (57.4% vs 87.7%) rests on subtracting incompletely-published small-province community counts and is therefore approximate.
3. **Ituri swab coverage improved but on an unknown reporting base, and the anchor day relapsed.** 68.2% (2–7 Aug) → 65.9% (9–14 Aug) → 63.1% (17–21 Aug) → **71.4% (23–30 Aug)**, but three of the eight days published no alert/swab totals and the anchor day itself was the worst (48 of 83 = 57.8%, with nine refusals). No burial-pillar health-zone reporting-completeness figure newer than 10 of 29 (34%) on 7 August exists in the repo. If the reporting zones are the better-performing ones, true provincial swab coverage is below 71% and DRC death underreporting is worse than stated.
4. **WHO's "≈30% of community deaths occur in non-designated health facilities" is a single, stated-once figure** (week to 26 July) and it moves the Ituri death ascertainment by ~3.4 points (0.739 → 0.773). If it is wrong or no longer applies, DRC death underreporting is worse than stated. The North Kivu estimate leans even harder on the same mechanism (its 0.72 facility stratum rests on one measured day, 12 August).
5. **North Kivu deteriorated on two of the three death-side inputs and its weight is growing.** Swab coverage fell 97.3% → 91.9%, its community share of confirmed deaths rose 76% → 88%, and its CTE/CT beds were in **over-saturation at 128.2%** on the anchor day, while its caseload grew +17.1% and its deaths +15.5% in eight days. Its share of the national blend is rising, which drags the national ascertainment down even when Ituri improves.
6. **The contact-register deficit remains the largest unquantified case-side gap.** Africa CDC's note (≈8 contacts listed per case against a 40–60 target ⇒ 17.7–26.5% true coverage) has **not been refreshed since mid-August**; my anchor-data recomputation (24 330 contacts / 1 719 cases in the previous 21 days ≈ 14.2 per case ⇒ ~24–35% of target) is my own arithmetic on two in-repo numbers and uses a register that also contains contacts of older cases, so it is an upper estimate. Taken literally either version would imply a far lower case reporting rate than 0.400; both are treated as directional signals, not multipliers, because contacts missed are not the same as cases missed.
7. **Backfill vs permanent undercount cannot be cleanly separated, and this week there was none.** Every increment across the eight-day window equals the day's notifications exactly (586 = 586 for cases, 308 = 308 for deaths), so nothing was reconciled retrospectively — which cuts both ways: less of the missing mass was newly captured (worse ascertainment), but also less risk that these estimates count as "never captured" what is merely queued. INSP's "figures liable to change" footnote applies, and **329 Ituri treatment-centre deaths remain unallocated by health zone**, up from 233 a week earlier.
8. **Geographic redistribution keeps degrading the national ascertainment mix.** Three more health zones became affected (Ganga in Bas Uélé, 24 Aug; Biena and Manguredjipa in North Kivu, 26 Aug), taking the outbreak to **60 of 151 zones (39.7%)** and 246 of 3 104 health areas. In eight days Bas Uélé doubled its cases and tripled its deaths, Haut-Uélé grew +28.3%/+26.0% and North Kivu +17.1%/+15.5%, against Ituri's +9.1%/+10.1%. The three weakest provinces (Haut-Uélé, Tshopo, Bas Uélé) now hold 245 cases and 109 deaths, up from 190/86 at the prior anchor.
9. **Uganda is not, strictly, a currently affected country.** Its outbreak was declared over on 28 July 2026 and `spread_summary` marks it `ended`; it is retained only for comparability with the previous five rounds and is flagged as such. Its estimate rests on n = 20 cases / 3 deaths — the death reporting rate is a 2-of-3 ratio, so one additional or subtracted event moves it by ~0.2 — its dashboard is frozen with an internal 604-vs-804 alert discrepancy, and **no new Ugandan datum of any kind arrived this round**.
10. **Data-quality defects at the anchor** were used only as evidence of data quality, never in arithmetic: the processed CSV writes the deaths value into the *cases* column on 23, 27 and 29 August (2 680 / 2 824 / 2 911), and on 30 August writes the *day's* deaths (39) into the cases column and the *cumulative cases* (6 100) into the recovered column, so the anchor's cumulative death total is absent from the CSV entirely; the 25 August deaths cell (2 755) contradicts the INSP narrative chain (2 744) that reconciles exactly to both the daily splits and the independent GitHub value for 28 August. Africa CDC's briefs for 25–28 August carry inconsistent report numbers and untraceable source citations; INSP's own reports carry three unallocated frontline providers and an IPC-vs-surveillance register divergence (134 vs 142); South Kivu transmitted no alert data at all on 29 and 30 August and six Haut-Uélé points of control none on 30 August.
11. **Vaccination has now started but is negligible for ascertainment at the anchor.** Compassionate Ervebo vaccination of frontline workers began on 26 August at Buta (20 people) and 27 August at HGR Makiso-Kisangani (122 people), from 2 000 doses deployed to four health zones of Tshopo and Bas Uélé — provinces holding 23 of the outbreak's 6 100 confirmed cases. The repo makes no claim about Ervebo's cross-protection against Bundibugyo virus (it records a dedicated BDBV vaccine only in Phase I), so **no vaccine-driven mild-breakthrough correction is applied**. This will need revisiting if vaccination scales into Ituri or North Kivu.

## 8. Change from the prior round (2026-08-25)

| country / metric | prior median | this round | net direction and why |
|---|---|---|---|
| DRC deaths | 0.715 | **0.735** | ↑. Improving: **Ituri swab coverage 63.1% → 71.4%**; **alert investigation 90.3% → 100%** on an alert base 27.9% larger (1 553 → 1 986/day); contact follow-up 83.4% → **86.3%** on a denominator restored from 17 127 to 24 330; ring opening ~25% → **43.5%**; household decontamination ~50% → **82.3%**; Tshopo and Haut-Uélé burial pillars now swabbing everything they alert. Deteriorating: national community-death share 58.4% → **60.7%**; **North Kivu swab coverage 97.3% → 91.9%** with its community share 76% → **88%** and CTE over-saturation at 128.2%; unallocated Ituri CTE deaths 233 → **329**; 20 refusals of isolation and 9 unswabbed bodies on the anchor day; Ituri's ambulances immobilised for want of fuel. The stratified model gives **0.756** (vs 0.734 last round); tempered to 0.735. Interval re-cut (90% 0.520–0.860 → **0.525–0.870**; 50% 0.635–0.774 → **0.649–0.790**) on the same 0.410 shape rule. |
| DRC cases | 0.390 | **0.400** | ↑. r_D up 0.715 → 0.735; benchmark band **unchanged** at 0.20–0.34/0.26 (HCW cohort 30.5% → 28.8%, Rwampara 37.0% → 35.6%, Bunia 31.4% → 31.3%, Bambu 22.1% → 22.4%); CFR_obs up 47.91% → **48.36%**, but the *rate* of rise halved again (+0.9 pts/7 days → +0.45 pts/8 days). C1 gives 0.395; the median is set marginally **above** it (reversing last round's downward nudge) because C2 improved materially (contacts per recent case ~8 → ~14, rings 25% → 43.5%, decontamination ~50% → 82.3%) and C3 modestly (alert volume +28%, 100% investigation), against C4 slightly worse (Ituri deceased-positive share → 34.6%), C5 flat with a refusal surge, and C6 offering nothing (zero retrospective additions). |
| Uganda cases | 0.895 | **0.895** | unchanged. Unlike last round there is **no new Ugandan evidence**: the testing counter is frozen at 3 525, the dashboard is 35 days stale, and the only new datum (Africa CDC's 4 Ugandan health-worker infections, 0 deaths, 26–28 Aug) is merely consistent. |
| Uganda deaths | 0.695 | **0.695** | unchanged. The 2-of-3 structure and the ~47% non-trauma-death sampling coverage are unaltered. |
| DRC anchor | 22 Aug (5 514 / 2 642) | **30 Aug (6 100 / 2 950)** | +586 cases and +308 deaths in eight reporting days; CFR 47.91% → **48.36%**; affected health zones 57 of 151 → **60 of 151**; three new health zones (Ganga, Bas Uélé; Biena and Manguredjipa, North Kivu); Ituri's share of cumulative cases 83.6% → **82.2%**. |

## 9. Self-check performed

- All 12 rows: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. ✔ (no row uses `reporting_rate` = 1.0; the largest is 0.980)
- Cross-quantity coherence per (country, metric), median and both bounds:
  - **DRC cases:** 1 − 0.400 = 0.600 ✔; 1/0.400 = 2.5000 → 2.50 ✔; 1/0.482 = 2.0747 → 2.07 ✔ (= factor lo50, the upper tail of the rate being the lower tail of the factor); 1/0.340 = 2.9412 → 2.94 ✔; 1/0.600 = 1.6667 → 1.67 ✔; 1/0.253 = 3.9526 → 3.95 ✔; 1−0.482 = 0.518 ✔; 1−0.340 = 0.660 ✔; 1−0.600 = 0.400 ✔; 1−0.253 = 0.747 ✔.
  - **DRC deaths:** 1 − 0.735 = 0.265 ✔; 1/0.735 = 1.3605 → 1.36 ✔; 1/0.790 = 1.2658 → 1.27 ✔; 1/0.649 = 1.5408 → 1.54 ✔; 1/0.870 = 1.1494 → 1.15 ✔; 1/0.525 = 1.9048 → 1.90 ✔; 1−0.790 = 0.210 ✔; 1−0.649 = 0.351 ✔; 1−0.870 = 0.130 ✔; 1−0.525 = 0.475 ✔.
  - **Uganda cases:** 1 − 0.895 = 0.105 ✔; 1/0.895 = 1.1173 → 1.12 ✔; 1/0.930 = 1.0753 → 1.08 ✔; 1/0.834 = 1.1990 → 1.20 ✔; 1/0.980 = 1.0204 → 1.02 ✔; 1/0.745 = 1.3423 → 1.34 ✔; 1−0.930 = 0.070 ✔; 1−0.834 = 0.166 ✔; 1−0.980 = 0.020 ✔; 1−0.745 = 0.255 ✔.
  - **Uganda deaths:** 1 − 0.695 = 0.305 ✔; 1/0.695 = 1.4388 → 1.44 ✔; 1/0.781 = 1.2804 → 1.28 ✔; 1/0.623 = 1.6051 → 1.61 ✔; 1/0.905 = 1.1050 → 1.10 ✔; 1/0.520 = 1.9231 → 1.92 ✔; 1−0.781 = 0.219 ✔; 1−0.623 = 0.377 ✔; 1−0.905 = 0.095 ✔; 1−0.520 = 0.480 ✔.
- Tail direction carried through consistently: the upper tail of `reporting_rate` is the lower tail of `underreporting_rate` and `underreporting_factor`. ✔
- `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on every row. ✔
- Per-country and per-metric differences justified from the data (section 6). ✔
- 6 rows per country, 12 total; header exactly `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; no `horizon` / `days_from_anchor` columns; rates to 3 dp, factors to 2 dp; schema identical to `forecasts/underreporting/2026-08-25.csv` and its four predecessors. ✔
- Anchor arithmetic independently validated: provincial cases and deaths sum exactly to the national totals (6 100 and 2 950); reconstructed cumulative increments equal the sum of the reported daily notifications (586) and of the daily community + intra-CTE death splits (308) with zero residual; the reconstruction reproduces the independent GitHub values for 24, 26 and 28 August exactly. ✔
- Every figure traceable to a file listed in section 1; no external, remembered or outside numbers used; the one applied benchmark (expected true CFR 0.20–0.34) is labelled as repo-derived and uncertain. ✔
