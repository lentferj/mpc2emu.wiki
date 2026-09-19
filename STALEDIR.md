# §STALEDIR — an absent medium serves a cached directory that passes every validity check (2026-09-07)


With the card physically removed, the sampler answered a directory sweep from a
**cached listing of the last partition read**, serving it for every partition:

    card present   A: 20 vols   B: 5   C: 1   D: 4 (the most recent set)   E: 0
    card absent    A: 4 vols = that same set    B..H: echoes of A

**The sweep reported the wanted volume as PRESENT.** The names are printable,
well-formed and are genuinely real volume names — they were read from the card
minutes earlier. **Name-byte validation passes them.** A load would have gated
fine, cleared RAM, and then found nothing: §170's failure exactly, reached
through a check that was working as designed.

**Two existing guards both miss this:**

- name-byte validation catches *garbage*, and this is not garbage;
- echo-detection as previously stated catches an *empty* partition, and this
  partition is not empty.

**Neither catches a stale directory whose cached content is itself valid.**

**The third clause, and it is a cross-partition test rather than a per-listing
one:** *if every partition beyond the first echoes the first, the medium is
absent, however well-formed the names are.* A real multi-partition card has
different content per partition — that is what a partition is — so an all-echo
sweep is only producible from a single cached read. **A manifest count on one
known partition settles it outright**: partition A holding 4 volumes where the
manifest says 20 is decisive on its own.

**The general form:** a validity check answers "is this well-formed", never "is
this current". Freshness needs its own evidence, and the cheapest source of it
is a cross-check the cache cannot fabricate — two partitions that must differ,
or a count known in advance.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
