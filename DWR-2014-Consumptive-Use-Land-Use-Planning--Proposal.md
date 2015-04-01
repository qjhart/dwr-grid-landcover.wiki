In order to support Water demand predictions, DWR is in need of updated weather, and land-cover classifications for input into the CalSIMETAW model.   CalSIMETAW uses weather parameters derived from both PRISM, and Spatial CIMIS in order to provide it's calculations.  Traditionally, CalSIMETAW has used DWR supplied land-cover, under 20 different crop categories, but they need updated versions of these data.

We propose the following tasks; described in order of delivery: 

1. Provide DWR-gridded 2014 PRISM based weather data.  This will be based in part on provisional PRISM data, as all stable PRISM data is not yet available.
1. Provide 2014 Spatial CIMIS derived weather data.  Spatial CIMIS will be scaled to the 4km x 4km and the PRISM precipitation values will be included.
1. Develop a crosswalk between USDA Cropland Data Layer (CDL) types and the CalSIMETAW crop types
1. Download CDL from 2010 through 2014 for California
1. Develop cropland area estimates for CalSIMETAW types for the DWR grid
1. Update the Detailed Analysis Units (DAU) data layer to the most recent version
1. Aggregate the cropland area estimates to the County-DAU level, for each year 
1. Update (dwr-grid-landcover)[https://github.com/CSTARS/dwr-grid-landcover] project with updated code, and data (if reasonable).

Past work as shown that CDL data do not always match the acreages reported by farmers.  To that end, we will include a second set of processing that includes perturbation of the CDL acreages to match NASS county census data:

1. Create a crosswalk between NASS commodities and DWR Crop types.
2. Retrieve NASS county census data for 2011, 2012 (latest versions).
3. Aggregate CDL data to the California county level.
3. Compare NASS reports to CDL derived acreages on a county level and determine conversion factors.
3. Interactively determine a strategy if overall conversion factors, or county-to-county conversions are significantly unbalanced.
4. Deliver converted crop estimates on the DWR grid, and DAU-County level.

In addition, we will do a similar for Pesticide Use Reporting (PUR) data.  We will:

1. Create a crosswalk between PUR commodities and DWR crop types
2. Retrieve PUR data for 2011, 2012 (latest versions)
3. Aggregate CDL data to California Public Land Survey sections (PLSS). (PUR resolution)
3. Compare PUR reports to CDL derived acreages on a section level and determine conversion factors
3. Interactively determine what to do if overall conversion factors, or county-to-county conversions are significantly unbalanced.
4. Deliver converted crop estimates on the DWR grid and DAU-County level.



