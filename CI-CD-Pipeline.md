# Introduction
We have a continuous integration/continuous delivery (CI/CD) pipeline set up for the Daemon. Pushing pull requests will check
* Formatting, linting, typechecks, commitlint and other basic checks
* Testing at the sub-project level
* E2E tests
* * And in turn whether the containers actually start up successfully (else they wouldn't pass)
* * And whether models are working when running in a production-like environment
Merging to main often creates a new PR (if the latest change is a feature commit) by the github-actions bot which will update the tag, although in our case little is done with the tag in the end. It's mostly for the purpose of bookkeeping.

However, merging to main also spawns another action which delivers the changes to the cluster. A rolling upgrade is then delivered by Docker Swarm, automatically.

# TODO: CI Implementation Details

# TODO: CD Implementation Details