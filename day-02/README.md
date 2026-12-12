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
