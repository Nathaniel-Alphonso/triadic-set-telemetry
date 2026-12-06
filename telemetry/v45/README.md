# The Version 45 Telemetry Lane (telemetry/v45)

This lane carries the December 2026 live testing block, everything here produced during version 45's testing: the staged cohort itself, the 336 walks with their labels, clean index, and per-walk functionals, and the block's sheets of record. The narrative record for this block is the block document in [The Exit Chain Block](../../docs/blocks/EXIT-CHAIN-BLOCK-I.md); this folder is the artifact record.

## What is here

- **cohort/** - the staged cohort: the 336 walks (their generated token sequences, leg, sampler, and stop reason), the labels under the frozen law, the clean index, and the per-walk functionals the calibration-free read consumed.
- **preregistrations/** - this block's sheets of record committed before the runs, each carrying its drafted date and stamped date inside; the program-wide collection lives in the root [preregistrations](../../preregistrations/) folder, this folder holding the block's copies.
- **SHA256_MANIFEST.md** - the hash manifest: every file this lane publishes with its SHA-256, and the banked records of the block each published derivative and quoted number traces to.

## How to read this lane

The staged cohort makes the block's census and separation numbers recomputable from published data: the labels and the clean index carry the counts, the functionals carry the read's complete inputs, and the walks carry the token sequences a reader can decode with the published model's tokenizer and read against the labels with their own eyes. The walk identifiers carry their own grammar: cohort, leg, sampler, and serial, capture and evaluation, code and prose, greedy and sampled. The calibration-free read states its one question in its sheet of record and prints numbers only, no verdicts; the labels state the frozen eight-key law in theirs.

## What is not here

The run-receipt class of the raw development data does not publish: trip records, walk receipts, and raw consoles stay in the development record, and no raw receipt file is uploaded as-is. Every published derivative carries its banked original's SHA-256 in `SHA256_MANIFEST.md`, so each number traces to banked bytes without the banked bytes leaving the development record. The capture prompts and thin corpora live in `corpora/`; the walk-family fixtures live in `fixtures/`.
