# §E4BATKRATE — the E4XT attack byte runs 1.84x slow, measured and corrected (2026-09-07)


`env_seconds_to_rate()` asks for an attack time; the E4XT reaches full level
**1.838x later**. Measured by eosed with an eight-point ladder over the Atk1
rate byte on a resident preset, rise taken from audio, hold and RMS window
scaled per point (hold ~6x the intended time, window ~5% of the expected rise):

    byte   intends   t_peak   ratio        byte   intends   t_peak   ratio
      72      2.00     3.60    1.80          96      8.00    15.10    1.89
      79      3.00     5.70    1.90         102     11.62    21.30    1.83
      87      5.00     8.85    1.77

    t_peak / intended = 1.838, sd 0.050 above 2 s

**A constant, not a curve** — sd 0.05 across a 116x range of intended times.

**WHY A SCALAR IS LEGITIMATE HERE AND NOWHERE ELSE IN THIS ENVELOPE.** The byte
is a slew RATE ([§ENVSPAN](ENVSPAN)), so a stage's time is its span over that rate, and one
constant corrects a rate only where the span is constant. **Attack alone has a
fixed span: it always travels 0 -> 100.** Decay travels 100 -> sustain and
release travels sustain -> 0, both variable, and both remain **blocked** on the
sustain-level sweep [§ENVSPAN](ENVSPAN) calls for. Do not generalise this constant.

**The reader was corrected in the same change, deliberately.** Correcting only
the writer makes parser and writer non-inverses, and an E4B->E4B round trip then
shrinks every attack by 1.84x **per pass** — silently, since each file remains
well-formed. That is TODO item (1) in its purest form. Verified: a bank
round-tripped through parse and write returns 11.268 s both times.

**Two existing tests changed contract and that is the substantive part.**
`voice.amp_env.attack` used to mean "the time our rate law nominally asks for";
it now means "the time the machine takes to reach full level". Under the old
contract every E4B-sourced attack was 1.84x short of reality, so **E4B->AKAI and
E4B->KRZ inherited the error too** — it was never only an E4B-target problem.

**THE GENERAL RULE, worth more than this instance (eosed's formulation):**

> **A reader defect propagates to every target; a writer defect only to one.**

The instinct is to scope a conversion bug to the format it was noticed in. This
one was found on the E4B target and was two-thirds a reader problem, silently
degrading two other output formats that nobody was looking at. When a defect is
localised, the first question is which side of the model it sits on, because
that decides its blast radius before any measurement does.

**And correcting only the writer would have been WORSE than the original bug.**
Non-inverse parser and writer make an E4B->E4B round trip shrink the attack
1.84x **per pass**, with every intermediate file perfectly well-formed — a
silent, compounding, format-preserving corruption. The original bug at least
produced a consistent wrongness that one comparison could expose. Verifying the
round trip (11.268 s both ways) is the check that distinguishes the two.

### CONFIRMED END TO END ON HARDWARE, 2026-09-07

A bank built with the corrected `seconds -> byte` direction, played on the E4XT,
both generations analysed identically:

    window        MX11 (byte 89)              MX14 (byte 91)
                peak   t_peak  10-90%      peak   t_peak  10-90%
      50ms    -38.49   10.05    7.25     -38.04   11.95    7.05
     250ms    -39.31   10.10    5.75     -38.62   11.85    7.25
     500ms    -39.48   10.10    6.00     -38.67   11.60    7.50
    1000ms    -40.47   10.10    6.00     -38.92   11.10    7.00

Against the source's real **11.40 s** full rise: MX11 was **-11%**, MX14 is
**within a few percent**. The error shrank about sixfold and changed sign, which
is what a corrected scalar should do.

**THE "COMPOSITION PREDICTED IT" CLAIM WAS CIRCULAR AND IS WITHDRAWN.** It read:
*one session measured byte->time, the other fixed seconds->byte, and the
composition predicted a hardware result neither half could have predicted alone.*
**The byte was CHOSEN from that ladder** (11.40 / 1.838 -> 91), so the ladder
agreeing with the outcome is one law inverted and checked against itself, not
two independent halves meeting. Raised by eosed on review of their own notes;
both of us had let it stand.

**Two related overstatements, also withdrawn:**

  * *byte 91 interpolates to 11.6 s and the machine played 11.6* -- the
    interpolation RULE was never stated, and it decides the answer. Byte 91 sits
    in the ladder's widest gap: linear gives 11.63 s, log-linear 11.22 s, and the
    ladder is near log-linear (ln(t) slope 0.0525-0.0656 per byte across all
    seven intervals). Both fall inside the measured 11.10-11.95 s spread, so
    **this capture cannot discriminate between them** and no few-percent
    agreement is supportable.
  * *the readback confirms the writer's half independently of any audio* -- it
    confirms the intended byte reached the instrument. **Implementation against
    intent, not intent against the machine**, because the expected 91 was
    computed from the same ladder.

**WHAT SURVIVES IS STILL AN END-TO-END CHECK, and it is the part that matters.**
The **11.40 s** target is an MPC-side measurement of the source and owes nothing
to the ladder. The machine played the rebuilt bank at **11.1-11.95 s** where the
previous build sat at 10.1 s. **Source asks 11.40, hardware delivers within the
window spread of it, and the two measurements are independent.** That is the
claim; the ladder's agreement with itself is not, and the two were conflated.

**t_peak is the statistic that survived; 10-90% is not usable here.** MX11's
10-90% ranges 5.75-7.25 s across smoothing windows and MX14's 7.00-7.50 -- they
overlap, so the difference between builds is not resolvable in that statistic.
t_peak is stable to 0.05 s on MX11 and 0.85 s on MX14 and separates them
cleanly. **MX14's is the less stable of the two**: the material wobbles about
+/-5 dB near the peak, and a flatter, later peak is more easily moved by
smoothing. So the result is "within a few percent", NOT "+1.8%" -- quoting the
point estimate would claim a precision the window spread does not support.

### The measurement method is the transferable part

Sweeping the rate byte on a resident preset, rather than building a calibration
disc, is what made this separable. An end-to-end bank yields ONE number in which
the reader's law and the writer's law stay entangled — and entangled is exactly
how these two hid: the MPC envelope law read attacks ~2x short while this wrote
them 1.84x long, so the shipped result landed ~30% short instead of wildly
wrong. **Two errors that nearly cancel are harder to find than one that does
not, and fixing either alone makes the output worse.** Third instance today,
after [§KRZFAMILYTRIM](KRZFAMILYTRIM) and the AKAI LFO1 default.

**A ladder that needs one analysis window is not a ladder.** The three
sub-second points drift (ratios 1.00, 1.28, 1.68 against 1.05-1.25 above 2 s)
because at byte 48 the window is ~3.5% of the rise. Window must scale with the
value being measured; excluding those three tightens every statistic, which is
itself the evidence that they are the weak ones. Do not read this law below ~2 s.

**And the E4XT's own curve shape is now measured**: 10-90% / t_peak = **0.619**,
sd 0.041, against the MPC's 0.704. Close, but different machines with different
ramp shapes — using one machine's ratio on the other propagates directly into
any converted time. That assumption had been doing real work in this session's
arithmetic before it was measured.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
