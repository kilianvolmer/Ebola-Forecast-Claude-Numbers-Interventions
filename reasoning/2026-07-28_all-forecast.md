# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-07-28

One coherent pass covering: reported case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting, and recent-week late reporting. Repository data only;
no prior `reasoning/*_all-forecast.md` existed (first run of this companion), so no prior was reused.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths, recoveries, suspected cases, suspects under investigation (2026-05-14 → 2026-07-25) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases (2026-05-15 → 2026-07-21) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda 2026-07-21 snapshot: 20 confirmed cases, 2 deaths, 18 recoveries, 0 admissions, 0 contacts under follow-up, 831 contacts listed / 821 completed, 15 imported + 5 local, 594 alerts verified, 5 465 travellers screened |
| `data/spread-summaries/spread_summary.json` | Country/province/health-zone records: DRC country record (line 508), Uganda country record (2374-2382), France (8284-8291), Germany (9484-9492), plus 48 health-zone/province records with `status`, `first_case_date`, `last_confirmed_case_date` |
| `data/context-summaries/context_summary.json` | Growth/risk assessment (13913), lab & testing backlog and positivity (5380), alerts (4906), contact-derived detection (15591), community-death share of validated suspects (12020), 21-day-silence caution (14864), Haut-Uélé surveillance (15880), Tshopo surveillance/capacity (16221, 16041), cross-border mobility (2560), regional readiness tiers (4143), South Sudan readiness (13269), Kenya readiness (16272), Uganda contact-tracing completeness (10419), under-ascertained community deaths in Mongbwalu (2669), data-system weakness (11881) |
| `data/npi-summaries/npi_summary.json` | Response measures: active surveillance, triage, POE screening, Bunia airport closure/reopening with exit-entry screening, absconding-patient tracing, community engagement |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS therapeutic trial (MBP134 + remdesivir), launched 2026-07-02, 1 patient enrolled as of 11 July (line 3060); EBO-PEP (obeldesivir PEP) launched 13 July (line 3181); ETC construction/expansion; **no licensed BDBV vaccine and no product with in-window population-level efficacy** |

## 2. Shared frame (identical across all five CSVs)

* `forecast_date` = **2026-07-28** (run context).
* Affected set (active or contained-but-not-closed transmission): **DRC, Uganda**.
  France (imported responder, 2026-06-24, silent) and Germany (medevacked US aid worker, week to
  12 July) are medevac-only imports with no local transmission → excluded, per instruction.
* `anchor_date` = **2026-07-25** — last INSP consolidated daily figure in the repo.
  * DRC anchor: **3 200 cumulative confirmed cases, 1 405 confirmed deaths** (CFR 43.9%),
    48/140 health zones affected in 5 provinces, 47 still in active transmission.
  * Uganda anchor: **20 cumulative confirmed cases, 2 confirmed deaths** — last direct
    observation 2026-07-21 (Africa CDC brief; unchanged since the last confirmed case on
    2026-06-21 and the second death on 2026-05-28), carried forward to the shared anchor_date.
    (WHO's parallel series counts 21 cases / 3 deaths *including 1 probable*; we forecast
    **confirmed** counts, so 20 / 2 is the basis.)
* Reporting week ends on **Sunday** — verified from the WHO weekly external situation reports
  dated 2026-05-31, 06-07, 06-14, 06-21, 06-28, 07-05, 07-12, 07-19 (all 7 days apart, all Sundays).
* Horizons (next four Sunday week-endings on/after forecast_date), `days_from_anchor` from 07-25:
  **+1 2026-08-02 (8 d), +2 2026-08-09 (15 d), +3 2026-08-16 (22 d), +4 2026-08-23 (29 d)**.
  `+0` = anchor_date, so cumulative = anchor + running sum of weekly-new.
* `current_week_ending` = **2026-07-26** (week 20–26 July; repo data stop at 25 July → 1 of 7 days
  of that week is not yet visible; the 26 July report day is absent).
* Neighbour set (DRC + Uganda land borders minus affected set): Republic of the Congo, Central
  African Republic, South Sudan, Rwanda, Burundi, Tanzania, Zambia, Angola, Kenya.

## 3. Numbers (`forecasts/all/numbers/2026-07-28.csv`)

### 3.1 Weekly (Sunday) series rebuilt from the daily file (+ WHO for 28 June, missing in the daily file)

| Week ending | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|
| 05-24 | 105 | 10 | 92 | 6 | 0.07 |
| 05-31 | 321 | 48 | 216 | 38 | 0.18 |
| 06-07 | 550 | 101 | 229 | 53 | 0.23 |
| 06-14 | 808 | 192 | 258 | 91 | 0.35 |
| 06-21 | 1 048 | 267 | 240 | 75 | 0.31 |
| 06-28 | 1 307 (WHO) | 377 (WHO) | 259 | 110 | 0.42 |
| 07-05 | 1 624 | 521 | 317 | 144 | 0.45 |
| 07-12 | 1 963 | 719 | 339 | 198 | 0.58 |
| 07-19 | 2 423 | 967 | 460 | 248 | 0.54 |
| 07-26 (6 of 7 d) | 3 200 @07-25 | 1 405 @07-25 | 777 | 438 | 0.56 |

### 3.2 Artifact separation for the anchor week
INSP's *notified* daily new cases 20–25 July were 50, 63, 97, 68, 102, 125 = **505**, while the
cumulative rose 2 423 → 3 200 = **777**. The gap 777 − 505 = **272 cases** is the
22 July integration of the harmonised Ituri and North Kivu provincial databases (INSP states the
jump "did not reflect the notifications of the previous 24 hours alone"): cumulative +369 that day
against 97 notified. Deaths: notified 32, 34, 62, 40, 45, 51 = 264 vs cumulative +438 → **174**
retrospective deaths. So the anchor week decomposes into ≈505 notified in 6 days (84.2/day) plus
≈272 backfill; adding an estimated 26 July (~100) gives a full-week reported increment of ≈880,
of which ≈610 is current notification.

### 3.3 Growth, doubling time, Rt proxy
* Notification basis: 6-day mean 84.2/day (20–25 July) vs 65.7/day (13–19 July) → **×1.28/week**,
  r = ln(1.28)/7 = **0.0353/day**, doubling 19.6 d.
* WHO log-linear fit (12 July): **2.3%/day (95% CI 2.0–2.5%)** → ×1.17/week, doubling 30.1 d.
* 3-week geometric on cumulative-difference weeks: (610/317)^(1/3) = **×1.24/week**.
* Blend for the central path: **r ≈ 0.024/day, ×1.18/week at the anchor**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d / sd 9 d → k = 2.78, θ = 5.4):
  Rt = (1 + rθ)^k = (1 + 0.023×5.4)^2.78 = **1.38** at WHO's r; 1.62 at r = 0.0353.

### 3.4 Central path (DRC)
Base weekly level at the anchor L0 = **650** = ≈610 current notification + ≈50/week recurring
retrospective backfill (observed backfills: DHIS2 clean-up 17 June, WHO reallocation of 77 cases
5 July, +272/+174 on 22 July, Haut-Uélé 16 → 38 on 25 July ⇒ ≈350 cases over 5 weeks ≈ 70/wk,
taken conservatively at 50). Growth decays as response capacity scales (16 diagnostic labs,
lab decentralisation 60% complete, ETC expansion at Lita/Rwankole/Matanda, free care in four
priority zones from 29 June, 15 440 contacts under follow-up on 25 July) while extension into
weak-surveillance Haut-Uélé/Tshopo pushes the other way: g = 1.18, 1.14, 1.11, 1.08.

* +1 covers 8 days: 650×1.18 = 767/wk → ×8/7 = **875**; cum 3 200 + 875 = **4 075**
* +2: 767×1.14 = **875**; cum **4 950**
* +3: 874×1.11 = **970**; cum **5 920**
* +4: 970×1.08 = **1 045**; cum **6 965**

Cross-check with pure WHO growth (no deceleration): daily incidence 87/day at anchor,
(87/0.023)(e^{0.023×29} − 1) = 3 785×0.948 = **+3 585** over 29 days → 6 785 by 23 Aug, within 3%
of the 6 965 median. No turning point is imposed because §4 gives peak_decline only 0.18 by +4.

### 3.5 Deaths (data-estimated CFR)
Weekly deaths/cases ratio over the last five weeks: 0.42, 0.45, 0.58, 0.54, 0.56 → central **0.54**
drifting to 0.51 by +4 (earlier detection of living cases as labs decentralise; PARTNERS/EBO-PEP
enrolment is negligible, so no pharmaceutical effect assumed).
New deaths 0.54×875 = **475**, 0.53×875 = **465**, 0.52×970 = **505**, 0.51×1 045 = **535**;
cumulative 1 880 / 2 345 / 2 850 / 3 385 → cumulative CFR 46.1% → 47.4% → 48.1% → 48.6%, a
continued but decelerating rise from the observed 25.5% (21 Jun) → 43.9% (25 Jul).
Sanity: known-outcome CFR at the anchor is 1 405/(1 405+571 recoveries) = 71%, so a still-rising
cumulative CFR is the data-consistent direction; the intervals admit 40–58%.

### 3.6 Intervals
Bands are placed on the cumulative **increment** (so cumulative ≥ anchor everywhere) and widen
with horizon; the observed week-over-week ratio range this outbreak is 0.93–1.36 plus one +369-in-a-day
backfill, which motivates asymmetric upside. Increment multipliers: 90% = [0.72,1.43], [0.62,1.55],
[0.53,1.68], [0.45,1.80]; 50% = [0.90,1.11], [0.84,1.18], [0.79,1.24], [0.74,1.30].
Weekly-new bands compound the ratio uncertainty (e.g. +4 new cases 430–1 900) so a genuine
peak-and-decline sits inside the lower 90% leg, consistent with §4. Deaths bands combine the case
bands with a CFR range of 0.42–0.65; at every horizon the implied CFR at the interval edges stays
in 46–50% for the median path and inside 40–58% overall.

### 3.7 Uganda
Chain contained but not closed: last confirmed case 21 June; all 831 contacts completed 21-day
follow-up; 0 admissions; the 42-day countdown started 16 July (ends ≈26 Aug, i.e. after +4);
2 242 samples tested for 20 cases = 0.89% positivity. Central path is therefore **0 new/week**
(median and both 50% legs = 0, since P(≥1 new confirmed case in a week) ≈ 0.08–0.10 < 0.25).
The upper 90% leg is kept non-zero as instructed and calibrated to the importation hazard used in
§4/§5: cumulative cases hi90 = 22, 25, 27, 29; cumulative deaths hi90 = 3, 3, 4, 4 (4/29 = 13.8%,
coherent with Uganda's observed 10% CFR and its treatment access). Cumulative hi90 grows
sub-additively (variance, not quantiles, add).

## 4. Turning points (`forecasts/all/turning_points/2026-07-28.csv`)

Current DRC regime = **sustained growth** (r = 2.3%/day WHO; doubling 20–30 d; Rt proxy 1.38;
INSP: "sustained transmission phase with a high level of viral circulation", weeks 25–30 each
>300 confirmed cases; WHO 19 July: "continues to intensify despite the ongoing scale-up").
Real-turn vs artifact: the 22 July step is a database artifact, not a reacceleration, so it does
**not** raise `reacceleration`; conversely the absence of any dip means low `peak_decline` near-term.
Arguments for a change later in the window: 81.7% of Ituri cases in five hotspots (a targetable
structure per INSP), lab decentralisation, contact follow-up up to 15 440 contacts at ~84%,
Miti-Murhesa at 60 days and Tshopo at 11 days without a case. Arguments against: only 15–32% of
cases arise among registered contacts, Ituri 24-h alert investigation 53.8–81.9% with up to 161
carry-overs, Haut-Uélé investigating 8.9–11.5% of alerts, Ituri test positivity 51.3% on 25 July.

DRC cases: continued_trend 0.70 / 0.60 / 0.52 / 0.45; plateau 0.14 / 0.21 / 0.25 / 0.28;
peak_decline 0.04 / 0.08 / 0.13 / 0.18; reacceleration 0.12 / 0.11 / 0.10 / 0.09
(each set sums to 1; any_substantial_change 0.30 / 0.40 / 0.48 / 0.55).
DRC deaths lag cases, so every death `any_substantial_change` is set strictly below the case value
at the same horizon: 0.25 / 0.34 / 0.42 / 0.49.

Uganda's regime is **zero incidence**. Because the baseline is zero, `continued_trend` = silence
holds to the endpoint of +k; `reacceleration` = new confirmed case(s)/renewed transmission at the
endpoint; `plateau` = an importation earlier in the window that is contained so the endpoint is
back near zero (endpoint rule: up-then-down → plateau); `peak_decline` = a cluster that peaks and
sustainably declines inside the window (very unlikely in ≤4 weeks). Total change probability is
the importation hazard: 0.09 / 0.17 / 0.23 / 0.29 by +1..+4 — grounded in 5 consecutive weeks of
zero despite a DRC epidemic that has tripled since Uganda's last case, against active transmission
in the Ugandan-border zones Mahagi, Aru and Ariwara, trucking-corridor precedent (the 21 June case
was a DRC–Uganda truck driver) and 15 realized importations in May–June. Deaths again ≤ cases.

## 5. Spillover (`forecasts/all/spread/2026-07-28.csv`)

`source_countries = DRC;Uganda`. Ranking drivers, all in-repo:
* **South Sudan (highest)** — WHO 12 July: the first Ariwara case is "a further northward expansion
  towards the borders with South Sudan and Uganda"; Aru/Ariwara/Mahagi active; Haut-Uélé
  (Wamba, Pawa, Boma Mangbetu, Isiro, Rungu; 38 cases by 25 July) borders South Sudan and has the
  weakest surveillance in the country; INSP names "cross-border exchanges with Uganda and South
  Sudan" in every report 21–26 July. Offset: Priority 1B readiness work — 13 June tabletop, two
  treatment units assessed, ToT for 80+ HCWs in Juba, improved repeat readiness score (19 July).
  P(imported by +4) = 0.130; local 0.048.
* **Rwanda / Burundi** — Priority 1B, borders North/South Kivu; North Kivu still active (Butembo,
  Katwa, Beni, Musienene, Kyondo, Masereka, Oicha) but Goma zone ended (last case 25 May) and
  South Kivu has 60 days of silence, so exposure is lower than in June. 0.060 / 0.040 imported.
* **CAR** — borders the Uélé axis where the outbreak is newly extending; regional preparedness
  deployment ongoing there (19 July); no confirmed case near that border yet. 0.035.
* **Kenya** — no DRC border but a Uganda border on the Mombasa trucking corridor; Uganda currently
  silent; isolation units assessed and SOPs finalised (12 July). 0.035.
* **Tanzania (0.020), Republic of the Congo (0.018), Zambia (0.012), Angola (0.010)** — no affected
  zone adjacent; the Kisangani/Tshopo riverine-urban hub (1.6 M people) is the mechanism for RoC,
  but all Tshopo samples have returned negative and the province is at 11 days without a case;
  Angola and Tanzania completed improved repeat readiness assessments (19 July).
Hazards are accumulated with weights 0.24 / 0.48 / 0.73 / 1.00 across +1..+4 (slightly back-loaded
because the DRC epidemic is growing), giving non-decreasing series with local ≤ imported everywhere.
`ANY_NEIGHBOUR = 1 − Π(1 − p_i)`: imported 0.082 / 0.162 / 0.237 / 0.311 (Σp = 0.085 / 0.174 /
0.264 / 0.360; max p = 0.031 / 0.062 / 0.095 / 0.130 → bounds hold); local 0.031 / 0.060 / 0.089 /
0.121. Readiness-based dampening is evidence-based (readiness scores 58% average, Priority tiers)
but the *sensitivity of neighbour detection* is a structural prior, hence the deliberately modest
local/imported ratio (~0.37) rather than a claim about specific neighbour laboratories.

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-07-28.csv`)

Signals triangulated for DRC:
1. **Observed-vs-plausible CFR.** Reported CFR 1 405/3 200 = 43.9% (North Kivu 54–58.7%; Nizi 38.8%;
   Uganda's well-ascertained cohort 2/20 = 10%). If death ascertainment were ~0.65 and the true CFR
   ~37%, true cases = (1 405/0.65)/0.37 = 5 840 → case reporting rate ≈ 3 200/5 840 = **0.55**.
2. **Detection route.** Only 32.4% of confirmed cases were found through contact follow-up (WHO
   5 July); INSP/Africa CDC put it at 15–20% cumulatively, and 0 of 27 new Ituri cases on 12 July
   were listed contacts.
3. **Testing saturation.** Ituri apparent positivity 33.0–51.3% on 20–25 July (115/224 on 25 July),
   WHO 37.9–63.3% — testing is far short of demand, so symptomatic cases go untested.
4. **Community deaths / post-mortem detection.** 18–42% of validated suspects each day are community
   deaths; 84.7% of the 59 deaths on 6 July were community deaths; five Mongbwalu health areas
   surfaced 45 previously unnotified community deaths.
5. **Measured backlog.** The 22 July harmonisation added 272 cases (+10.7% of the standing
   cumulative) and 174 deaths (+16.8%) that had already occurred; Haut-Uélé's count went 16 → 38.
6. **Access/alerts.** Up to 161 uninvestigated Ituri alerts carried over per day; Haut-Uélé 8.9–11.5%
   and Tshopo 18.2–48.9% of alerts investigated within 24 h; hotline utilisation near zero.

⇒ DRC cases reporting_rate 0.550 (50% 0.460–0.640; 90% 0.340–0.760) → factor 1.82 (1.56–2.17;
1.32–2.94). DRC deaths are better ascertained than cases (deaths are often the detection event and
are actively swabbed post-mortem, but see signal 5): 0.650 (0.560–0.730; 0.440–0.840) → factor 1.54.
Implied true CFR = (1 405/0.65)/(3 200/0.55) = 2 162/5 818 = **37.2%** against the reported 43.9%,
i.e. the case-vs-death ascertainment gap explains the excess CFR — the same gap that drives the
death path in §3.5.

Uganda: 2 242 samples for 20 cases (0.89% positivity), 831/831 contacts completed follow-up,
zero admissions, mobile labs at Bwera/Arua with <24 h turnaround → cases 0.900 (0.850–0.940;
0.740–0.970). Deaths slightly lower, 0.870, because WHO carries 1 probable death against 2
confirmed (2/3 = 0.67 is the pessimistic single data point, and n is tiny).

**Interpretation note on the "Uganda ≤ DRC" constraint.** Applied as *underreporting*
Uganda ≤ DRC (0.100 vs 0.450 for cases; 0.130 vs 0.350 for deaths), i.e. reporting_rate
Uganda ≥ DRC. Reading it the other way would require asserting that Uganda ascertains cases worse
than DRC, which every in-repo signal contradicts (0.89% vs 33–51% positivity; complete vs 84%/52%
contact follow-up). Flagged explicitly rather than silently overriding.

## 7. Late reporting for the 2026-07-26 cohort (`forecasts/all/future_underreporting/2026-07-28.csv`)

Right-truncation magnitude for the week 20–26 July as seen on 28 July: one of the week's seven
report days (26 July) is not yet in the repo (≈14% of the week's reported flow), plus the standing
confirmation pipeline (proximity labs still missing at Butembo and Mambasa with the stated impact
"long confirmation delays"; 2 of 10 Haut-Uélé samples unanalysed on 25 July; North Kivu turnaround
historically >5 days) and the demonstrated habit of retrospective block additions weeks later.
So of the week's eventual reported total ≈72% is visible now.

DRC cases: eventual reported share of truth = 0.55 (§6) ⇒ visible now = 0.72×0.55 = 0.396 ⇒
`unreported_this_week` = **0.600**. Recoverable = 0.550 − 0.396 = 0.154, back-filled fast then
tailing (lab catch-up and the missing report day first, harmonisation dumps later):
0.085 / 0.040 / 0.018 / 0.010 (Σ = 0.153). Residual 0.515 / 0.475 / 0.457 / **0.447** ≈ the
permanent 0.450 of §6 — identity Σ late + still_+4 = 0.153 + 0.447 = 0.600 holds.

DRC deaths: truncation is larger (post-mortem swab confirmation, and the 22 July backfill was
proportionally heavier for deaths: 16.8% vs 10.7%) at ≈30%, on a better permanent base (0.65):
visible now = 0.70×0.65 = 0.455 ⇒ `unreported_this_week` = **0.545**; late 0.100 / 0.050 / 0.025 /
0.015 (Σ = 0.190); residual 0.445 / 0.395 / 0.370 / **0.355** ≈ 0.350. Identity holds.

Uganda (zero-case week — read as the fraction that would be unreported conditional on the week
containing true cases): fast pipeline, so truncation is small: cases `unreported_this_week` 0.150,
late 0.030 / 0.012 / 0.005 / 0.003, residual → **0.100** = §6's 0.100; deaths 0.190, late
0.035 / 0.015 / 0.007 / 0.003, residual → **0.130** = §6's 0.130. still_unreported is non-increasing
in every series; all fractions are in [0,1] with wide bands (e.g. DRC cases 90% 0.390–0.790).

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** Medians grow at every horizon (+875 → +1 045/week), so
   continued_trend stays modal (0.70 → 0.45) and peak_decline stays small (0.04 → 0.18). The rising
   plateau mass (0.14 → 0.28) is mirrored in the numbers by weekly-new lower legs that fall below
   the current level from +2 (lo90 520, 480, 430), and reacceleration (0.09–0.12) by upper legs of
   1 400–1 900. Uganda's flat median with a widening non-zero upper leg is the *same* hazard
   (0.09/0.17/0.23/0.29) used for its reacceleration+plateau mass — the two files were fitted
   against each other, not independently.
2. **Numbers ↔ underreporting.** A 90% reporting-rate band of 0.34–0.76 (factor 1.3–2.9) is why the
   numbers' 90% intervals are wide and right-skewed (+4 cumulative cases 4 895–9 975): the same
   surveillance instability that hides cases also moves the reported series. The forecast CFR path
   (46–49% cumulative, 51–54% weekly) is exactly the reported-CFR consequence of the 0.55 case /
   0.65 death reporting-rate pair (true CFR 37.2%); had the deliverables been produced separately,
   a 43.9%-flat CFR would have contradicted the 0.55/0.65 pair.
3. **Late reporting ↔ underreporting.** still_unreported_+4 (cases 0.447, deaths 0.355) sits at or
   just above the permanent underreporting_rate (0.450, 0.350) and is of the same order — the
   backfill (0.153 cases, 0.190 deaths) is counted once, as recoverable delay, not as permanent
   undercount. Uganda: 0.100/0.130 exactly matches its permanent rates.
4. **Late reporting ↔ numbers.** unreported_this_week = 0.600 (cases) is large, so (i) the anchor
   week was *not* read at face value — the +272/+174 harmonisation was stripped out before
   estimating growth (§3.2), and (ii) the +1 interval is deliberately wide (630–1 250 new cases)
   and skewed up, and the base level carries a +50/week backfill allowance so the reported-count
   target (not the epidemiological curve) is what is forecast.
5. **Spillover ↔ the rest.** Same affected set (DRC; Uganda), same anchors, same hotspot reads:
   the growing DRC median and the border-zone activity in Mahagi/Aru/Ariwara plus the Haut-Uélé
   extension lift South Sudan above all other neighbours (0.130 by +4) and back-load the hazard
   weights; conversely, Goma's ended chain and South Kivu's 60-day silence hold Rwanda/Burundi down.
   Uganda is treated as affected in `spread` (`source_countries`) and its renewed-importation risk
   lives in `numbers`/`turning_points`, so it is never double-counted as a neighbour.

## 9. Self-check

* Row counts: numbers 32 (16/country); turning_points 80 (40/country); spread 80 (8 per neighbour ×
  9 + 8 ANY); underreporting 12 (6/country); future_underreporting 36 (18/country).
* Interval ordering lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90 verified in all four interval files.
* Numbers: cumulative = anchor + running Σ weekly-new (3 200 + 875 + 875 + 970 + 1 045 = 6 965;
  1 405 + 475 + 465 + 505 + 535 = 3 385); all cumulative ≥ anchor and monotone in every quantile;
  all values non-negative integers; CFR in band at every horizon.
* Turning points: each {continued_trend, plateau, peak_decline, reacceleration} sums to 1.00 and
  any_substantial_change = 1 − continued_trend; death change ≤ case change at every horizon;
  no 0.00 or 1.00.
* Spillover: non-decreasing across +1..+4; local ≤ imported for every neighbour and for ANY;
  max_i p_i ≤ ANY ≤ Σ_i p_i at all four horizons; all probabilities interior.
* Underreporting: underreporting_rate = 1 − reporting_rate and factor = 1/reporting_rate at every
  quantile (with hi/lo legs mirrored correctly); Uganda underreporting < DRC for both metrics.
* Late reporting: unreported_this_week = Σ late_report + still_unreported_+4 exactly for all four
  country-metric series; still_unreported non-increasing; fractions in [0,1].
* Shared-frame columns (forecast_date 2026-07-28, anchor_date 2026-07-25, days_from_anchor
  8/15/22/29, horizon_date 2026-08-02/09/16/23, current_week_ending 2026-07-26) identical across
  every CSV that carries them.
