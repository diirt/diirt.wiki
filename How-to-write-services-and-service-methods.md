TODO: Take anything useful from [[Services]] and remove that page

The simplest way to learn how to write a service is to look at the implementation of the [examples](https://github.com/diirt/diirt/tree/master/pvmanager/datasource-sample/src/main/java/org/diirt/datasource/sample/services/math) or the services provided: [JDBCservice](https://github.com/diirt/diirt/tree/master/pvmanager/service-jdbc/src/main/java/org/diirt/service/jdbc), [ExecService](https://github.com/diirt/diirt/tree/master/pvmanager/service-exec/src/main/java/org/diirt/service/exec) and [CFService](https://github.com/diirt/diirt/tree/master/support/cf/src/main/java/org/diirt/support/cf/service). 

You will use the XxxDescription classes to gather all the static information about the service and its method (e.g. names, descriptions, ...). The method implementation can be synchronous or asynchronous, and is given by creating new classes that extend ServiceMethod. A ServiceProvider should written and registered through the [[extensions|Overview: extensions]], so that all services may be found through the ServiceRegistry.

##Types of services
+ **Synchronous implementation** - The [VNumber Math](https://github.com/diirt/diirt/tree/master/pvmanager/datasource-sample/src/main/java/org/diirt/datasource/sample/services/math) provides a very simple example of a service with a synchronous implementation.
+ **Asynchronous implementation** - The [ChannelFinder service](https://github.com/diirt/diirt/tree/master/support/cf/src/main/java/org/diirt/support/cf/service) is implemented on top of an asynchronous API.
+ **Service with parameters** - Some service methods may be configurable with extra parameters, defined at service creation (e.g. queries, service configuration, credentials, ...). The [Exec service](https://github.com/diirt/diirt/tree/master/pvmanager/service-exec/src/main/java/org/diirt/service/exec) will use a custom parameter for the command-line, and can be used as an example of how to extend the configuration and the service itself.
+ **Services with extra resources** - Some services may need to open resources (e.g. network connection, database connections, memory, files, ...) that need to be closed when the service is no longer used. The [JDBC service](https://github.com/diirt/diirt/tree/master/pvmanager/service-jdbc/src/main/java/org/diirt/service/jdbc) maintains a connection to the database and can be used as an example of how to extend the service to use extra resources.

##How to write a service
When implementing a service, one needs to take the following steps:
+ Implement ServiceMethod: code for actual work/computation
+ Implement ServiceProvider: to register the service
+ Instantiate a ServiceDescription
+ Instantiate a ServiceMethodDescription for each ServiceMethod, add this to the ServiceDescription
+ Implement a service: only if there are shared resources between methods

When implementing a service/service method, you should keep in mind null values, required parameters (service method), and shared resources (attach/close with the service).


##Other Resources
+ [Javadocs](http://diirt.org/maven-site/pvmanager-all/datasource-sample/xref/index.html) for service samples
+ [Source Code](https://github.com/diirt/diirt/tree/master/pvmanager/service/src/main/java/org/diirt/service) for the service package
