# Redis Sentinel Monitoring Items

## Get Redis Sentinel Info Items:

`python redis-sentinel.py info Key`

This list can be obtained by issuing this command:
`INFO`

| Key                           | Sample Value                                                           |
| ---                           | ---                                                                    |
| run_id                        | 24be406c1bdf13cf87b69c92d5594fd1a6ddf386                               |
| redis_build_id                | efeedaf9ded0622e                                                       |
| redis_mode                    | sentinel                                                               |
| uptime_in_days                | 0                                                                      |
| multiplexing_api              | epoll                                                                  |
| lru_clock                     | 15365454                                                               |
| redis_version                 | 3.0.7                                                                  |
| redis_git_sha1                | 00000000                                                               |
| master0                       | name=master01,status=ok,address=192.168.1.93:6379,slaves=2,sentinels=3 |
| gcc_version                   | 4.8.5                                                                  |
| sentinel_running_scripts      | 0                                                                      |
| tcp_port                      | 26379                                                                  |
| sentinel_tilt                 | 0                                                                      |
| hz                            | 13                                                                     |
| config_file                   | /etc/redis/sentinel_26379.conf                                         |
| process_id                    | 3441                                                                   |
| sentinel_masters              | 1                                                                      |
| arch_bits                     | 64                                                                     |
| uptime_in_seconds             | 20436                                                                  |
| redis_git_dirty               | 0                                                                      |
| os                            | Linux 3.10.0-229.20.1.el7.x86_64 x86_64                                |
| sentinel_scripts_queue_length | 0                                                                      |


## Get Redis Sentinel Master Items:

`python redis-sentinel.py master Key`

This list can be obtained by issuing this command:
`SENTINEL master master01`

| Key                     | Sample Value                             |
| ---                     | ---                                      |
| name                    | master01                                 |
| ip                      | 192.168.1.93                             |
| port                    | 6379                                     |
| num-slaves              | 2                                        |
| num-other-sentinels     | 2                                        |
| config-epoch            | 3                                        |
| down-after-milliseconds | 5000                                     |
| last-ok-ping-reply      | 274                                      |
| last-ping-sent          | 0                                        |
| role-reported           | master                                   |
| info-refresh            | 3790                                     |
| flags                   | master                                   |
| runid                   | 4ff8fb6d5626945f5c6e84ea8f9a7ddb4c8e0b53 |
| last-ping-reply         | 274                                      |
| pending-commands        | 0                                        |
| role-reported-time      | 13154804                                 |