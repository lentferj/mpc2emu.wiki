# §AKAILFOAMP — the AKAI tremolo law is a product, and the model's ceiling was below the material (2026-09-01)


**Route.** LFO→loudness on the S3000XL is a mod-matrix destination with three
slots: sources in program bytes `MODSAMP1/2/3` (79/80/88), amounts in program
`MODVAMP1/2` (92/93) for slots 1–2 and in **keygroup** byte 155 for slot 3.
LFO1 is source value 7. Offsets live in `models/common.py` beside the law, not
in the parser — the amount byte means nothing without its source byte, the same
trap as `MODSFILT1`/`MODVFILT1`.

**Law** (s3ked, two runs). One-sided swing in dB:

```
    one_sided_dB = 0.010068 * LFODEP * amount
```

`LFODEP` and the amount **multiply**, as §160 already found for pitch. What
establishes that is not linearity in each variable — which would have been
consistent with a sum — but **equal-product equivalence**: 99×20, 50×40 and
40×50 landed within 0.17 dB of each other across a 2.5× range of each variable.
Joint fit through the origin, 12 points from three runs, max residual 0.74 dB.

The first run reported a flat **0.9717 dB/unit at LFODEP 99**; the joint fit
gives 0.9968 there. Use the product form. Treating the flat figure as absolute
would over-read a LFODEP-50 program by 2× and a LFODEP-10 program by **9.9×** —
arriving with the authority of a measured constant, which is worse than not
reading tremolo at all.

**Two machines agree.** 0.9968 dB/unit at full depth against the K2000's
1.0 ([§KRZF4AMPDEPTH](KRZF4AMPDEPTH)) — two rigs, two agents, nothing shared between the
derivations. Set against velocity→amplitude, where the same two machines pivot
at 64 and at 127 and nothing transfers, that is worth noting.

**But they differ on symmetry, and the better method won.** s3ked tracked the
**median** across five depths: 0.42 dB of drift while the swing went 0→49 dB,
which is strong evidence the AKAI swings symmetrically about the zone level.
k2kremote's K2000 endpoints are *not* symmetric — the modulation centre sits
above nominal by an amount growing with depth (+0.29 dB at Depth 12, +1.47 at
24), confirmed against the noise-floor explanation by measuring at two gains
8 dB apart. Median tracking is the better proof precisely because it is
insensitive to the endpoint effects that caught the max/min method out.

For the write side both give the same rule anyway: **budget the full amount in
dB above nominal**, since the cost is the peak.

### The corpus check found something the law did not

Surveying **10,933 real AKAI programs across 21 CD-ROM images**: LFO1 is named
as a loudness source 103 times (slot 1 ×97, slot 2 ×1, slot 3 ×5), and
**25 keygroups carry a non-zero amount**. Their one-sided depths run **0.31 to
49.84 dB**, median 3.38.

A first pass reported "8 programs, median 12.46" — wrong, and wrong in an
instructive way: slot 3's amount is a **per-keygroup** field and that scan read
only the first keygroup of each program, so it both under-counted and pulled
the median up by a factor of nearly four. The law was right, the unit of
counting was not.

Six of those 25 exceeded `LFO_VOLUME_MODEL_FULL_DB was 24.0`, and
`lfo_volume_depth_to_amount` clamps at 1.0 — so **the model's "arbitrary unit"
was a ceiling sitting below the real material**, truncating a 49.84 dB tremolo
to 24 and losing half its depth. Raised to **96.0**, matching the K2000's own
±96 dB rail.

**That raise also corrects a note written here earlier the same day**, which
said changing this constant would silently rescale every SFZ and SF2 tremolo.
True while one constant served both as an EOS hardware fact and as the model's
unit; false after the split, because the value is now used symmetrically —
readers divide by it, writers multiply by it, in one process, and no `Bank` is
ever serialised. The dB is preserved across any change of scale; only the
intermediate 0..1 number moves. The real hazard was ever letting a measurement
and a unit share a name.

**The rarity is itself the argument for care.** 25 keygroups across 10,933
programs is a fraction of a percent.
A field that rare will never be noticed if it is read wrongly — nobody
A/B-tests the one patch in ten thousand — which is exactly why it had to be
right before it was wired, rather than after.

### Not done

The **write** side. The K2000 has no second multiplier: its `Depth` carries the
whole product, so AKAI→KRZ must collapse `LFODEP × amount` into one number.
That is fine for playback and **not invertible**, and worse than it looks —
`LFODEP` is **program-wide** and also feeds LFO1's pitch destination via
`L_PTCH` (the same product form), while the amount is specific to loudness. So
normalising `LFODEP` silently rescales the **vibrato**, and normalising the
amount rescales the **tremolo**. On a patch using both there is no single
correct collapse. Do not write a tremolo writer that "normalises" either factor
without deciding explicitly which modulation is allowed to move.

**Rails, and this one runs opposite to the K2000's.** Three K2000 rails this
week were *narrower* than their containers (±63.5, ±100, ±96); the AKAI clamps
nothing at all over SysEx — `MODVAMP1` written −128..+127 reads back verbatim,
and `MODSAMP1` accepts 15, 20 and 255, which are not valid sources. The
container **is** the rail; ±50 is a panel or spec limit the machine does not
enforce. The writer must clamp, because nothing else will. Whether the machine
*acts* sensibly on an invalid source is a separate question nobody has asked.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
