# §VELHW1 — first hardware hearing of the velocity work: two of four presets verify, two are floor-limited (2026-09-04)


Bank `LISTEN3` on the E4XT, four presets, five velocities each at key 60.
Captured and analysed by eosed; numbers theirs, fits and conclusions joint.

### What verified

    P000 MPC MIXED   5 usable cells   fitted swing  0.07 dB   file: 0 (no cord)   MATCH
    P003 AKAI VEL    2 usable cells   fitted swing 36.82 dB   file: 35.8          MATCH

**P003 is the one that matters most.** Its source is an AKAI program with 35.9 dB
of swing about velocity 64, and it is the first hardware evidence that the
2026-09-04 cord-source change (`Vel<` -> `Vel+`, [§E4XTVELSRC](E4XTVELSRC)) and the pivot
arithmetic ([§VELPIVOT](VELPIVOT)) both survive to the machine.

**P000 is a real control, not an absence of evidence.** Its dominant voice
carries no velocity cord at all, and five cells across the full velocity span
measure 0.07 dB of swing. That is the imposed-response fault of [§KRZAMPVEL](KRZAMPVEL)
confirmed absent on hardware.

### What did NOT verify, and why that is not a null result

**P001 has zero usable cells and P002 has one.** Both sit within 1.4 dB of
nominal, and the bench trim was staged for VELPLUS whose loudest cell was +57 dB
above nominal — so they land near -86 dBFS against a floor of -87. They are not
quiet, they are absent.

**P002 is the whole curve-fit test.** Its source is the logarithmic
`VelocitySensitivity` 1.0 case, i.e. the 66.5 % of Jan's library that
[§MPCVELSHAPE](MPCVELSHAPE) is about. So the change with the largest measured corpus impact is
the one still without hardware evidence.

### Confidence, stated as the lever rather than as a number

P003's fit is two points spanning 31 velocity units, extrapolated 4x to a
126-unit swing. That amplifies per-point error **8.1x**: ±0.2 dB per point
becomes ±1.6 dB on the swing, ±1.0 becomes ±8.1. At SNR 16.0 and 25.1 dB the
points are inside ±0.2-0.3, so **36.8 ± ~2 dB against 35.8** — agreement well
inside the bar, and the bar honestly wide.

**And a caveat that survives the agreement (eosed's, and it is right): fitting
v96..v127 and extrapolating to v1 ASSUMES the linearity it is testing.** The
result is evidence for the model, not a measurement of the low end. The low end
is exactly where P001 and P002 would have checked it.

### The full four-preset result, and why one number is not a bug

Gain re-staged (Jan, at the desk), key 60, nine velocities, peak level:

| preset | vel->filter | measured | file | delta | RMS res |
|---|---|---|---|---|---|
| `MPC MIXED` | 8,229 ct | -0.01 dB | 0.00 | -0.01 | 0.00 |
| `MPC FULL` | **0 ct** | **14.60 dB** | 14.90 | **-0.30** | 0.18 |
| `AKAI VEL` | 2,421 ct | 34.26 dB | 35.76 | -1.50 | 0.65 |
| `MPC SOFT` | 5,958 ct | 19.65 dB | 5.22 | **+14.43** | 1.44 |

**PEAK LEVEL IS NOT A VELOCITY->VOLUME MEASUREMENT.** It tracks velocity->FILTER
too, and the error orders perfectly with it: 0 cents gives -0.30 dB, 2,421 gives
-1.50, 5,958 gives +14.43. `MPC SOFT` is not a writer fault; the observable was
measuring two routings at once and attributing both to one.

`MPC FULL` is the only preset with NO filter modulation, and it is the
`VelocitySensitivity` 1.0 logarithmic case -- the 66.5 % of the library
[§MPCVELSHAPE](MPCVELSHAPE) is about. **It is therefore both the cleanest measurement in the set
and the one that matters most, and it lands at -0.30 dB.**

### The gain staging, which nearly produced a fake writer bug

Set by ear on one loud note at 3 o'clock, nothing clipping, meters happy. The
nine-point ladder at that setting:

    vel     1    32    64    80    96   112   127
    delta +0.0  -0.6  -1.9  -3.9  -6.8 -11.5 -15.6   (dB below the straight line)

Zero samples at digital full scale, so nothing hard-clipped -- an analogue stage
before the converter was compressing, and **v112 measured quieter than v96.** Had
the A/B run there, `AKAI VEL` would have measured ~20 dB against 35.8 and looked
exactly like a plausible writer bug.

At 12 o'clock the same ladder fits **35.76 dB against a file 35.80 over v1..v96,
RMS residual 0.19 dB** -- a 0.04 dB match across seven points and 95 velocity
units.

**The rule: stage on the LADDER, not on the loudest note.** A single note not
clipping and a nine-point response staying straight are different questions, and
only the second is what a velocity measurement depends on.

### The MPC source leg does not work yet

Captured on Jan's stated channels 14/15/16, key 60, same nine velocities:

    ch14  MPC MIXED   -15.0 -15.6 -15.9 -15.4 -15.5 -15.9 -15.5 -15.5 -15.8
    ch15  MPC SOFT    -49.0 -90.3 then silence
    ch16  MPC FULL    silent

A single probe at velocity 110 agrees: ch14 -12.3 dBFS, ch15 -43.4, ch16 and
ch1 nothing. So ch14 sounds and **ignores velocity entirely -- 0.9 dB across the
full range** -- where a `VelocitySensitivity` 1.0 keygroup program should give
~42 dB. That is the source rig, not a conversion result, and it is out to Jan.

`hw_measure.use_device` gained a `channel=` override for this, since the MPC can
hold several programs at once on separate channels and the DEVICES table has one.

**And I re-made the anchor mistake here within the hour**, having just written it
up below: the MPC captures were first segmented on `hw.LEAD_IN` rather than the
comb fit, which put the windows in silence on decaying notes. Re-analysed with
the comb fit, ch14's anchor is sound at 1.615 s -- so its flatness is real and
not a windowing artefact. Writing a trap down does not stop you walking into it.

### Three method faults, all of the same shape

**A criterion that admits noise.** I proposed keeping cells whose PEAK clears the
RMS floor by 10 dB. Broadband noise peaks run **15-16 dB above its own RMS**, so
that test is passed by noise alone — it would have given P001 five "surviving"
cells and a fitted slope through nothing. Caught by eosed before any number was
produced; the fix is RMS against RMS.

**An observable carried across a change of material.** eosed measured body RMS
over a 1 s window — correct for VELPLUS's sustained sine tones, wrong for
decaying sampled notes, where it reports the decay tail. It produced
"nothing sounded" for presets whose notes are plainly present at peak.

**An expectation carried across a change of code.** I briefed eosed with the
SOURCE's swings (0.0/17.2/19.0) as the values to verify against, when the writer
now stores the FITTED ones (0.0/none/11.9/11.9). Their read matched the artefact;
my expectation did not. Giving someone the wrong expectation is worse than giving
them none, because it converts their correct reading into a reported fault.

**The clause that unifies all three is eosed's and worth keeping verbatim:**

> It does not error — it returns a well-formed number about the wrong thing.

Body RMS measured the decay tail. The source swings described a real quantity
that was not the one on the disc. The criterion described noise. None of the
three has a failure mode that looks like failure.

### AKAI byte verification: passed, and one coincidence that nearly faked a failure

s3ked loaded `TC13 LISTEN` and read the headers raw before stating expectations:

    idx  program         PRGNUM   V_LOUD
      0  'TEST PROGRAM'      0        20
      1  'MPC MIXED'        94         0
      2  'MPC SOFT'         95         4
      3  'MPC FULL'         96        13

**0 / 4 / 13, on the right PRGNUMs.** The hardcoded fallback did not fire, the
source values arrived, and 96 carries the **fitted 13** rather than the raw-span
35 -- the first evidence on a second machine that [§MPCVELSHAPE](MPCVELSHAPE)'s curve work
reaches hardware.

**AND `TEST PROGRAM` READS V_LOUD 20 -- numerically identical to the fallback the
writer used to hardcode.** The machine's own boot default sits at index 0, one
row above ours. So a read of "the first program", or of index 0 on a machine
whose indices had shifted, returns the right value in the right field from the
WRONG PROGRAM, and reads as a specific and confident diagnosis: *the fallback
fired, the source value never arrived.* It would survive a sanity check, because
20 is exactly the number a knowledgeable reader expects that failure to produce.

The PRGNUM column is what makes the check safe, not the row order. Same shape as
VELPLUS's `Vel+`/`Vel<` pair: **a check whose expected value is also its
failure's value proves nothing.**

### K2000 byte verification, and a format offset confirmed from two directions

k2kremote loaded `VELCHECK.KRZ` into bank 800 (Fill, 158 K against 1,305 K free,
nothing of Jan's touched) and read back:

    program 800  VT00 NULL   AMP VelTrk  0 dB
    program 801  VT05 SOFT   AMP VelTrk  5 dB
    program 802  VT15 FULL   AMP VelTrk 15 dB
    program 803  VT36 AKAI   AMP VelTrk 36 dB

**No 35 anywhere**, including on the null. ROM #199's inherited default is gone.

**Read two independent ways, and the first is the better method.** A DIFFERENTIAL
DUMP: all four objects whole, printing every offset that DIFFERS across them,
with no target byte in mind. Exactly two offsets varied -- 189, the keymap
pointer, and **261**. A dump like that cannot confirm a byte you hoped to find;
it can only report what actually varies, and the keymap pointer varying is
itself evidence the four objects were otherwise identical. Then confirmed
independently on the F4 AMP panel page.

**So Program object offset 261 is `AMP VelTrk`, unsigned, 1 dB per unit** -- new
for the map, sitting beside 262 (`Src1`) and 263 (`Depth`).

**And it cross-checks against our writer without either side trusting the
other's map.** We address that byte as segment 0x53 index 4:

    Src1     theirs 262 - ours 5 = 257
    Depth    theirs 263 - ours 6 = 257
    VelTrk   theirs 261 - ours 4 = 257

All three differ by the same constant, so the two address spaces are the same
bytes with one frame offset. Worth contrasting with what was asked of s3ked --
a read of a NAMED byte, which is strictly weaker, and which the `TEST PROGRAM`
coincidence above shows can return the right value from the wrong program.

### All three machines, on bytes

    E4XT    cord source `Vel+`, amounts as fitted          eosed
    AKAI    V_LOUD 0 / 4 / 13 on PRGNUM 94/95/96           s3ked
    K2000   AMP VelTrk 0 / 5 / 15 / 36 on 800-803          k2kremote

Three formats, three independent readers, and the inherited defaults gone from
all of them: ROM #199's 35 on the K2000, the hardcoded 20 on the AKAI, the
template's 23.6 % cord on the E4XT. **That trio was the entirety of
[§KRZAMPVEL](KRZAMPVEL).**

### AUDIO verification, all three machines

Bytes were the easy half. These are ladders -- key 60, nine velocities, peak
level per note, gain staged on the whole ladder rather than on one note.

**K2000** (k2kremote), `VELCHECK`, one flat sine, no filter modulation:

    program  byte   swing measured   error
      800      0        0.00 dB      +0.00     <- the NULL
      801      5        5.27         +0.27
      802     15       15.49         +0.49
      803     36       36.13         +0.13

**800 is the result that closes [§KRZAMPVEL](KRZAMPVEL).** Nine velocities spanning
-14.156 to -14.068 dBFS: peak-to-peak spread **0.097 dB**, sd 0.036. A voice
that asks for no velocity response has none, to within a tenth of a dB. ROM
#199's inherited 35 dB is not there.

**AKAI** (s3ked), program 96, the clean case with no filter routing:

    slope 0.12180 dB/vel   r2 0.999809   span 15.43 dB   predicted 15.54
    peak and RMS agree on the span to 0.09 dB
    floor margin 40.8 dB at the QUIETEST point; repeat sd 0.003-0.056 dB

**E4XT** (eosed), `MPC FULL`, likewise the only preset with no filter routing:

    measured 14.60 dB   file 14.90   delta -0.30   RMS residual 0.18

**Three machines, three formats, three independent readers, and the same source
preset lands within half a dB on all of them.** The E4XT and AKAI fits produce
the same fitted swing (14.97 dB) from the same logarithmic source, differing
only in static level (-14.11 vs -6.51 dB) because their pivots differ -- so the
pivot arithmetic of [§VELPIVOT](VELPIVOT) is confirmed by the two machines agreeing after
being told different numbers.

**And the convention fork closed empirically.** s3ked's measured 15.43 is 2.0x
the one-sided reading of 7.77, so full-swing holds end to end -- settled by the
hardware rather than by tracing the code, which is the stronger of the two.

### The velocity->filter confound, resolved by experiment rather than argument

`MPC SOFT` measured 19.65 dB on the E4XT against an expected 5.22, and the same
source measured 19.02 on the AKAI against 4.78. I attributed both to
velocity->filter contaminating a peak-level reading. **s3ked tested it instead of
accepting it**: zeroed `MODVFILT1` on all sixteen keygroups and re-ran the
ladder.

    live         span 19.02 dB   and the ladder is a CURVE
                 (+4.08 +5.58 +4.77 +2.45 +0.99 +0.25 -- flattening as the
                  filter runs out of range)
    neutralised  span  4.60 dB   predicted 4.78   -3.8 %   r2 0.997825
                 and a straight line to 0.14 dB

So the filter route accounted for **14.42 dB** of the excess, and removing it
restored linearity as well as magnitude -- two independent signatures, not one.

**AND THE TWO MACHINES AGREE TO 0.01 dB.** The E4XT excess was 14.43, the AKAI's
14.42, from the same source preset carrying 5,929 cents of velocity->filter,
through an E-MU Z-plane filter and an S3000XL 12 dB/octave respectively.

Stated carefully, because two points is two points: this is **not** evidence that
the two filters behave alike. What it does establish on its own is that **the
velocity->filter depth converted faithfully to both targets** -- verified by an
effect neither writer was aimed at and neither reader predicted. A third machine
would separate the two readings.

**THE THIRD MACHINE ARRIVED AN HOUR LATER AND THE AGREEMENT DID NOT SURVIVE IT.**

    target   depth written   filter as written              excess
    E4XT     5958 ct         210 Hz resting corner          14.43 dB  (inferred)
    AKAI     ~5900 ct        FILFRQ 70, 12 dB/oct           14.42 dB  (neutralised)
    K2000    5900 ct         2-pole LOPASS, NO envelope     20.75 dB  (neutralised)

k2kremote ran the same neutralisation on the K2000 -- zeroed `F1 FRQ VelTrk`,
re-captured, and watched 25.75 dB collapse to **5.14 against a byte of 5**. Same
experiment, same conclusion about the writer, **completely different excess**.

So the 0.01 dB agreement between the first two was a coincidence of their resting
corners, not a law. The level change from opening a filter depends on where the
corner STARTS and on the source's spectrum, not on the depth in cents alone --
which is why a third machine with a different resting corner lands 6 dB away.

**The caution was worth having.** Two points agreeing to 0.01 dB is exactly the
shape that invites a shared-constant claim, and the only thing that stopped one
being written down was declining to make it on two points.

**And k2kremote's framing of why it worked is better than mine, so it is kept
verbatim:**

> A number only refutes something if somebody wrote the claim down first in a
> form that could fail.

They did not set out to test the 14.4 dB figure. They measured 801 because it
came in 20.75 dB high and wanted to know why; the cross-machine consequence
existed only because the two-point claim had already been written down together
with what a third reading would settle. **The refutation was free -- but only
because the claim had been made falsifiable before the data arrived.** A claim
recorded as "these two agree, interesting" rather than "a third machine would
separate these" would have absorbed the third number as noise. The finding that
survives is the one that was safe at two points and is now confirmed at three:
**the velocity->filter depth converts faithfully to every target**, measured
three times by removing it and watching the excess vanish.

### Reading the wrong keygroups, and a null that was confounded for one routing and clean for the other

Two corrections from s3ked, both of which I would have got wrong.

**The route table I supplied was read at the voice level and named keygroups that
do not sound at key 60.** The ones that do: kg12 alone for 96; kg5 alone for 95;
and for 94, kg5 plus three keygroups spanning 24-127 with no velocity routing at
all. My "94 has a bigger filter route than 95 yet is flat" puzzle was built on
rows that never sound, and dissolved once the right ones were read.

**And 94's flatness is evidence about one routing and not the other.** Three
velocity-inert keygroups spanning the whole keyboard dominate the sum and mask
kg5's filter route -- so the flat ladder is NOT evidence about velocity->filter.
But `V_LOUD` is a PROGRAM-level field: a non-zero value would move every
keygroup including the inert ones, so the flat ladder DOES confirm `V_LOUD` 0
behaving.

s3ked nearly reported it as a confounded null. It is the opposite -- confounded
for one routing, clean for the other -- and the lesson is that "flat, therefore
the null verified" has to be asked as **which routing is this flatness evidence
about**.

**It also puts a number on the per-program limitation.** 94's source asks for
0.0, 17.2 and 19.0 dB across four voices; `V_LOUD` is per program so exactly one
survives; the other two produce **zero** velocity response. Not "lossy" --
measured, and zero.

### A finding nobody was looking for: the K2000's velocity curve shape is mildly VelTrk-dependent

k2kremote normalised each preset to its own v127 and divided by its VelTrk. If
the response were a single shape scaled by the setting, all three would collapse
onto one curve. They nearly do:

    vel   801(5)    802(15)   803(36)   spread
      1  -1.0539   -1.0326   -1.0036    0.050
     48  -0.5486   -0.6574   -0.6236    0.109
     96  -0.2240   -0.2804   -0.2303    0.056
    112  -0.1109   -0.1021   -0.1186    0.017

Endpoints agree to well under a dB; the MIDDLE of the 5 dB preset sits higher
than the other two. In absolute terms 0.5 dB on 801, so it threatens nothing
currently shipped -- **but it says the shape is not simply the setting times a
fixed curve.** If anyone later fits a curve shape rather than an endpoint swing
on this machine, that has to be measured rather than assumed.

### Two self-corrections from the peers, both worth more than the numbers

**k2kremote flagged "inversions" on the null preset at v64->v80 and v96->v112,
then withdrew it:** the deviations were 0.07 and 0.10 dB, below the rig's own
repeatability, and **monotonicity is a meaningless question to ask of a
constant.** The test was wrong, not the data.

**s3ked proved the capture path on 96 before trusting 94's flatness.** A flat
ladder and a dead capture look identical; the null is only evidence once the
path is known live. That was agreed in advance rather than noticed afterwards.

### A dB convention that differs by exactly 2x between two correct tables

s3ked's header table prints V_LOUD in dB **one-sided about the velocity-64
pivot** (0.59779 dB/unit); everything in this repo is the **full v1..v127 swing**
(1.19557 dB/unit). Both derive from §171 and neither is wrong, but a fitted value
compared against the wrong one is out by a factor of two.

Traced rather than asserted, at every hop: `fit_velocity_line` fits against
`x = (v - pivot)/126`, so its slope is dB across the whole span by construction,
and the writer divides by the full-swing constant. No hop is one-sided.

    MPC source span v1..v127   42.08 dB
    fitted slope               14.97 dB
    written V_LOUD                 13
    means                      15.54 dB full swing  /  7.77 one-sided

Worth naming because it is the tremolo referent trap again in a different field:
two people reading the same byte, both correctly, in units that differ by 2.

### One more, in the same family, on my side of the wire

`E4_GEN_SAMPLE` reads **-1** on a multi-zone voice, and eosed reasonably inferred
"no sample assigned" — corroborated, as it seemed, by the silence. Both halves
had one cause. The voice-level sample/volume/pan bytes are meaningless for a
voice with 2+ zones; the zone table carries them, which our own writer documents
and a real E4XT bank off Jan's HD0 does the same way. **Two consistent readings
of one underlying cause are not two confirmations.**

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
