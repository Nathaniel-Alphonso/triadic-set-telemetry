# THE RW-17 READOUT V2 3B RE-PIN : AMENDMENT TWO OF THE FOUR WALKTHROUGH AMENDMENT LANES (PINNED OCT 15 2026)

**STATUS: Oct 15 2026 (the recorded pinning act; the drafted bytes frozen at the stamp).** The bytes
pin AT THE STAMP and are never edited after (the recorded act of the development record
precedent); the stamp lives in the record; amendments ride the record
as the stamp's own. NOTHING BUILDS, NOTHING RUNS, ZERO DECODE EXECUTES
before the stamp (the pre-register-before-build gate; the B6-class
boundary : every run host-side).

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated;
findings presented, never adjudicated.

---

## S0 : PURPOSE AND LINEAGE

This is amendment two of the four host-stamped amendment lanes
(the recorded act of the development record): **THE RW-17 READOUT V2 3B RE-PIN** : the
dual-sided D-family + SEC state-channel readout of record
(triadic_rw17_readout_v2.py, the host-stamped Option-A refinement:
the persistence-gated Side C, K=4) re-pinned from the 1B fresh3 walk
caches to **the 3B's own walks**, as its own file
(triadic_rw17_readout_v2_3b.py), under the pinned master sheet of the
3B rung (9a44ce18...0649, the recorded act of the development record) and the stamped corpus/caches walk
spec (33c2d84a...e7e45, the recorded act of the development record).

**WHAT THIS LANE EXISTS TO MEASURE : THE DEPTH QUESTION'S OWN
STATE-CHANNEL LEGS:** does depth shrink the **loop-floor overlap**
(the 1B representation-level failure: 81.2% / 31% / 52.8% / 36.5% of
clean docs at/above the easiest loop's D per leg : the recorded act of the development record,
phenomenon β always visible)? And do the D-family separations and the
fire falsifier's false-alarm budget change shape at 28 layers? The
1B verdicts of record are the FROZEN comparison basis, never the
authority: the math leg FAIL; the code leg / the prose leg / the p2 leg
CANDIDATE-KILLED-FALSE-ALARM-BUDGET (the host's real run of record,
triadic_rw17_readout_rw17-fresh3-adjudication.json). Built to
MEASURE, never to rescue: a 3B sub-bar read is as honest an outcome
as a pass; the ladder reports either without comment.

## S1 : THE TOOL OF RECORD AND THE FORK

- **The 1B tool of record (FROZEN, never modified):**
  [triadic_rw17_readout_v2.py](triadic_rw17_readout_v2.py) : 75,348 B,
  SHA-256 b6238a828daafd285df4537c5100ae1f61d3ef5fe3a53692b511c18624da9af0.
  The the recorded act of the development record pre-echo variant (75,199 B, 83d26c98...dbb42,
  [triadic_rw17_readout_v2_pre-echo.py](triadic_rw17_readout_v2_pre-echo.py))
  stands preserved as the echo-constants lifecycle's own 1B record :
  THE PRECEDENT THIS AMENDMENT FOLLOWS.
- **The 3B fork:** triadic_rw17_readout_v2_3b.py : built by
  ANCHORED EXACTLY-ONCE EDITS from the frozen 1B bytes (the
  the recorded act of the development record pattern); the base verified byte-exact UNMOVED
  before and after; py_compile clean; the inverse round-trip exact.
- **The runners amend WITH the tool** (the recorded act of the development record pattern):
  [rw17_readout_v2_acceptance_run.py](rw17_readout_v2_acceptance_run.py)
  : 51,960 B, SHA-256 6f417a9b290389182b16223729419ca0ff35db08c297f98c2e3a41bcb87258c9;
  [rw17_readout_v2_control_run.py](rw17_readout_v2_control_run.py)
  : 29,902 B, SHA-256 da6ced4f33f68e2e037c41f4a7cf039ae73d4be6c710d6969bbe96df30567d1a.

## S2 : THE PORT AUDIT OF RECORD (measured on the tool bytes this
session; audit results, never intentions)

**(i) LAYER-DYNAMIC : ZERO CODE CHANGE NEEDED ON THE LAYER AXIS.**
The tool consumes the per-step telemetry columns
(REQUIRED_STEP_FIELDS: t, id, E, rho, s, f, layer, H, PR, a, rsize,
dead5/4/3, dead_share) at WHATEVER lengths the cache records carry.
The empirical baselines are keyed on the step records' OWN layer
indices (base["layer"][(key, l)] : at 3B, l runs 0..27) and derive
from each leg's OWN even-half clean docs (the tool's own law:
per-leg empirical baselines from the leg's own clean population) :
so every baseline, quantile and calibration artifact RE-DERIVES FROM
THE 3B'S OWN WALKS automatically. hidden_n / hidden_dim are recorded
values (2048 → 3072 rides the records, never the code). Both runner
suites audited: ZERO "layer" mentions, ZERO layer-coupled constants
(the synthetic cache worlds are step-scalar; the runners exec the
tool's own pure regions per the recorded act of the development record pattern) : this port is
PIN-ONLY on the code axis.

**(ii) DEPTH_BUCKET = 16 IS A WALK-TIMELINE BUCKET, NOT A LAYER
COUNT : PORTS UNCHANGED.** The constant buckets the generation-step
axis (b = t // 16; the baseline table's (key, bucket) cells) : the
window-constants class of the master sheet's port audit (W_r=16,
g9_wr=16, sink_n=4: window SIZES and sink positions, never layer
counts). The name invites confusion; the semantics are
model-independent. Flagged honestly here; never edited in the 1B
bytes.

**(iii) PORTED AS FORM (model-independent by design):** the SEC
constants (SEC_BAND_FACTOR 0.90 : SEC-1's pinned in-band factor;
ALPHA_ESC 0.01 : SEC-3's escalation tier; CO_ELEV_Q 0.975 : SEC-4's
per-side quantile, annotation never the firing rule; the development
sweep, never gating); K_GATE = 4 (the persistence gate, pinned from
PRIOR data only : the recorded act of the development record anchors); ALPHA 0.05 (the coarse
guard budget, R16-D2 unchanged); POP_GUARD_MIN 5; JITTER_BAND ±0.02;
BASELINE_MIN_N 30; LOOP_INERT_MIN_STEPS 32; W_GRAM 8; the even/odd
doc-split (the recorded act of the development record law: even doc_id = calibration, odd =
held-out, census applied BEFORE the split : the SAME doc ids split
identically at 3B); the census typing; the fire falsifier
(combined clean fire-rate > 5% kills even a passing gap; count-ceil +
Wilson upper); the loop law + the within-set fixture byte-identity
receipt; the four-leg law; the streaming/keep laws; determinism
byte-identical; the R16-D2 deferral (the binding operating alpha
stays deferred to the theta-wiring pre-reg : the tool prints
calibration artifacts, never thresholds).

**(iv) RE-DERIVED AS MEASUREMENTS (per-model, from the 3B's own
walks, never carried from 1B):** the four cache pins (SLOTS, S3
below); the four expected EOS@step0 fresh censuses (SLOTS : the 1B
censuses math 0 / code 0 / prose 5 / p2 92 stay frozen as the 1B
record); t_leg and t_esc and EVERY calibration artifact (from the
3B's own even halves); the per-bucket and per-layer baselines; the
SEC annotations; every separation, every σ-gap, every AUC, the fire
counts, and THE LOOP-FLOOR OVERLAP LINE (the depth test's own
measurement, presented against the frozen 1B overlaps
81.2%/31%/52.8%/36.5%).

**(v) the datum entry of record NOT PORTED, NOT RE-DERIVED, NOT TOUCHED.** The tool is
detection-only; t_leg/t_esc are calibration artifacts printed, never
thresholds; the R16-D2 line rides every output. Any 3B Tier C datum
is its own future pre-reg + stamp.

## S3 : THE ARMING-TABLE RULING, PRESENTED FOR THE DECISION

The tool carries the host-stamped the recorded act of the development record arming table as a
constant: **the math leg C+F; the code leg F-only; the prose leg C+F;
the p2 leg C+F** (family-scoped, pinned from recorded PRIOR evidence
only : the recorded act of the development record readings; an unarmed side contributes -∞ to D).
**THE RECOMMENDATION: CARRY AS FORM.** The stamping basis was prior
1B evidence, never fresh-data-driven; the family scoping is the
construction's own; a 3B re-arming from 3B measurements would be a
post-hoc arming act : exactly what the pre-register law forbids.
**THE ALTERNATIVE NAMED HONESTLY:** a fresh-evidence re-arming at 3B
(its own pre-reg + stamp, only if wanted, only AFTER the
same-manifest read). **THE RULING INSIDE THIS SHEET DECIDES** : the
default on the stamp of this sheet is CARRY-AS-FORM.

## S4 : THE PIN BLOCK AND THE CHANGE LIST R1-R4

**R1 : PINNED_CACHE_SHA (the tool's PIN 1):** re-pointed to the four
**fresh3-3b** walk caches of record :
triadic_t2_cache_rw17-math-fresh3-3b_bfloat16_bos.jsonl,
triadic_t2_cache_rw17-code-fresh3-3b_bfloat16_bos.jsonl,
triadic_t2_cache_rw17-prose-fresh3-3b_bfloat16_bos.jsonl,
triadic_t2_cache_rw17-p2-fresh3-3b_bfloat16_bos.jsonl : the SHAs
carried as **SLOTS** (empty at the build; never a 1B pin carried, a
1B cache never read; never cross-model).

**R2 : EXPECTED_FRESH_CENSUS (the tool's PIN 2):** all four legs
carried as **SLOTS** (None) : re-measured from the host's W4 full
walks when their receipts record (never the smokes, never the 1B
numbers 0/0/5/92; a census difference is a FINDING recorded, never a
defect).

**R3 : THE PIN-SLOT GUARD (the never-guess-a-pin law; the join
amendment's E5 twin):** REAL mode refuses on an empty slot : the
named hard exit fires BEFORE any byte is read; --fixture-mode echoes
the slots, never enforces them. The slots fill at the pin-echo act
(each pin an independently recomputed receipt, never a transcription;
the acceptance re-runs after the echo).

**R4 : THE GOVERNING SHEET PINS CARRY UNCHANGED:** PREREG_SHA
(64f87bc0...075, the pinned RW-17 amended-construction sheet) and
REFINEMENT_SHA (c03dffed...36c29, the host-stamped Option-A refinement
sheet) : the constructions port; the sheets govern; the 1B records
stay frozen.

## S5 : THE INPUT-LAW CLARIFICATION (the two cache generations,
named honestly)

**THE TOOL'S OWN LAW OF RECORD: ONE CACHE SET : THE FOUR FRESH3-3B
CACHES** (the four-leg law; even = calibration, odd = held-out WITHIN
each leg; verified against the host's real 1B run of record: the
readout consumed exactly the four fresh3 caches). The **W3 fresh-3b
caches are NOT this tool's inputs** : their recorded roles per the
stamped corpus spec: the 17-AP join's M-AP1 parity populations, and
the 3B's first-generation walk receipts (the stamped spec's
"calibration populations" language reads on the GENERATION ladder,
never on a cross-cache calibration design). **THE ALTERNATIVE NAMED
HONESTLY:** a cross-cache calibration design (W3 as the calibration
half, W4 as the test half) would be a TOOL-LAW CHANGE : its own
amendment + acceptance + stamp, presented only at the ruling of record.
**THE RECOMMENDATION: THE TOOL'S OWN LAW CARRIES** (the minimal-change
port; the 1B adjudication's construction preserved exactly; the depth
test clean against the frozen 1B readout). The ruling inside this
sheet decides.

## S6 : THE ACCEPTANCE + CONTROL AMENDMENT (the recorded act of the development record
pattern)

Both runners amend WITH the tool; every runner-side change named
honestly in the build's record item. The carried lane set re-fires
green (the synthetic cache worlds, the per-doc score algebra, the
separations vs independent recomputation, the falsifier lanes, every
loader hard exit named, the fixture byte-identity receipt,
determinism byte-identical, the census lanes). **THE NEW LANES:** the
pin-slot refusal (an empty cache-pin slot in REAL mode → the named
"PIN SLOT EMPTY" exit BEFORE any byte is read : module-patch lanes in
the acceptance, a REAL-mode CLI refusal lane in the control); the
census-slot lane (an empty expected-census slot → the same refusal).
Both consoles byte-identical on rerun; all files delivered via the
artifacts lane with post-publish verification.

## S7 : THE ECHO-CONSTANTS LIFECYCLE (the recorded act of the development record precedent, the
join amendment's twin)

The structural build carries SLOTS; the real pins echo in when the
host's **W4 fresh3 re-walk receipts record** (record items, checksum
lines, receipt-verified); the pin-echo act is its own record item;
the acceptance re-runs after the echo; the amended tool carries its
own SHA. **THE READOUT CANNOT RUN BEFORE THE W4 WALKS RECORD** : the
dependency is the honest sequencing (W4 → the echo act → the single
command), never a defect. The 1B tool, runners, caches, exports and
verdicts stay FROZEN.

## S8 : THE HOST-SIDE COMMAND (after the W4 walks + the echo act)

```
python3 triadic_rw17_readout_v2_3b.py \
  --cache triadic_t2_cache_rw17-math-fresh3-3b_bfloat16_bos.jsonl \
  --cache triadic_t2_cache_rw17-code-fresh3-3b_bfloat16_bos.jsonl \
  --cache triadic_t2_cache_rw17-prose-fresh3-3b_bfloat16_bos.jsonl \
  --cache triadic_t2_cache_rw17-p2-fresh3-3b_bfloat16_bos.jsonl \
  --tag rw17-fresh3-3b-adjudication \
  --out triadic_rw17_readout_rw17-fresh3-3b-adjudication.json \
  | tee rw17_readout_v2_3b_console.txt
```

The export + console back through the standing lane → the D-family
readings (the per-leg separations, the falsifier fire counts, the
verdict typings presented never adjudicated) + the SEC annotations +
**THE LOOP-FLOOR OVERLAP DEPTH COMPARISONS** vs the frozen 1B numbers
(81.2% / 31% / 52.8% / 36.5%; the 1B verdicts math FAIL, code/prose/p2
CANDIDATE-KILLED-FALSE-ALARM-BUDGET) presented for the stamps : the
tool measures; the comparison is the presentation's reading, never a
tool computation.

## S9 : WHAT THIS SHEET DOES NOT DO

No new readings (the pinned construction's measurements re-read; the
R-AP-class mapping prints, the stamps the); no thresholds; no the datum move
(the datum entry of record the 1B Tier C datum, untouched in every branch); no wiring,
no actuation, no consumer gates; no instrument change (the walk
vehicle v32.3.0 is the corpus spec's lane); no 1B byte edited (the
tool, the runners, the pre-echo record, the caches, the exports, the
verdicts all frozen); no cross-model parity; the censuses are
MEASUREMENTS never assumptions; the census typing re-types on the
3B's OWN emissions (a class hollowed below the ≥5 guard types
INCONCLUSIVE-POPULATION-GUARD, never a silent pool); the
class-label dissociation risk (a 1B-labeled degenerate seed walking
clean at 3B) is a FINDING recorded, never a defect.

## S10 : GUARDS AND THE HONEST REGISTER

The B6-class boundary (builder-side zero decodes; every 3B run
host-side, tee'd, uploaded); the item-46 record-line law (the W4
walks ride the 3B record line of record); determinism same-path
byte-identical or named; drift = a new record line, never a silent
basis change; the 1B record frozen; a sub-bar read anywhere is the
honest outcome : no re-shopping on this model family; that finding
transfers up the ladder as a finding, not a failure. THE BUILD STARTS
ONLY ON THE STAMP OF THIS SHEET.

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated;
findings presented, never adjudicated.
