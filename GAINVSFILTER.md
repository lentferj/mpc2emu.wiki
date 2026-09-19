# §GAINVSFILTER — quiet is not the same as over-filtered


**Status:** fixed 2026-09-05. Found by s3ked from the other side of the same
data.

A `gain_limited` guard was added to stop a peer's low capture gain being scored
as a converter defect. It fired when a key's lost cells lay below its surviving
ones — **which is equally true of an over-filtered key.** Tested against ch8:

    over-filtered baseline (key 84, 3 of 9 cells)   confidence 0.933
    the same program fixed (9 of 9)                 confidence 0.933

Identical. The guard built to prevent one false conclusion was manufacturing
another. s3ked hit the same fault through their own statistic: ch8's key 84
showed a **36.64 dB velocity span** that was six cells of noise floor, which
reads as an exceptionally expressive program rather than a broken one.

**FIRST ATTEMPT, REFUTED.** The discriminator proposed was: *a capture that is
merely quiet loses its globally quietest cells, so one absolute threshold
accounts for every loss; over-filtering loses cells at one key while a quieter
cell at another key survives.* **That is backwards** and s3ked refuted it
against the real ch8 capture within the hour:

    k36  floor -72.3   keeps 9/9, quietest kept -38.4
    k84  floor -72.6   keeps 6/9, losses -62.6 -60.3 -58.9, quietest kept -56.3

Every lost cell is quieter than every kept cell — one threshold near -57.5
explains all three losses — so the test reads the worst row in the set as a
gain-limited capture and excuses it.

**Why it fails structurally, which is worse than a bad example.**
Over-filtering attenuates the WHOLE key, so the filtered key's surviving cells
are dragged toward the floor along with the lost ones and the losses stay
globally quietest. The "quieter cell surviving elsewhere" signature only
appears when the two keys' ranges overlap near the floor — that is, when the
attenuation is MILD. **It disappears precisely as the fault gets worse.**

**And it had been "verified" against a fabricated case.** The test that passed
used a RECONSTRUCTED ch8 with key 84 at 3 of 9 cells rather than the 6 of 9 the
machine gave, with the ranges built to overlap. Real data was available and was
not used. Two of s3ked's eleven retro-audited conditions were decided by 0.2 dB
margins, which is noise.

**THE TEST THAT WORKS, and it does not involve the floor at all.** Capture gain
is **common-mode** across keys — lowering it moves every key equally.
Over-filtering is **differential**. So compare the keys at their LOUDEST
surviving cell, where nothing is lost and every reading is ~40 dB clear of the
floor, measured against the SOURCE per key so a legitimately quiet key is not
blamed:

    ch8 base ff49   k36 @v127 -18.7   k84 @v127 -26.0   ->  7.3 dB apart
    ch8 rule ff99   k36 @v127 -19.8   k84 @v127 -18.8   ->  1.0 dB apart

With one keygroup and identical parameters, 7.3 dB of top-end difference cannot
be capture gain. `TOL_LOUD_END_DB = 3.0` sits comfortably between the two.

> **If the keys disagree where nothing is lost, the disagreement is in the
> instrument under test; the floor can only ever hide that, never create it.**

**It immediately re-graded a row**: ch5 scored 0.852 under the original guard
and 0.000 under a corrected one, because its dropped cells were never
gain-limited either. The hardware evidence (|diff| 3.89 -> 0.45 on raising its
corner) had been in hand for an hour and had not been connected to the score
still excusing that row.

**The boundary, and it is the same bug one level up.** The test needs **at least
two keys in the record** — with one there is nothing to compare against. The
one-key case returns `gain_limited_undetermined` explicitly and **fails towards
penalising**: a visible false alarm is recoverable by looking, a silently
excused fault is not. **A guard that returns its default when it cannot decide
is not a guard.**

**The lesson that outlasts the fix.** Three successive guards were written here
in one morning, each to correct the last, and the first two were validated
against cases their author constructed. **The captures were on disk throughout.**
A discriminator tested only against its author's mental model of the fault will
encode that model's blind spot exactly.

### [§GAINVSFILTER](GAINVSFILTER) addendum — pair on the thing under test (s3ked, 2026-09-05)

The across-key form needs a per-key SOURCE reference, because two keys play
different material and the difference between them is mostly real. Our own
figures show how much correction that term is carrying:

    ch10   source spread between keys 36 and 84   +7.79 dB
    ch8    source spread                          +0.23 dB
    ch2    source spread                          -0.14 dB

ch10's whole apparent anomaly — a raw loud-end spread of 8.41 dB at the corner
we verified as correct — **is the material.** Normalised it reads 0.6 against
ch8's 7.0, so the distribution is bimodal with a gap rather than ambiguous.

**But a different pairing needs no reference at all: the SAME key, two
conditions, loudest cell.** Same key means same material, so there is nothing
to subtract; hold the capture gain fixed and gain is common-mode again, and the
only thing differing between the two sides is the byte written.

    condition change          k36 delta   k84 delta
    ch2  mv9 -> mv0             -0.04      +16.66    corner throttling k84
    ch8  ff49 -> ff99           -1.07       +7.17    corner throttling k84
    ch5  ff78 -> ff99           -0.01       -0.32    loud end already correct
    ch7  ff65 -> ff89 (Q0)      -0.37       +0.38    loud end already correct

Separation 0.38 to 7.17 — wider than the across-key form achieves *after*
normalisation.

**The general form, which outlives both statistics:**

> Prefer a comparison whose two sides differ only in the thing under test.
> When a measure needs a correction term, check whether a different pairing
> removes the need for one.

**Where each applies here.** The matrix score sees ONE converted state against
the source, so the across-key form is the only one it can compute and its
normalisation is doing necessary work rather than covering for a bad pairing.
**The card rebuild is different**: it produces a second converted state of the
same programs at the same keys, so the same-key pairing IS available there and
is the right way to verify the writer fix — old volume against new, no source
term, nothing differing but the bytes the writer emitted.

**Four corrections in one morning, two on each side, every one caught by running
a proposed test against captures that already existed** — none by reasoning
harder about the fault. The corner-placement result itself never moved through
any of it, because it rests on the measurements rather than on the statistic
used to summarise them.

### [§AKAICORNER](AKAICORNER) caveat — every reading was patched RAM, not written output

**s3ked, 2026-09-05.** Every condition behind this note, and every reading in
their §171-§178, set parameters by SysEx on a program already resident in RAM.
**None exercised the writer.** The rule is verified as a rule — those corner
values do what the measurements say on that machine — but nothing here tests
that `akai_s3000_writer` actually emits them.

That is precisely the gap `env2_depth` fell through this morning
(§AKAIENV2GATE): a value can be right in RAM, and the code that generates it
wrong, and no amount of RAM-side measurement will show it. **The card rebuild is
the only test that closes it**, and its procedure is in TODO.md.

A test that never runs the code under test is measuring the machine, not the
converter. Both are worth measuring; they are not the same measurement.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
