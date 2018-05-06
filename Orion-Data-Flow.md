1. orion-realtime-transit-to-s3 - gets realtime transit data (via GTFS-RT and Nextbus from transit.land and restbus) and writes it to S3. Polls every 15 seconds, and writes entire response to a new file in the S3 bucket for its agency.

2. orion-avl-to-s3 - script for reading in AVL (from SFMTA) and writing it to S3 for Muni based on Nextbus format.

3. orion-${agency}-process-data - reads state each time new S3 file is made and for each vehicle a) initiates a trip (in-memory) b) updates a trip (updates it in-memory) c) completes a trip (creates a trip, and writes it to S3 in a standard format).

4. tryn-graph - is exactly what OpenTransit needs - simple and effective.

a. generate time-distance graph for trips along a route (slopes are speeds and horizontal lines are dwell or traffic light waiting times) - visualizes speed & reliability. 

b. generate bar-graph where travel-times for a segment during a time-interval are put in buckets and shown on a bar-graph (by mode) as to visualize reliability, including the relative standard deviation.

5. tryn-metrics - analyze trips and store it such that speed & reliability (ie. all data in above graphs) can be easily computed for any route segment and time interval.

6. tryn-visualize - slope of 4a can be visualized along a road in the web-app, and can be stored differently too. Waiting times at stops could also be somehow visualized.
