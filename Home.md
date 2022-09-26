# How does MergeTree TTL work

Some of my notes on how the `MODIFY TTL` and `MATERIALIZE TTL` alter statements work based on some settings:

- `merge_with_ttl_timeout`
- `ttl_only_drop_parts`
- `materialize_ttl_after_modify`
- `materialize_ttl_recalculate_only`

https://srvswit.wordpress.com/2022/09/26/ttl-in-clickhouse