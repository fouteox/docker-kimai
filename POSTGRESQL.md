# Fork: Kimai with PostgreSQL support

This fork builds the linuxserver.io Kimai image with the code of [fouteox/kimai](https://github.com/fouteox/kimai) (branch `postgres`: Kimai 2 with PostgreSQL support, see its `POSTGRESQL-FORK.md`) instead of kimai/kimai.

Differences with linuxserver/docker-kimai, nothing else is changed:

- `Dockerfile`, `Dockerfile.aarch64`: the Kimai release is downloaded from `fouteox/kimai` instead of `kimai/kimai`, and `php85-pdo_pgsql` is installed.
- `.github/workflows/build-postgres.yml`: builds both Dockerfiles with the latest release of `fouteox/kimai` and publishes `ghcr.io/fouteox/kimai-linuxserver:latest` and `:<release>` (amd64, arm64), on demand and every Monday. linuxserver.io builds with Jenkins, which does not run on forks.

Usage is the same as the linuxserver.io image. For PostgreSQL, write the port in `DATABASE_URL`: the init script waits on port 3306 when the URL has none.

```
DATABASE_URL=postgresql://kimai:PASSWORD@postgres:5432/kimai?serverVersion=18&charset=utf8
```

To get the changes of linuxserver.io: `git fetch upstream && git merge upstream/main` (upstream = https://github.com/linuxserver/docker-kimai), then run the workflow.
