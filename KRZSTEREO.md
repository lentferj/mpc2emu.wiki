# §KRZSTEREO — the stereo sample layout, read from the corpus (2026-08-01)


KRZ stereo samples are **planar**: the whole left channel, then the whole
right. Established from 533 real stereo samples across 233 local `.KRZ` files,
533/533 on every claim below.

A stereo sample carries **two `Soundfilehead` records** with independent
absolute offsets. The second is the first with every offset shifted by exactly
one channel length:

| claim | evidence |
|---|---|
| `block1.start = block0.end + 1` | 533/533 |
| delta start = delta end = delta loopstart = channel length | 533/533 |
| both headers share `root`, `period`, `flags` | 533/533 |
| never reversed (block 1 always follows block 0) | 730/730 objects with two real blocks |

### `numHeaders > 1` does NOT mean stereo

Real files use multi-header sample objects for groups of **mono** samples at
different rootkeys — 71 such objects locally, up to 64 headers. Only
`KSample.flags` bit 0 (`FLAG_STEREO`) means stereo. Keying on the header count
corrupts every multi-root mono sample.

### Keymap entry `SSNr`

The keymap entry's `SSNr` selects the header; for a stereo sample it must
reference the LEFT member of a pair, so the K2000 takes `SSNr` and `SSNr+1` as
the two channels (`headerIndex = (SSNr - 1) & ~1`). A two-header stereo sample
therefore has exactly one valid value, `SSNr = 1`, which mpc2emu writes.
Hardware-checked: setting it to 3 addresses a header that does not exist and
the sample goes silent.

### Implementation

`writers/krz_writer.py` writes the two planar blocks; `parsers/krz_parser.py`
reassembles them into interleaved stereo. Mono output is byte-identical to
before, and 51 real samples round-trip byte-exact.

**Writing this layout is necessary but not sufficient to get stereo
playback** — see [§KRZSTEREO2](KRZSTEREO2) for the three additional fields the K2000
requires.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
