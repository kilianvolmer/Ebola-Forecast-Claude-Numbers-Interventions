# Turning-point / regime-change forecast — 2026 Bundibugyo outbreak (DRC + Uganda)

**forecast_date:** 2026-07-28 (from run context; no clock available)
**Output CSV:** `forecasts/turning_points/2026-07-28.csv` (80 rows = 2 countries x 2 metrics x 5 events x 4 horizons)
**Prior companion:** none — `reasoning/*turning-point-forecast.md` does not exist in this repo, so this is a cold start with no prior to update.

This forecast estimates the **probability that the shape of the reported curve changes** at four
point-in-time weekly snapshots. It is a regime classification, not a count forecast, and says nothing
about the level of cases/deaths, spillover risk, or under-ascertainment.

---

## 1. Sources actually read

| File | Use |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC cumulative confirmed cases/deaths, daily, 2026-05-14 → **2026-07-25**; suspected-case and isolation columns |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases, 2026-05-15 → **2026-07-21** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda cross-section at **2026-07-21** (contacts, deaths, recoveries, testing, screening) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 500), Ituri (1008), Mongbwalu (1396), Rwampara (1784), Bunia (2192), Nia-Nia (7854), North Kivu (3302), Haut-Uele (8612), Tshopo (8767), Uganda (2374), Kampala (2531), France (8284), Germany (9484) |
| `data/context-summaries/context_summary.json` | Laboratory/positivity record (line 5378), community-death record (15562), contact-tracing gap (15591), Haut-Uele data quality (15880), Tshopo data quality (16221), security/access records (15297, 15345, 16104), report-history dates used to fix the reporting calendar |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS therapeutics trial (line 3060), free-of-charge care (215); confirms **no vaccination programme** |
| `data/npi-summaries/npi_summary.json` | Latest NPI entries (lines 10298–10506): community-leader engagement, motorcycle-taxi engagement, IPC start in Haut-Uele (24 July), RCCE scale-up |

Authority rule applied: INSP (national MoH institute) daily situation reports and WHO AFRO weekly
reports are treated as authoritative; Africa CDC daily briefs are used as corroboration only. Where a
date is present in both, the WHO/INSP figure is used and no WHO-weekly value is mixed with a daily
value in the same ratio.

**Reporting calendar.** WHO AFRO weekly external situation reports in this outbreak are dated
2026-07-05, 2026-07-12 and 2026-07-19 (`context_summary.json` report histories) — all Sundays.
Week-endings are therefore Sundays, confirming the instruction. The four weekly week-endings on/after
2026-07-28 are **2026-08-02, 2026-08-09, 2026-08-16, 2026-08-23**.

---

## 2. Countries included / excluded

**Included (active or contained-but-not-closed transmission):**

* **DRC** — `status: active`, last confirmed case 2026-07-25, 48 of 140 health zones affected in five
  provinces (Ituri, North Kivu, South Kivu, Haut-Uele, Tshopo), **47 of 48 still in active
  transmission** as of 2026-07-25 (only Miti-Murhesa/South Kivu past 42 days).
* **Uganda** — `status: silent` but **not closed**: last confirmed case 2026-06-21; the 42-day
  countdown only started **2026-07-16** (after the last case's second negative test and discharge),
  so the countdown cannot complete before ~27 August 2026 and all four horizons fall inside it. A
  contained-but-not-closed chain counts, so Uganda is assessed.

**Excluded:**

* **France** — single imported case (physician, confirmed 2026-06-24), `status: silent`, no secondary
  transmission; excluded as a single imported/recovered case.
* **Germany** — single imported case (US humanitarian worker medevaced to Frankfurt, WHO 2026-07-12),
  no local transmission and not listed in WHO's country summary table; excluded as a single imported
  case.

---

## 3. DRC — anchor and growth arithmetic

**Anchor:** 2026-07-25 — **3,200 cumulative confirmed cases, 1,405 cumulative confirmed deaths**
(`DRC_numerical_data_daily.csv`, last row; identical to the INSP figures quoted in
`spread_summary.json` line 508, case fatality 43.9%).

### 3.1 The 22 July artifact must be removed first

Cumulative confirmed cases jump 2,536 (21 Jul) → 2,905 (22 Jul) = **+369**, and deaths 1,033 → 1,269
= **+236**. INSP states (via `spread_summary.json` line 508) that on 22 July it notified **97 new
cases and 62 deaths** and that "the large increases in the cumulative figures resulted mainly from
the integration of the harmonised Ituri and North Kivu provincial databases and did not reflect the
notifications of the previous 24 hours alone".

Backfill implied: cases 369 − 97 = **272**; deaths 236 − 62 = **174**.

I therefore build weekly incidence from **INSP notified daily counts**, not from raw cumulative
differences.

### 3.2 Notified daily new confirmed cases (INSP, from `spread_summary.json` line 508)

22 Jun 46 · 23 Jun 24 · 24 Jun 37 · 25 Jun 48 · 26 Jun 24* · 27 Jun 47 · 28 Jun 33* ·
29 Jun 26 · 30 Jun 73 · 1 Jul 54 · 2 Jul 42* · 3 Jul 26 · 4 Jul 33 · 5 Jul 63 ·
6 Jul 84 · 7 Jul 51 · 8 Jul 33 · 9 Jul 38 · 10 Jul 43 · 11 Jul 53 · 12 Jul 31 ·
13 Jul 54 · 14 Jul 62 · 15 Jul 51 · 16 Jul 56 · 17 Jul 86 · 18 Jul 83 · 19 Jul 79 ·
20 Jul 50 · 21 Jul 63 · 22 Jul 97 · 23 Jul 68 · 24 Jul 102 · 25 Jul 125

(*) days with no INSP report, filled from the cumulative series:
26 Jun = (1,274 − 1,203) − 47 = 24; 28 Jun = (1,333 − 1,274) − 26 = 33; 2 Jul = 1,502 − 1,460 = 42.

### 3.3 Weekly (Mon–Sun) notified incidence, cases

| Week | Sum | WoW ratio |
|---|---|---|
| 22–28 Jun | 46+24+37+48+24+47+33 = **259** | — |
| 29 Jun–5 Jul | 26+73+54+42+26+33+63 = **317** | 317/259 = **1.224** |
| 6–12 Jul | 84+51+33+38+43+53+31 = **333** | 333/317 = **1.050** |
| 13–19 Jul | 54+62+51+56+86+83+79 = **471** | 471/333 = **1.414** |
| 20–26 Jul (6 of 7 days) | 50+63+97+68+102+125 = **505** → 7-day rate 505×7/6 = **589** | 589/471 = **1.251** |

Cross-check on the 505: cumulative 3,200 − 2,423 = 777 over 20–25 Jul, minus the 272 harmonisation
backfill = 505. Exact agreement, so the notified series and the cumulative series are reconciled.
Like-for-like 6-day comparison: 505 vs 13–18 Jul (471 − 79 = 392) → **1.288**.

**Growth rate, cases.** 4-week span 259 → 589: ln(589/259)/28 = ln(2.274)/28 = 0.8216/28 =
**r = 0.0293/day**; doubling time ln2/0.0293 = **23.6 days**; Rt proxy with Tg = 14 d =
exp(0.0293×14) = exp(0.410) = **1.51**.
Last-week only: r = ln(1.251)/7 = **0.0319/day**, doubling **21.7 days**, Rt proxy = exp(0.447) =
**1.56**.

**Read: still growing, steadily, no deceleration — mildly accelerating in the last two weeks.**

### 3.4 Weekly notified deaths

Cumulative confirmed deaths at week-ends: 21 Jun 267 · 28 Jun 391 (360 on 27 Jun + 31 notified on
28 Jun, derived as (399 − 360) − 8) · 5 Jul 521 · 12 Jul 719 · 19 Jul 967. Notified deaths 20–25 Jul
= 32+34+62+40+45+51 = **264** (cumulative rise 1,405 − 967 = 438, minus 174 backfill = 264 — exact
agreement), 7-day rate **308**.

| Week | Deaths | WoW ratio |
|---|---|---|
| 22–28 Jun | 391 − 267 = **124** | — |
| 29 Jun–5 Jul | 521 − 391 = **130** | 1.048 |
| 6–12 Jul | 719 − 521 = **198** | 1.523 |
| 13–19 Jul | 967 − 719 = **248** | 1.253 |
| 20–26 Jul | 264 (6 d) → **308** | 1.242 |

r over 4 weeks = ln(308/124)/28 = ln(2.484)/28 = 0.9101/28 = **0.0325/day**; doubling **21.3 days**;
Rt proxy = exp(0.455) = **1.58**. Like-for-like 6-day: 264 vs (248 − 37) = 211 → **1.251**.

Crude CFR among confirmed cases (WHO weeklies, `context_summary.json` line 15562, plus INSP
2026-07-25): 32.1% (5 Jul) → 36.6% (12 Jul) → 39.9% (19 Jul) → 43.9% (25 Jul). **Deaths are growing
slightly faster than cases**, so the death curve is not merely a lagged copy — rising ascertainment
of fatal community cases via post-mortem swabs is inflating it.

**Read: deaths growing at essentially the same ~+25%/week as cases, with a rising CFR.**

### 3.5 Corroborating indicators (same direction)

* **Ituri test positivity, roughly constant sample volume** (`context_summary.json` line 5380):
  12 Jul 13.3% (27/203) · 13 Jul 18.3% (42/229) · 14 Jul 36.2% (55/152) · 15 Jul 22.0% (41/186) ·
  17 Jul 35.5% (75/211) · 18 Jul 38.1% (67/167) · 19 Jul 41.9% (70/167) · 20 Jul 37.2% · 21 Jul 34.8%
  · 22 Jul 33.0% · 23 Jul 32.9% · 24 Jul 36.3% · **25 Jul 51.3% (115/224 — highest of the outbreak)**.
  Weekly means: 12–19 Jul 29.3%, 20–25 Jul 37.6% (**+28%**). Positivity rising on flat denominators
  means the case rise is **not** a testing-scale-up artifact.
* **Contacts/alerts under investigation** (`DRC_numerical_data_daily.csv`, column labelled
  `national_suspected_cases_under_investigation`; magnitude ~10⁴ implies contacts under follow-up
  rather than suspected cases, so the label is treated as uncertain): 8,382 (13 Jul) → 12,010
  (25 Jul), r = ln(12,010/8,382)/12 = 0.3597/12 = **0.0300/day** — the same growth rate as confirmed
  cases, i.e. the contact base is expanding, not shrinking.
* **Geographic composition is still expanding**: 47 → 48 affected health zones (Rungu, Haut-Uele,
  23 Jul); Mahagi (Ugandan border) first case 15 Jul; Adja 19 Jul; Isiro flare with 5 new cases and
  2 community deaths in 24 h on 21 Jul.
* **Sub-epidemic composition** (zone-level notified cases 20–25 Jul): Bunia 18, 24, 10, 17, 26, 23
  (118 total; flat-high); **Rwampara 7, 9, 14, 9, 25, 35 (99; sharply accelerating)**; Mongbwalu — the
  original epicentre — 1, 0, 2, 2, 6, 8 (19; collapsed from ~10/day in June, now creeping up);
  Nia-Nia 3, 2, 8, … The national curve is the sum of one burnt-out focus, one saturating focus and
  one exploding focus plus new provincial foci. That composition is what produces steady ~1.25 weekly
  growth rather than either a plateau or an explosion.

### 3.6 Forces that could bend the DRC curve down within 4 weeks

* Laboratory decentralisation to 16 sites plus INRB Kinshasa/Goma; the North Kivu backlog fully
  cleared (WHO 12 and 19 Jul); new labs at Logo (20–21 Jul), Haut-Uele (21 Jul) and Kasenyi
  (23–24 Jul).
* Free-of-charge care launched in the four priority Ituri health zones from 29 Jun; PARTNERS
  therapeutics trial (MBP134 + remdesivir) launched 2 Jul.
* Heavy community engagement in late July: 121 community leaders engaged, 48 traditional chiefs and
  4 territory administrators committed, 414 motorcycle-taxi drivers trained in Tshopo, IPC started in
  Haut-Uele 24 Jul, RCCE strategy for IDP camps.
* Mongbwalu proves per-zone control is achievable: ~196 cases/21 days in June → 19 cases/6 days now.

### 3.7 Forces that keep it growing

* **No vaccine.** `pharma_summary.json` contains no ring-vaccination programme; "vaccine strategies"
  were still at "preparatory works" on 25 Jul and the PARTNERS trial had enrolled single-digit
  patients. The single most powerful curve-bending tool used in Zaire-ebolavirus outbreaks is absent.
* Only **15–20%** of confirmed cases arise among registered contacts; **0%** of Ituri's 27 new cases
  on 12 Jul were listed contacts (WHO 5 Jul; INSP; Africa CDC 14 Jul) — most chains are invisible.
* **59–70% of deaths occur in the community** or before admission (WHO: 400/673 confirmed deaths
  24 Jun–19 Jul outside treatment centres; 65.4% in the week 13–19 Jul), with community deaths making
  up 26.7–36.2% of daily validated suspected cases in late July — late presentation keeps
  household/funeral transmission going.
* Insecurity is destroying response infrastructure: Nia-Nia treatment centre **burned down**; PK51
  health centre ransacked twice; Miala and Avakubi points of control burned/vandalised; burial teams
  attacked (Muchanga bridge, Nyankunde paralysed) — INSP's **first-ranked** challenge every day
  21–26 Jul, with the stated impact of "under-estimation of cases".
* Newly affected provinces have near-zero capacity: Haut-Uele 24-h alert-investigation rate collapsed
  to 8.9% (24 Jul) and 11.5% (25 Jul) with ~40 alerts carried over daily; contact follow-up 72.1% /
  64.8% versus the 95% threshold; Tshopo alert investigation 18.2% on 25 Jul, 4 of 20 points of entry
  activated, 5 functional triage units in 79 facilities.
* North Kivu treatment-centre occupancy 119.1–136.2% (129.1% on 21 Jul) — above capacity.

### 3.8 Confounders that could **mimic** a turn without a transmission change

1. **Backlog-dump echo (raises `plateau` at +1).** The 22 July harmonisation put 272 cases and 174
   deaths into the week ending 26 July. If no further harmonisation occurs, the *reported cumulative*
   series for the week ending 2 August can fall week-on-week (777 → ~600) purely arithmetically,
   producing an artifactual plateau/peak. Symmetrically, another provincial harmonisation (Haut-Uele's
   count has already been revised 7 → 14 → 22 → 16 → 38) would produce an artifactual
   re-acceleration.
2. **Detection saturation (raises `plateau` at +2..+4).** Daily validated suspected cases are flat:
   13–19 Jul mean 292.5 (268, 418, 389, —, 236, 192, 252), 20–25 Jul mean 312.5 (322, 306, 318, 315,
   274, 340) = **+7%**, while confirmed cases rose **+26%**. Isolation occupancy is pinned flat at
   722–773 for 12 straight days. A fixed alert/isolation throughput can cap *reported* confirmed cases
   even while transmission grows — a plateau in the data that is not a plateau in the epidemic.
3. **Right-truncation.** The last 1–2 reporting days are always incomplete; a naive read of the newest
   week understates it.
4. **Death backfill / post-mortem-swab ascertainment.** CFR rising 32.1% → 43.9% in three weeks is
   partly a detection effect; a change in swabbing policy or in burial-team access (currently under
   attack) would move reported deaths without any change in mortality.
5. **Insecurity-driven under-reporting.** INSP explicitly warns that attacks on burial teams cause
   "under-estimation of cases" — a security-driven fall in reported cases would look like a peak.

### 3.9 DRC probabilities and their justification

Baseline: continued ~+25%/week growth (Rt proxy ~1.5) is the modal outcome at every horizon, but the
probability of persistence decays with lead time, and the confounders above are largely
plateau-flavoured rather than decline-flavoured.

**Cases**

| Horizon | date | days | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-02 | 8 | 0.62 | 0.20 | 0.04 | 0.14 | 0.38 |
| +2 | 2026-08-09 | 15 | 0.55 | 0.24 | 0.06 | 0.15 | 0.45 |
| +3 | 2026-08-16 | 22 | 0.50 | 0.27 | 0.09 | 0.14 | 0.50 |
| +4 | 2026-08-23 | 29 | 0.46 | 0.28 | 0.12 | 0.14 | 0.54 |

* `plateau` climbs 0.20 → 0.28: the arithmetic backlog echo at +1, then detection saturation, then the
  genuine possibility that Rt falls from ~1.5 towards ~1.0 as Bunia saturates and Mongbwalu-style
  control is replicated. It is the leading alternative because it is the regime both a real
  transmission slowdown *and* the main reporting artifacts would produce.
* `peak_decline` stays low (0.04 → 0.12): with no vaccine, 15–20% contact-linked case detection,
  positivity at an outbreak high of 51.3% on the anchor day, an accelerating Rwampara focus and a new
  Haut-Uele focus, a *clear peak followed by sustained decline* within 29 days would require Rt well
  below 1 across five provinces. Non-trivial only at +4, and partly reflects the artifact channel
  (security-driven under-reporting).
* `reacceleration` is held near-flat at 0.14–0.15 rather than decaying: Rwampara went 7 → 35 cases/day
  in six days, Isiro ignited on 21 July, Kisangani (1.6 m people, river/air hub) is seeded, and
  further provincial database harmonisations are likely — each is a distinct route to a marked upward
  break. It does not rise with horizon because the longer the window, the more likely response
  scale-up offsets a single new focus.
* Non-monotonic structure is deliberate: `plateau` at +1 is driven by a transient reporting artifact
  that can revert by +2, so nothing is forced monotone.

**Deaths** — same direction, damped and lagged 1–3 weeks, so every death regime-change probability is
strictly below the case one at the same horizon:

| Horizon | date | days | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-02 | 8 | 0.70 | 0.15 | 0.03 | 0.12 | 0.30 |
| +2 | 2026-08-09 | 15 | 0.62 | 0.19 | 0.04 | 0.15 | 0.38 |
| +3 | 2026-08-16 | 22 | 0.56 | 0.24 | 0.06 | 0.14 | 0.44 |
| +4 | 2026-08-23 | 29 | 0.51 | 0.26 | 0.09 | 0.14 | 0.49 |

Additional reason for damping: CFR is still rising (32.1 → 43.9% in three weeks), so deaths can keep
climbing on momentum even if cases level off; and the 174-death backfill of 22 July plus the
volatile community-death share (38.5–82.9% of Ituri deaths within a single week) make the death
series noisier, which favours `continued_trend` at short lead and spreads probability at long lead.

---

## 4. Uganda — anchor and read

**Anchor:** 2026-07-21 — **20 cumulative confirmed cases, 2 confirmed deaths**
(`numerical_data_uganda_numerical_values.csv`; `numerical_data_uganda_cases.csv` last row = 20).

Arithmetic: last new confirmed case **2026-06-21** (1 case, cumulative 19 → 20). From 2026-06-22 to
the anchor there are **30 consecutive days of zero new confirmed cases**; to the forecast date,
**37 days**. Weekly incidence for five consecutive weeks = 0, so no ratio, no r, and Rt is
undefined/0 in the reported data.

Supporting cross-section at 2026-07-21: `active_contacts_under_follow_up` **0**;
`contacts_completed_21_day_follow_up` **821** of `contacts_listed_all_time` **831**;
`current_admissions` **0**; `recoveries` **18**; `cumulative_deaths` **2** (18 + 2 = 20, i.e. every
case resolved); `total_persons_tested` **2,482** for 20 confirmed = **0.81% positivity**;
`alerts_verified` 594 of `total_alerts` 604; `travellers_screened` **5,465** (2,105 inbound, 1,714
outbound); `imported_cases` 15, `local_cases` 5.

Status: `silent`, **not closed** — Africa CDC reports Uganda entered the **42-day countdown on
2026-07-16** after the last confirmed case tested negative a second time and was discharged, "no new
transmission signal" on 17 and 21 July. The countdown cannot complete before ~27 August 2026, so all
four horizons lie inside it.

**Read: a contained chain at zero incidence.** For Uganda the salient regime change is therefore
`reacceleration` (renewed sustained transmission), not plateau or peak.

### 4.1 Balance of forces

*Upward:*
* The DRC source epidemic is ~2.5x larger than when Uganda last imported: weekly DRC incidence 233
  (week ending 6 Jun) versus ~589 now; cumulative 1,048 (21 Jun, the date of Uganda's last case) →
  3,200 (25 Jul), i.e. **3.05x in 34 days**.
* DRC health zones **on the Ugandan border are now affected**: Mahagi (first case 15 Jul), Ariwara
  (11 Jul), Aru; Africa CDC states these "sustain the risk of cross-border spread" and Uganda has
  kept borders open with screening.
* Uganda's own history is of **repeated importation along trucking corridors**: the May index cluster
  via Hoima/Kampala, then the 19 June truck driver — 2 detected introduction events in the ~10 weeks
  from 15 May, i.e. ~0.2/week unconditionally.
* The May cluster shows importation can seed real local transmission (5 local cases, 4 health-worker
  cases) when a case reaches a private facility undetected.

*Downward:*
* **Five consecutive weeks with zero importations** despite a tripling DRC epidemic — evidence the
  current hazard is well below the early-outbreak 0.2/week.
* Zero contacts under follow-up, zero admissions, all 831 contacts completed 21 days with no linked
  case; 0.81% test positivity on 2,482 tests.
* Two mobile laboratories at Bwera and Arua keeping turnaround <24 h; a joint DRC-Uganda cross-border
  evaluation of the Kasenyi mobile laboratory (19 Jul); point-of-entry screening of 5,465 travellers;
  partial border closures.
* Very high national alertness after a 20-case outbreak with 4 health-worker infections — a new
  importation would very likely be caught within days.

Explicit hazard arithmetic used: detected-importation hazard **~0.08/week** (a downweighting of the
2/10-week historical rate to reflect the recent 5-week zero streak, partly offset by the 3x larger
source epidemic and newly affected border zones), giving cumulative importation probability
1 − exp(−0.08 × w) = 0.13 at w = 1.7 wk (+1), 0.20 at 2.7 wk (+2), 0.26 at 3.7 wk (+3), 0.31 at
4.7 wk (+4). Conditional probability that an importation becomes *sustained* transmission visible in
the reported series ≈ **0.35–0.40** (May precedent, discounted for current readiness), then further
discounted at short lead for the ~1 incubation-plus-confirmation delay before a secondary case is
confirmed.

### 4.2 Uganda probabilities

Definitions applied to a country at zero: `continued_trend` = quiescence persists;
`reacceleration` = renewed sustained transmission; `plateau` = isolated imported case(s) reported
without onward growth (a level shift off zero that nets to near-zero change); `peak_decline` = a small
flare that has already peaked and is receding by the horizon date. A formal end-of-outbreak
declaration is *not* a regime change in the incidence curve.

**Cases**

| Horizon | date | days | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-02 | 12 | 0.91 | 0.05 | 0.01 | 0.03 | 0.09 |
| +2 | 2026-08-09 | 19 | 0.88 | 0.06 | 0.01 | 0.05 | 0.12 |
| +3 | 2026-08-16 | 26 | 0.84 | 0.07 | 0.02 | 0.07 | 0.16 |
| +4 | 2026-08-23 | 33 | 0.83 | 0.07 | 0.02 | 0.08 | 0.17 |

**Deaths** (2 cumulative confirmed deaths, none since the second death reported 2026-05-28, ~8 weeks;
a change requires a *new* death, so it is strictly rarer and later than a case change):

| Horizon | date | days | continued | plateau | peak_decline | reaccel | any |
|---|---|---|---|---|---|---|---|
| +1 | 2026-08-02 | 12 | 0.96 | 0.02 | 0.01 | 0.01 | 0.04 |
| +2 | 2026-08-09 | 19 | 0.94 | 0.03 | 0.01 | 0.02 | 0.06 |
| +3 | 2026-08-16 | 26 | 0.92 | 0.04 | 0.01 | 0.03 | 0.08 |
| +4 | 2026-08-23 | 33 | 0.91 | 0.04 | 0.02 | 0.03 | 0.09 |

---

## 5. Leading indicators to watch (would revise these numbers fastest)

1. **Ituri test positivity at stable sample volume.** Two consecutive weeks below ~25% at ≥180
   samples/day would move DRC `plateau`/`peak_decline` up sharply; sustained >45% would move
   `reacceleration` up. Anchor value 51.3% (25 Jul) is the outbreak high.
2. **Rwampara's daily count.** 7 → 35 in six days is the single largest upward driver; a fall back
   below ~10/day would be the earliest credible plateau signal.
3. **Share of new cases arising among listed contacts.** Currently 15–20% (0% in Ituri on 12 Jul). A
   sustained rise above ~40% would indicate chains are becoming visible — the standard precursor of
   an Ebola peak.
4. **Community-death share and burial-team access.** 59–70% of deaths outside treatment centres; if
   safe burials resume unimpeded at Nyankunde/PK51 and the share falls below ~40%, both the case and
   death curves should bend within 1–2 weeks.
5. **Further provincial database harmonisations.** Haut-Uele's count has already been revised
   7 → 14 → 22 → 16 → 38. Any new harmonisation creates a step in the reported series that must not
   be read as a transmission change.
6. **Validated suspected cases per day and isolation occupancy.** Flat at ~310/day and 722–773 beds.
   If confirmed cases keep rising while these stay flat, the reported curve will plateau for capacity
   reasons — the key false-turn risk.
7. **Uganda:** any alert at Bwera/Arua/Kasenyi, any positive among cross-border truck drivers, and
   whether the 42-day countdown (started 16 Jul) survives to ~27 Aug.
8. **Mahagi/Aru/Ariwara incidence** as the direct upstream driver of Uganda's importation hazard.

## 6. Key uncertainties

* Whether the +1 horizon is read off the *reported cumulative* series (in which the 22 July backfill
  guarantees an apparent week-on-week fall) or off notified daily counts. This is the largest single
  source of classification error and is the reason DRC `plateau` at +1 is set at 0.20 rather than
  ~0.12.
* The generation time used for the Rt proxy (14 days) is a convention; with Tg = 12 d the DRC Rt proxy
  falls to exp(0.0293×12) = 1.42, with Tg = 16 d it rises to 1.60. The qualitative read (growing,
  Rt clearly >1, doubling ~3 weeks) is robust across that range.
* Two DRC reporting days are missing entirely (16 Jul, and 26 Jun/28 Jun/2 Jul earlier); I imputed
  them from cumulative differences, which assumes no backfill on those specific days.
* The label of `national_suspected_cases_under_investigation` is not verifiable in-repo; I use only
  its growth rate, not its level, and flag the ambiguity.
* Uganda's importation hazard is estimated from 2 events over 10 weeks with a 5-week zero streak —
  wide uncertainty (a Poisson 95% interval on 0 events in 5 weeks alone admits up to ~0.6/week), so
  the Uganda `reacceleration` numbers are the least well-constrained in this forecast.
* Insecurity is a two-sided confounder: it both sustains transmission and suppresses reported counts,
  so a security deterioration could push the reported curve in either direction.

## 7. Self-check

* `continued_trend + any_substantial_change = 1` at all 16 (country, metric, horizon) cells. ✔
* `any_substantial_change = plateau + peak_decline + reacceleration` at all 16 cells (exact, ±0.00). ✔
* All probabilities in [0.01, 0.96]; no 0.00 and no 1.00. ✔
* Death regime-change probability ≤ case regime-change probability at every horizon:
  DRC 0.30<0.38, 0.38<0.45, 0.44<0.50, 0.49<0.54; Uganda 0.04<0.09, 0.06<0.12, 0.08<0.16,
  0.09<0.17. ✔
* Each cell is an endpoint comparison versus the anchor trajectory; no monotonicity imposed across
  horizons (DRC `reacceleration` peaks at +2 then eases). ✔
* 40 rows per country, 80 rows total plus header; header matches the required schema. ✔
* Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/uganda/*.csv`, `data/spread-summaries/spread_summary.json`,
  `data/context-summaries/context_summary.json`, `data/pharma-summaries/pharma_summary.json` or
  `data/npi-summaries/npi_summary.json`. ✔
