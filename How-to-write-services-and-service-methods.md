The simplest way to learn how to write a service is to look at the examples below.

##How to write a service

Services focus on implementing a ServiceMethod for computation, and providing static information with the XxxDescription classes. When implementing a service, one needs to take the following steps:

1. **Required:** Implement ServiceMethod for the actual work/computation. The method implementation can be synchronous or asynchronous, and is given by creating new classes that extend ServiceMethod.
1. **Optional:** Implement ServiceMethodDescription, for configuring methods with parameters (e.g. queries, service configuration, credentials, ...).
1. **Optional:** Implement Service and ServiceDescription, to attach resources to share between methods. The resources need to be attachable from a ServiceDescription, and stored in the state of a Service.
1. **Required:** Implement ServiceProvider to register the service. A ServiceProvider should be written and registered through the [[extensions|Overview: extensions]], so that all services may be found through the ServiceRegistry. The provider will ultimately instantiate a ServiceDescription and ServiceMethodDescription to gather all static information about the service and its methods (e.g. names, descriptions, ...).


When implementing a service/service method, you should keep in mind null values, required parameters (service method), and shared resources (attach/close with the service).


##Examples
+ **Synchronous implementation** - The [VNumber Math service](https://github.com/diirt/diirt/tree/master/pvmanager/datasource-sample/src/main/java/org/diirt/datasource/sample/services/math) provides a very simple example of a service with a synchronous implementation.
+ **Asynchronous implementation** - The [ChannelFinder service](https://github.com/diirt/diirt/tree/master/support/cf/src/main/java/org/diirt/support/cf/service) is implemented on top of an asynchronous API.
+ **Services with parameters** - Some service methods may be configurable with extra parameters, defined at service creation (e.g. queries, service configuration, credentials, ...). The [Exec service](https://github.com/diirt/diirt/tree/master/pvmanager/service-exec/src/main/java/org/diirt/service/exec) will use a custom parameter for the command-line, and can be used as an example of how to extend the configuration and the service itself.
+ **Services with extra resources** - Some services may need to open resources (e.g. network connection, database connections, memory, files, ...) that need to be closed when the service is no longer used. The [JDBC service](https://github.com/diirt/diirt/tree/master/pvmanager/service-jdbc/src/main/java/org/diirt/service/jdbc) maintains a connection to the database and can be used as an example of how to extend the service to use extra resources.

##Other Resources
+ [Javadocs](http://diirt.org/maven-site/pvmanager-all/datasource-sample/xref/index.html) for service samples
+ [Source Code](https://github.com/diirt/diirt/tree/master/pvmanager/service/src/main/java/org/diirt/service) for the service package
