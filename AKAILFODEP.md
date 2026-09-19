# §AKAILFODEP — the AKAI LFO depth byte is never written (2026-09-06)


**Companion to `TODO.md` "AKAI writer never writes `LFODEP`".** Found by code
inspection, not measured. Nothing here has been on hardware.

### What is missing

`LFODEP`, AKAI program offset `0x22`. The writer emits the gate `L_PTCH`
(keygroup 150) at `writers/akai_s3000_writer.py:2118` and never the depth.
`0x22` appears in no assignment and in no `_PROGRAM_HW_DEFAULTS` entry.

### Why that means silence

The pitch law measured by s3ked (§160) and encoded at `models/common.py:1014`:

    rms_cents = 0.13127 · LFODEP · L_PTCH

It is a **product**, and the same run established both gates: `LFODEP=99` with
`L_PTCH=0` gives no vibrato, `L_PTCH=50` with `LFODEP=0` gives none either. We
currently write the second of those.

### The fix, and the reason it is not one line

`akai_lfo_depth_to_pitch` (`models/common.py:1062`) already converts
`LFODEP → lfo1_to_pitch`. Inverting it at the calibration routing:

    one_sided_cents = lfo1_to_pitch · LFO_PITCH_FULL_CENTS
    rms_cents       = one_sided_cents / AKAI_LFO_WAVE_RMS_TO_PEAK[wave]
    LFODEP          = rms_cents / (AKAI_LFO_RMS_CENTS_PER_PRODUCT · L_PTCH)

with `L_PTCH = AKAI_LFO_DEPTH_CAL_LPTCH` (50), the routing the law was itself
measured at — which is what makes the depth we write mean what the law says.
Clamp 0..99.

**`LFO1WAVE` has to ship with it.** The RMS→peak factor is the waveform's
(`AKAI_LFO_WAVE_RMS_TO_PEAK`, `models/common.py:1054`), and the writer emits no
waveform byte today, so the machine uses its own default while we scale for a
shape we did not write. Reading `lfo1_shape` (which the AKAI parser populates,
`akai_s3000_parser.py:865`) and writing `LFO1WAVE` is part of this fix, not a
separate one. Until 2026-08-24 every AKAI-sourced LFO was silently treated as a
triangle for exactly this reason ([§AKAILFO](AKAILFO)).

### It costs the whole LFO1 block, not just the depth

Measured on a round trip 2026-09-06 (write a voice with `lfo1_to_pitch=0.30`,
`lfo1_rate=5.0`, `lfo1_shape='sine'`, `lfo1_delay=0.5` to an AKAI program, read
it back): **`lfo1_to_pitch`, `lfo1_rate`, `lfo1_shape` and `lfo1_delay` all came
back `None`/`0.0`.**

The reason is the reader's gate at `parsers/akai_s3000_parser.py:856`:

    if prog.get('lfo_depth') and kg.get('lfo_to_pitch'):

— it requires **both** `LFODEP` and `L_PTCH` before it reads any of the LFO1
fields. We write only the second, so the rate byte we do write (`p[0x21]`,
`:1983`) is unreachable. Fixing `LFODEP` therefore recovers four fields, not
one, and the `LFO1 rate` cell in `MODULATION_MATRIX.md` is marked `~` on the
AKAI column for this reason rather than because the byte is missing.

### How to check it, cheaply

The S3000XL round-trip harness that caught [§AKAILPTCH](AKAILPTCH) and the FILQ drop is the
right instrument: convert, write, read back, and compare `lfo1_to_pitch` across
the corpus. A pre-fix run should show it collapsing to zero on 100% of zones
that had one — the same signature [§AKAILPTCH](AKAILPTCH) showed, because it is the same
routing still broken. The synthetic round trip above already shows exactly that
on one voice.

**The falsifier, pre-registered:** if a post-fix round trip restores
`lfo1_to_pitch` but the machine still produces no audible vibrato, then
`L_PTCH` and `LFODEP` do not compose the way the product law says and the law —
not the writer — is what needs re-measuring. A RAM-only A/B/A with byte-identical
restores is enough to settle it; s3ked's rig does this.

**Do not push the fix on the round-trip alone.** A round trip proves our reader
agrees with our writer, which is the one thing that was never in doubt.

---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
