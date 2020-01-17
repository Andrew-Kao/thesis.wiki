* US Census Survey Business Owners - data [here](https://www.census.gov/data/developers/data-sets/business-owners.html). 2007 and 2012 wave, see if we can find SLTV implemented in that gap. 2007 data is [downloaded](https://www.census.gov/data/datasets/2007/econ/sbo/2007-sbo-pums.html), but 2012 data looks like needs to be retrieved via API call.
    * However, 2007 data looks like it doesn't have location data.
    * See documentation for SBO data [here](https://github.com/Andrew-Kao/thesis/wiki/SBO-Data)
* Reference USA: data [here](http://www.referenceusa.com.proxy.uchicago.edu/UsBusiness/Search/Custom/be1f47cbf26f4809878451d2d9ff7f3f) but no API call. Maybe web scraping is the way to go?
    * First, need to combine this with [name classification](https://github.com/Andrew-Kao/thesis/wiki/Name-Prediction)
    * Then, combine with Google Maps query in order to nail down the RD. This gives us more precision with the RD, but the name match is less precise, and we lose out on other covariates... or, we use ArcGIS because we get addresses?
* Crunchbase: Open data map [here](https://data.crunchbase.com/docs/open-data-map)
    * Has owner names, given city and organization name we should be able to Google API query.
* Firms and Business permits: See Washington [here](https://secure.dor.wa.gov/gteunauth/_/)  and Florida has [plenty too](https://www.google.com/search?client=firefox-b-1-d&q=florida+business+permit+search). Chicago has a nice API [here](https://data.cityofchicago.org/Community-Economic-Development/Business-Owners/ezma-pppn). Seattle [here](https://www.seattle.gov/business-licensing-and-taxes/find-a-licensed-business)
    * Florida seems most promising. [Documentation](https://github.com/Andrew-Kao/thesis/wiki/Florida-Business-Data)

Status: Contacted ReferenceUSA, Experian for potential API. If not, build web scraper.