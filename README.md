# Traffic Light Wooden Puzzle Solver

![The wooden puzzle: four cubes with coloured sides](./images/puzzle.jpg)

A Python script that solves the four-cube wooden puzzle. Give it the colours on your cubes, and it tells you which way to turn each one so that no colour repeats along any side.

## Run it

You need Python 3 and no other packages.

```sh
git clone https://github.com/TobyKillen/traffic-light-wooden-puzzle-solver.git
cd traffic-light-wooden-puzzle-solver
python3 solve.py
```

1. Open `solve.py` and change `Cube1` to `Cube4` to match your cubes. The order is front, back, left, right, top, bottom.
2. Run it. It usually takes a second or two, then prints the position of each cube.

## How it works

`cube.py` lists every way each cube can be turned. `solve.py` tries the combinations until the four cubes show no repeated colour along a side.

## Status

Finished and archived. You can still fork it.

## Licence

[MIT](LICENSE). By [Toby Killen](https://github.com/TobyKillen).
