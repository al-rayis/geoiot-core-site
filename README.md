# GeoIoT Core

**A bridging ontology for maps, buildings and sensors.** GeoIoT Core connects the ways that geospatial systems, building models and IoT platforms describe the same place, so they can be queried together while keeping the source of each observation.

[![Version](https://img.shields.io/badge/version-1.2-0F766E)](https://www.geoiot.org/core/)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-blue)](https://creativecommons.org/licenses/by/4.0/)

Browse it at **[www.geoiot.org/core](https://www.geoiot.org/core/)**.

## Use it

| | |
|---|---|
| Namespace | `https://www.geoiot.org/core#` |
| Prefix | `giot:` |
| Turtle | [`/core/core.ttl`](https://www.geoiot.org/core/core.ttl) |
| Term index (JSON) | [`/core/terms.json`](https://www.geoiot.org/core/terms.json) |

```python
from rdflib import Graph

g = Graph().parse("https://www.geoiot.org/core/core.ttl", format="turtle")
print(len(g), "triples")
```

## What is in this repository

This is the static website, served with GitHub Pages.

- `core/`: the GeoIoT Core vocabulary, with one page for each term
- `ontology/`: the earlier GeoIoT ontology (namespace `http://www.geoiot.org/ontology#`)
- `static/`: styles and scripts

The pages are exported from [geoiot-django-ontology-site](https://github.com/al-rayis/geoiot-django-ontology-site).

## Paper

Abdelrhman Rayis, Marco Ortolani, Ruusa David and Göksel Mısırlı. *GeoIoT Core: A Standards-Aligned Bridging Ontology for Semantic Interoperability in Geospatial, Built Environment, and IoT Knowledge Graphs.* ICCBDC 2026.

## Author

[Abdelrhman Rayis](https://alrayis.com), PhD researcher in the School of Computing and Mathematics, Keele University.
