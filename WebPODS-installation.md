# Installation
WebPODS is not released yet, but you can install a SNAPSHOT version to try it out. More detailed installation instructions will be available after release.

* Install Glassfish 4.1 (https://glassfish.java.net/) or any other Java application server that has WebSocket support. Note that Glassfish 4.0 has bugs in the WebSocket support that may cause error handling to not behave correctly.
* Download the latest (i.e. bottom of the page) WebPods war SNAPSHOT from: https://oss.sonatype.org/content/repositories/snapshots/org/diirt/web-pods/3.0.0-SNAPSHOT/
* Drop the WebPods war in the auto-deploy directory

You should be able to run the examples. By running the examples, WebPODS will deploy the default configuration files in $HOME/.diirt. You can then edit them to configure the server.

# Configuration

The mapping file located in $DIIRT_HOME/pods/web/mappings.xml contains the logic to map incoming channel names to local channels and formulas. A [default file](https://github.com/diirt/diirt/blob/master/pods/web-pods/src/main/resources/org/diirt/pods/web/mappings.default.xml) is automatically written the first time that the server is run. The default file also contains instructions and examples on how to setup the mapping. For more information see [[diirt Configuration|Diirt Configuration]].