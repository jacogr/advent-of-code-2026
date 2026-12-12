# Day 9 · Peaceful Parlor

## Part 1 · Estimate the print time

From the repository root, build and run the solver on the [mainboard sketch](https://adventofcode.com/2026/day/9/input).

```sh
mkdir -p build
../wove/build/wovec build day-09/day-09-part-1.wove -o build/day-09-part-1
build/day-09-part-1 < day-09/day-09.txt
```

Every trace connects exactly two sides. Two incoming connections determine its shape, as do two closed sides. Board edges and obstructions close a side. Repeat until a full pass makes no changes.

Each known trace contributes its base time multiplied by `1 + row + 1000 × column`, counting rows and columns from zero. Obstructions and unresolved traces contribute zero.

Run `build/day-09-part-1 < day-09/example.txt` or substitute another example below.

| Board | Microseconds |
| --- | ---: |
| `example.txt` | 290521 |
| `example-small.txt` | 50104 |
| `example-large.txt` | 1853455 |
