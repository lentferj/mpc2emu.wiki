# §K2ALGWALK — mapping every K2000 algorithm's blocks and function codes


**Status: SPECIFIED and PARKED (Jan, 2026-09-06). RAM-only. Wants a long
uninterrupted run — deferred for that reason, not because anything is missing.
Do not start it without Jan's word.**

### Why

`krz_writer.py` carries a filter-function table covering **four of thirty-one
algorithms** — 1, 2, 5 and 16, the ones the writer already emits — transcribed by
hand from the manual, in NAMES rather than byte codes. So the writer's algorithm
choice is bounded by what was convenient to read, not by what the machine offers.

A byte-level table turns `_k2_filter_plan` from four hand-written cases into a
lookup over the real space, and makes it possible to choose an algorithm on the
merits: slope, resonance, separation, and whether F3 is free for a PANNER. The
pan work of 2026-09-06 needed exactly that and had to establish it one algorithm
at a time.

### What to produce

For every algorithm 1..31, for every block F1..F4:

    algorithm | block | function name as the PANEL reports it | selecting byte
              |       | + which control pages it exposes (FRQ / RES / SEP / ...)

Plus, derived: which algorithms leave **F3 free for a PANNER** (the manual says
2, 13, 24, 26 — the walk should reproduce that independently, and if it does not,
one of the two is wrong).

### Method

Extends the panner diff that worked on 2026-09-06. **Entirely RAM-only:** dump,
edit with the editor open, dump, exit discarding. **No disk save at any point** —
saving a bank is one of the actions reserved to Jan, and a peer correctly refused
exactly that request earlier the same day.

    for algorithm in 1..31:
        set CAL[29], confirm the algorithm on the panel
        for block in F1..F4:
            step the function list with the wheel
            record the panel's own name and the byte at the block's offset
            dump the object and diff after EACH step, not once at the end

### SIGNAL FLOW: readable from the manual's graphics, and that gives the walk a control

**Jan's objection is the right one: the topology is drawn, not written.** Which
block feeds which — and where a signal splits or two signals merge — exists only
as boxes and arrows, in the manual and on the panel. `pdftotext` cannot see it,
and it is the part that actually decides whether an algorithm suits a source.

**It IS recoverable from the PDF.** Rendering the page and reading the image
works: at 450 dpi, cropped to the diagram, the boxes, the arrows and the
junctions are legible. Algorithm 22 reads as a branch — the second block's output
splits, one path running over the top of the third block and one through it,
recombining at the fourth, with a second return path along the bottom, and
**stacked double-arrowheads marking where two signals enter one block**. Its
function list ends in `x AMP / + AMP / ! AMP`, the multi-input amp variants,
which corroborates the two-wire reading from the text side.

**All 31 algorithms sit on thirteen pages, 421-433**, two per page except 421
(1-4), 422 (5-8) and 433 (29-31). Rendering and reading them is hours of careful
work, not days.

    pdftoppm -f <page> -l <page> -r 450 -png -x .. -y .. -W .. -H .. <manual.pdf>

**Why this matters for the walk: it is a SECOND INDEPENDENT SOURCE.** The panel
walk gives byte codes and function names; the rendered diagram gives topology.
Neither alone is checkable, and today's lesson is that a source which cannot be
contradicted is worth little — three successive detectors in one topic each
returned the only answer they were capable of, and an automated chart parse
passed every positive check while placing a PANNER in algorithm 1.

**So run them against each other.** The diagram says how many blocks an algorithm
has and how they connect; the walk says what each block can hold. **Where they
disagree, neither is right until the disagreement is resolved** — and a
disagreement is the most valuable thing either can produce, because agreement
between a drawing and a byte dump is very hard to arrange by accident.

**The panel is a third source** if wanted: k2kremote can dump the K2000's
graphics plane, which renders the same diagram the manual prints. Worth using
only where the manual and the walk conflict, since it costs machine time.

### Validation rules, each one paid for

1. **Re-prove the anchor in the same session.** Set one known field to a known
   value and confirm the expected byte moves — the panner walk used `Adjust = 37`
   at offset 242. **If the anchor byte does not move, send nothing from that run.**

2. **Sample WELL-SEPARATED positions, never adjacent ones.** Stepping `Src1` to
   positions 1, 8, 24 and 60 gave bytes 127, 7, 23, 91. **Positions 8 and 24 both
   satisfy `byte = position − 1` exactly**, so any three consecutive points would
   have confirmed a dense index with total confidence and been wrong. Position 60
   breaking it is the only reason the real encoding was seen.

3. **Use NEGATIVE checks, not only positive ones.** An automated parse of the
   manual's algorithm chart passed every positive check — alg 2 has a PANNER,
   alg 16 has LOPASS, alg 5 has 2POLE LOWPASS — and still placed a PANNER in
   algorithm 1, which the manual forbids. **Only "algorithm 1 must NOT have a
   panner" exposed it.** Every block of the walk needs at least one thing it must
   NOT contain.

4. **Confirm program identity before touching anything.** Program Mode draws the
   program number in the graphics plane, so `ALLTEXT` cannot see which program is
   selected; check the keymap id instead. This has caught a wrong subject twice.

5. **A screen read can return something that is not a screen.** `get_screen_text()`
   has returned a panel-event message (a physical button press) instead of a
   string. Scripts that assume a string fail there — loudly, which is correct, but
   the assumption should be explicit. **Do not run this while anyone is at the
   panel.**

### Traps specific to this walk

- **Do not assume a code means the same thing in two different blocks.** The
  panner's `Src1`/`Src2`/`DptCtl` share one control-source encoding, verified on
  four common values — but that was *verified*, not assumed, and the same
  question is open for every block pair here.
- **A three-stage function occupies more than one block.** `4POLE LOPASS W/SEP`
  is `2POLE LOWPASS` + `LOPAS2` sharing F1 FRQ, with F2 RES the resonance of the
  first half and F3 SEP the offset of the second. So "which function is in F3"
  can be answered by a filter rather than by a separate function, and the walk
  must record that rather than reporting F3 as empty or as a panner slot.
- **The manual's names and the panel's names may differ.** Record the PANEL's,
  since that is what a user sees and what the code must match.

### Output

A machine-readable table (JSON) plus a generated summary for `KRZ_FORMAT.md`.
The existing hand table stays until the walk reproduces it — **if the walk and
the manual disagree on any of algorithms 1, 2, 5 or 16, that disagreement is the
first thing to resolve**, because those four are what the shipping writer uses.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
