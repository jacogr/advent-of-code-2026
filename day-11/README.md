# Day 11 · Sprawling Warehouse

## Part 1 · Locate item 2026

From the repository root, build and run the solver on the [logistics program](https://adventofcode.com/2026/day/11/input).

```sh
mkdir -p build
../wove/build/wovec build day-11/day-11-part-1.wove -o build/day-11-part-1
build/day-11-part-1 < day-11/day-11.txt
```

Start the accumulator at 2026. For each instruction, test its condition against the current value. If the condition holds or is absent, update the accumulator with `acc + X` or `X - acc`. Both comparisons are strict, so equality skips the update. The solver uses signed 64-bit arithmetic for the large constants and negative intermediate values.

Run `build/day-11-part-1 < day-11/example.txt` to check the example. The expected location ID is `3545`.

## Part 2 · Count locations that return 2026

```sh
mkdir -p build
../wove/build/wovec build day-11/day-11-part-2.wove -o build/day-11-part-2
build/day-11-part-2 < day-11/day-11.txt
```

Work backward from the single desired output. At each instruction, count the inputs that reach 2026 through the rest of the program. An unconditional addition or reflection preserves the count because every output has exactly one input.

A condition splits the integers at `Y` for `acc < Y` or `Y + 1` for `acc > Y`. Count the lower and upper ranges separately. Addition shifts the cutoff by the operand. Reflection maps inputs below `c` to outputs at least `X - c + 1`.

The solver saves one total per suffix. A query above a split uses the upper branch plus the difference between the current and next totals to account for the lower branch. This takes quadratic time and linear space in the instruction count, with no search bounds on location IDs.

Run `build/day-11-part-2 < day-11/example.txt` to check the example. The expected count is `40`.
