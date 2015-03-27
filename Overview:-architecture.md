![diirt architecture outline](https://github.com/diirt/diirt.github.io/blob/master/images/wiki/architecture.png)

At the bottom we have the sources of data, divided into the two main categories:
* **Data sources** - Provide access to systems accessible through [publish/subscribe](http://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern). Users can create custom data sources. Out of the box support is provided for EPICS control systems (v3 and v4), file system, local in-memory variables and simulated data suitable for testing.
* **Services** - Provide access to systems accessible through [request/response](http://en.wikipedia.org/wiki/Request%E2%80%93response). Users can create custom services. Out of the box support is provided for databases, command-line execution, EPICS v4 services and ChannelFinder.

The box in the center contains the generic processing elements: they can be applied to different sources of data.
* **vTypes** - A set of self-describing data types that provide data normalization across the different sources.
* **pvmanager** - The real-time engine that manages queuing/aggregation/processing.
* **formula** - A small language that allows real-time calculations.
* **graphene** - A set of drawing routines suitable for real-time data graphs.

The top box corresponds to the different clients of the framework.