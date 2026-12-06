# Code Checker (17-C) Offline Pass : Pre-Registration

**Status: DRAFTED Oct 7 2026; STAMPED Oct 8 2026 (the recorded 17-C stamp act).** The pass executes per this document only, and only after (a) this stamp, (b) the three manifest inputs are uploaded (uploads do not carry across sessions), and (c) the integrity gates of §3 adjudicate PASS on the received files. Zero model involvement: reads recorded artifacts only; executes model-generated code in an isolated sandbox per §7 (the sandbox law). No interaction with the re-baseline sequence (RB-2 remains the record's active compute run) or any held/in-flight program. The pass's own export JSON is its record of authority; adjudication is offline; the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated. Stamps: the call of record only.

## 1. Purpose : and the honesty clause that governs this pass

The first rung of the 17-C engineering phase: **instrument validation + cost census + fault-record contract validation** on the recorded HumanEval corpus.

**The honesty clause (binding, pre-registered):** on the `he-base164` corpus the oracle's doc-level verdicts are **already known** : the rejudge instrument IS the 17-C oracle's execution core, and its 3-rep majority verdicts (58 correct / 106 known-wrong, polarity-verified) are recorded. **This pass therefore NEVER re-derives pass@1.** The recorded labels are an INPUT (the agreement join of §4-M2′ validates the new instrument against them); every doc-level verdict this pass produces is checked AGAINST the recorded rejudge, not substituted for it. What the pass produces that does NOT exist in any recorded artifact:

- the **extraction census** (M1′) : block yield and failure classes on the corpus's actual generations;
- the **deterministic-meter census** : the first empirical test of the item-67 deterministic-meter law (same code → identical meter count across repetitions);
- the **cost census** : the measured distribution from which the C4-C ceiling is recorded and the meter budget is pinned (P99-plus-margin rule, host's fixture-time stamp);
- the **post-block-commitment volume** : the Tier-2 evidence gate's input (fires or doesn't fire on this number);
- the **E′ fault-record contract validation** : the event schema every future 17-C consumer is written against.

No actuation exists in this pass. No wiring is authorized by it. All readings are descriptive.

## 2. Inputs (artifact manifest : PINNED Oct 7 2026 from the recorded record; all three arrive as uploads)

- `triadic_generations_humaneval_he-base164-v31.json` : the v31 HumanEval base generations dump (164 docs; the canonical `check(candidate)` target harness rides in-dump; `prompt_head` is truncated BY DESIGN and is never used for execution : the recorded rejudge rule).
- `triadic_generations_humaneval_he-base164-v31.rejudged.json` : the 3-rep majority rejudge labels (polarity-verified; the label join's ground truth).
- **one-time canonical-prompt export** (host-side, free, from the already-cached `openai_humaneval` dataset): a JSON map doc_id → canonical HumanEval completion prompt (the rejudge's own `load_canonical_prompts` output). Needed because the dump's `prompt_head` is truncated; producing this export touches no model and runs no generation.

**VOID rule:** if any input cannot be satisfied, the pass VOIDS; nothing is re-run to fill a gap. No substitute input is used (the chat-leg precedent, item 51h).

## 3. Integrity gates (adjudicated on receipt, before execution)

1. SHA-256 computed on each received file, matched against the record's own console checksum line (host-side and upload-side must agree; the checksum is recorded).
2. Census reconciliation vs the recorded record: 164 docs; label census 58 correct / 106 known-wrong; harness block present per doc.
3. Doc-id join dump ↔ labels: zero mismatches expected on the join key.
4. The canonical-prompt map covers all 164 doc_ids.

## 4. Measurements (pre-registered)

- **M1′ : extraction census.** Per doc: block yield and class ∈ {RUNNABLE, CAP-TRUNCATED, UNCOMPILABLE, NO-EXTRACTABLE-BLOCK, MULTI-BLOCK}; joined to stop_reason (coverage accounting per the fails-open law : every UNVERIFIED class is censused, never hidden).
- **M2′ : oracle verdict census + the AGREEMENT JOIN.** Per doc: PASS / FAIL-TESTS / FAIL-TRACE / UNVERIFIED (deterministic meter primary, wall-clock failsafe secondary per item 67). **The verdict is joined to the recorded rejudge labels for AGREEMENT, not separation** : agreement modulo the censused flake classes is the instrument's validation. Any disagreement is an INSTRUMENT-BUG CANDIDATE (the rejudge's own doc-7 flake precedent: executor flake, disk squeeze, sandbox race), adjudicated like the four-bug history of 17-A : never waved through, never a re-derivation of the label.
- **M3′ : FAIL-TRACE, scoped honestly.** Completion-style HumanEval generations carry minimal stated-answer prose. FAIL-TRACE is measured where stated-answer text exists in the generation; where the corpus carries none, the metric is recorded **NOT-MEASURED-ON-THIS-CORPUS** and the class is pre-registered for the first CoT-style code corpus. Nothing is force-fitted.
- **M4′ : replaced on this corpus by the validation join** (labels are recorded inputs). The discovery-separation measurement (verdicts vs labels on an UNJUDGED code corpus) is pre-registered here for that future corpus; it does not run on this one.
- **COST CENSUS (the C4-C input).** Per block: deterministic meter count + wall-clock; per doc: block count and block position; corpus: post-block-commitment volume (Tier-2 evidence gate reads it). Outputs: the C4-C ceiling (recorded per-arm, per item 67d : 17-A's +0.19% is NOT inherited) and the P99-plus-margin meter-budget recommendation, presented for the record's fixture-time stamp.
- **Meter-determinism check.** 3 reps per doc (the recorded rejudge convention): the meter count must be IDENTICAL across reps for every deterministic program; any meter flip is a VOID-class instrument bug (the deterministic-meter law fails its own first test).

## 5. Pre-registered readings (descriptive; governance consequences only via host stamps)

- **R-C1 : instrument validation:** agreement join holds modulo censused flake AND meter determinism holds → the instrument is validated; the E′ contract and the extraction census go to fixture design.
- **R-C2 : meter-determinism failure:** any meter flip across reps on deterministic code → the pass VOIDS its cost numbers; the meter implementation is reworked before anything is recorded (the 17-A four-bug precedent governs: honest accounting, full re-run, no partial credit).
- **R-C3 : Tier-2 evidence gate:** post-block-commitment volume measured; Tier 2 (in-loop blocking execution) is PROPOSED with costed numbers or NOT PROPOSED : on this number, not on argument.
- **R-C4 : coverage context (non-governing):** the UNVERIFIED classes' census sizes the oracle's coverage cost on this corpus; recorded either way.

## 6. Discipline

- Read-only on inputs; single export JSON output (the record of authority); console tee'd.
- No thresholds set, moved, or adjudicated; the datum constant of the program and every recorded number untouched : this pass creates new numbers, it never adjudicates old ones.
- The recorded rejudge labels are never overwritten, re-derived, or "confirmed" : the agreement join validates the NEW instrument, full stop.

## 7. Sandbox law (binding before any build)

Model-generated code executes only in an isolated sandbox: fresh subprocess per doc, its own temp dir, no shared state between docs, no disk residue, hard wall-clock failsafe kill. The wall-clock kill is a SAFETY FAILSAFE only (resource-class UNVERIFIED, never a semantic verdict : item 67). **Execution host: builder-side sandbox on the uploaded artifacts (the 17-A pattern; keeps the record's machine untouched while RB-2 owns it); fallback = host-side per the rejudge precedent if the host prefers : the tool ships either way, the law binds either host.**

## 8. What this pass does NOT do

No actuation. No wiring. No trigger decisions. No runtime integration. No re-derivations. No the re-baseline interaction. Nothing here sequences the restoration ladder; it feeds the drafts that do.
