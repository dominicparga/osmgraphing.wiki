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

Accepted tags are listed below with respective default values.
`(*)` means the street type is allowed or possible but uncomfortable or unusual.

|  street type   | default speed limit in km/h | for vehicles | for bycicles | for pedestrians |
|----------------|-----------------------------|--------------|--------------|-----------------|
| Motorway       |            130              |     yes      |    no        |       no        |
| Motorway link  |             50              |     yes      |    no        |       no        |
| Trunk          |            100              |     yes      |    no        |       no        |
| Trunk link     |             50              |     yes      |    no        |       no        |
| Primary        |            100              |     yes      |    yes`(*)`  |       no        |
| Primary link   |             30              |     yes      |    yes`(*)`  |       no        |
| Secondary      |             70              |     yes      |    yes`(*)`  |       no        |
| Secondary link |             30              |     yes      |    yes`(*)`  |       no        |
| Tertiary       |             70              |     yes      |    yes       |       no        |
| Tertiary link  |             30              |     yes      |    yes       |       no        |
| Unclassified   |             50              |     yes      |    yes       |       no        |
| Residential    |             50              |     yes      |    yes       |       yes       |
| Living street  |             15              |     yes      |    yes       |       yes       |
| Service        |             20              |     yes`(*)` |    yes       |       yes       |
| Track          |             30              |     yes`(*)` |    yes`(*)`  |       yes       |
| Road           |             50              |     yes`(*)` |    yes`(*)`  |       yes`(*)`  |
| Cycleway       |             25              |     no       |    yes       |       no        |
| Pedestrian     |              5              |     no       |    yes`(*)`  |       yes       |
| Footway        |              5              |     no       |    no        |       yes       |
| Steps          |              1              |     no       |    no        |       yes       |
| Path           |              5              |     no       |    yes`(*)`  |       yes       |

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
