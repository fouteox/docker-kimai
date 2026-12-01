# Fork: Kimai with PostgreSQL support

This fork builds the linuxserver.io Kimai image with the code of [fouteox/kimai](https://github.com/fouteox/kimai) (branch `postgres`: Kimai 2 with PostgreSQL support, see its `POSTGRESQL-FORK.md`) instead of kimai/kimai.

Differences with linuxserver/docker-kimai, nothing else is changed:

- `Dockerfile`, `Dockerfile.aarch64`: the Kimai release is downloaded from `fouteox/kimai` instead of `kimai/kimai`, and `php85-pdo_pgsql` is installed.
- `.github/workflows/build-postgres.yml`: linuxserver.io builds with Jenkins, which does not run on forks. This workflow merges the latest **linuxserver/docker-kimai release** into `main`, then builds both Dockerfiles with the latest **fouteox/kimai release** and publishes `ghcr.io/fouteox/kimai-linuxserver:<kimai release>-<ls revision>` (e.g. `2.74.0-postgres-ls123`), `:<kimai release>` and `:latest` (amd64, arm64). Before any tag points to it, the multi-arch index is signed with cosign (keyless, identity `https://github.com/fouteox/docker-kimai/.github/workflows/build-postgres.yml@refs/heads/main`), carries a cosign attestation of the BuildKit SLSA v1 provenance of each architecture and a GitHub artifact attestation; the arch-only tags and the `unsigned-<tag>` staging tag are not meant to be deployed. It runs on each fouteox/kimai release, checks every day for a new linuxserver.io release, and skips the build when the image for this pair of releases exists. A merge conflict stops it before anything is pushed or built. Needs the sync GitHub App: variable `SYNC_APP_CLIENT_ID` and secret `SYNC_APP_PRIVATE_KEY` (see `POSTGRESQL-FORK.md` in fouteox/kimai).

Usage is the same as the linuxserver.io image. For PostgreSQL, write the port in `DATABASE_URL`: the init script waits on port 3306 when the URL has none.

```
DATABASE_URL=postgresql://kimai:PASSWORD@postgres:5432/kimai?serverVersion=18&charset=utf8
```

The merge never takes what linuxserver.io does under `.github/workflows`: those workflows cannot run on a fork, and one it adds or changes would run here with the secrets of this repository. The summary of each run lists what was left out.

After a merge conflict, merge by hand and keep that rule:

```
git fetch https://github.com/linuxserver/docker-kimai.git tag <ls release>
git merge --no-commit --no-ff <ls release>
git rm -r --force --cached --ignore-unmatch -- .github/workflows && rm -rf .github/workflows && git checkout HEAD -- .github/workflows
```

Resolve what is left, commit, push `main`, then run the workflow.

Verify an image before deploying it:

```
cosign verify ghcr.io/fouteox/kimai-linuxserver@sha256:DIGEST \
  --certificate-identity https://github.com/fouteox/docker-kimai/.github/workflows/build-postgres.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
gh attestation verify oci://ghcr.io/fouteox/kimai-linuxserver@sha256:DIGEST --repo fouteox/docker-kimai --bundle-from-oci
```
