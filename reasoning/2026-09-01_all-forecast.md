# 2026 Bundibugyo (BDBV) outbreak — combined forecast set, forecast_date 2026-09-01

One coherent pass covering reported case & death numbers, turning points/regimes, cross-border
spillover, present-state underreporting and recent-week late reporting. Repository data only; no
internet, no code execution; every figure below traces to a file listed in §1 and every parameter is
derived by hand with the arithmetic shown. The companion `reasoning/2026-08-25_all-forecast.md` was
read as a prior and is **scored** against the realised data (§3.3), not copied.

**Headline change this round.** Epidemiological week 35 (24–30 August) is the **first fully-reported
week since the peak** — all seven days are covered by INSP reports N°102–N°108 — and it confirms the
turn: weekly reported confirmed cases **640 (wk 33) → 563 (wk 34) → 516 (wk 35)**, a second
consecutive fall, with the decline corroborated by laboratory data (test **volume up 8.6%**, test
**positivity down from 17.9% to 14.4%** on matched six-day windows). Last round's central judgement —
*a high plateau tilting into a slow decline* — is **upgraded to an established, moderate decline**
(Rt proxy 0.79–0.92, all windows below 1). It is not upgraded further because the periphery is still
being seeded by unexplained community deaths (three newly affected health zones in the week), North
Kivu's isolation capacity is over-run (128.2%), Haut-Uélé is flat and largely unmeasured, and the
death-side data backlog has grown from 206 to **329** unallocated Ituri treatment-centre deaths.

## 1. Sources actually read

| File | Used for |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative confirmed cases/deaths/recoveries/isolation, 2026-05-14 → **2026-08-30**. New rows this round: 08-23 **2 680 / · / 1 215**, 08-24 **5 656 / 2 715 / 1 245** (isolation 792), 08-25 **5 713 / 2 755 / 1 269** (770), 08-26 **5 794 / 2 786 / 1 293** (843), 08-27 **2 824 / · / 1 318**, 08-28 **5 945 / 2 862 / 1 327** (896), 08-29 **2 911 / · / 1 366**, 08-30 **39 / · / 6 100** — four of the eight column-shifted (repaired in §2.1) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance. GitHub series `latest_date 2026-08-28, latest_value 5 945 cases / 2 862 deaths / 1 327 recoveries / 896 isolation`. `insp_fallback` for **2026-08-30** (INSP SitRep **N°108**, `sitrep-n108-mvebdb-30-08-2026`, `SitRep_MVEBDB_108_30_08_2026.pdf`) with `grid_indicators_found` = *cases, recoveries only* and values **39 / 6 100**; `insp_gap_fallbacks` for **08-29** (N°107, 2 911 / 1 366), **08-27** (N°105, 2 824 / 1 318), **08-23** (N°101, 2 680 / 1 215), plus the earlier faults at 08-21, 08-18, 08-16, 08-12/13/14, 08-06 and 08-05. Column-assignment faults confirmed from the metadata itself and resolved in §2.1 |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 755-763, status **active**, last confirmed case **2026-08-30**) carrying the verbatim INSP N°101–N°108 daily narrative used throughout; **Uganda country record (l. 3429-3437, status `ended`, last confirmed case 2026-06-21, outbreak declared over 28 July 2026)**; province records Ituri (1519-1526, **08-30**), North Kivu (4698-4705, **08-30**), Haut-Uélé (12829-12837, **08-30**), Bas Uélé (14946-14954, **08-30**), Tshopo (13235-13240, **08-27**), South Kivu (7243-7249, `ended`, 05-29); health-zone records incl. the three **new** zones **Ganga (15117-15125, Bas Uélé, first case 24 Aug, second 30 Aug)**, **Biena (15144-15152, North Kivu, 26 Aug)** and **Manguredjipa (15171-, North Kivu, 26 Aug)**, plus **Aru (7784-7792, reactivated 28 Aug after 19 silent days)**, Mutwanga (15085-15091, 08-21), Ariwara (13480-13486, 08-17), Mahagi (13824-13830, 07-27), Tchomia (10723-10728, 08-29), Beni (8566-8571, 08-30), Butembo (5130-5135, 08-30), Katwa (5618-5623, 08-30), Bunia (3182-3187, 08-30), Nizi (6547-6552, 08-30), Mongbwalu (2056-2061, 08-30), Rwampara (2609-2614, 08-30), Komanda (9273-9278, 08-30), Bambu (6099-6102, 08-30), Isiro (14323-14328, 08-29), Kyondo (8218-8223, 08-21) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily cumulative confirmed cases, 2026-05-15 → **2026-07-28**, flat at **20 since 2026-06-21**. **No new rows this round** (45 consecutive zero days by the anchor date) |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda snapshots 2026-07-21 and 2026-07-28: 20 confirmed, 2 deaths, 18 recoveries, **0 current admissions, 0 active contacts**, 831 listed / 821 completed, 15 imported + 5 local, **3 525 persons tested**, 5 465 travellers screened |
| `data/context-summaries/context_summary.json` | Laboratory/positivity record (l. 7206-7210, daily sample counts and positivity, latest entry **25 Aug**); alert & contact-follow-up record (4817-4821, national daily rates and alert volumes through **30 Aug**); data-provisionality/harmonisation record (4093-4097, unallocated-death series through **30 Aug**, Africa CDC provenance inconsistencies for 25–28 Aug); isolation/bed record (11449-11453, through **30 Aug**); points-of-entry record (5361-5365, through **30 Aug**); safe-burial / post-mortem-swab records (11943-11947, 13076-13080, through **30 Aug**); regional-readiness record (5619-5623, latest WHO update **16 Aug**, incl. the 14–15 Aug Bangui meeting); epidemic-trajectory / risk-assessment record (18189-18193, WHO's 16 Aug "not yet entered a clear declining phase" and its 21-day decomposition); provincial reporting-gap records (21111, 21985, 23305, 23585, 23731); psychosocial-coverage record (19812, through **30 Aug**) |
| `data/npi-summaries/npi_summary.json` | Alert record (l. 618, daily national alert counts through **30 Aug**); contact-tracing record (1400, daily national/provincial follow-up through **30 Aug**, incl. the "≈8 contacts listed per confirmed case against a target of 40–60" statement); **provincial laboratory record (2676, daily Ituri and North Kivu samples analysed and positives, 16 Aug → 30 Aug)** — the key artifact-separation evidence; safe-burial record (2063, through 30 Aug); isolation/saturation record (3652, through 30 Aug); points-of-entry traveller volumes (5841, through **30 Aug**) |
| `data/pharma-summaries/pharma_summary.json` | PARTNERS trial record (l. 4056): **60 participants on 5 August** (40 at CTE CME, 20 at CTE Elikya), MBP134 + remdesivir **therapeutics** only; EBO-PEP (ALIMA) in follow-up with 22 participants; INSP reports **no vaccination data at all**; bed-capacity record (992) giving Ituri's daily census 23–30 Aug |
| `data/spread-summaries/screened_reports.json` | Report inventory (l. 1085-1161): INSP dailies to **2026-08-30** (screened 2026-09-01), Africa CDC briefs to **2026-08-28** (screened 09-01), latest **AfroWHO weekly = 2026-08-16** (screened 08-19) — i.e. **no WHO consolidation for weeks 34 or 35** |
| `forecasts/all/*/2026-08-25.csv`, `reasoning/2026-08-25_all-forecast.md` | Prior round: schema, row structure, and calibration scoring in §3.3 |

## 2. Shared frame (identical across every CSV that carries the column)

* `forecast_date` = **2026-09-01** (run context; no clock available). A Tuesday.
* **Affected set = {DRC} only.** The brief names "DRC and Uganda", but the repository is unambiguous
  and, under the data-discipline rule (WHO / national MoH outranks any aggregator), Uganda has **no
  active or ongoing transmission and no contained-but-not-closed chain**: country record
  `status: ended`, last confirmed case **2026-06-21**, last patient discharged 16 July, **all 831
  identified contacts completed 21-day follow-up with none under active monitoring**, Ministry of
  Health **declared the outbreak over on 28 July 2026**, WHO's 2 August weekly records the **full 42
  days elapsed**, Africa CDC retains Uganda "only as historical continental totals … excluded from DRC
  operational indicators", and the Uganda CSVs have received **no new row since 28 July** (cumulative
  cases flat at 20 for 70 days by the anchor date). Uganda's risk is therefore carried in exactly one
  place — `spread`, as the **highest-probability neighbour** (§5) — so its re-introduction hazard is
  counted once, not twice. France (`ended`, imported responder) and Germany (medevacked aid worker)
  stay excluded as medevac-only. If a Ugandan re-introduction is confirmed later, Uganda moves into
  the affected set and out of the neighbour set in the same pass.
* `anchor_date` = **2026-08-30**; DRC anchor **6 100 cumulative confirmed cases, 2 950 confirmed
  deaths** (crude CFR 2 950/6 100 = **48.36%**, INSP's stated 48.4% ✓), **60 of 151 health zones
  (39.7%)** and 246 of 3 104 health areas (7.9%) across six provinces (Ituri 28/36, North Kivu 15/34,
  Haut-Uélé 6/13, Tshopo 7/23, South Kivu 1/34, Bas Uélé 3/11).
* **The anchor is itself a Sunday**, so this round's horizons are clean 7-day weeks (last round's +1
  leg spanned 8 days).

  ### 2.1 In-repo reconciliation of the column-shifted rows (item by item)

  The metadata's `grid_indicators_found` lists show exactly which columns the extractor believed it
  had found; for the faulty rows it found only *two* indicators and mis-assigned them. Each row is
  repaired against (a) monotonicity of the surrounding cumulative series, (b) the INSP narrative
  reproduced verbatim in `spread_summary.json` (national MoH ⇒ most authoritative), and (c) INSP's
  published case-fatality ratio, which pins the cases:deaths pair uniquely.

  | Row | CSV as written | Repaired | Evidence |
  |---|---|---|---|
  | **08-23** | cases **2 680**, recov **1 215** | **deaths 2 680**, recoveries 1 215 ✓, **cases 5 584** from N°101 | 2 642 < 2 680 < 2 715 ✓; 2 642 + 38 (16 community + 22 CTE deaths) = 2 680 ✓; 1 200 < 1 215 < 1 245 ✓; 2 680/5 584 = **47.99%** = INSP's 48.0% ✓ |
  | **08-24** | 5 656 / 2 715 / 1 245 | unchanged | 2 715/5 656 = 48.00% ✓ |
  | **08-25** | 5 713 / **2 755** / 1 269 | cases 5 713 ✓, **deaths 2 744** per N°103 | N°103's components 11 community + 18 CTE = 29; 2 715 + 29 = **2 744**; and 2 744 + 42 (N°104) = **2 786**, the value both sources give for 08-26. 2 755 breaks that chain. *No effect on the anchor or on any weekly aggregate, which are pinned by the 08-23 and 08-30 endpoints.* |
  | **08-26** | 5 794 / 2 786 / 1 293 | unchanged | 2 786/5 794 = 48.09% = INSP's 48.1% ✓ |
  | **08-27** | cases **2 824**, recov **1 318** | **deaths 2 824**, recoveries 1 318 ✓, **cases 5 863** from N°105 | 2 786 + 38 (23 + 15) = 2 824 ✓; 2 824/5 863 = **48.17%** = INSP's 48.2% ✓ |
  | **08-28** | 5 945 / 2 862 / 1 327 | unchanged | 2 824 + 38 (24 + 14) = 2 862 ✓ |
  | **08-29** | cases **2 911**, recov **1 366** | **deaths 2 911**, recoveries 1 366 ✓, **cases 6 041** from N°107 | 2 862 + 49 (41 + 8) = 2 911 ✓; 1 327 < 1 366 ✓ |
  | **08-30** | cases **39**, recov **6 100** | **cases 6 100**, **deaths 2 950** from N°108; the "39" is the **day's new confirmed deaths**, not a cumulative | 6 100 cannot be recoveries (1 366 on 08-29) and is monotone after 6 041 ✓; **19 community + 20 CTE = 39** and 2 911 + 39 = **2 950** = INSP's stated cumulative ✓; 2 950/6 100 = **48.36%** = INSP's published **48.4%** ✓ |

  **Rule applied throughout:** where the aggregator's assignment breaks monotonicity of a cumulative
  series, the value is re-assigned to the column in which it *is* monotone, and the assignment is then
  confirmed against INSP's published CFR. All four repairs close to within 0.05 percentage point.
  The figures **not present anywhere in the CSV** are the cumulative case counts for 08-23 (5 584),
  08-27 (5 863) and 08-29 (6 041), taken from INSP N°101/N°105/N°107 via `spread_summary.json`; the
  anchor case count (6 100) *is* in the CSV, merely in the wrong column.

* Reporting week ends **Sunday**, re-verified: the AfroWHO weekly series runs 05-24, 05-31, 06-07,
  06-14, 06-21, 06-28, 07-05, 07-12, 07-19, 07-26, 08-02, 08-16 (all Sundays, 7 days apart), and
  2026-08-30 — the anchor — is itself a Sunday (08-25 was a Tuesday, per the prior round's frame;
  25→26 Wed, 27 Thu, 28 Fri, 29 Sat, **30 Sun** ✓).
* Horizons = the next four Sunday week-endings on/after 2026-09-01, `days_from_anchor` counted from
  08-30: **+1 2026-09-06 (7 d), +2 2026-09-13 (14 d), +3 2026-09-20 (21 d), +4 2026-09-27 (28 d)**.
  `+0` = `anchor_date`, so cumulative = anchor + running sum of the "new" legs. All four legs span
  exactly 7 days (7 + 7 + 7 + 7 = 28 ✓).
* `current_week_ending` = **2026-08-30** (epidemiological week 35, 24–30 August) — the most recent
  reporting week, and this round it is **fully covered**: INSP N°102 (24 Aug) through N°108 (30 Aug),
  all seven days, screened 2026-08-26 → 2026-09-01. This is the first round since the peak with no
  missing report day, and it is the single largest driver of the fall in `unreported_this_week` (§7).
* Neighbour set (10) = the mandated 9 + Uganda (Uganda re-enters because the affected set is DRC
  alone): **Uganda, South Sudan, Rwanda, Central African Republic, Burundi, Kenya, Republic of the
  Congo, Tanzania, Zambia, Angola**, plus `ANY_NEIGHBOUR`. `source_countries` = `DRC`.

## 3. Numbers (`forecasts/all/numbers/2026-09-01.csv`)

### 3.1 Weekly (Sunday) series rebuilt from the repaired daily file + INSP narrative

| Week ending | ISO wk | Cum. cases | Cum. deaths | New cases | New deaths | deaths/cases |
|---|---|---|---|---|---|---|
| 07-05 | 27 | 1 624 | 521 | 317 | 144 | 0.454 |
| 07-12 | 28 | 1 963 | 719 | 339 | 198 | 0.584 |
| 07-19 | 29 | 2 423 | 967 | 460 | 248 | 0.539 |
| 07-26 | 30 | 3 262 | 1 437 | 839 (clean 567) | 470 (clean 296) | 0.522 |
| 08-02 | 31 | 3 802 | 1 707 | 540 | 270 | 0.500 |
| 08-09 | 32 | 4 381 | 2 011 | 579 | 304 | 0.525 |
| 08-16 | 33 | 5 021 | 2 378 | **640** | 367 | 0.573 |
| 08-23 | 34 | 5 584 | 2 680 | **563** | 302 | 0.536 |
| **08-30** | **35** | **6 100** | **2 950** | **516** | **270** | **0.523** |

**Week 34 closes exactly.** Daily notified confirmations 17–23 Aug: 84, 103, 81, 85, 83, 55, **70** =
**561**; cumulative difference 5 584 − 5 021 = **563**; the 2-case gap is exactly the two documented
retrospective additions (Tshopo 19 Aug, Haut-Uélé 22 Aug) ✓. Deaths 42, 56, 40, 41, 49, 36, **38** =
**302** = 2 680 − 2 378 ✓ exactly. Last round nowcast week 34 at 572 cases / 312 deaths against the
realised **563 / 302** — errors of **−1.6%** and **−3.2%**.

**Week 35 closes exactly, with zero backfill.** Daily notified 24–30 Aug: **72, 57, 81, 69, 82, 96,
59 = 516**, and the cumulative difference 6 100 − 5 584 = **516** ✓ — i.e. **no retrospective case
additions at all** this week (against +2 in week 34, +3 in the ten days to 22 Aug, and the July
episodes of +272 and +77). Deaths 35, 29, 42, 38, 38, 49, 39 = **270** = 2 950 − 2 680 ✓ exactly
(each day's figure being the sum of its community deaths confirmed by swab and its intra-CTE deaths:
18+17, 11+18, 35+7, 23+15, 24+14, 41+8, 19+20).

Provincial decomposition of the two most recent weeks, from the daily province splits in N°095–N°108:

| Province | wk 33 | wk 34 | wk 35 | wk34→35 |
|---|---|---|---|---|
| Ituri | 496 | **398** (52+82+56+63+62+35+48) | **361** (61+34+52+43+66+61+44) | **−9.3%** |
| North Kivu | 112 | **121** (26+12+18+17+18+16+14) | **108** (7+18+22+13+12+28+8) | **−10.7%** |
| Haut-Uélé | 28 | **41** (6+8+7+5+3+4+8) | **41** (3+5+5+11+4+7+6) | **0.0%** |
| Tshopo | ~1 | 1 | **4** (2 on 26 Aug, 2 on 27 Aug) | re-activated |
| Bas Uélé | 0 | 1 | **2** (Ganga 24 Aug, Ganga 30 Aug) | +1 |
| **Total** | **640** | **563** | **516** | **−8.3%** |

Components sum to 361 + 108 + 41 + 4 + 2 = **516** ✓ exactly.

### 3.2 Artifact separation — the fall is not a testing artifact

**The decisive evidence is the provincial laboratory series** (`npi_summary.json` l. 2676), which
gives samples analysed and positives for Ituri and North Kivu every day 16–30 August. Matched
six-day windows (the two provinces are 91% of the epidemic):

* **Week 34, 17–22 Aug.** Ituri 287+307+265+344+389+173 = **1 765 samples**, 52+82+56+63+62+35 =
  **350 positives** (**19.8%**). North Kivu 192+101+127+117+114+140 = **791 samples**,
  26+12+18+17+18+16 = **107 positives** (**13.5%**). Pooled **2 556 samples, 457 positives = 17.9%**.
* **Week 35, 25–30 Aug.** Ituri 231+152+292+358+342+311 = **1 686 samples**, 34+52+43+66+61+44 =
  **300 positives** (**17.8%**). North Kivu 178+185+185+185+157+199 = **1 089 samples**,
  18+22+13+12+28+8 = **101 positives** (**9.3%**). Pooled **2 775 samples, 401 positives = 14.4%**.

So **testing volume rose 8.6%** (2 556 → 2 775) while **positivity fell 19.6%** (17.9% → 14.4%) and
confirmations fell 12.3%. Counts = volume × positivity; with volume *rising*, the whole of the fall
is carried by positivity, which is a transmission-intensity signal, not a measurement one. North Kivu
is the sharpest case: **+37.7% samples at a 31% lower yield**. Every daily positive count matches the
day's notified confirmations exactly (e.g. Ituri 44 positives = Ituri's 44 cases on 30 Aug), so the
two series are the same object measured two ways.

**Second corroboration — the surveillance funnel is not shrinking.** National alerts recorded: 2 371
(25 Aug), 2 026 (26), 2 033 (27), 2 025 (28), 1 830 (29), 1 628 (30) — against a then-record 1 840 on
18 August. Contacts under follow-up: 24 106 (24 Aug), 21 959 (25), 26 850 (26), 28 372 (27), 25 015
(28), 22 463 (29), 24 330 (30) — the denominators are *larger* than week 34's. National contact
follow-up 80.9 / 84.6 / 82.3 / 87.3 / 84.4 / 82.4 / **86.3%**, with Ituri reaching **89.4%** and
Tshopo 100% on 30 August. Point-of-entry traveller volumes 261 402 (26 Aug) → 254 483 (30 Aug) at
97.5–98.2% screening. A shrinking count on an expanding surveillance base is a real decline.

**Countervailing (why the decline is graded moderate, not steep).**
* **Geographic expansion has not stopped, and the frontier is being found at death.** Three newly
  affected health zones this week: **Ganga (Bas Uélé, 24 Aug)**, **Biena and Manguredjipa (both North
  Kivu, 26 Aug)** — taking the country from 57 to **60 of 151**. All three index cases were
  **community deaths confirmed by post-mortem swab with no stated route of introduction**, and
  Ganga's second case (30 Aug) was another post-mortem swab (zone CFR 100.0%).
* **A third of all confirmations are post-mortem community detections**: 171 of the week's 516 new
  cases (**33.1%**) were community deaths confirmed by swab, up from 171/563 = 30.4% in week 34; the
  community share of confirmed deaths rose **56.6% → 63.3%**.
* **Clinical load is flat-to-up.** Ituri's census 555 (23 Aug), 522, 488, 549, 522, 552, 550, **524**
  (30 Aug) on 978 beds — flat. **North Kivu is over-run: 94.2% (194/206) on 25 Aug → 103.9%
  (214/206) → 105.5% (232/220) → 107.3% (236/220) → 128.2% (282/220) on 30 August**, with
  suspected-case capacity exceeded. National isolation census 792 → 770 → 843 → 896 (28 Aug), above
  week 34's 730–837.
* **Whole provinces still fail to report.** Haut-Uélé transmitted **no alert or contact-follow-up
  data at all on 25, 26, 28 and 30 August** and is marked 'not available' throughout the national
  alert table on those days; **11 Ituri health zones did not transmit contact-follow-up data on
  24 August** (six the day before); Bas-Uélé's point-of-entry completeness ran 22–55% and Haut-Uélé's
  **collapsed to 36% (4 of 11 reports) on 30 August** with six points of control transmitting nothing.
* **WHO has published nothing since data of 16 August**, when it judged the outbreak "has not yet
  entered a clear declining phase" and its interventions "not yet achieving sufficient speed,
  coverage or intensity to interrupt transmission". No newer WHO assessment exists in the repository
  to confirm or contradict the turn.

### 3.3 Scoring the prior round

`forecasts/all/numbers/2026-08-25.csv` gave, for the 23–30 August leg: cases new median **655**
(50% 570–753, 90% 445–917) and cumulative median **6 169** (50% 6 090–6 254); deaths new **357**
(50% 274–452) and cumulative **2 999** (50% 2 945–3 060). Realised: cases new **586** (= 70 on 23 Aug
+ 516 in week 35), cumulative **6 100**; deaths new **308**, cumulative **2 950**.
All four fall **inside the 50% band, all four below the median** — cumulative errors of only
**−1.1%** (cases) and **−1.6%** (deaths), but weekly-leg errors of **−10.5%** and **−13.7%**.
That is the **third consecutive round in which the realised weekly leg landed below the median**,
so the growth term is cut again this round: the adopted path declines at 4–8%/week rather than
holding flat at +1 as last round did.

### 3.4 Growth, halving time, Rt proxy

With W(0) = **516** (week 35, complete — no gross-up needed, unlike the last two rounds):
* 1-week: 516/563 = **0.91652/week** → r = ln(0.91652)/7 = (−0.087161)/7 = **−0.012452/day**;
  halving time 0.6931/0.012452 = **55.7 d**.
* 2-week (against week 33's 640): (516/640)^(1/2) = (0.80625)^0.5 = **0.89791/week** →
  r = ln(0.89791)/7 = (−0.107672)/7 = **−0.015382/day**; halving time **45.1 d**.
* 3-week (against week 32's 579): (516/579)^(1/3) = (0.891192)^(1/3) = **0.96233/week** →
  r = ln(0.96233)/7 = (−0.038397)/7 = **−0.005485/day**.
* Rt proxy (Wallinga–Lipsitch, gamma generation interval mean 15 d, sd 9 d ⇒ shape k = (15/9)² =
  2.7778, scale θ = 81/15 = 5.4; Rt = (1 + rθ)^k):
  * r = −0.012452 → (1 − 0.067241)^2.7778 = exp(2.7778 × ln 0.932759) = exp(−0.193344) = **0.82**
  * r = −0.015382 → (1 − 0.083063)^2.7778 = exp(−0.240927) = **0.79**
  * r = −0.005485 → (1 − 0.029619)^2.7778 = exp(−0.083522) = **0.92**
  **Rt proxy 0.79–0.92 — every window below 1**, against 0.78–1.04 last round (straddling 1) and
  1.11–1.29 the round before. On the reported series this is now an established decline.

### 3.5 Central path — component model

| Component | wk 34 | wk 35 | ×wk36 | ×wk37 | ×wk38 | ×wk39 | wk36–39 |
|---|---|---|---|---|---|---|---|
| Ituri | 398 | **361** | 0.93 | 0.92 | 0.91 | 0.90 | 336, 309, 281, 253 |
| North Kivu | 121 | **108** | 1.00 | 0.98 | 0.96 | 0.94 | 108, 106, 102, 96 |
| Haut-Uélé | 41 | **41** | 1.00 | 0.98 | 0.95 | 0.92 | 41, 40, 39, 38 |
| Tshopo + Bas Uélé | 2 | **6** | — | — | — | — | 6, 6, 5, 5 |
| **Total** | **563** | **516** | | | | | **491, 461, 427, 392** |

Multiplier justification.
**Ituri down 7–10%/week**: −9.3% on the week, positivity 19.8% → 17.8% on flat volume (294 → 281
samples/day), contact follow-up up to **89.4%**, **454 spare beds** (524 of 978). But Nizi still
notified 10 cases on 30 August and Bunia 5, the province carries **329 unallocated treatment-centre
deaths**, 11 of its health zones went silent on contact reporting on 24 August, psychosocial coverage
reached only 5–6 of the 11 notifying zones (45–56%), only **1 of 11 strategic points of entry**
functions without interruption, and 27 ambulances were without fuel across six health zones on
30 August — so the decline is capped at a gentle slope.
**North Kivu flat then easing**: confirmations −10.7% and positivity 13.5% → **9.3%** on **38% more
samples** — the clearest improvement of the week — but two newly affected health zones (Biena,
Manguredjipa) seeded by unexplained community deaths take it to **15 of 34**, its isolation is at
**128.2%** with suspected-case capacity exceeded, and its CFR of **67.7%** (836 cases / 566 deaths)
signals detection that is still very late. Held flat at +1 and eased slowly thereafter.
**Haut-Uélé flat then easing**: 41 → 41, 6 of 13 zones, Pawa notified 5 of the province's 6 cases on
30 August; but its follow-up ran 57.4–78.6%, it transmitted no alert/contact data on four days of the
week, its point-of-entry completeness fell to 36%, six of its points of control transmitted nothing,
and only 1 of 13 planned laboratories is operational — the level is real *and* under-measured, so no
decline is assumed until +2.
**Tshopo + Bas Uélé**: 6 this week against 2 last week (Tshopo re-activated on 26–27 August after ten
quiet days; Ganga became Bas Uélé's third zone on 24 August and recorded a second case on 30 August).
Held at a small floor of 5–6/week for continued periphery seeding.

**Retrospective backfill allowance +5/week.** Week 35 recorded **zero** retrospective additions and
week 34 only two, so the observed trickle is ≈1/week; the allowance is set at +5 to carry expected
catch-up from the eleven silent Ituri health zones of 24 August and Haut-Uélé's four no-data days.
The residual possibility of a July-scale batch event (+272) is carried in the upper 90% leg, not in
the median.

⇒ weekly path 496, 466, 432, 397. Top-down cross-check from W(0) = 516 at ×0.95, ×0.94, ×0.93, ×0.92:
490, 461, 429, 395. The two converge within 1%.
**Adopted weekly medians: 495, 465, 430, 395.**

Weekly-equivalent ratios against the current 516: 495/516 = **0.960**, 465/516 = **0.901**,
430/516 = **0.833**, 395/516 = **0.766** — a 4%, 10%, 17% and 23% cumulative decline.
Daily-rate check: 70.7, 66.4, 61.4, 56.4 cases/day against the current 73.7/day.
Note this path is *shallower* than naive extrapolation of the observed decline (516 × 0.9165⁴ = 364,
or × 0.8979⁴ = 336 on the two-week rate): the median deliberately assumes the decline **decelerates**,
because Haut-Uélé is flat, North Kivu's silent expansion continues, and this outbreak has re-
accelerated repeatedly. §4 gives that asymmetry its probability weight.

Cumulative cases: 6 100 + 495 = **6 595**; + 465 = **7 060**; + 430 = **7 490**; + 395 = **7 885**.

### 3.6 Deaths (data-estimated CFR, lagging cases)

Weekly deaths ÷ weekly new cases: 0.584 (wk 28), 0.539 (29), 0.522 clean (30), 0.500 (31), 0.525
(32), **0.573** (33), **0.536** (34), **0.523** (35) — easing for two weeks.
Cumulative CFR: 44.9% (2 Aug) → 45.9% (9 Aug) → 47.4% (16 Aug) → **48.0%** (23 Aug) → **48.4%**
(30 Aug); weekly increments **+1.0, +1.5, +0.6, +0.4** points — decelerating.
Known-outcome CFR = 2 950/(2 950 + 1 366) = 2 950/4 316 = **68.4%** (recoveries as of 29 Aug).
Provincial spread at the anchor: **Ituri 2 274/5 016 = 45.3%**, **North Kivu 566/836 = 67.7%**,
**Haut-Uélé 97/222 = 43.7%** — a 24-point gap that INSP reads as very late detection in North Kivu.

**Path adopted: 0.528, 0.526, 0.523, 0.520** — essentially flat with a marginal easing.
*Downward pressure:* the observed two-week easing (0.573 → 0.536 → 0.523); Ituri's 454 spare beds and
89.4% follow-up should shorten presentation delay; Haut-Uélé's census fell 79 (25 Aug) → 70 (28) →
44 (29).
*Upward pressure:* North Kivu's 67.7% lethality with a stable 21% share of national cases
(108/516); the **329 unallocated Ituri treatment-centre deaths** (206 on 20 Aug → 280 → 314 on
29 Aug → **329** on 30 Aug, i.e. **+123 in ten days**) which must eventually attach; post-mortem swab
coverage of Ituri death alerts **falling all week** (71/86 = 82.6% on 25 Aug, 65/87 = 74.7% on 26,
66/98 = 67.3% on 27, **48/83 = 57.8%** on 30 Aug with nine technical failures).

New deaths: 495 × 0.528 = **261**; 465 × 0.526 = **245**; 430 × 0.523 = **225**; 395 × 0.520 = **205**.
Cumulative **3 211, 3 456, 3 681, 3 886**; cumulative CFR 3 211/6 595 = **48.69%** →
3 456/7 060 = **48.95%** → 3 681/7 490 = **49.15%** → 3 886/7 885 = **49.28%** — increments **+0.33,
+0.26, +0.20, +0.13** points, a decelerating continuation of the observed +1.0/+1.5/+0.6/+0.4. The
rise is arithmetically forced: the weekly ratio (0.520–0.528) sits above the cumulative CFR (0.484)
and therefore drags it upward. §6's ascertainment pair reproduces the same number independently.

### 3.7 Intervals

Bands are placed on the cumulative **increment**, so every cumulative quantile is ≥ the anchor and
monotone in horizon. Relative to last round they are **narrower at +1** — the current week is fully
reported (no missing day, no demonstrably truncated day), the direction is corroborated by two
independent laboratory series, and Africa CDC provides a second source through 28 August — and of
similar width from +2, where the periphery's unmeasured chains dominate.

Increment multipliers — cases 90%: [0.70, 1.36], [0.62, 1.50], [0.55, 1.62], [0.48, 1.74];
50%: [0.89, 1.12], [0.84, 1.18], [0.80, 1.23], [0.76, 1.28].
Worked example at +4, where the median case increment is **1 785**:
lo90 = 6 100 + 0.48 × 1 785 = 6 100 + 857 = **6 957**; lo50 = 6 100 + 0.76 × 1 785 = **7 457**;
hi50 = 6 100 + 1.28 × 1 785 = **8 385**; hi90 = 6 100 + 1.74 × 1 785 = **9 206**.

Weekly-new legs compound week-on-week ratio uncertainty (observed clean ratios 1.224, 1.069, 1.357,
1.233, 0.952, 1.072, 1.105, 0.880, **0.916**, plus the reported-basis extremes 1.82 and 0.64 produced
by the July backfill): +4 weekly new cases **174–695**, i.e. sustained weekly ratios from 0.76 to
1.08 — so both a rapid burn-out to a third of the current level and a periphery-driven rebound to
1.35× the current level sit inside the 90% band.
Death bands are **widened relative to cases** (90%: [0.64, 1.42] → [0.41, 1.86]; 50%: [0.86, 1.15] →
[0.72, 1.34]) for the documented death-side backlog — **329** unallocated Ituri treatment-centre
deaths growing at ~12/day, and post-mortem swab coverage down to 57.8%.
Implied cumulative CFR at matching quantile pairs: **+1** 48.4 / 48.5 / 48.7 / 48.8 / 49.0%;
**+4** lo90 3 334/6 957 = **47.9%**, lo50 48.6%, median 49.3%, hi50 50.1%, hi90 4 691/9 206 =
**51.0%** — in band at every horizon, bracketing the observed 48.4% and comfortably inside the
outbreak's provincial envelope (43.7–67.7%) and its known-outcome CFR (68.4%).
Implied weekly death:case at matching +4 quantiles: 0.46 / 0.50 / 0.52 / 0.54 / 0.54 — inside the
observed range of 0.50–0.58 apart from the extreme lower leg, which corresponds to the scenario in
which detection improves fast enough to catch cases before death.

## 4. Turning points (`forecasts/all/turning_points/2026-09-01.csv`)

**The current regime is itself a decline**, so the four regimes are classified against the *net*
change at the endpoint of +k relative to now, W(0) = **516**, and against the extrapolated declining
path (495 / 465 / 430 / 395):

* `continued_trend`: the present regime — **a moderate, broad-based decline of roughly 4–9% a week
  driven by Ituri and North Kivu, with the periphery flat** — is still running at the endpoint:
  W(+k) within about ±8% of the extrapolated path and still trending down.
* `peak_decline`: a **substantially steeper sustained decline** than the current one — the outbreak
  decisively turns over; W(+k) < 0.85 × the extrapolated path, i.e. **< 421 / 395 / 366 / 336**,
  with ≥ 2 consecutive faster-declining weeks at the endpoint.
* `plateau`: the decline **stalls** and the curve goes flat at or near the current level —
  W(+k) ∈ [0.95, 1.10] × 516 = **[490, 568]** with no sustained trend (this is where up-then-down
  paths land, and where "North Kivu + Haut-Uélé exactly offset Ituri" lands).
* `reacceleration`: W(+k) > 1.10 × 516 = **568** and rising at the endpoint.

**Current regime read.** Rt proxy **0.79–0.92** in every window; weekly new cases 640 → 563 → 516;
positivity 17.9% → 14.4% on 8.6% *more* samples; Ituri −9.3%, North Kivu −10.7%. Against that:
three newly affected health zones all seeded by unexplained community deaths, 33.1% of confirmations
made post mortem, North Kivu's isolation at 128.2%, Haut-Uélé flat and largely unmeasured, alert
volume still 1 628–2 371/day, and **no WHO assessment since 16 August**, when WHO said the outbreak
had "not yet entered a clear declining phase". So `continued_trend` is **modal at every horizon** but
decays with distance, `peak_decline` becomes the largest change regime at +3 and +4, `plateau`
carries the near-term ambiguity, and `reacceleration` is held at a meaningful 0.13–0.17 because the
mechanism for it — silent chains in newly seeded zones — is documented and growing.

**Artifact vs real turn.** Unlike last round, **no day of the current week is treated as a reporting
hole**: all seven INSP reports exist, the daily positive counts reconcile exactly with the notified
confirmations, and testing volume rose. The one low-volume day (Ituri 152 samples on 26 August at
34.2% positivity) is offset by 358 samples on 28 August and 342 on 29 August. The 329 unallocated
deaths and the four Haut-Uélé no-data days are database/reporting events and do **not** raise
`reacceleration`.

**Quantitative tie to §3.7** — probabilities read off the weekly-new quantile legs, then discounted
for the "sustained" / "rising at the endpoint" qualifiers:
* P(W(+1) > 568): legs (0.50, 495), (0.75, 569) ⇒ P ≈ **0.25** → discounted to **0.13** (reversing an
  established two-week decline with Rt < 1 in seven days requires more than the raw quantile) ✓
* P(W(+2) > 568): legs (0.75, 558), (0.95, 707) ⇒ 0.75 + 0.20 × 10/149 = 0.763 ⇒ P = **0.237** →
  **0.15** ✓
* P(W(+3) > 568): legs (0.75, 538), (0.95, 705) ⇒ 0.75 + 0.20 × 30/167 = 0.786 ⇒ P = **0.214** →
  **0.16** (smoothed *up*: a rebound out of Biena/Manguredjipa/Ganga-type silent chains needs time) ✓
* P(W(+4) > 568): legs (0.75, 514), (0.95, 695) ⇒ 0.75 + 0.20 × 54/181 = 0.810 ⇒ P = **0.190** →
  **0.17** ✓
* P(W(+1) < 421): legs (0.05, 332), (0.25, 431) ⇒ 0.05 + 0.20 × 89/99 = **0.230** → discounted hard
  to **0.11**: one week cannot establish a *new, steeper* sustained regime ✓
* P(W(+2) < 395): legs (0.25, 381), (0.50, 465) ⇒ 0.25 + 0.25 × 14/84 = **0.292** → **0.20** ✓
* P(W(+3) < 366): legs (0.25, 335), (0.50, 430) ⇒ 0.25 + 0.25 × 31/95 = **0.332** → **0.26** ✓
* P(W(+4) < 336): legs (0.25, 292), (0.50, 395) ⇒ 0.25 + 0.25 × 44/103 = **0.357** → **0.30** ✓
* `plateau` takes the residual stalling mass, **0.24 / 0.23 / 0.21 / 0.19**, highest at +1 because a
  4% weekly decline is within the noise of flat, and because the clinical indicators (Ituri census
  flat at 488–555, North Kivu isolation 194 → 282, alerts 1 628–2 371) say the epidemic is not
  collapsing; falling with horizon because holding *exactly* flat for a month against Rt < 1 is less
  likely than either continuing down or rebounding.

**DRC cases:** continued_trend **0.52 / 0.42 / 0.37 / 0.34**; plateau **0.24 / 0.23 / 0.21 / 0.19**;
peak_decline **0.11 / 0.20 / 0.26 / 0.30**; reacceleration **0.13 / 0.15 / 0.16 / 0.17**
(each set sums to 1.00; any_substantial_change **0.48 / 0.58 / 0.63 / 0.66**).
`any_substantial_change` is **lower than last round** (0.51 / 0.63 / 0.71 / 0.77) precisely because
the regime is no longer ambiguous: the turn has happened and the question is now only *how fast*.

**DRC deaths** lag cases (onset-to-death interval, plus the demonstrated retrospective death
harmonisation and the 329 unallocated treatment-centre deaths), so every death
`any_substantial_change` is set strictly below the case value at the same horizon:
**0.44 / 0.53 / 0.58 / 0.61** versus 0.48 / 0.58 / 0.63 / 0.66. Allocation: continued_trend
**0.56 / 0.47 / 0.42 / 0.39**; plateau **0.22 / 0.21 / 0.19 / 0.17**; peak_decline
**0.10 / 0.18 / 0.24 / 0.28**; reacceleration **0.12 / 0.14 / 0.15 / 0.16**. All values interior; the
series are point-in-time and are not required to be monotone (continued_trend falls, the other three
rise).

**Uganda has no rows.** With the outbreak declared over on 28 July, the full 42 days elapsed and zero
contacts under follow-up, there is no regime to change; its re-introduction hazard lives entirely in
§5.

## 5. Spillover (`forecasts/all/spread/2026-09-01.csv`)

`source_countries = DRC`. Ten neighbours + `ANY_NEIGHBOUR`. Terminal (+4, 28 days) importation
probabilities and their drivers, all in-repo:

* **Uganda 0.300** (prior round 0.325). *Realized precedent:* 20 confirmed cases, **15 imported**,
  most recently a DRC–Uganda truck driver symptomatic 15 June, entering 19 June, isolated 20 June.
  WHO (data 2 Aug) states Uganda "remains at high risk of reintroduction because of the ongoing
  outbreak in the neighbouring Democratic Republic of the Congo", naming the Ariwara–Aru–Mahagi
  corridor towards West Nile and the Bunia–Nizi–Mahagi, Bunia–Tchomia (Lake Albert) and Beni–Kasindi
  routes. *Up this round:* **Aru — a West Nile/Arua-corridor border zone — re-activated on 28 August
  after 19 silent days** (its episode never reached the 21-day threshold); Tchomia (Lake
  Albert/Kasenyi) active to 29 August; Beni, Butembo, Katwa, Mabalako and Musienene all active to
  30 August; Mutwanga (Kasindi–Bwera corridor) affected since 21 August; the epidemic is larger
  (6 100 vs 5 514); and detection at the border is still failing — only **1 of 11 (9.09%)** of
  Ituri's strategic points of entry functioned without interruption on every day of the week, against
  traveller volumes of **254 483–264 693 a day** at 97.5–98.2% screening yielding only **7–14 alerts
  nationally per day**. *Down this round:* the national curve is declining for a second week
  (Rt 0.79–0.92); **North Kivu's own confirmations fell 121 → 108 with positivity 13.5% → 9.3% on 38%
  more tests**; Ariwara has been silent since 17 August and Mahagi since 27 July; Uganda's controls
  remain hardened (**3 525 persons tested for 20 cases = 0.57% positivity**, 831/831 contacts
  completed, 0 under follow-up, mobile laboratories at Bwera and Arua under 24 h, the joint Kasenyi
  cross-border laboratory, participation in the 14–15 August Bangui framework meeting).
  *Base rate:* 0 events in the **10.0 weeks** since 21 June ⇒ Jeffreys posterior weekly hazard
  0.5/10.5 = **0.0476** ⇒ over 28 d = 4.0 weeks, 1 − 0.9524⁴ = 1 − 0.8228 = **0.177**; lifted for the
  larger epidemic, Aru's reactivation and the point-of-entry failure, trimmed for the declining
  national curve and Ugandan preparedness ⇒ **0.300**.
  P(local | imported) = **0.40** (5 local infections followed 15 imports, against full contact
  completion) ⇒ local **0.120**.
* **South Sudan 0.175** (prior 0.190). Haut-Uélé borders it and **stopped growing** this week
  (41 → 41, after +156.4% over the 21 days to 16 August) — the reason for the trim. But its
  measurement is the worst in the country: **no alert or contact-follow-up data transmitted on 25,
  26, 28 and 30 August** (marked 'not available' throughout the national alert table); contact
  follow-up **57.4–78.6%**; point-of-entry reporting completeness **36% (4 of 11) on 30 August** with
  **six points of control (Dusu, Apodo, PK10 route Poko, Gossamu, Salisa, Aungba) transmitting
  nothing**, several closed by a strike of unremunerated providers running since 15 August; assaults
  on response teams recorded at **Isiro and Pawa (25 August)**; Pawa notified 5 of the province's 6
  cases on 30 August; 1 of 13 planned laboratories operational; 6 of 13 health zones affected.
  *Offsets:* Priority 1B; repeat readiness assessment completed; regional deployment ongoing;
  attendance at the Bangui meeting. Local **0.065**.
* **Central African Republic 0.085** (prior 0.088). Bas Uélé borders CAR and is **still seeding**:
  **Ganga became the province's third affected health zone on 24 August** (1 positive of 4 samples,
  25% positivity, patient isolated at HGR Ganga) and **recorded a second case on 30 August, a
  community death confirmed by post-mortem swab** — a zone CFR of 100.0% on 2 cases; the province is
  at **3 of 11 zones**, contact follow-up **48.2–63.3%**, point-of-entry completeness **22.0–55.0%**,
  one confirmed patient on **three beds**, **no standards-compliant treatment centre and no case-
  management partner** (28 August), and a stockout of hydro-alcoholic gel, gowns, handwashing devices
  and aprons (30 August). *Offsets:* CAR completed a repeat readiness assessment, hosts an ongoing
  regional deployment and **hosted the 14–15 August Bangui meeting** that drafted the multi-country
  cross-border framework. Net roughly flat. Local **0.032**.
* **Rwanda 0.072** (prior 0.082). Borders North Kivu, whose confirmations **fell** (121 → 108) with
  **positivity 13.5% → 9.3% on 37.7% more samples** — the clearest improvement of the week, and the
  reason for the trim. Against that, North Kivu gained **two health zones (Biena and Manguredjipa,
  26 August), both seeded by unexplained community deaths**, reaching **15 of 34**, and its isolation
  is at **128.2% (282 patients for 220 beds)** with suspected-case capacity exceeded. The
  Rwanda-adjacent Goma health zone remains `ended` and Rwanda completed a repeat readiness
  assessment. Local **0.026**.
* **Burundi 0.042** (prior 0.045). Adjacent South Kivu is `ended` (last case 29 May; cumulative 3
  positives of ~300 samples = 1.0%) with a residual hospitalised suspected-case load of 25–27 in the
  preceding week and point-of-entry completeness of 55.5%; North Kivu's decline eases the
  Bukavu-bound axis marginally. Regional deployment ongoing in Burundi; Priority 1B. Local **0.016**.
* **Republic of the Congo 0.040** (prior 0.041). The Tshopo/Kisangani riverine-urban hub
  **re-activated**: 2 confirmed cases on 26 August and 2 on 27 August after ten quiet days, in 7 of
  23 health zones. Its isolation capacity rose to **25 beds with 11 patients (44.0%)** and a first
  batch of Ebola medicines was received (28 August), but only **7 of 20 planned points of control are
  activated (35%)**, the Makiso-Kisangani incinerator remains broken, personal protective equipment
  is insufficient and providers untrained. *Offsets:* repeat readiness assessment; Bangui attendance.
  Local **0.015**.
* **Kenya 0.029** (prior 0.030). No DRC land border; exposure via the Mombasa–Kampala corridor and
  air travel, and Uganda is case-free; Kenya completed a repeat readiness assessment and had
  designated isolation units assessed with SOPs finalised. Moves only with the national epidemic,
  which is now falling. Local **0.011**.
* **Tanzania 0.021, Zambia 0.013, Angola 0.011** (prior 0.022 / 0.014 / 0.012). No affected zone
  adjacent (South Kivu `ended`); all three are among the **eight** high-priority countries with
  completed repeat readiness assessments (Angola, CAR, South Sudan, Tanzania, Kenya, Republic of the
  Congo, Rwanda, Zambia — WHO, 16 Aug). Local **0.008 / 0.005 / 0.004**.

Hazards are accumulated with weights **0.27 / 0.52 / 0.77 / 1.00** — days elapsed from the anchor
(7/14/21/28 → 0.25/0.50/0.75/1.00) shaded very slightly *forward* at +1 and +2, the mirror image of
last round's shading, because the border-adjacent components are now **at their peak and declining**
rather than growing: current prevalence in the border provinces is the highest it will be in the
window, so a marginally larger share of the four-week hazard falls early.

`ANY_NEIGHBOUR = 1 − Π(1 − pᵢ)`: imported **0.196 / 0.350 / 0.479 / 0.582**
(Σpᵢ = 0.213 / 0.410 / 0.605 / 0.788; max pᵢ = 0.081 / 0.156 / 0.231 / 0.300 — the bound
max ≤ ANY ≤ Σ holds at every horizon); local **0.079 / 0.149 / 0.212 / 0.269**
(Σpᵢ = 0.081 / 0.158 / 0.232 / 0.302; max pᵢ = 0.032 / 0.062 / 0.092 / 0.120).
Worked example at +4 imported: Π(1−pᵢ) = 0.700 × 0.825 × 0.915 × 0.928 × 0.958 × 0.960 × 0.971 ×
0.979 × 0.987 × 0.989 = 0.41849 ⇒ ANY = **0.58151 → 0.582**. Every series is non-decreasing,
local ≤ imported for each neighbour and for the aggregate, and all probabilities are interior
(minimum 0.001, maximum 0.582). Readiness-based dampening is **evidence-based** (Priority 1A/1B/2
tiers; 58% average readiness among Priority 1 and 2; 31 of 47 Member States with updated assessments,
66%; eight named repeat assessments; named regional deployments in Burundi, CAR, DRC and South Sudan;
the 14–15 August Bangui multi-country framework). The assumed *sensitivity of neighbour detection*,
which sets the local:imported ratio at **0.40 for Uganda and ≈0.37 elsewhere**, is flagged as a
**structural prior**; only Uganda's ratio is data-anchored (5 local infections followed 15 imports).

## 6. Underreporting nowcast (`forecasts/all/underreporting/2026-09-01.csv`)

Signals triangulated for DRC at **2026-08-30**:

1. **Observed-vs-plausible CFR.** Reported 2 950/6 100 = **48.4%**. The provincial spread runs
   **43.7% (Haut-Uélé)** and **45.3% (Ituri — the best-ascertained province**: most decentralised
   laboratories, 978 beds at 53.6% occupancy, contact follow-up 89.4%) to **67.7% (North Kivu)**.
   Taking a true CFR ≈ **36%** and death ascertainment **0.72**: true deaths = 2 950/0.72 = **4 097**;
   true cases = 4 097/0.36 = **11 381**; case reporting rate = 6 100/11 381 = **0.536**.
   At 0.75 / 37%: 3 933 / 10 630 ⇒ **0.574**. At 0.70 / 35%: 4 214 / 12 040 ⇒ **0.507**.
   Central ≈ **0.51–0.57**.
2. **Contact identification remains the binding gap.** Africa CDC's standing statement (data
   12–15 Aug, not superseded): the published follow-up rate covers only contacts *already listed*;
   with about **eight contacts listed per confirmed case against a target of 40–60**, true
   contact-tracing coverage is **17.7–26.5%** of the 78 000–118 000 expected. Africa CDC repeated the
   warning verbatim on the data of **25–28 August**, heading those briefs *"read the contact
   follow-up rate with caution"*.
3. **Case-side ascertainment improved this week.** Testing volume in the two main provinces rose
   **8.6%** (2 556 → 2 775 over matched six-day windows) while positivity fell **17.9% → 14.4%**;
   North Kivu tested **37.7% more** samples at a **31% lower** yield. Contact denominators expanded to
   **21 959–28 372**, follow-up ran **80.9–87.3%** and reached **89.4%** in Ituri and 100% in Tshopo
   on 30 August. Alerts stayed high (1 628–2 371/day) with verification 77.4–94.7%.
4. **But whole provinces and health zones still do not report.** **Haut-Uélé transmitted no alert or
   contact-follow-up data on 25, 26, 28 and 30 August**, so the national alert table covers only five
   of six provinces on those days; **11 Ituri health zones did not transmit contact-follow-up data on
   24 August** (six on 23 August); Bas-Uélé's point-of-entry completeness fell to **22.0%** on
   24 August and ran 35–55% thereafter; Haut-Uélé's **collapsed to 36% (4 of 11) on 30 August**;
   Tshopo has **7 of 20** points of control activated.
5. **A third of confirmations are made post mortem.** **171 of the week's 516 new confirmed cases
   (33.1%)** were community deaths confirmed by post-mortem swab, up from 30.4% in week 34; the
   community share of confirmed deaths rose **56.6% → 63.3%**. All three newly affected health zones
   (Ganga, Biena, Manguredjipa) were discovered through a community death with **no stated route of
   introduction** — the frontier of the epidemic is being found only when it kills.
6. **Death-side ascertainment deteriorated sharply.** Ituri post-mortem swabs against death alerts:
   **71/86 = 82.6%** (25 Aug), **65/87 = 74.7%** (26), **66/98 = 67.3%** (27), **48/83 = 57.8%**
   (30 Aug, with **nine technical swab failures**); bodies were left unswabbed on 30 August because of
   community resistance; safe and dignified burials 82, 78, 77, **62** against those alerts.
7. **Measured backlog, growing fast on the death side.** Confirmed Ituri treatment-centre deaths
   still "to be allocated" by health zone: 84 (12 Aug) → 98 (13) → 130 (15) → 187 (19) → 206 (20) →
   280 → **314 (29 Aug) → 329 (30 Aug)**, i.e. **+123 in ten days**.
8. **Internal inconsistency in the published indicators.** INSP's key messages for 26 August state a
   "weak surveillance performance of 68.0% of suspected cases investigated" while the same report's
   surveillance section states that **all 431 validated suspected cases were investigated (100%)**.
   Africa CDC's briefs for 25–28 August carry **inconsistent report numbers (No. 99, 104, 101, 102)**
   citing DRC situation reports No. 103, 104, 104 and 106, so even the provenance is muddled.
9. **Access, refusal and security.** Burial-team members assaulted at **Makabo (Rwampara)** on
   24 August and response teams assaulted at **Isiro and Pawa** on 25 August; a body left unswabbed
   for security reasons; **27 ambulances without fuel across six Ituri health zones and three out of
   order** (30 August); Haut-Uélé points of control on strike for want of remuneration.

⇒ **DRC cases reporting_rate 0.570** (50% 0.485–0.655; 90% 0.360–0.775) ⇒ underreporting_rate
**0.430** (0.345–0.515; 0.225–0.640) and factor **1.75** (1.53–2.06; 1.29–2.78).
A **marginal deterioration** from last round's 0.575: signal 3 (more testing at lower yield, wider
contact denominators, Ituri at 89.4%) argues for improvement, but is outweighed by signal 5 (a third
of cases found only at death, three new zones all discovered through unexplained community deaths)
and signal 4 (four Haut-Uélé no-data days, eleven silent Ituri zones), and the CFR triangulation
central shifted down slightly (0.51–0.57 against 0.51–0.59) as the reported CFR rose to 48.4%.

**DRC deaths reporting_rate 0.700** (0.615–0.775; 0.485–0.870) ⇒ **0.300** (0.225–0.385;
0.130–0.515) and factor **1.43** (1.29–1.63; 1.15–2.06).
A further deterioration on last round's 0.710, driven squarely by signals 6 and 7: post-mortem swab
coverage of Ituri death alerts fell **82.6% → 57.8% across the week**, and the unallocated-death
backlog rose **206 → 329**.

Factor legs mirror correctly: 1/0.570 = 1.75 (median), 1/0.655 = **1.53** is the *lo50*,
1/0.485 = **2.06** the *hi50*, 1/0.775 = **1.29** the *lo90*, 1/0.360 = **2.78** the *hi90*; and for
deaths 1/0.700 = 1.43, 1/0.775 = 1.29, 1/0.615 = 1.63, 1/0.870 = 1.15, 1/0.485 = 2.06.

**Arithmetic closure.** Implied true CFR = (2 950/0.700)/(6 100/0.570) = 4 214/10 702 = **39.4%**
against the reported 48.4%; and 0.3938 × (0.700/0.570) = 0.3938 × 1.2281 = **0.4836** — the reported
CFR is exactly the true CFR times the death:case ascertainment ratio. That same **1.228** ratio is
what forces the reported-CFR path of §3.6 to rise rather than sit flat.

**Uganda emits no row** (no active transmission ⇒ nothing to nowcast), so the "Uganda ≤ DRC"
constraint is vacuous. Had it applied it would have been **violated**: Uganda tested **3 525 persons
for 20 confirmed cases (0.57% positivity)**, completed **831/831** contact follow-ups and holds 0
contacts under follow-up, implying a reporting rate ≈ **0.90** — far *above* DRC's 0.570. Emitting no
Uganda row is therefore the coherent choice, not an omission.

## 7. Late reporting for the 2026-08-30 cohort (`forecasts/all/future_underreporting/2026-09-01.csv`)

Right-truncation for epidemiological week 35 (24–30 August) as seen on 1 September: **all seven days
are present** — INSP N°102 (24 Aug) through **N°108 (30 Aug)**, the last two screened on
2026-09-01 — so, unlike each of the previous two rounds, there is **no missing report day and no
demonstrably truncated day**. What is nevertheless outstanding:

* **Same-day laboratory truncation.** Each INSP report is a snapshot of the reporting day; results
  pending at publication attach later. The mechanism is visible in the province's own accounting of
  re-sampled specimens (e.g. 38 of 90 re-collected specimens positive on 17 August, 13 of 78 on
  16 August), and INSP's ranked challenge on **proximity laboratories (Rwampara, Fataki, Bambu-mine,
  Boga, Mambasa)**, with the stated impact of "long confirmation delays and undetected transmission",
  is still open, as is WHO's 16 August finding of persistent gaps in "specimen transport, the timely
  return of results, laboratory reporting and data integration". **1 of 13** planned Haut-Uélé
  laboratories is operational.
* **Provincial non-transmission inside the week.** Haut-Uélé sent no alert or contact data on **25,
  26, 28 and 30 August**; the national alert table covered only five of six provinces on 29 and
  30 August; **11 Ituri health zones did not transmit contact-follow-up data on 24 August**;
  Bas-Uélé point-of-entry completeness 22–55%.
* **No WHO weekly consolidation for weeks 34 or 35** (latest AfroWHO weekly = **2026-08-16**,
  screened 19 August). WHO consolidations have previously reallocated cases (77 on 5 July) and
  quantified batch reporting (**272 cases and 174 deaths** in the week to 26 July), so two
  unconsolidated weeks are a live source of upward revision.
* **Africa CDC covers only 25–28 August**, and its briefs for those dates carry **inconsistent report
  numbers and source attributions**, so 29 and 30 August rest on INSP alone.
* **Explicitly pending items:** **329 Ituri treatment-centre deaths still "to be allocated"** by
  health zone on 30 August (206 on 20 Aug, 280, 314 on 29 Aug); Haut-Uélé's striking points of
  control and 36% completeness; Bas-Uélé's 63.3% contact follow-up; nine technical swab failures and
  48 of 83 death alerts swabbed on 30 August.
* **The demonstrated habit of retrospective additions is heavier on deaths** (+9 attached
  retrospectively on 2 Aug, +22 on 6 Aug, +15 on 8 Aug; 329 unallocated now) **than on cases**
  (+1 Makiso 15 Aug, +1 Tshopo 19 Aug, +1 Haut-Uélé 22 Aug, **0 in week 35**).

⇒ visible share of the week's *eventual reported* total ≈ **0.90 for cases** (7/7 days present,
trimmed for same-day laboratory truncation on 29–30 August, the four Haut-Uélé no-data days and the
absent WHO consolidation) and ≈ **0.84 for deaths** (same day coverage, but the heavier retrospective
death tail, the 329 unallocated treatment-centre deaths and the collapse of post-mortem swab coverage
to 57.8%).

**Cases.** Eventual reported share of truth = 0.570 (§6) ⇒ visible now = 0.90 × 0.570 = **0.513** ⇒
`unreported_this_week` = **0.487**. Recoverable within four weeks = 0.570 − 0.513 = **0.057**,
arriving front-loaded because pending laboratory returns and unsent provincial transmissions are
mechanical catch-up: **0.034 / 0.013 / 0.006 / 0.003** (Σ = 0.056).
Residual **0.453 / 0.440 / 0.434 / 0.431**, against the permanent 0.430 of §6 — the 0.001 gap is
backfill expected after +4.
Identity: 0.034 + 0.013 + 0.006 + 0.003 + 0.431 = **0.487** ✓

**Deaths.** Eventual reported share = 0.700 ⇒ visible now = 0.84 × 0.700 = **0.588** ⇒
`unreported_this_week` = **0.412**. Recoverable = 0.700 − 0.588 = **0.112**, of which 0.111 within
four weeks: **0.062 / 0.029 / 0.014 / 0.006**; residual **0.350 / 0.321 / 0.307 / 0.301** against the
permanent 0.300 ✓
Identity: 0.062 + 0.029 + 0.014 + 0.006 + 0.301 = **0.412** ✓

`still_unreported_fraction` legs are built by subtracting the same cumulative median backfill path
(cases 0.034/0.047/0.053/0.056; deaths 0.062/0.091/0.105/0.111) from each leg of
`unreported_this_week`, so every leg is non-increasing and the ordering lo90 ≤ lo50 ≤ median ≤ hi50 ≤
hi90 is preserved at every horizon; all fractions lie in [0, 1] and the bands are wide (cases
`unreported_this_week` 90% **0.335–0.660**; deaths **0.265–0.590**).

The **fall** from last round's 0.563 to 0.487 for cases and 0.489 to 0.412 for deaths is **almost
entirely the day-coverage arithmetic**: last round's week had one wholly missing day *and* a
demonstrably incomplete one (visible share 0.76 cases / 0.72 deaths), this round's has neither
(0.90 / 0.84). It is *not* a claim that the permanent undercount improved — that moved the other way,
0.425 → 0.430 for cases and 0.290 → 0.300 for deaths.

## 8. Cross-deliverable coherence (each reconciliation, and what was changed)

1. **Numbers ↔ turning points.** The medians decline monotonically (weekly-equivalent ratios
   **0.960, 0.901, 0.833, 0.766** against the current 516), so `continued_trend` — defined as *this
   decline persisting* — is **modal at every horizon** (0.52/0.42/0.37/0.34), `peak_decline` (a
   *steeper* sustained fall than the median path) becomes the largest change regime at +3 and +4
   (0.26, 0.30), `plateau` is largest of the change regimes at +1 and +2 because a 4% weekly fall is
   within the noise of flat, and `reacceleration` is held at 0.13–0.17 because the mechanism is
   documented (three new zones seeded by unexplained community deaths; North Kivu's isolation at
   128.2%). The link is quantitative: `peak_decline` was read off the weekly-new lower legs
   (P(W(+4) < 336) ≈ 0.357, discounted to 0.30) and `reacceleration` off the upper legs
   (P(W(+1) > 568) ≈ 0.25, discounted to 0.13).
   **Changed:** the first draft kept a small growth term for Haut-Uélé (×1.05/week, following last
   round) and gave `peak_decline` only 0.08 at +1. Both were revised once the provincial laboratory
   series was assembled and showed **positivity down 19.6% on 8.6% more samples** — i.e. the fall is
   not a testing artifact — and once Haut-Uélé's week-on-week count came out exactly flat (41 → 41).
   Conversely, the first draft's terminal median of 364 (naive extrapolation at the observed
   0.9165/week) was raised to **395** once the three newly seeded health zones and North Kivu's
   128.2% occupancy were documented — so the two adjustments pull in opposite directions and both are
   recorded.
2. **Numbers ↔ underreporting.** The case reporting rate deteriorated marginally (0.575 → 0.570) and
   its 90% band stays wide (0.360–0.775, factor 1.29–2.78), which is why the +2..+4 cumulative bands
   remain wide and right-skewed (+4 cases **6 957–9 206**). The **death** reporting rate fell further
   (0.710 → 0.700) on the post-mortem-swab collapse and the 329 unallocated deaths, which is exactly
   why the **death** cumulative multipliers are wider than the case ones ([0.41, 1.86] vs
   [0.48, 1.74] at +4). The forecast CFR path (48.7 → 49.3% cumulative, 0.520–0.528 weekly) is the
   direct reported-CFR consequence of the 0.570 case / 0.700 death pair, whose implied true CFR is
   39.4%: 0.3938 × (0.700/0.570) = **0.4836** = the observed 48.4% exactly. A flat-48.4% CFR path
   would contradict that pair.
3. **Late reporting ↔ underreporting.** `still_unreported_+4` (cases **0.431**, deaths **0.301**)
   sits just above the permanent `underreporting_rate` (0.430, 0.300) — same order and ≥, as
   instructed. The recoverable backfill (0.057 cases, 0.112 deaths) is counted once, as delay, never
   as permanent undercount; the residual is constructed to converge on §6 by design. The fall from
   last round's 0.563/0.489 is day-coverage arithmetic (visible share 0.76 → 0.90 for cases,
   0.72 → 0.84 for deaths), **not** an improvement in the permanent undercount, which moved the
   opposite way (0.425 → 0.430 cases, 0.290 → 0.300 deaths). The two deliverables therefore tell one
   story: *the delay problem got better this week; the permanent-undercount problem got slightly
   worse.*
4. **Late reporting ↔ numbers.** Because `unreported_this_week` is comparatively low (0.487 against
   0.563), **W(0) = 516 is taken at face value with no gross-up** — the first round in which no
   nowcast reconstruction of the current week was needed — and the +1 interval is correspondingly
   **narrower** than last round's on the increment scale (90% multiplier [0.70, 1.36] against
   [0.66, 1.42]). The residual truncation is what keeps a +5/week backfill allowance in the median
   despite an observed week-35 backfill of exactly **zero**, and what keeps the +1 upper 90% leg at
   693 (1.34 × W(0)).
5. **Spillover ↔ the rest.** Same affected set, same anchor, same hotspot reads. The five
   deliverables agree on *where* the epidemic is going: **Ituri down** (361/week, −9.3%, positivity
   19.8% → 17.8%), **North Kivu down but expanding geographically** (108/week, −10.7%, positivity
   13.5% → 9.3% on 38% more tests, but 15 of 34 zones after Biena and Manguredjipa and isolation at
   128.2%), **Haut-Uélé flat and unmeasured** (41/week, four no-data days, 36% point-of-entry
   completeness), **Bas Uélé still seeding** (Ganga, 24 and 30 August) and **Tshopo re-activated**
   (26–27 August). So Uganda is trimmed 0.325 → **0.300** (Aru's reactivation on the West Nile
   corridor lifts, North Kivu's decline and the falling national curve trim); Rwanda 0.082 →
   **0.072** on North Kivu's decline; South Sudan 0.190 → **0.175** because Haut-Uélé stopped
   growing; CAR 0.088 → **0.085** and RoC 0.041 → **0.040**, essentially held because Bas Uélé and
   Tshopo are still seeding even as the national curve falls. The hazard weights were flipped from
   back-loaded (0.26/0.50/0.76/1.00) to marginally front-loaded (**0.27/0.52/0.77/1.00**) for exactly
   the reason the numbers file declines: border-province prevalence peaks now.
6. **Affected-set continuity.** `source_countries` = `DRC`; DRC is the only country in `numbers`,
   `turning_points`, `underreporting` and `future_underreporting`; Uganda appears only as a
   neighbour, so its re-introduction risk is counted exactly once and the "Uganda ≤ DRC" reporting
   constraint cannot be violated (§6).
7. **Anchor, dates and repairs propagated everywhere.** `anchor_date` = 2026-08-30 and
   `days_from_anchor` = 7/14/21/28 appear identically in `numbers`, `turning_points` and `spread`;
   `underreporting` and `future_underreporting` carry the same `anchor_date` without horizons;
   `horizon_date` = 2026-09-06 / 2026-09-13 / 2026-09-20 / 2026-09-27 is identical in all three files
   that carry it, and `horizon_week_ending` in `future_underreporting` uses the same four Sundays;
   `current_week_ending` = 2026-08-30 = the anchor date. The **repaired** series of §2.1 (cases
   5 584, 5 656, 5 713, 5 794, 5 863, 5 945, 6 041, **6 100**; deaths 2 680, 2 715, 2 744, 2 786,
   2 824, 2 862, 2 911, **2 950**) is used identically in §3 (weekly aggregation), §4 (regime
   classification), §6 (CFR triangulation) and §7 (truncation).
8. **No pharmaceutical effect anywhere.** The PARTNERS platform trial had **60 participants on
   5 August** — 1.0% of the 6 100 cumulative cases — and is a **therapeutics** trial (MBP134,
   remdesivir); EBO-PEP was following 22 participants (19 on product or placebo, three on
   remdesivir). There is no licensed BDBV vaccine and INSP reports **no vaccination data at all**
   under its "research, innovation and vaccination" pillar. Nothing in the median path, the regime
   probabilities, the spillover dampening or the underreporting nowcast is attributed to a product;
   the decline is attributed to non-pharmaceutical response performance (contact follow-up to 89.4%
   in Ituri, 454 spare Ituri beds, testing volume up 8.6% at a 19.6% lower yield) and to depletion of
   the Mongbwalu/Nizi foci.

## 9. Self-check

* **Row counts:** numbers **16** (16/country, one country); turning_points **40** (40/country);
  spread **88** (8 × 10 neighbours + 8 `ANY_NEIGHBOUR`); underreporting **6** (6/country);
  future_underreporting **18** (18/country).
* **Headers** byte-identical to the prior round's for all five targets.
* **Interval ordering** lo90 ≤ lo50 ≤ median ≤ hi50 ≤ hi90 verified in all four interval-bearing
  files, at every row.
* **Numbers:** cumulative = anchor + running Σ new (6 100 + 495 + 465 + 430 + 395 = **7 885** ✓;
  2 950 + 261 + 245 + 225 + 205 = **3 886** ✓); every cumulative quantile ≥ the anchor 6 100 / 2 950
  and monotone in horizon at all five quantile levels (cases lo90 6 446 < 6 695 < 6 865 < 6 957;
  hi90 6 773 < 7 540 < 8 352 < 9 206; deaths lo90 3 117 < 3 228 < 3 294 < 3 334; hi90 3 321 < 3 749 <
  4 207 < 4 691); all values non-negative integers; implied cumulative CFR **47.9–51.0%** at matching
  quantile pairs, bracketing the observed 48.4% and inside the outbreak's 43.7–67.7% provincial
  envelope; no median near zero, and the +4 weekly-new lower 90% legs (174 cases, 80 deaths) are
  non-zero.
* **Turning points:** {continued_trend, plateau, peak_decline, reacceleration} sums to **1.00** at all
  eight country-metric-horizon cells (0.52+0.24+0.11+0.13 = 1.00; 0.42+0.23+0.20+0.15 = 1.00;
  0.37+0.21+0.26+0.16 = 1.00; 0.34+0.19+0.30+0.17 = 1.00; 0.56+0.22+0.10+0.12 = 1.00;
  0.47+0.21+0.18+0.14 = 1.00; 0.42+0.19+0.24+0.15 = 1.00; 0.39+0.17+0.28+0.16 = 1.00);
  `any_substantial_change` = 1 − `continued_trend` exactly at all eight cells; death change **<** case
  change at every horizon (0.44<0.48, 0.53<0.58, 0.58<0.63, 0.61<0.66); no 0.00 or 1.00; the series
  are point-in-time and non-monotone (continued_trend falls, the other three rise).
* **Spillover:** non-decreasing across +1..+4 for all 22 series; local ≤ imported for every neighbour
  and for `ANY_NEIGHBOUR` at every horizon; `max pᵢ ≤ ANY ≤ Σ pᵢ` at all four horizons for both
  events (+4 imported 0.300 ≤ 0.582 ≤ 0.788; +4 local 0.120 ≤ 0.269 ≤ 0.302; +1 imported
  0.081 ≤ 0.196 ≤ 0.213; +1 local 0.032 ≤ 0.079 ≤ 0.081); all probabilities interior (0.001–0.582).
* **Underreporting:** `underreporting_rate` = 1 − `reporting_rate` and `underreporting_factor` =
  1/`reporting_rate` at every quantile, with the legs correctly **mirrored** (1/0.775 = 1.29 is the
  *lo90* of the case factor, 1/0.360 = 2.78 the *hi90*; 1/0.870 = 1.15 and 1/0.485 = 2.06 for
  deaths); rates to 3 dp, factors to 2 dp; deaths ≥ cases on reporting_rate as required by the
  detection-at-death logic; Uganda emits no row and the reason is documented (its rate would be
  ≈0.90, above DRC's).
* **Late reporting:** `unreported_this_week` = Σ `late_report_+k` + `still_unreported_+4` exactly for
  both metrics (0.034+0.013+0.006+0.003+0.431 = 0.487; 0.062+0.029+0.014+0.006+0.301 = 0.412);
  `still_unreported_+k` = `unreported_this_week` − Σ_{j≤k} `late_report_+j` at every quantile;
  `still_unreported` non-increasing in every leg (cases 0.453 ≥ 0.440 ≥ 0.434 ≥ 0.431; deaths
  0.350 ≥ 0.321 ≥ 0.307 ≥ 0.301); all fractions in [0, 1]; `still_unreported_+4` ≥ the permanent
  `underreporting_rate` of §6 for both metrics.
* **Shared-frame columns identical across every CSV that carries them:** forecast_date **2026-09-01**,
  anchor_date **2026-08-30**, days_from_anchor **7 / 14 / 21 / 28**, horizon_date **2026-09-06 /
  2026-09-13 / 2026-09-20 / 2026-09-27**, current_week_ending **2026-08-30**.
* **Every figure above traces to one of the files listed in §1**; the four column-shift repairs are
  each justified by monotonicity *and* by INSP's published case-fatality ratio in §2.1; no external
  or remembered numbers are used anywhere.
