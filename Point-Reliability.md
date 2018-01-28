Point-Reliability is a feature where one puts a pin on the map and the reliability of the selected route during the selected time-interval appears in the bottom pane.

- the coordinates of the pin will be passed in as an optional argument to the existing GraphQL endpoint.
- if provided, a PointReliability object will be returned at the top level.

`PointReliability {`
   `route: Route`
   `location: Coordinate`
   `arrivals: [{`
      `vehicle: Vehicle`
      `time: String`
   `}]`
`}`

## Orion
- No changes

## Tryn-API
- many change. much processing.

## Tryn-React
- many change. much data.
