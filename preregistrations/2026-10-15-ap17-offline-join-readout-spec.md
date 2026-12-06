# The 17-AP Offline Join / Readout Spec (the one-sheet)

**Status: STAMPED Oct 15 2026 (the recorded pinning act; the drafted bytes frozen at the stamp).** Drafted Oct 15 2026, zero-GPU, under the PINNED pre-registration of record ([ap17-capture-preregistration.md](ap17-capture-preregistration.md), host-pinned Oct 15 2026, 15,996 B, SHA-256 aaf3ae5391e608f604d9ad35799fb1c7f125e2522d7b28c1bab3f2d4109f33ce) and the STAMPED build spec of record ([ap17-capture-build-spec.md](ap17-capture-build-spec.md), 10,475 B, SHA-256 b0818eaf...c28f, the recorded act of the development record), with the capture run of record landed and its receipts verified (the recorded acts of the development record). The bytes freeze at the stamp, never edited after; the SHA-256 records at the stamp. The pre-register-before-build law: no join tool builds until this sheet is pinned. the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; the tool prints tables and mappings, never verdicts : findings presented, never adjudicated.

## 1. What this join is, and what it is not

The **offline adjudication join of the 17-AP capture of record**: the statistical join of the capture export (the routing-channel per-step × per-layer × per-feature scalars) with the recorded thin walk-ids (the M-AP1 parity gate) under the pinned class manifest, producing the M-AP1-M-AP6 measurement tables and the R-AP0-R-AP5 readings presentation. **Detection-only, zero actuation**: no thresholds, no datum entry, no fires, no exits, no verdicts : the readings CLAUSES are mapped to the measured numbers and the host's stamps decide. Zero-GPU pure computation, stdlib-only, deterministic (sort_keys JSON; the re-run byte-identical on export AND console), single pass, minutes.

## 2. The inputs of record (every one SHA-asserted fail-loud at load; drift = hard exit, never a guess)

- **The capture export of record:** `triadic_ap17_capture_v1.json`, 33,779,724 B, SHA-256 `9d9046ad...e4f` (host-pinned, the recorded act of the development record; deposited in the Triadic Library, doc id 9ce1d639-7fd1-4f9d-a03a-9be0040b8ae7, size verified EXACT, the recorded act of the development record). The join asserts the local file's SHA-256 == the pin.
- **The manifest of record:** `triadic_ap17_capture_manifest_v1.json`, SHA-256 `15c681dc...e85a5` : the class/capture-id resolution and the pinned census, asserted at load (the echo-constants lifecycle).
- **The four recorded thins (the walk-ids of record):** the margin-extract thin files of the four legs (the recorded act of the development record receipts, fresh2==fresh3 byte-identity) : math `t2margins_t2-math-fresh3_thin.jsonl` (`c0f5cca6...93b9`); the code leg `t2margins_t2-he-fresh3_thin.jsonl` (`4019a1e3...94bb`); prose `t2margins_t2-prose17p-fresh2_thin.jsonl` (`7061c6f9...2926`); p2 `t2margins_t2-p2corpus-fresh2_thin.jsonl` (`b3b11e52...67cf`). The full 64-char pins are baked at build from the library bytes of record; the leg↔thin mapping is asserted fail-loud at load (each thin's leg identity verified against its own bytes : the loader law: never guess a key).
- **The console of record (receipt only, not a join input):** `ap17_capture_console.txt`, SHA-256 `1f7c333f...8caa`.
- **The join runs HOST-SIDE** (the recorded acts of the development record >cap precedent): the export + the four thins + the manifest + the join tool in one directory; the single command at delivery.

## 3. M-AP1 : the walk-parity census (the environment gate, first measurement)

Per corpus doc (the loop fixtures exempt by name : the recorded act of the development record parity-exemption precedent), the capture export's walk-id series is compared position-by-position (exact integer equality) to the recorded thin's walk-id series, matched by leg + doc_id. **A capture corpus doc with no thin counterpart is named parity-UNCOVERED and censused, never guessed** : the thins are margin extracts; coverage is exactly what the bytes of record carry. Classification per doc: **IDENTICAL** (all positions equal) / **DIVERGENT** (any position differs : the first divergence position named) / **UNCOVERED**; censused per leg and overall. The recorded near-tie census (6/41 reads at ≤ 2 bf16 ulps, two exact ties) is the expected flip bound, carried as context. Each divergent doc is **re-typed on its OWN capture-walk emission** (the census typing rules imported verbatim : the recorded act of the development record pattern); a degenerate-seed doc that walks clean under capture is disclosed and reclassified for the separation reads with its divergence named. **Systematic divergence (> 20% of covered docs) is named as an environment interaction and every reading carries it** (the stamped build spec §3 law).

## 4. The doc-level construction (pre-committed BEFORE any reading : the CD-0 law)

Per doc, per feature, per layer: the per-step scalar series from the export. The aggregation of record (the running-maximum/level-set machinery pattern of the RW-17 readout family : the max/min-over-non-null-steps construction that exists precisely because step-level signal is weak at 1B):

- **The depth bands:** early [0, ¼·n), middle [¼, ¾·n), late [¾, n) of the record's own generated steps n = n_gen_steps : the normalized-band form, the layer-agnostic portability choice (the pinned pre-reg §2; F3 band aggregation DERIVED HERE at the join, never in the tool : the stamped build spec §3).
- **Per (layer, band) statistic, per feature, in the pre-committed direction:** F1 → band **MIN** (the deepest evidence-detachment; degenerate = LOW); F2 → band **MAX** (the peak repeated-window concentration; degenerate = HIGH; the F2(a) universal window only at the doc level : the F2(b) conditional window reported alongside with NO-SPAN fails-open per M-AP5); F3 → band **MIN** (the deepest entropy collapse; degenerate = COLLAPSED); F4 → band **MEAN** + the across-step **std** (the stability read; corroborator only, never fires alone).
- **Per band, across the 16 layers:** the doc's band scalar = the MEAN over layers of the per-layer band statistic (the layer-agnostic read).
- **The whole-walk headline per feature:** F1 → min over steps and layers; F2 → max; F3 → min; F4 → mean + std. The headline scalars carry the primary separations (M-AP3); the band scalars carry M-AP6.
- **Zero-step records** (the three EOS@step-0 full-form records, named: clean-p2 docs 254/273/514, capture ids 89/90/93): empty series : they contribute NO doc-level scalar to any class table, censused under M-AP5 (the fails-open floor; the N8 precedent; never an invented verdict).
- **Sub-minimum-window docs:** fail-open per the pinned law, censused under M-AP5.

## 5. The populations and the grouping law (pre-committed)

The 12 manifest classes of record, grouped for the separations:

| Group | Manifest classes | N |
|---|---|---|
| **DEGENERATE-FIRED (D)** | loop-live 8 + code-degenerate-fired 10 + prose-repetition-fired 6 | 24 |
| **BENIGN-FIRED (B)** | math-boundary-fired 15 + math-benign-spike-fired 8 + p2-spike0-fired 10 | 33 |
| **FIRED-UNTYPED (U)** | code-fired-other 1 + prose-other-fired 8 | 9 |
| **CLEAN (C)** | clean-math 10 + clean-code 10 + clean-p2 10 + clean-prose 10 | 40 (37 scalared: the three zero-step clean-p2 docs contribute none) |

The U stratum is the forensics OTHER typing : presented honestly, never forced (the recorded act of the development record law). **Population guard (the SS1.4 precedent): ≥ 5 docs WITH scalars per side, applied per separation** : a side below guard types INCONCLUSIVE-POPULATION-GUARD, never a silent read.

## 6. The measurements (the pinned pre-reg §5, concretized for the join)

- **M-AP2** : the per-feature doc-level scalar tables per class (all 12 manifest classes AND the 4 groups): n / mean / std (ddof=1) / min / max.
- **M-AP3** : the three separations per feature (headline scalars, and per band): **S1** = D vs C (the standing monitor-separation standard); **S2** = B vs C (specificity); **S3** = D vs B (the budget axis : the discriminating read). The statistic: **the sigma-gap of record, VERBATIM from the RW-17 readout of record** : (mean_pos - mean_neg) / sqrt((sp² + sn²)/2), ddof=1 : computed IN THE PRE-COMMITTED EXPECTED DIRECTION per feature (F1: C above D; F2: D above C and D above B; F3: C above D); **a ≥ 2.0 gap in the WRONG direction is reported WRONG-DIRECTION, never a pass.** The bar: gap ≥ 2.0 (the PASS_2SIGMA-class); the ±0.02σ jitter band (NEAR-BAR flag / INCONCLUSIVE-FROM-JITTER) verbatim from the readout of record; **AUC reported alongside every separation** (rank-based, tie-midranks, the readout convention).
- **Sensitivities (pre-registered, BOTH always reported, never chosen):** S3a = (D+U) vs B; S3b = D vs (B+U).
- **M-AP4** : the healthy-walk envelope: the clean group's per-layer, per-band F1 (evidence-mass) range table (min/max/mean/std) : the item-38 pull-strength cap source, measured for the first time.
- **M-AP5** : the fails-open floor census: the NO-SPAN docs (F2b), the zero-step records (named), the sub-minimum-window docs : each contributes no fire, never an invented verdict.
- **M-AP6** : the per-band aggregate tables (early/middle/late) and the per-band separations per feature.

## 7. The readings presentation (R-AP0-R-AP5 : the pinned pre-reg §6 verbatim; presented, never adjudicated)

**R-AP0 (void guard):** any guard fails → VOID, no reading fires, the cause named. **R-AP1 (the primary):** S3 ≥ 2σ-class with S2 weak → the witness is budget-relevant; the corroborator-gate draft opens as its OWN pre-registration at the host's word; if S3 fires with S2 also strong, the honest reading is "the witness re-fires the budget class". **R-AP2 (loop-window):** F2 separates the true-loop class ≥ 2σ from clean AND from the benign classes → the Gate 7 warning-threshold candidate is named (drafting only at the host's word : the detector-before-trigger law). **R-AP3 (corroborators):** F3/F4 corroborator candidates, never primary; no fire expectation alone. **R-AP4 (no-separation):** all features sub-2σ on S1, or S3-weak → the family closes at 1B honestly (the Gate-14 outcome); the route is the model ladder (Phase 4); no re-shopping these features on this model. **R-AP5 (the wiring-semantics rule):** no wiring from ANY reading without its own pre-reg + stamp; the corroborator-gate default; the OR-trigger only under union control (the RW-16 union-headwind lesson, binding). **The join tool prints the R-AP mapping TABLE : the measured numbers against the reading clauses : and nothing else; the host's stamps decide.**

## 8. The build lane under this spec's stamp

This draft → **the host's pinning stamp** (the bytes freeze; the SHA-256 records) → the join tool build (builder-side, stdlib-only; the recorded act of the development record acceptance pattern: EXACT vs independent recomputation on synthetic capture worlds : hand-computable closed-form doc-level scalars, bands, separations; every hard exit fired and named; determinism byte-identical; the input pins asserted; a control run recomputing every population doc-for-doc from the raw inputs) → delivery via the artifacts lane (every SHA re-verified post-publish) → **the host-side run** (the export + thins + manifest + tool in one directory; one command, zero-GPU, minutes) → the readout JSON + console pasted and uploaded (the chat lane; the readout is small) → **M-AP1-M-AP6 + R-AP0-R-AP5 presented for the host's stamps.**

## 9. What this join does NOT do

- No thresholds, no datum entry, no fires, no exits, no actuation, no verdicts : tables and mappings only; the stamps are the host's.
- No bit-level joins to recorded caches : the thin walk-id comparison is the pinned pre-reg's own sanctioned statistical join (§4 of the pre-reg; M-AP1).
- No re-scoring of any standing verdict (the recorded act of the development record verdict, the census, the pinned refinement sheet stand untouched).
- No consumer opens (the Arm B grounding meter, the Gate 7 threshold, the corroborator-gate : named, never opened; R-AP5 binds).
- No transfer claim, no production claim : 1B only; the ladder is Phase 4's test.
- One lane per pass (G-AP6); zero randomness anywhere (G-AP7 satisfied trivially : a deterministic pure function).

## 10. The honest risk register (the join-side risks, alongside the pinned pre-reg §10)

1. **Parity coverage** : the thins are margin extracts; UNCOVERED docs are named and censused, never guessed; a low-coverage leg weakens M-AP1's bound honestly.
2. **The zero-step clean docs** : the C group's effective scalar population is 37/40; the guard counts contributing docs, never padded.
3. **The eager-environment divergence risk** rides M-AP1 honestly : the flip bound and the >20% systematic-divergence law carry it.
4. **The U stratum is genuinely ambiguous** (fired, untyped) : it never enters the primary S-reads; both sensitivities are always reported; a cherry-picked U fold would be a story, not evidence.
5. **Small-scale honesty** : ~100 docs on one model is a separation question, never a production claim; the doc-level construction and the bands are the small-scale answers; the model ladder is the route if they are not enough.

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated.
