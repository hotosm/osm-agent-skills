---
name: osm-data-sources
description: Use before fetching, downloading or querying any OpenStreetMap (OSM) data, or writing code that does. Picks the right service for the job (Overpass, Geofabrik extracts, SliceOSM, HOT Raw Data API, HOT country exports, Layercake GeoParquet, taginfo, ohsome, replication diffs) so you don't overload volunteer-run servers. Also use for OSM basemaps, geocoding (Nominatim), routing (OSRM), editing via the OSM API, and code using OSMnx, R osmdata or overpy, which call Overpass behind the scenes. The other OSM skills build on this one.
metadata:
  status: provisional
---

# Choosing an OSM data source

Most OSM services are run by volunteers or small teams on limited hardware.
The most common mistake is sending everything to Overpass: big areas,
whole countries, or the same query on a schedule. That's slow for you and
[overloads the public servers](https://community.openstreetmap.org/t/overpass-api-performance-issues/140598).
Usually a file someone has already built is faster, cheaper and more
reliable.

Work out what the person actually needs first, then pick the service. Don't
start from the tool you remember.

## When to use this skill

- Someone needs OSM data: features, tags, boundaries, history or stats
- You're about to write code that calls Overpass, Nominatim, OSRM, the OSM
  API or tile.openstreetmap.org
- You see OSMnx, R `osmdata`, overpy or OSMPythonTools in the code
- A script or app will fetch OSM data more than once

## 1. Pin down the job

Answer these before choosing. Ask if you can't tell from the request.

- **What**: features with geometry, a count, a tag's usage, history, a
  single known element?
- **Where**: a street, a city, a country, the planet? A standard region, or
  a custom shape?
- **How often**: once, by hand? Or in a script, a scheduled job, an app?
- **What format**: `.pbf`, GeoJSON, GeoPackage/shapefile, tables for SQL?
- **How fresh**: is a day old fine (it nearly always is), or does it need
  to be minutes old?

## 2. Triage

Go down the list and stop at the first match.

1. **A count of how often a tag or key is used** → taginfo. Not Overpass.
2. **History, or how things changed over time** → ohsome API (needs a free
   key). For the raw history, the full-history planet or ohsome-planet.
3. **One element you already know the ID of** → the OSM API, e.g.
   `GET https://api.openstreetmap.org/api/0.6/way/123.json`. A few lookups
   are fine. It's not for bulk downloads.
4. **Admin boundaries, coastlines or land/water polygons** → OSM-Boundaries
   or osmdata.openstreetmap.de (ready-made files). For official
   humanitarian boundaries with P-codes, OCHA's COD-AB on HDX (not OSM).
5. **It will run more than once (a schedule, a pipeline, an app)** →
   download an extract once and keep it current with replication diffs.
   Never re-run the same query on a timer.
6. **A small area, once** (a neighbourhood, a few hundred features) →
   Overpass, or Postpass if SQL suits better.
7. **A city or bigger**, pick by format:
   - `.pbf` for a standard region (country, state) → Geofabrik extract
   - `.pbf` for a custom shape, or minutes-fresh data → SliceOSM
   - GIS files with only some tags (GeoPackage, shapefile, GeoJSON) → HOT
     Raw Data API / Export Tool, or HOT country exports if a ready-made
     country layer fits
   - One theme (buildings, roads, health facilities...) for one country, to
     query with SQL, with admin area codes → HOT country exports GeoParquet
     with DuckDB
   - Tables to query with SQL, by theme (buildings, roads, POIs) →
     Layercake GeoParquet with DuckDB
   - Every tag for the whole planet → the planet file from a mirror, or
     Open Planet Data

If the person is **building an app** rather than fetching data:

- **Basemap** → host your own tiles (e.g. PMTiles) or use OpenFreeMap /
  VersaTiles. Never tile.openstreetmap.org.
- **Address or place search** → host Nominatim or Photon, or pay for a
  geocoder. Public Nominatim is 1 request a second at most, with no
  search-as-you-type.
- **Directions** → host OSRM, Valhalla or GraphHopper, or use
  openrouteservice with an API key. Not the OSRM or FOSSGIS demo servers.
- **Editing OSM** → OAuth 2.0, the dev server first, and the
  [Automated Edits code of conduct](https://wiki.openstreetmap.org/wiki/Automated_Edits_code_of_conduct)
  for anything automated. Never edit live data without the human's say.

Tell the person which service you picked and why, in a line. If they asked
for something else (usually Overpass), explain the better option and let
them decide.

## 3. Use it well

A few rules for the services you'll reach for most.

**Overpass**

- Set a bounding box and a `[timeout:]`. Ask only for what you need:
  `out ids;` or `out count;` for counts, `out center;` for points instead
  of full geometry.
- Check `https://overpass-api.de/api/status` for a free slot rather than
  retrying in a loop. On a 429 or 504, back off. Don't switch servers to
  get around limits.
- If the query is slow or times out, the area is too big. Use an extract.
- An app or website that needs Overpass should use a keyed or commercial
  instance (see `references/services.md`), not the public servers.

**Extracts (Geofabrik, SliceOSM)**

- Find the right Geofabrik region in `https://download.geofabrik.de/index-v1.json`
  instead of guessing URLs.
- Cut it down locally: `osmium extract -b <minlon,minlat,maxlon,maxlat>`
  for an area, `osmium tags-filter in.osm.pbf nwr/building -o out.osm.pbf`
  for tags. Or load it with pyosmium, QuackOSM or DuckDB's `ST_ReadOSM`.
- A `.pbf` stores roads and buildings as lists of point IDs, not shapes.
  Turning them into shapes is slow and needs a lot of memory, so don't
  write your own code for it. Use `osmium export` or QuackOSM, or a file
  that already has shapes (Layercake, HOT Raw Data API). `ST_ReadOSM`
  doesn't build shapes.
- To keep it current: `pyosmium-up-to-date file.osm.pbf`. Geofabrik
  extracts carry their own update URL.

**Libraries that call Overpass underneath**

| Library | For big or repeated jobs, use instead |
| --- | --- |
| OSMnx `graph_from_place`, `features_from_*` | `graph_from_xml`, or pyrosm with a `.pbf` |
| R `osmdata` | `osmextract` |
| overpy, OSMPythonTools | pyosmium, QuackOSM, or DuckDB `ST_ReadOSM` |

**HOT country exports GeoParquet**

- Query the file over HTTP, and download it only when you need all of it.
- Filter on the `bbox` column first, then test the exact shape with
  `ST_Intersects`. Select only the columns you need.
- Take the file URL from the `geoparquet` asset of the layer's item in the
  [STAC catalog](https://production-raw-data-api.s3.amazonaws.com/ISO3/catalog.json),
  or build it from the pattern in the
  [DuckDB guide](https://hotosm.github.io/hot-data-exports/use/duckdb/).

**Everywhere**

- Send a User-Agent that names the app (and a Referer for tiles).
- Cache what you download. Don't fetch the same thing twice.
- Credit OpenStreetMap when the data is published or shown
  ([ODbL](https://osmfoundation.org/wiki/Licence),
  [attribution guidelines](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines)).

## Do not

- **Don't download a city, region or country through Overpass.** Use an
  extract.
- **Don't poll a service on a timer.** Use replication diffs.
- **Don't scrape tiles, Nominatim or the OSM API** in bulk, or spread
  requests across servers to dodge limits.
- **Don't point anyone at dead services**: Daylight, Interline extracts,
  OSM QA Tiles, KeepRight, OSM Analytics, the HOT osm-stats API.
- **Don't trust a URL from memory.** Services move. Check the link before
  you put it in code.

## Related skills

None yet. Skills for specific services (Overpass, extracts, Layercake and
so on) will build on this one: pick the service here, then follow that
skill for the details.

## References

- [references/services.md](references/services.md): every service, its
  usage policy and caveats, plus self-hosting tools
- [OSM wiki: Downloading data](https://wiki.openstreetmap.org/wiki/Downloading_data)
- [OSMF usage policies](https://operations.osmfoundation.org/policies/)

---

**This skill is a snapshot** (December 2026). Where a service's own docs or
usage policy disagree with it, they win. Follow them, and
[open an issue](https://github.com/hotosm/osm-agent-skills/issues) so it
gets fixed for everyone.
