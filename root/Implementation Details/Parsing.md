## Parsing <a name="parsing"></a>

3 types of files should be parsed:

- `osm.pbf` -> binary (see [pbfreader][www_github_pbfreader] or [direct implementation][www_github_pbf])
- `osm` -> `xml` (see [quick-xml][www_github_quick-xml])
- `fmi` -> `txt`/`csv`

Long story short, the pipeline will look like this:

1. Download `raw osm data`
2. Read in `raw osm data` (probably partially)
3. Filter tags
4. Merge and process `osm-nodes` and `osm-edges`
5. Create a `routing-graph`

### Read `raw osm data`

Since osm data is stored in huge xml files (up to GB), reading in those files to parse them could be tricky.

### Filter tags

For routing, traffic crossroads are needed and many tags of the provided data is not needed.
So first step will be providing osm data and filtering unnecessary tags in a parsing step.

### Merge and process `osm-nodes` and `osm-edges`

To do routing on the remaining data, the parsing result has to be stored efficiently in a graph structure.
Since nodes are location related, not traffic-logic related, osm-nodes or osm-edges have to be merged into crossroads and edges, so routing algorithms don't have to execute useless steps.

[www_github_pbfreader]: https://github.com/TeXitoi/osmpbfreader-rs
[www_github_pbf]: https://github.com/stepancheg/rust-protobuf
[www_github_quick-xml]: https://github.com/tafia/quick-xml
