# Plasma 2D

A 2D rigid body physics engine written in pure [Blood](https://blood-lang.org). The engine has no dependencies, no C and no system permissions (`caps: []`).

![Three demo scenes side by side: a wrecking ball knocks down a tower and an explosion scatters the bricks, dominoes fall shelf by shelf, and soft jellies drop and pile up](docs/demo.gif)

Three of the four demo scenes, at real speed.

## Run it

You need Blood 0.0.25. The demo has only been run on macOS on Apple silicon.

```sh
git clone https://github.com/manu09810/plasma2d && cd plasma2d
blood run --release demo.main          # interactive demo
blood run --release demo.main -- 4 90  # scene 4, 90 steps in
blood run --release demo.bench.main    # benchmark
blood test                             # tests
```

Drag pieces with the mouse, and right-click to set off an explosion. Keys: `1` to `4` switch scenes, space pauses, `R` restarts, and `E` sets off an explosion in the middle of the pieces.

## Use it

```rust
let w = plasma.World.new(plasma.V2.new(0.0, -10.0))
let _ = w.add_static(plasma.Shape.rect(20.0, 1.0), plasma.V2.new(0.0, -1.0), plasma.Material {})
let ball = w.add(plasma.Shape.circle(0.5), plasma.V2.new(0.0, 5.0), plasma.Material { bounce: 0.8 })
w.step(1.0 / 60.0)
```

Units are metres, kilograms and seconds, with y pointing up. Always use a fixed time step.

## Features

- Circles and convex polygons with 3 to 8 corners. Mass and inertia are worked out for you.
- Friction, bounce and damping, with speculative contacts so fast bodies don't pass through walls.
- Joints: `pin` (a hinge, with `bend_hertz` to resist bending), `rod`, `spring` and `rope`.
- Groups of bodies that don't collide with each other, such as the links of a rope.
- `grab`, `drag` and `drop_grab` for the pointer, plus `pick` and `explode`.
- Deterministic: the same input gives the same bits in the same binary.

## Speed

On an Apple silicon Mac, a pile of 2,003 bodies with 3,322 contacts takes about 1.8 ms per step on one thread. Run `demo.bench.main` to measure yours.

## How it works

`plasma/shape.blood` holds the shapes and collision detection: separating axes, then clipping. `plasma/world.blood` holds the step: sweep and prune, contacts that remember their impulses, and 4 substeps with soft constraints.

## Not there yet

- Sleeping: resting bodies are still simulated on every step.
- Concave and compound shapes, sensors, collision masks and raycasts.
- Threads and SIMD.
- A light chain holding something very heavy stretches. Add a `rope` along it.

Blood is pre-alpha and makes breaking changes. `workspace.blood` pins version 0.0.25.

## License

[MIT](LICENSE)
