# §AKAIPRGNUMREAD — the writer's "honour the source" branch is unreachable from AKAI (2026-09-11)


**TODO:** "AKAI parser drops PRGNUM — every read reports program_number 0".

**DONE 2026-09-11.** One line: `program_number=prog['midi_program']` in
`parsers/akai_s3000_parser.py`.

**The framing in the first draft of this note was wrong.** I wrote that the
parser "never reads PRGNUM at all". It always did — `parse_program_bytes`
returns `midi_program` from program byte `0x0f` — and the `Preset(...)`
construction overwrote it with 0. **The read was fine; the plumbing was
missing**, and that distinction decides where a test has to look. Only the
program site was changed; the other `program_number=0` is `parse_akai_sample`,
a lone sample file with no program and therefore no number.

**Pass the byte straight through — and do NOT add a special case for 0.** I
nearly wrote the opposite here on the strength of the [§AKAIPRGNUM0](AKAIPRGNUM0) comment's
claim that "PRGNUM 0 IS NEVER FREE". **That claim is withdrawn (2026-09-11).**
It contradicted Jan's own correction sitting three lines above it in the same
comment — Jan said CLR clears the boot-resident `TEST PROGRAM` as part of the
normal panel workflow — and the corpus settles it in Jan's favour: across 43
genuine S3000XL library discs (2,410 volumes, 5,009 programs) **PRGNUM 0 is the
single most common value, 1,339 programs (26.7 %)**, ahead of 1 (611) and 2
(395). A quarter of commercial library programs do not ship onto an unusable
number.

So a source byte of 0 is ordinary intent and should be honoured. The
`_usable` predicate needs no new 0 rule.

**What DOES need fixing, and it is the reason this item is more than cosmetic.**
`_usable` requires the wanted numbers to be **unique**. With the parser supplying
0 for every preset, a multi-preset bank has duplicates and correctly falls back —
but **a bank with exactly ONE preset has `_wanted == [0]`, which is unique and in
range, so the placeholder is written as though the source had asked for it.**
Verified 2026-09-11 by building synthetic banks: 1 preset writes PRGNUM `[0]`,
2 writes `[1, 2]`, 3 writes `[1, 2, 3]`. **306 of those 2,410 real volumes hold
exactly one program**, so this is the ordinary case and not a corner.

The consequence is mild now that 0 is known legal — the number written happens
to be a number real discs use — but it is **arrived at by accident**, and the
same latent path would write any other placeholder a future parser chose. Fixing
the parser removes it at the source.

**Also flagged for Jan, not changed here:** the fallback counts from 1, and the
comment says that shift was "reverted" while the code still does it. Its only
justification was the withdrawn claim. Both 0 and 1 are legal so the behaviour
is harmless, but it is an off-by-one resting on a retracted premise, and real
discs start at 0.

**Test it with the one thing that currently cannot:** an AKAI->AKAI round trip
over a volume with non-sequential PRGNUMs. `~/temp/HD_fxpaths.img` is exactly
that — PRGNUM 40-45 and 50-55 with a gap — so it is a ready-made fixture, and
**the fixture is why this matters**: the writer's honour-the-source branch has
never been exercised by any AKAI source, so it is untested code reachable only
from formats that are not AKAI.

---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
