![diirt architecture outline](https://github.com/diirt/diirt.github.io/blob/master/images/wiki/architecture.png)

At the bottom we have the sources of data, divided into the two main categories:
* [Publish/subscribe](http://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) - Data sources provide access to this type of data. Users can create custom data sources. Out of the box support is provided for EPICS control systems (v3 and v4), file system, local in-memory variables and simulated data suitable for testing.
* [Request/response](http://en.wikipedia.org/wiki/Request%E2%80%93response) - Services provide access to this type of communication. Users can create custom services. Out of the box support is provided for databases, command-line execution, EPICS v4 services and ChannelFinder.

