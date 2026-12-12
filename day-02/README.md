# Day 2 · Fulminating Farmland

## Part 1 · Distance traveled

From the repository root, build and run the robot on the [puzzle input](https://adventofcode.com/2026/day/2/input).

```sh
mkdir -p build
../wove/build/wovec build day-02/day-02-part-1.wove -o build/day-02-part-1
build/day-02-part-1 < day-02/day-02.txt
```

The robot starts at red. Its distance modulo six gives its position in `roygbv`. It moves before checking the next color, so repeating a color takes six steps.

Run `build/day-02-part-1 < day-02/example.txt` to check the first example.

| Program | Distance |
| --- | ---: |
| `obbvb` | 16 |
| `roygbv` | 11 |
| `vbgyor` | 30 |
| `vvvvvv` | 35 |

## Part 2 · Longest available move

```sh
mkdir -p build
../wove/build/wovec build day-02/day-02-part-2.wove -o build/day-02-part-2
build/day-02-part-2 < day-02/day-02.txt
```

Repeating the current color moves six steps, so the robot uses every copy before switching. The next best color is the first available one looking backward around the cycle. Starting at red, the groups follow `rvbgyo`, skipping absent colors.

Count six steps per instruction. Each switch loses one step per position crossed in that backward order. Those gaps add up to the zero-based index of the last group, so only the instruction count and largest index matter. For `rybryb`, the order is `rrbbyy` and yellow has index 4, giving `6 × 6 − 4 = 32`.

| Program | Distance |
| --- | ---: |
| `rybryb` | 32 |
| `vrvbvg` | 33 |
| `groovyyoyo` | 55 |
| `roygbvroygbvroygbv` | 103 |
