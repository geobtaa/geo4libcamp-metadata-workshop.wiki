## The GeoBlacklight schema https://github.com/geoblacklight/geoblacklight/wiki/Metadata
Geoblacklight is: 
* focused solely on GIS resource discovery 
* designed to enable searching by text, pre-set facets, and spatially 
* based on Dublin Core, with custom elements added for spatial values
* not designed for complete technical documentation, such as a GIS dataset's processing history
* includes elements for external links, such as downloads, web services, or supplemental metadata
* records are formatted as JSON files
* GeoBlacklight metadata is often created by extracting values from a more comprehensive standard, such as ISO, FGDC, or MARC
* It can also be created manually, such as with a spreadsheet

## OpenGeoMetadata (OGM): https://github.com/OpenGeoMetadata
This is a GitHub organization where anyone can share geospatial metadata files. Most of the institutions have shared GeoBlacklight Schema records with the expectation that they can be ingested into other repositories. 

Different institutions organize their OGM repositories in various ways. For example, the BTAA project groups records by collection and names each record by its unique identifier or slug. One of the BTAA collections from OGM, called 02a-01, is included in the workshop folder.


## CSVs & Python for GeoBlacklight Metadata

Extracting metadata elements from other repositories or schemas and programmatically converting them to the GeoBlacklight schema can result in messy values. Clean transformations can be especially difficult if you did not create the original metadata. Differences in spelling, punctuation, or capitalization of values such as place names will create similar, yet redundant, facet values, potentially confounding users. An intermediary step with a spreadsheet is a low barrier method that lets us check for errors and perform metadata normalization + augmentation.