# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DRC + Uganda)

`forecast_date` = **2026-08-11** (run context; no clock available).

Estimand: **present-state permanent undercount** — how far *reported confirmed* counts fall short of the *true* totals as of the anchor. This is **not** a +1..+4-week forecast of counts, regime or spillover, and it is **not** late-reporting backfill: the target is cases/deaths that will **never** enter the confirmed count (bodies buried unswabbed, mild cases never tested, deaths never alerted), not counts still sitting in the DHIS2 harmonisation pipeline.

Companion prior: `reasoning/2026-08-04_underreporting.md` + `forecasts/underreporting/2026-08-04.csv` (anchors 2 Aug / 28 Jul). Read and used as a prior, **not copied**; section 8 documents every move.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC confirmed case/death/recovered daily series; last usable row **4 209 / 1 916 / 828** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INRB-UMIE/BDBV2026-Data GitHub series (latest 4 209 / 1 916 / 828); `insp_fallback` for **2026-08-07 → INSP SitRep n°085** (`insp.cd/sitrep-n085-mvebdb-07-08-2026`); gap fallbacks for n°083 (5 Aug) and n°084 (6 Aug) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot rows for 2026-07-21 **and 2026-07-28**, identical: 20 cases, 2 deaths, 18 recoveries, 15 imported / 5 local, 604 alerts / 594 verified, 831 contacts listed / 821 completed, 0 active contacts, 0 admissions, 2 482 tested, 5 465 travellers screened |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda confirmed case series flat at 20 from 2026-06-21 to 2026-07-28 (0 new on every day) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of **2026-07-28**, now "**Updated 10 days ago**" (was 7 days ago last round → dashboard frozen, outbreak closed) |
| `data/processed/outdated_INSP_reports.csv` | Report supersession churn (3 superseded SitReps; unchanged) |
| `data/context-summaries/context_summary.json` | Community-death share & CFR (line 17896); Ituri burial refusals & swab counts (10366); alert detection/investigation (5726); contact tracing (4246); laboratory throughput & positivity (6260); harmonisation/backfill & internal inconsistencies (3707); points of entry (4615); cases outside known chains (17925); Haut-Uélé community reach (19277); Ituri research/vaccination gap (19352); Uganda readiness & end-of-outbreak (4796); risk assessment / WHO report 12 (15840) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 623, `status: active`, last confirmed case **2026-08-07**); provincial records — Ituri (1246), North Kivu (3920), Haut-Uélé (10536), Tshopo (10826), South Kivu (6011); **Uganda country record (2837), `status: ended`**; France (10041, `silent`) and Germany (11857, medevac-only) |
| `data/npi-summaries/npi_summary.json` | Ituri safe-and-dignified-burial pillar: death alerts / burials / post-mortem swabs per day to **7 August** (line 1588) |
| `data/pharma-summaries/pharma_summary.json` | Admissions, intra-CTE deaths, recoveries, abscondments, bed occupancy to 7 Aug; **Ituri frontline-provider cohort**; **North Kivu intra-CTE mortality** (line 1380) |

### Reconciliation of sources on matching dates (WHO / INSP authoritative over Africa CDC)

Provincial totals in `spread_summary` reconcile **exactly** to the national CSV at the anchor:

- cases: Ituri 3 636 + North Kivu 470 + Haut-Uélé 91 + Tshopo 9 + South Kivu 3 = **4 209** ✔
- deaths: 1 551 + 315 + 44 + 5 + 1 = **1 916** ✔

Provincial crude CFRs at the anchor: Ituri 1 551/3 636 = **42.66%**, North Kivu 315/470 = **67.02%**, Haut-Uélé 44/91 = **48.35%**, Tshopo 5/9 = 55.6%, South Kivu 1/3 = 33.3%. Africa CDC's brief No. 82 states the same range ("33.3% in South Kivu to 67.0% in North Kivu"). Africa CDC's own note that "its case fatality ratio is calculated on daily cases and deaths and therefore underestimates the true ratio" remains the stated reason to prefer INSP/WHO cumulative figures.

### Date-label correction at the anchor (important, new this round)

The processed CSV's last row is labelled **2026-08-08** with 4 209 / 1 916 / 828. Both authoritative in-repo sources date those counts to the **reporting day of 7 August 2026**: `spread_summary` line 623 — "INSP's situation report N°085 for the reporting day of 7 August 2026 records 4,209 cumulative confirmed cases and 1,916 confirmed deaths (case fatality 45.5%)" — and Africa CDC executive brief No. 82 "for the reporting date of 7 August 2026 … 4,209 … 1,916 … and 828 recoveries". The metadata's `insp_fallback` block likewise carries `"date": "2026-08-07"` with the n°085 URL. Every earlier row in the CSV uses the INSP *reporting day* as its date (3 Aug = n°081 = 3 874; 4 Aug = n°082 = 3 973). The 2026-08-08 label is therefore the *publication* date, and **`anchor_date` = 2026-08-07** is used.

Two rows immediately before the anchor are unusable and were excluded: **2026-08-05** has only `national_suspected_cases_under_investigation` = 14 673 (cases/deaths blank; the true n°083 values 4 053 / 1 850 appear only in `spread_summary`), and **2026-08-06** is a parsing failure (5 cases / 53 deaths / 3 recovered, against n°084's real 4 120 / 1 887). Neither was used in any arithmetic.

## 2. Frame

**Countries included**

- **DRC** — active transmission. Country record `status: active`, last confirmed case **2026-08-07**; Ituri, North Kivu and Haut-Uélé all `active` with last case 7 Aug, Tshopo `active` (last case 6 Aug), South Kivu residual (`ended`, last case 29 May). The outbreak reached **53 of 140 health zones** and 246 of 3 104 health areas after Gombari (Haut-Uélé) and Bafwasende (Tshopo) were added on 5 August — INSP calling that "a geographic diffusion after several days of stability".
- **Uganda** — included **only for continuity with the previous two rounds**, and with an explicit health warning. Uganda's Ministry of Health **declared the outbreak over on 28 July 2026**; `spread_summary`'s Uganda record is `status: "ended"` (last confirmed case 21 June 2026); Africa CDC's brief for 7 August states Uganda's figures "are retained only as historical continental totals and are not included in DRC operational indicators". Uganda therefore has **no ongoing transmission**, and under the task's own inclusion rule ("countries with active/ongoing reported transmission") it would be excluded. Its rows here are a **retrospective ascertainment estimate on a final, closed cumulative count** (20 confirmed cases / 2 confirmed deaths), not a nowcast of live transmission. Any future Ugandan case would be a re-introduction.

**Countries excluded** (single imported / medevac-only, no local transmission — noted as instructed):

- **France** — one imported confirmed case (ALIMA intensive-care physician, confirmed 24 Jun); record `status: silent`, no secondary transmission.
- **Germany** — one US humanitarian worker medically evacuated from Bunia to the Frankfurt University Hospital high-level isolation unit; `spread_pathway` is explicitly "international exportation through medical evacuation", with no local transmission.
- **Kenya, South Sudan and other neighbours** — preparedness/readiness only, no confirmed case; no country record exists for them in `spread_summary`.

**Anchors** (as-of date of the latest reliable reported counts)

- **DRC: 2026-08-07** — **4 209** cumulative confirmed cases, **1 916** confirmed deaths, 828 recovered (INSP SitRep n°085). Crude national CFR = 1 916/4 209 = **45.52%** (INSP publishes 45.5%).
- **Uganda: 2026-07-28** — 20 confirmed cases, 2 confirmed deaths (MoH dashboard as-of 28 July, unchanged since 21 June and now 10 days stale). Same day as the end-of-outbreak declaration, so this is the final count. Unchanged anchor from last round, which keeps the two Uganda rounds directly comparable.

No `+1..+4` horizons and no `horizon` / `days_from_anchor` columns: the estimate is for the present state at the anchor.

---

## 3. DRC — deaths

Mechanism: a death enters the confirmed count only if (a) it occurs in a designated treatment/transit centre in an already-confirmed patient, or (b) it is alerted, reached by a burial team, **post-mortem swabbed**, and the swab is positive and reported.

### Signal D1 — where confirmed deaths occur (the pool at risk of being missed)

National daily split of confirmed deaths into community deaths (positive post-mortem swab) vs deaths inside treatment centres, from INSP via `context_summary` line 17896:

| Reporting day | community | total confirmed deaths | share |
|---|---|---|---|
| 3 Aug | 30 (INSP's own analysis gives 28) | 44 | 68.2% (63.6%) |
| 4 Aug | 37 | 52 | 71.2% |
| 5 Aug | 33 | 49 | 67.3% |
| **3–5 Aug** | **100** | **145** | **69.0%** |

Ituri specifically: 25 of 35 (71.4%) on 3 Aug, 35 of 47 (74.5%) on 4 Aug, 27 of 38 (71.1%) on 5 Aug → **87/120 = 72.5%**.

This is a **material deterioration** from the prior round's window (26 Jul – 1 Aug: 90/176 = 51.1%) and from WHO's week-to-2-August figure of **55.4%** of confirmed deaths occurring outside designated treatment facilities. The prior round explicitly flagged the 63% → 51% fall as possibly noise; it has now reversed to ~69%, so the earlier improvement was largely transient. INSP's own reading on 3 August is that "transmission still largely escapes the early-detection system".

**WHO's facility split is retained** (labelled: single stated figure, week to 26 July): "operationally, community deaths include all deaths occurring outside designated treatment facilities even though **approximately 30% of them occur in non-designated health facilities rather than in the community**". A body in a health facility or morgue is far more likely to be alerted and swabbed than a body in a household.

Adopted Ituri confirmed-death composition (recent): designated treatment centre **0.275**, non-designated health facility 0.725 × 0.30 = **0.2175**, household/community 0.725 × 0.70 = **0.5075**.

### Signal D2 — post-mortem swab coverage of death alerts (Ituri burial pillar, `npi_summary` line 1588)

| Date | death alerts | burials done | swabs | swabs/alerts |
|---|---|---|---|---|
| 26 Jul | 78 | 61 (78%) | 47 | 60.3% |
| 30 Jul | 96 | 54 (56%) | 42 | 43.8% |
| 1 Aug | 71 | 48 | 34 (17 in ETC) | 47.9% |
| 2 Aug | 99 | 81 (82%) | 60 (26 in ETC) | 60.6% |
| 3 Aug | 78 | 69 (13 in ETC) | 55 | 70.5% |
| 4 Aug | 83 | 75 (14 in ETC) | 63 | 75.9% |
| 5 Aug | 69 | 60 (10 in ETC) | 53 (49 community, 4 facility) | 76.8% |
| 7 Aug | 74 | 56 (76%) | 44 | 59.5% |

Recent window **2–7 Aug: (60+55+63+53+44)/(99+78+83+69+74) = 275/403 = 68.2%** — up sharply from the prior round's adopted 53.2% (26 Jul – 2 Aug). Cumulative burial completion is stable: 2 914/3 583 = **81.3%** at 5 Aug (2 629/3 247 = 81.0% at 1 Aug).

Prior round adopted `P(swab | community death alert)` ≈ 0.60 and `P(swab | facility death alert)` ≈ 0.85 when overall coverage was ~53%. Scaling for the +15-point improvement but capping the facility term: adopted **0.72** and **0.90** this round. (The single stratified day remains 30 July: community 30/47 = 63.8%, facility 12/14 = 85.7%.)

**Coverage caveat that keeps the interval wide, and which got worse:** the burial pillar reported from only **13 of Ituri's 32 health zones (40.6%) on 3 Aug, 15 of 32 (46.8%) on 4 Aug and 10 of 29 (34%) on 7 Aug**. The ratio is internally consistent but the pillar now sees barely a third of the province, and plausibly its better-performing third.

### Signal D3 — deaths that never generate an alert

- Burial-pillar **alert reporting rate of 40% (11 of 25)** in Ituri, 15 July (no later measurement in repo).
- Mongbwalu retrospective (18 May): 57 hospital deaths on record for 1 Apr – 14 May plus **45 community deaths surfaced by nurses that had never been notified** → ~44% invisible at outbreak start.
- Refusals and insecurity remain INSP's **first-ranked challenge on every day to 7 August**, with INSP's own stated impact "delayed confirmation, **under-estimation of cases** and continuation of transmission chains around deaths": failed burials at Bambu, Nyankunde, Rwampara and Tchomia (Ituri) and Kalunguta (North Kivu) on 6 Aug; **six burials not carried out in Ituri on 7 Aug** (Aru, Mangala, Mandima), one failed at CTE Kitatumba (Butembo) and **one body taken away by the family at Isiro** (Haut-Uélé).
- Alert investigation deteriorated in the epicentre: Ituri investigated **61.9%** of its 556 alerts within 24 h on 3 Aug and only **49.0%** of 569 on 4 Aug, recovering to 76.9% on 5 Aug; on 7 August only **305 of 443 validated suspected cases (68.8%)** were investigated nationally, INSP describing surveillance performance as weak (and on 6 Aug citing an alert-investigation rate of 27.8% in its own challenge table).
- Counterweight: the system still sweeps broadly for community deaths — **102 of 289 validated suspected cases on 3 Aug, 89 of 267 on 4 Aug and 79 of 282 on 5 Aug were community deaths**, i.e. 2.5–3× the number of *confirmed* community deaths those days.
- North Kivu remains the strong performer: it "swabbed and secured **all 42 bodies notified**" on 2 Aug and all 33 on 1 Aug.

Adopted `P(alert raised & reached | true household Ebola death)` ≈ **0.85** in Ituri (90% range 0.70–0.95), unchanged — the improvement in swabbing is offset by the collapse in alert investigation and burial-pillar reporting completeness.

### Combining (DRC deaths) — arithmetic

Strata: ETC (`e`), non-designated facility (`f`), household (`c`), with true shares summing to 1 and stratum ascertainments `a_e`, `a_f`, `a_c`. Observed confirmed share of stratum *i* is `a_i x_i / S` with `S = Σ a_j x_j` the overall ascertainment, so `x_i = (observed_i / a_i)·S` and `Σ x_i = 1` gives **`S = 1 / Σ (observed_i / a_i)`**.

Ituri, with `a_e = 0.98` (small loss to pre-diagnosis abscondment — 2–4 escapes/day, plus the 4 Aug refusal-of-transfer-then-escape at Musienene), `a_f = 0.95 × 0.90 = 0.855 ≈ 0.86`, `a_c = 0.85 × 0.72 = 0.612`:

- `0.275/0.98 = 0.28061`
- `0.2175/0.86 = 0.25291`
- `0.5075/0.612 = 0.82925`
- sum = 1.36277 → **S = 1/1.36277 = 0.7338**

Sensitivity to the contested WHO facility split (all 72.5% treated as household): `0.275/0.98 + 0.725/0.612 = 0.28061 + 1.18464 = 1.46525` → **S = 0.6825**. Midpoint (0.7338, 0.6825) = 0.7081 → adopted **a_Ituri = 0.70**.

North Kivu, same formula with province-specific inputs (confirmed community share 0.733 at 2 Aug — 209 of 285 cumulative deaths; its burial pillar puts ~70% of notified deaths in health facilities → f = 0.513, household = 0.220, ETC = 0.267; `a_e = 0.98`, `a_f = 0.93` from near-complete morgue swabbing, `a_c = 0.65`): `0.267/0.98 + 0.513/0.93 + 0.220/0.65 = 0.2724 + 0.5516 + 0.3385 = 1.1625` → S = 0.860, discounted to **0.85** for continued retrospective churn, **1 095 contacts never seen and 318 lost to follow-up** (4 Aug) and reporting completeness of 25 of 34 health zones (73.5%).

Haut-Uélé: **0.45** (up from 0.35 → 0.40 in earlier rounds). Improving — laboratory now returning results daily (2 positives 3 Aug, 4 on 4 Aug, 7 on 5 Aug), solar power commissioned for the Isiro diagnostic laboratory, six RadiOne machines received, alert investigation 95.5% (4 Aug) and 100% (3 Aug), an active community-death alert raised at the Nazareth pygmy encampment (2 Aug). Still very weak — contact follow-up **collapsed to 49.9% (4 Aug), 53.2% (5 Aug) and 50.1% (6–7 Aug)**, only 10 of 38 points of entry active with **not a single alert notified at its points of entry since the outbreak began**, only four of 14 radios broadcasting, **no standardised CTE in any of its six affected health zones** (7 Aug), and a body taken away by a family at Isiro on 7 Aug; cases nearly doubled (53 on 30 Jul → **91** at the anchor).

Tshopo: **0.55** (unchanged) — 9 cases / 5 deaths, follow-up 81.7% on 3 Aug but no alert deck on 4 Aug, no laboratory result on 3–4 Aug and no transmission at all on 7 Aug; 6 of 19 points of control. South Kivu: **0.80** — all alerts investigated, 100% contact follow-up, 94% of samples analysed within a day (cumulative 3 positives of 300 samples, 1.0%).

| Province | reported deaths R | ascertainment a | implied true T = R/a |
|---|---|---|---|
| Ituri | 1 551 | 0.70 | 2 216 |
| North Kivu | 315 | 0.85 | 371 |
| Haut-Uélé | 44 | 0.45 | 98 |
| Tshopo | 5 | 0.55 | 9 |
| South Kivu | 1 | 0.80 | 1 |
| **Total** | **1 916** | — | **2 694** |

National death reporting rate = 1 916/2 694 = **0.711** → factor 1.41. Tempered to a median of **0.690** because (i) `a_Ituri` rests on assumed stratum ascertainments, (ii) the measured swab improvement comes from a burial pillar now reporting from only 34–47% of Ituri's health zones, and (iii) alert investigation in the epicentre deteriorated over the same window.

**Adopted DRC deaths: `reporting_rate` median 0.690** (factor 1.45), 50% [0.625, 0.755], 90% [0.500, 0.840].

Interval construction (same formula, stressed inputs):

- **hi90 0.840** — best case `a_c = 0.95 × 0.80 = 0.76`, `a_f = 0.92`, `a_e = 0.98`: `0.28061 + 0.2175/0.92 (=0.23641) + 0.5075/0.76 (=0.66776) = 1.18479` → a_Ituri = 0.844; with NK 0.92, HU 0.60, Tshopo 0.70, SK 0.90: T = 1 838 + 342 + 73 + 7 + 1 = 2 262, r = 1 916/2 262 = **0.847** → hi90 set at 0.840.
- **lo90 0.500** — worst case, no facility split (all 72.5% household), `a_c = 0.70 × 0.55 = 0.385`, `a_e = 0.95`: `0.275/0.95 = 0.28947`, `0.725/0.385 = 1.88312`, sum 2.17259 → a_Ituri = 0.460; with NK 0.75, HU 0.30, Tshopo 0.40, SK 0.70: T = 3 370 + 420 + 147 + 13 + 1 = 3 950, r = **0.485** → lo90 set at 0.500 (rounded up marginally; the stress case is essentially unchanged from the prior round's 0.495 because the higher community share cancels the higher swab coverage).

Implied true deaths: median **2 777** (50% 2 538–3 066; 90% 2 281–3 832).

## 4. DRC — cases

### Signal C1 — apparent CFR vs a repo-derived expected CFR

Observed crude CFR among confirmed cases: 32.1% (5 Jul) → 36.6% (12 Jul) → 39.9% (19 Jul) → 44.1% (26 Jul) → 44.9% (2 Aug) → **45.52% at the anchor** (1 916/4 209). WHO attributes the rise explicitly to "persistent delays in case detection, referral and access to treatment together with the continued predominance of community deaths", not to increased severity; INSP reads North Kivu's 27-point excess CFR over Ituri as evidence of "very late detection" and calls the high lethality compatible with "**under-notification of less severe forms**". Direction: an elevated apparent CFR ⇒ the mild/moderate tail of cases is missing.

**Benchmark (labelled: in-repo derived, uncertain; not an external literature value).** No external or historical BDBV CFR band appears anywhere in this repo — WHO states only that this outbreak "has now exceeded the two previously documented Bundibugyo virus disease outbreaks", with no CFR for them — so none is used. The expected-true-CFR band is built from the best-ascertained in-repo observations, each of which is itself an *upper* bound on the true CFR (each population also misses mild cases), except Uganda which is a *lower* anchor:

| In-repo anchor | value | why it bounds the true CFR |
|---|---|---|
| **Uganda, final** | 2/20 = **10.0%** confirmed-only; 3/21 = **14.3%** with WHO's probable | Near-exhaustive case-finding: 2 482 tested for 20 cases (0.81% positivity), 594/604 alerts verified, 831 contacts with 821 completing 21 days. **Floor** (Kampala care access exceeds Ituri's) |
| INSP 2–4 Jul, 392 recorded deaths | in-hospital case fatality **24.4%** vs community 31.9% | in-hospital = cases that reached care |
| Bunia health zone after the 22 Jul harmonisation | **25.1%** | best-surveilled large DRC focus |
| **Ituri frontline health providers** (unchanged 2–4 Aug) | 140 confirmed, 43 died = **30.7%** (43/114 = 37.7% of resolved) | best-ascertained occupational cohort in DRC — screened, tested early, priority care |
| **North Kivu intra-CTE mortality, 7 Aug** | 247 cumulative CTE/CT admissions of which 200 confirmed → **39%** (33% on 26 Jul, 35% on 1 Aug, 36% on 4–5 Aug) | deaths among confirmed cases actually admitted, against a provincial CFR of 67.0%; heavily selected, since only 200 of North Kivu's 470 confirmed cases (42.6%) were ever admitted |

Adopted expected-true-CFR band **0.19–0.33, central 0.25** — **unchanged** from the prior round. The one anchor that moved (North Kivu intra-CTE 35.5% → 39%) is the most strongly selected of the set (it counts only the sickest, latest-presenting patients who reached a CTE), so it does not justify shifting the band.

Arithmetic, from `C_rep/C_true = (D_rep/D_true) × (CFR_true/CFR_obs)` with `CFR_obs = 0.45521`:

- central: `r_C = 0.690 × 0.25/0.45521 = 0.690 × 0.54919 = **0.379**` (factor 2.64)
- `CFR_true 0.29, r_D 0.755` → `0.755 × 0.63707 = 0.481`
- `CFR_true 0.22, r_D 0.625` → `0.625 × 0.48329 = 0.302`
- `CFR_true 0.33, r_D 0.840` → `0.840 × 0.72494 = 0.609`
- `CFR_true 0.19, r_D 0.500` → `0.500 × 0.41739 = 0.209`

Upper bound on the bias, for context: among **resolved** confirmed cases only (1 916 deaths, 828 recovered) apparent CFR = 1 916/2 744 = **69.8%**; this is inflated by right-censoring (recovery needs two negative controls), so the cumulative 45.52% is used as the central observed CFR and 69.8% only as evidence that the recovering tail is badly under-captured.

### Signal C2 — cases arising outside known transmission chains (net: more missed cases; slightly improved)

- WHO (5 Jul): only **32.4%** of confirmed cases were detected through contact follow-up; INSP/Africa CDC (12–14 Jul): cumulatively only **15–20%** of cases are linked to a registered contact, and **0% of the 27 new Ituri confirmations on 12 July** was a listed contact. Africa CDC ranks transmission outside known chains **first** among strategic risks. No later national figure exists in the repo, so this is carried forward qualitatively.
- Contact follow-up at the anchor: **83.4% nationally (14 923 of 17 896), leaving 2 973 contacts unseen** — Ituri 88.8%, North Kivu 77.1%, Haut-Uélé 50.1%; INSP's stated operational threshold slipped from 95% to 85% in the 7 August report. This is a genuine improvement on the prior anchor (79.2%, 3 810 unseen), but concentration persists: on 5 Aug two Ituri health zones held 66.0% of the province's 2 439 unseen contacts (Bunia 818 unseen at 44.8% follow-up, Mangala 793 at 51.2%; Fataki saw none of its 177), and on 4 Aug the **Bambu, Damas, Kambala, Kilo and Lolwa health zones still had no contact listed at all although they count cumulative cases**.
- Net direction: still strongly toward more missed cases; the improvement is real but modest.

### Signal C3 — testing rationing / positivity (net: more missed cases; broadly flat)

- Apparent positivity in Ituri: 23.1% (1 Aug, 67/290) → 25.2% (2 Aug, 53/210) → 23.3% (3 Aug, 64/275) → **36.8% (4 Aug, 91/247)** → 23.6% (5 Aug, 70/297) → 20.8% (6 Aug, 42/202). Nationally, **360 samples analysed on 6 Aug for 67 confirmations** and **326 samples on 7 Aug for 89 confirmations, an overall positivity of 27.3%**.
- Ituri volumes have plateaued at ~200–300 samples/day and positivity at ~21–37%; no further broadening since the prior round. Analysing only ~326 samples nationally on a day with 89 confirmations is still a narrow funnel.
- Confirmatory testing still reaches only validated suspected cases. Funnel on 7 Aug: **1 318 alerts in the four provinces that reported (Tshopo transmitted nothing) → 443 validated suspected (33.6%) → only 305 investigated (68.8%) → 198 transferred to a transit/treatment centre → 89 new confirmations.**
- "Installation of proximity laboratories" (Rwampara, Fataki, Bambu-mine, Boga, Mambasa) remains a ranked INSP challenge with stated impact "**long confirmation delays and undetected transmission**"; INSP adds on 7 Aug that incomplete laboratory reporting in North Kivu and Tshopo limits real-time monitoring of transmission.
- Uganda's contrast: 0.81% positivity — roughly 30× more testing per case.

### Signal C4 — cases entering the count only at death (net: more missed cases; **clearly worse**)

National community deaths confirmed by post-mortem swab, 3–5 Aug = 30 + 37 + 33 = **100**, against new confirmations on the same reporting days (72 + 99 + 80 = 251) ⇒ **39.8% of newly confirmed cases entered the register only as a corpse**, against ≈23.9% for 26 Jul – 1 Aug and ≈31.5% for 24 Jun – 19 Jul. This is the single clearest deterioration signal this round and is the reason the case median is set slightly below the C1 central value. (Caveat: Ituri returned 18–46 positive **re-samplings** per day in this window, so the denominator of "new confirmations" is not perfectly clean.)

### Signal C5 — care-seeking and access barriers (net: more missed cases; flat to slightly worse)

Community resistance and insecurity targeting burial teams remain INSP's first-ranked challenge every day to 7 August (Mambasa and Bambu attributed explicitly to **disbelief in the existence of the disease**). New this window: a **strike and protest of providers demanding payment of their bonuses disrupted admissions at CTE CME on 4 August**; a confirmed woman **refused transfer to CTE Musienene and escaped** (4 Aug); the CTEs of **Rwampara, ISTM and Nizi are saturated** (up to 233% for confirmed cases on 4 Aug) even though Ituri's overall occupancy is only 595 of 860 beds (69.2%) on 7 Aug; **no standardised CTE exists in any of Haut-Uélé's six affected health zones**; and Ituri's research pillar reports **no vaccination data at all** for the epicentre. Earlier standing barriers persist: two treatment centres burned (Rwampara, Mongbwalu; 18 suspected escaped), arson at CTE Kitatumba, burial teams assaulted, the Muchanga bridge attack and paralysis at Nyankunde.

### Signal C6 — count harmonisation / backfill (direction: reduces the *permanent* undercount, but less so this week)

- WHO's report of 2 August attributes the week's markedly lower proportional increases (16.6% in cases, 18.8% in deaths) explicitly to **the absence of the large retrospective data reconciliation that inflated the previous week** (272 of 839 cases and 174 of 470 deaths in the week to 26 July came from batch reporting).
- Retrospective corrections nevertheless continue: North Kivu's provincial total exceeded the sum of its health zones by two units on 3 Aug, corrected on 4 Aug (so the national death cumulative advanced by only 50 against 52 deaths of the day); Haut-Uélé's deaths were raised 30 → 34 on 2 Aug; Tshopo's Wanie-Rukula case (confirmed 29 Jul) sat outside the cumulative totals pending harmonisation.
- **Treatment:** this is *backfill*, not permanent undercount, and the anchor counts already contain what has been absorbed — so it **reduces** the estimated permanent undercount. But with little batch reconciliation in the anchor week, relatively less of what would otherwise be "missing" was newly captured, which argues mildly against pushing the case reporting rate up.

### Combining (DRC cases)

Central: `r_C = r_D(0.690) × CFR_true(0.25) / CFR_obs(0.45521) = **0.379**`. C2 improved slightly, C3 and C5/C6 are flat, and **C4 deteriorated sharply (23.9% → 39.8% of new confirmations detected only post-mortem)**, so the median is set a little below the C1 central value.

**Adopted DRC cases: `reporting_rate` median 0.370** (factor 2.70), 50% [0.310, 0.440], 90% [0.235, 0.555].

Quantiles are the joint spread of `CFR_true ∈ [0.22, 0.29]` (50%) / `[0.19, 0.33]` (90%) and `r_D ∈ [0.625, 0.755]` / `[0.500, 0.840]`, giving corners 0.302 / 0.481 (50%) and 0.209 / 0.609 (90%), damped inward using the same proportional damping as the prior round (×0.842, ×1.184, ×0.632, ×1.500 about the median) because the two inputs are **not independent** — both are driven by the same community-death and late-detection dynamics, so the raw corners double-count.

Implied true cases: median **11 376** (50% 9 566–13 577; 90% 7 584–17 911). Implied true CFR = 2 777/11 376 = **24.4%**, sitting comfortably inside the adopted 0.19–0.33 benchmark band (slightly below its 0.25 centre, because the case median was moved down independently for C4).

## 5. Uganda — cases and deaths

**Status.** Outbreak **declared over on 28 July 2026**; no new case in the repo through the DRC anchor of 7 August, and the MoH dashboard has not been refreshed ("Updated 10 days ago"). Twenty more days beyond the 42-day countdown have now elapsed silently. The estimate below is a **retrospective ascertainment estimate on a closed count**, not a nowcast of live transmission.

**Direct in-repo arithmetic anchor.** WHO's reconciled Ugandan total is **21 cases (20 confirmed + 1 probable) and 3 deaths (2 confirmed + 1 probable), case fatality 14.3%**, repeated in `spread_summary` from 30 May through the end of the outbreak. The confirmed-only metric therefore misses, by WHO's own count, exactly one case and one death (the same individual):

- cases: 20/21 = **0.952** → factor 1.05
- deaths: 2/3 = **0.667** → factor 1.50

The asymmetry is mechanical: a death without a specimen can never be laboratory-confirmed, and with a denominator of only 3 deaths that single unswabbed death costs a third of the count, whereas the same individual costs only 1/21 of the case count.

**Signals raising the Ugandan reporting rate (both metrics)** — 2 482 samples for 20 cases (**0.81% positivity**, the opposite of DRC's rationing); four laboratories including mobile labs at Bwera and Arua keeping turnaround <24 h; **594 of 604 alerts verified (98.3%)**; 831 contacts listed with **821 (98.8%) completing 21 days and no new linked case**; **enhanced mortality surveillance including swabbing of non-trauma deaths** in high-risk border districts and the Kampala Metropolitan Area — a direct mechanism against missed deaths; all suspected cases reclassified after investigation (empty residual pipeline); outcomes fully resolved (18 recoveries + 2 deaths = 20, 0 admissions).

**Signals lowering it** — non-specific early presentation (the second confirmed case was **treated for suspected malaria** first); four to five health-worker infections implying unrecognised exposure before recognition; mild/paucisymptomatic infections among the 831 contacts would not have been swabbed unless symptomatic, and "under-notification of less severe forms" is exactly the dominant missing pool in DRC; **source disagreement on alert verification** (`npi_summary`: 804 alerts of which 594 verified as of 17 June = 73.9%, against the MoH dashboard's 604/594 = 98.3% — the dashboard is preferred as the more authoritative source on the matching final date, but the discrepancy widens the interval); the dashboard counters are frozen and now 10 days stale.

**Adopted Uganda cases: `reporting_rate` median 0.885** (factor 1.13), 50% [0.830, 0.935], 90% [0.720, 0.975].
Derivation: 0.952 from the WHO reconciliation, discounted ~7% for the unsampled mild tail among the 831 monitored contacts (21 × 1.075 ≈ 22.6 true → 20/22.6 = 0.885). Nudged marginally up from the prior 0.880, and the interval marginally tightened, because a further 10 days of closed surveillance produced no late-surfacing case. Implied true cases ≈ **23** (90% 21–28).

**Adopted Uganda deaths: `reporting_rate` median 0.700** (factor 1.43), 50% [0.635, 0.790], 90% [0.530, 0.910].
Centred slightly above the documented 2/3 = 0.667 because that single probable death is the only documented gap and non-trauma-death swabbing is a strong safety net, while the 90% interval keeps room for one further unrecognised death (0.50 = 2/4) and for 2/3 being essentially the whole story at n = 3 granularity. Implied true deaths ≈ **2.9** (90% 2.2–3.8). Implied Uganda true CFR = 2.86/22.6 = **12.7%**, consistent with WHO's 14.3% including the probable. `reporting_rate = 1.0` is deliberately not used for either metric.

## 6. Why the four (country × metric) answers differ

| | cases | deaths | why |
|---|---|---|---|
| **DRC** | 0.370 | 0.690 | Deaths are actively hunted (SDB teams, post-mortem swabbing at 68% of Ituri death alerts, complete morgue swabbing in North Kivu, ~79–102 community deaths validated as suspects per day) and ~28% of confirmed deaths occur inside designated centres with a further ~22% in non-designated facilities, where capture is good; cases require a living person to present *and* be tested in a system that confirms 89 cases from 1 318 alerts and 326 analysed samples, with 68–85% of cases arising outside known contact chains, 2 973 listed contacts unseen and **~40% of new confirmations arriving only as corpses**. |
| **Uganda** | 0.885 | 0.700 | Near-exhaustive case-finding (0.81% positivity, 98.3% alert verification, 98.8% contact completion, non-trauma-death swabbing) makes case capture good; the one documented ascertainment failure was a **death** never laboratory-confirmed, and with only 3 true deaths that single miss dominates the ratio. |
| **DRC vs Uganda** | ~2.4× worse | ~1.01× worse | DRC's case gap is driven by scale, insecurity, refusal of post-mortem swabbing and rationed testing; Uganda's by small numbers and one probable case. The two death estimates are nearly equal for opposite reasons — DRC misses many deaths out of a large base, Uganda misses one out of three. |

## 7. Main uncertainties

1. **The expected-true-CFR benchmark dominates the DRC case estimate.** It is *not* an external literature value — nothing of that kind exists in this repo (WHO states only that this is the largest BDBV outbreak on record, without CFRs for the two prior ones). It is built from in-repo best-ascertainment observations (Uganda 10.0%/14.3%; INSP in-hospital 24.4%; Bunia 25.1%; Ituri frontline providers 30.7%; North Kivu intra-CTE 39%). Every DRC anchor over-estimates the true CFR and Uganda's under-estimates it for DRC care conditions, so the adopted 0.19–0.33 band brackets them rather than resolving them. **Labelled uncertain.**
2. **The community share of confirmed deaths reversed direction.** It fell to 51.1% in the week to 1 August and has rebounded to ~69% over 3–5 August (Ituri 72.5%). Daily counts are small (29–52 deaths) and INSP repeats that recent fluctuations must be read with caution because of notification delays and progressive consolidation. The prior round's improvement was therefore largely transient, and this round's may be too.
3. **The measured improvement in swab coverage rests on a shrinking reporting base.** Ituri's burial pillar reported from only 13–15 of 32 health zones (40.6–46.8%) on 3–4 August and **10 of 29 (34%) on 7 August**. If the reporting zones are the better-performing ones, the true provincial swab coverage is below 68% and DRC death underreporting is worse than stated.
4. **WHO's "≈30% of community deaths occur in non-designated health facilities" is a single, stated-once figure** (week to 26 July) and it moves the Ituri death ascertainment by ~5 points (0.683 → 0.734). If it is wrong or no longer applies, DRC death underreporting is worse than stated.
5. **Alert investigation deteriorated while contact follow-up improved,** and the two point in opposite directions. Ituri investigated only 49.0% of its alerts within 24 h on 4 August, INSP's own 6 August challenge cites 27.8%, and only 68.8% of validated suspected cases were investigated on 7 August; meanwhile national contact follow-up rose to 83.4% and INSP quietly lowered its stated operational threshold from 95% to 85%.
6. **Backfill vs permanent undercount cannot be cleanly separated.** WHO attributes the anchor week's lower increases to the *absence* of batch reconciliation, and INSP's "figures liable to change" footnote applies at the anchor. Some of what is counted here as never-captured may yet surface, biasing these estimates toward *over*-stating the permanent undercount.
7. **Geographic extension keeps degrading ascertainment.** Two new health zones on 5 August (Gombari in Haut-Uélé, Bafwasende in Tshopo) took the outbreak to 53 of 140; Haut-Uélé has no standardised CTE in any affected zone, 50.1% contact follow-up and zero point-of-entry alerts since the outbreak began; Tshopo transmitted nothing at all on 7 August. If these grow, DRC ascertainment falls below these estimates.
8. **Uganda is not, strictly, a currently affected country.** Its outbreak was declared over on 28 July 2026 and `spread_summary` marks it `ended`; it is retained only for comparability with the previous two rounds and is flagged as such. Its estimate rests on n = 20 cases / 3 deaths — the death reporting rate is a 2-of-3 ratio, so one additional or subtracted event moves it by ~0.2 — and its dashboard is frozen with an internal 604-vs-804 alert discrepancy.
9. **Internal inconsistencies at the anchor** were used only as evidence of data quality, never in arithmetic: the 6 August report announces 15 new confirmed deaths on its cover and 42 in its key messages, and gives an alert-verification rate of 93.8% against an alert-investigation rate of 27.8%; the 5 August report gives 1 851 deaths in one table and 1 850 in two others, and denies any geographic extension while its own highlights report two new health zones; the 3 August community-death count is 30 of 44 in the highlights and 28 of 44 in the analysis; the 4 August narrative gives 71.2% alert investigation where its table computes 65.6%; the Ituri frontline-provider table was explicitly not updated on 4 August (140 documented vs 134 announced); Africa CDC carried forward the contact denominator on 6 August for want of an updated value. The processed CSV's 2026-08-06 row is a parsing failure and its 2026-08-05 row is missing cases/deaths — both excluded.
10. **No BDBV vaccine exists in this outbreak** (only the EBO-PEP and PARTNERS trials, enrolling 41 and 60 participants in Ituri as of 5 August, with **no vaccination data reported at all for the epicentre**), so no vaccine-driven mild-breakthrough correction was applied.

## 8. Change from the prior round (2026-08-04)

| country / metric | prior median | this round | net direction and why |
|---|---|---|---|
| DRC deaths | 0.680 | **0.690** | ↑ slightly. Two large, nearly cancelling moves: post-mortem swab coverage of Ituri death alerts rose 53.2% → **68.2%** and national contact follow-up 79.2% → 83.4% (both ↑), while the community share of confirmed deaths rebounded 51.1% → **69.0%** and Ituri alert investigation fell to 49–62% with burial-pillar reporting completeness down to 34–47% of health zones (both ↓). The stratified model gives 0.711 (vs 0.693 last round); tempered to 0.690. Interval widened at the top (hi90 0.820 → 0.840) to reflect the swab gain, unchanged at the bottom. |
| DRC cases | 0.380 | **0.370** | ↓ slightly. C1 is unchanged at 0.379 (r_D up 0.680→0.690 offsetting CFR_obs up 44.90%→45.52%, same 0.25 benchmark), but **C4 deteriorated sharply**: the share of new confirmations entering the register only as a post-mortem-confirmed community death rose 23.9% → **39.8%**. C2 improved modestly (contact follow-up), C3 flat (Ituri positivity plateaued at 21–37% on flat volumes), C6 offers less help than last week (WHO: no large batch reconciliation this period). |
| Uganda cases | 0.880 | **0.885** | ↑ marginally, interval tightened: a further 10 days elapsed with the count closed, the dashboard frozen and no re-introduction anywhere in the repo. |
| Uganda deaths | 0.700 | **0.700** | unchanged: still anchored on the single permanently unconfirmed probable death (2/3), with the interval marginally tightened (0.630–0.790 → 0.635–0.790; 0.520–0.910 → 0.530–0.910). |
| DRC anchor | 2 Aug (3 802 / 1 707) | **7 Aug (4 209 / 1 916)** | +407 cases and +209 deaths in five reporting days; CFR 44.90% → 45.52%; affected health zones 51 → 53 of 140. |

## 9. Self-check performed

- All 12 rows: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. ✔ (no row uses `reporting_rate` = 1.0)
- Cross-quantity coherence per (country, metric), median and both bounds:
  - **DRC cases:** 1 − 0.370 = 0.630 ✔; 1/0.370 = 2.703 → 2.70 ✔; 1/0.440 = 2.273 → 2.27 ✔ (= factor lo50, the upper tail of the rate being the lower tail of the factor); 1/0.310 = 3.226 → 3.23 ✔; 1/0.555 = 1.802 → 1.80 ✔; 1/0.235 = 4.255 → 4.26 ✔; 1−0.440 = 0.560 ✔; 1−0.310 = 0.690 ✔; 1−0.555 = 0.445 ✔; 1−0.235 = 0.765 ✔.
  - **DRC deaths:** 1 − 0.690 = 0.310 ✔; 1/0.690 = 1.449 → 1.45 ✔; 1/0.755 = 1.325 → 1.32 ✔; 1/0.625 = 1.600 → 1.60 ✔; 1/0.840 = 1.190 → 1.19 ✔; 1/0.500 = 2.000 ✔; 1−0.755 = 0.245 ✔; 1−0.625 = 0.375 ✔; 1−0.840 = 0.160 ✔; 1−0.500 = 0.500 ✔.
  - **Uganda cases:** 1 − 0.885 = 0.115 ✔; 1/0.885 = 1.130 → 1.13 ✔; 1/0.935 = 1.070 → 1.07 ✔; 1/0.830 = 1.205 → 1.20 ✔; 1/0.975 = 1.026 → 1.03 ✔; 1/0.720 = 1.389 → 1.39 ✔; 1−0.935 = 0.065 ✔; 1−0.830 = 0.170 ✔; 1−0.975 = 0.025 ✔; 1−0.720 = 0.280 ✔.
  - **Uganda deaths:** 1 − 0.700 = 0.300 ✔; 1/0.700 = 1.429 → 1.43 ✔; 1/0.790 = 1.266 → 1.27 ✔; 1/0.635 = 1.575 → 1.57 ✔; 1/0.910 = 1.099 → 1.10 ✔; 1/0.530 = 1.887 → 1.89 ✔; 1−0.790 = 0.210 ✔; 1−0.635 = 0.365 ✔; 1−0.910 = 0.090 ✔; 1−0.530 = 0.470 ✔.
- Tail direction carried through consistently: the upper tail of `reporting_rate` is the lower tail of `underreporting_rate` and `underreporting_factor`. ✔
- `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on every row. ✔
- Per-country and per-metric differences justified from the data (section 6). ✔
- 6 rows per country, 12 total; header exactly `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; no `horizon` / `days_from_anchor` columns; rates to 3 dp, factors to 2 dp; schema identical to `forecasts/underreporting/2026-08-04.csv` and `2026-07-28.csv`. ✔
- Every figure traceable to a file listed in section 1; no external, remembered or outside numbers used; the one applied benchmark (expected true CFR 0.19–0.33) is labelled as repo-derived and uncertain. ✔
