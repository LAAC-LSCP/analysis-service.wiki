# Adding a New Model
Adding a new model into the existing ecosystem is quite simple, but requires some understanding of the moving parts. The parts have been designed with flexibility in mind, so whatever your model, you should be able to integrate it quite easily.

# Model "Contract" with Echolalia and ChildProject
The formal "contract" with the Echolalia side of things is simple:
* Models are defined in Echolalia "analytics types". You choose the model name, e.g., "vtc" there. This name is passed into tasks over the API, so that `task.model_name` corresponds to the name you chose. This name is matched up with the `Model` class inside the [core package](https://github.com/LAAC-LSCP/analysis-service-core)
* Per ATOLs request, models must throw their outputs into the dataset, that is under `$DATASETS_DIR/{dataset_uid}/outputs/{task_uid}/`

## Things You Need Done
The core package takes care of both these tasks. You yourself will have to
1. Add a new `Queue` type in the core package
2. Add a new `Model` in the core package
3. In the core package, merge a `feat` commit to main (and merge the PR created by the GitHub-bot)
4. In the Daemon project, update the core package `poetry add git+https://github.com/LAAC-LSCP/analysis-service-core.git`
5. Inside the Daemon project, in `command_handlers.py`, add your model under `handle_run_task`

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
# Adding Testing
It can be quite tricky to test a machine learning model without a clear strategy. The best strategy is to treat the model as a black box that takes in certain inputs and creates certain outputs.

## Steps
My approach to testing is:
* Understand the model by playing around with it on my own virtual machine (Google Cloud has a free 30-day trial with 300USD credits to go). See if you can start with a simple base image and progressively set up your container to handle the model
* * Install the dependencies
* * Get it working on some dummy audio (there's dummy audio files in e.g., `/tests/dummy_datasets` which I recommend volume mapping)
* * Understand what happens when you call the model. Try changing your PWD and call the model from different places, on nested folders, flat folders etc.
* * Assume the model will not clean up for you if something goes wrong, and that the outputs are not always all there
* With this information you can create your test double. Here's a real example from VTC:
```
# alice_mock.py
class ALICE_Mock(ALICE):
    """
    Test double for ALICE
    """

    def _run_subprocess(self, _: str, alice_dir: Path, file: Path) -> int:
        # Here `output_dir` doubles as the present working directory
        # in the subprocess call, which for ALICE, is where the outputs are
        self._create_outputs(alice_dir, file)

        return 0

    def _create_outputs(self, alice_dir: Path, _: Path) -> None:
        (alice_dir / "ALICE_output.txt").write_text(
            "FileID   phonemes        syllables       words\n"
            "1_1     117     56      36"
        )
        (alice_dir / "ALICE_output_utterances.txt").write_text(
            "/app/ALICE/tmp_data/short/1_1_0000005080_0000015540.wav 15.12   \
7.41    4.77"
        )
        (alice_dir / "diarization_output.rttm").write_text(
            "SPEAKER 1_1 1 0.508 1.046 <NA> <NA> FEM <NA> <NA>"
        )
```
This class mimicks the behaviour of ALICE, which is to create ALICE_output.txt, ALICE_output_utterances.txt, and diarization_output.rttm in the ALICE folder.

At this point you might wonder why I'm using test doubles. Part of it is to separate the problem of managing inputs/outputs from running the model, and the other is development speed. Without test doubles I would get stuck waiting for models to finish running, or trying to make the container work on my local work laptop. More often than not I can get the model to work first-try in E2E testing by doing it this way.

Using the test double is a little more involved, but you can basically copy the code from the existing repos with just a bit of renaming involved.

## E2E Testing
Once you're comfortable that your model will work well, it's time to E2E test. This is where you need to add your model to the in-memory database via the .yml files for the mock server, e.g., `database_1.yml`. What it does is mimick the task waiting on the Echolalia servers. When you run `docker-compose -f docker-compose.test.yml up` to bring up all the test services, the test daemon will get the task from the task server, forward it on Redis, to the new model you made. The model will then actually run on the real dataset(!) The datasets and their associated uids are found under `/tests/dummy_datasets`

```yml
# database_1.yml
tasks:
  - task_uid: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
    model_name: "vtc"
    status_label: "pending"
    user_uid: "d9c30005-ab97-4daa-bc34-c6ffc4caeeac"
    dataset_name: "simple-test-dataset"
    dataset_uid_label: "simple-test-dataset_d34200f0-07dc-48e7-8508-8436c5b20ed6"
    created: "2025-12-18T12:50:45.705711+01:00"
    modified: "2025-12-31T03:01:25.651183+01:00"
    estimated_duration: 15
```

You then need to make sure to add your task id and model name to the E2E test at `/tests/tests/test_task_completions.py` to test if the model runs.

# TODO: remove the timeout from that test

If you changed the `docker-compose.yml` faithfully you will have volume mapped `tests/dummy_datasets` to `/app/dummy_datasets`. This means that as your model puts things into the output folder for the dataset, these changes will be reflected on your file system. This means that when take down your docker containers, the outputs will persist, and they can be inspected in the dummy datasets folder.

This is also a good moment to check for idempotency; run your models to completion, check the datasets folder, run again, check again.

# TODO: (Recommended): Integrating into CI pipeline