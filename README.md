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
