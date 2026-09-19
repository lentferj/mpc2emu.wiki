# §BOARDFITTED — the IB-304F went in, and every audio measurement became undated (2026-09-08)


**The bench changed.** Jan installed the IB-304F second filter board on
2026-09-08.

**CORRECTED, and then MEASURED.** A first version of this section said every
audio measurement became "undated with respect to the hardware". That was an
overclaim — Jan's point, that the board being *fitted* is not the board being
*in circuit*. s3ked then measured it, and the correction is now a result:

> **`LSI2_ON = 0` is an EXACT bypass.** Sweeping `FIL2FR` 20→99 with the enable
> off gives **+56.83 dB level and −1.42 dB brightness at every point — a span
> of 0.00 dB on both metrics.** With the enable on, the same sweep spans
> **38.0 dB of level**.
>
> **So every prior audio baseline stands unchanged**, our zero-filled programs
> are unaffected, and everything already on the test card still means what it
> meant. What the board adds is the need for **companion measurements for the
> enabled case** — not replacements.
>
> It also proves §50's original null was **the board's absence, not a method
> failure**, which the A/B establishes rather than assumes: same rig, same
> fields, same sweep, only the hardware changed.

What is actually true is narrower and more useful: **provenance is now
conditional on the enable state, which has to be read rather than assumed.** A
measurement without its enable state recorded is the thing that has lost
meaning — not the measurement itself.

**What to re-check for the enable-ON case, in order** (s3ked's ranking, and their
reason is right — everything else is quoted against the first):

1. **The rig noise floor** ([§RIGNOISEFLOOR](RIGNOISEFLOOR): flat to 11 Hz, 60–80 dB headroom
   below 44 Hz). The board sits in the signal path, and every SNR argument in
   this file is quoted against that table — so it needs a second reading with
   the filter enabled, not a replacement for the first.
2. **The `STEREO` amplitude law** (10..99, 0.244 dB). Probably post-filter and
   unaffected — but *probably* is not a measurement, and re-checking three
   points is cheap where re-sweeping nine is not.
3. **Anything filter-shaped**: the modulation slots, the attack-shape work, the
   ENV2 depth law.

**A controlled A/B exists by accident, and it beats anything designed after the
fact.** s3ked's §50 (2026-08-12) swept `FIL2FR` 20..99 with `LSI2_ON` at **both
1 and 0** and recorded **no response either way**, boardless. Re-running that
exact sweep now is **same rig, same fields, same method, only the hardware
changed**.

It also settles a question this project would otherwise have answered by eye:
**does `LSI2_ON = 0` genuinely bypass?** Our converted keygroups carry **zeros**
in all fifteen board fields, and `KGMUTE` is our own precedent that zeros are
not safe by default — 255 is OFF there and **0 is a real mute group**, so every
keygroup we authored inherited an active one from the buffer's zero fill. If
enable-off does not bypass, every program on the test card is being filtered
tonight in a way it was not yesterday.

**ENABLING FILTER 2 COSTS 6.04 dB EVEN FULLY OPEN, and that is a writer
problem.** At `FIL2FR` 99 the enabled path measures **+50.79 dB against
+56.83 bypassed**, with **identical brightness** (−1.42 both ways, i.e.
spectrally transparent). `FLT2GAIN` was 0 throughout, which the panel displays
as **+0 dB**. So either 0 is not unity gain, or the filter has insertion loss.

**Consequence for any `--akai-ib304f` write path:** a program converted with
filter 2 enabled and everything else at default is **6 dB quieter** than the
same program bypassed. Using the second filter to obtain a 4-pole slope
therefore requires a compensating gain, or every such conversion arrives quiet.
Which of the two mechanisms it is decides whether the compensation belongs in
`FLT2GAIN` or in the zone level — **that is one sweep of `FLT2GAIN` and has not
been run.**

**`LSI2_ON` cannot detect the board.** It accepts a write and reads back 1 with
no board present (§50), so **the audio response is the detector, not the flag**
— which is also why a converter cannot know whether its output will be rendered
through one filter or two.

**Panel ground truth**, from Jan's photo of the FLT2 page:

```
  frequency: 99      Velocity>freq: +00     filter mode: LP
  key follow: +00    Lfo2>freq:     +00     attenuator: +0dB
  resonance: 0       Env3>freq:     +00     enable:      OFF
```

Mode enum order is **LP, BP, HP, EQ**. Note `attenuator`, which the operator's
manual's FILTER 2 section never mentions, and that `Lfo2>freq` and `Env3>freq`
are **separate** modulation routings.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
