# Diirt Services Module

The service module provides access to command/response type of communication. A good practice is to abstract data communications in a service (for example, obtaining data from a database).

## Examples and Documentation

Here are the [javadocs](http://diirt.org/maven-site/pvmanager-all/datasource-sample/xref/index.html) for examples of implementing services.

Here is the [sourcecode](https://github.com/diirt/diirt/tree/master/pvmanager/service/src/main/java/org/diirt/service) for services.

The [math service]() is a great example of understanding the purpose of services and how to use them.

The [jdbc service](https://github.com/diirt/diirt/tree/master/pvmanager/service-jdbc/src/main/java/org/diirt/service/jdbc) is an example of how to implement a synchronous service.

The [exec service](https://github.com/diirt/diirt/tree/master/pvmanager/service-exec/src/main/java/org/diirt/service/exec) is an example of how to implement an asynchronous service.