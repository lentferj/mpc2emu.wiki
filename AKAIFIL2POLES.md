# §AKAIFIL2POLES — filter 2 IS 2-pole, with a very wide knee (2026-09-09)


**Status: RESOLVED the same day it was raised, from captures already taken.
No model change: `Low 4` for the pair is correct.**

### The claim, and why it was wrong

The first hardware test of the filter-2 path measured the cascade at **−20.0
dB/oct** between 2 and 3 kHz where an ideal 4-pole gives −23.4, while filter 1
alone measured −12.3 against an ideal −11.9. Subtracting put the whole deficit
on filter 2 — 7.7 dB/oct where a second 2-pole should give 12 — and two earlier
observations agreed: s3ked's filter-2-alone −6.8 dB/oct at 678 Hz, and their HP
profile rising only ~17 dB, which they had flagged unprompted.

**Three observations, three modes, one direction. The inference was that filter
2 is 1-pole. It is not.**

```
              filter 2 alone, 678 Hz corner        1-pole   2-pole
   1400 Hz          -5.9 dB/oct                      4.9     11.4
   2000             -7.7                             5.4     11.8
   3000             -9.2                             5.7     12.0
   4000            -10.3                             5.8     12.0
   6000            -10.6                             5.9     12.0
```

**A 1-pole asymptotes at 6 dB/oct and can never exceed it.** Filter 2 passes 6
by 1.4 kHz and is still climbing at 10.6 three octaves above its corner.

### What is actually different: knee width

| | within 1 dB of the 12 dB/oct asymptote |
|---|---|
| filter 1 | by **1.0 octave** above its corner |
| filter 2 | **not by 3.1 octaves** — still 1.4 dB short at 6 kHz |

That one fact explains all three observations with no pole-count change.
Candidate mechanism, **untested**: two staggered real poles rather than a
complex-conjugate pair, which gives exactly this extended −6 dB/oct region
before −12 takes over; filter 1's tight knee suggests poles close together.
Distinguishing it needs a corner low enough that both poles sit well inside the
measurable band.

### THE LESSON, and it is about the word "independent"

**Three observations that share a regime are not three independent
observations.** All three were taken inside filter 2's transition band. Each had
an available excuse individually — transition band, normalisation window, noise
floor — and dismissing those excuses one at a time felt like corroboration.
It was not: **they were one wide knee measured three times**, and the excuse I
kept dismissing was the correct explanation.

The tell was available: every one of the three sat within about three octaves of
its corner, and nobody had established where filter 2's asymptote actually
begins. **The question "are these measurements in the same regime?" would have
dissolved the whole thing** — and it costs one line, like naming the quantity
before comparing two numbers (§193).

**The subtraction itself was sound.** It derived 7.7 dB/oct at x = 2.47 where
direct measurement gives 7.7 at x = 2.95 and ~6.8 interpolated to x = 2.47. The
method was right, the arithmetic was right, and the conclusion drawn from it was
wrong — which is the same shape as every other failure in this file.

### The gate result that prompted it still stands

Group A passed: programs 41 and 42 diverge to **16.9 dB by 6 kHz**, and 42's
corner measures **786 Hz against a nominal 800 (0.98x)** where the falsifier
"systematically low by ~16%" would have put it near 672. The cascade lift is
applied in the right direction in the emitted file.

**The stated criterion nonetheless FAILED** — *"differ by more than 6 dB at 2
kHz"*, measured 3.75 — and it is recorded as a fail rather than reinterpreted.
**It was a guess**: no expected value was computed when it was written. An ideal
model gives 9.6 dB, so 6 was plausible, but **an underived criterion cannot
diagnose its own miss.** 3.75 against 6 said nothing until the 9.6 was computed,
at which point the deficit localised to one section immediately.

### Groups B and D — the cascade lift holds; the corner figures do not

**B and D, corner against what the writer predicted.** The low-corner rows are
**RETRACTED** — see below.

```
  prog  nominal   our pair   measured   meas/ours   status
   43      200       207.2      204.4     0.987     RETRACTED (passband-sensitive)
   51      250       257.5      265.0     1.029     RETRACTED
   50      250       246.3      265.0       --      RETRACTED
   44      800       820.7      789.6     0.962     stable to 0.5%
   45     3000      2942.3     2804.4     0.953     stable to 0.5%
```

**Why the low corners are unusable, and it is the source, not the filter**
(s3ked, 2026-09-09): the same captures analysed with two defensible passbands
give **204.4 vs 148.9 Hz for program 43 — 27% apart.** A 200–250 Hz corner
forces the passband to 90–160 Hz, only 0.4–1.1 octaves below it, so the
"passband" median already contains attenuated points, the reference is
depressed, and the −3 dB crossing walks. At 800 and 3000 Hz there is room and
the two choices agree to 0.5%.

**So the apparent drift is not under-determined, it is UNMEASURED.** Two
reliable corners is not a trend in either direction — which removes both the
three-point monotone trend and the four-point refutation of it.

**The cascade lift still passes**, because that test never needed the trend: no
corner is anywhere near 16% low, at any frequency, on any passband choice.

**D's slopes are unaffected and stand.** A slope is a difference between two
points, so the normalisation constant cancels exactly — −12.7 and −22.3 dB/oct
hold whatever the passband. **That is why the 4-pole conclusion survives while
the corner numbers do not, and it is worth knowing which kind of result a
conclusion is leaning on.**

### A refutation that got less scrutiny than the claim it refuted

[§AKAIFIL2POLES](AKAIFIL2POLES) parked *"our filter-1 law reads 5.4% high at byte 64"*, flagged
as one point. Program 50 appeared to refute it:

```
                            law     measured   law reads
  FILFRQ 64                785.2       745.0      +5.4%
  FILFRQ 48  (retracted)   246.3       265.0      -7.0%   <- opposite sign
```

**Program 50's corner is one of the retracted ones.** With either defensible
passband:

```
  FILFRQ 48  passband 90-140   238.0      +3.5%
  FILFRQ 48  passband 95-160   224.7      +9.6%
```

**Both the same sign as byte 64. The refutation is dead and the parked claim
stands** — tentatively, since byte 48 spans +3.5 to +9.6% depending on a choice
nobody has grounds to make. Status: **the filter-1 law may read ~5% high in
this range; two points agree on direction and neither is solid. Worth a proper
measurement, not a correction.**

**The lesson is not the reversal, it is which number went unchecked.** The
parked claim was labelled one-point-inconclusive and treated with suspicion.
The number that *refuted* it was taken at face value and quoted to 0.1 Hz —
and it was the weaker of the two, from a program whose corner the source cannot
resolve.

**A correction pointing at "I was wrong" feels epistemically virtuous, and that
is exactly why it bypasses verification.** Retracting the parked fact felt like
good practice, so the retraction itself was never audited. **Apply the same
scrutiny to evidence that convicts you as to evidence that acquits you** — the
direction a number points is not evidence about the number.

### Group C — all four modes render, and the mode offset is large

```
  all at FIL2FR 74, filter 1 open, nominal 800 Hz, +55..+74 dB SNR
                                              measured   / mode-0 law
  46  HP        -3 dB corner                    566 Hz      0.688 x
  47  BP        peak                           1359         1.653
  48  EQ cut    dip   (FLT2Q 20)               1359         1.653
  49  EQ boost  peak  (FLT2Q 27)               1246         1.515
```

**All four modes render: the writer's mode field works on hardware.**

**BP and EQ-cut land on the same frequency**, which is one section placing its
feature identically in two modes rather than a coincidence — and the boost arm
sitting below the cut arm is the same arm asymmetry §195 found in the `FLT2Q`
sweep, now seen from a second direction.

**The EQ offset reproduces across bytes, sessions and methods:** 1.515 at
`FIL2FR` 74 here against 1.528 at `FIL2FR` 80 in §195 — **0.8 % apart**, one
measured by rendering a file this writer emitted, the other by editing a
resident program over SysEx.

### The strongest cross-validation of the day, and nobody designed it

§195 measured the `FLT2Q` depth table by SysEx-editing a resident program. This
disc measured it by rendering a file the writer produced, at a different byte,
in a different session, from a different source:

| | §195 predicted | disc measured |
|---|---|---|
| `FLT2Q` 20 | −9.5 dB | **−9.49 dB** |
| `FLT2Q` 27 | +6.5 dB | **+6.73 dB** |
| insertion loss | 6.03 dB | 6.06 / 5.94 dB |

**Within 0.25 dB by two fully independent paths.** That is worth more than
either measurement alone, and it was a by-product — the disc was cut to test
the writer, not to re-check §195.

### The 0.594 is withdrawn, by a rule fixed in advance

s3ked's LP/HP ratio of 0.594 came from one point at `FIL2FR` 64 whose
normalisation band they flagged at the time as possibly inside the highpass
transition. The disc says **0.688**, from a purpose-built source with a control.

**The decision to prefer the disc was written into the generator before the
capture**, so it is not a preference formed after seeing which number was
nicer — and it was s3ked's own measurement they offered to give up.

### Why none of the mode factors are applied

`AKAI_FIL2FR_MODE_FACTOR` records them and `AKAI_FIL2FR_MODE_UNCALIBRATED`
quotes the one for the mode in hand, so a caller learns the size and direction
of the error. **They are not applied to the corner.**

HP, BP and EQ-cut rest on **one byte each**; only EQ-boost has two, and those
span `FIL2FR` 74–80 out of 0–99. **A ratio measured at one byte and applied
across the range is precisely the mistake this table already had to undo**, on
a five-point fit levered by a single flagged point — and today it also produced
a withdrawn 0.594 and a refutation built on a retracted corner. The correction
is cheap to earn properly: **a `FIL2FR` ladder per `FLT2MODE`**, which is now
the top bench ask, and it covers 89 % of real board use.

### The source was wrong for half its own disc, and said so in its docstring

The `FILTER2` volume reused the Schroeder complex built for the `FILFRQ` 85–98
sweep. Measured after the fact, 1/3-octave SNR:

```
   band Hz     15    22    31    44    63    90   125   250
   FLATCOMB  +9.6  +3.8 +67.3  +9.1 +67.8 +54.8 +49.5 +60.1
   noise    +58.7 +59.7 +54.9 +42.8 +63.9 +51.4 +46.2 +57.8
```

**It is a comb, and below ~125 Hz its teeth are further apart than the analysis
bands.** "Does a harmonic land in this band" predicts all eight SNR figures
correctly — **8/8** — so the +3.8 and +9.1 dB holes are gaps between harmonics,
not noise.

**That is the real cause of §198's ±30 % passband sensitivity.** The stated
reason was that a 200 Hz corner leaves no room for a passband beneath it, which
is true and which I accepted. The deeper reason is that with this source there
is almost nothing down there to normalise against at all — and a continuous
source would give a usable passband even close in.

**The source's own docstring names the regime it was built for:** *"A source for
the `FILFRQ` 85..98 sweep, where a sawtooth cannot go."* It exists to remove a
source limit at the **top** of the range. It was reused unchanged on a disc
whose lowest corners are 200 and 250 Hz.

**A tool carried outside the regime it was built for, with the regime stated in
the tool** — the same shape as the fixed-width analysis band, the 2 kHz
threshold, and the three "independent" observations all taken inside one knee.
Today's failures were almost entirely regime errors rather than arithmetic
errors, and every one of them had its limit written down somewhere nobody
re-read.

**Both sources are already on the card**, so the fix costs nothing: noise for
corners below ~300 Hz, the comb for 2 kHz and up. Below ~30 Hz neither is
adequate and nothing on the card is — a valid passband there sits at 13–35 Hz,
at the edge of what the rig is verified flat to.

### The band you choose and the threshold you choose fail the same way

s3ked reported five wrong analysis passes tonight — a passband where the source
has no energy, a corner search below that passband, harmonic sampling on an
assumed root, a slope interpolated onto a noise floor, and the low-corner
passband sensitivity above — and named the common fault themselves: **choosing
an analysis band rather than deriving it from the data.**

It is the same fault as this project's 2 kHz criterion, which was chosen rather
than derived. **The difference is only in how they fail: a badly chosen band
produces visibly wrong answers and is caught in minutes; a badly chosen
threshold produces a plausible one and survives** until somebody computes what
it should have been. Only one of the two announces itself.

### Two facts parked for group B

- Program 41's corner measures **745 Hz** where our shipping filter-1 law puts
  byte 64 at 785 — **the law reads 5.4% high**, at a byte below the range §139
  fitted. One point from a different source, so not conclusive, but group B's
  entire test is corner accuracy and it inherits the offset through both
  sections.
- **A headroom table cannot answer a question it assumes.** The window advice
  came with a column reading −24, −48, −72 at 500/1000/2000 Hz — *exactly* 24.0
  dB per octave twice, which is `24 * log2(f/250)`, a model of an ideal 4-pole
  presented among measured values. s3ked confirmed it and said so plainly. It
  does not undermine the advice — a shallower real filter stays above the floor
  *longer*, so the window is conservative — but it cannot be evidence in a
  question about whether the slope is 24. **Given the wide knee, the real
  cascade at 250 Hz will be shallower than 24 for some way up.**

### And the disc carried the fix without the instruction

The volume contains program 40 as an unfiltered reference precisely because the
source comb defeats a naive normalisation. It still cost three wrong analysis
passes to reach it — a passband window where the source has no energy, a corner
search below that window, then harmonic sampling on an assumed root. **The
control was on the disc; the note telling anyone to use it first was not in
`whatiswhat.txt`.** Shipping a control is half of it; saying it is the reference
is the other half.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
