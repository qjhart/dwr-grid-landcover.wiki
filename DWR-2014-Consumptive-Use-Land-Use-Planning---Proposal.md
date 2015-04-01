In order to support Water demand predictions, DWR is in need of updated weather, and land-cover classifications for input into the CalSIMETAW model.   CalSIMETAW uses weather parameters derived from both PRISM, and Spatial CIMIS in order to provide it's calculations.  Traditionally, CalSIMETAW has used DWR supplied land-cover, under 20 different crop categories, but they need updated versions of these data.

We propose the following tasks; described in order of delivery: 

1. 2014 PRISM based weather data, (based in part on provisional PRISM data, as all PRISM data for 2014 has not been made stable).
1. 2014 Spatial CIMIS derived weather data.  This scales the CIMIS data to 4km x 4km and also adds in PRISM precipitation measurements.
1. A crosswalk between USDA Cropland Data Layer (CDL) types, and the CalSIMETAW crop types
  Download CDL from 2010,2011,2012,2013,2014 for Califorina
1. Develop area estimates for CalSIMETAW types at the DWR Grid level
1. Update the Current Detailed Analysis Units data (DAU) to the most recent versions
1. Aggregate these estimates to the County-DAU level, for each year 
1. Update dwr-grid-landcover GIT project with updated code, and data if reasonable.

It has been noted in the past however, that CDL data does not match the acreages reported by farmers.  To that end, we will include a second set of processing that includes perturbation of the CDL acreages to match both NASS county census data:

1. Create a crosswalk between NASS commodities and DWR Crop types
2. Retrieve NASS county census data for 2011, and and 2012 (Latest versions)
3. Aggregate CDL data to the CA county level
3. Compare NASS reported to CDL derived acreages on a county level and determine conversion factors
3. Interactively determine what to do if overall conversion factors, or county-to-county conversions are significantly different
4. Deliver Converted crop estimates on the DWR Grid, and DAU-County level

Similarly we will do a similar for Pesticide Use Reporting (PUR) data.  We will

1. Create a crosswalk between PUR commodities and DWR Crop types
2. Retrieve PUR data for 2011, and and 2012 (Latest versions)
3. Aggregate CDL data to the CA section (PUR resolution)
3. Compare PUR reported to CDL derived acreages on a section level and determine conversion factors
3. Interactively determine what to do if overall conversion factors, or county-to-county conversions are significantly different
4. Deliver Converted crop estimates on the Grid, and DAU-County level



