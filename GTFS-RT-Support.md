Orion still doesn't support GTFS-RT (https://developers.google.com/transit/gtfs-realtime/), which is used by most transit systems - including the one in Waterloo, Canada.

Sample GTFS-RT feed: http://192.237.29.212:8080/gtfsrealtime/VehiclePositions

## Project

Use https://github.com/google/gtfs-realtime-bindings to add GTFS-RT support to Orion. This would be a helper. Additionally, add a config option for the GTFS-RT vehicle positions URL.

Lastly, implement this for GRT (http://www.regionofwaterloo.ca/en/regionalGovernment/GRT_GTFSdata.asp)

## Stack

- Node.JS
- Cassandra

## Reviewers
(add your name with relevant comments and whether it should move forward)