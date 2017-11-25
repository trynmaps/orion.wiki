
**Requirements**

- Get locations of all vehicles for any route during any time interval.

**Cassandra Data Model**

Primary key: (vdate, vhour)

Cluster keys: (vtime, rid, vid)

Keys:

    vdate date,
    vhour smallint,
    rid ascii,
    vid ascii,
    vtime timestamp,
    lat float,
    lon float,
    heading int,

**Data Population**

- Get all vehicles from Restbus/external API