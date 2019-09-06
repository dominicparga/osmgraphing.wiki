## Nodes <a name="nodes"></a>

*Coordinates:*  
Nodes have coordinates given in `(latitude, longitude)`.

*Height:*
Nodes have a height, which is relevant for the length of edges between two nodes.
Since the length is calculated in the preprocessing, it could make sense to include the height of nodes as well.
> Default: TODO

## Edges <a name="edges"></a>

*Street types:*  
Every edge will have a street type with respective default speed limit.
See [OSM-wiki Key:highway][www_osm_wiki_highway] for details and descriptions.

Accepted tags are listed below (sorted by descending priority) with respective default values.
International equivalents are depicted [here][www_osm_wiki_highway_equivalents] and shortened/extended below.

`(*)` means the street type is allowed or possible but uncomfortable or unusual.

| street-type | Respective rural roads in Germany | Respective urban roads in Germany | default speed limit in km/h | for vehicles | for bicycles | for pedestrians |
|-|-|-|-:|:-:|:-:|:-:|
| Motorway | "Autobahn" | "Autobahn" | 130 | yes | no | no |
| MotorwayLink | | | 50 | yes | no | no |
| Trunk | "Schnellstraße" | "Schnellstraße" | 100 | yes | no | no |
| TrunkLink | | | 50 | yes | no | no |
| Primary | "Bundesstraße" (national roads) | Highest-level streets | 100 | yes | yes`(*)` | no |
| PrimaryLink | | | 30 | yes | yes`(*)` | no |
| Secondary | "Landesstraße" (regional roads) | Major streets | 70 | yes | yes`(*)` | no |
| SecondaryLink | | | 30 | yes | yes`(*)` | no |
| Tertiary | "Kreisstraße" (local roads) | Streets providing access to suburbs with priority | 70 | yes | yes | no |
| TertiaryLink | | | 30 | yes | yes | no  |
| Unclassified | Streets connecting towns | Industrial areas and providing access to neighborhoods without priority | 50 | yes | yes | no  |
| Residential | | Roads to access houses | 50 | yes | yes | yes |
| LivingStreet | | Pedestrians have right over cars | 15 | yes | yes | yes |
| Service | | Roads to something (e.g. a park) | 20 | yes`(*)` | yes | yes |
| Track | Roads mostly used for agricultural- or forestry-uses | Roads mostly used for agricultural- or forestry-uses | 30 | yes`(*)` | yes`(*)` | yes |
| Road | Undefined roads | Undefined roads | 50 | yes`(*)` | yes`(*)` | yes`(*)` |
| Cycleway | For cycles | For cycles | 25 | no | yes | no |
| Pedestrian | Mainly for pedestrians | Mainly for pedestrians | 5 | no | yes`(*)` | yes |
| Path | Non-specific path, e.g. for walkers | Non-specific path, e.g. for walkers | 15 | no | yes`(*)` | yes |

The following table shows the mappings from `key:value` to above street-types.
Not mentioned `key:value`-pairs are ignored or undetected (or undetected, if the respective source-code prints a warning).

| key:value              | mapped to street-type |
|------------------------|-----------------------|
| highway:motorway       | Motorway              |
| highway:motorway_link  | MotorwayLink          |
| highway:trunk          | Trunk                 |
| highway:trunk_link     | TrunkLink             |
| highway:primary        | Primary               |
| highway:primary_link   | PrimaryLink           |
| highway:secondary      | Secondary             |
| highway:secondary_link | SecondaryLink         |
| highway:tertiary       | Tertiary              |
| highway:tertiary_link  | TertiaryLink          |
| highway:unclassified   | Unclassified          |
| highway:residential    | Residential           |
| highway:living_street  | LivingStreet          |
| highway:service        | Service               |
| highway:track          | Track                 |
| highway:road           | Road                  |
| highway:cycleway       | Cycleway              |
| highway:bridleway      | Cycleway              |
| highway:pedestrian     | Pedestrian            |
| highway:footway        | Pedestrian            |
| highway:steps          | Pedestrian            |
| highway:path           | Path                  |

*Speed limit:*  
The speed limit is used in `km/h`, which is the provided unit by OSM.
> Default: See table above

*Length:*  
The length is used in `km`, which is the provided unit by OSM.
> Default: Calculated by coordinates (and height?) of involved nodes.

### Tag `oneway`

This tag seems to be very creative.

|              tag-value             | tag-value for default behavior |  way-ID  |
|:-----------------------------------|--------------------------------|---------:|
| `yes @ (2018 Aug 0 - 2018 Dec 21)` |              `yes`             | [24379239](https://www.openstreetmap.org/way/24379239) |
| `use_sidepath`                     |              `yes`             | [3701112](https://www.openstreetmap.org/way/3701112) |
| `alternating`                      |               `no`             | [5051072](https://www.openstreetmap.org/way/5051072) |
| `reversible`                       |               `no`             | [4005347](https://www.openstreetmap.org/way/4005347) |
| `bicycle`                          |               `no`             | [25596393](https://www.openstreetmap.org/way/25596393) |
| `recommended`                      |              `yes`             | [38250792](https://www.openstreetmap.org/way/38250792) |
| `-1;no`                            |               `-1`             | [180680762](https://www.openstreetmap.org/way/180680762) |
| `fixme`                            |               `no`             | [199388177](https://www.openstreetmap.org/way/199388177) |
| `left;through`                     |              `yes`             | [679817792](https://www.openstreetmap.org/way/679817792) |
| `undefined`                        |               `no`             | [331847642](https://www.openstreetmap.org/way/331847642) |
| `unknown`                          |               `no`             | [380885551](https://www.openstreetmap.org/way/380885551) |
| `shelter`                          |              `yes`             | [680612616](https://www.openstreetmap.org/way/680612616) |
| `cycle_barrier`                    |               `no`             | [691452957](https://www.openstreetmap.org/way/691452957) |

## Other defaults and constants <a name="others"></a>

|      constant     |  value  | notes |
|-------------------|---------|-------|
| earth mean radius | 6371 km | (1) Sphere has same volume as earth ellipsoid. (2) Avg. radius |

[www_osm_wiki_highway]: https://wiki.openstreetmap.org/wiki/Key:highway
[www_osm_wiki_highway_equivalents]: https://wiki.openstreetmap.org/wiki/Highway:International_equivalence
