# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-11-10

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**.
Repository data only; no internet, no code execution; every current-outbreak figure traces to a file
listed in §1 and every parameter is derived by hand with the arithmetic shown.
`forecasts/all/*/2026-11-03.csv` and `reasoning/2026-11-03_all-forecast.md` are the previous round and are
**scored** (§3.4), not copied. There is no `prior_forecasts/` mount this session.

**Headline this round — the decline is now real, not a testing artifact, and last round's upward call is
reversed.** Week 45 (2–8 November) closes at a nowcast **454 confirmed cases and 230 confirmed deaths**,
the third consecutive weekly fall from week 43's 508/285 (472/239 in week 44). Decisively, every
detection indicator moved the *opposite* way from last week: national samples analysed per reported day
rose **439.2 → 460.0 (+4.7%)**, positivity fell **15.33% → 13.65% (−11.0%)**, the samples-to-validated-
suspects ratio recovered **0.821 → 0.891**, and alerts per day rose **3 505 → 3 983 (+13.6%)**. In Ituri,
testing rose ~11%/day while positivity fell **15.54% → 13.32%**. More testing, lower positivity, fewer
confirmations is the signature of falling transmission, which is the exact inverse of last round's
"flat headline on a 14% testing contraction" reading — and the series duly came in **below** last round's
`+1` median. The Rt proxy envelope moves **0.95–1.12 (centre 1.02) → 0.88–1.04 (centre 0.96)**. Median
weekly cases are therefore set on a **−2.0%/week** path (452 / 437 / 427 / 418) rather than the +2.2%/week
of last round. Counterweights kept in the upper tail: contact follow-up **deteriorated to 81.1%** (75.4%
on 6 November) with contacts under follow-up falling **39 667 → 33 053**; an **ADF attack on the night of
5–6 November emptied an observation site of high-risk contacts in Beni**; a treatment centre was invaded
at Kisangani (4 November) and a body-seizure attempt at Bafwasende (5 November) left response activities
suspended there; ring opening remains blocked at Isiro. On spillover, the decisive update is a *negative*:
the two confirmed exports that transited Uganda in early October (Kenya's and Nigeria's index cases) are
now five-plus weeks old with **no Ugandan case**, so Uganda's `+4` importation probability comes back
**0.390 → 0.330**, while CAR holds at **0.195** on Nord-Ubangi's continued growth (6 → 8 → **9** confirmed
cases, Yakoma reporting a dated case on **6 November**).

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-11-07**. New rows since last round: 11-01 **10 532 / 5 126**, (11-02 **absent**), 11-03 **10 668 / 5 198**, 11-04 **10 741 / 5 230**, 11-05 **10 803 / 5 267**, 11-06 **10 878 / 5 302**, 11-07 **10 920 / 5 323** (recoveries 2 940, suspects in isolation 1 010). Suspected-case columns stale since 2026-08-04, not used |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21**. **No new row** ⇒ **139 case-free days** at the anchor (9 d of June + 31 Jul + 31 Aug + 30 Sep + 31 Oct + 7 Nov) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots (2026-07-21, 2026-07-28): 20 confirmed, 2 deaths, **15 imported + 5 local**, 831/831 contacts completed, 0 active contacts, **3 525 persons tested**. The only data-anchored local:imported ratio available |
| `data/spread-summaries/spread_summary.json` | DRC national record (l. 1138): daily narrative for reporting days 1, 3, 4, 5, 6 and **7 November** with sitreps **N°171, 173, 174, 175, 176, 177** (no N°172 — the 2 November gap); per-province case and death splits; **7 November: 41 new confirmed cases (Ituri 24, North Kivu 12, Haut-Uélé 5), "a 42.3% decrease on the previous day", 21 confirmed deaths (12 community post-mortem, 9 in treatment centres), 41 of 423 samples positive (9.7% positivity), cumulative 10 920 / 5 323** — an exact match to the series. Province records: **Ituri (l. 2271)** last case 11-07, cumulative 7 543/3 565 at 5 November (CFR 47.3%), 28/36 zones; **Nord-Ubangi (l. 24466)** `active`, last case **11-06**, cumulative **9 confirmed cases / 1 death**, Wapinda 5 and **Yakoma 4**; **Yakoma (l. 24672)** `active`, first dated confirmation **6 November**; **Mahagi (l. 24640)** `active`, last case **11-04**; **Mutwanga (l. 23766)** `active`, last case **11-06**; **Bunia (l. 4827)** and **Mandima (l. 18223)** `active` to **11-07**; **Aru (l. 11089)** `active` but last case **10-25**; **Tchomia (l. 15773)** last case **10-29**; **Ariwara (l. 20300)** `ended` 08-17; **Dungu (l. 24204)** `ended` 09-18; **Adja (l. 24371)** and **Dakwa (l. 24398)** `silent`; **South Kivu (l. 10458)** `ended`, last case 2026-05-29. **Uganda** `ended`, last confirmed case 2026-06-21. **Kenya (l. 24302)** `active`, **9 confirmed cases / 2 deaths, last confirmed case 19 October**, index route Buta → Kisangani → Beni → **road to Kampala 2 October** → Entebbe–Nairobi 3 October; all 8 secondary cases were already quarantined contacts. **Nigeria (l. 24561)** `active`, **single imported case confirmed in Abuja 20 October**, a 42-year-old woman of Ugandan origin who **travelled to Uganda 19 September and returned 3 October via Addis Ababa**, sequenced as near-identical to Kenya's index; **no secondary transmission, 62 contacts, 18 samples, only the index positive**; medically evacuated to **Switzerland (l. 24709)** on 26 October. **United Kingdom (l. 24730)**: INSP sitrep N°175 (5 November) reports a **MEDEVAC by private jet from Bunia to the UK of a confirmed front-line worker case from Butembo**. **No record exists for any other neighbour.** National geography: **67 of 178 health zones (37.6%) and 247 of 3 104 health areas (8.0%) across eight provinces** |
| `data/npi-summaries/npi_summary.json` | **Laboratory record (l. 4216)** — national samples analysed / positives, 1 Nov **464/65 (14.0%)**, 3 Nov **441/62 (14.1%)**, 4 Nov **526/73 (13.8%)**, 5 Nov **454/62 (13.7%)**, 6 Nov **456/76 (16.7%)**, with provincial splits (Ituri 202/23, 246/30, 186/28, 327/47; North Kivu Beni+Butembo 202, 249/36, 232 of 279 received /32, 298 of 302 received). **Alert record (l. 1003)** — 3 Nov **3 898 alerts, 100% verified, 502 (12.9%) validated, 100% investigated, 227 transferred**; 4 Nov **3 972, 100%, 539 (13.6%), 100%, 280**; 5 Nov **3 885, 99.9%, 559 (14.4%), 97.7%, 280**; 6 Nov **4 176, 92.3% verified, 506 (13.1%), 100%, 493**; and **WHO: 26 October – 1 November 24 532 alerts, 3 505/day, +10.1% on 22 284**. **Contact record (l. 2200)** — 3 Nov **39 667 under follow-up, 83.9% seen**; 4 Nov **37 364, 82.6%**; 5 Nov **38 054, 82.6%**; 6 Nov **33 053, 75.4%**. **Burial record (l. 3228)** — Ituri 3 Nov **83/115 (72.2%)**, 4 Nov **53/90 (58.9%)**, 5 Nov **69/102 (67.6%)**. **Points-of-entry record (l. 8616)** — 1 Nov **255 806** travellers, 97% screened, completeness 79%; 3 Nov **260 995** across five provinces (Ituri 143 881, North Kivu 82 100, Tshopo 25 363, South Kivu 6 600, Bas-Uélé 3 051); 4 Nov **256 045**; 5 Nov **276 403**, 98% screened, completeness 84% |
| `data/context-summaries/context_summary.json` | Readiness record (l. 7213): WHO recategorisation **as of 18 October 2026 — DRC and Kenya Priority 1A; Uganda, the Central African Republic, South Sudan, the Republic of the Congo, Burundi and Rwanda Priority 1B; Angola, Ethiopia, Tanzania and Zambia Priority 2**; regional deployments commenced with **South Sudan**. November records (l. 41776–42061): **gunfire stopped all health control at the Iga Barriere point of control, Nizi, 1 November**, WHO listing insecurity in Beni and Nizi among factors increasing undetected transmission; the **providers' strike halted the Magambe point of control in Haut-Uélé (1 and 5 November) with only 9 of 12 points of control reporting and 620 travellers (3.9%) refusing screening, 36% at Bangwene**; a **treatment centre invaded at Kisangani on 4 November to seize a body**, and on **5 November a body-seizure attempt at Bafwasende where a community relay's house was burned and response activities remain suspended**; **no ring could be opened at Isiro on 4 and 5 November for community resistance** (four opened at Pawa); a **family at Bolebole (Wamba) opposing transfer of a confirmed front-line worker to the Isiro treatment centre**; **Mambasa holding medical supplies at the health-zone office for security reasons (4 November)**; an **ADF attack during the night of 5–6 November in Baswagha-Madiwe (Beni territory) causing the flight of several patients including high-risk Ebola contacts from an observation centre**; the **Mambowa referral hospital (Biena) emergency department closed with 18 agents in quarantine (5 November)**; and WHO's 1 November note that **8 497 people had been vaccinated across 15 health zones in five provinces under research protocols as of 19 October**, coverage **1 972/13 202 (14.9%) in Bas-Uélé** and **1 191/7 105 (16.8%) front-line workers at Beni** |
| `data/pharma-summaries/pharma_summary.json` | Vaccination record (l. 7818, 7821): North Kivu front-line-provider (PPL) cumulative **1 000 (31 Oct) → 1 191 (1 Nov) → 1 617 (3 Nov) → 1 967 (4 Nov) → 2 266 (5 Nov) of a 7 105 sub-target (31.9%)**, 633 of 2 600 doses remaining, no dose lost, 1 non-serious event notified, with **mistrust among some Butembo leaders linked to vaccine-availability delay**; as of 7 November a displaced/refugee target identified with no numbers reported. Bas-Uélé record (l. 7626): the **standardised treatment centre at Buta still under construction**, no ambulance, **40 / 47 / 36 suspected cases isolated in health facilities on 3 / 4 / 5 November**, and WHO's 1 November note of **51 isolated suspects with no functional treatment centre in the province** |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-11-03.csv`, `reasoning/2026-11-03_all-forecast.md` | The previous round: scored in §3.4 and §8 |

**Safety boundary.** Only population-level surveillance quantities, published epidemiological summaries and
forecasting method are used. Where repository sources describe vaccination, therapeutic trials, laboratory
work, supportive-care supply or burial operations, only the high-level public-health fact is taken (that an
activity continued, its coverage count, a supply constraint's existence, or whether an outcome was
reported). No laboratory, diagnostic, sample-handling, sequencing, clinical, dosing or protocol detail is
retrieved, restated, reconstructed or inferred anywhere in this file. Where a source mixes such material
with safe surveillance context, only the surveillance context is used.

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-11-10** (pipeline runtime contract, a Tuesday). Information cutoff =
  **2026-11-10T00:00Z**; the newest items used are INSP sitrep **N°177 for data date 7 November** and the
  pharma record's 7 November entry.
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread` (`ended`, last confirmed
  case 2026-06-21). **Kenya, Nigeria, France, Switzerland and the United Kingdom are `active` or newly
  reached but none has a land border with DRC, so none emits a row**; they enter only as evidence (§5).
* `anchor_date` = **2026-11-07** — the latest date on or before the cutoff on which the DRC series reports
  cumulative confirmed cases **or** deaths. `anchor` = **10 920 cumulative confirmed cases** and **5 323
  confirmed deaths**. Crude CFR 5 323/10 920 = **48.746%** (48.753% at 10-31 — essentially flat, having
  risen +0.168 points the week before and +0.407 the week before that). Recoveries **2 940** ⇒
  known-outcome CFR 5 323/(5 323 + 2 940) = 5 323/8 263 = **64.420%**.
* **Day-of-week arithmetic, verified independently.** 2026-11-01 was a Sunday ⇒ **2026-11-07 is a Saturday**
  and **2026-11-08 a Sunday**, so **2026-11-10 is a Tuesday** ✓. First four Sundays strictly after
  2026-11-10: **2026-11-15, 2026-11-22, 2026-11-29, 2026-12-06** ✓ (2026-11-08 is *before* the forecast
  date and is excluded). `days_from_anchor` from 2026-11-07: November has 30 days, so 11-07 → 11-15 is
  **8**; then **15, 22**; and 11-07 → 12-06 = 23 + 6 = **29**.
* `current_week_ending` = **2026-11-08**, the latest Sunday on or before the forecast date. Its horizons
  `+k` = 11-08 + 7k = **11-15 / 11-22 / 11-29 / 12-06** = the same four dates as `horizon_date` ✓
* **The anchor is a Saturday**, so the `+1` leg is a **bridging interval of 8 days**: the single remaining
  day of ISO week 45 (**Sunday 8 November**, unobserved) plus the whole of week 46 (9–15 November).
  `+2`, `+3`, `+4` are clean 7-day weeks (47, 48, 49). 8 + 7 + 7 + 7 = **29** ✓
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

### 2.1 Data-quality checks this round — six, five exact and one explained

1. **Monotonicity.** Cases 10 467 → 10 532 → 10 668 → 10 741 → 10 803 → 10 878 → 10 920, strictly
   increasing on every reported day ✓. Deaths 5 103 → 5 126 → 5 198 → 5 230 → 5 267 → 5 302 → 5 323 ✓
2. **Every daily case increment reconciles against the laboratory record and the sitrep narrative.**
   11-01 464 samples / **65** positives → 10 532 − 10 467 = **65** ✓; 11-03 441/**62** → **62** of the
   136 added over two days ✓; 11-04 526/**73** → **73** ✓; 11-05 454/**62** → **62** ✓;
   11-06 456/**76** → 10 878 − 10 803 = **75** (one-case rounding/retrospective difference);
   11-07 423/**41** → **42** (same, +1). Agreement is exact on four of six days and within one case on two.
3. **The 2 November gap is a missing bulletin, not a missing day.** No sitrep N°172 exists; the series has
   no 11-02 row; and the 11-03 cumulative rises by **136**, of which the 3 November bulletin attributes
   **62** to its own day. The residual **74** is 2 November's confirmations, carried into the next
   reported cumulative. The *weekly* total is therefore unaffected, which is what the forecast uses.
4. **Deaths reconcile exactly on the days the narrative gives.** 6 November **35** (22 community
   post-mortem + 13 in treatment centres) = 5 302 − 5 267 = **35** ✓; 7 November **21** (12 + 9) =
   5 323 − 5 302 = **21** ✓; 5 November **37** = 5 267 − 5 230 = **37** ✓; 4 November **32** ✓;
   1 November **23** ✓
5. **The +314 Ituri harmonisation is still withheld.** Last round documented that INSP's 30 October
   bulletin carried national cumulative deaths of **5 372** — 5 058 un-harmonised + **314** from the
   29 October Ituri data-harmonisation exercise touching 97% of the province's health zones — and that the
   31 October bulletin returned to **5 103**. The anchor reconciles to the un-harmonised basis exactly
   (5 103 + 23 + 72 + 32 + 37 + 35 + 21 = **5 323**), and no November bulletin reinstates it. **A +314
   confirmed-death correction is therefore known to exist, to have been computed, and still not to be in
   the series.** It drives the upward skew of the death bands (§3.7), the §6 death reporting rate and the
   §7 death backfill tail — but it is deliberately *not* in the median, because it has now been withheld
   for nine consecutive bulletins.
6. **Provincial closure for the observed part of week 45.** Observed 3–7 November provincial new
   confirmations: Ituri 23+30+28+47+24 = **152**; North Kivu 36+36+32+24+12 = **140**; Haut-Uélé
   3+6+1+4+5 = **19**; Tshopo 1+1 = **2**; Nord-Ubangi (Yakoma) **1**. Sum **314**; plus 2 November's
   unattributed **74** = **388** = the series' 10 920 − 10 532 ✓

## 3. Numbers (`forecasts/all/numbers/2026-11-10.csv`)

### 3.1 Weekly (Sunday) series — W(0) needs a one-day nowcast

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 09-20 | 38 | 7 733 | 3 732 | 475 | 222 | 0.467 |
| 09-27 | 39 | 8 116 | 3 924 | 383 | 192 | 0.501 |
| 10-04 | 40 | 8 603 | 4 148 | 487 | 224 | 0.460 |
| 10-11 | 41 | 9 066 | 4 381 | 463 | 233 | 0.503 |
| 10-18 | 42 | 9 552 | 4 602 | 486 | 221 | 0.455 |
| 10-25 | 43 | 10 060 | 4 887 | 508 | 285 | 0.561 |
| 11-01 | 44 | 10 532 | 5 126 | **472** | **239** | 0.506 |
| **11-08** | **45** | **~10 986** | **~5 356** | **~454** | **~230** | **0.507** |

Observed days of week 45 (2–7 November, six of seven): cases **388** (= 10 920 − 10 532), deaths **197**
(= 5 323 − 5 126). Only Sunday 8 November is unobserved.

**The Sunday nowcast, and the correction of last round's largest error.** Observed Monday–Saturday means
are **388/6 = 64.667 cases/day** and **197/6 = 32.833 deaths/day**. The Sunday-to-own-week-Mon–Sat-mean
ratio over the last eight weeks is, for cases, **0.677 (09-13), 0.884, 0.880, 0.827, 1.408, 1.496, 1.398,
0.958 (11-01)** — eight-week mean **1.066**, median **0.921**; for deaths **0.843, 1.048, 0.817, 1.074,
1.436, 1.367, 1.155, 0.639** — mean **1.047**, median **1.061**. Last round read the three Sundays at
1.40–1.50 as a regime and used **1.33**; the realised 1 November Sunday was **65 cases (ratio 0.958)** and
**23 deaths (ratio 0.639)**. The series is plainly bimodal rather than regime-shifted, so this round
reverts to the long-run mean, shaded down by the fact that in a declining week the seventh day sits below
the Mon–Sat centroid (a −3%/week trend implies ≈0.98 on its own): **ratio 1.02 for both metrics**.
⇒ Sunday cases = 64.667 × 1.02 = 65.96 ≈ **66**; Sunday deaths = 32.833 × 1.02 = 33.49 ≈ **33**.
⇒ **W(0) = 388 + 66 = 454 cases and 197 + 33 = 230 deaths**; nowcast cumulative at 8 November
**10 986 / 5 356**. The Sunday is **14.5% of the case week and 14.3% of the death week**, so its error is
bounded: a Sunday anywhere in 45–90 cases moves W(0) only between 433 and 478.

**Provincial decomposition.** The 2 November gap (74 cases) and the Sunday (66) are allocated by the
observed 3–7 November provincial shares (Ituri 152/314 = 48.41%, North Kivu 44.59%, Haut-Uélé 6.05%,
Tshopo 0.64%, Nord-Ubangi 0.32%): Ituri 36 + 32, North Kivu 33 + 29, Haut-Uélé 4 + 4, Tshopo ~1 + ~0,
others ~0 + ~0 (sum 74 + 66 = 140 ✓). Week 44 is split exactly, because 1 November's 65 are given by
province (North Kivu 39, Ituri 19, Haut-Uélé 7):

| Province | wk 42 | wk 43 | wk 44 | wk 45 | wk45/wk44 |
|---|---|---|---|---|---|
| Ituri | 265 | 246 | **220** | **220** | 1.000 |
| North Kivu | 173 | 231 | **209** | **202** | 0.967 |
| Haut-Uélé | 32 | 20 | **31** | **27** | 0.871 |
| Tshopo | 14 | 10 | **9** | **3** | 0.333 |
| Bas-Uélé + Ubangis | 2 | 1 | **3** | **2** | 0.667 |
| **Total** | **486** | **508** | **472** | **454** | **0.962** |

### 3.2 Artifact separation — this week the artifact runs the *other* way

Week 45 has five laboratory-reported days (3–7 November; 2 November transmitted nothing), so the
comparison is on **per-reported-day rates** against week 44's six Monday–Saturday days.

* **National:** samples analysed **2 635/6 = 439.2/day → 2 300/5 = 460.0/day (+4.7%)**; positivity
  **404/2 635 = 15.33% → 314/2 300 = 13.65% (−11.0%)**. (wk45 samples 441+526+454+456+423 = 2 300;
  positives 62+73+62+76+41 = 314.)
* **Ituri:** 1 293/6 = 215.5/day → 961/4 = 240.3/day **(+11.5%)**; positivity **201/1 293 = 15.54% →
  128/961 = 13.32% (−14.3%)**. Last round Ituri's per-test signal had *reversed upward*; it has reversed
  back down, and harder.
* **North Kivu:** positivity 170/1 155 = **14.72%** in week 44 against **14.5% (4 Nov)** and **13.8%
  (5 Nov)** — flat to slightly down on a larger base (249 and 279 samples received).
* **The last observed day is the lowest in weeks:** 7 November, **41 of 423 samples = 9.7% positivity**,
  a 42.3% fall on the previous day in INSP's own words.
* **The sampling pipeline has caught up:** samples analysed (1 877 over 3–6 November) against validated
  suspected cases (502+539+559+506 = **2 106**) is **0.891**, against week 44's **0.821** and week 43's
  0.980. The residual shortfall is 2 106 − 1 877 = **229 over four days ≈ 400/week**; at 13.65%
  positivity that is ≈ **55 deferred cases/week**, down from ≈88 last week.
* **Effort at the front of the cascade rose:** alerts **3 505/day (WHO, wk 44) → 3 983/day (wk 45,
  +13.6%)**, verification 100 / 100 / 99.9 / **92.3%**, investigation of validated suspects 100 / 100 /
  97.7 / 100%.

**Reading.** Every component moves the same way and the opposite way from last week: **more tests, lower
positivity, fewer confirmations, a better sampling ratio, more alerts**. That is the signature of
incidence falling faster than detection, not of detection falling behind incidence. **The decline is
accepted as real.** Against it, three measured negatives are carried in the upper tail rather than the
median: contact follow-up fell to **83.9 / 82.6 / 82.6 / 75.4%** (mean **81.1%**, against 85.7%) with
contacts under follow-up down **39 667 → 33 053 (−16.7%)**; verification dropped to **92.3%** on
6 November (321 alerts unverified); and the security record is worse, not better (ADF attack emptying a
Beni observation site of high-risk contacts 5–6 November; the Meteo treatment centre invaded at Kisangani
4 November; a body-seizure attempt and suspended response at Bafwasende 5 November; ring opening blocked
at Isiro; the Iga Barriere point of control silenced by gunfire 1 November). **Tshopo's collapse from 9
to 3 cases is read as detection failure, not elimination**, and is partly reversed in the median path.

### 3.3 Growth, doubling time, Rt proxy

With W(0) = **454** cases (ln 454 = 6.118097; ln 472 = 6.156979; ln 508 = 6.230481; ln 486 = 6.186209;
ln 463 = 6.137727; ln 487 = 6.188265; ln 383 = 5.948035; ln 475 = 6.163315):
* 1-week: 454/472 = **0.961864** → r = ln(0.961864)/7 = −0.038882/7 = **−0.00555457/day**.
* 2-week: (454/508)^(1/2) = **0.945358** → r = **−0.00780729/day**.
* Log-linear fits (slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²): **3 wk (43–45)** −0.112384/2 = **−0.056192 (−5.46%/wk)**;
  **4 wk** −0.138919/5 = **−0.0277838 (−2.74%/wk)**; **5 wk** −0.068490/10 = **−0.0068490 (−0.68%/wk)**;
  **6 wk** −0.124406/17.5 = **−0.0071089 (−0.71%/wk)**; **7 wk** +0.540368/28 = **+0.0193003 (+1.95%/wk)**;
  **8 wk** +0.451662/42 = **+0.0107539 (+1.08%/wk)**. The two long windows are positive only because
  week 39 (383) sits anomalously low inside them.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.77778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  r = −0.00555457 → exp(2.77778 × ln 0.970039) = exp(−0.084497) = **0.919**;
  r = −0.00802743 (3-wk fit) → exp(−0.123100) = **0.884**;
  r = −0.00396911 (4-wk) → exp(−0.060180) = **0.942**;
  r = −0.00097843 (5-wk) → exp(−0.014716) = **0.985**;
  r = −0.00101556 (6-wk) → exp(−0.015275) = **0.985**;
  r = +0.00275719 (7-wk) → exp(+0.041053) = **1.042**;
  r = +0.00153627 (8-wk) → exp(+0.022950) = **1.023**.
  **Rt proxy 0.88–1.04, centred ≈ 0.96** (last round 0.95–1.12, centred 1.02). At the 4-week fit the
  halving time is ln2/0.00396911 = **175 days**; the decline is shallow, not collapsing.
* Deaths (ln 230 = 5.438079; ln 239 = 5.476464; ln 285 = 5.652489; ln 221 = 5.398163; ln 233 = 5.451038;
  ln 224 = 5.411646; ln 192 = 5.257495): 1-week 230/239 = **0.962343**; 2-week (230/285)^(1/2) =
  **0.898342**. Fits: **3 wk** −0.214410/2 = **−0.107205 (−10.17%/wk)**; **4 wk** −0.028139/5 =
  **−0.0056278 (−0.56%)**; **5 wk** +0.052383/10 = **+0.0052383 (+0.53%)**; **7 wk** +0.872839/28 =
  **+0.0311728 (+3.17%)**. Rt proxies **0.92 (1 wk), 0.79 (2–3 wk), 0.99 (4 wk), 1.07 (7 wk)** — envelope
  **0.79–1.07, centred ≈ 0.94**. The 3-week death fit is dominated by reversion from week 43's 285 spike.

### 3.4 Scoring the previous round (`forecasts/all/*/2026-11-03.csv`)

The prior `+1` leg ran 2026-10-31 → 2026-11-08 (8 days) with case median **617** (cumulative 11 084;
50% 11 021–11 152; 90% 10 922–11 343) and death median **319** (cumulative 5 422; 50% 5 385–5 466;
90% 5 331–5 635). Realised = 10 920 at 11-07 plus this round's Sunday nowcast of 66 = **~10 986 cases**;
5 323 + 33 = **~5 356 deaths**; i.e. legs of **~519 cases and ~253 deaths** against 617 and 319.

* **Cases: too high by 16%.** 10 986 sits just below the prior's **lo70 (10 990)**, i.e. at about the
  **14th percentile**. The miss decomposes cleanly: (i) the Sunday ratio of 1.33 produced 90 against a
  realised 65 (−25 cases); (ii) the central multipliers were set *up* (+1.5% Ituri, +4.0% North Kivu) on
  the "flat headline is a testing contraction" argument, and the testing indicators reversed within the
  week; (iii) a +15 backlog allowance was added and did not print. **Lessons applied:** the Sunday ratio
  reverts to **1.02** (§3.1); the component multipliers are set **negative** (§3.5); the backlog
  allowance is cut to **+5** and justified on a *measured, smaller* shortfall.
* **Deaths: too high by 26%.** 5 356 sits between the prior's **lo80 (5 352)** and **lo70 (5 366)**, i.e.
  at about the **11th percentile**. The death:case ratio assumption (0.520) was almost exactly right —
  the realised ratio was 253/519 = **0.487** on the 8-day bridge and **0.507** for week 45 — so the death
  miss is inherited from the case miss plus the Sunday, not from the ratio. **Lesson applied:** the ratio
  path is kept essentially flat at **0.510**, and the death error is treated as a case-path error.
* **The directional lesson.** Two rounds in a row, the *per-test* argument has flipped sign within one
  week (wk43 → wk44 → wk45: positivity 13.78% → 15.33% → 13.65%). A single week's per-test move is
  therefore **not** sufficient to re-centre a median. This round the move is corroborated by four
  independent indicators moving together (volume, positivity, samples-to-suspects, alerts), which is why
  it is used; but σ is **not** narrowed on that account, because the indicator is demonstrably oscillatory.
* **Turning points, cases.** Realised W(+1) = **~454** (week 45). The prior's thresholds were 472.15 /
  497.0 / 521.85 on a W(0) of 497, so 454 lands in **`peak_decline`** (454/497 = 0.913 < 0.95). The prior
  gave `peak_decline` **0.20** — its *lowest*-ranked regime; its modal regime, `reacceleration` (0.40),
  did not occur. **Second consecutive round in which `reacceleration` was modal and did not occur.**
* **Turning points, deaths.** Realised W(+1) = **230**; 230/261 = 0.881 < 0.95 ⇒ **`peak_decline`**, to
  which the prior gave **0.26**. Its modal death regime, `reacceleration` (0.37), did not occur.
* **Diagnosis and correction.** The prior's regime mass followed its median path, which was set upward on
  a since-reversed argument. The structural asymmetry — narrow bands at k = 1 against a weekly log-sd of
  0.14 — is retained, because the specification classifies on the **endpoint**; but the *location* of the
  distribution now sits on a declining path, which moves mass from `reacceleration` toward `peak_decline`
  (cases at `+4`: reacceleration 0.25 against the prior's 0.33; peak_decline 0.32 against 0.17).
* **Underreporting.** The prior lowered the case rate to 0.585 on three reversed indicators. All three
  have now re-reversed *favourably* (samples-to-suspects 0.821 → 0.891, testing volume up, alerts up), so
  the rate is raised to **0.595** — but σ is held wide at 0.50, because three weekly reversals in a row is
  itself the finding.
* **Late reporting.** The prior decelerated the case curve to a 4.8-day median on the sampling drag; the
  drag has eased, so the curve is re-accelerated to **4.5 days**, giving `unreported_this_week`
  **0.698 → 0.680**. Deaths move **0.195 → 0.185** on unchanged burial coverage and complete North Kivu
  post-mortem swabbing, partly offset by Tshopo's body-seizure incidents.
* **Spillover.** **No neighbour recorded a confirmed case in the seven days to the cutoff**; no new
  neighbour record exists in `spread_summary.json` and Uganda remains `ended` at 2026-06-21, so all nine
  neighbour series scored as non-events, consistent with prior `+1` probabilities of 0.078 (Uganda) down
  to 0.002. The prior's central judgement — that the Ugandan travel histories of the Kenyan and Nigerian
  index cases justified raising Uganda — is **now partly falsified by the passage of time**: both transits
  occurred 2–3 October, the maximum incubation window closed in late October, and no Ugandan case
  appeared. Uganda is reduced (§5).

### 3.5 Central path — component model

Legs: `+1` = **Sunday 8 November + week 46** (8 days); `+2` = week 47; `+3` = week 48; `+4` = week 49.

| Component | wk 44 | wk 45 | wk 46 | wk 47 | wk 48 | wk 49 |
|---|---|---|---|---|---|---|
| Ituri | 220 | **220** | 216 (×0.98) | 211 (×0.98) | 207 (×0.98) | 203 (×0.98) |
| North Kivu | 209 | **202** | 196 (×0.97) | 190 (×0.97) | 184 (×0.97) | 179 (×0.97) |
| Haut-Uélé | 31 | **27** | 27 | 27 | 26 | 26 |
| Tshopo | 9 | **3** | 5 | 6 | 6 | 6 |
| Bas-Uélé + Ubangis | 3 | **2** | 3 | 3 | 4 | 4 |
| **Subtotal** | **472** | **454** | **447** | **437** | **427** | **418** |
| Backlog allowance | — | — | **+5** | — | — | — |
| **Total** | **472** | **454** | **452** | **437** | **427** | **418** |

Multiplier justification.
**Ituri −2%/week.** Level flat at 220 for two weeks, but the per-test signal fell **15.54% → 13.32%** on
an **11.5% larger** daily sample base — the clearest single piece of evidence in the file. Mandima (18 and
14 cases on the two latest days), Bunia and Rwampara remain the drivers and all reported on 6–7 November,
so transmission is not extinguished; burials are performed on only **58.9–72.2%** of alerts and Mambasa is
holding supplies at the health-zone office for security, so the decline is held shallow rather than
extrapolated from the −14% per-test move.
**North Kivu −3%/week.** 231 → 209 → 202, with positivity flat-to-down on a larger base. Front-line
vaccination has accelerated sharply in the Beni focus — **1 000 → 2 266 of a 7 105 sub-target (14.1% →
31.9%) in five days** — which plausibly damps facility amplification; 301 health-worker cases stand at the
latest consolidation, so this is a real if modest contribution. Held back from a steeper decline by the
**ADF attack of 5–6 November that scattered high-risk contacts from an observation site in Beni**, by the
province's lowest-in-country contact follow-up, and by Butembo leadership mistrust.
**Haut-Uélé flat at ~27.** 20 → 31 → 27 is noise around ~27. Isiro cannot open rings for community
resistance (4 and 5 November) while Pawa opened four; the Magambe point of control is at a standstill for
the providers' strike with only 9 of 12 points of control reporting; a confirmed front-line worker at
Bolebole remains outside dedicated care on family refusal. Neither improving nor clearly worsening.
**Tshopo 3 → 5 → 6.** The fall from 9 to 3 coincides with a treatment centre being invaded to seize a
body (4 November), a second body-seizure attempt at Bafwasende with **response activities suspended**
(5 November), and only 2 of 5 reported days registering any case. Detection, not elimination; a partial
recovery is the central call.
**Bas-Uélé + Ubangis 2 → 3 → 4.** Nord-Ubangi's cumulative total rose **6 (29 Oct) → 8 (4 Nov) → 9
(6 Nov)** with **Yakoma's first dated confirmation on 6 November**; Bas-Uélé has reported no confirmed
case in 21 days but holds **36–51 suspected cases isolated in health facilities with its standardised
treatment centre still under construction** — a reservoir of pending confirmations. The slowest-declining
(indeed rising) component.

**Backlog allowance: +5 cases at `+1` only.** The measured week-45 sampling shortfall is 229 validated
suspects over four days ≈ 400/week ≈ **55 cases** at 13.65% positivity, but the *ratio improved*, so the
stock of deferred cases is shrinking rather than growing; only a small residue is assumed to print inside
the window. This is a deliberate cut from last round's +15, which did not print.

⇒ Adopted weekly medians **452 / 437 / 427 / 418**. Week-on-week **0.9956, 0.9668, 0.9771, 0.9789**; mean
(418/454)^(1/4): ln(0.920705) = −0.082620, /4 = −0.020655, exp = **0.979557, i.e. −2.04%/week**. Implied
r = −0.020655/7 = **−0.00295071/day** ⇒ Rt = exp(2.77778 × ln 0.984066) = exp(−0.044617) = **0.956**.
**Median Rt ≈ 0.96 at every horizon** — exactly the centre of the §3.3 envelope (0.88–1.04), and above
the −5.5%/week of the shortest fit because that fit is reversion from the week-43 spike.

**Legs.** `+1` = 66 (Sunday) + 452 = **518**; `+2` = **437**; `+3` = **427**; `+4` = **418**.
Cumulative cases: 10 920 + 518 = **11 438**; + 437 = **11 875**; + 427 = **12 302**; + 418 = **12 720**.
Daily rates 64.8, 62.4, 61.0, 59.7 cases/day against the current 454/7 = 64.9/day.
Four-week-equivalent total 1 800 over 29 days = 62.1/day, i.e. **−4.3%** on the current rate.

### 3.6 Deaths (data-estimated death:case ratio)

Weekly deaths ÷ weekly new cases: 0.467 (wk38), 0.501, 0.460, 0.503, 0.455, **0.561** (wk43), **0.506**
(wk44), **0.507** (wk45). Two-week mean (239+230)/(472+454) = 469/926 = **0.50648**; four-week
(285+239+230+221)/(508+472+454+486) = 975/1 920 = **0.50781**. Cumulative CFR **48.753% (10-31) →
48.746% (11-07)**, i.e. it has **stopped rising**.

**The week-43 step up has fully unwound and the ratio is now the most stable quantity in the file**: two
consecutive weeks at 0.506 and 0.507. The mechanical reason is visible in the daily splits — **117 of the
182 confirmed deaths reported on 1 and 3–7 November (64.3%) are community deaths confirmed by post-mortem
swab**, and such a death is simultaneously a new confirmed case, so roughly two-thirds of the death series
is contemporaneous with the case series by construction rather than lagged.

**Path adopted: 0.510 at every horizon.** Just above the realised 0.5065–0.5070, because the remaining
~36% of deaths (those occurring in treatment centres among already-confirmed patients) *do* lag a
declining case curve and therefore lift the contemporaneous ratio slightly. Against a larger lift: the
community share is stable and there is no compositional drag left between the two main provinces.
New deaths: `+1` = 33 (Sunday) + 452 × 0.510 = 33 + 230.5 = **264**; `+2` = 437 × 0.510 = 222.9 = **223**;
`+3` = 427 × 0.510 = 217.8 = **218**; `+4` = 418 × 0.510 = 213.2 = **213**. Cumulative deaths
**5 587, 5 810, 6 028, 6 241**; cumulative CFR 5 587/11 438 = **48.846%** → 5 810/11 875 = **48.926%** →
6 028/12 302 = **49.000%** → 6 241/12 720 = **49.065%** — a rise of **+0.319 points** on the anchor's
48.746%, i.e. **+0.077 points/week**, consistent with a forward weekly ratio (0.510) sitting above the
cumulative stock ratio (0.487). In weekly level terms the death path is 231, 223, 218, 213 against
W(0) = 230, i.e. (213/230)^(1/4) = exp(−0.076790/4) = **0.98099, −1.90%/week** — coherent with the case
path's −2.04% under a flat ratio.

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is M × exp(zσ) on the standard-normal z-ladder
(±0.1257, ±0.2533, ±0.3853, ±0.5244, ±0.6745, ±0.8416, ±1.0364, ±1.2816, ±1.6449 for the 10%…90%
intervals), with explicit tail inflation at the 80% and 90% levels.

**σ is calibrated to the measured weekly volatility of this series.** The eight observed week-on-week log
ratios (wk37→45) for cases are −0.185743, −0.215281, +0.240227, −0.050540, +0.048484, +0.044275,
−0.073502, −0.038882; mean **−0.0288703**, Σ(deviations²) = **0.145667**, sample sd = √(0.145667/7) =
**0.1443**. For deaths the same calculation on −0.246296, −0.145182, +0.154151, +0.039392, −0.052879,
+0.254326, −0.176025, −0.038384 gives mean **−0.0263621**, Σ(deviations²) = **0.201431**, sd =
√(0.201431/7) = **0.1696**. **Death volatility again exceeds case volatility (0.170 vs 0.144)**, so death
σ is set above case σ at every horizon on measured rather than assumed grounds.

**Adopted σ** — cases **0.150/0.150** (down/up) at `+1`, **0.220/0.225** at `+2`, **0.272/0.282** at `+3`,
**0.315/0.330** at `+4`; deaths **0.175/0.185**, **0.248/0.265**, **0.300/0.325**, **0.345/0.375**. Tail
inflation beyond the lognormal: cases ×0.97/×1.03 at the 80% level and ×0.92/×1.10 at the 90% level;
deaths ×0.97/**×1.06** and ×0.92/**×1.18**, the asymmetry carrying the withheld **+314**.

**How the width changes across horizons, and why.**
* **`+1` is the narrowest** (90% case leg 372–729 around 518, ×0.72 to ×1.41). It is an **8-day bridging
  leg** containing one nowcast day (12.7% of the leg) and one unobserved week; σ of 0.150 is just above
  the one-week measured sd of 0.1443, carrying the nowcast variance plus trend uncertainty.
* σ grows to 0.220 at `+2`, 0.272 at `+3` and 0.315 at `+4` — close to the √k accumulation of a random
  walk in logs (0.150 × √2 = 0.212, × √3 = 0.260, × √4 = 0.300), inflated for trend uncertainty and then
  damped for mean reversion. Widths are **marginally narrower than last round** because measured
  volatility fell (0.154 → 0.144 for cases, 0.174 → 0.170 for deaths) as the week-39/43 outliers aged out
  of the window — not because confidence in the direction has increased.
* Six identified mechanisms drive the tails rather than generic noise:
  (i) **the residual week-45 sampling shortfall** — ~400 unsampled validated suspects ≈ 55 cases —
  printing if the pipeline over-corrects (upper tail; a tenth is already in the median);
  (ii) **the contact-follow-up deterioration** (85.7% → 81.1%, 75.4% on 6 November, contacts under
  follow-up −16.7%) and the **ADF attack that scattered high-risk contacts in Beni**, which can generate
  unobserved chains that surface 2–3 weeks out (upper tail, weighted to `+3`/`+4`);
  (iii) **the withheld +314 death harmonisation**, which can re-enter the national cumulative on any
  single day within the window (death upper tail only — the reason hi80/hi90 are inflated ×1.06 and ×1.18
  for deaths against ×1.03 and ×1.10 for cases);
  (iv) **Tshopo's suspended response and body seizures**, and Bas-Uélé's 36–51 isolated suspects with no
  functional treatment centre, which can print as a batch (upper tail) or stay unreported (lower tail);
  (v) **the providers' strike and the points-of-control closures** (Magambe, Iga Barriere, 9 of 12
  Haut-Uélé posts reporting), a mechanical reporting-failure channel (lower tail);
  (vi) **retrospective corrections of either sign** — +3 (Yakoma, 28 October), −10 (21 October),
  +369 (22 July) bracket the observed case range (both tails).

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (8 d) | 372 | 468 | **518** | 573 | 729 |
| cases +2 | 280 | 377 | **437** | 509 | 696 |
| cases +3 | 251 | 355 | **427** | 516 | 747 |
| cases +4 | 229 | 338 | **418** | 522 | 791 |
| deaths +1 (8 d) | 182 | 235 | **264** | 299 | 422 |
| deaths +2 | 136 | 189 | **223** | 267 | 407 |
| deaths +3 | 122 | 178 | **218** | 271 | 439 |
| deaths +4 | 111 | 169 | **213** | 274 | 466 |

Worked cumulative example at `+4` (cases): lo90 = 10 920 + (372+280+251+229) = 10 920 + 1 132 = **12 052**;
median = 10 920 + (518+437+427+418) = 10 920 + 1 800 = **12 720**; hi90 = 10 920 + (729+696+747+791) =
10 920 + 2 963 = **13 883**.

**Scenario anchoring of the 90% legs.** A sustained **−10%/week** from 454 gives week 46 = 409 and a `+1`
leg of 66 + 409 = **475**, between lo50 (468) and lo40 (479) — about the 27th percentile; over four weeks
it gives 454 → 409 → 368 → 331 → 298 and a `+4` leg of **298**, between lo80 (271) and lo70 (302) — about
the 14th percentile. A return to **flat at 454** gives a `+4` leg of 454, between hi20 (454) and hi30
(475) — about the 60th percentile. Implied sustained weekly ratios off the `+4` leg: (229/454)^(1/4) =
**0.841 (−15.9%/week)** at lo90 and (791/454)^(1/4) = **1.149 (+14.9%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at `+4`:** lo90 5 874/12 052 = **48.74%**,
lo50 6 094/12 458 = **48.92%**, median **49.07%**, hi50 6 434/13 040 = **49.34%**,
hi90 7 057/13 883 = **50.83%** — all at or above the observed 48.746%, as the median path requires, and
all far below the known-outcome CFR of **64.42%**.

## 4. Turning points (`forecasts/all/turning_points/2026-11-10.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 383 → 487 → 463 → 486 → 508 → 472
→ **454**; week-on-week ratios **1.272, 0.951, 1.050, 1.045, 0.929, 0.962**; Rt proxies **0.92** (1 wk),
**0.88** (3-wk fit), **0.94** (4 wk), **0.985** (5 and 6 wk), **1.04** (7 wk), **1.02** (8 wk);
log-linear fits **−5.46% (3 wk), −2.74% (4 wk), −0.68% (5 wk), −0.71% (6 wk), +1.95% (7 wk), +1.08%
(8 wk)**. The per-test test (§3.2) puts the *real* per-reported-day change at **−11.0% positivity
nationally on a 4.7% larger sample base**, with Ituri at **−14.3% per test on an 11.5% larger base**.
**The current regime is a shallow, genuine decline of about −2 to −3%/week, now corroborated rather than
contradicted by the detection indicators.** *Deaths:* weekly confirmed deaths 192 → 224 → 233 → 221 → 285
→ 239 → **230**; ratios **1.167, 1.040, 0.948, 1.290, 0.839, 0.962**; measured weekly log-sd **0.170**
against cases' **0.144**; fits **−10.17% (3 wk), −0.56% (4 wk), +0.53% (5 wk), +3.17% (7 wk)**.
**The current regime for deaths is the same shallow decline, with the week-43 spike now fully unwound**,
on a stable community share (64.3%) and a death:case ratio pinned at 0.506–0.507 for two weeks.

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now (W(0) = **454**
cases, **230** deaths), not by the extreme touched; up-then-down paths that end net-flat are `plateau`.
Because the present regime is already a mild *decline*, the mapping is: a materially steeper sustained
decline is `peak_decline`; an arrest of the decline is `plateau`; renewed growth is `reacceleration`.
Bands are separated by **sustained weekly ratios ρ = (W(+k)/W(0))^(1/k)**, fixed in ρ across horizons so
that the level bands widen with k in step with σ:

*Cases.*
* `continued_trend`: **ρ ∈ [0.945, 1.00)** — the present shallow decline persists. Brackets the 1-week
  ratio (0.962), the 4-week fit (0.9726), the 5- and 6-week fits (0.993) and the median path (0.9796).
* `peak_decline`: **ρ < 0.945** — a sustained decline steeper than −5.5%/week (the 3-week fit, 0.9454,
  sits on this boundary, which is where it belongs: it is spike reversion).
* `plateau`: **ρ ∈ [1.00, 1.035)** — the decline is arrested, endpoint net flat to marginally up.
* `reacceleration`: **ρ ≥ 1.035** — renewed sustained growth above +3.5%/week.
* Level thresholds (454 × 0.945^k, 454, 454 × 1.035^k): `+1` **429.03 / 454.00 / 469.89**;
  `+2` **405.43 / 454.00 / 486.34**; `+3` **383.13 / 454.00 / 503.36**; `+4` **362.06 / 454.00 / 520.98**.

*Deaths.* Same construction with the bands widened by the ratio of measured sds (0.170/0.144 = 1.18):
`peak_decline` ρ < **0.935**; `continued_trend` **[0.935, 1.00)**; `plateau` **[1.00, 1.042)**;
`reacceleration` ρ ≥ **1.042**. Level thresholds: `+1` **215.05 / 230.00 / 239.66**;
`+2` **201.07 / 230.00 / 249.73**; `+3` **188.00 / 230.00 / 260.21**; `+4` **175.78 / 230.00 / 271.14**.

**Derivation from the Numbers distribution (not from the median).** Each leg's 19 quantiles is converted
to a **weekly rate** W(+k) and the probability mass below each level threshold is read off by linear
interpolation on the quantile ladder, so **every path is classified**. At `+2..+4` the legs are already
weekly rates (the backlog allowance is part of the *reported* weekly rate, and the specification states
that the regimes are defined on the reported series, so reporting artifacts can change them). At `+1` the
8-day bridge is converted **proportionally**: W(+1) = leg × (1 − 66/518) = leg × **0.872587** for cases
and leg × (1 − 33/264) = leg × **0.875** for deaths. The proportional conversion is coherent with the
multiplicative model and is the one approximation in this step.

*Cases `+1`* (ladder in weekly rates: 324.6, 362.1, 386.6, 398.8, 408.4, 418.0, 426.7, 435.4, 443.3,
452.0, 460.7, 469.5, 479.0, 488.6, 499.0, 513.1, 527.9, 564.6, 636.1 at p = 0.05…0.95):
P(W < 429.03) = 0.35 + 0.05 × (429.03 − 426.7)/(435.4 − 426.7) = 0.35 + 0.05 × 0.268 = **0.363**;
P(W < 454.00) = 0.50 + 0.05 × (454.0 − 452.0)/(460.7 − 452.0) = **0.5115**;
P(W < 469.89) = 0.60 + 0.05 × (469.89 − 469.5)/(479.0 − 469.5) = **0.6021**.
⇒ peak_decline **0.363**, continued_trend 0.5115 − 0.3634 = **0.148**, plateau 0.6021 − 0.5115 =
**0.091**, reacceleration 1 − 0.6021 = **0.398**. Rounded to 0.36 / 0.15 / 0.09 / 0.40 (sum 1.00).
*Cases `+2`*: P(<405.43) = 0.35 + 0.05 × 4.43/12 = **0.369**; P(<454) = 0.55 + 0.05 × 4/13 = **0.5654**;
P(<486.34) = 0.65 + 0.05 × 9.34/15 = **0.6811** ⇒ 0.37 / 0.20 / 0.12 / 0.31.
*Cases `+3`*: P(<383.13) = 0.30 + 0.05 × 13.13/15 = **0.3438**; P(<454) = 0.55 + 0.05 × 12/17 =
**0.5853**; P(<503.36) = 0.70 + 0.05 × 8.36/21 = **0.7199** ⇒ 0.35 / 0.24 / 0.13 / 0.28.
*Cases `+4`*: P(<362.06) = 0.30 + 0.05 × 8.06/16 = **0.3252**; P(<454) = **0.600** (454 is exactly hi20);
P(<520.98) = 0.70 + 0.05 × 23.98/25 = **0.7480** ⇒ 0.32 / 0.28 / 0.15 / 0.25.
*Deaths `+1`* (weekly rates = leg × 0.875: 159.3 … 369.3): P(<215.05) = 0.30 + 0.05 × 4.15/5.2 =
**0.3399**; P(<230) = 0.45 + 0.05 × 4.2/5.2 = **0.4904**; P(<239.66) = 0.55 + 0.05 × 3.36/6.1 =
**0.5776** ⇒ 0.34 / 0.15 / 0.09 / 0.42.
*Deaths `+2`*: P(<201.07) = 0.30 + 0.05 × 5.07/7 = **0.3362**; P(<230) = 0.50 + 0.05 × 7/8 = **0.5438**;
P(<249.73) = 0.65 + 0.05 × 2.73/9 = **0.6652** ⇒ 0.34 / 0.21 / 0.12 / 0.33.
*Deaths `+3`*: P(<188) = 0.30 + 0.05 × 2/8 = **0.3125**; P(<230) = 0.55 + 0.05 × 3/10 = **0.565**;
P(<260.21) = 0.70 + 0.05 × 1.21/12 = **0.7050** ⇒ 0.31 / 0.25 / 0.14 / 0.30.
*Deaths `+4`*: P(<175.78) = 0.25 + 0.05 × 6.78/9 = **0.2877**; P(<230) = 0.55 + 0.05 × 7/11 = **0.5818**;
P(<271.14) = 0.70 + 0.05 × 12.14/15 = **0.7405** ⇒ 0.29 / 0.29 / 0.16 / 0.26.

**Reading the result.** `continued_trend` rises monotonically with horizon (cases 0.15 → 0.28; deaths
0.15 → 0.29) because the ρ-bands widen in level terms faster than σ grows, so a multi-week average is a
better-identified object than a single week. `reacceleration` is the modal regime at `+1` for both metrics
(0.40 / 0.42) purely because one week of noise with log-sd 0.144–0.170 easily clears a +3.5%/+4.2%
threshold; it falls to 0.25/0.26 by `+4`, where it would require a genuine sustained rebound — and it is
**8 points lower for cases at `+4` than last round** (0.33 → 0.25) precisely because the central path has
been re-centred downward. `peak_decline` is correspondingly up (cases `+4` 0.17 → 0.32). Probabilities are
point-in-time and need not be monotone; `peak_decline` for cases peaks at `+2` (0.37) and then falls,
because a steepening decline is most likely to be visible soon after the spike reversion and is harder to
sustain at that rate for four weeks.

## 5. Spillover (`forecasts/all/spread/2026-11-10.csv`)

**Event windows.** Both events are defined as occurring **after the information cutoff (2026-11-10) and by
`horizon_date`**, so the exposure windows are **5 / 12 / 19 / 26 days = 0.714 / 1.714 / 2.714 / 3.714
weeks**. Each neighbour is given a constant weekly hazard *h* of a first reported importation, with
cumulative P(+k) = 1 − (1 − h)^(weeks), which is automatically non-decreasing.

**Evidence base at the anchor.**
* **No neighbour has reported a confirmed case since Uganda's last on 2026-06-21** — 139 case-free days,
  with Uganda's outbreak declared over on 28 July 2026 and 831/831 contacts completed.
* **Exportation precedent in this outbreak**: Uganda (15 imported + 5 local, May–June), France (medevac,
  June), **Kenya (9 confirmed, 2 deaths, Nairobi; last confirmed case 19 October)**, **Nigeria (1
  imported, Abuja, 20 October, no secondary transmission)**, Switzerland (medevac 26 October), **United
  Kingdom (medevac from Bunia, reported 5 November)**. Five of the six recent events were **air** events
  to non-neighbours or medevacs. **None of the six is a land importation into a neighbour since June.**
* **The two Uganda transits have now expired without a Ugandan case.** Kenya's index travelled Beni →
  Kampala by road on 2 October and flew Entebbe–Nairobi on 3 October; Nigeria's index was in Uganda from
  19 September and left on 3 October, her virus near-identical to Kenya's. Both exposure windows closed in
  late October; Uganda has reported nothing. This is the single largest change from last round and it is
  a **downgrade**.
* **DRC trajectory near each border (from §3.1/§3.5).** Uganda-facing zones: **Mahagi active (last case
  4 November)**, **Mutwanga/Kasindi–Bwera active (6 November)**, Tchomia (29 October), **Aru silent since
  25 October**, Ariwara `ended`. South-Sudan-facing: Aru (25 October) and **Dungu `ended` (18 September)**
  — the frontier is quiet. CAR-facing: **Nord-Ubangi is the one expanding focus in the country** (6 → 8 →
  9 cases; **Yakoma, on the Ubangi, confirmed a case on 6 November**), while Bas-Uélé has reported nothing
  for 21 days. Republic-of-the-Congo-facing: **Sud-Ubangi silent since 22 September**, lowest screening
  coverage in the country. Rwanda/Burundi/Tanzania-facing: **South Kivu `ended` since 29 May**; North
  Kivu's affected zones (Beni, Butembo, Lubero, Biena, Kalunguta, Mabalako, Oicha, Alimbongo, Kayna,
  Mutwanga) lie north and west of the Rwanda border. Angola/Zambia: no affected province within ~1 500 km.
* **Movement and control.** DRC screens **255 806 – 276 403 travellers/day at 96–98%**, but reporting
  completeness is only **79–84%**, **620 travellers (3.9%) refused screening in Haut-Uélé on 5 November
  (36% at Bangwene)**, the **Magambe point of control is closed by the providers' strike**, only **9 of
  12 Haut-Uélé posts report**, and **gunfire stopped all control at Iga Barriere (Nizi) on 1 November**.
* **Preparedness (WHO, 18 October).** DRC and Kenya Priority 1A; **Uganda, CAR, South Sudan, Republic of
  the Congo, Burundi, Rwanda Priority 1B**; Angola, Ethiopia, Tanzania, Zambia Priority 2; regional
  deployments commenced with **South Sudan**. Higher preparedness raises the probability that an
  importation is *detected and reported* while lowering the probability that it seeds local transmission;
  both effects are applied below.

**Adopted `+4` importation probabilities and the implied weekly hazards** (h from
1 − (1 − h)^3.714 = P(+4)): **Uganda 0.330** (h = 0.1022), **CAR 0.195** (0.0567), **South Sudan 0.165**
(0.0474), **Republic of the Congo 0.085** (0.0236), **Rwanda 0.078** (0.0216), **Burundi 0.040** (0.0109),
**Tanzania 0.018** (0.0049), **Zambia 0.011** (0.0030), **Angola 0.008** (0.0022). Worked example
(Uganda): ln(0.67)/3.714 = −0.400478/3.714 = −0.107829 ⇒ `+1` = 1 − exp(0.714 × −0.107829) = 1 −
exp(−0.076990) = **0.074**; `+2` = 1 − exp(−0.184819) = **0.169**; `+3` = 1 − exp(−0.292648) = **0.254**.
Changes from last round: **Uganda 0.390 → 0.330** (expired transits, Aru silent, declining national
trend, 139 case-free days), **CAR 0.205 → 0.195** (Nord-Ubangi still expanding, but the declining national
trend offsets), **South Sudan 0.200 → 0.165** (Dungu ended, Aru silent 13 days, regional deployment),
**RoC 0.105 → 0.085**, **Rwanda 0.092 → 0.078**, **Burundi 0.048 → 0.040**, **Tanzania 0.022 → 0.018**,
**Zambia 0.014 → 0.011**, **Angola 0.010 → 0.008** — a broad ~15–20% reduction tracking the §3.1/§3.5
decline in the DRC force of exportation, with CAR cut least because its adjacent focus is the one still
growing.

**Local transmission.** Conditional on a reported importation, local transmission requires unprotected
pre-detection exposure *and* enough remaining time for a secondary case to be confirmed. Of six
importation events in this outbreak, two produced detected local transmission (Uganda 5 local cases;
Kenya 8 secondary cases, all among already-quarantined contacts), giving a base conditional probability
≈ 0.33 — but only in the limit of unlimited time. A horizon-dependent fraction of the cumulative
importation probability is therefore applied: **f(+1) = 0.20, f(+2) = 0.26, f(+3) = 0.31, f(+4) = 0.35**,
times a country modifier for detection/response capacity: **CAR and South Sudan ×1.25**, **RoC ×1.15**,
**Burundi ×1.05**, **Uganda and Tanzania ×0.95**, **Angola and Zambia ×0.90**, **Rwanda ×0.80**. Example
(Uganda `+4`): 0.330 × 0.35 × 0.95 = **0.110**. Uganda keeps a modifier just below 1 despite its very
strong contact tracing because it is the only neighbour with a demonstrated local chain in this outbreak.

**`ANY_NEIGHBOUR` — dependence assumption.** The nine neighbour events share common drivers (the size and
geographic breadth of DRC transmission, regional movement intensity, and the common WHO readiness
programme), so they are **positively dependent** and independence overstates P(≥1). I therefore use
**ANY = max_i p_i + 0.70 × (P_independent − max_i p_i)**, a 30% shrinkage toward the maximum, which
satisfies the required bounds by construction. Worked example (imported, `+4`): Π(1 − p_i) = 0.670 ×
0.805 × 0.835 × 0.915 × 0.922 × 0.960 × 0.982 × 0.989 × 0.992 = **0.351399**, so P_indep = **0.648601**;
max = 0.330; ANY = 0.330 + 0.70 × 0.318601 = **0.553**. Bounds: 0.330 ≤ 0.553 ≤ Σp_i = 0.930 ✓. The same
calculation gives **0.149 / 0.319 / 0.449 / 0.553** (imported) and **0.034 / 0.098 / 0.171 / 0.247**
(local).

**Drivers I could not assess:** no in-repo data on any neighbour's testing volume, alert rate or
laboratory capacity (Uganda's series stops at 28 July); no bilateral movement volumes for any border
except the DRC-side point-of-control totals; no information on the outcome of the **nine Kenyan listed
contacts who travelled out of Kenya** or the **eight passengers** notified to destination countries; and
no repository statement on whether any neighbour currently has suspected cases under investigation.

## 6. Underreporting (`forecasts/all/underreporting/2026-11-10.csv`) — nowcast at 2026-11-07

Share of **true** cases (by onset) and deaths (by date of death) up to the anchor that is **never**
reported as confirmed. Reports still pending belong to §7.

1. **Observed-vs-plausible CFR.** Reported 5 323/10 920 = **48.746%**. Taking death ascertainment
   **0.720** and a true CFR of **40%**: true deaths = 5 323/0.720 = **7 393.1**; true cases =
   7 393.1/0.40 = **18 482.6**; case reporting rate = 10 920/18 482.6 = **0.5908**. At a true CFR of 38%:
   19 455.4 ⇒ **0.5613**; at 42%: 17 602.5 ⇒ **0.6203**. Central **0.561–0.620, midpoint 0.591**.
2. **The sampling pipeline has caught up** — samples ÷ validated suspects **0.821 → 0.891**. Positive.
3. **Testing volume up and positivity down** — 439.2 → 460.0 samples/reported day, positivity
   15.33% → 13.65%. Positive.
4. **Alert volume up** — 3 505/day (WHO wk 44, itself +10.1%) → **3 983/day** in week 45. Positive.
5. **Transfers of investigated suspects to transit or treatment centres** 227/502, 280/539, 280/559,
   493/506 = **1 280/2 106 = 60.8%**, against 49.8%; excluding the anomalous 6 November day (97.4%) the
   figure is 787/1 600 = **49.2%**, i.e. unchanged. Mixed, read as neutral.
6. **Contact follow-up deteriorated** — 83.9 / 82.6 / 82.6 / **75.4%**, mean **81.1%** against 85.7%, with
   contacts under follow-up falling **39 667 → 33 053 (−16.7%)**. Negative, and the single worst signal.
7. **Verification slipped on the last day** — 100 / 100 / 99.9 / **92.3%** (321 alerts unverified on
   6 November). Mildly negative.
8. **Security and access worsened in specific, dated ways** — the **ADF attack of 5–6 November scattering
   high-risk contacts from a Beni observation site**; the **Meteo treatment centre invaded at Kisangani on
   4 November** to seize a body; a **body-seizure attempt at Bafwasende on 5 November with response
   activities suspended** and a community relay's house burned; **no ring openable at Isiro** on 4 and 5
   November; a **family refusing transfer of a confirmed front-line worker at Bolebole**; **Mambasa
   holding supplies at the health-zone office**; **gunfire stopping control at Iga Barriere**. Negative.
9. **The +314 Ituri death correction remains outside the series** (§2.1 check 5) — direct evidence that
   the routine death channel leaks, now nine bulletins old.
10. **Burial coverage flat** — Ituri 72.2 / 58.9 / 67.6% of alerts on 3–5 November, within the 54.8–72.5%
    range of week 44. Neutral.
11. **Community post-mortem confirmation share stable** at **64.3%** of confirmed deaths (117/182),
    against 62.5% in week 44. Neutral.
12. **Geographic expansion has stopped adding units** — **67 of 178 health zones** unchanged, with no new
    health zone affected on 6 or 7 November. Mildly positive, after several rounds of negatives.
13. **Pharmaceutical interventions take no ascertainment credit.** There is **no licensed BDBV vaccine**;
    ERVEBO is used **only within research protocols** (**8 497 vaccinated across 15 health zones in five
    provinces as of 19 October**; Beni front-line coverage **1 000 → 2 266 of 7 105, 31.9%**). This
    affects transmission (§3.5), not case or death *detection*, within the window.
14. **Bas-Uélé has no functional treatment centre** with **36–51 suspected cases isolated in health
    facilities** — a standing pool of potentially never-confirmed cases in a province reporting none.
    Negative.

**Signals I could not assess:** no in-repo estimate of the paucisymptomatic fraction; no serosurvey; no
capture–recapture; no explicit onset-to-report delay distribution (bearing on §7); and no denominator for
suspected cases never tested, since the suspected-case columns of the daily file are stale at 2026-08-04.

⇒ **DRC cases `reporting_rate` 0.595** (50% 0.512–0.673; 90% 0.378–0.780) ⇒ `underreporting_rate`
**0.405** (0.327–0.488; 0.220–0.622) and `underreporting_factor` **1.68** (1.49–1.95; 1.28–2.65).
**Raised from 0.585** on signals 2, 3, 4 and 12, which are measured, and against signals 6, 7, 8 and 14,
which are real but bear more on *transmission* than on *detection*; the CFR triangulation independently
centres on **0.591** and the median is set just above it. The ladder is a **logit-normal** with
logit(0.595) = ln(1.469136) = **0.384674** and **σ = 0.50** (last round 0.51) — barely narrowed, because
the pipeline indicators have now reversed in three consecutive weeks; the 90% legs are widened by hand
from the logit-normal's 0.392/0.770 to **0.378/0.780** to carry the unmeasurable signals (8, 14).

**DRC deaths `reporting_rate` 0.720** (0.655–0.777; 0.532–0.858) ⇒ **0.280** (0.223–0.345; 0.142–0.468)
and factor **1.39** (1.29–1.53; 1.17–1.88). Ladder: logit(0.720) = ln(2.571429) = **0.944462**,
**σ = 0.45**, 90% legs widened from 0.551/0.844 to **0.532/0.858**. Raised a half-notch from 0.715 on
stable burial coverage and a stable community-confirmation share, held back from a full notch by the
still-withheld +314 and by Tshopo's body seizures.

Factor legs mirror correctly: 1/0.595 = **1.68** (median), 1/0.673 = **1.49** is the *lo50*,
1/0.512 = **1.95** the *hi50*, 1/0.780 = **1.28** the *lo90*, 1/0.378 = **2.65** the *hi90*; and for
deaths 1/0.720 = 1.39, 1/0.777 = 1.29, 1/0.655 = 1.53, 1/0.858 = 1.17, 1/0.532 = 1.88.

**Arithmetic closure.** Implied true CFR = (5 323/0.720)/(10 920/0.595) = 7 393.06/18 352.94 =
**40.283%** against the reported 48.746%; and 0.402827 × (0.720/0.595) = 0.402827 × 1.210084 =
**0.487455** = the observed 0.48746 ✓ — the reported CFR is the true CFR times the death:case
ascertainment ratio. Last round the pair was 0.715/0.585 = 1.222222 with an implied true CFR of 39.889%;
this round the ascertainment ratio **narrows to 1.210084** (case detection improved faster than death
detection) while the reported CFR fell 0.007 points, so the implied true CFR **rises 39.89% → 40.28%**.
That is the expected mirror image of last round's statement and keeps the implied true CFR inside the
38–42% range used in triangulation step 1.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast); had it applied, 3 525 persons
tested for 20 confirmed cases with 831/831 contacts completed would imply a reporting rate near 0.90,
violating no constraint but adding no information. **Kenya, Nigeria, Switzerland and the UK likewise emit
no row** — none is a land-border neighbour and none is the forecast country.

## 7. Late reporting for the 2026-11-08 cohort (`forecasts/all/future_underreporting/2026-11-10.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **2–8 November 2026**, restricted to those that will *eventually* be reported as confirmed.
All three quantities are fractions **of that eventually-reported cohort**, which is what makes the
coherence identity `reporting_rate × (1 − still_unreported_+k)` arithmetically valid. Basis unchanged
from previous rounds.

**Right-truncation as seen on 2026-11-10.** INSP dailies cover data dates through **7 November** (sitrep
N°177), with **2 November missing as a bulletin but captured in the 3 November cumulative** (§2.1 check 3),
so effectively **six of the cohort's seven days are covered** and only Sunday 8 November is not. The
binding truncation for an onset-dated cohort remains the **onset-to-confirmation delay**; the missing
Sunday bulletin is carried as band width, not as a shift in the centre.

**Delay evidence available (and what is missing).**
* *The sampling drag has eased:* samples ÷ validated suspects **0.891** against 0.821, with the shortfall
  down from ~573 to ~229 over four days. Suspects validated but not sampled within the day are by
  construction confirmed later; that right-hand lengthening is smaller this week.
* *Analytical throughput rose* (460.0 against 439.2 samples/reported day) with no stock-out reported in
  November, so the laboratory step is not the constraint.
* *The front of the cascade is near-complete* — 100 / 100 / 99.9 / 92.3% verified, 100 / 100 / 97.7 / 100%
  of validated suspects investigated.
* *A dragged, batchy backfill channel is still documented on the death side* — the **29 October Ituri
  harmonisation of 314 deaths, printed on 30 October and withdrawn on 31 October**, still outside the
  series nine bulletins later.
* *Reporting coverage is strike- and security-affected* — **Magambe point of control at a standstill**,
  **9 of 12 Haut-Uélé posts reporting**, **response activities suspended at Bafwasende**, point-of-entry
  reporting completeness **79–84%**.
* *About a fifth of confirmations are made at death:* **117 community post-mortem confirmations against
  314 case confirmations over 3–7 November (37.3%)**; for that share the onset-to-confirmation delay is
  essentially the onset-to-death interval.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository. The delay curves below are structural constructions anchored on
  the bullets above and on general epidemiology of Ebola surveillance, and are flagged as the largest
  single judgement in this deliverable.

**Case delay curve adopted** (cumulative share of an onset cohort confirmed within *d* days of onset),
**re-accelerated from last round** on the sampling-ratio and throughput recovery: F(0)=0.030, F(1)=0.092,
F(2)=0.186, F(3)=0.308, F(4)=0.430, F(5)=0.548, F(6)=0.645, F(13)=0.948, F(20)=0.984, F(27)=0.993,
F(34)=0.997 (median ≈ **4.6 days**, against 4.8 last round). Averaging over the seven onset days (onset on
day *j* has 6 − *j* days available at the week's end):
share confirmed by **2026-11-08** = (0.645+0.548+0.430+0.308+0.186+0.092+0.030)/7 = 2.239/7 = **0.320**
⇒ `unreported_this_week` = **0.680**.
By the end of `+1` the available delay is 7–13 days; interpolating F linearly between F(6) and F(13)
(step 0.303/7 = 0.0432857/day) gives 0.688286, 0.731571, 0.774857, 0.818143, 0.861429, 0.904714, 0.948,
mean 5.727/7 = **0.818**. By `+2` (14–20 days, step 0.0051429) the mean is F(17) = **0.969**; by `+3`
(21–27, step 0.0012857) it is F(24) = **0.989**; by `+4` (28–34, step 0.00057143) it is F(31) = **0.995**.
⇒ `still_unreported_fraction` **0.182 / 0.031 / 0.011 / 0.005** and `late_report_fraction`
**0.498 / 0.151 / 0.020 / 0.006**.
Identity on the median scenario: 0.498 + 0.151 + 0.020 + 0.006 + 0.005 = **0.680** ✓

**Death delay curve adopted.** Deaths are dated by date of death and split **35.7% facility / 64.3%
community** (the 182 confirmed deaths of 1 and 3–7 November: 65 in treatment centres, 117 community
post-mortem). A facility death is a death in an already-confirmed patient and enters the same day's
bulletin (F(0) ≈ 0.86); a community death requires a post-mortem swab and a result (F(0) ≈ 0.25,
F(1) ≈ 0.58, F(2) ≈ 0.80). Blending at 0.357/0.643: F(0)=0.4678, F(1)=0.7121, F(2)=0.8643, F(3)=0.9193,
F(4)=0.9468, F(5)=0.9636, F(6)=0.9723 ⇒ same-week share = 5.846/7 = **0.835**, trimmed to **0.815** for
**Tshopo's body seizures and suspended response**, Ituri's 58.9–72.2% burial coverage, the 92.3%
verification day, and above all the **withheld +314 harmonisation**, which demonstrates a batchy backfill
channel of material size ⇒ `unreported_this_week` = **0.185**.
The cohort's cumulative reported shares are then **0.815 (week end), 0.943 (+1), 0.972 (+2), 0.985 (+3),
0.992 (+4)** ⇒ `still_unreported_fraction` **0.057 / 0.028 / 0.015 / 0.008** and `late_report_fraction`
**0.128 / 0.029 / 0.013 / 0.007**.
Identity: 0.128 + 0.029 + 0.013 + 0.007 + 0.008 = **0.185** ✓

**Why deaths are much less truncated than cases, and why both improved:** the death cohort is indexed by
an event that is itself the detection trigger for nearly two-thirds of it and that occurs inside a
treatment centre for the rest, whereas the case cohort is indexed by an event (onset) that precedes every
step of the detection cascade. Both improved this round — cases **0.698 → 0.680**, deaths
**0.195 → 0.185** — because the sampling drag that justified last round's deceleration has measurably
eased, while the death-side reconciliation channel remains batchy and so is improved by less.

**Intervals.** Quantiles are built from 19 scenarios indexed by delay-curve speed (median **3.3 days** at
the fast end, **7.2 days** at the slow end) with a second, orthogonal driver for tail shape — fast
laboratory catch-up (evidenced by the 0.891 sampling ratio, 460 samples/day and near-complete
verification) against a dragged backlog (evidenced by the strike-closed points of control, the suspended
Bafwasende response, Bas-Uélé's 36–51 isolated suspects with no functional treatment centre, and the
314-death harmonisation printed and withdrawn within 24 hours). Because the map from scenario to
*incremental* `late_report_fraction` is non-monotone (a slower curve both delays and flattens the
arrivals), the identities hold exactly on each scenario but only approximately at the quantile level, as
the specification allows. Note that `late_report_+1` is **narrowly banded** (cases 0.408–0.616) because it
is hump-shaped in the scenario driver: a fast curve leaves less to arrive in `+1` because more already
arrived in week 0, and a slow curve leaves less because it has not yet arrived.
`still_unreported_fraction` is non-increasing in *k* **at every quantile level** (cases hi90
0.422 ≥ 0.124 ≥ 0.053 ≥ 0.025; cases median 0.182 ≥ 0.031 ≥ 0.011 ≥ 0.005; cases lo90
0.079 ≥ 0.008 ≥ 0.003 ≥ 0.001; deaths hi90 0.160 ≥ 0.098 ≥ 0.059 ≥ 0.037; deaths median
0.057 ≥ 0.028 ≥ 0.015 ≥ 0.008; deaths lo90 0.021 ≥ 0.009 ≥ 0.004 ≥ 0.002) and never exceeds
`unreported_this_week` at the same level. All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The regime probabilities are read off **the same predictive distribution**
   as the Numbers file: each of the 19 leg quantiles is converted to a weekly rate — at `+1` by the
   proportional bridge factors **0.872587 (cases)** and **0.875 (deaths)**, at `+2..+4` directly — and the
   mass below each level threshold is interpolated, so every path is classified, not the median (§4 shows
   the full `+1…+4` arithmetic for both metrics). The median path's weekly ratios (0.9956, 0.9668, 0.9771,
   0.9789; Rt ≈ 0.96) sit **inside the `continued_trend` band [0.945, 1.00) at every horizon**, which is
   why `continued_trend` rises to 0.28/0.29 at `+4` while `reacceleration` falls to 0.25/0.26. **Changed
   from last round:** W(0) moves 497 → **454**; the Sunday nowcast ratio moves 1.33 → **1.02**; the regime
   bands are **re-centred on a declining rather than a rising current regime**, so `peak_decline` becomes
   the modal multi-week regime for cases (0.32–0.37) where last round it was the least likely (0.17–0.20).
2. **Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
   only through *changes* in reporting over the window. **I assume ascertainment is stable over
   8 November – 6 December**, at the §6 pair (cases **0.595**, deaths **0.720**). The assumption is
   stronger than the level of the indicators would alone support — the samples-to-suspects ratio has gone
   0.98 → 0.82 → 0.89 in three weeks — and that instability is carried as *width*, not as drift:
   mechanism (i) of §3.7 (the ~55-case residual shortfall printing) is the upper tail, mechanisms (iv) and
   (v) (batch prints or strike-driven reporting failure) populate both. Importantly, the §6 **upgrade** of
   case ascertainment and the §3 **downgrade** of the case path are not in tension: better detection
   applied to a falling true incidence is exactly what "more tests, lower positivity, fewer confirmations"
   means, and if anything it implies the *true* decline is slightly steeper than the reported one. The
   reported death-to-case relationship is kept consistent with the different ascertainment of the two
   metrics: the implied true CFR is **40.283%** and the reported CFR is exactly 0.402827 × (0.720/0.595) =
   **48.746%**; the forecast cumulative CFR at `+4` is **49.065%**, which would require the ascertainment
   ratio to drift from 1.210084 to 0.49065/0.402827 = **1.218**, i.e. **+0.7%** — and I explicitly do
   **not** attribute that to an ascertainment change. It is the arithmetic of a forward weekly death:case
   ratio of 0.510 sitting above the cumulative stock ratio of 0.4875. Death bands stay wider and
   **skewed upward**, justified by the single dated quantity, the withheld **+314**.
3. **Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that
   never arrive, §7 the delay among those that do. The implied share of the **cohort's true** cases
   reported by `+k` is `reporting_rate × (1 − still_unreported_+k)` = 0.595 × (0.818, 0.969, 0.989, 0.995)
   = **0.487 / 0.577 / 0.589 / 0.592**, converging on the §6 asymptote **0.595**; for deaths
   0.720 × (0.943, 0.972, 0.985, 0.992) = **0.679 / 0.700 / 0.709 / 0.714**, converging on **0.720**. At
   the week's end the cohort stands at 0.595 × 0.320 = **0.190** of true cases and 0.720 × 0.815 =
   **0.587** of true deaths already reported. All are plausible: the case figure at `+1` (0.487) is below
   the stock-wide rate because a two-week-old cohort is still filling in, and nothing exceeds its
   asymptote.
4. **Late reporting ↔ numbers.** The late reports arriving inside the horizon intervals are part of the
   reported counts in §3.1. The two are kept consistent in a single quantity: the **+5 backlog allowance
   at `+1`** (§3.5) is the same ~55-case/week week-45 shortfall that §7 converts into a
   `late_report_fraction` of **0.498** arriving in the week ending 15 November — i.e. roughly half of the
   week-45 cohort's eventual confirmations print inside the `+1` leg, which is already the dominant part
   of that leg's 518 and is why only a small *extra* allowance is added rather than the +15 of last round.
   The recent dip (508 → 472 → 454) is explicitly read in the light of §7: because the §7 curve
   **accelerated** rather than decelerated this round, the dip cannot be attributed to a lengthening
   backfill, which is the central reason it is taken as a real decline in §3.2.
5. **Spillover ↔ the rest.** The spillover file uses the **same anchor (2026-11-07)** and the same hotspot
   read. The §3.5 component model feeds each neighbour directly: the **Ituri −2%/week and North Kivu
   −3%/week** paths, together with Aru's 13 silent days, are why **Uganda and South Sudan fall hardest**;
   the **Bas-Uélé + Ubangis component is the only one rising (2 → 4)**, which is why **CAR is cut least**
   and sits second; **Tshopo's and Haut-Uélé's flat-to-recovering paths** are interior and bear on no
   neighbour; and **South Kivu's `ended` status** is why Rwanda, Burundi and Tanzania stay low despite
   large border populations. The §4 regime mass feeds the spillover tails qualitatively: with
   `reacceleration` at 0.25–0.40 the hazards are not set at the level a monotonically declining epidemic
   would justify, which is why every neighbour is cut by only ~15–20% rather than by the ~30% a pure
   median-path extrapolation would give.

## 9. Self-check

* **Files written** (none overwrites a previous round):
  `forecasts/all/numbers/2026-11-10.csv` (**16** rows), `forecasts/all/turning_points/2026-11-10.csv`
  (**40**), `forecasts/all/spread/2026-11-10.csv` (**80**), `forecasts/all/underreporting/2026-11-10.csv`
  (**6**), `forecasts/all/future_underreporting/2026-11-10.csv` (**18**).
* **Shared frame identical everywhere:** `forecast_date` 2026-11-10; `anchor_date` 2026-11-07;
  `days_from_anchor` 8 / 15 / 22 / 29; `horizon_date` 2026-11-15 / 11-22 / 11-29 / 12-06;
  `current_week_ending` 2026-11-08 with `horizon_week_ending` = the same four dates.
* **Numbers:** interval ladders ascending at every row; cumulative ≥ anchor (min 11 292 > 10 920 for
  cases; 5 505 > 5 323 for deaths) and non-decreasing across horizons at every quantile (e.g. cases lo90
  11 292 ≤ 11 572 ≤ 11 823 ≤ 12 052; hi90 11 649 ≤ 12 345 ≤ 13 092 ≤ 13 883); `+1` cumulative = anchor +
  `+1` new at **every** quantile by construction (10 920 + 372 = 11 292 … 10 920 + 729 = 11 649); all
  values non-negative integers.
* **Turning points:** `continued_trend + any_substantial_change = 1` and
  `any_substantial_change = plateau + peak_decline + reacceleration` at all eight metric × horizon cells
  (cases: 0.15+0.85, 0.20+0.80, 0.24+0.76, 0.28+0.72 with 0.09+0.36+0.40 = 0.85, 0.12+0.37+0.31 = 0.80,
  0.13+0.35+0.28 = 0.76, 0.15+0.32+0.25 = 0.72; deaths: 0.15+0.85, 0.21+0.79, 0.25+0.75, 0.29+0.71 with
  0.09+0.34+0.42 = 0.85, 0.12+0.34+0.33 = 0.79, 0.14+0.31+0.30 = 0.75, 0.16+0.29+0.26 = 0.71). Regimes
  are defined on **new** cases and **new** deaths; each metric uses its own series; probabilities come
  from the Numbers distribution and are non-monotone where the arithmetic makes them so.
* **Spillover:** non-decreasing across `+1..+4` for all 20 series; `local_transmission ≤ imported_case`
  everywhere (tightest: Uganda `+4` 0.110 ≤ 0.330); `ANY_NEIGHBOUR` within bounds at all eight cells
  (imported `+4`: 0.330 ≤ 0.553 ≤ 0.930; local `+4`: 0.110 ≤ 0.247 ≤ 0.350).
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` with bounds swapped, verified at the median and at lo90/hi90 for both metrics.
* **Late reporting:** medians satisfy both identities (cases 0.498+0.151+0.020+0.006+0.005 = 0.680;
  deaths 0.128+0.029+0.013+0.007+0.008 = 0.185); `still_unreported` non-increasing in *k* at every
  quantile level and never above `unreported_this_week`; all fractions in [0, 1].
* **Traceability:** every current-outbreak figure in this file traces to a repository file named in §1,
  and every CSV value traces to the arithmetic shown in §3.5–§3.7 (Numbers), §4 (turning points), §5
  (spillover), §6 (underreporting) or §7 (late reporting).
