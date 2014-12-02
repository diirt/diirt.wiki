# Installation
WebPods is not released yet, but you can install a SNAPSHOT version to try it out. More detailed installation instructions will be available after release.

* Install Glassfish 4.1 (https://glassfish.java.net/) or any other Java application server that has WebSocket support. Note that Glassfish 4.0 has bugs in the WebSocket support that may cause error handling to not behave correctly.
* Download the latest (i.e. bottom of the page) WebPods war SNAPSHOT from: https://oss.sonatype.org/content/repositories/snapshots/org/diirt/web-pods/3.0.0-SNAPSHOT/
* Drop the WebPods war in the auto-deploy directory

You should be able to run the examples. By running the examples, WebPods will deploy the default configuration files in $HOME/.diirt. You can then edit them to configure the server.
