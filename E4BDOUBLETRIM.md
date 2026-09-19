# §E4BDOUBLETRIM — the velocity-pivot trim is written TWICE (CONFIRMED, FIXED)


**CONFIRMED IN THE SHIPPING PATH 2026-09-06 18:00 (eosed, S3-E4 pre/post, one
session, both discs resident).** The fix does what it should and overshoots
nowhere.

    preset  trim   predicted   largest observed   keys risen
    P000    -16      12.34          1.64            1/5     <- unexplained
    P001    -20      15.44         14.90            3/5
    P002    -29      22.46          0.02            0/5     <- voice is out of grid range
    P003    none      0.00          0.06            0/5     <- byte-identical control
    P004    -16      12.34         12.20            5/5
    P005    -20      15.44         14.84            4/5

**Both directions of the falsifier pass.** The most negative change anywhere is
−0.05 dB across all 30 cells, so nothing lost a trim it needed; and P003, which
is byte-identical between the builds, moved 0.06 dB. Velocity swing is preserved
within 0.12 dB on five presets.

**"30 voices unchanged" was the wrong count — only SIX voices change.** The rest
are single-zone and keep their trim by design. Of the six, one (P002 v10, keys
88-127) is not reachable by a grid that stops at key 84, which is why that preset
reads 0.02 dB. That is the grid's range, not the fix's effect.

**P000 is open.** Its changed voice spans all five grid keys with the same
−16 → 0 as P004, and P004 delivered 12.20 dB across all five while P000 gave
1.64 dB at one. Same structure, different outcome; not explained.

**A predicted magnitude was withdrawn here too.** "~29 dB" was recorded as the
expected rise; that is KR-E4's trim size borrowed onto a row whose trims are
−16, −20 and −29. Structure right, number imported from the wrong row.

**A falsifier recorded here was also wrong.** "A static per-voice offset cannot
change a preset's key-response shape" holds only when the voice spans the whole
measured range. Most of these do not — P001's changed voices start at key 51,
P005's at 45 — so the shape legitimately moves. The fix is not impugned; the
test was.

**CROSS-SESSION STABILITY IS NOW A NUMBER, NOT A CAUTION (§G0).** MATRIX6
measured this morning against MATRIX6 measured tonight, same 30 cells, across a
card removal, two re-seats, a bank reload and eight hours:

    mean -0.009 dB   sd 0.034   max |diff| 0.12 dB   cells over 1 dB: 0

This retroactively licenses cross-session comparison on this bench rather than
undermining it, and it means a pre/post does not strictly require both discs
resident — though having them resident is still cheaper than arguing about it.

**Found 2026-09-06 by byte-diffing two voice blocks, after every named field on
both sides had been excluded. Awaiting one hardware test.**

### How it was found

`eosed` localised the ~37 dB KRZ→E4B attenuation by swapping sample assignments
between a loud preset and a quiet one:

    organ preset + organ sample   -16.57      pluck preset + pluck sample  -56.46
    organ preset + PLUCK sample   -28.31      pluck preset + ORGAN sample  -51.60

**The attenuation travels with the PRESET, not the sample** — 35 dB decided by
which preset a sample sits in. Every named field had been read on both sides and
matched. Their suggestion, and it was the right one: **diff the raw voice blocks
rather than comparing fields either of us knows how to name.**

### What the diff shows

Two voice blocks, 29 differing bytes of 352:

    offset  54   pluck 213   organ 0     vpar[54], the VOICE volume
    offset 299   pluck 213   organ 0     zone entry 1, byte 15
    offset 321   pluck 213   organ 0     zone entry 2, byte 15
    offset 343   pluck 213   organ 0     zone entry 3, byte 15

**213 signed is −43, and `e4xt_volume_byte(-32.25)` is −43.** The trim is written
to the voice volume **and** to every zone volume:

    e4b_writer.py:637   entry[15] = e4xt_volume_byte(_offset_level_db(zone.volume, level_offset_db))
    e4b_writer.py:955   vpar[54]  = e4xt_volume_byte(_offset_level_db(_vol,        level_offset_db))

### The zone bytes ARE live — an argument this side got wrong

This side first claimed `eosed`'s A→C comparison showed the zone bytes inert.
**That was wrong: A→C removes the cord as well, so it measures the cancellation,
not the zones.** The correct isolations from the same three points:

    A -> B   zones removed, cord HELD    +29.45 dB    the zone bytes ARE live
    B -> C   cord removed, zones held    -29.51 dB    the cord is live
    A -> C   both removed                 -0.06 dB    they cancel

So the comment at `:953` may well be right about the zone bytes. **What remains
open is whether `vpar[54]` ALSO attenuates**, which no reading on either side
has settled: it is VOICE scope and `eosed` can find no editor-protocol route to
it (`SAMPLE_ZONE_SELECT` set past the last zone is a no-op).

### What supports the hypothesis, and what does not

**Does not:** a three-point model of the double-write fitting to 0.10 dB. An
equally good fit exists with **no `vpar[54]` term at all** — the two differ only
in an "intrinsic level" that nothing independently measures. `eosed` caught that
in their own work before sending it, with the confirming conclusion already
written.

**Does:** the swap test. The organ sample played through the *pluck* preset —
whose trim and cord provably cancel — lands **35 dB below** the same sample in
the organ preset. If the only attenuations were the zone trim and the cord, and
they cancel, that swap should have landed near the organ's level. It did not.
*Caveat: the two presets play that sample at different pitches (350 Hz against
132 Hz), so some of the 35 dB is transposition — not all of it.*

### The arithmetic, and the prediction

    written:   -32.25 dB at vpar[54]  AND  -32.25 dB per zone
    restored:  +32.0 dB by the Vel+ -> AmpVol cord, ONCE
    net if both apply:  about -32 dB extra

**~32 dB is the residual**, to within the ±3.5 dB per-key sample difference.

> **Test: set the VOICE-scope volume to 0 on a trimmed preset, leaving zones and
> cord as shipped. The level should rise ~32 dB.**
> If it does not move, `vpar[54]` is inert too and this line collapses.

### Scope

In `MXKR.KRZ`: **9 of 18 voices carry a trim, all of them multi-zone**, so all
receive both copies. Trim range −29.23 to −32.25 dB. Any source whose velocity
swing triggers the pivot trim is affected on the E4B path.

### The byte discrepancy, resolved — and it was the wrong subject again

`eosed`'s machine read gave P000's volume byte as **−39**; this side's first
diff showed **−43**. The diff had picked **v1** (base −32.25) because it was the
first voice whose zones matched "PLUCK-LO", and several do. P000 is **v11**:

    v11   base -29.23   vpar[54] = 217 (signed -39)
          the same -39 at zone offsets 299, 321, 365

**Machine read and file diff agree once they are about the same preset**, and
the double-write is real for the preset actually measured. **That is the
wrong-subject error twice in one hour from this side** — first `A13` for a key
it does not cover, then v1 for a preset nobody measured.

### CONFIRMED ON HARDWARE, and fixed

`eosed` zeroed `vpar[54]` alone on the resident preset — four bytes changed,
everything else identical, the original re-sent and verified byte-identical
afterwards:

    A  as dumped         v1 -82.81   v64 -70.92   v127 -56.55
    B  vpar[54] zeroed   v1 -56.31   v64 -41.54   v127 -27.04

    +29.50 dB at v127; velocity ramp 26.26 -> 29.27 dB, preserved and FULLER
    because A's v1 had been sitting on the floor

**So the E4XT applies `vpar[54]` in addition to the per-zone byte 15.** The trim
lands twice, the `Vel+` cord restores it once, and every trimmed multi-zone
preset shipped about 29 dB quiet. The comment at `:953` claiming the multi-zone
case "simply doesn't use these bytes" was wrong and has been replaced by this
measurement.

**Accounting closes:** 37 dB measured, 29.50 dB this, the remainder sample and
pitch difference.

### How the field was located, which is the reusable part

Three separate ablations had already "cleared" the trim, because **id 39 is
SAMPLE_ZONE scope** — every route through the parameter interface zeroes only
the copy the cord already cancels. The voice copy is unreachable from that
interface (selecting past the last zone is a no-op, 0.02 dB).

**So the scope limit became the instrument:** zero everything id 39 *can* reach,
dump, diff, and whatever still decodes to the trim value is what it cannot.
Offsets 70 and 468, differing by exactly the voice-block stride (760 − 362 =
398). **That identification rests on the dump's own structure, not on any
writer's indexing** — which is why it succeeded where this side's byte diff
named a byte from our own layout and picked the wrong voice.

### The fix, and why it is conditional

    vpar[54] = e4xt_volume_byte(_vol if _multi else _offset_level_db(_vol, level_offset_db))

`_vol` is already pre-set to 0.0 for a multi-zone voice, so the fix is to stop
re-adding the offset there. **A SINGLE-zone voice has no zone byte in play and
must keep the trim** — an unconditional removal is wrong in general, and was
only harmless on this bank because every trimmed voice is multi-zone.

Regression test added, confirmed to fail with the fix reverted. The fixture
needed a *pivot mismatch* (source rotating about 127 against `Vel+` anchored at
0) before it produced a trim at all — the trim exists only because of that
mismatch.

### Which material can and cannot check the fix

**On the bank where the bug was found, the right fix and a wrong one emit
identical bytes** — all nine trimmed voices there are multi-zone, so an
unconditional removal passes every check that material can run. That is the
second time in this investigation that the material at hand could not
discriminate two candidates.

**Material that CAN discriminate exists and is already in the column:**

    source      voices   trimmed   trimmed AND single-zone
    MXKR.KRZ        18         9          0     cannot discriminate
    MXS1.hda         6         6          0     cannot
    MXS3.hda        36        36         30     DISCRIMINATES
    MXE4.E4B        10        10         10

**30 of `MX9 S3-E4`'s 36 trimmed voices are single-zone.** Those have no zone
byte, so `vpar[54]` is the only place their trim can live, and an unconditional
removal would make all 30 about 29 dB too LOUD.

**The rebuild's byte counts are exactly the multi-zone subsets**, which is the
file-side proof the conditional is right:

    MX9 KR-E4     9 zeroed of  9 trimmed   (9 multi-zone,  0 single)
    MX9 S3-E4     6        of 36 trimmed   (6 multi-zone, 30 single)
    MX9 S1-E4     6        of  6
    MX9 MPC-E4   12

**So capture `S3-E4` before `KR-E4`:** 30 voices must be UNCHANGED while 6 rise.
That test can fail in two directions; KR-E4's uniform rise only checks that the
fix does something.

**An extra observable from the diff, independently found by `eosed`: every
changed byte goes TO zero and none lands on a non-zero value, in any of the four
rows.**

    MX9 S3-E4     6 changed   -29 x1, -20 x3, -16 x2   all -> 0
    MX9 S1-E4     6 changed   -16 x6                   all -> 0
    MX9 MPC-E4   12 changed   -18 x7,  -7 x5           all -> 0

**So the fix only ever REMOVES a trim.** A bug that *added* one somewhere is
ruled out by the diff alone, without the machine — which is the other direction
an unconditional edit could have gone wrong.

### The general form, worth more than this bug

**After a fix, do not measure the subject with the biggest expected effect.
Measure the one where the plausible wrong answers fall on OPPOSITE SIDES of the
right one, and prefer material that exercises the branch the fix added.**

`KR-E4` asks only whether the fix did something. `S3-E4` asks whether it did the
right thing to the right voices, and can fail as an overshoot (30 voices too
loud) or as a no-op.

**Three times in this investigation the material at hand could not separate two
hypotheses:** a three-point model against its rival, the conditional fix against
the unconditional on `KR-E4`, and the trim ablations that were all zeroing the
same reachable copy. **Each time the answer was a different SUBJECT — never a
better fit or a tighter argument.**

### The file/machine asymmetry, which will recur

**Nine bytes in the file correspond to four on the machine.** The E4B stores the
voice volume as one signed byte; the SysEx dump uses a two-byte pair. **Neither
an offset nor a count survives the crossing between the two views** — only the
structural relation does, which is why the voice-block stride identified the
field and a file-derived offset did not. Do not quote byte positions across that
boundary without saying which view they are in.

### Scope: the entire E4B column was affected

Rebuilt through the fixed writer, trim bytes zeroed per row:

    MX9 KR-E4     9 voices
    MX9 S3-E4     6
    MX9 S1-E4     6
    MX9 MPC-E4   12
    ------------------
                 33 voices shipping ~29 dB quiet

**Any source whose velocity swing triggers the pivot trim is affected on the E4B
path**, so this is a shipping-path defect and not a matrix artefact. The
`CD2-MATRIX6.iso` currently on the E4XT card predates the fix.

**How to read the pre-fix captures** (`krE4/`, `s3E4/`, `s1E4/`, `matrix6/`):
they are **not wrong as measurements** — they are a correct record of what that
build produced. What they cannot be read as is conversion fidelity. **And
because the split is per-preset rather than per-row, no constant repairs them**;
the files have to be re-taken, not adjusted. Relative shape within a preset
still reads; absolute level across presets does not. They are kept rather than
cleared: once the medium is rewritten there is no route back to the pre-fix
state and this is the only recording of it.

### The earlier test bank



    ~/temp/matrix_v7/rows/MX9 KR-E4 NOV54/KRE4NOV54_01.E4B

Emitted with the `:955` write removed and `:637` untouched:

    shipped vs test: 1027938 bytes each, NINE bytes differ
        213 (signed -43) -> 0   x6
        217 (signed -39) -> 0   x3
    zone volume in both banks: -29.55 dB   (verified unchanged after the build)

**Only the voice-level copy is gone, on the nine trimmed voices.** Predict the
trimmed presets return ~29 dB louder and keep their velocity ramp. **If they are
unchanged, `vpar[54]` is inert and this section is dead.**

**THE TWO FILES ABOVE ARE NOW BYTE-IDENTICAL (2026-09-06, same md5).** The row
build was regenerated at 15:36 after the writer fix landed, so it emits exactly
what the hand-edited 15:25 test emitted. The nine-byte difference recorded above
was true of the build it was measured on and is false of the files now on disk.
**Do not run this as an A/B on the next disc: it would read as identical and
meet the falsifier above spuriously.** The pre-fix control survives only on the
resident `CD2-MATRIX6.iso` and in the kept captures — which is a reason to take
what can be taken from the resident bank before it is overwritten.

**Per-preset trim, read from the file** (E4P1 walk, voice record 284 fixed +
n_zones x 22, trim at zone offset 15). It is not one constant but two, so no
single-figure correction is right for every preset:

    E4B slot   1   2   3   4   5   6   7   8   9  10  11  12
    zone b15 217 213 217   0   0   0   0   0   0 213 213 213
    trim dB  -29.55 / -32.54 on the nine trimmed voices, 2.99 dB apart

**These are slots in the E4B file, not source positions** — the trimmed six are
slots 1,2,3,10,11,12 while the six string/pad source programs are at positions
2,3,9,10,11,12. Concrete confirmation of eosed's rule that bank slot N is not
source position N.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
