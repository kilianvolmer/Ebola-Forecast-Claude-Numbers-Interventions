# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DRC + Uganda)

`forecast_date` = **2026-08-18** (run context; no clock available).

Estimand: **present-state permanent undercount** — how far *reported confirmed* counts fall short of the *true* totals as of the anchor. This is **not** a +1..+4-week forecast of counts, regime or spillover, and it is **not** late-reporting backfill: the target is cases/deaths that will **never** enter the confirmed count (bodies buried unswabbed, mild cases never tested, deaths never alerted), not counts still sitting in the DHIS2 harmonisation pipeline.

Companion prior: `reasoning/2026-08-11_underreporting.md` + `forecasts/underreporting/2026-08-11.csv` (anchors 7 Aug / 28 Jul). Read and used as a prior, **not copied**; section 8 documents every move.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC confirmed case/death/recovered daily series; last row **2026-08-15 → 4 945 / 2 325 / 1 040** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INRB-UMIE/BDBV2026-Data GitHub series (latest usable GitHub date **2026-08-11**, 4 566 / 2 128 / 918); `insp_fallback` for **2026-08-15 → INSP SitRep n°093** (`insp.cd/sitrep-n093-mvebdb-15-08-2026`); `insp_gap_fallbacks` for n°090 (12 Aug), n°091 (13 Aug), n°092 (14 Aug), n°093 (15 Aug) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot rows for 2026-07-21 **and 2026-07-28**, identical: 20 cases, 2 deaths, 18 recoveries, 15 imported / 5 local, 604 alerts / 594 verified, 831 contacts listed / 821 completed, 0 active contacts, 0 admissions, 2 482 tested, 5 465 travellers screened |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda confirmed case series flat at 20 from 2026-06-21 to 2026-07-28 (0 new on every day) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of **2026-07-28**, now "**Updated 21 days ago**" (was 10 days last round → dashboard frozen, outbreak closed) |
| `data/processed/outdated_INSP_reports.csv` | Report supersession churn |
| `data/context-summaries/context_summary.json` | Community-death share & CFR (line 18822); Ituri/NK burial pillar and swabs (12019); alert detection/validation/investigation (6031); contact tracing (4441); frontline-provider cohort (482); IPC rings and decontamination (912); bed occupancy and saturation (10508); harmonisation/backfill & internal inconsistencies (3847); points of entry, refusals of screening (4865, 8413); cases outside known chains (18851); Haut-Uélé weakness (19275); Tshopo/Bas-Uélé non-reporting (19949); strikes and non-payment (12426); resistance/refusals (14907); referral/ambulances (9516); escapes (7930, 17375); Uganda readiness (5046) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 678, `status: active`, last confirmed case **2026-08-15**); provincial records — Ituri (1356), North Kivu (4220), Haut-Uélé (11396), Tshopo (11746), South Kivu (6471), **Bas Uélé (13190, new province, 12 Aug)**; health-zone records (Bunia 2810, Rwampara 2312, Mongbwalu 1834, Katwa 4991, Butembo 4578, Beni 7704, Isiro 12704); **Uganda country record (3057), `status: ended`**; France (10815, `silent`) and Germany (12846, medevac-only) |
| `data/npi-summaries/npi_summary.json` | Ituri/NK/Haut-Uélé safe-and-dignified-burial pillar day by day to **15 August** (line 1728, 9640, 12827); alert funnel (523); contact follow-up incl. Africa CDC's contact-elicitation note (1175); laboratory throughput and positivity (2251); bed capacity (3102); referral/occupancy (3855); points of entry (4901); IPC rings (5790, 9327); Uganda non-trauma-death surveillance (8522) |
| `data/pharma-summaries/pharma_summary.json` | Admissions, intra-CTE deaths, recoveries, escapes to 15 Aug (line 1490); North Kivu intra-CTE mortality; Haut-Uélé in-hospital lethality (852, 3958); new Mongbwalu CTE (2087); saturation records (2762, 3192, 3449, 3754) |
| `data/context-summaries/screened_reports.json` | Newest screened source = **`2026-08-15_INSP_report.pdf`** (screened 2026-08-17). No WHO weekly newer than report 12 (data as of 2 Aug); newest Africa CDC brief covers 9 Aug |

### Reconciliation of sources on matching dates (WHO / INSP authoritative over Africa CDC)

Provincial totals in `spread_summary` reconcile to the national CSV at the anchor:

- cases: Ituri 4 194 + North Kivu 596 + Haut-Uélé 138 + South Kivu 3 + Bas Uélé 1 = 4 932; national 4 945 ⇒ **Tshopo = 13** by subtraction.
- deaths: Ituri 1 838 + North Kivu 417 + Haut-Uélé 62 + South Kivu 1 = 2 318; national 2 325 ⇒ **Tshopo + Bas Uélé = 7** by subtraction (taken as Tshopo 6, Bas Uélé 1; Tshopo stood at 9 cases / 5 deaths around 10–11 Aug and added cases on 12, 13, 14 and 15 August, Bas Uélé's single Buta case of 12 August being a death).

Provincial crude CFRs at the anchor: Ituri 1 838/4 194 = **43.83%** (INSP states 43.8%), North Kivu 417/596 = **69.97%** (INSP states 70.0%, "the highest provincial case fatality among the mainland provinces with substantial numbers"), Haut-Uélé 62/138 = **44.93%**, South Kivu 1/3 = 33.3%.

### Date-label / column-order corrections at the anchor (important this round)

1. **Anchor date.** The CSV's last row is labelled 2026-08-15 with 4 945 / 2 325 / 1 040 and the metadata's `insp_fallback` carries `"date": "2026-08-15"` with the n°093 URL. `spread_summary` line 678 confirms: "INSP's situation report N°093 for the **reporting day of 15 August 2026** … The country reaches 4 945 cumulative confirmed cases and 2 325 confirmed deaths (case fatality 47.0%)". So **`anchor_date` = 2026-08-15**, and unlike last round no publication-vs-reporting-day shift needs to be applied.
2. **Column swap in the 12–14 August rows.** The CSV (and the metadata's own `insp_gap_fallbacks`) put 634 / 749 / 777 in `national_cumulative_confirmed_deaths` and 2 184 / 2 214 / 2 272 in `national_cumulative_recovered_cases` for 12, 13 and 14 August. The authoritative INSP narrative in `spread_summary` gives n°090 = **2 184 confirmed deaths** (12 Aug), n°091 = **2 214** (13 Aug), n°092 = **2 272** (14 Aug), each consistent with 2 128 on 11 August and 2 325 on 15 August and with the daily death counts (+56, +30, +58, +53). The two columns are therefore transposed in those three rows; the 634/749/777 values are also impossible as recoveries (918 on 11 Aug, 1 040 on 15 Aug). **The INSP-quoted values were used; the spurious 634/749/777 were excluded from all arithmetic.** The 15 August row is in the correct column order.
3. Rows **2026-08-05** (cases/deaths blank) and **2026-08-06** (parsing failure: 5 cases / 53 deaths) remain unusable and were not used, as last round.

## 2. Frame

**Countries included**

- **DRC** — active transmission. Country record `status: active`, last confirmed case **2026-08-15**; Ituri, North Kivu and Haut-Uélé all `active` with last case 15 Aug, Tshopo `active` (last case 14 Aug), Bas Uélé `active` (first and last case 12 Aug), South Kivu residual (`ended`, 65 days without a case at 14 Aug). Geographic extent at the anchor: **55 of 151 health zones (36.4%) in six provinces**, 246 of 3 104 health areas — a **sixth province, Bas Uélé**, became affected on 12 August (Buta) and Tshopo health zone on 13 August.
- **Uganda** — included **only for continuity with the previous three rounds**, with an explicit health warning. Uganda's MoH **declared the outbreak over on 28 July 2026**; `spread_summary`'s Uganda record is `status: "ended"` (last confirmed case 21 June 2026), and states that "any later confirmed case in the country would constitute a re-introduction" and that its figures "are retained only as historical continental totals and are not included in DRC operational indicators". Under the task's own inclusion rule ("countries with active/ongoing reported transmission") Uganda would be **excluded**; its rows here are a **retrospective ascertainment estimate on a final, closed cumulative count** (20 confirmed cases / 2 confirmed deaths), not a nowcast of live transmission.

**Countries excluded** (single imported / medevac-only, no local transmission — noted as instructed):

- **France** — one imported confirmed case (ALIMA intensive-care physician, confirmed 24 Jun); record `status: silent`, no secondary transmission.
- **Germany** — one humanitarian worker medically evacuated from Bunia to a Frankfurt high-level isolation unit; `spread_pathway` explicitly "international exportation through medical evacuation", no local transmission.
- **Kenya, South Sudan and other neighbours** — preparedness/readiness only, no confirmed case, no country record in `spread_summary`.

**Anchors** (as-of date of the latest reliable reported counts)

- **DRC: 2026-08-15** — **4 945** cumulative confirmed cases, **2 325** confirmed deaths, 1 040 recovered (INSP SitRep n°093). Crude national CFR = 2 325/4 945 = **47.02%** (INSP publishes 47.0%).
- **Uganda: 2026-07-28** — 20 confirmed cases, 2 confirmed deaths (MoH dashboard as-of 28 July, unchanged since 21 June and now 21 days stale). Same day as the end-of-outbreak declaration, so this is the final count. Unchanged anchor from the two previous rounds, which keeps the Uganda series directly comparable.

No `+1..+4` horizons and no `horizon` / `days_from_anchor` columns: the estimate is for the present state at the anchor.

---

## 3. DRC — deaths

Mechanism: a death enters the confirmed count only if (a) it occurs in a designated treatment/transit centre in an already-confirmed patient, or (b) it is alerted, reached by a burial team, **post-mortem swabbed**, and the swab is positive and reported.

### Signal D1 — where confirmed deaths occur (the pool at risk of being missed)

National daily split of confirmed deaths into community deaths (positive post-mortem swab) vs deaths inside treatment centres, from INSP via `context_summary` line 18822 and `spread_summary` line 678:

| Reporting day | community | total confirmed deaths | share |
|---|---|---|---|
| 9 Aug | 34 | 51 | 66.7% |
| 12 Aug | 28 | 53 | 52.8% |
| 13 Aug | 14 | 30 | 46.7% |
| 14 Aug | 38 | 58 | 65.5% |
| 15 Aug | 33 | 53 | 62.3% |
| **12–15 Aug** | **113** | **194** | **58.25%** |

Arithmetic: (28+14+38+33) = 113; (53+30+58+53) = 194; 113/194 = 0.58247.

This is a **material improvement** on the prior round's window (3–5 Aug: 100/145 = 69.0%; Ituri 87/120 = 72.5%). Ituri-specific, from the provincial cumulative deaths (1 726 on 12 Aug, 1 745 on 13 Aug, 1 791 on 14 Aug, 1 838 on 15 Aug) against the Ituri community deaths of the day (5 on 13 Aug, 31 on 14 Aug, 30 on 15 Aug — the "deceased" fraction of Ituri's laboratory confirmations): 13–15 Aug = (5+31+30)/(19+46+47) = **66/112 = 58.9%**. On 15 August INSP states the split explicitly: 33 of 53 (62.3%) community — **30 in Ituri and 3 in North Kivu** — against 20 inside treatment centres.

**WHO's facility split is retained** (labelled: single stated figure, week to 26 July, `context_summary` 18822): "operationally, community deaths include all deaths occurring outside designated treatment facilities even though **approximately 30% of them occur in non-designated health facilities rather than in the community**". A body in a health facility or morgue is far more likely to be alerted and swabbed than a body in a household. WHO's own weekly figure for 20–26 July was 186 of 296 (62.8%) community vs 110 (37.2%) in designated centres — consistent with, and now slightly above, the anchor-window 58.2%.

Adopted Ituri confirmed-death composition (recent, rounding 58.2–58.9% to 0.60): designated treatment centre **0.40**, non-designated health facility 0.60 × 0.30 = **0.18**, household/community 0.60 × 0.70 = **0.42**.

### Signal D2 — post-mortem swab coverage of death alerts (Ituri burial pillar, `npi_summary` 1728 / `context_summary` 12019)

| Date | death alerts (incl. carry-over) | burials done | swabs | swabs/alerts |
|---|---|---|---|---|
| 9 Aug | 85 | (10 postponed) | 77 | 90.6% |
| 10 Aug | 92 | 70 (76%) | 52 | 56.5% |
| 11 Aug | 64 | 59 (92%) | 42 | 65.6% |
| 12 Aug | 88 | 70 (79.5%) | 50 | 56.8% |
| 13 Aug | 77 | 50 (65%) | 40 | 51.9% |
| 14 Aug | 95 (72 + 23 carried) | 76 (80%) | 69 (64 households, 5 facilities) | 72.6% |

Windows: **9–14 Aug = (77+52+42+50+40+69)/(85+92+64+88+77+95) = 330/501 = 65.9%**; most recent four days **11–14 Aug = 201/324 = 62.0%**. Adopted overall coverage **0.64** (mid-point), down from the prior round's 68.2% (2–7 Aug).

Directly measured stratum gradient, 12 August (the only day INSP splits burial completion by setting): households **43 of 59 = 72.9%**, non-designated health facilities **7 of 8 = 87.5%**, Ebola treatment centres **20 of 21 = 95.2%**. This confirms the ordering assumed by the model (household worst, ETC best).

Scaling the prior round's stratum swab probabilities to the new 0.64 overall and keeping the measured gradient: adopted `P(swab | household death alert)` = **0.68** (prior 0.72 at 68.2% coverage: 0.72 × 64/68.2 = 0.676) and `P(swab | facility death alert)` = **0.85** (prior 0.90, capped down with coverage).

North Kivu remains the strong performer but has slipped: **all 49 bodies swabbed and secured on 12 Aug**, 52 of 62 alerts on 14 Aug (83.9%), 37 of 51 on 15 Aug (72.5%) with **two burial failures caused by community resistance at Beni and Kalunguta**; 12–15 Aug = (49+52+37)/(49+62+51) = 138/162 = **85.2%**. Haut-Uélé's pillar is now reporting: 15 Aug, 8 death alerts (5 of the day + 3 carried) in Wamba/Pawa/Isiro for 6 burials (76%).

**Coverage caveat that keeps the interval wide:** no burial-pillar health-zone reporting-completeness figure newer than **10 of Ituri's 29 health zones (34%) on 7 August** appears in the repo; the IPC pillar's completeness on 14–15 August was **9 of Ituri's 14 case-notifying health zones**, and North Kivu's IPC reporting covered only **6 of its 12 health zones** on 12 and 13 August. The swab ratios are internally consistent but may come from the better-performing minority of zones.

### Signal D3 — deaths that never generate an alert

- Burial-pillar **alert reporting rate of 40% (11 of 25)** in Ituri, 15 July — still the only such measurement in the repo.
- Mongbwalu retrospective (18 May): 57 hospital deaths on record for 1 Apr – 14 May plus **45 community deaths surfaced by nurses that had never been notified** → ~44% invisible at outbreak start.
- **Alert handling improved materially.** National funnel: 12 Aug 1 531 alerts → 1 388 verified (90.7%) → 328 validated suspected (23.6%) → **286 investigated (87.2%)** → 187 transferred; 13 Aug 1 679 → 1 630 (97.1%) → 330 validated; 14 Aug 1 699 → 1 549 (91.2%) → 403 validated → **334 investigated (82.9%)** → 246 transferred; 15 Aug 1 730 → 1 575 (91.0%) → 380 validated (24.1%) → **306 investigated (80.5%)** → 263 transferred (85.9%). Against the prior anchor (7 Aug: 1 318 alerts → 443 validated → **305 investigated, 68.8%**) this is a 12–18 point gain in the investigation of validated suspected cases.
- Refusals and insecurity remain INSP's ranked community/security challenges through 15 August: a family linked to a Mungbwalu community death **refused psychosocial support and left for an unknown destination** and young people at Pilipili put up barriers to burial and decontamination (12 Aug); refusals at Kilo (14–15 Aug); **repeated resistance to safe and dignified burials at Mungamba** and a burial that **could not be carried out at the Epulu/Zunguluka point of control (Mambasa) for security reasons** (15 Aug); of four bodies intercepted at Ituri's points of control on 15 August only **three (75%) were swabbed**; two bodies intercepted at Ariwara earlier could not be sampled because no burial team was available.
- Counterweight: the system still sweeps broadly — 328–403 suspected cases validated per day against 14–38 confirmed community deaths per day.

Adopted `P(alert raised & reached | true household Ebola death)` = **0.87** in Ituri (90% range 0.72–0.95), up marginally from 0.85: the alert-investigation gain is real, the refusal/insecurity drag unchanged.

### Combining (DRC deaths) — arithmetic

Strata: ETC (`e`), non-designated facility (`f`), household (`c`), true shares summing to 1, stratum ascertainments `a_e`, `a_f`, `a_c`. The observed confirmed share of stratum *i* is `a_i x_i / S` with `S = Σ a_j x_j` the overall ascertainment, so `x_i = (observed_i / a_i)·S` and `Σ x_i = 1` gives **`S = 1 / Σ (observed_i / a_i)`**.

Ituri, with `a_e = 0.98` (small loss to pre-diagnosis abscondment — **8 escapes among Ituri's 116 exits on 15 August**), `a_f = 0.95 × 0.85 = 0.8075`, `a_c = 0.87 × 0.68 = 0.5916`:

- `0.40/0.98 = 0.408163`
- `0.18/0.8075 = 0.222910`
- `0.42/0.5916 = 0.709939`
- sum = 1.341012 → **S = 1/1.341012 = 0.7457**

Sensitivity to the contested WHO facility split (all 0.60 treated as household): `0.40/0.98 + 0.60/0.5916 = 0.408163 + 1.014199 = 1.422362` → **S = 0.7032**. Midpoint (0.7457, 0.7032) = 0.7245 → adopted **a_Ituri = 0.72**.

North Kivu, same formula with province-specific inputs (recent community share 0.65 — 50% on 15 Aug against a cumulative 209 of 285 = 73.3% measured on 2 Aug; its burial pillar puts ~70% of notified deaths in health facilities/morgues → f = 0.455, household = 0.195, ETC = 0.35; `a_e = 0.98`, `a_f = 0.92` from 85.2% overall swab coverage and near-complete morgue swabbing, `a_c = 0.68`): `0.35/0.98 + 0.455/0.92 + 0.195/0.68 = 0.357143 + 0.494565 + 0.286765 = 1.138473` → S = 0.8784, discounted to **0.84** for reporting completeness of 25 of 34 health zones (73.5%), IPC reporting from only 6 of 12 zones, the **weakest contact follow-up of the large provinces (79.0%, 6 056/7 662 at the anchor; 60% on 11 Aug)** and the two new resistance-driven burial failures.

Haut-Uélé: **0.47** (prior 0.45). Improving — burial pillar now reporting (8 alerts, 6 burials on 15 Aug), laboratory returning results daily (6 confirmations 12 Aug, 4 on 13 Aug, 12 on 14 Aug, 3 of 9 samples on 15 Aug), cumulative harmonised with the provincial management team on 12 August. Still very weak — contact follow-up **61.8% (714/1 156) at the anchor with four health zones not reporting**, **no standardised CTE in any of its six affected health zones** (restated 15 Aug), in-hospital lethality of **82% at Pawa and 51% at Isiro**, hygiene kits unavailable in all health zones, and a **strike over non-payment that deprived six of its points of control of reporting on 15 August**; cases nearly doubled again (91 at the prior anchor → **138**), deaths 44 → 62.

Tshopo: **0.50** (prior 0.55) — 13 cases / 6 deaths, but **"Tshopo remains non-reporting"** for alert data on 13, 14 and 15 August, point-of-control network at 7 of 20 sites (35%), Kisangani CTE reduced to 12 beds, and its Mangobo zone rose from 1 to 2 cumulative cases with no date given. Bas Uélé: **0.35** — brand-new province (Buta, 12 Aug, 1 case which was a death), alert data explicitly "not available" on 13–14 August. South Kivu: **0.80** — 65 days without a case, 36 alerts on 14 Aug of which the single validation was investigated and transferred, 1 sample analysed.

| Province | reported deaths R | ascertainment a | implied true T = R/a |
|---|---|---|---|
| Ituri | 1 838 | 0.72 | 2 553 |
| North Kivu | 417 | 0.84 | 496 |
| Haut-Uélé | 62 | 0.47 | 132 |
| Tshopo | 6 | 0.50 | 12 |
| Bas Uélé | 1 | 0.35 | 3 |
| South Kivu | 1 | 0.80 | 1 |
| **Total** | **2 325** | — | **3 197** |

National death reporting rate = 2 325/3 197.2 = **0.7272** → factor 1.38. Tempered to a median of **0.710** because (i) `a_Ituri` rests on assumed stratum ascertainments, and (ii) the swab ratios come from a burial pillar whose last stated Ituri reporting completeness was 34% of health zones. The prior round's third tempering reason (collapsing alert investigation) has been removed, because alert investigation improved from 68.8% to 80.5–87.2%.

**Adopted DRC deaths: `reporting_rate` median 0.710** (factor 1.41), 50% [0.645, 0.775], 90% [0.515, 0.855].

Interval construction (same formula, stressed inputs):

- **hi90 0.855** — best case: community share at its observed low (0.55, as on 12–13 Aug) so ETC 0.45, f = 0.165, c = 0.385, with `a_c = 0.95 × 0.78 = 0.741`, `a_f = 0.93`, `a_e = 0.98`: `0.459184 + 0.177419 + 0.519568 = 1.156171` → a_Ituri = 0.8649; with NK 0.92, HU 0.62, Tshopo 0.68, Bas Uélé 0.50, SK 0.90: T = 2 125 + 453 + 100 + 9 + 2 + 1 = 2 690, r = 2 325/2 690 = **0.864** → hi90 set at 0.855.
- **lo90 0.515** — worst case: community share at its observed high (0.655, as on 14 Aug), no facility split, `a_c = 0.72 × 0.50 = 0.36`, `a_e = 0.95`: `0.345/0.95 = 0.363158`, `0.655/0.36 = 1.819444`, sum 2.182602 → a_Ituri = 0.4582; with NK 0.74, HU 0.32, Tshopo 0.38, Bas Uélé 0.22, SK 0.70: T = 4 013 + 564 + 194 + 16 + 5 + 1 = 4 792, r = **0.485**. Set at **0.515** (above the raw corner) because that corner compounds the worst community share, the worst swab coverage and the worst provincial values simultaneously, while the measured 12–18-point gain in alert investigation argues against full compounding.

Implied true deaths: median **3 275** (50% 3 000–3 605; 90% 2 719–4 515).

## 4. DRC — cases

### Signal C1 — apparent CFR vs a repo-derived expected CFR

Observed crude CFR among confirmed cases: 44.1% (26 Jul) → 44.9% (2 Aug) → 45.5% (7 Aug) → 45.9% (9 Aug) → 46.3% (10 Aug) → 46.6% (11 Aug) → 46.8% (12–13 Aug) → 46.9% (14 Aug) → **47.02% at the anchor** (2 325/4 945; INSP publishes 47.0%). Still rising, ~1.5 points in eight reporting days. WHO attributes the rise explicitly to "persistent delays in case detection, referral and access to treatment together with the continued predominance of community deaths", not to increased severity; INSP calls the high lethality compatible with "**under-notification of less severe forms**". Direction: an elevated apparent CFR ⇒ the mild/moderate tail of cases is missing.

**Benchmark (labelled: in-repo derived, uncertain; not an external literature value).** No external or historical BDBV CFR band appears anywhere in this repo — WHO states only that this outbreak "has now exceeded the two previously documented Bundibugyo virus disease outbreaks" and is "the largest Bundibugyo virus disease outbreak ever recorded and the second largest Ebola disease outbreak in history", with no CFR for the earlier ones — so none is used. The expected-true-CFR band is built from the best-ascertained in-repo observations, each of which is itself an *upper* bound on the true CFR (each population also misses mild cases), except Uganda which is a *lower* anchor:

| In-repo anchor | value | movement since last round | why it bounds the true CFR |
|---|---|---|---|
| **Uganda, final** | 2/20 = **10.0%** confirmed-only; 3/21 = **14.3%** with WHO's probable | unchanged | Near-exhaustive case-finding: 2 482 tested for 20 cases (0.81% positivity), 594/604 alerts verified, 831 contacts with 821 completing 21 days. **Floor** (Kampala care access exceeds Ituri's) |
| INSP 2–4 Jul, 392 recorded deaths | in-hospital case fatality **24.4%** vs community 31.9% | unchanged | in-hospital = cases that reached care |
| **Bunia health zone** at the anchor | 352/1 157 = **30.4%** | **up from 25.1%** (post-22-Jul harmonisation) and 29.5% at 2 Aug | best-surveilled large DRC focus, now the most affected health zone of the outbreak |
| **Ituri frontline health providers** | 140 confirmed, 43 died = **30.7%** (43/114 = 37.7% of resolved) | unchanged (table not refreshed since ~2–4 Aug; a parallel IPC cumulative of 141–142 infected with 41 deaths appears on 1 Aug) | best-ascertained occupational cohort in DRC — screened, tested early, priority care |
| **North Kivu intra-CTE mortality** | **42%** (11 Aug; 219 cumulative CTE/CT admissions) | **up from 39%** | deaths among confirmed cases actually admitted, against a provincial CFR of 70.0%; heavily selected, since only ~219 of North Kivu's 596 confirmed cases (36.7%) were ever admitted |
| Haut-Uélé in-hospital lethality | Pawa **82%**, Isiro **51%** | new/restated 14–15 Aug | extreme: in a province with no standardised CTE, essentially only the dying are detected |

Adopted expected-true-CFR band **0.20–0.34, central 0.26** — raised by one point from the prior round's 0.19–0.33 / 0.25, because two of the five standing anchors moved up (Bunia 25.1% → 30.4%, North Kivu intra-CTE 39% → 42%), the frontline-provider anchor is unchanged at 30.7%, and the Uganda floor is unchanged. The centre stays well below the Bunia and frontline-provider anchors, both of which are themselves upper bounds.

Arithmetic, from `C_rep/C_true = (D_rep/D_true) × (CFR_true/CFR_obs)` with `CFR_obs = 0.470172`:

- central: `r_C = 0.710 × 0.26/0.470172 = 0.710 × 0.552978 = **0.3926**` (factor 2.55)
- `CFR_true 0.30, r_D 0.775` → `0.775 × 0.638065 = 0.4945`
- `CFR_true 0.23, r_D 0.645` → `0.645 × 0.489183 = 0.3155`
- `CFR_true 0.34, r_D 0.855` → `0.855 × 0.723139 = 0.6183`
- `CFR_true 0.20, r_D 0.515` → `0.515 × 0.425376 = 0.2191`

Upper bound on the bias, for context: among **resolved** confirmed cases only (2 325 deaths, 1 040 recovered) the apparent CFR = 2 325/3 365 = **69.1%**; this is inflated by right-censoring (recovery needs two negative controls), so the cumulative 47.02% is used as the central observed CFR and 69.1% only as evidence that the recovering tail is badly under-captured.

### Signal C2 — cases arising outside known transmission chains (net: more missed cases; **the key new quantification this round**)

- WHO (5 Jul): only **32.4%** of confirmed cases were detected through contact follow-up; INSP/Africa CDC cumulatively only **15–20%** of cases are linked to a registered contact, and Africa CDC ranks transmission outside known chains **first** among strategic risks. No later national figure exists in the repo, so this is carried forward qualitatively.
- Contact follow-up at the anchor: **85.3% nationally (20 791 of 24 383), leaving 3 592 contacts unseen** — Ituri 89.8% (13 582/15 126), Tshopo 100% (439/439), North Kivu 79.0% (6 056/7 662), Haut-Uélé 61.8% (714/1 156) with four health zones not reporting. This is the first day the national rate has cleared INSP's (already lowered) 85% threshold; the series is volatile (84.2% on 12 Aug, 82.6% on 13 Aug, 83.2% on 14 Aug) and the denominator jumps 16 802 → 24 383 between 14 and 15 August, which is itself a reporting-completeness artefact.
- **New (Africa CDC, 10 Aug, `npi_summary` 1175):** the follow-up rate "reflects only the contacts currently listed", and with about **eight contacts listed per confirmed case against a target of 40–60, true contact-tracing coverage was in the range of 12–18% of the 78 000 to 118 000 contacts expected**. The headline 85.3% is therefore near-complete follow-up of a register roughly five times too small.
- **New (IPC ring pillar, `context_summary` 912):** only **21 of the 171 expected rings were opened on 15 August** (12.3%), 23 of 115 on 14 August (20%), 19 of 163 on 13 August (11.7%); on 12 August only 63 households were decontaminated against 115 cases confirmed that day. So the great majority of confirmed cases never have their ring investigated at all.
- Net direction: strongly toward more missed cases. The nominal follow-up improvement is largely illusory; this is the reason the case median is set below the C1 central value.

### Signal C3 — testing rationing / positivity (net: more missed cases; volumes up, positivity up)

- Ituri new-sample positivity: **32.1% (12 Aug, 80/249)** → 20.1% (13 Aug, 57/284) → 27.7% (14 Aug, 93/336) → **30.9% (15 Aug, 89/288)**. Window 12–15 Aug = 319/1 157 = **27.6%**; volumes have risen from the prior round's ~200–300/day to ~250–336/day.
- National at the anchor: Ituri 288 new samples + 79 re-samples, North Kivu 133, Haut-Uélé 9, Tshopo 6 ≈ **515 samples for 101 new confirmations**; earlier, 376 samples/78 positives on 10 Aug (20.7%) and 516 samples/118 confirmations on 11 Aug (22.9%).
- Confirmatory testing still reaches only validated suspected cases. Funnel at the anchor: **1 730 alerts → 1 575 verified (91.0%) → 380 validated suspected (24.1%) → 306 investigated (80.5%) → 263 transferred (85.9%) → 101 new confirmations.**
- "Installation of proximity laboratories" (Rwampara, Fataki, Bambu-mine, Boga, Mambasa) remains a ranked INSP challenge with the stated impact of long confirmation delays and undetected transmission; Haut-Uélé has a machine at Isiro and seven RadiOne devices but analyses are not yet decentralised; Tshopo is non-reporting.
- Uganda's contrast: 0.81% positivity — roughly **34× more testing per case** than Ituri's 27.6%.

Net: still a narrow funnel; modest improvement in throughput, offset by higher positivity.

### Signal C4 — cases entering the count only at death (net: more missed cases; **clearly improved**)

Ituri laboratory confirmations that were already deceased: **9 of 67 (12 Aug), 5 of 41 (13 Aug), 31 of 85 (14 Aug), 30 of 89 (15 Aug) = 75/282 = 26.6%**. Nationally, community deaths confirmed by post-mortem swab against new confirmations: (28+14+38+33)/(100+62+116+101) = **113/379 = 29.8%**, against **39.8%** for 3–5 Aug and ≈23.9% for 26 Jul–1 Aug. The sharp deterioration flagged last round has largely reversed. (Caveat: Ituri returned 8–16 positive **re-samplings** per day in this window, so the denominator of "new confirmations" is not perfectly clean.)

### Signal C5 — care-seeking and access barriers (net: more missed cases; flat)

Deteriorations: **strikes** — decontamination workers on strike from 12 to 15 August, cited by INSP as a reason rings could not be opened; **non-payment of point-of-entry/control providers in Ituri, North Kivu and Haut-Uélé caused a strike that deprived six Haut-Uélé points of control of reporting** (15 Aug); CTE Kasenyi reported no case-management data owing to a strike (12 Aug). **Refusals and disbelief** — "chlorinated water brings Ebola" listed among Ituri's persistent community challenges (14 Aug); 14 unresolved community incidents in Musienene (15 Aug); **2 187 refusals of screening (2.78%) in North Kivu** on 15 Aug (2 035, 2.46% on 14 Aug), attributed to denial of the disease and fear of being interned in a treatment centre. **Abscondment** — 8 escapes among Ituri's 116 exits on 15 August; one escape at Masereka taking North Kivu's cumulative escapes to 22. **Saturation despite spare beds** — Bambu (confirmed and suspected), Fataki and Nizi (confirmed) and Aru, Kilo, Logo and Kigonze (suspected) all saturated on 15 August although Ituri's overall occupancy is 548 of 991 beds (55.3%); no standardised CTE in any of Haut-Uélé's six affected health zones; Kisangani's CTE down to 12 beds. **Insecurity** — a burial blocked at Epulu/Zunguluka for security reasons; insecurity in villages where rings are opened (Komanda).

Improvements: the **new Mongbwalu CTE was inaugurated on 14 August**, taking Ituri's installed capacity from 845–860 to **991 beds**; 250 units of blood received; Ituri ambulance availability 94% with 28 of 28 trips successful; seven of Ituri's 116 admissions on 15 August arrived in an advanced phase (a smaller share than in earlier weeks).

Net: flat — the capacity gains roughly offset the strike-driven degradations.

### Signal C6 — count harmonisation / backfill (direction: reduces the *permanent* undercount, but almost no help this week)

Cumulative increments track the daily notifications almost exactly across the anchor week: +85/85 (8 Aug), +87/87 (9 Aug), +68/68 (10 Aug), +117/118 (11 Aug), +99/100 (12 Aug), +62/62 (13 Aug), +116/116 (14 Aug), +102/101 (15 Aug). There was **no large retrospective reconciliation** of the kind that added 272 cases and 174 deaths in the week to 26 July. The only corrections are small: one Makiso-Kisangani case of 14 August omitted from n°092 and absorbed on 15 August (hence +102 for 101 new cases); Haut-Uélé's cumulative harmonised with the provincial management team on 12 August; Mangobo rising 1 → 2 with no date; and **130 confirmed deaths that occurred in Ituri treatment centres still "to be allocated" by health zone** at the anchor (84 on 12 Aug, 98 on 13 Aug).

**Treatment:** this is *backfill*, not permanent undercount, and the anchor counts already contain what has been absorbed — so it **reduces** the estimated permanent undercount. But with essentially no batch reconciliation in the anchor week, very little of what would otherwise be "missing" was newly captured, which argues against pushing the case reporting rate up.

### Combining (DRC cases)

Central: `r_C = r_D(0.710) × CFR_true(0.26) / CFR_obs(0.470172) = **0.393**`. C4 improved sharply (39.8% → 29.8%) and D3's alert-investigation gain feeds through, but **C2 is now quantified against the outbreak and is severe** (≈8 contacts listed per case against a 40–60 target ⇒ 12–18% true contact coverage; 21 of 171 rings opened at the anchor), C3 is flat-to-slightly-worse on positivity, C5 flat and C6 offers no help. The median is therefore set a little below the C1 central value.

**Adopted DRC cases: `reporting_rate` median 0.385** (factor 2.60), 50% [0.324, 0.456], 90% [0.243, 0.578].

Quantiles are the joint spread of `CFR_true ∈ [0.23, 0.30]` (50%) / `[0.20, 0.34]` (90%) and `r_D ∈ [0.645, 0.775]` / `[0.515, 0.855]`, giving corners 0.3155 / 0.4945 (50%) and 0.2191 / 0.6183 (90%), damped inward using the same proportional damping as the two previous rounds (×0.842, ×1.184, ×0.632, ×1.500 about the median) because the two inputs are **not independent** — both are driven by the same community-death and late-detection dynamics, so the raw corners double-count. Arithmetic: 0.385 × 0.842 = 0.3242; 0.385 × 1.184 = 0.4558; 0.385 × 0.632 = 0.2433; 0.385 × 1.500 = 0.5775.

Implied true cases: median **12 844** (50% 10 844–15 262; 90% 8 555–20 350). Implied true CFR = 3 275/12 844 = **25.5%**, sitting inside the adopted 0.20–0.34 benchmark band and slightly below its 0.26 centre, because the case median was moved down independently for C2.

## 5. Uganda — cases and deaths

**Status.** Outbreak **declared over on 28 July 2026**; no new case anywhere in the repo through the DRC anchor of 15 August, and the MoH dashboard has not been refreshed ("Updated 21 days ago"). Twenty-eight days beyond the 42-day countdown have now elapsed silently. The estimate below is a **retrospective ascertainment estimate on a closed count**, not a nowcast of live transmission.

**Direct in-repo arithmetic anchor.** WHO's reconciled Ugandan total is **21 cases (20 confirmed + 1 probable) and 3 deaths (2 confirmed + 1 probable), case fatality 14.3%**, repeated in `spread_summary` from 30 May through the end of the outbreak. The confirmed-only metric therefore misses, by WHO's own count, exactly one case and one death (the same individual):

- cases: 20/21 = **0.952** → factor 1.05
- deaths: 2/3 = **0.667** → factor 1.50

The asymmetry is mechanical: a death without a specimen can never be laboratory-confirmed, and with a denominator of only 3 deaths that single unswabbed death costs a third of the count, whereas the same individual costs only 1/21 of the case count.

**Signals raising the Ugandan reporting rate (both metrics)** — 2 482 samples for 20 cases (**0.81% positivity**, the opposite of DRC's rationing); four laboratories including mobile labs at Bwera and Arua with turnaround <24 h; **594 of 604 alerts verified (98.3%)**; 831 contacts listed with **821 (98.8%) completing 21 days and no new linked case**; enhanced mortality surveillance including swabbing of non-trauma deaths in high-risk border districts and the Kampala Metropolitan Area; all suspected cases reclassified after investigation; outcomes fully resolved (18 recoveries + 2 deaths = 20, 0 admissions).

**Signals lowering it** — non-specific early presentation (the second confirmed case was **treated for suspected malaria** first); four to five health-worker infections implying unrecognised exposure before recognition; mild/paucisymptomatic infections among the 831 contacts would not have been swabbed unless symptomatic, and "under-notification of less severe forms" is exactly the dominant missing pool in DRC; **new this round (`npi_summary` 8522): the non-trauma-death safety net was itself only partly covered — 184 non-trauma deaths recorded with 40 samples collected as of 27–29 May (21.7%) and 456 recorded with 212 samples collected as of 7 June (46.5%)**; **source disagreement on alert verification** (`npi_summary`: 804 alerts of which 594 verified as of 17 June = 73.9%, against the MoH dashboard's 604/594 = 98.3% — the dashboard is preferred as the more authoritative source on the matching final date, but the discrepancy widens the interval); the dashboard counters are frozen and now 21 days stale.

**Adopted Uganda cases: `reporting_rate` median 0.890** (factor 1.12), 50% [0.840, 0.940], 90% [0.735, 0.978].
Derivation: 0.952 from the WHO reconciliation, discounted ~7% for the unsampled mild tail among the 831 monitored contacts (21 × 1.075 ≈ 22.6 true → 20/22.6 = 0.885). Nudged marginally up from the prior 0.885 and the interval marginally tightened, because a further seven days of closed surveillance produced no late-surfacing case. Implied true cases ≈ **22.5** (90% 20.4–27.2).

**Adopted Uganda deaths: `reporting_rate` median 0.695** (factor 1.44), 50% [0.630, 0.785], 90% [0.520, 0.905].
Centred slightly above the documented 2/3 = 0.667 because that single probable death is the only documented gap, but **nudged down from the prior 0.700** because the newly-read non-trauma-death sampling coverage (212 of 456 = 46.5%; 40 of 184 = 21.7% earlier) shows the death safety net was about half-covered rather than near-complete. The 90% interval keeps room for one further unrecognised death (0.50 = 2/4) and for 2/3 being essentially the whole story at n = 3 granularity. Implied true deaths ≈ **2.88** (90% 2.21–3.85). Implied Uganda true CFR = 2.88/22.5 = **12.8%**, consistent with WHO's 14.3% including the probable. `reporting_rate = 1.0` is deliberately not used for either metric.

## 6. Why the four (country × metric) answers differ

| | cases | deaths | why |
|---|---|---|---|
| **DRC** | 0.385 | 0.710 | Deaths are actively hunted (SDB teams, post-mortem swabbing at ~64% of Ituri death alerts and 85% of North Kivu's, 328–403 suspected cases validated per day) and ~40% of confirmed deaths now occur inside designated centres with a further ~18% in non-designated facilities, where capture is good; cases require a living person to present *and* be tested in a system that confirms 101 cases from 1 730 alerts and ~515 analysed samples, with 68–85% of cases arising outside known contact chains, only ~8 contacts listed per case against a 40–60 target (12–18% true contact coverage), 21 of 171 rings opened, and ~27–30% of new confirmations arriving only as corpses. |
| **Uganda** | 0.890 | 0.695 | Near-exhaustive case-finding (0.81% positivity, 98.3% alert verification, 98.8% contact completion) makes case capture good; the one documented ascertainment failure was a **death** never laboratory-confirmed, the non-trauma-death swabbing net covered only ~47% of recorded non-trauma deaths, and with only 3 true deaths that single miss dominates the ratio. |
| **DRC vs Uganda** | ~2.3× worse | ~1.02× worse | DRC's case gap is driven by scale, insecurity, refusal of post-mortem swabbing, contact-elicitation failure and rationed testing; Uganda's by small numbers and one probable case. The two death estimates are nearly equal for opposite reasons — DRC misses many deaths out of a large base, Uganda misses one out of three. |

## 7. Main uncertainties

1. **The expected-true-CFR benchmark dominates the DRC case estimate.** It is *not* an external literature value — nothing of that kind exists in this repo (WHO states only that this is the largest BDBV outbreak on record and the second-largest Ebola outbreak in history, without CFRs for the two prior BDBV outbreaks). It is built from in-repo best-ascertainment observations (Uganda 10.0%/14.3%; INSP in-hospital 24.4%; Bunia 30.4%; Ituri frontline providers 30.7%; North Kivu intra-CTE 42%; Haut-Uélé Pawa 82% / Isiro 51%). Every DRC anchor over-estimates the true CFR and Uganda's under-estimates it for DRC care conditions, so the adopted 0.20–0.34 band brackets them rather than resolving them. Raising the band by one point this round moved the case reporting rate up by ~0.015; if the Bunia rise is an artefact of harmonisation rather than real, the band should not have moved. **Labelled uncertain.**
2. **The community share of confirmed deaths is volatile and has now swung the other way.** 69.0% (3–5 Aug) → 66.7% (9 Aug) → 52.8% (12 Aug) → 46.7% (13 Aug) → 65.5% (14 Aug) → 62.3% (15 Aug). Daily counts are small (30–58 deaths) and INSP repeats that recent fluctuations must be read with caution because of notification delays and progressive consolidation. The 12–15 August mean of 58.2% may be as transient as the 51.1% of late July and the 69.0% of early August.
3. **Swab coverage of Ituri death alerts slipped and rests on an unknown reporting base.** 68.2% (2–7 Aug) → 65.9% (9–14 Aug) → 62.0% (11–14 Aug), with day-to-day values from 51.9% to 90.6%. No burial-pillar health-zone reporting-completeness figure newer than **10 of 29 (34%) on 7 August** exists in the repo; the IPC pillar covered 9 of Ituri's 14 case-notifying zones on 14–15 August. If the reporting zones are the better-performing ones, true provincial swab coverage is below 62% and DRC death underreporting is worse than stated.
4. **WHO's "≈30% of community deaths occur in non-designated health facilities" is a single, stated-once figure** (week to 26 July) and it moves the Ituri death ascertainment by ~4 points (0.703 → 0.746). If it is wrong or no longer applies, DRC death underreporting is worse than stated.
5. **The contact-register deficit is the largest single unquantified case-side gap.** Africa CDC's 10 August note (≈8 contacts listed per confirmed case against a 40–60 target ⇒ 12–18% true coverage of 78 000–118 000 expected contacts) implies that the nominally improved 85.3% follow-up is near-complete monitoring of a register five times too small, and that ring opening (21 of 171 at the anchor) touches only a small minority of cases. Taken literally this would imply a far lower case reporting rate than 0.385; it is treated as a directional signal, not a multiplier, because contacts missed are not the same as cases missed.
6. **Backfill vs permanent undercount cannot be cleanly separated.** This week's increments track daily notifications almost exactly, so essentially nothing was reconciled retrospectively — which cuts both ways: less of the missing mass was newly captured (worse ascertainment), but also less risk that these estimates are counting as "never captured" what is merely queued. INSP's "figures liable to change" footnote applies at the anchor, and 130 Ituri treatment-centre deaths remain unallocated by health zone.
7. **Geographic extension keeps degrading ascertainment.** A **sixth province (Bas Uélé, Buta, 12 Aug)** and Tshopo health zone (13 Aug) took the outbreak to 55 of 151 health zones. Bas Uélé and Tshopo transmitted no alert data on 13–15 August; Haut-Uélé has no standardised CTE in any affected zone, 61.8% contact follow-up with four zones not reporting, and lost six points of control to a pay strike on 15 August. The three weakest provinces now hold 152 cases and 69 deaths, up from 103/50 at the prior anchor.
8. **Uganda is not, strictly, a currently affected country.** Its outbreak was declared over on 28 July 2026 and `spread_summary` marks it `ended`; it is retained only for comparability with the previous three rounds and is flagged as such. Its estimate rests on n = 20 cases / 3 deaths — the death reporting rate is a 2-of-3 ratio, so one additional or subtracted event moves it by ~0.2 — and its dashboard is frozen with an internal 604-vs-804 alert discrepancy.
9. **Data-quality defects at the anchor** were used only as evidence of data quality, never in arithmetic: the processed CSV transposes the deaths and recovered columns for 12–14 August (634/749/777 against INSP's 2 184/2 214/2 272 deaths); Mangobo rises from 1 to 2 cumulative cases with no date and no entry in the day's new-case column; the 12 August report says alerts were recorded in six provinces while its table lists five; Haut-Uélé's contact-follow-up rate is published without consolidated data because four of its health zones did not report; the 2026-08-06 CSV row remains a parsing failure and 2026-08-05 has no cases/deaths.
10. **No BDBV vaccine exists in this outbreak**, so no vaccine-driven mild-breakthrough correction was applied.

## 8. Change from the prior round (2026-08-11)

| country / metric | prior median | this round | net direction and why |
|---|---|---|---|
| DRC deaths | 0.690 | **0.710** | ↑. Three improving signals: the community share of confirmed deaths fell **69.0% → 58.2%**, investigation of validated suspected cases rose **68.8% → 80.5–87.2%**, and the burial pillar's directly measured setting gradient (households 72.9%, facilities 87.5%, ETC 95.2% on 12 Aug) confirms the model's ordering. One deteriorating signal: post-mortem swab coverage of Ituri death alerts slipped **68.2% → 62–66%**. The stratified model gives 0.727 (vs 0.711 last round); tempered to 0.710, with one of last round's three tempering reasons removed. Interval widened at the top (0.840 → 0.855) and lifted at the bottom (0.500 → 0.515). |
| DRC cases | 0.370 | **0.385** | ↑. r_D up 0.690 → 0.710; benchmark band up 0.25 → **0.26** (Bunia 25.1% → 30.4%, NK intra-CTE 39% → 42%); CFR_obs up 45.52% → **47.02%**; C4 improved sharply (39.8% → **29.8%** of new confirmations arriving post-mortem); C3 throughput up (~200–300 → 250–336 Ituri samples/day). Offset by the new C2 quantification (≈8 contacts/case vs 40–60 target ⇒ 12–18% true contact coverage; 21 of 171 rings opened) and by C6 offering no help (no batch reconciliation this week). C1 gives 0.393; median set at 0.385. |
| Uganda cases | 0.885 | **0.890** | ↑ marginally, interval tightened: a further seven days elapsed with the count closed, the dashboard frozen (21 days stale) and no re-introduction anywhere in the repo. |
| Uganda deaths | 0.700 | **0.695** | ↓ marginally: the non-trauma-death safety net that had justified centring above 2/3 = 0.667 turns out to have sampled only **212 of 456 recorded non-trauma deaths (46.5%)** as of 7 June (40 of 184, 21.7%, in late May), so the upward nudge is reduced. |
| DRC anchor | 7 Aug (4 209 / 1 916) | **15 Aug (4 945 / 2 325)** | +736 cases and +409 deaths in eight reporting days; CFR 45.52% → 47.02%; affected health zones 53 of 140 → **55 of 151**; a sixth province (Bas Uélé) affected. |

## 9. Self-check performed

- All 12 rows: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. ✔ (no row uses `reporting_rate` = 1.0)
- Cross-quantity coherence per (country, metric), median and both bounds:
  - **DRC cases:** 1 − 0.385 = 0.615 ✔; 1/0.385 = 2.5974 → 2.60 ✔; 1/0.456 = 2.1930 → 2.19 ✔ (= factor lo50, the upper tail of the rate being the lower tail of the factor); 1/0.324 = 3.0864 → 3.09 ✔; 1/0.578 = 1.7301 → 1.73 ✔; 1/0.243 = 4.1152 → 4.12 ✔; 1−0.456 = 0.544 ✔; 1−0.324 = 0.676 ✔; 1−0.578 = 0.422 ✔; 1−0.243 = 0.757 ✔.
  - **DRC deaths:** 1 − 0.710 = 0.290 ✔; 1/0.710 = 1.4085 → 1.41 ✔; 1/0.775 = 1.2903 → 1.29 ✔; 1/0.645 = 1.5504 → 1.55 ✔; 1/0.855 = 1.1696 → 1.17 ✔; 1/0.515 = 1.9417 → 1.94 ✔; 1−0.775 = 0.225 ✔; 1−0.645 = 0.355 ✔; 1−0.855 = 0.145 ✔; 1−0.515 = 0.485 ✔.
  - **Uganda cases:** 1 − 0.890 = 0.110 ✔; 1/0.890 = 1.1236 → 1.12 ✔; 1/0.940 = 1.0638 → 1.06 ✔; 1/0.840 = 1.1905 → 1.19 ✔; 1/0.978 = 1.0225 → 1.02 ✔; 1/0.735 = 1.3605 → 1.36 ✔; 1−0.940 = 0.060 ✔; 1−0.840 = 0.160 ✔; 1−0.978 = 0.022 ✔; 1−0.735 = 0.265 ✔.
  - **Uganda deaths:** 1 − 0.695 = 0.305 ✔; 1/0.695 = 1.4388 → 1.44 ✔; 1/0.785 = 1.2739 → 1.27 ✔; 1/0.630 = 1.5873 → 1.59 ✔; 1/0.905 = 1.1050 → 1.10 ✔; 1/0.520 = 1.9231 → 1.92 ✔; 1−0.785 = 0.215 ✔; 1−0.630 = 0.370 ✔; 1−0.905 = 0.095 ✔; 1−0.520 = 0.480 ✔.
- Tail direction carried through consistently: the upper tail of `reporting_rate` is the lower tail of `underreporting_rate` and `underreporting_factor`. ✔
- `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on every row. ✔
- Per-country and per-metric differences justified from the data (section 6). ✔
- 6 rows per country, 12 total; header exactly `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; no `horizon` / `days_from_anchor` columns; rates to 3 dp, factors to 2 dp; schema identical to `forecasts/underreporting/2026-08-11.csv`, `2026-08-04.csv` and `2026-07-28.csv`. ✔
- Every figure traceable to a file listed in section 1; no external, remembered or outside numbers used; the one applied benchmark (expected true CFR 0.20–0.34) is labelled as repo-derived and uncertain. ✔
