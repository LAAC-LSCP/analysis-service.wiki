Welcome to the analysis-service wiki!

# Summary
The analysis service is a microservice relating to the Echolalia project. Echolalia is a website, a software as a service of sorts, for what we have been doing in the LAAC team

* Create reproducible datasets with the help of DataLad and ChildProject
* Run data pipelines including (1) machine learning models (2) ChildProject-native data conversions (3) ChildProject-native data transformations

Echolalia was made in collaboration with AtolCD. Naturally, they made the frontend and backend of the web application, and other microservices that use it. Part of their work has also been to manage the datasets, which includes the use of ChildProject and DataLad for version control, data provenance tracking, and data transformations.

The only part of this ecosystem implemented by us is the analysis service. This is the service that actually runs long-running jobs, including (at the time of writing)
* The voice type classifier (VTC) ML model
* The automatic linguistic unit count estimator (ALICE) ML model
* The programmatic ChildProject acoustics pipeline

# Integration of the Analysis Service with Echolalia
Because Echolalia's services and the analysis service run on the same node, they share a filesystem. This is crucial, because the outputs of the analysis service are dropped into a dedicated folder at `$ECHOLALIA_FOLDER/outputs/`, and retrieved accordingly by Echolalia, put into the corresponding dataset at `$DATASETS_FOLDER/dataset_uid/`.

Finally, Echolalia manages the task domain as well. A task in this context encloses a model pass or other data transformation that needs to be run by the analysis service. Task objects in this domain can be updated by the analysis service through a RESTful web API.

A typical event storm would be this:
1. The analysis service daemon requests all tasks. It finds a pending task for VTC and sends a `RunTask` command over the Redis VTC queue. It simultaneously updates through a POST request to the Echolalia endpoint.
2. A VTC worker subscribed to the VTC queue pops the task and starts running. It posts a message to a Redis Publish/Subscribe channel that it has begun running.
3. The daemon picks up this message and then informs Echolalia that the task has been picked up.
4. The VTC worker completed, putting its outputs in the `$ECHOLALIA_FOLDER/outputs/dataset_uid/task_uid/` folder. Once finished it sends a CompleteTask command over the Redis completion Publish/Subscribe channel.
5. The daemon, listening in on the completion channel, pops and handles the command, sending a status update to Echolalia via a POST request.

# The Stack
- Analysis Daemon: a Python-based Daemon that runs continuously, periodically requesting tasks from Echolalia via the web API. Simultaneously, it listens to the Redis queue on another thread, where it forwards task completions/task failure statuses to Echolalia via the web API.
- Redis: a easy-to-use real-time data platform which can be used for a variety of tasks, including as a publish/subscribe message system and a message queue.
- Analysis-service-core: a Python package found [here](https://github.com/LAAC-LSCP/analysis-service-core) that has core utilities useful for quickly integrating your model into this ecosystem.
- Worker: any worker, such as the VTC-worker, which runs in its own Kubernetes pod. These are long running Python packages continuously listening in on the Redis queue.
- Docker: used for containerizing application and deploying/testing a multi-container application (i.e., the analysis service).
- Kubernetes: container orchestrator, which naturally handles allocation of resources and pod failure.

And for development...
- Echolalia mock server: a Flask-based mock server that mocks the real Echolalia API. Allows you to use a mock database to do write E2E tests mixing all the above components.
- Tests: a separate test service for running E2E tests of the whole ecosystem.