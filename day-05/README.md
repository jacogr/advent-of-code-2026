# Day 5 · Rhythmic Factory

## Part 1 · Reachable microwave displays

From the repository root, build and run the solver on the [puzzle input](https://adventofcode.com/2026/day/5/input).

```sh
mkdir -p build
../wove/build/wovec build day-05/day-05-part-1.wove -o build/day-05-part-1
build/day-05-part-1 < day-05/day-05.txt
```

Starting at zero, try every [button](buttons.wove) on each newly discovered display for three rounds. The first visit uses the fewest presses, so revisiting a display cannot give it more moves. Add each new value to the sum once.

Run `build/day-05-part-1 < day-05/example.txt` to check the example. The 22 distinct displays sum to `4268`.

## Part 2 · Unlimited presses on a four-digit display

```sh
mkdir -p build
../wove/build/wovec build day-05/day-05-part-2.wove -o build/day-05-part-2
build/day-05-part-2 < day-05/day-05.txt
```

The [solver](microwave.wove) starts with zero in a queue. For each queued display, try every button. A result above 9999 leaves the display unchanged. Mark each new value in a table of 10,000 entries before adding it to the queue and the sum. When the queue is exhausted, every reachable value has been counted once.

Run `build/day-05-part-2 < day-05/example.txt` to check the example. The expected sum is `35332647`.
