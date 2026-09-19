# §MODWHEEL — modwheel→depth on every path, and the data-entry fallback (filed 2026-09-14)


**Semantics to preserve**, from the one path that works. `wheel_to_lfo` (Kw) is
the FRACTION of the LFO depth that is wheel-gated: at Kw=1 the LFO is silent at
rest and reaches full depth at full wheel; at Kw=0 it sits at full depth always.
The E4B writer encodes that as a static cord of `D*(1-Kw)` plus a
`ModWheel → CordN-Amount` cord of `D*Kw`. Any new writer must reproduce the same
curve, not merely "route the wheel somewhere".

**K2000 target idiom** (pending the CAL map): `Src2 = LFO1`,
`MinDpt = D*(1-Kw)`, `MaxDpt = D`, `DptCtl = MWheel`. That maps Kw without
approximation IF DptCtl scales between Min and Max rather than offsetting from
Dpt — which is the first thing to check when the panel is next open.

**S3000XL target slot**: `MODSLFOL` (program offset 0x52) is already
"-> LFO1 depth"; it needs its matching `MODVLFOL` amount. Also unknown: whether
that amount ADDS to `LFODEP` or SCALES it. If it adds, a fully wheel-gated
source needs `LFODEP` written at zero with the whole depth in the amount — a
different write, not a different constant.

### Jan's data-entry rule (2026-09-14)

The K2000's **data-entry slider** (`Data`, control source 6, MIDI 06) is used
for live sound shaping the way other machines use the wheel. **A KRZ program
that uses the slider and NOT the wheel should map the slider onto modwheel in
the target format**, or it converts with no live control at all.

Measured over 11,854 K2000 programs, judged on the four filter wires where the
field layout is documented (`Src1`=seg[5], `DptCtl`=seg[7], `Src2`=seg[10]):

    uses MWheel only        4874   41.1%
    uses Data-entry only     937    7.9%   <- the rule recovers these
    uses BOTH               2861   24.1%   <- keep MWheel; the slider has no second home
    uses neither            3182   26.8%

So the rule is worth **7.9% of the corpus**, and the "both" case must NOT be
collapsed -- two sources cannot share one wheel, and the wheel is the one the
target can actually express.

Where the slider points, when it is used:

    F4 upper wire  Src1 2948    F4 upper wire  DptCtl 772
    F2 resonance   Src1 2466    F3 (SEP)       DptCtl 649
    F1 filter freq Src1 1315    F1 filter freq DptCtl 585
    F3 (SEP)       Src1  945    F2 resonance   DptCtl 370

Note this is mostly `Src1` — the slider drives the filter directly rather than
gating a depth — so the K2000 READER's job is wider than the writer's: it has to
recognise "a continuous controller on filter frequency" and not only the
LFO-depth idiom.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
