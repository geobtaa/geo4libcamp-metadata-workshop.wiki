## The GeoBlacklight schema https://github.com/geoblacklight/geoblacklight/wiki/Metadata

#### purpose
* [Solr](https://lucene.apache.org/solr/) schema for the GeoBlacklight application
* focused solely on GIS resource discovery 
* designed to enable searching by text, with facets, and spatially 
* not designed for complete technical documentation, such as a GIS dataset's processing history

#### format
* based on Dublin Core, with custom elements added for spatial values
* records are formatted as JSON files
* includes elements for external links, such as downloads, web services, or supplemental metadata

## Techniques for creating GeoBlacklight Metadata

* write it manually from scratch with a spreadsheet or metadata editor
* crosswalk from another discovery schema, such as DCAT or OpenGeoPortal
* extract values from a more comprehensive standard, such as ISO, FGDC, or MARC

> Extracting metadata elements from other repositories or schemas and programmatically converting them to the GeoBlacklight schema can result in messy values. Clean transformations can be especially difficult if you did not create the original metadata. Differences in spelling, punctuation, or capitalization of values such as place names will create similar, yet redundant, facet values. This workshop introduces the technique of using an intermediary step with a spreadsheet. It was designed to be a low barrier method that lets us check for errors and perform metadata normalization + augmentation.

## Sharing GeoBlacklight Metadata
OpenGeoMetadata (OGM): https://github.com/OpenGeoMetadata
This is a GitHub organization where anyone can share geospatial metadata files. Most of the institutions have shared GeoBlacklight Schema records with the expectation that they can be ingested into other repositories. 

> Different institutions organize their OGM repositories in various ways. For example, the Big Ten project groups records by collection and names each record by its unique identifier or slug. One of the Big Ten collections from OGM, called 02a-01, is included in the workshop folder.
