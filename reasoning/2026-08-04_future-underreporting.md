# Reporting-delay / backfill nowcast — 2026 Bundibugyo outbreak

`forecast_date` **2026-08-04** · `anchor_date` **2026-08-02** · `current_week_ending` **2026-08-02** (epi week 31, Mon 27 Jul → Sun 2 Aug)
Companion CSV: `forecasts/future_underreporting/2026-08-04.csv` (**18 rows = 1 country × 2 metrics × 9 quantities**)

**Scope.** A nowcast of *recoverable* reporting delay for a single occurrence-week cohort: of the cases (deaths) that
truly occurred in **27 July → 2 August 2026**, what fraction was **not** in that week's report, and how much of that
arrives as **late reports** in the four following weekly reports. It is **not** a four-week incidence forecast and it is
**not** the permanent-undercount estimate. The `still_unreported_fraction` at `+4` is the bridge: the residual still
missing after four weeks of backfill, which hands over to the separately-estimated permanent undercount. "Unreported
this week" ≠ "never reported".

**Prior.** `reasoning/2026-07-28_future-underreporting.md` + `forecasts/future_underreporting/2026-07-28.csv`
(cohort week 20–26 July) is used as a prior and is explicitly revised below (§7), not copied.

---

## 1. Sources actually read (this run)

| File | What was used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | INSP national daily cumulative confirmed cases / confirmed deaths / recovered / daily-validated suspects / patients in isolation / contacts seen, 2026-05-14 → **2026-08-02** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | GitHub series `latest_date = 2026-08-01`; `insp_fallback` for **2026-08-02** = SitRep **N°080** (`SitRep_MVE_RDC_N_080_02-08-2026.pdf`), values 3 802 cases / 1 707 deaths / 727 recovered / 275 validated suspects / 707 in isolation / 14 466 contacts seen; gap-fallbacks for 24, 21, 14, 12 July |
| `data/processed/outdated_INSP_reports.csv` | last supersession 2026-07-28T00:26Z; **no INSP report after 2 Aug has been superseded** ⇒ 2 Aug is the true anchor |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | daily new/cumulative confirmed cases 2026-05-15 → **2026-07-28**; cumulative frozen at 20 since 21 June, `new_confirmed_cases = 0` on every day 22 Jun → 28 Jul |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date = 2026-07-28`, `dashboard_updated_relative = "Updated 7 days ago"`, `case_series_end = 2026-07-28`, cumulative 20, 2 482 tested |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | rows for 2026-07-21 and 2026-07-28 are **byte-identical** (20 cases, 2 deaths, 18 recoveries, 0 current admissions, 0 active contacts, 15 imported / 5 local, 604 alerts, 831 contacts listed) |
| `data/spread-summaries/spread_summary.json` | DRC country record (line 568): daily new-case / new-death narrative 26 Jul → 2 Aug, SitReps N°073–N°080, WHO weekly external sitrep 11 (data as of 26 July), Africa CDC briefs No. 69–76; Uganda records at lines **2631 (`status: "ended"`, `last_confirmed_case_date: 2026-06-21`)**, 2798, 7916 |
| `data/context-summaries/context_summary.json` | `report_history` (newest = `2026-08-02_INSP_report.pdf`, `date_report 2026-08-03`); line 3477 (revisions / harmonisation / internal inconsistencies), 5361 (alert management), 5870 (laboratory backlog, positivity, turnaround), 7701 (onset-date completeness / incomplete-week shading), 9453 (isolation stock split), 9806 (post-mortem sampling refusals — first-ranked challenge), 10571 (documentation completeness, DHIS2 tracker denominators), 10854 (safe burial vs death alerts), 12945 (community deaths among validated suspects), 13359 (provincial CFR after harmonisation), 16515 (North Kivu reporting lag), 16899 (deaths before admission), 2899 (retrospective record reviews), 3981 (contact follow-up), 4481 (Uganda), 4310/7578/11658 (points of entry), 1220/2013 (capacity, financing) |
| `data/npi-summaries/npi_summary.json`, `data/pharma-summaries/pharma_summary.json` | screened; contact-listing/follow-up series and lab decentralisation cross-checked, no additional independent delay quantity |

---

## 2. Frame

**a) Calendar.** 2026-01-01 = Thursday. Day-of-year of 2026-08-02 = 212 + 2 = 214; (214 − 1) mod 7 = 3;
Thursday + 3 = **Sunday**. Cross-check: 2026-07-25 → day 206, (206−1) mod 7 = 2 → Saturday, matching the prior run and
the Uganda dashboard string `"Tuesday, 28 July 2026"` (day 209, (209−1) mod 7 = 5 → Tuesday ✓). So `forecast_date`
2026-08-04 is a Tuesday and the most recent complete Mon–Sun reporting week is **Mon 2026-07-27 → Sun 2026-08-02**.

This is confirmed independently *inside* the data: INSP's own epi-curve caption for 30 Jul, 31 Jul, 1 Aug and 2 Aug
describes "sustained transmission over **weeks 26 to 31**" (`context_summary.json` lines 3477, 15025). ISO week 1 of
2026 begins Mon 2025-12-29; week 31 begins 2025-12-29 + 210 d = **2026-07-27** and ends **2026-08-02**. The current
cohort week *is* INSP's week 31 — the week INSP itself flags.

**b) Anchor and publication lag.** Newest in-repo INSP data point = **2026-08-02** (SitRep N°080), published
2026-08-03 (`report_history`: `date_report 2026-08-03` for `2026-08-02_INSP_report.pdf`) ⇒ **1-day publication lag**,
and we hold that report on 4 August. **This is a structural improvement over the prior round:** last week the anchor
(Sat 25 Jul) fell one day *short* of the cohort week-end (Sun 26 Jul), so one of seven cohort days had had zero
reporting opportunity. This week `anchor_date == current_week_ending == 2026-08-02`, so all seven cohort days have had
at least the normal reporting opportunity. That change alone removes ~1–2 points of horizon-0 truncation.

**c) Affected countries — DRC only; Uganda excluded, with reasons.**

- **DRC — included, active.** SitRep N°080 (2 Aug): 3 802 confirmed cases, 1 707 confirmed deaths, CFR 44.9%, five
  affected provinces (Ituri, North Kivu, Haut-Uélé, Tshopo, South Kivu), **51 of 140 health zones** affected after
  Lubero (North Kivu) recorded its first confirmed case — a death — on 2 August. `spread_summary.json`:
  `status: "active"`, `last_confirmed_case_date: "2026-08-02"`.
- **Uganda — EXCLUDED (no active/ongoing transmission).** Three independent in-repo statements:
  (i) `spread_summary.json` line 2631: Uganda country record `status: **"ended"**`, `last_confirmed_case_date:
  "2026-06-21"` (the Kampala and Wakiso sub-records are likewise `"ended"`);
  (ii) `context_summary.json` line 4481 / `spread_summary.json` line 568: *"Uganda's Ministry of Health declared the
  outbreak over on 28 July 2026, the country having reported no new confirmed case since 22 June 2026 and having
  entered its countdown on 16 July"* (Africa CDC brief on the data of 27 July, published 28 July), repeated in the
  briefs on the data of 30 and 31 July and 1 August, which *"retain Uganda's cumulative figures only as historical
  totals for continental reporting"*;
  (iii) the MoH dashboard itself: cumulative frozen at 20 cases with `new_confirmed_cases = 0` every day from 22 June
  to 28 July, **0 current admissions and 0 active contacts under follow-up**, and the 21 July and 28 July snapshot
  rows byte-identical.
  The declaration fell on 28 July — the second day of the cohort week — so Uganda's true cohort for 27 Jul → 2 Aug is
  **≈ 0 cases and ≈ 0 deaths**, and there is no occurrence cohort whose completeness can be assessed. Publishing
  fractions for it would be a statement about a hypothetical future introduction, not about this week. The prior round
  (2026-07-28) did publish Uganda rows as an explicitly conditional profile; that is no longer defensible now that the
  outbreak is formally over. The conditional numbers are given in §7 for continuity but are **deliberately not in the
  CSV**.
  *Noted inconsistency:* the 42-day countdown is stated to have started 16 July (WHO: Day 10 on 26 July), which would
  end ~27 August, yet MoH declared the outbreak over on 28 July (day 12). The repo reports both; either way Uganda has
  no active transmission.
- **Also excluded:** France (single imported case) and the unnamed European country that received a medevaced aid
  worker on 12 July — imported / medevac-only, no local transmission, no country record created
  (`spread_summary.json` line 568).

**d) Horizons.** `+1` 2026-08-09, `+2` 2026-08-16, `+3` 2026-08-23, `+4` 2026-08-30.

**e) Column-label corrections carried forward and one new one.** As in the prior round,
`national_suspected_cases_under_investigation` is in fact **contacts seen in 24 h** (13 988 on 1 Aug and 14 466 on
2 Aug match `context_summary.json` line 3981 exactly: 80.1% = 13 988/17 472 and 79.2% = 14 466/18 276), and
`national_cumulative_suspected_cases` is a **daily** validated-suspect count from ~28 May (321 / 374 / 321 / 227 / 275
on 27, 30, 31 Jul, 1, 2 Aug match the alert record at line 5361 exactly). **New this run:**
`national_suspected_cases_in_isolation` is *total* patients in isolation, not suspects — line 9453 gives 690 on 1 Aug
= 333 confirmed + 357 suspected, and 707 on 2 Aug = 335 confirmed + 372 suspected, matching the CSV values 690 and 707.
The prior round used this column as a pure suspect stock and therefore over-estimated the laboratory residence time;
corrected in §3.4.

---

## 3. Truncation and delay-shape evidence, with the arithmetic

### 3.1 Weekly increments (cumulative differences at Sunday week-ends)

| week ending | cases cum | Δ cases | deaths cum | Δ deaths |
|---|---|---|---|---|
| 2026-06-07 | 550 | — | 101 | — |
| 2026-06-14 | 808 | 258 | 192 | 91 |
| 2026-06-21 | 1 048 | 240 | 267 | 75 |
| 2026-06-28 | 1 307 (WHO; no INSP report that day) | 259 | 377 (WHO) | 110 |
| 2026-07-05 | 1 624 | 317 | 521 | 144 |
| 2026-07-12 | 1 963 | 339 | 719 | 198 |
| 2026-07-19 | 2 423 | 460 | 967 | 248 |
| 2026-07-26 | 3 262 | **839** | 1 437 | **470** |
| **2026-08-02 (cohort, anchor)** | **3 802** | **540** | **1 707** | **270** |

**WHO's weekly external situation report 11 (data as of 26 July) independently confirms the previous week's arithmetic
and its retrospective component:** *"839 additional confirmed cases and 470 confirmed deaths were reported since the
update of 19 July 2026 — **272 cases and 174 deaths of them identified through retrospective data reconciliation**"*
(`spread_summary.json` line 568). This is the authoritative source and it matches the cumulative differences exactly,
so the prior round's hand-derived 272/174 is validated.

De-lumping the two weeks into **fresh** (24-hour notification) vs **retrospective** streams:

    w/e 26 Jul : cases 839 − 272 = 567 fresh ;  deaths 470 − 174 = 296 fresh
    w/e  2 Aug : cases 540 + 4  = 544 stated-daily sum, net retrospective −4  ⇒ ~540 fresh
                 deaths 270 − 24 = 246 fresh   (24 explicitly retrospective, see §3.2)

    fresh-case growth  : 540 / 567 = 0.952   (previous four weekly ratios 1.069, 1.357, 1.233, 0.952)
    fresh-death growth : 246 / 296 = 0.831

Daily stated new confirmations in the cohort week (`spread_summary.json` line 568): 98 (27 Jul), [28–29 Jul absorbed:
3 605 − 3 360 − 73 = 172, i.e. ~86/day], 73 (30 Jul; the narrative of the same report says **77** — internal
inconsistency), 69 (31 Jul), 74 (1 Aug), 58 (2 Aug). Sum 544 vs cumulative Δ 540.

**So the fresh notification stream has gone flat** after four weeks of 1.07–1.36 weekly growth. Two readings are
carried in the intervals: genuine plateau (supported by falling test positivity, §3.3) versus fresh under-notification
(supported by falling alert volumes and collapsing provincial reporting coverage, §3.5).

### 3.2 Measured retrospective (backfill) magnitudes *inside the cohort week*

Unlike the previous week, this week contains **no national case dump** — but it contains a clean, arithmetically
closed death revision on the anchor day itself.

**27 July (SitRep N°074).** 50 new confirmed deaths — *"Ituri 31 and North Kivu 19, the latter after an upward
harmonisation of **11 deaths** across North Kivu health zones"* (`spread_summary.json` line 568). ⇒ 11/50 = **22.0%**
of that day's death increment was retrospective.

**2 August (SitRep N°080).** `context_summary.json` lines 3477 and 16515: North Kivu's retained provincial cumulative
(**414 cases / 285 deaths**) diverges from a simple carry-forward (**418 / 271**) because of retrospective
reclassifications, *"mainly at Katwa (+6 cases and +14 deaths) and Butembo (−1 case, +2 deaths), so the cumulative
death count advanced by **23 units although only 14 confirmed deaths were recorded in the 24 hours** — nine among
newly confirmed cases and five in the treatment and transit centres — the remaining **nine being earlier deaths
attached retrospectively**"*.

    North Kivu, 2 Aug : deaths  271 → 285  = +14 on a 262 base ⇒ +5.3% one-day upward revision
                        cases   418 → 414  = −4  on a 400 base ⇒ −1.0% one-day downward revision
                        9 of the 23-death provincial increment (39.1%) were earlier deaths attached retrospectively

    National,   2 Aug : deaths  1 707 − 1 657 = +50 against 37 stated new in 24 h ⇒ +13 retrospective
                        cases   3 802 − 3 748 = +54 against 58 stated new in 24 h ⇒  −4 net (downward)
                        (the NK +9 plus ~+4 elsewhere reconciles the national +13)

    Cohort week total : deaths 11 (27 Jul) + 13 (2 Aug) = 24 of 270 = 8.9% explicitly retrospective
                        cases  net −4 of 540 = −0.7%

**Contrast with the previous week:** 272/839 = 32.4% of cases and 174/470 = 37.0% of deaths were retrospective.
The 22 July event was the one-off *"integration of the harmonised Ituri and North Kivu provincial databases"* — i.e.
the ~99%-of-burden provinces have now been reconciled once. **Interpretation used here: the case-side aggregation
backlog was largely discharged on 22 July, so the case delay distribution's far tail is thinner this week; the
death-side aggregation backlog is still live and is being discharged in daily dribbles.** That is the single most
important structural change from the prior round.

**Known-but-uncounted case, in the cohort week.** `context_summary.json` line 3477 and `spread_summary.json` line 568:
Tshopo declared a fifth affected health zone, **Wanie-Rukula**, where the province's seventh confirmed case was
confirmed on **29 July 2026**, *"a classification not integrated into the cumulative totals pending harmonisation with
the provincial health division"* — repeated on 30 and 31 July and 1 August. A directly observed case that occurred and
was laboratory-confirmed inside the cohort week and is **not** in the week's national total. Alongside it, the
affected-health-zone ledger itself drifted without narrative support: 48 (27 Jul) → 49 (30, 31 Jul, 1 Aug, whose
provincial table total row *"inconsistently gives 50 of 140"*) → *"raising the country from 50 to 51"* on 2 Aug.

### 3.3 Confounder that cuts the *other* way: testing caught up this week

INSP apparent positivity in the collection network (`context_summary.json` line 5870):

| day | Ituri | samples | North Kivu |
|---|---|---|---|
| 20–24 Jul | 37.2 / 34.8 / 33.0 / 32.9 / 36.3 % | ~200–230 | 3.0–4.2 % |
| 25 Jul | **51.3 %** (115/224) | 224 | — |
| 26 Jul | 28.4 % (53/186) | 186 | 7.0 % |
| 27 Jul | 42.2 % (87/206) | 206 | — |
| 30 Jul | 25.7 % (62/241) | 241 | 10.2 % (15/147, **26 analyses still under way**) |
| 31 Jul | 27.1 % (64/238, incl. 11 positive re-samplings) | 238 | 9.4 % (12/127, **44 still under way**) |
| 1 Aug | 23.1 % (67/290 = 49 new + 18 re-samplings) | 290 | 14.4 % (22/153; **4 still under way**) |
| 2 Aug | 25.2 % (53/210; 39 new + 18 re-samplings, *"not tallying with that total"*) | 210 | 13.6 % (18/132; **5 still under way**) |

Mean Ituri positivity 20–26 Jul ≈ 36.3%; 30 Jul–2 Aug ≈ **25.3%**, on equal or larger sample volumes
(241/238/290/210 vs 186–224). Falling positivity on rising throughput is the classic signature of testing catching up
with transmission, i.e. **reduced** truncation. Pending-analysis stocks are small (26 → 44 → 4 → 5 in North Kivu) and
Haut-Uélé actively cleared its own queue on 1 August (*"received nine samples but analysed 19 including backlog"*).

Against that: Haut-Uélé has *"just one of its 13 planned laboratories operational"* (2 Aug), and INSP repeats in every
report of 30 Jul, 31 Jul, 1 Aug and 2 Aug the ranked challenge of limited decentralised diagnostics *"with the stated
impact of **long confirmation delays and undetected transmission**"*.

### 3.4 Laboratory leg by Little's law — now corrected and short

Using the *suspect-only* stock (§2e) and the daily validated-suspect flow:

    suspect stock : 357 (1 Aug), 372 (2 Aug)          mean 364.5
    daily inflow  : 227 (1 Aug), 275 (2 Aug)          mean 251.0
    mean residence = 364.5 / 251.0 = **1.45 days**

(The prior round's 2.4 days used the total-in-isolation column and was therefore ~65% too long.) Cross-check on the
bed arithmetic: 31 July occupancy 72.4% of 1 050 beds = 760 = the CSV value for 31 July ✓. The laboratory leg is
**short**; the delay lives upstream in care-seeking and death detection and downstream in aggregation.

### 3.5 What is *worse* this week — the reporting substrate

- **Provincial coverage of the alert system collapsed.** `context_summary.json` line 5361: 27 Jul 1 425 alerts
  (1 263 new), 1 142 investigated within 24 h (80.1%); 30 Jul national 84.10% but *"that report's alert table is
  internally inconsistent, showing 1 135 alerts for the day against 1 535 in the narrative and 1 291 investigated"*;
  31 Jul 1 641 managed (1 403 new), 1 292 within 24 h (78.7%), **South Kivu investigated only 10 of its 55 alerts
  (18.2%) and Tshopo did not report its alerts**; 1 Aug alert management *"covered only four of the five affected
  provinces"*, 1 157 managed, 87.2%; 2 Aug *"again covered only three of the five affected provinces"*, 1 265 managed,
  92.0% — and **INSP itself notes that "the recovery of the investigation rate rests on a reduced alert volume."**
  The apparent improvement in timeliness is partly a shrinking denominator.
- **Safe-burial / post-mortem reporting is half-covered.** Line 10854: Ituri 1 Aug — 71 death alerts, 48 safe burials,
  **34 swabs (47.9% of alerts)**, only **13 of the province's 32 health zones reported (40.6%)**; 2 Aug — 99 death
  alerts, 81 burials (82%), **60 swabs (60.6%)**, only **16 of 32 health zones reporting** and nine refusals.
- **Refusals and absconding continue.** Line 9806: 2 Aug refusals at Nia-Nia (5), Mandima (2), Bunia (1),
  Nyankunde (1). Line 7130: four patients escaped from Ituri care structures on 1 Aug (of 110 exits), two on 2 Aug.
- **INSP's first-ranked challenge, unchanged on 30 Jul, 31 Jul, 1 Aug and 2 Aug** (line 9806): *"reluctance towards
  post-mortem sampling (safe burials and swabs), community resistance and insecurity targeting the burial teams … with
  the stated impact of **delayed confirmation, under-estimation of cases** and disruption of key activities."*
- **Documentation completeness (cumulative, DHIS2 tracker as of 27 July, line 10571):** notification-week epidemic
  curve covers **2 931 of 3 360** confirmed cases (87.2%, those with vital status *and* a notification date);
  symptom-onset curve **2 567** (76.4%); age-and-sex pyramid 2 837 (84.4%); **mortality pyramid only 864 of the
  confirmed deaths (58.1% of the 1 487 at 27 July)**. Roughly a quarter of confirmed cases never acquire an onset
  date, and two fifths of confirmed deaths are still missing from the mortality analysis — this is the aggregation
  leg's steady-state leakage, and it is markedly worse for deaths.
- **Right-truncation flags, explicit.** Line 3477: WHO *"marks the most recent epidemiological week in its curve as
  incomplete because of reporting delays"*, *"the most recent week of its symptom-onset curve again being shaded as
  potentially incomplete"*; and INSP, in the reports of 30 Jul, 31 Jul, 1 Aug and 2 Aug, *"repeats that the
  fluctuations of an epidemic curve showing sustained transmission over **weeks 26 to 31** must be interpreted with
  caution because of **notification delays and the progressive consolidation of the data**."* Week 31 is the cohort
  week.
- **Contact tracing still well short.** Line 3981: 78.0% (31 Jul) → **80.1% (13 988/17 472, 1 Aug)** → **79.2%
  (14 466/18 276, 2 Aug)**, *"far below the 95% operational threshold"*. Detection is largely not contact-driven:
  WHO put contact-derived detection at 32.4% (5 July), INSP found **0 of 27** new Ituri confirmations on 12 July among
  listed contacts, Africa CDC records 15–20% cumulative linkage and that *"transmission is largely occurring outside
  known contact chains"*.

### 3.6 Composition of the cohort week, and the onset→report gap for cases

    fresh deaths / fresh cases in the cohort week = 246 / 540 = 0.456   (previous week 296/567 = 0.522)

Community-death share of confirmed deaths, from post-mortem swab counts (line 9806):
27 Jul *"16 of Ituri's 31 confirmed deaths of the day were community deaths confirmed by post-mortem swab"* = 51.6%;
1 Aug Ituri 34 swabs of which 17 in treatment centres ⇒ 50% community; 2 Aug 60 swabs of which 26 in treatment centres
⇒ 57% community. Take **0.55**. (The prior round used 0.64; more deaths are now occurring inside expanded treatment
capacity — line 9453: 335 confirmed patients in isolation on 2 Aug.)

    community deaths, ascertained post-mortem : 0.456 × 0.55 = 0.251
    in-facility deaths                       : 0.456 × 0.45 = 0.205
    living confirmed cases                   :               0.544

Weighted mean occurrence(onset)→national-report for **cases**:

    0.251 × 11.5 d  (community death: ~9 d onset→death + ~1 d to swab + 1.45 d lab)
  + 0.205 ×  8.0 d  (late admission, then confirmation)
  + 0.544 ×  7.0 d  (0.35 × 4 d contact-derived + 0.65 × 8.5 d late presenter)
  = 2.887 + 1.640 + 3.808 = **8.34 days**  ⇒ median ≈ 8.4 d (prior round 9.1 d; shortened by the corrected 1.45-d
    lab leg and the improved 24-h alert investigation)

For **deaths** the occurrence event (the death) *is* the ascertainment trigger for ~55% of them (post-mortem swab, then
1.45 d lab) and for the in-facility fraction confirmation is near-simultaneous, so the median is much shorter:
**≈ 4.6 d**. But the tail is heavier — 8.9% of this week's death increment was explicitly retrospective, North Kivu
attached nine earlier deaths on the anchor day alone, the mortality pyramid is only 58.1% complete, 45 previously
un-notified community deaths surfaced in a *single* Mongbwalu-area record review (line 2899), and deaths among
absconded confirmed cases keep accruing (four escapes on 1 Aug).

---

## 4. Delay PMF and the mapping to the reported quantities

### 4.1 Construction

For each metric I specify (i) a CDF `F(d)` of occurrence→national-report delay in **days**, among cases/deaths that are
*ever* reported, and (ii) `π`, the probability that a true case/death is *ever* reported. Cumulative completeness of the
cohort at a report cut-off is `π × Σ_d w_d F(days available to that cut-off)`.

Days available from each occurrence day to each weekly cut-off (cut-offs: 2 Aug = anchor, then +7 d):

| occurrence day | h=0 (2 Aug) | +1 (9 Aug) | +2 (16 Aug) | +3 (23 Aug) | +4 (30 Aug) |
|---|---|---|---|---|---|
| Mon 27 Jul | 6 | 13 | 20 | 27 | 34 |
| Tue 28 Jul | 5 | 12 | 19 | 26 | 33 |
| Wed 29 Jul | 4 | 11 | 18 | 25 | 32 |
| Thu 30 Jul | 3 | 10 | 17 | 24 | 31 |
| Fri 31 Jul | 2 | 9 | 16 | 23 | 30 |
| Sat 1 Aug | 1 | 8 | 15 | 22 | 29 |
| Sun 2 Aug | 0 | 7 | 14 | 21 | 28 |

**Within-week occurrence weights.** Fresh notifications were flat (0.952) while ascertainment improved (§3.3), so true
occurrences are taken as mildly growing: `w_d ∝ 1.015^i` (≈1.11/week; the prior round used 1.03^i ≈ 1.23/week).
Σ 1.015^i, i = 0…6 = 1 + 1.015 + 1.030225 + 1.045678 + 1.061364 + 1.077284 + 1.093443 = 7.322994, giving

    w = 0.13656, 0.13861, 0.14068, 0.14279, 0.14493, 0.14711, 0.14932   (Σ = 1.00000)

**`π`.** `π_cases = 0.72`, `π_deaths = 0.82` (prior round 0.70 / 0.80). Raised slightly because (i) the reported CFR
has **plateaued** — 32.1% (5 Jul) → 36.6% (12 Jul) → 39.9% (19 Jul) → 43.9% (25 Jul) → 44.1% → 44.3% → 44.0% → 44.1% →
44.2% → **44.9% (2 Aug)**, i.e. the steep climb that signalled a widening case-ascertainment gap has stopped;
(ii) Ituri positivity fell from ~36% to ~25% on larger volumes; (iii) 24-h alert investigation rose to 87.2% and
92.0%; (iv) North Kivu *"swabbed all 33 bodies notified"* (1 Aug) and *"swabbed and secured all 42 bodies notified"*
(2 Aug). Implied true CFR = 44.9% × 0.72/0.82 = **39.4%**, a defensible BDBV figure where 92.3% of investigated deaths
occurred in the community or before admission (WHO, 430 deaths to 5 July, line 16899). INSP's own reading — the high
lethality is *"compatible with late detection of cases and under-notification of less severe forms"* — is why
`π_deaths > π_cases`.

**Case CDF (DRC), median 8.4 d, thinner far tail than the prior round** (the 22 July integration discharged the case
aggregation backlog):
F(0)=.012 F(1)=.035 F(2)=.075 F(3)=.135 F(4)=.195 F(5)=.255 F(6)=.325 F(7)=.400 F(8)=.475 F(9)=.540 F(10)=.598
F(11)=.648 F(12)=.690 F(13)=.727 F(14)=.758 F(15)=.786 F(16)=.810 F(17)=.831 F(18)=.849 F(19)=.865 F(20)=.879
F(21)=.891 F(22)=.902 F(23)=.911 F(24)=.919 F(25)=.926 F(26)=.933 F(27)=.939 F(28)=.945 F(29)=.950 F(30)=.955
F(31)=.959 F(32)=.963 F(33)=.966 F(34)=.969.  (Median: .475 at 8 d, .540 at 9 d ⇒ 8 + .025/.065 = **8.4 d** ✓)

**Death CDF (DRC), median 4.6 d, heavier tail:**
F(0)=.038 F(1)=.125 F(2)=.240 F(3)=.352 F(4)=.455 F(5)=.525 F(6)=.583 F(7)=.630 F(8)=.669 F(9)=.702 F(10)=.730
F(11)=.754 F(12)=.775 F(13)=.793 F(14)=.809 F(15)=.823 F(16)=.835 F(17)=.846 F(18)=.856 F(19)=.865 F(20)=.873
F(21)=.880 F(22)=.887 F(23)=.893 F(24)=.899 F(25)=.905 F(26)=.910 F(27)=.915 F(28)=.920 F(29)=.925 F(30)=.929
F(31)=.933 F(32)=.937 F(33)=.940 F(34)=.943.  (Median: 4 + (.500−.455)/(.525−.455) = **4.64 d** ✓)

### 4.2 Worked arithmetic — DRC cases

Horizon 0, `F` at 6,5,4,3,2,1,0 = .325, .255, .195, .135, .075, .035, .012:

    0.13656(.325)=0.044382   0.13861(.255)=0.035346   0.14068(.195)=0.027433   0.14279(.135)=0.019277
    0.14493(.075)=0.010870   0.14711(.035)=0.005149   0.14932(.012)=0.001792
    Σ = 0.144249   × π 0.72 = 0.103859   ⇒ completeness 0.1039
    unreported_this_week = 1 − 0.104 = **0.896**

    +1  (days 13,12,11,10,9,8,7)  F = .727 .690 .648 .598 .540 .475 .400 → Σ = 0.579337 × .72 = 0.4171
    +2  (days 20…14)              F = .879 .865 .849 .831 .810 .786 .758 → Σ = 0.824235 × .72 = 0.5934
    +3  (days 27…21)              F = .939 .933 .926 .919 .911 .902 .891 → Σ = 0.916815 × .72 = 0.6601
    +4  (days 34…28)              F = .969 .966 .963 .959 .955 .950 .945 → Σ = 0.957905 × .72 = 0.6897

Incremental late-report fractions (successive differences of cumulative completeness):
**+1 0.313, +2 0.176, +3 0.067, +4 0.030** (Σ = 0.586). Residual at +4 = 0.896 − 0.586 = **0.310**
(= 1 − 0.6897 ✓), of which `1 − π = 0.280` is the permanent component and ~0.030 is still in the pipeline beyond four
weeks.

### 4.3 Worked arithmetic — DRC deaths

    h=0 (days 6…0)   F = .583 .525 .455 .352 .240 .125 .038 → Σ = 0.325501 × .82 = 0.2669  ⇒ unreported **0.733**
    +1  (days 13…7)  F = .793 .775 .754 .730 .702 .669 .630 → Σ = 0.720255 × .82 = 0.5906
    +2  (days 20…14) F = .899 .890 .880 .869 .856 .841 .809 → Σ = 0.843225 × .82 = 0.6914
    +3  (days 27…21) F = .915 .910 .905 .899 .893 .887 .880 → Σ = 0.898081 × .82 = 0.7364
    +4  (days 34…28) F = .943 .940 .937 .933 .929 .925 .920 → Σ = 0.932200 × .82 = 0.7644

Late: **+1 0.324, +2 0.101, +3 0.045, +4 0.028** (Σ = 0.498). Residual at +4 = 0.733 − 0.498 = **0.235**
(= 1 − 0.7644 ✓; 0.180 permanent + ~0.055 slow pipeline).

### 4.4 Why the headline is *smaller* for deaths but the tail *heavier* — the two are not in conflict

The horizon-0 truncation is much lower for deaths (0.733) than for cases (0.896) because for ~55% of confirmed deaths
the death itself is the ascertainment trigger (post-mortem swab + a 1.45-day lab leg), whereas a case's occurrence date
is symptom onset, ~8.4 days before it reaches the national count. But *relative to what is still missing*, death
attribution drags longer: at +4, 0.235/0.733 = **32%** of the deaths missing on day 0 are still missing, against
0.310/0.896 = **35%** for cases — and once the permanent floor is removed, 0.055 of the 0.235 death residual
(23%) is live pipeline against 0.030 of the 0.310 case residual (10%). That asymmetry is exactly what the in-repo
measurements show: this week's *only* retrospective additions were deaths (+11 on 27 Jul, +13 nationally / +14
provincially on 2 Aug; nine earlier North Kivu deaths attached on the anchor day), while cases took a net −4
correction; and the mortality pyramid is 58.1% complete against 76.4% for the onset curve.

---

## 5. Implied late counts (context only — NOT a count forecast)

**Cases.** With the weekly absolute delay PMF `q = (0.104, 0.313, 0.176, 0.067, 0.030, ~0.030 beyond)` and average
weekly growth over the last four weeks `g = (540/317)^(1/4) = 1.703^0.25 = 1.142`, the fraction of a cohort's eventual
reports that land inside the reporting week is

    Σ q_k g^−k = 0.104 + 0.313/1.142 + 0.176/1.304 + 0.067/1.489 + 0.030/1.700 + 0.030/1.942
               = 0.104 + 0.2741 + 0.1350 + 0.0450 + 0.0176 + 0.0154 = 0.5911

    N_cases(27 Jul – 2 Aug) ≈ 540 / 0.5911 ≈ **910**   (at g = 1.00 it is 540/0.720 = 750)
    ⇒ central **≈ 850**, plausible range 750–1 000

| DRC cases | fraction | ≈ count (N ≈ 850) |
|---|---|---|
| in this week's report | 0.104 | ~88 |
| late at +1 (w/e 9 Aug) | 0.313 | ~266 |
| late at +2 (w/e 16 Aug) | 0.176 | ~150 |
| late at +3 (w/e 23 Aug) | 0.067 | ~57 |
| late at +4 (w/e 30 Aug) | 0.030 | ~26 |
| **still missing after +4** | **0.310** | **~264** (~238 permanent + ~26 pipeline) |

Consistency check: on-time 88 + late reports of *earlier* cohorts 850 × (0.5911 − 0.104) = 414 ⇒ 502 notifications
expected to land in the week, against 540 observed — a 7% mismatch, within the noise of a single `g`.

**Deaths.** Direct convolution on the death stream with `g = (246/144)^(1/4) = 1.143`:
`Σ q_k g^−k = 0.267 + 0.324/1.143 + 0.101/1.306 + 0.045/1.494 + 0.028/1.707 + 0.056/1.951 = 0.7048`, and
`N_deaths ≈ 270/0.705 ≈ 383`. Cross-check via the ascertainment-corrected CFR: 39.4% applied to the previous week's
cohort (~900) gives ~355. Take **N_deaths ≈ 365 (range 340–400)**. Then on-time ~97; late +1 ~118, +2 ~37, +3 ~16,
+4 ~10 (~181 late in total); still missing after +4 ~86 (~66 permanent + ~20 pipeline).

**Note against the prior round.** Last week's file implied N_cases(20–26 Jul) ≈ 1 300. With the observed plateau
(fresh notifications 567 → 540), a higher `q0`, and `g` revised 1.23 → 1.14, that figure now looks ~20–30% high; the
present ~850 for 27 Jul – 2 Aug should not be read as a 35% fall in true incidence. Both count columns are
order-of-magnitude context, not forecasts.

---

## 6. Main uncertainties

1. **Occurrence-date convention remains the largest single driver.** These fractions are for an *occurrence*-week
   cohort (symptom onset for cases, date of death for deaths). If the cohort were instead defined by
   *notification/detection* date — what INSP actually tabulates day to day — horizon-0 truncation would collapse to the
   aggregation leg alone (this week ≈0.01–0.06 for cases, ≈0.09–0.15 for deaths). The lower 90% tails are deliberately
   stretched towards that reading (cases lo90 0.780, deaths lo90 0.600).
2. **Harmonisation is lumpy and this week was quiet.** 22 July released 272 cases and 174 deaths at once; 27 Jul – 2
   Aug released 24 deaths and *minus* four cases. Either the Ituri/North Kivu integration genuinely discharged the case
   backlog (the reading adopted) or a new one is silently accruing — the explicitly-pending Wanie-Rukula case, Tshopo's
   non-reporting of alerts on 31 Jul / 1 Aug / 2 Aug, and the 49→50→51 health-zone ledger drift argue for the latter.
   Hence the wide `+1`/`+2` case intervals (`+1` 90% CI 0.185–0.445).
3. **The flat fresh-notification stream is ambiguous.** 540 vs 567 could be a genuine plateau (positivity down from
   ~36% to ~25% on larger volumes, alert investigation up to 92.0%, treatment occupancy down from 72.4% to 65.7%) or
   fresh under-notification (alert volume down 1 641 → 1 157 → 1 265 with INSP itself saying the timeliness gain
   *"rests on a reduced alert volume"*; alert reporting from only 4 then 3 of 5 provinces; Ituri burial reporting from
   13 then 16 of 32 health zones). The two readings pull the horizon-0 estimate in opposite directions and are the main
   reason the 50% intervals are not narrower.
4. **`π` is inherited, not derived here.** 0.72 / 0.82 rest on the CFR-plateau argument plus the qualitative gap
   indicators (contact linkage 15–32%; 92.3% of deaths outside facilities; onset dates for only 76.4% and mortality
   pyramid for only 58.1%). They set most of the `+4` residual (0.280 of 0.310 for cases, 0.180 of 0.235 for deaths).
   **The `+4` residual is the bridge to the separately-estimated permanent undercount and should be reconciled against
   it, not read as an independent estimate of it** (see `reasoning/2026-07-28_underreporting.md` for that companion
   quantity).
5. **Geographic heterogeneity is averaged away, and the centre of gravity is moving.** Ituri's share of the day's
   confirmations fell from 88.8% (27 Jul) to 71.2% (30 Jul), 66.2% (31 Jul) and ~67% (1–2 Aug) while North Kivu more
   than doubled its alert flow in a day (731 vs 571) and Lubero became newly affected on 2 Aug. Ituri and North Kivu
   have short lab legs; Haut-Uélé (1 of 13 planned laboratories operational, no traveller data) and Tshopo (4 of 19
   points of entry, alerts unreported) carry a 3–4-week-plus drag. A national average understates the tail if the
   epidemic keeps shifting to the extension provinces.
6. **Data-quality drift in the repo series.** Three columns are mis-labelled or changed definition mid-series (§2e);
   report days are missing (12, 26, 28 June; 2, 16 July; **28 and 29 July**, whose notifications are absorbed into the
   30 July cumulative); the 30 July report's narrative (77) and table (73) disagree; the 1 August provincial table
   totals 50 health zones against a stated 49; North Kivu's 2 August reclassification list (+6, −1 cases) does not
   sum to its own net (−4). Weekly increments from cumulative differences inherit all of it.
7. **Uganda's exclusion is a status judgement, not a completeness estimate.** Should a new Ugandan case be confirmed,
   the reporting-delay profile in §7 applies; but with the outbreak formally over, zero contacts under follow-up, zero
   admissions and a frozen dashboard, no occurrence cohort exists for 27 Jul – 2 Aug to assess.

---

## 7. Uganda — conditional profile, deliberately NOT in the CSV

Recorded for continuity with the prior round and for use only if a new introduction is confirmed. Basis: one measured
onset→report gap (the 21/22 June truck driver — symptoms 15 June, entered Uganda 19 June, isolated 20 June, reported
21 June ⇒ **6 days**); index case admitted Kampala 11 May, died 15 May, confirmed 15–16 May (detected only at death);
four operational laboratories including mobile units at Bwera (Kasese) and Arua City, backed by CERSL Wandegeya and
UVRI Entebbe, on *"an integrated national sample-transport network with a turnaround time of under 24 hours"*; 2 482
persons tested for 20 cases (0.8% positivity). Offsetting these: the outbreak is declared over, 0 contacts under
follow-up, 0 admissions, and the MoH dashboard is frozen (`"Updated 7 days ago"` on a 2026-07-28 render; 21 July and
28 July snapshots identical), so first detection of a re-introduction would likely again be at or after death.
Effective cut-off taken as 1 August via the Africa CDC continental briefs (which would carry any new Ugandan case),
uniform within-week weights, `π_cases = 0.84`, `π_deaths = 0.88`, case median 7.4 d, death median 4.5 d:

| metric | h=0 | +1 | +2 | +3 | +4 | still @ +4 |
|---|---|---|---|---|---|---|
| cases (unreported / late) | 0.881 | 0.373 | 0.196 | 0.078 | 0.035 | 0.199 |
| deaths (unreported / late) | 0.770 | 0.407 | 0.127 | 0.052 | 0.027 | 0.157 |

Implied late counts: **≈ 0 for both metrics**, because the cohort is ≈ 0.

---

## 8. Self-check

- 18 rows; header matches the specified schema exactly; one country (DRC) × 2 metrics × 9 quantities.
- Every fraction ∈ (0, 1); no 0.000 or 1.000.
- Ordering `lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90` on all 18 rows.
- Cases: Σ late = 0.313 + 0.176 + 0.067 + 0.030 = 0.586; 0.896 − 0.586 = 0.310 = `still_+4` ✓.
  `still` = 0.583 / 0.407 / 0.340 / 0.310 = 0.896 − cumulative late (0.313 / 0.489 / 0.556 / 0.586) ✓, non-increasing ✓.
- Deaths: Σ late = 0.324 + 0.101 + 0.045 + 0.028 = 0.498; 0.733 − 0.498 = 0.235 = `still_+4` ✓.
  `still` = 0.409 / 0.308 / 0.263 / 0.235 = 0.733 − cumulative late (0.324 / 0.425 / 0.470 / 0.498) ✓, non-increasing ✓.
- Horizon week-endings 2026-08-09 / 16 / 23 / 30 = `current_week_ending` + 7/14/21/28 d ✓.
- Every figure above traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/uganda/*`,
  `data/spread-summaries/spread_summary.json` or `data/context-summaries/context_summary.json`, with line references
  in §1 and §3. No remembered or externally-sourced delay distribution was used.
