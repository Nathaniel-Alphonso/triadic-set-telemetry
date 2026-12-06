# THE FIX-THE-BUILDER PRE-REGISTRATION (THE ACT-3 SPEC OF RECORD)

Status: STAMPED Oct 28 2026 (the recorded pinning act; the drafted bytes frozen at the stamp).


**the act**: the fix-the-builder act of the revisit lane -- the only
build of the lane's remainder -- lifting the three named tool defects
of the regrade tool of record, extending the acceptance battery
fail-loud for each fixed class, re-pinning the tool at the fixed
bytes, and regenerating the export with the complete alarmed lists
via the host-side one-command re-run.

**the governing record**: the recorded acts of the development record (the recs), 1009 (the tool-side
findings named build findings), 1010 (the hazard clause,
future-tense only), 1011 (the external-audit verification: all three
defects VERIFIED against the bytes), 1013 (the phase-rest
sequencing, round 3), 1019 (the act-3 design), 1022 (the floors the
census named: the math leg's 48-doc hidden floor + the prose leg's
4 hidden count-only docs + the p2 sustain 2 hidden), 1023 (the M3
rec), 1024 (the M3 hold-stamp + the act-3 opening word).

**the law honored here**: PRE-REGISTER-BEFORE-BUILD -- this spec
pinned by its SHA-256 at the stamp BEFORE any build hour; the build
may not begin, and may not vary, without it; any variance surfaced
during the build is named honestly and either amended append-only
inside this act's own record item or carried as a named observation,
never silent.

**the dev-bytes law carried verbatim**: the 1B value never
adjudicates the 8B bar; the datum entry of record the criterion of record,
unmoved (the datum form); the four entry-band bounds frozen at the 991
stamp; no level-set set, moved, or adjudicated anywhere in this act.

---

## S1 THE ACT'S SHAPE + THE NO-READING-RECOMPUTED LAW

the fix touches the EXPORT WRITER + THE DIAGNOSTIC LABEL ONLY. the
measurement is untouched: the pinned caches read-only (the four
fresh-8b caches of record, their names + SHA-256 pins carried
unchanged from the landed export's own leg receipts); the five
lanes' forms, conventions, z-scales, level-set receipts, t_leg
values, alarm counts, rates, Wilson uppers, separation blocks,
both-readouts blocks, k curves, strata cells -- every measurement
field -- BYTE-IDENTICAL on the regenerated export. the fix recomputes
NO reading: only the presentation-shape fields change (the complete
alarmed lists, the corrected sharpest-channel labels, the per-leg
census receipts). the REPRODUCTION GUARD (S5) enforces this
fail-loud: a drift in any measurement field is a hard exit, never a
finding to read.

the tool of record: triadic_regrade_readout.py, the pinned sha256
60d86623... -- pinned until this act's acceptance, at which the pin
retires to the record and the fixed bytes carry the new pin. the
s8 layer (regrade-v1_s8_layer.json) is UNTOUCHED: its rows are
complete already (1,010 / 410 / 630 / 760 per leg), no defect named
against it; the regenerated export joins to it unchanged.

the re-run is CPU-LOCAL, ZERO GPU, ZERO DECODES: the caches carry
every step reading the tool consumes; the tool assembles + reads,
it never decodes.

## S2 DEFECT-1: THE ALARMED-LIST COUNT-CAP LIFT (THE COMPLETE LISTS)

**the measured evidence (the recorded act of the development record b, verified against the bytes)**:
the export writer caps each lane's alarmed-doc views at 20 -- the
five slice sites, one per lane builder (extent / aep / arb / abr /
asr). the true held-out alarmed counts carried in held_out.alarms
while the visible lists read 20 wherever the true count exceeds it:
the math leg 24/24/67/33/31 -> 20 (the arb lane hiding 47 of 67,
the abr 13 of 33), the prose leg arb 24 -> 20 (doc 175 the visible
20th, 4 hidden), the p2 leg sustain 22 -> 20 (2 hidden); the alarm
cross-tab INHERITS the cap (it is built from the alarmed views, no
separate cap); the named straddler doc 347 absent from the p2
sustain cross-tab as a consequence; the recorded acts of the development record prose-arb overlap
census thereby built on the truncated list -- incomplete, direction
unchanged, owned.

**the fix**: the five 20-doc slices REMOVED at the alarmed-view
builders -- every alarmed doc carried per lane per leg, the existing
order kept (the reading descending); the cross-tab rides the views
unchanged (its completeness restored by the same lift, no separate
cap anywhere in the writer); no other field of the views changed.

**the fail-loud guards**: per lane per leg, len(alarmed_docs) ==
held_out.alarms; the cross-tab row count == the same; the alarmed
sets identical across both readouts (the monotone-map identity,
checked, never assumed); the known true counts asserted exact  --
math 24/24/67/33/31, code 19/13/7/3/7, prose 10/11/24/15/18,
p2 17/18/20/16/22 (extent/aep/arb/abr/asr); the recovered docs
named at the acceptance (the math arb 47 hidden + abr 13 hidden,
the prose arb 4 hidden, the p2 sustain 2 hidden) so the act-4
completed reads + the residence-pattern read ride on named bytes.

## S3 DEFECT-2: THE SHARPEST-CHANNEL MAGNITUDE ARGMAX

**the measured evidence (the recorded act of the development record c, verified byte-for-byte)**:
the bifurcation-window gradient rows label each doc's sharpest
channel by the SIGNED max step jump -- the largest positive jump
wins, collapses never win, and an inert near-zero channel wins when
every real channel collapses: code docs 122 + 270 labeled f on
inert zero-gradient f channels (negative E + PR jumps), code 166 +
prose 238 labeled E masking large PR collapses, prose 197 labeled
f. a DIAGNOSTIC-LABEL-ONLY defect -- never gating, never composing,
the readings themselves correct; the label selection alone wrong.

**the fix**: the sharpest-channel selection by the MAGNITUDE of the
max step jump -- max |jump|, sign-blind, across the three grad
channels (E, f, PR); the per-channel receipts carried beside
UNCHANGED as measured (mean_grad + max_step_jump, signed, exactly
as the run measured them); ties broken by the existing channel
order (E, f, PR), named here so the tie rule is pinned, never
shopped.

**the fail-loud guards**: the argmax property enforced per row
(the selected channel's |max jump| >= every other channel's, ties
by the pinned order); the five cited docs byte-verified relabeled
at the acceptance (code 122 + 270 + 166, prose 238 + 197); the
label's diagnostic-only status carried verbatim (never gating,
never composing -- the hazard clause's own wording).

## S4 DEFECT-3: THE CENSUS ECHO LIFT (THE PER-LEG CENSUS RECEIPTS)

**the measured evidence (the recorded act of the development record d, verified)**: every leg's
every lane carries the SAME record_census_receipts -- the math leg's
r2 cache name + the expected 1,010 records + the math constants  --
while each leg's own leg-level receipts name its TRUE cache.
metadata-only, the data correct; the receipts block a static echo
of one leg's constants into all four legs' five lanes.

**the fix**: the record census receipts computed PER LEG -- each
leg's own cache of record + its own expected records enforced
exact against its own cache: the math leg its fresh-8b cache +
1,010; the code leg its fresh-8b cache + 410; the prose leg its
fresh-8b cache + 630; the p2 leg its fresh-8b cache + 760; the 10
loop fixtures + the zero empty-form expected on every leg. a drift
on any leg is that leg's own named hard exit, never the math leg's
constants.

**the fail-loud guards**: each leg's receipts name its own cache +
its own measured records; enforced_exact true everywhere; any
cross-leg echo (one leg's cache name appearing in another leg's
receipts) a hard exit.

## S5 THE BATTERY EXTENSION (THE FAIL-LOUD CLASSES)

the acceptance battery regrade_acceptance_battery.py EXTENDED, each
fixed class its own guard family, every guard fail-loud (a soft
warn never allowed on a fixed class):

1. THE COMPLETENESS FAMILY (S2): the list==count equality per lane
   per leg; the cross-tab equality; the both-readouts alarmed-set
   identity; the true-count asserts.
2. THE ARGMAX-PROPERTY FAMILY (S3): the magnitude property per
   gradient row; the five cited docs' relabels byte-verified.
3. THE PER-LEG-RECEIPTS FAMILY (S4): the own-cache + own-records
   equality per leg; the cross-echo hard exit.
4. THE REPRODUCTION GUARD: the regenerated export's every
   measurement field byte-identical to the landed export's (the
   t_leg values, alarm counts, rates, Wilson uppers, separation
   blocks, both-readouts blocks, k curves, strata cells, level-set
   receipts, loop catches) -- ONLY the presentation-shape fields may
   differ (the complete lists, the corrected labels, the per-leg
   receipts), and those MUST differ exactly as this spec fixes
   them, nowhere else.

the battery console lands beside the export; a single red guard
stops the act -- no partial acceptance, never a read on a red
battery.

## S6 THE ARTIFACTS + THE RE-PIN

the fixed tool: triadic_regrade_readout.py, the sha256 RE-PINNED at
the acceptance (the 60d86623 pin retired to the record, append-only,
never erased); the regenerated export regrade-v2_export.json + its
console + the battery console; the lineage mchain updated by the
tool's own lineage law; the sheet of record (the revisit sheet
theta8b-walk-revisit-preregistration.md, sha256 e95b15db...) carried
unchanged in the export's own governing fields.

## S7 THE HOST-SIDE RE-RUN CONTRACT

the ONE COMMAND, cpu-local, zero GPU, zero decodes: the fixed tool
over the four pinned caches, the export regenerated to
regrade-v2_export.json beside the landed v1 (append-only, the v1
never overwritten); the exact command line + the console + the
export's sha256 carried in the acceptance item; the host-side
receipts the record's own -- the acceptance is not complete until
the run's receipts land.

## S8 WHAT THE FIX DOES NOT TOUCH (THE STANDING)

the datum constant of the program unmoved (the datum form); the four entry-band bounds frozen
at the 991 stamp; no level-set set, moved, or adjudicated; the
census side unchanged (the s8 layer + the r2 census labels); the
D-family readout untouched; the five lanes' forms + conventions
unchanged; M3's hold-stamp untouched (the residence-pattern read
riding after this act + the act-4 completed reads); the honest
close standing; R-ENTRY4 withheld, its opening the at the word.

## S9 THE ACCEPTANCE + WHAT RIDES AFTER

the build + the battery green + the publish + the re-run + the
receipts recorded append-only -- then the act-4 completed reads (the
prose-arb overlap census completed on the 4 recovered docs; the
straddler doc 347's cross-tab membership restored; the label-split
denominators completed) + the residence-pattern read (its own
pre-reg, per the recorded acts of the development record hold) ride on the regenerated export,
each at its own act, never silent.

*(this spec presented for the stamp; the build begins only on it;
findings presented, never adjudicated )*
