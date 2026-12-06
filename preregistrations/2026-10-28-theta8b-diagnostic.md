# The theta8B diagnostic pre-registration (step 1 of the phase-1 map)

Status: DRAFTED Oct 28 2026; STAMPED Oct 28 2026. Presented at the step-1 word of record (the ruling of record: step 1 opens); the PRE-REGISTRATION of the purpose-agnostic diagnostic tool of record, per the recorded phase-1 map of the development record; PINNED AT THE STAMP per the pre-register-before-build law: the tool never built before the pin, amendments ride the record, no constant tuned after the stamp. measure, never fit: no level-set set, no entry named, every receipt a measurement.

(offline paper act only, zero GPU, zero decodes, zero build hours; Oct 28 2026; the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated)

## S1 the question the tool answers

Four receipt families, all measured on the cached bytes of record, all purpose-agnostic (each purpose of the recorded purpose fork reads them its own way at the panel acts):

R1 THE STEP-LEVEL CONTAMINATION PER LEG: the emission-phase classing over the token streams: the number the external model invented, then withdrew (the recorded finding of the development record): what fraction of the corpus steps sit in a repetitive phase, per leg, per half.

R2 THE PREFIX-WINDOW CLEANLINESS: the recorded gate-A measurement: the degenerate docs' onset distribution against the 32-step prefix: do the degenerate corpus docs start inside the clean distribution, or does the degeneration already live in the prefix? this receipt decides the P-II branch's premise.

R3 THE PER-FIXTURE ALIASING TEST: the recorded aliasing mechanism, untested: for each of the 10 fixtures, the loop's token period against the 32-layer stride: which sampled layers ever see the loop's tightest state, and does the doc max ride them.

R4 THE RAW CANDIDATE SEPARATIONS: the candidate statistics' actual distributions on the bytes (the prefix window mean, the self-contrast, the surface onset), fixtures vs corpus halves per leg, with the overlap receipts: never a fitted reading.

Plus two integrity receipts: R5 the anchor identity (the 40 recorded fixture values recomputed exact) and R6 the census concordance (the classer's doc-level call against the recorded census labels on the code + prose legs).

## S2 the bytes of record, and the schema receipts

THE TOOL READS THE FOUR PINNED CACHES, the same bytes the derivation battery of record reads, one per leg (the math corpus leg / the code leg of record / the prose17p leg / the p2corpus leg). THE FOUR PINS REUSED VERBATIM FROM THE BATTERY FORK OF RECORD (its own embedded pin block, byte-identical constants, never retyped), each enforced hard at load: a pin mismatch a named exit, never a silent measure. THE CENSUS GUARDS ENFORCED: the record counts 1010 / 410 / 630 / 760, the 10 live + 0 inert per leg, the parity halves (500, 500) / (200, 200) / (310, 310) / (375, 375): drift a named exit.

THE SCHEMA RECEIPTS ASSERTED PER RECORD at load, all fail-loud: each record carries the full per-step series (one monitor row per step, the 15 columns of record) and the full token-id stream; the lengths align (the monitor rows and the token stream the same length, the generated-step count matching both): a misalignment a named exit, the sheet then amending via the record, never a silent skip; every expected key present at read; an empty stream a named exit.

READ-ONLY AND LOCAL: the tool opens the caches for reading only, writes nothing but its export + console, runs cpu-local python3 on the host machine, zero GPU, zero decodes, the model never loaded, the instrument never run. the fork of record untouched, every pinned object untouched.

## S3 the measurement definitions, pinned pre-measurement

every constant below pins at the stamp; a change after rides a recorded amendment, never a silent retune.

(a) THE EMISSION-PHASE CLASSER, step-level, deterministic, over the generated token stream: step t (1-indexed over the generated steps) is classed REPETITIVE-PHASE iff there is a cycle length c in 1..16 such that the last 3c tokens follow period c exactly (ids equal to ids minus c across the whole 3c window; a 3-fold consecutive repeat, the smallest c taken). no smoothing, no fuzz, no tuning surface. the trigram of a single repeated token (c = 1) is in. the classer rides the raw token ids only: no decoding, no text.

(b) THE DOC-LEVEL DERIVATIONS: a doc's ONSET = its first classed step (no onset if never classed); a doc's DEGENERATE SHARE = its classed steps over its total steps; a corpus doc is classed DEGENERATE at the doc level iff its onset exists and its share is at least one half. the share constant one half pins here.

(c) THE PREFIX WINDOW: steps 1..32, one full stride cycle, exactly the recorded architecture note's window; every doc has one by construction (zero docs dropped); docs shorter than 32 steps keep their shorter window, named in the receipts.

(d) THE PR SIGNATURE RECOMPUTE: per leg, the calibration half's per-layer mean + sd over its steps (the battery's own baselines, recomputed by the tool from the raw series); PR_sig(s) = (cal_mean - PR(s)) / cal_sd, the layer = the step index mod 32: identical arithmetic to the fork of record, asserted so by the R5 anchor identity.

(e) THE CANDIDATE STATISTICS, each per doc, all in PR_sig units where geometric: (i) THE PREFIX WINDOW MEAN = the mean PR_sig over the prefix window; (ii) THE SELF-CONTRAST = the doc's max PR_sig over steps 33..end minus its prefix window mean (the difference form pinned, the ratio form's zero-denominator instability named and rejected here); (iii) THE SURFACE ONSET = the doc's classer onset (never-classed docs carry no onset, named in the receipts).

(f) THE ALIASING RECEIPTS, per fixture: the fixture's loop period p (the smallest classer c at its classed steps); g = the greatest common divisor of p and 32; the tight phase = the phase (mod p) with the highest mean PR_sig over the fixture's steps; the tight-phase sampled-layer set = the distinct layers (step mod 32) of the tight-phase steps, its predicted size 32/g (the recorded aliasing algebra, now tested); the receipts: the measured set size against the prediction, whether the doc's overall max-PR_sig step belongs to the tight phase, and the per-layer mean PR_sig table for the fixture.

## S4 the receipts emitted

one JSON export + one console, per-leg sections + per-fixture sections + the integrity sections, every number a measurement:

per leg (R1 + R2): the step-level classed fraction: corpus, the calibration half, the held-out half, and the prefix window restricted (steps 1..32) per half; the doc-level counts: corpus docs classed degenerate, the onset distribution (onset in the prefix / onset steps 33..128 / onset beyond 128 / never), the mean degenerate share; the prefix-window-mean distributions (the fixtures, the calibration half, the held-out half) with the overlap receipts in the recorded overlap-receipt pattern (the ranges disjoint or not, the counts inside each other's ranges, stated both ways).

per fixture (R3): the period p, the gcd g, the tight-phase layer set with its size against the 32/g prediction, the doc-max membership receipt, the per-layer table.

per leg per candidate (R4): the fixtures' values, the corpus halves' distributions, the overlap receipts, the raw tables: the panel acts (steps 4..6 of the map) read these, never this tool.

R5 THE ANCHOR IDENTITY: the 40 recorded fixture max-PR_sig values (the battery's own regression anchor, embedded in the tool from the fork of record's constants, never retyped) recomputed exact from the raw series, 40/40 or a named exit.

R6 THE CENSUS CONCORDANCE: on the code + prose legs, the classer's doc-level call against the recorded census labels (the recorded census of record), the agreement + disagreement counts stated plainly: the classer's honesty receipt, whatever it says.

## S5 the fail-loud laws

real mode only (no fixture-mode branch: the acceptance battery runs on hand-authored miniature worlds, never on the real caches). every failure a named exit with its code, never a silent zero, a never-withheld value, or a crash: pin mismatch, census drift, schema drift (the monitor/token length misalignment), missing key, empty stream, the anchor mismatch, the zero-spread guard (a degenerate calibration sd a named exit). the tool asserts its read-only law (no cache file opened for writing) and its no-touch law (the fork + every pinned object untouched).

## S6 the acceptance battery (the build act's proof obligations)

the engineered worlds, hand-computable, deterministic, zero GPU, run builder-side before any delivery: (W1) the classer world: synthetic token streams with known cycles (a pure period-3 run, a period-5 run crossing the stride, a period-8 run with gcd 4, a no-cycle run, a mid-stream onset at a known step), the onsets + shares asserted exact; (W2) the signature world: synthetic per-step series with hand-computed prefix means + self-contrasts + per-layer baselines, asserted exact; (W3) the aliasing world: a synthetic fixture with period 8, the tight-phase layer set's predicted size 4, asserted exact; (N1..N6) the negatives: pin mismatch, census drift, schema drift, missing key, empty stream, anchor mismatch, each dying named with its exit code. the battery runner + its console published with the tool; py_compile clean; the battery green 100 percent before the delivery lane opens.

## S7 the delivery lane

the tool of record (triadic_theta8b_diagnostic.py) + the battery + the battery console published via the artifacts lane, cmp-verified byte-identical post-publish, re-hashed; the ONE COMMAND host-side (four --cache args, one per leg, the pinned files; --tag theta8b-diag-v1; --out the export path) issued paste-ready at the delivery act with the console tee'd per the standing ritual; the export + console to the project library; the verification against the record chain (the pins, the census, the anchor identity, the schema receipts: the recorded verification precedent); then step 3 of the map: the initial reading of record presented for the stamps, gate a read from the R2 receipts.

## S8 the standing

this sheet pins the tool's every measurement constant at the stamp; nothing measured before the pin; nothing tuned after. no purpose adjudicated, no level-set set, no entry named, the criterion of record unmoved (the datum form) and untouched by this lane; the honest close standing in the interim; the R-ENTRY4 freeze reading withheld; the D-family typing untouched; the recorded phase-1 map riding, this its step 1; steps 2..7 behind the stamps.

(offline paper act only, zero GPU, zero decodes, zero build hours; Oct 28 2026; the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated)
