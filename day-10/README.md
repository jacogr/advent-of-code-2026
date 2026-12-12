# Day 10 · Icy Expanse

## Part 1 · Minimum instructions

From the repository root, build and run the solver on the [region maps](https://adventofcode.com/2026/day/10/input).

```sh
mkdir -p build
../wove/build/wovec build day-10/day-10-part-1.wove -o build/day-10-part-1
build/day-10-part-1 < day-10/day-10.txt
```

Each robot in the supplied maps has its own connected maze. Breadth-first search finds the nearest shelter and continues through the maze to verify that no other robot shares it. The solver exits with status 1 if robots share a maze or a robot cannot reach a shelter.

Since the routes are disjoint, the robots can follow their shortest paths one at a time without colliding. Add the distances within each region, then multiply the region totals.

Run `build/day-10-part-1 < day-10/example.txt` to check the example. The three regions require 28, 36 and 48 instructions, giving `48384`.

## Part 2 · Broadcast instructions

```sh
mkdir -p build
../wove/build/wovec build day-10/day-10-part-2.wove -o build/day-10-part-2
build/day-10-part-2 < day-10/day-10.txt
```

The [map reader](regions.wove) checks that each robot has its own connected maze with exactly one shelter. A blocked move keeps the robot in place. Robots on shelters still respond to commands.

The [broadcast solver](broadcast.wove) splits each region into groups of up to four robots. For each group, a reverse breadth-first search from the shelters computes the fewest broadcasts needed from every combination of positions. If the region fits in one group, this gives the answer directly.

For larger regions, every broadcast must work for all groups. The largest group distance is a lower bound on the number of moves left. Search with increasing move limits, skipping a branch whenever any group needs more moves than remain. The first successful limit is the minimum.

Run `build/day-10-part-2 < day-10/example.txt` to check the example. The regional minimums are 21, 16 and 34, giving `11424`.
