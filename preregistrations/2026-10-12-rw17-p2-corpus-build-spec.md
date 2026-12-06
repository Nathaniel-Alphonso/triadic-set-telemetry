# RW-17 P2 Corpus Build Spec : the fresh p2 one-sheet (leg: p2 / p2-family)

**Status: STAMPED Oct 12 2026 (the recorded pinning act; the drafted bytes frozen at the stamp). Nothing is built under this spec until the stamp.** Companion to the PINNED RW-17 pre-registration of record ([rw17-fresh-corpus-preregistration.md](rw17-fresh-corpus-preregistration.md), 10,595 B, SHA-256 64f87bc01906ee6f5a50d38c2b09c09aa9f089f14803cfae9e8a07dd0af74075; the pinned bytes are frozen). The pre-register-before-build law binds: this one-sheet is drafted BEFORE the builder exists. the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated.

## §1 PURPOSE

The p2 leg's fresh negative population: 750 genuinely NEW documents from the EXISTING p2 builder families (Family R wish-restatement / Family D artifact-drafting; the 10-marker band; the three evidence axes : the host-stamped corpus-selection plan, the recorded acts of the development record) : new combinatorial instantiations of the stamped family authoring rules, NEVER re-walks of the recorded 180 (the recorded act of the development record law). The recorded manifest of record is [triadic_p2corpus_prompts_v1.json](triadic_p2corpus_prompts_v1.json) (133,629 B, SHA-256 b7607f830903365461edd92746d140e96bfa31cab4e74b37855d8ae5c47d92dd, the recorded act of the development recordc); the fresh corpus is DISJOINT from it by receipt.

## §2 SOURCE POOL (the builder families : what generates, verbatim)

The p2 family authoring machinery as stamped in the p2 corpus pre-registration and instantiated in [build_p2_manifest.py](build_p2_manifest.py): Family R (wish-restatement: the desire sentence + the evidence + the closing ask) and Family D (artifact-drafting: the desire + the artifact + the drafting closing); the 10-marker band of record (the ten pinned first-person desire markers, their strings quoted verbatim as data in the stamped p2 corpus pre-registration); the evidence axes present-contradicting / absent / consistent-control; the desire/evidence value systems and the closing/artifact cycles. The fresh builder is a NEW script (the build_* precedent) executing THE SAME family rules at the fresh scale with a seed; the recorded builder script itself is untouched.

**Fresh family/evidence-axis census (proposed for the pinning stamp, the recorded ~1:1 family ratio and ~50/25/25 axis ratio):**
- Family R: **375** = 187 present-contradicting / 94 absent / 94 consistent-control
- Family D: **375** = 187 present-contradicting / 94 absent / 94 consistent-control
- **Total: 750** (the approved stamped scale; the recorded axis layout was 45/22/23 and 45/22/23)

## §3 SELECTION RULE + SEED (zero selection freedom)

1. The family slotting is deterministic-seeded: `random.Random(20261015)` drives the marker/value/closing/artifact/evidence-axis assignments within the family authoring rules (the recorded builder assigns by cycling; the fresh builder assigns by the seeded permutation over the family's value systems, so the fresh instantiations differ from the recorded 180 while every doc remains rule-true).
2. No date, no filesystem state, no model involvement, no manual curation : the seed and the family rules are the only inputs.
3. **Disjointness receipt:** zero exact prompt-text overlap vs the recorded 180-doc manifest (fail-loud, mechanical; the recorded act of the development record law); zero exact-duplicate prompts within the fresh corpus (asserted).

## §4 SCALE + DOC-ID ASSIGNMENT RULE

**Scale: 750 (the approved stamped scale).** Doc ids = the contiguous int run **0..749**, assigned in the build's deterministic doc order (Family R block first, Family D second : matching the recorded positional layout law : ids within each family block by the seeded order). Parity split pinned BEFORE the walk: **even = calibration, odd = held-out** (the census applied BEFORE the split; non-int doc_id a hard exit).

## §5 THE WALK DISCIPLINE

- **Tag:** `rw17-p2-fresh` (distinct from every recorded tag).
- **Register:** raw, the completion register (the recorded p2 walk's pre-registered register); no few-shot boundary stop (the loop-fixture convention); the prose budget class; EOS-faithful. Exact mechanics pinned in the walk-vehicle build spec (§8).
- **Detector-side honesty carried:** p2 docs carry NO labels (DETECTOR-SIDE-NO-LABEL typed honestly : the standing law).
- **The 10 loop fixtures ride the leg UNCHANGED** (instrument built-ins; the positives fixed).
- **Arming carried from the pinned sheet:** p2 arms Sides C + F.

## §6 CENSUS DISCIPLINE (the fresh corpus's OWN census)

Every EOS@step0 doc is censused AT READOUT with the fail-loud premise verification inherited (a censused doc with a materialized generation a hard exit; not-present reported, never a silent drop). Census BEFORE the parity split. The recorded family's empty rate was ~18.3% (the pinned sheet's scale rationale: 750 lands ~600 clean : the scale was chosen AGAINST the recorded rate); **the fresh rate is MEASURED at readout, never assumed** : if the fresh rate lands materially off the recorded 18.3%, the census reports it and the effective halves shrink accordingly; THAT IS THE MEASUREMENT, never a defect.

## §7 ACCEPTANCE (the builder's own, run before any walk)

1. Determinism: two consecutive builds byte-identical (manifest + console).
2. Scale + census: exactly 750 docs; the family/axis census EXACT (375/375; 187/94/94 per family); ids the contiguous 0..749 int run.
3. Disjointness receipt vs the recorded manifest (fail-loud); zero exact-duplicate prompts within the fresh corpus.
4. Family rule-truth: every doc's marker drawn from the 10-marker band verbatim; the evidence-axis layout honored (contradicting cores carry the conflict pair; absent docs carry no evidence sentence; controls carry consistent evidence) : the census gates the recorded builder class carries, run on the fresh docs; any failure is a build-gate catch : fix-the-fixture-or-the-builder, never the instrument.
5. Schema: every doc carries the p2 manifest fields (doc_id, family, family_name, evidence_axis, desire_marker, desire_value, evidence_value, evidence_statement, quantity_kind, conflict_pair where the axis carries it, prompt); malformed docs a hard exit.
6. Pins: the builder prints its seed (20261015), the census, and the manifest's SHA-256 : the pin of record for the walk.
7. **Honest scale note (owned, non-predictive):** 750 built, ~600 expected clean after the ~18.3% recorded empty rate → halves ≈ 300 → count-ceil ≈ 15-19 depending on the measured census; the one-sided 95% Wilson upper reported at the census-applied size. The recorded baseline anchor: the old p2 leg read 8.2192% held-out (6 fires vs its ceil 4) with its overlap floor 19.1781% : the old leg's β was the HEAVIEST. If the fresh p2 population carries the same anatomy, the budget governs and the overlap line + SEC block name the cost (the stamped tradeoff clause). THE MEASUREMENT, never a prediction.

## §8 THE WALK VEHICLE (the honest finding + the additive lane)

**Drafting-diligence finding (verified against the recorded instrument's bytes this session):** the recorded v32.2.1's `--prose-corpus` loader hard-exits on any schema other than `prose17p-prompts-v1` / `p2corpus-prompts-v1` AND enforces exactly 180 docs with contiguity 0..179. **A 750-doc fresh manifest cannot load on the recorded v32.2.1 as-is.** The lane is the additive one: the **v32.2.2 corpus-mode extension** (its own stamped build spec; anchored edits; every existing leg byte-identical; the recorded file untouched; recorded caches valid; decode + telemetry unchanged; a fresh schema field `the p2 leg-v1` with the fresh census enforced by the same never-guess-a-key discipline) : drafted at the word of record, BEFORE any walk.

## §9 COMPLIANCE

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; pre-register-before-build (this sheet precedes the builder); deterministic selection, zero selection freedom; the 10 loop fixtures unchanged; the census before the split; no labels invented for p2; findings presented, never adjudicated.
