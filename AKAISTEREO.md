# §AKAISTEREO — the sampler does NOT pair `-L`/`-R` (2026-08-17, measured)


**Answered on the S3000XL. There is no `-L`/`-R` convention in the firmware.**

Real library discs name stereo halves with a `-L`/`-R` suffix (`PF BDF C 0-L`)
and there is no stereo flag on disk — the sample header's `0x88` "stereo
partner" is annotated *internal*, a RAM pointer. So the open question was
whether writing name-suffixed pairs would be enough and the machine would pair
them itself. It will not.

Measured by loading a program that references **only the left half**, with the
right half present on the disc but named by nothing:

```
after CLR        programs ['TEST PROGRAM'], samples []
load STPRSHORT   samples ['STPAIR-L']          -R did NOT arrive
after CLR        programs ['TEST PROGRAM'], samples []
load STPRLONG    samples ['STEREOLONG-L']      -R did NOT arrive
```

The `CLR` is load-bearing: memory came back with **zero** samples both times, so
"arrived" means arrived rather than "was already there". `Cursor Prog+Samps`
loads exactly what the program references and nothing more.

The two name forms **agree** here — directory and `RSLIST` both give
`STPAIR-L` — so the absence is real and not the header-versus-directory
artefact that made every sharp in a volume silent ([§AKAINAME](AKAINAME)). That check is
the reason to ask for both forms rather than a yes/no.

`STEREOLONG-L` is **twelve characters exactly** and resolved correctly, so the
name-budget edge is fine in itself: a 10-character base plus the suffix fits.

### The consequence, and it is the silent kind

A program referencing only the left half **loads cleanly, reports no error, is
not dangling** — nothing it asked for is missing — and plays mono. There is no
signal anywhere in the chain: not on the machine, not in our `collect()`, not in
`silence_audit.py`, which looks for zones whose sample is absent.

So writing stereo means **emitting both references explicitly**, and nothing
downstream will catch a writer that emits one. Any future stereo support needs
its own check that both halves of a pair are referenced, because the failure
mode is a quiet halving of the material rather than an error.

Our writer currently mixes stereo down to mono, which is at least honest and is
unaffected by this. What this closes is the design question above it: the
name-pairing route works only if we reference both halves ourselves.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
