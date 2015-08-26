# Overview

OsmSharp is a project that started with using [OpenStreetMap (OSM)](http://osm.org) data for some pretty awesome mapping projects. First of all there is routing but also rendering of maps and just processing geo data.

OsmSharp is written in C# and can be used anywhere where the language is supported. This means almost any device or environment including iOS and Android thanks to Xamarin.

This part of the project, the 'core', contains basic geometries, collection, OSM-primitives and OSM-data processing code.

# Documentation

Documentation is sparse at the moment. Documentation can be written on-demand. There is a repository of samples to get you started, [OsmSharp.Samples](https://github.com/OsmSharp/OsmSharp.Samples), and a small amount of documentation:

1. [[Home]]
1. **Data Processing**
  - [[OpenStreetMap data model]]
  - [[Streaming]]

## Related projects

OsmSharp is not just the core project alone there are some related project here on GitHub:

* [GTFS](https://github.com/OsmSharp/GTFS): A module for reading/writing [GTFS](https://developers.google.com/transit/gtfs/). This is a preparation for the upcoming release of a public transit routing module.
* [shape](https://github.com/OsmSharp/OsmSharp.Routing.Shape): A small module to read shapefiles for use in routing and rendering with OsmSharp.
* [routing-api](https://github.com/OsmSharp/OsmSharp.Service.Routing): A routing-api with self-hosting or as a dependency in an existing web app.