# §TAGKEYEDMAP — per-route capture files broke the rig→program map (2026-09-07)


`tests/`-side measurement metadata mapped **rig → program → (role, name)**,
which worked while each machine wrote one features file covering every role it
played. The re-measurement writes **one file per route**, and each restarts its
program numbering, so on one rig a conversion's program 0 and the source
bank's program 0 are different patches. The old keying cannot express both, and
a scorer joining on program number pairs unrelated patches silently.

Program numbers also do not agree across machines: one box loads a route at
ids 200+ where the map recorded 700+, because the bank on that card is not the
bank the map describes. **Join on (role, normalised name); treat the program
number as local to a run.**

Fixed by adding a tag-keyed map plus a `lookup(tag, prog, rig=None)` that falls
back to the old structure, so pre-2026-09-07 captures keep resolving.

**A name-join bug found while doing it, and the reason to keep the two maps
separate.** The old map's names were transcribed from device read-backs — what
each machine's display reported — and one machine truncates. It records a patch
as `<name>` (truncated) where the bank file holds `split patch 2`. The report's name
normaliser strips non-alphanumerics, giving `spacee` and `spaceep`, which **do
not join**. The failure is an empty row, not an error. Both records are accurate
about different things, so they must not be merged without deciding which
source wins.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
