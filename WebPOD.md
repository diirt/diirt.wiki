# WebPODS: a WebSocket gateway

WebPODS is a WebSocket server based on diirt/pvmanager: it allows web tools to receive channel notifications from different datasources (Channel Access, PVAccess, file-system, ...) through standard web protocols. It consists of the following pieces:
* A server: a Java web application that connects to live data and translates the updates to WebSocket messages
* A JavaScript client library: a thin client that allows to subscribe to channels in web pages
* A set of widgets: binds html to the JavaScript client library
* A Java client library: this can be used by diirt/pvmanager to use WebPods as a gateway for wide area network (e.g. CS-Studio outside the control or campus network)

## Relevant specification and documentation
* [[WebPODS protocol specification|WebPods-Protocol-Specification-v1]]
* [[The JSON vType serialization specification|JSON-serialization-for-vTypes-v1]]
* [[The WebPODS widget reference documentation|WebPODS Widgets]]
* [[The JavaScript client library documentation|http://diirt.org/maven-site/pods-all/web-pods/jsdoc/index.html]]
* [[WebPods installation and configuration|WebPods installation]]
