PBS Pro uses queues to manage system resources. For example, some queues have higher priority than others, some are only available to specific users (e.g. scgc), and some are specific to specific CPUs (e.g. scgc & c2).  

Routing queues automatically put your job into the appropriate queue based on the resources that you requested. There is one routing queue for general use and one for scgc-only.

## Routing Queues

| **Route Queue** | **Queues** |
|-----------------|------------|
| route | short, normal, long, xlong |
| scgc-route | scgc-[short, normal, long] |


## General Queues
| **Queue** | **Walltime** | **Host** | **CPU** | **Memory (default)** | **Jobs** |
|--|--|--|--|--|--|
| short | 3h | c1 | | (2GB)
| normal | 5h | c1 | | (2GB)
| long | 24h | c1 | | (2GB)
| xlong | 7d | c1 | | (2GB)
| debug | 1h | c1 | 4 | 2 (2GB) | 1 running |
| devel | 8h | c1 | 8 | 8 (2GB) | 1 queued/running |

## SCGC-only Queues
| **Queue** | **Walltime** | **Host** | **CPU** | **Memory** | **Jobs** |
|--|--|--|--|--|--|
| scgc-short | 8h | c2 | | (2GB)
| scgc-normal | 7d | c2 | | (2GB)
| scgc-long | 30d | c2 | | (2GB)
| scgc-debug | 1h | c1,c2 | 20 | 32 (2GB) | 1 running |
| scgc-devel | 8h | c1,c2 | 20 | 32 (2GB) | 1 queued/running |
