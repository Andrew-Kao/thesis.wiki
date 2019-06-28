We get 2012 SBO data through an API call. 

## Metrics
Unfortunately, the maximum level of disaggregationn is at the MSA level (metro/micro-). Thus, our sample size will have to be through multiple numbers of these. Ideally, we would have border cleavages coinciding with SLTV contours; realistically, we'll have to do a % overlap kind of thing?

I think it makes sense to impose a cut-off: ie, if more than 15% of the county/MSA is across the border, we don't include it in the analysis.

### Coding ethnicity

Coded Hispanic. Realistically, we probably just need a dummy?

CitiesSDK can let you match census aggregates easily from lat/long [here](https://uscensusbureau.github.io/citysdk/)


## Other Census Data

### ASE
For 'entrepreneurs' but appears to target the same groups? Can still do MSAs, more recent in 2014, but otherwise appears similar. Link [here](https://www.census.gov/data/developers/data-sets/ase.html)

### Migration Flows
This looks useful to control for ID threat — see whether Hispanics are disproportionately moving, or if two way, etc. Link [here](https://www.census.gov/data/developers/data-sets/acs-migration-flows.html)

### ACS
Get data [here](https://www.census.gov/data/developers/data-sets/acs-5year.html) for a variety of individual outcomes.
Info on Block Groups [here](https://www2.census.gov/geo/pdfs/reference/GARM/Ch11GARM.pdf) -> should be small enough for our purposes though