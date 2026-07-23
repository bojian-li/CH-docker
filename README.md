# ClickHouse Docker Clusters

Reproducible, self-contained [ClickHouse](https://clickhouse.com/) cluster examples running under Docker Compose — each with **embedded ClickHouse Keeper** (no separate Keeper containers). Built as a learning/reference resource for how sharding, replication, and Keeper quorum fit together.

## Clusters

| Folder | Topology | Nodes | Keepers | Optimized for |
|--------|----------|-------|---------|---------------|
| [`3 shards 1 replica/`](./3%20shards%201%20replica) | 3 shards × 1 replica | 3 | 3 | Scale & speed (no data redundancy) |
| [`3 shards 2 replicas/`](./3%20shards%202%20replicas) | 3 shards × 2 replicas | 6 | 3 | Scale & speed **+ high availability** |

Each folder is fully self-contained with its own `docker-compose.yml`, per-node config, and a detailed README. Start with either:

```bash
cd "3 shards 1 replica"    # or "3 shards 2 replicas"
docker compose up -d
```

They use different host ports and are designed to run **side by side**.

## Key concepts these examples demonstrate

- **Shards = divide the data** → more storage capacity and parallel query speed (horizontal scaling).
- **Replicas = duplicate the data** → high availability; a node can fail with no data loss (redundancy).
- **Keeper is sized for quorum, not node count.** Both clusters run exactly **3 Keepers** — the 6-node cluster proves that adding ClickHouse nodes does not mean adding Keepers. Three form a majority that tolerates one failure; more would only slow consensus.
- **Embedded vs. standalone Keeper.** The `<keeper_server>` block lives in the *server* config (`config.d/`), not in `/etc/clickhouse-keeper/keeper_config.xml` (which is only for the standalone Keeper binary).

## Shared design notes (apply to both clusters)

Two settings are easy to miss when bind-mounting your own `config.d/`:

1. **`<listen_host>` must be set yourself.** Bind-mounting `config.d/` replaces the image's built-in `docker_related_config.xml`, which normally makes ClickHouse listen on all interfaces. Without re-adding it, Keeper binds to localhost only and the quorum can't form.
2. **A shared `<secret>` in the cluster definition** secures inter-node traffic and forwards the querying user's identity — required for distributed queries to authenticate across nodes once the `default` user has a password.

## Requirements

- Docker Engine + Docker Compose v2

## Security note

The passwords and cluster `<secret>` values in these examples are **development placeholders**. Change them before any real deployment.
