# ClickHouse Cluster — 3 Shards × 2 Replicas with Dedicated Keeper Nodes

Same 3S×2R topology as [`3 shards 2 replicas/`](../3%20shards%202%20replicas), but ClickHouse Keeper runs in **3 separate containers** (the standalone `clickhouse/clickhouse-keeper` image) instead of being embedded in ClickHouse nodes 01/03/05.

- **6 ClickHouse nodes**: 3 shards with 2 replicas each. They are Keeper *clients* only.
- **3 dedicated Keeper nodes**: a 3-node Raft quorum that holds no table data.
- **Cluster name:** `cluster_3S_2R`

## Topology

| Service | Role | Shard | Replica | Keeper `server_id` | Host ports (HTTP / native) |
|---------|------|-------|---------|--------------------|-----------------------------|
| `clickhouse01` | ClickHouse | 1 | 1 | — | 8151 / 9031 |
| `clickhouse02` | ClickHouse | 1 | 2 | — | 8152 / 9032 |
| `clickhouse03` | ClickHouse | 2 | 1 | — | 8153 / 9033 |
| `clickhouse04` | ClickHouse | 2 | 2 | — | 8154 / 9034 |
| `clickhouse05` | ClickHouse | 3 | 1 | — | 8155 / 9035 |
| `clickhouse06` | ClickHouse | 3 | 2 | — | 8156 / 9036 |
| `keeper01` | Keeper | — | — | 1 | internal only |
| `keeper02` | Keeper | — | — | 2 | internal only |
| `keeper03` | Keeper | — | — | 3 | internal only |

```
      shard 1                 shard 2                 shard 3
 clickhouse01 ⇄ 02       clickhouse03 ⇄ 04       clickhouse05 ⇄ 06
      │                       │                       │
      └──────────── Keeper client port 9181 ──────────┘
      │                       │                       │
   keeper01                keeper02                keeper03
   id=1                    id=2                    id=3
      └────────────── Raft quorum (port 9234) ────────┘
```

Each shard's two replicas hold identical data, kept in sync by `ReplicatedMergeTree` through Keeper. Any **one** ClickHouse node per shard and any **one** Keeper can fail without losing data or write availability.

## Why dedicated Keepers?

- Heavy queries and merges on a ClickHouse node can't take CPU, memory or disk I/O away from Keeper. When Keeper is starved, sessions time out and replicas go read-only.
- ClickHouse nodes can be restarted, upgraded or added without touching the quorum.
- The Keeper count depends on how many failures the quorum must survive (3 or 5 Keepers), not on how many ClickHouse nodes there are.

## Repository layout

```
.
├── docker-compose.yml               # 3 keepers + 6 clickhouse servers
├── keeper01/keeper_config.xml       # standalone Keeper config, server_id 1
├── keeper02/keeper_config.xml       # server_id 2
├── keeper03/keeper_config.xml       # server_id 3
├── clickhouse01/config.d/
│   ├── cluster.xml                  # IDENTICAL on all 6 nodes (listen, topology, secret, <zookeeper>)
│   └── node.xml                     # per node: <macros> only
└── clickhouse02 … clickhouse06/config.d/
```

Replicas of the same shard share `<shard>` in `<macros>` and differ in `<replica>`.

## Quick start

```bash
docker compose up -d
docker compose ps
docker compose exec clickhouse01 clickhouse-client --password changeme
```

From the host over HTTP: `http://localhost:8151` through `:8156`.

## Verify the cluster

```bash
# 1) Topology: 3 shards x 2 replicas
docker compose exec clickhouse01 clickhouse-client --password changeme -q \
  "SELECT shard_num, replica_num, host_name FROM system.clusters WHERE cluster='cluster_3S_2R' ORDER BY shard_num, replica_num"

# 2) Keeper quorum state: expect one 'leader' and two 'follower'
for k in keeper01 keeper02 keeper03; do
  echo -n "$k: "
  docker compose exec -T $k bash -c "exec 3<>/dev/tcp/127.0.0.1/9181; printf 'mntr' >&3; cat <&3" | grep zk_server_state
done
```

## Smoke test: replication and failover

```sql
CREATE TABLE default.hits_local ON CLUSTER cluster_3S_2R
(
    id UInt64,
    ts DateTime
)
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/hits_local', '{replica}')
ORDER BY id;

CREATE TABLE default.hits_distributed ON CLUSTER cluster_3S_2R
AS default.hits_local
ENGINE = Distributed(cluster_3S_2R, default, hits_local, rand());

INSERT INTO default.hits_distributed SELECT number, now() FROM numbers(30);

-- Replica pairs (01/02, 03/04, 05/06) should show equal counts
SELECT hostName(), count()
FROM clusterAllReplicas(cluster_3S_2R, default.hits_local)
GROUP BY 1 ORDER BY 1;
```

Failover check: stop one replica, then query through another node. The total is still 30.

```bash
docker compose stop clickhouse02
docker compose exec clickhouse03 clickhouse-client --password changeme -q \
  "SELECT count() FROM default.hits_distributed"
docker compose start clickhouse02
```

## Managing the cluster

```bash
docker compose down        # stop, keep data
docker compose down -v     # stop and WIPE all data (ClickHouse + Keeper volumes)
docker compose restart     # apply edited configs
docker compose logs -f keeper01
```

## Requirements

- Docker Engine + Docker Compose v2
- Host ports 8151–8156 and 9031–9036 free

## Security note

The password `changeme` and the cluster `<secret>` are **local-development placeholders**. Change them before any real deployment.
