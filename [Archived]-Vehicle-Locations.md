
**Requirements**

- Get locations of all vehicles for any route during any time interval.

**Cassandra Data Model**

Primary key: (vdate, vhour)

Cluster keys: (vtime, rid, vid)

Keys:

    vdate date,
    vhour smallint,
    rid ascii, # route ID
    vid ascii, # vehicle ID
    vtime timestamp,
    lat float,
    lon float,
    heading int, # direction, in degrees
    trip ascii, # trip ID this bus is part of the schedule

**Data Population**

- Get all vehicles from Restbus/external API