# diirt: Data Integration In Real-Time
## Overview
The overall project aims to provide a platform to gather data from multiple sources (control system, web, databases, ...) in real-time, aggregate them, and serve them either through UI or programmatic access. The overall platform is divided into the following main components:
* util - basic Java utilities; stop gaps solutions until better standards arise (e.g. Timestamps before javax.time, primitive collections, ...)
* vtype - set of types that typically contain enough metadata to be used/displayed; normalizes all the data coming from different sources
* datasources (pvmanager) - provides access to publish/subscribe data: connect to a channel and receive updates; handle all issues of real-time data handling, including multi-threading, queuing/caching, background computation, rate throttling, ...
* services (pvmanager) - provides access to command/response services: prepare a request and wait for a reply;
* formula (pvmanager) - provides a small language to put aggregate and do computation on the data
* graphene - a rendering engine suitable for real-time scientific data plotting
* pods - protocol oriented distribution service, allows to rebroadcast the data according to a protocol

## Status of the user documentation
Currently the user documentation is scattered as we are re-organizing all the different projects into one. Most of the documentation is on the maven generated sites:

* http://util.diirt.org/
* http://pvmanager.diirt.org/
* http://graphene.diirt.org/
* http://diirt.org/maven-site/apidocs/

The reference API (Javadocs) are fairly reasonable. Couple of tutorials exist for pvmanager only. No real overview documents (slides for past talks and presentation cover that a bit).

## Overview (Will be used to replace the old content, TEMPORARY)
The overall project aims to provide a platform to gather data from multiple sources (control system, web, databases, ...) in real-time, aggregate them, and serve them either through UI or programmatic access. The overall platform is divided into the following main components:
* **graphene -**
* **javafx -**
* **p2 -**
* **pods -** protocol oriented distribution service, allows to rebroadcast the data according to a protocol
* **pvmanager -** provides access to publish/subscribe data: connect to a channel and receive updates; handle all issues of real-time data handling, including multi-threading, queuing/caching, background computation, rate throttling, ...
* **pvmanager/datasource-formula -** provides a small language to put aggregate and do computation on the data
* **pvmanager/datasource-graphene -** a rendering engine suitable for real-time scientific data plotting
* **pvmanager/datasource-sample -**
* **pvmanager/datasource-vtype -**
* **pvmanager/service -** provides access to command/response services: prepare a request and wait for a reply
* **support -**
* **util -** basic Java utilities; temporary solutions until better standards arise (e.g. Timestamps before javax.time, primitive collections, ...)
* **vtype -** set of types that typically contain enough metadata to be used/displayed; normalizes all the data coming from different sources