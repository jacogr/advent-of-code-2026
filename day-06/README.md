# Day 6 · Obscured Airfield

## Part 1 · Find the center light

From the repository root, build and run the solver on the [wiring manual](https://adventofcode.com/2026/day/6/input).

```sh
mkdir -p build
../wove/build/wovec build day-06/day-06-part-1.wove -o build/day-06-part-1
build/day-06-part-1 < day-06/day-06.txt
```

Record each wire in both directions. Corners have two neighbors and other boundary lights have three. Start a breadth-first search from all of them at once. Each successive layer is one step farther from the nearest edge. In an odd square grid the last layer contains just the center light.

Run `build/day-06-part-1 < day-06/example.txt` to check the example. The expected ID is `6`.
