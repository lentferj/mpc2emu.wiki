# §FIRSTSTEP — four laws in one day that are wrong at their bottom rung (2026-08-24)


Not one finding but a pattern, and it is worth naming because it has now cost
four separate investigations in a single day.

**Every one of these is a field that is well-behaved across its working range
and is not well-behaved at its very first step:**

  1. **Envelope decay rate** ([§AKAIMUTEGRP](AKAIMUTEGRP) / E4B). Rates 0 and 1 are SILENT —
     the envelope closes before any audio leaves the voice — rate 2 is a 0.0 ms
     blip 15 dB down, and rate 3 is the first usable rung at 13.4 ms. A 10 ms
     cut clamped to 0 produced an inaudible layer rather than a brief one, which
     was worse than the defect it was modelling.
  2. **ENV2 stage times** ([§AKAIENV2FLOOR](AKAIENV2FLOOR)). The fit starts at byte 40 and the
     helper clamped UP to it, so bytes 0..40 all returned 66 ms. A source asking
     for an instant filter attack got a 66 ms fade, which removed the entire
     transient and cost an evening.
  3. **`LFO_PITCH_FULL_CENTS`** ([§LFODEPTHRANGE](LFODEPTHRANGE)). `cents = 15.752*pct + 9.00`,
     and 9 cents at zero amount cannot be physical. Invisible above ~3% and the
     entire disagreement below it.
  4. **Cord amount** (this section). Amount 1 delivers 3.12 cents RMS where a
     linear unit is 7.6 — about **40%**. Linear from amount 2 upward; the step
     from 1 to 2 is five times where it should be two.

### The rule

**A law fitted over a field's middle should not be trusted at its first step.**
Every one of the four was found by someone measuring the bottom of a range that
had only ever been calibrated in its middle, and on this machine the first step
has been wrong every single time anyone looked.

That is a strong enough record to invert the default: **assume the first step is
anomalous until measured**, rather than assuming a fit extends to it.

### Consequence for the vibrato, which is where it surfaced

The measured depth for the octave-stack program is 7.35 cents RMS. It is not
reachable:

    amount -1 -> 3.12 cents   undershoot 2.4x
    amount -2 -> 15.96 cents  overshoot 2.2x

There is no byte between them. One cord's amount field does not resolve that
depth at this LFO rate and routing. Left at -1, because the complaint was "far
too extreme" and undershooting is the safer error — a gentle vibrato rather than
either a wrong one or none.

**Not compensated in code.** A correction factor on one byte of one cord, fitted
to a single measured point, would be exactly the kind of thing this week has
spent its time removing.

### AND THE FIRST STEP IS ASYMMETRIC IN SIGN — measured the next day

The 40% above was measured on the NEGATIVE side only, and that turned out to
matter. Sweeping the same slot on the same voices, one sign at a time:

    amount  +1   8.48 rms cents      amount  +2   20.84
    amount  -1   3.78                amount  -2   16.17
    amount  +1   8.48  (repeat, reproducible)

**+1 delivers 2.24x what -1 does**, converging to 1.29x at |2|. So the "40% of a
linear unit" claim holds going down and roughly does not going up.

**It reverses the conclusion, in the writer's favour.** [§FIRSTSTEP](FIRSTSTEP) said the
target of 7.35 rms cents was unreachable — between -1 undershooting 2.4x and -2
overshooting 2.2x. On the positive side `+1` delivers **8.48**, i.e. **+15%**.
So the converter's own value is very nearly right, and closer to the source than
the hand-set -1 that had been on the reference preset all afternoon. **The first
thing all day where the code beat the hand-built preset.**

**Consequence for the deliberate triangle-phase negation.** The E4B writer
negates a triangle LFO's cord because the E4XT's key-synced triangle rises first
where the source's falls first. At these depths that negation **costs more than
half the modulation**. If the phase inversion is worth keeping, the magnitude has
to be re-derived on the negative side rather than carried across — and at |1|
there is no negative value that reaches the target at all.

**Cause not established, and one obvious guess is excluded.** Two's-complement
rounding in the encoding would explain it, but `cord_amount_to_byte` is
symmetric about zero at these values: +0.00787 -> +1 and -0.00787 -> -1. The
asymmetry is in the machine, not in our arithmetic.

### One more instance of the rule, from the same measurement

**Measuring one side of a signed field is measuring half of it.** [§FIRSTSTEP](FIRSTSTEP)'s
own number was correct and its conclusion was wrong, because the sweep only went
one way. That belongs beside "a law fitted over a field's middle should not be
trusted at its first step" — the same failure, one axis over.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
