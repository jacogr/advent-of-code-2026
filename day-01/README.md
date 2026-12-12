# Day 1 · Dusty Shed

From the repository root, build Part 1 and run the example (expected output `186276`).

```sh
mkdir -p build
../wove/build/wovec build day-01/day-01.wove -o build/day-01
build/day-01 < day-01/example.txt
```

Save your [input](https://adventofcode.com/2026/day/1/input) to `build/day-01.txt` and run `build/day-01 < build/day-01.txt`.

The example and puzzle IDs fit in 0–999. Count each ID, then take the largest count three times, clearing each winner before the next pass. Multiply the winning IDs.
