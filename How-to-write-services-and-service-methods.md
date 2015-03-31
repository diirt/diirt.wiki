TODO: Take anything useful from [[Services]] and remove that page

The simplest way to learn how to write a formula function is to look at the implementation of the [examples](https://github.com/diirt/diirt/tree/master/pvmanager/datasource-sample/src/main/java/org/diirt/datasource/sample/services/math) or the services provided - [JDBCservice](https://github.com/diirt/diirt/tree/master/pvmanager/service-jdbc/src/main), [ExecService](https://github.com/diirt/diirt/tree/master/pvmanager/service-exec/src/main) and [CFService](https://github.com/diirt/diirt/tree/master/support/cf/src/main/java/org/diirt/support/cf/service).

Each package (e.g. JDBC, Exec, Math, ...) provides a service with an associated set of service methods. Each service method can be *implemented* and *executed* synchronously, asynchronously, or both. A key advantage of services is that both services and service methods are immutable, guaranteeing thread-safety. 

Services should be given a ServiceProvider, so that all services may be found in the ServiceRegistry.

#Implementing a service
When implementing a service, one needs to take the following steps:
+ Implement a Service Method (actual work/processing of the method)
+ Implement a Service Provider
+ Instantiate a service description 
+ Instantiate service method descriptions, and attach them to the service descrpition
+ Implement a Service (only if there are shared resources between methods)



When implementing a service/service method, you should keep in mind required parameters, null values, and shared resources (should be attached to the service, and should be closed by the service).

##Examples
Look at the following implementations as examples:
+ [VNumber Math](https://github.com/diirt/diirt/tree/master/pvmanager/datasource-sample/src/main/java/org/diirt/datasource/sample/services/math): service for arithmetic of VNumbers
+ [JDBC](https://github.com/diirt/diirt/tree/master/pvmanager/service-jdbc/src/main): service for querying a JDBC datasource: implemented synchronously
+ [Exec](https://github.com/diirt/diirt/tree/master/pvmanager/service-exec/src/main): service for executing shell commands: implemented synchronously
+ [ChannelFinder](https://github.com/diirt/diirt/tree/master/support/cf/src/main/java/org/diirt/support/cf/service): service for finding channels: implemented asynchronously

##Other Resources
+ [Javadocs](http://diirt.org/maven-site/pvmanager-all/datasource-sample/xref/index.html) for service samples
+ [Source Code](https://github.com/diirt/diirt/tree/master/pvmanager/service/src/main/java/org/diirt/service) for the service package
