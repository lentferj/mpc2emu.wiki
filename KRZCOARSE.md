# §KRZCOARSE — the PITCH page's Coarse transposition is never read (filed 2026-09-14)


**What we read.** `krz_parser._parse_program_object` takes
`cur.transpose = seg[1]` from the CAL segment, sign-extended.

**What the hardware says.** k2kremote §72 wrote one distinctive byte at a time
over SysEx and read the whole PITCH page back, diffing against an all-zero
baseline, so a changed cell names the field:

    CAL[15]/[17] Coarse   CAL[18] Fine    CAL[19] KeyTrk   CAL[20] VelTrk
    CAL[21] Src1          CAL[22] Depth   CAL[23] DptCtl
    CAL[24] MinDpt        CAL[25] MaxDpt  CAL[26] Src2     CAL[30] FineHz

`CAL[0..14]`, `[16]`, `[27]`, `[28]`, `[29]` drive nothing on that page — so
`CAL[1]` is not a PITCH-page field at all. And **Coarse is a DIFFERENCE**:

    192=45 194= 0 -> -45ST      192=12 194= 0 -> -12ST      192=45 194=45 -> 0ST
    192= 0 194=45 -> +45ST      192= 0 194=12 -> +12ST      192=211 194=0 -> 45ST

    Coarse = (CAL[17] - CAL[15]) read as 8-bit signed

**They are different fields.** Overall `CAL[1] == Coarse` on 53.6% of 43,424
layers — but that is an artefact of 94.3% of rows having `CAL[15] = 0` and both
values at zero. **Restricted to the 2,495 layers where `CAL[15]` is non-zero,
they agree on 3.4%.**

**The manual has room for both**: a keymap `Transpose` of ±60 semitones
(§"Transpose (Xpose)"), and a separate PITCH-page `Coarse Adjust`. `CAL[1]`'s
corpus range is −64..103, consistent with the former.

### What it costs

    Coarse non-zero                      13083   30.1% of layers
    |Coarse| >= 12 semitones              7123   16.4%
    Coarse set AND CAL[1] zero            9744   22.4%   <- whole transposition lost
    both set                              3339    7.7%

Top values: −12 (3,020), +12 (1,817), +7 (919), +11 (760), +17 (644). Octaves,
fifths and elevenths — deliberate musical transpositions, not tuning trims.

Separately: **a parser reading `CAL[17]` alone instead of the difference is wrong
wherever `CAL[15]` is set, which is 5.7% of layers.**

### To resolve

**One panel read from k2kremote settles which field is which**: set the keymap
`Transpose` and see whether `CAL[1]` moves.

- If `CAL[1]` IS the keymap Transpose, we read that correctly and simply never
  read Coarse — a missing field, and the fix is additive.
- If `CAL[1]` is something else, our transpose is wrong as well and the fix is a
  correction, not an addition.

**Do not guess from the corpus.** That was tried on this same segment three
hours ago for the DptCtl question and produced a confident, wrong structure:
`CAL[23]` looked like it gated `CAL[21]` and actually gates `CAL[26]`, because
the byte order is not the page order. The same segment has already fooled one
pattern-matching pass tonight.

---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
