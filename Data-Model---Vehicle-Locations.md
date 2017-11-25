
**Requirements**

- Get locations of all vehicles for any route during any time interval.

**Cassandra Data Model**

Primary: (vdate, vhour)

Cluster: (vtime, rid, vid)

Keys:

    vdate date,
    vhour smallint,
    rid ascii,
    vid ascii,
    vtime timestamp,
    lat float,
    lon float,
    heading int,


