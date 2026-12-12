# Day 4 · Perilous Pier

## Part 1 · Minimum printing instructions

From the repository root, build and run the solver on the [puzzle input](https://adventofcode.com/2026/day/4/input).

```sh
mkdir -p build
../wove/build/wovec build day-04/day-04-part-1.wove -o build/day-04-part-1
build/day-04-part-1 < day-04/day-04.txt
```

Try instruction lengths in ascending order. For a length of three, the first instruction prints positions 1, 4, 7 and so on. All known colors at those positions must agree. Skip each `?`, keeping any color already seen. Check the other instruction positions the same way. The printer can stop mid-repeat, so the length need not divide the barcode evenly.

Run `build/day-04-part-1 < day-04/example.txt` to check the six example barcodes. Their minimum lengths are 3, 2, 5, 4, 1 and 1, for a total of `16`.

## Part 2 · One continuous barcode

```sh
mkdir -p build
../wove/build/wovec build day-04/day-04-part-2.wove -o build/day-04-part-2
build/day-04-part-2 < day-04/day-04.txt
```

Ignore line breaks and apply the [same period search](barcode.wove) once to the whole barcode. An instruction can now constrain colors across many lines. For example, the lines `r?` and `?r` join to form `r??r`, which needs only one instruction.

Run `build/day-04-part-2 < day-04/example-part-2.txt` to check the Part Two example. Its shortest repeating sequence has length `16`.
