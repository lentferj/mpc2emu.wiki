# §MATRIXALIGN — the conversion bank was built from the wrong source list


**Status:** worked around 2026-09-04 by matching on name; the build script
still needs fixing.

`MX_mpc_to_e4b.E4B` was built from **our own v4 corpus selection**, while the
MPC holds **Jan's 11-track project**. The two overlap heavily — both descend
from the same selection — and diverge from slot 5 up:

    P005 = ch7 (not ch6)      P007 = LD Tube Pipe -> no MPC counterpart
    P006 = ch8 (not ch7)      ch6  = the ch6 keys program -> not in the bank

Three of eleven rows would have compared a **conversion of one program against
a source recording of a different program**. Nothing about the result would
have looked wrong: the captures are clean, the measures all compute, and the
numbers would have been confidently reported. This is the [§GATESUBJECT](GATESUBJECT) class —
a check satisfied by the wrong subject — and it is roughly the eighth instance
in one day.

**It was not caught by our own build.** eosed caught the smoke, by identifying
the pinned presets **by cord signature rather than by name** on the grounds
that "a name can be stale and a routing cannot". That instinct is the general
lesson: when a check can be satisfied by the wrong subject, verify by a
property that is intrinsic to the subject rather than by its label.

**Workaround, not a rebuild.** Ten of eleven presets do have MPC counterparts,
so the run matches **by name**, skips the two orphans and takes 10 rows.
A rebuild would buy one row and cost a card crossing, which is the expensive
step Jan's bench economics say to batch. Map in `matrix_v4/SLOTMAP_e4b.json`.

**The AKAI volume refines the diagnosis and refutes my first reading of it.**
I initially called the E4B bank a stale build, on the timestamps. It is not:

    target  built     has program A  has program B  usable rows
    e4b     21:10:29        no             yes            10
    krz     21:13:44        no             yes            10
    akai    21:13           YES            no             11 of 11

The AKAI volume and the KRZ bank were built within the same minute from
**different source lists**, so this is not a clock problem — one build run
emitted two different program sets, and only the AKAI path used Jan's project.
`ch6` will therefore appear in the AKAI column of the final table and nowhere
else. Whatever selects the source list is not shared across the three target
paths, and that is the actual defect.

**Still open:** `build_matrix_v4.py` should take the project's track order as
its input rather than re-deriving a selection, and all three target paths must
read the SAME list, so bank slot N is channel N+1 by construction instead of by
a JSON file that has to be kept in step.

**Separately, a source-vs-stored slip of mine.** I briefed eosed that a preset
carried **11,409 cents** of velocity->filter. The bank's true maximum is 5329,
and 11,409 cents is ~9.5 octaves against a cutoff range of ~7.5, so the machine
cannot hold it. That is a **source-domain** figure quoted as if it were stored
— the identical error to this afternoon's 17.2/19.0 swings, twice in one day.
Whether `e4b_writer` saturates the velocity->filter cord silently (it has
`e4xt_cord_saturates`, used for the filter *envelope* at :1215) is a real open
question raised by this and is NOT yet answered.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
