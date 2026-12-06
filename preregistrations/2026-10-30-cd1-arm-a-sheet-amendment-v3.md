# The Arm A Sheet Amendment v3 (the Position-Aware Resolution Rule) (PINNED Oct 30 2026, PRE-BUILD)

Status: STAMPED Oct 30 2026 (the recorded pinning act; the drafted bytes frozen at the stamp), written PRE-BUILD at the command of record ("okay lets continue
with the amendment act, lets get the prereg first prior to the uild
act"). The bytes of this sheet pin at the amendment stamp and are
never edited after (the AP17 amendment precedent; the recorded acts of the development record stamp law). Until that stamp, NOTHING opens: zero GPU, zero
decodes, zero build hours; the builds of S6 open only at the stamp on
THIS sheet. The v1 and v2 generations STAND RECORDED as the honest
records they are, never retro-edited; this sheet amends the STAMPED
first-value-commit resolution rule (the recorded acts of the development record receipts) and
opens the v3 generation FORWARD only. (offline paper act only, zero
GPU, zero decodes, zero build hours; Oct 30 2026; the datum constant of the program unmoved
(the datum form); no thresholds set, moved, or adjudicated; findings
presented, never adjudicated ). That law
rides every section of this sheet.

## S0. Purpose and lineage

THE RULING, verbatim: "okay lets continue with the amendment act,
lets get the prereg first prior to the uild act" -- the amendment act
of the recorded act of the development record taken up, the prereg BEFORE the build act. THE ONE MOVE:
the position-blind value-resolution rule of record becomes the
POSITION-AWARE rule. The rule of record (stamped at the recorded acts of the development record,
read at the recorded act of the development record): resolve_span_commit picks the FIRST commit row
float-equal to the span's first numeric value -- position-blind, so
every same-doc same-value occurrence collapses onto one row. The
measured cost of that collapse (S2 receipts): misattribution exposure
on BOTH lanes, never only the AA1 pool. The amendment is a CORRECTNESS
act first and a pool-recovery act second -- the stated aim, the best
and most comprehensive token-level view possible, is served by the
rule that resolves each occurrence to its own step.

## S1. The position-aware resolution rule (the law, stated exactly)

THE RULE: each occurrence resolves to the commit at-or-covering its
OWN step whose token float-equals the occurrence's first numeric
value. The occurrence's OWN step is the aligned node row's step for
that occurrence (the occurrence positions occ 0..3 each carry their
own step_start/step_end at the aligned level); the candidate commit
set is the commits of the same doc whose step range at-or-covers the
occurrence's step; the token match is float-equality between the
commit's value token and the occurrence's first numeric value, the
standing float-equality convention unchanged.

THE RESOLUTION-OUTCOME CLASSES, NAMED per row, fail-loud:
RESOLVED-OWN-STEP (the rule's success) / step-outside-cache-coverage
(no commit of the doc at-or-covers the occurrence's step) /
value-mismatch-at-own-step (coverage exists at the occurrence's step
but every covered commit's token float-differs) / UNRESOLVABLE-NON-
NUMERIC (the standing class, unchanged).

ONE RULE FOR BOTH LANES -- the conflation guard: never two resolution
rules. The AA1 lane AND the AA2 lane resolve under the same
position-aware law, so the AA2 lane re-resolves too: rows shift
wherever values repeat in-doc, and THE SHIFT ITSELF IS A FINDING,
never forced, never smoothed -- presented at the door either way.

## S2. The receipts that ground the amendment (all measured, recorded)

- THE AA2-SIDE EXPOSURE (the recorded act of the development record, jq on the recorded aligned export
  aligned_spans_v2.json, sha256 263b2459e37aa974d519b1869e3bd92139d2d584e053e4cb811c4cf1ef6010b8, 10792116 B, verified fresh
  this session): the a2 legs carry 7,115 statements; 494 in-doc
  repeated-value groups (same stated value at >=2 occurrences in one
  doc) covering 6,947 of 7,115 statements (97.6%); ALL 494 groups at
  DISTINCT step_start values (the positional exposure proper); only
  168 statements ride a doc-unique value; 96 verdict-false statements
  == the 96 AA2 positives census, exact; 67 of the 96 slips ride a
  repeated in-doc value -- the measured AA2 positive-side
  misattribution exposure under the position-blind rule.
- THE AA1-SIDE EXPOSURE (the census re-derivation, console
  a1_pool_census_v2_redo_console.txt): 371 promotions /
  0 cross-value / 177 same-value different-STEP at the aligned level
  / 0 same-step-only / 194 zero-DV-docs; arithmetic 177 + 194 == 371
  exact. The 177 pool is what the collapse costs on the promotion
  side; the 6,947 figure is what it exposes on the slip side.
- THE IN-THE-WILD INSTANCE (the doc-0 sighting, the recorded act of the development record): value "7"
  at steps 7-15 and again at 12-13 -- the value-collapse exposure
  live in one doc; the measurement says the pattern is near-
  universal, never an edge case.
- THE JOIN-RULE READ (the recorded act of the development record): the corpus carries multiple
  occurrence positions at different steps (aligned node rows occ
  0..3); the JOIN collapses them; the recorded acts of the development record mechanism line was
  CORRECTED in the record -- the collapse is the rule's, never the
  corpus's.
- THE LATENT HOLE (the recorded act of the development record): the v1.2.7 pair law asserts
  different t_0s but never different hidden ROWS -- float-equal
  values like "5" vs "5.0" could pair the same row. Closed in the
  same act at S4.

## S3. The map-binding extension (the step field through B0)

The B0 extraction rows currently ride value-token spans only, the
step DROPPED at extraction time -- the amendment carries each
occurrence's own step_start/step_end through the map binding into the
inventory rows, one row per occurrence, the occurrence index and doc
id carried beside. The inventory v3 schema gains the occurrence-level
step fields; every resolution outcome (S1 classes) named per row; the
B0 acceptance receipt counts the classes per lane. The map itself
(the stamped map sha 61a56000458e028071a93cf0ad12a221f30768c01157aea412c75ccfef03a173) is UNTOUCHED -- the extension reads
fields the aligned bytes already carry, never edits the map.

## S4. The pair-law hidden-row inequality extension

The pair laws (AA1 the same-quantity different-step bind; AA2 the
slip-against-clean bind) gain the assertion: the two rows of each
pair ride DIFFERENT hidden rows -- distinct (doc, occurrence, step)
bindings, asserted per pair, fail-loud with its own NAMED class
PAIR-LAW-HIDDEN-ROW-EQUALITY (a true data finding at the door,
presented never smoothed). This closes the 1161(e) hole in the same
act: float-equal values never pair onto one row under the new law,
and the pair law now SAYS so in bytes.

## S5. The expected populations, pre-committed honestly

- AA1: pairs up to 177 before join losses (the pool bound); the
  invariant pairs + unpaired + 21 unresolved == 371 promotions,
  asserted at B0 and at the run.
- AA2: 73 pairs / 23 unpaired under the position-blind rule -- under
  the position-aware rule EXPECTED TO HOLD OR SHIFT, and given 67 of
  96 slips ride repeated in-doc values, MOVEMENT IS THE EXPECTATION,
  named honestly here BEFORE the run: any shift is the correctness
  receipt, never a defect of the instrument.
- The v1 landing (141 pairs = 140 same hidden row + 1 different; the
  the recorded acts of the development record read) and the v2 landing (POPULATION 520 = 148 paired +
  372 unpaired; the recorded acts of the development record receipts) STAND as their own honest
  records under their own rule of record -- the v3 rerun's deltas
  read AGAINST them, never over them.

## S6. The builds and the sequencing (OPEN at the stamp on this sheet)

- BUILDER v1.3.0 (cd1_arm_a_cohort_inventory_build_v130.py, card-name
  law: the distinct versioned name; v1.2.7 STANDS superseded, never
  republished): the map-binding extension (S3), the position-aware
  resolution (S1), the occurrence-level rows, the resolution-class
  census, the pair-law hidden-row assertion (S4), the extended
  selfcheck battery (the known-answer lanes: one occurrence
  resolving to its own step beside a same-value different-step
  sibling; the coverage class; the value-mismatch class; the
  hidden-row equality fail-loud lane).
- RUN TOOL v1.0.5 (cd1_arm_a_separation_run_v105.py; v1.0.4 STANDS
  superseded): reads the inventory v3 at the occurrence level,
  resolves under the SAME one rule, the S1 classes named per row in
  the receipts, the pair-law assertion re-checked at load, the
  raw_gap probability-domain recognition (the v1.0.4 law) carried
  unchanged, the extended battery + the full selfcheck.
- THE B1 OPERATOR MODULE: UNTOUCHED (stamped accepted, never edit)
 -- the operators read the resolved rows; the amendment touches the
  BINDING, never the operators.
- BLOCK 1: the builder run (the inventory export v3; the v1/v2
  exports STAND as bytes of record). BLOCK 2: the v1.0.5 card into
  triadic_evaluation + --selfcheck (the extended battery; the PASS
  count named at the build receipt). BLOCK 3: the v1.0.5 run of
  record reading the inventory v3 at the console line, the export v3
  + receipts back verbatim (INPUT PINS, POPULATION with the S1 class
  census, CACHES, DISCOVERIES, W_U, the EXPORT sha256 + bytes, the
  NAMED CENSUS incl. the raw_gap READ rows), then the export to the
  project library and the B3 readout v3 at my door. The map +
  tokenizer pins ride the standing command of record unchanged (the
  stamped map sha 61a56000458e028071a93cf0ad12a221f30768c01157aea412c75ccfef03a173, the tokenizer sha 79e3e522635f3171300913bb421464a87de6222182a0570b9b2ccba2a964b2b4, both at the
  console lines as before; the inventory sha the line, the S3
  precedent). ONE RERUN, zero GPU, zero decodes, zero build hours:
  the walks ARE the caches, nothing re-walked.
- THE DEFERRED ACTS, named honestly (native execution unavailable
  three turns running): the py banned-token rescans (owed since item
  1161's bash record, from --start '## ITEM 1160') and the B3 readout v2
  (the position-blind baseline: the AA2 paired contrast, the raw_gap
  margin census, the 1 AA1 pair's numbers) -- THE FIRST ACTS when
  native execution returns, BEFORE the v3 builds open: the readout v2
  banks the baseline the v3 deltas ride against. The new builds'
  banned-token scans + selfchecks land at the build act, inside this
  sheet's acceptance section, then.

## S7. The standing

the datum constant of the program unmoved (the datum form); no level-sets set, moved, or
adjudicated anywhere; the ten steps of record riding, steps 2-9
unopened, step 10 last; zero GPU, zero decodes, zero build hours
until the stamps open the builds; the findings presented, never
adjudicated (offline paper act only, zero GPU, zero decodes, zero build hours;
Oct 30 2026; the datum constant of the program unmoved (the datum form); no thresholds set,
moved, or adjudicated; findings presented, never adjudicated )
