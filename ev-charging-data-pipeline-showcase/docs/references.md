# Sources and attribution

## Project provenance

- Transport for NSW supplied the historical charging-locations catalogue. The Australian Bureau of Statistics supplied the SA4 geographic reference used for the historical catalogue work. [Transport for NSW EV Charging Locations](https://opendata.prod.transport.nsw.gov.au/data/dataset/ev-charging-locations) · [Transport for NSW data licence](https://opendata.prod.transport.nsw.gov.au/datalicence) · [ABS digital boundary files](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs/edition-4-july-2026-june-2031/access-and-downloads/digital-boundary-files)
- Historical station enrichment consulted Open Charge Map, OpenStreetMap contributors via Overpass, Evie, Chargefox, Exploren, and Supercharge.info. Open Charge Map records may carry provider-specific terms. OpenStreetMap data uses the Open Database License. [Open Charge Map terms](https://www.openchargemap.org/about/terms) · [OpenStreetMap copyright and licence](https://www.openstreetmap.org/copyright)
- The Australian Energy Market Operator's NSW1 wholesale price series informed the historical simulation. The portfolio demo uses an independently generated fictional scenario. [AEMO price and demand data](https://www.aemo.com.au/energy-systems/electricity/national-electricity-market-nem/data-nem/aggregated-data) · [AEMO copyright permissions](https://www.aemo.com.au/privacy-and-legal-notices/copyright-permissions)

## Software

The implementation uses Python, DuckDB, SQL, the Eclipse Paho Python MQTT client, aMQTT, and pytest. Each tool and external data source retains its own terms. [Python](https://www.python.org/) · [DuckDB](https://duckdb.org/) · [Eclipse Paho](https://eclipse.dev/paho/files/paho.mqtt.python/html/) · [aMQTT](https://amqtt.readthedocs.io/) · [pytest](https://pytest.org/)

A repository-wide licence remains undecided.
