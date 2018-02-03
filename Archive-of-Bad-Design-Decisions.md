## Orion

1. Very first version of Orion made the vehicle ID an int, which didn't make much sense. It was shortly changed to ascii - but since vid was a cluster key, it required dropping the table (and then doing a backfill, which never happened - data lost was in the last two weeks of October 2017, but it's in a zip if ever needed). https://github.com/trynmaps/orion/commit/5bf13cb68094ddb9f33d0323ef7903ddb9bbcaec

2. First version of Orion didn't record the direction ID of a bus. It's great that we know the heading, but knowing its destination would be useful (not just that it's say, on the 14). Trip IDs were also added in anticipation of future agencies that provide this via GTFS-RT (Nextbus doesn't actually know which vehicle is serving each scheduled trip, it just makes a lot of guesses - that's why its predictions are off near/at terminals).
Impact: Implementation of Reliability/Directions figures out the direction based on clustering buses at a point by heading - not very ideal.
Future: We'll do a backfill or delete the affected data (November 2017 - January 2018)

## Tryn-API

1. Initial schema didn't take stops into account. So the following change was needed (https://github.com/trynmaps/tryn-api/issues/12), which involved some reworking in the client (and if publicly used, would've been a huge breaking change).

## Tryn-React

1. The way routes were drawn was confusing and inextensible as there was a map within a component, which was supposed to be reusable. Drawing an entire map (ie. instance of MapGL) many times doesn't work as either it lags/crashes or the most recently drawn route replaces the older ones (as DeckGL has its own global state). Instead, it made more sense for Route to return the required layers and then only render inside Map. https://github.com/trynmaps/tryn-react/commit/532204af7e4da625511d1c74ad2528baeac4fc65

