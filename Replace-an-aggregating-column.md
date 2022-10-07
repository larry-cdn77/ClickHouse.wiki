# Synopsis

Given an aggregation of some raw data via materialised view, in the form of a
replicated AggregatingMergeTree or SummingMergeTree table, what are reasonably
safe and reliable steps to modify one column in a non-trivial way that cannot
be done on the fly?

Typically this is a data type change

# Illustration

The following example non-replicated sharded table is used throughout:

```sql
CREATE TABLE raw (t UInt32, val UInt32) ENGINE = MergeTree ORDER BY t
CREATE TABLE stat (t UInt32, sum UInt32) ENGINE = SummingMergeTree ORDER BY t
CREATE MATERIALIZED VIEW mv TO stat AS SELECT toStartOfMinute(toDateTime(t)) AS t, sum(val) AS sum FROM raw GROUP BY t
CREATE TABLE dist AS stat ENGINE = Distributed('cluster', 'default', 'stat', rand());
```

Suppose we want to change sum from UInt32 to UInt64

# Procedure

Set aside a large chunk of time, you will need it. Use `--echo` with the
command line client to highlight the point of any failure. I also set a longer
query timeout such as 600 with `--receive_timeout`.

1. To prevent malformed data in new modified column, zero the existing one in
   its place of the materialised view select statement (either write zero or
   not write at all), on each inserting node (unfortunately there is no modify
   statement to alter materialised views in this way at time of writing)

```sql
CREATE MATERIALIZED VIEW new TO stat AS SELECT toStartOfMinute(toDateTime(t)) AS t, sum(val) AS sum FROM raw GROUP BY t
RENAME TABLE mv TO mv1
RENAME TABLE new TO mv
```

2. Rename existing column on each shard (replicated operation)

```sql
ALTER TABLE stat RENAME COLUMN sum TO sum1
```

3. Add new column before existing, each shard

```sql
ALTER TABLE stat ADD COLUMN sum UInt64 BEFORE sum1
```

4. Write to new column from the view, each inserting node

```sql
CREATE MATERIALIZED VIEW new TO stat AS SELECT toStartOfMinute(toDateTime(t)) AS t, sum(toUint64(val)) AS sum FROM raw GROUP BY t
RENAME TABLE mv TO mv2
RENAME TABLE new TO mv
```

5. Refresh distributed engine, each selecting node

```sql
CREATE TABLE new AS stat ENGINE = Distributed('cluster', 'default', 'stat', rand());
RENAME TABLE dist TO dist1
RENAME TABLE new TO dist
```

6. If all good, drop old column, views and stuff on the appropriate nodes
   (remember ALTER statement is replicated)

```sql
ALTER TABLE stat DROP COLUMN sum1
DROP TABLE mv1
DROP TABLE mv2
DROP TABLE dist1
```
