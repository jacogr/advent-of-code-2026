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
