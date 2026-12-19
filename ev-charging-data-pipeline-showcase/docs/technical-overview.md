# EV charging pipeline design

## System architecture

![Simulated charging activity enters the ingestion flow. The station catalogue supports validation and duplicate checks. Accepted events are stored in DuckDB for SQL charging analytics.](figures/system-architecture.png)

File replay supports offline verification. Local MQTT replay exercises message delivery into the same event writer. The verification step compares the input and stored event sets by ID, then checks payload and field values.

## Event processing outcomes

| Input | Outcome |
| --- | --- |
| Valid event with a new ID | Store the event and link it to its station. |
| Previously stored ID and matching payload | Skip the repeated delivery. |
| Previously stored ID and different payload | Reject the conflict and retain the stored event. |
| Invalid input or unknown station | Reject the event with a reason. |

## Conceptual database design

![The station catalogue supplies metadata for simulated stations. Charging events link to those stations, and analytical views derive session state and metrics from the events.](figures/conceptual-database-design.png)

The database keeps station identity separate from event observations. The views derive current tariffs, occupancy, and summary metrics from received events. Meter readings describe progression within a session. Completed-session energy and cost use the end events.

## Fictional replay summary

| Check | Observed result |
| --- | --- |
| File replay | 13 unique simulated events stored. |
| Same file replayed again | 13 identical events skipped. The database retained 13 events. |
| Loopback MQTT replay | 13 events stored. All IDs, payloads, and typed fields matched the fixture. |

The small fixture uses independently generated fictional stations, prices, sessions, and meter readings. Its validation results describe the demo scenario and single-writer setup.
