## DCAT Schema
DCAT (Data CATalog) is another schema similar to GeoBlacklight. It also borrows many fields from Dublin Core and was designed specifically for sharing data. DCAT is typically expressed as a JSON endpoint that is made up of a catalog of multiple records. Many open data applications feature DCAT endpoints; it is a core part of ArcGIS HUB and Socrata, and an optional plugin for CKAN and DKAN sites.

Finding the DCAT endpoint is usually quite easy. Enter the base URL of the portal, and add /data.json to the end. Check out these pages:
* ArcGIS HUB: Hennepin County, Minnesota GIS Open Data:
    http://gis-hennepin.opendata.arcgis.com/data.json
* Socrata: Chicago Data Portal: https://data.cityofchicago.org/data.json
* CKAN: City of Bloomington, IN Data Portal: https://data.bloomington.in.gov/data.json
* DKAN: Iowa Geodata: https://geodata.iowa.gov/data.json

## Challenges to keep in mind when harvesting from open data portals:
* Items are frequently added and removed - For your geoportal to stay current, you must routinely check for changes to available items from harvested open data portals.
* Metadata quality - Often items have minimal or messy descriptions, titles, and keywords.  Remediation is needed for the records to be discoverable and user friendly.    
* Differences in DCAT schemas - ArcGIS Hub sites are relatively standardized, but there are differences across the other platforms.

![](https://github.com/BTAA-Geospatial-Data-Project/geo4libcamp-metadata-workshop/blob/master/images/workflow.png)