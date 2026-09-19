# §E4BRATEANCHOR — our EOS rate law is 18-25% fast, and four fresh points say which anchor is right (2026-08-24)


**Status:** measured against hardware by eosed, NOT wired. Provenance of the
replacement law requested from eosed before the constant is changed.

Found while checking [§AKAIRELSPAN](AKAIRELSPAN)'s arithmetic, which is the only reason it was
found at all — nothing in our own test suite could see it.

We carry:

        dB/s = 27.9 * 2 ** (-(byte - 72) / 12.3)

eosed measured four points on the clean load, two keygroups at each of two rate
bytes, against our law and against their own §63 (`1382 * exp(-0.0565 * rate)`):

        byte 69    measured 27.36 / 27.97      ours 33.04      §63 28.04
        byte 80    measured 13.44 / 14.24      ours 17.78      §63 15.02

**Ours is 18-25% fast on all four points. §63 lands within 1-8%.**

The slopes agree — `ln 2 / 0.0565` = 12.27 against our 12.3 — so this is purely
the **anchor**, worth about three bytes. Inverting each law for the AKAI's
measured 15.224 dB/s: §63 says byte **79.7**, eosed's direct two-point solve
says **78.1 / 78.9**, ours says **82.8**. Two independent routes land within a
byte of each other and ours is the outlier.

### The smell was already in the file and was written off

The constant's own comment says: *"confirmed on SUSLEVEL's decay times at 26.5
dB/s against 27.9 (5%, unexplained and not worth chasing)"*. It was worth
chasing. A 5% residual that will not explain itself is the visible corner of
something, and the reason it stayed invisible is that **every path through the
converter uses this law in both directions**, so a round trip through our own
code hides it perfectly. Our 499 tests cannot see it and no amount of adding
tests in the same style would.

### The replacement law's provenance, since it is about to become a constant

Asked for and supplied (eosed, 2026-08-24), because [§LAWRANGE](LAWRANGE) exists.

**Subject:** a single-voice white-noise preset, played at its root key so
nothing is resampled — flat, non-decaying, looped, 2-pole lowpass at Q 0,
filter cord zeroed, no LFO, envelope arranged to jump straight to sustain and
hold, so the release is the only thing moving.

**Points: three rate bytes x two sustain levels.**

        sustain    byte 60    byte 69    byte 87
          70        47.6       27.8       10.4    dB/s
         100        45.5       28.6        9.9

**Window 60 to 87, so the 78-83 we would now emit INTERPOLATES.** Record it
that way — but record equally that the exponent rests on **three distinct
bytes**, which is thin for a law.

**What actually carries the slope is not the point count.** §43 measured the
*filter* envelope's rate at 12.2 bytes per halving — different envelope,
different subject, different run — against §63's 12.27. **Two envelopes, one
rate scale.** That is the load-bearing evidence, and it is the reason to adopt
the slope while treating the prefactor with suspicion.

The two sustain levels put roughly 50 dB and 73 dB of travel above the rig's
floor and returned the same dB/s, which is what established it as a speed at
all. Span-independent across at least a 50-73 dB fall.

### Take the byte from measurement, not from inverting the law

The two sets of numbers were produced by **different estimators**, and this is
where the 5-10% lives. §63's dB/s is a two-point crossing measure — 10 dB over
the interval between the -10 and -20 dB crossings — while the four fresh points
are least-squares fits over a fixed window. The crossing measure is the more
fragile: sensitive to the exact crossing samples and to any curvature near the
top of the fall.

And §63 is **not neutral in the region we would emit**:

        byte 69    §63 28.04    measured 27.36 / 27.97     -2.4% / -0.2%
        byte 80    §63 15.02    measured 13.44 / 14.24    -10.5% / -5.2%

Within 1% at 69 and 5-10% fast at 80 — because 69 was far better constrained in
the original fit than 80 was. So inverting §63's prefactor for 15.224 dB/s
gives 79.7 while the machine says 78.1/78.9.

~~**Adopt §63's slope; take the byte from direct measurement.**~~ **WITHDRAWN
the same evening — see "Seven points, and the byte is 80" below.** The apparent
5-10% bias at byte 80 was a fit window extending into the noise floor, not the
law. Corrected, §63 is accurate to 1-3% at both bytes and inverting it was
right all along. The recommendation is now the opposite of this paragraph: take
the byte from the law, and prefer a refit over either the law verbatim or a
two-point solve.

### Seven points, and the byte is 80

**The first version of this table was wrong and the way it was wrong is the
most useful thing in this section.** It read byte 80 at 13.44 / 14.24 and
concluded that the replacement law ran 5-10% fast there, that the byte should
therefore be taken from direct measurement rather than by inverting the law,
and that 78-79 was the answer. All three of those are withdrawn.

**The cause was the fit window's lower edge, not the machine.** Those fits ran
down to floor+6 dB. The noise floor flattens the bottom of a log-domain fall:
points near it sit above the true line and lever the fitted slope down. Byte 80
is the slowest release measured and therefore spends the longest near the floor,
so it took the most damage — which is exactly why **the most scattered pair was
also the slowest one**, the thing this section had flagged as structural.

Re-fitting the same captures from floor+15 instead:

        capture    floor+6            floor+15
        v1_r69     27.14  +.2 -.2 +.1    28.35   +.0 -.0 +.0
        v1_r80     14.58  +.2 -.3 +.1    15.52   +.0 -.1 +.1
        v3_r69     27.48  +.1 -.1 +.0    28.24   +.0 -.0 -.0
        v3_r80     14.10  +.2 -.4 +.2    14.99   +.1 -.1 +.0

The same `+ - +` curvature in all four at floor+6, gone at floor+15. That
signature **is** floor contamination, and it was visible in the residuals the
whole time — which is the argument for printing residuals by thirds rather than
an R2, since an R2 would have looked fine.

**Corrected, with our parameterisation refitted to all seven points:**

        byte    measured             ours       §63        7-pt refit
         69     28.35 / 28.24        +16.5/+17.0%   -1.2/-0.8%   -0.5/-0.2%
         80     15.52 / 14.99        +14.5/+18.6%   -3.0/+0.4%   -1.2/+2.3%
         99     5.34 / 5.36 / 5.39   +13.0/+14.1%   -3.7/-4.6%   +0.3/-0.6%

        refit:  halving 12.519 bytes, 23.882 dB/s at byte 72
        §63:    halving 12.268,       23.648
        ours:   halving 12.300,       27.900

**The refit holds all seven points within 2.3%** across bytes 69-99. §63 is
within 4.6% and slightly low throughout. Ours is 13-19% fast **uniformly**,
which is the signature of a pure anchor error — our slope was right all along.

Inverting each for the AKAI's 15.224 dB/s:

        ours        82.75
        §63         79.79
        7-pt refit  80.13
        direct solve from the corrected pairs   80.04

**Three routes land on 80.** Write 80, and prefer the refit's constants over
§63's: same slope to 2%, better anchor, fitted to every point we have.

### What still survives, and it is the anomaly not the residual

The high keygroup's curvature is **not** floor contamination. At floor+15 n84
still gives thirds of **-0.80 / +1.79 / -0.96** with residual 1.78, against
±0.1 everywhere else. Real curvature, three shapes, still unexplained.

**Pre-loop sample data does not explain it either, and that was this session's
hypothesis.** The top keygroup's own sample loops at 31795 of ~45000 samples, i.e. **0.721 s in at
root**. At +12 the loop is entered at 0.36 s and at +24 at 0.18 s, against a
note-off at 3.0 s. Every note in that keygroup is deep in the loop long before
release. The n84 plateau would need a loop starting 6.9 s into a 1.02 s sample.
**It explains the low keygroup at n26 and it cannot reach the top keygroup at
all** — an explanation that works on one end of the keyboard and is arithmetically
impossible at the other.

### The axis is root distance, and §65 sampled the wrong range

Release rate at floor+15, rate byte 69, arranged by distance above each
keygroup's **own root** rather than by keygroup:

        low   -22  26.98    -8  27.17    +4  28.20
        mid    +2  28.41    +6  28.23   +10  28.00
        high   +4  29.13   +12  36.07   +24  39.62

**Everything within a few semitones of a root sits at 28. The top keygroup
climbs to 39.6 by +24** — about +1.55%/semitone against §65's +0.23%. And
§65's three notes were -22, -8, +4: **it never tested far above a root.** Key
scaling was ruled out over the range that was sampled, and that range was the
wrong one. Not reopened as a conclusion; no longer excluded.

### The discriminator, and the third hypothesis the bench version cannot see

Two hypotheses fit that table equally: *the top keygroup behaves differently*,
or *rate depends on distance above root and only the top keygroup gets far above
one*. Each keygroup's range and its root move together, so almost every design
confounds them. Two notes separate them — the low keygroup at its **top** note
(+11) and the top keygroup at its **bottom** note (+0).

**But each keygroup also has its own SAMPLE**, so "the keygroup" and "the
sample" still move together, and the bench discriminator cannot tell those two
apart either.

`gen_e4xt_noise_bank.py` breaks it at zero bench cost, as two extra presets:

        XP R72   keys 72..96, root 72     note 96 is +24, note 72 is  +0
        XP R96   keys 72..96, root 96     note 96 is  +0, note 72 is -24

**One sample, one envelope, one voice; only the root moves.** A note played in
both presets is literally the same audio at a different distance from its root.
If the rate follows the distance it is the machine; if it follows the note it is
not. And noise is stationary under transposition once looped, so the sample
contour that dominates every musical capture — 14.7 to 39.9 dB of travel from
identical bytes — contributes nothing.

Capped at ±24 rather than the full keyboard: beyond that the transposition
aliases grossly, and while aliasing does not change an amplitude envelope there
is no reason to have to defend that when the effect lives at +24.

**The bank's presets start at PC10, and that is not cosmetic.** It is designed
to be MERGED onto a machine already holding the conversion under test, so both
subjects stay resident and no reload sits between two measurements — and the
conversion lives at P000. A bank starting at 0 collides on the first slot.

That matters more than a numbering clash normally would because **the whole run
is keyed on PC14 against PC15, and those two differ only in root key.** Getting
the pair the wrong way round proves the exact opposite of what it appears to,
and nothing in the audio would reveal the swap. Starting at 10 leaves room for
a nine-preset bank underneath and costs nothing.

**Read the numbers back off the machine anyway.** A merge is the E4XT's
decision, not ours, and [§E4BNAMEDEDUP](E4BNAMEDEDUP) is the same lesson one level down: what
the file said and what the machine did came apart silently, and it cost a
listening verdict.

**Note that `tests/` is gitignored deliberately, so the generator itself is not
in the repository.** Its design rationale is duplicated into this section for
that reason. If the bank has to be rebuilt from scratch, everything needed is
here: two independent white draws, looped end to end, one zone per measurement
note at matching root, two sustain levels 23 dB apart, filter open with no
envelope or LFO, release placed on the current operating byte and asserted
after writing, loop-in-release verified at the byte, presets based at 10.

### The sweep that should happen before this is trusted

eosed has offered bytes **60 through 100 in steps** on the clean bank's own
samples, OLS-fitted with residuals printed — roughly an hour of bench time. It
would either tighten 78-79 to a decimal or show where the exponential stops
holding. **Do that before the constant is treated as settled**, on the general
principle that a law replacing a law deserves at least the range of the one it
replaces. Not while Jan is at the machine.

### The knee, and the three things it could be

Open and left open: eosed's **top keygroup fits no straight line at either
rate** — residuals 2.16 and 2.35 against 0.22-1.26 elsewhere, a visible knee,
consistent across rates, and not the key scaling that §65 ruled out.

The sweep is the cheap chance to name it, because the three candidates make
different predictions and one run separates all three:

- **knee moves with the rate byte** -> it is in the envelope generator
- **knee sits at a fixed level** -> it is a floor, ours or the rig's
- **knee sits at a fixed time after note-off** -> it is neither, it is **the
  sample** running out of data

The third is eosed's and it is the one that would have been missed by asking
only "envelope or level". Worth stating before the data arrives, so the answer
is read off rather than argued into place.

**RETIRED SAME DAY, and correctly (eosed).** The third cannot apply to this
bank: a looped sample with loop-in-release set is **stationary during the
release by construction** — the same loop repeats, so the only thing changing
is the envelope. §64 already showed a 1.19 s sample still sounding at 4.5 s. At
the slowest sweep byte the nine-second fall will loop, not exhaust. Recorded as
retired rather than deleted, because it was the reason the noise bank was
rebuilt and it will be the first thing someone re-proposes.

Note what retiring it does NOT do: it retires the hypothesis for **looped**
subjects only, which is every subject either of us intends to measure on. It
says nothing about a converted preset in the field.

### There is not one knee — there are three shapes, and they disagree

Nine clean-load captures at rate 69 (eosed, dBFS every 0.15 s from note-off).
Low and mid keygroups are straight at every note. The top keygroup is irregular
in **three different ways at three notes**:

        n76   starts ~40 dB/s and FLATTENS to ~13, stalling at -74
        n84   nearly FLAT for 0.45 s, then ACCELERATES to ~45, reaching -84
        n96   straight at ~38 all the way to the floor

**n76 and n84 are opposite shapes**, so no single mechanism covers both, and
whatever explains one has to leave the other alone.

**CLOSED 2026-08-24: it was the FILTER, and it is not the machine.**

Top keygroup, musical material, rate byte 69, by semitones above root:

        +0 30.02   +4 28.62   +8 18.34   +12 36.07   +16 50.51
        +20 43.37  +24 39.62  +28 36.75  +32 36.80   +36 no fall

Non-monotonic, 18 to 50, with **low residuals at several points** — each a
straight fall at a wildly different slope. Zeroing the filter cord:

        semis    cord 31 (as found)    cord 0
         +4         27.74               28.18
         +8         19.05               28.22
        +12         39.46               28.13

**A 19-to-49 scatter collapses to 28.1 ± 0.05.** The cutoff is fixed while
transposition slides the sample's spectrum across it, so the closing filter's
share of the fall depends on pitch — and non-monotonically, because it depends
on where that sample's energy happens to sit relative to a fixed corner.
Nothing to do with the envelope, nothing to do with key scaling, **nothing a
rate byte can fix.**

The noise bank agrees: within ±11 semitones of a root, musical material reads
28 exactly like noise (low +0/+7/+11 → 28.44/28.75/27.46, mid → 28.46/28.21/27.86).

**So the calibration bank was necessary — for a reason neither of us
commissioned it for.** Not the loop-in-release flag. **A preset with any filter
modulation at all cannot measure an amplitude envelope**, and the original noise
preset's zeroed cord turns out to be the load-bearing detail in its design.

### The caveat that outlives the fix

**Calibrating the amplitude rate is necessary and NOT sufficient for matching
what someone hears.** A listener hears amplitude and filter together, and on a
bright transposed sample the filter's contribution can exceed the amplitude
envelope's — a factor of 1.8 at +16 above.

Consequence, and it is the one to state before the next listening test: **if the
two machines' filter envelopes do not already agree, the amplitude fix will be
partly masked, and the residual will look like an amplitude error and will not
be one.** That is the same trap as [§E4BNAMEDEDUP](E4BNAMEDEDUP) in a different costume — a
symptom that points confidently at the wrong subsystem.

**And the skeleton on both subjects, which is the permanent result:**

        byte    noise     musical    law
         60     46.48     46.72     46.59
         72     23.70     23.84     23.65
         88      9.67      8.97      9.58
        100      4.84      4.51      4.86

**They agree to 1% at the fast bytes and diverge 6-7% at the slow ones**, with
the musical residual thirds turning curved exactly where they diverge. The
filter release runs at its own fixed rate, so on a slow amplitude fall it
finishes early and stops contributing partway down. **Measure envelope rates on
a filter-inert subject or not at all.**

**Superseded hypothesis (eosed): an FX tail** sitting ~33 dB below the direct sound —
buried under the -85 floor for the quiet keygroups, visible for the loud top
one. It explains n76's stall well.

**Counter-observation (this session), and it may settle it without bench time:
n76 and n84 are the same voice.** Same FX send, same routing, same note-off
level (-40 dBFS both). A reverb tail 33 dB below direct appears in both or
neither. One stalls at -74 and the other falls clean to -84. Unless the two
notes were held for different durations — which changes the energy fed to a
tail and is checkable in the captures already taken — **the FX hypothesis is
already in trouble from data in hand.**

**And n84's shape points somewhere cheaper: flat-then-accelerate is what a
LATE note-off looks like.** A capture whose note-off timestamp is 0.45 s early
would show exactly that plateau. That is a rig question, not a machine
question, and the saved 10 ms envelopes answer it without touching hardware.

**Why this matters more than the subject question.** An FX tail — if it is one
— contaminates the slow end of a rate law on **any** subject, white noise
included, and the original law was measured through whatever FX state that
preset carried. So "measure both subjects and compare" does **not** protect
against it: both would be contaminated and their agreement would prove nothing.
That is a correction to this session's proposed control, and it reorders the
work: **settle FX first, then sweep.**

### What the FILE says, which settles more of it than the bench did

Read out of `MXS3FIX_01.E4B` directly, no hardware. Doing this first would have
saved most of the theorising above, and that is the lesson worth keeping: **the
captures were being interpreted for hours before anyone opened the bank they
came from.**

**All three sustaining voices carry BYTE-IDENTICAL envelopes** — sustain 86,
Dcy1 99, Rls1 69, against the click layer's 0 / 3 / 0. Identical, not similar.
**So no difference between the low, mid and high keygroups can be the
envelope.** Whatever varies is the sample or the transposition, and a whole
family of explanations dies at once.

**~~The decay should still be running at note-off, and the captures say it is
not.~~ WITHDRAWN, same day, and it was the stale anchor a fourth time.** The
claim was that Dcy1 99 owes ~18 dB of fall across a 3.0 s hold and the captures
show 0.1 dB — a contradiction between a byte we wrote and the machine. It was a
contradiction between the machine and **our own prediction**, which is a
different thing and is the thing already known to be wrong.

Measured properly on the mid keygroup, where the sample's own contour does not
dominate — three notes, **0.9% spread**, the cleanest decay anywhere in the nine:

        v3_n62  5.39 dB/s     v3_n66  5.36     v3_n70  5.34
        §63 at byte 99   5.14      measured 4% high
        ours at byte 99  6.09      measured 12-14% LOW

**A fourth independent confirmation of [§E4BRATEANCHOR](E4BRATEANCHOR), on a different envelope
segment.** Which also says the decay and release stages share one rate scale —
and §63 had already argued the same for the filter and amplitude envelopes at
12.2 against 12.3 bytes per halving. **Three envelope contexts, one scale.**

**And byte 99 is TWELVE BYTES outside §63's fitted [60, 87] window, predicted to
4%.** The sweep exists to reach the slow end; the slow end has now been shown
reachable by extrapolation. That does not retire the sweep — one point is not a
range, and it rides on a decay rather than a release — but the specific worry
about byte 100 falling apart is much smaller than it was.

**What survives of the item:** on musical material the held level is not the
envelope. Total decay travelled, from *identical* envelope bytes throughout:

        v5_n76 14.7 dB   v1_n52 24.6   v3_n70 34.2
        v5_n84 17.1      v1_n40 27.2   v3_n66 35.8
        v1_n26 28.2      v5_n96 32.1   v3_n62 39.9

**14.7 to 39.9 dB from the same bytes.** The sample's contour dominates
everywhere except the mid keygroup, which is why that one reads clean.

**The 0.070 s periodicity is not the LFO.** LFO1 is 3.78 Hz — 0.264 s, triangle,
no delay. The obvious second candidate after the loop, excluded from the file.

**The loops are not one period.** The low and mid samples loop 7.6 ms, the high sample
loops 15.3 ms, so any prediction made from a single assumed base period will
miss — which is what happened.

**And it WAS the loop after all — the null was underpowered, not negative.** The
autocorrelation that reported no pitch-tracking periodicity ran on **5 ms
envelope windows**, against loops of 3-13 ms at the notes played. It could not
have resolved the thing it was looking for. Redone at 0.5 ms:

        v1_n26  loop 27.08 ms   best lag 13.50 ms   rho 0.96   ratio 0.50
        v1_n40  loop 12.06 ms   best lag  6.00 ms   rho 0.98   ratio 0.50
        v1_n52  loop  6.03 ms   best lag  3.00 ms   rho 0.99   ratio 0.50

Exactly half the loop period at all three notes across 26 semitones. The loop
shows through at its second harmonic and tracks pitch precisely.

**Keep the shape of that mistake, not just its answer: a null result from an
analysis that could not have seen the effect is not evidence of absence, and it
reads exactly like evidence of absence.** The resolution of the method has to be
checked against the size of the thing being looked for, before the null is
reported. This one was caught only because the file supplied the true loop
lengths — nothing in the analysis itself would have raised a hand.

### The low keygroup is the least stationary subject, not the most

v1 is rooted at 48 and spans 24-59, so **n26 plays at 0.28x**. Its loop starts
1.17 s into the sample, which at that ratio is **4.16 s** — and the note ends at
3.0 s. **The voice is still playing pre-loop sample data when the release
begins**, and only enters the loop 0.66 s into the fall. n40 (0.63x) reaches its
loop at 1.86 s and n52 at 0.93 s, so n26 alone is affected.

It had been read as the clean straight line the anomalous keygroup should be
compared against. It is the one capture of the nine whose release is the product
of our envelope and the sample's own decaying tail — **and it looked straight
anyway**, which is the part to remember. Straightness is not evidence of a
stationary subject.

It is also the note Jan reports as wrong, and across the nine captures the same
material is played over a **14x range of playback rate** (0.28x at n26 to 4.00x
at n96). That is the variable the table is really sorted by.

The rebuilt noise bank removes all of this by construction: root-matched at
every measurement note, ratio exactly 1.0, loop stationary from the first
sample.

Separating them needs the **envelope written out per point at 10 ms
resolution**, not just a fitted number, which is how the sweep is staged: fit
window, knee detection and the law itself can then be reworked offline. A bench
run that has to be repeated because the analysis was baked into it spends
somebody else's hardware time.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
