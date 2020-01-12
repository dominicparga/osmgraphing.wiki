## Welcome to the `osmgraphing` wiki! <a name="welcome"></a>

This project deals with analyzing selfish routing and learning metrics for balancing load in street-networks.
The goal is to do this effectively on a single desktop instead of an expensive cluster.

In `Credits`, you can read about current and former workers of the project and their contribution to it.

---

Following requirements should be fulfilled:

- Machines __up to 16 GB RAM__ (and __4 CPUs or 8 threads__) should be able run the project.
- Preprocessing for the maps below should take __less than 10 minutes__.
- A __routing query__ should be processed in __under 10 seconds__.
- If __Contraction Hierarchies__ are used, the __speedup__ should be __up to 1000x__.
- The project is tested with `Arch-Linux` and `travis-ci`.
- __Test maps__ are `Isle of Men`, `Stuttgart` or `Baden-Württemberg` and `Germany`.

### Download `raw osm data`

Downloaded osm data is provided in xml (`osm`) or binary (`pbf`), where nodes are related to location in latitude and longitude.

Problems will be the size limit of downloading from [openstreetmap][osm], but there are other osm data providers like [geofabrik][geofabrik] for instance.

## Achievements and features <a name="achievements"></a>

| Achievement/Feature | Description |
|---------------------|-------------|
| Rust | At the beginning of this project, we have been total newbies in Rust. It's a great low-level language. |
| Flexible and modular implementation | Although the documentation lacks, the code is very pretty, has lots of comments and is structured well. During coding, I have had always in mind to use config-files later (e.g. json) to configure everything. Thus, the code could be extended easily. |
| Adapt Travis-CI and crates.io | Auto-deployment and automated testing has been implemented. Each tag will be deployed to [crates.io][crates.io/osmgraphing] if the tests pass. |
| Add test-cases | A lot of test-cases have been implemented, finding a few bugs and helping a lot with further development. The refactoring of `A*` was kind of test-driven-developed. |
| Parsing `germany.osm.pbf` in `~8 min` | The parser has been improved and optimized in performance and flexibility. It is written in a cleaner way and many special cases are handled with an node-ID/way-ID attached as comment. Besides `pbf`-files, it can parse an csv-kind `fmi`-file, which is very helpful for testing. |
| Improve and extend routing | The `Dijkstra` for shortest-path-computation has been replaced by an `A*` and some lines around `if`-cases have been swapped to improve performance further (Germany-query of `200 km` can be executed in under `1 s`, `670 km` in around `10 s`). The `A*` supports shortest- and fastest-paths with estimation-fn. Short note about the implementation: The `A*`-creation abstracts over the cost-fn and estimation-fn in a handy way, such that they can be created dynamically (via closures) and with factory-methods outside of the `A*`, but are hold by the `A*` directly, so no extra heap-call from `A*` is needed. Besides that, it is implemented to keep allocated data for repeaded calls. |
| Multithreaded Braess-optimization | See below, but in short: removing streets in a street-network could have a large positive impact on it, even if the removed street is used a lot. |
| The offset-graph can disable edges. | The `offset-graph`-structure is difficult to change, since many information depends on the datastructure-management. Asking for an edge after it has been removed could lead to problems if the idx has been taken as reference due to better performance. That's why the graph stores a `boolean` for each edge if it is disabled. If yes, it won't be returned by the graph, e.g. as `leaving-edge`, but you can still access it, which is important for statistic-updates during the optimization. |

Planned, but not realized features:

- Routing from src-node to dst-node where dst-node has at least the city-level of the src-node.
- The Braess-optimization has been executed locally and kind of poorly.
  A cluster could do a lot more, while this project just shows a way to start and should give some motivation.
- It would have been interesting to see the actual time for routes, not only the theoretical fastest-route.
  This includes a lot of modelling, which thus has been skipped yet.

[crates.io/osmgraphing]: https://crates.io/crates/osmgraphing
[geofabrik]: https://geofabrik.de
[osm]: https://openstreetmap.org
