# §AKAIOBJCAPS — the AKAI service manual specifies 255 samples / 254 programs, and the splitter allows 509 of each (2026-08-23)


Jan pointed at the Bibliothek: `~/Seafile/Bibliothek/Handbücher/
Audio-Daws_and_Plugins/Synthesizer/akai_s2000_s3000xl_s3200xl_eb16_ib-208p_
service_manual.pdf`, 80 pages, an ABBYY OCR of the AKAI service manual for the
S2000, S3000XL and S3200XL. **The Markdown conversion he expected alongside it
does not exist anywhere on this machine** — there are zero `.md` files under
`~/Seafile` — so it was generated to
`~/temp/akai_s3000xl_docs/service_manual/` (`mkmd.py` + the `.md`).

It is a *hardware repair* manual: safety, disassembly, output-level trimming,
memory test modes, parts lists, IC pinouts, schematics. **No disk format, no
SysEx, no parameter scaling, no filter coefficients** — nothing that touches
the converter, with one exception.

### The exception

The specification pages (PDF pages 3 and 4) give, for **both** the S2000 /
S3000XL and the S3200XL:

    Maximum sample number ...... 255
    Maximum program number ..... 254

`writers/bank_splitter.py:160` allows, per volume:

    'akai': (509, 509, 510)      # max samples, max presets, combined

509 is derived from the volume directory — 510 entries shared between samples
and programs, minus one for the other kind. It is a **media** limit and it was
never claimed to be anything else. The manual's pair is a different budget:
what the machine can hold *resident*, the same class of limit as the 1006-object
pool at `_AKAI_OBJECT_POOL`, which the directory cap also does not model.

So a volume of 300 samples and 2 programs passes every check we have and, if
the manual is right, loads 255 of those samples. That is the pool failure mode
exactly — **a partial load, not a refusal** (measured 2026-08-16, see the
`_AKAI_OBJECT_POOL` comment) — which is the quiet kind.

### Corroboration, and what it is worth

Independently in the S3000XL owner's manual: the Japanese specification table
(`~/Dokumente/SYNTHS/Akai S3000XL/Docs/S3000XL_OM_djvu.txt:25946`) carries the
same 255 / 254 in the same row positions. Two AKAI documents, not one.

Authored data, scanned with our own `akai_image_parser` over every AKAI ISO on
this disk:

    volumes scanned       : 4253
    max samples / volume  : 191   (Sonic Reality World Traveler, H/INDI PERC)
    max programs / volume : 128
    volumes > 255 samples : 0
    volumes > 254 programs: 0

**This is consistent with the manual and it does not confirm it.** Nothing in
the corpus comes within 60 samples of 255, so the corpus cannot distinguish
255 from 509 — it would look identical under either. Recording it as
corroboration and no more, because the mistake in the other direction is one
this project has already made: [§AGREEMENT](AGREEMENT) on the K2000's 229/191, where
a corpus maximum was read as a format limit and measurement later gave 600+.

Note also that 255 + 254 = 509, exactly the directory cap minus one. That may
be the same budget written two ways, or coincidence. It is not evidence either
way and should not be argued from.

### Why this is not being fixed now

Tightening a cap is not free. If the real resident limit is higher than 255,
lowering ours splits banks that would have loaded whole, and the user gets more
volumes to juggle for no reason. The failure we would be preventing is quiet;
the failure we would be introducing is merely annoying — but it is certain,
where the other is documented and unverified.

### How to settle it (needs the S3000XL)

One volume answers it, and it does not need a card crossing beyond the next
scheduled one:

1. Build a volume with **260 short samples and 1 program** (a few frames each —
   the point is the count, not the RAM). `convert.py --format akai` with
   `--akai-max-objects` left at default will emit it as one volume today.
2. Load it. Read `free P/K/S` on the LOAD page before and after.
3. Look at the sample list. **If it stops at 255, the manual is right** and the
   splitter needs a fourth cap. If all 260 are selectable, the spec figure is a
   documentation-era number and our 509 stands.
4. Repeat with **260 programs and 1 sample** for the 254.

Do both, because the two numbers differ by one and that asymmetry (255 vs 254)
is itself unexplained — it smells like one reserved index on the program side,
which would be a fact worth having.

### If it is confirmed

`writers/bank_splitter.py:160` becomes `('akai': (255, 254, 510))` — the
combined 510 stays, since the directory limit is real and independent. The
existing splitter machinery needs no other change: it already treats the tuple
as (samples, presets, combined). Add the measurement to the
`_AKAI_OBJECT_POOL` comment block, which is where the reader already goes for
"what does the machine hold", and a regression test that a 300-sample bank
splits into two volumes.

### Addendum, same day: the S1000 manual, and the evidence that discriminates

Both Markdown conversions landed in the Bibliothek at 11:51 and 11:52 (the
upload had failed the first time, which is why the first pass found none).
**Jan's conversions are the ones to cite** — structured tables, a parts index
and an IC reference, against the raw page dump generated here before they
arrived. His S3000 file carries the 255 / 254 pair verbatim, so the finding
above is quotable from it directly:

    Maximum sample number | 255 | 255
    Maximum program number | 254 | 254

The S1000 service manual states its own, and they are **different numbers**:

    Max. No. of samples ....... 200
    Max. No. of programs ...... 100
    Filter .................... Digital moving low pass filter (-18dB/oct)

That the figures move per model is the first thing that separates them from a
marketing round number. The second is in the corpus. Re-running the scan split
by generation — `.S1`/`.P1` files against `.S3`/`.P3`:

    S1000: 2803 volumes   max samples 120   max programs  43
    S3000: 1433 volumes   max samples 191   max programs 128

**128 > 100.** No S1000 volume passes the S1000's stated program cap; S3000
volumes do, and only S3000 volumes do. The two populations separate at the
boundary the two manuals state, which is exactly the discrimination the flat
"nothing exceeds either cap" scan could not provide. This is still not proof
of 255 — nothing comes near it — but it is evidence that a cap printed in
these spec tables is the kind of number that binds, rather than the kind the
229/191 case turned out to be.

### Why the S1000 never showed us this and the S3000 does

The volume directory holds **126 entries on an S1000** and 510 on an S3000
(`akai_image_parser._VOLDIR_LAYOUT`). So on an S1000 the media limit is
*tighter* than the resident one — 126 entries cannot hold 200 samples, and the
200 is unreachable within a single volume. On an S3000 the ordering reverses:
510 entries against a 255-sample ceiling, so the resident cap binds first and
is the one nothing in our code models. The cap became reachable when the
directory grew, which is why it has never bitten.

None of this changes the S1000 side of our code, because **we do not write
S1000 volumes** — `.S1`/`.P1` appear in `ext_to_ftype` for reading and for
appending onto mixed media, and every volume we author is `.S3`/`.P3`. The
S1000 numbers are recorded here as evidence about the S3000 pair, not as a
limit of ours.

One item the S1000 manual corroborates rather than opens: its **-18 dB/oct**
filter is the figure `_cutoff_of` already cites from s3ked §139, which measured
12 dB/oct on the S3000XL. The docstring's caution — an S3000XL importing a
`.P1` passes FILFRQ through unchanged, and identity is not equivalence — now
has AKAI's own spec sheet on both sides of it. Still needs an S1000; still the
same open question, just better sourced.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
