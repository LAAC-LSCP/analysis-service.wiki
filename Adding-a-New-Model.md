# Adding a New Model

Adding a new model requires touching a few moving parts: the core package, a new worker subfolder, the daemon, and the Docker Compose files. Each part is small; this guide walks through all of them using a hypothetical "VTC 3" as the running example.

## Architecture overview

The system is built around a Redis message queue. The daemon polls Echolalia for pending tasks and enqueues them onto the right Redis queue for each model. Each worker container polls its own queue, processes the task, and enqueues a `CompleteTask` message when done. The daemon picks that up and reports completion back to Echolalia.

In production the stack runs as a Docker Swarm (`docker-compose.yml`). For local development use `docker-compose.dev.yml`, which mounts source folders directly into containers so you can iterate without rebuilding. System-level E2E tests live in `docker-compose.e2e-test.yml`.

---

## Step 1. Update the core package

The [core package](https://github.com/LAAC-LSCP/analysis-service-core) defines the queue names and operations that tie everything together. You need to add entries there before writing any worker code.

Add your model to two enums in `analysis_service_core/src/redis/`:

```python
# queue.py
class QueueName(StrEnum):
    ...
    RUN_VTC_3 = "run_vtc_3"   # add this

# commands.py
class Operation(StrEnum):
    ...
    RUN_VTC_3 = "vtc_3"       # add this — must match the model_name used in Echolalia
```

Cut a new release (merge a `feat` commit to main, let the bot create the version bump PR, merge that too), then note the new version tag — you'll pin it in your worker's `pyproject.toml`.

---

## Step 2. Create the worker subfolder

Add a folder at the repo root, e.g. `/vtc-3-worker`. The preferred structure mirrors all the other workers in this repo:

- `src/` — all production source code
  - `cli.py` — the click entrypoint; what the container runs
  - `core/` — model logic
    - `vtc_3.py` — your `ModelPlugin` subclass
    - `effort_model.py` — your `EffortModel` subclass
    - `recording_formats.py` — supported audio file extensions and sample rate constant
- `tests/` — all tests
  - `integration/` — fast in-process tests, no Docker required
  - `e2e/` — slow tests that spin up Docker containers via `testcontainers`
  - `integration_datasets/` — stage_0/1/2 snapshots used by integration tests
  - `e2e_datasets/` — small real dataset used by the E2E test
  - `echolalia_folder/` — dummy echolalia folder mounted into the E2E container
- `pyproject.toml`
- `tox.ini`
- `mypy.ini`
- `Dockerfile` — production image
- `Dockerfile.dev` — development image (see Step 3)

### 2a. Install the core package

Pin the core package to the tag you just released by running:

```bash
poetry add "analysis-service-core @ git+https://github.com/LAAC-LSCP/analysis-service-core.git@v1.X.Y"
```

This updates both `pyproject.toml` and `poetry.lock` in one step.

### 2b. Implement `EffortModel`

The `EffortModel` is how the plugin knows what to run and how to measure progress. You need to implement four methods.

**Concepts:**
- An **InputGroup** (`List[Path]`) is one batch of inputs for a single forward pass — e.g. a folder of audio files.
- A **PassOutputGroup** (`List[Path]`) is the intermediate files the model subprocess writes — e.g. raw `.rttm` files.
- An **OutputGroup** (`List[Path]`) is the final, clean output files after postprocessing.
- **Effort** is a scalar (e.g. bytes of audio) used to track progress.

```python
# src/core/effort_model.py
from pathlib import Path
from typing import List

from analysis_service_core.src.effort_model import (
    EffortModel, InputGroup, OutputGroup, PassOutputGroup,
)

from src.core.recording_formats import SAMPLING_RATE, RecordingFormats


class VTC3EffortModel(EffortModel):
    def find_igroups(self, dataset_dir: Path) -> List[InputGroup]:
        """Find all input groups. Here: one igroup per subdirectory of converted/standard."""
        converted = dataset_dir / "recordings" / "converted" / "standard"
        subdirs = [d for d in converted.rglob("**") if d.is_dir()]
        return [[d] for d in subdirs if self._get_audio_files(d)]

    def pogroup_from_igroup(
        self, dataset_dir: Path, output_dir: Path, igroup: InputGroup
    ) -> PassOutputGroup:
        """Return the intermediate files the model subprocess will write."""
        converted = dataset_dir / "recordings" / "converted" / "standard"
        directory = igroup[0]
        vtc_out = output_dir / "raw" / directory.relative_to(converted)
        audio_files = self._get_audio_files(directory)
        return [vtc_out / "rttm" / f.with_suffix(".rttm").name for f in audio_files]

    def ogroup_from_pogroup(
        self,
        dataset_dir: Path,
        output_dir: Path,
        pogroup: PassOutputGroup,
        igroup: InputGroup,
    ) -> OutputGroup:
        """Return the final output files after postprocessing."""
        return [f.parent.parent / f.name for f in pogroup if f.parent.name == "rttm"]

    def effort_pogroup_from_igroup(
        self, igroup: InputGroup, pogroup: PassOutputGroup
    ) -> float:
        """Effort proportional to audio duration (bytes / sample_rate)."""
        return sum(f.stat().st_size / SAMPLING_RATE for f in self._get_audio_files(igroup[0]))

    @staticmethod
    def _get_audio_files(dir: Path) -> List[Path]:
        return [f for f in dir.iterdir() if f.is_file() and f.suffix in RecordingFormats]
```

### 2c. Implement `ModelPlugin`

The plugin handles the full task lifecycle. You implement two methods:

- `run_model`: call the subprocess for one `igroup`, write pass outputs to `output_dir`
- `postprocess`: clean up or rename pass outputs into their final form

```python
# src/core/vtc_3.py
import subprocess
from pathlib import Path

from analysis_service_core.src.effort_model import InputGroup, PassOutputGroup
from analysis_service_core.src.model import ModelPlugin


class VTC3(ModelPlugin):
    def run_model(
        self, dataset_dir: Path, output_dir: Path, igroup: InputGroup
    ) -> None:
        directory = igroup[0]
        vtc_folder = self.config.get("VTC_3_FOLDER")
        device = self.config.get("VTC_3_DEVICE")

        converted = dataset_dir / "recordings" / "converted" / "standard"
        vtc_out = output_dir / "raw" / directory.relative_to(converted)

        bash_script = f"""
        uv run scripts/infer.py --wavs {directory} --output {vtc_out} --device={device}
        """
        result = subprocess.run(
            ["bash", "-c", bash_script],
            cwd=vtc_folder,
            capture_output=True,
            text=True,
        )
        if result.returncode != 0:
            self._logger.error(f"VTC 3 failed: {result.stderr}")

    def postprocess(
        self,
        dataset_dir: Path,
        output_dir: Path,
        pogroup: PassOutputGroup,
        igroup: InputGroup,
    ) -> None:
        """Move and clean up intermediate outputs."""
        # e.g. flatten rttm/ subdirectory, remove raw csvs, etc.
        pass
```

### 2d. Write the CLI entrypoint

```python
# src/cli.py
from pathlib import Path

import click
from analysis_service_core.src.config import Config, EnvVar
from analysis_service_core.src.redis.queue import Queue, QueueName

from src.core.effort_model import VTC3EffortModel
from src.core.vtc_3 import VTC3


@click.command()
def run_vtc_3() -> None:
    env_vars = {
        EnvVar(key="VTC_3_FOLDER", type=Path),
        EnvVar(key="VTC_3_DEVICE", type=str),
    }
    config = Config(env_vars)
    queue = Queue(QueueName.RUN_VTC_3)
    effort_model = VTC3EffortModel(config=config)

    vtc_3 = VTC3(
        queue=queue,
        config=config,
        effort_model=effort_model,
    )
    vtc_3.run()


if __name__ == "__main__":
    run_vtc_3()
```

---

## Step 3. Write the Dockerfile

Below is the VTC-2 Dockerfile as a reference. VTC-2 avoids conda entirely — the model repo uses `uv` and is cloned directly inside the container.

```dockerfile
FROM python:3.13-slim AS poetry-builder
WORKDIR /app

ENV POETRY_VIRTUALENVS_IN_PROJECT=true

COPY --chown=1002:1002 pyproject.toml poetry.lock ./

RUN pip install --upgrade pip && \
    pip install --no-cache-dir poetry && \
    poetry install --without dev --no-root

FROM python:3.13-slim AS runtime
WORKDIR /app

RUN apt-get update && \
    apt-get install -y curl ffmpeg git git-lfs ca-certificates && \
    rm -rf /var/lib/apt/lists/* && \
    useradd -u 1002 -m appuser && \
    chown 1002:1002 /app

USER appuser
# Install uv, then clone and sync the model repo
RUN curl -LsSf https://astral.sh/uv/install.sh | sh && \
    . $HOME/.local/bin/env && \
    git lfs install && \
    git clone --recurse-submodules https://github.com/your-org/VTC3.git && \
    cd VTC3 && \
    uv sync
USER root

ENV VIRTUAL_ENV=/app/.venv \
    PATH="/app/.venv/bin:$PATH:/root/.local/bin"

COPY --chown=1002:1002 --from=poetry-builder ${VIRTUAL_ENV} ${VIRTUAL_ENV}
COPY --chown=1002:1002 src ./src

ENTRYPOINT ["python"]
CMD ["-m", "src.cli"]
```

If your model requires conda (like the original VTC or ALICE), add a multi-stage conda builder before the runtime stage and copy `/opt/conda` across. See `vtc-worker/Dockerfile` for that pattern.

`Dockerfile.dev` is identical to `Dockerfile` except that the `COPY src ./src` line is removed. Instead, `docker-compose.dev.yml` volume-mounts `./vtc-3-worker/src` into `/app/src` at runtime, so code changes are reflected immediately without a rebuild. The model repo clone (or conda install) stays in the image so those expensive layers are still cached.

---

## Step 4. Add your service to Docker Compose

### Development (`docker-compose.dev.yml`)

```yaml
echoservice-vtc-3-worker:
  container_name: echoservice-vtc-3-worker
  build:
    context: ./vtc-3-worker
    dockerfile: Dockerfile.dev
  depends_on:
    - echoservice-redis
  networks:
    - echoservice
    - echoservice-external   # only if the model needs internet (e.g. HuggingFace)
  environment:
    - REDIS_HOST=${REDIS_HOST}
    - REDIS_PORT=${REDIS_PORT}
    - ECHOLALIA_DIR=/app/echolalia
    - DATASETS_DIR=/app/datasets
    - VTC_3_FOLDER=/app/VTC3
    - VTC_3_DEVICE=${VTC_3_DEVICE}
    - PYTHONUNBUFFERED=${PYTHONUNBUFFERED}
  volumes:
    - ${DATASETS_FOLDER}:/app/datasets
    - ${ECHOLALIA_FOLDER}:/app/echolalia
    - ./vtc-3-worker/src:/app/src
```

### Production (`docker-compose.yml`)

Production runs as a Docker Swarm and references pre-built images rather than build contexts:

```yaml
echoswarm-vtc-3-worker:
  image: me/echoswarm-vtc-3:latest
  user: "${UID:-1002}:${GID:-1002}"
  depends_on:
    - echoswarm-redis
  networks:
    - echoswarm
  environment:
    - REDIS_HOST=${REDIS_HOST}
    - REDIS_PORT=${REDIS_PORT}
    - ECHOLALIA_DIR=/app/echolalia
    - DATASETS_DIR=/app/datasets
    - VTC_3_FOLDER=/app/VTC3
    - VTC_3_DEVICE=${VTC_3_DEVICE}
    - PYTHONUNBUFFERED=${PYTHONUNBUFFERED}
    - NVIDIA_VISIBLE_DEVICES=0
    - NVIDIA_DRIVER_CAPABILITIES=compute,utility
  volumes:
    - ${DATASETS_FOLDER}:/app/datasets
    - ${ECHOLALIA_FOLDER}:/app/echolalia
  deploy:
    replicas: 1
    placement:
      constraints:
        - node.labels.gpu == true   # only if GPU is required
```

`PYTHONUNBUFFERED=1` ensures stdout/stderr appear immediately in Docker logs. The `ECHOLALIA_DIR` and `DATASETS_DIR` values above are the recommended container-internal paths.

---

## Step 5. Update the daemon

Open `daemon/src/service/command_handlers.py` and add your model under `handle_run_task`:

```python
elif command.operation == commands.Operation.RUN_VTC_3:
    queue = queues[QueueName.RUN_VTC_3]
```

Also make sure the daemon initializes a `Queue(QueueName.RUN_VTC_3)` and passes it into `get_command_handlers`. Check `daemon/src/service/service.py` to see how the existing queues are wired up.

---

## Step 6. Testing

### Integration tests (fast, no Docker)

Integration tests use `ModelIntegrationTestBase` and `EffortModelTestBase` from the core package. They run entirely in-process with no Redis and no containers.

**Dataset layout.** Integration test datasets follow a three-stage snapshot structure:

```
tests/integration_datasets/flat_dataset/
  stage_0/    # inputs only (what the dataset looks like before the model runs)
  stage_1/    # inputs + pass outputs (after run_model, before postprocess)
  stage_2/    # inputs + final outputs (after postprocess)
```

Model outputs live under `outputs/<task_id>/` inside each snapshot, mirroring the production layout.

**Effort model test:**

```python
# tests/integration/test_effort_model.py
from analysis_service_core.testing.mixins import EffortModelTestBase
from tests.integration.conftest import config_mock, _FLAT_DATASET

class TestVTC3EffortModelFlat(EffortModelTestBase):
    effort_model_cls = VTC3EffortModel
    datasets_dir = _FLAT_DATASET
    expected_forward_passes_json = TESTS / "forward_passes_flat.json"
    config = config_mock
```

`forward_passes_flat.json` declares what igroups, pogroups, ogroups, and effort values you expect for the test dataset. The mixin checks all four.

**Model integration test:**

Create a mock that replaces the subprocess call with file creation:

```python
# tests/integration/vtc_3_mock.py
import shutil
from pathlib import Path
from src.core.vtc_3 import VTC3


class VTC3Mock(VTC3):
    def run_model(self, dataset_dir, output_dir, igroup):
        """Mimick VTC 3's subprocess output without actually running the model."""
        directory = igroup[0]
        converted = dataset_dir / "recordings" / "converted" / "standard"
        vtc_out = output_dir / "raw" / directory.relative_to(converted)
        (vtc_out / "rttm").mkdir(parents=True, exist_ok=True)

        for f in directory.iterdir():
            if f.is_file():
                shutil.copy(f, vtc_out / "rttm" / (f.stem + ".rttm"))
```

Then the test class:

```python
# tests/integration/test_vtc_3_flat.py
from analysis_service_core.testing.mixins import ModelIntegrationTestBase
from analysis_service_core.src.redis.queue import QueueName
from tests.integration.conftest import config_mock, _FLAT_DATASET
from tests.integration.vtc_3_mock import VTC3Mock
from tests.integration.effort_model_mock import VTC3EffortModelMock


class TestVTC3FlatDataset(ModelIntegrationTestBase):
    model_cls = VTC3Mock
    effort_model_cls = VTC3EffortModelMock
    queue_name = QueueName.RUN_VTC_3
    config = config_mock
    datasets_dir = _FLAT_DATASET
```

The mixin automatically runs `test_igroup_pipeline`, `test_full_pass_output_matches`, and `test_full_output_matches` against your snapshots.

### E2E tests (slow, Docker required)

E2E tests use `ModelE2ETestBase`. This spins up a Redis container and your worker container via `testcontainers`, enqueues a real `RunTask`, and waits for a `CompleteTask` to come back. It then asserts output files exist, `metannots.yml` was written, and progress messages were published.

```python
# tests/e2e/test_vtc3_e2e.py
from pathlib import Path
from uuid import UUID
from analysis_service_core.src.redis.commands import Operation
from analysis_service_core.src.redis.queue import QueueName
from analysis_service_core.testing.mixins import ModelE2ETestBase
from src.core.effort_model import VTC3EffortModel

TESTS = Path(__file__).parents[1]
DOCKERFILE = TESTS.parent / "Dockerfile.dev"


class TestVTC3E2E(ModelE2ETestBase):
    queue_name = QueueName.RUN_VTC_3
    operation = Operation.RUN_VTC_3
    dockerfile = DOCKERFILE
    datasets_dir = TESTS / "e2e_datasets"
    echolalia_dir = TESTS / "echolalia_folder"
    extra_volume_mounts = [(TESTS.parent / "src", "/app/src")]
    DATASET_UID = UUID("your-dataset-uuid-here")
    worker_env = {
        "VTC_3_FOLDER": "/app/VTC3",
        "VTC_3_DEVICE": "cpu",
    }
    TEST_IDEMPOTENCY = True
    effort_model_cls = VTC3EffortModel
```

`TEST_IDEMPOTENCY = True` runs the task twice and asserts the output file tree is identical — important for resumable models.

Place a real (small) dataset under `tests/e2e_datasets/<DATASET_UID>/` following the ChildProject structure (`recordings/converted/standard/`). The base class copies it into a temp directory before running.

**Tip:** build up the model incrementally on a cloud VM first. Understand exactly what the subprocess outputs before writing the mocks — the mock must faithfully reproduce the file layout, or the integration tests will pass but the E2E will surprise you.

---

## Step 7. Add GitHub Actions workflows

Each worker has its own PR-checks workflow, and the workers share two reusable workflows.

### 7a. Per-worker PR checks

Create `.github/workflows/vtc-3-pr-checks.yml`:

```yaml
name: VTC 3 Pull Request Checks

on:
- pull_request
- merge_group
- workflow_dispatch

concurrency:
  group: ${{ github.workflow }}-${{ github.head_ref || github.run_id }}
  cancel-in-progress: true

jobs:
  pr-checks:
    uses: ./.github/workflows/pr-checks-reusable.yml
    with:
      working-directory: vtc-3-worker
    secrets: inherit
```

This delegates to the reusable workflow at `.github/workflows/pr-checks-reusable.yml`, which runs linting, formatting, type checks, and integration tests on both Ubuntu and macOS on every PR. You don't need to modify that file.

### 7b. E2E workflow

Worker E2E tests run on `merge_group` and `workflow_dispatch` (not on every PR, since they're slow). Add your worker to the existing `.github/workflows/workers-e2e.yml`:

```yaml
  vtc-3-e2e:
    uses: ./.github/workflows/e2e-reusable.yml
    with:
      working-directory: vtc-3-worker
      dockerfile: vtc-3-worker/Dockerfile.dev
```

The reusable E2E workflow pre-builds the image with layer caching via GitHub Actions cache, then runs `tox -e e2e` inside the working directory. The `testcontainers`-based test in `tests/e2e/` spins up Redis and the worker container itself — no additional Docker Compose needed.

---

## Checklist

- [ ] `QueueName.RUN_VTC_3` and `Operation.RUN_VTC_3` added to core package
- [ ] Core package released and version tag noted
- [ ] Worker subfolder created with `EffortModel`, `ModelPlugin`, CLI entrypoint
- [ ] Core package pinned in `pyproject.toml` at new version
- [ ] `Dockerfile` and `Dockerfile.dev` written
- [ ] Service added to `docker-compose.dev.yml` and `docker-compose.yml`
- [ ] Daemon `command_handlers.py` updated with new operation
- [ ] Integration dataset snapshots (stage_0/1/2) and `forward_passes_*.json` created
- [ ] Integration tests pass (`pytest tests/integration/`)
- [ ] E2E test added and passing (`pytest -m e2e tests/e2e/`)
- [ ] `.github/workflows/vtc-3-pr-checks.yml` created
- [ ] Worker added to `.github/workflows/workers-e2e.yml`