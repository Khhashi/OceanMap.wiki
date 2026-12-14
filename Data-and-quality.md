# Data and quality

OceanMap will only use ocean data that we are allowed to use. None of the sources below are connected yet.

## Planned data sources

| Source | What we want to use it for |
|---|---|
| [NorKyst](https://norkyst.github.io/model_doc/index.html) | Currents, temperature and salinity at different depths |
| [MET Norway THREDDS](https://thredds.met.no/) | NetCDF model data, history and forecasts |
| [Institute of Marine Research](https://stromkatalogen.hi.no/) | Extra current data for comparison |
| [Copernicus Marine](https://data.marine.copernicus.eu/) | Data for larger ocean areas |
| [Kartverket](https://www.kartverket.no/api-og-data/terrengdata) | Terrain and depth data, where allowed |
| [MAREANO](https://www.mareano.no/) | Seabed information |
| [BarentsWatch](https://developer.barentswatch.no/) | Aquaculture sites, once access is clear |

## Before we import data

1. Write down the dataset, model version, licence and how to credit it.
2. Check the grid, depth levels, time range, units and land masks.
3. Download only a small area through an allowed service.
4. Compare the result with the original data.
5. Save the source and a checksum together with the result.
6. Show the limits of the data in the app.

## Important

- NorKyst may not be detailed enough for narrow fjords or single fish farms.
- Oxygen is not part of the first version.
- We never get around access limits on detailed depth data.
- Data from other sources is not covered by the MIT License.

Read the [full data sources document](https://github.com/Khhashi/OceanMap/blob/main/docs/DATA-SOURCES.md).

Back to [[Home]].
