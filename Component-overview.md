# Component overview
The overall platform is divided into multiple sub-projects and components. Here we go through them based on the repository layout.

* **graphene** - a rendering engine suitable for real-time scientific data plotting
* **javafx** - user interface elements and complete tools based on all other projects
* **p2** - tools to help integrate diirt with OSGi/Eclipse RCP tools, such as Control System Studio
* **pods** - protocol oriented distribution service, allows to rebroadcast the data according to a protocol
* **pvmanager** - groups all the elements that create the real-time processing pipeline
* **pvmanager/datasources-xxx** - provides access to publish/subscribe data: connect to a channel and receive updates; handle all issues of real-time data handling, including multi-threading, queuing/caching, background computation, rate throttling, ... It also provides access to common sources (file, local memory, simulated data, system data)
* **pvmanager/datasource-formula** - provides a small language to aggregate and manipulate data
* **pvmanager/services-xxx** - provides access to command/response services: prepare a request and wait for a reply. It also provides access to common sources (databases, command-line execution)
* **support** - connect to sources of data that are not part of diirt
* **support/ca** - connection to Channel Access (EPICS v3)
* **support/pva** - connection to PVAccess (EPICS v4)
* **support/cf** - connection to ChannelFinder
* **util** - basic Java utilities; stop gaps solutions until better standards arise (e.g. Timestamps before javax.time, primitive collections, ...)
* **vtype** - set of types that typically contain enough metadata to be used/displayed; normalizes all the data coming from different sources
