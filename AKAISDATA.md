# §AKAISDATA — we write 0 into the sample-data address; it is a real deviation with no effect (2026-08-18, CLOSED — COSMETIC)


**Found by doing what s3ked suggested:** diff a looped sample header against a
one-shot of identical length and identical PCM, and see what differs beyond
`SPTYPE` and the loop record. Ours differ in 10 bytes; **the machine's own saved
pair differ in 14** — and the four extra are `0x10` and `0x16`–`0x18`.

### The field

`0x16`–`0x18` is a little-endian **u24 sample-data address**. From the machine's
own `XCROSS 1` save, four samples of 882000 frames each:

```
NOISE W 1SHO   131072
NOISE P 1SHO  1013072    +882000
NOISE W LOOP  1895072    +882000
NOISE P LOOP  2777072    +882000
```

The advance is exactly the frame count. **We write 0 in every sample we produce.**

### The corpus is unanimous

12965 factory sample headers across 8 discs:

```
0x16-0x18 == 0     0        0.0%    <- what WE write, in 100% of ours
0x16-0x18 != 0     12965  100.0%
```

Rule derived from 5097 consecutive pairs, each hypothesis tested independently
rather than first-match (the first attempt cascaded through alignments and made
64 look like 42%):

```
delta == frames rounded UP to a multiple of 64     97.1%
delta >= frames                                    97.9%
```

The volume's first address is commonly `0x300100` or `0x000100` — a base plus
`0x100`.

`0x10` also differs: the machine writes **0 for a one-shot and 1 for a loop**,
where we write 1 unconditionally.

### THIS DOES NOT EXPLAIN s3ked's RULE, and saying so is the point

s3ked established that a **looped** program plays the sample loaded immediately
*before* the one it names, while one-shots are correct. If the machine simply
trusted our stored 0, every looped sample would play from the pool base — i.e.
all of them would play slot 0's audio. Checked against both observed load orders:

```
forward order,  slot 0 = W1S (white)   predicts 122 -> white    observed PINK
reversed order, slot 0 = PLP (pink)    predicts 123 -> pink     observed SILENT
```

It fails in both. So this is a **real deviation and a separate defect**, not a
demonstrated cause. Recorded that way deliberately: this is the third hypothesis
of the evening for [§AKAILOOPCROSS](AKAILOOPCROSS) and the previous two — the duplicate name, and
the zone pointer at `+0x16` — were both killed by measurement after looking
compelling. A 100%-versus-0% corpus split is the most striking evidence produced
all night, and it still does not predict the observation.

### MEASURED: a plausible address changes nothing

`SDADDR` and `SDZERO` are identical discs but for this field. Captured minutes
apart in one session:

```
            prg  names      SBADD   peak dBFS   period   sounding
SDZERO       94  LOOP 3S    36888       -71.7      --     SILENT
             95  LOOP 4S    36900        -8.5   4.000     its OWN
             96  LOOP 5S    36912        -7.9   5.000     its OWN
             97  LOOP 7S    36924        -8.0   7.001     its OWN
SDADDR       90  LOOP 3S    36888       -72.8      --     SILENT
             91  LOOP 4S    36900        -8.2   4.000     its OWN
             92  LOOP 5S    36912        -7.9   5.000     its OWN
             93  LOOP 7S    36924        -8.0   7.001     its OWN
```

Same periods to three decimals, same SBADD, same silence at slot 0. **The field
is written by every factory sample and read by nothing we can observe.** Closed
as cosmetic; the prediction above — that trusting a stored zero could not explain
the observations — held.

`0x10` (0 for a one-shot, 1 for a loop, where we write 1 unconditionally) is
still worth correcting for correctness against the machine's own example, and is
equally unlikely to change behaviour.

### What to do about it (superseded by the measurement above)

**Not simply "write the address".** The values are plainly RAM-pool positions:
the machine's own start at 131072, factory discs start at `0x300100`, and neither
is a disc-format constant. The machine must recompute them on load, or nothing
would ever load into a differently-filled pool. So the open questions are:

1. does the machine recompute unconditionally, in which case our 0 is harmless
   and this is cosmetic?
2. or does it recompute only for one-shots and trust the stored value for loops —
   which would tie this to [§AKAILOOPCROSS](AKAILOOPCROSS) after all, though not by the simple
   mechanism ruled out above?

**Cheap test, no crossing:** write a bench sample carrying a *plausible*
`0x16`–`0x18` (base `0x100`, advancing by frames rounded to 64) and see whether a
looped program that names it plays correctly. If it does, this is the bug and the
fix is to compute the field. `0x10` should be corrected regardless — writing "one
active loop" on a one-shot is wrong by the machine's own example and costs
nothing to fix.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
