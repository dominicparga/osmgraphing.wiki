## Cargo

`cargo` is the build-tool of Rust and can be used to run everything except scripts in `scripts/`.
`cargo run` will give you help, e.g. it tells you to use `cargo run --example`.
Running this command will print names of runnable examples.
The parser has been tested with `pbf`-files from `geofabrik` (Germany, Baden-Württemberg, Isle-of-Men).

```zsh
# - run the routing-example with parser inclusive
# - parse provided file (Germany in ~8min) and execute queries
# - Germany is not provided in this repo
cargo run --release --example astar isle-of-man_2019-09-05.osm.pbf
```

## Braess-optimization

The simulation takes some arguments and a config-file-parser isn't implemented yet.
Thus, the relevant commands are collected in the following scripts.
These scripts have been used to create the results in this submission.
Since no dynamic routing is implemented and data-structures are used sorted, the execution is deterministically for same Rust-, repo- and `pbf-file`-version.

Finding src-dst-routes with actual path in the provided graph can consume a lot of time.
Further, it was planned to find paths, where the dst-node has at least the same city-level as the src-node.
This would improve the scenario (going to work).
Unfortunately, this is not implemented.
Thus, this step has been removed from the simulation-core (`osmgraphing::braess`) and src-dst-pairs are stored in a file (like `resources/braess/proto_routes.csv`).
This step is dependent of the graph-instance resulting from the `pbf`-files, but random src-dst-pairs are found via seeded random-objects.

Everything has to be executed from the root-directory, where the `Cargo.toml` lays.

```zsh
cd path/to/project/root # next to Cargo.toml
mkdir -p custom/resources/braess

# generates routes
./scripts/braess/gen_proto_routes.sh

# Runs the braess-optimization
# Per default, 1000 routes are executed twice,
# one optimization step in between.
# This could take a few minutes.
# Generated output can be found in
#
# custom/resources/braess/
./scripts/braess/run_braess_sim.sh

# The generated files will be visualized
# by a little python-script.
./scripts/braess/run_visualization.sh custom/resources/braess/2020-01-12/13-29-00/
```

The Braess-optimization calculates routes, provided by a `csv`-file as src-dst-pairs.
To speed this up, multithreading via `channels` has been implemented.
One master-thread sends src-dst-pairs to worker-threads, returning updated edge-info from the calculated paths.

Result is the following info for each edge, which is part of a route:

```rust
// for identifying edge
pub src_id: i64
pub dst_id: i64
// for plotting, every edge as one circle
// avg between src and dst
pub decimicro_lat: i32
pub decimicro_lon: i32
// to visualize src-dst-distribution
pub is_src: bool
pub is_dst: bool
// for utilization
pub lane_count: u8
pub length_m: u32
pub route_count: u16
```

Note for the utilization: The `route_count` is interpreted as the number of vehicles crossing the street.
For this project, the utilization is defined as the ration between this `route_count` and the number of vehicles, that can be on the street.
To achieve this number, the 2D-volume of the street is calculated by multiplying the `lane_count` with the `length` divided by `7.5 m`.
The `7.5 m` represents one cell-length in the `Nagel-Schreckenberg-Model`, a microscopic traffic-simulation-model based on a cellular automaton.

Averaging the utilization over the `1000 routes` above leads to following mean and standard-deviations for `custom/resources/maps/stuttgart-regbez_2019-09-07.osm.pbf` (not in this repo due to file-size).
Some images can be found in this submission, but the python-plot allows to zoom-in, which is very interesting.
> Note: Yes, 1000 routes and 1000 removed edges.
> The first number is below enough to calculate in a few minutes and the second number fits to the chosen streetgraph.

```python
# Unchanged graph
mean=1.561922498683678
 std=4.036057062699689

# After removing 1_000 most utilized edges
mean=1.545647752987756
 std=3.5992257335942575
```

The lower standard-deviation, but same mean, could be seen as hint for a better distributed traffic.
Some few extreme values are removed while more lower values are increased.
Some plots in this submission tends to show this.
For a solid statement, more computation is needed, but though the setup is very small, the results are already tending to the expected direction.
