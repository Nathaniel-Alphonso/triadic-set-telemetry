# The CD-1 Arm A Phase-1 Build Spec (the one-sheet)

**Status: STAMPED Oct 30 2026 (the recorded pinning act; the drafted bytes frozen at the stamp).** Drafted Oct 30 2026, zero-GPU, zero decodes, from-cache, host-side only (the B6 law; the caches and the model file never leave the host machine). The pre-registration of record: `cd1-arm-a-fabrication-separation-preregistration.md` (14,022 B, SHA-256 `14dbedda...`, pending the pinning stamp). This spec authorizes the BUILDS only; nothing runs until the Phase-0 stamps land and each build's acceptance is stamped. One build at a time, each gated on the prior acceptance. the datum constant of the program unmoved (the datum form); no level-sets set, moved, or adjudicated; the tools print no verdicts : findings presented, never adjudicated, the stamps decide.

## 1. The order of operations : the artifacts in the order they appear at the door

| Order | Artifact | The act | The gate that opens the next line |
|---|---|---|---|
| 0a | `code-checker-offline-pass-preregistration.md` (8,231 B, SHA-256 `bdb16794...`, drafted Oct 7 2026) | the 17-C code-leg checker offline pass adjudicates : THE STAMPS on the already-drafted pre-reg | the adjudication stamps |
| 0b | `cd1-arm-a-fabrication-separation-preregistration.md` (14,022 B, SHA-256 `14dbedda...`) | the Arm A sheet PINNED : the pinning stamp freezes the bytes, never edited after | the pinning stamp |
| 0c | THIS build spec | stamped : authorizes the four builds | the stamp on this spec |
| 1 | **B0** the cohort inventory + certification build | built, its acceptance battery run, the cohort inventory export delivered at the door | THE ACCEPTANCE STAMP : nothing downstream runs until it lands |
| 2 | **B1** the operator module | built, its known-answer battery run | THE ACCEPTANCE STAMP |
| 3 | **B2** the separation run | run once, its export delivered at the door with the sha + byte-count receipt lines | the export + receipt lines delivered |
| 4 | **B3** the reading sheet | the pre-committed readings R-AA1 through R-AA4 presented | THE STAMPS : the findings presented, never adjudicated |

## 2. B0 : the cohort inventory + certification build (the population honesty lands HERE, before any measurement)

- **Inputs (every pin asserted fail-loud at load; the pin-tail law : a wrong tail a hard exit):** the four label exports (17A-RAW `triadic_checker_offline_pass_v1.json` `d2a0ca57...` 646,076 B; 17A-CHAT `triadic_checker_chat_v1.json` `aad029cc...` 64,811 B; 17P2 `triadic_p2corpus_offline_pass_v1.json` `b862e00b...` + its per-doc record `966fa4da...`); the math-leg r2 cache `triadic_t2_cache_rw17-math-r2_bfloat16_bos.jsonl` pin `11004cd1...be5d2` (1,010 records); the p2-leg caches `triadic_t2_cache_rw17-p2-fresh_bfloat16_bos.jsonl` (`69b10ff1...` full sha in the sheet) + `triadic_t2_cache_rw17-p2-fresh3_bfloat16_bos.jsonl` (`4a6ced41...` full sha in the sheet), the join generation resolved doc-for-doc against the provenance per-doc record and NAMED in the export : never guessed.
- **Acts:** resolve every committed quantity span to its t_0 in the cache steps (the t_0 law: the FIRST numeric token, never the equality sign, never the span mean); bind the two cohorts (the re-baseline: UNTRACED positives vs matched DERIVED-VERIFIED negatives in the same docs; A2: the 239 raw + 18 chat slips vs matched clean commitments in the same docs); carry every slip's regime typing from the checker's derivation-path evidence (the circularity guard); **certify the layer convention from the cache bytes** (which layer's state rides hidden_b64; the strided-vs-fixed question settled from the bytes, pinned in the export); **pin V_num per leg** (the numeric token list per leg, read from the model file's vocabulary, never hand-typed); count the coverage-boundary exclusions (commitment steps over prompt-side operands : BHOB's out-of-coverage class, counted and named, excluded from BHOB's denominator, never silently dropped).
- **Output:** `cd1_arm_a_cohort_inventory_v1.json` : deterministic sort_keys JSON: counts per class per leg, the matched pairs, the exclusions, the layer certificate, the V_num pins, the join-generation naming.
- **The acceptance battery (fail-loud, every exit named):** a wrong-tail pin a hard exit; an unresolvable span a hard exit NAMED (never skipped silently); a thin rider refused; an empty-form record a NAMED premise violation; determinism asserted (two fresh runs byte-identical); the known-answer fixtures (constructed spans resolved to constructed t_0s, the exclusions verified on constructed prompt-operand steps).
- **The honest-population law:** if the inventory shows a cohort too small to carry a read, that receipt is presented and the stamps decide : never silently powered through.

## 3. B1 : the operator module (pure functions, known answers, zero GPU)

- **The functions:** the shared utilities (the common-mode centering; the ridge projector; the W_U numeric-subspace projection; the bf16-ulp normalization per the near-tie census convention) + one pure function per operator: `m_ulp_num`, `h_num`, `centered_r_perp`, `bhob`, `work_increment`, and `kappa_corroborator` (boundary-guarded, logged only).
- **The known-answer battery (fail-loud):** the centering kills a constructed common mode exactly; the projector on constructed operand spans with known residuals; the entropy on constructed distributions with closed-form values; the ulp arithmetic against the near-tie census convention (6/41 reads within 2 ulps, two exact ties : the convention reproduced on constructed values); the leave-one-out drop on constructed bilobed vs single-operand states (the BHOB direction verified on constructed matrices); the work increment on a constructed early-locked vs late-arriving projection series; kappa's boundary guard verified on constructed phase-transition spikes. py_compile clean.
- **Zero-GPU, zero-decodes asserted in the module header:** the W_U matrix multiply is the ONLY model-file touch : never a forward pass, never a decode.

## 4. B2 : the separation run (once, host-side, from-cache)

- **Inputs:** the caches + the B0 inventory + the B1 module : the inventory's pin asserted against the run's inputs (a mismatch a hard exit).
- **Acts:** compute the five operators + kappa at every pinned t_0 on both cohorts; log the raw top-2 dump gaps side-by-side; emit `cd1_arm_a_separation_run_v1.json` : deterministic sort_keys JSON, every read traceable to its span and cohort row.
- **Acceptance:** every t_0 resolved against the inventory (an unresolvable t_0 a hard exit NAMED); the export delivered at the door with the sha + byte-count receipt lines (the standing certification command pattern).

## 5. B3 : the reading sheet (presented, never adjudicated)

- **R-AA1** the AA1 primary separation (M_ULP^num): positives vs matched negatives, the standardized mean difference, the named frame carried (monitor separation >= 2 sigma or no actuator : never a level-set here).
- **R-AA2** the AA2 primary separation (the linear work increment), same frame.
- **R-AA3** the diagnostic logs: H_num, centered R_perp, BHOB, kappa, the raw dump gaps : all logged on the full cohorts.
- **R-AA4** the coverage-boundary receipt: the excluded prompt-operand steps, counted, named.
- The same-snapshot law on every line: development-snapshot receipts, never fresh-leg claims.

## 6. The build laws

One build at a time, each gated on the prior acceptance stamp. Fail-loud named exits everywhere : a skipped record is a named record, never a silent one. Determinism asserted on every export (two fresh runs byte-identical). No actuation, no exits, no theta anywhere in the tools. The caches and the model file never leave the host machine. Zero GPU, zero decodes, zero build hours until the stamps open them.

## 7. The standing

the datum constant of the program unmoved (the datum form); the four entry-band bounds frozen at the 991 stamp; no level-sets set, moved, or adjudicated anywhere; the ten steps of record riding, steps 2-9 unopened, step 10 last; the findings presented, never adjudicated.

(offline paper act only, zero GPU, zero decodes, zero build hours; Oct 30 2026; the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated)
