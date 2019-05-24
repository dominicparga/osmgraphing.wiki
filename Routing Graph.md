## Nodes

*Coordinates:*  
Nodes have coordinates given in `(latitude, longitude)`.

*Height:*
Nodes have a height, which is relevant for the length of edges between two nodes.
Since the length is calculated in the preprocessing, it could make sense to include the height of nodes as well.
> Default: TODO

## Edges

*Street types:*  
Every edge will have a street type with respective default speed limit.

Accepted tags are listed below with respective default values:

| street type | default speed limit in km/h |
|-------------|-----------------------------|
|             |                             |

*Speed limit:*  
The speed limit is used in `km/h`, which is the provided unit by OSM.
> Default: See table above

*Length:*  
The length is used in `km`, which is the provided unit by OSM.
> Default: Calculated by coordinates (and height?) of involved nodes.

## Other defaults and constants

|      constant     |  value  | notes |
|-------------------|---------|-------|
| earth mean radius | 6371 km | (1) Sphere has same volume as earth ellipsoid. (2) Avg. radius |

## Graph structure

> TODO talk about offset-array by copying from project's README into here

> TODO talk about ID generation --> deterministic

### Access to nodes

To have quick access to nodes and edges of the graph, the node ID should be identical to the index in the offset-array.

> TODO Performance of Rust structs vs. Performance of putting everything into offset-arrays

> TODO A mapping from user's mouse to node ID is needed since user should be able to choose nodes.

### Access to edges

> TODO when is this needed?
