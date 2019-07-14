The instrument.

* Overview [study](https://www.fcc.gov/document/hispanic-television-study) of SLTV

Velez, Newman characterization:
`"We evaluate the relationshipbetween ethnic media and political participation usingthe case of Latinos in the United States and employ ageographic regression discontinuity (GRD) approach in-volving FCC reception boundaries that demarcate pointsin space where stations are no longer protected from in-terference. Focusing on the introduction of SLTV sta-tions in North Carolina and Florida, we examine turnoutamong Latinos who fall just inside and just outside thereception boundary for these stations."`

Replication data for their [code](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/QZNGVJ)

See page 45 of [here](http://www.npstc.org/documents/700mhz_whitepaper.pdf) for potential channel list

Wow somebody actually put together coverage maps [here](https://rabbitears.info/contour.php?appid=1145034)

## Shapefile 

FCC data from 2015 hosted [here](https://data.fcc.gov/download/incentive-auctions/OET-69/) with documentation [here](https://github.com/Andrew-Kao/thesis/wiki/FCC-2015-Contours)

### Propagation Curves

Run calculations [here](https://www.fcc.gov/media/radio/fm-and-tv-propagation-curves)

* HAAT: Height above average terrain, used to see how far the signal propagates
* ERP: Effective radiated power, accounts for boost/attenuation after raw output

FCC (rough) modern coverage data [here](https://www.fcc.gov/media/television/tv-service-contour-data-points)

TVStudy (FCC software for most recent data) [here](https://www.fcc.gov/oet/tvstudy)

and full credit to Trip for helping me out [here](https://www.satelliteguys.us/xen/threads/obtaining-coverage-contours-data.382877/)

## Station Data
Found [here](https://www.fcc.gov/media/radio/cdbs-database-public-files)
* ownership_* files look the most relevant

List of all stations [here](https://en.wikipedia.org/wiki/List_of_television_stations_in_North_America_by_media_market) or [here](https://en.wikipedia.org/wiki/Lists_of_television_stations_in_the_United_States), and Spanish [here](https://en.wikipedia.org/wiki/Category:Spanish-language_television_stations_in_the_United_States_by_state)

Ways to get list of Spanish language TV stations:
- TMS/Gracenote [here](http://developer.tmsapi.com/page/Quickstart_Guide)  -> reached out for customer support, but maybe their API call will be sufficient. See [here](https://github.com/Andrew-Kao/thesis/wiki/TMS-Graceland) now 
- Freedom of Info [here](https://foiaonline.gov/foiaonline/action/public/home/myCases) with context [here](https://www.fcc.gov/general/foia-0)
