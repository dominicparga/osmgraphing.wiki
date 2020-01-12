## Parsing <a name="parsing"></a>

Currently supported ones can be found in the parsing-module.
In the future, 3 types of files should be parsed:

- `osm.pbf` -> binary (see [pbfreader][github/TeXitoi/osmpbfreader-rs] or [direct implementation][github/stepancheg/rust-protobuf])
- `osm` -> `xml` (see [quick-xml][github/tafia/quick-xml])
- `fmi` -> `txt`/`csv` of certain format (see examples)

Long story short, the pipeline will look like this:

1. Download `raw osm data`
2. Read in `raw osm data` (probably partially)
3. Filter tags
4. Merge and process `osm-nodes` and `osm-edges`
5. Create a `routing-graph`

### Filter tags

For routing, traffic-crossroads are needed and many tags of the provided data is not needed.
So first step will be providing osm data and filtering unnecessary tags in a parsing step.

### Merge and process `osm-nodes` and `osm-edges`

To do routing on the remaining data, the parsing result has to be stored efficiently in a graph structure.
Since nodes are related to location, not to traffic-logic, osm-nodes and osm-edges can be merged into crossroads and edges, so routing algorithms don't have to execute useless steps.

[github/stepancheg/rust-protobuf]: https://github.com/stepancheg/rust-protobuf
[github/tafia/quick-xml]: https://github.com/tafia/quick-xml
[github/TeXitoi/osmpbfreader-rs]: https://github.com/TeXitoi/osmpbfreader-rs
