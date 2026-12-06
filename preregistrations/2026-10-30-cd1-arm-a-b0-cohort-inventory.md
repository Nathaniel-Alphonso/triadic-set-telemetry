# The CD-1 Arm A B0 Pre-Registration -- the Cohort Inventory + Certification Build (the one-sheet)

> **Status: STAMPED Oct 30 2026 (the recorded pinning act; the drafted bytes frozen at the stamp).** Drafted Oct 30 2026, zero-GPU, zero decodes, from-cache, host-side (laptop-side, the rw17 precedent). The stamped ladder above this sheet: 0a the 17-C adjudication (the stamps), 0b the Arm A sheet pinned (`14dbedda...`, bytes frozen at the pin), 0c the Phase-1 build spec stamped (`0c886741...`, authorizing the builds). This pre-reg pins B0's own execution protocol; NOTHING runs until the stamp on this sheet. the datum constant of the program unmoved (the datum form); no level-sets set, moved, or adjudicated; the tool prints no verdicts -- the inventory is a receipt, findings presented, never adjudicated, the stamps decide.

## 1. What B0 answers

B0 converts the recorded label exports + the recorded caches into the certified cohort inventory: every committed quantity span resolved to its t_0, both cohorts bound with matched pairs, the coverage-boundary exclusions counted, the layer convention certified from the cache bytes, V_num pinned per leg. **The population honesty lands here, before any measurement (the honest-population law).**

## 2. The inputs, every pin asserted fail-loud at load (the pin-tail law: a wrong tail a hard exit; the observed full shas recorded in the export -- never hand-typed, never invented)

- **17A-RAW** `triadic_checker_offline_pass_v1.json` (`d2a0ca57...`, 646,076 B)
- **17A-CHAT** `triadic_checker_chat_v1.json` (`aad029cc...`, 64,811 B)
- **17P2** `triadic_p2corpus_offline_pass_v1.json` (`b862e00b...`) + its per-doc record (`966fa4da...`)
- **The math-leg r2 cache of record** `triadic_t2_cache_rw17-math-r2_bfloat16_bos.jsonl` (pin `11004cd1...be5d2`, 1,010 records)
- **The p2-leg caches of record** `triadic_t2_cache_rw17-p2-fresh_bfloat16_bos.jsonl` (full sha in the Arm A sheet) + `triadic_t2_cache_rw17-p2-fresh3_bfloat16_bos.jsonl` (full sha in the Arm A sheet) -- the join generation resolved doc-for-doc against the provenance per-doc record and NAMED in the export, never guessed
- **The tokenizer file of record** (the model of record's `tokenizer.json`) -- read for the V_num pin only; its SHA-256 asserted at load from the console line, never hand-typed
- **The cache-record schema pins** (asserted per record, a mismatch a hard exit): fields `key/leg/doc_id/bos/instrument/prompt_len/stop_reason/n_gen_steps/n_content_steps/walk_ids/steps/commits/hidden_*`; the steps rows carry `steps.id` + the monitor columns + `hidden_b64`; a thin rider REFUSED (empty hidden_b64 on a full-cache read = a NAMED premise violation, never silently accepted)

## 3. THE FIELD-MAP CERTIFICATION PROTOCOL -- the new law this pre-reg adds (forced by the record's own never-guess law)

The checker exports' **field names are not recorded in the record** -- the record banks their RECEIPTS, not their record layouts. B0 therefore runs in TWO passes:

- **PASS 1 -- THE CENSUS (read-only, zero writes):** the builder reads the four label exports and prints their structure census -- top-level keys, per-doc record fields, the per-doc record fields, the per-class counts as the bytes type them. NOTHING is mapped yet.
- **THE RECONCILIATION GATE:** the proposed field map (the record's concepts -- genuine slips, spans/positions, the derivation-path evidence, the provenance classes -- bound to the census's field names) is accepted ONLY IF the census-derived counts reconcile EXACTLY with the recorded receipts: **239 raw + 18 chat genuine slips; the slip-rate receipts 5.76% raw / 7.17% chat; the P2 provenance-class census over {PROMPT, DERIVED-VERIFIED, DERIVED-SLIP, UNTRACED}**. A map that reproduces the recorded counts is the accepted candidate. **A map that does not is NOT a discarded concept -- it is a WRONG BINDING, and the tool exits with a MISMATCH RECEIPT: the named divergences (which concept, which field, the derived count beside the recorded count), the record untouched, nothing thrown away.** The map is revised from the census's own evidence, re-presented for the stamp, and the gate re-runs. The exit's meaning is DATA-INTEGRITY ONLY: the inventory never runs on an unverified map -- never silent, never a verdict on the concept. **The ONE case that is not a map revision:** if the census shows the export carries NO field able to carry a record concept at all (a missing span field, a missing path-evidence field), that is a COVERAGE DISCOVERY -- a record-level finding presented at the door per the item-52/53 precedent (the manifest expectation corrected by the file's own structure), the stamps decide, nothing silently dropped.
- **THE STAMP PINS THE MAP:** the census + the candidate map print at the door; the stamp freezes the map into the builder (a v1.0.1 amendment, the map + census appended to the tool's own record); only then does PASS 2 run.
- **PASS 2 -- THE INVENTORY** (the acts of section 4).

## 4. The inventory acts (Pass 2, in order)

1. **The t_0 resolution:** every committed quantity span resolved to its t_0 in the cache steps (the t_0 law: the FIRST numeric token of the committed quantity span; never the equality sign; never the span mean). An unresolvable span is a hard exit NAMED -- never skipped.
2. **The cohort binding:** AA1 (UNTRACED quantity spans as positives; matched DERIVED-VERIFIED spans **in the same docs** as negatives) and AA2 (the 239 raw + 18 chat genuine slips as positives; matched clean commitments **in the same docs** as negatives).
3. **The regime typing:** every step's typing carried from the checker's derivation-path evidence (the circularity guard -- never a candidate statistic; no candidate statistics exist yet at B0 by construction).
4. **The coverage-boundary count:** commitment steps whose operands are prompt-side (their states not recorded -- prompt positions are never the emission boundary) counted and named as BHOB's out-of-coverage class, excluded from its denominator, never silently dropped.
5. **The layer certification:** which layer's state rides `hidden_b64` per step -- read from the cache bytes (the strided-vs-fixed question settled from the bytes, never assumed), pinned in the export.
6. **The V_num pin:** the numeric token list per leg read from `tokenizer.json`, recorded in the export, never hand-typed.
7. **The honest-population receipt:** the cohort counts as measured, beside the recorded receipt counts; if a cohort reads too small to carry a read, that receipt is presented and the stamps decide -- never silently powered through.

## 5. The output contract

`cd1_arm_a_cohort_inventory_v1.json` -- deterministic sort_keys JSON, one export, containing: the input pins (observed full shas); the frozen field map + the census; the cohort tables (every span's doc_id, leg, span, t_0, cohort, regime typing, matched-pair id); the coverage-boundary exclusions (counted, named); the layer certificate; the V_num pins; the join-generation naming; the honest-population receipt block.

## 6. The acceptance battery (fail-loud, every exit named)

1. Every pin asserted; a wrong tail a hard exit with the named record.
2. Every span resolved or a hard exit NAMED.
3. The reconciliation gate: counts exact or a hard exit -- no best-fit mapping.
4. A thin rider refused; an empty-form record a NAMED premise violation.
5. The synthetic self-check (the built-in fixture battery): constructed spans resolved to constructed t_0s; constructed prompt-operand steps excluded by the coverage rule; the ulp convention untouched here (it is B1's battery); the fixture census printed.
6. Determinism: two fresh runs byte-identical, asserted in-tool.
7. The console census pre-committed: records read per leg, spans resolved, cohort counts, exclusions, the layer line, the V_num line -- every line landing at the door.

## 7. The run command (host-side, laptop-side, zero GPU, zero decodes)

`python3 cd1_arm_a_cohort_inventory_build_v1.py --census` (Pass 1 -- read-only, the census + the candidate map at the door) → **the stamp pins the map** → `python3 cd1_arm_a_cohort_inventory_build_v1.py --run` (Pass 2 -- the inventory + the export + the receipt lines: `sha256sum` + `wc -c` on the export, the standing certification command pattern).

## 8. The standing

the datum constant of the program unmoved (the datum form); the four entry-band bounds frozen at the 991 stamp; no level-sets set, moved, or adjudicated anywhere; the ten steps of record riding, steps 2-9 unopened, step 10 last; the findings presented, never adjudicated (offline paper act only, zero GPU, zero decodes, zero build hours; Oct 30 2026; the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated )
