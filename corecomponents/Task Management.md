## Task Management

A task is a unit of programming that is executed in a separate thread. The framework defines a set of classes that allows you to manage the execution of tasks in your web application. This is shown in the figure below.

<img src="images/taskcomponents.png" alt="Task Components" width="520" align="center">
Figure 1.0 Task components
 
Execution of tasks is managed by the _TaskManager_ component. It provides and manages the various methods by which tasks can be execute. Tasks can be setup to run once, a number of times based on a certain period and continuously in a periodic manner. Tasks can start running immediately or after a specified delay period. Each of the task execution methods allow you to pass a set of parameters that a _Task_ might require to run. 

Methods that allow you to group tasks together to run in the same thread in a dependent or independent sequence are also available. A dependent sequence means all tasks in the sequence must run successfully without an exception otherwise all subsequent tasks from the failing task would be aborted. All tasks in an independent sequence would be executed irrespective of any task in the sequence failing. 

Every time the _TaskManager_ prepares a task for execution, a _TaskMonitor_ object is created for that instance of execution and is returned to the calling process. Such a process, can use the shared _TaskMonitor_ object to observe the state of the task as it runs. The _TaskMonitor_ object can also be used by the observing process to exchange messages between itself and the executing task.

A _TaskStatusLogger_ component is used by a _Task_ to log status information as it runs through its different states of execution. You can specify the name of a _TaskStatusLogger_ component for your task when you invoke any of the _TaskManager_ task execution methods. Using a _TaskStatusLogger_ is optional as a task may not require any form of status logging.

Although the task execution methods of a _TaskManager_ component can be accessed directly, we recommend that you use the _TaskLauncher_ component for setting up tasks for execution. It provides a simpler API through a _launchTask()_ method that accepts a _TaskSetup_ object which you construct in a fluent manner.
