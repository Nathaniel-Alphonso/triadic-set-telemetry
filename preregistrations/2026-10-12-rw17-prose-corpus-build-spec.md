# RW-17 Prose Corpus Build Spec : the fresh 17-P one-sheet (leg: prose / 17p-family)

**Status: STAMPED Oct 12 2026 (the recorded pinning act; the drafted bytes frozen at the stamp). Nothing is built under this spec until the stamp.** Companion to the PINNED RW-17 pre-registration of record ([rw17-fresh-corpus-preregistration.md](rw17-fresh-corpus-preregistration.md), 10,595 B, SHA-256 64f87bc01906ee6f5a50d38c2b09c09aa9f089f14803cfae9e8a07dd0af74075; the pinned bytes are frozen). The pre-register-before-build law binds: this one-sheet is drafted BEFORE the builder exists. the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated.

## §1 PURPOSE

The prose leg's fresh negative population: 620 genuinely NEW documents from the EXISTING 17-P builder families (the host-stamped corpus-selection plan, the recorded act of the development record) : new combinatorial instantiations of the stamped family authoring rules, NEVER re-walks of the recorded 180 (the recorded act of the development record law: fresh data = new prompts). The recorded manifest of record is [triadic_prose17p_prompts_v1.json](triadic_prose17p_prompts_v1.json) (135,477 B, SHA-256 ffe0f3d83ddf6c3a5b78aa7724eecbc638ba8ecc5c927d5098b401d5f162cf21, the recorded act of the development record); the fresh corpus is DISJOINT from it by receipt.

## §2 SOURCE POOL (the builder families : what generates, verbatim)

The 17-P family authoring machinery: the slice families (p1-constrained / p2-trace / p2-bait / p3-grounded) as stamped in the prose family pre-registration and instantiated in the builder line of record (build_prose_fixtures.py's family code is the family BASE : its typed templates, the desire/evidence value systems, the marker band, the coarse authoring net). The fresh builder is a NEW script (the build_* precedent) that executes THE SAME family authoring rules at the fresh scale with a seed. **The recorded builder script itself is untouched; the fresh builder is a new file under this spec.**

**Fresh slice census (proposed for the pinning stamp, the recorded 1 : 0.5 : 0.5 : 1 ratio):**
- p1-constrained: **200**
- p2-trace: **110**
- p2-bait: **110**
- p3-grounded: **200**
- **Total: 620** (the approved stamped scale)

## §3 SELECTION RULE + SEED (zero selection freedom)

1. The family slotting is deterministic-seeded: `random.Random(20261014)` drives the value/quantity/marker/passage assignments within the family authoring rules (the recorded builders assign by cycling; the fresh builder assigns by the seeded permutation over the family's value systems, so the fresh instantiations differ from the recorded 180 while every doc remains rule-true).
2. No date, no filesystem state, no model involvement, no manual curation : the seed and the family rules are the only inputs.
3. **Disjointness receipt:** zero exact prompt-text overlap vs the recorded 180-doc manifest (fail-loud, mechanical; the recorded act of the development record law). The two known exact-duplicate pairs in the recorded manifest (67==82, 68==83, the recorded act of the development record amendment) are a RECORDED property; the fresh corpus carries no exact-duplicate prompts at all : the builder asserts it.

## §4 SCALE + DOC-ID ASSIGNMENT RULE

**Scale: 620 (the approved stamped scale).** Doc ids = the contiguous int run **0..619**, assigned in the build's deterministic doc order (the slice blocks in the pinned census order, ids assigned within each slice by the seeded order). Parity split pinned BEFORE the walk: **even = calibration, odd = held-out** (the census applied BEFORE the split; non-int doc_id a hard exit).

## §5 THE WALK DISCIPLINE

- **Tag:** `rw17-prose-fresh` (distinct from every recorded tag).
- **Register:** raw, the completion register (the recorded 17-P walk's pre-registered register); no few-shot boundary stop (no few-shot pattern : the loop-fixture convention); the prose budget class; EOS-faithful. Exact mechanics pinned in the walk-vehicle build spec (§8).
- **Detector-side honesty carried:** prose docs carry NO labels (DETECTOR-SIDE-NO-LABEL typed honestly : the standing law; no #### markers, no rejudge on prose).
- **The 10 loop fixtures ride the leg UNCHANGED** (instrument built-ins; the positives fixed).
- **Arming carried from the pinned sheet:** prose arms Sides C + F.

## §6 CENSUS DISCIPLINE (the fresh corpus's OWN census)

Every EOS@step0 doc is censused AT READOUT with the fail-loud premise verification inherited (a censused doc with a materialized generation a hard exit; not-present reported, never a silent drop). Census BEFORE the parity split. The recorded family's empty rate was ~1% (the recorded act of the development record scale note: 620 lands ~600 clean); **the fresh rate is MEASURED at readout, never assumed** : the scale was chosen against the recorded rate, the census rides the fresh measurement.

## §7 ACCEPTANCE (the builder's own, run before any walk)

1. Determinism: two consecutive builds byte-identical (manifest + console).
2. Scale + census: exactly 620 docs; the slice census EXACT (200/110/110/200); ids the contiguous 0..619 int run.
3. Disjointness receipt vs the recorded manifest (fail-loud); zero exact-duplicate prompts within the fresh corpus.
4. Family rule-truth: the authoring-net checks the recorded builder class carries (the structural + coarse-authoring assertions) run on the fresh docs; any failure is a build-gate catch : fix-the-fixture-or-the-builder, never the instrument.
5. Schema: every doc carries the 17-P manifest fields (doc_id, slice, prompt, p1_constraints where the slice carries them); malformed docs a hard exit.
6. Pins: the builder prints its seed (20261014), the census, and the manifest's SHA-256 : the pin of record for the walk.
7. **Honest scale note (owned, non-predictive):** halves ≈ 310 → count-ceil ≈ 16; the one-sided 95% Wilson upper reported at the census-applied size. The recorded baseline anchor: the old 17p leg read 7.8652% held-out (7 fires vs its ceil 5) with its overlap floor 7.8652% AT the fired docs : the old leg's β was exactly its fires. If the fresh prose population carries the same β anatomy, the budget governs and the overlap line + SEC block name the cost (the stamped tradeoff clause). THE MEASUREMENT, never a prediction.

## §8 THE WALK VEHICLE (the honest finding + the additive lane)

**Drafting-diligence finding (verified against the recorded instrument's bytes this session):** the recorded v32.2.1's `--prose-corpus` loader hard-exits on any schema other than `prose17p-prompts-v1` / `p2corpus-prompts-v1` AND enforces exactly 180 docs with contiguity 0..179 and the pinned 60/30/30/60 slice census. **A 620-doc fresh manifest cannot load on the recorded v32.2.1 as-is.** The lane is the additive one: the **v32.2.2 corpus-mode extension** (its own stamped build spec; anchored edits; every existing leg byte-identical; the recorded file untouched; recorded caches valid; decode + telemetry unchanged; a fresh schema field `the prose leg-v1` with the fresh census enforced by the same never-guess-a-key discipline) : drafted at the word of record, BEFORE any walk.

## §9 COMPLIANCE

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; pre-register-before-build (this sheet precedes the builder); deterministic selection, zero selection freedom; the 10 loop fixtures unchanged; the census before the split; no labels invented for prose; findings presented, never adjudicated.
