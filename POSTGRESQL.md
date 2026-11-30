# Fork: Kimai with PostgreSQL support

This fork builds the linuxserver.io Kimai image with the code of [fouteox/kimai](https://github.com/fouteox/kimai) (branch `postgres`: Kimai 2 with PostgreSQL support, see its `POSTGRESQL-FORK.md`) instead of kimai/kimai.

Differences with linuxserver/docker-kimai, nothing else is changed:

- `Dockerfile`, `Dockerfile.aarch64`: the Kimai release is downloaded from `fouteox/kimai` instead of `kimai/kimai`, and `php85-pdo_pgsql` is installed.
- `.github/workflows/build-postgres.yml`: merges linuxserver/docker-kimai `main`, then builds both Dockerfiles with the latest release of `fouteox/kimai` and publishes `ghcr.io/fouteox/kimai-linuxserver:latest` and `:<release>` (amd64, arm64). Runs on each release of fouteox/kimai, on demand and every Monday. A merge conflict stops it before anything is pushed or built. linuxserver.io builds with Jenkins, which does not run on forks. Needs the secret `SYNC_TOKEN` (see `POSTGRESQL-FORK.md` in fouteox/kimai).

Usage is the same as the linuxserver.io image. For PostgreSQL, write the port in `DATABASE_URL`: the init script waits on port 3306 when the URL has none.

```
DATABASE_URL=postgresql://kimai:PASSWORD@postgres:5432/kimai?serverVersion=18&charset=utf8
```

After a merge conflict: `git fetch https://github.com/linuxserver/docker-kimai.git main && git merge FETCH_HEAD`, resolve, push `main`, then run the workflow.
