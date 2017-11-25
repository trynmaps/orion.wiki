**Requirements**

Individual Stops

- Calculate next bus time at a stop for any time
- Calculate max/min/mean/med wait times for each route at a stop during any time interval

Pair of Stops on same route

- Calculate average speed & max/min/mean/med duration between those two stops on that route during any time interval
- Show speed visualization within that pair

**Cassandra Data Model**

Primary key:
(vdate, vhour)

Cluster keys:
(vtime, rid, vid)

Keys:

    vdate date,
    vhour smallint,
    sid ascii,
    rid ascii,
    vid ascii,
    arrival timestamp,
    departure timestamp,

**Data Population**

TODO