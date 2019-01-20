
Note: live_date corresponds to the date for which the corresponding GTFS version went active.
For example, at the TTC (Toronto), stop/route/service changes are made every board period, for which a corresponding GTFS is generated.

`Version:`
`version_id: int`
`name: string -- ie. Nov18Jan5BoardPeriod`
`start_date: DateTime`
`end_date: DateTime`
`gtfs_link: String`

`Route:`
`route_id: string`
`name: string`
`version_id: int`

`RouteStop:`
`route_id: string`
`stop_id: string`
`version_id: int`

`Stops:`
`agency: string`
`stop_id: string`
`stop_short_name: string`
`stop_long_name: string`
`location: coordinate`
`arrivals: [TripStops]`
`version_id: int`

`TripStops:`
`trip_stop_id: string`
`stop_id: string`
`intersection_id: string`
`arrival: trip`
`departure: trip`
`skipped: bool`
`rule: int` -- version of rules used to generate these from Trips

`Trips:`
`trip_id: string`
`location: coordinate`
`route: string`
`pattern: string`
`heading: string`
`agency: string`
`time: timestamp`
`vehicle_id: string`
`source: string ("nextbus", "avl", etc.)`

Usage:

API
Given: requested_time, routes
Return: trips grouped by vehicle_id with difference between time and requested_time minimized

StopReliability:
Given: stop_id, routes, time interval
Return: relevant TripStops
Note: can only encompass one version

