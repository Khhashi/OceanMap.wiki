# Project plan

OceanMap should make modelled ocean data easier to understand. The first users are people who work in Norwegian aquaculture.

## First version

The first version covers a small area of Hardangerfjorden, using open NorKyst data. A user should be able to:

1. Choose a position, a time and a depth.
2. See current speed and direction on the 3D map.
3. Compare vertical profiles.
4. Ask the AI about the results and see the source, model version and uncertainty.

Temperature and salinity will be added when the data is checked.

## Not in the first version

- A digital twin of the whole ocean
- Navigation or automatic control
- Exact forecasts for single fish farms
- Biological risk alerts

## Phases

| Phase | What we build | Done when |
|---|---|---|
| 1. Foundation | User interviews, data sources, licences | We know the user task and have legal data |
| 2. Interface | Dashboard, search, map and layer controls | The main flow can be tested |
| 3. Data | NorKyst, NetCDF, time, depth, metadata | Every value can be traced to its source |
| 4. 3D view | Map, current arrows, seabed, depth profile | The view matches checked data |
| 5. Time | History, forecasts and comparison | Time and forecast type are always clear |
| 6. AI analyst | Questions, data tools and sources | The AI only uses real calculations |
| 7. Pilot | Testing with aquaculture users | Problems and value are evaluated |
| 8. Next steps | Sites, reports, more areas | Based on the pilot results |

## Follow the work

Every task in the plan is a GitHub issue on the [Scrum board](https://github.com/users/Khhashi/projects/19). See the full [project plan](https://github.com/Khhashi/OceanMap/blob/main/docs/PLAN.md).

Back to [[Home]].
