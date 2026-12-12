# Day 12 · Unfathomable Workshop

## Part 1 · Shortest crossing

From the repository root, build and run the solver on the [workshop schematic](https://adventofcode.com/2026/day/12/input).

```sh
mkdir -p build
../wove/build/wovec build day-12/day-12-part-1.wove -o build/day-12-part-1
build/day-12-part-1 < day-12/day-12.txt
```

Breadth-first search measures the shortest paths between the four doors of each mundane room. Each stored distance includes the step into the next room, leaving zero for unreachable pairs. Subtract the last crossing step because the route ends on the rightmost floor tile.

For each recursive template, search a graph of child doorways using the previous level's distances. The solver checks that the mundane doors are centered and that no off-center outer opening connects to another opening at any level. This property of the supplied schematics lets it retain just four doors per room. It exits with status 1 if that check fails.

The initial deployment of room T plus eight expansions requires nine rounds of composition. Run `build/day-12-part-1 < day-12/example.txt` to check the expected distance of `19472200`.
