## Overview

The Unify container is a configurable lightweight Java object that provides an environment for Unify components to run. It creates and maintains a pool of component instances that operate together to provide application functionality. It also provides the necessary internal contexts which the components use to interact with one another and with the container itself. Primarily, the container container does is to instantiate components and wire them together. All other functionality that the container provides - like session management, transaction management and cluster management - are made available indirectly by specialized components which themselves are maintained by the container.

<img src="images/unifycontainer.png" alt="Unify Container" align="center">

Figure 1: Unify Container

The container manages components as singletons or non-singletons depending on how the they are configured. It uses a form lazy component instantiation where components are created and initialized only at the first time they are needed. Single instances of singleton components are created and maintained through out the lifetime of the container. The container manages the termination of such instances at shutdown. Termination of non-singleton instances created by the container is not managed. Like their singleton counterparts, they go through garbage collection when there is no longer any reference to them.

## Container Startup

To startup a _UnifyContainer_ you create a new instance with using the zero-argument constructor then you invoke its _startup()_ passing two arguments - a _UnifyContainerEnvironment_ object and a _UnifyContainerConfig_ object.

The _UnifyContainerEnvironment_ object holds a _TypeRepository_ and the container’s working path. A _TypeRepository_ contains information on component types that are available to the container; these are types that can be loaded from the JVM’s class path. Type repositories can be constructed using the _TypeUtils.getTypeRepositoryFromClasspath()_ or _WebTypeUtils.getTypeRepositoryFromServletContext()_ static methods. The methods scan for type information in the entire JVM class path and/or servlet context paths for classes annotated with the _@Component annotation_. The working path is the system path that contains all folders and files specific to a container. It must contain at least one folder – the ‘conf’ folder- which in turn must contain the container’s configuration file – ‘unify.xml’.

```
-workingFolder
  &#195;&#196;conf
  |
```

## Container Settings

| Name | Required | Description |
|------|----------|-------------|
| application.code | true | The container application code. All nodes within the same cluster must share the same application code. |
| application.name | true | The container application name. |
| application.banner | false | The application banner text resource. Defaults to 'banner/banner.txt'. |
| application.toconsole | false | Indicates if the container should put information in console. Defaults to 'true'. |
| application.boot.component | false | The container application boot component name. A boot component must implement the _BootService_ interface. If this property is not set in configuration the container uses the default boot component with name  “default-bootservice”. |
| application.locale | false | The application locale. Use the format \<language code>\[_\<country code>\[_\<variant code>]]. Defaults to the JVM locale if not set. |
| application.timezone | false | The application time zone ID. The ID in full name, for example 'Africa/Lagos', or custom ID such as 'GMT+1:00'. |
| application.messages.base | false | A list of base names for the property files backing the container’s application message resource bundles. |
| application.interfaces |false | A list of the names the container’s application interface components. All components in this list must implement the _UnifyContainerInterface_ component interface. |
| application.command.interface.enabled | false | This property determines if the container’s command interface is enabled. It is a boolean property and defaults to 'false' |
| application.layout | false | A list of application layout class names. Names should be ordered by preference as the container would search for layout related components, references and templates using this list. |
| application.customization | false | A list of application customization extension names. Names should be ordered by preference as the container would search for customization components using this list. |
| application.logger.pattern | false | The logging pattern to be used by container for logging messages. |
| application.logger.level | false | The container’s logging level which can be in {OFF, FATAL, ERROR, WARN, INFO, DEBUG, TRACE, ALL}. |
| application.logger.toconsole | false | A boolean property that indicates if the the container should log messages to the system console or not. Defaults to 'false' |
| application.logger.tofile | false | A boolean property for enabling or disabling the logging of messages to a file by the container. Defaults to 'false' |
| application.logger.filename | false | The file name to log messages to if logging to file is enabled. |
| application.logger.filemaxsize | false | The maximum file size in bytes for a log file if logging to file is enabled. Size suffixes “KB”, “MB” and “GB” are allowed. Defaults to '1MB'. |
| application.logger.filemaxbackup | false | The maximum number of backup file to keep if logging to file is enabled. Defaults to 3. |
| application.query.limit | false | The application limit to records fetchable from database if application query limit is enabled. Defaults to 10000. |
| application.session.timeout | false | User session timeout in seconds. Defaults to 600. |
| application.web.home | false | The application home page controller. Defaults to '/home'. |
| application.web.common | false | The application common utilities page controller. Defaults to '/commonutilities'. |
| application.web.stylesheet | false | List of additional application style sheets. |
| application.web.script | false | List of additional application scripts. |
| application.web.remote.viewing | false | Indicates if application can be viewed remotely. Defaults to 'false'. |
| application.web.remote.viewers | false | A list of the URLs of permitted remote viewers. |
