# png-squeeze entry

Lossless PNG squeezer for 1280x720 RGBA screenshots. Run:

```
MAKEFUN_INPUT_DIR=<input dir> MAKEFUN_OUTPUT_DIR=<output dir> node main.ts
```

How it squeezes: decodes the stored PNG, reduces the colour type
(palette when at most 256 colours, grey / grey+alpha for grey images, RGB
with a tRNS key when transparency is a single colour, else RGBA), picks
filters per row (fixed, minimum-sum, fewest-pairs, or per-row brute force
scored by a small zlib trial), screens every candidate with zlib level 6,
then re-encodes the winner at zlib level 9 trying a few configurations and
keeping the smallest. Fixed effort only: no clock, no environment, no
randomness, so two runs produce byte-identical output.

https://make.fun/?ref=sanbg0sm
