All configuration files are hosted in DIIRT_HOME, which is a directory defined by:
* The Java property **diirt.home** if set. It can either be set when creating the JVM using -D or programmatically using `System.setProperty`. When set programmatically, one must make sure that it is set before any diirt library is initialized: the property is only read once and then cached
* The environment variable **DIIRT_HOME** if set
* The default **$USER_HOME/.diirt**

If configuration files are not present, a default configuration file will be placed in the appropriate place. The instructions on how to configure are directly in the configuration file. The recommended way to configure is then: start the application, activate the elements you are interested in (data sources, services, ...), see if the default works for you. If it doesn't, go in DIIRT_HOME, look for the configuration files and modify them.

Here are the location/instruction/default for all configuration files:
* DIIRT_HOME/datasources/datasources.xml
* DIIRT_HOME/datasources/file
* DIIRT_HOME/datasources/file
* DIIRT_HOME/services
* [DIIRT_HOME/pods/web/mappings.xml](https://github.com/diirt/diirt/blob/master/pods/web-pods/src/main/resources/org/diirt/pods/web/mappings.default.xml)