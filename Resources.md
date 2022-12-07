# Resources

- [Deployments](#deployments)
- [Architecture](#architecture)
- [Specifications](#specifications)
- [Software](#software)

## Architecture

<img alt="WIS2 C4 container diagram" src="https://github.com/wmo-im/wis2-guide/raw/arch-c4/guide/images/architecture/c4.container.png" width="800"/>

## Deployments

| Component | WP | URL | Contact | Notes |
|-----------|----|-----|---------|-------|
|Global Discovery Catalogue | WP3   |   https://api.weather.gc.ca/collections/wis2-discovery-metadata  | @tomkralidis        |       |
|Replay API | TBD   |   https://api.weather.gc.ca/collections/wis2-notification-messages  | @tomkralidis        |       |
|           |    |     |         |       |
|           |    |     |         |       |

## Specifications
- WMO Core Metadata Profile 2 (WCMP2)
  - [document](https://wmo-im.github.io/wcmp2)
  - [working area](https://github.com/wmo-im/wcmp2)
  - [codelists](https://github.com/wmo-im/wcmp2-codelists)
  - KPIs (TBD)
- WIS2 Topic hierarchy
  - [working area](https://github.com/wmo-im/wis2-topic-hierarchy)
- WIS2 Notification message (WNM)
  - [working area](https://github.com/wmo-im/wis2-notification-message)

## Software

- wis2box
- mosquitto
- csv2bufr
- bufr2geojson
- ecCodes
- pyoscar
- pywcmp
- pywis-pubsub
- pygeoapi
- pygeometa
- OWSLib
- OpenGTS
- 