# §AKAIPROGSCOPE — three program-scope fields we drop, and what it would take to apply them (2026-09-08)


**Status: MEASURED 2026-09-08 (s3ked, S3000XL, SINGLE mode).** Stereo level is
now APPLIED; octave shift is measured INERT and correctly dropped; program pan
remains reported because its combination rule is still unmeasured.

| field | result |
|---|---|
| `STEREO` 0x17 | **linear in amplitude**, `20·log10(x/99)`, mean error **0.035 dB** over four points — **established on 60..99 only** |
| `OSHIFT` 0x15 | **INERT** — stored and read back, pitch does not move, 0.0 cents across −1/0/+1 on two detectors |
| `PANPOS` 0x18 | **live and strong** (+50 → +48.23 dB L/R balance) but the combination with zone pan is **VOID, not measured** |

**Two results inverted what this project believed.**

**The stereo-level concern was real in magnitude and wrong in direction.** This
section previously warned that a program at level 90 rendered 5.8 dB too loud,
from the program-loudness law. The measurement says **0.9 dB** — so the old
renderer was close to right and the proposed fix would have been a large
regression. *The hypothesis was not merely unconfirmed; acting on it was the
risk.*

**Octave shift is inert, so dropping it was correct and the diagnostic was
harmful.** The earlier code emitted `content_lost=True` and told the user to
transpose by hand — advice that would introduce a pitch error the hardware does
not produce. The S1000 document calls offset 21 a ±2 octave shift; the
S2800/S3000 document says *"Range: 0. Description: Not used"*, and **the
S3000-family document is right for this machine**. No amount of reading settles
a disagreement between two vendor documents.

**Level 0 is a routing choice, not a level one** — *"you remove them from the
main mix"*, onto an individual output. Applying the law there gives −39.9 dB, so
a program routed elsewhere would convert to near-silence. It converts at full
level with a warning instead. Real material never sets it (0x17 runs 10–99 over
5,124 programs); a zero-filled header does, which is KGMUTE's trap again.

**Measured across 10..99 — the whole range real material uses.** The first
sweep covered 60..99 and stopped on a stated guard (level 0 looks exactly like
a broken rig). That bound mattered: **1.76 % of library programs sit below 60**,
down to 10. Rather than leave a caveat, s3ked swept the rest:

| x | measured | `20·log10(x/99)` | residual |
|---|---|---|---|
| 60 | −4.431 | −4.350 | −0.081 |
| 40 | −7.954 | −7.872 | −0.082 |
| 20 | −14.073 | −13.892 | −0.181 |
| 10 | −20.157 | −19.913 | −0.244 |

**Proportionality holds to 0.244 dB across the field.** Nothing is extrapolated
any more; the below-range diagnostic survives only for 1–9, expressible but
never observed.

**The residuals are structured and are deliberately NOT modelled.** They grow
monotonically as x falls, and a single offset — `(x−0.38)/(99−0.38)` — cuts the
maximum error to **0.060 dB**. That establishes *that* pure proportionality is
not the exact law, **not what the exact law is**: one free parameter against
nine points with no mechanism. 0.244 dB is inaudible, and an unexplained
constant is precisely how `AKAI_ENV2_SWEEP_FLOOR_HZ` entered this codebase.

**And the success criterion nearly hid the structure.** The prediction was
filed in advance as *"mean |error| under 0.2 dB"* and passed at 0.095 — while
the residuals were monotonic the whole time. **A mean of absolute residuals
destroys the sign structure that reveals a systematic term, so it can only ever
confirm.** Filing a falsifier first does not help if the falsifier cannot fail;
the criterion belonged on the *signed* residuals against x.

**Why level 0 cannot be settled on that bench, recorded so nobody spends a
session on it:** the rig captures the **stereo pair only** and individual
outputs were off, so *"gain zero"* and *"removed from the stereo mix"* predict
**the same capture**. Discriminating them needs an individual-output capture the
bench is not wired for. That is a reason, not an open gap.

**The pan combination is VOID and was reported as such.** The probe wrote what
was believed to be a keygroup copy and then the program copy — but there is **no
keygroup-scope `PANPOS`**, so both writes hit one field and the second always
won. The numbers superficially read as "override" and were *not* reported that
way, which is the harder and correct call.

**`PLAYLO`/`PLAYHI` do not gate playback either** — narrowed to 60–62, notes 48
and 72 sounded at full level. This costs us nothing because nothing consumes
them, but it is a **second** documented-but-not-used field in the same header,
and had they been wired up it would have been a live bug.

Original procedure: `docs/re_procedures/akai_program_scope_laws.md`.

`octave_shift` (0x15) and `pan` (0x18) were parsed into the program dict and
read by nobody; stereo `LEVEL` (0x17) was not parsed at all. The writer emits a
fixed 0 / 99 / 0. All three are **program-scope**, so each lands on every voice
— the same shape as `vel_loudness`, which sat unread until [§KRZAMPVEL](KRZAMPVEL) for
exactly this reason.

**Found by reading [ConvertWithMoss PR #400](https://github.com/git-moss/ConvertWithMoss/pull/400)**
(see [§CWMPR400403](CWMPR400403) for the derivation check — their work is independent, and
reading it is what put our own gaps in view).

**Corpus, 10,933 programs over 21 discs, no out-of-range values in any field**
so the reads are aligned:

| field | non-default | note |
|---|---|---|
| stereo `LEVEL` | **12.3 %** | at the commonest non-default (90) the measured loudness law puts it **5.8 dB** below what we render |
| `PAN` | 0.8 % | |
| `OCTAVE` | 0.3 % | but a **pitch error of up to two octaves**, not a tone error |

**Why reported rather than applied.** The semantics are settled by the manual;
the three *laws* are not. The octave shift's sign is CWM's description, and
whether `LEVEL` and `PAN` reuse the loudness and constant-power laws we already
hold is their assumption. **A wrong sign or a borrowed law is worse than an
honest drop — and a silent drop is worse than a reported one**, which is the
part this change fixes now.

Codes: `AKAI_OCTAVE_SHIFT_DROPPED` (content_lost, carries the semitone offset
to apply by hand), `AKAI_STEREO_LEVEL_DROPPED`, `AKAI_PROGRAM_PAN_DROPPED`.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
