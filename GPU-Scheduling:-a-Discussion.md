# Introduction

GPU scheduling in ML is tricky. In CPU scheduling, the OS kernel handles the problem of virtualization, isolation and concurrency for us. GPU memory is shared across processes, and by default resources are not limited by the ML framework requesting it.

So for GPU scheduling, I have decided to keep things simple. Docker Swarm is our orchestrator. **It does nothing more than assign a single GPU to a specific container at a time**. We could, in theory, assign more if we know that the requested VRAM is small, and if there is ever a need to improved parallelization, that should be the first course of action.

In the end there are limitations, in particular relating to fair scheduling. Let's say only one task is in queue–say for running inference with VTC–and no other tasks are actively being processed. In this case it might be reasonable to allocate a large chunk of the GPU pool to the VTC worker, but it will only receive one or however many you configured for VTC workers specifically.

## Possible Alternatives
I provide a few alternatives or future directions for this problem.
### Using a Bigger and Badder Orchestrator
GPU scheduling and allocation could be handled by an orchestrator like Kubernetes (k8s). But in our situation, we have decided not to host it on a cloud provider SaaS platform, and we cannot easily self-host a k8s cluster since this is complex task, and might require something of a site reliability engineer (SRE) to manage the job in the long run–there's a reason this kind of thing is rarely done on-site. The fact that we are using only a single machine does make it seem doable, though, but I make no promises.

If you did go down this route, you would have to change the architecture slightly–though not in a way that's very difficult to pull off. Instead of long-running worker pods, you want short-lived ones dynamically spun up when a task is requested (via the orchestrator API called from within the daemon). Then the orchestrator assigns the resources and spins up the pod.

### Making your own Allocator
The GPU pool can also be assigned programmatically, but this means hand-rolling an allocator, probably included in the daemon package and using Redis to hand out semaphores. You must think about consistency, atomicity, even in the face of failure. Hard to do. You also need to think about keeping workers pending if no GPU is available, and fair allocation.

### Splitting Tasks
A way to work around the issue is not to change anything in terms of allocation, but to make tasks smaller, and to create more replicas. So instead of 3 replicas for VTC, say, to handle ~10-hour jobs, each over one dataset, you can have 30 replicas each doing ~1-hour, 10 for each dataset, splitting the large tasks into 10 smaller ones. We do not have 30 GPUs available, of course, but Docker Swarm keeps replicas pending until more GPUs become available. Now you could have, say, 10 concurrently running VTC workers, each using 1 GPU. This solves the parallelism problem satisfactorily.

I like this idea. Splitting of tasks into subtasks, however, has some serious downsides:
* Keeping track of sub-jobs related to a larger job
* The problem of how to split tasks up into sub-tasks. We have thought about per-file splitting, but this would be a problem for any model that has a long startup time (e.g., large model), and runs over numerous files (e.g., chunkified audio files). W2V2 is an example.
* Either you'll be forced into...
* * coupling dataset information (such as which files are in a dataset) with the Daemon and the Redis store, to communicate this to the workers, and also keeping track of which workers are processing which files (in case one of them goes down)
* * or if that's not the way you want to go, probably forcing models to compare their input with what has already been output to only work on un-handled files (but this "design by contract" cannot be explicitly enforced via interfaces or such... Maybe this behavior can be tested in the core package testing framework at best. It's easy for someone to forget to do this for future models)