TODO: Take anything useful from [[Services]] and remove that page


## What is a service
In the diirt framework, a service allows to retrieve the result of function calls that may result in access to external processes/protocol/databases/network resources/etc. This allows to write complex generic client that access those resources: for example, one institution may write an application that uses the list of operators on shift as accessed from their particular database scheme; another institution may use the same application just by changing the named service used to retrieve the list, adapting it to their database schema or using something else entirely.

A **service** is defined as a collection of **service methods**. Each **service method** represents a function call: it has one or more **named parameters** and it has on or more **named result**. Something like:

    List<ServiceMethod> serviceMethods = service.getMethods();
    ...
    Map<String, Object> arguments = ...
    Map<String, Object> results = serviceMethod.call(arguments);

Each object is self-descriptive: it has a name and a description with enough information to understand how to use it (naturally, it is up to the service provider to actually fill in those fields with appropriate information - the framework can only guarantee that they exist).

Service methods can either be called synchronously (wait for the result) or asynchronously (callback when the service is done). Asynchronous execution is usually preferred, especially in user interfaces.

Examples of what can be accessed through a service:
* command line: the arguments are the command line parameters; the result is the output appropriately parsed
* database: the arguments are the parameters of the query; the result is the table
* web services: the arguments are the parameters passed to the service; the result is the result of the call
* RPC calls (CORBA, RMI, ...): the arguments are the parameters of the call; the result is the return value

As of now, services do **not** support:
* execution cancellation - Once the service method is called, it cannot be interrupted. Most implementations would not have the ability to actually cancel the call.
* incremental results - The result is an all or nothing at the end. It cannot be given incrementally. Most implementations would not have the ability to provide this.
