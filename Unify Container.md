## Overview

The Unify container is a configurable lightweight Java object that provides an environment for Unify components to run. It creates and maintains a pool of component instances that operate together to provide application functionality. It also provides the necessary internal contexts which the components use to interact with one another and with the container itself. Primarily, the container container does is to instantiate components and wire them together. All other functionality that the container provides - like session management, transaction management and cluster management - are made available indirectly by specialized components which themselves are maintained by the container.

<img src="images/unifycontainer.png" alt="Unify Container" align="center">

Figure 1: Unify Container

The container manages components as singletons or non-singletons depending on how the they are configured. It uses a form lazy component instantiation where components are created and initialized only at the first time they are needed. Single instances of singleton components are created and maintained through out the lifetime of the container. The container manages the termination of such instances at shutdown. Termination of non-singleton instances created by the container is not managed. Like their singleton counterparts, they go through garbage collection when there is no longer any reference to them.

## Container Settings

| Name | Required | Description |
|------|----------|-------------|
| application.code | true | The container application code. All nodes within the same cluster must share the same application code. |
| application.name | true | The container application name. |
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
