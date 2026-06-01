# Development

This guide covers the local development workflow for the analysis service. It applies to all worker subpackages (`vtc-worker`, `vtc-2-worker`, `alice-worker`, etc.) and the shared tooling around them.

Please also check out the wiki page on setting up your development virtual machine. If you're working on Mac or Windows you'll almost certainly want a dedicated Linux VM for E2E testing and debugging in an environment closer to production.

---

## Prerequisites

All services use the same toolchain:

- **[poetry](https://python-poetry.org/)** — Python package management
- **[tox](https://tox.wiki/)** — task runner for tests and checks
- **[pipx](https://pipx.pypa.io/)** — to install tox and formatting tools globally without polluting any project environment
- **Docker** and **Docker Desktop** — for running containers and inspecting logs

Install the formatting and typing tools globally so tox can find them:

```bash
pipx install tox
pipx install black
pipx install isort
pipx install autoflake
pipx install mypy
```

---

## Running CI checks locally

Each worker uses the same `tox.ini`. From the root of a subpackage (e.g. `vtc-2-worker/`):

```bash
tox              # run all environments: lint, format, typecheck, py313
tox -e lint      # flake8 on src/ and tests/
tox -e format    # black, isort, autoflake (check only, does not fix)
tox -e typecheck # mypy on src/ and tests/
tox -e py313     # unit + integration tests on Python 3.13
tox -e e2e       # E2E tests — requires Docker, slow
```

The default `tox` run (no `-e`) covers everything except E2E. The `e2e` environment is intentionally separate because it builds a Docker image and spins up containers.

To auto-fix formatting rather than just check:

```bash
black .
isort .
autoflake --in-place --recursive .
```

---

## Poetry

```bash
poetry add <package>                # add a runtime dependency
poetry add --group dev <package>    # add a dev-only dependency
poetry remove <package>             # remove a dependency
poetry update <package>             # update a dependency within its constraint
poetry lock                         # regenerate poetry.lock without installing
poetry install                      # install the environment from poetry.lock
```

---

## Working on the core package

The [core package](https://github.com/LAAC-LSCP/analysis-service-core) is used by every subpackage. When fixing a bug or adding a feature there, you need to test your changes against a consumer (e.g. `vtc-2-worker`) without cutting a release every time.

### Local editable install (fast iteration, no containers)

Clone the core package alongside the analysis service, then install it editably into the worker you're developing against:

```bash
git clone git@github.com:LAAC-LSCP/analysis-service-core.git
cd vtc-2-worker
poetry add --editable ../analysis-service-core
```

Changes to the core package source are reflected immediately — no reinstall needed. Point your IDE interpreter to the environment (`which python` inside `poetry shell`) and IntelliSense and code-jumping will work cross-repo.

### Branch/commit reference (for containers)

The editable path install breaks as soon as you build a container image, because the local path doesn't exist inside the container. For E2E testing or any container work, reference a branch or commit on the remote instead:

```bash
# A specific tag — prefer this to avoid picking up breaking changes
poetry add "analysis-service-core @ git+https://github.com/LAAC-LSCP/analysis-service-core.git@v1.2.3"

# A specific commit — useful while a release hasn't been cut yet
poetry add "analysis-service-core @ git+https://github.com/LAAC-LSCP/analysis-service-core.git@<commit-hash>"

# A branch — convenient during active development, but not reproducible
poetry add "analysis-service-core @ git+https://github.com/LAAC-LSCP/analysis-service-core.git@my-feature-branch"
```

A practical workflow: develop locally with the editable install, push a WIP branch to GitHub when you need to test inside a container, switch back to the editable install when you're back to rapid iteration.

---

## Docker Compose files

There are three compose files, each serving a different purpose:

| File | Purpose |
|---|---|
| `docker-compose.dev.yml` | Local development. Builds images from source and volume-mounts `src/` so code changes are reflected without a rebuild. |
| `docker-compose.e2e-test.yml` | System-level E2E tests. Spins up a mock Echolalia server, the daemon, a test model worker, and a test runner container. Does not include any real ML workers. |
| `docker-compose.yml` | Production (Docker Swarm). References pre-built images, no build contexts. |

### Setup (once)

The external network must exist before any compose file that references it can start:

```bash
docker network create echoservice-external
```

### Development

The dev compose file does more than just run your worker. It also starts:
- **Redis** — the message broker your worker polls
- **The daemon** — polls the mock Echolalia server and forwards tasks onto Redis
- **The mock Echolalia server** — a lightweight Flask server that reads pending tasks from `mock-echolalia/database.yml` and serves them to the daemon

This means `docker-compose.dev.yml` effectively gives you a real end-to-end run of your model against whatever tasks are declared in `database.yml`. When you bring the stack up, the daemon will pull each pending task and dispatch it to the right worker automatically.

Environment variables are provided via `.env.test` using the `--env-file` flag. This file lives at the repo root and is already populated with sensible defaults for local development. `.env` (no suffix) is reserved for production — don't use it here.

You don't need to start all workers at once. Start only Redis, the daemon, the mock server, and the worker you're working on. Run these commands from the repo root:

```bash
# Build images
docker compose --env-file .env.test -f docker-compose.dev.yml build

# Start only the services you need (e.g. while working on VTC 2)
docker compose --env-file .env.test -f docker-compose.dev.yml up \
  echoservice-redis \
  echoservice-mock-server \
  echoservice-daemon \
  echoservice-vtc-2-worker

# Stop and remove containers
docker compose --env-file .env.test -f docker-compose.dev.yml down
```

To test your model against a specific task, edit `mock-echolalia/database.yml` to add a task with the right `model_name` and `dataset_uid_label`, make sure the dataset exists under `DATASETS_FOLDER`, then bring the stack up. The daemon will dispatch it and your worker will process it.

### Observability

The dev compose file also starts a full observability stack. Once the services are running, you can inspect what's happening at:

| URL | Tool | What you'll find |
|---|---|---|
| `http://localhost:3000` | Grafana | Pre-configured dashboards; log search via the Loki data source |
| `http://localhost:8080` | Mock Echolalia server | Task status — check here to see if the daemon marked a task as `running` or `completed` |
| `http://localhost:19999` | Netdata | Host system metrics (CPU, memory, disk, Docker container stats) |
| `http://localhost:3100` | Loki | Raw log ingestion endpoint — you don't usually need this directly; use Grafana instead |
| `http://localhost:9080` | Promtail | Log shipping status — useful if logs aren't showing up in Grafana |

Grafana is the main tool to reach for. All container stdout/stderr is shipped by Promtail into Loki and queryable there. The default credentials are `admin` / `admin` (or whatever `GRAFANA_PASSWORD` is set to in `.env.test`).

### System E2E tests

```bash
docker compose --env-file .env.test -f docker-compose.e2e-test.yml up --build --abort-on-container-exit --exit-code-from echoservice-e2e
```

This is what the `pr-complete-e2e` GitHub Actions workflow runs. It does not test any ML model — only the daemon/queue/mock-server plumbing.

Per-worker E2E tests (which do run the actual model in a container) are run via `tox -e e2e` from within the worker subpackage. Those use `testcontainers` to spin up Redis and the worker image in isolation.

---

## Docker Desktop

Docker Desktop is strongly recommended for inspecting container logs, filesystems, and resource usage. The alternative is `docker logs <container>` and `docker exec -it <container> bash`, which work fine but are slower to navigate.

---

## Docker Swarm (production)

Swarm is the production orchestrator. It adds auto-restart and zero-downtime deployments on top of Docker Compose, but it does not play well with local development workflows. Keep Swarm only for production — use `docker-compose.dev.yml` everywhere else.

```bash
docker swarm init                                          # initialise swarm (once per node)
docker node ls                                             # list nodes
docker node update --label-add gpu=true <node-name>        # tag a GPU node
docker stack deploy -c docker-compose.yml <stack-name>     # deploy or update the stack
docker stack rm <stack-name>                               # tear down the stack
```
