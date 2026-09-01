# Numbers forecast — 2026 Bundibugyo Ebola outbreak (DRC; Uganda closed but retained)

**forecast_date:** 2026-09-01 (Tuesday; from the run context, no clock available)
**Output CSV:** `forecasts/numbers/2026-09-01.csv` (first run for this date — no `_v*` suffix)
**Prior companion:** `reasoning/2026-08-25_numbers-forecast.md` + `forecasts/numbers/2026-08-25.csv`, and the 08-18 / 08-11 / 08-04 / 07-28 rounds. Used as priors and scored in §8, not copied. Schema, column names and row structure identical to all five prior rounds.

Basis: **reported laboratory-confirmed** cases and confirmed deaths (the INSP / WHO / Africa CDC headline series). Suspected and probable cases are excluded. This forecasts *reported counts* only — not true incidence, not under-ascertainment, not curve shape, not spillover.

**Headline change from the prior round: the turn is confirmed, and I stop damping it.** Two consecutive complete Sunday weeks have now declined — 640 (wk to 08-16, the peak) → 563 (08-23) → **516 (08-30)** — a geometric 0.898/week. Last round I called the turn but damped the median to 0.955–0.961/week and consequently over-shot every DRC target at +1 (all four landed just below `lo50`, §8). This round I move the median to **≈0.92/week**, built bottom-up from Ituri (0.89) plus a near-flat periphery, and I hold the marginal CFR at ~0.53 easing to 0.52. I do **not** go all the way to the observed 0.898, because the last four days (08-27…08-30: 69, 82, 96, 59) are not below the four before them (70, 72, 57, 81), North Kivu is over-saturated at 128% of beds with a 67.7% CFR, and three more health zones were added in the last eight days.

---

## 1. Sources actually read this run

| File | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily cumulative series, 2026-05-14 → last row `DRC,2026-08-30,39,,6100`. Rows 08-23, 08-27, 08-29, 08-30 are column-shifted / incomplete; 08-25 disagrees with the sitrep narrative on deaths (§4.1) |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance and extraction faults. GitHub column feeds now run to **2026-08-28** (cases 5,945; deaths 2,862; recovered 1,327). `insp_fallback` for **2026-08-30** → SitRep **N°108** (`insp.cd/sitrep-n108-mvebdb-30-08-2026/`), only 2 of 7 grid indicators found, values `{cases: "39", recovered: "6100"}`; `insp_gap_fallbacks` for 08-23 (N°101), 08-27 (N°105), 08-29 (N°107), 08-30 (N°108) each with only two indicators recovered, plus the still-uncorrected 08-05/06 and 08-12–14 failures |
| `data/spread-summaries/spread_summary.json` | DRC country record (l. 755-763, narrative through reporting day **2026-08-30**, SitRep N°108); Ituri (l. 1526); North Kivu (l. 4705); Haut-Uélé (l. 12837); Tshopo (l. 13243); Bas Uélé (l. 14954, 15125); Uganda (l. 3429-3437, `"status": "ended"`); health-zone records for Mongbwalu (l. 2064), Rwampara (l. 2617), Bunia (l. 3190), Butembo (l. 5138), Katwa (l. 5626), Bambu (l. 6102), Nizi (l. 6555), Beni (l. 8574), Komanda (l. 9281), Mangala (l. 9962), Ganga (l. 15125), Biena/Manguredjipa (l. 15152, 15179) |
| `data/spread-summaries/screened_reports.json` | Newest documents in repo: INSP reports through **2026-08-30** (screened 2026-09-01); Africa CDC briefs through **2026-08-28** (screened 2026-09-01); newest AfroWHO file is still **2026-08-16** (l. 1033-1035) |
| `data/npi-summaries/npi_summary.json` | Laboratory volume and positivity (l. 2676); alerts (l. 618); contact follow-up (l. 1400); safe burials (l. 2063, 11220); case-management saturation (l. 3652); bed occupancy (l. 4555); points of entry (l. 5841); decontamination / IPC rings (l. 5173, 6855, 10792); community engagement (l. 8056, 12324, 12979, 15640, 15967); Haut-Uélé (l. 15200); Bas Uélé (l. 16039, 16296) — all through 30 August 2026 |
| `data/pharma-summaries/pharma_summary.json` | Bed capacity and occupancy series (l. 992, 1780); Matanda CTE construction, North Kivu (l. 3756); Isiro CTE installation, Haut-Uélé (l. 4409); Kigonze / Bambu / Nizi saturation (l. 4165, 4576, 4733); PARTNERS trial, 60 participants (l. 4056); EBO-PEP (l. 4273); Oxford ChAdOx1 BDBV Phase I in 50 healthy UK/Canada adults (l. 5145) |
| `data/context-summaries/context_summary.json` | Decontamination and burials (l. 1022); Ituri unallocated CTE deaths (l. 4097); contact-follow-up denominators (l. 4821); points of entry (l. 5365, 13608, 21111); isolation refusals (l. 8660); ambulance fuel (l. 10341); bed occupancy (l. 11453); burial resistance (l. 11947, 22915); North Kivu IPC (l. 15278); community-engagement coverage (l. 19812); Tshopo (l. 21508, 21985) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` + `..._numerical_values.csv` + `..._metadata.json` | Uganda series ends **2026-07-28**; dashboard `as_of` 2026-07-28, **"Updated 35 days ago"**; 20 confirmed cases, 2 deaths, 18 recoveries, 0 admissions, **0 contacts under follow-up**, 831 contacts listed / 821 completed 21 d, 3,525 tested, 5,465 travellers screened; daily case rows 2026-07-11…2026-07-28 all `0,20` |

Latest authoritative report in repo: **INSP SitRep N°108, reporting day 2026-08-30** — which is also the anchor date, so there is **no right-truncation of the anchor week**: the week 08-24…08-30 is complete and every one of its seven days is present in the narrative. Latest Africa CDC: reporting date **2026-08-28**. Latest WHO weekly: still **external situation report 14, data as of 2026-08-16** — now **14 days behind the anchor**, a regression from last round's six. That costs me an independent weekly reconciliation of the two most recent weeks and is the main reason the bands are not narrower than last round's despite two clean weeks of data (§7).

## 2. Reporting-week convention (re-verified)

2026-01-01 is a Thursday (2024-01-01 Mon; +2 for leap 2024 → Wed 2025; +1 → Thu 2026). Day-of-year for 2026-09-01 = 31+28+31+30+31+30+31+31+1 = 244; (244−1) mod 7 = 243 mod 7 = 5; Thu+5 = **Tuesday** ✓ (matches the run context). doy(08-30) = 242; 241 mod 7 = 3; Thu+3 = **Sunday** ✓. doy(09-06) = 249; 248 mod 7 = 3 → **Sunday** ✓. doy(09-27) = 270; 269 mod 7 = 3 → **Sunday** ✓.

Independently confirmed by the WHO AFRO ladder: SR11 data as of **07-26**, SR12 **08-02**, SR13 **08-09**, SR14 **08-16** — a strict Sunday ladder.

Next four Sunday week-endings **on/after** forecast_date 2026-09-01: **2026-09-06 (+1), 2026-09-13 (+2), 2026-09-20 (+3), 2026-09-27 (+4)**.

`days_from_anchor`: DRC 7 / 14 / 21 / 28; Uganda 40 / 47 / 54 / 61. Horizon +0 = `anchor_date`, so cumulative = anchor + running sum of the "new" medians (verified in §7). **Unlike the last two rounds, all four DRC increments are clean 7-day weeks**, because the anchor date is itself a Sunday. This removes the 8-day-first-week complication that contributed to last round's over-shoot.

## 3. Anchors

| Country | anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|---|
| DRC | **2026-08-30** | **6,100** | **2,950** | INSP SitRep N°108, reporting day 30 August 2026, via `spread_summary.json` l. 763: *"records 59 new confirmed cases in DRC (19 community deaths confirmed by swab and 20 intra-CTE deaths) … the national cumulative reaches 6,100 confirmed cases and 2,950 confirmed deaths (case fatality 48.4%)"* |
| Uganda | **2026-07-28** | **20** | **2** | `numerical_data_uganda_numerical_values.csv` row 2026-07-28 (MoH dashboard as-of date), `..._metadata.json` "Updated 35 days ago"; re-confirmed by `spread_summary.json` l. 3437 (Africa CDC retains 20 / 2 / 18 recoveries as historical totals only) |

**Decoding the corrupted 08-30 CSV row — this is load-bearing, because it *is* the anchor.** The CSV reads `DRC,2026-08-30,39,,6100`. Read as labelled it says 39 cumulative cases and 6,100 recoveries, both impossible (08-29 recoveries were 1,366). The correct reading is forced by three independent checks:
1. **6,100 is cumulative cases** — the sitrep narrative states it verbatim.
2. **39 is new deaths in the 24 h**, not a cumulative — the narrative's composition is 19 community deaths confirmed by swab + 20 intra-CTE deaths = **39**, and 2,911 (08-29) + 39 = **2,950** ✓ exactly.
3. Cumulative deaths 2,950 reproduce the printed CFR: 2,950/6,100 = **48.36%** ≈ the 48.4% INSP prints ✓.

**Provincial reconciliation of the DRC anchor** (all from `spread_summary.json`, reporting day 2026-08-30):
Cases: Ituri 5,016 (l. 1526) + North Kivu 836 (l. 4705) + Haut-Uélé 222 (l. 12837) + Tshopo 19 (l. 13243) + Bas Uélé 4 (l. 14954) + South Kivu 3 = **6,100** ✓ exact.
Deaths: Ituri 2,274 + North Kivu 566 + Haut-Uélé 97 + Tshopo 8 + Bas Uélé 3 + South Kivu 1 = **2,949**, against the national 2,950 — a one-death residual, most likely Tshopo having moved 8 → 9 after the 08-27 print of "19 cases and 8 deaths". Cases close exactly; deaths close to within 0.03%.
Ituri share 5,016/6,100 = 82.2%, matching the 82.3% INSP prints for 08-29 and the 74.6% *of the day's* new cases on 08-30 ✓.

**Independent check on the daily arithmetic.** Reported new cases 08-23…08-30 = 70+72+57+81+69+82+96+59 = **586**, and 6,100 − 5,514 = **586** ✓ exact. Reported new deaths (community-swab + intra-CTE) = (16+22)+(18+17)+(11+18)+(35+7)+(23+15)+(24+14)+(41+8)+(19+20) = 38+35+29+42+38+38+49+39 = **308**, and 2,950 − 2,642 = **308** ✓ exact. So over the whole eight-day window there was **no retrospective harmonisation at all** — reported-new and cumulative-difference agree perfectly. That is the first such window since June and it materially improves confidence in the level.

**Scope.** DRC is the only country with active transmission — six affected provinces, **60 of 151 health zones (39.7%)** at 08-30 (57 at 08-22), last confirmed case 2026-08-30. Uganda's MoH declared its outbreak over on 2026-07-28; `spread_summary.json` l. 3435 records `"status": "ended"`, last confirmed case 2026-06-21. I keep Uganda in the CSV with a **median of zero and cumulative frozen at 20 / 2**, for continuity with the five prior rounds and because the honest quantity there is a **re-introduction hazard** (§7). The medevacked aid worker in Europe stays excluded as a recovered medevac-only case with no local transmission (WHO SR14 records France at 43 days with no new case, `spread_summary.json` l. 12103).

## 4. Reporting artefacts identified and how they were handled

**4.1 Pipeline column shifts continue on the two-indicator fallback days.** The CSV columns are `cases, deaths, recovered`. Where the scraper recovered only two grid indicators it mislabelled them; monotonicity plus the sitrep narratives force the resolution:

| CSV row | as written | correct reading | evidence |
|---|---|---|---|
| 2026-08-23 | `2680, (blank), 1215` | deaths **2,680**, recovered 1,215, **cases 5,584 absent** | N°101 narrative; 2,642 → 2,680 = +38 = 16+22 ✓ |
| 2026-08-25 | `5713, 2755, 1269` | cases 5,713, deaths **2,744**, recovered 1,269 | N°103 narrative gives 2,744; 2,715 + 29 (11+18) = 2,744 ✓, and 2,786 (08-26) − 2,744 = 42 = 35+7 ✓. The CSV's 2,755 is inconsistent with both neighbours' compositions. The narrative also notes N°103's key-messages box still repeated the previous day's 5,656 / 2,715, i.e. the source report is itself internally inconsistent |
| 2026-08-27 | `2824, (blank), 1318` | deaths **2,824**, recovered 1,318, **cases 5,863 absent** | N°105 narrative; 2,786 + 38 (23+15) = 2,824 ✓ |
| 2026-08-29 | `2911, (blank), 1366` | deaths **2,911**, recovered 1,366, **cases 6,041 absent** | N°107 narrative; 2,862 + 49 (41+8) = 2,911 ✓ |
| 2026-08-30 | `39, (blank), 6100` | **cases 6,100**, and 39 = *new deaths of the day*; cumulative deaths **2,950** | §3 |

Anyone reading the CSV columns as labelled would compute a 3,204-case *fall* on 08-23, a 5,906-case fall on 08-30, and a 68-case week. **All arithmetic below uses the sitrep-derived series**, which closes exactly on both cases and deaths (§3). The 08-25 death discrepancy (2,755 vs 2,744) affects only the intra-week daily path — it cancels by 08-26 and touches neither weekly totals nor the anchor.

**4.2 The 08-22 "incompleteness" I assumed last round did not exist.** Last round I judged 08-22 (55/56 new cases, 173 Ituri samples, 1,164 alerts, eight Ituri health zones not transmitting contact data) to be an incomplete reporting day and imputed a ~29-case shortfall that would surface later. It did not: the 08-23…08-30 window shows **zero** retrospective harmonisation (§3), and 08-23 came in at 70, exactly my day-of-week estimate of 71. **08-22 was a genuinely low day, not a truncated one.** This is a direct methodological correction: in this series a single low day with thin denominators is more often real low incidence than a backlog, and I no longer add catch-up terms without evidence of a later dump. Removing that phantom term alone accounts for ~29 of last round's 84-case over-shoot at +1.

**4.3 No right-truncation at the anchor.** The anchor day 08-30 is a Sunday, the sitrep for it (N°108) is in the repo and screened, and all seven days of the week 08-24…08-30 are present. Contrast with 08-22 last round, which was both an anchor and a mid-week day. There is nothing to impute for the anchor week — 516 is an observed, complete figure.

**4.4 Testing volume roughly flat, positivity down again.** Ituri positives/samples: 63/248 = 25.4% (08-16), 52/287 = 18.1%, 82/307 = 26.7%, 56/265 = 21.1%, 63/344 = 18.3%, 62/389 = 15.9%, 35/173 = 20.2% (08-22); then **52/152 = 34.2% (08-26), 43/292 = 14.7%, 66/358 = 18.4%, 61/342 = 17.8%, 44/311 = 14.1% (08-30)**. Pooled week to 08-22: 413/2,013 = **20.5%** on 288 samples/day. Pooled 08-26…08-30: 266/1,455 = **18.3%** on 291 samples/day; excluding the low-volume 08-26 outlier, 214/1,303 = **16.4%**. So positivity fell a further ~2–4 pp on flat volume. North Kivu 08-26…08-30: 22/185, 13/185, 12/185, 28/157, 8/199 = 83/911 = **9.1%** pooled, against 11.4–15.8% the week before. Falling positivity on flat volume in both major provinces is the strongest non-count evidence for a real decline. `npi_summary.json` carries **no lab entries for 08-23, 08-24, 08-25** — a three-day hole that keeps me from computing a clean like-for-like weekly positivity.

**4.5 Weekend dip persists but is shrinking with the trend.** Sundays: 07-26 62, 08-02 54, 08-09 87, 08-16 76, 08-23 70, 08-30 59. The last three Sundays fall at 0.921 and 0.843 — consistent with, not additional to, the weekly trend. Because both the anchor week and every forecast week run Monday-to-Sunday, no day-of-week correction is needed this round.

**4.6 Ituri's unallocated deaths keep growing.** Confirmed deaths in Ituri treatment centres carried as "to be allocated" by health zone: 233 (08-22) → 280 → **314 (08-29) → 329 (08-30)** (`context_summary.json` l. 4097). They sit inside the national total, so they do not bias national arithmetic, but they cap any provincial death split and are why I publish no sub-national numbers. Africa CDC's briefs on the data of 27 and 28 August explicitly call for "discordant or 'unventilated' data to be reconciled quickly", and its own briefs for 25–28 August carry inconsistent report numbers (No. 99, 104, 101, 102) — an aggregator-quality warning that reinforces the instruction to prefer INSP.

**4.7 Response-completeness indicators are healthy at the anchor**, which is what makes 516 believable as a real number rather than an under-count: 1,628 alerts recorded in five of six provinces on 08-30 (94.7% verified, 258 validated, 100% investigated) against 1,656 on 08-21 and 1,164 on the low 08-22; national contact follow-up **21,002 of 24,330 = 86.3%**, above the 85% threshold (Ituri 89.4%, Tshopo 100%, North Kivu 84.8%); 254,483 people through points of entry with 98.2% screened.

## 5. DRC — case dynamics (arithmetic)

### 5.1 The daily series since the last anchor (sitrep-derived)

| day | SitRep | cum. cases | new | cum. deaths | new (comm.+CTE) |
|---|---|---|---|---|---|
| 08-22 | N°100 | 5,514 | +56 | 2,642 | +36 |
| 08-23 | N°101 | 5,584 | +70 | 2,680 | +38 (16+22) |
| 08-24 | N°102 | 5,656 | +72 | 2,715 | +35 (18+17) |
| 08-25 | N°103 | 5,713 | +57 | 2,744 | +29 (11+18) |
| 08-26 | N°104 | 5,794 | +81 | 2,786 | +42 (35+7) |
| 08-27 | N°105 | 5,863 | +69 | 2,824 | +38 (23+15) |
| 08-28 | N°106 | 5,945 | +82 | 2,862 | +38 (24+14) |
| 08-29 | N°107 | 6,041 | +96 | 2,911 | +49 (41+8) |
| 08-30 | N°108 | 6,100 | +59 | 2,950 | +39 (19+20) |

Closure verified in §3 on both metrics.

### 5.2 Weekly (Sunday-ending) national confirmed cases

| week ending | cum. cases | weekly new | de-dumped | ratio vs prev. |
|---|---|---|---|---|
| 07-05 | 1,624 | 317 | 317 | 1.224 |
| 07-12 | 1,963 | 339 | 339 | 1.069 |
| 07-19 | 2,423 | 460 | 460 | 1.357 |
| 07-26 | 3,262 | 839 | **567** (= 839 − 272 WHO retro) | 1.233 |
| 08-02 | 3,802 | 540 | 540 | 0.952 |
| 08-09 | 4,381 | 579 | 579 | 1.072 |
| 08-16 | 5,021 | **640** | 640 | 1.105 ← **peak week** |
| 08-23 | 5,584 | **563** | 563 | **0.880** |
| 08-30 | 6,100 | **516** | 516 | **0.917** |

Two-week geometric decline: √(0.880 × 0.917) = √0.8069 = **0.898/week**. Equivalently 516/640 = 0.806 over two weeks → 0.898/week. The peak week is now three weeks behind and unambiguous.

### 5.3 What the *within-week* detail says — the decline is real but is not accelerating

Trailing 7-day totals, day by day: 563 (to 08-23), 551, 505, 504, 488, **487 (to 08-28, trough)**, 527 (to 08-29), 516 (to 08-30). The estimator fell 563 → 487 (−13.5%) and then **rose back to ~516–527 in the last two days**.

Four-day blocks: 08-23…08-26 = 70+72+57+81 = **280** (70.0/day); 08-27…08-30 = 69+82+96+59 = **306** (76.5/day). The most recent four days are **9% higher** than the four before them. In Ituri alone: 08-23…08-26 = 48+61+34+52 = 195; 08-27…08-30 = 43+66+61+44 = 214, again higher.

So the honest read is a **decline of roughly 8–12% per week that has flattened in the last three or four days**, not a collapsing curve. That is precisely why my median (0.92) sits between the two-week observed 0.898 and the flat-periphery build's 0.935, rather than at either end.

Supporting evidence for the decline being real, not a reporting artefact:
- **Positivity down on flat volume** in both Ituri (20.5% → 16–18%) and North Kivu (11–16% → 9.1%) (§4.4). This is a ratio, so it is immune to reporting completeness.
- **Ituri bed occupancy has slack**: 524 patients for 978 beds = **53.6%** at 08-30, and admissions are roughly matched by exits (08-30: 75 admissions, 81 exits including 13 recoveries; 08-29: 117 for 119 including 34 recoveries). A month ago seven Ituri CTEs were simultaneously saturated; now only Bambu and Nizi (plus the Kigonze and Lolwa transit centres) are.
- **Recoveries are accelerating**: 1,200 (08-22) → 1,327 (08-28) → **1,366 (08-29)**, ~165/week, with a single-day peak of 34 on 08-29.
- **Alerts and contact follow-up are strong** (§4.7), so the lower counts are not a surveillance stand-down.

Counter-signals that keep me above 0.898:
- **Geographic expansion has not stopped**: 57 → **60 of 151** health zones in eight days, with **Biena and Manguredjipa (North Kivu) newly affected on 08-26** and **Ganga (Bas Uélé)** now the province's third affected zone.
- **North Kivu is in case-management failure**: bed occupancy **128.2% (282 patients for 220 beds)** at 08-30, 107.3% at 08-28, 105.5% at 08-27, suspected-case beds also exceeded (175 for 142); provincial CFR **67.7%**, the highest in the country; the Matanda CTE is still under construction.
- **Haut-Uélé is stuck at a raised level** with no standards-compliant CTE at Isiro or Wamba, contact follow-up at **68.5%**, point-of-entry reporting completeness collapsed to **36% (4 of 11)** with six points of control transmitting no data, three escaped detainees under active search, and a body snatched from the Pawa CTE and intercepted by police.
- **Bas Uélé has neither a standards-compliant CTE nor a partner supporting case management**, contact follow-up 63.3%, and IPC stock-outs (hydro-alcoholic gel, gowns, hand-washing devices) in Bili, Titule and Bondo.
- **Ituri friction persists**: 20 refusals of isolation on 08-30; 27 ambulances without fuel across six health zones and three out of order; only **1 of 11 strategic crossings (9.09%)** functioning without interruption; IPC ring opening at **47%** with only 94 of 120 households and 4 of 14 (28%, North Kivu) decontaminated; burial resistance at Bambu, Fataki and Mandima with nine bodies not swabbed.
- **No licensed vaccine.** `pharma_summary.json` records only PARTNERS (MBP134 + remdesivir, **60 participants**, 40 at CTE CME and 20 at CTE Elikya), EBO-PEP, and Oxford's Phase I ChAdOx1 BDBV in **50 healthy adults in the UK and Canada**. Nothing here can bend a ~500-case/week curve inside four weeks.
- **WHO's last word (SR14, data as of 08-16) is that transmission "has not entered a clear declining phase"**, with the risk of further internal spread very high. That statement predates both declining weeks, but WHO has published nothing since to update it.

### 5.4 Provincial decomposition — the build behind the median

Provincial cumulatives, all reconciling exactly to the national total at 08-16, 08-23 and 08-30:

| province | 08-16 | 08-23 | 08-30 | wk to 08-16 | wk to 08-23 | wk to 08-30 | recent ratio |
|---|---|---|---|---|---|---|---|
| Ituri | 4,257 | 4,655 | **5,016** | 496 | 398 | **361** | 0.803, then **0.907** |
| North Kivu | 607 | 728 | **836** | 112 | 121 | **108** | 1.080, then **0.893** |
| Haut-Uélé | 139 | 181 | **222** | 26 | 42 | **41** | 1.615, then **0.976** |
| Tshopo | 14 | 15 | **19** | ~1 | 1 | **4** | rising off ~0 |
| Bas Uélé | 1 | 2 | **4** | 1 | 1 | **2** | new zone Ganga |
| South Kivu | 3 | 3 | **3** | 0 | 0 | **0** | closed (last case 29 May) |
| **total** | **5,021** ✓ | **5,584** ✓ | **6,100** ✓ | **640** ✓ | **563** ✓ | **516** ✓ | **0.880, 0.917** |

(North Kivu at 08-23 = 714 at 08-22 + 14 = 728; the daily provincial notifications 08-24…08-30 sum to 7+18+22+13+12+28+8 = 108 and 728 + 108 = 836 ✓. Haut-Uélé at 08-23 = 173 + 8 = 181; 08-24…08-30 = 3+5+5+11+4+7+6 = 41 and 181 + 41 = 222 ✓. Ituri 08-24…08-30 = 61+34+52+43+66+61+44 = 361 and 4,655 + 361 = 5,016 ✓.)

**Forward build.** Ituri at **0.89/week** — between its 0.803 and 0.907 observed ratios, pulled toward the slower figure because Ituri's own last four days rose (§5.3), and supported by WHO SR14's 21-day comparison for Ituri of −4.8% cases and −12.6% deaths. Periphery (North Kivu + Haut-Uélé + Tshopo + Bas Uélé = 155 in the anchor week) held **nearly flat**, easing only ~2%/week: North Kivu is over-saturated with two fresh zones, Haut-Uélé has not turned, Bas Uélé is a new front, but positivity is falling in North Kivu and the Matanda and Isiro CTEs are being built.

- Ituri: 361 → **321 → 286 → 255 → 227**
- Periphery: 155 → **154 → 152 → 149 → 146**
- **Totals: 475 / 438 / 404 / 373**

Implied national weekly factors: 475/516 = **0.921**, 438/475 = 0.922, 404/438 = 0.922, 373/404 = 0.923 — an almost constant **0.92/week**.

### 5.5 Chosen central path and cross-checks

**Median weekly new cases: 475, 438, 404, 373.** Cumulative: 6,100 → **6,575 / 7,013 / 7,417 / 7,790**.

Daily cross-check on +1: 475/7 = **67.9/day** against 73.7/day observed in the anchor week and 76.5/day in the last four days. That is an 8% step down from the week and an 11% step down from the last four days — deliberately, because the last four days include the 96 of Saturday 08-29, the single highest day since 08-18, and the three Sundays 76 → 70 → 59 show the underlying level still falling.

Top-down cross-check: 516 × 0.92⁴ = 516 × 0.7164 = 370 at +4, against the build's 373 ✓ (0.8% apart).

**Why not 0.898 (the raw two-week observation) as the median.** It would give 463/416/373/335, a +4 cumulative of 7,687. The gap to my 7,790 is only 103 cases (1.3%), so the choice is not material to the cumulative bands; but 0.898 assumes the periphery declines as fast as Ituri, and North Kivu, Haut-Uélé, Tshopo and Bas Uélé have between them shown three straight weeks of flat-to-rising counts, three newly affected health zones in eight days, and the worst case-management indicators in the country. The 0.898 path sits comfortably between my median and `lo50`.

**Why not a plateau at ~516 as the median.** Two consecutive complete weekly declines, falling positivity on flat volume in both major provinces, bed slack in Ituri, accelerating recoveries and healthy alert/follow-up denominators. A sustained plateau (r = 1.00) gives a +4 increment of 2,064 — that is my `hi50`, not my median.

**Why not a steep decline as the median.** Sustaining 0.80/week gives a +4 increment of 1,219 — that is my `lo50`/`lo90` region. Nothing in the response has changed step-wise: no vaccine, no new licensed therapeutic, North Kivu over capacity, ring opening at 47%, one of eleven Ituri strategic crossings working.

## 6. DRC — CFR / deaths (arithmetic)

Cumulative reported CFR: 44.1% (07-26) → 44.9% (08-02) → 45.9% (08-09) → 47.36% (08-16) → 47.99% (08-23) → **48.36% (08-30)**. Weekly increments +0.8, +1.0, +1.5, +0.63, **+0.37** pp — clearly decelerating.

Marginal (weekly) reported deaths ÷ weekly reported cases:

- to 08-02: 270/540 = **50.0%**
- to 08-09: 304/579 = **52.5%**
- to 08-16: 367/640 = **57.3%** ← peak
- to 08-23: (2,680 − 2,378) = 302 / 563 = **53.6%**
- to 08-30: (2,950 − 2,680) = 270 / 516 = **52.3%**
- pooled last three weeks: 939/1,719 = **54.6%**; last two weeks: 572/1,079 = **53.0%**

The marginal CFR peaked with the cases and has eased for two straight weeks.

**Mix drivers, in both directions.**
*Upward:* North Kivu carries a **67.7% cumulative CFR** on ~21% of national weekly cases, at 128% bed occupancy. Bas Uélé is 3 deaths on 4 cases (75%). The **community-death share rose**: of the 270 confirmed deaths in the week to 08-30, **171 (63.3%)** were community deaths confirmed by post-mortem swab, against 43.9% on 08-20 — i.e. 171 of the 516 new confirmations (33%) were people already dead when confirmed. Nine bodies could not be swabbed at all for community resistance.
*Downward:* Ituri's marginal CFR is 186/361 = **51.5%** and its cumulative CFR of 45.3% is the lowest of the large provinces; Ituri has bed slack and is discharging 13–34 recoveries a day; Haut-Uélé's cumulative CFR is 43.7%; the Matanda and Isiro CTEs are being built.

I take marginal CFRs of **0.531, 0.525, 0.520, 0.520** — the last two weeks' level with a mild continued ease, and slightly above 0.52 at +1 because **deaths lag cases**: the +1 window resolves cases confirmed in the higher-incidence weeks to 08-23 and 08-30.

475 × 0.531 = 252; 438 × 0.525 = 230; 404 × 0.520 = 210; 373 × 0.520 = 194.

**Median new deaths: 252, 230, 210, 194.** Cumulative: 2,950 → **3,202 / 3,432 / 3,642 / 3,836**.

Cross-check against the deaths series in its own right: weekly deaths 367 → 302 → 270 (ratios 0.823, 0.894, geometric 0.858). My path implies 252/270 = 0.933, then 0.913, 0.913, 0.924 — a **slower** decline than deaths have actually shown, which is the correct conservative direction given the lag.

Implied cumulative reported CFR: 3,202/6,575 = 48.70%; 3,432/7,013 = 48.94%; 3,642/7,417 = 49.10%; 3,836/7,790 = **49.24%** — extending the observed 47.36 → 47.99 → 48.36 trajectory at a decelerating +0.34, +0.24, +0.16, +0.14 pp/week, matching the observed deceleration of +0.63, +0.37. Bounded above by the resolved-outcome ratio 2,950/(2,950 + 1,366) = **68.35%**.

## 7. Interval construction

Bands are placed on the **cumulative increment** from the anchor, so cumulative ≥ anchor by construction, and the median cumulative path is exactly anchor + running sum of the "new" medians:
6,100 + 475 = 6,575; + 438 = 7,013; + 404 = 7,417; + 373 = 7,790 ✓
2,950 + 252 = 3,202; + 230 = 3,432; + 210 = 3,642; + 194 = 3,836 ✓

Cumulative bounds are quantiles of the **total** increment, not sums of per-week bounds (summing bounds would over-widen). I parameterise scenarios by a sustained weekly factor *r* applied to the anchor week of 516: T(r) = 516·(r + r² + r³ + r⁴).

| r | T(r) at +4 | scenario |
|---|---|---|
| 0.65 | 787 | |
| **0.68** | **~870** | post-peak collapse: chains genuinely broken in Ituri, Isiro cluster closed, North Kivu contained — or a reporting interruption |
| 0.80 | 1,219 | |
| **0.85** | **1,398** | decline steepening to ~15%/week, i.e. the 08-23 week's 0.880 hardening |
| 0.898 | 1,551 | the raw two-week observation, sustained |
| **0.92** | **1,683** | **median** (build in §5.4 gives 1,690) |
| 1.00 | 2,064 | **hi50**: plateau at ~516/week resumes — the last-four-days flattening (§5.3) proving to be the signal rather than noise, with North Kivu and Haut-Uélé compensating for Ituri |
| 1.10 | 2,634 | sustained re-acceleration |
| 1.10 + dump | ~2,900 | **hi90**: Haut-Uélé/Bas Uélé/Tshopo becoming genuine second fronts along the Isiro–Pawa–Buta–Ganga axis, North Kivu's over-saturated CTEs seeding onward transmission, and/or another 272-scale database integration |

I set `lo90` at +4 to **1,050** rather than 870, because two clean weeks of complete data plus a 2026-08-30 anchor with zero right-truncation make a 32%/week collapse less credible than it was a week ago; and `hi90` to **2,800**, right-skewed because every large artefact in this outbreak has pushed reported counts *up* (the 272-case July dump), while the two most recent artefacts corrupted the series *downward*.

**Case grid (cumulative increment from 6,100):**

| h | median | lo50 | hi50 | lo90 | hi90 |
|---|---|---|---|---|---|
| +1 | 475 | 415 | 545 | 345 | 665 |
| +2 | 913 | 790 | 1,055 | 610 | 1,320 |
| +3 | 1,317 | 1,110 | 1,545 | 830 | 2,010 |
| +4 | 1,690 | 1,400 | 2,070 | 1,050 | 2,800 |

90% cumulative-case widths: 320 → 710 → 1,180 → 1,750. 50% widths: 130 → 265 → 435 → 670. "New"-row 90% widths: 320 → 360 → 390 → 415; 50%: 130 → 145 → 160 → 170. All monotonically widening. The +1 "new" band of 345–665 corresponds to r ∈ [0.67, 1.29] for a single week, against observed weekly ratios that have ranged 0.88–1.36 and weekly totals of 540, 579, 640, 563, 516 — wide enough for one week of daily noise (recent daily range 56–103) plus a possible dump.

Death bands compound case uncertainty with a marginal-CFR range of **~0.485–0.60** applied corner-to-corner (against an observed weekly range of 50.0–57.3% over the last five weeks, Ituri's marginal 51.5%, and North Kivu's cumulative 67.7%), plus an extra death-only harmonisation stream in the upper tail. 90% cumulative-death widths: 220 → 495 → 820 → 1,190; 50%: 90 → 185 → 300 → 445. "New"-row 90%: 220 → 245 → 265 → 280; 50%: 90 → 105 → 120 → 130.

Implied cumulative CFR at the band corners, pairing lo-with-lo and hi-with-hi (weekly case and death errors are strongly correlated):
+1 48.41–49.37%, +2 48.36–50.40%, +3 48.34–51.42%, +4 48.39–52.25%. The whole grid lies in **48.3% – 52.3%**, straddling the anchor's 48.36% and bounded above by the recent marginal 52.3–57.3% and far below the resolved-outcome 68.35%. Mismatched corners (lo deaths with hi cases → 38.9%) are *not* intended as joint scenarios and fall below anything observed since 20 June.

Intervals are **very slightly wider than last round's at +1** (case 90% width 320 against 430 — narrower, because the +1 window is now 7 days rather than 8 and the anchor is untruncated) but **narrower at +4** (1,750 against 2,400). The narrowing is justified by: (a) two consecutive complete weekly observations of the same direction rather than one; (b) an anchor day that is a complete Sunday with an exact provincial reconciliation and zero retrospective harmonisation across the whole eight-day window (§3); (c) a decline rate that three independent estimators now agree on (weekly ratios 0.880/0.917; Ituri 0.803/0.907; positivity down in both major provinces). They remain wide in absolute terms because **WHO has published nothing since data as of 08-16**, so neither declining week has an independent weekly reconciliation, because the last four days flattened, and because the repo cannot separate falling positivity from a widening test-referral threshold.

### Uganda

Outbreak declared over 2026-07-28; last confirmed case 2026-06-21; 0 contacts under follow-up with 821 of 831 contacts having completed 21-day follow-up; the MoH dashboard has not moved in **35 days**; Africa CDC retains 20 / 2 as historical totals only, explicitly excluded from DRC operational indicators. Median **0** new cases and 0 new deaths at every horizon; cumulative frozen at **20 / 2**. The entire forecast lives in the upper tail as a **re-introduction hazard**.

Hazard estimate from in-repo data. `numerical_data_uganda_cases.csv` records `0,20` for every day from 2026-06-22 to 2026-07-28 and the dashboard has not moved since, giving **72 consecutive days (10.29 weeks) of zeros** from 2026-06-21 to forecast_date. Two estimators:
- Jeffreys/Gamma(0.5, 10.29) posterior on 0 events: mean 0.5/10.29 = **4.9%/week**; median ≈ 0.2275/10.29 = **2.2%/week**.
- Rate-ratio: in its first ~5 weeks Uganda imported 15 cases while DRC's cumulative reached 1,048 (≈1.4%). Since 06-21 DRC has added 6,100 − 1,048 = **5,052** cases; at 1.4% that predicts ~71 importations against **0 observed**, so the effective import ratio has collapsed by >98%.

I take **≈4.0%/week** — below last round's 4.5% because another week of zeros has accrued, because Ituri's incidence is now falling for a third week, and because point-of-entry throughput is high with 98.2% of 254,483 travellers screened; but above the Jeffreys median because WHO states Uganda "remains at high risk of reintroduction because of the ongoing outbreak in the neighbouring Democratic Republic of the Congo", Africa CDC keeps naming **Mahagi, Aru and Ariwara** as sustaining cross-border risk, and the June importation came via a **truck driver on the DRC–Uganda international route**, a channel unaffected by the epidemic's westward drift into Haut-Uélé and Bas Uélé.

At 0.71 / 1.71 / 2.71 / 3.71 weeks beyond forecast_date, P(no confirmed case) = exp(−0.04 t) ≈ **0.972 / 0.934 / 0.897 / 0.862** — all comfortably above 0.75, so the 25th *and* 75th percentiles are both 0 at every horizon. That is the calibrated answer, not a degenerate one. P(≥1 importation) = 2.8% / 6.6% / 10.3% / 13.8%.

The 95th percentile is set from that hazard times Uganda's own cluster experience (15 imported → 5 local, ≈0.33 secondary cases per importation, with a fat tail — the May Kampala cluster produced four health-worker cases). Cumulative case hi90 = **21 / 22 / 23 / 24**; "new" case hi90 = 1 / 1 / 2 / 2. At +1 the strict 95th percentile is 20 (P(0) = 0.972 > 0.95); I publish 21 because the hazard estimate is itself uncertain and a near-zero median must not collapse the upper bound to zero. Death hi90 tracks Uganda's observed CFR of 2/20 = 10.0% with room for a pre-admission community death: cumulative **2 / 3 / 3 / 4**, i.e. 4/24 = 16.7% at the +4 corner — above Uganda's 10% but near WHO's confirmed-plus-probable 3/21 = 14.3%, and defensible at a 95th percentile because importations are detected late. At +1 a death requires both an importation and a fatal outcome, a joint probability under 1.5%, so cumulative deaths hi90 stays at 2.

Uganda's hi90 numbers are unchanged from the prior round at each horizon despite horizons being seven days longer, because the extra week of zeros and Ituri's third declining week offset the longer window. Integer granularity makes the Uganda bands non-decreasing rather than strictly widening; that is the tightest widening achievable on integers.

## 8. Scoring the prior round

`forecasts/numbers/2026-08-25.csv` horizon +1 targeted **2026-08-30** from anchor 08-22 (8 days). Realised, from INSP SitRep N°108: cases **6,100**, deaths **2,950**; increments **586** and **308**.

| target | prior median | prior 50% | prior 90% | **realised** | verdict |
|---|---|---|---|---|---|
| DRC new cases, 08-23→08-30 | 670 | 590–760 | 480–910 | **586** | **just below lo50** (by 4), inside 90% |
| DRC cases cumulative 08-30 | 6,184 | 6,104–6,274 | 5,994–6,424 | **6,100** | **just below lo50** (by 4), inside 90% |
| DRC new deaths, 08-23→08-30 | 360 | 310–415 | 240–520 | **308** | **just below lo50** (by 2), inside 90% |
| DRC deaths cumulative 08-30 | 3,002 | 2,952–3,057 | 2,882–3,162 | **2,950** | **just below lo50** (by 2), inside 90% |
| Uganda cases / deaths cumulative | 20 / 2 | 20 / 2 | 20–22 / 2–3 | **20 / 2** | on median |
| Marginal CFR call (0.54 for +1) | — | — | — | 308/586 = **52.6%** | 1.4 pp high, good |

All four DRC targets landed a few units below `lo50` and comfortably inside the 90% band — a systematic, coherent over-shoot rather than four independent misses. Two causes, both now fixed:
1. **The phantom catch-up.** I added 29 cases and 9 deaths for an assumed incomplete 08-22 that never materialised (§4.2). Removing it: median 641 cases / 351 deaths against realised 586 / 308.
2. **Over-damping the turn.** I applied 0.961/week when the realised factor was 0.917 and the prior week's had been 0.880. Applying 0.917 to the same 593 baseline would have given 544 for the seven days plus the Sunday, i.e. close to realised.

The 08-25 round's date arbitration and anchor (5,514 / 2,642 at 08-22) were **right** and are confirmed by N°101's continuation. Its Sunday-08-23 estimate of 71 was almost exact (realised 70). Its provincial reconciliation was exact.

**Round-by-round bias record:** 07-28, 08-04, 08-11 failed **low** (assumed plateau while the series ran hot); 08-18 failed **high** (accepted acceleration in the week the series turned); 08-25 failed **high** (damped the turn). The pattern is that I lag the true inflection by about one round. This round I therefore set the median at the *observed* decline plus only a small structural allowance for the flat periphery (0.92 against 0.898), rather than the large damping I applied last time (0.955 against 0.880).

## 9. Key assumptions

- INSP keeps publishing daily and the confirmed-case definition is unchanged. It has missed 12 and 26 Jun, 2 and 16 Jul, 28-29 Jul; consolidated totals absorbed every gap, so gaps shift timing not level. Separately, the **repo's extraction pipeline** produced column shifts on 08-23, 08-27, 08-29 and 08-30 and remains broken for 08-05/06 and 08-12–14; I assume the reports themselves stay available and are reconciled retrospectively.
- **6,100 / 2,950 belongs to reporting day 2026-08-30** (SitRep N°108), with cases taken from the sitrep narrative because the CSV cell is corrupted, verified by the exact provincial case reconciliation and by 2,911 + 39 = 2,950 (§3).
- **The week 08-24…08-30 is complete**, not right-truncated: the anchor is a Sunday, its sitrep is in the repo, all seven days are present, and the eight-day window shows zero retrospective harmonisation. If instead a backlog surfaces in the next fortnight, my median is low by whatever that backlog contains — that scenario lives between `hi50` and `hi90`.
- The 08-25 cumulative-deaths discrepancy (CSV 2,755 vs sitrep 2,744) is a transient extraction fault that cancels by 08-26 and does not affect weekly totals or the anchor.
- Haut-Uélé, Tshopo, Bas Uélé and South Kivu continue to be counted **inside** the national total as they are at the anchor.
- South Kivu contributes nothing (last case 29 May 2026).
- Positive re-samplings continue to be excluded from "new confirmed cases".
- No licensed vaccine becomes available inside the window; PARTNERS (60 participants), EBO-PEP and Oxford's Phase I ChAdOx1 BDBV (50 healthy volunteers, UK/Canada) remain trials of tens of participants.
- Uganda's border measures and point-of-entry screening remain in place; nothing in `npi_summary.json` records their lifting after the end-of-outbreak declaration.
- The medevacked case in Europe stays excluded.

## 10. Where the data were too thin for a defensible forecast

- **No WHO weekly newer than SR14 (data as of 2026-08-16).** WHO is now 14 days behind the anchor and has not commented on either declining week; its last published judgement is that transmission "has not entered a clear declining phase". Neither of the two weeks that drive this forecast has an independent reconciliation. This is the single largest remaining uncertainty and is why the +2…+4 bands stay wide.
- **Whether the last-four-days flattening (306 against 280 in the preceding four) is noise or the end of the decline.** One Saturday of 96 cases dominates it. The 90% band spans r ∈ [0.68, 1.10+] precisely because four days cannot settle it.
- **A three-day hole in the laboratory series** (no `npi_summary.json` lab entries for 08-23, 08-24, 08-25) prevents a clean like-for-like weekly positivity comparison; the 08-26 figure (52 positives on only 152 samples, 34.2%) is a volume outlier that distorts any short pooling window.
- **Positivity vs referral thresholds.** Ituri positivity fell from ~20.5% to ~16–18% on flat volume. That is consistent with declining transmission, but also with a widening of who gets tested. The repo does not let me separate them.
- **North Kivu's trajectory is genuinely ambiguous.** Weekly counts 112 → 121 → 108 with two newly affected health zones, 128% bed occupancy, a 67.7% CFR and pooled positivity that *fell* to 9.1%. Rising capacity strain and falling positivity point in opposite directions; I held it flat as the least-committal reading.
- **Sub-national forecasts.** I used the provincial decomposition to build the national path but publish no provincial numbers. **329 Ituri treatment-centre deaths remain unallocated by health zone** at 08-30 (233 on 08-22), Africa CDC's own briefs for 25–28 August carry inconsistent report numbers and call for discordant data to be reconciled, and Bas Uélé has four cases across three zones.
- **Provincial death reconciliation closes to within 1** (2,949 vs 2,950), most likely a Tshopo 8→9 move; cases close exactly.
- **Suspected/probable cases.** The suspected series in `DRC_numerical_data_daily.csv` is non-monotonic and definitionally unstable; `national_cumulative_suspected_deaths` has been empty since 11 July and `national_cumulative_suspected_cases` / `..._under_investigation` since 04 August. Not forecast.
- **Uganda's central path** carries essentially no information beyond "zero, and the outbreak is closed". The published upper bounds are a stated importation hazard, not an extrapolation, and should be read as such. The dashboard has been static for 35 days, so I cannot distinguish "no cases" from "no updates" — though Africa CDC's independent confirmation through 28 August that Uganda remains a closed historical total makes the former far more likely.
- **True incidence and true CFR.** With 63.3% of the week's confirmed deaths ascertained post-mortem in the community, nine bodies unswabbable for community resistance, 20 isolation refusals in one day in Ituri, only 47% of expected IPC rings opened, Haut-Uélé point-of-entry completeness at 36% and contact follow-up at 63–69% in Haut-Uélé and Bas Uélé, reported counts are a lower bound on infections and the reported CFR (48.36% cumulative; 68.35% among resolved outcomes) is inflated by death-biased ascertainment. Only the *reported* series is forecast.
