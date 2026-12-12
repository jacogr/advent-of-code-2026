# Day 7 · Lava Flows

## Part 1 · Locate the shovel

From the repository root, build and run the solver on the [location instructions](https://adventofcode.com/2026/day/7/input).

```sh
mkdir -p build
../wove/build/wovec build day-07/day-07-part-1.wove -o build/day-07-part-1
build/day-07-part-1 < day-07/day-07.txt
```

Run `build/day-07-part-1 < day-07/example.txt` to check the example. The expected coordinates are `10185,13797`. The unresolved reference to `H` is unrelated to the shovel.

## Part 2 · Locate X

```sh
mkdir -p build
../wove/build/wovec build day-07/day-07-part-2.wove -o build/day-07-part-2
build/day-07-part-2 < day-07/day-07.txt
```

Both parts use the same [equation solver](solve.wove). An offset gives `A - B = delta` and a midpoint gives `2M - A - B = 0`. Keep the target in the last variable column and eliminate the other names using integer arithmetic on both coordinates together. A row containing only the target gives its position, even if other locations remain unknown.

Run `build/day-07-part-2 < day-07/example-part-2.txt` for a small custom check. Both `X` and `M` are halfway between `A` and `B`, so both must be at `14,17` even though neither endpoint is known.
