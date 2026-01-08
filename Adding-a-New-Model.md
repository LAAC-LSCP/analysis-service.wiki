# Adding a New Model
Adding a new model into the existing ecosystem is relatively simple, but requires some understanding of the moving parts. The parts have been designed with flexibility in mind, so whatever your model, you should be able to integrate it quite easily.

# TODO: Model "Contract" with Echolalia and ChildProject
The formal "contract" with the Echolalia, in the sense of design-by-contract programming, requires us to follow ChildProject closely.

TODO: Mention there'll be helpers for this in the core package.

# Example: Adding VTC 3.0
Let's say we created a hypothetical new VTC 3.0 and wish to integrate it into the existing ecosystem.

## Step 1. Add a subpackage
The first step is to add a subfolder to the project. In the root of the project, you should add a subfolder for this package, say `/vtc-3`. At this point you can use any package manager, from a `requirements.txt` to Conda to `poetry` to `uv`. Using `poetry` is highly recommended in this case as it has been used for the existing pre-packages, and therefore much of the existing code can be translated directly to new services.

## Step 2. Add your code
Add a `src` folder with your source code.

It is **extremely highly** recommended to install the [core package](https://github.com/LAAC-LSCP/analysis-service-core) to make your model. We opted for a plugin architecture that hides all the details of the message queue and file movement. For Poetry, simply use `poetry add git@github.com:LAAC-LSCP/analysis-service.git`. It is recommended you install and use `click` as well.

A typical entrypoint using the core package might look like this

```python
# src/cli
import os
from pathlib import Path

import click
from analysis_service_core.src.config import Config, EnvVar
from analysis_service_core.src.redis.channels import ChannelName

from src.core.vtc_3 import VTC_3


@click.command()
def run_vtc_3():
    """
    Run VTC 3.0 worker.
    """
    env_vars = {
        EnvVar(key="CONDA_ACTIVATE_FILE", type=Path),
        EnvVar(key="CONDA_ENV_NAME", type=str),
        EnvVar(key="USE_GPU", type=bool),
    }

    vtc_3 = VTC_3(
        subscribe_to_channel=ChannelName.RUN_VTC_3,
        env_vars=env_vars,
        skip_moving_files=False,
    )

    vtc_3.run()

    return


if __name__ == "__main__":
    run_vtc_3()
```

The `vtc_3` model here subscribes to the `RUN_VTC_3` channel (this is just a `str`). The environment variables are passed into the model and available under `vtc_3.config` using the `Config.get(env_name)` routine. The initializer of the VTC 3 model immediately checks if the config variables are present and are parsable under the given type definition (e.g., `str` or `Path` and so on). The `skip_moving_files` argument allows you to skip moving the files in `vtc_3. If you specify it as `false`, you are required to set `vtc_3.model_output_folder`, which is the location of where the model outputs its files for a given task, e.g., a temporary folder.

For the sake of argument, an implementation could look like this:
```python
# src/core/vtc_3
from pathlib import Path
from typing import Set

from analysis_service_core.src.model import ModelPlugin

from src.core.file_formats import RecordingFormats


class VTC_3(ModelPlugin):
    model_output_folder: Path = Path("/my_temp_outputs")

    def run_model(self, dataset_dir: Path, output_dir: Path) -> None:
        recordings_dir = dataset_dir / "recordings" / "converted"   # In line with ChildProject structure
        use_gpu = self.config.get("USE_GPU")

        if not recordings_dir.exists():
            raise ValueError(
                f"Recordings directory at '{recordings_dir}' does not exist"
            )

        audio_files = self._get_audio_files(recordings_dir)

        for file in audio_files:
            self._run_vtc_3_on_audio_file(file, use_gpu)    # A routine that outputs into the `model_output_folder`. Likely calls a subprocess

        return
```

For completion I include the `ModelPlugin` interface class:
```python
class ModelPlugin(ABC):
    def __init__(
        self,
        subscribe_to_channel: ChannelName,
        env_vars: Set[EnvVar],
        skip_moving_files: bool = False,
    ):
        self._validate(skip_moving_files)

        ... # Set some private attributes

    ...

    def run(self) -> None:
        for message in self._pubsub.listen():
            data = self._pubsub.get_data_from_message(message)

            run_task = RunTask.from_dict(dict_repr=data)

            dataset_dir = self._get_dataset_dir(run_task)
            output_dir = self._get_output_dir(run_task)

            if not (dataset_dir).exists():
                raise ValueError(
                    f"Dataset '{run_task.dataset_uid_label}' not found in \
'{self._config.get("DATASETS_DIR")}'"
                )

            try:
                self.run_model(dataset_dir, output_dir)

                if not self._skip_moving_files:
                    self._move_files(run_task)

                print("Model ran successfully. Publishing to redis...")
                self._pubsub.publish(
                    ChannelName.COMPLETE_TASK, CompleteTask(task_id=run_task.task_id)
                )
            except Exception as e:
                print(f"Problem running model for task {str(message)}: {str(e)}")

    @property
    def config(self) -> Config:
        return self._config

    @property
    def model_output_folder(self) -> Path | None:
        return None

    @abstractmethod
    def run_model(self, dataset_dir: Path, output_dir: Path) -> None:
        return NotImplemented
```

## Step 3. Add a DockerFile
In the [overview](https://github.com/LAAC-LSCP/analysis-service/wiki/Overview) we noted that models are run in Docker, in a containerized environment. Such a container is defined by its DockerFile. For example, the current VTC model has a DockerFile that's a good example:

```DockerFile
FROM continuumio/miniconda3:latest AS conda-builder       # Use multi-stage for lighter images. This stage sets up Conda packages
COPY vtc/voice-type-classifier ./voice-type-classifier/   # Copy the VTC folder into /voice-type-classifier/
RUN cd ./voice-type-classifier && \                       # cd into said folder and create the conda environment
    conda env create -f vtc.yml

FROM python:3.13-slim AS poetry-builder                   # Use multi-stage builder for package installation with poetry
WORKDIR /app                                              # All next steps are relative to the /app/ folder inside the container

COPY pyproject.toml poetry.lock ./                        # Copy packaging metadata into /app/

ENV POETRY_VIRTUALENVS_IN_PROJECT=true                    # Make sure the .venv folder is created inside /app/ (see below)

RUN pip install --upgrade pip && \                        # Upgrade pip, install poetry, lightly install packages
    pip install --no-cache-dir poetry && \
    poetry install --without dev --no-root

FROM python:3.13-slim AS runtime                          # The actual container runtime; what will be running when we spin it up
WORKDIR /app                                              # All next steps are relative to the /app/ folder inside the container

RUN apt-get update && \                                   # Install sox because VTC requires it. Remove cached package lists clutter
    apt-get install -y sox && \
    rm -rf /var/lib/apt/lists/*

ENV VIRTUAL_ENV=/app/.venv \                              # Poetry virtual env folder
    PATH="/app/.venv/bin:$PATH"                           # Add binaries to PATH for environment-specific discovery of Python executable

COPY --from=poetry-builder ${VIRTUAL_ENV} ${VIRTUAL_ENV}  # Copy this stuff from the poetry builder into final image
COPY --from=conda-builder /opt/conda /opt/conda           # Copy this stuff from conda builder into final image
COPY src ./src                                            # Copy source code into /app/
COPY vtc ./vtc                                            # Copy VTC submodule into /app/

ENTRYPOINT ["python"]                                     # This combination of entrypoint and cmd will execute as "python -m src.cli"
CMD ["-m", "src.cli"]
```

In the case of the original VTC, when the container is spun up and the entrypoint is called above, it continuously listens on Redis for requests to run VTC. When it runs VTC, it runs a subprocess (per file) that actually runs the model. Specifically, the code for that–somewhere inside the `VTC(ModelPlugin)` class–looks like this:

```python
...
bash_script = f"""
source {self.config.get("CONDA_ACTIVATE_FILE")}
conda activate {self.config.get("CONDA_ENV_NAME")}
{str(executable)} {str(file)} --device=gpu
"""
...
result = subprocess.run(
    ["bash", "-c", bash_script], cwd=output_dir, capture_output=True, text=True
)
```

# Step 4. Add your Service to the `Docker-Compose.yml`
`docker compose` lets us set up multi-container applications. Now that you want to add your ML model, you need to reference your container in `docker-compose.yml`. An example for the original VTC would be:

```yml
  echoservice-vtc-worker:
    container_name: echoservice-vtc-worker  # Change the name of the container
    build:
      context: ./vtc-worker                 # Change the context to e.g., /vtc-3 folder
      dockerfile: Dockerfile
      network: host                         # I added host here because conda installation requires host network access
    depends_on:
      - echoservice-redis                   # Naturally must wait for redis to be up and running
    networks:
      - echoservice                         # The firewalled echoservice network. No need to connect to the internet
    environment:
      - REDIS_HOST=echoservice-redis
      - REDIS_PORT=6379
      - ECHOLALIA_DIR=/app/echolalia
      - DATASETS_DIR=/app/datasets
      - CONDA_ENV_NAME=pyannote
      - CONDA_ACTIVATE_FILE=/opt/conda/bin/activate
      - PYTHONUNBUFFERED=1
    volumes:
      - /absolute/path/to/echolalia_folder:/app/echolalia
      - /path/to/datasets:/app/datasets
```
The `REDIS_HOST` and `REDIS_PORT` variables are defaults, and the core package will send a warning if they are not set. The `ECHOLALIA_DIR` and `DATASETS_DIR` are required. The values here are recommended.

The `CONDA_ENV_NAME` and `CONDA_ACTIVATE_FILE` have more to do with the fact that the original VTC repository uses Conda as its package manager. `PYTHONUNBUFFERED=1` makes sure `stdout and `stderr` are unbuffered and will appear in the Docker logs.

The volume mappings are Docker's way of connecting the container-internal file system with the host's file system. Thus the two config files are kept in sync in real-time, and likewise for the datasets folder. For the Echolalia folder this is important, because we need the /outputs/ subdirectory to be updated in both container and host. The datasets folder is included because dataset changes need to be available across both host and container.

# TODO: Updating Kubernetes cluster to use your model
# TODO: (Recommended): Adding Testing
# TODO: (Recommended): Integrating into CI pipeline