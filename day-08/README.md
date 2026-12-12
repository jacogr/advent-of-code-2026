# Day 8 · Word Pass

## Part 1 · Extend the seed

From the repository root, build and run the solver on the [puzzle input](https://adventofcode.com/2026/day/8/input).

```sh
mkdir -p build
../wove/build/wovec build day-08/day-08-part-1.wove -o build/day-08-part-1
build/day-08-part-1 < day-08/day-08.txt
```

At step `n`, append the letters at positions `2n - 1` down to `n`, counting from one. Stop once the sequence includes the last requested letter. For example, step three copies positions 5, 4 and 3 of `abcdeacb`, appending `edc`.

Run `build/day-08-part-1 < day-08/example.txt` to check the example. The eight letters starting at position 60 are `dceacbed`.

## Part 2 · Shift the start by 100 trillion letters

```sh
mkdir -p build
../wove/build/wovec build day-08/day-08-part-2.wove -o build/day-08-part-2
build/day-08-part-2 < day-08/day-08.txt
```

Both parts use the [same solver](sequence.wove) to trace each requested letter back to the seed. After step `n`, the total length is `L = seed length + n(n + 1)/2`. Binary search finds the first step whose length reaches the requested position `p`.

The last letter of the reversed block came from position `n`. Moving back `L - p` places in that block moves forward the same distance in the source. Repeat with position `n + (L - p)` until it lies in the seed.

Run `build/day-08-part-2 < day-08/example.txt` to check the example. The expected output is `edebcaac`.
