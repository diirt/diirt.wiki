TODO: Take anything useful from [[Services]] and remove that page

The simplest way to learn how to write a formula function is to look at the implementation of the [examples](https://github.com/diirt/diirt/tree/master/pvmanager/datasource-sample/src/main/java/org/diirt/datasource/sample/services/math) or the services provided: [JDBCservice](https://github.com/diirt/diirt/tree/master/pvmanager/service-jdbc/src/main/java/org/diirt/service/jdbc), [ExecService](https://github.com/diirt/diirt/tree/master/pvmanager/service-exec/src/main/java/org/diirt/service/exec) and [CFService](https://github.com/diirt/diirt/tree/master/support/cf/src/main/java/org/diirt/support/cf/service). 

Each package provides a service with service methods. Service methods can be *implemented* and *executed* both synchronously or asynchronously. Services should be given a ServiceProvider, so that all services may be found in the ServiceRegistry.

##Types of services
+ [VNumber Math](https://github.com/diirt/diirt/tree/master/pvmanager/datasource-sample/src/main/java/org/diirt/datasource/sample/services/math) - This is an example for a *synchronous service method*. A very simple example.
+ [ChannelFinder](https://github.com/diirt/diirt/tree/master/support/cf/src/main/java/org/diirt/support/cf/service) - This is an example for an *asynchronous service method*. Computation is handled on another thread.
+ [Exec](https://github.com/diirt/diirt/tree/master/pvmanager/service-exec/src/main/java/org/diirt/service/exec) - This service attaches *arguments* for the service execution. Uses command-line parameters, that do not change during execution.
+ [JDBC](https://github.com/diirt/diirt/tree/master/pvmanager/service-jdbc/src/main/java/org/diirt/service/jdbc) - This services uses *resources* (a JDBC data source) to be shared among service methods.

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
