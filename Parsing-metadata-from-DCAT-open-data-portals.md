DCAT (Data CATalog) is another schema similar to GeoBlacklight. It also borrows many fields from Dublin Core and was designed specifically for sharing data. DCAT is typically expressed as a JSON endpoint that is made up of a catalog of multiple records. Many open data applications feature DCAT endpoints; it is a core part of ArcGIS HUB and Socrata, and an optional plugin for CKAN and DKAN sites.

Finding the DCAT endpoint is usually quite easy. Enter the base URL of the portal, and add /data.json to the end. Check out these pages:
* ArcGIS HUB: Hennepin County, Minnesota GIS Open Data:
    http://gis-hennepin.opendata.arcgis.com/data.json
* Socrata: Chicago Data Portal: https://data.cityofchicago.org/data.json
* CKAN: City of Bloomington, IN Data Portal: https://data.bloomington.in.gov/data.json
* DKAN: Iowa Geodata: https://geodata.iowa.gov/data.json


Extracting metadata elements from other schemas or catalogs and programmatically converting them to the GeoBlacklight schema can result in messy values. Clean transformations can be especially difficult if you did not create the original metadata. Differences in spelling, punctuation, or capitalization of values such as place names will create similar, yet redundant, facet values, potentially confounding users. An intermediary step with a spreadsheet is a low barrier method that lets us check for errors and perform metadata normalization + augmentation.
