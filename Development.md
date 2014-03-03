# Information for committers

## Development and release cycle
The main source repositories for epics-util/pvmanager/graphene will stay on SourceForge until May. At that point they will migrate into a single github repository, with 3 main subdirectories.

## Testing tools
The main goal is to be able to test the whole framework automatically. The side goal is to make sure that the tools in pvmanager-sample are enough for interactive debugging. You are encouraged to:
* Write unit tests
* Use the integration test framework in pvmanager-integration
* For interactive testing, use the sample applications for testing (i.e. not CS-Studio), like the MockFormulaProbe
Please, help us work toward those goals.

## CS-Studio integration
There is an automated task that integrates the changes in the diirt repositories and moves them to the [CS-Studio integration repository](https://github.com/diirt/cs-studio-integration), which is a fork of the main CS-Studio repository. When a new version of diirt is released, that repository is merged to the main CS-Studio repository.

You can get a new built and integrated version of CS-Studio from the output of the [Jenkins build](https://openepics.ci.cloudbees.com/job/CS-Studio%20-%20diirt%20dev%20version/)
