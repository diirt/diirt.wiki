## Selecting extensions (data sources, service, ...)

Adding or removing support for specific sources (channel access, pv access, file system, databases, ...) just means adding or removing a library from the classpath. If using maven, just add or remove the dependency. If you are using another tool, just add or remove the jar from the classpath. If you are re-packaging Control System Studio or WebPODS, just drop in the appropriate jar in the library search path.

At start-up, diirt will locate all the data providers and configure itself. If you have a problem, you can turn on the debugging as show in the [following](https://github.com/diirt/diirt/blob/master/pvmanager/datasource-sample/src/main/java/org/diirt/datasource/sample/log/DataSourceConfigurationLog.java) [examples](https://github.com/diirt/diirt/blob/master/pvmanager/datasource-sample/src/main/java/org/diirt/datasource/sample/log/ServiceConfigurationLog.java). This will tell you what the framework was able to find.

## Creating extensions

If you are creating a new extensions (a data source, a service, a formula function, ...), you have to make sure you follow the ServiceLoader specification. Look at the [Oracle guide](http://docs.oracle.com/javase/tutorial/ext/basics/spi.html) or [javadocs](http://docs.oracle.com/javase/6/docs/api/java/util/ServiceLoader.html) for more information.

If you are using maven, we recommend the use of the [serviceloader-maven-plugin](https://github.com/francisdb/serviceloader-maven-plugin) plugin. It automatically creates the correct files based on the classes in your project. You can look at the [pva support pom](https://github.com/diirt/diirt/blob/master/support/pva/pom.xml) for an example. This makes sure that your extensions are found by the framework.

Note the ServiceLoader does not work in OSGi, and we were not able to get OSGi compliant solutions to make it work. We had to create a simple utility that re-creates the ServiceLoader implementation on top of the OSGi API. Therefore we do not use the ServiceLoader.load directly, but a [wrapper](https://github.com/diirt/diirt/blob/master/util/src/main/java/org/diirt/util/config/ServiceLoaderOSGiWrapper.java). We sincerely hope that in future OSGi will provide better support, in which case we will gladly remove the wrapper.