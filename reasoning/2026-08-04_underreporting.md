# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DRC + Uganda)

`forecast_date` = **2026-08-04** (run context; no clock available).

Estimand: **present-state permanent undercount** — how far *reported confirmed* counts fall short of the *true* totals as of the anchor. This is **not** a +1..+4-week forecast of counts, regime or spillover, and it is **not** late-reporting backfill: the target is cases/deaths that will **never** enter the confirmed count (bodies buried unswabbed, mild cases never tested, deaths never alerted), not counts still sitting in the DHIS2 harmonisation pipeline.

Companion prior: `reasoning/2026-07-28_underreporting.md` + `forecasts/underreporting/2026-07-28.csv` (anchors 25 / 21 July). Read and used as a prior, **not copied**; all four medians moved, and section 8 documents why.

---

## 1. Sources actually read this run (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC confirmed case/death/recovered daily series to **2026-08-02** (3 802 / 1 707 / 727) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INRB-UMIE/BDBV2026-Data → **INSP SitRep n°080 of 02-08-2026** (`insp.cd/sitrep-n080-mve-b_02-08-2026`); GitHub series latest 2026-08-01, 2 Aug via INSP fallback |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot rows for 2026-07-21 **and 2026-07-28**: 20 cases, 2 deaths, 18 recoveries, 15 imported / 5 local, 604 alerts / 594 verified, 831 contacts listed / 821 completed, 0 active contacts, 0 admissions, 2 482 tested |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda confirmed case series flat at 20 from 2026-06-21 to 2026-07-28 (0 new cases on every day) |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Dashboard as-of **2026-07-28**, "Updated 7 days ago", `latest_total_persons_tested` 2 482 |
| `data/processed/outdated_INSP_reports.csv` | Report supersession churn (3 superseded SitReps) |
| `data/context-summaries/context_summary.json` | Harmonisation/backfill (line 3477); point-of-entry & body-interception (4310); laboratory throughput and positivity (5870); alert detection & investigation (5361); contact tracing (3981); Haut-Uele surveillance (17277); South Kivu (15236); Uganda contact-tracing discrepancies (11274); community-death share & CFR (16899); apparent-interruption caution (16111); cases outside known chains (16928); Tshopo body-handling mistrust (17944) |
| `data/spread-summaries/spread_summary.json` | Provincial totals at the anchor: Ituri (1136), North Kivu (3655), Haut-Uélé (9821), Tshopo (10051), South Kivu (5588); **Uganda country record (2637), status `ended`**; France (9390) and Germany (10984) exclusions |
| `data/npi-summaries/npi_summary.json` | Safe-and-dignified-burial / post-mortem swab counts per death alert to 2 Aug (line 1493); Haut-Uele SDB integrated into IPC/WASH only on 2 Aug (11231); Uganda alert management & non-trauma-death surveillance (7774) |
| `data/pharma-summaries/pharma_summary.json` | Admissions / deaths-in-care / recoveries / abscondments to 2 Aug, North Kivu intra-CTE mortality, Ituri frontline-provider outcomes (line 1285) |

**Reconciliation of sources on matching dates (WHO / INSP authoritative over Africa CDC).** WHO's crude CFR among confirmed cases reproduces the INSP series exactly on every matching date:
- 5 Jul 32.1% vs INSP 521/1 624 = **32.08%**
- 12 Jul 36.6% vs 719/1 963 = **36.63%**
- 19 Jul 39.9% vs 967/2 423 = **39.91%**
- 26 Jul **44.1%** vs 1 437/3 262 = **44.05%**

WHO and INSP therefore agree. Africa CDC's own note ("its case fatality ratio is calculated on daily cases and deaths and therefore underestimates the true ratio") is the stated reason to prefer INSP/WHO where it differs. Provincial totals from `spread_summary` reconcile to the national CSV at the anchor: Ituri 3 317 + North Kivu 414 + Haut-Uélé 61 + Tshopo 7 + South Kivu 3 = **3 802** ✔; deaths 1 382 + 285 + 34 + 5 + 1 = **1 707** ✔.

**Column-label correction (resolves prior uncertainty #7).** The processed column `national_suspected_cases_under_investigation` is mislabelled: its values are the **national contact-follow-up numerator**. 12 010 (25 Jul) = Africa CDC's "12 010 of 15 440 contacts seen"; 13 882 (27 Jul) = "13 882 of 17 588"; 13 988 (1 Aug) = "13 988 of 17 472"; 14 466 (2 Aug) = "14 466 of 18 276". Used accordingly this run.

## 2. Frame

**Countries included**
- **DRC** — active transmission. Ituri, North Kivu and Haut-Uélé records all `status: active` with `last_confirmed_case_date: 2026-08-02`; Tshopo active (last case 29 Jul); South Kivu residual. Lubero (North Kivu) became the **51st affected health zone of 140** with a first confirmed case (a death) on 2 August.
- **Uganda** — included per task framing, but with an honest and material status change since the prior round: Africa CDC executive brief No. 71 records that **Uganda's Ministry of Health declared the outbreak over on 28 July 2026**, and `spread_summary`'s Uganda record is now `status: "ended"` (last confirmed case 21 June 2026, 42-day countdown from 16 July completed). Uganda's estimate therefore applies to a **final, closed cumulative count** (20 confirmed cases / 2 confirmed deaths) — a retrospective ascertainment estimate, not a nowcast of ongoing transmission. Any later Ugandan case would be a re-introduction.

**Countries excluded** (single imported / medevac-only, no local transmission — noted as instructed):
- **France** — one imported confirmed case (ALIMA intensive-care physician, symptom onset in flight, confirmed 24 Jun); record `status: silent`, no secondary transmission.
- **Germany** — one US humanitarian worker medically evacuated from Bunia to the Frankfurt University Hospital high-level isolation unit; WHO presents it as illustrating occupational risk, with no local transmission and Germany absent from WHO's country summary table.
- **Kenya, South Sudan, Italy, Tshuapa (DRC)** — preparedness only / single investigated suspect (the Tshuapa sample referred to Tshopo on 22 Jul was negative).

**Anchors** (as-of date of the latest reliable reported counts)
- **DRC: 2026-08-02** — 3 802 cumulative confirmed cases, **1 707** confirmed deaths, 727 recovered (INSP SitRep n°080). Crude national CFR = 1 707/3 802 = **44.90%**.
- **Uganda: 2026-07-28** — 20 confirmed cases, 2 confirmed deaths (MoH dashboard as-of 28 July; unchanged since 21 June). Same day as the end-of-outbreak declaration, so this is the final count.

No `+1..+4` horizons and no `horizon`/`days_from_anchor` columns: the estimate is for the present state at the anchor.

---

## 3. DRC — deaths

Mechanism: a death enters the confirmed count only if (a) it occurs in a designated treatment/transit centre in an already-confirmed patient, or (b) it is alerted, reached by a burial team, **post-mortem swabbed**, and the swab is positive and reported.

### Signal D1 — where confirmed deaths occur (the pool at risk of being missed), and its decisive refinement

National daily split of confirmed deaths into community deaths (positive post-mortem swab) vs deaths inside treatment centres, from INSP via `context_summary`:

| Reporting day | community | total confirmed deaths | share |
|---|---|---|---|
| 26 Jul | 18 | 32 | 56.3% |
| 27 Jul | 21 | 50 | 42.0% |
| 30 Jul | 11 | 24 | 45.8% |
| 31 Jul | 20 | 34 | 58.8% |
| 1 Aug | 20 | 36 | 55.6% |
| **26 Jul – 1 Aug** | **90** | **176** | **51.1%** |

For comparison, WHO's 20–26 July window gives 186 of 296 (**62.8%**) and the prior round's 20–25 July INSP window gave 168/264 (63.6%). The community share of confirmed deaths has therefore **fallen by ~12 points** in the most recent week. On 2 Aug Ituri reported 14 of 23 (60.9%) community deaths and North Kivu 209 of its 285 cumulative deaths (73.3%).

**Decisive refinement (new this round).** WHO states explicitly, for the week to 26 July, that "operationally, community deaths include all deaths occurring outside designated treatment facilities even though **approximately 30% of them occur in non-designated health facilities rather than in the community**". This is corroborated by North Kivu's burial pillar (67% of deaths notified on 20 July occurred in health facilities, 89.4% on 21 July) — internally consistent with North Kivu's 73.3% "community" death share only if most of those are facility deaths. A body in a health facility or morgue is far more likely to be alerted and swabbed than a body in a household, so the pool genuinely at risk of being missed is **0.70 × 51.1% ≈ 36%** of confirmed deaths, not 51%.

Adopted confirmed-death composition (recent): designated treatment centre **0.489**, non-designated health facility **0.153**, household/community **0.357**.

### Signal D2 — post-mortem swab coverage of death alerts (Ituri burial pillar)

| Date | death alerts | burials done | swabs | swabs/alerts |
|---|---|---|---|---|
| 22 Jul | 75 | 68 (91%) | 43 | 57.3% |
| 23 Jul | 89 | 71 (80%) | 49 | 55.1% |
| 25 Jul | 65 | 50 | 40 | 61.5% |
| 26 Jul | 78 (67 + 11 carried) | 61 (78%) | 47 (38 community, 9 facility) | 60.3% |
| 30 Jul | 96 (72 + 24 carried) | 54 (56%), 12 failed, 31 postponed | 42 (30 community, 12 facility) | 43.8% |
| 1 Aug | 71 | 48 | 34 (17 in ETC) | 47.9% |
| 2 Aug | 99 | 81 (82%) | 60 (26 in ETC) | 60.6% |

Recent window 26 Jul – 2 Aug: (47+42+34+60)/(78+96+71+99) = **183/344 = 53.2%**. Whole 22 Jul – 2 Aug window: 315/573 = **55.0%** (prior round adopted 0.58, so coverage has slipped slightly).

30 July is the only day with a clean stratified denominator (alerts = 47 community/household + 14 health facility + 8 ETC): **community swabs 30/47 = 63.8%** and **facility swabs 12/14 = 85.7%**. Cumulative burial completion is stable: 2 192/2 708 (26 Jul) = 80.9%, 2 496/3 061 (30 Jul) = 81.5%, **2 629/3 247 (1 Aug) = 81.0%**.

Adopted: `P(swab | community death alert)` ≈ **0.60**; `P(swab | facility death alert)` ≈ **0.85**.

Coverage caveat that keeps the interval wide: the burial pillar reported from only **13 of Ituri's 32 health zones (40.6%) on 26 Jul and 1 Aug, and 16 of 32 on 2 Aug** — the ratio is internally consistent but the pillar sees under half the province.

### Signal D3 — deaths that never generate an alert

- Burial-pillar **alert reporting rate of 40% (11 of 25)** in Ituri, 15 July.
- Mongbwalu retrospective (18 May): 57 hospital deaths on record for 1 Apr–14 May, plus **45 community deaths surfaced by nurses that had never been notified** → ~44% invisible at outbreak start; detection itself delayed ~6 weeks.
- Refusals of post-mortem swabbing and **insecurity targeting the burial teams** (attack at the Muchanga bridge, paralysis of activities at Nyankunde) are INSP's first-ranked challenges in every report to 2 August, with INSP's own stated impact "delayed confirmation, **under-estimation of cases**". Nine refusals on 2 Aug (Nia-Nia 5, Mandima 2, Bunia 1, Nyankunde 1); two on 1 Aug "linked to disbelief in the disease".
- Bodies still leaving control points unswabbed episodically (0% swabbed in Ituri on 24 Jul; 100% on 22, 23, 25 Jul, 31 Jul and 2 Aug) — small volumes now.
- Counterweight: the system is actively hunting community deaths. On 2 Aug, **123 of 275 validated suspected cases were community deaths**; 131 on 31 Jul, 94 on 30 Jul, 108 on 27 Jul. That is 5–10× the number of *confirmed* community deaths per day, i.e. a broad, low-yield sweep of deaths rather than a narrow one.

Adopted `P(alert raised & reached | true household Ebola death)` ≈ **0.85** in Ituri (90% range 0.70–0.95).

### Combining (DRC deaths) — arithmetic

Let strata be ETC (`e`), non-designated facility (`f`), household (`c`) with true shares summing to 1, stratum ascertainments `a_e = 0.98` (small loss to pre-diagnosis abscondment: 2–4 escapes/day among 106–158 exits/day, 30 Jul – 2 Aug), `a_f = 0.85`, `a_c = 0.85 × 0.60 = 0.51`. Observed confirmed share of stratum *i* is `a_i x_i / S` with `S = Σ a_j x_j` the overall ascertainment. Then `x_i = (observed_i / a_i) · S` and `Σ x_i = 1` gives `S = 1 / Σ (observed_i / a_i)`.

Ituri:
- `0.489/0.98 = 0.4990`
- `0.153/0.85 = 0.1800`
- `0.357/0.51 = 0.7000`
- sum = 1.3790 → **S = 1/1.3790 = 0.725**

Sensitivity of the same formula to the two contested inputs:

| community share of confirmed deaths | with WHO 30% facility split | without the split |
|---|---|---|
| 51.1% (26 Jul–1 Aug) | 0.725 | 0.664 |
| 62.8% (WHO 20–26 Jul) | 0.683 | 0.619 |

Mid-point ≈ 0.67; adopted **a_Ituri = 0.68**.

North Kivu, same formula with province-specific inputs (confirmed community share 0.733; its burial pillar puts ~70% of notified deaths in health facilities → f = 0.513, household = 0.220, ETC = 0.267; `a_e = 0.98`, `a_f = 0.93` from near-complete morgue swabbing — 24 of 26 on 23 Jun, 28 of 29 on 4 Jul, all 27 on 5 Jul — and `a_c = 0.65`):
`0.267/0.98 = 0.2724`; `0.513/0.93 = 0.5516`; `0.220/0.65 = 0.3385`; sum 1.1625 → **S = 0.860**, discounted to **0.85** for the province's retrospective churn (+14 deaths at Katwa on 2 Aug; +11 on 27 Jul; −2 on 26 Jul), 915 contacts never seen, 152 lost to follow-up and reporting completeness of only 25 of 34 health zones (73.5%).

Haut-Uélé: weakest surveillance nationally — **no alert-management slide at all on 1 and 2 August** (indicators "not available", excluded from the national alert total), contact follow-up frozen at 66.7% (375 of 562) for three consecutive days, case-management tables identical to the previous day's, patient movement not balancing (45 expected vs 31 reported), **only 1 of 13 planned laboratories operational**, four samples analysed on 2 Aug, an escaped case recovered at Pawa, SDB only just "integrated into the IPC/WASH pillar" (2 Aug), all first cases detected post-mortem, and cumulative deaths raised retrospectively 30 → 34. Adopted **0.40** (prior round 0.35; nudged up for 100% alert investigation on 30–31 Jul and the start of provincial testing).

Tshopo: 20 alerts yielded 4 samples on 30 Jul (20%), contact follow-up blocked at 0% in Kabondo, a body forcibly removed from the Makiso-Kisangani morgue with no documented follow-up, no deck transmitted on 2 Aug. Adopted **0.55**. South Kivu: all alerts investigated within 24 h on 1–2 Aug, all 55 contacts seen, 94% of samples analysed within a day. Adopted **0.80**.

| Province | reported deaths R | ascertainment a | implied true T = R/a |
|---|---|---|---|
| Ituri | 1 382 | 0.68 | 2 032 |
| North Kivu | 285 | 0.85 | 335 |
| Haut-Uélé | 34 | 0.40 | 85 |
| Tshopo | 5 | 0.55 | 9 |
| South Kivu | 1 | 0.80 | 1 |
| **Total** | **1 707** | — | **2 462** |

National death reporting rate = 1 707/2 462 = **0.693** → factor 1.44. Tempered to a median of **0.680** to respect the prior (0.630) and the fact that `a_Ituri` rests on assumed stratum ascertainments.

**Adopted DRC deaths: `reporting_rate` median 0.680** (factor 1.47), 50% [0.610, 0.740], 90% [0.500, 0.820].

Interval construction (same formula, stressed inputs):
- **hi90 0.820** — best case `a_c = 0.95 × 0.65 = 0.6175`, `a_f = 0.90`, `a_e = 0.98`: `0.489/0.98 + 0.153/0.90 + 0.357/0.6175 = 0.4990 + 0.1700 + 0.5781 = 1.2471` → a_Ituri = 0.802; with NK 0.92, HU 0.55: T = 1 728 + 310 + 62 + 9 + 1 = 2 110, r = 1 707/2 110 = **0.809** → hi90 set at 0.820.
- **lo90 0.500** — worst case, no facility split (all 51.1% treated as household), `a_c = 0.70 × 0.45 = 0.315`, `a_e = 0.95`: `0.511/0.315 = 1.6222`, `0.489/0.95 = 0.5147`, sum 2.1369 → a_Ituri = 0.468; with NK 0.75, HU 0.30, Tshopo 0.45: T = 2 940 + 380 + 113 + 11 + 1 = 3 445, r = **0.495** → lo90 set at 0.500.

Implied true deaths: median **2 510** (50% 2 307–2 798; 90% 2 082–3 414).

## 4. DRC — cases

### Signal C1 — apparent CFR vs a repo-derived expected CFR

Observed crude CFR among confirmed cases: 32.1% (5 Jul) → 36.6% (12 Jul) → 39.9% (19 Jul) → 44.1% (26 Jul, WHO) → **44.90% at the anchor** (1 707/3 802). WHO attributes the rise explicitly to "persistent delays in case detection, referral and access to treatment together with the continued predominance of community deaths", not to increased severity; INSP calls the high lethality "compatible with late detection of cases and **under-notification of less severe forms**". Direction: an elevated apparent CFR ⇒ the mild/moderate tail of cases is missing.

**Benchmark (labelled: in-repo derived, uncertain, not an external literature value).** No external/historical BDBV CFR band appears anywhere in this repo, so none is used. The expected-true-CFR band is built from the best-ascertained in-repo observations, each of which is itself an *upper* bound on the true CFR (because each population also misses mild cases), except Uganda which is a *lower* anchor:

| In-repo anchor | value | why it bounds the true CFR |
|---|---|---|
| **Uganda, final** | 2/20 = **10.0%** confirmed-only; 3/21 = **14.3%** with WHO's probable | Near-exhaustive case-finding: 2 482 tested for 20 cases (0.81% positivity), 594/604 alerts verified, 831 contacts with 821 completing 21 days. **Floor** (but Kampala care access is better than Ituri's, so a DRC-with-perfect-ascertainment CFR would sit above it) |
| INSP 2–4 Jul, 392 recorded deaths | in-hospital case fatality **24.4%** vs community 31.9% | in-hospital = cases that reached care |
| Bunia health zone after the 22 Jul harmonisation | **25.1%** | best-surveilled large DRC focus (provincial laboratory, contact follow-up 96.9% on 12 Jul) |
| **Ituri frontline health providers, 2 Aug** | 140 confirmed, 43 died = **30.7%** (43/114 = 37.7% of resolved) | the best-ascertained occupational cohort in DRC — screened, tested early, priority care |
| **North Kivu intra-CTE mortality, 1 Aug** | 55 deaths / 155 confirmed cases admitted = **35.5%** | deaths among confirmed cases actually admitted (against a provincial CFR of 68.8%) — direct in-repo demonstration that post-mortem detection, not virulence, drives the provincial CFR |

Adopted expected-true-CFR band **0.19–0.33, central 0.25** (prior round: 0.18–0.30 central 0.24; raised slightly because the two new anchors — frontline providers 30.7% and North Kivu intra-CTE 35.5% — sit above the old band).

Arithmetic, from `C_rep/C_true = (D_rep/D_true) × (CFR_true/CFR_obs)` with `CFR_obs = 0.44897`:
- central: `r_C = 0.680 × 0.25/0.44897 = 0.680 × 0.55684 = **0.379**` (factor 2.64)
- `CFR_true 0.29, r_D 0.740` → `0.740 × 0.64592 = 0.478`
- `CFR_true 0.22, r_D 0.610` → `0.610 × 0.49001 = 0.299`
- `CFR_true 0.33, r_D 0.820` → `0.820 × 0.73502 = 0.603`
- `CFR_true 0.19, r_D 0.500` → `0.500 × 0.42320 = 0.212`

Upper bound on the bias, for context: among **resolved** confirmed cases only (1 707 deaths, 727 recovered) apparent CFR = 1 707/2 434 = **70.1%**; this is inflated by right-censoring (recovery needs two negative controls) so the cumulative 44.90% is used as the central observed CFR, and 70.1% only as evidence that the recovering tail is badly under-captured.

### Signal C2 — cases arising outside known transmission chains (net: more missed cases)

- WHO (5 Jul): only **32.4%** of confirmed cases were detected through contact follow-up; INSP/Africa CDC (12–14 Jul): cumulatively only **15–20%** of cases are linked to a registered contact, and **0% of the 27 new Ituri confirmations on 12 July** was a listed contact. Africa CDC ranks transmission outside known chains **first** among strategic risks. No later national figure exists in the repo, so this is carried forward qualitatively.
- Contact follow-up at the anchor: **79.2% nationally (14 466 of 18 276), leaving 3 810 contacts unseen** — Ituri 82.1%, North Kivu 74.7%, Haut-Uélé 66.7%, Tshopo not reporting. Three Ituri zones hold 76.5% of the 2 062 unseen contacts (Mangala 904 unseen / 43.7% follow-up; Fataki 51.8%; Bunia 552 unseen / 61.8%), and **Kambala, Logo and Damas have cumulative confirmed cases but no contact listed at all**. In North Kivu, 915 contacts have never been seen and 152 are lost to follow-up.
- Net direction: strongly toward more missed cases; magnitude consistent with the C1 central value, not independent enough of it to move the centre.

### Signal C3 — testing rationing / positivity (net: more missed cases, but easing)

- Apparent positivity in Ituri: 51.3% on 25 Jul (the outbreak peak, 115/224) → 28.4% (26 Jul) → 42.2% (27 Jul) → 25.7% (30 Jul) → 27.1% (31 Jul) → 23.1% (1 Aug, 67/290) → **25.2% on 2 Aug (53 of 210 samples)**. North Kivu 13.6% (18/132) on 2 Aug; Haut-Uélé four samples analysed for one positive; Tshopo no specimen; South Kivu 3 positives of 296 cumulative (1.0%).
- Ituri's positivity has therefore **halved from its peak while sample volumes rose to 210–290/day** — a genuine broadening of testing relative to cases, and the single clearest reason this round's case reporting rate is above the prior's.
- Still rationed, though: confirmatory testing reaches only validated suspected cases. Funnel on 2 Aug: **1 265 alerts (1 241 new) → 1 164 investigated within 24 h (92.0%) → 275 validated suspected (152 live + 123 community deaths) → 58 new confirmations**. Ituri investigated only 433 of its 531 alerts (81.5%). "Installation of proximity laboratories" (now Rwampara, Fataki, Bambu-mine, Boga, Mambasa) remains a ranked INSP challenge with stated impact "**long confirmation delays and undetected transmission**".
- Uganda's contrast: 0.81% positivity — roughly 30× more testing per case.

### Signal C4 — cases entering the count only at death (net: living cases missed, but improving)

National community deaths confirmed by post-mortem swab, 26 Jul – 1 Aug = 90, against new confirmations on the same reporting days (62 + 98 + 73 + 69 + 74 = 376) ⇒ **23.9% of newly confirmed cases entered the register only as a corpse**, down from ≈31.5% over 24 Jun – 19 Jul. On 2 Aug, 14 of Ituri's 23 confirmed deaths were community deaths confirmed post-mortem. A system in which about a quarter of case ascertainment still happens at death cannot be capturing survivors well — but the direction of travel is favourable.

### Signal C5 — care-seeking and access barriers (net: more missed cases)

Two treatment centres burned (Rwampara, Mongbwalu; 18 suspected cases escaped); arson at CTE Kitatumba; SDB volunteer stoned; Red Cross burial team assaulted (5 injured); burial team attacked at Nyamurongo (2 seriously injured); insecurity paralysing Nyankunde and the Muchanga bridge attack still INSP's first-ranked challenge on 2 Aug; refusals "linked to disbelief in the disease" (Mandima, 1 Aug); an escaped case recovered at Pawa (2 Aug); eleven confirmed cases once found managed in private facilities; Tshopo mistrust over body handling. Abscondments have fallen to **2–4/day** (2 on 30 Jul, 2 on 31 Jul, 4 on 1 Aug, 2 on 2 Aug) out of 106–158 daily exits, from 4–9/day in mid-July — a modest improvement. Bed occupancy has eased nationally (65.7% on 1 Aug) but North Kivu remains at 128–143%.

### Signal C6 — count harmonisation / backfill (direction: reduces the *permanent* undercount)

- The 22 July integration of the harmonised Ituri and North Kivu databases raised cumulative cases 2 536 → **2 905** (+369) and deaths 1 033 → **1 269** (+236) in one day.
- WHO quantifies the effect for the week to 26 July: of the **839 additional confirmed cases and 470 additional confirmed deaths reported since 19 July, 272 cases and 174 deaths were identified through retrospective data reconciliation (batch reporting)** and do not represent new events in the period.
- Continuing retrospective additions: North Kivu deaths −2 (26 Jul), +11 (27 Jul), and on **2 Aug +6 cases/+14 deaths at Katwa and −1 case/+2 deaths at Butembo**, so North Kivu's cumulative deaths advanced 23 units against only 14 deaths in 24 h (nine retrospective); Haut-Uélé's seven pending deaths integrated on 30 Jul and cumulative deaths raised 30 → **34** on 2 Aug.
- **Treatment:** this is *backfill*, not permanent undercount, and the anchor counts already contain it — so it **reduces** the estimated permanent undercount (a large slice of what would otherwise have been "missing" has now been captured). Residual pipeline items excluded from the estimand by construction: Tshopo's Wanie-Rukula case (confirmed 29 Jul, held out of cumulative totals pending harmonisation), the 58-vs-54 discrepancy between the 2 Aug narrative and the CSV delta, and the Ituri frontline-provider cumulative that fell 142 → 140 in breach of INSP's non-regression rule.

### Combining (DRC cases)

Central: `r_C = r_D(0.680) × CFR_true(0.25) / CFR_obs(0.44897) = **0.379**`, corroborated in direction by C2–C5 (all point the same way; none is quantitatively independent enough to move the centre) and tempered upward relative to the prior by C3 (positivity halved), C4 (post-mortem share 31.5% → 23.9%) and C6 (large batch reconciliation already absorbed).

**Adopted DRC cases: `reporting_rate` median 0.380** (factor 2.63), 50% [0.320, 0.450], 90% [0.240, 0.570].

Quantiles are the joint spread of `CFR_true ∈ [0.22, 0.29]` (50%) / `[0.19, 0.33]` (90%) and `r_D ∈ [0.610, 0.740]` / `[0.500, 0.820]`, damped inward from the extreme corners (0.212–0.603) because the two are **not independent** — both are driven by the same community-death and late-detection dynamics, so the corners double-count.

Implied true cases: median **10 005** (50% 8 449–11 881; 90% 6 670–15 842). Implied true CFR = 2 510/10 005 = **25.1%**, consistent with the adopted benchmark by construction.

## 5. Uganda — cases and deaths

**Direct in-repo arithmetic anchor.** WHO's reconciled Ugandan total (external situation report 11, data as of 26 July) is **21 cases (20 confirmed + 1 probable) and 3 deaths (2 confirmed + 1 probable), case fatality 14.3%**, repeated from 30 May through 26 July. Now that the outbreak has been **declared over (28 July 2026)**, that gap is permanent: the confirmed-only metric misses, by WHO's own count, exactly one case and one death (the same individual):
- cases: 20/21 = **0.952** → factor 1.05
- deaths: 2/3 = **0.667** → factor 1.50

The asymmetry is mechanical, not an artefact: a death without a specimen can never be laboratory-confirmed, and with a denominator of only 3 deaths that single unswabbed death costs a third of the count, whereas the same individual costs only 1/21 of the case count.

**Signals raising the Ugandan reporting rate (both metrics)**
- Testing intensity: 1 787 samples for 20 cases by 2 Jul (1.2% positivity), 2 242 by 13 Jul (0.89%), **2 482 by 21 and 28 Jul (20/2 482 = 0.81%)** — the opposite of DRC's rationing. Four laboratories including mobile labs at Bwera and Arua keeping turnaround <24 h.
- Alert handling: **594 of 604 alerts verified = 98.3%** (MoH dashboard, as-of 28 Jul).
- Contacts: 831 listed, **821 (98.8%) completed 21 days**, 0 under active follow-up from 13 July, **no new linked case detected among them**.
- **Enhanced mortality surveillance including swabbing of non-trauma deaths** in high-risk border districts and the Kampala Metropolitan Area (WHO, 21 Jun / 5, 12, 19 Jul) — a direct mechanism against missed deaths.
- All suspected cases reclassified after investigation, so the residual pipeline is empty; outcomes fully resolved (18 recoveries + 2 deaths = 20; 0 admissions), and the **entire 42-day countdown elapsed with no further case or death**, which the prior round could not yet observe.

**Signals lowering it**
- Non-specific early presentation: the second confirmed case was **treated for suspected malaria** before deterioration.
- Four to five health-worker infections imply unrecognised infectious exposure before the first case was recognised.
- Mild/paucisymptomatic infections among the 831 contacts would not have been swabbed unless symptomatic — and "under-notification of less severe forms" is exactly the dominant missing pool in DRC.
- **Source disagreement on alert verification:** `npi_summary` records "a cumulative **804** alerts notified, of which 594 verified, as of 17 June 2026" (73.9%), against the MoH dashboard's 604/594 (98.3%). The MoH dashboard is the more authoritative source on the matching final date and is used, but the discrepancy widens the interval.
- **The dashboard counters are frozen:** alerts (604/594), contacts (831/821), travellers (2 105/1 714) and tests (2 482) are identical on the 21 July and 28 July rows, and the metadata records "Updated 7 days ago". The final tally is credible because the outbreak is closed, but the snapshot is stale.

**Adopted Uganda cases: `reporting_rate` median 0.880** (factor 1.14), 50% [0.820, 0.930], 90% [0.710, 0.970].
Derivation: 0.952 from the WHO reconciliation, discounted ~8% for the unsampled mild tail among 831 monitored contacts (21 × 1.09 ≈ 22.9 true → 20/22.9 = 0.87). Nudged up from the prior's 0.860 because the count is now final and the whole countdown passed silently. Implied true cases ≈ **23** (90% 21–28).

**Adopted Uganda deaths: `reporting_rate` median 0.700** (factor 1.43), 50% [0.630, 0.790], 90% [0.520, 0.910].
Centred slightly above the documented 2/3 = 0.667 because that single probable death is the only documented gap and non-trauma-death swabbing is a strong safety net, while the 90% interval keeps room for one further unrecognised death (0.50 = 2/4) and for 2/3 being essentially the whole story at n = 3 granularity (0.91). Implied true deaths ≈ **3** (90% 2–4). Implied Uganda true CFR = 2.86/22.9 = **12.5%**, consistent with WHO's 14.3% including the probable. `reporting_rate = 1.0` is deliberately not used for either metric.

## 6. Why the four (country × metric) answers differ

| | cases | deaths | why |
|---|---|---|---|
| **DRC** | 0.380 | 0.680 | Deaths are actively hunted (SDB teams, post-mortem swabbing, morgue alerts, 123 community deaths validated as suspects on 2 Aug alone) and ~49% of confirmed deaths occur inside designated centres with a further ~15% in non-designated facilities, where capture is good; cases require a living person to present *and* be tested in a system that confirms 58 cases from 1 265 alerts, with 68–85% of cases arising outside known contact chains and 3 810 listed contacts unseen at the anchor. |
| **Uganda** | 0.880 | 0.700 | Near-exhaustive case-finding (0.81% positivity, 98.3% alert verification, 98.8% contact completion, non-trauma-death swabbing) makes case capture good; the one documented ascertainment failure was a **death** never laboratory-confirmed, and with only 3 true deaths that single miss dominates the ratio. |
| **DRC vs Uganda** | ~2.3× worse | ~1.03× worse | DRC's case gap is driven by scale, insecurity, refusal of post-mortem swabbing and rationed testing; Uganda's by small numbers and one probable case. The two death estimates are nearly equal for opposite reasons — DRC misses many deaths out of a large base, Uganda misses one out of three. |

## 7. Main uncertainties

1. **The expected-true-CFR benchmark dominates the DRC case estimate.** It is *not* an external literature value — nothing of that kind exists in this repo. It is built from in-repo best-ascertainment observations (Uganda 10.0%/14.3%; INSP in-hospital 24.4%; Bunia 25.1%; Ituri frontline providers 30.7%; North Kivu intra-CTE 35.5%). Every DRC anchor is itself an over-estimate of the true CFR, and Uganda's is an under-estimate for DRC care conditions, so the adopted 0.19–0.33 band brackets them rather than resolving them. Labelled uncertain.
2. **WHO's "≈30% of community deaths occur in non-designated health facilities" is a single, stated-once figure** and it moves the DRC death estimate by ~6 points of reporting rate (0.664 → 0.725 for Ituri). If it is wrong, or if it does not apply outside the week to 26 July, DRC death underreporting is worse than stated.
3. **The one-week drop in the community share of confirmed deaths (63% → 51%) may be noise or composition, not improvement.** Daily counts are small (24–50 deaths) and INSP repeats that recent fluctuations must be read with caution because of notification delays and progressive consolidation. This is the second-largest driver of the change from the prior round.
4. **Swab-coverage-of-death-alerts is Ituri-only** (burial pillar) and reported from only 13–16 of the province's 32 health zones; the household alert-capture factor (0.85) is judgemental, anchored on the 40% alert reporting rate of 15 July, the 44% previously-unnotified community deaths of the Mongbwalu retrospective, and the standing insecurity/refusal challenges.
5. **Backfill vs permanent undercount cannot be cleanly separated.** WHO's own figure — 272 of 839 cases and 174 of 470 deaths in the week to 26 July from retrospective reconciliation — shows the pipeline still discharging large corrections, and INSP's "figures liable to change" footnote applies at the anchor (North Kivu ±23 deaths and Haut-Uélé 30→34 on 2 August alone). Some of what is counted here as never-captured may yet surface, biasing these estimates toward *over*-stating the permanent undercount.
6. **Geographic extension is still degrading ascertainment.** Haut-Uélé transmitted no alert-management slide on 1 or 2 August and has 1 of 13 laboratories; Tshopo transmitted no deck at all on 2 August and 4 of 19 points of control; Lubero (North Kivu) became the 51st affected health zone on 2 August. If these grow, DRC ascertainment falls below these estimates.
7. **Uganda rests on n = 20 cases / 3 deaths.** The death reporting rate is a 2-of-3 ratio; one additional or subtracted event moves it by ~0.2. Its outbreak is now **declared over**, so the estimate describes a final closed count, and its dashboard counters are frozen with an internal 604-vs-804 alert discrepancy.
8. **Internal inconsistencies at the anchor** were used only as evidence of data quality, never in arithmetic: 58 new confirmations in the 2 August narrative vs 54 in the CSV delta; the Ituri indicator slide inverting confirmed and suspected patients; the Ituri laboratory breakdown (39 + 18) not tallying with 53 positives; frontline providers 142 → 140 in breach of the non-regression rule; Haut-Uélé's patient movement (45 expected vs 31 reported); Miti-Murhesa reported at 53 days when the real interval is 52.
9. **No BDBV vaccine exists in this outbreak** (only EBO-PEP and PARTNERS trials in the pharma summary), so no vaccine-driven mild-breakthrough correction was applied.

## 8. Change from the prior round (2026-07-28)

| country / metric | prior median | this round | net direction and why |
|---|---|---|---|
| DRC deaths | 0.630 | **0.680** | ↑ better: community share of confirmed deaths fell 63.6% → 51.1%; WHO's ~30% non-designated-facility correction reallocates part of that pool to a better-ascertained stratum; North Kivu re-modelled as facility-heavy (a = 0.85 vs 0.90 assumed before, but on an explicit stratified basis); large batch reconciliation already absorbed into the anchor. Offset by Ituri swab/alert slipping 58% → 53–55% and Haut-Uélé's reporting collapse. |
| DRC cases | 0.350 | **0.380** | ↑ better: Ituri positivity halved from the 51.3% peak to 23–25% at 210–290 samples/day; post-mortem share of new confirmations 31.5% → 23.9%; abscondments 4–9/day → 2–4/day; higher `r_D`; partly offset by a slightly higher CFR benchmark (0.24 → 0.25) which by itself *raises* `r_C`. Contact follow-up (79.2%) and cases-outside-chains are unchanged and still the binding constraint. |
| Uganda cases | 0.860 | **0.880** | ↑ slightly: outbreak declared over 28 July, so the full 42-day countdown passed with no further case; the WHO 20/21 reconciliation is now final. |
| Uganda deaths | 0.700 | **0.700** | unchanged: still anchored on the single permanently unconfirmed probable death (2/3), with the interval marginally tightened (0.62–0.80 → 0.63–0.79; 0.50–0.92 → 0.52–0.91) now that the count is closed. |

## 9. Self-check performed

- All 12 rows: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. ✔ (no row uses `reporting_rate = 1.0`)
- Cross-quantity coherence per (country, metric), median and both bounds:
  - DRC cases: 1 − 0.380 = 0.620 ✔; 1/0.380 = 2.632 → 2.63 ✔; 1/0.450 = 2.222 → 2.22 ✔ (= factor lo50, the upper tail of the rate being the lower tail of the factor); 1/0.320 = 3.125 → 3.13 ✔; 1/0.570 = 1.754 → 1.75 ✔; 1/0.240 = 4.167 → 4.17 ✔; 1−0.450 = 0.550 ✔; 1−0.320 = 0.680 ✔; 1−0.570 = 0.430 ✔; 1−0.240 = 0.760 ✔.
  - DRC deaths: 1 − 0.680 = 0.320 ✔; 1/0.680 = 1.471 → 1.47 ✔; 1/0.740 = 1.351 → 1.35 ✔; 1/0.610 = 1.639 → 1.64 ✔; 1/0.820 = 1.220 → 1.22 ✔; 1/0.500 = 2.000 ✔; 1−0.740 = 0.260 ✔; 1−0.610 = 0.390 ✔; 1−0.820 = 0.180 ✔; 1−0.500 = 0.500 ✔.
  - Uganda cases: 1 − 0.880 = 0.120 ✔; 1/0.880 = 1.136 → 1.14 ✔; 1/0.930 = 1.075 → 1.08 ✔; 1/0.820 = 1.220 → 1.22 ✔; 1/0.970 = 1.031 → 1.03 ✔; 1/0.710 = 1.408 → 1.41 ✔; 1−0.930 = 0.070 ✔; 1−0.820 = 0.180 ✔; 1−0.970 = 0.030 ✔; 1−0.710 = 0.290 ✔.
  - Uganda deaths: 1 − 0.700 = 0.300 ✔; 1/0.700 = 1.429 → 1.43 ✔; 1/0.790 = 1.266 → 1.27 ✔; 1/0.630 = 1.587 → 1.59 ✔; 1/0.910 = 1.099 → 1.10 ✔; 1/0.520 = 1.923 → 1.92 ✔; 1−0.790 = 0.210 ✔; 1−0.630 = 0.370 ✔; 1−0.910 = 0.090 ✔; 1−0.520 = 0.480 ✔.
- Tail direction carried through consistently: the upper tail of `reporting_rate` is the lower tail of `underreporting_rate` and `underreporting_factor`. ✔
- `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on every row. ✔
- Per-country and per-metric differences justified from the data (section 6). ✔
- 6 rows per country, 12 total; header exactly `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; no `horizon` / `days_from_anchor` columns; rates to 3 dp, factors to 2 dp. ✔
- Every figure traceable to a file listed in section 1; no external, remembered or outside numbers used; the one applied benchmark (expected true CFR 0.19–0.33) is labelled as repo-derived and uncertain. ✔
