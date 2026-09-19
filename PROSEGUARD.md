# §PROSEGUARD — a caveat in a docstring does not defend against a printed number (2026-08-18)


**s3ked's generalisation of a bug in our own tool, and it is a different failure
from [§RIGHTNUMBER](RIGHTNUMBER) or [§WRONGLAYER](WRONGLAYER): this one is about tool design.**

`akai_aux_diff.py` infers a record stride from the spacing of changed bytes. Its
docstring said, correctly and in advance:

> two changed fields inside one record produce small gaps that are not strides
> at all, and this cannot tell those apart on its own

Run against the first real specimen it printed **`taking 1 as the stride`** and
laid out fourteen changes as fourteen one-byte records. The true stride was 9.
The warning was right, was written before the failure, sat directly above the
code — and the wrong number shipped anyway.

**Because the reader believes the figure, not the paragraph above it.** A
printed number carries the authority of a computation; a docstring carries the
authority of a note. When they disagree, the number wins, and it wins silently.

### The same shape elsewhere

`_MISC_LOAD_TYPE = (6,7,8,9)` in s3ked's bridge, described in a comment as "the
load type, mirrored". They were four independent action registers — load, delete
from memory, save-create, save-overwrite. Anything iterating that tuple, which
is the obvious thing to do with a tuple of mirrors, would have deleted resident
data and then written to a disk. **A `[:1]` slice was the only thing between
that comment and a user's medium.** The comment was doing safety work and the
code was not acting on it.

### The rule

**If a caveat is load-bearing, it must be in the control flow, not in the
prose.** Concretely:

- Refuse to answer when the data cannot support the answer. Our fix makes the
  differ print *"No gap repeats, so the stride is NOT established"* rather than
  naming the first gap it sees.
- Prefer a structure that cannot express the bad case over a comment warning
  about it — s3ked's own-value sweep detects *"this register acts"* and cannot
  claim *"this value is valid"*, because it never varies the value.
- eosed's soft-key template library ships **empty**, so deny-by-default is the
  initial state rather than a documented policy someone must implement.

All three are the same move: a tool declining to answer a question its data
cannot answer.

### The part worth keeping

The specimen designed to make *fields* findable is what made the *bug* findable.
"Set every field of one record" is precisely the input that breaks a naive
stride inference, so the procedure's most demanding clause was load-bearing
twice over — once for the format, once for the tool reading it.

### [§AKAIAUX](AKAIAUX)-DECODED addendum — the panel readings, 2026-08-18 (Jan)

**Read off the S3000XL's own display for multi part #2 (our part index 1), the
part carrying the planted values. Five confirmations and two corrections.**

```
panel            planted                verdict
name ABCDEF...   PRNAME ABCDEFGHIJKL    match
Pan L13          PANPOS(@24)  = 243     match -- 243 IS -13
Lev 61           "STEREO"(@23) = 61     match, but the field is LEVEL
Send 71          PFXSLEV(@114) = 71     match
FX RV4           PFXCHAN(@113) = 4      match
Ch 16            PMCHAN(@16)  = 22      MISMATCH -- clamped
```

**1. The signed encoding is TWO'S COMPLEMENT, settled.** `243` displays as
`L13`, and only two's complement gives −13 (offset-by-50 gives 193,
sign-magnitude 115). So `PTUNOCM` = `219` is −37 as intended, and all three
signed fields are settled by one reading. This was the open half that no amount
of file diffing could reach — the disk faithfully stored s3ked's encoder's
assumption, and a medium that copies bytes cannot validate their meaning.
**Part #1, unconfigured, reads `Pan MID` for byte 0** — consistent with 0 =
centre.

**2. `@23` is LEVEL, not "stereo".** It was carried in the parameter table as
`STEREO` with range 0..99; the panel calls it `Lev` and shows our 61. A field
name that was never checked against the machine.

**3. `PMCHAN` is clamped: we stored 22, the panel shows `Ch 16`.** The value was
accepted and stored verbatim — s3ked confirmed the readback — so *the register
holds 22 and the machine does not honour it.* This is the `K_FREQ 0..12` shape
that s3ked flagged in their own `params.py`, now demonstrated rather than
suspected: **a declared range describing what a register will store, not what
the machine will act on.** Storage is not acceptance.

**4. CORRECTION TO THIS SECTION'S OWN CLAIM ABOUT THE DRUM FILE.** Above it says
every one of the nine drum fields is "stored verbatim". That is true and it is
narrower than it reads. Jan reports **no drum parameter displays as 7 or 9** —
the values we planted at `+0x07` and `+0x08`. So:

- **file byte == register value** — measured, and what "verbatim" meant here
- **register value == displayed parameter** — NOT established, and false for at
  least those two fields

The two positions are located, and their scale or meaning is not. [§RIGHTNUMBER](RIGHTNUMBER)
in miniature: the sentence was accurate about what was measured and invites a
broader reading. Photograph pending.

**5. The machine HAS an `ENTIRE VOLUME` delete** (s3ked's open item 3). So a
per-volume delete exists and the remote hunt was looking for something real
rather than something absent. Photograph pending.

### [§AKAIAUX](AKAIAUX)-DECODED addendum 2 — the drum record, from a photograph (2026-08-18)

Jan photographed `DRUM INPUT SETTINGS` for input 1 with the planted values live
on the panel. **Six of the nine bytes are named:**

```
+0x00  36  ->  note      displayed C_1     MIDI 36 renders as C_1 here
+0x01  51  ->  sens      verbatim
+0x02  26  ->  trig      verbatim
+0x03   3  ->  V-curve   displayed 4 -- stored 0-based, displayed 1-based
+0x04   5  ->  capture   verbatim, unit mS
+0x05  11  ->  recover   verbatim, unit mS
+0x06  12  ->  ?
+0x07   7  ->  ?         nothing on the page reads 7
+0x08   9  ->  ?         nothing on the page reads 9
```

Unattributed on the display: `on-time 804mS`, `chan 1`, `unit 1`, `input ALL`.
`on-time` was tried as a u16 across every adjacent byte pair — 1804, 3079, 2311,
1801 — and **none gives 804**, so it is scaled, table-indexed, or not in those
bytes.

**This corrects the parent section's "stored verbatim".** That claim was true of
what was measured — *file byte equals register value* — and false as anyone
would naturally read it. Six display verbatim, one is off by one, three do not
appear on the page at all. Three distinct relationships were collapsed into one
word. The measurement stands; the sentence was doing more work than the evidence.

`MIDI 36 -> C_1` is worth keeping on its own: the same octave-convention
question that cost time on the K2000 (`24-108` against a panel saying `C0-C_7`),
answered for this machine from its own display.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
