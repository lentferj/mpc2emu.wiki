# §RAMPSUBJECT — the ch5 ramp numbers are contaminated; measure on a sine


**Correction to [§ATTACKSHAPE](ATTACKSHAPE), same day (2026-09-05), before anything was built
on it.** The ramp comparison in [§ATTACKSHAPE](ATTACKSHAPE) was measured on `the ch5 slow-attack pad`,
which is **amplitude-modulated material**, and that invalidates the precise
numbers on both ends.

`eosed` found it first on the E4XT: past `t/T` ≈ 1 the bin level is set by the
program's own modulation (period 0.70 s) and not by the attack, so there is no
stable asymptote to normalise against. Their two capture rates, which collapse
onto one curve below `t/T` 0.75, **diverge exactly where the answer was
wanted** — the 50 % crossing reads `t/T` 1.129 at rate 89 and 0.879 at rate 94,
28 % apart on the same envelope and the same material.

**Checked here on the MPC side rather than assumed, and the same fault is
present.** The sustained section autocorrelates at lag 0.17 s with 11.7 dB
peak-to-trough. Re-reading each point with ±0.35 s smoothing moves them:

    t/T 0.10   -6.5 points      t/T 0.75   +0.8
    t/T 0.25   -3.4             t/T 1.00  -16.7   <-- worst
    t/T 0.50   -3.2

**So the MPC `t/T` 1.00 point is not trustworthy either**, and the 24.4 dB
shape gap quoted in [§ATTACKSHAPE](ATTACKSHAPE) inherits that uncertainty.

### What survives

The **direction and rough size** survive: 15 % against 1.67 % at `t/T` 0.10 is
an order of magnitude, far larger than a 17-point contamination. The MPC ramp
really is much faster than the E4XT's for the same nominal attack value, and
[§ATTACKSHAPE](ATTACKSHAPE) is still a real finding.

**What does NOT survive is any number precise enough to build a correction
factor from.** The TODO gate stays closed.

### The fix, and why it is the right subject

Measure the ramp on **a single steady sine sample**, one preset per attack rate
(0/40/70/89/94/110). No modulation to contaminate the bins, no asymptote
ambiguity, readable to any `t/T`. `eosed`'s point, and it is the correct one:
*`the ch5 slow-attack pad` was never the subject this measurement wanted* — it was only
the preset under investigation for a different reason.

### [§ANCHOR](ANCHOR), in both directions on one afternoon

- **Mine:** took the anchor from the schedule, which said `0.000` while the
  audio started at 1.55 s.
- **Theirs, nearly:** onset detection on the *subject* returns 4.36 s at rate
  89 and 5.62 s at rate 94 — because on a slow-attack sound the first audible
  energy is not the note-on, it is where the ramp crosses the threshold. That
  would have put the anchor 2.7 s late and produced a beautifully wrong ramp.

**So "take the anchor from the audio" needs its qualifier: from a fast-attack
reference captured in the same geometry, never from the note being measured.**


---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
