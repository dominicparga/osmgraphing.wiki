## Structure <a name="structure"></a>

An offset-graph will fulfill the needs of quick component accesses.
Following picture shows a small example of the data structure.

```text
4 --- 3 --- 1 --- 0
|     |     |
+---- 2 ----+

nodes                0    1      2      3     4    _
edge destinations    1  0 2 3  1 3 4  1 2 4  2 3   _
offsets              0    1      4      7    10   12
```

If all edges of node `i` are needed, one can look in the `offset-array` at index `i` and `i+1` to get the range `k`, where the `edge-array` contains all edges of node `i`.
Since `i+1` could lead into an out-of-bounds-exception, the `offset-array` has one last entry in addition.

```text
node i=2
-> range k=(4..7)
-> edges (2->1), (2->3), (2->4)
```

A metric for calculating lengths is needes as well.
`Haversine distance` is the distance (e.g. in meters) between two points on a sphere (given in latitude and longitude).

> TODO talk about ID-generation --> should be deterministic

## Access to components <a name="access"></a>

### Access to nodes

To have quick access to nodes and edges of the graph, the node ID should be identical to the index in the offset-array.

> TODO A mapping from user's mouse to node-ID is needed since user should be able to choose nodes.
> TODO nearest neighbor

### Access to edges

> TODO when is this needed? -> Dijkstra: leaving edges
