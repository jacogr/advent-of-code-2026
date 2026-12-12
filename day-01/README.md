# Day 1 · Dusty Shed

Both parts read the same [puzzle input](https://adventofcode.com/2026/day/1/input) from `day-01/day-01.txt`. Run the commands below from the repository root.

The [shared inventory code](inventory.wove) counts IDs from 0 to 999. After each selection, it clears the winning count so each ID contributes to the product only once.

## Part 1 · Most common IDs

Multiply the three IDs with the largest counts.

```sh
mkdir -p build
../wove/build/wovec build day-01/day-01-part-1.wove -o build/day-01-part-1
build/day-01-part-1 < day-01/day-01.txt
```

For the example, `build/day-01-part-1 < day-01/example.txt` prints `186276`.

## Part 2 · Least common IDs

Multiply the three IDs with the smallest positive counts. This skips IDs that never appear.

```sh
mkdir -p build
../wove/build/wovec build day-01/day-01-part-2.wove -o build/day-01-part-2
build/day-01-part-2 < day-01/day-01.txt
```

For the example, `build/day-01-part-2 < day-01/example.txt` prints `193050`.
