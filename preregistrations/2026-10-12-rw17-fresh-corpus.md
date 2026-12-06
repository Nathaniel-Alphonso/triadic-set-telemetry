# The RW-17 Fresh-Corpus Amended-Construction Pre-Registration: the One-Sheet

Status: DRAFTED Oct 12 2026; STAMPED Oct 12 2026. The four element stamps + the corpus-plan stamp were already received (the recorded element-stamp act of the development record); this sheet consolidates them into the pre-registration the testing runs under. House rules bind: the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; pre-register before build; the candidate table closes at this ONE candidate, no fallback combinations; findings presented, never adjudicated. The bytes pin at the stamp and are never edited after (the pinned-sheet precedent of record; amendments ride the record as the stamp's own acts).

## S1 THE CANDIDATE (one; the table closes here)

1.1 The statistic. Per leg, D = max over the leg's ARMED sides of the side z-score:
- Side C = maxPRsig (G3_pr), z_C = (maxPRsig - mu_C)/sigma_C;
- Side F = minS (G4_rev_minS, RAW, higher-is-positive: the recorded polarity governs, never the successor sheet's recorded typo), z_F = (minS - mu_F)/sigma_F;
- the baselines (ddof=1) from the leg's census-applied CALIBRATION HALF clean docs only; the held-out half never touches any baseline.

1.2 The arming table (STAMPED at the recorded element-stamp act; from recorded prior evidence only, the single-direction readings; arming pinned BEFORE any fresh data, family-scoped):

| Fresh leg | Side C | Side F | Prior evidence |
| --- | --- | --- | --- |
| math (gsm-family) | ARMED | ARMED | the recorded readings: both sides separate on the gsm leg |
| code (he-family) | UNARMED | ARMED | the recorded readings: the ceiling side FAIL on the he leg, the ceiling blind on code-family legs |
| prose (17p-family) | ARMED | ARMED | the recorded readings of the development record |
| p2 (p2-family) | ARMED | ARMED | the recorded readings of the development record |

An unarmed side contributes minus infinity to D (D_code = z_F). Cost owned honestly: if the fresh code corpus would have shown C-separation, this pre-reg has surrendered that coverage; arming is prior-evidence-driven, never fresh-data-driven.

1.3 The operating point: THRESHOLD-ON-D (the level-set rule; the RW-16 per-side Bonferroni rectangle is RETIRED). One threshold per leg: t_leg = the calibration half's clean-D empirical (1 - alpha) quantile (alpha = 5%; the pinned `_quantile` linear interpolation); fire iff D >= t_leg. Since D = max(...) >= t iff some armed side >= t, the fired region is a level set of D: the calibration half's own combined fire count is at most ceil(alpha*n_calib) by construction, whatever the side correlation, whatever the leg size. The BINDING operating alpha stays deferred to the theta-wiring pre-registration (the R16-D2 ruling unchanged).

1.4 The bar (separation), inherited verbatim. The held-out 2-sigma bar on D per leg (the leg's own 8 live fixtures as positives vs the held-out half's census-applied clean docs as negatives): PASS_2SIGMA iff the sigma-gap >= 2.0; the +/-0.02 jitter clause (below-bar near-misses typed INCONCLUSIVE-FROM-JITTER); the above-bar near-bar FLAG; the per-half population guard (at least 5 per ARMED side per half, else INCONCLUSIVE-POPULATION-GUARD).

1.5 The falsifier (cost), inherited binding. Any leg's held-out-half combined clean fire-rate over the 5% coarse guard kills the candidate even if every gap passes: fires over ceil(0.05*n_held) means CANDIDATE-KILLED-FALSE-ALARM-BUDGET; the one-sided 95% Wilson upper reported per leg (the small-leg honesty).

1.6 The catch/budget tradeoff clause (the STAMPED form at the recorded element-stamp act). The gates are the BAR + the BUDGET (both hard, as RW-16); loop catches are DIAGNOSTIC, never a gate. The standing loop-floor overlap line: every leg's output carries the count of held-out clean docs at/above the easiest loop's D (the recorded decomposition of the development record); phenomenon beta (the irreducible overlap) is ALWAYS VISIBLE, never silent, never adjudicated away. When the catch-8/8 point and the budget conflict on a leg, the budget governs the verdict and the overlap line names the cost.

1.7 Element 5: THE SECONDARY READOUT (STAMPED to ride; reported on every leg, NEVER gating).
- SEC-1 the PR-signature persistence: N_band = #{steps s : PR_sig(s) >= 0.90*maxPRsig(doc)}; R_band = the longest consecutive in-band run (the loop hypothesis: loops re-read many steps near the ceiling; clean ceiling docs spike once);
- SEC-2 the ceiling position: argmax_s PR_sig(s) / n_steps (the commitment-boundary hypothesis);
- SEC-3 the two-tier annotation: t_esc = the calibration half's clean-D (1 - 0.01) quantile (alpha_esc = 1%, pinned); escalation counts reported per leg (the alarm tier at t_leg; the escalation tier at t_esc, decoupling the budget from the report's richness);
- SEC-4 the co-elevation annotation: per fired doc, whether EVERY armed side exceeds its own calibration (1 - 0.025) quantile (conjunction as severity annotation, never as the firing rule);
- per-side raw z reported on every leg regardless of arming (diagnostics).

Development-data disclosure (the honesty line): the pair (the recorded single-direction readings) and these features (the recorded forensics of the development record) were developed against the RECORDED walks; the fresh corpora are the DISJOINT adjudication, the design intent of the staged acts. The SEC readings are the graduation evidence: if phenomenon beta recurs, the refinement graduates in its own pre-reg; if not, the SEC lines stand as the specificity baseline.

1.8 The census + typings + verdict. The 35-doc census class is recorded history; the FRESH corpora carry their OWN censuses (EOS@step0 docs censused at readout; the fail-loud premise verification inherited: a censused doc with a materialized generation is a hard exit). Typings inherited verbatim: PASS_2SIGMA / FAIL / CANDIDATE-KILLED-FALSE-ALARM-BUDGET / INCONCLUSIVE-{POPULATION-GUARD, FROM-JITTER}; KILLED dominates a guard typing. The presented candidate verdict: PASS_2SIGMA-ALL-FOUR-LEGS iff every leg's bar AND budget pass; else as measured, carrying the caveat lines: the development-data disclosure, the fresh-census line, the fixed-fixtures line (the same 10 loop fixtures ride every leg; the fresh test is of the negative population + the operating point; the positives are fixed).

## S2 THE CORPORA (the stamped plan; the scales proposed for the pinning stamp)

Four fresh legs, genuinely NEW documents (the recorded determinism law: fresh data can only mean new prompts, never re-walks of old ones); the 10 loop fixtures ride each leg unchanged (instrument built-ins):

| Leg | Source pool (pinned in the corpus build spec) | Build scale (proposal) | Rationale |
| --- | --- | --- | --- |
| math | GSM8K TRAIN split (7,473), seeded deterministic sample, disjoint from the walked 1,319 test docs | 1,000 | halves ~500; the 5% budget's Wilson upper ~6.9%, single digits |
| code | a never-walked code-problem set (the basic-python-problem class; the exact source + selection rule pinned in the build spec), labeled by the standing 3-rep majority rejudge (the triadic_rejudge.py discipline; the fresh labels file is the code leg's labels of record) | 400 | code sets are scarce; halves ~200; Wilson upper ~8.2%, the honest granularity limit, reported |
| prose | new documents from the build_prose_fixtures.py families (the 17-P families), seeded | 620 | lands ~600 clean after the family's ~1% empty rate |
| p2 | new documents from the build_p2_manifest.py families, seeded | 750 | lands ~600 clean after the p2-family's ~18.3% empty rate (the fresh rate is MEASURED, never assumed) |

Every corpus builder runs under the pre-register-before-build law: its own one-sheet build spec (source pool, selection rule, seed, scale, census discipline, acceptance) drafted + stamped BEFORE the build; document selection deterministic, zero selection freedom. Walks: the RECORDED v32.2.1 UNTOUCHED, fresh tags (pinned in the build specs; distinct from every recorded tag), the recorded walk discipline (banner-first, console SHAs, the over-100-MB host-side route). Estimated cost at ~17 s/doc: ~13 h total host-side (math ~4.7 h / code ~1.9 h / prose ~2.9 h / p2 ~3.5 h), the host's call to split across nights. The doc-split (pinned BEFORE the walks): parity on the fresh doc ids, the even ids = calibration, the odd ids = held-out (the recorded doc-split law re-pinned for the new legs; the census applied BEFORE the split; a non-int doc_id a hard exit; the loop fixtures' string ids exempt).

## S3 THE HONEST BOUNDARIES

1. The candidate-selection caveat is CURED in the design sense (development data and adjudication data are disjoint populations); the disclosure rides every verdict anyway; the record never claims amnesia.
2. Phenomenon beta is PRE-NAMED as the risk: the old corpora's irreducible overlap (17p floor 7.8652%, p2 19.1781%, the he buried loop 23.1707% for catch-8/8) may recur; if it does, the budget governs (S1.6) and the SEC readings are the next design input (S1.7).
3. Eliminate is NOT promiseable (the record's honest-residual law): the aim is a budget-passing operating point + NAMED, VISIBLE overlap when it occurs.
4. The positives are FIXED (the same 10 fixtures): loop-catch coverage is measured, never guaranteed.
5. The code leg's granularity (halves ~200) is owned honestly; the Wilson upper rides; a code-leg kill on a few fires is noisy by construction and reported as such.
6. The datum constant of the program UNMOVED (the datum form): nothing here wires; the binding operating alpha lives at the theta-wiring pre-registration, reached ONLY by a candidate that passes the bar AND the budget.

## S4 SEQUENCING

1. THIS SHEET, the single stamp of record (bytes pinned, never edited after);
2. the four corpus build specs drafted + stamped (one-sheets: source, rule, seed, scale, census, acceptance);
3. the builders built + accepted (the build_* precedent);
4. the host-side walks (four fresh legs, the recorded walk discipline);
5. the readout tool amendment (the doc-split build of record + threshold-on-D + the arming table + the SEC block; its own acceptance families + real-cache control; the current builds preserved);
6. delivery + the SINGLE adjudication command (the four fresh caches ONCE; the split lives inside the tool);
7. the verdict presented for the stamps of record. Theta wiring in its OWN pre-reg only if bar AND budget pass; the D-FW6 second stage per its own sequencing.

## S5 COMPLIANCE

The datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated (t_leg is a calibration artifact measured at adjudication, never a datum move); pre-register-before-build throughout; the candidate table closes at this ONE candidate, no fallback combinations; findings presented, never adjudicated.
