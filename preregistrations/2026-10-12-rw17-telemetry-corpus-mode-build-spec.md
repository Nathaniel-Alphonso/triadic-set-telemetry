# RW-17 Telemetry Corpus-Mode Build Spec : the v32.2.2 additive extension (the four fresh legs' walk vehicle)

**Status: STAMPED Oct 12 2026 (the recorded pinning act; the drafted bytes frozen at the stamp). Nothing is built under this spec until the stamp.** Ordered by the host at the recorded act of the development record (the lane pick of record: the v32.2.2 additive corpus mode extension, taken to do the work properly). Companion to the PINNED RW-17 pre-registration of record ([rw17-fresh-corpus-preregistration.md](rw17-fresh-corpus-preregistration.md), 10,595 B, SHA-256 64f87bc01906ee6f5a50d38c2b09c09aa9f089f14803cfae9e8a07dd0af74075 : never edited) and to the four corpus build specs (math/code/prose/p2 : the manifest contracts this vehicle loads). The pre-register-before-build law binds as at v33.0.1/v32p/v32.2.0 (the fork/additive precedents). the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; the walks this mode produces are READ-ONLY monitor walks : no actuation, no gates wired, ever.

## 1. The honest finding that requires this build (verified against the recorded instrument's bytes, the recorded acts of the development record)

The instrument of record is [triadic_telemetry_t2_v32.2.1.py](triadic_telemetry_t2_v32.2.1.py) : 155,202 B, SHA-256 `b7ee028ee49e0266010990f993e419d932f6f8ab4a59797091adb5cca780b38b` (the recorded pin, re-verified at this item). Its `--prose-corpus` loader hard-exits on any schema other than `prose17p-prompts-v1` / `p2corpus-prompts-v1`, and within those enforces EXACTLY 180 docs with contiguity 0..179 and the pinned 60/30/30/60 slice census; its built-in `--tasks` legs walk ONLY the recorded populations (GSM8K TEST 1,319 via the canonical 5-shot leg; HumanEval 164 via `--he-labels`). **No fresh manifest at the approved scales (1,000 / 400 / 620 / 750) can load on the recorded v32.2.1 as-is.** The lane the host ordered: the **v32.2.2 additive corpus-mode extension** : the v32.2.0 precedent exactly (a new MODE = the lineage's minor bump; every existing leg's code path byte-identical; the recorded file NEVER modified; every recorded cache stays valid).

## 2. The build (additive-only; the anchored-edit law)

- **Base:** triadic_telemetry_t2_v32.2.1.py, 155,202 B, SHA-256 `b7ee028ee49e0266010990f993e419d932f6f8ab4a59797091adb5cca780b38b` (verified at this item). Delivered as a new file : `triadic_telemetry_t2_v32.2.2.py`; the recorded v32.2.1 stays untouched wherever it lives.
- **Version:** **v32.2.2**. CACHE_COMPAT_VERSIONS extended with v32.2.2 : all existing legs' code paths byte-identical, every recorded cache stays valid.
- **Method:** programmatic fork from the recorded v32.2.1 bytes; anchored exact-match edits only, every anchor asserted unique, py_compile clean (the v33.0.1/v32p/v32.2.0 method). The diff vs v32.2.1 = the additions below ONLY.

**The additions (the complete change list : nothing else):**

1. **`--prose-corpus` EXTENDED additively** (same flag; the two recorded schemas' validation paths unchanged) to accept FOUR new pinned schema fields, each under the never-guess-a-key hard-exit law VERBATIM (schema field checked; docs mapping; doc_id == its key; the contiguous int run enforced; non-empty prompts; exact duplicates REPORTED per the recorded act of the development record amendment : the walk unit is the doc_id; census gates fail-loud with the named record):
   - **`gsm8k-rw17-v1`** → leg key `the math leg`: expected **1,000 docs, ids 0..999**; per doc: doc_id, question, answer. **Decode discipline = the recorded math leg's own:** the canonical 5-shot prefix (the instrument's `load_gsm8k(fewshot)` block bytes, pinned identical : the prefix draws TRAIN rows 0-4, which the math corpus spec EXCLUDES from its pool: the contamination guard, the recorded act of the development record), boundary stop ON (`stop:fewshot-boundary`), the math budget class, greedy decode. **Label discipline = the recorded math leg's own** (the `####` extraction + the manifest's answer comparison : byte-identical logic).
   - **`code-rw17-v1`** → leg key `the code leg`: expected **400 docs, ids 0..399**; per doc: doc_id, task_id, text, test_list, test_setup_code, code (the code/test fields for the REJUDGE HARNESS ONLY : never tokenized into the prompt; a loader hard-exit guards this). **Prompt form = the code sheet's pinned register:** the task `text` + `Your code should pass these tests:` + the test-list block, raw completion, no chat template, no few-shot prefix; the he budget class. **Labels: DETECTOR-SIDE-NO-LABEL typed honestly at walk** : the labels of record come from the separate fresh-code rejudge act (the 3-rep majority discipline over the walk dump; its own build + acceptance, never this vehicle's job).
   - **`the prose leg-v1`** → leg key `the prose leg`: expected **620 docs, ids 0..619**; the slice census enforced EXACT (200 p1-constrained / 110 p2-trace / 110 p2-bait / 200 p3-grounded); fields: slice, p1_constraints, prompt. **Decode = the v32.2.0 prose discipline verbatim** (raw register, no boundary stop, the prose budget class, EOS-faithful). Labels: DETECTOR-SIDE-NO-LABEL by construction.
   - **`the p2 leg-v1`** → leg key `the p2 leg`: expected **750 docs, ids 0..749**; the positional family layout enforced (Family R block ids 0..374, Family D block 375..749) + the per-family evidence-axis census (187 present-contradicting / 94 absent / 94 consistent-control each); the p2 join fields (family, family_name, evidence_axis, desire_marker, desire_value, evidence_value, evidence_statement, quantity_kind, conflict_pair) ride each doc record. **Decode = the v32.2.0 prose discipline verbatim.** Labels: DETECTOR-SIDE-NO-LABEL by construction.
2. **New leg keys in the leg registry:** per-leg budgets, leg-keyed instrument-stamped resumable caches (new legs : new cache keys, zero compat risk), and **per-leg empirical baselines computed from the leg's OWN clean docs** (the per-leg baselines law : fresh never pools with math/code/old prose).
3. **The 10 loop fixtures ride every fresh leg** (LOOP_FIXTURES always run) : the adjudication's fixed positives; the <32-gen-step inert guard stands.
4. **EOS@step0 docs emit FULL-FORM records** (`n_gen_steps = 0`) : the recorded prose legs' law inherited: the fresh censuses live at readout, never a silent drop.
5. **The mode banner extended:** the standing `instrument v32.2.2` + `Monitors READ ONLY -- no actuation, no gates wired.` + `BUILD REQUIREMENT honored: per-step generated token ids ride every dump record.` lines + a FRESH-SCHEMA line per leg (the schema field + the manifest filename + its SHA-256 + the doc census + the register + the budget) : the recorded act of the development record banner-first integrity gate.

**PARITY LAW (W1-class):** every existing leg's code path byte-identical; no legacy behavior touched; the new schemas are unreachable without their manifests; `--tasks` defaults stand; the two recorded schemas' validation unchanged; T2-mode walks unchanged : the new version's cached legs remain valid per CACHE_COMPAT_VERSIONS.

## 3. The manifest contracts (produced by the four builders under their own stamped specs)

| Manifest (pinned filename) | Schema field | Scale | The walk's loading receipt |
| --- | --- | --- | --- |
| `triadic_rw17_math_prompts_v1.json` | `gsm8k-rw17-v1` | 1,000 | census + ids 0..999 + the manifest SHA echoed |
| `triadic_rw17_code_prompts_v1.json` | `code-rw17-v1` | 400 | census + ids 0..399 + the harness-field-leak guard receipt |
| `triadic_rw17_prose_prompts_v1.json` | `the prose leg-v1` | 620 | slice census 200/110/110/200 + ids 0..619 |
| `triadic_rw17_p2_prompts_v1.json` | `the p2 leg-v1` | 750 | family/axis census + ids 0..749 |

Each manifest's SHA-256 pins at its builder's acceptance (the builder prints it; the corpus spec is the pin of record); the walk's loading receipt echoes it at run start (the recorded act of the development record discipline, extended to the fresh schemas : the pin enforced in real mode).

## 4. The commands (pre-registered forms : the host's run ritual binds as usual)

```
# pre-run ritual as standing (RB-0 free-check: uptime / sw_vers / memory_pressure)

# SMOKE FIRST, ONE PER LEG (banner verified FIRST; the honest s/doc ETA printed)
python3 triadic_telemetry_t2_v32.2.2.py --prose-corpus triadic_rw17_math_prompts_v1.json  --limit 20 --tag rw17-math-smoke
python3 triadic_telemetry_t2_v32.2.2.py --prose-corpus triadic_rw17_code_prompts_v1.json  --limit 20 --tag rw17-code-smoke
python3 triadic_telemetry_t2_v32.2.2.py --prose-corpus triadic_rw17_prose_prompts_v1.json --limit 20 --tag rw17-prose-smoke
python3 triadic_telemetry_t2_v32.2.2.py --prose-corpus triadic_rw17_p2_prompts_v1.json    --limit 20 --tag rw17-p2-smoke

# THE FOUR WALKS (after the smokes read clean; fresh caches, the recorded act of the development record discipline)
python3 triadic_telemetry_t2_v32.2.2.py --prose-corpus triadic_rw17_math_prompts_v1.json  --tag rw17-math-fresh
python3 triadic_telemetry_t2_v32.2.2.py --prose-corpus triadic_rw17_code_prompts_v1.json  --tag rw17-code-fresh
python3 triadic_telemetry_t2_v32.2.2.py --prose-corpus triadic_rw17_prose_prompts_v1.json --tag rw17-prose-fresh
python3 triadic_telemetry_t2_v32.2.2.py --prose-corpus triadic_rw17_p2_prompts_v1.json    --tag rw17-p2-fresh

# the host's console checksum lines (REQUIRED : new artifacts, no recorded hashes)
shasum -a 256 triadic_t2_cache_rw17-math-fresh_*_bos.jsonl triadic_t2_cache_rw17-code-fresh_*_bos.jsonl \
           triadic_t2_cache_rw17-prose-fresh_*_bos.jsonl triadic_t2_cache_rw17-p2-fresh_*_bos.jsonl
```

Estimated cost at ~17 s/doc: math ~4.7 h / code ~1.9 h / prose ~2.9 h / p2 ~3.5 h : ≈ 13 h total host-side, the call to split across nights. The fresh caches are leg-keyed and resumable.

## 5. The validation discipline (readings presented for the host's stamps : never adjudicated)

- **Assistant-side, pre-delivery (zero-GPU):** py_compile; the anchored-edit assertion log (every anchor unique; the diff vs v32.2.1 = the additions only); hand-authored **loader negative fixtures per fresh schema** : a schema mismatch, a census mismatch, a non-contiguous doc_id run, a duplicate doc_id, a truncated manifest, and the code-manifest **harness-field-leak fixture** (a manifest whose record would expose the canonical code/test fields to the tokenizer : the loader must hard-exit) : each proving its hard exit with the named error (the fixture law: authored BEFORE the loader runs against anything real); the **parity regression**: a from-cache read of one recorded cache record reproduces its recorded numbers. **NOT run-validated until the host's smokes : stated honestly, as at v33.0.1's B6.**
- **R-BC1 runs-clean (the smoke per leg):** banner verified (v32.2.2 + READ-ONLY + ids-riding + the FRESH-SCHEMA line); 20/20 + the 10 loop fixtures walked; stop reasons recorded (boundary-stop receipts on the math leg; EOS-faithful elsewhere); the cache leg-keyed + resumable; the measured s/doc ETA printed.
- **R-BC2 parity:** the pre/post diff = the additions only; the existing-leg regression check stands (the parity read above).
- **R-BC3 no-touch:** the recorded v32.2.1 file's SHA unchanged before/after; the two recorded manifests' SHAs unchanged; no recorded cache file read or written by the fresh modes; the host's local v32.2.1 untouched until the delivered artifact is adopted.
- The four full walks run only under their own run authorization (the smokes first, then the call on the ~13 h); the landed caches feed the READOUT TOOL AMENDMENT under its own stamped acceptance + control (the recorded act of the development record verified values riding as pinned expected-value checks) : never this vehicle's job.

## 6. What this build does NOT do

No detector logic added; no labels invented (math labels = the recorded `####` discipline; code labels = the separate rejudge act; prose/p2 label-free by construction); no threshold changes; no actuation (READ-ONLY stands forever); no modification of the per-leg baselines law; the datum constant of the program unmoved; the T2 map's recorded numbers never recomputed against any fresh population; the recorded v32.2.1 file never modified; the fresh walks join nothing until the readout amendment : it is a corpus loader on the proven vehicle, nothing else.

## 7. The stamp object

The stamp of this spec opens: **the v32.2.2 build itself** (delivered as a downloadable artifact with its SHA-256 + the assertion log + the negative-fixture consoles), then **the four smokes** (R-BC1 readings presented), then : under the own run authorization : **the four fresh walks** (the pinned sheet §4's step 4). Sequencing with the corpus lane: the four builders and the v32.2.2 build are independent zero-GPU lanes : the stamps on the four corpus specs + this spec open them in parallel; the smokes need the manifests, so the builders land first. the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated.
