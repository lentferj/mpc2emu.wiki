# §ATTACKSHAPE — "attack time" means different things on the MPC and the E4XT


**Measured 2026-09-05, both ends on hardware.** This started as a scoring
artifact and turned into a real converter finding, so read the second half even
if the first half is all you came for.

### The scoring artifact (not a bug)

Channel 5 scored `UNMEAS` on E4XT and AKAI. The program's amp attack is
**5.58 s** and the measurement note is **1.2 s**, so every machine was being
judged on the first ~2 % of a ramp. Nothing was wrong with the conversion; the
note was shorter than the envelope. **A program whose attack exceeds the
measurement note cannot be scored by that note** — the fix is a longer note,
not a writer change.

### The real finding

With 14-second notes, both ramps normalised by their **own** nominal attack
time (MPC measured here; E4XT measured by the `eosed` session at rate 89 and
rate 94, whose curves collapse onto each other and thereby confirm the
rate→seconds mapping):

    t / T_nominal    MPC raw   MPC smoothed      E4XT
        0.10          21.6 %       15.1 %          1.67 %
        0.25          31.9 %       28.5 %          1.97 %
        0.50          59.0 %       55.8 %          6.67 %
        0.75          69.3 %       70.1 %         17.97 %
        1.00          90.4 %       73.8 %         28.08 %

**TREAT THESE AS ORDER-OF-MAGNITUDE ONLY — see the contamination note below.**

**The same nominal attack value does not produce the same ramp.** At its own
attack time the MPC has delivered 89 % of amplitude; the E4XT has delivered
28 %. The E4XT curve is strongly convex, the MPC curve is closer to linear —
at 1.25 s the MPC sits at 32.9 % against a linear prediction of 22.4 %, while
the E4XT sits at 2.0 %.

So **copying the attack time across is not a faithful conversion.** It is
faithful to the number and not to the sound, and the error grows with the
attack length: negligible on a 20 ms attack, ~24 dB on a 5.58 s one.

### Budget for the ch5 deficit (~35 dB in a 1.25 s window)

    shape difference at 1.25 s      24.4 dB   measured, both ends
    asymptote difference             2.9 dB   eosed, held to completion
    ---------------------------------------
    accounted                       27.3 dB
    residual                        ~8   dB   NOT yet explained

**The residual is real and open.** Do not describe this item as closed.

### What is NOT yet known — required before any writer change

The E4XT table above stops at `t/T = 1.0` because that is what was reported,
not because the data stops: those captures are 14 s ≈ 2.5 T. **Ask `eosed` for
the same normalised table out to t/T = 2.5.** Without it there is no measured
crossing point and therefore no defensible correction factor — the natural fix
(scale the E4XT attack down so the two curves meet at, say, 50 % amplitude)
needs to know where the E4XT actually reaches 50 %, and it is somewhere past
1.0 T where we currently have no points.

**Do not implement a correction factor from the five points above.** They
constrain the shape only over the first attack period, and the whole question
is what happens after it.

### Trap this cost, again

The first run of this measurement used `sched['t_on']`, which was `0.000`,
while the audio started at **1.55 s**. Every number came out wrong in a way
that looked physically interesting (a ramp that appeared to start with two
digitally-silent seconds). See [§ANCHOR](ANCHOR): the MIDI-to-audio offset is a property
of the rig, and it must be taken from the audio, never from the schedule.


---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
