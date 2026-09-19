# §AKAILEADSPACE — a sample whose name begins with a space will not load


**FIXED 2026-09-06 (`9d2665f`). Found on hardware by `s3ked`, root-caused here.**

### The symptom, and why nothing looked wrong

Program `PC 4` in an AKAI volume was **silent — 45 of 45 cells at the noise
floor**, across five keys and nine velocities. Everything checkable said it was
fine:

* its five samples were **present** in the volume
* they were **loud**: rms −8.3 to −9.0 dBFS, peaks −0.0 to −1.3
* its zones covered keys 24-127
* the program was **byte-identical to one that sounds**, apart from ten name
  bytes, the PRGNUM byte and five sample-name bytes

### The chain that found it

`s3ked` had the half we could not see: **171 samples resident of the 176 in the
volume, and the five absent were exactly the five that program needs.** They
also observed that every resident name is exactly 12 characters and that they
are **tails** of longer names — the machine keeps the end and discards the
front.

From the file side: our XPM reader truncates a long sample name by keeping the
**last 16 characters**, because a multisample set shares a long prefix and
differs only in the suffix. **The cut lands wherever `maxlen` falls, which is
often mid-word:**

    'Slow Analog Pad -000-036-c1'  ->  ' Pad -000-036-c1'   <-- LEADING SPACE
                                       -> AKAI field ' PAD -000-03'

**Both the sample header and the program's zone reference carried the space
identically**, so the volume was internally consistent and no cross-check
inside it could reveal the fault.

### The convention, measured rather than assumed

Across two genuine AKAI library images: **20 short names are TRAILING-padded,
0 are leading-padded.** `str_to_akai()` already pads right — the space arrived
inside the name, not from the encoder.

### Scale

Over 1124 MPC XPMs: **99 files (8.8%) carry at least one affected name, 744
names in total.** Roughly one MPC program in eleven had samples that could not
load on an S3000XL.

### Fix

`parsers/xpm_parser.py::_safe_name` strips after slicing. One line.

### CONFIRMED ON HARDWARE, one load (`s3ked`, 2026-09-06)

    samples resident            176      predicted 176   (MX8 loaded 171)
    names containing ACID         5      ACID-000-036/048/060/072/084
    names with a leading space    0
    PC 4  key 36 / 60 / 84       SOUNDS across all five velocities
    loudest -21.87 against floor -73.81 -- 52 dB clear   (MX8: -70.54)

**The mechanism was confirmed directly, not inferred from the consequence:**
the leading-space check was run as a separate test, so a pass could not be
read out of the sample count alone.

**It also settles a figure this side had withdrawn.** PC 4 reads −21.87 against
its two identically-built neighbours at −22.02 and −24.68 — **an ordinary
program that had been entirely absent, not a quiet one.** The "~18 dB quieter
at source" that had been offered as an explanation was describing a program
with no audio at all; there was never a quiet source to reconcile.

### What made it findable

Neither side could see it alone: **the file side saw a correct volume** —
samples present, loud, correctly referenced, program byte-identical to one that
sounds — and **the machine side saw a correct program with no sound.** The
number that broke it open was a sample count (171 against 176) that neither
side was looking at, and the step that made it decisive was noticing that
resident names are TAILS, which invalidated a prefix search that had returned a
confident zero.

### Two method lessons, both from the same afternoon

**A name that has been truncated cannot be matched from the end that was
removed.** `s3ked`'s first residency test searched for names *beginning*
"ACID" and found none — worthless, because the machine holds tails. Redone as a
substring search it became decisive.

**A comparison that discards a field cannot see a change in it.** My first
zone-set comparison sorted the zones and dropped the velocity field, and
printed "IDENTICAL" for a program whose keygroup assignments had in fact
swapped. Three instances of this shape appeared in three different tools in one
day.


---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
