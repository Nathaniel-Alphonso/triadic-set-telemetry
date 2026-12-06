# The Exit-Verdict Instrument Design Sheet : the offline posture annotator

**Status: DRAFTED Oct 9 2026; STAMPED Oct 9 2026 (the recorded annotator-open act). ALL THREE D-S DECISIONS RULED; THE ANNOTATOR BUILD + ACCEPTANCE RUN OPEN UNDER THIS STAMP. The ruled decisions (folded into §11): D-S1 = (a) ALL FOUR LANE FAMILIES in the acceptance replay corpus; D-S2 = (a) EVERY COMPUTED FEATURE RECORDED in the export (the full feature record : nothing recomputed later); D-S3 = THE MAPPING STAMP : the §5 typed rule set is hereby PRE-REGISTERED: grades fire on typed rules only, the mapping's only numeric element is the near-tie band carried as the RECORDED census value (gap ≤ 0.25, the 6/41 census), cited, never re-set, re-derived, or adjudicated; the score is recorded magnitude, never a grade trigger. The D-EV2(c) anti-silent-threshold guard is SATISFIED : the mapping exists as a stamped pre-registered object. Instrument name per this sheet: triadic_exitverdict_annotator.py. the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated.**

## 1. The instrument in one line

A deterministic offline annotator that reads a run's recorded exports and writes a **NEW** export carrying: (i) the walk-level **posture score** (a measured magnitude, recorded per walk); (ii) the **typed verdict grade** (clean / degraded / calibrated-rejection), fired by typed rules only; (iii) **RW-4 measured-confidence annotations** on every flagged E event; (iv) **[DEPENDENCY_GAP] naming** on the verdict wherever the record cannot verify a claim the walk leaned on. Zero model contact, zero oracle change, zero detector change. It reads state and names it; it never moves a line.

## 2. The sandbox and additive laws

- The recorded exports are records of authority and are **NEVER edited** : the annotator writes only its own new export, keyed to the run it read.
- The instrument imports nothing from the live harness; it is a standalone offline reader (the offline-pass class, the fixture-mode-wrapper precedent: additive, zero logic change to anything recorded).
- Deterministic by construction: same inputs → byte-identical export; rebuild and re-run must match, checksums pinned at build (§12).
- The sandbox law verbatim: fixtures and replays measure instruments on recorded ground; the exit-verdict never adjudicates the model : it grades the verdict a walk's measured state supports.

## 3. The input contracts v1 : typed, from recorded schemas only

The annotator v1 reads four recorded lane shapes (exact export SHAs pinned at build):

1. **The T2 telemetry dump** (per-doc records): the measured-state source : per-step columns `token / phase / content_mass / emitted_p / margin / second_p / second_str / a / dead_share / dead3-5 / E / f / H / id / t` and the commitment rows (K, gamma, hedge, second choice, emitted_p/margin/content_mass). The **margin column is the top-2 gap** : the near-tie band's mechanical source.
2. **The E′ fault record** (code arm, per-doc rows): `doc, label, verdict, m1_class, guards, reps, meter_reps, stated_answer_prose, rejudge_pass, agreement, block_chars/lines, fences, generated_len_tokens, pass@1_dump`.
3. **The E″ fault record** (prose arm, event rows): `doc_id, slice, leg, detector, event_type, detail` : the typed promotion/conflict/immunity/establishment classes.
4. **The 17-A acceptance export** (runtime arm): `fire_records, per_doc_raw/chat, guard_events, three_way_equivalence, gate4_damage_accounting, timing_c4_profile`.

**The honest INPUT-MISSING class:** a run's export carries whichever lanes it carries; where a lane is absent the annotator types the fact `INPUT-MISSING` and proceeds on what is present : it never fabricates a missing input and never guesses a value. (The permitted-but-where-present inputs: Gate-10 **CMI** (Config Match Index, 1 - ½‖p_live - p_config‖₁) and **W_e** (EPISTEMIC V2's per-point confidence weights) : recorded quantities; v1 consumes them ONLY where a run's export actually logs them; neither is invented.)

## 4. The posture score : the measured magnitude (D-EV2, first half)

The score is a **typed feature record**, not a free number. Per walk, from the lanes present:

- **The flag census** : counts by typed class from the fault records (E′ verdict/m1_class/guards; E″ event_type; the 17-A fire_records), plus the fails-open census (UNVERIFIED rows counted as what they are).
- **The near-tie band features** (candidate C's ruled role) : from the margin column: the fraction of content steps inside the band, the count of flagged steps inside the band, and whether the walk's decisive reads sit in-band.
- **The σ-envelope read** : within-run RELATIVE state only (per-step E/f/H and margin statistics read against the walk's own pre-flag baseline). Wall-clock absolutes are banned from banking (RW-7's law adopted here too).

The score is **recorded, never adjudicated**: it is magnitude carried in the export; no grade fires from the score's value.

## 5. The typed grades + the pre-registered mapping (D-EV2, second half : stamped HERE or not at all)

Three grades, fired by **typed rules only**:

- **CALIBRATED-REJECTION** fires when a **[DEPENDENCY_GAP]** is present (§6) : a typed trigger, no number anywhere.
- **DEGRADED** fires when any flagged E event carries an RW-4 annotation below its typed confidence rule (§8) : typed: the annotation rules are class rules, not cut values.
- **CLEAN** otherwise.

The mapping's **only numeric element** is the near-tie band, and that number is the **recorded census value (gap ≤ 0.25, the 6/41 census)** : carried as a cited recorded number, never re-set, re-derived, or adjudicated here. The score-to-grade mapping is thereby pre-registered as a typed rule set: **the host's stamp on this sheet is what makes it exist** : the D-EV2(c) guard satisfied at the sheet level, before any instrument is built.

## 6. Candidate A mechanics : [DEPENDENCY_GAP] naming

The annotator consumes the **already-typed gap classes** in the recorded fault records; it invents no taxonomy:

- The **UNVERIFIED** class (the fails-open census : the record could not verify the block: uncompilable, no-block, cap-truncated, multi-block, marker-miss).
- The **answer-provenance violation** class (the arith arm's M3 class of record).
- The **stated-answer contradiction** prose flags (the code arm's `stated_answer_prose` boundary census).
- The **establishment-law** and promotion/conflict events (the E″ typed classes).

Where any of these name a claim the walk leaned on that the record cannot verify, the verdict **names the gap class in the verdict line** and the walk exits in the calibrated-rejection grade: usable output whose limitation is typed, named, and honest (the V2 fabrication taxonomy's posture-side enforcement, AIRGAP V3's [DEPENDENCY_GAP] : the item-74e entry, ruled into this instrument).

## 7. Candidate C mechanics : the ambiguous band as degradation input

The band is an **input feature to the degradation function, never a verdict trigger**: a walk whose decisive reads sit inside the recorded ambiguous band carries that fact into its score's band features (§4) and into every RW-4 annotation on a flagged step inside the band (the annotation carries its band membership on its face). The founding 40-60% middle-band intent, reworked onto measured state : the census band, not a self-reported confidence number.

## 8. RW-4 annotations : the per-event measured-confidence columns

On every flagged E event (D-EV3 ruled scope: **flagged E events only**, across the three recorded lanes : E′ rows, E″ event rows, 17-A fire records), the annotator computes and records:

- `posture_conf` : the measured-state read at that step/row (the σ-envelope class inputs present in the walk's lanes), from measured state only, never self-report.
- `band_member` : whether the event's decisive read sits inside the near-tie band (candidate C's per-event home).
- `conf_rule` : the typed rule the annotation satisfied.

The annotations are written to the **new export**, keyed to the recorded event; the recorded fault records stay byte-untouched.

## 9. RW-2's lockout rider : the hinge to the restoration side

The DEGRADED grade carries a **lockout flag** when the measured state is of the typed class RW-2's lockout clause names: too degraded for actuation to be net-positive : no expected-benefit estimate overrides a failed measured state; the action is to exit with the degraded verdict, not to act. The flag is a **typed hand-off**: it names the walk for the restoration side's drag-vs-value criterion (the companion pre-reg's RW-1) as locked-out : the act side may not act on it regardless of the ratio's estimate. The two documents' shared hinge, executed in type.

## 10. Output contract + acceptance design

- **Output:** a per-run JSON export (walk-level: the feature record, the score, the grade, the gap names, the lockout flag) + per-event annotation rows keyed to the recorded events; a console corroboration file. The export is the record of authority; the console corroborates.
- **Acceptance (zero-GPU, offline):** the annotator replays over the recorded runs' exports with **typed expected outputs authored by hand first** (the fixture law: fix-the-fixture-or-the-builder, never-the-instrument), then the instrument must match them exactly : runs-clean, determinism, and no-touch receipts for every recorded input (checksums in, checksums recorded, byte-diff zero on the inputs after the run).
- **Determinism:** re-run byte-identical; rebuild byte-identical.

## 11. The ruled decisions (host, in-chat Oct 9 2026, record the recorded act of the development record)

- **D-S1 : the acceptance replay corpus: RULED (a) ALL FOUR LANE FAMILIES** : the 17-A acceptance export + the 17-C offline-pass export + the 17-P2 offline-pass export + the T2 telemetry dump; full lane coverage, the INPUT-MISSING class proven on every lane shape at once.
- **D-S2 : the feature record's width: RULED (a) EVERY COMPUTED FEATURE RECORDED IN THE EXPORT** : the full feature record; nothing recomputed later (recomputation a silent-edit class of risk).
- **D-S3 : the mapping stamp: RULED (the stamp itself)** : the §5 typed rule set is hereby PRE-REGISTERED as a stamped object: the grades fire on typed rules only; the only number in the mapping is the recorded census band, cited, never re-set.

## 12. PIN block (filled at build : the recorded act of the development record build + acceptance run of record)

- **Instrument:** triadic_exitverdict_annotator.py v1.0.0 : SHA-256 d458f480f70721d7e09a71bddb82d6cc870ea1e6356d9425f17caf6b3d37e152
- **Acceptance driver:** triadic_exitverdict_acceptance_run.py v1.0.0 : SHA-256 b1156d023375098ebde83f08c32c1ac60f79096c70b84f3f16083277f0fdf790
- **Hand-authored fixtures (authored BEFORE the run):** exitverdict_acceptance_fixtures_v1.json : SHA-256 2083233aaafd323b2512581e0ec667cf849637db974db0075825f624410b8b4e (29 rows)
- **Acceptance export of record:** triadic_exitverdict_annotator_run_v1.json : 1,081,052 B, SHA-256 c4213bbc92c9d327c29ff08ea492067645ab67d0e7ce4d83bce29299239d09b3 (re-run byte-identical)
- **Acceptance console (corroboration):** triadic_exitverdict_acceptance_console.txt : SHA-256 1cf9ae2427f690b05294b1f45767cc3a12c8990ad6556094d0805de253375772
- **Pinned inputs (all UNCHANGED before/after : R-EV3 no-touch receipts):**
  - triadic_code17c_offline_pass_v1_per_doc.jsonl : 2ed76fd841c6c1ce0b5a92d0dacc2a42c5f68b5be4c4dcbc3de2e7a67eea1929
  - triadic_prose17p_offline_pass_v1_per_doc.jsonl : 6309d7f2bea94196b3adbb40420a158a9b0b26c41fec47b3c5340345523c7250
  - triadic_p2corpus_offline_pass_v1_per_doc.jsonl : 966fa4da2ad7fd5eba147169f3303b9963a193fa97a67c047b05ee42a07197c9
  - gate17a_acceptance_run_v1.json : c8703a9571cea8c3a24f1f3c5fa7ad1c80071864c16f6a94f0fbc7f6f9833bb3
  - triadic_generations_p2corpus_raw_v1.json : 8ba17942eff1ffb78149deee5fd7aa287afc72cbe57f533ee06617610fee019b
  - triadic_generations_p2corpus_chat_v1.json : d3eb049df72b68e3e7620428db72ba2e02c686a5f1e69c8e66a1652bbe0460f9

**Build-gate catches, recorded honestly (fix-the-fixture-or-the-builder, never the instrument's inputs or the recorded records):** the first acceptance attempt FAILED 5/29 : cause-adjudicated: (1) BUILDER BUG : the P2 gap naming double-prefixed the shape (the recorded record's detail.shape already carries the full class name PROMOTION-A/PROMOTION-B; the builder prepended "PROMOTION-"), 4 fixture rows affected : fixed-the-builder; (2) FIXTURE AUTHORING MISS : the 17A raw:2 expected row omitted the recorded record's ctrl_false_parses=1 (the record carries rt_false_parses=1 AND ctrl_false_parses=1; the annotator read the record faithfully), 1 row affected : fixed-the-fixture (the third authoring-time correction, recorded). Re-run after the fixes: ALL 29/29 MATCH, both determinism runs byte-identical, all input receipts UNCHANGED.

## 13. v1.0.1 addendum : the margins-join run PIN block (record the recorded act of the development record; the recorded act of the development record stamp)

- **Instrument:** triadic_exitverdict_annotator.py **v1.0.1** : SHA-256 9ff431aaa6b844151fc2fb054de722ee761e1b821c1a7182abb5d0cfe2933c15 (typed band bindings per §13's the recorded act of the development record pre-registration; decisive read = last ANSWER-phase commitment gap else last commitment gap; FAIL-IN-BAND / PASS-OUT-OF-BAND; all-pass walks grade CLEAN; zero-commit walks stay INPUT-MISSING)
- **Driver:** triadic_exitverdict_acceptance_run.py v1.0.1 : SHA-256 5c468c928147244446b2ca26be3e7a7a8321040f9380618986362a9bde898a9b (band-block fixture comparison added)
- **Hand-authored fixtures v2 (BEFORE the run):** exitverdict_acceptance_fixtures_v2.json : SHA-256 3ed677994f4745d3e47e5381264f7458e02bdff344fa9dad8f1d717180812636 (31 rows: 24 regression + 7 margins-join)
- **Acceptance export of record:** triadic_exitverdict_annotator_run_v101.json : 1,127,004 B, SHA-256 1b17575364cd6a674c34f71737756f7f8296c6d6fc63e5a3af9d8381198f54e1 (re-run byte-identical)
- **Console (corroboration):** triadic_exitverdict_acceptance_console_v101.txt : SHA-256 0145551fd882cbfb3d07beaedd67c808305866abc4419955bf6f7e0f5ac63154
- **Added pinned inputs (all UNCHANGED before/after):** t2margins_t2-math-full_thin.jsonl : c0f5cca616833a5a2426ab6da63c1c4a37cde78848be612cfc2350a3b8ac93b9; t2margins_t2-math-chat100-a1_thin.jsonl : 044d9fafa223e486c6c1d54f9f736caae2619efe60398da8250d93ea78dde3bf
- **Acceptance:** R-EV1 31/31 PASS (first attempt, zero catches); R-EV2 determinism PASS; R-EV3 no-touch PASS. Census deltas v1.0.0 → v1.0.1: CLEAN 1,384 → 1,732; DEGRADED 640 → 292; CALIBRATED-REJECTION 44 unchanged; the 17-A lane 1,317 CLEAN + 2 FAIL-IN-BAND DEGRADED (raw:266, raw:1030) with lockout.
