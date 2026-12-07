# ClickHouse Docker Clusters

Reproducible, self-contained [ClickHouse](https://clickhouse.com/) cluster examples running under Docker Compose — with either **embedded** or **dedicated** ClickHouse Keeper. Built as a learning/reference resource for how sharding, replication, and Keeper quorum fit together.

## Clusters

| Folder | Topology | Nodes | Keepers | Optimized for |
|--------|----------|-------|---------|---------------|
| [`3 shards 1 replica/`](./3%20shards%201%20replica) | 3 shards × 1 replica | 3 | 3 | Scale & speed (no data redundancy) |
| [`3 shards 2 replicas/`](./3%20shards%202%20replicas) | 3 shards × 2 replicas | 6 | 3 | Scale & speed **+ high availability** |
| [`3 shards 1 replica dedicated keeper/`](./3%20shards%201%20replica%20dedicated%20keeper) | 3 shards × 1 replica | 3 | 3 (separate containers) | Production-style Keeper isolation |
| [`3 shards 2 replicas dedicated keeper/`](./3%20shards%202%20replicas%20dedicated%20keeper) | 3 shards × 2 replicas | 6 | 3 (separate containers) | HA **+** production-style Keeper isolation |

Each folder is fully self-contained with its own `docker-compose.yml`, per-node config, and a detailed README. Start with any of them:

```bash
cd "3 shards 1 replica"    # or any other cluster folder
docker compose up -d
```

They use different host ports and are designed to run **side by side**.

## Key concepts these examples demonstrate

- **Shards = divide the data** → more storage capacity and parallel query speed (horizontal scaling).
- **Replicas = duplicate the data** → high availability; a node can fail with no data loss (redundancy).
- **Keeper is sized for quorum, not node count.** Every cluster runs exactly **3 Keepers** — the 6-node cluster proves that adding ClickHouse nodes does not mean adding Keepers. Three form a majority that tolerates one failure; more would only slow consensus.
- **Embedded vs. standalone Keeper.** For embedded Keeper, the `<keeper_server>` block lives in the *server* config (`config.d/`). `/etc/clickhouse-keeper/keeper_config.xml` is only read by the standalone Keeper binary — which is what the dedicated-keeper example uses.

## Shared design notes (apply to all clusters)

Two settings are easy to miss when bind-mounting your own `config.d/`:

1. **`<listen_host>` must be set yourself.** Bind-mounting `config.d/` replaces the image's built-in `docker_related_config.xml`, which normally makes ClickHouse listen on all interfaces. Without re-adding it, Keeper binds to localhost only and the quorum can't form.
2. **A shared `<secret>` in the cluster definition** secures inter-node traffic and forwards the querying user's identity — required for distributed queries to authenticate across nodes once the `default` user has a password.

## Requirements

- Docker Engine + Docker Compose v2

## Security note

The passwords and cluster `<secret>` values in these examples are **development placeholders**. Change them before any real deployment.
