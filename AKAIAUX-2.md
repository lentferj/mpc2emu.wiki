# §AKAIAUX-DECODED — the drum-input and multi files, read off the disk (2026-08-18)


**Both formats are decoded.** s3ked configured the pages over SysEx (writable
`DDATA` / `MULTIDATA`, unattended) and saved two type-0 volumes; the diff below
ran against the card on 2026-08-18.

### `DRUM INPUTS.D` — 16 records of 9 bytes from `0x10`

```
14 changed bytes, 5 runs, stride 9 (x3 support)
record 0 (input 1)  +0x00..+0x08  36 51 26 3 5 11 12 7 9
record 1..5         +0x00 only    38 41 47 55 99
```

**Every one of the nine values is stored verbatim.** Not scaled, not packed,
not offset — the byte on disk equals the number set on the panel-equivalent
register. That is the whole field map for the record, and the two positions
that read `0` in every previous capture (`+0x07`, `+0x08`) are decoded here for
the first time because the procedure required input 1 to set *every* field.

Layout confirmed: stride 9 from `0x10`, second bank at `0x5b`, and input 16 one
byte short at `0x9a` — the "16 records of 9 from `0x10` overruns the file by
one byte" arithmetic, seen from the disk side and matching the RAM side.

### `MULTI FILE.M3` — 1024-byte header, then 16 parts of 192

```
1024 + 16 x 192 = 4096   exactly the file size
part 0 base 0x0400   part 1 base 0x04c0   stride 192 (measured, x2)
```

The stride was **measured, not assumed**: `VOSCL` was planted at three parts
with distinct values (83 / 62 / 88) and read back at `0x506`, `0x5c6`, `0x686`
— differences of exactly 192, twice.

**Every field sits at the same intra-part offset on disk as in RAM**, verified
for all thirteen:

```
PRNAME +3   PMCHAN +16  PRIORT +18  PLAYLO +19  PLAYHI +20  OUTPUT +22
STEREO +23  PANPOS +24  VOSCL  +70  TRANSPOSE +75  PFXCHAN +113
PFXSLEV +114  PTUNOCM +115
```

**So the disk stores the same representation as RAM.** That was the open
question the diff existed to answer, and `PANPOS` = `243` and `PTUNOCM` = `219`
appear on disk byte-for-byte as they were written. It does **not** settle what
`243` MEANS — those bytes were produced by s3ked's encoder, which assumes two's
complement, so the semantic label is still interpretation. **That needs the
front panel** (see [§AKAIAUX](AKAIAUX), the five-second look).

### A tool bug this exposed

`akai_aux_diff.py` inferred the stride as **1**, not 9. Its heuristic took the
commonest gap between consecutive changed offsets, and input 1's nine adjacent
fields produced nine gaps of 1 that outvoted the four gaps of 9. **The
docstring already warned that adjacent changes inside one record are not
strides** — the warning was correct and the code shipped the wrong number
anyway, because a caveat in prose does not stop a number being read.

Fixed to collapse each run of adjacent changed bytes to a single point first,
so the gaps measured are between *records* rather than between bytes. Re-run:
stride 9 with support 3. It now also refuses to name a stride at all when no
gap repeats, rather than reporting the first one it sees.

Related: [§RIGHTNUMBER](RIGHTNUMBER) — the tool's *output* was wrong here, which is the easy
case. The dangerous version is the one where the number is right.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
