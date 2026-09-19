# §AKAIRESAVE — the `??` regions, answered on an S3000XL (2026-08-17)


**Result: our zero-fill is safe. The machine round-trips those bytes verbatim
and validates only one 13-byte field inside them.**

Method: `docs/re_procedures/akai_resave_diff.md`. Jan loaded volume `RESAVE`
with **LOAD ENTIRE VOLUME + CLR** and saved it back to `VOLUME 005` on the same
disc; the two were then byte-diffed. Three programs — a control written exactly
as we write today, and two whose `??` bytes were stamped with different known
patterns (`offset` and `offset ^ 0x55`).

### What the machine preserved

| span | stamped | kept | cleared |
|---|---:|---:|---:|
| program common `0x48`–`0xbf` | 120 | **107** | 13 |
| keygroup `0x96`–`0xbf` (×4) | 168 | **168** | 0 |

Nothing was rewritten to a third value, and **nothing moved** — the `MOVED`
case the two-pattern design existed to detect did not occur. Every unknown byte
came back exactly as written, including deliberately absurd values.

### The one field it does validate — and its boundary

The 13 contiguous bytes `0x4c`–`0x58`, the modulation-source matrix
(`MODSPAN1-3`, `MODSAMP1-2`, `MODSLFOT/L/D`, `MODSFILT1-3`, `MODSPITCH`,
`MODSAMP3`). Illegal source codes are **zeroed on load**. The two probes
disagreed here, and that disagreement is the finding rather than a problem —
`offset` stamping produces large values, `offset ^ 0x55` small ones:

```
values KEPT    : 0 1 2 3 4 5 6 7 13
values CLEARED : 24 25 26 27      (and 76-88 from the other probe)
```

So a legal source code includes **0–13**, and **≥24 is rejected**.

**Boundary closed the same day** (s3ked §114, `BOUND` volume): writing 14–23
into the matrix and reading back showed **14 KEPT, 15–23 CLEARED**. The break is
between 14 and 15. All three known-good controls (`5`) survived, which is what
makes it a *per-value* rule rather than a wholesale field clear — with thirteen
zeros and no controls the two readings are indistinguishable.

**Most of the remaining gap was already answered by the control file, in a
capture taken an hour earlier for a different purpose.** `RSCTRL` went through
the same validating load path carrying our `_PROGRAM_HW_DEFAULTS` in that exact
matrix:

```
off   4c 4d 4e 4f 50 51 52 53 54 55 56 57 58
ours   8  6 12  6  3  6  6  6  5  8 10 10  5
back   8  6 12  6  3  6  6  6  5  8 10 10  5
```

Every value survived, so **8, 10 and 12 are accepted**. Accepted set: **0–8, 10,
12, 13, 14**. Cleared: 15–23, 24–27, 76–88. **Only 9 and 11 are untested.**

A clean-0–14 reading still rests on two gaps and stays a prediction. But the
method point outlives the number: this project ran the `RSCTRL` diff, read
"0 differing bytes in the common block", and filed it as *nothing to see*. A
diff that finds nothing is a positive result — it says every value in it
survived — and we were an hour and a card write away from measuring something
we had already captured. **Check the captures you have before proposing a
measurement.**

### Two rejection regimes: the load path validates, the write path does not

s3ked then tested the *write* side (§114). `PHEADER`, the byte-offset SysEx
write, applies **no validation at all** — 15, 23 and even 40 are all accepted
and stick in RAM, including values the load path zeroes.

So one field has two regimes depending on how the value arrived. **A value
written over SysEx sits in RAM and appears to work; the same value written into
a volume is discarded when that volume loads.** Nothing on the machine says so.

For this converter that has a direct consequence: **the load path is the only
authority.** We cannot validate our output by poking a value into a live machine
and watching it stick — that tests the regime our files never travel through.
Our own `MODSFILT1 = 5` is confirmed *through the load path*, which is the one
that matters.

### Accepted, preserved, and effective are three different things

Third independent instance of the same distinction, and it is now a rule rather
than an observation:

| | what it shows | example |
|---|---|---|
| **accepted** | a write was not rejected | `K_FREQ` 22 against a documented 0–12 (s3ked §108) — and here it *was* also effective |
| **preserved** | the save path kept the byte | `0x49` holding 73 through a resave — which says nothing about the machine acting on it |
| **effective** | the machine's behaviour changed | requires measuring the sound or the display, not the bytes |

`MODVFILT1` clamped to ±50 (s3ked §109) is the fourth corner: accepted, and
silently altered. **A finding has to say which of the three it measured.**

**A single probe would have got this wrong in both directions.** The offset
probe alone shows all 13 cleared and reads as "the machine rebuilds this whole
field". The XOR probe alone shows 9 of 13 kept and reads as "it mostly does
not care". Only together do they show a *value*-dependent rule.

### What it does NOT validate, and one hypothesis

`0x49 B_PTCHD` kept **73** where the documented range is 0–12. **Kept is not
the same as effective**, and the distinction cuts both ways: surviving a resave
shows the *save path* preserved the byte, not that the machine acts on it.
s3ked's §108 is the mirror image — `K_FREQ` accepted 22 against a documented
0–12 and turned out to be genuinely effective — so neither "accepted" nor
"preserved" settles what a field does. `0x63`–`0x65`,
the **filter-2** modulation sources, kept values as bogus as the ones cleared
next door. `0x67`/`0x68`/`0x6d` (reserved) and `0x72` (`PFXSLEV`) also survived.

The filter-2 asymmetry has an obvious candidate explanation — **this machine has
no additional filter board fitted** (Jan ordered one 2026-08-17), so there may be
nothing to validate against. That is a hypothesis, not a finding; re-run when the
board arrives, and if `0x63`–`0x65` start being validated it is confirmed.

### Two internal pointers the machine rewrites, both of them ours to leave alone

**Block base, `0x01`–`0x02`.** We write `_RAM_BASE_PARA` 0x900c; the machine
relocated to 0x9054 in RAM and 0x9048 on this save. **The `0x0c` paragraph
stride is identical to ours** — our block-layout model is confirmed against
hardware, only the base is machine-assigned.

**Per-zone pointer, `zone_base + 0x16`** (`0x38`/`0x50`/`0x68`/`0x80`). We write
the `0xFFFF` null sentinel; the machine writes a live RAM address (`0x90b4`).
It rewrites **exactly one per USED zone** — the keygroups with 1/2/3/4 zones
came back with 2/4/6/8 differing bytes, and unused zones kept `0xFFFF`. That
scaling is what identifies it as a per-zone resolved pointer rather than a
format constant, and it is why the probe carried a spread of zone counts.

Both are re-resolved on load, so writing `0xFFFF` is correct and our files are
not made wrong by differing here.

### Consequences for the writer

- **Zero-filling `??` is safe.** Nothing there is required, and the machine
  imposes nothing.
- **But those bytes are carried.** They survive a load-and-save round trip
  untouched, so anything meaningful a real disc holds there we would drop by
  writing zeros. That is a reason to keep the `_PROGRAM_HW_DEFAULTS` copies, not
  to add more guesses.
- **Do not rely on the machine to correct anything we write** — outside
  `0x4c`–`0x58` it corrects nothing, not even a documented range violation.

### Incidental: machine-authored auxiliary files

Saving the volume produced `TL1.T`, `EFFECTS FILE.X`, `DRUM INPUTS.D` and
`MULTI FILE.M3` alongside the programs — **machine-written examples of all four
auxiliary types we carry but do not read.** They arrived free with this session
and are the reference material that TODO item was blocked on.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
