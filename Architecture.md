# Architecture

This is the planned architecture. No parts are built yet.

## How the parts fit together

~~~mermaid
flowchart LR
  D[NorKyst and open data] --> I[Python / xarray]
  I --> V[Data checks]
  V --> O[File storage]
  V --> P[(PostgreSQL / PostGIS)]
  U[User] --> W[Next.js]
  W --> A[FastAPI]
  A --> O
  A --> P
  A --> L[AI agent]
  L -->|Allowed tools| A
  W --> C[CesiumJS 3D map]
~~~

| Part | What it does |
|---|---|
| Next.js | Dashboard, search, filters, profiles and timeline |
| CesiumJS | 3D map, terrain and current arrows |
| Python / xarray | Reads NetCDF files, cuts out areas and calculates profiles |
| FastAPI | Answers queries, checks access and runs analysis |
| PostgreSQL / PostGIS | Areas, sites, source list and map searches |
| AI agent | Explains calculated results using a few allowed tools |

## Rules for the data

- Current speed is calculated from checked east and north parts.
- Measurements, historical model data and forecasts are always kept apart.
- Missing data is never filled with made-up values.
- Every result stores its source, model version and time.

## Rules for the AI

The server does all calculations. The AI only explains the results and shows source, time and uncertainty. It cannot run its own code, call other websites or give safety advice.

Read the [full architecture document](https://github.com/Khhashi/OceanMap/blob/main/docs/ARCHITECTURE.md).

Back to [[Home]].
