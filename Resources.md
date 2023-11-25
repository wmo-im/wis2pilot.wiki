- [Documentation](#documentation)
- [Architecture](#architecture)
- [Specifications](#specifications)
- [Deployments](#deployments)
- [Software](#software-options)

# Documentation
- [Draft Manual on WIS Vol. 2](https://wmoomm.sharepoint.com/:b:/s/wmocpdb/Ecznd0xuFBJDo8eNqWU-yigB9HUiZ56FkqMH1aLLNtG98g?e=AFk4rQ)
- [Draft Guidance on technical specifications to WIS2](https://wmo-im.github.io/wis2-guide)
  - [Source](https://github.com/wmo-im/wis2-guide)
- [Draft Guidance on transition from GTS to WIS2](https://wmo-im.github.io/wis2-transition-guide)
  - [Source](https://github.com/wmo-im/wis2-transition-guide)

- [wis2box documentation](https://docs.wis2box.wis.wmo.int/en/latest)

# Architecture

<em>Note: architecture referenced from the <a href="https://github.com/wmo-im/wis2-guide">WIS2 Guide</a></em>

<a href="https://github.com/wmo-im/wis2-guide/blob/main/guide/images/architecture/c4.container.png"><img alt="WIS2 C4 container diagram" src="https://github.com/wmo-im/wis2-guide/raw/main/guide/images/architecture/c4.container.png" width="800"/></a>

# Specifications
- WMO Core Metadata Profile 2 (WCMP2)
  - [document (DRAFT)](https://wmo-im.github.io/wcmp2)
  - [working area](https://github.com/wmo-im/wcmp2)
  - [codelists](https://github.com/wmo-im/wcmp2-codelists)
  - KPIs (TBD)
- WIS2 Topic hierarchy (WTH)
  - [codelists](https://github.com/wmo-im/wis2-topic-hierarchy/tree/main/topic-hierarchy)
  - [working area](https://github.com/wmo-im/wis2-topic-hierarchy)
- WIS2 Notification message (WNM)
  - [document (DRAFT)](https://wmo-im.github.io/wis2-notification-message)
  - [working area](https://github.com/wmo-im/wis2-notification-message)
- WIS2 Pilot phase Specifications
  - [[WIS2 Node specifications|Technical-Specifications-for-WIS-2-Nodes-for-the-WIS-2-pilot-phase]]
  - [[WIS2 Infrastructure Node specifications|Technical-Specifications-for-WIS-2-Global-Infrastructure-Nodes-for-the-WIS-2-pilot-phase]]
  - [[WIS2 User specifications|Technical-Specifications-for-WIS-2-Users-for-the-WIS-2-pilot-phase]]



## Deployments

| Component | WP | URL | Contact | Notes |
|-----------|----|-----|---------|-------|
|Global Discovery Catalogue | WP3   |   https://api.weather.gc.ca/collections/wis2-discovery-metadata  | @tomkralidis        | both machine API and UI       |
|Replay API | TBD   |   https://api.weather.gc.ca/collections/wis2-notification-messages  | @tomkralidis        |       |
|Global Discovery Catalogue           |WP3    |https://gdc.wis.cma.cn/api/collections/wis2-discovery-metadata     |    xuelei     | UI available at https://gdc.wis.cma.cn/collections/wis2-discovery-metadata       |
|Global Broker           |WP1    | mqtt://everyone:everyone@globalbroker.meteo.fr:8883    | @golfvert        |       |
|Global Broker           |WP1    | mqtt://everyone:everyone@gb.wis.cma.cn:8883    | xuelei        |       |



# Software options

(in alphabetical order)

|Technology |Function |Standards |Related WIS2 component|
|---|---|---|---|
| [csv2bufr](https://github.com/wmo-im/csv2bufr)|Encoder|BUFR |Node|
| [ecCodes](https://confluence.ecmwf.int/display/ECC)|Data encoder/decoder|BUFR, GRIB|Node|
| [mosquitto](https://mosquitto.org)|PubSub server/broker|MQTT|Node,GB|
| [OWSLib](https://github.com/geopython/OWSLib)|Decoder/client|WaterML||
| [pygeometa](https://geopython.github.io/pygeometa)|Discovery metadata generation |WCMP2|GDC|
| [pygeoapi](https://pygeoapi.io)|API server|OGC API|Node, GDC, Replay API|
| [pyoscar](https://github.com/wmo-cop/pyoscar)|Station metadata management|WIGOS WMDR||
| [pywcmp](https://github.com/wmo-im/pywcmp)|Discovery metadata validation, KPIs|WCMP2|GDC|
| [pywis-pubsub](https://github.com/wmo-im/pywis-pubsub) | Publish, Subscribe, Download | MQTT, GeoJSON |Node,GB,GC|
| [pywis-topics](https://github.com/wmo-im/pywis-topics) | Publish, Subscribe | MQTT|WTH|
| [pywiscat](https://github.com/wmo-im/pywiscat)|WIS2 GDC client, KPIs|WCMP2|GDC|
| [synop2bufr](https://github.com/wmo-im/synop2bufr) |Encoder|SYNOP,BUFR ||
| [wis2box](https://docs.wis2box.wis.wmo.int)|WIS2 Node reference implementation|WIS2 core (all)|Node,GB,GC,GDC|
| [wis2-gdc](https://github.com/wmo-im/wis2-gdc)|WIS2 Global Discovery Catalogue reference implementation|OGC API, WCMP2|GDC|
| [wis2-gc](https://github.com/wmo-im/wis2-gc)|WIS2 Global Cache reference implementation|HTTP|GC|
| [WIS2-GlobalBroker-Redundancy](https://github.com/golfvert/WIS2-GlobalBroker-Redundancy)|GB reference implementation|MQTT, WNM|GB|