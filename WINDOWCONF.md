# §WINDOWCONF — confidence is window-dependent, and the spread is itself a measure


**Status:** measured 2026-09-04. Changes what the confidence table can claim.

Scoring the same E4XT captures against the same MPC sources through each of the
five windows gives materially different confidences for six of ten rows:

    slot  program                peak  attack   early     mid    full   spread
    P000  the ch1 lead program       0.813   0.939   0.932   0.914   0.927   0.126
    P001  the ch2 lead program        0.918   0.934   0.926   0.348   0.844   0.586
    P002  the ch3 lead program       0.846   0.786   0.767   0.338   0.754   0.508
    P006  the ch8 lead program        0.863   0.769   0.742   0.602   0.767   0.261
    P009  the ch10 lead program    0.739   0.803   0.593   0.093   0.806   0.713
    P008  the ch9 bass program  0.917   0.925   0.961   0.941   0.961   0.044

**A single scalar "confidence per conversion" is under-determined.** P009 is
either 0.09 or 0.81 depending on a choice nobody had justified — and the first
version of this pipeline would have printed one of those numbers with no
indication that the other existed. Had the window been chosen at capture time,
as originally planned, the table would have carried a hidden constant.

**But the spread is not noise, it is signal.** The windows sample the note at
increasing ages, so a row that scores well at `attack` and badly at `mid` has a
conversion that starts right and **diverges as the envelope runs** — which is
exactly what an envelope-conversion fault looks like, and this project has a
known one on the K2000 ([§KRZENVLOOP](KRZENVLOOP): an envelope held past its own
Att+Dec+Rel re-triggers instead of holding silent). `mid` is the most punishing
window on five of six sensitive rows, and that is the age at which decay-rate
differences have had time to accumulate.

**Consequences for the table:**

1. Report confidence **per window**, not as one number, or name the window in
   the column header. A table headed "confidence" with no window is a claim the
   data does not support.
2. Treat **window spread as an envelope-fidelity measure** in its own right.
   `the ch9 bass program` at 0.044 spread is level-accurate *and*
   envelope-accurate; `the ch10 lead program` at 0.713 is one or the other
   depending on when you look, which is a real and reportable difference
   between two conversions that a single scalar hides.
3. Do **not** pick the flattering window. The instinct to report `full` for
   P009 (0.806) over `mid` (0.093) is exactly the trap; if a window is chosen
   it must be chosen once, for a stated reason, and applied to every row.

**Still open:** the choice itself. `peak` is the most anchor-tolerant and the
least averaged; `mid` is the most sensitive to envelope faults and the most
exposed to anchor error. That trade needs deciding on the full three-machine
data, not on the E4XT column alone.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
