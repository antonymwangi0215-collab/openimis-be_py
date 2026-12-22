# NHIMA backend deployment

This deployment builds the backend image on the Linux server with the
self-hosted GitHub Actions runner. It does not push the image to a registry.
The runner needs outbound HTTPS to GitHub, Docker Hub, and PyPI so it can fetch
the checkout, base images, and Python packages. No inbound runner port, SSH
service, or tunnel is needed for CI/CD.

## One-time server setup

1. Install Docker Engine and the Docker Compose plugin. Install and register a
   GitHub self-hosted runner for this private repository as a service under a
   dedicated Linux account. Add that account to the Docker group and restart
   the runner service so its process receives the group membership. Docker
   group membership grants root-equivalent access to the host.
2. In the repository's **Settings → Secrets and variables → Actions**, add
   these repository secrets:

   - `NHIMA_SECRET_KEY`: a long random Django secret key.
   - `NHIMA_PSQL_DB_PASSWORD`: a unique database password.

   Add these repository variables:

   - `NHIMA_HOSTS`: the real backend hostname (required; may be a repository
     variable or secret).
   - `NHIMA_PSQL_DB_NAME`: optional; defaults to `openimis`.
   - `NHIMA_PSQL_DB_USER`: optional; defaults to `openimis`.
   - `NHIMA_HTTP_PORT`: optional; defaults to `8000`.

   The workflow writes them to `$RUNNER_WORKSPACE/.nhima/nhima.env`, outside
   the checkout, with mode `600`. The file is not printed or committed.
3. Ensure the host firewall allows the chosen `HTTP_PORT` only from the
   intended user network or reverse proxy. The database, OpenSearch and
   RabbitMQ ports are not published on the host.
4. Ensure the runner is online and Idle in the repository's Actions settings.
   Check that its service uses the dedicated account and that account can run
   `docker info` and `docker compose version` without `sudo`.
5. Check available disk and memory. OpenSearch is configured with a 512 MiB
   heap and needs additional memory for the JVM and operating system.
6. Copy `.env.nhima.example` to the server as a reference, then validate the
   Compose configuration from the checkout with:

   ```bash
   docker compose --env-file "$RUNNER_WORKSPACE/.nhima/nhima.env" \
     -f docker-compose.nhima.yml config --quiet
   ```

The Compose project uses named volumes `openimis-nhima_nhima-postgres` and
`openimis-nhima_nhima-opensearch`. Keep these volumes when updating or rolling
back. Never run `docker compose down -v` or prune volumes for this deployment.

## Deploying

Push to `nhima_dev`, or run **Deploy NHIMA backend** using workflow dispatch.
The workflow builds and tags `openimis-be:<commit SHA>` and
`openimis-be:nhima_dev` locally, runs Django migrations, then starts the
Compose services and waits for their health checks. It uses concurrency to
prevent overlapping deployments. It does not log in to or push to a registry.

The migration command is deliberately separate from the image entrypoint's
`init` command. `init` also loads fixtures; deployment does not run it and
does not load demo data.

Images are retained locally for rollback. The workflow does not remove older
images because image cleanup needs explicit approval. The two tags created by
each build are tags for the same image, so an image may appear under both the
SHA and `nhima_dev` names.

## Logs and status

Run these commands from the checkout directory on the server, using the
external env file created by the workflow:

```bash
docker compose --env-file "$RUNNER_WORKSPACE/.nhima/nhima.env" \
  -f docker-compose.nhima.yml ps
docker compose --env-file "$RUNNER_WORKSPACE/.nhima/nhima.env" \
  -f docker-compose.nhima.yml logs --tail=200 backend
docker compose --env-file "$RUNNER_WORKSPACE/.nhima/nhima.env" \
  -f docker-compose.nhima.yml logs -f backend
```

The backend health check requests `/ht/` inside the container. From a host
that can reach the published port, check HTTP with:

```bash
curl -i "http://SERVER_HOST:8000/ht/"
```

Use the configured `HTTP_PORT` if it differs from 8000. If TLS is terminated
by an existing reverse proxy, check the public HTTPS URL there as well.

## Rollback to an earlier SHA

Select a SHA that still exists locally, then run from the checkout directory:

```bash
IMAGE_TAG=PREVIOUS_SHA docker compose \
  --env-file "$RUNNER_WORKSPACE/.nhima/nhima.env" \
  -f docker-compose.nhima.yml up -d --wait
```

This reuses the existing image and keeps the database and OpenSearch volumes.
It does not reverse migrations. Django migrations may have changed the schema
in ways the earlier code cannot use. Before rolling back after a schema change,
review the migration history and compatibility of that exact earlier release.
Restore a database backup only through a separately reviewed recovery
procedure; this deployment guide never deletes or resets a database or volume.
