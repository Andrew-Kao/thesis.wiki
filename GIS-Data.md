* [Open Street Map](https://gisgeography.com/openstreetmap-download-osm-data/) - free and has buildings mapped, coverage may vary (free alternative to google maps)
* [Esri](https://hub.arcgis.com/pages/open-data) - massive database, let's see what's actually relevant
* [USGS Earth Explorer](https://earthexplorer.usgs.gov/) - Satellite Imagery
* [NASA Socioecon](https://sedac.ciesin.columbia.edu/) - seems less relevant (agriculture, climate, conservation, governance, hazards, health, infrastructure, land use, marine and coastal, population, poverty, remote sensing, sustainability, urban and water)


General [list](https://gisgeography.com/best-free-gis-data-sources-raster-vector/) (most sourced above already)


## Dataverse

### Mass. Shopping Malls
Link [here](http://hgl.harvard.edu:8080/opengeoportal/?BasicSearchTerm=LayerId%3aHARVARD.SDE.MEAMALL95PT). Not thrilled about it, but we get the name.

### Mass. School Enrollment & Births
Link to schools [here](http://hgl.harvard.edu:8080/opengeoportal/?BasicSearchTerm=LayerId%3aHARVARD.SDE.MEASCHRACE9094) and births [here](http://hgl.harvard.edu:8080/opengeoportal/?BasicSearchTerm=LayerId%3aHARVARD.SDE.MEABR9093). This  one is by race/ethnicity, and might be persuasive for migration arguments, or to demonstrate enclaves in the first place. 

## Gov
* Seattle Fire calls [here](https://data.seattle.gov/Public-Safety/Seattle-Real-Time-Fire-911-Calls/kzjm-xkqj) is complete with sp points, but it's just Seattle?
* HUD data on multifamily units [here](https://catalog.data.gov/dataset/assisted-housing-multifamily-properties-assisted)! It contains manager name, but also income of people inside, and age distributions etc, but also % hispanic.... this is a gold mine!!!! 

Work with the [query](https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services/Multifamily_Properties_Assisted/FeatureServer/0/query?where=&objectIds=6&time=&geometry=&geometryType=esriGeometryEnvelope&inSR=&spatialRel=esriSpatialRelIntersects&resultType=none&distance=0.0&units=esriSRUnit_Meter&returnGeodetic=false&outFields=PCT_HISPANIC&returnGeometry=true&featureEncoding=esriDefault&multipatchOption=xyFootprint&maxAllowableOffset=&geometryPrecision=&outSR=&datumTransformation=&applyVCSProjection=false&returnIdsOnly=false&returnUniqueIdsOnly=false&returnCountOnly=false&returnExtentOnly=false&returnQueryGeometry=false&returnDistinctValues=false&cacheHint=false&orderByFields=&groupByFieldsForStatistics=&outStatistics=&having=&resultOffset=&resultRecordCount=&returnZ=false&returnM=false&returnExceededLimitFeatures=true&quantizationParameters=&sqlFormat=none&f=html&token=) and some documentation on ArcGIS documentation [here](https://developers.arcgis.com/rest/services-reference/query-map-service-layer-.htm)