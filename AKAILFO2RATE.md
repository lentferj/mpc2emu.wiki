# §AKAILFO2RATE — LFO2 does not run at twice LFO1; every AKAI pan program is at half rate (2026-09-06)


**Measured by s3ked through PAN. §52's `LFO2 = 2 x LFO1` is refuted, and this is
its second failure in one day.** `AKAI_LFO2_RATE_HZ_PER_UNIT = 0.23708` in
`models/common.py` is a factor of two too large.

    PRG 5  amt  9  rat 18   swing 12.67 dB   peak 2.20 Hz
    PRG 8  amt 26  rat 37   swing 28.80 dB   peak 4.70 Hz
    NEG    amt  0           swing  0.28 dB   does not move
    POS    amt 40  rat 25   swing 77.20 dB   peak 2.99 Hz
    restore byte-identical: True

Ratios to prediction 0.515 / 0.536 / 0.504.

### The falsification is an absence, and that is what makes it strong

§52 documents a half-rate FFT artefact in its own analysis, so the obvious
objection is that this is the same artefact. It is not: **a subharmonic artefact
leaves the fundamental present.** At PANRAT 37 the predicted 8.77 Hz sits
**40.7 dB below** the 4.67 Hz peak — there is no energy where the law says the
LFO should be. Absence of predicted energy is much stronger evidence than
presence of unexpected energy.

### Likely mechanism — the centroid trap's twin

§52 measured LFO2 **through the filter**. A bipolar sweep presents *two*
brightness excursions per cycle to a detector responding to magnitude rather
than sign, so a filter-side measurement reads double. Measured through pan,
where balance is signed, the rate is LFO1's. Compare [§AKAISUSTSAT](AKAISUSTSAT)'s centroid
warning: same family, a detector that moves plausibly and measures something
other than what its name says.

### MEASURED 2026-09-06 23:45 — the constant is 0.11913

The sweep landed and the law is quotable:

    PANRAT   freq Hz   frames   resol   floor%   swing dB
        10     1.209     1498    0.07      0%     102.59
        20     2.378     1497    0.07      0%     102.06
        30     3.544     1498    0.07      0%      48.34
        40     4.762     1496    0.07      0%      30.22
        50     5.950     1497    0.07      0%      23.17
        60     7.147     1497    0.07      0%      19.33
        75     8.940     1496    0.07      0%      15.35
        90    10.741     1493    0.07      0%      13.16
        99    11.785     1495    0.07      0%      11.96
    NEG x3   0.66 / 1.11 dB -- no modulation
    restore byte-identical: True

    through origin   rate = 0.11913 * PANRAT
    with intercept   rate = 0.11921 * PANRAT - 0.0055 Hz    r2 0.999984

**The intercept worry is excluded rather than assumed away:** -0.0055 Hz, so the
law passes through the origin and the old factor of two was not an artefact of a
wrong intercept. Ratios: 1.990 against the refuted 0.23708, **1.004 against
LFO1's own 0.11867**. LFO2 runs at LFO1's rate.

`AKAI_LFO2_RATE_HZ_PER_UNIT = 0.11913` is now applied, with the provenance in the
constant's own comment rather than as a bare number — given what happened to the
last one. **Ceiling: 99 x 0.11913 = 11.79 Hz.** An 11.46 Hz source is still
representable at byte 96, with far less headroom than either party assumed.

**s3ked flagged an inconsistency in their own output and it should not be papered
over:** the swing column reports 102 dB at low rates while floor occupancy reports
0%, and those cannot both be true — a 102 dB balance ratio needs one channel far
below the floor, which the occupancy check says never happened. **So no depth
should be quoted from this run either.** The RATE is unaffected: frequency does
not depend on amplitude calibration, the resolution is 0.07 Hz, and the negative
controls sat at 0.66/1.11 dB. This is now the third independent reason
([§AKAILFO2RATE](AKAILFO2RATE)'s floor limit, eosed's, and this) that **a real depth metric has
to be built deliberately rather than derived from captures taken for another
purpose.**

Also recorded: `LFO2TRIG` is 0 on the swept program — the LFO free-runs rather
than locking to note-on, which is why 15 s captures give clean periodicity.

### Superseded: why it was not refitted immediately

150 usable frames at 0.67 Hz resolution. **The factor of two is unambiguous; the
constant is not.** §52's value has failed once already; a replacement resting on
three coarse points would be the next thing to fail. LFO2's rate is recorded as
**unmeasured**, the same status as the ENV2 filter route after [§AKAISUSTSAT](AKAISUSTSAT). A
proper sweep — many PANRAT values, long gated captures, negative control
repeated mid-sweep, and an explicit check for linearity **through the origin** —
is what should replace it. If LFO2 has an offset rather than a slope error,
§52's factor of two may be a fitted artefact of a wrong intercept.

### Live consequence

All three pan programs on `MX9 MPC8 01` run at half their intended rate. PRG 8
wants 8.7 Hz and gets ~4.4. Reaching 8.7 Hz needs PANRAT 73, not 37. This is a
fidelity defect in a bank on a card, awaiting the constant rather than a rebuild
decision.

### A correction of this project's own claim

Earlier the same evening this project asserted that s3ked's `PANRAT 37 -> 8.77
Hz` and our KRZ's parsed `lfo1_rate 8.7` were *"the same number arriving by two
routes that share nothing"*, and called §52 externally validated. **They are not
independent.** Both descend from the same source program; what agreed was our
conversion constant with itself. The *source* value 8.7 Hz was corroborated; the
constant that turns it into a byte was never tested by that comparison — and is
the thing that is wrong. A check confirming that a mechanism ran rather than
what it did, on the same day this project circulated that warning to two peers.
The claim reached two peer messages and two files before it was caught, by
s3ked, from the measurement side.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
