# §KRZWRONGSAMPLE — a keymap run points at the wrong sample object


**Hardware-confirmed 2026-09-05 by `k2kremote` via SysEx, RAM only, restored.**

In a bank written by our KRZ writer, keymaps 215/216/217 of program 206 carry a
five-entry run pointing at sample **311** (a noise sample) where sample **319**
(the `-061 Db3` member of the multisample sequence) belongs. The run sits
exactly between 318 (`-056 Ab2`) and 320 (`-066 Gb3`), so the sequence has one
member replaced by an unrelated sample.

Repointing those five entries on the instrument:

    k 48    -3.75 ->  -4.22    -0.47 dB   (control)
    k 60   -32.58 ->  -2.62   +29.96 dB   <-- target
    k 72    -7.09 ->  -4.39    +2.70 dB   (control)

**+29.96 dB**, and key 60 now sits with its neighbours instead of 28 dB below
them. The wrong sample was also the bank's **one unreferenced sample**, which is
the same bug seen from the other side.

Keymap entries are 6 bytes; the sample id is a big-endian word at offset
`31 + 6i`. Only the low byte differed, so the corruption is confined to one byte
per entry.

**Root cause in `krz_writer` is NOT yet found — this records the confirmed
symptom, not the fix.** Look at the sample-id assignment where a multisample
keymap is built: an off-by-one or a stale index into the sample table would
produce exactly this, one wrong id in an otherwise correct ascending run.

**Control-move honesty note from k2kremote, worth keeping:** k72's +2.70 dB
looks like an effect and is not — that key has read between -4.4 and -7.8 dBFS
across six runs, so both control moves are inside their own spread.


---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
