# Future Directions
Here are a number of future directions this work could take. I won't be around to implement them. But maybe this document will be useful to future maintainers of the ELSI software.

I am happy to say that the event-driven architecture we have is clean and flexible at present and seems to have been the right choice. It really has space to grow and mature. Any combination of the below changes can be made without much resistance.

## Developer Experience/DevEx (Low Priority)
I'd argue that the developer experience is a little bit rough right now for this stack. The points I make in "splitting the repo" relate to having a full-fledged platform for the purpose of development and deployment.

Other small improvements, apart from creating a platform and splitting the repo:
- Makefiles or bash scripts for e.g., environment setup, installation, "cleaning" of environment, useful shortcuts
- Bash script for setting up your terminal, e.g., a script that leverages more advanced `tmux` features
- Configuration management. There's sophisticated tools for this, like Puppet, but even a manual setup script or `cloud-init` cloud config script would be a good start.
- Scripts to automatically create the repo structure/boilerplate for additional models

In fact, the experience can also be extended to unifying our work and that of AtolCD.

The holy grail would be some private package that you can install that manages this all for you.

## Splitting the Repo (Low Priority)
Related also to DevEx. At present the analysis service is a monorepo. This has a few downsides:
1. Visual clutter
2. Obfuscated domain boundaries, and risks creating unnecessary coupling in the future
3. Messy CI/CD
4. Difficult versioning
5. All config and documentation thrown together
6. Architecture has not enough "space" to grow or to assert itself clearly

In the spirit of time and common wisdom, it's generally preferred we evolve the architecture slowly and start from something that just works and is as simple as possible. That is what I hoped to achieve, and I think it was a success. But had I been given more time I would split the software as follows:

1. Repos for the models—these would all be rather similar. It's expected more models would be added in the future, therefore we should have a [template repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository) for models.
2. A single "platform" repository—this would contain the actions for the actual deployment. Merging to main in model repositories would create PRs to this platform repository. This would run E2E tests. One could split further by having E2E tests into their own repository, but for simplicity I would just keep them in the platform repository.
3. The core repository, which we know already exists.
4. The repository for the service daemon.

The actions I would structure like this:
- Merging to main on analysis-service-core would not force-trigger PRs. If you update core, you would manually update the dependency in the daemon and/or models. The reasoning is that you can't just update the core dependency blindly; oftentimes code needs to be changed along with the udpate.
- I would add some general integration tests to the model repos and run them for every PR. At present models are only tested in the E2E test suite.
- Merge to main in model and daemon repos (presumably after passing CI tests) would (1) update associated images on image registry and (2) trigger a PR to the platform repository to use the updated images
- Merging to main on platform would do an automated deployment

But how would that work? Currently we just have a docker-compose file with the associated images, and it's manually edited. With this alternative setup I suggest you change a deployment configuration file with the models and their associated images, and run a deployment script that generates the associated docker-compose file. Now everything is automated.

But this brings forth a serious problem. Developers won't have docker-compose files. It's standard practice—and it was done like this at my old job—to create a command line tool that reads the deployment configuration file. This means we have one more repository for a CLI tool that reads the deployment configuration and can spin up all the containers for you. This also lessens the requirement to understand Docker deeply. But this kind of tool should always just be a thin wrapper around compose... It generates the compose file, spins up containers. Up, down. Nothing more.

This is a lot of work. It's standard, but we shouldn't cargo cult our way to something that's too complex for a small lab. So I leave it up to you.

## Changing the Orchestrator/Going Distributed (Low Priority)
I actually leave this here to advise against picking anything other than Docker Swarm if we stay on-prem. Let's say you went with the de-facto standard Kubernetes. You would almost certainly need a dedicated SRE just to manage a cluster running on it. But if you used a cloud, like AWS, you often have high-level abstractions like ECS and EKS, that make working with such technologies rather easy—indeed, Kubernetes as a Service is a real thing!

On a side-note, Docker Swarm is not ideal. It has very limited awareness of resources. I've noticed this trying to get it to allocate GPU memory and compute. When you have many more models than cores you might want to make the switch. I find it a bit clunky to work with alongside docker compose on a single machine, so much so that I got 2 development VMs for each use case. It is very limited, but at the same time our ML requirements are also not very complex. Time will tell if we need to switch.

Anyway, if you wanted to go distributed, for a software like this, you would almost certainly want to use a cloud—without exaggeration, it'd be like renting a car versus building one from scratch.

Note that, as a general rule, going distributed creates many new challenges. It should only be done if it's necessary. For some of these challenges, see the next section.

## Improving Reliability (Low Priority)
I have done very little to ensure high reliability. The Redis queues are as simple as they can be. If a service goes down, or a packet goes missing, or Redis itself goes down, then messages get lost and things will break a little. Since we're on a single machine, this is very unlikely to happen, and simple is always better in the beginning. But when you want to go distributed, timeouts will happen, outages will happen, packages will get lost and so on and so forth.

You would want something a little better than Redis, a proper message broker like RabbitMQ is a good and easy choice. It gives us acknowledgements, durability guarantees and better visibility.

To better explore this problem I recommend starting with the chapter on event driven architecture in Fundamentals of Software Architecture (the O'Reilly bird book).

## More Observability (Low Priority)
More logs, more metrics. Throw in alerts too, which we don't have. Maybe have Nginx serve the dashboards so you don't have to SSH/SSH tunnel into the production machine each time you want to see them.

Also looking at failure rate, average time to finish a task, task throughput—all of this can be very informative.

## Task Cancellation (Medium Priority)
This is quite a big one. It's fairly easy to implement, maybe a week of work to do it well. The main concern, however, is having the cost model in place, because you want to reimburse the task—the amount depends on how much effort the model runner has already expended.

## Multiple Replicas (Low Priority)
Relates to improving reliability. There is an idea on this in [#24](https://github.com/LAAC-LSCP/analysis-service/issues/24) with an idea to let Redis handle distributed bookkeeping, like heartbeats and whatnot—of course this is just one idea. Needless to say, with such bookkeeping in place it is possible to have several replicas of services running at the same time.

This lets us significantly improve orchestration. Note that this isn't a 100% guarantee that they won't step on each other's toes, and from what I know about distributed systems, it's impossible under most circumstances to have such a guarantee. However, with idempotency—which our models have AND we have tests for this!—this is not such a big problem. Needless to say, there's a lot of complexity that comes with this bookkeeping. Maybe it can be hidden away inside the core package. Still, I doubt it's an easy feature to implement.

On a more abstract note about idempotency, it's what allows our system to have eventual consistency. And we can in fact achieve the trio of (eventual) consistency, availability and partition tolerance in this way—essentially a practical "AP" system.

## REST API in Daemon (Relates to Cost)
This one is a little controversial, especially with all the work that has been done getting a dedicated REST API on the ELSI site.

There's three ways to go about giving new tasks to the daemon, for instance:
- Use a message broker and throw a queue between the daemon and ELSI backend
- Put a REST API in front of the daemon (less decoupled, and if daemon crashes this gets lost, but nice with the cost model)
- A hybrid solution, possibly including what we already have

It is often preferable to push events instantaneously than to have to ask for them ~every minute. This is certainly the case if information should be available immediately. It is also cleaner than coding this multi-threaded looping code, certainly easier to test.

One strong use case for setting up this architectural change is getting costs, particularly well-suited for the HTTP solution. The notion of "cost" belongs to the ELSI subdomain. The notion of cost, however, builds on the notion of "model effort", which is a shared notion across model subdomains—that is to say, VTC "knows" this concept of effort for itself and carries all the application logic. The cost of a task is probably just `remaining_effort * some_constant + another_constant` for a task (that is, just a function of the remaining effort), which the daemon can help us calculate. So for the event storm:

- A user goes on the webpage
- Info is fetched via HTTP from the ELSI backend
- ELSI backend asks Daemon for effort of task (either use queue or HTTP)
- Daemon asks model for effort of task by putting a `GetEffort` command on a Redis effort queue for that specific model. This gets you e.g., total effort for task, effort completed, total progress (fraction of the previous two)
- A model service listening in on the queue picks up the the message, notes the task id and finds the folder, and calculates
(question: why queuess when a simple pubsub seems simpler? answer: if you used a pubsub, you'd have potentially several models subscribed. They all pick up the message. Now only one of them **should** report back, right? But if the task hasn't yet started, you don't have any way of knowing "who should report". Task id hasn't been picked up yet, for instance)
- Effort of task is returned to the daemon (queue)
- Daemon sends effort back to ELSI backend (queue or HTTP)
- ELSI backend calculates cost from effort and completes request

Now a hybrid solution is also possible. Give the daemon a REST API for getting effort, and keep the polling for stuff that doesn't need to be handled instantaneously/on the fly (such as the daemon getting new tasks). It is quite nice.

## Spawn Containers (Low Priority)
Later we might want to add auto-scaling. But we need to change the logic employed by the daemon slightly, to automatically spin up the ML containers. This is a bit more complex in terms of bookkeeping and handling and detecting container failure, which is why I started with the much simpler model of containers grabbing jobs off of queues. I think we should only consider this option if we have a lot of active jobs/users, or if we have a few but very impatient users.

One intriguing idea is that we could distribute the task over several containers which each run on parts of the dataset—this way a whole dataset could be processed in a matter of minutes, depending on the scale of the cluster. Again, this adds a ton of complexity, so only do this if it's a requirement.

## Rewrite Model Scripts (Medium Priority)
There is an issue at https://github.com/LAAC-LSCP/analysis-service/issues/91 on the problem. Essentially, some model scripts are limiting our ability to report progress, resume tasks, and calculate costs at the right level of granularity.

## Bring back the Echolalia Outputs Folder (Low Priority)
See https://github.com/LAAC-LSCP/analysis-service/issues/55

It's a small change for the service, but a bigger one for the ELSI side of things. But it could maybe simplify their code, I'm guessing.

## Benchmarking (Medium to High Priority)
It is discussed in [this issue](https://github.com/LAAC-LSCP/analysis-service/issues/111). Suffice it to say, it's easy to get started, but the topic of benchmarking is vast, and a lot of work could be done in this domain. I would say that there are very strong research motivations to include benchmarking.