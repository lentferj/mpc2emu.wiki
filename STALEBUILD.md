# §STALEBUILD — rebuilding into the same directory leaves the old files


**Caught 2026-09-06 before it reached a card, and it would have been worse than
the bug it was fixing.**

`convert.py --overwrite` replaces output files **by name**. It does not empty
the directory. So a rebuild whose fix *changes a name* leaves the old file
beside the new one:

    before the fix   176 samples   ' ACID-000-03' …
    naive rebuild    181 samples   ' ACID-000-03' AND 'ACID-000-036'
    clean rebuild    176 samples   'ACID-000-036' …

**The five orphans are not merely clutter.** That volume already sits at
30.75 MB against the S3000XL's 32 MB ceiling and counts against a ~1006-object
resident pool, so five unreferenced samples could have caused **new** load
failures while appearing to fix the old one — and the volume would have looked
correct to every check that asks "are the samples the program needs present?".

**Delete the output directory before a rebuild whose purpose is to change
names or counts, and verify the count afterwards.** The count is the cheap
check: 176 expected, 181 found.


---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
