# §NOISEFLOOR — the pre-roll is not a noise floor


**Status:** fixed 2026-09-04 in `tools/matrix_measure.py::_robust_floor_db`.

Every SNR, every silent/dropped-note gate and therefore every "is this row
measurable" decision hangs off one number: the capture's noise floor. It was
estimated as the RMS of the pre-roll before the first note, `[:anchor-0.2]`,
and that estimator fails in two ways that both occurred in one evening.

**1. The window can be too short to estimate anything.** Its length comes from
the comb anchor. `src_ch05_k060` anchored at 0.16 s, so the pre-roll was
**50 ms**, and it read **−43.1 dB** against a true floor near −96.

**2. The window can contain the previous note.** On the drum sweeps the notes
are 0.7 s apart and the preceding hit is still decaying — the same decay-tail
contamination that made a silent drum key read −25.5 dBFS earlier the same day.

Both inflate the floor, and **an inflated floor deflates every SNR measured
against it**, so a capture reads worse than it is for a reason that has nothing
to do with the conversion.

**What it cost.** `the ch5 slow-attack pad` was reported to two peer sessions as "at the
noise floor at source, unmeasurable, mark the row dead in both columns" on a
measured SNR of 6.5 dB. With a robust floor the same captures give **23-64 dB**
and 96 % of cells clearing. The program is ~18 dB quieter than its neighbours —
quiet, not silent — and the E4XT reading it at *its* floor is then explained by
an 18 dB deficit meeting a capture gain with 19.6 dB of unused headroom. The
conversion is faithful and the row is recoverable with gain. The original
conclusion would have deleted a row from the matrix and recorded a fidelity
fault where there is none.

**The fix.** Floor = 5th percentile of 200 ms windowed RMS across the whole
capture. The quiet stretches between notes dominate a low percentile wherever
they fall, and no single contaminated window can drag it. Across the 66 source
captures this moved cells-clearing-floor+15 dB from 89 % to **96 %**.

**Two floors that are lies in the other direction**, both flagged rather than
silently repaired (a repaired number is indistinguishable from a real one three
days later):

* **−240 dB** — the pre-roll is exact zeros. Digital silence is not a
  measurement; SNR against it is arithmetically enormous and physically
  meaningless. ch6/ch9/ch10 were reporting 220-231 dB "SNR" and would sort to
  the top of any SNR-ranked view for a non-physical reason. Now flagged
  `floor_synthetic` and pinned to −96 dB.
* **Too high** — contamination, as above. Flagged when far off the set median.

**General form, and it is the lesson rather than the code:** a derived quantity
inherits the failure modes of the instrument that produced it. The SNR was not
wrong about the program, it was right about the window — and it does not fail
loudly, it just quietly describes something else. Both peers reasoned correctly
from a number that was measured correctly and meant something other than its
name. Related: [§GATESUBJECT](GATESUBJECT), [§MATRIXKEYS](MATRIXKEYS).

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
