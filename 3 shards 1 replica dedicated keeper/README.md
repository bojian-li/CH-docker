# ClickHouse Cluster — 3 Shards × 1 Replica with Dedicated Keeper Nodes

Same 3S×1R topology as [`3 shards 1 replica/`](../3%20shards%201%20replica), but ClickHouse Keeper runs in **3 separate containers** (the standalone `clickhouse/clickhouse-keeper` image) instead of being embedded inside the ClickHouse servers.

- **3 ClickHouse nodes** — 3 shards, 1 replica each (Keeper *clients* only)
- **3 dedicated Keeper nodes** — a 3-node Raft quorum, no table data
- **Cluster name:** `cluster_3S_1R`

## Topology

| Service | Role | Shard | Replica | Keeper `server_id` | Host ports (HTTP / native) |
|---------|------|-------|---------|--------------------|-----------------------------|
| `clickhouse01` | ClickHouse | 1 | 1 | — | 8141 / 9021 |
| `clickhouse02` | ClickHouse | 2 | 1 | — | 8142 / 9022 |
| `clickhouse03` | ClickHouse | 3 | 1 | — | 8143 / 9023 |
| `keeper01` | Keeper | — | — | 1 | internal only |
| `keeper02` | Keeper | — | — | 2 | internal only |
| `keeper03` | Keeper | — | — | 3 | internal only |

```
   clickhouse01        clickhouse02        clickhouse03
   shard 1 / rep 1     shard 2 / rep 1     shard 3 / rep 1
        │                   │                   │
        └─────── client port 9181 ──────────────┘
        │                   │                   │
     keeper01            keeper02            keeper03
     id=1                id=2                id=3
        └──────── Raft quorum (port 9234) ──────┘
```

## Why dedicated Keepers?

Embedded Keeper is simpler, but in production ClickHouse recommends running Keeper on **separate hosts** so that:

- heavy queries/merges on a ClickHouse node can't starve Keeper of CPU, memory, or disk I/O (which causes session timeouts and read-only replicas);
- ClickHouse nodes can be restarted, upgraded, or scaled without touching the quorum;
- Keeper is sized for **quorum** (3, or 5), independent of how many ClickHouse nodes you have.

## Repository layout

```
.
├── docker-compose.yml               # 3 keepers + 3 clickhouse servers
├── keeper01/keeper_config.xml       # standalone Keeper config, server_id 1
├── keeper02/keeper_config.xml       # server_id 2
├── keeper03/keeper_config.xml       # server_id 3
├── clickhouse01/config.d/
│   ├── cluster.xml                  # IDENTICAL on all nodes (listen, topology, secret, <zookeeper>)
│   └── node.xml                     # per node: <macros> only (no <keeper_server>)
├── clickhouse02/config.d/
└── clickhouse03/config.d/
```

Compared with the embedded-Keeper example:

- `<keeper_server>` moves **out** of the ClickHouse `node.xml` and into each `keeperNN/keeper_config.xml`, mounted at `/etc/clickhouse-keeper/keeper_config.xml` (the path the standalone Keeper image reads).
- `<zookeeper>` in `cluster.xml` points at `keeper01..03:9181` instead of the ClickHouse nodes.

## Quick start

```bash
docker compose up -d
docker compose ps
```

Connect (password `changeme`):

```bash
docker compose exec clickhouse01 clickhouse-client --password changeme
```

From the host over HTTP: `http://localhost:8141`, `:8142`, `:8143`.

## Verify the cluster

```bash
# 1) Topology — expect 3 shards, 1 replica each
docker compose exec clickhouse01 clickhouse-client --password changeme -q \
  "SELECT shard_num, replica_num, host_name FROM system.clusters WHERE cluster='cluster_3S_1R' ORDER BY shard_num"

# 2) Which Keeper this ClickHouse node is connected to
docker compose exec clickhouse01 clickhouse-client --password changeme -q \
  "SELECT host, port FROM system.zookeeper_connection"

# 3) Keeper quorum state — expect one 'leader' and two 'follower'
for k in keeper01 keeper02 keeper03; do
  echo -n "$k: "
  docker compose exec -T $k bash -c "exec 3<>/dev/tcp/127.0.0.1/9181; printf 'mntr' >&3; cat <&3" | grep zk_server_state
done
```

## Smoke test — replicated + distributed tables

```sql
CREATE TABLE default.hits_local ON CLUSTER cluster_3S_1R
(
    id UInt64,
    ts DateTime
)
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/hits_local', '{replica}')
ORDER BY id;

CREATE TABLE default.hits_distributed ON CLUSTER cluster_3S_1R
AS default.hits_local
ENGINE = Distributed(cluster_3S_1R, default, hits_local, rand());

INSERT INTO default.hits_distributed SELECT number, now() FROM numbers(15);
SELECT hostName(), count() FROM default.hits_distributed GROUP BY 1;  -- rows spread across 3 shards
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
- Host ports 8141–8143 and 9021–9023 free

## Security note

The password `changeme` and the cluster `<secret>` are **local-development placeholders**. Change them before any real deployment.
