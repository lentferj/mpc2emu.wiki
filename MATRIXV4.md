# §MATRIXV4 — the confidence score, rebuilt on measures that survived review (2026-09-04)


Jan asked for the confidence matrix to be rebuilt and re-measured with the MPC
added. Reading the old one first turned up why that is more than a refresh.

### The old score was already void, and its data has no signal without it

`worklist.py`'s own docstring, written 2026-08-22:

> Its `confidence` field is NOT [trustworthy]: that score weights
> `d_attack_oct` and the two spectral-centroid deltas, and **all three were
> withdrawn the same evening** — the attack scalar because two defensible
> definitions gave opposite signs, and the centroid because it follows each
> rig's noise floor rather than the sound.

Only four measures survived: silence, dropped notes, octave shift, tuning.

**And on those four, the 56 existing comparisons have essentially nothing:**

    silent                     0 of 56
    with dropped notes         0 of 56
    a tuning figure recorded   1 of 56   (and only inside prose, not as a field)

Its confidence range of 0.03-1.00 came **entirely** from the three withdrawn
metrics. `RESULTS.json` does not even store `d_cents` or `d_octave` as fields,
so the old data cannot be rescored -- it has to be re-measured, and the
measurement side has to start emitting them.

**So this is not "re-measure a table with better inputs". It is building the
first version of that table whose score means anything.**

### The rebuilt score

Five measures. The three withdrawn ones are still computed and reported BESIDE
the score, never inside it -- each is real and each is rig-dependent in a way
that makes a cross-machine comparison of it a comparison of rigs.

    SILENT          binary. Nothing else matters for a patch that does not sound.
    DROPPED NOTES   count; full penalty at 3.
    OCTAVE SHIFT    octaves; full penalty at 0.25 (3 semitones).
    TUNING          cents; full penalty at 50 (half a semitone).
    VELOCITY SWING  dB of v1..v127 error; full penalty at 12 dB.   NEW

**Velocity swing is in the score because [§VELHW1](VELHW1) established what it means
before it was used to judge anything** -- three machines, three formats,
agreeing with their files to within a tenth of a dB. That is precisely the
property the withdrawn three lacked.

**`confidence = 1 - max(penalty)`, not a weighted mean.** These failures do not
average: a silent patch is not redeemed by being perfectly in tune. The old
score's mean let one catastrophic measure be diluted by four good ones.

**The explanation names the DOMINANT measure first.** The old report listed
reasons in a fixed order, so the thing that actually set the score could appear
third, and a score whose reason has to be hunted for is one people stop reading.

    clean          1.00   12 cents      0.76   1 semitone     0.67
    25 cents       0.50   1 octave      0.00   silent         0.00
    swing 3 dB     0.75   swing 6 dB    0.50   swing 20 dB    0.00

### The tolerances are provisional and that is stated in the source

There is no distribution to fit them against -- see above, the old data has no
spread on any surviving measure. They are musical judgement written down openly
rather than a fit dressed up as one, and the rebuild's own results are the first
chance to calibrate them.

### The repeatability baseline, measured 2026-09-04

Same patch twice, nothing changed between:

    machine   swing delta   tilt dB/oct   shape dB RMS
    E4XT         0.062         0.020         0.145
    MPC          0.000         0.001         0.013
    K2000        0.004         0.009         0.082      (k2kremote)
    AKAI          --            --            --

The rig's own noise is **50x below the tilt tolerance and 21x below shape**, so
the spectral pair may enter the score. **This is the thing the three withdrawn
metrics never had** -- not a better metric, just the number that says how much
it moves when nothing changes.

**Two caveats, both from k2kremote and both narrowing what this licenses.** The
shape figures come from real multisampled notes whose own attack transient is
not identical between two triggerings of a sampler even in principle, so some
unknown part of 0.082-0.145 dB is the INSTRUMENT legitimately not repeating --
an upper bound on rig noise, which is the right way round for a threshold. And
all of these are back-to-back within seconds: they bound NOISE, not DRIFT over
a session. A drift run on an idle machine is scheduled; drift under load needs a
session with load in it.

### The velocity measure had to change, and the first version condemned the work

`compare_patch` first emitted `d_swing_db` -- the conversion's v1..v127 span
minus the source's -- and the score read it. On a real pair that scored:

    d_swing_db  -27.73 dB   ->  confidence 0.00, "check first"

**and the conversion was correct.** The MPC's law is logarithmic and every
target is dB-linear, so [§MPCVELSHAPE](MPCVELSHAPE)'s fit deliberately trades the bottom 30 dB
-- inaudible, below v32 -- for the range that is played. An endpoint-span
comparison scores that intended behaviour as total failure. The most carefully
verified change of the day would have been the worst cell in the table.

Replaced with **`velocity_rms_db`**: RMS of `(conv - src)` after removing a
constant offset, over v32..127 -- the same window and statistic the fit itself
was built with. Same pair, re-measured:

    velocity_rms_db  0.715 dB over 7 points   ->  confidence 0.94, "looks faithful"
    d_cents 0.0   octave_shift 0.0   tilt -0.192   shape 0.408

**And 0.715 dB is itself a cross-check.** [§MPCVELSHAPE](MPCVELSHAPE) predicted the fit's own
RMS error at **0.58 dB** from the arithmetic alone, before any hardware
existed. Measuring it through a real MPC, a real E4XT and a whole capture chain
gives 0.715. The arithmetic and the hardware agree on the size of a deliberate
approximation, which is a stronger result than either.

`d_swing_db` is kept as a diagnostic: it is the honest headline for a dB-linear
source and it names the fit's trade for a curved one.

### Scope of the rebuild

Nine rows, not six: the existing four sources plus **MPC**, which has never been
in the matrix -- so the format whose velocity law is least like the others
(amplitude-linear against three dB-linear targets) was the one never scored.

The MPC sources are picked to match the library's own distribution, measured
over 3,776 real presets rather than chosen by ear: 6 uniform 1.0, 2 uniform 0.0,
1 other uniform value, 1 mixed. A set over-weighting the mixed case would
flatter the per-voice work; one ignoring it would hide the only case a single
field cannot express.

~86 comparisons and ~172 captures across four machines. **The three MPC rows are
blocked** on the source rig: ch14 sounds but ignores velocity entirely, ch15 is
30 dB down, ch16 silent.

### The nine rows, built 2026-09-04

    e4b   -> krz     0.5 MB    10/10 zones over the up-pitch ceiling
    e4b   -> akai    0.9 MB
    krz   -> e4b     1.0 MB
    krz   -> akai    1.0 MB
    akai  -> e4b     1.2 MB    the S3000 originals (MX3)
    s1000 -> e4b     1.4 MB    the S1000 originals (MX4)
    mpc   -> e4b    29.4 MB
    mpc   -> krz    23.3 MB    13/163 zones over
    mpc   -> akai   51.7 MB    fits one AKAI partition, 60 MB cap

**`e4b -> krz` has EVERY zone above the up-pitch ceiling.** Not new breakage --
the same 24 kHz `_KRZ_RATE_FLOOR` limitation the AKAI material hit, and the old
matrix's `E4B original -> K2000` row was built under it too. Worth stating
because **that row's poor scores may have been measuring the floor rather than
the writer**, and the rebuilt score will now say so as dropped notes rather
than as a vague spectral difference. Left in rather than rescued: what the
shipping pipeline produces is what the matrix should measure.

### Three build faults, all mine, all found by checking the output rather than the code

**A sample drawn from the front of a sorted list is a sample of the sort key.**
The MPC selector scanned `sorted(rglob('*.xpm'))` and took the first 1,200 --
which inside `EXPANSIONS/` is two expansion packs. It returned six sources, ALL
uniform `VelocitySensitivity` 1.0, and filled none of the other three classes,
because none of them appear in that stretch of the alphabet. Re-ordered by a
hash of the path: same determinism, and the first 200 files now come from **40
folders instead of 4**. The class mix then matched the library's distribution
on the first try.

**The whole card instead of one volume.** `parse_akai_image` returns every
preset on the disk -- 157 -- and the matrix's "S3000 original" row is the six
programs in `MX3 S3000 OR`. Caught mid-run by the source line reading `akai 157
presets` where it should read 6. Converting the whole card would have produced a
much larger artefact under the same row name, which is the substitution that
makes two runs incomparable.

**Eight rows where the matrix has nine.** The S1000 row was simply never added:
the AKAI got one source key when it needs two, MX3 and MX4. The parser reads
S1000 `.P1` programs perfectly -- `_PROGRAM_TYPES` has included them since the
reader was written -- so the missing row was an omission in the build script and
not a format limitation. Found by counting the manifest against the row list
rather than by reading the code.

Implementation in `tools/matrix_score.py` and
`tests/re_banks/build_matrix_v4.py`, both untracked by project convention --
the design is here so it is reproducible without them.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
