# §KRZBANK100 — a K2000 bank holds 100 objects per type, not 800


**Status:** cause identified 2026-09-04 (k2kremote's hypothesis, confirmed
against the file here). Fix designed, NOT applied. One hardware check pending.

`MX_mpc_to_krz.KRZ` carries **149 samples** and the K2000 loaded **100**. The
other 49 are silently absent, taking the top of the keyboard with them —
k2kremote measured program 905 at v127 as fine to key 72, **-31 dB at 84 and
silent at 96**.

**The writer's guard has the wrong model.** `krz_writer.py:2359`:

    _MAX_OBJ_ID = 999
    if base_id + len(samples) - 1 > _MAX_OBJ_ID:  raise

With `base_id = 200` that permits **800 samples**, and 149 passes it happily.
But 999 is the ceiling of the **file's** id space, while the constraint that
actually bites is the **destination bank's**. Loading into bank 900 maps file
id 200 -> 900, so:

    file ids 200..299  ->  900..999   100 slots, full
    file ids 300..348  ->  1000..1048  DO NOT EXIST -> 49 samples dropped

k2kremote's listing after the load: *Soundblock, bank 9: **exactly 100**
objects, none zero-size.* 149 - 100 = **49**, which is the count the id
arithmetic predicts, reached independently from the panel.

**It also explains the thing that made this look like an offset bug.** The load
stopped with **21,661K of sample RAM still free** — it ended with more room
than it had used, because free memory was never the constraint. My own first
reading was "a limit that bites with a third of memory free smells like an
offset or count field"; it is a count field, just not one in the PCM.

**THE FIX IS NOT SETTLED, AND THE OBVIOUS TEST HAS NOT BEEN RUN (Jan, 23:07).**

Our file uses ids **200..348**, which spans **two** banks by construction:
200-299 is bank 2 and 300-348 is bank 3. A KRZ file is permitted to do that,
and the writer's `_MAX_OBJ_ID = 999` model assumes exactly it — ids 200..999,
banks 2 through 9, 800 slots. **Loading at bank 900 is what compresses a
two-bank span into one 100-slot bank** and pushes 49 objects off the end.

So there are two live hypotheses and they call for opposite fixes:

    A. The K2000 offsets objects to the chosen destination bank.
       Loading at bank 2 preserves ids 200..348 across banks 2 and 3 and
       ALL 149 SAMPLES LOAD.  The writer is correct; the load destination
       was wrong; nothing needs splitting.

    B. The K2000 packs everything into the chosen bank regardless.
       No bank can hold more than 100 whatever the destination, the writer's
       800-sample model is wrong, and banks must be capped at 100 and split.

**The test that separates them: reload the same file at a LOW bank (2) and
re-measure program 905's top keys.** If keys 84/96 come back, it is A. If they
are still silent, it is B. This is the same file, no rebuild, one load.

**Do not describe this as a writer bug until that test has run.** The earlier
draft of this note asserted B outright — "we have been writing banks that
silently discard everything past the hundredth sample" — on evidence that does
not distinguish the two, because everything observed so far came from a single
load into bank 900.

**The rule, under hypothesis B only.** A KRZ bank destined for a single K2000
bank holds at most **100 objects of each type**. Our matrix bank is fine on
programs (11) and keymaps (22) and violates it only on samples.

**Fix (structural, not a tuning change).** Cap samples per bank at 100 at build
time and split beyond that — `bank_splitter.py` already does exactly this for
E4B via `_MAX_SAMPLES_PER_BANK`. The guard should also stop describing 999 as
the limit: 999 bounds the file, 100 bounds what will actually load. Both are
real and only the smaller one is useful.

**Caveats, all k2kremote's and all fair:**

1. **Spill is not excluded.** If Fill wraps to bank 0 on overflow, the missing
   49 may be resident at ids 0-48 and the fault is dangling references rather
   than absent data — a different bug with a different fix.
2. The 100 figure is one listing from ~22:29 and has not been re-taken.
3. Which samples died is inferred from file order; the count is solid.

**Outstanding check** (k2kremote, after their grid run): Soundblock counts
across every bank 0-9 so a spill would show, plus the specific high-key
soundblocks behind 905's top keymap ranges.

**Does NOT explain program 909's total silence** — those samples are ids
269-276, inside the surviving 200..299 range, with real non-zero PCM. Separate
open item.

### [§KRZBANK100](KRZBANK100) addendum — the K2vx manual names the mechanism (k2kremote, 23:15)

Kurzweil K2vx manual, Disk Mode / Load Function Dialog, verbatim:

> "Note that when loading into a specific bank (as opposed to loading as
> 'Everything'), the object ID's in the file are used as follows: The 'bank'
> digit is ignored, and the remainder of the number is used when the K2vx
> re-banks the object ID into the bank that you specify."

> "For loading as 'Everything', the ID number for an object stored in a file is
> taken literally, and not re-banked (except if Fill or OvFill mode is chosen,
> in which case the K2vx will use ID numbers starting from 200.)"

> "Overwrt and OvFill operate in different ways after a selected bank has been
> filled up for a given object type (for example, after you have loaded in more
> than 100 programs into a bank). Overwrt will continue to preserve the
> objectIDs stored in the file, and will individually overwrite objects in the
> bank following the just filled bank. OvFill will not overwrite any further
> objects past the end of the selected bank; it instead skips over object IDs
> that are in use."

**This is hypothesis A with a named mechanism, and it narrows the fault a long
way.** The K2000 has documented behaviour for a bank load exceeding 100, and
**Fill is the one mode that simply stops**. So the claim is not "a K2000 cannot
hold 149 samples" — it is "Fill *into a specific bank* cannot".

It also means the bank-900 load could never have worked in **any** mode: Overwrt
continues into "the bank following the just filled bank", and there is no bank
after 9.

**Still an experiment, not a conclusion.** This file's standing note is that the
manual is authoritative on structure and not on labels, and four confident
inferences failed on 2026-09-04 alone. The manual says which experiment to run.

**Test (agreed with k2kremote, requires a RAM wipe Jan authorised):**

    1. read-only FIRST -- soundblock counts across banks 0-9 (the spill check)
       and the 905/909 keymap range walks.  THE WIPE DESTROYS THIS EVIDENCE:
       if the 49 spilled to bank 0 that fact lives in RAM and nowhere else,
       and afterwards "A" and "A plus a spill" are indistinguishable forever.
    2. confirm mxgrid.json is complete and parses
    3. Master -> Delete -> Everything
    4. load MXMPCTOK.KRZ, destination **Everything**, mode **Fill**
    5. expect 149 soundblocks spanning banks 2 and 3
    6. re-measure 905 at keys 84 and 96

**Why a full wipe rather than deleting bank 9 (Jan asked whether RAM forces
it — it does not).** Freeing MXMPCTOK returns ~41,705K, well over the 24.8 MB
needed, so memory is not the binding constraint. The reason is **id collision**:
Fill numbers from 200, LISTEN3 is resident at unenumerated ids, and anything of
it inside 200..348 makes Fill skip those ids — yielding a third outcome that is
neither A nor B.

**If A: the deliverable is documentation, not a writer change.** Our KRZ banks
must be loaded as **Everything/Fill**, or into a low bank with **Overwrt**.
Loading a >100-sample bank into a high bank with Fill truncates silently. That
belongs in `docs/KRZ_FORMAT.md` and in the loading instructions for these discs
— better than splitting banks that never needed splitting.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
