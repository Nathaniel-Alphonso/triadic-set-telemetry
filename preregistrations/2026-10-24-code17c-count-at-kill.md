# The 17-C Count-at-Kill Capture Pre-Registration (the runaway-magnitude instrument amendment) (PINNED Oct 24 2026)

Status: STAMPED Oct 24 2026 (the recorded pinning act; the drafted bytes frozen at the stamp). The bytes of this sheet pin at the stamp and are never
edited after (the recorded acts of the development record precedent; the stamp
itself lives in the record). Amendments ride the record as the
stamp's own.

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or
adjudicated; findings presented, never adjudicated That law rides every section of this sheet.

## S0. Purpose and lineage

This is the ONE-SHEET pre-registration of the COUNT-AT-KILL CAPTURE  --
the first of the two forensics instrument amendments the host ordered at the
word (the words of record: "let's also do the pre-registrations for
the counted kill capture and the pattern level census. because these
are very valuable information that the record can still use. and it also
doesn't like change the actual effect of the mechanism. it just
gives the program a broader view of what is being measured").

The governing principle recorded as the (the recorded act of the development record): FORENSICS FOR
WIRING -- the future actuator wiring predicated on forensics classes,
one runaway kind vs another potentially wiring to a different
actuator or a different downstream effect, never a catch-all; more
information now, a better chance of specifying the exact kind of
degenerate output downstream.

The gap this amendment closes (the recorded act of the development record, read from the pass
instrument's own bytes): a killed runaway is detected and typed
(the resource class) but its magnitude is NOT measured -- the meter
runner prints its count AT COMPLETION, so a killed run records the
count as none. The runaway census currently counts the class
without the number.

Lineage: the deterministic-meter law (item 67 / the pre-reg S2.1:
instruction counts, never seconds; wall-clock a separate safety
kill only); the two-failsafe structure of the instrument of record
(the 10-second semantic-rep failsafe + the 60-second metered-run
failsafe, resource class only); the 1B pass of record (the recorded act of the development record,
the frozen record this amendment never touches); the 17-C 8B run
sheet (the recorded act of the development record, amended the recorded acts of the development record, awaiting its pin); the
pinned sheet 4 (the recorded act of the development record) -- see S7 for the honest supersession.

## S1. The current state (read from the instrument's own bytes)

The metered run is a SEPARATE subprocess from the semantic
execution rep: the runner (the sys.monitoring PEP 669 INSTRUCTION
meter over the program's own code objects) executes the program and
prints a single final line carrying the count; the parent parses
that line at completion. If the metered run is killed at its
60-second failsafe, the final line never prints and the count
records as none. The semantic rep (the rejudge core verbatim) is
unaffected: its 10-second failsafe types timeouts into the resource
class, and its verdict path never reads the meter.

## S2. The amendment design

- THE PROGRESS-LINE CADENCE: the meter runner emits a progress
  line every C instructions (C the CADENCE, an instruction-count
  interval, never a wall-clock interval -- the deterministic-meter
  law applies to the cadence itself). Each line carries the
  cumulative count at that point. The final completion line is
  UNCHANGED (the existing line, verbatim -- the completed-run
  contract never altered).
- THE PARENT'S TIMEOUT-PATH PARSING: on the failsafe kill, the
  parent parses the KILLED RUN'S OWN CAPTURED OUTPUT and takes the
  LAST progress line as the run's partial count. The captured
  field: count_at_kill (plus the existing timeout flag).
- THE CADENCE OPTIONS, presented for the stamp: C = 2^20
  (~1.05M instructions -- the finest line, the tightest bound, the
  most line volume), C = 2^22 (~4.2M -- the recommended default:
  the 1B p99 was 2.61M, so a runaway at the 1B tail's scale
  crosses at least one line before the failsafe, while a
  completed heavy run emits only a handful of lines), C = 2^24
  (~16.8M -- the coarsest, the least overhead, the loosest bound).
- THE HONEST CLAIM, pinned in the export: the partial count is a
  DETERMINISTIC LOWER BOUND, never a total. The killed run's true
  count is unknown by construction (it never completed); the last
  cadence line bounds it from below within C. Across the x3
  meter-determinism reps the LAST line may differ (the wall-clock
  kill lands at a different instruction position per rep) -- the
  per-rep last lines are recorded as a RANGE, and the range itself
  is information (the runaway's progress rate against the
  failsafe). The determinism claim covers the cadence-line values,
  never which line was last.
- THE RUNAWAY-MAGNITUDE CENSUS this enables at C4: the killed
  subset named doc-by-doc (the sheet's named runaway census class)
  now carrying its per-doc count_at_kill values and their spread  --
  "the runaway class counted" becomes "the runaway class counted
  AND measured, as a bounded magnitude."

## S3. The scope laws (binding)

- ZERO VERDICT-SEMANTICS CHANGE: the verdict classes (pass /
  fail-tests / fail-trace / unverified-*) untouched; the fails-open
  law untouched; a killed run still types the resource class,
  never a semantic class. The count_at_kill field is FORENSICS
  ONLY -- an input to no verdict, no alarm, no budget, no wiring.
- THE E' FAULT-RECORD CONTRACT UNTOUCHED: the per-doc E' records
  follow the recorded schema verbatim; the new fields live ONLY in
  the cost-census/meter block of the export (additive schema, the
  existing consumers unbroken).
- THE SEMANTIC REP UNTOUCHED: the rejudge core, its 10-second
  failsafe, and the labels path never read the meter; the C2
  rejudge act of the 8B run sheet is untouched by this amendment.
- THE FROZEN 1B RECORD STANDS UNMOVED: this amendment is a FORK,
  never an edit -- the recorded instrument and the recorded 1B export
  are never touched; the amended fork is a NEW instrument file
  with its own name, its own provenance block, its own export
  naming (never overwriting a 1B artifact).

## S4. The build pattern (the recorded acts of the development record anchored-edit precedent)

- THE FORK: a new file (the proposed name of record:
  triadic_code17c_offline_pass_kc.py -- the kc suffix the
  count-at-kill namespace), built as ANCHORED EDITS off the frozen
  base (triadic_code17c_offline_pass.py, 439c892a...efc5), every
  anchor asserted exactly-once, the INVERSE ROUND-TRIP reproducing
  the base bytes EXACT (stripping the edits restores the base
  byte-for-byte), py_compile clean, the frozen base verified
  unmoved before and after.
- THE PROVENANCE BLOCK: the fork's header cites the frozen base +
  this sheet + the stamp; the pass/tool strings updated; the
  export name kc-marked (never overwriting the base export name).
- THE PROGRESS-LINE STREAM: the progress lines ride the runner's
  own output stream, parsed by the parent and NOT persisted into
  any completed-run field (completed runs export exactly the
  fields they export today -- parity by construction).
- ZERO GPU, ZERO MODEL BYTES: the build + acceptance run on
  synthetic fixture programs only, assistant-side per the recorded acts of the development record
  pattern; no real dump is touched until the 8B run.

## S5. The acceptance battery (fail-loud, presented with the build)

1. THE SYNTHETIC RUNAWAY LANE: a deliberate non-terminating fixture
   program -- the kill still types the resource class; the
   count_at_kill captured, nonzero, the last cadence line equal to
   the analytically-expected line position for the fixture's loop
   shape; the timeout flag unchanged.
2. THE COMPLETED-RUN PARITY LANE: a synthetic completing program  --
   the final count IDENTICAL to the base instrument's count on the
   same program (bitwise); the completed-run export fields
   byte-identical to the base instrument's on the same inputs.
3. THE PARTIAL-COUNT BOUND LANE: the cadence bound proven -- the
   reported count_at_kill within C of any analytically-derivable
   truth for the fixture, and the export states the bound.
4. THE VERDICT-SEMANTICS REGRESSION LANE: the verdict classes
   identical to the base instrument's across the fixture worlds
   (the pass/fail/unverified typing unchanged, the crash path
   unchanged).
5. THE SCHEMA-ADDITIVITY LANE: the E' records byte-identical to
   the base's on the same fixtures; only the cost-census block
   gains fields; a stale consumer reading the old schema is
   unbroken (proven by reading the base's own consumer contract).
6. THE DETERMINISM LANE: same fixture, same inputs, re-run
   byte-identical export (the house law); the killed-rep spread
   honestly recorded as the range, never forced to agree.
7. THE CONTROL (presented as an option at the stamp): the
   strongest parity receipt -- the amended fork re-run on the
   FROZEN 1B three-input manifest, every completed doc's meter
   value IDENTICAL to the recorded 1B export, the killed/unverified
   docs typed identically, a NEW kc-suffixed export recorded as its
   own record (the 1B export never overwritten). CPU-local,
   zero GPU, minutes. Recommended.

## S6. The 8B rung integration

WHERE THIS AMENDMENT SITS: everything it measures lives on the
C3 side -- the harness's own processor-only re-execution of the
frozen three-input manifest's candidate programs under the
instruction meter. NOTHING it measures happens on the GPU walk:
the walk (C1) captures the model's outputs once into the frozen
manifest, and the metered runs (the runaways included) execute
those frozen bytes locally, re-executably, on any later day. The
recorded-performance analogy: the walk is the recording (captured
once); the pass is the playback under lab instruments (repeatable
any day); the one thing no later act can do is re-record the
performance.

If built before the rental: the C3 offline pass of the 17-C 8B run
sheet runs on THE AMENDED FORK as the instrument of record -- the
single 8B pass then captures the runaway magnitudes natively, and
the C4 readings gain the magnitude census alongside the named
runaway class. RECOMMENDED: strictly one pass, native capture, no
re-run argument at all.

If built after: the after-option works BY RE-EXECUTION, never by
broad recording -- the current instrument records none of a killed
run's magnitude (that is the gap this sheet closes), and the
option never relied on it having done so. The re-run executes the
SAME frozen manifest's bytes on the amended fork (processor-local,
zero rental cost, byte-identical inputs): the deterministic
cadence lines reproduce exactly (same program, same frozen inputs,
the interpreter pinned to the 3.12.x reference line per the run
sheet's pre-run pin rule), the runaways run away again, and the
fork captures the magnitudes then. The honest caveats, named:
(a) the wall-clock kill position varies per rep by construction,
so a re-run samples the per-rep RANGE freshly -- the range is
information either way, and the lower bounds stand in both
branches; (b) a doc whose metered run lands near the 60-second
failsafe boundary could in principle type differently across
sessions -- any such flip is itself a NAMED FINDING presented to
him, never a silent mismatch (the 1B record's zero flakes + the
x3 byte-identical determinism contract are the guards); (c) the
after-option can never recover anything measured on the WALK side
itself -- the rental session's own live behavior is the one thing
no later act can re-measure (this amendment deliberately sits on
the re-executable side).

The sequencing is the at the stamp (the run sheet's S7 carries
the same rider); before-rental is the recommended rider either
way.

## S7. The honest supersession, named plainly

The pinned sheet 4 (the recorded act of the development record) ruled 17-C at 8B as NO FORK, ZERO
TOOL-BYTE CHANGES -- the instrument of record to run unchanged.
THIS AMENDMENT SUPERSEDES THAT CLAUSE AT THE STAMP ON THIS SHEET
and only at the stamp: the amended fork becomes the 8B pass's
instrument of record, the frozen base + the 1B record stand
unmoved, and the supersession rides the record as the stamp's own
(the amendment-ruling pattern; the recorded acts of the development record bytes never edited).
Until this sheet pins, the no-fork clause stands as ruled.

## S8. What this sheet does NOT do

- No budget enforcement: the metered run gains NO kill at a
  budget value -- capture only; the budget arming stays the
  fixture-time act + the wired phases' own acts, never this
  sheet's.
- No pattern-level census: the sibling amendment (recursion
  depth, per-loop iteration counts, backtracking as a pattern)
  drafts as ITS OWN pre-reg at the word, never folded here.
- No verdict changes, no alarm classes, no wiring predicates, no
  thresholds set, moved, or adjudicated; no real-model bytes
  touched; the 1B record frozen; the datum constant of the program unmoved in every
  branch.

## S9. The pin block

The single stamp on this sheet pins the bytes (re-hash exact at
the stamp, never edited after) and rules in one act: (1) the
amendment design (the progress-line cadence + the timeout-path
parsing + the count_at_kill field, forensics-only); (2) the
CADENCE option (2^20 / 2^22 recommended / 2^24); (3) the 1B-parity
control option (recommended ON); (4) the sequencing rider for the
8B rung (before-rental or after-rental); (5) the S7 supersession
(the amended fork becoming the 8B pass's instrument of record).
The build then runs assistant-side, zero-GPU, per the recorded acts of the development record
pattern, its acceptance + control presented for the receipts
before any real run.
