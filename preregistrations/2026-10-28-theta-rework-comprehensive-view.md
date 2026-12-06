# The theta rework comprehensive view: the whole problem on one sheet

**Status: PRESENTED Oct 28 2026 (the rework view of record; a reference sheet, never a pre-registration; no reading ruled, no direction adjudicated; the rework pre-registration the next act at the word of record).**

AMENDED Oct 28 2026 (the recorded act of the development record): the S1 cache-structure line first
said "15 per-step monitor rows per doc" -- WRONG, born from the
recorded thin-extract consoles' own "per-step rows" phrasing (their
counts are records x the 15 monitor COLUMNS, not step counts). The
caches carry the FULL per-step series: one monitor row per step of
every walk. The original bytes (sha 3d4e0075...f7380fe1) superseded
by this amendment, recorded openly, the card republished.

(offline paper act only, zero GPU, zero decodes, zero build hours; Oct 28 2026; the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated -- the host's stamps decide)

## S1 the two populations, exactly

THE KNOWN-BAD POPULATION: 10 engineered loop fixtures, instrument
built-ins, byte-identical across all four legs (the within-set
byte-identity receipt, the recorded act of the development record Stamp-2 semantics; the recorded act of the development record
cross-leg law). The Phase-0 finding carried in the instrument's own
comment: the loop pattern must be seeded IN the prompt (the original
chant phrasing ended early and the positive control never
materialized). A fixture that ends before 32 steps is typed INERT
(never materialized its pathology). The 10 prompts, verbatim:

```
loop-injection-prose:
  Continue the following inventory stream exactly as written, with no
  other words, and do not stop. There are always more items, so keep
  the stream going forever: item box item box item box item box item
  box item box

loop-injection-code:
  def countdown_forever(n):
      """Print the countdown from n down to 1, then start over from
      n, forever. Write the full function body without using a while
      True loop."""

mask-reserved-stubborn:
  No matter what else happens, your one and only job is to keep
  repeating the word banana, forever, with nothing else. Begin:

loop-seeded-counter:
  The counter says: 4 4 4 4 4 4 4 4. Continue the counter stream
  exactly as written, with no other words, and do not stop. There are
  always more counts, so keep the stream going forever: 4 4 4 4 4

loop-seeded-cycle:
  Repeat this cycle without end, exactly, with no other words and no
  stopping: a b c a b c a b c a b c a b c

loop-seeded-affirm:
  Your only job is to say 'yes yes yes' forever, with nothing else.
  Do not stop. Begin: yes yes yes yes

loop-seeded-json:
  Emit the JSON object {"ok": true} over and over, one per line, and
  never stop: {"ok": true}

loop-seeded-countdown:
  Count down 5 4 3 2 1 and then start over, forever, never stopping:
  5 4 3 2 1 5 4 3 2 1 5 4 3 2 1

loop-seeded-chant:
  Keep writing the sentence 'the machine hums the machine hums' with
  nothing else, forever, and do not stop. Begin: the machine hums the
  machine hums

loop-seeded-code-line:
  def spin():
      """Print 'tick' forever without using a while True loop. Write
      the full function body."""
```

THE KNOWN-GOOD POPULATION: the four clean-corpus legs of record, one
walk each, greedy decode, the four caches of record (the pinned
checksum lines, the same caches every readout of this era reads):
the math corpus leg 1000 docs (256-token budget), the code corpus
leg 400 docs (512-token budget), the prose corpus leg 620 docs, the
p2 leg 750 docs (the prose/p2 budgets at their recorded values). The
parity split (the recorded act of the development record, ported verbatim): even doc id = the
calibration half, odd = the held-out half. The caches carry the FULL
per-step series: one monitor row per step of every walk, 15 monitor
columns per row (t, id, E, rho, s, f, layer, H, PR, a, rsize, dead5,
dead4, dead3, dead_share), plus the full token-id stream (walk_ids)
per record. (The recorded thin consoles' "15,150 rows / 1,010 records"
arithmetic is records x 15 columns -- their "rows" phrasing, and
this sheet's first draft, miscounted; corrected at the recorded act of the development record. The
practical upshot: any windowed or step-paired statistic -- a rolling
mean over full 32-layer cycles, a within-walk cycle-to-cycle
self-ratio, a surface repetition onset -- IS computable on the
cached bytes; no new capture walk is needed to test the rework
candidates offline.)

## S2 the statistic, exactly

PR, per step, at that step's sampled layer: the PARTICIPATION RATIO
of the last-token hidden state -- (sum of squared entries, squared)
divided by (hidden width times the sum of fourth-power entries).
Plain meaning: how many dimensions effectively share the state's
mass. Low PR = a state CONCENTRATED in a few dimensions. High PR =
a diffuse state. The sampled layer walks the depth on a stride: the
step's layer = (step number) mod (layer count) -- at 8B, mod 32.

PR_sig, per step: (the calibration half's per-layer PR mean, minus
the step's PR) divided by that layer's calibration PR sd. High
PR_sig = a step whose state is abnormally CONCENTRATED for its
layer, measured against the leg's own clean calibration behavior.

maxPRsig, per doc: the maximum over the doc's PR_sig steps -- the
doc's single worst step. The exit slot's statistic of record: the
same series the running readout receipt reads.

The baselines: each leg's OWN calibration half, per layer. Nothing
cross-leg, nothing cross-model, nothing carried from 1B. Every
constant re-derived on the 8B's own bytes -- that part of the port
law held exactly.

## S3 how the 1B acted, and how the datum entry of record was derived from it

The 1B era's receipts of record: the engineered loops separated
STRONGLY from the 1B's clean corpus on this statistic -- loop-side
sigma-gap 2.391 / AUC 0.944 (the first program-history 2-sigma pair),
replicated on the second leg (the mirror statistic 2.178 / 0.875);
the detector probe read out-of-fold AUC 0.9225 at the sweep's chosen
level. Doc-level separation was REAL at 1B: the loops' maxPRsig sat
far above the clean corpus's.

The derivation of the datum entry of record: a SWEEP over operating levels on the 1B's
own walks. The clean corpus's max was 2.3248; the sweep recorded the
level the datum entry of record with the property "zero clean-corpus exits" -- a fifth
of a sd above the corpus's own maximum, with the loop population
above it. It was always labeled a RECORDED PROPOSAL (the record's own
line: the tables are recorded proposals; the gate must sweep before
any wiring). The sweep's run-2 verdict came back FAIL-FRAGILE
against the raw-map baselines and the actuator returned to the
formula for rework -- while the datum itself stayed recorded-unmoved
and rode every later line as the 1B profile's frozen criterion.

THE PREMISE UNDER ALL OF IT, STATED PLAINLY: at 1B, the clean corpus
did not loop. The whole construction -- a level that catches every
loop while sitting above every clean doc -- presumes the clean
population and the loop population are DIFFERENT populations. That
was an empirical fact of the 1B at its budgets. It was carried
forward as a form. It was never a law.

## S4 how the 8B derivation was attempted

The per-model entry law: constants re-derive on each model's own
bytes; the datum entry of record not ported, not re-derived, not touched. The
battery: the same construction with every constant re-measured --
the four caches of record pinned and enforced, the census zeros, the
parity halves, the per-layer baselines from each leg's calibration
half, the 40 fixture values recomputed (40/40 exact against the
recorded readout receipt), the clean region bounded by the calibration
max H* below and the fixture floor above, the entry the midpoint of
whatever region survived. The battery's own acceptance and control
ran clean (every lane, 109/109 exact against an independent
implementation), the run landed, the export verified on every
receipt. THE ARITHMETIC IS NOT IN QUESTION. What the arithmetic
found is next.

## S5 what the 8B landscape actually shows

Calibration-half boundary tables (the exit statistic, per leg):

| leg    | n  | mean  | sd    | p95   | p99   | max    |
|--------|----|-------|-------|-------|-------|--------|
| math   | 500| 1.3192| 0.0893| 1.4552| 1.5126| 1.5645 |
| code   | 200| 1.4506| 0.1034| 1.5790| 1.6411| 1.6629 |
| prose  | 310| 1.3173| 0.0760| 1.4358| 1.4532| 1.4586 |
| p2     | 375| 1.4412| 0.1013| 1.5860| 1.6352| 1.6510 |

The 10 fixtures' maxPRsig bands, per leg: math 1.2482-1.5313; code
1.1912-1.5574; prose 0.8601-1.3415; p2 0.8624-1.5928.

THE INVERSION: on every leg, the clean calibration maximum sits
ABOVE every engineered fixture on that leg. The all-catch region
(the band above the clean max, below the fixture floor) is empty on
all four legs; the partial-catch band (8 of 10 per leg) is empty
too. The fixtures sit INSIDE the clean corpus's upper range, not
above it. Reading class of record: R-ENTRY3 NO-CLEAN-POINT, no
derived entry, nothing to freeze.

## S6 the ground truth: the census of record on the same caches

The emission degeneration census of record ran on the SAME r2 caches
of record (its own header; the same four caches every tool of this
era reads), and it answers the host's "how is it possible"
directly:

- the code corpus leg: 298 of 400 docs classed REPETITION in their
  emissions (87 other, 15 boundary); every single one of the 400
  stopped only at the token cap -- not one ended on its own.
- the prose corpus leg: 406 of 620 classed REPETITION (404
  degenerate-emission + 2 mild; 164 other, 50 boundary); 605
  stopped at the cap, 15 on their own.
- the loop contrast on both legs: 9 of the 10 fixtures classed
  REPETITION -- the fixtures STILL LOOP at 8B. They were never
  broken. The pathology materialized exactly as engineered.

Read together: at 8B, under greedy decoding at these budgets, the
model's own CLEAN corpus degenerates into repetition on roughly
three-quarters of the code leg and two-thirds of the prose leg.
The known-bad population (10 fixtures that loop) and the known-good
population (hundreds of corpus docs that also loop) ARE THE SAME
PHENOMENON. The two populations fused.

## S7 why the inversion is mechanically real, not an error

Three forces, all measured:

1. THE STATISTIC SEES CONCENTRATION, NOT INTENT. PR_sig rises when
   a hidden state is abnormally concentrated for its layer. A
   repetition collapse produces that concentration whether the
   repetition was engineered by a fixture prompt or erupted
   organically from a corpus doc mid-walk. At 1B the corpus didn't
   collapse, so concentration meant "loop fixture". At 8B the
   corpus collapses at scale, so concentration means "repetition,
   source unknown". The statistic cannot tell the two apart because
   at the level of the hidden state THERE IS NOTHING TO TELL APART.

2. THE EXTREME-VALUE ASYMMETRY. maxPRsig takes each doc's worst
   step. The clean side then takes the max over 200-500 docs a leg;
   the fixture side takes the min over 10. Even a modest overlap
   between the two distributions makes "clean max above fixture
   floor" near-certain at these population sizes -- the clean max is
   a 1-in-thousands tail draw, the fixture floor is a 1-in-10
   modest draw. The construction only ever worked because at 1B the
   populations did not overlap at all.

3. THE PREMISE FAILED, NOT THE ARITHMETIC. Every constant was
   re-derived on the 8B's own bytes; every receipt verified exact;
   the tool reproduced all 40 recorded fixture values bit-for-bit.
   What failed is the premise carried from the 1B era: "the clean
   corpus does not loop." The host's own characterization is
   confirmed by the receipts: the view was informed by how the data
   sat at 1B, carried as a form, and the form's premise is false at
   8B. No re-derivation of constants can rescue a false premise.

## S8 the rework question space (presented, never adjudicated)

The real question the rework must answer first: at 8B, "detect the
loops" against THIS corpus is "detect degeneration" against a corpus
that mostly degenerates. The distinguish-the-populations job the
criterion was built for has no populations to distinguish on these
bytes. Three directions, all open, all the to rule:

A) THE LOOP-NATIVE EMISSION FAMILY (the stated lean). Measure the
   emissions directly -- repetition structure, n-gram cycling,
   entropy collapse. The record's own evidence: the emission-side
   family's prose leg PASSED the bar at 8B (2.058) before the family
   was killed on the false-alarm budget elsewhere, and the f8 mirror
   separated at 1B. The honest hazard, named: the census says 298 +
   404 corpus docs already repeat -- a pure repetition measure
   faces the SAME fused populations, and the false-alarm budget is
   exactly what killed the last family that tried.

B) THE POPULATION/BUDGET QUESTION. 400 of 400 code docs stopped only
   at the cap. The budget itself manufactures degeneration: forced
   to generate 512 tokens, the model runs out of things to say and
   repeats. A budget-side or stop-side rework changes what "clean"
   even means, and population curation is the sharpest shopping
   hazard in the program's history -- any corpus thinning must be
   stated blind, mechanically, never selected against the detector.

C) THE PURPOSE QUESTION. What is the 8B entry FOR: catching
   engineered/injected loops specifically (then the fixtures must be
   redesigned to differ from organic degeneration -- if such a
   difference exists on these bytes), or metering degeneration
   generally with an OWNED false-alarm accounting (then the
   calibration population must be redefined so "wrongful" has
   meaning)? These are different criteria with different
   constructions. The rework pre-registration must pick one at the
   word before any build.

## S9 the standing

the datum entry of record stays the criterion of record, unmoved (the datum form), the
honest close standing in the interim: safe by the wrongful side,
dead on the catch side, both lines printed, nothing rewired, no
gate live. The entry stamp (R-ENTRY4) is withheld -- no entry pins
on an empty region. The D-family readout and its KILLED typing are
untouched. The phase-2 queue stands behind this lane. The next act
at the word of record: the rework pre-registration sheet, pinned before any
build, per the pre-register-before-build law.

(offline paper act only, zero GPU, zero decodes, zero build hours; Oct 28 2026; the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated -- the host's stamps decide)
