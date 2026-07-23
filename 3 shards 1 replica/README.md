# ClickHouse Cluster — 3 Shards × 1 Replica with Embedded Keeper

A minimal, reproducible [ClickHouse](https://clickhouse.com/) cluster running under Docker Compose:

- **3 ClickHouse nodes** — 3 shards, 1 replica each
- **Embedded ClickHouse Keeper** — each node also runs a Keeper, forming a 3-node Raft quorum (no separate Keeper containers)
- **Cluster name:** `cluster_3S_1R`

## Topology

| Node | Container | Shard | Replica | Keeper `server_id` | Host ports (HTTP / native) |
|------|-----------|-------|---------|--------------------|-----------------------------|
| 1 | `clickhouse01` | 1 | 1 | 1 | 8124 / 9001 |
| 2 | `clickhouse02` | 2 | 1 | 2 | 8125 / 9002 |
| 3 | `clickhouse03` | 3 | 1 | 3 | 8126 / 9003 |

```
        ┌────────────── cluster_3S_1R ──────────────┐
        │                                            │
   clickhouse01        clickhouse02        clickhouse03
   shard 1 / rep 1     shard 2 / rep 1     shard 3 / rep 1
   + Keeper id=1       + Keeper id=2       + Keeper id=3
        └──────── Raft quorum (ports 9181/9234) ─────┘
```

> With 1 replica per shard there is **no data redundancy** — losing a node makes that shard's data unavailable. See [Adding replicas](#adding-a-second-replica-per-shard).

## Repository layout

```
.
├── docker-compose.yml              # 3 services, ports, volumes, password
├── clickhouse01/config.d/
│   ├── cluster.xml                 # IDENTICAL on all nodes (topology + zookeeper + listen + secret)
│   └── node.xml                    # per node: macros + embedded keeper_server (server_id 1)
├── clickhouse02/config.d/          # same, server_id 2, shard 02
└── clickhouse03/config.d/          # same, server_id 3, shard 03
```

- **`cluster.xml`** (identical on every node): `<listen_host>`, the `<remote_servers>` topology, a shared `<secret>`, and `<zookeeper>` pointing at the three embedded Keepers.
- **`node.xml`** (differs per node): `<macros>` (this node's shard/replica identity) and `<keeper_server>` (this node's `server_id` plus the shared Raft configuration).

## Quick start

```bash
docker compose up -d
docker compose ps
```

Connect (password is `changeme`, set via `CLICKHOUSE_PASSWORD` in `docker-compose.yml`):

```bash
docker exec -it clickhouse01 clickhouse-client --password changeme
```

From the host over HTTP: node1 `http://localhost:8124`, node2 `:8125`, node3 `:8126`.

## Verify the cluster

```bash
# 1) Topology — expect 3 shards, 1 replica each
docker exec clickhouse01 clickhouse-client --password changeme -q \
  "SELECT shard_num, replica_num, host_name FROM system.clusters WHERE cluster='cluster_3S_1R' ORDER BY shard_num"

# 2) Keeper reachable from ClickHouse
docker exec clickhouse01 clickhouse-client --password changeme -q \
  "SELECT name FROM system.zookeeper WHERE path='/'"

# 3) Keeper quorum state — expect one 'leader' and two 'follower'
for n in clickhouse01 clickhouse02 clickhouse03; do
  echo -n "$n: "
  docker exec $n bash -c "exec 3<>/dev/tcp/127.0.0.1/9181; printf 'mntr\n' >&3; cat <&3" | grep zk_server_state
done
```

## Smoke test — replicated + distributed tables

```sql
-- Local replicated table on every node (one shard's data per node)
CREATE TABLE default.hits_local ON CLUSTER cluster_3S_1R
(
    id UInt64,
    ts DateTime
)
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/hits_local', '{replica}')
ORDER BY id;

-- Distributed table that fans reads/writes across all shards
CREATE TABLE default.hits_distributed ON CLUSTER cluster_3S_1R
AS default.hits_local
ENGINE = Distributed(cluster_3S_1R, default, hits_local, rand());

INSERT INTO default.hits_distributed SELECT number, now() FROM numbers(15);
SELECT count() FROM default.hits_distributed;   -- 15, spread ~5/5/5 across shards
```

`{shard}` and `{replica}` are filled in from each node's `<macros>`, so every server writes to the correct shard's path in Keeper.

> Distributed `INSERT`s flush to remote shards **asynchronously** — an immediate `count()` may briefly read low before settling.

## Managing the cluster

```bash
docker compose down        # stop containers, keep data (named volumes persist)
docker compose down -v     # stop and WIPE all data volumes
docker compose restart     # restart after editing config files
docker compose logs -f clickhouse01
```

Config lives in bind-mounted `config.d/` directories, so edit the XML and `docker compose restart`. Data lives in Docker **named volumes** (`*_clickhouseNN-data`) mounted at `/var/lib/clickhouse` (holds both the database and the embedded Keeper's coordination data).

## Design notes & gotchas

These two settings are easy to miss and were required to make the cluster work:

1. **`<listen_host>` must be set in our own config.** The official image ships a `docker_related_config.xml` drop-in that sets `listen_host` to `0.0.0.0`/`::`. Bind-mounting our own `config.d/` **replaces that whole directory**, dropping the setting — so Keeper binds to localhost only and the quorum can't form (`Connection refused` on 9181). We re-add `listen_host` in `cluster.xml`.

2. **A shared `<secret>` is required for inter-node auth.** Because `CLICKHOUSE_PASSWORD` is set, the `default` user has a password, and distributed queries between nodes fail authentication. The `<secret>` in the cluster definition (identical on all nodes) secures inter-node traffic and forwards the querying user's identity — cleaner than embedding per-replica credentials.

**Embedded vs. standalone Keeper:** the `<keeper_server>` block lives in the *server* config (`/etc/clickhouse-server/config.d/`), not in `/etc/clickhouse-keeper/keeper_config.xml` (which is only used by the standalone `clickhouse-keeper` binary / image).

## Adding a second replica per shard

To go from 3S×1R to 3S×2R: add three more nodes, give each a `<macros>` with the **same `<shard>`** as its pair but a distinct `<replica>`, and add a second `<replica>` under each `<shard>` in `remote_servers`. `ReplicatedMergeTree` handles the data copy automatically via Keeper.

## Requirements

- Docker Engine + Docker Compose v2
- Ports 8124–8126 and 9001–9003 free on the host

## Security note

The password `changeme` and the cluster `<secret>` in this repo are **placeholders for local development**. Change both before any real deployment, and don't commit real secrets.
