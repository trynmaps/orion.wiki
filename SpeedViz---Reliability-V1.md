This doc describes the first bare-bones iteration of SpeedViz and Reliability. The purpose of this project is to have it fully implemented in a day, meaning that there will be trade-offs in terms of features and testing.

## UX

- For a route, user can choose the route's direction (and branch, if applicable - for now each branch will be considered as another route). This will make all the stops in that direction visible.

- For each stop, selecting it will populate reliability data in the bottom pane.

- Each segment between two stops (in order) will have a line (going along the route's GeoJSON) that will be in red/yellow/green, in reference to its average speed in that segment. For simplicity, green means scheduled speed (or faster), yellow means 0.5 to 1.0, and red is for less than half.

## Tryn-React & Tryn-API

- add some of the stuff as described in SpeedViz, StopState, and PointReliability proposals.

