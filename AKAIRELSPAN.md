# §AKAIRELSPAN — the release is the one stage whose endpoint neither machine defines, and we matched seconds across it (2026-08-24)


**Status:** **FIXED AND HARDWARE-CONFIRMED, 2026-08-24 19:01.**
**Found by:** Jan by ear ("the release is a bit too short on the EMU"), held
through [§E4BNAMEDEDUP](E4BNAMEDEDUP), then confirmed by eosed on the clean load.

### Confirmed on the machine, on a converted bank

The recalibrated conversion loaded and measured. Identification first, read off
the machine rather than assumed: **Rls1 = 80 on all three sustaining voices**,
no mixture, where they read 69 this afternoon.

        keygroup  note  semis    dB/s   resid    vs source 15.224
        low        40     -8    15.30   0.44        +0.5%
        mid        66     +6    14.59   0.20        -4.2%
        top        76     +4    10.12   2.57        (see below)

**0.5% and 4.2% against the source machine, where it was 87% before.** Same
notes on the old bank read 27.17 and 28.21, so the new bank is **1.78x and
1.93x slower** — the correction is the size the arithmetic predicted.

And it reached the audio. Time from note-off to within 6 dB of the floor,
whole preset, same rig and gain as the pre-erase reference captures:

        note   reference   old conv   NEW      new/old
          26    0.05 s      0.84 s    1.37 s   1.63x
          40    0.03 s      0.88 s    1.31 s   1.49x
          52    0.02 s      0.90 s    1.56 s   1.73x
          64    0.03 s      1.14 s    1.84 s   1.61x
          72    0.19 s      1.30 s    2.64 s   2.03x
          84    0.20 s      1.17 s    1.36 s   1.16x

### The two numbers that are NOT rates, and both were predicted before the run

**Top keygroup, residual 2.57** against 0.20-0.44 elsewhere. That is
[§E4BFENVUNIT](E4BFENVUNIT)'s caveat behaving exactly as written: the filter release runs at
its own fixed rate, so on a *slower* amplitude fall it finishes early and bends
the curve. Same signature as the 6-7% slow-byte divergence in the both-subjects
skeleton. **A prediction that a number would not be the envelope's, confirmed,
is a result and not a miss.**

**Note 84 at 1.16x** against 1.49-2.03x everywhere else. Note 84 is +12 from
the top keygroup's root — outside the ±11 window where the envelope dominates.
Everything inside that window moved by 1.5-2.0x; the one note outside it barely
moved. **The exception falls exactly where the caveat said it would**, which is
better evidence for the caveat than for a defect.

The 4.2% on the mid keygroup is the only thing left, and it is smaller than the
filter's contribution at those pitches. Not worth chasing until someone measures
the filter release direction ([§E4BFENVUNIT](E4BFENVUNIT)).

### The reference preset is not ground truth for a release

Kept because it is the trap this entire day started inside, and it survives the
collision that made it visible.

Look at the reference column: **0.02 to 0.20 s**, against the faithful
conversion's **1.3 to 2.6 s**. Two orders of magnitude, and **both are correct
for what they are.** The reference is a hand-built library preset; its samples
carry loop-in-release clear; it was never trying to imitate the source machine.

So it cannot be ground truth for a release, and **using it as one would condemn
a correct conversion.** That is close to what happened: five of six voices Jan
judged were bound to that preset's samples ([§E4BNAMEDEDUP](E4BNAMEDEDUP)), and the verdict he
formed — "the release is too short on the EMU" — was accurate about the audio
reaching him and wrong about what produced it.

**A reference is ground truth only for the quantities it was built to
reproduce.** Ours was built for a byte-identical A/B of *samples* across two
machines. Nothing about it makes it authoritative on an envelope, and nothing
in its file says so.

Jan reported this twice and it survived the collision that invalidated
everything else he heard that session. It is real, it is the last surviving
half of his verdict, and it is arithmetic rather than taste.

### The measurement

s3ked has the source at **15.224 dB/s**. Our own AKAI law agrees to within a
percent — RELSE1 75 gives `23042.3 * exp(-0.09754 * 75)` = **15.33 dB/s**, so
the read side is sound. eosed then measured what the E4XT actually does with
what we wrote: **27.19 to 28.64 dB/s** across seven of nine keygroups. About
**1.8x too fast**, which is exactly the direction of "too short".

### Why it is the release and not the decay

Both stages go through the same span-aware machinery, so the obvious guess is
that both are wrong. They are not, and the asymmetry is the diagnosis. Span
that each side believes it is travelling, at the same sustain setting:

        SUSTN1   decay span (ak / e4)      release span (ak / e4)
          20      47.93 / 48.42   1.01      12.14 / 49.40   4.07
          40      35.80 / 36.85   1.03      24.27 / 60.97   2.51
          60      23.66 / 25.27   1.07      36.41 / 72.55   1.99
          75      14.56 / 16.78   1.15      45.51 / 81.04   1.78
          90       5.46 /  7.52   1.38      54.61 / 90.30   1.65

**The decay agrees to within 1-7% over most of the range; the release is out by
1.6x to 4x.** The decay runs peak to sustain, and the two machines' sustain-level
laws genuinely agree about where the sustain sits. The release runs sustain to
*silence* — and 60.07 dB (AKAI: 0.60676 x 99) against 97.82 dB (E-MU: the level
law evaluated at byte 0) is a disagreement about **a number neither of us ever
measured**. Both are parameter-scale artifacts. Neither is a floor anyone put a
meter on.

That is why Jan heard a wrong release and a right decay, and it is the reason
to trust this diagnosis over the several that did not survive that session.

### The fix, and why it is not "pick a span"

Seconds are the wrong interchange currency for this one stage. The rate laws
are hardware on both sides; the spans are fabricated on both sides. So carry
the **rate**.

Concretely: `Envelope` gains an optional `release_rate_db_per_s`, defaulting to
`None`. A reader that knows its machine's rate law sets it; a writer that knows
its own consumes it directly and skips the span arithmetic entirely; everything
else is untouched because `None` means "seconds are all I have". Additive,
exact for rate-machine to rate-machine, and it leaves the MPC path — where the
source really does specify a duration — alone.

**What must NOT be done here is to unify the two span constants.** Making the
AKAI reader use 97.82, or the E4B writer use 60.07, would make the round trip
self-consistent while leaving both sides asserting a floor neither measured.
The numbers would agree and still be invented.

### The consequence for the decay, which is smaller but not nothing

The decay ratio is not flat — it reaches **1.38x at SUSTN1 90 and 1.83x at 95**,
because the two sustain-level laws diverge as they approach the peak. Both
spans are small there, so the absolute error in seconds is small, and it is
recorded rather than fixed. It is a separate item from this one and should not
be folded into the same change.

### Do not fix this without [§E4BRATEANCHOR](E4BRATEANCHOR)

The two errors are in **opposite directions** and partly cancel: the span error
makes the release too fast, the stale rate anchor makes it too slow. Wiring the
span fix alone would move the result by less than the arithmetic predicts and
leave roughly 18% behind, which would look like the fix half-failing.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
