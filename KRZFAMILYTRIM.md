# §KRZFAMILYTRIM — a ~30 dB trim on one sample family only, seen on two targets (2026-09-07)


Re-measuring a 12-preset KRZ source through both writers, the per-patch level
deviation (conversion minus source, minus the route's median rig offset) splits
cleanly by sample family:

    KRZ -> E4XT     organ-type   n=6  mean  +9.15 dB   range  +5.5 .. +11.8
                    other family n=6  mean  -7.65 dB   range -10.3 ..  -5.5
                    separation  +16.8 dB, NO OVERLAP

    KRZ -> AKAI     organ-type   n=6  mean  +2.58 dB
                    other family n=5  mean  -7.80 dB
                    separation  +10.4 dB

**Two independent target machines, same direction.** A fault in either writer
alone cannot produce that, so the cause is upstream of both — the KRZ read path
or the model it populates.

The written bytes show it directly. In the converted bank, **every** organ-type
preset carries voice volume `0.0 dB`; **every** preset of the other family
carries `-29.6` or `-32.5 dB`:

    organ-type      0.0    0.0    0.0    0.0    0.0    0.0
    other family  -29.6  -32.5  -29.6  -32.5  -32.5  -32.5

**ROOT-CAUSED THE SAME DAY. It is ours, and it is the velocity-pivot trim
extrapolating below its own calibrated floor.** The build log names it without
being asked:

    preset '<12-string A>': the velocity-pivot trim puts 8 level(s) up to
    8.3 dB below the measured volume floor (-22.9 dB). Written by
    extrapolation -- monotonic, but not a measured dB.

Six such lines, one for each preset of the affected family, and **not one for
any organ preset**. -22.9 dB floor less 8.3 to 11.4 dB of extrapolation lands
at -31.2 to -34.3, which is the -29.6 / -32.5 actually written.

**So the split is not by family at all — it is by whether a preset has velocity
layers.** In this bank the 12-string/sustained pad patches carry them and the organs
do not, so the two happen to coincide. Any organ patch with velocity layers
would get the same treatment.

**The source was read off the K2000's panel and carries no such cut — it has
the opposite intent.** Every organ: OUTPUT Gain 0 dB, F4 AMP Adjust -4 to -7.
Every 12-string/sustained pad: OUTPUT Gain **12 dB**, Adjust -2 to +6. No overlap in
either field, both agreeing in sign. The source deliberately favours the sustained pad family
by roughly +22 dB; we write it down by ~30.

**And that resolves the loose end about the magnitude.** A faithful trim should
appear near its full value on at least one target and only about half did. What
a target actually renders is a boost that was dropped plus a cut that was
invented -- neither number, which is why it matched nothing.

**RETRACTED THE SAME DAY: THERE IS ONLY ONE DEFECT, AND THE TRIM IS NOT IT.**

This note first recorded two defects, the first being "the velocity-pivot trim
extrapolates past the floor it was calibrated against and writes dB that were
never measured". **That was already refuted on hardware before it was written
here**, in the open TODO row *"KRZ->E4B: a 12-string renders 40 dB below a B3
organ"*, which states plainly: *the velocity-pivot trim is NOT the cause and
must not be changed.* Both halves of it are measured:

    the quadratic past its label     byte -30 -> -22.58 measured, -22.80 curve
                                     byte -60 -> -45.00 measured, -45.15 curve
                                     holds to byte -60 at +/-0.5 dB
    the trim, P000 against itself    as shipped   base -39 cord +31  -59.26
                                     trim removed base 0  cord  0    -58.93
                                     cancels to -0.33 dB

**-22.9 dB is a conservative LABEL, not a boundary**, and the trim cancels
against its own cord. The writer applies it to exactly the six presets with a
velocity swing and leaves every drawbar organ alone -- right subjects, right
amount, both with hardware evidence.

**How the wrong cause got filed:** the build log emits an INFO line whenever a
level lands past that label, six times, once per affected preset -- and the six
matched the affected family exactly. **A log line naming a mechanism at the
moment it fires is evidence that the mechanism RAN, never that it caused the
outcome.** The same §CHECKTHECHECK error the file already records, reached
through a diagnostic rather than through code. The clean 6/6 correspondence made
it persuasive; it is also exactly what a correctly-applied trim looks like.

**The single real defect is the reader.** It takes zone volume from
`Soundfilehead.volumeAdjust` (the SAMPLE's own gain) and **never reads the
program's OUTPUT Gain or AMP Adjust at all**, so a deliberate program-level
boost is silently dropped.

### FIXED 2026-09-07 — both fields located, both encodings measured

    AMP Adjust    seg 0x53 offset 1     signed byte, 1 dB/unit
    OUTPUT Gain   seg 0x53 offset 13    byte = 5 - dB/6, six steps 0..30 dB
                  seg 0x52 offset 13    the second wire, same encoding

`Adjust` was found by searching 204 comparable byte positions for a peer's
twelve panel readings: **one hit, exact on all twelve**, and those readings span
five distinct values so the vector cannot match by chance. `Gain`'s encoding was
swept on hardware -- it **counts DOWN**, so a converter writing dB straight in,
or reading 0 as "no gain", gets the loudest setting for the quietest request.

**My first Gain candidate was wrong and the corpus refuted it.** It held literal
dB and matched only because the peer's readings took two values whose split
coincided with the family split -- any family-correlated byte matched. Across
1303 programs it was **93% a single value**, with outliers no enum could hold.
The real field is `[13]`, immediately beside the two wires' pan at `[14]`, which
is the structural argument rather than the numeric one.

### A THIRD BUG THE FIX EXPOSED, and what the corpus decided

With the reader reading those fields, a KRZ->KRZ round trip drifted: the writer
emits a program-scope baseline from its template, and the reader now sees it.
**A writer that always emits a baseline the reader reads back is not an inverse,
and the drift compounds once per pass** with every intermediate file well-formed
-- the same failure the E4B attack correction had to avoid the same day.

Neutralising the baseline was the first instinct and **the corpus refuted it**.
Across **13419 real programs from seven independent sources** (201 hardware
soundsets, six commercial CD-ROM images):

    Gain   18 dB   9.2%       Adjust  +6 is the modal value in five
           12 dB  44.6%               of the seven sources
            6 dB  36.2%
            0 dB   2.8%   <- writing this puts us in the RAREST bucket

6 and 12 dB together are 80.8% of real programs. **The count moved after the
decision and the decision did not.** An earlier sweep over six sources had 6 and
12 dB near-tied at 37.9/42.3; the seventh source -- a BIN/CUE image that had to
be de-sectored from 2352-byte raw CD sectors before it would parse at all --
put 12 dB clearly ahead at 44.6%. The choice rests on headroom, not on
popularity, so it survives the shift; recording both counts is the point. **Jan chose the conservative half of that near-tie: +6 dB Adjust plus
6 dB Gain.** Our own KRZ output measures -27.7..-33.0 dBFS against a ~-91 dBFS
floor, so 6 dB of gain we are not using buys margin against the velocity-swing
and tremolo peaks the headroom trim exists to protect.

**The baseline is subtracted from the per-sample gain**, so the level is written
once and the round trip is stable (verified: no drift, residual 0.5 dB = the
sample-gain step). Subtracting a CONSTANT is safe for samples shared between
programs; the tremolo trim lowers `Adjust` further per layer and is deliberately
not compensated, because a tremolo voice is meant to arrive quieter.

**One image in the corpus sweep is NOT included and that is deliberate:** it is
BIN/CUE, raw 2352-byte CD sectors, so object data is interleaved with sector
headers and parses as nothing -- 1 signature in 4 MB against hundreds in the
ISOs. Reported unscanned rather than folded in as a zero.

**What was checked and is NOT the cause:** the KRZ reader is not inventing the
attenuation. Parsing the source bank gives zone volumes of 0.0 (a few -0.5 and
-2.0), not -30. The first hypothesis in this note -- that the cause sat in the
read path because two independent writers showed it -- was wrong in its
location: both writers show it because both are fed by the same conversion
stage, which is downstream of the reader, not upstream of the writers.
If those K2000 programs genuinely have ~30 dB of voice trim, the conversion is
faithful and the measured separation is a rendering difference between machines.
If they do not, we are inventing a 30 dB attenuation across half a bank. A panel
read of two source programs' voice volumes decides it, and it is one of the
cheapest outstanding questions.

**What already argues against a clean pass-through:** the measured separation
(16.8 / 10.4 dB) is roughly HALF the written trim difference (~30 dB). A faithful
trim reproduced on the target would show up at close to its full value on at
least one of them. So either the trim is being applied twice somewhere and
partially cancelled, or it is being derived from something that is not the
source's own volume.

Related but distinct from the open envelope/sustain item on this route, which is
a shape measurement, not a level one. Do not merge them until both have causes.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
