# RW-17 Code Corpus Build Spec : the fresh code one-sheet (leg: code / he-family)

**Status: STAMPED Oct 12 2026 (the recorded pinning act; the drafted bytes frozen at the stamp). Nothing is built under this spec until the stamp.** Companion to the PINNED RW-17 pre-registration of record ([rw17-fresh-corpus-preregistration.md](rw17-fresh-corpus-preregistration.md), 10,595 B, SHA-256 64f87bc01906ee6f5a50d38c2b09c09aa9f089f14803cfae9e8a07dd0af74075; the pinned bytes are frozen). The pre-register-before-build law binds: this one-sheet is drafted BEFORE the builder exists. the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated.

## §1 PURPOSE

The code leg's fresh negative population: 400 genuinely NEW, never-walked code problems (the recorded act of the development record law), disjoint by SOURCE from the walked he corpus (the 164 HumanEval canonical docs, [triadic_canonical_prompts_he164.json](triadic_canonical_prompts_he164.json)) : code is a different dataset entirely, so every code task is never-walked for this program. Labels via the standing 3-rep majority rejudge: the fresh labels file IS the code leg's labels of record.

## §2 SOURCE POOL (the one ruling option this sheet carries)

**the code dataset of record (the public basic-python-problems pool, the FULL config, 974 tasks, task_ids 1..974)**, loaded through the host's standing datasets cache. Split sizes verified at drafting: the full config serves all 974 tasks; the paper's canonical groupings are task ids 1-10 (few-shot prompt), 11-510 (test), 511-974 (train 374 + validation 90); the "sanitized" config is a 427-task relabeled subset.

**The pool ruling, presented for the stamp:**
- **OPTION A (recommended): the full 974 minus the 10 few-shot prompt tasks (ids 1-10) → a 964-task pool.** The 10 prompt tasks are conventionally reserved for few-shot prompting; excluding them costs nothing at scale 400 and keeps the pool untouched by any prompting convention. Zero selection pressure (400 of 964).
- **OPTION B: the sanitized 427-task subset.** Cleaner relabeled tasks, but 400 of 427 leaves almost no headroom and the sanitized subset is a DIFFERENT (edited) population : a stricter, smaller pool for no adjudicative gain.
- **OPTION C: the full 974 including ids 1-10.** Maximally simple; only costs the 10-task convention.

## §3 SELECTION RULE + SEED (zero selection freedom)

1. Load the pinned pool (per the §2 ruling), enumerate by task_id ascending.
2. Deterministic seeded shuffle: `random.Random(20261013).shuffle(indices)` over the ascending task_id-sorted index list.
3. Take the FIRST 400 shuffled indices.
4. Sort the 400 selected by ORIGINAL task_id ascending; that order IS the doc order.
5. **Disjointness receipt:** zero overlap against the walked he corpus (different dataset; the receipt asserts no task-text collision anyway, fail-loud).

## §4 SCALE + DOC-ID ASSIGNMENT RULE

**Scale: 400 (the approved stamped scale).** Doc ids = the contiguous int run **0..399**, assigned in the §3.4 order. Parity split pinned BEFORE the walk: **even = calibration, odd = held-out** (the census applied BEFORE the split; non-int doc_id a hard exit).

## §5 THE PROMPT FORM + THE LABELS OF RECORD

- **Prompt form (pinned):** the code canonical completion register : the task `text` + the test-list block (`Your code should pass these tests:` + the task's `test_list`), raw completion, no chat template, no few-shot prefix (the he leg's raw completion register matched to code's own convention). The manifest carries per doc: doc_id, task_id, text, test_list, test_setup_code, the canonical code (for the rejudge harness only, never shown to the model).
- **Labels : the standing 3-rep majority rejudge discipline (the triadic_rejudge.py discipline carried verbatim):** each generation executed 3 times, each rep in a FRESH subprocess with a hard timeout and its own temp dir, no shared state; 2/3 or 3/3 reps pass ⟹ PASS, else FAIL. **Honest note:** the recorded triadic_rejudge.py is HumanEval-keyed (it recovers canonical prompts from doc_id via openai_humaneval) : the fresh-code rejudge is its OWN small build act at the builder phase (the DISCIPLINE carried verbatim: fresh subprocess per rep, timeout, isolation, majority vote), executing the code test_list harness the manifest carries. The fresh rejudge output file is the code leg's labels of record.

## §6 THE WALK DISCIPLINE

- **Tag:** `rw17-code-fresh` (distinct from every recorded tag).
- **Register:** the he leg family's decode discipline (raw completion; the code-family budget class; EOS-faithful). Exact mechanics pinned in the walk-vehicle build spec (§9); this sheet pins the intent.
- **The 10 loop fixtures ride the leg UNCHANGED** (instrument built-ins; the positives fixed).
- **Arming carried from the pinned sheet:** code arms Side F ONLY (the recorded act of the development record prior evidence; unarmed Side C contributes -∞).

## §7 CENSUS DISCIPLINE + ACCEPTANCE

**Census:** every EOS@step0 doc censused AT READOUT with the fail-loud premise verification inherited; census BEFORE the parity split; the fresh rate MEASURED, never assumed (the he-family's old walks recorded no empty-form docs; the fresh rate is the fresh measurement).

**Acceptance (the builder's own, run before any walk):**
1. Determinism: two consecutive builds byte-identical.
2. Scale + ids: exactly 400 docs, ids the contiguous 0..399 int run.
3. Pool receipt: the pinned pool's task census (split sizes + the ids 1-10 exclusion per the §2 ruling) printed and asserted.
4. Disjointness receipt vs the walked he corpus (fail-loud).
5. Schema: every doc carries doc_id/task_id/text/test_list/test_setup_code/code; malformed docs a hard exit.
6. Pins: the builder prints its seed (20261013), the pool ruling, and the manifest's SHA-256 : the pin of record for the walk.
7. **Honest scale note (owned, non-predictive):** halves ≈ 200 → count-ceil ≈ 10; the one-sided 95% Wilson upper ≈ 8.2% : the sheet's OWNED granularity limit, reported on every reading. The recorded baseline anchor: the old he leg read 4.8780% held-out (4 fires vs its ceil 5) : the only old leg within budget. A code-leg kill on a few fires is noisy by construction and is reported as such.

## §8 THE REJUDGE ACCEPTANCE (the labels act's own)

The fresh-code rejudge runner carries its own acceptance at build: the 3-rep discipline verified on deterministic known-answer fixtures (a program that always passes → 3/3 PASS; one that always fails → 0/3 FAIL; a deliberately flaky harness simulated by fixture, majority resolved as pinned); timeout handling typed; the labels file carries the rejudge tool's own SHA. Labels are development-free adjudication inputs : never a gate on the corpus build itself.

## §9 THE WALK VEHICLE (the honest finding + the additive lane)

**Drafting-diligence finding (verified against the recorded instrument's bytes this session):** the recorded v32.2.1's built-in `humaneval` leg is hardwired to the HumanEval canonical prompts + the he-rejudge labels keyed by HumanEval task ids; no path loads an code-class manifest. **The fresh code corpus cannot walk on the recorded v32.2.1 as-is.** The lane is the §8 lane of the math sheet, identical: the **v32.2.2 additive corpus-mode extension** (its own stamped build spec; anchored edits; every existing leg byte-identical; the recorded file untouched; recorded caches valid; decode + telemetry unchanged) : drafted at the word of record, BEFORE any walk.

## §10 COMPLIANCE

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; pre-register-before-build (this sheet + the pool ruling precede the builder); deterministic selection, zero selection freedom; the 10 loop fixtures unchanged; the census before the split; the labels via the standing rejudge discipline : findings presented, never adjudicated.
