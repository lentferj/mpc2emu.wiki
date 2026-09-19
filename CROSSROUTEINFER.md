# §CROSSROUTEINFER — agreement on one route is not evidence for another (2026-09-07)


A program-number ordering was read off the machine for one conversion route and
found to match the source instrument's own program order. That mapping was then
applied **by analogy** to a second route on the same card. It was **wrong at 7 of
12 positions**, and every row still joined by name — silently, against the wrong
patch.

Three orders exist on that medium and they disagree: the directory order on
disk (alphabetical), the source instrument's program order, and `PRGNUM`, which
is the only one the machine answers program changes on. The first route's
`PRGNUM` happened to coincide with source order; the second's does not.

**The coincidence is what made the analogy tempting**, and it is the same shape
as validating an estimator on synthetics: the agreement was real, and it was
evidence about the case it was measured on and nothing else. **Read the field on
each route; do not infer it from a route where you read it.**

**A finding that survives its own inputs being wrong is worth more than one that
needed them right.** The same route's family-separation result was computed under
three different pairings — two of them provably wrong — giving +10.4, +19.4 and
+18.7 dB and **never once overlapping**, while the row's own sd was meaningless
all three times. A group-level effect that holds regardless of which patch maps
to which is far harder to explain away than one that depends on the mapping.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
