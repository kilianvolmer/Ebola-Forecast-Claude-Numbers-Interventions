# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DRC + Uganda)

`forecast_date` = **2026-08-25** (run context; no clock available).

Estimand: **present-state permanent undercount** — how far *reported confirmed* counts fall short of the *true* totals as of the anchor. This is **not** a +1..+4-week forecast of counts, regime or spillover, and it is **not** late-reporting backfill: the target is cases/deaths that will **never** enter the confirmed count (bodies buried unswabbed, mild cases never tested, deaths never alerted), not counts still sitting in the DHIS2 harmonisation pipeline.

Companion prior: `reasoning/2026-08-18_underreporting.md` + `forecasts/underreporting/2026-08-18.csv` (anchors 15 Aug / 28 Jul). Read and used as a prior, **not copied**; section 8 documents every move.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC confirmed case/death/recovered daily series; rows to **2026-08-22** (several column-shifted — see §1b) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INRB-UMIE/BDBV2026-Data GitHub series (latest GitHub date **2026-08-20**, 5 375 / 2 557 / 1 167); `insp_fallback` for **2026-08-22 → INSP SitRep n°0100** (`insp.cd/sitrep-n0100-mvebdb-22-08-2026/`, `100.pdf`); `insp_gap_fallbacks` for n°094 (16 Aug), n°096 (18 Aug), n°099 (21 Aug), n°0100 (22 Aug) and the earlier n°090–092 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot rows for 2026-07-21 and **2026-07-28**: 20 cases, 2 deaths, 18 recoveries, 15 imported / 5 local, 604 alerts / 594 verified, 831 contacts listed / 821 completed, 0 active contacts, 0 admissions, **3 525 tested** (2 482 on 21 Jul), 5 465 travellers screened |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda confirmed case series flat at 20 to 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of **2026-07-28**, now "**Updated 28 days ago**"; `latest_total_persons_tested` 3 525 |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 716–723, `status: active`, last confirmed case **2026-08-22**, SitRep n°094–n°0100 day by day); province records — Ituri (1439), North Kivu (4453), South Kivu (6834), Haut-Uélé (12085), Tshopo (12460), Bas Uélé (14066); health-zone records (Bunia 2995, Rwampara 2462, Mongbwalu 1949, Bambu 5742, Nizi 6155, Nyankunde 3757, Lita 9114, Mangala 9402, Nia-Nia 10743, Tchomia 10151, Mandima 11581, Fataki 11014, Katwa 5301, Butembo 4853, Beni 8119, Musienene 11257, Kyondo 7806, Wamba 11749); **Uganda country record (3235, `status: ended`, last case 21 Jun)**; France (11436, `ended`, single imported case); Germany (13638, medevac-only) |
| `data/context-summaries/context_summary.json` | Community-death share, CFR drivers and the WHO facility split (19721); provincial CFR differential (15541); burial pillar and swab coverage (11492, 12615); IPC rings and decontamination (952, 15664); alert funnel (6321, 4631); contact follow-up (4631); frontline-provider cohort (497); bed occupancy and saturation (11033); harmonisation / internal inconsistencies / unallocated deaths (3987, 12277); points of entry and screening refusals (5095, 8838, 13630); abscondment and refusals of isolation (8335); strikes and non-payment (13073); insecurity and machete attacks (2717, 20724, 21303); Haut-Uélé weakness (20224, 21218); Tshopo (20581, 20973, 22178); Bas Uélé (22091, 22372, 22414); South Kivu (17745); Mongbwalu retrospective (3329); cases outside known chains (19750); Uganda non-specific presentation (5745); WHO report 14 comparison of 21-day windows (17462) |
| `data/npi-summaries/npi_summary.json` | Alert funnel 20–22 Aug (588); contact follow-up and **Africa CDC's refreshed contact-elicitation note** (1310); burial pillar Ituri/NK/Haut-Uélé/Tshopo day by day (1918, 10555, 13607, 14141); laboratory throughput and positivity (2506); bed capacity/occupancy (4280); ring opening (6405, 10182); points of entry (5451); NK IPC reporting completeness (11222) |
| `data/pharma-summaries/pharma_summary.json` | Installed capacity and occupancy to 22 Aug (927); admissions, exits, recoveries, abscondments, intra-CTE deaths and **NK intra-CTE mortality** (1635); Haut-Uélé CTEs and in-hospital lethality (4219, 5417); Bas Uélé capacity (5386, 5534); Tshopo CTE (4837); **first Ervebo consignment, 21 Aug (5566)** |
| `data/context-summaries/screened_reports.json`, `data/{npi,spread,pharma}-summaries/screened_reports.json` | Newest screened source = **`2026-08-22_INSP_report.pdf`**; newest WHO weekly = external situation report **14** (data as of 16 Aug); newest Africa CDC brief No. 91 (16 Aug) |

### 1a. Reconciliation of sources on matching dates (WHO / INSP authoritative over Africa CDC)

Provincial totals in `spread_summary` reconcile **exactly** to the national total at the anchor:

- cases: Ituri 4 607 + North Kivu 714 + Haut-Uélé 173 + Tshopo 15 + Bas Uélé 2 + South Kivu 3 = **5 514** = national ✔
- deaths: Ituri 2 065 + North Kivu 490 + Haut-Uélé 77 + Tshopo 8 + Bas Uélé 1 + South Kivu 1 = **2 642** = national ✔

(Tshopo 15/8 and Bas Uélé 2/1 were obtained by subtraction and then independently confirmed: INSP's published provincial case fatality of **53.3% for Tshopo on 20 August** equals 8/15 = 53.33%, and the Bas Uélé record states "2 cumulative confirmed cases and 1 confirmed death (case fatality 50.0%) across 2 of its 11 health zones".)

Provincial crude CFRs at the anchor: Ituri 2 065/4 607 = **44.82%** (INSP publishes 44.8%), North Kivu 490/714 = **68.63%** (INSP 68.6%, the highest of the mainland provinces), Haut-Uélé 77/173 = **44.51%**, Tshopo 8/15 = **53.33%**, South Kivu 1/3 = 33.3%, Bas Uélé 1/2 = 50.0%. National 2 642/5 514 = **47.914%** (INSP publishes 47.9%).

Africa CDC's brief No. 91 (16 Aug) and WHO's external situation report 14 (data as of 16 Aug) both give 5 021 / 2 378 / 47.4%, identical to INSP's n°094 for the same reporting day — no disagreement to resolve. Where Africa CDC and INSP differ in wording (e.g. Africa CDC quoting 70.5% for North Kivu on 16 Aug against INSP's 68.1% on 20 Aug) the INSP/WHO figure for the matching day is used.

### 1b. Column-shift corrections in the processed CSV (**required this round**)

The CSV's last eight rows are only partly in the declared column order. Every value below was checked against the authoritative INSP narrative in `spread_summary` (SitRep n°093–n°0100) and against monotonicity of the cumulative series.

| CSV row | As written in the CSV | Diagnosis | Value used |
|---|---|---|---|
| 2026-08-16 | cases 5 021, deaths **blank**, recovered 1 061 | deaths missing; 1 061 is a genuine recovered value (1 040 on 15 Aug) | 5 021 / **2 378** (n°094) / 1 061 |
| 2026-08-17 | 5 105 / 2 420 / 1 091 | correct order | 5 105 / 2 420 / 1 091 |
| 2026-08-18 | cases 5 208, deaths **blank**, recovered **2 476** | **deaths written into the recovered column**; 2 476 is impossible as recoveries (1 091 on 17 Aug) and exactly matches n°096's deaths | 5 208 / **2 476** / n.a. |
| 2026-08-19 | 5 290 / 2 516 / 1 152 | correct order | 5 290 / 2 516 / 1 152 |
| 2026-08-20 | 5 375 / 2 557 / 1 167 | correct order (also the GitHub series' last date) | 5 375 / 2 557 / 1 167 |
| 2026-08-21 | cases **2 606**, deaths blank, recovered **5 458** | **cases and deaths transposed into the cases/recovered columns**; n°099 gives 5 458 cases and 2 606 deaths | **5 458 / 2 606** / n.a. |
| 2026-08-22 | cases **2 642**, deaths blank, recovered 1 200 | **the deaths value sits in the cases column**; the true case total (5 514) is absent from the CSV entirely; 1 200 is a genuine recovered value | **5 514 / 2 642** / 1 200 |
| 2026-08-12/13/14 | deaths 634/749/777, recovered 2 184/2 214/2 272 | deaths and recovered transposed (as last round) | deaths **2 184 / 2 214 / 2 272** |
| 2026-08-05, 2026-08-06 | blank row; 5 / 53 / 3 | unusable (parsing failures) | excluded from all arithmetic |

**Validation of the reconstruction (the strongest internal check available in the repo).** With the corrections applied, the cumulative series is monotone and its increments match the reported daily notifications to the unit:

- cases 4 945 → 5 021 → 5 105 → 5 208 → 5 290 → 5 375 → 5 458 → **5 514**; increments +76, +84, +103, +82, +85, +83, +56 = **569**. Reported new confirmations of the day: 76, 84, 103, 81, 85, 83, 55 = **567**, plus exactly two retrospective additions documented by INSP (Tshopo 14 → 15 on 19 Aug; one Haut-Uélé case added on 22 Aug after data correction) = **569** ✔
- deaths 2 325 → 2 378 → 2 420 → 2 476 → 2 516 → 2 557 → 2 606 → **2 642**; increments +53, +42, +56, +40, +41, +49, +36 = **317**, exactly the sum of the reported confirmed deaths of the day (53, 42, 56, 40, 41, 49, 36) ✔

The spurious 2 606 / 2 642 in the cases column and 5 458 / 2 476 in the recovered column were **excluded from all arithmetic** and are used below only as evidence of data quality.

## 2. Frame

**Countries included**

- **DRC** — active transmission. Country record `status: active`, last confirmed case **2026-08-22**; Ituri, North Kivu and Haut-Uélé all `active` with last case 22 Aug; Tshopo `active` (last case 16 Aug); Bas Uélé `active` (last case 18 Aug, Viadana newly affected); South Kivu residual (`ended`, 68 days without a case at 17 Aug). Geographic extent at the anchor: **57 of 151 health zones (37.7%) in six provinces**, 246 of 3 104 health areas — two more health zones than a week ago (Viadana, Bas Uélé, 18 Aug; Mutwanga, North Kivu, 21 Aug).
- **Uganda** — included **only for continuity with the previous four rounds**, with an explicit health warning. Uganda's MoH **declared the outbreak over on 28 July 2026**; `spread_summary`'s Uganda record is `status: "ended"` (last confirmed case 21 June 2026), and Africa CDC states Uganda's figures "are retained only as a closed-outbreak historical total for continental reporting". Under the task's own inclusion rule ("countries with active/ongoing reported transmission") Uganda would be **excluded**; its rows here are a **retrospective ascertainment estimate on a final, closed cumulative count** (20 confirmed cases / 2 confirmed deaths), not a nowcast of live transmission.

**Countries excluded** (single imported / medevac-only, no local transmission — noted as instructed):

- **France** — one imported confirmed case (ALIMA intensive-care physician, confirmed 24 Jun); record `status: ended`, no secondary transmission.
- **Germany** — one humanitarian worker medically evacuated from Bunia to a Frankfurt high-level isolation unit; `spread_pathway` explicitly "international exportation through medical evacuation", no local transmission.
- **Kenya, South Sudan and other neighbours** — preparedness/readiness only, no confirmed case, no country record in `spread_summary`.

**Anchors** (as-of date of the latest reliable reported counts)

- **DRC: 2026-08-22** — **5 514** cumulative confirmed cases, **2 642** confirmed deaths, 1 200 recovered (INSP SitRep n°0100, reporting day 22 August 2026). Crude national CFR = 2 642/5 514 = **47.91%** (INSP publishes 47.9%).
- **Uganda: 2026-07-28** — 20 confirmed cases, 2 confirmed deaths (MoH dashboard as-of 28 July, unchanged since 21 June and now 28 days stale). Same day as the end-of-outbreak declaration, so this is the final count. Unchanged anchor from the three previous rounds, which keeps the Uganda series directly comparable.

No `+1..+4` horizons and no `horizon` / `days_from_anchor` columns: the estimate is for the present state at the anchor.

---

## 3. DRC — deaths

Mechanism: a death enters the confirmed count only if (a) it occurs in a designated treatment/transit centre in an already-confirmed patient, or (b) it is alerted, reached by a burial team, **post-mortem swabbed**, and the swab is positive and reported.

### Signal D1 — where confirmed deaths occur (the pool at risk of being missed)

National daily split of confirmed deaths into community deaths (positive post-mortem swab) vs deaths inside treatment centres, from INSP SitReps n°094–n°0100 via `spread_summary` line 723:

| Reporting day | community | intra-CTE | total | community share |
|---|---|---|---|---|
| 16 Aug | 30 | 23 | 53 | 56.6% |
| 17 Aug | 29 | 13 | 42 | 69.0% |
| 18 Aug | 35 | 21 | 56 | 62.5% |
| 19 Aug | 23 | 17 | 40 | 57.5% |
| 20 Aug | 18 | 23 | 41 | 43.9% |
| 21 Aug | 27 | 22 | 49 | 55.1% |
| 22 Aug | 23 | 13 | 36 | 63.9% |
| **16–22 Aug** | **185** | **132** | **317** | **58.36%** |

Arithmetic: 30+29+35+23+18+27+23 = 185; 53+42+56+40+41+49+36 = 317; 185/317 = 0.58360. Most recent four days 19–22 Aug: (23+18+27+23)/(40+41+49+36) = **91/166 = 54.82%**.

This is **flat** against the prior round's window (12–15 Aug: 113/194 = 58.25%) with a slightly better recent tail. INSP corroborates on 20 August: "of the 41 confirmed deaths recorded in the 24 hours to 20 August 2026, 18 (43.9%) were community deaths ascertained by post-mortem swab against 23 that occurred inside treatment centres".

**WHO's facility split is retained** (labelled: single stated figure, week to 26 July, `context_summary` 19721): "operationally, community deaths include all deaths occurring outside designated treatment facilities even though **approximately 30% of them occur in non-designated health facilities rather than in the community**". A body in a health facility or morgue is far more likely to be alerted and swabbed than a body in a household. WHO's own weekly figure for 20–26 July was 186 of 296 (62.8%) community vs 110 (37.2%) in designated centres — consistent with, and slightly above, the anchor-window 58.4%.

Adopted Ituri confirmed-death composition (rounding 58.4% to 0.58): designated treatment centre **0.42**, non-designated health facility 0.58 × 0.30 = **0.174**, household/community 0.58 × 0.70 = **0.406**.

### Signal D2 — post-mortem swab coverage of death alerts

**Ituri burial pillar** (`context_summary` 11492 / 12615, `npi_summary` 1918):

| Date | death alerts (incl. carry-over) | swabs | burials | swabs/alerts |
|---|---|---|---|---|
| 17 Aug | 85 | 58 (15 failures) | 73 | 68.2% |
| 18 Aug | 103 | 56 (6 failures) | 79 | 54.4% |
| 19 Aug | 82 | 62 (13 failures) | 77 | 75.6% |
| 20 Aug | 82 | 45 (15 failures) | — | 54.9% |
| 21 Aug | 93 (13 carried) | 60 of the 76 taken in charge (16 failures) | 72 (77.4%) | 64.5% |
| 22 Aug | not published | 12 failures recorded | — | — |

Window **17–21 Aug = (58+56+62+45+60)/(85+103+82+82+93) = 281/445 = 63.15%**, against the prior round's 330/501 = 65.9% (9–14 Aug). Adopted overall Ituri coverage **0.63** (mild slippage). Note the anchor day itself publishes **no alert/swab totals at all** for Ituri, only 12 swab failures with resistance at Bambu, Nyankunde, Rwampara, Aru and Fataki.

Directly measured stratum gradient (12 August, still the only day INSP splits burial completion by setting): households **43 of 59 = 72.9%**, non-designated health facilities **7 of 8 = 87.5%**, treatment centres **20 of 21 = 95.2%**; on 14 August the 69 swabs were 64 in households and 5 in health-care establishments. This confirms the ordering assumed by the model (household worst, ETC best); no newer split exists.

Scaling the prior round's stratum swab probabilities to the new 0.63 overall and keeping the measured gradient: adopted `P(swab | household death alert)` = **0.67** (prior 0.68 at 0.64 coverage: 0.68 × 63/64 = 0.6694) and `P(swab | facility death alert)` = **0.84** (0.85 × 63/64 = 0.8367).

**North Kivu improved sharply**: 16 Aug 43 of 44 alerts swabbed; 18 Aug 53 of 54 (one failure, community resistance at Beni); 19 Aug 46 of 49; **20 Aug all 44 (100%) — INSP states "community acceptance of post-mortem sampling was complete"**; 21 Aug 33 of 34. Window **16–21 Aug = (43+53+46+44+33)/(44+54+49+44+34) = 219/225 = 97.33%**, against 138/162 = 85.2% last round. NK death alerts are structurally easier to swab because they are dominated by facility deaths (**37 of 49 alerts on 12 Aug, 75.5%, in health-care establishments** against 8 in the community and 4 in treatment centres; 67% in facilities on 20 July, 89.4% on 21 July). Counter-evidence at the anchor: community resistance reported at Katwa, Butembo, Kalunguta and Beni on 22 Aug, the Bundji cemetery road impassable, and IPC reporting covering **only 7 of North Kivu's 12 health zones**.

**Haut-Uélé** now has a functioning burial pillar but a tiny one: 21 Aug six bodies swabbed within six newly opened rings with six Red Cross burials; **22 Aug one of three death alerts could not be swabbed** (2/3 = 66.7%). **Tshopo**: 19 Aug both death alerts swabbed; **21 Aug only 1 of 4 alerts (3 of the day + 1 carried) swabbed, one burial, two postponed (25%)**.

**Coverage caveat that keeps the interval wide:** no burial-pillar health-zone reporting-completeness figure newer than **10 of Ituri's 29 health zones (34%) on 7 August** appears in the repo; on 22 August North Kivu's IPC reporting covered 7 of 12 zones and only 8 of Ituri's 28 affected zones escalated community concerns (19%). The swab ratios are internally consistent but may come from the better-performing minority of zones.

### Signal D3 — deaths that never generate an alert

- Burial-pillar **alert reporting rate of 40% (11 of 25)** in Ituri, 15 July — still the only such measurement in the repo.
- Mongbwalu retrospective (18 May, `context_summary` 3329): a review of 256 patient records for 1 Apr – 14 May found 57 hospital deaths, while a meeting with five health-area nurses **surfaced a further 45 community deaths that had never been notified** → 45/102 = **44.1% invisible at outbreak start**.
- **Alert handling improved further.** National funnel, 16–22 Aug (`context_summary` 6321, `npi_summary` 588):

| Day | alerts | verified | validated suspected | investigated | transferred |
|---|---|---|---|---|---|
| 16 Aug | 1 067 | 957 (89.7%) | 272 (28.4%) | 270 (99.3%) | 134 |
| 17 Aug | 1 654 | 1 239 (74.9%) | 394 (31.8%) | 291 (73.9%) | 105 |
| 18 Aug | 1 840 | 1 636 (88.9%) | 389 (23.8%) | 388 (99.7%) | 237 |
| 19 Aug | 1 904 | 1 752 (92.0%) | 366 (23.8%) | 327 (89.3%) | 185 |
| 20 Aug | 1 588 | 1 340 (84.4%) | 301 (22.5%) | 239 (79.4%) | 188 |
| 21 Aug | 1 656 | 1 488 (89.9%) | 345 (23.2%) | 345 (100%) | 191 |
| 22 Aug | 1 164 | 1 109 (95.3%) | 212 (19.1%) | 198 (93.4%) | 123 |
| **Total** | **10 873** | **9 521 (87.57%)** | **2 279 (20.96%)** | **2 058 (90.30%)** | **1 163** |

Arithmetic: verified 957+1 239+1 636+1 752+1 340+1 488+1 109 = 9 521; alerts 1 067+1 654+1 840+1 904+1 588+1 656+1 164 = 10 873; 9 521/10 873 = 0.8757. Investigated 270+291+388+327+239+345+198 = 2 058; validated 272+394+389+366+301+345+212 = 2 279; 2 058/2 279 = 0.9030. Against the prior round's 80.5–87.2% investigation rate this is a further **3–10 point gain**.

- Refusal/insecurity drag intensified at the anchor: **response teams chased with machetes twice** (Rwampara during a decontamination, 21 Aug; **Kilo during an attempted safe and dignified burial, 22 Aug**); a refusal of safe and dignified burial at Kilo (22 Aug); 12 swab failures in Ituri on 22 Aug; **response teams assaulted at Isiro and Pawa (22 Aug)**, Red Cross vehicles vandalised 10 km from Isiro and an ambulance attacked (20 Aug), a body carried off from the Isiro CTE and exposed (20 Aug); the Bundji cemetery road (Beni) impassable (22 Aug); IPC activities blocked at Bafwasende for security reasons (22 Aug); a Bas Uélé index household still undecontaminated because of family resistance on 21 and 22 Aug.
- Counterweight: the system still sweeps broadly — 198–388 validated suspected cases investigated per day against 18–35 confirmed community deaths per day.

Adopted `P(alert raised & reached | true household Ebola death)` = **0.87** in Ituri (90% range 0.72–0.95), **unchanged**: the ~90% investigation rate is a real gain but the machete/assault/swab-failure picture is worse.

### Combining (DRC deaths) — arithmetic

Strata: ETC (`e`), non-designated facility (`f`), household (`c`), true shares summing to 1, stratum ascertainments `a_e`, `a_f`, `a_c`. The observed confirmed share of stratum *i* is `a_i x_i / S` with `S = Σ a_j x_j` the overall ascertainment, so `x_i = (observed_i / a_i)·S` and `Σ x_i = 1` gives **`S = 1 / Σ (observed_i / a_i)`**.

**Ituri**, with `a_e = 0.98` (small loss to pre-diagnosis abscondment — 14 escapes among Ituri's 115 exits on 21 August, 0 among 87 exits on 22 August), `a_f = 0.95 × 0.84 = 0.798`, `a_c = 0.87 × 0.67 = 0.5829`:

- `0.42/0.98 = 0.428571`
- `0.174/0.798 = 0.218045`
- `0.406/0.5829 = 0.696517`
- sum = 1.343133 → **S = 1/1.343133 = 0.74453**

Sensitivity to the contested WHO facility split (all 0.58 treated as household): `0.42/0.98 + 0.58/0.5829 = 0.428571 + 0.994853 = 1.423424` → **S = 0.70253**. Midpoint (0.74453, 0.70253) = 0.72353 → adopted **a_Ituri = 0.72** (unchanged: the death composition shifted slightly toward CTE deaths, 0.40 → 0.42, which helps; swab coverage slipped 0.64 → 0.63, which offsets).

**North Kivu**, same formula with province-specific inputs. Observed NK death composition over 19–22 Aug: community 8+10+9+11 = 38, intra-CTE 4+1+4+3 = 12, total 50 → **community 76.0%, CTE 24.0%** (each day reconciles to the provincial cumulative: 440→452→463→476→490). Because ~82% of NK's non-CTE death alerts arise in health-care establishments (75.5 : 16.3 on 12 Aug), split the 0.76 as f = 0.76 × 0.822 = **0.625**, c = 0.76 × 0.178 = **0.135**, e = **0.24**. With `a_e = 0.98`, `a_f = 0.95` (97.3% swab coverage, near-complete morgue swabbing, 100% acceptance on 20 Aug), `a_c = 0.75`:

- `0.24/0.98 = 0.244898`
- `0.625/0.95 = 0.657895`
- `0.135/0.75 = 0.180000`
- sum = 1.082793 → S = **0.92354**

Discounted to **a_NK = 0.88** for reporting completeness (IPC reporting from only 7 of 12 health zones on 22 Aug; community-engagement data from 2 zones), the **weakest contact follow-up of the large provinces (82.2%, 6 448/7 846 at the anchor)** and the resistance cluster at Katwa/Butembo/Kalunguta/Beni. Up from 0.84 last round, driven by the 85.2% → 97.3% swab-coverage jump.

**Haut-Uélé: 0.50** (prior 0.47). Improving — contact follow-up **61.8% (15 Aug) → 77.9% (1 260/1 617, 22 Aug)**, burial pillar reporting (6 swabs/6 burials on 21 Aug, 2 of 3 alerts on 22 Aug), rings opened (6 on 21 Aug, 3 on 22 Aug), capacity expanded to 130 beds on 18 Aug. Still very weak — **no standards-compliant CTE** (seven operational but "insufficiently equipped", only Watsa meeting standards), **Isiro at 120% and Wamba at 140% occupancy** at the anchor, **in-hospital lethality 82.4% at Pawa and 51% at Isiro**, a stockout of essential generics at Isiro, **five points of control still on strike for non-payment on 22 Aug**, no transport for supervision, teams assaulted at Isiro and Pawa; cases 138 → **173**, deaths 62 → **77**.

**Tshopo: 0.50** (unchanged). Alert reporting resumed (49 alerts on 17 Aug, 111 on 18 Aug), contact follow-up 100% (490/490) — but on a register of only 490 contacts for 15 cases; **only 1 of 4 death alerts swabbed on 21 Aug**; point-of-entry functionality **35% (7 of 20)**; CTE reduced to 14 beds with no safe blood and an insufficient biological platform; IPC blocked at Bafwasende for security on 22 Aug.

**Bas Uélé: 0.35** (unchanged). Two health zones affected (Buta 12 Aug, Viadana 18 Aug), 2 cases / 1 death; contact follow-up **53.4% (125/234), the weakest of the affected provinces**; no ambulance at all on 21 and 22 Aug; no medicines prepositioned in six health zones; Buta CTE still under construction; index household decontamination still blocked by resistance at the anchor.

**South Kivu: 0.80** (unchanged). 68 days without a case at 17 Aug; reporting resumed 17–18 Aug (10 and 18 alerts, all validated ones investigated).

| Province | reported deaths R | ascertainment a | implied true T = R/a |
|---|---|---|---|
| Ituri | 2 065 | 0.72 | 2 868.1 |
| North Kivu | 490 | 0.88 | 556.8 |
| Haut-Uélé | 77 | 0.50 | 154.0 |
| Tshopo | 8 | 0.50 | 16.0 |
| Bas Uélé | 1 | 0.35 | 2.9 |
| South Kivu | 1 | 0.80 | 1.3 |
| **Total** | **2 642** | — | **3 599.0** |

National death reporting rate = 2 642/3 599.0 = **0.7341** → factor 1.36. Tempered to a median of **0.715** because (i) `a_Ituri` rests on assumed stratum ascertainments and on WHO's single-stated 30% facility figure; (ii) the Ituri swab ratios come from a burial pillar whose last stated reporting completeness was 34% of health zones, and the anchor day published no Ituri alert/swab totals at all; (iii) **the epidemic is redistributing toward the provinces with the weakest ascertainment** — WHO report 14 compares the 21 days to 16 August with the preceding 21 days and finds Ituri declining (cases −4.8%, deaths −12.6%) while **North Kivu rose +72.4% cases / +82.1% deaths and Haut-Uélé +156.4% / +100.0%** (Wamba +281.8%, Beni +226.7%, Fataki +246.7%, Isiro +150.0%); (iv) **233 confirmed deaths that occurred in Ituri treatment centres are still "to be allocated" by health zone** at the anchor (206 on 20 Aug, 223 on 21 Aug, 130 on 15 Aug), a growing pool of unlocated records.

**Adopted DRC deaths: `reporting_rate` median 0.715** (factor 1.40), 50% [0.635, 0.774], 90% [0.520, 0.860].

Interval construction — the 90% bounds are stressed-input corners of the same estimator, damped; the 50% bounds are then placed at the Gaussian-shape fraction **0.410** of the distance from the median to each 90% bound (the same shape the case-side damping factors imply, see §4), which is documented and applied identically to all four country × metric pairs.

- **hi90 0.860** — best case: community share at its observed low (0.439, as on 20 Aug) so ETC 0.561, f = 0.1317, c = 0.3073, with `a_c = 0.95 × 0.79 = 0.7505` (0.789 being the best observed Ituri daily swab rate, 60 of 76 taken in charge on 21 Aug), `a_f = 0.93`, `a_e = 0.98`: `0.572449 + 0.141613 + 0.409460 = 1.123522` → a_Ituri = 0.8901; with NK 0.95, HU 0.66, Tshopo 0.68, Bas Uélé 0.50, SK 0.90: T = 2 320.0 + 515.8 + 116.7 + 11.8 + 2.0 + 1.1 = 2 967.3, r = 2 642/2 967.3 = **0.8903** → hi90 set at **0.860**, below the raw corner because it compounds the single best day of every input.
- **lo90 0.520** — worst case: community share at its observed high (0.690, as on 17 Aug), no facility split, `a_c = 0.72 × 0.549 = 0.3924` (0.549 being the worst observed Ituri daily swab rate, 45 of 82 on 20 Aug), `a_e = 0.95`: `0.310/0.95 = 0.326316`, `0.690/0.3924 = 1.758410`, sum 2.084726 → a_Ituri = 0.4797; with NK 0.76, HU 0.34, Tshopo 0.34, Bas Uélé 0.22, SK 0.70: T = 4 305.0 + 644.7 + 226.5 + 23.5 + 4.5 + 1.4 = 5 205.7, r = **0.5075** → lo90 set at **0.520**, marginally above the raw corner because that corner compounds the worst community share, the worst swab day and the worst provincial values simultaneously while the measured ~90% investigation rate and NK's 97.3% swab coverage argue against full compounding.
- 50% bounds: `0.715 − 0.410 × (0.715 − 0.520) = 0.715 − 0.07995 = 0.635`; `0.715 + 0.410 × (0.860 − 0.715) = 0.715 + 0.05945 = 0.774`.

Implied true deaths: median **3 695** (50% 3 413–4 161; 90% 3 072–5 081).

## 4. DRC — cases

### Signal C1 — apparent CFR vs a repo-derived expected CFR

Observed crude CFR among confirmed cases: 45.5% (7 Aug) → 47.0% (15 Aug) → 47.4% (16–17 Aug) → 47.5% (18 Aug) → 47.6% (19–20 Aug) → 47.7% (21 Aug) → **47.91% at the anchor** (2 642/5 514; INSP publishes 47.9%). Still rising, but more slowly: **+0.9 points in seven reporting days** against +1.5 points in the eight days to 15 August. WHO (report 14) records the rise from 45.9% to 47.4% and attributes it to "persistent delays in case detection, referral and access to treatment together with the continued predominance of community deaths", not to increased severity; INSP calls the high lethality compatible with "late detection of cases and **under-notification of less severe forms**". Direction: an elevated apparent CFR ⇒ the mild/moderate tail of cases is missing.

**Benchmark (labelled: in-repo derived, uncertain; not an external literature value).** No external or historical BDBV CFR band appears anywhere in this repo — WHO states only that this outbreak "is the largest Bundibugyo virus disease outbreak ever recorded and the second-largest Ebola disease outbreak on record", with no CFR for the two earlier BDBV outbreaks — so none is used. The expected-true-CFR band is built from the best-ascertained in-repo observations, each of which is itself an *upper* bound on the true CFR (each population also misses mild cases), except Uganda which is a *lower* anchor:

| In-repo anchor | value | movement since last round | why it bounds the true CFR |
|---|---|---|---|
| **Uganda, final** | 2/20 = **10.0%** confirmed-only; 3/21 = **14.3%** with WHO's probable | unchanged | Near-exhaustive case-finding: **3 525 tested for 20 cases (0.57% positivity)**, 594/604 alerts verified, 831 contacts with 821 completing 21 days. **Floor** (Kampala care access exceeds Ituri's) |
| INSP 2–4 Jul, 392 recorded deaths | in-hospital case fatality **24.4%** vs community 31.9% | unchanged | in-hospital = cases that reached care |
| **Bambu HZ (Ituri)** at the anchor | 28/127 = **22.05%** | **new anchor this round** | lowest CFR of any sizeable Ituri zone; a zone with its own CTE (saturated for confirmed cases at the anchor) and active burial/ring work |
| Nyankunde HZ (Ituri), 21 Aug | 35/122 = **28.69%** | — | small, well-surveilled zone |
| **Bunia HZ** at the anchor | 402/1 279 = **31.43%** | **up from 30.4%** | best-surveilled large DRC focus, the most affected health zone of the outbreak |
| Rwampara HZ at the anchor | 334/902 = **37.03%** | — | second-largest Ituri focus |
| **Ituri frontline health providers** | 141 confirmed, 43 died = **30.5%** | unchanged (table not refreshed since ~5 Aug) | best-ascertained occupational cohort in DRC — screened, tested early, priority care |
| **North Kivu intra-CTE mortality** | **34–36%** in the third week of August (142/48 = 34%; 155/55 = 35%; 187/67 = 36%; 186/67 = 36%) | **down from 42%** | deaths among confirmed cases actually admitted, against a provincial CFR of 68.6%; heavily selected, since only ~186 of North Kivu's 714 confirmed cases (26%) were ever admitted |
| Haut-Uélé in-hospital lethality | Pawa **82.4%**, Isiro **51%** | unchanged | extreme: in a province with no standards-compliant CTE, essentially only the dying are detected |

Adopted expected-true-CFR band **0.20–0.34, central 0.26 — unchanged**. Two anchors moved down (North Kivu intra-CTE 42% → 34–36%), one moved up (Bunia 30.4% → 31.4%), and Bambu at 22.05% is a new low anchor sitting just above the band's floor. Net: no reason to move the band. The centre stays well below Bunia (31.4%), the frontline-provider anchor (30.5%) and Rwampara (37.0%), all of which are themselves upper bounds, and well above Uganda's 10.0–14.3% floor.

Arithmetic, from `C_rep/C_true = (D_rep/D_true) × (CFR_true/CFR_obs)` with `CFR_obs = 2 642/5 514 = 0.479144`:

- central: `r_C = 0.715 × 0.26/0.479144 = 0.715 × 0.542633 = **0.38798**` (factor 2.58)
- `CFR_true 0.30, r_D 0.774` → `0.626116 × 0.774 = 0.48461`
- `CFR_true 0.23, r_D 0.635` → `0.480023 × 0.635 = 0.30481`
- `CFR_true 0.34, r_D 0.860` → `0.709598 × 0.860 = 0.61026`
- `CFR_true 0.20, r_D 0.520` → `0.417411 × 0.520 = 0.21705`

Upper bound on the bias, for context: among **resolved** confirmed cases only (2 642 deaths, 1 200 recovered) the apparent CFR = 2 642/3 842 = **68.77%**; this is inflated by right-censoring (recovery needs two negative controls), so the cumulative 47.91% is used as the central observed CFR and 68.8% only as evidence that the recovering tail is badly under-captured.

### Signal C2 — cases arising outside known transmission chains (net: more missed cases; still the largest case-side gap)

- WHO (5 Jul): only **32.4%** of confirmed cases were detected through contact follow-up; INSP (12 Jul): **none of Ituri's 27 new confirmed cases that day was a previously listed contact (0%)** and cumulatively only **15–20%** of cases are linked to a registered contact; Africa CDC ranks transmission outside known chains **first** among strategic risks. No later national figure exists in the repo, so this is carried forward qualitatively.
- Contact follow-up at the anchor: **83.4% nationally (14 277 of 17 127), leaving 2 850 listed contacts unseen** — Ituri 85.8% (5 954/6 940), Tshopo 100% (490/490), North Kivu 82.2% (6 448/7 846), Haut-Uélé 77.9% (1 260/1 617), Bas Uélé 53.4% (125/234). This is **below** INSP's 85% threshold (84.4% on 21 Aug, 85.5% on 20 Aug, 82.9% on 19 Aug, 84.0% on 18 Aug, 84.1% on 17 Aug). **Eight Ituri health zones transmitted no contact data**, so Ituri's contacts-to-follow denominator collapsed 13 629 → 6 940 and the national denominator 23 492 → 17 127 — a reporting-completeness artefact, not a real fall in contacts.
- **Africa CDC's contact-elicitation note, refreshed** (`npi_summary` 1310, brief covering to 15 Aug): the follow-up rate "measures follow-up of already listed contacts only"; with about **eight contacts listed per confirmed case against a target of 40–60, actual contact-tracing coverage was estimated at 17.7–26.5% of the 78 000 to 118 000 contacts expected for the 1 958 cases reported in the previous three weeks**. (The 10 August version of the same note gave 12–18%.) So the headline 83.4% is near-complete follow-up of a register roughly **4–6× too small** — better than last round's 5–8×, but the same order of deficit.
- **Ring opening is the harshest number.** Ituri opened **21 rings around its 80 confirmed cases on 21 August (26.0%)** and **14 of 57 identified rings on 22 August (24.6%)**; households decontaminated 47 of 75 (62.7%) on 21 Aug and **24 of 51 (47.1%)** at the anchor. Earlier in the week: **7 of 152 expected rings on 17 August (4.6%)**, 19 of 74 on 18 August (25.7%), 17 of 52 on 20 August (32.7%). INSP attributes the shortfall to insufficient decontamination teams (Fataki, Mangala), lack of mobility (Komanda, Bambu), addresses that could not be found, insecurity in some villages, an input stockout at Mandima and a Rwampara family that chased the team with machetes. So roughly **three-quarters of confirmed cases never have their ring investigated**.
- Net: strongly toward more missed cases. This is the reason the case median is set below the C1 central value.

### Signal C3 — testing rationing / positivity (net: **clearly improved**, the first positive case-side signal in several rounds)

- Ituri new-sample positivity: **21.1% (19 Aug, 56/265)** → 18.3% (20 Aug, 63/344) → **15.9% (21 Aug, 62/389)** → 20.2% (22 Aug, 35/173). Window 19–22 Aug = **216/1 171 = 18.45%**, against the prior round's 319/1 157 = **27.6%** at essentially identical volume (293 vs 289 samples/day). A ~9-point fall in positivity at constant throughput is a genuine widening of the testing net (partly also reflecting Ituri's declining incidence, −4.8% over the last 21 days).
- National at the anchor: Ituri 173 + North Kivu 140 + Haut-Uélé 11 + South Kivu 2 + Bas Uélé 1 = **327 samples for 55 new confirmations (16.8%)**; 21 Aug: 389 + 114 + 12 + 2 = 517 samples for 83 confirmations (16.1%); WHO for 16 Aug: 404 samples nationally, 76 positive (18.8%).
- Confirmatory testing still reaches only validated suspected cases. Funnel at the anchor: **1 164 alerts → 1 109 verified (95.3%) → 212 validated suspected (19.1%) → 198 investigated (93.4%) → 123 transferred → 55 new confirmations.** The validation rate has fallen to its lowest of the period (19.1%), which cuts both ways: better triage or a narrower gate.
- Residual constraints: proximity laboratories still not decentralised in Haut-Uélé (a machine at Isiro plus RadiOne devices); Tshopo's CTE has an insufficient biological platform and no safe blood; Bas Uélé transports samples to the Radi-One site.
- Uganda's contrast: **0.57% positivity (20 cases from 3 525 persons tested)** — roughly **32× more testing per case** than Ituri's 18.45%.

### Signal C4 — cases entering the count only at death (net: slightly worse)

Nationally, community deaths confirmed by post-mortem swab against new confirmations, 16–22 Aug: **185/567 = 32.63%**, against 113/379 = 29.8% for 12–15 Aug and 39.8% for 3–5 Aug. Ituri-specific where INSP publishes the alive/deceased split of positives: **17 of 62 (27.4%) on 21 August and 12 of 35 (34.3%) at the anchor**. So roughly a third of new confirmations still enter the count only as corpses — a modest deterioration on last round. (Caveat: Ituri returns positive re-samplings on some days, so "new confirmations" is not a perfectly clean denominator.)

### Signal C5 — care-seeking and access barriers (net: flat to slightly worse)

Deteriorations: **strikes** — five to six Haut-Uélé points of control (Dusu, Apodo, Aungba, PK6 Route Niangara, Gossamu, Magambe) still on strike for want of provider remuneration on 21–22 Aug; North Kivu's June logistics bonus unpaid and no funds allocated for unloading inputs. **Insecurity** — teams chased with machetes at Rwampara (21 Aug) and Kilo (22 Aug); teams assaulted at Isiro and Pawa (22 Aug); Red Cross vehicles vandalised and a Pawa ambulance attacked (20 Aug); the Bundji cemetery road impassable (22 Aug); IPC blocked at Bafwasende for security (22 Aug); insecurity in villages cited as a reason rings could not be opened (17–20 Aug). **Refusals and disbelief** — **2 820 North Kivu travellers (3%) refused screening at the anchor** (2 383, 2.73% on 17–18 Aug); 14 refusals of isolation at Rwampara, Bunia, Kilo, Damas and Mongbwalu on 21 Aug and **one of four live alerts at Ituri's points of control refused referral (3 of 4 = 75% referred)**; rumours at the Ituri/Tshopo/Haut-Uélé points of entry that money is sought in the name of Ebola, that the water is contaminated and that the disease does not exist (21 Aug); a rumour that Ebola is being injected into children hampering the measles-rubella-polio campaign in North Kivu (22 Aug); a Rwampara family again refusing household decontamination (20 Aug). **Abscondment** — **14 patients escaped from Ituri's treatment centres on 21 August, 10 of them at Sota for want of food**; 0 escapes among Ituri's 87 exits on 22 Aug. **Food** — 25 Ituri patients receiving no food support at the anchor (Kilo 6, Sota 6, Lolwa 9, Rimba 1, Mandima 3). **Saturation despite spare beds** — Nizi and Bambu saturated for confirmed cases and Kilo, Logo and Kigonze for suspected at the anchor although Ituri's overall occupancy is **528 of 965 beds (54.7%)**; North Kivu 167/206 (81.1%); Haut-Uélé 72/130 (55.4%) with **Isiro at 120% for confirmed and Wamba at 140% for suspected**; Tshopo 4 of 14 beds (28.6%); Bas Uélé's Buta CTE still under construction with no ambulance and no prepositioned medicines. **Ambulances** — four of Ituri's out of order on 21 Aug; Bas Uélé none at all on 21–22 Aug.

Improvements: Haut-Uélé's capacity raised from 78 to **130 beds** on 18 Aug (52 hospital beds assigned plus a fitted-out Wamba pavilion); **16 UNICEF vehicles received in Ituri** on 18 Aug for the decontamination teams of six health zones plus 250 litres of fuel; Ituri ambulance availability 33–34 of 35 through the week with 25–58 successful runs; **the first 16 520 Ervebo doses (of 50 120 expected) arrived in Kinshasa on 21 August**, with a compassionate vaccination campaign in preparation in North Kivu.

Net: flat to slightly worse. **No vaccine-driven mild-breakthrough correction is applied**: the doses arrived one day before the anchor and no vaccination had begun; the repo makes no claim about Ervebo's cross-protection against Bundibugyo virus, and none is assumed.

### Signal C6 — count harmonisation / backfill (reduces the *permanent* undercount, but almost no help this week)

Cumulative increments track the daily notifications essentially exactly across the anchor week: **+76/76, +84/84, +103/103, +82/81, +85/85, +83/83, +56/55**, the two extra units being the only documented retrospective additions (Tshopo 14 → 15 on 19 August after harmonisation with the province; one Haut-Uélé case added on 22 August after data correction and reconciliation, appearing in Gombari's cumulative). Confirmed-death increments match the reported deaths of the day exactly on all seven days. There was **no batch reconciliation** of the kind that added 272 cases and 174 deaths in the week to 26 July. Standing incompleteness: **233 Ituri treatment-centre deaths still "to be allocated" by health zone** at the anchor (up from 130 on 15 Aug), Ituri's contact table missing eight health zones, and INSP's own flagged internal inconsistencies (narrative vs table on alert investigation; the frontline-personnel table not updated since ~5 Aug and internally regressive).

**Treatment:** this is *backfill*, not permanent undercount, and the anchor counts already contain what has been absorbed — so it **reduces** the estimated permanent undercount. But with essentially no batch reconciliation in the anchor week, very little of what would otherwise be "missing" was newly captured, which argues against pushing the case reporting rate up.

### Combining (DRC cases)

Central: `r_C = r_D(0.715) × CFR_true(0.26) / CFR_obs(0.479144) = **0.388**`. Adjustments: **C3 improved materially** (Ituri positivity 27.6% → 18.45% at constant volume) and the refreshed C2 contact-coverage estimate moved up (12–18% → 17.7–26.5%), both arguing for a slightly higher case reporting rate; against that, **C4 deteriorated** (29.8% → 32.6%), ring opening still touches only ~25% of confirmed cases, C5 is flat-to-worse and C6 offers no help. Net: keep the median just below the C1 central value.

**Adopted DRC cases: `reporting_rate` median 0.390** (factor 2.56), 50% [0.331, 0.470], 90% [0.246, 0.585].

The 90% bounds are the joint spread of `CFR_true ∈ [0.20, 0.34]` and `r_D ∈ [0.520, 0.860]`, giving raw corners **0.2171 / 0.6103**, damped inward using the same proportional damping as the three previous rounds (×0.632, ×1.500 about the median) because the two inputs are **not independent** — both are driven by the same community-death and late-detection dynamics, so the raw corners double-count. Arithmetic: 0.390 × 0.632 = 0.24648 → **0.246**; 0.390 × 1.500 = **0.585**. The 50% bounds use the same Gaussian-shape fraction 0.410 as the death rows: `0.390 − 0.410 × 0.144 = 0.331`; `0.390 + 0.410 × 0.195 = 0.470`. (The raw 50% corners from the formula, `r_D ∈ [0.635, 0.774]` × `CFR_true ∈ [0.23, 0.30]`, are 0.3048 / 0.4846 — bracketing the damped values, as intended. The damping factors ×0.632/×1.500 themselves imply a lower/upper shape ratio of 0.368/0.500 ≈ 0.41, which is why the same 0.410 is used throughout.)

Implied true cases: median **14 138** (50% 11 732–16 659; 90% 9 426–22 415). Implied true CFR = 3 695/14 138 = **26.1%**, sitting inside the adopted 0.20–0.34 benchmark band and essentially on its 0.26 centre — a good internal coherence check.

## 5. Uganda — cases and deaths

**Status.** Outbreak **declared over on 28 July 2026**; no new case anywhere in the repo through the DRC anchor of 22 August; the MoH dashboard has not been refreshed ("Updated 28 days ago"). Thirty-five days beyond the 42-day countdown have now elapsed silently. The estimate below is a **retrospective ascertainment estimate on a closed count**, not a nowcast of live transmission.

**Direct in-repo arithmetic anchor.** WHO's reconciled Ugandan total is **21 cases (20 confirmed + 1 probable) and 3 deaths (2 confirmed + 1 probable), case fatality 14.3%**, repeated in `spread_summary` from 30 May through the end of the outbreak. The confirmed-only metric therefore misses, by WHO's own count, exactly one case and one death (the same individual):

- cases: 20/21 = **0.9524** → factor 1.05
- deaths: 2/3 = **0.6667** → factor 1.50

The asymmetry is mechanical: a death without a specimen can never be laboratory-confirmed, and with a denominator of only 3 deaths that single unswabbed death costs a third of the count, whereas the same individual costs only 1/21 of the case count.

**Signals raising the Ugandan reporting rate (both metrics)** — **3 525 persons tested for 20 cases (0.567% positivity)**, up from 2 482 at 21 July: the testing counter kept moving after the declaration and still surfaced nothing, mild new evidence of continued looking; four laboratories including mobile labs at Bwera and Arua with turnaround <24 h; **594 of 604 alerts verified (98.3%)**; 831 contacts listed with **821 (98.8%) completing 21 days and no new linked case**; enhanced mortality surveillance including swabbing of non-trauma deaths in high-risk border districts and the Kampala Metropolitan Area; all suspected cases reclassified after investigation; outcomes fully resolved (18 recoveries + 2 deaths = 20, 0 admissions, 0 active contacts).

**Signals lowering it** — non-specific early presentation (the second confirmed case was **treated for suspected malaria** first); four to five health-worker infections implying unrecognised exposure before recognition; mild/paucisymptomatic infections among the 831 contacts would not have been swabbed unless symptomatic, and "under-notification of less severe forms" is exactly the dominant missing pool in DRC; the non-trauma-death safety net was itself only partly covered (**184 non-trauma deaths recorded with 40 samples collected as of 27–29 May, 21.7%; 456 recorded with 212 samples as of 7 June, 46.5%**); source disagreement on alert verification (`npi_summary`: 804 alerts of which 594 verified as of 17 June = 73.9%, against the dashboard's 604/594 = 98.3% — the dashboard is preferred as the more authoritative source on the matching final date, but the discrepancy widens the interval); the case/death counters are frozen and now 28 days stale.

**Adopted Uganda cases: `reporting_rate` median 0.895** (factor 1.12), 50% [0.834, 0.930], 90% [0.745, 0.980].
Derivation: 0.9524 from the WHO reconciliation, discounted ~6% for the unsampled mild tail among the 831 monitored contacts (21 × 1.06 ≈ 22.3 true → 20/22.3 = 0.897). Nudged marginally up from the prior 0.890 and the interval marginally tightened, because a further seven days elapsed with the count closed and **the testing denominator rose 2 482 → 3 525 (positivity 0.81% → 0.57%) without surfacing a case**. 90% bounds: 20/0.980 = 20.4 true cases (essentially only WHO's probable was missed) to 20/0.745 = 26.8 (about six further infections never captured). Implied true cases ≈ **22.3**.

**Adopted Uganda deaths: `reporting_rate` median 0.695** (factor 1.44), 50% [0.623, 0.781], 90% [0.520, 0.905] — **carried unchanged** (no new Uganda death evidence appeared this round). Centred slightly above the documented 2/3 = 0.667 because that single probable death is the only documented gap, but held below 0.72 because the non-trauma-death safety net sampled only **212 of 456 recorded non-trauma deaths (46.5%)**. 90% bounds: 2/0.905 = 2.21 true deaths (the probable death being only marginally more likely than not a true BDBV death) to 2/0.520 = 3.85 (one further unrecognised death beyond the probable). Implied true deaths ≈ **2.88**. Implied Uganda true CFR = 2.88/22.3 = **12.9%**, consistent with WHO's 14.3% including the probable. `reporting_rate = 1.0` is deliberately not used for either metric.

## 6. Why the four (country × metric) answers differ

| | cases | deaths | why |
|---|---|---|---|
| **DRC** | 0.390 | 0.715 | Deaths are actively hunted (SDB teams, post-mortem swabbing of ~63% of Ituri death alerts and **97% of North Kivu's**, 198–388 validated suspects investigated per day at a ~90% investigation rate) and ~42% of confirmed deaths occur inside designated centres with a further ~17% in non-designated facilities, where capture is good; cases require a living person to present *and* be tested in a system that confirms **55 cases from 1 164 alerts and 327 analysed samples** at the anchor, with 68–85% of cases arising outside known contact chains, ~8 contacts listed per case against a 40–60 target (17.7–26.5% true contact coverage), **only 14 of 57 identified rings opened**, and ~33% of new confirmations arriving only as corpses. |
| **Uganda** | 0.895 | 0.695 | Near-exhaustive case-finding (0.57% positivity on 3 525 tests, 98.3% alert verification, 98.8% contact completion) makes case capture good; the one documented ascertainment failure was a **death** never laboratory-confirmed, the non-trauma-death swabbing net covered only ~47% of recorded non-trauma deaths, and with only 3 true deaths that single miss dominates the ratio. |
| **DRC vs Uganda** | ~2.3× worse | ~1.03× worse | DRC's case gap is driven by scale, insecurity, refusal of post-mortem swabbing, contact-elicitation failure, near-absent ring investigation and rationed testing; Uganda's by small numbers and one probable case. The two death estimates are nearly equal for opposite reasons — DRC misses many deaths out of a large base, Uganda misses one out of three. |

## 7. Main uncertainties

1. **The expected-true-CFR benchmark dominates the DRC case estimate.** It is *not* an external literature value — nothing of that kind exists in this repo (WHO states only that this is the largest BDBV outbreak on record and the second-largest Ebola outbreak in history, without CFRs for the two prior BDBV outbreaks). It is built from in-repo best-ascertainment observations (Uganda 10.0%/14.3%; INSP in-hospital 24.4%; Bambu 22.1%; Nyankunde 28.7%; frontline providers 30.5%; Bunia 31.4%; Rwampara 37.0%; North Kivu intra-CTE 34–36%; Haut-Uélé Pawa 82.4% / Isiro 51%). Every DRC anchor over-estimates the true CFR and Uganda's under-estimates it for DRC care conditions, so the adopted 0.20–0.34 band brackets them rather than resolving them. **Labelled uncertain.** If the band's centre were 0.24 the case reporting rate would fall to ~0.358; at 0.28 it would rise to ~0.418.
2. **The community share of confirmed deaths is volatile.** 69.0% (3–5 Aug) → 58.2% (12–15 Aug) → **58.4% (16–22 Aug)**, with daily values from 43.9% (20 Aug) to 69.0% (17 Aug) on denominators of 36–56 deaths. INSP repeats that recent fluctuations must be read with caution because of notification delays and progressive consolidation.
3. **Ituri swab coverage slipped and rests on an unknown reporting base.** 68.2% (2–7 Aug) → 65.9% (9–14 Aug) → **63.1% (17–21 Aug)**, with day-to-day values from 54.4% to 75.6% — and **the anchor day published no Ituri alert/swab totals at all**. No burial-pillar health-zone reporting-completeness figure newer than 10 of 29 (34%) on 7 August exists in the repo. If the reporting zones are the better-performing ones, true provincial swab coverage is below 63% and DRC death underreporting is worse than stated.
4. **WHO's "≈30% of community deaths occur in non-designated health facilities" is a single, stated-once figure** (week to 26 July) and it moves the Ituri death ascertainment by ~4 points (0.703 → 0.745). If it is wrong or no longer applies, DRC death underreporting is worse than stated. The North Kivu estimate leans even harder on the same mechanism (its 0.625 facility stratum rests on one measured day, 12 August).
5. **North Kivu's swab-coverage jump (85.2% → 97.3%) is the single biggest upward driver this round and may not be durable.** It rests on six days including one 100% day, in a province whose IPC reporting covered only 7 of 12 health zones at the anchor, whose contact follow-up is the weakest of the large provinces (82.2%), and where community resistance was reported at Katwa, Butembo, Kalunguta and Beni on the anchor day itself. It also arrives exactly as WHO records North Kivu's 21-day cases rising **+72.4%** and deaths **+82.1%**, so the province's weight in the national blend is growing fast.
6. **The contact-register deficit is still the largest unquantified case-side gap.** Africa CDC's refreshed note (≈8 contacts listed per case against a 40–60 target ⇒ 17.7–26.5% true coverage of 78 000–118 000 expected contacts) implies that the nominally near-threshold 83.4% follow-up is near-complete monitoring of a register four to six times too small, and that ring opening (14 of 57 at the anchor, 21 of 80 confirmed cases the day before) touches only a quarter of cases. Taken literally this would imply a far lower case reporting rate than 0.390; it is treated as a directional signal, not a multiplier, because contacts missed are not the same as cases missed.
7. **Backfill vs permanent undercount cannot be cleanly separated.** This week's increments track daily notifications to the unit (569 = 567 + 2 documented retrospective cases), so essentially nothing was reconciled retrospectively — which cuts both ways: less of the missing mass was newly captured (worse ascertainment), but also less risk that these estimates count as "never captured" what is merely queued. INSP's "figures liable to change" footnote applies, and **233 Ituri treatment-centre deaths remain unallocated by health zone**, up from 130 a week earlier.
8. **Geographic redistribution keeps degrading the national ascertainment mix.** Two more health zones became affected (Viadana in Bas Uélé, 18 Aug; Mutwanga in North Kivu, 21 Aug), taking the outbreak to 57 of 151 zones. WHO's 21-day comparison shows Ituri contracting (−4.8% cases, −12.6% deaths) while North Kivu (+72.4%/+82.1%) and Haut-Uélé (+156.4%/+100.0%) surge, with Wamba +281.8%, Fataki +246.7%, Beni +226.7% and Isiro +150.0%. The three weakest provinces (Haut-Uélé, Tshopo, Bas Uélé) now hold 190 cases and 86 deaths, up from 152/69 at the prior anchor.
9. **Uganda is not, strictly, a currently affected country.** Its outbreak was declared over on 28 July 2026 and `spread_summary` marks it `ended`; it is retained only for comparability with the previous four rounds and is flagged as such. Its estimate rests on n = 20 cases / 3 deaths — the death reporting rate is a 2-of-3 ratio, so one additional or subtracted event moves it by ~0.2 — and its dashboard is frozen with an internal 604-vs-804 alert discrepancy.
10. **Data-quality defects at the anchor** were used only as evidence of data quality, never in arithmetic: the processed CSV writes the deaths value into the *cases* column on 22 August (2 642) and into the *recovered* column on 18 August (2 476), transposes cases and deaths on 21 August (2 606 / 5 458), omits deaths on 16 August, and transposes deaths and recovered on 12–14 August; the 2026-08-06 row is a parsing failure and 2026-08-05 is blank; INSP's narrative and table disagree on alert investigation (narrative 1 260 of 1 530 = 82.3% vs table 1 062 of 1 290) and it attributes Ituri's 344 investigated alerts to North Kivu; the frontline-personnel table has not been updated since ~5 August and regressed 142 → 140 in breach of INSP's own non-regression rule; Ituri's contact table is missing eight health zones at the anchor.
11. **No BDBV vaccine is in use in this outbreak at the anchor.** The first 16 520 Ervebo doses (of 50 120) reached Kinshasa on 21 August 2026 and a compassionate campaign was in preparation in North Kivu, but no vaccination had begun by 22 August and the repo makes no claim about cross-protection against Bundibugyo virus, so no vaccine-driven mild-breakthrough correction was applied. This will need revisiting in future rounds if vaccination starts.

## 8. Change from the prior round (2026-08-18)

| country / metric | prior median | this round | net direction and why |
|---|---|---|---|
| DRC deaths | 0.710 | **0.715** | ↑ marginally. Improving: **North Kivu swab coverage 85.2% → 97.3%** (100% acceptance on 20 Aug); alert investigation 80.5–87.2% → **90.3%**; Haut-Uélé contact follow-up 61.8% → 77.9%; confirmed-death composition shifted toward CTE deaths (0.40 → 0.42). Deteriorating: **Ituri swab coverage 65.9% → 63.1%** with no totals published on the anchor day; machete attacks on burial/decontamination teams and assaults at Isiro and Pawa; unallocated Ituri CTE deaths 130 → 233; the epidemic redistributing toward the weakest provinces (NK +72.4% cases, HU +156.4%). The stratified model gives 0.734 (vs 0.727 last round); tempered to 0.715. Interval widened at both ends (90% 0.515–0.855 → **0.520–0.860**; 50% 0.645–0.775 → **0.635–0.774**, now on an explicit 0.410 Gaussian-shape rule applied to all four pairs). |
| DRC cases | 0.385 | **0.390** | ↑ marginally. r_D up 0.710 → 0.715; benchmark band **unchanged** at 0.20–0.34/0.26 (NK intra-CTE 42% → 34–36% down, Bunia 30.4% → 31.4% up, Bambu 22.1% a new low anchor); CFR_obs up 47.02% → **47.91%** (but the *rate* of rise halved). C3 improved sharply (**Ituri positivity 27.6% → 18.45%** at constant volume) and Africa CDC's contact-coverage estimate rose (12–18% → 17.7–26.5%); offset by C4 worsening (29.8% → **32.6%**), ring opening at 24.6% of identified rings, C5 flat-to-worse and C6 offering no help. C1 gives 0.388; median set at 0.390. |
| Uganda cases | 0.890 | **0.895** | ↑ marginally, interval slightly tightened: seven more days with the count closed, dashboard frozen at 28 days, no re-introduction, and the **testing denominator rose 2 482 → 3 525 (positivity 0.81% → 0.57%)** without surfacing a case. |
| Uganda deaths | 0.695 | **0.695** | unchanged. No new Uganda death evidence this round; the 2-of-3 structure and the ~47% non-trauma-death sampling coverage are unaltered. 50% band re-cut from [0.630, 0.785] to **[0.623, 0.781]** only because the 0.410 shape rule is now applied uniformly. |
| DRC anchor | 15 Aug (4 945 / 2 325) | **22 Aug (5 514 / 2 642)** | +569 cases and +317 deaths in seven reporting days; CFR 47.02% → **47.91%**; affected health zones 55 of 151 → **57 of 151**; two new health zones (Viadana, Bas Uélé; Mutwanga, North Kivu); Ituri's share of cumulative cases 84.8% → 83.6%. |

## 9. Self-check performed

- All 12 rows: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. ✔ (no row uses `reporting_rate` = 1.0; the largest is 0.980)
- Cross-quantity coherence per (country, metric), median and both bounds:
  - **DRC cases:** 1 − 0.390 = 0.610 ✔; 1/0.390 = 2.5641 → 2.56 ✔; 1/0.470 = 2.1277 → 2.13 ✔ (= factor lo50, the upper tail of the rate being the lower tail of the factor); 1/0.331 = 3.0211 → 3.02 ✔; 1/0.585 = 1.7094 → 1.71 ✔; 1/0.246 = 4.0650 → 4.07 ✔; 1−0.470 = 0.530 ✔; 1−0.331 = 0.669 ✔; 1−0.585 = 0.415 ✔; 1−0.246 = 0.754 ✔.
  - **DRC deaths:** 1 − 0.715 = 0.285 ✔; 1/0.715 = 1.3986 → 1.40 ✔; 1/0.774 = 1.2920 → 1.29 ✔; 1/0.635 = 1.5748 → 1.57 ✔; 1/0.860 = 1.1628 → 1.16 ✔; 1/0.520 = 1.9231 → 1.92 ✔; 1−0.774 = 0.226 ✔; 1−0.635 = 0.365 ✔; 1−0.860 = 0.140 ✔; 1−0.520 = 0.480 ✔.
  - **Uganda cases:** 1 − 0.895 = 0.105 ✔; 1/0.895 = 1.1173 → 1.12 ✔; 1/0.930 = 1.0753 → 1.08 ✔; 1/0.834 = 1.1990 → 1.20 ✔; 1/0.980 = 1.0204 → 1.02 ✔; 1/0.745 = 1.3423 → 1.34 ✔; 1−0.930 = 0.070 ✔; 1−0.834 = 0.166 ✔; 1−0.980 = 0.020 ✔; 1−0.745 = 0.255 ✔.
  - **Uganda deaths:** 1 − 0.695 = 0.305 ✔; 1/0.695 = 1.4388 → 1.44 ✔; 1/0.781 = 1.2804 → 1.28 ✔; 1/0.623 = 1.6051 → 1.61 ✔; 1/0.905 = 1.1050 → 1.10 ✔; 1/0.520 = 1.9231 → 1.92 ✔; 1−0.781 = 0.219 ✔; 1−0.623 = 0.377 ✔; 1−0.905 = 0.095 ✔; 1−0.520 = 0.480 ✔.
- Tail direction carried through consistently: the upper tail of `reporting_rate` is the lower tail of `underreporting_rate` and `underreporting_factor`. ✔
- `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on every row. ✔
- Per-country and per-metric differences justified from the data (section 6). ✔
- 6 rows per country, 12 total; header exactly `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; no `horizon` / `days_from_anchor` columns; rates to 3 dp, factors to 2 dp; schema identical to `forecasts/underreporting/2026-08-18.csv`, `2026-08-11.csv`, `2026-08-04.csv` and `2026-07-28.csv`. ✔
- Anchor arithmetic independently validated: provincial cases and deaths sum exactly to the national totals (5 514 and 2 642); reconstructed cumulative increments equal the sum of reported daily notifications plus the two documented retrospective additions. ✔
- Every figure traceable to a file listed in section 1; no external, remembered or outside numbers used; the one applied benchmark (expected true CFR 0.20–0.34) is labelled as repo-derived and uncertain. ✔
