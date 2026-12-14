# OceanMap

OceanMap is a planned platform for exploring ocean currents, temperature and the seabed in 3D, using real ocean data. An AI analyst will explain the results and show where the data comes from.

**[Scrum board](https://github.com/users/Khhashi/projects/19)** · [Source code](https://github.com/Khhashi/OceanMap) · [README](https://github.com/Khhashi/OceanMap#readme)

> **Planning stage:** The app is not built yet. Everything described here is a plan. OceanMap is not a navigation system or a tool for safety-critical decisions.

## Start here

- [[Project plan|Project-plan]] – goals, first version and planned work
- [[Architecture|Architecture]] – the planned parts of the system
- [[Data and quality|Data-and-quality]] – where the ocean data comes from and how it is checked
- [[Development guide|Development-guide]] – how to follow the work and contribute

## Planned features

- Explore the Norwegian coast and the seabed in 3D.
- Show ocean currents at different depths.
- Look at temperature, salinity and historical data.
- Play back modelled ocean forecasts along a timeline.
- Compare current conditions at selected aquaculture sites.
- Ask the AI questions and get answers with sources.

## Planned technology

| Part | Technology |
|---|---|
| Website | Next.js, TypeScript, Tailwind CSS |
| 3D map | CesiumJS |
| Data processing | Python, FastAPI, xarray |
| Database | PostgreSQL, PostGIS |
| AI | OpenAI API with limited analysis tools |
| Builds | GitHub Actions |

## Project documents

- [Project plan](https://github.com/Khhashi/OceanMap/blob/main/docs/PLAN.md)
- [Architecture](https://github.com/Khhashi/OceanMap/blob/main/docs/ARCHITECTURE.md)
- [Data sources](https://github.com/Khhashi/OceanMap/blob/main/docs/DATA-SOURCES.md)
- [Design](https://github.com/Khhashi/OceanMap/blob/main/docs/DESIGN.md)
- [Test plan](https://github.com/Khhashi/OceanMap/blob/main/docs/TESTING.md)
- [Contributing](https://github.com/Khhashi/OceanMap/blob/main/CONTRIBUTING.md)
- [Security](https://github.com/Khhashi/OceanMap/blob/main/SECURITY.md)
