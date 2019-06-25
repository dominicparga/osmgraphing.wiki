## Welcome to the `osmgraphing` wiki! <a name="welcome"></a>

This project has just started. Yeah.

In `Credits`, you can read about current and former workers of the project and their contribution to it.

---

## Goal <a name="goal"></a>


Long story short, the pipeline will look like this:

1. Download `raw osm data`
2. Read in `raw osm data` (probably partially)
3. Filter tags
4. Merge and process `osm-nodes` and `osm-edges`
5. Create a `routing-graph`

Following requirements should be fulfilled:

- Machines __up to 16 GB RAM__ should be able run the project.
- Preprocessing should take __less than 10 minutes__.
- A __routing query__ should be processed in __under 10 seconds__.
- If __Contraction Hierarchies__ are used, the __speedup__ should be __up to 1000x__.
- The project should support at least __Ubuntu 18.04__.
- __Test maps__ are `Isle of Men`, `Stuttgart` or `Baden-Württemberg` and `Germany`.

### Download `raw osm data`

Downloaded osm data is provided in xml (`osm`) or binary (`pbf`), where nodes are related to location in latitude and longitude.

Problems will be the size limit of downloading from [openstreetmap][web_openstreetmap], but there are other osm data providers like [geofabrik][web_geofabrik] for instance.

[web_openstreetmap]: https://openstreetmap.org
[web_geofabrik]: https://geofabrik.de