# ClickHouse Cluster — 3 Shards × 2 Replicas with Embedded Keeper

A high-availability [ClickHouse](https://clickhouse.com/) cluster under Docker Compose:

- **6 ClickHouse nodes** — 3 shards, **2 replicas each** (every row stored twice)
- **3 embedded Keepers** — a Raft quorum on nodes 01/03/05 (the other three nodes are pure ClickHouse servers)
- **Cluster name:** `cluster_3S_2R`

> This is the high-availability sibling of the `3 shards 1 replica` cluster. Same sharding/speed, plus a second copy of every shard so a single node can fail with **zero data loss and no downtime**.

## Why 6 ClickHouse nodes but only 3 Keepers?

Keeper is sized for **quorum (fault tolerance), not for the number of ClickHouse nodes**. Three Keepers form a majority that tolerates one failure — adding more would only slow consensus without improving resilience. So whether the data layer is 3 nodes or 6, the coordination layer stays at 3.

## Topology

| Node | Shard | Replica | Keeper | Host ports (HTTP / native) |
|------|-------|---------|--------|-----------------------------|
| `clickhouse01` | 1 | 1 | ✅ id 1 | 8131 / 9011 |
| `clickhouse02` | 1 | 2 | — | 8132 / 9012 |
| `clickhouse03` | 2 | 1 | ✅ id 2 | 8133 / 9013 |
| `clickhouse04` | 2 | 2 | — | 8134 / 9014 |
| `clickhouse05` | 3 | 1 | ✅ id 3 | 8135 / 9015 |
| `clickhouse06` | 3 | 2 | — | 8136 / 9016 |

```
   Shard 1              Shard 2              Shard 3
 ┌─────────┐          ┌─────────┐          ┌─────────┐
 │clickhouse01│        │clickhouse03│        │clickhouse05│
 │rep1 +Keeper1│      │rep1 +Keeper2│      │rep1 +Keeper3│
 ├─────────┤          ├─────────┤          ├─────────┤
 │clickhouse02│        │clickhouse04│        │clickhouse06│
 │  rep2      │        │  rep2      │        │  rep2      │
 └─────────┘          └─────────┘          └─────────┘

 6 ClickHouse nodes  ·  3 Keepers (quorum of 2, tolerates 1 failure)
```

## Repository layout

```
.
├── docker-compose.yml              # 6 services (YAML anchor for shared config)
├── clickhouse01/config.d/          # shard1 rep1 + Keeper id 1
│   ├── cluster.xml                 # IDENTICAL on all nodes
│   └── node.xml                    # macros + keeper_server
├── clickhouse02/config.d/          # shard1 rep2 (macros only, no keeper_server)
├── clickhouse03/config.d/          # shard2 rep1 + Keeper id 2
├── clickhouse04/config.d/          # shard2 rep2
├── clickhouse05/config.d/          # shard3 rep1 + Keeper id 3
└── clickhouse06/config.d/          # shard3 rep2
```

- **`cluster.xml`** (identical everywhere): `listen_host`, the `<remote_servers>` topology (3 shards × 2 replicas) with a shared `<secret>`, and `<zookeeper>` pointing at the three Keeper nodes (01/03/05).
- **`node.xml`** (per node): `<macros>` (this node's shard/replica). Nodes 01/03/05 additionally carry a `<keeper_server>` block; nodes 02/04/06 do not.

## Quick start

```bash
docker compose up -d
docker compose ps
```

This cluster uses distinct ports (8131–8136 / 9011–9016) and auto-named containers, so it runs **alongside** the `3 shards 1 replica` cluster without conflict. Run node commands with `docker compose exec <service>`:

```bash
docker compose exec clickhouse01 clickhouse-client --password changeme
```

## Verify

```bash
# Topology — expect 6 rows (3 shards × 2 replicas)
docker compose exec clickhouse01 clickhouse-client --password changeme -q \
  "SELECT shard_num, replica_num, host_name FROM system.clusters WHERE cluster='cluster_3S_2R' ORDER BY shard_num, replica_num"

# Keeper quorum — 3 voters, expect one 'leader' and two 'follower'
for n in clickhouse01 clickhouse03 clickhouse05; do
  echo -n "$n: "
  docker compose exec $n bash -c "exec 3<>/dev/tcp/127.0.0.1/9181; printf 'mntr\n' >&3; cat <&3" | grep zk_server_state
done
```

## Demo — replication + failover

```sql
CREATE TABLE default.hits_local ON CLUSTER cluster_3S_2R (id UInt64, ts DateTime)
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/hits_local','{replica}')
ORDER BY id;

CREATE TABLE default.hits_distributed ON CLUSTER cluster_3S_2R AS default.hits_local
ENGINE = Distributed(cluster_3S_2R, default, hits_local, rand());

INSERT INTO default.hits_distributed SELECT number, now() FROM numbers(30);
```

Each shard's **two replicas hold identical data** (verified: 11/11, 11/11, 8/8 → 30 total). Then:

```bash
# Kill one replica of shard 1 — data stays fully available
docker compose stop clickhouse02
docker compose exec clickhouse01 clickhouse-client --password changeme -q \
  "SELECT count() FROM default.hits_distributed"        # still 30

# Bring it back — ReplicatedMergeTree auto-resyncs it from its partner
docker compose start clickhouse02
docker compose exec clickhouse02 clickhouse-client --password changeme -q \
  "SELECT count() FROM default.hits_local"              # back to 11
```

This is the entire point of the second replica: **a node can fail with no data loss and no downtime, and recover automatically.**

## Managing the cluster

```bash
docker compose down        # stop, keep data
docker compose down -v     # stop and wipe data volumes
docker compose restart     # after editing config
```

## Design notes

- **`<listen_host>`** must be set in our own config — the bind-mounted `config.d/` replaces the image's built-in `docker_related_config.xml`, which otherwise supplies it. Without it Keeper binds to localhost only and the quorum can't form.
- **Shared `<secret>`** in the cluster definition secures inter-node traffic and forwards the querying user's identity, so distributed queries authenticate across nodes even though the `default` user has a password.
- **Embedded Keeper** lives in the *server* config (`config.d/`), not in `/etc/clickhouse-keeper/keeper_config.xml` (which is only for the standalone Keeper binary).

## Requirements

- Docker Engine + Docker Compose v2
- Ports 8131–8136 and 9011–9016 free on the host

## Security note

`changeme` and the cluster `<secret>` are **development placeholders**. Change both before any real deployment.
