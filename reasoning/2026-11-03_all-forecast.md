# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-11-03

One coherent pass covering reported confirmed case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting, for **DR Congo only**.
Repository data only; no internet, no code execution; every current-outbreak figure traces to a file
listed in §1 and every parameter is derived by hand with the arithmetic shown.
`forecasts/all/*/2026-10-27.csv` and `reasoning/2026-10-27_all-forecast.md` are the previous round and
are **scored** (§3.4), not copied. There is no `prior_forecasts/` mount this session.

**Headline this round — the reported curve is flat only because testing shrank, and a 314-death
reconciliation was printed and withdrawn inside 24 hours.** Weeks 41–44 close at **463 / 486 / 508 / ~497
confirmed cases** and **233 / 221 / 285 / ~261 confirmed deaths**. But on matched Monday–Saturday windows
national **samples analysed fell 3 063 → 2 635 (−14.0%)** while **positivity rose 13.78% → 15.33% (+11.3%)**,
and the samples-to-validated-suspects ratio **fell back from 0.98 to 0.821** — exactly reversing the one
indicator that justified last round's upgrade. **Both** main provinces now show per-test increases on a
contracting base (Ituri 14.69% → 15.54%, North Kivu 12.90% → 14.72%), so the flat headline is a detection
story, not a transmission story. On the death side, INSP's 30 October bulletin carried national cumulative
deaths of **5 372** — "totals that incorporate a data-harmonisation exercise carried out on 29 October 2026
for Ituri Province, affecting 97% of its health zones and raising its cumulative death count from 3 436 to
3 750" — and the 31 October bulletin returned to **5 103**, the un-harmonised basis. That reconciles the
blank cell at 2026-10-30 exactly (5 026 + 32 = 5 058; **5 058 + 314 = 5 372**) and is a dated, quantified
**+314 pending death correction** that drives the upward skew of the death bands. On spillover the decisive
new evidence is not in DRC at all: **Nigeria's index case, a 42-year-old woman of Ugandan origin, travelled
to Uganda on 19 September and returned to Abuja on 3 October**, and her virus is near-identical to the
**Kenyan index case**, who travelled by road Beni → Kampala on 2 October and flew Entebbe → Nairobi on
3 October. Two confirmed exports crossed Uganda in one fortnight and neither was detected there. Uganda's
`+4` importation probability rises **0.345 → 0.390**, and CAR's **0.175 → 0.205** on **Yakoma** entering the
cumulative table on 28 October.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | **The reference series.** DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-10-31**. New rows since last round: 10-25 **10 060 / 4 887**, 10-26 **10 141 / 4 928**, 10-27 **10 193 / 4 960**, 10-28 **10 274 / 4 992**, 10-29 **10 351 / 5 026**, 10-30 **10 414 / (blank)**, 10-31 **10 467 / 5 103** (recoveries 2 824, suspects in isolation 980). This verifies the runtime contract's quoted last row exactly. The blank death cell of 10-30 is resolved in §2.1 check 5. Suspected-case columns stale since 2026-08-04, not used |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → 2026-07-28, flat at **20 since 2026-06-21**. **No new row** ⇒ **132 case-free days** at the anchor (9 d of June + 31 Jul + 31 Aug + 30 Sep + 31 Oct) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots (2026-07-21, 2026-07-28): 20 confirmed, 2 deaths, **15 imported + 5 local**, 831/831 contacts completed, 0 active, **3 525 persons tested**. The only data-anchored local:imported ratio in the spillover file |
| `data/spread-summaries/screened_reports.json` (l. 1562-1632) | Report inventory: INSP dailies for data dates **10-25 (screened 10-28) through 10-31 (screened 11-03)**, i.e. seven new days; plus **Africa CDC sitreps with data of 10-26, 10-27 and 11-01, all screened 2026-11-03**. **No new WHO external situation report** — the latest remains report 23 with data of 19 October |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 1095-1103): daily national narrative for every reporting day 10-25…10-31 with **sitreps N°164–170**, per-province case splits, community/facility death splits, daily sample counts and positivity; status **active**, last confirmed case **2026-10-31**; **67 of 178 health zones (37.6%)** and 246 of 3 104 health areas across eight provinces (Ituri 28/36, Nord-Kivu 17/34, Haut-Uélé 7/13, Tshopo 7/23, Bas-Uélé 4/11, Sud-Kivu 1/34, Sud-Ubangi 1/16, **Nord-Ubangi 2/11**). **The 30 October entry**: 10 414 / **5 372** (CFR 51.6%), "totals that incorporate a data-harmonisation exercise carried out on 29 October 2026 for Ituri Province, affecting 97% of its health zones and raising its cumulative death count from 3 436 to 3 750". **The 28 October entry**: "no new health zone was affected in the last 24 hours, but the national count rises from 66 to 67 … and **Yakoma health zone (Nord-Ubangi Province) appears for the first time in the cumulative table with 3 confirmed cases**". Province records: **Ituri (l. 2193) last case 10-30, harmonisation 3 436 → 3 750 (3 769 in the provincial table)**; **North Kivu (l. 6612) 10-31**; **Haut-Uélé (l. 18779) 10-31**; **Tshopo (l. 19410) 10-29**; **Bas Uélé (l. 22408) still 10-09**; **Sud Ubangi (l. 23287) `silent` since 09-22**; **Nord Ubangi (l. 23595) `active`, Africa CDC sitrep 159 (data 30 Oct) gives 6 cumulative confirmed cases and 1 death**, up from 3 at 19 October, with a confirmed patient having **escaped from isolation at the HGR Wapinda**; South Kivu `ended`. **Uganda (l. 4949) `ended`, last confirmed case 2026-06-21.** **Kenya (l. 23457) `active`, now 9 confirmed cases in Nairobi with local transmission**, index case route Buta → Kisangani → Beni → **road to Kampala 2 October** → Entebbe–Nairobi 3 October; third case died 23 October; nine listed contacts travelled out of Kenya. **Nigeria (l. 23675) `active`, single imported case confirmed in Abuja 20 October**, a 42-year-old woman of Ugandan origin who **travelled to Uganda on 19 September and returned to Nigeria on 3 October**, symptom onset 7 October; sequencing shows a virus near-identical to Kenya's index apart from one base-pair change; travel route and main source of infection **under investigation**; she and her spouse were medically evacuated to Switzerland on 26 October. **No record exists for any other neighbour.** Border health zones: **Aru (l. 10829; Uganda West Nile and South Sudan) last case 2026-10-25, cumulative 25 cases / 6 deaths — +2 on 25 October and then six silent days**; **Tchomia (l. 15343) last case 10-29, active**; **Mutwanga (l. 22970; Kasindi–Bwera) last case 10-29, active**; **Dungu (l. 23372; South-Sudan-facing) still `silent` at 2026-09-18**; **Ariwara (l. 19685) `silent` since 08-17**; **Mahagi (l. 20215) `ended`**; **Yakoma (l. 23759) newly affected 28 October**; Wapinda (l. 23638) active |
| `data/npi-summaries/npi_summary.json` | **Provincial laboratory record (l. 4101)** — national and provincial samples analysed and positives for **25–31 October**: 479/96, 383/81, 474/52, 488/78, 430/77, 439/14.4%, 421/53, with the full provincial split used in §3.2; a **pre-stockout of Ebola buffer reagent reported in Tshopo on 29 October**. **Alert record (l. 973)** — daily alerts, verification, validation, investigation and transfers 26–31 October: **100% / 93.3% / 100% / 99.4% / 100% / 98.9% verified**, validated suspected cases **581 / 632 / 611 / 413 / 465 / 506**, transfers **293 / 320 / 285 / 266 / 212 / 220**. **Case-management record (l. 6495)**: Ituri 359–422 patients at 34–40% occupancy, the **Kasenyi treatment centre not reporting on 30 October because of the strike of the providers**; North Kivu **506–546 patients with 145–154 outside the treatment and transit centres and a CTE/CT occupancy of 88%**; **980 patients in isolation or in treatment centres nationally on 31 October** (matching the series' isolation column). **Burial records**: Ituri **46/84, 44/72, 66/93, 47/68, 60/83, 66/91** alerts performed 26–31 October (l. 3143); North Kivu **55, 57, 67, 47, 51, 59 bodies swabbed** (l. 15696); **Tshopo 1 of 10 burials with 2 of 10 bodies swabbed on 26 October, 1 of 10 with 1 swabbed on 27 October and none of 11 alerts on 29 October** (l. 21032). **IPC record (l. 7408)**: no household around the cases in North Kivu given an IPC kit on 26 October, none decontaminated on 28 October; IPC inputs insufficient at Mandima and Nia-Nia. **Points-of-entry record (l. 8436)**: **272 771–330 106 travellers/day, 97–98% screened**, reporting completeness 83–89%; a **strike that deprived six Haut-Uélé points of control of reporting**; **2 187–2 820 screening refusals in North Kivu**; the **Butuhe point of control closed since 26 September**; the point-of-entry providers of the **Bas-Uélé health zones bordering Nord-Ubangi and the Central African Republic remain to be trained**; **Sud-Ubangi: Libenge and Dongo posts not reporting and 15% of travellers refusing screening (335/2 237), 23.4% at Akula — the lowest screening coverage in the country, 85% against 97% nationally**. **Strike record (l. 2140)**: "strike of the health personnel and aggressions and threats against the response teams disrupted surveillance and contact follow-up" |
| `data/context-summaries/context_summary.json` | Contact-follow-up record (l. 5911: **81.6% (25 Oct, Ituri transmitting nothing), 84.5% (26), 85.4% (27), 87.2% (28), 84.5% (29), 85.8% (30), 86.6% (31)**, never at the 95% threshold; North Kivu lowest at **79.3–82.6%** with **Beni 66.2% and Kalunguta 61.9% on 31 October**; **Tshopo 44.5–73.2%, which INSP attributes to the strike of the health personnel and to the assaults on the response teams**; Nord-Ubangi producing no figure at all); aggression record (l. 34307: **aggressions against the teams preventing the follow-up of 502 contacts**, 26 October); community-alert record (l. 21388: **364 / 364 / 390 / 532 / 412 / 510 of 650 expected community alerts notified**, 56–82%); point-of-entry records (l. 17939: **286 879 travellers on 25 October and 318 649 on 30 October across six and seven provinces, 97–98% screened**; l. 40464 and 40569: the Sud-Ubangi and North Kivu refusal figures); bed record (l. 14466: Ituri 401 patients at 38% occupancy on 30 October with weak reception capacity at Nyankunde, Mambasa, Kilo, Lolwa, Mandima and Biakato); health-worker record (l. 712: **301 health-worker cases and 48 health-worker deaths** at the latest consolidation); readiness record (l. 7148: **DRC and Kenya Priority 1A; Uganda, the Central African Republic, South Sudan, the Republic of the Congo, Burundi and Rwanda Priority 1B; Angola, Ethiopia, Tanzania and Zambia Priority 2** — unchanged, with Kenya having moved up after confirming an imported case); Bolebole record (l. 40348: **the community of Bolebole (Pawa and Wamba health zones) refuses the activation of the points of control on both banks of the river and threatens the teams**, 28 October) |
| `data/pharma-summaries/pharma_summary.json` | Case-management record (l. 2460, 4217: Ituri hospitalised **422 → 409 → 412 → 359 → 386 → 422 → 401 → 385** over 24–31 October at 34–40% occupancy, admissions 59–117/day against 60–101 exits; a **persistent blood stock-out in Ituri against an estimated need of 4 900 bags per month, with 40 patients in a critical condition on 29–30 October and 39 on 31 October**); ERVEBO records (l. 7651, 7654, 8169: **Ituri cumulative 2 448 front-line providers vaccinated at 31 October** against 1 613 at 23 October; **North Kivu/Beni cumulative 1 000 of a 7 105 sub-target (14.1%) at 31 October**, 1 600 of 2 600 doses remaining, ultra-cold chain installed; Haut-Uélé 589); trial records (l. 5132, 5474: **PARTNERS, EBO-PEP and Oracle continuing through 29 October with no result reported; TUMAINI still at the sensitisation stage**); Bas-Uélé record (l. 7490: **suspected cases isolated in health facilities rising 38 → 48 → 50 with the standardised CTE of Buta still under construction**); Tshopo record (l. 7160: **22 front-line providers interrupted their prophylaxis at Bafwasende because of insecurity**, 28 October) |
| `data/processed/outdated_INSP_reports.csv` | Checked; superseded reports only, not used |
| `forecasts/all/*/2026-10-27.csv`, `reasoning/2026-10-27_all-forecast.md` | The previous round: scored in §3.4 and §8 |

**Safety boundary.** Only population-level surveillance quantities, published epidemiological summaries and
forecasting method are used. Where repository sources describe vaccination, therapeutic trials, laboratory
work, supportive-care supply or burial operations, only the high-level public-health fact (that an activity
continued, its coverage count, a supply constraint's existence, or whether an outcome was reported) is
taken; no laboratory, diagnostic, sample-handling, sequencing, clinical, dosing or protocol detail is
retrieved, restated, reconstructed or inferred anywhere in this file. Where a source mixes such material
with safe surveillance context, only the surveillance context is used.

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-11-03** (pipeline runtime contract, a Tuesday). Information cutoff =
  **2026-11-03T00:00Z**; the newest items are the INSP daily for data date **31 October** and the Africa CDC
  sitrep for data date **1 November**, both screened 3 November.
* **Forecast country = DRC only.** Uganda enters only as a neighbour in `spread` (`ended`, last confirmed
  case 2026-06-21). **Kenya and Nigeria are `active` but neither has a land border with DRC, so neither
  emits a row**; they enter only as evidence (§5).
* `anchor_date` = **2026-10-31** — the latest date on or before the cutoff on which the DRC series reports
  cumulative confirmed cases **or** deaths. `anchor` = **10 467 cumulative confirmed cases** and **5 103
  confirmed deaths**. This verifies the runtime contract's stated row exactly.
  Crude CFR 5 103/10 467 = **48.753%** (48.585% at 10-24 — rising, but only **+0.168 points in seven days**
  against +0.407 the week before). Recoveries **2 824** ⇒ known-outcome CFR 5 103/(5 103 + 2 824) =
  5 103/7 927 = **64.375%**.
* **Day-of-week arithmetic, verified independently.** 2026-10-25 was a Sunday ⇒ 2026-11-01 is a Sunday and
  **2026-11-03 is a Tuesday** ✓. First four Sundays strictly after 2026-11-03: **2026-11-08, 2026-11-15,
  2026-11-22, 2026-11-29** ✓ (2026-11-01 is *before* the forecast date and is therefore excluded).
  `days_from_anchor` from 2026-10-31: October has 31 days, so 10-31 → 11-08 is **8**; then **15, 22, 29**.
* `current_week_ending` = **2026-11-01**, the latest Sunday on or before the forecast date. Its horizons
  `+k` = 11-01 + 7k = **11-08 / 11-15 / 11-22 / 11-29** = the same four dates as `horizon_date` ✓
* **The anchor is a Saturday**, so the `+1` leg is a **bridging interval of 8 days**: the single remaining
  day of ISO week 44 (**Sunday 1 November**, unobserved) plus the whole of week 45 (2–8 November).
  `+2`, `+3`, `+4` are clean 7-day weeks (46, 47, 48). 8 + 7 + 7 + 7 = **29** ✓
* Neighbour set (9, as mandated): **Angola, Burundi, Central African Republic, Republic of the Congo,
  Rwanda, South Sudan, Tanzania, Uganda, Zambia**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.
  **Kenya, Nigeria, Ethiopia, France, Germany and Switzerland are excluded: none has a land border with DRC.**

### 2.1 Data-quality checks this round — seven, six exact and one fully explained

1. **Monotonicity.** Cases 9 964 → 10 060 → 10 141 → 10 193 → 10 274 → 10 351 → 10 414 → 10 467, strictly
   increasing every day ✓. Deaths 4 841 → 4 887 → 4 928 → 4 960 → 4 992 → 5 026 → [blank] → 5 103, strictly
   increasing on every reported day ✓
2. **Every daily increment reconciles against the laboratory record** (`npi_summary.json` l. 4101) **and the
   INSP sitrep narrative** (`spread_summary.json` l. 1103) **on six of seven days**:
   10-25 479 samples / **96** positives → 10 060 − 9 964 = **96** ✓; 10-26 383/**81** → **81** ✓;
   10-27 474/**52** → **52** ✓; 10-28 488/**78** → 10 274 − 10 193 = **81** ✗ (see check 3);
   10-29 430/**77** → **77** ✓; 10-30 439 at **14.4% = 63.2** → **63** ✓; 10-31 421/**53** → **53** ✓.
3. **The single case discrepancy is identified exactly and is positive.** Sitrep N°167 for 28 October states
   that no new health zone was affected in the last 24 hours, yet the national count rises from 66 to 67 and
   **Yakoma health zone (Nord-Ubangi) appears for the first time in the cumulative table with 3 confirmed
   cases**, taking Nord-Ubangi from 1 to 2 affected zones. The series' +81 against 78 same-day positives is
   therefore **+3 retrospective cases from a newly listed zone** — the first positive retrospective
   adjustment since 22 July, and it lands on the **CAR-facing Ubangi frontier** (§5).
4. **Deaths reconcile exactly.** Sitrep confirmed deaths of the day 26–31 October: 41, 32, 32, 34, 32, 45 =
   **216**, against the series' 5 103 − 4 887 = **216** ✓. The Sunday 25 October figure (46) also matches
   4 887 − 4 841 = 46 ✓
5. **The blank death cell of 2026-10-30 is fully explained, and it is a withdrawn +314 correction.**
   INSP's sitrep N°169 for 30 October reports national cumulative **10 414 confirmed cases and 5 372
   confirmed deaths (case fatality 51.6%)** — "totals that incorporate a data-harmonisation exercise carried
   out on 29 October 2026 for Ituri Province, affecting 97% of its health zones and raising its cumulative
   death count from 3 436 to 3 750". The *un-harmonised* 30 October total is 5 026 + 32 = **5 058**, and
   **5 058 + 314 = 5 372 exactly**. The 31 October sitrep returns to the un-harmonised basis:
   5 058 + 45 = **5 103**, which is the series' value. So the processed pipeline blanked a single day whose
   source figure carried a retrospective adjustment that was then withdrawn, and **the weekly total is
   unaffected** because 29 October (5 026) and 31 October (5 103) are both reported and the two intervening
   daily figures (32 and 45) are given in the narrative. **A +314 confirmed-death correction is therefore
   known to exist, to have been computed, and not to be in the series at the anchor.** This is the single
   most consequential finding of the round and it drives the upward skew of the death bands (§3.7), the
   lowering of the death reporting rate (§6) and the lengthened death backfill tail (§7).
6. **Provincial closure for week 44.** Observed 26–31 October provincial new confirmations: Ituri
   36+31+40+28+34+32 = **201**; Nord-Kivu 36+16+30+45+25+18 = **170**; Haut-Uélé 6+2+6+3+4+3 = **24**;
   Tshopo 3+3+2+1+0+0 = **9**; Nord-Ubangi (Yakoma) **3**. Sum **407**, exactly the series' 10 467 − 10 060
   = **407** ✓
7. **External validation is thinner than last round.** There is **no WHO external situation report 24**; the
   latest WHO consolidation remains report 23 with data of **19 October**, now 12 days stale at the anchor.
   The newest independent consolidations are **Africa CDC situation reports Nos 153, 154 and 159** (data 24,
   25 and 30 October). They corroborate the Nord-Ubangi expansion (**6 cumulative confirmed cases and 1
   death at 30 October**, against 3 at 19 October) and the Beni vaccination count, but do not restate the
   national cumulative in a form matchable to the daily file. **The national series has no exact external
   cross-check later than 19 October**, carried as extra band width at `+1` and `+2` (§3.7).

## 3. Numbers (`forecasts/all/numbers/2026-11-03.csv`)

### 3.1 Weekly (Sunday) series — W(0) needs a one-day nowcast

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 09-13 | 37 | 7 258 | 3 510 | 572 | 284 | 0.497 |
| 09-20 | 38 | 7 733 | 3 732 | 475 | 222 | 0.467 |
| 09-27 | 39 | 8 116 | 3 924 | 383 | 192 | 0.501 |
| 10-04 | 40 | 8 603 | 4 148 | 487 | 224 | 0.460 |
| 10-11 | 41 | 9 066 | 4 381 | 463 | 233 | 0.503 |
| 10-18 | 42 | 9 552 | 4 602 | 486 | 221 | 0.455 |
| 10-25 | 43 | 10 060 | 4 887 | **508** | **285** | **0.561** |
| **11-01** | **44** | **~10 557** | **~5 148** | **~497** | **~261** | **0.525** |

Observed days of week 44 (26–31 October, six of seven): cases **81, 52, 81, 77, 63, 53 = 407**; deaths
**41, 32, 32, 34, 32, 45 = 216**.

**The Sunday nowcast (1 November), the only unobserved quantity in W(0).** Observed Monday–Saturday means
are **407/6 = 67.833 cases/day** and **216/6 = 36.000 deaths/day**. The Sunday-to-own-week-Mon–Sat-mean
ratio over the last seven weeks is, for cases, **0.677 (09-13), 0.884 (09-20), 0.880 (09-27), 0.827
(10-04), 1.408 (10-11), 1.496 (10-18), 1.398 (10-25)** — seven-week mean **1.081**, last-three mean
**1.434**. The distribution is plainly regime-shifted: three consecutive Sundays at 1.40–1.50 after four
below 0.90. **Last round used 1.05 and missed badly (predicted 72, realised 96).** I therefore weight the
recent regime heavily but not wholly: 0.75 × 1.434 + 0.25 × 1.081 = 1.0755 + 0.2703 = **1.3458**, trimmed
to **1.33** because week 44's Monday–Saturday base is itself depressed by the sampling contraction (§3.2),
which should damp the Sunday batch as well. ⇒ Sunday cases = 67.833 × 1.33 = 90.2 ≈ **90**.
For deaths the ratios are **0.843, 1.048, 0.817, 1.074, 1.436, 1.367, 1.155** — seven-week mean **1.106**,
last-three **1.319**; 0.75 × 1.319 + 0.25 × 1.106 = **1.2658**, adopted **1.25** ⇒ Sunday deaths =
36.000 × 1.25 = **45**.
⇒ **W(0) = 407 + 90 = 497 cases and 216 + 45 = 261 deaths**; nowcast cumulative at 1 November
**10 557 / 5 148**. The Sunday is **18.1% of the case week and 17.2% of the death week**, so its error is
bounded: a Sunday anywhere in 70–110 cases moves W(0) only between 477 and 517.

**Provincial decomposition (7-day, series basis).** The Sunday 90 is allocated by week-44 Monday–Saturday
provincial shares (Ituri 201/407 = 49.4% → 44; North Kivu 41.8% → 38; Haut-Uélé 5.9% → 5; Tshopo 2.2% → 2;
Ubangis 0.7% → 1; 44+38+5+2+1 = 90 ✓):

| Province | wk 42 | wk 43 | wk 44 | wk44/wk43 |
|---|---|---|---|---|
| Ituri | 265 | 246 | **245** | 0.996 |
| North Kivu | 173 | 231 | **208** | 0.900 |
| Haut-Uélé | 32 | 20 | **29** | 1.450 |
| Tshopo | 14 | 10 | **11** | 1.100 |
| Bas-Uélé + Ubangis | 2 | 1 | **4** | 4.000 |
| **Total** | **486** | **508** | **497** | **0.978** |

(Week 43 = the six observed days 19–24 October net of the 21 October −10 correction, 412, plus the Sunday
25 October 96 — Nord-Kivu 58, Ituri 32, Tshopo 6 — giving Ituri 246, North Kivu 231, Haut-Uélé 20,
Tshopo 10, others 1 = 508 ✓.)

### 3.2 Artifact separation — the flat headline is a 14% testing contraction

Week 44 has six observed days, so the comparison is on **matched Monday–Saturday windows** (19–24 October
against 26–31 October), using the laboratory record.

* **National:** samples analysed **3 063 → 2 635 (−13.97%)**; positives **422 → 404 (−4.27%)**;
  positivity **13.78% → 15.33% (+11.3%)**.
  (wk44 Mon–Sat = 383+474+488+430+439+421 = 2 635; positives 81+52+78+77+63+53 = 404.)
* **Ituri:** samples 185+238+230+218+206+216 = **1 293**, against 1 491 **(−13.28%)**; positives
  **219 → 201 (−8.22%)**; positivity **14.69% → 15.54% (+5.8%)**. Last round Ituri's per-test signal was
  **falling 17.6%**; it has **reversed sign**.
* **North Kivu:** samples 156+213+239+172+208+167 = **1 155**, against 1 372 **(−15.82%)**; positives
  **177 → 170 (−3.95%)**; positivity **12.90% → 14.72% (+14.1%)**. The per-test rise has **accelerated**.
* **Haut-Uélé and Tshopo:** small and noisy (Haut-Uélé 24 positives of ~100 samples; Tshopo 9 of ~60).

**Reading.** Every component of the national headline moves the same way this week: **fewer tests, higher
positivity, slightly fewer confirmations**. That is the signature of detection falling behind incidence,
not of transmission falling. Three mechanisms are measured:
* **The sampling pipeline has fallen behind the suspect pipeline again.** Samples analysed (2 635) against
  validated suspected cases (581+632+611+413+465+506 = **3 208**) is a ratio of **0.821**, against week
  43's **0.980**. The shortfall is 3 208 − 2 635 = **573 suspects not sampled within the week**; at the
  week's 15.33% positivity that is ≈ **88 cases** that are not in week 44's count. Part will be sampled
  later (§7 late reporting), part never (§6 underreporting).
* **Transfers of investigated suspects to transit or treatment centres fell** to 1 596/3 208 = **49.8%**
  from ≈55%, so the middle of the cascade is slower.
* **The front of the cascade, by contrast, has cleared**: alerts verified **100 / 93.3 / 100 / 99.4 / 100 /
  98.9%**, against North Kivu's 626 of 2 074 unverified on 23 October with 972 carried over. The bottleneck
  has moved from verification to sampling.
Against this, a genuine reporting-failure mechanism is also active and depresses the series mechanically:
**a strike of the health personnel for lack of remuneration, with aggressions and threats against the
response teams**, which removed **six Haut-Uélé points of control** from reporting, stopped the **Kasenyi
treatment centre** reporting on 30 October, collapsed Tshopo's contact follow-up to **44.5–73.2%** and
prevented the follow-up of **502 contacts**. Both asymmetries are carried in the tails (§3.7).

### 3.3 Growth, doubling time, Rt proxy

With W(0) = **497** cases:
* 1-week: 497/508 = **0.978346** → r = ln(0.978346)/7 = −0.021892/7 = **−0.00312743/day**.
* 2-week (vs wk42's 486): (497/486)^(1/2) = **1.011254** → r = **+0.00159870/day**.
* 3-week (vs wk41's 463): (497/463)^(1/3) = **1.023904** → r = **+0.00337464/day**.
* 4-week (vs wk40's 487): (497/487)^(1/4) = **1.005094** → r = **+0.000725921/day**.
* 5-week (vs wk39's 383): (497/383)^(1/5) = **1.053492** → r = **+0.00744427/day**; doubling 93 d.
* 6-week (vs wk38's 475): (497/475)^(1/6) = **1.007574** → r = **+0.00107796/day**.
* 7-week (vs wk37's 572): (497/572)^(1/7) = **0.980121** → r = **−0.00286831/day**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ k = (15/9)² = 2.77778,
  θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  * r = −0.00312743 → exp(2.77778 × ln 0.98311188) = exp(−0.047311) = **0.954**
  * r = +0.00159870 → exp(2.77778 × ln 1.00863298) = exp(+0.023878) = **1.024**
  * r = +0.00337464 → exp(2.77778 × ln 1.01822306) = exp(+0.050164) = **1.051**
  * r = +0.000725921 → exp(+0.010868) = **1.011**
  * r = +0.00744427 → exp(2.77778 × ln 1.04019906) = exp(+0.109467) = **1.116**
  * r = +0.00107796 → exp(+0.016123) = **1.016**
  * r = −0.00286831 → exp(2.77778 × ln 0.98451113) = exp(−0.043361) = **0.958**
  **Rt proxy 0.95–1.12, centred ≈ 1.02** (last round 0.94–1.13, centred 1.02 — the envelope has narrowed
  slightly and not moved).
* Log-linear fits by hand (ln W regressed on week index, slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²), using
  ln 487 = 6.188265, ln 463 = 6.137727, ln 486 = 6.186210, ln 508 = 6.230481, ln 497 = 6.208590,
  ln 475 = 6.163315, ln 383 = 5.948042:
  * **Three weeks (wk42–44)**: Σ = **+0.022380**, Σ(x−x̄)² = 2 ⇒ slope **+0.011190** ⇒ **+1.13%/week**.
  * **Four weeks (wk41–44)**: Σ = **+0.128430**, Σ(x−x̄)² = 5 ⇒ slope **+0.0256860** ⇒ **+2.60%/week**.
  * **Five weeks (wk40–44)**: Σ = **+0.133404**, Σ(x−x̄)² = 10 ⇒ slope **+0.0133404** ⇒ **+1.34%/week**.
  * **Seven weeks (wk38–44)**: Σ = **+0.698648**, Σ(x−x̄)² = 28 ⇒ slope **+0.0249517** ⇒ **+2.53%/week**.
  **All four fits are positive**, between +1.1% and +2.6%/week. Unlike last round, no window is negative.
* Deaths: 261/285 = **0.915789**; (261/221)^(1/2) = **1.086728**; (261/233)^(1/3) = **1.038556**;
  (261/224)^(1/4) = **1.038955**; (261/192)^(1/5) = **1.063354**; (261/222)^(1/6) = **1.027339**;
  (261/284)^(1/7) = **0.988009**. Log-linear slopes (ln 284 = 5.648974, ln 222 = 5.402677,
  ln 192 = 5.257495, ln 224 = 5.411646, ln 233 = 5.451038, ln 221 = 5.398172, ln 285 = 5.652489,
  ln 261 = 5.564520): three-week Σ = +0.166348/2 = **+0.083174 (+8.67%/week)**; four-week
  Σ = +0.297382/5 = **+0.0594764 (+6.13%)**; five-week Σ = +0.507199/10 = **+0.0507199 (+5.20%)**;
  seven-week Σ = +1.262043/28 = **+0.0450730 (+4.61%)**. **Deaths are rising on every window**, even
  though the most recent week fell 285 → 261 (−8.4%): the fits are dominated by the week-43 step up.

### 3.4 Scoring the previous round (`forecasts/all/*/2026-10-27.csv`)

The prior `+1` leg ran 2026-10-25 → 2026-11-01 (8 days) with case median **617**… no: case median **574**
(50% 517–635; 90% 423–794) and death median **318** (50% 282–360; 90% 225–487); cumulative **10 538 /
5 159**. Realised = Sunday 25 October (**96 / 46**) + week 44 (**497 / 261**) = **593 cases and 307
deaths**; cumulative **10 557 / 5 148**.

* **Cases: a very good call.** 593 against a median of 574 is **+3.3%**; on the prior ladder it falls
  between hi10 (585) and hi20 (596), i.e. 0.55 + (8/11) × 0.05 = **the 59th percentile**. The decision to
  reverse the median from a −1.6%/week decline to a +2.4%/week rise paid off; the residual error was that
  the Sunday nowcast (72) was again far too low (96 realised), which alone accounts for most of the 19-case
  miss. **Lesson applied:** the Sunday ratio is raised from 1.05 to **1.33** (§3.1).
* **Deaths: the first well-centred death call in four rounds.** 307 against a median of 318 is **−3.5%**;
  on the prior ladder it falls between lo20 (304) and lo10 (311), i.e. 0.40 + (3/7) × 0.05 = **the 42nd
  percentile**. The upward re-centring of the death:case ratio to 0.550 was right in direction and slightly
  too strong — the realised 8-day ratio was 307/593 = **0.518**, and the realised week-44 ratio **0.525**
  against the 0.526 assumed for `+4`. **Lesson applied:** the ratio path is set at **0.520 → 0.510**,
  i.e. essentially at the realised level with slow decay, and the upward skew of the death band is retained
  but **re-justified on the harmonisation evidence rather than on a scoring record** (§3.7).
* **Turning points, cases.** Realised W(+1) = **497**. The prior's thresholds were 459.8 / 484.0 / 508.2,
  so 497 lands in **`continued_trend`** [1.00, 1.05). The prior gave `continued_trend` **0.26** — its
  second-ranked regime; its modal regime, `reacceleration` (0.33), did not occur. Correct band, wrong mode.
* **Turning points, deaths.** Realised W(+1) = **261**; 261/281 = 0.929 < 0.95, so the realised regime is
  **`peak_decline`**, to which the prior gave **0.22**. Its modal death regime, `plateau` (0.31), did not
  occur. **Diagnosis:** last round moved **0.200** of raw `peak_decline` mass to `plateau` on the argument
  that a pull-back from a one-week spike is an "up-then-down ⇒ plateau" path. But the specification
  classifies by the **net endpoint** change, and a spike followed by a fall of more than 5% is a net
  decline, not a plateau. **Lesson applied:** the spike-reversion transfer is cut from 0.200 to **0.090**
  at `+1` and the separate extra `peak_decline → plateau` moves of 0.07/0.05/0.03 at `+2/+3/+4` are
  **dropped entirely** (§4).
* **Underreporting.** The prior raised the case rate to 0.600 on three named improvements. **All three have
  reversed within one week** — samples-to-suspects 0.98 → 0.821, transfers 55% → 49.8%, contact follow-up
  87–89% → 85.7% — while the one negative it named (alert verification) resolved. The case rate is
  therefore lowered to **0.585** and σ widened, because the indicators are demonstrably unstable rather
  than settled. Deaths move 0.725 → **0.715** on the harmonisation evidence.
* **Late reporting.** The prior's case `unreported_this_week` was 0.681 on an accelerated delay curve; the
  acceleration rested on the same two indicators that have reversed, so the curve is decelerated back to a
  median of **4.8 days**, giving **0.698**. Deaths move 0.182 → **0.195** on the harmonisation evidence and
  Tshopo's collapsed burial coverage.
* **Spillover.** **No neighbour recorded a confirmed case in the seven days to the cutoff** — no new
  neighbour country record exists in `spread_summary.json` and Uganda remains `ended` at 2026-06-21 — so
  all nine neighbour series scored as non-events, consistent with prior `+1` probabilities of 0.069
  (Uganda) down to 0.002. The prior's central judgement, that spillover weight was moving back to the
  eastern frontier on the Aru cluster, is **partly undone**: Aru added 2 cases on 25 October and then
  **nothing for six days**. But two far stronger signals replaced it (§5): the **Uganda travel histories of
  the Kenyan and Nigerian index cases**, and **Yakoma** on the Ubangi.

### 3.5 Central path — component model

Legs: `+1` = **Sunday 1 November + week 45** (8 days); `+2` = week 46; `+3` = week 47; `+4` = week 48.

| Component | wk 43 | wk 44 | wk 45 | wk 46 | wk 47 | wk 48 |
|---|---|---|---|---|---|---|
| Ituri | 246 | **245** | 249 (×1.015) | 252 (×1.015) | 255 (×1.012) | 258 (×1.010) |
| North Kivu | 231 | **208** | 216 (×1.040) | 223 (×1.030) | 229 (×1.025) | 234 (×1.020) |
| Haut-Uélé | 20 | **29** | 30 | 30 | 31 | 31 |
| Tshopo | 10 | **11** | 12 | 12 | 13 | 13 |
| Bas-Uélé + Ubangis | 1 | **4** | 5 | 6 | 6 | 7 |
| **Subtotal** | **508** | **497** | **512** | **523** | **534** | **543** |
| Backlog allowance | — | — | **+15** | **+10** | — | — |
| **Total** | **508** | **497** | **527** | **533** | **534** | **543** |

Multiplier justification.
**Ituri ≈+1.5%/week decaying to +1.0%.** The level has been flat at 245–246 for two weeks, but the
per-test signal **reversed from −17.6% to +5.8%** (positivity 14.69% → 15.54%) on a 13.3% smaller sample
base; hospitalised patients run 359–422 at 34–40% occupancy with admissions of 59–117/day against 60–101
exits; a **blood stock-out persists against an estimated need of 4 900 bags per month, with 39–40 patients
in a critical condition**; burials are performed on only 54.8–72.5% of alerts; Mandima (9 of the province's
32 cases on 31 October), Bunia (8) and Mambasa (5) remain the drivers; and the **29 October harmonisation
touched 97% of the province's health zones**, i.e. its reported data carry substantial unreconciled
history. Held down by: Aru silent six days, and two flat weeks of level.
**North Kivu +4% decaying to +2%.** Week 43's 231 was inflated by a single 58-case Sunday; week 44's 208 is
still **+20% on week 42's 173**. Its per-test signal is the strongest in the country (**positivity
12.90% → 14.72%, +14.1%, on a 15.8% smaller base**). Pressure: **506–546 patients in care with 145–154
outside the treatment and transit centres (≈29%) and CTE/CT occupancy at 88%**; the lowest contact
follow-up nationally (**79.3–82.6%, Beni 66.2% and Kalunguta 61.9% on 31 October**); **2 187–2 820
travellers refusing screening**; no household around cases given an IPC kit on 26 October. Restraint: all
or nearly all bodies swabbed daily (47–67), alert verification at 98–100%, and front-line vaccination at
Beni reaching **1 000 of a 7 105 sub-target (14.1%)**.
**Haut-Uélé ~30, flat.** Rebounded 20 → 29; Isiro, Pawa and Wamba active to 31 October; a strike deprived
**six of its points of control** of reporting and the **Bolebole community refuses the activation of river
points of control and threatens the teams**. Held flat rather than extrapolated up from a +45% week.
**Tshopo 11 → 13.** The level is low, but detection there is impaired rather than transmission absent:
contact follow-up **44.5–73.2%** attributed by INSP to the strike and assaults, **1 of 10, 1 of 10 and 0 of
11 burial alerts acted on** over 26–29 October, a **pre-stockout of laboratory buffer reagent on 29
October**, and **22 front-line providers at Bafwasende interrupting prophylaxis for insecurity**.
**Bas-Uélé + Ubangis 4 → 7 — the fastest-rising component.** **Yakoma entered the cumulative table on 28
October with 3 confirmed cases**; Africa CDC's sitrep 159 puts **Nord-Ubangi at 6 cumulative confirmed
cases and 1 death at 30 October** against 3 at 19 October; a **confirmed patient escaped from isolation at
the HGR Wapinda**; Bas-Uélé's isolated-suspect count rose **38 → 48 → 50** with the Buta CTE still under
construction; Sud-Ubangi records the country's **lowest screening coverage, 85% against 97%**.

**Backlog allowance: +15 cases at `+1` and +10 at `+2`.** The measured sampling shortfall of week 44 is
573 validated suspects (3 208 − 2 635), ≈ **88 cases** at the week's 15.33% positivity. About a third is
assumed to be recovered inside the horizon window; the remainder sits in the upper tail (§3.7), in §7's
backfill and in §6's permanent loss. This replaces last round's zero allowance, which was set after the
only observed correction in eleven weeks turned out negative; this round the only observed case correction
was **positive (+3, Yakoma)** and a large **positive death correction (+314) is documented but withheld**.

⇒ Adopted weekly medians **527 / 533 / 534 / 543**. Week-on-week **1.0604, 1.0114, 1.0019, 1.0169**; mean
(543/497)^(1/4) = **1.02238, i.e. +2.24%/week**. Implied r = ln(1.02238)/7 = 0.0221286/7 =
**+0.00316123/day** ⇒ Rt = exp(2.77778 × ln 1.01707064) = exp(0.0470183) = **1.048**.
**Median Rt ≈ 1.05 at every horizon** — above the centre of the §3.3 envelope (1.02) but well inside it,
and justified by the fact that the §3.3 fits are computed on *reported* counts that the testing contraction
has depressed.

**Legs.** `+1` = 90 (Sunday) + 527 = **617**; `+2` = **533**; `+3` = **534**; `+4` = **543**.
Cumulative cases: 10 467 + 617 = **11 084**; + 533 = **11 617**; + 534 = **12 151**; + 543 = **12 694**.
Daily rates 77.1, 76.1, 76.3, 77.6 cases/day against the current 497/7 = 71.0/day.
Four-week-equivalent total 2 227 against (29/7) × 497 = 2 058.7, i.e. **+8.2%** over the 29-day window.

### 3.6 Deaths (data-estimated death:case ratio)

Weekly deaths ÷ weekly new cases: 0.497 (wk37), 0.467, 0.501, 0.460, 0.503, 0.455 (wk42), **0.561**
(wk43), **0.525** (wk44). Two-week mean (285+261)/(508+497) = 546/1 005 = **0.54328**; three-week
767/1 491 = **0.51442**; four-week 1 000/1 954 = **0.51177**. Cumulative CFR **48.585% (10-24) → 48.753%
(10-31)**, a rise of only +0.168 points against +0.407 the week before.

**The step up of week 43 has consolidated, not reversed.** Two consecutive weeks at 0.561 and 0.525 sit
clearly above the 0.455–0.503 band of weeks 38–42. The community share is stable — **135 of 216 week-44
Monday–Saturday deaths (62.5%)** confirmed post-mortem, against 144 of 240 (60.0%) in week 43 — so this is
not a post-mortem catch-up artifact. The provincial incremental ratios have **converged**: Ituri's
Monday–Saturday deaths 18+19+11+18+19+28 = **113 on 201 cases = 0.562** (down from 0.630), North Kivu's
residual ≈95 on 170 cases ≈ **0.559** (up from 0.492). There is therefore **no mix drag left** this round.

**Path adopted: 0.520, 0.515, 0.512, 0.510.** Reasoning: start just below the realised 0.525, because
(i) the four-week mean is 0.512 and partial mean reversion is the right central call, but (ii) deaths lag a
*rising* case curve, which supports the contemporaneous ratio rather than depressing it, and (iii) the two
provinces have converged so there is no compositional reason for a faster fall. Against a faster fall also:
the **Ituri blood stock-out with 39–40 critical patients**, **North Kivu's 88% CTE occupancy with ~29% of
patients outside centres**, and the strike.

New deaths: `+1` = 45 (Sunday) + 527 × 0.520 = 45 + 274.0 = **319**; `+2` = 533 × 0.515 = 274.5 = **275**;
`+3` = 534 × 0.512 = 273.4 = **273**; `+4` = 543 × 0.510 = 276.9 = **277**.
Cumulative deaths **5 422, 5 697, 5 970, 6 247**; cumulative CFR 5 422/11 084 = **48.918%** →
5 697/11 617 = **49.040%** → 5 970/12 151 = **49.132%** → 6 247/12 694 = **49.212%** — a rise of **+0.459
points** against the anchor's 48.753%, i.e. **+0.11 points/week**, decelerating from the +0.17 just
observed. In weekly level terms the death path is 274, 275, 273, 277 against W(0) = 261, i.e.
(277/261)^(1/4) = **+1.50%/week** — far below the measured +4.6 to +8.7%/week fits, because those are
inflated by the week-43 spike, and above the one-week ratio of 0.916, because that is reversion from it.

### 3.7 Intervals

Bands are placed on the weekly-new **legs**; cumulative quantiles are formed by **running sums of the leg
quantiles** (the persistent-regime / perfect-correlation assumption). That guarantees
`+1 cumulative = anchor + +1 new` at every quantile, cumulative ≥ anchor everywhere, and monotonicity in
horizon at every quantile level. Each leg ladder is M × exp(zσ) on the standard-normal z-ladder
(±0.1257, ±0.2533, ±0.3853, ±0.5244, ±0.6745, ±0.8416, ±1.0364, ±1.2816, ±1.6449 for the 10%…90%
intervals), with explicit tail inflation at the 80% and 90% levels.

**σ is calibrated to the measured weekly volatility of this series.** The seven observed week-on-week log
ratios (wk37→44) for cases are −0.185726, −0.215280, +0.240226, −0.050540, +0.048487, +0.044278,
−0.021892; mean **−0.0200639**, Σ(deviations²) = **0.143075**, sample sd = √(0.143075/6) = **0.1544**.
For deaths the same calculation on −0.246296, −0.145182, +0.154151, +0.039392, −0.052872, +0.254326,
−0.087970 gives mean **−0.0120644**, Σ(deviations²) = **0.181251**, sd = √(0.181251/6) = **0.1738**.
**Death volatility again exceeds case volatility (0.174 vs 0.154)**, so death σ is set above case σ at
every horizon on measured rather than assumed grounds.

**Adopted σ** — cases **0.160/0.155** (down/up) at `+1`, **0.235/0.235** at `+2`, **0.290/0.290** at `+3`,
**0.335/0.335** at `+4`; deaths **0.185/0.190**, **0.260/0.275**, **0.315/0.335**, **0.355/0.380**.
Cases are set essentially **symmetric** this round because both tails are now driven by *measured, active*
mechanisms rather than one measured and one contingent. Deaths retain an **upward skew (σ_up > σ_down)**,
but the justification has changed from last round's scoring record to a single dated quantity: the
**withheld +314 Ituri harmonisation** (§2.1 check 5).

**How the width changes across horizons, and why.**
* **`+1` is the narrowest** (90% case leg 455–876 around 617, ×0.74 to ×1.42). It is an **8-day bridging
  leg** containing one nowcast day (18.1% of the leg) and one unobserved week; σ_down of 0.160 is just
  above the one-week measured sd of 0.154, carrying the nowcast variance plus trend uncertainty.
* σ grows to 0.235 at `+2`, 0.290 at `+3` and 0.335 at `+4` — close to the √k accumulation of a random walk
  in logs (0.160 × √2 = 0.226, × √3 = 0.277, × √4 = 0.320), inflated for trend uncertainty and then damped
  for mean reversion.
* Six identified mechanisms drive the tails rather than generic noise:
  (i) **the sampling shortfall of week 44** — 573 unsampled validated suspects ≈ 88 cases — printing
  when the pipeline recovers (upper tail; a third is already in the median);
  (ii) **per-test acceleration in both main provinces** on a contracting base (upper tail);
  (iii) **the withheld +314 death harmonisation**, which can re-enter the national cumulative on any single
  day within the window (death upper tail only, and the reason hi80/hi90 are inflated ×1.06–1.08 and
  ×1.17–1.22 rather than the ×1.03–1.05 and ×1.10–1.16 used for cases);
  (iv) **the health-personnel strike and assaults on teams**, which have already stopped a treatment centre
  and six points of control reporting — a reporting failure depresses a weekly leg mechanically
  (lower tail, and a mechanical one);
  (v) **the laboratory supply constraint** (Tshopo buffer-reagent pre-stockout) continuing or spreading,
  which would hold sample volumes at the week-44 level or below (lower tail);
  (vi) **retrospective corrections of either sign** — +3 (Yakoma, 28 October), −10 (21 October), +369 (22
  July) bracket the observed case range (both tails).
* **No external cross-check exists later than 19 October** (§2.1 check 7); this is carried as an extra
  ×1.03 on the `+1` and `+2` upper tails and ×0.98 on their lower tails, folded into the figures above.

Adopted leg quantiles (5th/25th/50th/75th/95th shown; the CSV carries all 19):

| leg | lo90 | lo50 | median | hi50 | hi90 |
|---|---|---|---|---|---|
| cases +1 (8 d) | 455 | 554 | **617** | 685 | 876 |
| cases +2 | 344 | 455 | **533** | 625 | 879 |
| cases +3 | 312 | 439 | **534** | 649 | 981 |
| cases +4 | 291 | 433 | **543** | 681 | 1 093 |
| deaths +1 (8 d) | 228 | 282 | **319** | 363 | 532 |
| deaths +2 | 170 | 231 | **275** | 331 | 519 |
| deaths +3 | 153 | 221 | **273** | 342 | 559 |
| deaths +4 | 144 | 218 | **277** | 358 | 606 |

Worked cumulative example at `+4` (cases): lo90 = 10 467 + (455+344+312+291) = 10 467 + 1 402 = **11 869**;
median = 10 467 + (617+533+534+543) = 10 467 + 2 227 = **12 694**; hi90 = 10 467 + (876+879+981+1 093) =
10 467 + 3 829 = **14 296**.

**Scenario anchoring of the 90% legs.** A sustained **−10%/week** from 497 gives week 45 = 447 and a `+1`
leg of 90 + 447 = **537**, between lo60 (539) and lo70 (523) — about the 38th percentile; over four weeks
it gives 497 → 447 → 403 → 362 → 326 and a `+4` leg of **326**, between lo90 (291) and lo80 (346) — about
the 14th percentile. A continuation of **North Kivu's week-42-to-44 pace applied nationally** (208/173 over
two weeks = +9.6%/week) gives week 48 = 497 × 1.096⁴ = **717**, between hi60 (720) and hi50 (681) — about
the 80th percentile. Implied sustained weekly ratios off the `+4` leg: (291/497)^(1/4) = **0.875
(−12.5%/week)** at lo90 and (1 093/497)^(1/4) = **1.218 (+21.8%/week)** at hi90.

**Implied cumulative CFR at matching quantile pairs at `+4`:** lo90 5 798/11 869 = **48.85%**,
lo50 6 055/12 348 = **49.04%**, median **49.21%**, hi50 6 497/13 107 = **49.57%**,
hi90 7 319/14 296 = **51.20%** — all above the observed 48.753%, as the median path requires, and all far
below the known-outcome CFR of **64.38%**.

## 4. Turning points (`forecasts/all/turning_points/2026-11-03.csv`)

**Current dynamics, both metrics.** *Cases:* weekly new confirmed cases 475 → 383 → 487 → 463 → 486 → 508
→ **497**; week-on-week ratios **0.806, 1.272, 0.951, 1.050, 1.045, 0.978**; Rt proxies **0.95** (1 wk),
**1.02** (2 wk), **1.05** (3 wk), **1.01** (4 wk), **1.12** (5 wk), **1.02** (6 wk), **0.96** (7 wk);
log-linear fits **+1.13% (3 wk), +2.60% (4 wk), +1.34% (5 wk), +2.53% (7 wk)** — all positive. The per-test
test (§3.2) puts the *real* matched-window change at **+11.3% nationally** on a 14.0% smaller sample base,
with both main provinces moving the same way (Ituri +5.8% per test, North Kivu +10.0%… **+14.1%** per
test). **The current regime is a shallow rise of about +1.5 to +2.5%/week whose reported expression is
being held flat by a testing contraction.** *Deaths:* weekly confirmed deaths 222 → 192 → 224 → 233 → 221 →
285 → **261**; ratios **0.865, 1.167, 1.040, 0.948, 1.290, 0.916**; measured weekly log-sd **0.174**
against cases' **0.154**; log-linear fits **+8.67% (3 wk), +6.13% (4 wk), +5.20% (5 wk), +4.61% (7 wk)**.
**The current regime for deaths is a rise with a one-week pull-back from the week-43 spike**, on a stable
community share (62.5%) and with the two main provinces' incremental ratios converged at ≈0.56.

**Regime classification** is by the **net** level at the endpoint of `+k` relative to now (W(0) = **497**
cases, **261** deaths), not by the extreme touched; up-then-down paths that end net-flat are `plateau`, but
up-then-down paths that end net *below* −5%/week sustained are `peak_decline` (the correction forced by
§3.4's death miss). Bands are separated by **sustained weekly ratios ρ**:

*Cases.*
* `continued_trend`: the present shallow rise persists, **ρ ∈ [1.00, 1.05)**. Brackets all four log-linear
  fits (1.0113, 1.0260, 1.0134, 1.0253) and the median path (1.0224).
* `plateau`: the rise is **arrested**, endpoint net flat to marginally down, **ρ ∈ [0.95, 1.00)**.
* `reacceleration`: **ρ ≥ 1.05** — sustained growth faster than +5%/week.
* `peak_decline`: **ρ < 0.95** — a sustained decline steeper than −5%/week.
* Level thresholds (497 × 0.95^k, 497, 497 × 1.05^k): `+1` 472.15 / 497.0 / 521.85; `+2` 448.54 / 497.0 /
  547.94; `+3` 426.12 / 497.0 / 575.34; `+4` 404.81 / 497.0 / 604.11.

*Deaths.* Same construction, with the upper band widened to **1.06** for the metric's higher measured
volatility (sd 0.174) and steeper measured drift (+4.6% to +8.7%/week): `peak_decline` ρ < 0.95; `plateau`
ρ ∈ [0.95, 1.00); `continued_trend` ρ ∈ [1.00, 1.06); `reacceleration` ρ ≥ 1.06. Level thresholds:
`+1` 247.95 / 261.0 / 276.66; `+2` 235.55 / 261.0 / 293.26; `+3` 223.78 / 261.0 / 310.85;
`+4` 212.59 / 261.0 / 329.51.

**Derivation from the Numbers distribution (not from the median).** Each leg's 19 quantiles is converted to
a **weekly rate** W(+k) and the mass in each level band is summed, so **every path is classified**. At
`+2..+4` the legs are already weekly rates (the backlog allowance is part of the *reported* weekly rate,
and the specification states that the regimes are defined on the reported series, so reporting artifacts
can change them). At `+1` the leg is an 8-day bridge, converted **proportionally**: W(+1) = leg(+1) ×
(1 − 90/617) = leg × **0.854133** for cases and leg × (1 − 45/319) = leg × **0.858934** for deaths. The
proportional conversion (rather than subtracting a fixed 90/45) is coherent with the multiplicative model
and is the one approximation in this step.

Case W ladders (5th…95th percentile):
* +1: 389, 425, 447, 460, 473, 484, 495, 506, 517, **527**, 537, 548, 560, 571, 585, 601, 619, 662, 748
* +2: 344, 387, 418, 437, 455, 471, 487, 502, 517, **533**, 549, 566, 584, 603, 625, 650, 680, 749, 879
* +3: 312, 361, 395, 418, 439, 459, 478, 496, 515, **534**, 554, 575, 597, 622, 649, 682, 721, 813, 981
* +4: 291, 346, 384, 410, 433, 456, 477, 499, 521, **543**, 566, 591, 618, 647, 681, 720, 768, 884, 1 093

Worked arithmetic (cases):
* **+1:** P(W < 472.15) interpolates between the 20th (460) and 25th (473): 0.20 + (12.15/13) × 0.05 =
  **0.2467**. P(W < 497.0) between the 35th (495) and 40th (506): 0.35 + (2/11) × 0.05 = **0.3591**.
  P(W ≤ 521.85) between the 45th (517) and 50th (527): 0.45 + (4.85/10) × 0.05 = **0.4743**.
  Raw: `peak_decline` **0.2467**, `plateau` **0.1124**, `continued_trend` **0.1152**, `reacceleration`
  **0.5257**; sum 1.0000 ✓
* **+2:** P(W < 448.54) = 0.20 + (11.54/18) × 0.05 = **0.2321**; P(W < 497.0) = 0.35 + (10/15) × 0.05 =
  **0.3833**; P(W ≤ 547.94) = 0.50 + (14.94/16) × 0.05 = **0.5467** ⇒ pd **0.2321**, pl **0.1513**,
  ct **0.1634**, re **0.4533** ✓
* **+3:** P(W < 426.12) = 0.20 + (8.12/21) × 0.05 = **0.2193**; P(W < 497.0) = 0.40 + (1/19) × 0.05 =
  **0.4026**; P(W ≤ 575.34) = 0.60 + (0.34/22) × 0.05 = **0.6008** ⇒ pd **0.2193**, pl **0.1833**,
  ct **0.1981**, re **0.3992** ✓
* **+4:** P(W < 404.81) = 0.15 + (20.81/26) × 0.05 = **0.1900**; P(W < 497.0) = 0.35 + (20/22) × 0.05 =
  **0.3955**; P(W ≤ 604.11) = 0.60 + (13.11/27) × 0.05 = **0.6243** ⇒ pd **0.1900**, pl **0.2055**,
  ct **0.2288**, re **0.3757** ✓

Two documented adjustments to the raw level-based reading:
1. **Sustainment qualifier at `+1`.** A single week cannot establish a *sustained* rebound or a peak then
   *sustained* decline, and the last three Sundays (88, 97, 96 cases) show how much one day moves a weekly
   total. Mass is moved between **adjacent** bands on the ρ ordering (peak_decline < plateau <
   continued_trend < reacceleration): **0.145** of raw `reacceleration` → `continued_trend` and **0.095**
   of raw `peak_decline` → `plateau`. re 0.5257 → **0.3807**; ct 0.1152 → **0.2602**; pd 0.2467 →
   **0.1517**; pl 0.1124 → **0.2074**.
2. **Shape correction (`+2..+4`).** A level-only rule mis-classifies paths that dip below the band and
   rebound, or overshoot and fall back — by the specification those end as `plateau`. The share of
   endpoint-in-band paths arriving via a mid-window reversal grows with the number of intermediate weeks:
   **8% / 14% / 20%** of `continued_trend`, **5% / 8% / 10%** of `peak_decline` and **8% / 12% / 16%** of
   `reacceleration` at `+2`/`+3`/`+4` are moved to `plateau`.
   At `+4` (cases): 0.2288 × 0.20 = 0.04576, 0.1900 × 0.10 = 0.01900 and 0.3757 × 0.16 = 0.06011 moved ⇒
   ct **0.1830**, pd **0.1710**, re **0.3156**, pl **0.3304**.
   **Changed from last round:** the extra `peak_decline → plateau` transfers of 0.07/0.05/0.03 are
   **dropped**, because §3.4 shows they mis-stated a spike reversion that was in fact a net decline.

**DRC cases:** `continued_trend` **0.26 / 0.15 / 0.17 / 0.18**; `plateau` **0.21 / 0.21 / 0.28 / 0.33**;
`peak_decline` **0.15 / 0.22 / 0.20 / 0.17**; `reacceleration` **0.38 / 0.42 / 0.35 / 0.32**
(each set sums to 1.00; `any_substantial_change` **0.74 / 0.85 / 0.83 / 0.82**).

Death W ladders (leg × 0.858934 at `+1`; leg itself at `+2..+4`):
* +1: 196, 214, 226, 235, 242, 248, 255, 261, 268, **274**, 281, 288, 295, 302, 312, 321, 333, 370, 457
* +2: 170, 193, 210, 221, 231, 240, 249, 257, 266, **275**, 285, 295, 306, 318, 331, 347, 366, 419, 519
* +3: 153, 179, 197, 209, 221, 231, 242, 252, 262, **273**, 285, 297, 311, 325, 342, 362, 386, 449, 559
* +4: 144, 172, 192, 205, 218, 230, 242, 253, 265, **277**, 291, 305, 321, 338, 358, 381, 411, 487, 606

Worked arithmetic (deaths):
* **+1:** P(W < 247.95) = 0.25 + (5.95/6) × 0.05 = **0.2996**; P(W < 261.0) = **0.4000** (261 is exactly the
  40th percentile); P(W ≤ 276.66) = 0.50 + (2.66/7) × 0.05 = **0.5190** ⇒ raw pd **0.2996**, pl **0.1004**,
  ct **0.1190**, re **0.4810**. Sustainment qualifier: **0.150** of raw re → ct and **0.090** of raw pd →
  pl (down from last round's 0.200, per §3.4) ⇒ pd **0.2096**, pl **0.1904**, ct **0.2690**, re **0.3310**.
* **+2:** P(W < 235.55) = 0.25 + (4.55/9) × 0.05 = **0.2753**; P(W < 261.0) = 0.40 + (4/9) × 0.05 =
  **0.4222**; P(W ≤ 293.26) = 0.55 + (8.26/10) × 0.05 = **0.5913** ⇒ raw pd 0.2753, pl 0.1469, ct 0.1691,
  re 0.4087; shape correction (8%/5%/8%) moves 0.0600 to plateau ⇒ ct **0.1556**, pd **0.2615**,
  re **0.3760**, pl **0.2069**.
* **+3:** raws P(W < 223.78) = 0.25 + (2.78/10) × 0.05 = **0.2639**; P(W < 261.0) = 0.40 + (9/10) × 0.05 =
  **0.4450**; P(W ≤ 310.85) = 0.60 + (13.85/14) × 0.05 = **0.6495** ⇒ pd 0.2639, pl 0.1811, ct 0.2045,
  re 0.3505; shape correction (14%/8%/12%) moves 0.0918 ⇒ ct **0.1759**, pd **0.2428**, re **0.3084**,
  pl **0.2729**.
* **+4:** raws P(W < 212.59) = 0.20 + (7.59/13) × 0.05 = **0.2292**; P(W < 261.0) = 0.40 + (8/12) × 0.05 =
  **0.4333**; P(W ≤ 329.51) = 0.65 + (8.51/17) × 0.05 = **0.6750** ⇒ pd 0.2292, pl 0.2041, ct 0.2417,
  re 0.3250; shape correction (20%/10%/16%) moves 0.1233 ⇒ ct **0.1934**, pd **0.2063**, re **0.2730**,
  pl **0.3274**.

**DRC deaths:** `continued_trend` **0.27 / 0.15 / 0.18 / 0.19**; `plateau` **0.19 / 0.21 / 0.27 / 0.33**;
`peak_decline` **0.21 / 0.26 / 0.24 / 0.21**; `reacceleration` **0.33 / 0.38 / 0.31 / 0.27**;
`any_substantial_change` **0.73 / 0.85 / 0.82 / 0.81**. (The `+2` death set is rounded as 0.15 rather than
0.16 for `continued_trend`, the smallest distortion that preserves the sum of 1.00: raw 0.1556.)

All values are interior; the series are point-in-time and **not** monotone (case `continued_trend` dips at
`+2` and recovers; death `reacceleration` crests at `+2`), which the specification permits. **No regime
exceeds 0.42.** The substantive statement: for **cases** `reacceleration` is modal at every horizon
(0.32–0.42), driven by the per-test acceleration in both main provinces and the 88-case sampling backlog,
with `plateau` rising to 0.33 at `+4` as mean reversion accumulates; for **deaths** `reacceleration` is
modal at `+1`–`+3` (0.33 / 0.38 / 0.31), principally because the withheld +314 harmonisation sits in the
upper tail of the death legs, and `plateau` takes over at `+4` (0.33).

## 5. Spillover (`forecasts/all/spread/2026-11-03.csv`)

`source_countries = DRC`. Nine land-border neighbours + `ANY_NEIGHBOUR`. **Africa CDC's readiness
categorisation is unchanged**: **DRC and Kenya Priority 1A; Uganda, the Central African Republic, South
Sudan, the Republic of the Congo, Burundi and Rwanda Priority 1B; Angola, Ethiopia, Tanzania and Zambia
Priority 2**, high-priority countries having completed repeat readiness assessments including in high-risk
subnational units. WHO's standing risk assessment (very high within DRC, high for land-border neighbours,
low elsewhere) and its named corridors (**Ariwara–Aru–Mahagi to Uganda's West Nile and onward to Eastern
Equatoria State**, Bunia–Nizi–Mahagi, Bunia–Tchomia on Lake Albert, Beni–Kasindi) are carried over from
report 23; no newer WHO assessment exists in the repository.

**The decisive new evidence is outside DRC.** Africa CDC's sitreps of 26 and 27 October and 1 November
record that **Nigeria's index case — a 42-year-old woman of Ugandan origin resident in Abuja — travelled to
Uganda on 19 September 2026 and returned to Nigeria on 3 October 2026**, developed symptoms on 7 October
and was confirmed on 20 October, and that her virus is **near-identical to that of the Kenyan index case
apart from a single base-pair change**, with the **travel route and main source of infection still under
investigation**. The **Kenyan index case** travelled Buta → Kisangani → Beni and then **by road to Kampala
on 2 October**, flying Entebbe → Nairobi on **3 October**; Kenya's outbreak has since grown to **9 confirmed
cases with local transmission in Nairobi**, its third case died on 23 October, and **nine listed contacts
travelled out of Kenya**. Two confirmed exports therefore crossed Uganda within a fortnight and **neither
was detected there**, while an open source-investigation could itself yield a confirmed Ugandan case.
Against that, **Aru — last round's decisive eastern signal — added 2 cases on 25 October (cumulative 25)
and then recorded nothing for six days**, Mahagi is `ended` and Ariwara `silent` since 17 August. On the
north-western frontier, **Yakoma (Nord-Ubangi), on the Ubangi facing CAR, entered the cumulative table on
28 October with 3 confirmed cases**, Africa CDC puts **Nord-Ubangi at 6 cases and 1 death at 30 October**
(3 at 19 October), a **confirmed patient escaped from isolation at the HGR Wapinda**, the **point-of-entry
providers of the Bas-Uélé health zones bordering Nord-Ubangi and the CAR remain to be trained**, and
**Sud-Ubangi records the lowest screening coverage in the country (85% against 97%), with 15% of travellers
refusing screening and 23.4% at Akula**, its Libenge and Dongo posts not reporting.

Terminal (`+4`, the 26 days from the 2026-11-03 cutoff to 2026-11-29) importation probabilities and their
in-repo drivers:

* **Uganda 0.390** (prior round 0.345) — the largest move, and upward. *Base rate:* 0 events in **132 days
  = 18.857 weeks** ⇒ Jeffreys weekly hazard 0.5/(18.857 + 0.5) = **0.025830** ⇒ over 26 d = 3.7143 weeks,
  1 − exp(3.7143 × ln(1 − 0.025830)) = 1 − exp(−0.097198) = **0.0926**.
  *Up:* the **two documented transits of Uganda by confirmed exported cases** (Kenya's index by road to
  Kampala on 2 October; Nigeria's index resident in Uganda 19 September – 3 October) with **near-identical
  viruses** and an **open source investigation**; **Mutwanga (the Kasindi–Bwera crossing zone) and Tchomia
  (Lake Albert) both last confirmed 29 October** and both active; **Beni supplying 13 of North Kivu's 18
  cases on 31 October** with contact follow-up there at 66.2%; WHO's four named corridors; **272 771–330 106
  travellers/day with 2 187–2 820 North Kivu screening refusals**; and the **15 imports** precedent.
  *Down:* **132 case-free days**; **Aru silent six days**; Mahagi `ended`, Ariwara `silent`; 831/831
  contacts completed; **3 525 persons tested for 20 cases (0.57% positivity)**; Priority 1B with mobile
  laboratories at Bwera and Arua. Lifted **4.21-fold** over the base rate, up from 3.54 — the entire
  increase is the two Uganda transits, which replace the (now stalled) Aru cluster as the dominant driver.
  P(local | imported) = **0.40** (5 local followed 15 imports — the only data-anchored ratio in this file)
  ⇒ local **0.156**.
* **Central African Republic 0.205** (prior 0.175) — the second-largest move. *Up:* **Yakoma's 3 cases on
  28 October** on the Ubangi facing CAR, doubling Nord-Ubangi's affected zones; **Nord-Ubangi 3 → 6
  cumulative confirmed cases in eleven days**; the **escape of a confirmed patient from isolation at the
  HGR Wapinda**; **untrained point-of-entry staff on the Bas-Uélé zones bordering Nord-Ubangi and the CAR**;
  **Sud-Ubangi's 85% screening coverage with 23.4% refusals at Akula and two posts not reporting**;
  Bas-Uélé's isolated suspects rising 38 → 48 → 50 with the Buta CTE under construction. *Down:* Bas-Uélé's
  last confirmed case is still **2026-10-09**; Sud-Ubangi `silent` since 22 September; CAR is Priority 1B
  with a completed contingency plan. Local ratio 0.35 ⇒ **0.072**.
* **South Sudan 0.200** (prior 0.215) — **lowered**, the only reduction. *Up:* Aru abuts South Sudan and
  remains the largest border-zone cluster (25 cases); WHO's corridor runs Aru "onward to Eastern Equatoria
  State"; Haut-Uélé rebounded 20 → 29 cases and is active to 31 October. *Down:* **Aru has recorded no case
  in six days**; **Dungu — the Haut-Uélé zone bordering South Sudan — is still `silent` at 2026-09-18, 43
  days**; the strike removed **six Haut-Uélé points of control** from reporting (a detection gap, not an
  exposure change); Priority 1B. Local ratio 0.36 ⇒ **0.072**.
* **Republic of the Congo 0.105** (prior 0.100) — nudged up. Tshopo is at 11 cases/week with its last case
  29 October, and the Kisangani river corridor is the route — the Kenyan index used exactly the
  Buta → Kisangani → Beni axis. Its detection is impaired rather than its transmission absent: contact
  follow-up 44.5–73.2% under the strike and assaults, **1 of 10 and 1 of 10 burial alerts acted on, then
  none of 11**, a laboratory buffer-reagent pre-stockout, and 22 front-line providers interrupting
  prophylaxis at Bafwasende. Priority 1B. Local ratio 0.32 ⇒ **0.034**.
* **Rwanda 0.092** (prior 0.090) — essentially unchanged. North Kivu's southern zones (Katwa, Kyondo,
  Butembo, Kalunguta) all notified on 31 October and Kalunguta's contact follow-up is 61.9%. Against that,
  **Goma remains `ended`** and South Kivu records no transmission. Priority 1B. Local ratio 0.35 ⇒ **0.032**.
* **Burundi 0.048** (prior 0.050) — nudged down. South Kivu remains quiet (1 of 34 zones, 8 957–11 637
  travellers/day) and the Kavimvira corpse-repatriation signal of 20 October has not recurred.
  Priority 1B. Local ratio 0.36 ⇒ **0.017**.
* **Tanzania 0.022, Zambia 0.014, Angola 0.010** — unchanged. No affected health zone is adjacent to any of
  the three (South Kivu quiet; Bas-Uélé and the Ubangis remote from all three; Angola's DRC-border
  provinces unaffected); all three Priority 2 with completed readiness assessments.
  Local **0.008 / 0.004 / 0.003**.

**Drivers I could not assess** and have therefore carried only as a structural prior, flagged: the
*sensitivity of neighbour detection*, which sets the local:imported ratio at 0.30–0.36 for every neighbour
except Uganda (whose 0.40 is data-anchored at 5 local per 15 imports); the actual volume of informal
crossings on the Aru–Arua, Ubangi and Dungu frontiers (no in-repo data); how Yakoma's three cases arose and
whether they are linked to Wapinda (INSP does not say); the outcome of the Nigerian index case's source
investigation (explicitly open); the disposition of the nine Kenyan contacts who travelled out of Kenya
(Member States informed, outcome not reported); and neighbour-side testing volumes other than Uganda's
3 525.

**Hazard accumulation.** The event window runs from the **information cutoff** (2026-11-03), so the
elapsed-day fractions at `+1..+4` are 5/26 = 0.192, 12/26 = 0.462, 19/26 = 0.731, 1.000. Weights adopted
for **all nine** neighbours: **0.20 / 0.47 / 0.74 / 1.00** for `imported_case` and **0.16 / 0.42 / 0.71 /
1.00** for `local_transmission` (the lag reflects that a local case requires an import plus a generation
interval). No neighbour is front-loaded: the Uganda transits are dated **before** the cutoff, so they raise
the *level* of the hazard rather than its timing. A floor of **0.001** is applied so that no probability is
reported as exactly zero (it binds only on Angola's `local_transmission` at `+1`, raw 0.00048).

**`ANY_NEIGHBOUR` = 1 − Π(1 − p_i)**, under an assumption of **approximate conditional independence**: the
nine hazards act on different frontiers, corridors and health-zone clusters, and the one common driver —
national prevalence and its border-province composition — is already embedded in each `p_i`, so the
residual dependence is weak and positive. Weak positive dependence would shade `ANY` marginally down, so
the values are a mild upper estimate within the stated bounds.
Imported **0.199 / 0.418 / 0.588 / 0.713** (Σp_i = 0.217 / 0.510 / 0.804 / 1.086; max p_i = 0.078 / 0.183 /
0.289 / 0.390); local **0.063 / 0.156 / 0.254 / 0.342** (Σp_i = 0.065 / 0.166 / 0.283 / 0.398; max p_i =
0.025 / 0.066 / 0.111 / 0.156). Worked example at `+4` imported:
Π(1−p_i) = 0.610 × 0.800 × 0.795 × 0.895 × 0.908 × 0.952 × 0.978 × 0.986 × 0.990 = **0.286539** ⇒ ANY =
**0.713461 → 0.713**, and 0.390 ≤ 0.713 ≤ min(1, 1.086) = 1.000 ✓. Every series is non-decreasing,
`local ≤ imported` for each neighbour and for the aggregate at every horizon, and all probabilities are
interior (0.001–0.713).

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-11-03.csv`)

Signals triangulated for DRC at **2026-10-31**:

1. **Observed-vs-plausible CFR.** Reported 5 103/10 467 = **48.753%**. Taking death ascertainment **0.715**
   and a true CFR of **40%**: true deaths = 5 103/0.715 = **7 137.1**; true cases = 7 137.1/0.40 =
   **17 842.7**; case reporting rate = 10 467/17 842.7 = **0.5866**. At a true CFR of 38%: 18 781.8 ⇒
   **0.5573**. At 42%: 16 993.1 ⇒ **0.6160**. Central **0.557–0.616**, midpoint **0.587**.
2. **The sampling pipeline has fallen behind the suspect pipeline again — the key negative, and a
   reversal.** Samples analysed 26–31 October (**2 635**) against validated suspected cases (**3 208**) is
   **0.821**, against week 43's **0.980**. This is the exact indicator that justified last round's upgrade,
   and it has undone itself inside one week.
3. **Testing volume down sharply** on a matched window: samples **3 063 → 2 635 (−14.0%)** with national
   positivity **13.78% → 15.33%**. Falling test volume on rising positivity is the signature of detection
   falling behind incidence. Negative.
4. **Transfers of investigated suspects to transit or treatment centres fell:** **50.4 / 50.6 / 46.6 /
   64.4 / 45.6 / 43.5%**, week mean 1 596/3 208 = **49.8%**, against ≈55% last round. Negative.
5. **Contact follow-up slipped:** **84.5 / 85.4 / 87.2 / 84.5 / 85.8 / 86.6%** over 26–31 October, mean
   **85.7%**, against 87–89% last round and never at the 95% threshold; North Kivu lowest at **79.3–82.6%**
   with **Beni 66.2% and Kalunguta 61.9%**; **Tshopo 44.5–73.2%** attributed by INSP to the strike and the
   assaults; **502 contacts unfollowable for aggressions** on 26 October; Ituri transmitted **no contact
   data at all on 25 October**. Negative.
6. **But alert verification recovered decisively — the binding defect of last round is gone.** Alerts
   verified **100 / 93.3 / 100 / 99.4 / 100 / 98.9%**, against North Kivu's 626 of 2 074 unverified on 23
   October with 972 carried over. Strongly positive. The bottleneck has **moved down the cascade**, from
   verification to sampling, which is worse for ascertainment because the sampling step is where a case
   becomes confirmable.
7. **Investigation of validated suspects stayed high:** 95.9 / 97.2 / 98.4 / 99.0 / 78.7 / 97.6%, with one
   bad day (30 October, 99 uninvestigated). Mildly positive.
8. **Reporting coverage is mixed and strike-affected:** six provinces transmitted alert data on 26, 28 and
   30 October and five on 27, 29 and 31 October (against 4–7 last round); the **Kasenyi treatment centre
   did not report on 30 October for the providers' strike**; a strike deprived **six Haut-Uélé points of
   control** of reporting; Nord-Ubangi produced no contact figure at all. Net mildly negative.
9. **Post-mortem confirmation as a share of detection is flat:** **135 of 404 week-44 Monday–Saturday
   confirmations (33.4%)** were community deaths confirmed post-mortem, against 34.1% in week 43. Neutral.
10. **Bodies escaping ascertainment — Ituri steadied, North Kivu complete, Tshopo collapsed.** Ituri
    performed burials on **54.8 / 61.1 / 71.0 / 69.1 / 72.3 / 72.5%** of alerts over 26–31 October (a
    firmer 70%+ at the end of the week, against 58.6–71.8% last round); **North Kivu swabbed 55, 57, 67,
    47, 51 and 59 bodies**, matching or exceeding its alerts on four of six days; but **Tshopo carried out
    1 of 10 burials with 2 of 10 bodies swabbed on 26 October, 1 of 10 with 1 swabbed on 27 October and
    none of 11 alerts on 29 October**. Net slightly positive in the two provinces carrying ~90% of deaths,
    strongly negative in one small one.
11. **A documented, quantified death deficit.** The **29 October Ituri harmonisation touched reported data
    for 97% of the province's health zones and raised its cumulative death count from 3 436 to 3 750**
    (+314, or +9.1% of the province's stock and **+6.2% of the national stock**), and that figure is **not
    in the series at the anchor** (§2.1 check 5). Strictly, a reconciliation finding is a *pending* report
    and so belongs to §7, not §6; but a reconciliation that touches 97% of a province's health zones and
    recovers 9% of its deaths is also direct evidence that the routine death channel leaks more than
    previously assumed. I therefore split it: the **arrival** of the +314 sits in §3.7's death upper tail
    and in §7's lengthened death backfill tail, while the **inference about channel quality** lowers the
    §6 death reporting rate by one notch, 0.725 → **0.715**.
12. **Infection prevention gaps imply continuing undetected exposure.** **No household around the cases in
    North Kivu was given an infection prevention and control kit on 26 October** and none was decontaminated
    on 28 October; IPC inputs were insufficient at Mandima and Nia-Nia; **301 health-worker cases and 48
    health-worker deaths** stand at the latest consolidation. Negative.
13. **Access and security are deteriorating in a newly specific way.** INSP now names **a strike of the
    health personnel for lack of remuneration, with aggressions and threats against the response teams**,
    as the cause of surveillance and follow-up shortfalls; the **Bolebole community (Pawa and Wamba)
    refuses the activation of the river points of control and threatens the teams**; the **Butuhe point of
    control has been closed since 26 September**. Negative, and only partly quantifiable.
14. **Border detection is leaking on the north-western frontier.** **Sud-Ubangi screening coverage 85%
    against 97% nationally, 15% of travellers refusing (23.4% at Akula), Libenge and Dongo not reporting**;
    Bas-Uélé's CAR-facing point-of-entry staff untrained. Negative.
15. **Geographic expansion is itself an ascertainment signal.** **67 of 178 health zones (37.6%)** across
    eight provinces, up from 66; **Nord-Ubangi doubled its affected zones with Yakoma at 3 cases** and a
    confirmed patient escaping isolation at Wapinda; Bas-Uélé's isolated suspects rose 38 → 50 with its
    standardised CTE still under construction. Negative.
16. **Pharmaceutical interventions take no ascertainment credit.** There is **no licensed BDBV vaccine**;
    ERVEBO is licensed for Zaire ebolavirus and is used compassionately for front-line providers (**Ituri
    cumulative 2 448 at 31 October**, up from 1 613 at 23 October; **North Kivu/Beni 1 000 of a 7 105
    sub-target, 14.1%**, with 1 600 of 2 600 doses remaining and the ultra-cold chain installed; Haut-Uélé
    589). **PARTNERS, EBO-PEP and Oracle continued through 29 October with no result reported** and TUMAINI
    remained at the sensitisation stage. None of this changes case or death detection within the window.

**Signals I could not assess:** no in-repo estimate of the fraction of infections that are paucisymptomatic
and never present; no serosurvey; no capture–recapture; no explicit onset-to-report delay distribution
(bearing on §7); and no denominator for suspected cases never tested, since the suspected-case columns of
the daily file are stale at 2026-08-04.

⇒ **DRC cases `reporting_rate` 0.585** (50% 0.500–0.665; 90% 0.368–0.780) ⇒ `underreporting_rate`
**0.415** (0.335–0.500; 0.220–0.632) and `underreporting_factor` **1.71** (1.50–2.00; 1.28–2.72).
**Lowered from 0.600.** All three measured indicators that justified last round's upgrade have reversed
(2, 4, 5), offset by one decisive recovery (6); the CFR triangulation independently centres on **0.587**
and the median is set at **0.585**, essentially on it. The ladder is a logit-normal with logit(0.585) =
ln(1.409639) = **0.343334** and σ = **0.51**, **widened from 0.49** precisely because the pipeline
indicators proved unstable within a single week rather than settled, with the 90% legs widened further
(0.379 → **0.368** and 0.765 → **0.780**) to carry the unmeasurable signals (11, 13, 14).

**DRC deaths `reporting_rate` 0.715** (0.648–0.774; 0.522–0.858) ⇒ **0.285** (0.226–0.352; 0.142–0.478)
and factor **1.40** (1.29–1.54; 1.17–1.92). Ladder: logit(0.715) = ln(2.508772) = **0.919793**, σ = **0.46**
(widened from 0.44), 90% legs widened to **0.522 / 0.858**. Lowered one notch from 0.725 on signal 11,
partly offset by Ituri's steadier burial coverage and North Kivu's complete post-mortem swabbing.

Factor legs mirror correctly: 1/0.585 = **1.71** (median), 1/0.665 = **1.50** is the *lo50*,
1/0.500 = **2.00** the *hi50*, 1/0.780 = **1.28** the *lo90*, 1/0.368 = **2.72** the *hi90*; and for deaths
1/0.715 = 1.40, 1/0.774 = 1.29, 1/0.648 = 1.54, 1/0.858 = 1.17, 1/0.522 = 1.92.

**Arithmetic closure.** Implied true CFR = (5 103/0.715)/(10 467/0.585) = 7 137.06/17 892.31 =
**39.889%** against the reported 48.753%; and 0.398890 × (0.715/0.585) = 0.398890 × 1.222222 =
**0.487532** = the observed 0.48753 exactly — the reported CFR is the true CFR times the death:case
ascertainment ratio. Last round the pair was 0.725/0.600 = 1.208333 with an implied true CFR of 40.208%;
this round the ascertainment ratio **widens to 1.222222** (case detection fell faster than death detection)
while the reported CFR rose only 0.168 points, so the implied true CFR **falls 40.21% → 39.89%**. That is a
substantive statement: it says the mortality burden is not worsening further and the recent CFR drift is
an ascertainment effect.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast). Had it applied, the "Uganda ≤ DRC"
constraint would have been **violated**: 3 525 persons tested for 20 confirmed cases (0.57% positivity)
with 831/831 contacts completed implies a reporting rate near 0.90. Emitting no Uganda row is the coherent
choice, not an omission. **Kenya and Nigeria likewise emit no row** — neither is a land-border neighbour
and neither is the forecast country.

## 7. Late reporting for the 2026-11-01 cohort (`forecasts/all/future_underreporting/2026-11-03.csv`)

**Definition used.** The cohort is cases **by symptom onset** and deaths **by date of death** occurring in
the seven days **26 October – 1 November 2026**, restricted to those that will *eventually* be reported as
confirmed. All three quantities are fractions **of that eventually-reported cohort** — which is what makes
the specification's coherence identity `reporting_rate × (1 − still_unreported_+k)` arithmetically valid.
This basis is retained unchanged from previous rounds.

**Right-truncation as seen on 2026-11-03.** INSP dailies cover data dates through **31 October** (screened
3 November) and Africa CDC through **30 October**, so **six of the cohort's seven days are bulletin-covered**
and the seventh (Sunday 1 November) is not — the same position as last round. The binding truncation for an
onset-dated cohort remains the **onset-to-confirmation delay**; the missing Sunday bulletin is carried as
extra band width rather than as a shift in the central estimate.

**Delay evidence actually available in the repo (and what is missing).**
* *The slow step worsened:* transfers of investigated suspects to transit or treatment centres ran
  **50.4 / 50.6 / 46.6 / 64.4 / 45.6 / 43.5%** over 26–31 October, mean **49.8%** against ≈55%.
* *The sampling drag has returned:* samples analysed are **0.821×** validated suspected cases (2 635 against
  3 208), against **0.980×** in week 43. Suspects validated but not sampled within the day are by
  construction confirmed later; that right-hand lengthening of the delay curve is back.
* *But the front of the cascade has cleared:* **98.9–100% of alerts verified on five of six days**, against
  North Kivu's 972 carried-over alerts on 23 October. The curve is therefore *steeper at the start and
  flatter in the middle* than last round's.
* *Laboratory capacity is being used less, not exhausted:* 383–488 samples/day against the 450–580 of week
  43, with a **pre-stockout of laboratory buffer reagent reported in Tshopo on 29 October**.
* *A dragged, batchy backfill channel is documented on the death side:* the **29 October Ituri
  harmonisation added 314 deaths, was printed on 30 October and withdrawn on 31 October**.
* *Reporting coverage is strike-affected:* the **Kasenyi treatment centre did not report on 30 October**,
  **six Haut-Uélé points of control** stopped reporting, and **Tshopo's follow-up fell to 44.5–73.2%**.
* *About a third of confirmations are made at death:* **135 of 404 (33.4%)**; for that share the
  onset-to-confirmation delay is essentially the onset-to-death interval.
* **I could not assess directly:** there is no explicit onset-to-confirmation or onset-to-isolation delay
  distribution anywhere in the repository. The delay curves below are structural constructions anchored on
  the bullets above and on general epidemiology of Ebola surveillance, and are flagged as the largest single
  judgement in this deliverable.

**Case delay curve adopted** (cumulative share of an onset cohort confirmed within *d* days of onset),
**decelerated from last round** on the transfer-rate and sampling-ratio reversal, net of the verification
recovery: F(0)=0.026, F(1)=0.082, F(2)=0.170, F(3)=0.286, F(4)=0.406, F(5)=0.524, F(6)=0.621, F(13)=0.942,
F(20)=0.982, F(27)=0.992, F(34)=0.997 (median ≈ **4.8 days**, against 4.5 last round).
Averaging over the seven onset days of the cohort (onset on day *j* has 7 − *j* days available at the
week's end):
share confirmed by **2026-11-01** = (0.621+0.524+0.406+0.286+0.170+0.082+0.026)/7 = 2.115/7 = **0.302**
⇒ `unreported_this_week` = **0.698**.
By the end of `+1` the available delay is 7–13 days; interpolating F linearly between F(6) and F(13)
(step 0.0458571/day) gives 0.666857, 0.712714, 0.758571, 0.804429, 0.850286, 0.896143, 0.950… (0.942),
mean 5.631/7 = **0.804**. By `+2` (14–20 days, step 0.0057143) the mean is F(17) = **0.965**; by `+3`
(21–27, step 0.0014286) it is F(24) = **0.988**; by `+4` (28–34, step 0.00071429) it is F(31) = **0.995**.
⇒ `still_unreported_fraction` **0.196 / 0.035 / 0.012 / 0.005** and `late_report_fraction`
**0.502 / 0.161 / 0.023 / 0.007**.
Identity on the median scenario: 0.502 + 0.161 + 0.023 + 0.007 + 0.005 = **0.698** ✓

**Death delay curve adopted.** Deaths are dated by date of death and split **37.5% facility / 62.5%
community** (week 44 Monday–Saturday: 81 treatment-centre deaths and 135 community deaths of 216). A
facility death is a death in an already-confirmed patient and enters the same day's bulletin (F(0) ≈ 0.86);
a community death requires a post-mortem swab and a result (F(0) ≈ 0.25, F(1) ≈ 0.58, F(2) ≈ 0.80).
Blending at 0.375/0.625: F(0)=0.4788, F(1)=0.7113, F(2)=0.8600, F(3)=0.9094, F(4)=0.9381, F(5)=0.9556,
F(6)=0.9661 ⇒ same-week share = 5.81925/7 = **0.831**, trimmed to **0.805** for **Tshopo's 1 of 10, 1 of 10
and 0 of 11 burial alerts**, Ituri's 54.8–72.5% burial coverage, the **Kasenyi treatment centre not
reporting on 30 October**, and above all the **withheld +314 harmonisation**, which demonstrates a batchy
backfill channel of material size ⇒ `unreported_this_week` = **0.195**.
The cohort's cumulative reported shares are then **0.805 (week end), 0.938 (+1), 0.970 (+2), 0.984 (+3),
0.991 (+4)** — a **longer tail than last round** for the same reason ⇒ `still_unreported_fraction`
**0.062 / 0.030 / 0.016 / 0.009** and `late_report_fraction` **0.133 / 0.032 / 0.014 / 0.007**.
Identity: 0.133 + 0.032 + 0.014 + 0.007 + 0.009 = **0.195** ✓

**Why deaths are much less truncated than cases, and why both worsened:** the death cohort is indexed by an
event that is itself the detection trigger for five-eighths of it and that occurs inside a treatment centre
for the other three-eighths, whereas the case cohort is indexed by an event (onset) that precedes every
step of the detection cascade. Both worsened this round — cases **0.681 → 0.698**, deaths **0.182 → 0.195**
— because the case-side pipeline (sampling ratio, transfers) reversed and the death-side reconciliation
channel is demonstrably batchy.

**Intervals.** Quantiles are built from 19 scenarios indexed by the delay-curve speed (median 3.4 days at
the fast end, 7.6 days at the slow end) with a second, orthogonal driver for tail shape — fast laboratory
catch-up (evidenced by alert verification at 98.9–100% and spare analytical capacity) against a dragged
backlog (evidenced by the **0.821 samples-to-suspects ratio**, transfers at **49.8%**, the **Tshopo reagent
pre-stockout**, the **health-personnel strike** and the **314-death harmonisation printed and withdrawn
within 24 hours**). Because the map from scenario to *incremental* `late_report_fraction` is non-monotone
(a slower curve both delays and flattens the arrivals), the identities hold exactly on each scenario but
only approximately at the quantile level, as the specification allows. Note in particular that
`late_report_+1` is **narrowly banded** (cases 0.406–0.624) because it is hump-shaped in the scenario
driver: a fast curve leaves less to arrive in `+1` because more already arrived in week 0, and a slow curve
leaves less because it has not yet arrived.
`still_unreported_fraction` is non-increasing in *k* **at every quantile level** (cases hi90
0.446 ≥ 0.135 ≥ 0.057 ≥ 0.027; cases median 0.196 ≥ 0.035 ≥ 0.012 ≥ 0.005; cases lo90
0.088 ≥ 0.009 ≥ 0.003 ≥ 0.001; deaths hi90 0.169 ≥ 0.103 ≥ 0.063 ≥ 0.039; deaths median
0.062 ≥ 0.030 ≥ 0.016 ≥ 0.009; deaths lo90 0.023 ≥ 0.010 ≥ 0.005 ≥ 0.002) and never exceeds
`unreported_this_week` at the same level. All fractions lie in [0, 1].

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The regime probabilities are read off **the same predictive distribution**
   as the Numbers file: each of the 19 leg quantiles is converted to a weekly rate — at `+1` by the
   proportional bridge factor 0.854133 (cases) / 0.858934 (deaths), at `+2..+4` directly — and the mass in
   each level band is summed, so every path is classified, not the median (§4 shows the full `+1…+4`
   arithmetic for both metrics). The median path's weekly ratios (1.0604, 1.0114, 1.0019, 1.0169;
   Rt ≈ 1.05) sit **inside the `continued_trend` band [1.00, 1.05) at `+2`–`+4` but above its ceiling at
   `+1`**, which is exactly why `reacceleration` carries the most mass for cases at every horizon
   (0.32–0.42) while `continued_trend` sits at 0.15–0.26. **Changed from last round:** W(0) moves 484 →
   **497**; the Sunday nowcast ratio moves 1.05 → **1.33**; and the death-side spike-reversion transfer is
   cut from 0.200 to **0.090** with the separate `+2/+3/+4` moves dropped, after §3.4 showed that a spike
   reversion of −8.4% is by the specification a **net decline**, not a plateau.
2. **Numbers ↔ underreporting.** The Numbers file forecasts **reported** counts, so ascertainment enters
   only through *changes* in reporting over the window. **I assume ascertainment is stable over
   1–29 November**, at the §6 pair (cases 0.585, deaths 0.715). The assumption is weaker than last round's
   in one respect — the case-side pipeline indicators demonstrably oscillate on a weekly cycle (0.82 → 0.98
   → 0.82 on the samples-to-suspects ratio) — and that instability is carried as *width*, not as a drift in
   the median: mechanism (i) of §3.7 (the 88-case sampling shortfall printing) is the upper tail,
   mechanisms (iv) and (v) (strike-driven reporting failure, laboratory supply) the lower. The reported
   death-to-case relationship is kept consistent with the *different* ascertainment of the two metrics: the
   implied true CFR is **39.889%** and the reported CFR is exactly 0.398890 × (0.715/0.585) = **48.753%**;
   the forecast cumulative CFR at `+4` is **49.212%**, which would require the ascertainment ratio to drift
   from 1.222222 to 0.49212/0.39889 = **1.233729**, i.e. **+0.94%** — and I explicitly do **not** attribute
   that to an ascertainment change. It is the arithmetic of a forward weekly death:case ratio of 0.510–0.520
   sitting above the cumulative stock ratio of 0.48753. The death bands are held wider than the case bands
   at every horizon and **skewed upward**, but — differently from last round — the skew is now justified by
   a single dated quantity, the withheld **+314** harmonisation, rather than by a scoring record.
3. **Late reporting ↔ underreporting.** The two partition the missing reports: §6 covers reports that never
   arrive (case `underreporting_rate` 0.415, deaths 0.285), §7 the delay among reports that do (case
   `unreported_this_week` 0.698 of the eventually-reported cohort, deaths 0.195). The implied share of the
   **cohort's true** cases reported by `+k` is `reporting_rate × (1 − still_unreported_+k)`:
   cases **0.177 (week end) → 0.470 (+1) → 0.565 (+2) → 0.578 (+3) → 0.582 (+4)**, converging on the
   permanent 0.585; deaths **0.576 → 0.671 → 0.694 → 0.704 → 0.709**, converging on 0.715. Both are
   plausible: a little under one in five of the week's true infections is laboratory-confirmed inside the
   week itself, rising to about 47% within a further week and 58% within a month, while **58% of the week's
   true deaths are confirmed within the week** because five-eighths of confirmed deaths are detected *at*
   death and the facility three-eighths are same-day. `still_unreported_+4` is a small residual (0.005
   cases, 0.009 deaths) and the permanent loss lives entirely in §6 — the two files do not overlap. The one
   item that straddles them, the **+314 harmonisation**, is explicitly split in §6 signal 11: its *arrival*
   is §7 and §3.7, its *implication for channel quality* is §6.
4. **Late reporting ↔ numbers.** The DRC series is indexed by **confirmation date** — §2.1 check 2 shows
   six of seven daily increments equal that day's laboratory positives exactly — so the onset-to-confirmation
   delay of §7 is already embedded in the observed weekly confirmations; §7's backfill adds **nothing** to
   §3.1's counts beyond the explicit backlog allowance of **+15 cases at `+1` and +10 at `+2`**, which is
   derived from the same measured 0.821 samples-to-suspects ratio that drives §7's deceleration. Two
   concrete consistency points. First, **the one day of overlap is handled explicitly**: the §7 cohort
   (26 October – 1 November) and the §3.1 `+1` leg (1–8 November) share the single day **1 November**, which
   is the nowcast Sunday; it is counted once, in the `+1` leg, and the §7 cohort is indexed by *onset/death
   date* not confirmation date, so there is no double count of reports. Second, **the recent dip is read
   through §7's lag**: with a median onset-to-confirmation delay of about 4.8 days, week 44's confirmations
   reflect onsets centred around **21–27 October**, so the 2% fall in reported cases is evidence about
   late-October transmission *filtered through a 14% fall in testing* — which is precisely why the median
   case path rises rather than extrapolating the dip, and why the `+1` leg carries a backlog allowance.
5. **Spillover ↔ the rest.** Same anchor (2026-10-31), same horizons, same hotspot reads. The five
   deliverables agree on *where* the epidemic is: **Ituri flat in level but reversing per test**
   (≈245/week, positivity 14.69% → 15.54% on a 13.3% smaller base, 28 of 36 zones, 359–422 patients at
   34–40% occupancy, a blood stock-out with 39–40 critical patients, burials on 54.8–72.5% of alerts, a
   harmonisation touching 97% of its zones, **Aru silent six days**, **Tchomia active to 29 October**),
   **North Kivu accelerating and saturated** (≈208/week, positivity 12.90% → 14.72%, **145–154 of 506–546
   patients outside centres with CTE occupancy at 88%**, contact follow-up 79.3–82.6% with Beni at 66.2%,
   2 187–2 820 screening refusals, **Mutwanga active to 29 October**, Goma `ended`), **Haut-Uélé rebounding
   but obstructed** (29/week, six points of control off-line for the strike, Bolebole refusing and
   threatening, **Dungu silent 43 days**), **Tshopo low but barely observed** (11/week under a strike and
   assaults, 44.5–73.2% follow-up, 2 of 20 bodies swabbed over two days, a reagent pre-stockout), and
   **the Ubangis rising** (**Yakoma 3 cases on 28 October**, **Nord-Ubangi 3 → 6**, a patient escaping
   isolation at Wapinda, Bas-Uélé's suspects 38 → 50, Sud-Ubangi screening at 85%). Those reads map
   one-to-one onto the spillover moves: **Uganda 0.345 → 0.390** (the two documented Uganda transits by
   confirmed exported cases, plus Mutwanga and Tchomia and Beni, against 132 case-free days and Aru's new
   silence), **CAR 0.175 → 0.205** (Yakoma, Nord-Ubangi doubling, untrained CAR-facing point-of-entry staff,
   Sud-Ubangi's 85% screening), **South Sudan 0.215 → 0.200** (Aru's stall and Dungu's 43-day silence
   outweighing Haut-Uélé's rebound — the only reduction), **RoC 0.100 → 0.105** and **Rwanda 0.090 → 0.092**
   (marginal), **Burundi 0.050 → 0.048**, Tanzania/Zambia/Angola unchanged. The net effect is a transfer of
   spillover weight **from the Ituri–Uganda border zones to the Uganda transit corridor itself and to the
   Ubangi frontier** — which is exactly what §3.5's component model does inside DRC, where the Ubangis
   carry the fastest-rising multiplier and Ituri's own border zones have gone quiet.
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a neighbour, so
   its re-introduction hazard is counted exactly once and the "Uganda ≤ DRC" reporting-rate constraint
   cannot be violated (§6). **Kenya and Nigeria, though both `active`, emit no row in any file** because
   neither has a land border with DRC; they enter only as evidence about the Kisangani–Beni–Kampala export
   corridor.
7. **Shared frame propagated everywhere.** `forecast_date` **2026-11-03**, `anchor_date` **2026-10-31**,
   `days_from_anchor` **8 / 15 / 22 / 29** and `horizon_date` **2026-11-08 / 2026-11-15 / 2026-11-22 /
   2026-11-29** are byte-identical in `numbers`, `turning_points` and `spread`; `underreporting` carries the
   same `anchor_date` with no horizon; `future_underreporting` carries the same `anchor_date` plus
   `current_week_ending` **2026-11-01** and `horizon_week_ending` equal to the same four Sundays. The
   nowcast W(0) = **497 / 261** of §3.1 is used identically in §3.5 (path construction), §4 (regime
   thresholds 472.15/497.0/521.85 and 247.95/261.0/276.66 etc.), §6 (post-mortem and community-death shares)
   and §7 (cohort arithmetic), and the Sunday component (90/45) is used identically in the `+1` leg and in
   the `+1` bridge factors.
8. **Interventions assessed, not assumed — and no pharmaceutical effect is credited.** There is **no
   licensed BDBV vaccine**; licensed ERVEBO is licensed only for Zaire ebolavirus and is being used
   compassionately for front-line providers. Coverage expanded sharply this round — **Ituri cumulative
   2 448 by 31 October** (from 1 613 at 23 October), **North Kivu/Beni 1 000 of a 7 105 provincial
   sub-target (14.1%)** with the ultra-cold chain installed — but the targets are occupational cohorts of a
   few thousand against provincial populations in the millions, so within a four-week window no
   population-level transmission or mortality effect is attributable, and none is credited in the median
   path, the regime probabilities, the spillover dampening or the underreporting nowcast. On therapeutics,
   **PARTNERS, EBO-PEP and Oracle continued through 29 October with no result reported** and **TUMAINI
   remained at the sensitisation stage**, so no mortality effect is credited; the death:case path
   (0.520 → 0.510) is set entirely from the observed weekly series and the provincial incremental ratios.
   **The interventions the evidence does support within the window are non-pharmaceutical, and they are
   credited in both directions**: the measured recovery of **alert verification to 98.9–100%** is why §7's
   delay curve is steepened at the front and why §6 does not cut the case rate further; **North Kivu's
   complete post-mortem swabbing and Ituri's firmer burial coverage** are why the death rate falls only one
   notch; and conversely the **collapse of the samples-to-validated-suspects ratio to 0.821**, **transfers
   at 49.8%**, **contact follow-up at 85.7% with Beni at 66.2%**, the **health-personnel strike and assaults
   on response teams**, the **Tshopo reagent pre-stockout**, the **Ituri blood stock-out with 39–40 critical
   patients**, **Sud-Ubangi's 85% screening coverage** and the **withheld +314 death harmonisation** are why
   the case reporting rate falls to 0.585, why the backfill curves are decelerated, why the median case
   path rises against a flat headline, and why they populate the tails of §3.7 and the `reacceleration`
   mass of §4.

## 9. Self-check

* **Row counts:** numbers **16** (2 metrics × 2 types × 4 horizons); turning_points **40** (2 × 5 × 4);
  spread **80** (10 entities × 2 events × 4 horizons); underreporting **6** (3 quantities × 2 metrics);
  future_underreporting **18** (9 per metric).
* **Headers** match the specification exactly in all five files, including the full 19-quantile ladder
  `lo90…hi90` in `numbers`, `underreporting` and `future_underreporting`.
* **Interval ordering** `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` verified row by row in all
  three interval-bearing files.
* **Numbers:** cumulative = anchor + running Σ new (10 467 + 617 + 533 + 534 + 543 = **12 694** ✓;
  5 103 + 319 + 275 + 273 + 277 = **6 247** ✓); **`+1` cumulative = anchor + `+1` new at every quantile**
  (cases lo90 10 467 + 455 = 10 922 ✓, hi90 10 467 + 876 = 11 343 ✓; deaths lo90 5 103 + 228 = 5 331 ✓,
  hi90 5 103 + 532 = 5 635 ✓); every cumulative quantile ≥ the anchor and non-decreasing across horizons at
  all 19 levels (cases lo90 10 922 < 11 266 < 11 578 < 11 869; hi90 11 343 < 12 222 < 13 203 < 14 296;
  deaths lo90 5 331 < 5 501 < 5 654 < 5 798; hi90 5 635 < 6 154 < 6 713 < 7 319); all values non-negative
  integers; implied cumulative CFR 48.85–51.20% at matching quantile pairs at `+4`, all above the observed
  48.753% as the median path requires and all far below the known-outcome CFR of 64.38%.
* **Turning points:** {continued_trend, plateau, peak_decline, reacceleration} sums to **1.00** at all eight
  metric-horizon cells (cases 0.26+0.21+0.15+0.38; 0.15+0.21+0.22+0.42; 0.17+0.28+0.20+0.35;
  0.18+0.33+0.17+0.32; deaths 0.27+0.19+0.21+0.33; 0.15+0.21+0.26+0.38; 0.18+0.27+0.24+0.31;
  0.19+0.33+0.21+0.27); `continued_trend + any_substantial_change = 1` and `any_substantial_change =
  plateau + peak_decline + reacceleration` exactly at all eight cells; each metric's regimes are read from
  its own series and its own leg ladder; no 0.00 or 1.00; the series are point-in-time and non-monotone.
* **Spillover:** all 20 series non-decreasing across `+1..+4`; `local ≤ imported` for every neighbour and
  for `ANY_NEIGHBOUR` at every horizon; `max p_i ≤ ANY ≤ min(1, Σ p_i)` at all four horizons for both
  events (+4 imported 0.390 ≤ 0.713 ≤ 1.000; +4 local 0.156 ≤ 0.342 ≤ 0.398; +1 imported
  0.078 ≤ 0.199 ≤ 0.217; +1 local 0.025 ≤ 0.063 ≤ 0.065); all probabilities interior (0.001–0.713); the
  neighbour set is exactly the nine mandated land-border countries plus `ANY_NEIGHBOUR`, with Kenya and
  Nigeria explicitly excluded and the reason documented.
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` at every quantile with the legs correctly **mirrored** (1/0.780 = 1.28 is the *lo90* of
  the case factor, 1/0.368 = 2.72 the *hi90*; 1/0.858 = 1.17 and 1/0.522 = 1.92 for deaths); rates to 3 dp,
  factors to 2 dp; deaths ≥ cases on `reporting_rate` at every quantile, as the detection-at-death logic
  requires; Uganda, Kenya and Nigeria emit no rows and the reasons are documented.
* **Late reporting:** `unreported_this_week` = Σ `late_report_+k` + `still_unreported_+4` exactly on the
  median scenario for both metrics (0.502+0.161+0.023+0.007+0.005 = 0.698;
  0.133+0.032+0.014+0.007+0.009 = 0.195); `still_unreported` non-increasing in *k* at every quantile level
  and ≤ `unreported_this_week` at the same level; all fractions in [0, 1] to 3 dp; the identities are exact
  on every scenario and approximate at the quantile level, as specified.
* **Every current-outbreak figure above traces to one of the files listed in §1**; the reconciliation checks
  of §2.1 close to the unit on six of seven days and the seventh is identified, quantified (+3 cases on
  28 October from Yakoma's first appearance in the cumulative table) and used to change a model parameter
  (the backfill allowance moves from zero to +15/+10); the blank death cell of 30 October is explained
  exactly (5 058 + 314 = 5 372) and used to change three parameters (the death upper tail, the death
  reporting rate and the death backfill tail); external validation is **weaker** than last round, with no
  WHO consolidation later than 19 October, which is carried as extra band width; no external or remembered
  outbreak numbers are used anywhere; and the safety boundary of §1 is observed throughout — only
  population-level surveillance quantities and published high-level epidemiological findings appear, with no
  operational biological, laboratory, diagnostic, sequencing, clinical or protocol detail retrieved,
  restated or reconstructed.
