# OSM data services

There are a lot of free, public services built on OpenStreetMap data. This
page lists the main ones, their primary purpose, and a short list of
self-hosted options at the end too.

It's accurate as of December 2026. For a visual version of the first table,
see the
[flowcharts in the README](https://github.com/hotosm/osm-agent-skills#choosing-a-service).
The OSM wiki page on
[downloading data](https://wiki.openstreetmap.org/wiki/Downloading_data) is
also worth a read.

## Which one should I use?

| I want to... | Start with | But consider |
| --- | --- | --- |
| Query a small area, once | Overpass or Postpass | If it runs on a schedule, or covers a city or larger, download an extract instead |
| Run Overpass queries from an app or website | A keyed or commercial Overpass instance | The main public server's usage policy sends apps to these. An extract kept current with diffs, if you can hold a copy |
| Get data for a city, region or country | A Geofabrik extract | SliceOSM, if you need a custom boundary or very fresh data |
| Get GIS files filtered by tag (GeoPackage, shapefile...) | HOT Raw Data API | HOT country exports: download a whole country layer from HDX, or query just the area or features you need from its GeoParquet. If you already have a `.pbf` file, use osmium or QuackOSM on your own machine |
| Analyse a theme (buildings, roads...) with SQL | Layercake GeoParquet + DuckDB | Open Planet Data or the planet file, if you need every tag or feature. HOT country exports, if you need one country with admin area codes on each row |
| Keep my copy of the data up to date | Replication diffs | Don't re-run the same query over and over |
| Look at history or trends over time | ohsome API | The full-history planet or ohsome-planet, if you need the raw history |
| Count how often a tag or key is used | taginfo | |
| Get admin boundaries, coastlines or land/water | OSM-Boundaries, osmdata.openstreetmap.de | For official admin boundaries with P-codes (not OSM), OCHA's [global COD-AB](https://data.humdata.org/dataset/cod-ab-global) on HDX |
| Add geocoding (address search) to an app | A self-hosted or commercial geocoder | Public Nominatim is fine for a few one-off lookups, within its policy |
| Add a basemap to an app | Self-hosted or free vector tiles | Never use tile.openstreetmap.org as an app basemap |
| Edit OSM with a bot, import or mass edit | The OSM API, on the dev server first | Before touching live data, read the [Automated Edits code of conduct](https://wiki.openstreetmap.org/wiki/Automated_Edits_code_of_conduct) and the [import guidelines](https://wiki.openstreetmap.org/wiki/Import/Guidelines) |

## Being a good citizen

Most of these services are run by volunteers or small teams, on limited
hardware. When using any of them:

- Send a User-Agent that says who you are (and a Referer for tiles).
- Read and follow each service's usage policy.
- Don't spread requests across several public servers to get around limits.

OSM data is under the [ODbL](https://osmfoundation.org/wiki/Licence). If you
publish or share it, you need to credit OpenStreetMap somewhere that makes
sense for the medium. The
[attribution guidelines](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines)
have examples.

## Querying small areas

| Service | What it's for |
| --- | --- |
| [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) | Read-only queries over current OSM data, updated every minute. Public servers have strict fair-use limits; check `/api/status` to see if you have a free slot |
| [Other Overpass instances](https://wiki.openstreetmap.org/wiki/Overpass_API#Public_Overpass_API_instances) | The same API, run by others, some needing a key or payment (Geofabrik, FairwayMapper, NextGIS, Mapsource and others). The main public server's [usage policy](https://www.fossgis.de/arbeitsgruppen/osm-server/nutzungsbedingungen/) points apps and websites here. Check each one's limits and terms |
| [Overpass Turbo](https://overpass-turbo.eu) | A web page for writing and testing Overpass (and Postpass) queries |
| [Postpass](https://wiki.openstreetmap.org/wiki/Postpass) | A public PostGIS database you can query with SQL, returning GeoJSON. Run by Geofabrik. It's new, so there are no guarantees |
| [OSM API v0.6](https://wiki.openstreetmap.org/wiki/API_v0.6) | The API for editing OSM. Needs OAuth 2.0; test on the [dev server](https://master.apis.dev.openstreetmap.org) first. Not for downloading data in bulk ([usage policy](https://operations.osmfoundation.org/policies/api/)) |
| [OSM Notes API](https://wiki.openstreetmap.org/wiki/API_v0.6#Map_Notes_API) | Map notes. If you need lots of them, use the daily [notes dump](https://planet.openstreetmap.org/notes/) |

## Downloads and extracts

An extract is a copy of OSM data for one area, usually as a `.pbf` file.

| Service | What it's for |
| --- | --- |
| [planet.openstreetmap.org](https://planet.openstreetmap.org) | The whole world, updated weekly, plus full history and changesets. Please download from a [mirror](https://wiki.openstreetmap.org/wiki/Planet.osm#Planet.osm_mirrors) |
| [Geofabrik Downloads](https://download.geofabrik.de) | Daily extracts by continent, country and region, with update files for each |
| [Geofabrik internal server](https://osm-internal.download.geofabrik.de) | The same extracts, but including user details, plus full-history extracts. Needs an OSM login |
| [OSM France extracts](https://download.openstreetmap.fr) | Extracts for regions worldwide (most detailed for France), with minute-by-minute updates |
| [BBBike Extracts](https://extract.bbbike.org) | Draw your own area and get it in many formats. Also has about 200 ready-made city extracts |
| [SliceOSM](https://slice.openstreetmap.us) | Cut a `.pbf` for any box or shape, from data that's updated every minute. Best for city to country size; for anything bigger or automated, use Geofabrik or the planet. Run by OSM US (formerly Protomaps Extracts) |
| [HOT Export Tool](https://export.hotosm.org) / [Raw Data API](https://hotosm.github.io/raw-data-api/) | Pick an area and the tags you want, and get GIS files (GeoPackage, shapefile, GeoJSON, KML and more). Built for humanitarian work |
| [HOT country exports](https://hotosm.github.io/hot-data-exports/) | Twelve ready-made layers per country (buildings, roads, health facilities...) in GeoPackage, shapefile, GeoParquet and PMTiles, most also in GeoJSON and KML. Rebuilt monthly to yearly, depending on the country; the [update status page](https://hotosm.github.io/hot2hdx-status/) shows each dataset's last update. Published on [HDX](https://data.humdata.org/organization/hot) as `hotosm_<iso3>_<layer>` and in a [STAC catalog](https://production-raw-data-api.s3.amazonaws.com/ISO3/catalog.json) |
| [osmdata.openstreetmap.de](https://osmdata.openstreetmap.de) | Ready-made coastlines and land/water polygons. Run by FOSSGIS |
| [OSM-Boundaries](https://osm-boundaries.com) | Admin boundaries by country and level, in common GIS formats |
| [OpenStreetMap on AWS](https://registry.opendata.aws/osm/) | Planet, history and changesets on S3, for querying with Athena. Check the file dates, as it isn't always current |

## Ready for analysis (GeoParquet and friends)

These are already in a format you can query directly, without loading a
`.pbf` first.

| Service | What it's for |
| --- | --- |
| [Layercake](https://layercake.openstreetmap.us) | Worldwide GeoParquet files by theme (buildings, roads, points of interest, addresses...), updated weekly. Run by OSM US. Experimental |
| [HOT country exports](https://hotosm.github.io/hot-data-exports/use/duckdb/) | One GeoParquet file per country and theme, at `https://production-raw-data-api.s3.amazonaws.com/ISO3/<ISO3>/_layers/osm/<layer>.parquet`. Each row has the admin area codes (P-codes) and names it falls in, from fieldmaps.io. Rebuilt monthly to yearly, depending on the country. DuckDB and GDAL read it over HTTP, so a query can take one area without downloading the country |
| [Open Planet Data](https://openplanetdata.com/datasets/openstreetmap/planet/) | Daily copies of the whole planet as PBF, GOL and GeoParquet |
| [Cadence Maps](https://cadencemaps.infs.ch) | GeoParquet in a layout similar to Overture. Only Germany, Austria and Switzerland for now |
| [QLever OSM](https://qlever.cs.uni-freiburg.de/osm-planet) | Query the whole planet, including geometries, with SPARQL. Built from planet files, so check how old the data is |
| [BigQuery `geo_openstreetmap`](https://wiki.openstreetmap.org/wiki/BigQuery_dataset) | A Google public dataset with planet and history tables. Check how old the snapshot is |
| [Overture Maps](https://overturemaps.org) | Not OSM itself, but some themes mix OSM data with other sources. The schema and licence differ by theme |

## Staying up to date

Rather than downloading everything again, you can apply small change files
(diffs) to a copy you already have.

| Service | What it's for |
| --- | --- |
| [OSM replication diffs](https://wiki.openstreetmap.org/wiki/Planet.osm/diffs) | Change files for the whole planet, every minute, hour or day |
| [Geofabrik updates](https://download.geofabrik.de) | Daily change files for each Geofabrik extract |
| [OSM France replication](https://download.openstreetmap.fr/replication/) | Minute-by-minute change files for each OSM France extract |

## Map tiles and basemaps

A vector map style only works with tiles built to match it. The main
families are OpenMapTiles (used by OpenFreeMap), Shortbread (used by
vector.openstreetmap.org, VersaTiles and the HOT Humanitarian style), and
Protomaps.

| Service | What it's for |
| --- | --- |
| [tile.openstreetmap.org](https://operations.osmfoundation.org/policies/tiles/) | The raster tiles on openstreetmap.org. Capacity is limited: send a Referer or User-Agent, and don't bulk download or save tiles for offline use |
| [vector.openstreetmap.org](https://operations.osmfoundation.org/policies/vector/) | OSMF's Shortbread vector tiles, available since July 2025 and updated every minute. Capacity is limited, there's no uptime guarantee, and bulk downloading isn't allowed |
| Other layers on osm.org | CyclOSM, Humanitarian (run by OSM France), Transport, Tracestrack and others. Each has its own operator and usage policy. Not for app basemaps |
| [HOT Humanitarian style](https://map-style.hotosm.org) | A vector version of the HOT humanitarian map. It's a MapLibre style on top of OSMF's Shortbread tiles, so their policy applies (or point it at your own Shortbread tiles) |
| [OSM US Tileservice](https://tiles.openstreetmap.us) | Vector and raster tiles from OpenStreetMap US. Non-commercial use only unless OSM US gives written permission, and [experimental](https://tiles.openstreetmap.us/usage-policy/), so it can change or stop without notice |
| [OpenFreeMap](https://openfreemap.org) | Free vector tiles in the OpenMapTiles format. You can also host it yourself |
| [Protomaps](https://protomaps.com) | The whole planet as one PMTiles file, which you can host on any static file storage |
| [VersaTiles](https://versatiles.org) | Shortbread vector tiles and styles. You can also host it yourself |

## Geocoding (address and place search)

| Service | What it's for |
| --- | --- |
| [Nominatim](https://nominatim.org) | The OSMF geocoder. The [public server](https://operations.osmfoundation.org/policies/nominatim/) allows at most 1 request per second per app, no search-as-you-type, no systematic queries, and only small one-off bulk jobs. Host it yourself for apps |
| [Photon](https://photon.komoot.io) | Search-as-you-type geocoder from Komoot. The public demo is fair-use only; host it yourself for heavier use |

## Routing

| Service | What it's for |
| --- | --- |
| [FOSSGIS routing](https://routing.openstreetmap.de) | The OSRM and Valhalla servers behind directions on osm.org. At most 1 request per second, and not for apps |
| [OSRM demo server](https://github.com/Project-OSRM/osrm-backend/wiki/Demo-server) | `router.project-osrm.org`, which often appears in example code. It's a demo, not for apps: host OSRM yourself |
| [openrouteservice](https://openrouteservice.org) | Directions, travel-time areas (isochrones) and distance matrices. Free tier with an API key. Run by HeiGIT |

## Tags

| Service | What it's for |
| --- | --- |
| [taginfo](https://taginfo.openstreetmap.org) | How often each tag and key is used, with an API. Use this instead of Overpass for tag counts |
| [OSM Wiki](https://wiki.openstreetmap.org/wiki/Map_features) | What each tag means |
| [id-tagging-schema](https://github.com/openstreetmap/id-tagging-schema) | Presets and fields from the iD editor, in machine-readable form |
| [Name Suggestion Index](https://nsi.guide) | Standard tags for brands, operators and transit networks, in machine-readable form |

## Changesets and history

| Service | What it's for |
| --- | --- |
| [OSMCha](https://osmcha.org) | Review changesets, with flags and filters to spot problems. Run by OSM US. Covers 2023 onward |
| [Real Changesets](https://registry.opendata.aws/real-changesets/) | Full before-and-after data for each changeset, as JSON on S3. The data behind OSMCha |
| [adiffs.osmcha.org](https://adiffs.osmcha.org) | An augmented diff for each changeset at `https://adiffs.osmcha.org/changesets/<id>.adiff`: old and new versions of every changed element, including ways and relations changed because their nodes or members moved. Built from replication files, not Overpass |
| [Achavi](https://wiki.openstreetmap.org/wiki/Achavi) | Shows what a changeset changed on a map. Uses Overpass, so it adds load there |
| [OSM Lab changeset-map](https://wiki.openstreetmap.org/wiki/OSM_Lab_Changeset-map) | A lightweight changeset viewer |
| [osm-revert](https://revert.monicz.dev) | Undo changesets (replaces Revert UI) |
| [OSM Deep History](https://osmlab.github.io/osm-deep-history/) | The full history of a single feature |

## Statistics

| Service | What it's for |
| --- | --- |
| [ohsome API v2](https://docs.ohsome.org/ohsome-api/v2/) | Stats across all of OSM's history: counts, lengths, areas, contributors. Needs a free API key. Version 1 was switched off on 30 Nov 2026. Run by HeiGIT |
| [ohsomeNow stats](https://stats.now.ohsome.org) | Live mapping stats by hashtag or user. Replaced the Missing Maps leaderboards |
| [ohsome dashboard](https://dashboard.ohsome.org) | A point-and-click way to use the ohsome API |
| [neis-one tools](https://neis-one.org) | OSMstats, HDYC user profiles, new mapper tracking and more |
| [Tasking Manager API](https://tasks.hotosm.org) | Mapping stats for HOT Tasking Manager projects and users |

## Data quality

| Service | What it's for |
| --- | --- |
| [Osmose](https://osmose.openstreetmap.fr) | Finds likely errors in the data |
| [MapRoulette](https://maproulette.org) | Breaks fixes into small tasks anyone can pick up |
| [OSM Inspector](https://tools.geofabrik.de/osmi/) | Geofabrik's map views for spotting routing, tagging and boundary problems |
| [ohsome quality API](https://api.quality.ohsome.org) | Quality scores for an area, such as how complete or up to date it is. Run by HeiGIT |

## Tools

### Libraries use Overpass underneath

These libraries send queries to the public Overpass servers by default, and
users often don't realise. For big or repeated jobs, download an extract and
load it locally instead.

| Library | Use instead |
| --- | --- |
| [OSMnx](https://osmnx.readthedocs.io) (`graph_from_place`, `features_from_*`) | `graph_from_xml`, or [pyrosm](https://pyrosm.readthedocs.io) with a `.pbf` |
| R [osmdata](https://docs.ropensci.org/osmdata/) | [osmextract](https://docs.ropensci.org/osmextract/) |
| overpy, OSMPythonTools | pyosmium, QuackOSM, or DuckDB's `ST_ReadOSM` |

### Running it yourself

For when you need more volume, or fresher data, than a public service can
reasonably give you.

| I need to... | Tools |
| --- | --- |
| Read, filter or convert `.pbf` files | [osmium-tool](https://osmcode.org/osmium-tool/), [pyosmium](https://osmcode.org/pyosmium/), [QuackOSM](https://github.com/kraina-ai/quackosm) (to GeoParquet), [ohsome-planet](https://github.com/GIScience/ohsome-planet) (history to GeoParquet), [GeoDesk](https://www.geodesk.com) (GOL files) |
| Make tag-filtered GIS files for a country or area | [oex](https://github.com/osgeonepal/oex) (GeoPackage, shapefile and more; used for the HOT country exports) |
| Keep a copy up to date | pyosmium, [osm2pgsql-replication](https://osm2pgsql.org/doc/manual.html#updating-an-existing-database), [OSM Express](https://github.com/protomaps/OSMExpress) |
| Make and serve map tiles | [Planetiler](https://github.com/onthegomap/planetiler), [Tilemaker](https://tilemaker.org), [osm2pgsql](https://osm2pgsql.org); serve them with [Martin](https://martin.maplibre.org) |
| Geocode | [Nominatim](https://nominatim.org), [Photon](https://github.com/komoot/photon), [Pelias](https://pelias.io) |
| Route | [OSRM](https://project-osrm.org), [Valhalla](https://github.com/valhalla/valhalla), [GraphHopper](https://github.com/graphhopper/graphhopper) |

## No longer running

Please don't use any of these: Daylight (ended May 2024), Interline
extracts, OSM QA Tiles, KeepRight, OSM History Viewer, OSM Analytics, and
the Missing Maps leaderboards / HOT osm-stats API (replaced by ohsomeNow).
