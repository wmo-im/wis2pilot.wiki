# Resources

- [Deployments](#deployments)
- [Architecture](#architecture)
- [Specifications](#specifications)
- [Software](#software)

## Architecture

<img alt="WIS2 C4 container diagram" src="https://github.com/wmo-im/wis2-guide/raw/main/guide/images/architecture/c4.container.png" width="800"/>

## Deployments

| Component | WP | URL | Contact | Notes |
|-----------|----|-----|---------|-------|
|Global Discovery Catalogue | WP3   |   https://api.weather.gc.ca/collections/wis2-discovery-metadata  | @tomkralidis        |       |
|Replay API | TBD   |   https://api.weather.gc.ca/collections/wis2-notification-messages  | @tomkralidis        |       |
|           |    |     |         |       |
|           |    |     |         |       |

## Specifications
- WMO Core Metadata Profile 2 (WCMP2)
  - [document (DRAFT)](https://wmo-im.github.io/wcmp2)
  - [working area](https://github.com/wmo-im/wcmp2)
  - [codelists](https://github.com/wmo-im/wcmp2-codelists)
  - KPIs (TBD)
- WIS2 Topic hierarchy
  - [working area](https://github.com/wmo-im/wis2-topic-hierarchy)
- WIS2 Notification message (WNM)
  - [document (DRAFT)](https://wmo-im.github.io/wis2-notification-message)
  - [working area](https://github.com/wmo-im/wis2-notification-message)

## Software options

(in alphabetical order)

|Technology |Function |Standards |
|---|---|---|
| [csv2bufr](https://github.com/wmo-im/csv2bufr)|Encoder|BUFR4 |
| [ecCodes](https://confluence.ecmwf.int/display/ECC)|Data encoder/decoder|BUFR, GRIB|
| [mosquitto](https://mosquitto.org)|PubSub server/broker|MQTT|
| [pygeometa](https://geopython.github.io/pygeometa)|Discovery metadata generation |WCMP2|
| [pygeoapi](https://pygeoapi.io)|API server|Replay API, GDC, OGC API|
| [pyoscar](https://github.com/wmo-cop/pyoscar)|Station metadata management|WIGOS WMDR|
| [pywcmp](https://github.com/wmo-im/pywcmp)|Discovery metadata validation, KPIs|WCMP2|
| [pywis-pubsub](https://github.com/wmo-im/pywis-pubsub) | Publish, Subscribe, Download | MQTT, GeoJSON |
| [wis2box](https://docs.wis2box.wis.wmo.int)|WIS2 Node reference implementation|WIS2 core (all)|