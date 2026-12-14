# Agent Skills

OpenStreetMap has a lot of ancillary services running, which are critical
to many workflows, but are often maintained by volunteers.

With LLM usage becoming more widespread, we are seeing two major concerns:

1. A a huge burden on the maintainers of these tools, as load from LLM agents
   and poorly architected AI-tools increases [past the capability of
   servers to cope](https://community.openstreetmap.org/t/overpass-api-performance-issues/140598).
2. Vibe-coded software that uses OSM and OSM-adjacent APIs to gather data,
   but in a way that is generally not fit for purpose, and extremely
   inefficient for the intended use case (such as regularly scraping
   OverPass at intervals).

The purpose of this repo is to provide some guidance to LLM agents for how
to best interact with the number of OSM-derived services out there, choosing
the correct data format and data cadence for their intended purpose.

It's a small piece of the solution to reduce load on critical services such
as OverPass, when they are not actually needed to solve the problem in many
use cases, and to improve the quality of the tools backed by LLM data.

## Skills

In the [Agent Skills](https://agentskills.io) format, for OpenCode, Pi,
Codex, Gemini CLI, Goose, Claude Code and others.

- `osm-data-sources`: picks the right service for an OSM data task. The
  other skills build on it.

Every service, with its usage policy, is listed in
[services.md](skills/osm-data-sources/references/services.md).

## Choosing a service

### Getting OSM data

```mermaid
flowchart TD
    A([I need OSM data]) --> B{Do I just need to count<br/>how often a tag is used?}
    B -- Yes --> TI[taginfo]
    B -- No --> C{Do I need history, or<br/>how things changed over time?}
    C -- Yes --> OH[ohsome API]
    C -- No --> D{Will this run more than once,<br/>on a schedule or in an app?}
    D -- Yes --> E[Download an extract once,<br/>then keep it updated with diffs]
    D -- No --> F{How big is the area?}
    F -- "A neighbourhood<br/>or a few features" --> OV[Overpass or Postpass]
    F -- "A city or bigger" --> G{What format do I want?}
    G -- "A .pbf file" --> H{Is a standard region<br/>like a country OK?}
    H -- Yes --> GF[Geofabrik extract]
    H -- "No: I need my own boundary<br/>or very fresh data" --> SL[SliceOSM]
    G -- "GIS files with only some tags<br/>(GeoPackage, shapefile...)" --> RD[HOT Raw Data API]
    G -- "One theme for one country,<br/>with admin areas" --> HE[HOT country exports<br/>GeoParquet + DuckDB]
    G -- "Tables I can query with SQL" --> LC[Layercake GeoParquet<br/>+ DuckDB]
    E --> GF

    classDef avoid fill:#fde2e1,stroke:#c0392b
    classDef good fill:#e3f4e1,stroke:#2e7d32
    class OV avoid
    class TI,OH,GF,SL,RD,HE,LC,E good
```

Overpass is fine for small, one-off queries, not for anything big or
repeated.

### Building an app

```mermaid
flowchart TD
    A([My app needs...]) --> M{What for?}
    M -- A background map --> T[Host your own tiles, such as PMTiles,<br/>or use OpenFreeMap / VersaTiles]
    M -- Address or place search --> G[Host your own Nominatim or Photon,<br/>or pay for a geocoder]
    M -- Directions --> R[Host your own OSRM, Valhalla or GraphHopper,<br/>or use openrouteservice with an API key]
    M -- Editing OSM --> E[Use OAuth 2.0, test on the dev server first,<br/>and follow the Automated Edits code of conduct]

    T -. not in apps .-> X1[tile.openstreetmap.org]
    G -. not in apps .-> X2[public Nominatim<br/>for search-as-you-type]
    R -. not in apps .-> X3[OSRM / FOSSGIS<br/>demo servers]

    classDef avoid fill:#fde2e1,stroke:#c0392b
    class X1,X2,X3 avoid
```

## Install

Symlink the skills into your tool's skills folder:

```bash
git clone https://github.com/hotosm/osm-agent-skills

# OpenCode, Pi, Codex
mkdir -p ~/.agents/skills
ln -s "$PWD"/osm-agent-skills/skills/* ~/.agents/skills/

# Claude Code
mkdir -p ~/.claude/skills
ln -s "$PWD"/osm-agent-skills/skills/* ~/.claude/skills/
```

Goose uses `~/.config/goose/skills`. For a single project, link into
`.agents/skills/` or `.claude/skills/` in that repo instead.
