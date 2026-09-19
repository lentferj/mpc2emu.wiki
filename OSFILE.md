# §OSFILE — Auditing the corpus count: the raw-byte bank scan over-counted by 9% (2026-08-01)


**Resolved.** ConvertWithMoss `d94bde27` flags that an E-mu volume's
operating-system file (`E3 Main Code`, dircon type `0x80`) is a memory dump
that can itself contain a bank identifier, and skips type `0x80` when reading.
mpc2emu's corpus scan searched **raw image bytes** for the three EIII
identifier strings, so it could not skip anything — and every figure derived
from that scan ([§EIII](EIII), the sample-index-repair rates, the README claims)
inherits whatever it over-counted.

### Method — build the filesystem reader the project never had

The honest way to answer this is not a heuristic. `docs/EMU3_ISO_FORMAT.md` §2
already documents the volume layout well enough to *read* it, which nothing in
the project had done — `iso_builder.py` only ever wrote one.
`tests/re_banks/emu3_os_file_audit.py`:

1. parses the superblock for the real geometry (all of it — several commercial
   volumes use `cse=1` and `cse=3`, cluster sizes the writer never emits, and
   a `dircon_start` of 9 rather than the writer's 11, so nothing may be
   assumed from the writer's constants);
2. walks every dir-content block for 32-byte entries, keeping the type byte
   (`0x81` file, `0x80` OS image) and rejecting the `0x42`-filler that pads
   the unused directory area on real discs;
3. follows each file's **FAT chain** for its true extent, rather than assuming
   the contiguous allocation the writer happens to produce;
4. locates every identifier hit in the raw bytes, exactly as the original scan
   did, and asks which file — if any — owns that offset.

### Result: the raw count reproduces exactly, so the numbers are comparable

**1118 raw hits**, matching the documented figure to the digit, which is the
check that makes the rest of the table trustworthy:

| where the hit lands | count |
|---|---:|
| head of a real, directory-listed bank | **1017** |
| in FAT-**free** space (deleted / leftover) | 100 |
| inside an OS file (type `0x80`) | 1 |
| embedded in a bank's own data | 0 |
| in a file's slack space | 0 |
| FAT-allocated but unlisted | 0 |

**The corpus is 1017 banks, not 1118 — 9.0% over-counted.** Free-space hits
cluster on a handful of volumes (one contributes 62 on its own, another 18);
most volumes are clean.

### The mechanism CWM warned about is real but negligible here

Exactly **one** hit of 1118 falls inside a type-`0x80` OS file. Every disc
carrying an OS image has one or two (`E3 Main Code`, `E3X Main Code`, 25
across the 22 volumes), but their content almost never begins with, or
contains, a bank identifier. Skipping type `0x80` — the fix CWM applied —
would have removed 1 of the 101 bad hits. **The real cause is different:
deleted banks still physically present in free space.** Worth stating plainly,
because adopting CWM's fix and declaring the problem solved would have left
99% of the over-count in place.

### What this does *not* invalidate

All 100 free-space hits were re-parsed: **every one is a structurally valid
bank** with a sensible name, presets and samples (1496 presets, 2193 samples
between them). They are banks the disc's directory no longer references —
deleted, or left over from mastering — not garbage that merely started with
the right 15 bytes.

So the parser claim and the library claim are different claims and both are
now stated correctly:

- **"read 1118 real bank images, zero failures"** — true, and the right
  statement about the *parser*, since all 1118 really are banks;
- **"the discs hold 1118 banks"** — wrong; that is 1017.

Corrected in `README.md`, `README_de.md`, `parsers/eiii_parser.py`,
`docs/EIII_FORMAT.md` and [§EIII](EIII) above.

### Two traps found on the way

- **The original glob was case-sensitive** (`*.ISO` at the top level, `*.iso`
  in the subdirectory) and silently skipped five volumes. The audit only lands
  on 1118 once that is fixed; before that it saw 17 of 22 volumes and 649
  hits. A scan that quietly reads a subset of its corpus is worse than one
  that fails.
- **A coincidence not to be fooled by:** the 22 volumes hold exactly **1118
  directory entries** as well (1017 EIII banks + 76 E4B banks + 25 OS files).
  The two 1118s have nothing to do with each other, and either could be
  mistaken for confirmation of the other.

### Re-running it

`python3 tests/re_banks/emu3_os_file_audit.py [IMAGE ...]` — no arguments
audits the default 22-volume set; `VERBOSE=1` prints every hit that is not a
clean bank header, with the file (or free cluster) that owns it.

---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
