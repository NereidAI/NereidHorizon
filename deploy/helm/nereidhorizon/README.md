# nereidhorizon Helm chart

Deploys the NereidHorizon Express BFF, the nginx-served React frontend, and the
dedicated PostgreSQL database the BFF requires (never share it with the
Exchange's own PostgreSQL — the `users` table shapes are incompatible).

## Database placement: `postgres.mode`

| Mode | Topology | Use case |
|---|---|---|
| `bundled` (default) | Single-instance `StatefulSet` with one RWO PVC | Small sites, local/dev, environments without the CloudNativePG operator |
| `cnpg` | CloudNativePG `Cluster`, streaming replicas (default 3) on node-local storage, optional pgBackRest backups | Production, HA requirements |

Both modes keep the same application wiring. In `cnpg` mode the chart renders
an `ExternalName` Service under the historical `<release>-postgres` name,
aliasing the Cluster's read-write Service (`<clusterName>-rw`), so the BFF
`DATABASE_URL` and its `pg_isready` init container are identical across modes.
A separate basic-auth Secret (`<release>-pg-credentials`) feeds the Cluster's
`initdb` bootstrap with the same username/password the release Secret already
uses; password lookup/reuse rules are unchanged.

### Migrating a live bundled instance to CNPG

The BFF database is small; migration is a logical dump/restore with no
application change:

1. `kubectl exec` into the bundled StatefulSet and take a custom-format dump:
   `pg_dump -U <user> -d <db> -Fc > horizon.dump`. The old PVC is retained
   after the switch as a rollback lever.
2. Upgrade with `postgres.mode=cnpg` (see `values-cnpg-example.yaml`). The
   operator builds a healthy multi-instance Cluster; the BFF pods wait on
   `pg_isready` and do not serve traffic yet.
3. Restore into the CNPG primary **with the application role** so object
   ownership is correct:
   `pg_restore -U postgres -d <db> --role=<app-user> horizon.dump`.
   Do not use `--no-owner`: restored tables would belong to `postgres` and the
   BFF startup migration fails with `must be owner of table ...`.
4. Let the BFF rollout complete; its idempotent startup migration then runs
   against the restored schema.

## Backups (cnpg mode only)

`postgres.cnpg.backup.enabled=true` renders `barmanObjectStore` on the Cluster
(continuous WAL archiving — point-in-time recovery) plus a nightly
`ScheduledBackup` full backup against an S3-compatible object store.

- The chart references an existing credentials Secret by name
  (`pg-backup-s3` by default, keys `ACCESS_KEY_ID`/`ACCESS_SECRET_KEY`). Create
  it with `kubectl create secret` before upgrading; the chart never embeds or
  creates the S3 keys.
- Render-time validation fails fast when backup is enabled without
  `s3.destinationPath` or `s3.credentialsSecret`.
- Every PGDATA replica needs an independent failure domain: node-local
  (`local-path`) or block storage. A single NFS server must never back more
  than one replica.
- Recovery uses the Cluster `bootstrap.recovery` flow against the same object
  store; schedule periodic restore drills — untested backups are not backups.

## Operational follow-ups

- **Rollback PVC removal (after the first successful restore drill, target
  2026-12-10):** the bundled StatefulSet's PVC
  `data-nereidhorizon-postgres-0` (8Gi, local-path) is retained unmounted as
  the rollback lever. Before deleting it, move the pre-migration logical dump
  from the ops machine (`/tmp/opencode/nereidhorizon-pre-cnpg.dump`) onto
  persistent storage; only then remove the PVC.
- **Barman Cloud Plugin migration (before CNPG 1.31):** the current
  `barmanObjectStore` configuration moves to the Barman Cloud Plugin
  architecture. Track and execute it together with the cluster-wide CNPG
  upgrade, not as a product-local change.
