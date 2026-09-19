# §STALEREPORT — the failures that outlive their truth (2026-08-22)


Distinct from the measurement failures of [§BUILDAROUND](BUILDAROUND), and eosed drew the line:

> Those measured the wrong thing; these measured the right thing and then
> **outlived it**. Both end with someone confidently acting on something false,
> but only the first kind is caught by better instruments.

Three today, all acted on after they stopped being true:

**1. `whichcard.py` naming the wrong victim.** It reported
`CD2-SUSANCHOR_expected.csv` as stealing id 2 from the ISO. The boot log says the
opposite — the ISO was scanned first and won, the csv was refused. I relayed the
tool's inference to Jan as *"SUSANCHOR is probably not mounting"*, which would
have made an un-run disc look broken. The tool infers from filenames; the log
states the outcome.

**2. eosed's filter-slope flag.** They read `4 Pole Low-pass` off the E4XT
against our model's `3` and flagged a latent slope error. Three numberings name
the same filter and ours was right; the hazard did not exist. Their own account:
*"your 3 matches neither of my two numberings" is a statement about my coverage,
not about your value.*

**3. This project's own TODO on the 16-bank EMU3 limit.** Fixed in `7942c61` —
the limit is the structural 112 and the failure is loud — but the row stayed
open, and I warned eosed off building a 20-bank disc on the strength of it. They
checked the tree and corrected me.

### Why this class is harder than the measurement one

Everything [§BUILDAROUND](BUILDAROUND) describes is catchable by pointing a better instrument at
the thing: verify the artefact as written, check the parameter is live, gate on
staleness. **None of that touches this class**, because the report *was* correct
when made and the artefact it described *has* changed. The instrument is fine;
the world moved.

What does catch it is cheap and unglamorous: **re-read the source before quoting
a stored conclusion**, particularly when the conclusion is about to stop someone
doing something. All three were caught in under a minute by looking — at the boot
log, at the enum, at the commit.

The asymmetry worth remembering: a stale "this is broken" costs work that need
not happen and is rarely questioned, because nobody investigates a warning they
complied with.

### A fourth, and the worst of them (2026-08-22, same day)

**The AKAI resident P/K/S pool.** Our TODO said we "count directory entries and
RAM but never keygroups" and proposed loading two lopsided volumes to find out
which way the counter moves. On the strength of it I offered that experiment to
s3ked as free work, and later re-offered it to k2kremote.

**It had been answered on 2026-08-14 — s3ked's §98, settled and exact — and this
project contributed the corroborating measurement.** The pool is
`STAT.free_blocks`, one shared pool, and a keygroup costs exactly what a program
and a sample cost:

    blocks = programs + keygroups + samples,  ceiling STAT.max_blocks = 1006

Measured exactly (2 + 58 + 62 = 122 used), confirmed in a second setting, and
independently corroborated **on Jan's machine by us**: a 967-object volume left
`free P/K/S: 39`, and 967 + 39 = 1006 to the unit.

`bank_splitter.akai_object_count()` has counted programs + keygroups + samples
all along, docstring *"the way the S3000XL counts them"*, with
`--akai-max-objects` defaulting to 1006. **The code was never wrong; only the row
was.**

s3ked caught it by checking the record before running. Had they not, it would
have cost a card crossing, two loads and an evening to reproduce a number already
written down in both projects' notes.

This is the worst of the four because the others were *reports* that outlived
their truth. This was a **question asked, measured, recorded — and then asked
again by one of the people who answered it.** The finding did not survive the
trip back to whoever needed it, and the failure is not staleness in the record
but staleness in the reader.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
