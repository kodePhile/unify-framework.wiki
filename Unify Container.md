## Overview

The Unify container is a configurable lightweight Java object that provides an environment for Unify components to run. It creates and maintains a pool of component instances that operate together to provide application functionality. It also provides the necessary internal contexts which the components use to interact with one another and with the container itself. Primarily, the container container does is to instantiate components and wire them together. All other functionality that the container provides - like session management, transaction management and cluster management - are made available indirectly by specialized components which themselves are maintained by the container.

The container manages components as singletons or non-singletons depending on how the they are configured. It uses a form lazy component instantiation where components are created and initialized only at the first time they are needed. Single instances of singleton components are created and maintained through out the lifetime of the container. The container manages the termination of such instances at shutdown. Termination of non-singleton instances created by the container is not managed. Like their singleton counterparts, they go through garbage collection when there is no longer any reference to them.

## Container Settings

| Name | Required | Description |
|------|----------|-------------|
| application.code | true | The container application code. All nodes within the same cluster must share the same application code. |
| application.name | true | The container application name. |
| application.boot.component | false | The container application boot component name. A boot component must implement the _com.tcdng.unify.core.application.BootService_ interface. If this property is not set in configuration the container uses the default boot component with name  “default-bootservice”. |
| application.locale | false | The application locale. Use the format \<language code>\[_\<country code>\[_\<variant code>]]. Defaults to the JVM locale if not set. |
| application.timezone | false | The application time zone ID. The ID in full name, for example 'Africa/Lagos', or custom ID such as 'GMT+1:00'. |


