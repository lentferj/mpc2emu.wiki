# §WRITETWICEREADONCE — a field written in two places and read in one (2026-09-07)


Two defects shipped in one build, both caught by a peer reading the machine
rather than by any check inside the loop.

**1. A field written in two places and read in one cannot be caught by a round
trip.** The KRZ writer emits OUTPUT Gain on BOTH wires -- `0x53[13]` (upper) and
`0x52[13]` (lower). A baseline change moved `0x53[13]` to 6 dB and left
`0x52[13]` at 12 dB, so **every program shipped with mismatched wire gains**.
The reader reads only `0x53[13]`, so reader and writer agreed with each other
perfectly, the round trip was stable, and the machine had one wire 6 dB louder
than the other. **Self-consistency cannot detect an asymmetry it only sees one
side of.** It needed an instrument outside the loop -- a panel read of both
offsets, which cost seconds only because earlier RE had made reading both cheap.

**2. A prediction wrong by 12 dB, and why the precision made it recoverable.**
The writer's program-scope baseline is now SUBTRACTED from the per-sample gain,
because the level was previously written twice and every KRZ ran 18 dB hot. The
change was announced as **-6 dB**, from comparing the two baselines (18 -> 12)
and forgetting that the subtraction itself was new. The real change is the whole
**18 dB**, and a control route measured -17.88 dB.

    MX11: program scope +18 dB, sample gain   0  ->  machine level T + 18
    MX14: program scope +12 dB, sample gain -12  ->  machine level T

**A wrong prediction that is precise is worth more than a right one that is
vague.** "Expect it to be a bit quieter" would have absorbed 18 dB without
anyone noticing; "-6 dB" was falsifiable and was falsified within the hour, by a
route that no fix should have touched.

**3. A threshold calibrated against a level is not a threshold.** `measure.py`
flagged a note silent below an absolute **-60 dBFS**. When the column's level
moved 18 dB, programs sitting **28 dB clear of the run's own noise floor** --
plainly audible -- fell under the cut and would have been reported ABSENT. Now
floor-relative: silent means under 12 dB above the measured pre-roll floor, with
the old reading kept as `silent_abs` so earlier captures stay comparable. Same
species as the contamination flag that fires on quiet material and stays silent
on loud material that really is bleeding ([§RIGNOISEFLOOR](RIGNOISEFLOOR)): **both tested a signal
against a fixed margin instead of against the noise it must be distinguished
from.**

**4. A relative quantity stated as an absolute one.** The reader fix was
predicted to add "+22 dB"; that was the source's family SEPARATION, not a gain
any program receives. Each program gets its own Adjust plus its own Gain and the
two families move in OPPOSITE directions, so the separation shifts ~20 dB while
no single program moves near that. Measured on the AKAI target: organs -6.87 dB,
others +3.54 dB, no overlap -- **a prediction wrong on magnitude but right that
the effect would be family-differentiated, which is a different kind of wrong
from one that simply failed.**

**And a hold generalised past its own justification.** The KRZ-writer defects
were used to hold four captures, two of which are E4B- and MPC-sourced and
cannot touch the KRZ writer at all. The peer checked the reasoning against the
routes instead of accepting the instruction, and was right to.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
