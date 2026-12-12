# Day 3 · Foggy Forest

## Part 1 · Count grid-aligned squares

From the repository root, build and run the solver on the [puzzle input](https://adventofcode.com/2026/day/3/input).

```sh
mkdir -p build
../wove/build/wovec build day-03/day-03-part-1.wove -o build/day-03-part-1
build/day-03-part-1 < day-03/day-03.txt
```

Each tree is a possible top-left corner. For every side length that fits to the right and below, check the other three corners. Trees along the edges or inside the square do not affect the count.

Run `build/day-03-part-1 < day-03/example.txt` to count the four small squares and one large square in the example. The expected output is `5`.

## Part 2 · Count squares at any rotation

```sh
mkdir -p build
../wove/build/wovec build day-03/day-03-part-2.wove -o build/day-03-part-2
build/day-03-part-2 < day-03/day-03.txt
```

The [shared solver](forest.wove) starts at the highest corner, choosing the leftmost one in a tie. From there, it tries edges that go right by `dx` and down by `dy`. Rotating that edge by 90 degrees gives the offset `(-dy, dx)`. Add this offset to both endpoints to find the other two corners. This counts every square once. Part 1 restricts `dy` to zero.

Run `build/day-03-part-2 < day-03/example.txt` to count the same five aligned squares plus one diamond, for a total of `6`.
