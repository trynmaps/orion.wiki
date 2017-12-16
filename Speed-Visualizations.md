## Requirements

Visualize speed of buses on a map with red/yellow/green highlights (with each one having a speed).

## Client Requirements

Client fulfills requirements by requiring a list of speed-edges, having the following schema:
`
Route, Coordinate (see Vehicle Locations - https://github.com/trynmaps/orion/wiki/Vehicle-Locations)
Score {
  score: Number (1 to 10)
}
SpeedEdge {
  route: Route
  start: Coordinate
  end: Coordinate
  speed: Number
  relativeScore: Score
}
`
Assumptions:
- they're not overlapping for the same route
- together, they form a continuous route
- they correspond to the submitted time interval
- fails if and only if we got some kind of error
- there's not a ridiculous number of SpeedEdges (less than 1000 per route)

## API Requirements

API fulfills the client's requests by making use of `real_time_vehicles` tables from the database.
The vehicle locations schema can be found in Vehicle Locations - https://github.com/trynmaps/orion/wiki/Vehicle-Locations.

Client Request:
- routes
- startTime
- endTime

Workflow:
1. 
