# Current underreporting nowcast — 2026 Bundibugyo virus disease outbreak (DRC + Uganda)

`forecast_date` = **2026-07-28** (run context; no clock available).
Estimand: **present-state permanent undercount** — how far *reported confirmed* counts fall short of the *true* totals as of the anchor. This is **not** a +1..+4-week forecast, and it is **not** late-reporting backfill: the target is cases/deaths that will **never** enter the confirmed count (bodies buried unswabbed, mild cases never tested, deaths never alerted), not counts still sitting in the DHIS2 harmonisation pipeline.

Companion prior: **none exists** — `reasoning/` was empty and `forecasts/` did not exist before this run (checked by `Glob`). So this is a first-issue nowcast with no prior to update.

---

## 1. Sources actually read (all in-repo)

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC confirmed case/death time series, daily validated suspected cases, suspected cases in isolation |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INRB-UMIE/BDBV2026-Data → INSP SitRep n°72 of 25-07-2026; latest values 3200 / 1405 / 571 |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda confirmed case series (last new case 2026-06-21) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshot 2026-07-21: 20 cases, 2 deaths, 18 recoveries, 15 imported / 5 local, 604 alerts / 594 verified, 831 contacts listed / 821 completed, 0 active contacts, 0 admissions, 2482 tested |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | Uganda dashboard as-of date 2026-07-21 |
| `data/processed/outdated_INSP_reports.csv` | Confirms report supersession/harmonisation churn |
| `data/context-summaries/context_summary.json` | Surveillance quality, CFR, community deaths, contact follow-up, lab backlog/positivity, post-mortem swab refusal, insecurity, harmonisation (lines 33, 2652, 2669, 2718, 3187, 3641, 3935, 4480, 4906, 5380, 9061, 12389, 14396, 15562, 15591, 15880, 16041, 16104, 16147, 16221, 16238) |
| `data/spread-summaries/spread_summary.json` | Uganda country record (status **silent**, line 2382); Ituri province record (line 1016) with anchor-date provincial totals |
| `data/npi-summaries/npi_summary.json` | Safe-and-dignified-burial / post-mortem swab counts per death alert (line 1388); Uganda enhanced mortality surveillance (line 7057); Uganda PoE screening, contact tracing, lab expansion |
| `data/pharma-summaries/pharma_summary.json` | Admissions / deaths-in-care / recoveries / abscondments (line 1105); WHO 5-July death-place investigation; no BDBV vaccine (EBO-PEP & PARTNERS trials only) |

Reconciliation of sources on matching dates (WHO vs INSP): WHO's crude CFR among confirmed cases — 32.1% (5 Jul), 36.6% (12 Jul), 39.9% (19 Jul) — reproduces the INSP series exactly: 521/1624 = 32.08%, 719/1963 = 36.63%, 967/2423 = 39.91%. WHO and INSP therefore **agree**; where Africa CDC differs (e.g. its own note that its CFR is computed on *daily* cases/deaths and "therefore underestimates the true ratio"), INSP/WHO are used.

## 2. Frame

**Countries included**
- **DRC** — active transmission; Ituri province record `status: active`, `last_confirmed_case_date: 2026-07-25`; five provinces involved (Ituri, North Kivu, Haut-Uele, Tshopo, South Kivu).
- **Uganda** — included per task framing. Note honestly: its record is `status: "silent"` — last confirmed case 2026-06-21, all 831 contacts completed 21-day follow-up, 0 admissions, 42-day countdown began 16 July 2026, outbreak not yet declared over. So Uganda's estimate applies to a **closed cumulative count** (20 cases / 2 deaths), not to ongoing transmission.

**Countries excluded** (single imported / medevac-only, no local transmission):
- **France** — one imported confirmed case, a physician; WHO records "the absence of secondary transmission following the imported case in France".
- **Germany** — one US humanitarian worker medically evacuated from Bunia to Frankfurt University Hospital high-level isolation on 12 July 2026, >60 contacts traced, no secondary cases.
- **Kenya, South Sudan, Italy** — preparedness / one investigated suspected case only.

**Anchors** (as-of dates of the latest reliable reported counts):
- DRC: **2026-07-25** — 3 200 cumulative confirmed cases, 1 405 confirmed deaths, 571 recovered (INSP SitRep n°72, 25-07-2026). Crude national CFR = 1405/3200 = **43.9%**.
- Uganda: **2026-07-21** — 20 confirmed cases, 2 confirmed deaths (MoH dashboard as-of 21 July; unchanged since 21 June, so materially identical at 25 July).

---

## 3. DRC — deaths

Mechanism: a death enters the confirmed count only if (a) it occurs in a facility in an already-confirmed patient, or (b) it is alerted, reached by a burial team, **post-mortem swabbed**, and the swab is positive and reported.

### Signal D1 — community share of deaths (the pool at risk of being missed)
- WHO: between 24 June and 19 July 2026, **400 of 673 confirmed deaths (59.4%)** occurred outside designated treatment centres; in week 13–19 July community deaths were **65.4%**.
- WHO week to 12 July: of 205 additional confirmed deaths, **139 (67.8%)** community, 66 (32.2%) in facilities.
- Late-July daily (INSP): community deaths confirmed by positive post-mortem swab = 16/32 (20 Jul), 17/34 (21 Jul), 41/62 (22 Jul), 26/40 (23 Jul), 36/45 (24 Jul), **32/51 (25 Jul)** → 168/264 = **63.6%** over 20–25 July.
- Adopted: confirmed-death community share **≈ 0.65** (Ituri and North Kivu alike; North Kivu's community share 50.0–83.3% each day of 20–25 July).
- *Discrepant figures noted:* INSP 5 July (94.2%) and WHO's 5 July investigation of 430 deaths (397 = 92.3% "in the community or before admission") are far higher; they use a different denominator ("before admission" includes deaths en route) and are inconsistent with the later, internally consistent ~60/40 split. The ~0.60–0.65 figure is used.

### Signal D2 — post-mortem swab coverage of death alerts (Ituri, from the burial pillar)
From `npi_summary.json` (SDB entry), death alerts vs post-mortem swabs:

| Date | death alerts | burials done | swabs | swabs / alerts |
|---|---|---|---|---|
| 7 Jul | 29 | 22 (76%) | 18 | 62.1% |
| 8 Jul | 42 | 38 (90%) | 37 | 88.1% |
| 11 Jul | 68 (50 new + 18 carried) | 36 (+6 buried by families unsecured, 26 postponed) | 24 | 35.3% |
| 14 Jul | 81 | 57 | 37 | 45.7% |
| 15 Jul | 55 | 46 | 33 | 60.0% |
| 18 Jul | 67 | 52 | 36 | 53.7% |
| 22 Jul | 75 | 68 (91%) | 43 | 57.3% |
| 23 Jul | 89 | 71 (80%) | 49 | 55.1% |
| 25 Jul | 65 | 50 | 40 | 61.5% |

Late-July window 22–25 July: (43+49+40)/(75+89+65) = **132/229 = 57.6%**. Whole 11–25 July window: 262/500 = **52.4%**. Adopted Ituri swab-given-alert ≈ **0.58**.

North Kivu is far better: 24 of 26 morgue death alerts swabbed (23 Jun), 31 swabs (29 Jun), 24 bodies (1 Jul), 28 of 29 (4 Jul), **all 27 alerts (5 Jul)**; only isolated refusals later (3 unswabbed at Butembo 13 Jul, 2 at Oicha/Beni 14 Jul, 1 failed at Butembo 21–22 Jul). Adopted North Kivu swab-given-alert ≈ **0.93**.

### Signal D3 — deaths that never generate an alert
- Mongbwalu retrospective (18 May report): review of 256 hospital records for 1 Apr–14 May found 57 hospital deaths, while a meeting with five health-area nurses surfaced **a further 45 community deaths that had not previously been notified** — i.e. at outbreak start ~45/(45+57) = 44% of deaths were invisible to the notification system. Detection itself was delayed ~6 weeks (cluster from 1 April; notified 8 May; confirmed 14–15 May).
- Burial pillar reported an **alert reporting rate of 40% (11 of 25)** in Ituri on 15 July 2026.
- INSP, 12 July: "the alert rate remains proportionally low in Ituri as evidenced by a positivity far higher than in North Kivu."
- Insecurity paralysing burial teams: INSP's **first-ranked challenge** in every report 21–26 July includes "insecurity targeting the burial teams (attack at the Muchanga bridge, paralysis of activities at Nyankunde)", with INSP's own stated impact "**delayed confirmation, under-estimation of cases** and disruption of key activities". Response activities and SDB at PK 51 (Nia-Nia) interrupted pending securing (10 Jul). Refusals of post-mortem swabbing are INSP's other first-ranked challenge throughout, stated impact "delayed confirmation, **under-estimation of cases**".
- Bodies released for burial without swab at points of control (Dele/Nyori 15 Jun; Mudzibala 18 & 20 Jun; Ituri 15 Jul "not swabbed because no burial team was available"); swabbing of intercepted bodies 0% on 14, 15, 19 and (Ituri) 24 July.
- Adopted alert-capture of community deaths ≈ **0.87** in Ituri (i.e. ~13% of community Ebola deaths never alerted or reached).

⇒ Ituri community-death ascertainment a_c = 0.58 × 0.87 = **0.50**. Facility-death ascertainment a_f ≈ **0.97** (small loss to abscondment: 2–8 escapes/day among ~85–150 exits/day, 20–25 July).

### Combining (DRC deaths)
Let C = community share of *true* deaths (higher than the confirmed share, because misses are concentrated there). Solve for C from the observed confirmed community share 0.65:

Ituri: 0.50C / (0.50C + 0.97(1−C)) = 0.65 → 0.50C = 0.325C + 0.6305 − 0.6305C → 0.8055C = 0.6305 → C = 0.783.
Ituri ascertainment = 0.783×0.50 + 0.217×0.97 = 0.391 + 0.211 = **0.602**.

North Kivu: 0.93C / (0.93C + 0.97(1−C)) = 0.65 → 0.956C = 0.6305 → C = 0.660.
NK ascertainment = 0.660×0.93 + 0.340×0.97 = 0.613 + 0.330 = 0.944; discounted to **0.90** for the province's persistent unanalysed-sample backlog and late diagnosis (INSP ranked challenge with stated impact "delayed confirmation and high provincial case fatality 54–57%") and for abscondments.

Haut-Uele: surveillance is the weakest nationally — 24-hour alert-investigation rate collapsed to **8.9% (4 of 45) on 24 July** and 11.5% (6 of 52) on 25 July with ~40 alerts carried over daily; contact follow-up "ND" 20–23 July then 72.1% and 64.8%; **all of the province's first cases were detected post-mortem**; no alert notified at its activated points of entry on 24–25 July; count revised 7→14→22→16→38. Adopted ascertainment **0.35**.

Provincial split at the anchor (spread_summary Ituri record, 25 July): Ituri **2 848 cases / 1 184 deaths** (CFR 41.6%) = 89.0% of cases and 84.3% of deaths. Residual 352 cases / 221 deaths: Haut-Uele 38 cases / 20 deaths (CFR 52.6%), North Kivu ≈ 305 cases with provincial CFR 64.1% on 25 July → ≈ 195 deaths, Tshopo/South Kivu ≈ 6 deaths (all Tshopo samples negative throughout).

| Province | reported deaths R | ascertainment a | implied true T = R/a |
|---|---|---|---|
| Ituri | 1 184 | 0.602 | 1 967 |
| North Kivu | 195 | 0.90 | 217 |
| Haut-Uele | 20 | 0.35 | 57 |
| Other (S. Kivu, Tshopo) | 6 | 0.70 | 9 |
| **Total** | **1 405** | — | **2 250** |

National death reporting rate = 1405 / 2250 = **0.625** → factor **1.60**.

**Adopted DRC deaths: reporting_rate median 0.630** (factor 1.59), 50% [0.550, 0.710], 90% [0.440, 0.820].
Width rationale: hi90 0.82 = swab coverage near the 8-July best day (88%) applying everywhere and near-complete alerting; lo90 0.44 = Ituri swab coverage at its 11-July low (35%) plus poorer alerting and Haut-Uele-like gaps spreading with the geographic extension.
Implied true deaths: median **2 230** (50% 1 979–2 555; 90% 1 713–3 193).

## 4. DRC — cases

### Signal C1 — apparent CFR vs a repo-derived expected CFR
Observed crude CFR among confirmed cases rose 32.1% → 36.6% → 39.9% (WHO, 5→12→19 Jul) to **43.9% at the anchor** (1405/3200). WHO attributes the rise explicitly "to delayed case detection, late presentation for care and the persistently high proportion of deaths occurring in the community **rather than to increased disease severity**". INSP (13–14 Jul) states the high lethality "remains compatible with **late detection of cases and under-notification of less severe forms**". Direction: an elevated apparent CFR ⇒ missing the mild/moderate tail of cases.

**Benchmark (labelled, in-repo derived, uncertain).** No external/historical BDBV CFR band appears anywhere in this repo, so no remembered literature value is used. Instead the expected-true-CFR band is built from the best-ascertained in-repo observations, each of which is itself an *upper* bound on the true CFR:
- **Uganda**: 2 deaths / 20 confirmed = **10.0%** (Africa CDC states "case fatality 10.0%"); 3/21 = **14.3%** including WHO's probable case/death. Achieved with 2 482 persons tested for 20 cases (0.81% positivity), 831 contacts all completing follow-up, 98.3% of alerts verified — i.e. near-exhaustive case-finding. → floor.
- **Bunia** health zone after the 22 July harmonisation: **25.1–28.2%** — the best-surveilled large DRC focus (provincial laboratory, contact follow-up 96.9% on 12 July), and still an over-estimate because Bunia also misses mild cases. → upper anchor.
- **INSP 2–4 July**, of 392 recorded deaths: community case fatality 31.9% vs **24.4% for in-hospital** deaths.

Adopted expected-true-CFR band **0.18–0.30, central 0.24** — explicitly uncertain and repo-derived, not external.

Arithmetic. Since C_rep/C_true = (D_rep/D_true) × (CFR_true/CFR_obs):
- CFR_true 0.24, r_D 0.63 → r_C = 0.63 × 0.24/0.439 = 0.63 × 0.5467 = **0.344** (factor 2.90)
- CFR_true 0.30 → r_C = 0.63 × 0.6834 = 0.431 (factor 2.32)
- CFR_true 0.18 → r_C = 0.63 × 0.4100 = 0.258 (factor 3.87)
- CFR_true 0.35, r_D 0.80 → 0.638 (factor 1.57); CFR_true 0.15, r_D 0.46 → 0.157 (factor 6.4) — corner cases, not used as quantiles.

Upper bound on the bias: among **resolved** confirmed cases only (1 405 deaths, 571 recovered) apparent CFR = 1405/1976 = **71.1%**; this is inflated by right-censoring (recovery needs two negative controls over weeks) so the cumulative 43.9% is used as the central observed CFR and 71.1% only as evidence that the mild/recovering tail is badly under-captured.

### Signal C2 — cases arising outside known transmission chains (net: more missed cases)
- WHO (5 Jul): only **32.4%** of confirmed cases were detected through contact follow-up.
- INSP/Africa CDC (12–14 Jul): cumulatively only **15–20%** of cases are linked to a registered contact; **0% of the 27 new confirmed cases in Ituri on 12 July** was a listed contact. Africa CDC ranks transmission outside known chains **first** among strategic risks.
- Contact follow-up never reached the 95% threshold and fell back in late July: national 82.0% (20 Jul) → 77.2% → 74.5% → 73.9% → 76.4% → **77.8% (25 Jul)**, Ituri 75.6%, Haut-Uele 64.8%; 10 of Ituri's zones failed to report follow-up on 25 July; contacts under follow-up grew 11 739 → 15 440. With ~22% of 15 440 contacts unseen on any day, ~3 400 monitored people are unobserved daily.

### Signal C3 — testing rationing / positivity (net: more missed cases)
- Apparent test positivity in Ituri: 37.2% (20 Jul), 34.8%, 33.0%, 32.9%, 36.3%, **51.3% on 25 July (115 of 224 samples)** — the highest of the outbreak; WHO reads 37.9–63.3% as "sustained intense transmission". Only ~224 samples/day analysed in the epicentre against ~340 suspected cases validated nationally that day and 12 010 under investigation.
- Confirmatory testing is rationed to validated suspected cases: the funnel on 21 July was 1 415 alerts → 1 237 investigated in 24 h → **306 validated as suspected** (218 live + 88 community deaths) → ~63 confirmed. Uninvestigated alerts carried over up to 161/day; Ituri's 24-h investigation rate fell to **53.8% (23 Jul)** before recovering to 74.0% and 81.9%.
- "Installation of proximity laboratories" (Butembo, Mambasa, Logo) remains a ranked INSP challenge with stated impact "**long confirmation delays and undetected transmission**"; WHO repeats that laboratory operations still face delayed result reporting and weak data integration.
- For contrast, Uganda's positivity was 0.81% — three orders of magnitude more testing per case.

### Signal C4 — cases entering the count only at death (net: alive cases badly missed)
Over 24 June–19 July confirmed cases rose 1 155 → 2 423 (+1 268) while WHO recorded 400 community/pre-admission deaths in the same window ⇒ **≈31.5% of newly confirmed cases entered the register only as a corpse**. On 25 July, 32 of the 125 new confirmations (25.6%) were community deaths confirmed by post-mortem swab; in Haut-Uele *all* first cases were post-mortem detections, and all six Haut-Uele notifications of 13 July and all seven Ituri notifications of 12 July were community deaths. A system in which a quarter to a third of case ascertainment happens at death cannot be capturing survivors well.

### Signal C5 — care-seeking and access barriers (net: more missed cases)
Two treatment centres burned (Rwampara, Mongbwalu) with 18 suspected cases escaping; arson at CTE Kitatumba (6 Jul); SDB volunteer stoned; Red Cross burial team assaulted (5 injured, 1 Jun); burial team attacked at Nyamurongo (2 seriously injured); provider strike in Bunia/Rwampara 6–9 July; rumour in Buhimba (Goma) that "Ebola does not exist"; fear of the CTE in Kyondo; sensitisation fatigue and perceived instrumentalisation (Ituri, 6 Jul); patients returning home because of CTE overcrowding; eleven confirmed cases found being managed **in private facilities** (5 Jun) and mean IPC score of 25.1% in heavily used dispensaries/private structures in Musienene/Beni, one of which handed a body to the family before the positive result arrived; a case escaping to seek traditional treatment; 2–20 abscondments/day. Insecurity, displacement (Tshere site with near-absent WASH), and INSP's suspension of field deployment in Nizi/Bambu.

### Signal C6 — count harmonisation (direction: ambiguous, mostly backfill)
The 22 July integration of the harmonised Ituri and North Kivu provincial databases raised cumulative confirmed cases 2 536 → **2 905** (+369, +14.6%) and deaths 1 033 → **1 269** (+236, +22.8%) in a single day, INSP footnoting that the jump "results mainly from the integration of the harmonised provincial databases and does not reflect only the notifications of the last 24 hours". Zone-level CFRs were reshaped (Bunia 33.5%→25.1%; Rwampara 32.2%→48.0%; Lita 34.6%→56.4%). Similar catch-ups earlier: +1 case and +25 deaths as backlog on 16 June; 77 unallocated cases and 10 deaths retrospectively reallocated in the week to 5 July; Haut-Uele revised 7→14→22→16→38. **Treatment:** this is *backfill*, not permanent undercount, and the anchor counts already contain it — so it is used to **reduce** the estimated permanent undercount (a large slice of what would otherwise have been "missing" has just been captured), not to inflate it. Residual pipeline (Wamba case added 25 July, "figures liable to change") is excluded from the estimand by construction.

### Combining (DRC cases)
Central: r_C = r_D(0.63) × CFR_true(0.24) / CFR_obs(0.439) = **0.344**, corroborated by C2–C5 (all point the same way and none is quantitatively independent enough to move the centre).
**Adopted DRC cases: reporting_rate median 0.350** (factor 2.86), 50% [0.290, 0.420], 90% [0.210, 0.540].
Quantiles are the joint spread of CFR_true ∈ ~[0.20, 0.29] (50%) / [0.16, 0.34] (90%) and r_D ∈ [0.55, 0.71] / [0.44, 0.82], damped from the extreme corners (which would give 0.157–0.638) because the two are not independent — both are driven by the same community-death dynamics.
Implied true cases: median **9 143** (50% 7 619–11 034; 90% 5 926–15 238). Implied true CFR = 2 230/9 143 = **24.4%**, consistent with the adopted benchmark by construction.

## 5. Uganda — cases and deaths

**Direct in-repo arithmetic anchor.** WHO's reconciled Ugandan total is **21 cases (20 confirmed + 1 probable) and 3 deaths (2 confirmed + 1 probable)**, repeated from 30 May through 5 July. The confirmed-only metric therefore misses, by WHO's own count, exactly one case and one death (the same individual):
- cases: 20/21 = **0.952** → factor 1.05
- deaths: 2/3 = **0.667** → factor 1.50

The asymmetry is real and mechanical, not an artefact: a death that occurs without a specimen can never be laboratory-confirmed, and with a denominator of only 3 deaths a single unswabbed death costs a third of the count, whereas the same individual costs only 1/21 of the case count.

**Signals raising the Ugandan reporting rate (both metrics)**
- Testing intensity: 1 787 samples for 20 cases by 2 July (1.2% positivity), 2 242 by 13 July (0.89%), **2 482 by 21 July (20/2482 = 0.81% positivity)** — the opposite of DRC's rationing. Four laboratories incl. mobile labs at Bwera and Arua keeping turnaround <24 h.
- Alert handling: **594 of 604 alerts verified = 98.3%**.
- Contacts: 831 listed, **821 (98.8%) completed 21 days**, 0 under active follow-up from 13 July, and *no new linked case* was detected among them.
- Enhanced mortality surveillance including **swabbing of non-trauma deaths** in high-risk border districts and Kampala Metropolitan Area (npi entry) — a direct mechanism against missed deaths.
- All suspected cases were reclassified after investigation, so the residual pipeline is empty; outbreak resolved (18 recoveries + 2 deaths = 20; 0 admissions).

**Signals lowering it**
- Non-specific early presentation: the second confirmed case was **treated for suspected malaria** before deterioration — INSP/WHO cite this as delaying isolation and testing.
- Four to five health-worker infections imply unrecognised infectious exposure before the first case was recognised.
- Mild/paucisymptomatic infections among the 831 contacts would not have been swabbed unless symptomatic; the outbreak's dominant missing pool in DRC is precisely "less severe forms".
- Cross-border leakage: 15 of 20 cases were importations; borders were closed, driving **informal crossings** (WHO), so a Congolese national infected in Uganda who returned home and died would be counted in DRC, not Uganda — and vice versa.

**Adopted Uganda cases: reporting_rate median 0.860** (factor 1.16), 50% [0.800, 0.910], 90% [0.680, 0.960].
(0.952 from the WHO reconciliation, discounted ~10% for the unsampled mild tail among 831 monitored contacts: 21×1.12 ≈ 23.5 true → 20/23.5 = 0.85.) Implied true cases ≈ **23** (90% 21–29).

**Adopted Uganda deaths: reporting_rate median 0.700** (factor 1.43), 50% [0.620, 0.800], 90% [0.500, 0.920].
Centred slightly above the documented 2/3 = 0.667 because that single probable death is the only documented gap and Uganda's non-trauma-death swabbing is a strong safety net, while the 90% interval keeps room for one further unrecognised death (0.50 = 2/4) and for the possibility that 2/3 already is the whole story with rounding at n = 3 (0.92). Implied true deaths ≈ **3** (90% 2–4). `reporting_rate = 1.0` is deliberately not used for either metric.

## 6. Why the four (country × metric) answers differ

| | cases | deaths | why |
|---|---|---|---|
| DRC | 0.35 | 0.63 | Deaths are actively hunted (SDB teams, post-mortem swabbing, morgue alerts) and ~40% occur inside facilities where capture is near-complete; cases require a living person to present *and* be tested in a system testing ~224 samples/day at 51% positivity, with 68–85% of cases arising outside known contact chains. |
| Uganda | 0.86 | 0.70 | Near-exhaustive case-finding (0.81% positivity, 98.3% alert verification, 98.8% contact completion) makes case capture good; the one documented ascertainment failure was a **death** never laboratory-confirmed, and with only 3 true deaths that single miss dominates the ratio. |
| DRC vs Uganda | 2.5× worse | ~1.1× worse | DRC's gap is driven by scale, insecurity, refusal of post-mortem swabbing and rationed testing; Uganda's by small numbers and one probable case. |

## 7. Main uncertainties

1. **The expected-true-CFR benchmark dominates the DRC case estimate.** It is *not* an external literature value — nothing of that kind exists in this repo. It is built from in-repo best-ascertainment observations (Uganda 10.0%/14.3%; Bunia 25.1–28.2% post-harmonisation; INSP in-hospital 24.4%) and every one of those is itself an over-estimate of the true CFR, so the adopted 0.18–0.30 band may still be too high, which would mean *more* case underreporting than stated. Labelled uncertain.
2. **Swab-coverage-of-death-alerts is Ituri-only** (burial pillar) and is extrapolated; the alert-capture factor (0.87) is judgemental, anchored on the 40% alert reporting rate of 15 July, the 44% previously-unnotified community deaths in the Mongbwalu retrospective, and the insecurity-driven paralysis of burial teams.
3. **Backfill vs permanent undercount cannot be cleanly separated.** The 22 July harmonisation (+369 cases, +236 deaths in one day) shows the pipeline is still discharging large retrospective corrections; some of what I count as never-captured may yet surface, and INSP's standing footnote that figures are "liable to change" applies at the anchor. This biases my estimates toward *over*-stating the permanent undercount.
4. **Community-death share is source-discrepant** (59.4–65.4% from WHO's late-period tables vs 92.3–94.2% from the 5 July investigations); I used the lower, more recent, internally consistent split, which yields a *higher* reporting rate.
5. **Geographic extension is degrading ascertainment as I write** (Haut-Uele's 8.9% alert-investigation rate on 24 July; Tshopo's 18.2% on 25 July; only 4 of Tshopo's 20 and 9 of Haut-Uele's 33 points of entry activated). If those provinces grow, DRC ascertainment will fall below these estimates.
6. **Uganda rests on n = 20 cases / 3 deaths.** The death reporting rate is a 2-of-3 ratio; a single additional or subtracted event moves it by ~0.2. Also, its transmission is currently *silent*, so the estimate describes a closed count rather than an evolving one.
7. **The `national_suspected_cases_under_investigation` column (12 010 on 25 July) is ambiguously labelled** in the processed CSV (non-monotone, inconsistent with the reported contact and alert totals); it was used only qualitatively, not in any arithmetic.
8. **No BDBV vaccine exists in this outbreak** (only EBO-PEP and PARTNERS trials in the pharma summary), so no vaccine-driven mild-breakthrough correction was applied.

## 8. Self-check performed

- All 12 rows: `reporting_rate` ∈ (0,1]; `underreporting_rate` ∈ [0,1); `underreporting_factor` ≥ 1. ✔
- Coherence per (country, metric), median and both bounds: e.g. DRC cases 1 − 0.350 = 0.650 ✔, 1/0.350 = 2.857 → 2.86 ✔, 1/0.420 = 2.381 → 2.38 ✔ (= factor lo50, since hi of rate ↔ lo of factor), 1/0.290 = 3.448 → 3.45 ✔, 1/0.540 = 1.852 → 1.85 ✔, 1/0.210 = 4.762 → 4.76 ✔. DRC deaths 1/0.630 = 1.587 → 1.59 ✔, 1/0.710 = 1.408 → 1.41 ✔, 1/0.550 = 1.818 → 1.82 ✔, 1/0.820 = 1.220 → 1.22 ✔, 1/0.440 = 2.273 → 2.27 ✔. Uganda cases 1/0.860 = 1.163 → 1.16 ✔, 1/0.910 = 1.099 → 1.10 ✔, 1/0.800 = 1.25 ✔, 1/0.960 = 1.042 → 1.04 ✔, 1/0.680 = 1.471 → 1.47 ✔. Uganda deaths 1/0.700 = 1.429 → 1.43 ✔, 1/0.800 = 1.25 ✔, 1/0.620 = 1.613 → 1.61 ✔, 1/0.920 = 1.087 → 1.09 ✔, 1/0.500 = 2.00 ✔.
- Tail direction carried through consistently: the upper tail of `reporting_rate` is the lower tail of `underreporting_rate` and `underreporting_factor`. ✔
- `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on every row. ✔
- 6 rows per country, 12 total; header exactly `forecast_date,anchor_date,country,metric,quantity,median,lo50,hi50,lo90,hi90`; no `horizon` / `days_from_anchor` columns; rates to 3 dp, factors to 2 dp. ✔
- Every figure traceable to a file read above; no external/remembered numbers used. ✔
