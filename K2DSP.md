# §K2DSP — the K2000 F1 slot is a DSP block, not a filter (2026-08-16, measured)


### Addendum 2026-08-17 — the LFO pair, one depth scale, and a lesson about wiring

**A decoded field that reaches no model field is invisible.** Wiring `LFO1`
(source 114) and `LFO2` (116) took ten minutes; finding out it had not worked
took an hour. `krz_parser` decodes into a private mutable layer object and then
builds a `VoiceLayer` from it with an explicit keyword per field. Assigning
`cur.lfo1_to_filter` during the walk therefore creates an attribute on an object
nobody reads. Python says nothing, the suite passed at 412, and **0 of the 126
routings present in a 40-bank sample arrived**. It surfaced only because the
change was measured on the corpus afterwards instead of being trusted to a green
suite.

The fix needs BOTH halves — declare the field in the layer's `__init__` and pass
it to `VoiceLayer(...)`. `tests/test_krz_layer_fields_reach_the_model.py` pins
the wire rather than these two fields: every attribute the layer declares that
the model can hold must be forwarded, and every `cur.<name> =` in the walk must
be declared. Each half has its own negative control, both confirmed to fire.

Note the first version of that test passed vacuously — it located the layer
class as "the first class with an `__init__`", which matched something else
entirely, so it intersected an empty set. It is identified by content now
(the class declaring `filter_cutoff`). A structural test that cannot see its
subject is worse than no test, because it reports success.

**One depth scale, not two.** Slot 1 read `seg[6] / 127`, slot 2 read
`_k2_depth_cents(seg[9]) / 10800` — two scales for the same model field
depending on which slot a program happened to use. `seg[6]` carries the SAME
taper as `seg[9]`, exact on every measured page (62→3400ct, 46→1800, 42→1400,
17→45), so the `/127` form was reading a cents-scaled byte as a fraction. Both
slots now go through `_k2_depth_cents` normalised on 10800. **This also changes
`filter_env_amount`**, which had the same fault and is populated on ~15% of
voices.

That last one is the change to watch, and it is NOT confirmed. Across 827
ENV2→filter routings in a 40-bank sample the depth moves by **−0.114 on
average (mean 0.776 → 0.663), never upward: 750 shallower, 77 unchanged, 0
deeper**, worst case −0.287. So every KRZ program with a filter envelope
converts with a less pronounced sweep than it did yesterday. The reasoning says
this is a correction — the old `/127` reading has no basis and the cents taper
is measured against the machine's own pages — but the argument for it is
arithmetic, whereas the velocity fix that preceded it was settled by +25.3 dB on
hardware. A one-directional shift across nearly the whole corpus deserves the
same standard. **Play a KRZ-sourced filter-envelope program before this ships.**

**What is still discarded, and why it is not a parser question.** Full corpus,
201 banks, 15451 filter F1 slots, 14134 non-OFF routings: **4461 (31.6%) are
decoded correctly and dropped** for want of a model field.

| source | count | note |
|---|---:|---|
| `ON` | 1235 | constant-true — a STATIC corner offset |
| `MWheel` | 710 | performance controller |
| `Breath` | 549 | performance controller |
| `MPress` | 546 | performance controller |
| `Data` | 463 | performance controller |
| `PWheel` | 331 | performance controller |
| `ASR1` / `ENV3` | 258 | second envelope family |
| tail | 369 | FUN1-4, RandV1, KeyNum, unidentified 8/9/37/97/105/106/126 |

**`ON` should be split off from the rest.** It is always true, so its depth is
not modulation at all — it is a fixed offset applied to the filter corner, and
it folds into `filter_cutoff` with no new model field and no target-side
support. 1235 routings, 8.7% of the total, currently converting as an un-shifted
filter. That is a bounded, checkable change of exactly the shape already
validated twice here.

The performance controllers are a different problem: they need a real-time
modulation concept `VoiceLayer` does not have, and most output targets cannot
express one either. Deliberately left open rather than answered by inventing
four fields — the count is recorded so the decision can be sized.

**Still deliberately unwired:** the algorithm byte (a legality check for RE
work, not a parameter), and `DptCtl`/`MinDpt` — MinDpt and MaxDpt are a *pair*
describing a depth RANGE, and a model carrying one scalar depth has nowhere
honest to put them.


Three silent defects in `parsers/krz_parser.py`, all found in one evening by
chasing a single symptom: converted cymbals were inaudible on an S3000XL.

**1. An unknown block type defaulted to a bandpass.** `_K2_FILTER_TO_XPM.get(b0,
3)` turned any unrecognised `seg[0]` into a 2-pole bandpass with `seg[1]` as its
cutoff — **10.2% of F1 slots across 80 banks**. Not a dropped parameter, an
invented one. It never failed loudly because plain lowpass (code 2) is 85% of the
corpus and a fabricated bandpass sounds plausible. Now refuses and collects the
code.

**2. Non-filter blocks had their first byte read as a cutoff.** An F1 slot holds
any DSP block, and the unit follows the block: cents on frequency, semitones on
pitch, percent on width, dB on amplitude, a multiplier on the shaper. Verified on
the machine — `AMP(GAIN)` byte 56 reads `56dB`, `EVN(2P SHAPER)` byte −18 reads
`−18dB`, both 1:1 and neither in cents.

**3. The second modulation source was never read.** `seg[5]`/`seg[6]` are
Src1/Depth; `seg[10]`/`seg[9]` are Src2/MaxDpt and were ignored. One bank routes
everything through Src2 — Src1 OFF on all 21 programs — so a 196 Hz corner swept
open **nine octaves** by attack velocity converted as a static corner. That was
the audible bug.

### Field map, confirmed against the machine's display

```
seg[0] block type   seg[1] Coarse    seg[5] Src1     seg[6] Depth
seg[7] DptCtl       seg[8] MinDpt    seg[9] MaxDpt   seg[10] Src2
```

Algorithm number: **tag `0x40`, offset 29** — found by intersecting 15 programs
whose algorithm was read off the display, then validated on **1355 programs,
100%**. It gives a legality check: a decode producing a function the program's
algorithm cannot hold is wrong.

Depth scale for frequency blocks: `100 × (byte − 28)` over the linear middle
(floor 33), a 400-per-step tail at 125–127, compression toward zero below.
Negatives mirror on magnitude — that branch was an untested assumption until two
signed file values confirmed it.

`seg[0]` is a **global** namespace, not a per-algorithm index: algorithm 1 carries
codes 12 and 14, both outside its eight-option range, both on its legal list.

### What was NOT concluded, deliberately

Codes 8, 9 and 13 cluster on the algorithms that offer filters, and algorithm 2's
F1 is a lowpass — so "lowpass variants" was the obvious reading. They are
**PARA BASS, PARA TREBLE and PARAMETRIC EQ**. The clustering was evidence about
which algorithms admit these functions and said nothing about what they are.
F1 has no fixed chain position either: it is the first control input after pitch,
so it is a filter on algorithm 2 and a pitch function on 9 and 28.

### Validated against the machine, 574 program-x-layer rows

k2kremote dumped what the K2000's editor actually renders for every layer of 255
resident programs; `tests/re_banks/krz_machine_diff.py` joins that to our file
bytes and checks all three source slots, MaxDpt, MinDpt and the algorithm.
**581 joined rows, 581 agreeing, zero disagreements — every field, every layer:**

```
layer coverage   1:255  2:184  3:76  4:33  5:12  6:9  7:4  8:2  9-14:1 each
                 all complete, matching the device's own per-layer counts exactly

field coverage   algorithm 581/581   Src1 581/581   Src2 581/581   DptCtl 581/581
                 MaxDpt    417/581   MinDpt 417/581   <- FRQ slots only, by design
```

**The depth fields remain validated on a subset**, because they are only compared
on frequency slots — the unit differs per function type (cents on FRQ, semitones
on PCH, percent on WID, dB on AMP/EVN, a multiplier on AMT). Correct behaviour,
stated rather than left implicit, because the tool now reports coverage alongside
agreement.

**Getting there took two dumps and three bugs, none found by its own author.**
The first pass read the F1 page believing it was the ALG page, so the algorithm
was null on 322 of 577 rows — every layer but the first — and our diff *skipped*
nulls, so that column passed **by not running**. The second pass sized a soft-key
retry to four presses against a six-page cycle: fine for layers 1–2, 100% failure
at layer 3, silently taking layers 4–7 with it. And our own coverage counter,
built to catch a check that never ran, was blind to a row that never *arrived*
until layer coverage was added.

Same lesson each time: **a fix can carry a narrower version of the problem it
fixes**, and the narrowness is invisible from inside the fix.

That matters because every field had been verified on **layer 1 only**, and layer
1 is demonstrably unrepresentative: code 2 (plain lowpass) is 67% of layer-1 slots
against 89% of later ones, and the modulation fields are populated 50–60% of the
time in layer 1 against 12–16% after it. One program carries three different
functions across four layers.

Getting there took four rounds, and **every disagreement was a table gap rather
than a map error** — nine control-source codes and six depth nodes the machine
supplied by disagreeing with us. That is what a correct map looks like when it
meets new material.

One program is **excluded, not resolved**: bank C carries two different programs
both named `*Soft Trumpet` (ids 405 and 475, 2 layers/2P LOPASS and 1 layer/DBL
NOTCH). The K2000 enforces no name uniqueness, so a `(name, layer)` dict silently
keeps the last — exactly the collapse s3ked warned about and this tool did anyway
until three "disagreements" turned out to be one program overwriting another.

`(name, layer)` is therefore **not a valid join key**; the tool now joins on
`(id, layer)`, which resolves both programs instead of dropping either.

`position = id − bank_base`, **zero-based**, verified three ways: bank D's
programs are self-numbering (`ATMOSFEAR 00`…`50`) and 51 of 51 agree; our own
first-object identification of another bank matches at 300/301; and diffing the
machine's id sequence against the file's type-36 order gives **255 programs, 0
mismatches** across all four banks.

**It holds only because every load went into an EMPTY id range.** Append places
objects at the next free id, so loading into a partly-occupied range makes ids
skip around the existing objects and `id − base` silently stops meaning position.
Nothing announces that.

**Still open:** 4 codes (20, 23, 30, 31 now identified; 61 remains — 0.7% of
segments) refuse rather than decode. `0x51`'s byte 0 is `0` in 606 of 627 lowpass programs while the F2
handler only reads resonance when it sees 16, so **resonance is dropped on ~6% of
lowpass programs**. Not fixed: reading `0x51[1]` as resonance because it sits in
the right place is the same move that produced defect 1.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
