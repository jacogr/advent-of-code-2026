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

## Part 2 · Locate light 2026

```sh
mkdir -p build
../wove/build/wovec build day-06/day-06-part-2.wove -o build/day-06-part-2
build/day-06-part-2 < day-06/day-06.txt
```

The [grid solver](grid.wove) measures wire distances from each corner. From the corner with the smallest x and y, distance equals `x + y` minus a constant. From the corner with the smallest x and largest y, it equals `x - y` minus another constant. The known positions of lights 1, 2 and 3 identify both corners and their constants. Adding and subtracting the two resulting expressions for light 2026 gives twice its x and y coordinates.

Run `build/day-06-part-2 --example < day-06/example.txt` to use the example positions and look up light 7. The expected output is `12,22`.
