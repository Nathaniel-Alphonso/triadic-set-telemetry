# THE RESTORATION-HOOK DIAGNOSTIC PRE-REGISTRATION (THE S4 SLOT, THE AMENDED MAP OF RECORD)

status: DRAFTED Oct 28 2026; STAMPED Oct 28 2026. the bytes freeze at the stamp; the pin lives in the record; amendments ride the record, never silent edits. pre-register-before-build: no tool byte exists under this sheet before the stamp.

## 0. the lineage and the governing receipts

this sheet is a SIBLING pre-registration for the S4 slot of the amended map (recorded at the adoption word of record): immediately after the phase-1 initial reading, its own pre-reg, offline read-only over the same four pinned caches, MEASUREMENT-ONLY.

the objects of record it stands on, all verified at the recorded verification act:

- the initial diagnostic pre-registration sheet of record (sha256 599b06fd9fb216f8e05f5435fd0e4280a445459bf2a829033d2a89 78bdee44d): unamended by this sheet;
- the amendment-1 annex of record (sha256 3061c42f774d9758a629433cbd54269601bc892ac39c52dbb27d64802c70d5af): unamended by this sheet;
- the initial diagnostic run of record: the export (sha256 f8a852df6a606839f3d77a4026b142b81c3ac8343322403086e9124bada4b731) + the console (sha256 9e3352900c8ac02dd3aa9f7c21f869fd0bf02988a0d90e25d644faf756a7f720): the measured ground (R1-R7) this sheet's receipts lean on;
- the fork of record (triadic_theta8b_derive.py, sha256 d46cdf70eee12d58a01bfb31642ff3ccfa0e41605da1aabcb1a91e4705ff0b90) and the census export of record (sha256 bc3cce0be3860dfbb69c214503e78cb8bbd4c883c4549904d41bc236dd642231);
- the graded source: the external model's restoration-hook piece, graded at the recorded grading acts against the bytes of record and adopted at the word of record in its narrow additive form.

## 1. the scope law (measurement-only, the boundary stated plainly)

this diagnostic MEASURES the restoration-hook question on the bytes of record. it sets no level-set, names no entry, types no doc, carries no verdict labels, and pre-registers no acceptance law for any detector. every receipt is presented for the stamps, never adjudicated. the three verdict-shaped constructions of the graded piece (the entry level-set, the rewind-anchor law, and the hook telemetry tuple as a gate) are NOT pre-registered here: they stay panel-gated (S5 onward, the panel pre-reg takes them as inputs, never this sheet). what rides here is the measured ground those constructions would stand on: the band-mass accumulator and the windowed-stride z (the two candidate-shaped constructions, measured as receipts with their tuning constants pinned and their shopping hazard disclosed), the rewind-anchor position measurements (descriptive, never a law), and the hook telemetry tuple (measured, exported, never gated).

## 2. R8: the band-mass receipts (the leaky accumulator, measured)

the collapse band, per leg: the min and the max of the ten recorded fixture max-PR_sig values embedded in the tool as the R5 anchor constants (the same forty values the initial diagnostic enforces at its anchor check, never retyped, never refitted). the band is the engineered collapse band: the fixtures define it by construction; disclosed as motivated, and the shopping hazard is named: a band defined by ten fixtures is a fixture-shaped choice.

the accumulator, per doc, over the doc's full step series in reading order: mass starts at 0; at each step, if the step's PR_sig value lies inside the band, mass increases by 1; every step (in-band or not) first applies the leak: mass is multiplied by 31/32. so a fully in-band stream converges to the equilibrium 32 and a fully out-of-band stream decays to zero with a half-life of about 22 steps. the leak constant 31/32 is pinned by the stride-cycle convention (one 32-layer stride as the time unit of decay); disclosed as motivated, never tuned after measurement.

the receipts, per doc: the peak mass over the series; the first step where mass reaches 8 (a quarter of the equilibrium, pinned by the same convention, disclosed as motivated) or None if never; the mass at the classer's onset step (the recorded classer of the initial diagnostic, unchanged) or None for never-classed docs. per leg: the distributions of these three over the calibration half, the held-out half, and the fixtures; the counts-only cross-tabs against the classer's degenerate call and, where they exist, the recorded census labels (the R7 pattern: the classer call cross-tab on every leg, the census cross-tab on the code and prose legs, the not-applicable note stated plainly on the others). never-classed docs carry their peak-mass receipt honestly (a never-classed doc can still accumulate mass); the onset-anchored receipts are None-named for them, never silently dropped.

## 3. R9: the windowed-stride z receipts (sustained residence, measured)

the window: 32 steps, one full 32-layer stride cycle, non-overlapping, from step 0 (windows [0..31], [32..63], ...). a final partial window shorter than 32 steps is COUNTED as its own window, its shorter length named, never dropped; docs with fewer than 32 steps carry their single partial window.

the window mean: the mean of the step PR_sig values inside the window, skipping None values (a window with zero computable values is None-named, never guessed). the reference distribution: over the leg's calibration half, every doc contributes its window means; the mean and sd of THAT distribution are the reference (the within-record normalization: the calibration halves' own sustained-residence structure is the baseline, never an external number). the windowed-stride z of a window is (its mean minus the reference mean) divided by the reference sd.

the receipts, per doc: the max windowed z over the series; the count of windows with z at or above 2.0 (the two-sigma counting line, pinned by the record's own convention, disclosed as motivated, counting-only: it never gates anything); the longest streak of consecutive such windows; the windowed z of the window containing the classer's onset step, or None for never-classed docs. per leg: the distributions per half + the fixtures, and the same counts-only cross-tabs as R8. short docs are counted, never dropped; their partial windows named.

## 4. R10: the rewind-anchor position receipts (descriptive, never a law)

the anchor rule, pinned: for a doc with a classer onset step s, the anchor candidate t* is the LARGEST step t < s whose PR_sig value lies inside the leg's calibration prefix-mean RANGE: the same measured range the initial diagnostic's R2 receipt reported (the min and max of the calibration half's per-doc prefix means). the rule is receipt-anchored: the R2 range IS the clean distribution's measured bound on the bytes. if no step before the onset lies inside the range, the anchor is None, named honestly. never-classed docs carry no onset and therefore no anchor: None-named, counted, never dropped.

the receipts, per doc (degenerate docs and fixtures; clean docs with no onset carry the None-named receipt and are counted in the existence cross-tab): the anchor t* itself; the anchor-to-onset gap (s minus t*); the keep-length (t* plus 1: how many states a truncation at t* would keep, a descriptive count only); and the recovery delta restricted to the post-anchor segment (the amendment-1 columns recomputed over steps t* onward: the post-anchor peak, the post-anchor terminal, the post-anchor delta, None-named when absent). per leg: the distributions per half + the fixtures, the existence cross-tabs against the classer call and the census labels where they exist, and the anchor-absent counts named plainly.

the rewind-anchor LAW (the claim that truncation at t* recovers the clean state) is NOT measured here and is NOT pre-registered here: it stays panel-gated. this receipt only says where the anchors sit on the bytes.

## 5. R11: the hook telemetry tuple receipts (measured, exported, never gated)

per doc, the telemetry tuple a two-coordinate hook would emit, measured and exported in the per-doc rows: (the classer onset step, the anchor candidate t*, the band mass at onset, the windowed-stride z at onset, the recovery delta). the receipts per leg: the tuple-completeness counts (complete tuples, partial tuples with which coordinates absent, the never-classed count), per half + the fixtures, plus the same counts-only cross-tabs. the tuple is a receipt: nothing consumes it as a gate, no detector is accepted against it, and its panel-gated form (the hook telemetry tuple as a gate) is named here only to say it is NOT here.

## 6. the design-constraint catalog (carried for the walk-detector family build-out)

per the ruling at the adoption word of record, this catalog rides the sheet and is carried into the detector-family revisit lane:

1. the dual-output requirement: a restoration-relevant detector of the family must emit TWO coordinates (the trip step and the rewind anchor) because the single-coordinate form is structurally lossy for restoration (a trip step without an anchor tells the consumer where to stop but not where to return). the receipts of this sheet (R10, R11) are the measured ground for that requirement, never its proof.
2. the family-breadth ruling: the build-out must not narrow the family to a single statistic: the band-mass and the windowed-stride z ride here as receipts precisely so the family is built with both in mind, and neither is discarded or crowned before the panel reads.
3. the hook-actuator distinction (the ruling of record): the restoration hook is a measurement-emission contract, never the truncation executor. the actuator question (kv truncation mechanics, the corpus-free cycle drop, the recovery-vs-absorbing typing as an acceptance law) is a separate, later, panel-gated question.
4. the census partition truth rides as receipts only: the counts-only cross-tabs against the recorded labels on the code and prose legs, the not-applicable note on the others.

## 7. the constants of record (all pinned pre-measurement)

reused verbatim from the initial diagnostic of record (the tool of record's own embedded pin block, extracted programmatically at its build, byte-identical, never retyped): the four pinned cache checksums and their filenames; the expected record counts; the expected parity halves; the expected fresh-census zeros; the fifteen record fields and the fifteen step columns; the inert-min, baseline-min, population-guard, depth-bucket, classer constants; the forty anchor values (the R5 constants: the R8 band edges derive from them at run); the census labels and their provenance; the census export checksum; the fork checksum.

pinned by this sheet, each disclosed as motivated with its shopping hazard named, none gating anything:

- the leak constant 31/32 per step (the stride-cycle convention);
- the quarter-equilibrium count line 8 (of the equilibrium 32);
- the window length 32, non-overlapping from step 0, partial final windows counted and named;
- the two-sigma counting line 2.0 on the windowed-stride z (the record's own two-sigma convention, counting-only);
- the anchor rule: the calibration prefix-mean range of the leg (the R2 receipt's own measured bound), no sigma constant, no fitted number.

the tool of record for this slot: triadic_restoration_hook_diagnostic.py, the tag restoration-hook-diag-v1, the CLI the same four --cache inputs (one per leg, exactly four, the four-leg law), --tag, --out; read-only, the caches opened r only, the single write the export; cpu-local; the model never loaded; zero GPU, zero decodes.

## 8. the fail-loud laws (ported verbatim in spirit and in marker from the initial diagnostic)

every guard of the initial diagnostic rides unchanged: the pin enforcement per cache, the leg-source guard, the duplicate guard, the fixture byte-identity receipts, the record-count check, the census law, the parity split, the population guard, the baselines law, the live/inert split, the zero-spread guard, the anchor check (40 of 40 exact). every failure is a named exit (pin-mismatch, census-drift, schema-drift, missing-key, empty-stream, anchor-mismatch, zero-spread-guard) and the run dies loud, never guessing past a divergence. amendments to any law ride the record, never a silent skip.

## 9. the acceptance battery (the build act's proof obligations, pre-committed)

three engineered worlds, hand-computable and deterministic:

- the band-mass world: crafted step series with known in-band and out-of-band stretches; the hand-computed leak arithmetic verified step by step (the equilibrium approach, the half-life decay, the peak, the first step at 8, the mass at a crafted onset), plus the absent-band case (a doc whose series never enters the band: peak 0-named, first-at-8 None-named);
- the windowed-stride z world: crafted series with hand-computed window means, the reference distribution built from a hand calibration set, the z values exact to the last float, the two-sigma counts and the streak verified by hand, the partial final window counted and named, the None-named window (an all-absent window) verified honest;
- the anchor world: crafted docs with known onsets and known clean tails; the anchor found at the hand-computed largest in-range step before onset; the gap and the keep-length exact; the absent-anchor case (no in-range step before onset) None-named; the never-classed case no-onset-no-anchor honest; the post-anchor recovery delta hand-verified.

plus the named negatives, each dying loud with its marker: the six of the initial diagnostic (pin-mismatch over real pins vs synthetic bytes; census-drift over a patched count; schema-drift over ragged columns; missing-key over an absent field; empty-stream; anchor-mismatch over a synthetic world passing every upstream guard), and py_compile clean, and the determinism lane: the receipts byte-identical on re-run. the battery is green before the delivery lane opens.

## 10. the delivery lane

the tool + the battery + its green console published via the artifacts lane (cmp byte-identical verified, the shas re-hashed post-publish); the one command host-side over the same four pinned caches, one directory, the tee console on; the export + the console to the project library plus the two checksum lines; the verification against the record chain; then the S4 reading presented for the stamps, the receipts never adjudicated. behind it, per the amended map: S5 the panel pre-reg (the verdict-shaped constructions as inputs, never before the readings).

## 11. the standing

the datum constant of the program the criterion of record, unmoved (the datum form). no level-set is set, moved, or adjudicated by this lane. the honest close stands in the interim. the R-ENTRY4 freeze reading withheld until a pinned rework sheet exists. the D-family typing untouched. findings presented, never adjudicated. (offline paper act only, zero GPU, zero decodes, zero build hours; Oct 28 2026; the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated)
