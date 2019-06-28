We get 2012 SBO data through an API call. However, the maximum level of disaggregationn is at the MSA level (metro/micro-). Thus, our sample size will have to be through multiple numbers of these. Ideally, we would have border cleavages coinciding with SLTV contours; realistically, we'll have to do a % overlap kind of thing?

### Coding ethnicity

Coded Hispanic. Realistically, we probably just need a dummy?

CitiesSDK can let you match census aggregates easily from lat/long [here](https://uscensusbureau.github.io/citysdk/)


## Other Census Data

### ASE
For 'entrepreneurs' but appears to target the same groups? Can still do MSAs, more recent in 2014, but otherwise appears similar. Link [here](https://www.census.gov/data/developers/data-sets/ase.html)

### Migration Flows
This looks useful to control for ID threat — see whether Hispanics are disproportionately moving, or if two way, etc. Link [here](https://www.census.gov/data/developers/data-sets/acs-migration-flows.html)