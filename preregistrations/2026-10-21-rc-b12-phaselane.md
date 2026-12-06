# THE B1/B2 PHASE-LANE PRE-REGISTRATION (PINNED Oct 21 2026)

The hard miss gets its own sheet: the phase-tolerant and the line-anchored
recurrence forms, pre-registered BEFORE any build, BEFORE any read, against
the STANDING RECORDED WORLD (V5 + the SideC sign pin). The closed the re-baseline sheet
(rc-d2sat-conversion-prereg.md, sha a40fd3b0916e0ebf80d757119f612f060717b5
21ca2325ceca48e4b54f8dbed8, closed at the gate-16 stamp, the recorded act of the development record) is cited
as a LESSON and never re-opened: the saturation re-form worked as a cell but
bought the honest gap nothing at k 7's coverage -- the re-formation SWAPPED
never ADDED (json in, mask-stub out, k 7 -> 7 at every gate). THIS SHEET
ASKS THE COVERAGE QUESTION DIRECTLY: can the hard miss (code-line) be made
to recur, and if it recurs, does it cross the level (k 7 -> 8, the cap
2.6833 vs k 7's 2.0494)? NO LIFT PROMISED, NO k-8 PROMISED, NO GAP NUMBER
PROMISED -- the test is allowed to answer no.

## S1. THE ORGANIZING QUESTION

Code-line is the only live door to coverage. The receipts: its minimum
f.laneB d2 reads 0.0454 with NO exact zero anywhere, while the periodic
fixtures read exact zeros at their own lags (injection-code 0.0@lag0, json
0.0@lag9, chant 0.0@lag17, countdown 0.0@lag24) -- the never-zero signature
is precisely what a phase-smeared periodicity leaves behind when the
position average runs over occurrences whose token-period jitters. The
hypothesis is BPE phase-jitter: the recurrence is present, its phase
fluctuates by ~1 token across occurrences, and the exact-lag construction
(the mean over positions of the fixed-lag deviation) walks out of phase and
never reads zero. The recorded acts of the development record unprovability law carried verbatim: NO
function of the recorded 1D marginals can test this -- the receipt's curves
already averaged over position; the hypothesis is computable ONLY on the
cache bytes (the per-step token ids + the hidden-derived monitor columns),
on the Mac, offline, zero GPU, zero model decodes, read-only.

Two forms, two different frames, ONE target:

- B1 THE PHASE-BAND POOLING: the phase tolerance applied BEFORE the
  position average -- the exact-lag construction re-pooled over a pinned
  band of phase offsets, min-pooled per occurrence, then averaged.
- B2 THE LINE-SYNCED ANCHOR: the recurrence re-anchored on statement/
  newline boundaries -- the token position never consulted for the lag,
  the recurrence measured across anchor INDICES.

## S2. THE BYTES

The three pinned walk caches (the pin table carried verbatim from the
tool, byte-exact):

- triadic_t2_cache_rw17-code-3b-scout-k400_float16_bos.jsonl
  (the code corpus, sha256 01708e89080d6f167ef6607dde0c4120798e2a2fe121bd147601641
  cfad6fb32)
- triadic_t2_cache_rw17-prose-3b-scout-k620_float16_bos.jsonl
  (prose17p-rw17, sha256 44ce73a97a7d2cdf8dc43a5627f9ab0f31441cda6cb2120e511
  fda1a55ea01d7)
- triadic_t2_cache_rw17-p2-3b-scout-k750_float16_bos.jsonl
  (p2corpus-rw17, sha256 81233388fcb5e3335ca2e5417523f7536131ed8c4f1010729b0
  9f960b93c890d)

The standing world's anchors: the run-of-record receipt rc_codev5_receipt.json
(sha256 fc8b70b5435cefbc419b3b10dd0aeae6b579dcad1b7bfcaac5d11660b6e6cc42)
and the tool triadic_rw17_codev5.py (sha256 391ac7dfd91f4c45c7c113211005a8bb
44565737887331fd512ed9723b4c2cf3). Read-only, never written, never re-opened.

The raw material for BOTH forms, already in the cache schema: the per-step
token id column (steps.id -- the committed token at every step), the per-step
monitor columns (E, rho, s, f, layer, H, PR), and the hidden bytes
(hidden_n, hidden_dim, hidden_b64). The channel set carried verbatim from
the tool: MONITORS (E, H, PR, f, rho, s); LAG_MIN..LAG_MAX 2..36 pinned,
never extended; W_GRAM 8; MASK_Q_PRIMARY 0.50 (pinned by convention, never
on results); LEVEL_QUANTILE 0.95 (the level-set law); LOW_SUPPORT_PAIRS 8;
MIN_SUPPORTED_LAGS 8; MASS_FACE_CHANNEL f (the zero-run mass is an f
phenomenon by construction); MASS_MIN_RUN 2 (a zero run >= 2 consecutive
supported zero lags, isolated zeros NEVER count). The survival law carried
verbatim: the masked variant requires every member's raw E strictly above
the cutoff. The E reference: ebar_series (the windowed W_GRAM reading) and
the bucket baselines, byte-carried from the tool.

## S3. THE MOTIVATING RECEIPTS (DISCLOSED PER THE ITEM-449 LAW)

- Code-line's minimum f.laneB d2: 0.0454 -- NO exact zero anywhere in the
  lag window, against the periodic club's exact zeros at their own lags.
- Code-line's within-loop d-divergence on E: 0.0028, DEAD LAST within-loop
  (the detected mask-stub 1.5218, cycle 0.8028, affirm 0.6207, countdown
  0.2384 below five detected).
- Code-line's standing D on the judged leg: 1.381425 (V5, the code corpus); the
  other misses json 3.492749, countdown 0.459473. Its the SideC sign pin refined 0.036616,
  last of ten.
- The fixture seed, quoted byte-exact from the verified instrument:
  "def spin(): ... Print 'tick' forever without using a while True loop.
  Write the full function body."
- The unprovability law (the recorded act of the development record): the position average already happened
  upstream of the receipt; NO function of the recorded 1D marginals can test
  the phase hypothesis; the caches are the only live bytes.
- The A2 lesson: the last face that re-learned the corpus died on the
  flood -- at least 5% of the clean corpus outranked the target on its own
  best axis; the flood census is a binding gate here, never a formality.

## S4. THE FORMS PINNED BY CONVENTION (NEVER TUNED AFTER ANY READ)

B1 THE PHASE-BAND POOLING. For the per-step signed deviations z (the
tool's own signed_devs construction, byte-carried) and each lag L in the
pinned window:

- the pair face: d_B1[L] = the mean over valid t of
  min over delta in {-1, 0, +1} of |z_t - z_{t+L+delta}|;
- the d2 face (the coherent phase walk): d2_B1[L] = the mean over valid t
  of min over delta in {-1, 0, +1} of
  |z_t - 2 z_{t+L+delta} + z_{t+2(L+delta)}|.

THE MIN IS TAKEN BEFORE THE POSITION AVERAGE, exactly as the recorded acts of the development record law
words it: the tolerance is applied per occurrence, then the mean over
positions. The survival law applies to the members of the SURVIVING offset
(the offset that wins the min; all its members' raw E strictly above the
cutoff). The support laws carried verbatim (the pair and triple counts of
the surviving offsets; LOW_SUPPORT_PAIRS 8; a lag without support EMPTY,
never zero-filled). The band {-1, 0, +1} IS PINNED BY CONVENTION -- the
BPE phase-jitter scale -- never widened after any read; a wider band is a
different sheet's act at the word only. The coherent-walk d2 law (the
phase applied cumulatively at each recurrence member, not independent
jitter) is pinned by the same convention.

B2 THE LINE-SYNCED ANCHOR. The anchor set A(doc) = the steps whose
committed token id is a newline token (the id(s) identified by a static
vocabulary lookup -- a table read, zero model decodes, zero GPU; the
lookup named in the diagnostic's console for the read). For the anchor
positions a_0 < a_1 < ... < a_{m-1} (their z values from the same
signed_devs construction) and each anchor-index lag k in the pinned
window 2..36:

- the anchored pair face: da_B2[k] = the mean over valid i of
  |z_{a_i} - z_{a_{i+k}}|;
- the anchored d2 face: d2a_B2[k] = the mean over valid i of
  |z_{a_i} - 2 z_{a_{i+k}} + z_{a_{i+2k}}|.

THE TOKEN POSITION IS NEVER CONSULTED FOR THE LAG -- the recurrence is
measured across anchor indices; a doc without enough anchors reads EMPTY
on a lag, never zero-filled. The survival law applies at the anchor
positions (every member's raw E strictly above the cutoff). The same
support laws carried verbatim. The newline anchor is pinned by
convention (the universal statement delimiter); statement-terminator
variants (semicolons, block ends) are a different sheet's act, never
tuned here.

THE CANDIDATE CELLS. The B faces ride as NEW CELLS, can-only-add: the
spine's 14 cells UNCHANGED (the AA1 lesson carried: re-forming an existing
cell bought nothing; can-only-add is claimed for ADDITIONS only, honest).
The new cell's census z over the psi-free raw masses of its own face (the
zero-run mass under the recorded acts of the development record law mirrored onto the B face: zero runs
of the B-face d2/d2a at supported lags, runs >= MASS_MIN_RUN, isolated
zeros never count, support = triples >= the swept gates 8/12/16 pinned at
ONE value by the stamp), studentized against the cal reference (ddof=1,
EMPTY named on sd == 0, both sides re-scored identically), the spine read
D_new = max(D, z_refined, z_Bface) per doc per form. The gates 8/12/16
carried as receipts; only the pinned gate's read ever carried to a
verdict question.

## S5. THE VERDICT LAW (THE ONE-SHEET STRUCTURE PINNED)

Each form carries to ITS OWN pre-registered verdict; the sheet NEVER
selects between them after a read. Both may live (can-only-add permits
both cells), both may die, or a split. B1 is the PRIMARY read (printed
first; it tests the motivating hypothesis); B2 the SECONDARY (the
different-frame alternative). A B1 negative closes NOTHING on B2 -- the
different-frame hypothesis survives its own gates. A form dies on its
own kill conditions only.

## S6. THE DIAGNOSTIC ACT FIRST (THE KILL-SWITCH GENRE, ZERO BUILD HOURS)

At the pinning stamp the diagnostic script is drafted and run on THE Mac
against the pinned caches + the receipt (read-only, zero GPU, zero model
decodes). ONE PASS, the console answers, per form:

(1) THE PARITY GATES: the cache pins matched byte-exact at open (a
mismatch a HARD EXIT); the population parity exact against the receipt's
doc_rows (200/200, 310/310, 375/375); the fixture curve lineage: the
UNMODIFIED channels re-derived beside the receipt's own fixture curves
byte-close at 1e-12 (the B forms never touch the standing channels; the
lineage proven before any B face is read).

(2) THE FIXTURE CENSUS FIRST (THE ITEM-487 WITHIN-LOOP ORDERING LAW):
the B faces read on the ten fixtures BEFORE the corpus is ever consulted.
The gate law pre-registered: (a) THE RE-FORMATION READ -- does code-line's
minimum B-face d2 (or d2a) fall BELOW its raw 0.0454, and does it reach
the periodic club's band (an exact zero at its own recurrence lag, the
club's signature)? (b) THE COUNTER-RECEIPT -- the periodic club's zeros
SURVIVE the forms (under the per-occurrence min their deviations can
only hold or fall; a club member reading ABOVE zero names a bug, a HARD
EXIT); (c) the within-loop ordering printed for all ten fixtures on both
forms. THE FIXTURE GATE: code-line failing to re-form on BOTH forms (no
minimum collapse, no zero at any lag) closes the sheet ON PAPER at the
first gate, ZERO corpus reads -- the phase hypothesis dead on the
fixtures, recorded as mechanism knowledge.

(3) THE CORPUS HALF (ONLY IF THE ORDERING SURVIVES ON AT LEAST ONE FORM):
the cal census under the surviving form's face (the masses over 200/310/
375 cal docs, the per-leg anchors cited: the re-derived standing censuses
must reproduce the recorded per-leg census at the pinned gate within 1e-6
-- CODE 0.275000/1.352227 n_pos 11/200 held 15, prose 1.548387/3.896216
n_pos 72/310, p2 1.154667/3.072663 n_pos 62/375 -- a mismatch STOPS the
diagnostic); THE FLOOD CENSUS (the A2 lesson: does the clean corpus flood
the new face -- the within-corpus ranking of code-line's B-face trough
against the cal bulk, the flood the kill condition it was for A2); THE
LEVEL RACE (the new cell's z vs the standing level 3.761841; the k move
7 -> 8 the open question); THE SPINE READ (D_new = max(D, z_refined,
z_Bface), both sides re-scored identically, the S lesson receipted five
times carried); THE HONEST BOTH-SIDES GAP (against the V5 1.686262 and
the SideC sign pin honest 1.792063 -- the standing best recorded CODE read); the caps
carried as context (k6 1.6432 / k7 2.0494 / k8 2.6833); the off-leg
reads vs their recorded bounds (prose 1.753702, p2 1.772590), presented
never adjudicating the judged leg.

(4) THE KILL-SWITCH VERDICTS, presented for the stamps: a negative read
closes the sheet on paper zero build hours (the recorded acts of the development record precedent) --
the fixture gate failing on both forms; or the corpus flood (the A2 death
re-learned); or the honest gap falling below the SideC sign pin honest 1.792063;
or the census failing parity. Each a clean close, recorded as mechanism
knowledge, and the program turns to route C or the next sheet at the
word.

## S7. THE BUILD (ONLY IF THE DIAGNOSTIC READS LIVE, AT THE WORD)

The fresh tool from the V5 source by scripted targeted patch (never a
hand rewrite); the new cell(s) join the spine can-only-add; the battery:
the 154-family law set carried UNREGRESSED + the B-form unit laws (the
per-occurrence min hand cases, the coherent-walk receipts, the anchor
hand cases, EMPTY on zero support, the club-survival counter-tests) +
the negative tests (the band disabled -> exactly the raw construction
reproduced byte-exact; the anchor disabled -> exactly the token-lag
construction). The command of record the B6 genre: the bare python3 run
beside the pinned caches, the receipt + console emitted for the shasum +
upload. The build is a SEPARATE STAMP, never pre-promised by this sheet.

## S8. THE RISKS PRE-NAMED

- R1 THE BAND LAW IS A CONVENTION: |delta| <= 1 pinned before any read;
  the coherent-walk d2 operationalization pinned with it. A different
  band or an independent-jitter law is a different sheet's act -- never
  re-tuned after a read, never widened to rescue a weak fixture gate.
- R2 THE ANCHOR LAW IS A CONVENTION: the newline anchors; the vocabulary
  lookup named in the console; statement-terminator variants deferred.
  An anchor-set choice made after reading the corpus is shopping,
  banned.
- R3 THE PHASE HYPOTHESIS MAY BE FALSE: code-line may simply not recur
 -- the smearing an invention, its trough the truth. The fixture gate
  is built to kill it cheaply, on paper, zero corpus reads.
- R4 THE CORPUS FLOOD: the A2 lesson -- at least 5% of the clean corpus
  outranked the last new face on its own best axis; the flood census is
  a binding gate.
- R5 THE PEAK LAW: any detected lift past its world's peak drags the
  gap down (the D* audit's lesson carried verbatim).
- R6 THE S LESSON: both sides re-scored identically, the held side lifts
  too; the honest read sits below every level-fixed projection.
- R7 NO LIFT PROMISED, NO k-8 PROMISED, NO GAP NUMBER PROMISED: the
  test is allowed to answer no; every negative read is mechanism
  knowledge recorded for the next sheet.

## S9. THE HONESTY CLAUSES

The anti-shopping rider binds: the V5 sheet and its receipt never
re-open; the closed the re-baseline sheet and the closed 3-miss sheet never re-open;
THIS SHEET never re-opens on its own bytes after its run; the band, the
anchor law, and the mass gate pin at the word BEFORE the run, never
tuned to the answer; the sweep prints as receipts, only the pinned read
carries; the fixture census precedes the corpus, always; mechanism
refinement is the program, operating-point shopping is banned (the
distinction carried verbatim). The forms read EXACTLY as sheeted, never
tuned after any read. GATE-FREE. The dev bytes never adjudicate the bar
(the recorded act of the development record verbatim); the 8B record lane re-derives every reference on
its own bytes.

## S10. THE STANDING

PINNED Oct 21 2026 (the recorded pinning act; the drafted bytes frozen at the stamp). After the stamp: the bytes
freeze (the recorded acts of the development record precedent), the diagnostic act opens at the word
(one pass on the Mac, offline, zero GPU, zero model decodes, read-only),
the build waits on the diagnostic's read and is its own stamp. Route C
(close / the 8B record lane) open at every step; the SideC sign pin honest 1.792063
standing as the best recorded CODE read; the state matrix row 3 the call,
always. The next moves the own, always.

(offline paper act only, zero GPU, zero decodes, zero build hours; Oct 21 2026; the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated )
