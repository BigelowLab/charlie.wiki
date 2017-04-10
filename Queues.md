# Queues

## Routing Queues

| **Route Queue** | **Queues** |
|-----------------|------------|
| route | short, normal, long, xlong |
| scgc-route | scgc-[short, normal, long] |


## General Queues
| **Queue** | **Walltime** | **Host** | **CPU** | **Memory** | **Jobs** |
|--|--|--|--|--|--|
| short | 3h | c1 |
| normal | 5h | c1 |
| long | 24h | c1 |
| xlong | 7d | c1 |
| debug | 1h | c1 | 4 | 2 | 1 running |
| devel | 8h | c1 | 8 | 8 | 1 queued/running |

## SCGC-only Queues
| **Queue** | **Walltime** | **Host** | **CPU** | **Memory** | **Jobs** |
|--|--|--|--|--|--|
| scgc-short | 8h | c2 |
| scgc-normal | 7d | c2 |
| scgc-long | 30d | c2 |
| scgc-debug | 1h | c1,c2 | 20 | 32 | 1 running |
| scgc-devel | 8h | c1,c2 | 20 | 32 | 1 queued/running |
