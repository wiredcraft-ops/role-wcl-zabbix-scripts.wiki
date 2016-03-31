## Redis Monitoring Itmes

`python redis.py Key`

This list can be obtained by issuing this command:
`INFO ALL`

| Key                            | Sample Result                               |
| ---                            | ---                                         |
| *aof_enabled                    | 0                                           |
| db0                            | keys=21,expires=0,avg_ttl=0                 |
| multiplexing_api               | epoll                                       |
| redis_version                  | 3.0.7                                       |
| sync_partial_ok                | 0                                           |
| cmdstat_zadd                   | calls=1378,usec=7865,usec_per_call=5.71     |
| loading                        | 0                                           |
| cmdstat_subscribe              | calls=6,usec=29,usec_per_call=4.83          |
| cmdstat_select                 | calls=609,usec=1559,usec_per_call=2.56      |
| *instantaneous_ops_per_sec      | 6                                           |
| latest_fork_usec               | 624                                         |
| cmdstat_info                   | calls=6619,usec=396893,usec_per_call=59.96  |
| *used_cpu_sys                   | 29.71                                       |
| *used_cpu_user                  | 11.04                                       |
| repl_backlog_histlen           | 0                                           |
| db1                            | keys=12,expires=0,avg_ttl=0                 |
| aof_current_rewrite_time_sec   | -1                                          |
| arch_bits                      | 64                                          |
| pubsub_channels                | 1                                           |
| *instantaneous_input_kbps       | 0.46                                        |
| client_longest_output_list     | 0                                           |
| mem_allocator                  | jemalloc-3.6.0                              |
| *used_memory_rss                | 2351104                                     |
| redis_git_dirty                | 0                                           |
| *keyspace_hits                  | 58                                          |
| aof_rewrite_in_progress        | 0                                           |
| cmdstat_zremrangebyrank        | calls=185,usec=1120,usec_per_call=6.05      |
| master_host                    | 192.168.1.93                                |
| sync_full                      | 0                                           |
| cmdstat_auth                   | calls=12,usec=37,usec_per_call=3.08         |
| *used_memory_peak_human         | 1.06M                                       |
| lru_clock                      | 15367174                                    |
| *connected_clients              | 8                                           |
| slave_repl_offset              | 5483967                                     |
| *instantaneous_output_kbps      | 2.67                                        |
| *tcp_port                       | 6379                                        |
| master_last_io_seconds_ago     | 0                                           |
| rdb_current_bgsave_time_sec    | -1                                          |
| slave_read_only                | 1                                           |
| cmdstat_hmset                  | calls=509,usec=3940,usec_per_call=7.74      |
| total_commands_processed       | 149382                                      |
| aof_last_write_status          | ok                                          |
| cmdstat_del                    | calls=393,usec=1778,usec_per_call=4.52      |
| pubsub_patterns                | 0                                           |
| cmdstat_rpush                  | calls=105,usec=590,usec_per_call=5.62       |
| aof_last_bgrewrite_status      | ok                                          |
| cmdstat_lpush                  | calls=191,usec=747,usec_per_call=3.91       |
| repl_backlog_active            | 0                                           |
| cmdstat_evalsha                | calls=27,usec=890,usec_per_call=32.96       |
| blocked_clients                | 0                                           |
| cmdstat_zrem                   | calls=900,usec=2910,usec_per_call=3.23      |
| *expired_keys                   | 0                                           |
| cmdstat_lpop                   | calls=185,usec=832,usec_per_call=4.50       |
| repl_backlog_size              | 1048576                                     |
| sync_partial_err               | 0                                           |
| os                             | Linux 3.10.0-229.20.1.el7.x86_64 x86_64     |
| cmdstat_slaveof                | calls=1,usec=81,usec_per_call=81.00         |
| run_id                         | f6a0a493f3b313cbe18f43922dfe7165c8536b0f    |
| redis_build_id                 | efeedaf9ded0622e                            |
| cmdstat_incr                   | calls=137,usec=472,usec_per_call=3.45       |
| redis_mode                     | standalone                                  |
| master_link_status             | up                                          |
| master_sync_in_progress        | 0                                           |
| gcc_version                    | 4.8.5                                       |
| used_memory                    | 1042112                                     |
| *master_repl_offset             | 0                                           |
| cmdstat_ping                   | calls=66062,usec=269857,usec_per_call=4.08  |
| *evicted_keys                   | 0                                           |
| rdb_last_save_time             | 1458206272                                  |
| cmdstat_get                    | calls=59,usec=180,usec_per_call=3.05        |
| aof_rewrite_scheduled          | 0                                           |
| hz                             | 10                                          |
| rdb_last_bgsave_status         | ok                                          |
| cmdstat_flushdb                | calls=141,usec=1123,usec_per_call=7.96      |
| aof_last_rewrite_time_sec      | -1                                          |
| master_port                    | 6379                                        |
| client_biggest_input_buf       | 0                                           |
| total_net_input_bytes          | 10999788                                    |
| rdb_bgsave_in_progress         | 0                                           |
| cmdstat_keys                   | calls=2,usec=71,usec_per_call=35.50         |
| cmdstat_script                 | calls=10,usec=266,usec_per_call=26.60       |
| rejected_connections           | 0                                           |
| slave_priority                 | 100                                         |
| cmdstat_hincrby                | calls=132,usec=650,usec_per_call=4.92       |
| cmdstat_incrby                 | calls=80,usec=380,usec_per_call=4.75        |
| uptime_in_days                 | 0                                           |
| redis_git_sha1                 | 00000000                                    |
| migrate_cached_sockets         | 0                                           |
| *keyspace_misses                | 1                                           |
| cmdstat_hset                   | calls=3735,usec=12966,usec_per_call=3.47    |
| used_cpu_user_children         | 0.00                                        |
| repl_backlog_first_byte_offset | 0                                           |
| *used_memory_lua                | 34816                                       |
| *role                           | slave                                       |
| cmdstat_role                   | calls=1,usec=5,usec_per_call=5.00           |
| *cluster_enabled                | 0                                           |
| cmdstat_multi                  | calls=1299,usec=1649,usec_per_call=1.27     |
| total_connections_received     | 19                                          |
| config_file                    | /etc/redis/6379.conf                        |
| used_memory_peak               | 1114888                                     |
| used_memory_human              | 1017.69K                                    |
| used_cpu_sys_children          | 0.05                                        |
| *connected_slaves               | 0                                           |
| cmdstat_exec                   | calls=1299,usec=28612,usec_per_call=22.03   |
| rdb_last_bgsave_time_sec       | 0                                           |
| cmdstat_config                 | calls=1,usec=474,usec_per_call=474.00       |
| cmdstat_sadd                   | calls=87,usec=366,usec_per_call=4.21        |
| cmdstat_publish                | calls=65107,usec=915273,usec_per_call=14.06 |
| cmdstat_client                 | calls=13,usec=53,usec_per_call=4.08         |
| total_net_output_bytes         | 42638382                                    |
| process_id                     | 3231                                        |
| *uptime_in_seconds              | 22661                                       |
| rdb_changes_since_last_save    | 0                                           |
| mem_fragmentation_ratio        | 2.26                                        |
| cmdstat_eval                   | calls=32,usec=1369,usec_per_call=42.78      |
| cmdstat_set                    | calls=65,usec=532,usec_per_call=8.18        |

## Redis Sentinel Monitoring Items

### Get Redis Sentinel Info Items:

`python redis-sentinel.py info Key`

This list can be obtained by issuing this command:
`INFO`

| Key                           | Sample Value                                                           |
| ---                           | ---                                                                    |
| run_id                        | 24be406c1bdf13cf87b69c92d5594fd1a6ddf386                               |
| redis_build_id                | efeedaf9ded0622e                                                       |
| *redis_mode                    | sentinel                                                               |
| uptime_in_days                | 0                                                                      |
| *multiplexing_api              | epoll                                                                  |
| lru_clock                     | 15365454                                                               |
| *redis_version                 | 3.0.7                                                                  |
| redis_git_sha1                | 00000000                                                               |
| master0                       | name=master01,status=ok,address=192.168.1.93:6379,slaves=2,sentinels=3 |
| gcc_version                   | 4.8.5                                                                  |
| sentinel_running_scripts      | 0                                                                      |
| *tcp_port                      | 26379                                                                  |
| sentinel_tilt                 | 0                                                                      |
| hz                            | 13                                                                     |
| config_file                   | /etc/redis/sentinel_26379.conf                                         |
| process_id                    | 3441                                                                   |
| *sentinel_masters              | 1                                                                      |
| arch_bits                     | 64                                                                     |
| *uptime_in_seconds             | 20436                                                                  |
| redis_git_dirty               | 0                                                                      |
| *os                            | Linux 3.10.0-229.20.1.el7.x86_64 x86_64                                |
| sentinel_scripts_queue_length | 0                                                                      |


### Get Redis Sentinel Master Items:

`python redis-sentinel.py master Key`

This list can be obtained by issuing this command:
`SENTINEL master master01`

| Key                     | Sample Value                             |
| ---                     | ---                                      |
| *name                    | master01                                 |
| *ip                      | 192.168.1.93                             |
| *port                    | 6379                                     |
| *num-slaves              | 2                                        |
| *num-other-sentinels     | 2                                        |
| config-epoch            | 3                                        |
| down-after-milliseconds | 5000                                     |
| last-ok-ping-reply      | 274                                      |
| last-ping-sent          | 0                                        |
| *role-reported           | master                                   |
| info-refresh            | 3790                                     |
| flags                   | master                                   |
| runid                   | 4ff8fb6d5626945f5c6e84ea8f9a7ddb4c8e0b53 |
| last-ping-reply         | 274                                      |
| pending-commands        | 0                                        |
| role-reported-time      | 13154804                                 |