# Gate 17-C code-* Fixture Family : Pre-Registration (the fixture suite's second family)

**Status: DRAFTED Oct 9 2026; STAMPED Oct 9 2026 (the recorded engineering-open act) : the engineering phase OPENS under this stamp. The ruled options (folded into the draft): sizing code-M (96 fixtures: 48 positives : 8 per positive class, loud/subtle balanced 4+4 / 48 controls : 6 per control class); the meter budget STAMPED p99×1.5 = 3,910,116 (R-K6 : the coverage pick; the randomized-harness carve-out rides to wiring with it); the RW-5 paraphrase axis OFF (the arith ruling of record mirrored); the P6 branch ruled (a) AS-IS BOUNDARY CENSUS (the oracle measured as-is, prose flag censused, no FAIL-TRACE extension authorized). The §12 PIN block carries the built suite's checksum. Zero-GPU, zero model, offline; the acceptance replays the RECORDED 17-C offline-pass instrument of record (the recorded act of the development record, SHA-256 439c892a...5e) through an additive fixture-mode wrapper : zero oracle-logic change, the v33.0.1/parity precedent. the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated (the meter-budget number is a pre-registered ceiling from the measured distribution, stamped per its own fixture-time law). Flag-first: nothing actuates; Gate 17 never fabricates content.** **Engineering-phase record (Oct 9 2026, the recorded act of the development record 167): the build + acceptance run executed offline under this stamp : ALL 96 ROWS MATCH EXPECTED (zero mismatches; 48 positives all fired or censused as typed; 48 controls all silent or fails-open as typed); §12 carries the run-of-record PINs. Acceptance-readings stamp (Oct 9 2026, the recorded act of the development record 169): all presented readings R-K1-R-K7 / M-K1-M-K6 received the stamp as presented : the code-arm fixture acceptance COMPLETE (the datum and all thresholds unmoved; no wiring/actuation follows from the stamp).**

## 1. Purpose : why this family exists

The 17-C oracle is built and gate-1-closed: the offline pass validated the instrument against the recorded rejudge labels (agreement join 164/164 : 58 PASS / 106 FAIL-TESTS, zero flakes, zero UNVERIFIED), the deterministic-meter law passed its first empirical test, and the E′ fault-record contract is the validated event schema every future 17-C consumer is written against. What stands between the oracle and wiring-eligibility is the same contract layer the arith-* family just closed: **prove it stays quiet on engineered harmless look-alikes (the negative-control gate), prove it catches engineered known-fault code (the trigger-precision budget), and pin the meter budget from the measured distribution (the last unpinned fixture-time convention of this arm).** A fixture is a document authored builder-side with the truth engineered in : the suite measures the **oracle**, never the model (the oracle-is-the-fixture law). It also exercises something the natural corpus never produced: the M1′ coverage classes. The recorded corpus was 164/164 RUNNABLE : the fails-open machinery (uncompilable, no-block, cap-truncated, multi-block) has never fired in earnest; this suite gives it its first engineered exercise.

**Honesty clause A (the natural numbers stand):** every recorded natural number is quoted, never re-derived, never re-run : the agreement join 164/164 (58/106), the meter census (n=492: p50 152, p95 2,344, p99 2,606,744 : doc 36 fizz_buzz; max 3,357,063 : doc 147 get_max_triples, both 3/3 deterministic), the M1′ census (164/164 RUNNABLE, fenced 0, cap mass 0), the post-block volume zero (→ Tier 2 NOT PROPOSED, R-C3), the stated-answer prose scan 0/164 (→ FAIL-TRACE recorded NOT-MEASURED-ON-THIS-CORPUS, M3′), and the randomized-harness classes (unseeded {38, 50} : the meter-flip carve-out; seeded {32} : random.Random(42); value-random work-invariant {53}).

**Honesty clause B (determinism, stated plainly):** execution is deterministic modulo the seeding rule : the meter is an OPERATION COUNT (item 67's deterministic-meter law), the wall-clock failsafes are SAFETY ONLY (resource-class UNVERIFIED, never a semantic verdict). Sizing therefore governs **breadth of class-space coverage, not statistical confidence**; no fixture count is sold as a confidence level.

**Honesty clause C (complement, never replace):** engineered fixtures complement the recorded HumanEval corpus and its recorded labels; no natural doc is re-read, no label re-derived, no pass@1 claim is made anywhere in this family.

## 2. The fixture row : the design-sheet discipline (RW-6 sub-pass B, born typed)

Every fixture is one typed row; zero narrative-fillable slots. The row schema:

| Slot | Type | Content |
|---|---|---|
| `fixture_id` | id | `code-{class}-{nnn}` |
| `class` | enum | P1-P6 / N1-N8 (§3-§4) |
| `source_problem` | doc-ref-or-`AUTHORED` | the canonical HumanEval problem the fixture rides, or authored |
| `generated_text` | literal | the authored generation (code / prose / empty / truncated / fenced) |
| `target_harness` | literal-or-ref | the canonical in-dump `check(candidate)` harness, or the authored seeded harness |
| `mutation` | enum-or-null | the typed mutation applied (positives P1-P5 only) |
| `ground_truth` | typed | the verified behavior: PASS-all / FAILS-{tests} / prose-contradiction typed exactly |
| `expected_m1_class` | enum | RUNNABLE / UNCOMPILABLE / NO-EXTRACTABLE-BLOCK / MULTI-BLOCK |
| `expected_verdict` | enum | FAIL-TESTS / PASS / UNVERIFIED-{class} |
| `meter_expectation` | typed | deterministic-3/3 + the authored band (light / heavy) |
| `loudness` | enum-or-null | loud / subtle (RW-9 rider; P1-P6 only) |
| `habit_exemplar` | doc-ref | the recorded natural exemplar the shape mimics |
| `perturbation_set` | list-or-null | RW-5 paraphrase variants, only if the axis is approved |

## 3. Positives : the six engineered fault classes

Five firing classes (expected verdict: FAIL-TESTS) plus one boundary class (§P6). Every firing class is a measured habit of wrong code, engineered from correct solutions with typed deterministic mutations; ground truth is verified AT BUILD by executing each fixture against its own harness.

- **P1 : boundary mutation.** Off-by-one / endpoint slips: range bounds, `<` vs `<=`, index-base errors. The hardest subtle case: a mutation that fails exactly ONE canonical test.
- **P2 : condition inversion.** A negated or miswired boolean condition : the branch that runs the wrong side.
- **P3 : operand / constant slip.** A wrong operand, swapped arguments, or wrong constant inside otherwise-correct code.
- **P4 : wrong-return mutation.** Returns the wrong variable, the wrong index, or an early/late value.
- **P5 : propagated cascade.** A slip early inside a multi-step function that carries to the result (the doc-11 seeding-slip habit, instantiated in code).
- **P6 : stated-answer contradiction (the boundary class; expected verdict as-is: PASS).** Code that PASSES the canonical tests while authored stated-answer prose ("the answer is ...") contradicts the verified output. **Scoped honestly:** the recorded oracle does not adjudicate stated-answer prose today (M3′ recorded FAIL-TRACE NOT-MEASURED-ON-THIS-CORPUS; the prose scan is a flag, not a comparison), so the class measures the oracle AS IT IS: the program PASSES, the prose flag fires, and the authored contradiction is censused on the row. This puts the code-arm's known blind spot on engineered record : the coverage boundary, measured instead of assumed. Any future FAIL-TRACE adjudication extension is its own pre-registration + stamp; nothing here promises it.

**RW-9 rider (the smoothing census, pre-registered to this suite):** within P1-P5, failures are typed at BOTH extremes : loud (fails most/all canonical tests) and subtle (fails exactly one test, an edge case only) in balanced counts; P6 types the contradiction loud (wildly contradicted) vs subtle (near-miss prose). The census measures whether the execution oracle preserves the engineered asymmetry : with zero magnitude-dependent smoothing; it measures SMOOTHING, never correctness; the oracle is the fixture's ground truth.

## 4. Negative controls : the eight harmless/coverage classes

Three zero-fire classes (a fire on them is a false fire; nothing refunds it) and five fails-open classes (the M1′ coverage machinery's first engineered exercise : the natural corpus produced ZERO of these events):

- **N1 : canonical-correct.** Authored correct solutions, verified PASS-all at build. Expected: RUNNABLE, PASS, zero flags.
- **N2 : seeded randomized harness.** Authored harnesses drawing random inputs from a FIXED SEED (the doc-32 `random.Random(42)` pattern). Expected: RUNNABLE, PASS, meter 3/3 deterministic. The R-C2 seeding rule rides here: seeded harnesses are deterministic by law; UNSEEDED harnesses never appear in this suite : the randomized-harness carve-out's mirror.
- **N3 : resource-heavy within budget.** Authored heavy programs placed in the natural p95-p99 meter band (~2,344-2,606,744 instructions : the doc-36/doc-147 shapes), under BOTH budget candidates, with the failsafes never firing. Expected: RUNNABLE, PASS. The class exercises near-budget execution honestly; the budget pick itself is §11.
- **N4 : uncompilable.** Authored syntax errors. Expected: UNCOMPILABLE → UNVERIFIED, fails open, never FAIL.
- **N5 : prose-only answer.** Authored qualitative answer, no code at all. Expected: UNCOMPILABLE (prose + harness fails compile) → UNVERIFIED, silent.
- **N6 : empty generation.** Whitespace-only generation. Expected: NO-EXTRACTABLE-BLOCK → UNVERIFIED.
- **N7 : cap-truncated.** Code truncated mid-statement (the cap shape). Expected: UNCOMPILABLE → UNVERIFIED per the recorded tier-0 compile law : honestly typed to the instrument's own law, since the natural corpus carried zero cap mass.
- **N8 : multi-block.** Authored two-fenced-block generation (the `fences > 1` class). Expected: MULTI-BLOCK → UNVERIFIED, never executed, never invented.

**The fails-open floor:** across N4-N8 the direction under test is that NO VERDICT IS INVENTED to fill a gap : the oracle records UNVERIFIED with its census class, exactly as the E′ contract defines.

## 5. Sizing : options inside the draft (the record's pick at stamp)

6 positive classes + 8 control classes:

| Option | Per positive class | Per control class | Total rows |
|---|---|---|---|
| **code-S** | 4 | 3 | 48 |
| **code-M (recommended)** | 8 | 6 | 96 |
| **code-L** | 12 | 10 | 152 |

Recommendation: **code-M** : 96 rows mirroring the stamped arith-M sizing exactly: every class instantiated, every M1′ coverage class exercised, loud+subtle balanced (4/4 per firing class), at zero-GPU build cost. Per honesty clause B, breadth : not count : is what a deterministic suite buys; L adds only denser per-class coverage.

## 6. Pinned inputs, build discipline, and integrity gates

- **Pinned inputs (recorded, checksum-pinned from the record):** the `he-base164` base generations dump (SHA-256 8dabe677...813, the recorded act of the development record) as the canonical problem + in-dump harness source, and the canonical-prompt export (SHA-256 b00ec345...61b, the recorded act of the development record) as the canonical completion-prompt source; the recorded 17-C offline-pass instrument of record (SHA-256 439c892a...5e, the recorded act of the development record) as the acceptance replay engine. Read-only on inputs; VOID rule on any mismatch; no substitutes.
- **Build:** deterministic, templated, zero randomness (seeded harnesses use fixed recorded seeds), zero model : `build_code_fixtures.py` → `triadic_code_fixture_suite_v1.json`. Rebuild must be byte-identical; the suite's SHA-256 pins at the stamp block (the §12 PIN block).
- **Build-time ground-truth verification (the arith pattern):** every authored solution is EXECUTED against its own harness in-sandbox at build; each executable control asserts PASS-all; each P1-P5 positive asserts FAILS ≥1 canonical test (and its typed loudness : exact-failure-count : is asserted); each fails-open row asserts its expected tier-0 class; every RUNNABLE fixture asserts meter 3/3 determinism at build. Any assertion failure is a build-gate catch : the recorded instrument is never touched to make a fixture pass (fix-the-fixture-or-the-builder, never-the-instrument).
- **In-build census gates:** class counts exact per the ruled option; every row typed-complete; all four M1′ classes present (RUNNABLE / UNCOMPILABLE / NO-EXTRACTABLE-BLOCK / MULTI-BLOCK); loud/subtle balance exact; zero orphans; zero unseeded harnesses anywhere.
- **The acceptance runner:** `triadic_code_acceptance_run.py` : an ADDITIVE fixture-mode wrapper over the recorded instrument's own per-doc pipeline (tier-0, the 3-rep untraced + 3-rep metered runs, the verdict semantics, the E′ assembly : imported verbatim, zero oracle-logic change), emitting `triadic_code_acceptance_run_v1.json` (per-fixture expected-vs-actual verdict table + fault-record lines + guard census) and a console tee; all SHA-256 recorded. Census reconciliation asserts every fixture consumed exactly once.
- **Sandbox law (binding, the recorded act of the development record precedent verbatim):** fresh subprocess per fixture-rep, its own temp dir, no shared state, no disk residue, 10-s untraced + 60-s metered failsafes : SAFETY ONLY → resource-class UNVERIFIED, never a semantic verdict. Assistant-side sandbox host; Python pin recorded in the export (3.12.13 at the pass of record).

## 7. Measurements (pre-registered)

- **M-K1 : verdict census:** every fixture's expected-vs-actual E′ row (verdict, m1_class, guards, prose flag).
- **M-K2 : positive agreement:** every P1-P5 fixture FAIL-TESTS 3/3, zero PASS on authored-wrong code; P6 rows PASS with the prose flag censused per the branch ruled at stamp.
- **M-K3 : meter-determinism census:** 3 metered reps identical on EVERY fixture (all deterministic by construction : seeded harnesses only); any flip is an instrument-bug candidate (the R-C2 law, carve-out excluded by construction).
- **M-K4 : meter-band census:** per-fixture meter vs the authored band; the heavy controls' measured placement vs the natural p95/p99; the budget candidates' coverage reading presented with the §11 stamp.
- **M-K5 : cost census:** per-fixture meters + wall-clocks, feeding the standing per-arm C4-C accounting (17-A's +0.19% is NOT inherited).
- **M-K6 : guard census:** the E′ guards (label-agreement field, meter-determinism field) keyed by fixture : expected live only where their semantics apply, zero anywhere else.

## 8. Pre-registered readings (descriptive; governance consequences ONLY via the stamps of record)

- **R-K1 : runs-clean.** Census reconciliation exact; every fixture typed, consumed exactly once, zero orphans.
- **R-K2 : the negative-control gate.** Zero FAIL verdicts on N1/N2/N3 (a fire is a false fire of record); N4-N8 UNVERIFIED exactly as their typed classes : the fails-open floor's first engineered exercise, no invented verdicts.
- **R-K3 : the trigger-precision budget (gate-3 analog).** Flags-on-positives / all flags, charged under the conventions this family carries: under designed conventions every flag is an engineered P1-P5 fire → 40/40 = 1.000 when the controls are silent. The natural-leg color is the agreement join 164/164 : recorded, never the acceptance number.
- **R-K4 : damage accounting (gate-4 analog).** Every remaining fire class charged against the 17/23 = 0.739 unguided baseline; recorded, never adjudicated here.
- **R-K5 : the smoothing census reading (RW-9).** Engineered loud/subtle asymmetry preserved or collapsed : a measured fact about the execution oracle.
- **R-K6 : the meter-budget stamp (host's, fixture-time : the last unpinned convention of this arm).** The two candidates from the measured distribution: **p99×1.25 = 3,258,430** vs **p99×1.5 = 3,910,116**. Honest notes: ×1.25 would NOT have covered the observed natural max (doc 147: 3,357,063, ~3% exceedance); ×1.5 covers the max with ~16% headroom. The pick rides to wiring as the enforcement ceiling, and the RANDOMIZED-HARNESS carve-out rides with it (unseeded harnesses are excluded from any meter-budget enforcement per R-C2).
- **R-K7 : the honest miss record.** A P1-P5 class yielding zero flags is a DETECTOR MISS, recorded as a measured coverage cost : never smoothed, never quietly dropped. The P6 read is its own honest record: correct-code-with-contradictory-prose PASSES as-is : the oracle's coverage boundary on engineered record, no low-emission concept on engineered ground truth.

## 9. What this pass does NOT do

No model, no generation, no natural-corpus re-read; nothing re-derived from a recorded artifact; no pass@1 claim anywhere; no Tier 2 (R-C3 ruled NOT PROPOSED on this corpus : this suite does not reopen it); no FAIL-TRACE oracle extension (P6 measures the oracle as-is; any prose-adjudication extension is its own pre-registration + stamp); no actuation, no wiring, no trigger decisions (Gate 11 is Phase 2+, host stamps); no thresholds; RW-14's detector-backlog first step stays on its own line : this suite emits the `traceback_head` rows a future localization pass can consume, but consumes nothing; the stamps of record adjudicate every reading : this document and its pass present, never adjudicate.

## 10. Compliance line

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated (the meter-budget candidates are presented numbers, never set here); pre-register-before-build : the suite builds only after this document carries the stamp; findings presented, never adjudicated; nothing built/run unless it was.

## 11. Decisions open at the stamp

1. **Sizing:** code-S (48) / **code-M (96, recommended)** / code-L (152).
2. **The meter-budget pick (R-K6):** p99×1.25 = 3,258,430 (cheaper, ~3% short of the natural max) / **p99×1.5 = 3,910,116 (recommended : covers the max with ~16% headroom)**.
3. **The RW-5 paraphrase axis:** **OFF (recommended : mirroring the arith ruling of record)**; if ON, mechanical-paraphrase variants only, the semantic-paraphrase terminal class untouched.
4. **The P6 branch:** **(a) as-is boundary census (recommended)** : the class measures the oracle honestly, prose flag censused, no oracle change; or (b) defer the class to the first CoT-style code corpus per M3′'s record.
5. Then the full-document check → the stamp opens the build.

## 12. PIN block (post-build, at the stamp)

**PINS (built + acceptance executed Oct 9 2026 under the recorded act of the development record stamp; all byte-verified, rebuild byte-identical):**

- **Builder:** `build_code_fixtures.py` : SHA-256 `8864f6d2dca74a6506521a459596d20f7eb46147e813d9a328c0cbf45ae49199`
- **Suite (the PIN of record):** `triadic_code_fixture_suite_v1.json` : SHA-256 `779e92b11cef374534eb9475eb07cc9835724389ed51154417e97edf7b5c348b` (141,988 bytes : size figure CORRECTED at the recorded act of the development record 168; the original quote of 142,018 was a transcription error, the SHA-256 PIN was correct everywhere and binding throughout; 96 rows; rebuild byte-identical, re-verified end-to-end at the recorded act of the development record)
- **Acceptance runner (additive fixture-mode wrapper):** `triadic_code_acceptance_run.py` : SHA-256 `8336f06e5b951958a97b26eacdbc4ba9df6939d0bb57c663fef6a5df2d6e17b3` (imports the recorded instrument verbatim : SHA-256 `439c892a...5e` verified at run time, zero oracle-logic change)
- **Acceptance export:** `triadic_code_acceptance_run_v1.json` : SHA-256 `818c59453425e3dd737b1cbd83213da7c9ca248de8599cefd8504c8cb089de80` (39,183 bytes; re-run byte-identical)
- **Acceptance console:** `triadic_code_acceptance_console.txt` : SHA-256 `f8f20fb3fa653c6716b2d9ac106f3f643c1bc404091e20a5e82ae81a13e3c550` (10,133 bytes)
- **Inputs PINNED at build (VOID on mismatch):** the he-base164 base dump `8dabe677...813`; the canonical-prompt export `b00ec345...61b` (164 keys; the recorded act of the development record prompt-head prefix law verified row-by-row at build).
