# §KR2E4LEVEL — the KRZ→E4B row is 20 dB down; NOT the trim, cause still open


**Two explanations were proposed and hardware refuted both. The velocity-pivot
trim is correct and must not be changed.**

### What was measured

`MX9 KR-E4` tops out at −53 to −58 dBFS at v127 where the MPC row reaches −35
to −50, so its low-velocity end is buried (2/9 to 8/9 cells clearing against
9/9). The swing itself is healthy at ~25-27 dB — it is the LEVEL that is low.

Level tracks the writer's per-preset base offset exactly:

    preset               base offset   measured v127
    12-string, octave      -29.55         -57.0
    12-string, plain       -32.54         -63.9
    12-string, layered     -29.55         -61.0
    tonewheel organ B       +0.00         -18.4

### Refuted explanation 1 (eosed): wrong cord destination or unapplied slot

The machine read matches the file exactly — `slot 0, Vel+ → AmpVol, +31/+34`,
`GEN_VOL −39/−43`. Routing is correct.

### Refuted explanation 2 (this side): an extrapolated base cancelling a measured cord

The claim was that the base is written past `E4XT_VOL_MEASURED_FLOOR_DB = -22.9`
by extrapolation, so a measured cord could not cancel it. **Calibrated on
hardware, the extrapolation is accurate:**

    byte    measured Δ    curve says    error
     -30       -22.58       -22.80      +0.22
     -39       -29.64       -29.55      -0.09
     -43       -32.23       -32.54      +0.31
     -60       -45.00       -45.15      +0.15

**−22.9 is a conservative label, not a boundary; the quadratic holds to byte
−60 at ±0.5 dB.** And the trim cancels on hardware, P000 against itself:

    as shipped   base -39, cord +31   v127 -59.26
    trim removed base   0, cord   0   v127 -58.93   difference -0.33 dB

**The mechanism does exactly what it is designed to do. Nothing to recalibrate,
nothing to refuse.**

### VERIFIED POSITIVE: the trim is applied to the right subjects

The KR-E4 bank splits cleanly in two, and the split IS the velocity swing:

    six presets   swing 0.00-0.07 dB   level -19 to -25   45/45 cells
    six presets   swing 28-32 dB       level -55 to -64   20-31/45 cells

**The writer applies the trim to exactly the six presets that have a velocity
swing and leaves every drawbar organ alone** — an organ has no velocity response
and the writer wrote none. With the −0.33 dB cancellation above, both halves of
the mechanism now have hardware evidence: **right subjects, right amount.**

**And the bench is excluded.** `S3-E4`, same session and same gain, gives 45/45
on every preset with swings to **41.6 dB**. A chain that resolves 41.6 dB is not
what limits the other bank to 20/45.

### What is actually left — file side EXHAUSTED

P000 with the trim entirely removed still sits at −58.9 where P003 sits at
−18.8. Every file-side candidate has been checked and eliminated:

    PCM sample level      -19.7 vs -11.2 dB rms, peaks IDENTICAL at -0.0   8.5 dB
    per-entry vol_adj     -2.0..0.0 vs 0.0                                 ~1 dB
    amp envelope          carried faithfully (18.0 -> 17.972 s decay,
                          sustain 0 -> 0; organ sustain 1.0 -> 1.0)          --
    zones sounding/key    2 for BOTH presets at every measured key         0 dB
    velocity-pivot trim   cancels to -0.33 dB (measured)                   0 dB
    cord routing          slot 0, Vel+ -> AmpVol (machine read = file)     0 dB
    ------------------------------------------------------------------------
    accounted                                                            ~9.5 dB
    measured gap                                                          ~37 dB

**Correction to an earlier attribution here: the envelope cannot carry ~7 dB.**
An 18-second decay to zero is SLOW — at the `attack` window it has barely moved.
It explains the attack-to-mid *fall difference*, not the level at attack. **And
the gap at attack is 37 dB, before any decay matters, with both sources peaking
at 0 dBFS.**

### RESOLVED as far as either side can take it: no candidate remains

**The filter is exonerated by ablation.** Cutoff → 255 and the slot-5 FEnv cord
→ 0 on every voice of both presets changed the gap by **−0.33 dB** (40.16 →
40.49). Both filter envelopes attack instantly to 100 % open, so the filter was
already open in every window measured — forcing it open changed nothing because
there was nothing to force.

**The trim and cord are confirmed in both directions**, re-tested with every
zone selected after realising the level id is a SAMPLE_ZONE parameter and the
first pass may have written to a non-sounding zone:

    A  as shipped              zones -39, cord +31   v127  -56.43
    B  trim removed, cord kept zones   0, cord +31   v127  -26.98   +29.44 dB
    C  trim and cord removed   zones   0, cord   0   v127  -56.49

A and C agree to **0.06 dB**, and B shows the cord delivering **+29.44 dB**
against a written base of −29.55. **The mechanism is measured in both
directions, not inferred from a cancellation.**

### Every candidate excluded, at the point where the gap exists

    measured gap, attack window (20-100 ms)              ~37-40 dB
    filter                    0.0   ablation -0.33, both FENVs at 100 % here
    amp envelope              0.0   both VENVs at 100 % here
    velocity trim + cord      0.0   A/C agree to 0.06 dB
    loop points               0.0   loop is 1.1 s in; not reached at 20 ms
    sample content        -1.4..+3.5 measured PER KEY on the sounding sample
    ---------------------------------------------------------------------
    unexplained                                            ~37 dB

**Per key, in the same window, from our own E4B:**

    key   pluck            dB      organ          dB    delta
     36   PLUCK-LO-1     -7.4      ORGAN-LO     -8.7    -1.4
     48   PLUCK-LO-1     -7.4      ORGAN-LO     -8.7    -1.4
     60   PLUCK-LO-2    -12.1      ORGAN-LO     -8.7    +3.4
     72   PLUCK-MD-3    -11.3      ORGAN-HI     -9.8    +1.6
     84   PLUCK-HI-4    -13.3      ORGAN-HI     -9.8    +3.5

**At k36 and k48 the pluck is LOUDER in the file than the organ**, and the
machine renders it 40 dB quieter. **No file-side candidate remains.** The next
evidence is the K2000 playing the same preset pair from the KRZ original,
staged as `MXKRSRC.KRZ`.

### The loop pattern, which is real and explains the DECAY

    PLUCK-LO-1   48132 frames   loop 47723..48131   len   408   99% in
    PLUCK-LO-2   61093          loop 60684..61092   len   408   99% in
    PLUCK-MD-3   48679          loop 48577..48678   len   101  100% in
    PLUCK-HI-4   48750          loop 48699..48749   len    50  100% in
    ORGAN-LO     85569          loop 27502..85568   len 58066   32% in

**Every 12-string sample loops 1-9 ms at the very end of itself; the organ loops
1.3 s from a third of the way in.** So the sustained portion of every pluck zone
is the noise floor of its own tail — that is the −85 dB floor and the gap
*growing* from 37.5 to 66 dB over six seconds. Faithful to the source, and it
explains the decay but not the level at attack.

### The wrong-subject error, and it is the one we have a section about

Three of this side's file-side numbers — 8.5 dB whole-sample, 1.9 dB in-window,
and the first loop analysis — were computed on **`PLUCK-LO-1`, which covers keys
12-56 and is silent at key 60 where the gap is measured.** `PLUCK-LO-2` sounds
there.

**§84 exactly: a check satisfied by the wrong subject.** The zone table was in
the same file being read; the sample was opened because it was zone 0 and no one
asked which zone covers the measured key. **The numbers looked entirely
reasonable, because a 12-string sample is a 12-string sample.** Redone per key
against the sounding sample, the conclusion is unchanged — but until it was
redone, the two sides were not discussing the same object.


---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
