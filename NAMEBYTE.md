# §NAMEBYTE — name fields decoded as ASCII (E4B/EMU3 DONE; EIII/SF2/MPC60 open)


**Status: fixed 2026-08-08 for E4B (`57a909b`) and the EMU3/ISO 9660 sites
(`149e2b9`). Three formats still to decide, each on its own evidence.**

### What was wrong

`parsers/e4b_parser.py::_decode_name` used `raw.decode('ascii',
errors='replace')`. A real E4XT writes bytes above 0x7E into the 16-byte name
field — glyphs off its own front panel, from a character ROM that is neither
ASCII nor ISO-8859-1 — and `errors='replace'` turned each into U+FFFD before
the name reached the `Bank` model. Unrecoverable, and carried into every bank
written from that parse.

### The measurement

Walk every local `.E4B` chunk by chunk with the parser's own `_walk_chunks`
and inspect `body[2:18]` of each `E3S1`/`E4P1`:

```python
for tag, body in _walk_chunks(open(path, 'rb').read()):
    if tag in (b'E3S1', b'E4P1') and len(body) >= 18:
        hi = [b for b in body[2:18] if b > 0x7e]
```

461 files: exactly one byte value, **0xA5, 19 times**, all in one third-party
bank, separating an articulation label from the note name (`8LDesp\xa5G1`) —
authoring, not corruption. VinSamLib measured the same byte independently:
413 times plus 0x7F across 131 hardware-authored banks. Low local prevalence
is expected; nearly all 461 files are our own output.

### The fix, and three details worth keeping

`latin-1` on both sides, exact inverses. It preserves the **byte**, and makes
no claim about the **glyph** — latin-1 renders 0xA5 as a yen sign and EOS's
table is not ISO-8859-1. Displaying the right character needs that table,
which we do not have; storing the right byte does not, and only the byte
decides whether a written bank is correct. **Do not guess at a mapping.**

1. **`errors=` is dead code on a latin-1 decode** — latin-1 maps all 256 byte
   values and cannot fail. Keep it on the *encode*, where a codepoint above
   0xFF from a UTF-8 source format genuinely cannot fit.
2. **`rstrip(' ')`, not `rstrip()`.** Bare `rstrip()` strips every
   whitespace-class codepoint, which under latin-1 includes 0xA0 (NBSP) and
   0x85 (NEL) — real name bytes the old ASCII decode turned into U+FFFD and
   therefore kept. It would have fixed 0xA5 while opening a hole one byte
   away. The pad character is the space `_name16()` writes, and nothing else.
3. **Fix both sides in one commit.** Parser-only leaves the byte alive in the
   model and kills it at write time; VinSamLib hit the mirror image of this on
   their side, where a latin-1 reader against an ASCII writer put the same
   sample under two different names in one file.

### The same fault one level up (both fixed in `149e2b9`)

- EMU3 directory entries were **written** `encode('ascii','replace')` at four
  sites while being **read** `decode('latin-1')` at two, a few lines away. A
  bank name carrying the byte died on the media even with the parser fixed.
- `_iso9660_unique_names` filtered with `str.isalnum()`, which is **True** for
  latin-1 letters (`é`, `ü`, `µ`). Those reached the caller's bare
  `iso_name.encode('ascii')` and raised `UnicodeEncodeError` mid-build — a
  crash, not a corruption. Confirmed: stem `Café` → `CAF\xc9001.E4B;1` →
  raises. ISO 9660 Level 1 identifiers are spec'd to `A-Z 0-9 _`, so
  restricting to ASCII is the format's rule, not a workaround.

### Still open — decide per format, do not blanket-replace

| format | state | what would settle it |
|--------|-------|----------------------|
| ~~EIII~~ | **CLOSED 2026-08-08: leave it ASCII** | measured after all — see below |
| SF2 (`sf2_parser`, 6 sites) | ASCII on read | SF2 is spec'd ASCII — this one may well be correct as it stands |
| MPC60 (`mpc60_parser`, 3 sites) | ASCII on read | the MPC60's own character set; no corpus measured |

**EIII: measured and closed, against the prior.** VinSamLib had the corpus we
did not and walked **1 019** EIII/ESI banks out of its EMU3 images — 30 935
sample names and 19 423 preset names. Six banks hold any byte above 0x7E, and
none of them is plausible text: the high bytes are interleaved with control
characters throughout (`'\x83\x02l\xfe\x05\x04\xe8\x13…'`), which is what
deleted-bank content sitting in free space looks like, not what a person types
on a front panel.

So the E-MU-lineage prior was wrong, and it was a strong one — the E4B sample
struct *is* the Emulator III's, and 0xA5 appears 413 times in a comparable E4B
library. Six banks in a thousand, none of them text, is not evidence of a
charset. `eiii_writer` stays ASCII rather than pushing an unverified byte at
hardware. **This is the argument for the per-format rule:** a blanket replace
would have shipped a change here that a thousand real banks say nothing asks
for.

**KRZ: RETRACTED 2026-08-09 — the byte is real and `krz_writer` now encodes
latin-1.** This section twice recorded the opposite, and the reasoning failed
the same way both times.

The first answer scanned **238 loose `.KRZ` files** and found zero. VinSamLib
reported zero over 472 loose files, and this section called that "two disjoint
corpora agreeing". VinSamLib then withdrew its number — it had never opened a
disc image — and reported **0x7F 4 036 times**. Re-running here over loose
files plus one subdirectory of floppy images still gave zero, so the reply
said the finding did not reproduce.

It reproduces. The third scan covered what the first two had missed — the
**K2000 CD-ROM images under `~/Dokumente/SYNTHS/K2000R`**, which is where
almost all commercial K2000 content on this machine lives:

| corpus | banks | objects | high bytes |
|--------|-------|---------|------------|
| loose `.KRZ` | 833 | 27 149 | **0** |
| floppy images | 1 747 | 43 548 | 14 |
| **K2000 CD-ROM images** | **2 047** | **60 574** | **4 083** |
| total | 4 627 | 131 271 | 4 097 |

**4 073 of those are 0x7F, and every one is authored**: a sample-object name
with 0x7F as the separator before a stereo pair's channel marker —
`'VOI:Attack Voi\x7fL'` / `\x7fR` — filling exactly 16 characters, so it is
inside the field and not the [§KRZNAME16](KRZNAME16) overrun. The remaining 12 bytes are
scattered singles in names that are mostly unprintable: misparse, as before.

**But the inference everyone drew from it was wrong, including mine.** 0x7F
is *inside* ASCII (0–127), so `krz_writer`'s `encode('ascii')` preserved it
exactly and always had. Nothing was ever lost. VinSamLib reported "it loses
0x7F on the way out"; the first regression test written here for it passed
with the fix reverted, which is what exposed the error. The frequency
measurement was right; the conclusion drawn from it was not.

`krz_writer` now encodes latin-1 anyway, for the narrower reason that it makes
the pair exact inverses — no byte `krz_parser` produces can be altered on the
way back out. What that actually changes is bytes **≥ 0x80**, of which the
corpus holds 12, all in otherwise-unprintable names.

**Two method lessons, and the entry is worth keeping for them.**

*One.* Three scans returned zero and all three were looking where the byte is
not. A zero is
evidence of absence only if the corpus is known to cover the places the thing
would live, and none of the three checked that. VinSamLib caught it first for
its own corpus and said so; the same sentence applied here and was not
applied. **Before reporting a zero, enumerate where the material actually
lives and show the scan reached it.**

*Two.* A correct measurement does not make the conclusion drawn from it
correct. 0x7F really does appear 4 073 times, and "therefore ASCII drops it"
still did not follow. The check that caught it was mechanical: **write the
regression test, then revert the fix and require the test to fail.** It
passed, so the fix was not doing the thing the commit message was about to
claim.

**EIII: measured and closed, against the prior.** VinSamLib had the corpus we
did not and walked **1 019** EIII/ESI banks out of its EMU3 images — 30 935
sample names and 19 423 preset names. Six banks hold any byte above 0x7E, and
none of them is plausible text: the high bytes are interleaved with control
characters throughout (`'\x83\x02l\xfe\x05\x04\xe8\x13…'`), which is what
deleted-bank content sitting in free space looks like, not what a person types
on a front panel.

So the E-MU-lineage prior was wrong, and it was a strong one — the E4B sample
struct *is* the Emulator III's, and 0xA5 appears 413 times in a comparable E4B
library. Six banks in a thousand, none of them text, is not evidence of a
charset. `eiii_writer` stays ASCII rather than pushing an unverified byte at
hardware. **This is the argument for the per-format rule:** a blanket replace
would have shipped a change here that a thousand real banks say nothing asks
for.

**Deliberately not changed — and the evidence for it was rebuilt twice
(2026-08-09).** `krz_writer.py:209` encodes ASCII while `krz_parser.py`
decodes latin-1, the same shape of asymmetry as the E4B name byte. The
question is whether any real KRZ name uses one.

The first answer here scanned **238 loose `.KRZ` files** and found zero.
VinSamLib reported zero over 472 loose files of its own, and this section
recorded that as "two disjoint corpora agreeing". **Both scans were the same
blind spot**: nearly all real K2000 content lives inside floppy and disk
images, and neither had opened one. VinSamLib withdrew its number and
re-scanned including images, reporting 0x7F 4 036 times.

Re-run properly here — loose files **plus** every bank inside
`~/disk-image/*/*.img`, walking each `PRAM` header: **216 banks, 6 451
objects, zero authored high bytes.** The 0x7F it reports does not appear at
all locally.

What the image scan *did* find was four bytes (0x9D, 0xDB) that turned out not
to be name content: see [§KRZNAME16](KRZNAME16) below. Both projects had counted the same
artefact.

So the conclusion stands but the reasoning does not transfer: **no local
evidence a KRZ name carries a byte above 0x7E**, and `krz_writer` stays ASCII
until someone produces a raw block dump showing one *inside* a 16-character
name rather than past it.

### Regression tests (local, `tests/` is untracked)

`tests/test_e4b_parser.py`: byte survives the decode; 0xA0/0x85 are not
stripped; full write→re-parse round trip, asserting the file holds 0xA5 and no
`?`. `tests/test_iso_builder_props.py`: the EMU3 entry holds the byte; every
ISO 9660 identifier is pure ASCII and a full build with a non-ASCII bank name
and volume label completes. Each was confirmed to fail with its own half of
the fix reverted.

---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
