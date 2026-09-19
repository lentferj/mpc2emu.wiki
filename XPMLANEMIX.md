# §XPMLANEMIX — a sparse layer shifts every later layer into the wrong voice


**ROOT CAUSE of [§KRZWRONGSAMPLE](KRZWRONGSAMPLE), found 2026-09-05. It is in the XPM PARSER, not
in the KRZ writer, and it therefore affects E4B and AKAI output too.**

### What the source actually contains

In the affected program each `<Instrument>` is a key range holding
**Layer 1 = the pitched multisample member** and **Layer 2 = a noise texture**.
Except the first:

    Instrument 1  keys 16-23   Layer 2 only   'Oscillator-Noise White'
    Instrument 2  keys  0-28   Layer 1 '...bass-026 D0'  + Layer 2 noise
    Instrument 3  keys 29-33   Layer 1 '...bass-031 G0'  + Layer 2 noise
    ...

**Instrument 1 has no Layer 1.** That single omission is the trigger.

### What the parser does with it

`parsers/xpm_parser.py:2085` allocates zones to voices by **first fit**: a zone
goes into the first lane whose parameter signature matches and whose existing
zones it does not overlap in key. Layer NUMBER is not part of the decision.

Walking the real file:

    noise@16-23   -> lane 0 is empty                        -> lane 0
    026@0-28      -> overlaps lane 0's noise@16-23          -> lane 1
    noise@0-28    -> overlaps lane 0 and lane 1             -> lane 2
    031@29-33     -> no overlap with lane 0                 -> lane 0
    noise@29-33   -> overlaps lane 0; clear of lane 1       -> lane 1
    036@34-38     -> lane 0 ... and so on

Producing exactly what the model holds:

    voice 0:  noise@16-23, 031, 036, 041, 046, 051, 056, 061, 066, 071
    voice 1:  026@0-28, noise, noise, noise, ... (nine of them)
    voice 2:  noise@0-28

**The pitched ladder is missing its lowest member, which has been exiled to
voice 1, and a noise sample is sitting in the ladder in its place.** The KRZ
writer's `_coverage_remap_voices` then faithfully lays voice 0's zones out by
root — noise included — which is how a noise sample reaches the middle of a
bass multisample and plays 30 dB down ([§KRZWRONGSAMPLE](KRZWRONGSAMPLE), +29.96 dB recovered on
hardware by repointing it).

### This is not an off-by-one; the allocator is doing what it was written to do

First-fit lane packing is correct for its original purpose — stacked MPC layers
that must become parallel voices. **What it lacks is any notion that Layer 1 and
Layer 2 are different ROLES.** With every instrument carrying both layers, first
fit happens to put all Layer 1s in lane 0 and all Layer 2s in lane 1, and the
bug is invisible. **One instrument missing Layer 1 breaks the coincidence, and
everything after it is off by one lane.**

### Consequences beyond the K2000

**The defect is in the parsed model, so every writer inherits it.** Channel 7
scored 0.814 on E4XT and 0.776 on AKAI — the lowest of the melodic set on both —
which is consistent with the same mixed ladder, though **that link is not yet
verified**: check the E4B and AKAI output for this program before claiming it.

### The fix, and the corpus run that corrected it

**Implemented as a PREFERENCE, not as lane identity — and the difference was
found by the corpus, not by reasoning.**

**First attempt: make the source layer number part of the lane key.** It fixed
the target file. Measured against 1124 MPC XPMs it also broke two:

    a string program    4 -> 7 voices
    the ch10 lead program     2 -> 8 voices

Both are programs whose zones form a proper **root x velocity map inside ONE
voice** — velocity bands do not overlap, so first fit had packed them together,
**correctly**. Hard-splitting by layer turned one voice into four parallel ones:
quadruple polyphony on the E4XT, and past the K2000's 3-layer limit, where it
would have been thinned and lost content. **A fix for a rare bug would have
degraded common material.**

**Second attempt, shipped: two-pass lane selection.** Prefer a lane of the same
source layer; if none fits, fall back to any compatible lane exactly as before;
only then open a new lane. The preference alone is enough — a zone joins its own
layer's lane when one exists, so a sparse layer no longer displaces later
layers, while zones that legitimately share a lane still do.

### Corpus result (1124 MPC XPMs, XML-verified — 16 of 1140 `.xpm` files on
this disk are X11 pixmaps and were excluded)

    parse errors        373 -> 373      no new failures
    total voices       1805 -> 1805     +0
    zone SET changed              0     nothing gained or lost, anywhere
    voice COUNT changed           0
    presets regrouped             2

**Only two presets change, and both improve:**

    the ch7 bass program   noise and pitched ladder separated (the bug)
    a vintage drum kit      117 kick zones into one coherent voice, instead of
                          113 mixed with cymbals/snares plus 5 stranded

**Four of 1124 files contain the trigger** (an instrument whose layer 1 is empty
while a higher layer is filled): `another lead program`, `a bells program`,
`a vintage drum kit`, `the ch7 bass program`. **Two of the four are
unaffected** — first fit happened to place them correctly anyway, because their
sparse layer did not overlap anything that mattered. The trigger is necessary,
not sufficient.

### End-to-end verification through the shipping CLI

`Vintage-Kit-PSC` converted to KRZ with `convert.py` under both parsers (the
target file's own samples are no longer on this disk, so the trigger file used
for this was the other one that changes):

    OLD  v0 112 zones (101 kick + 11 other)   v1   5 kick   v2 4 other
    NEW  v0  12 zones (  1 kick + 11 other)   v1 105 kick   v2 4 other

Same preset count, same voice count, **same 121 zones total** — the grouping
changed and nothing was lost. The two banks are byte-different and the same
size.

### Still not verified

**That E4B and AKAI output for the affected program improves.** The claim that
channel 7's 0.814 (E4XT) and 0.776 (AKAI) share this cause remains
unconfirmed — those samples are no longer on disk, so it needs the source
material back before it can be checked.

Do not fix this in `krz_writer`: the writer is correct on the data it is
handed.


---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
