# Day 7 · Lava Flows

## Part 1 · Locate the shovel

From the repository root, build and run the solver on the [location instructions](https://adventofcode.com/2026/day/7/input).

```sh
mkdir -p build
../wove/build/wovec build day-07/day-07-part-1.wove -o build/day-07-part-1
build/day-07-part-1 < day-07/day-07.txt
```

Each pass records absolute positions, applies signed offsets to known locations and averages pairs of known endpoints. When several instructions describe the same location, the first one with enough information establishes its coordinates. The solver stops when it finds `SHOVEL` or exits with status 1 if a pass adds no locations.

Run `build/day-07-part-1 < day-07/example.txt` to check the example. The expected coordinates are `10185,13797`. The unresolved reference to `H` is unrelated to the shovel.
