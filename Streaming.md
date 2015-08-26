OsmSharp uses a streaming model to handle OSM-data. The OSM-database is growing every day and an architecture that can handle larges amounts of data is no luxury. 

<img src="http://osmsharp.com/sites/default/files/docs/osmsharp-streaming-model.png"/>

The basic types that are used in the streaming model are:

- **OsmStreamSource**: Abstract representation of a source of an OSM data stream. There are several implementations available, the most important ones being **XmlOsmStreamSource** and **PBFOsmStreamSource** for reading OSM-XML and OSM-PBF files.
- **OsmStreamFilter**: Abstract representation of a filter, also a source, that can be used to filter a stream. Implementations are **OsmStreamFilterBoundingBox** and **OsmStreamFilterTags**.
- **OsmStreamTarget**: Abstract representation of a target for an OSM data stream. 

