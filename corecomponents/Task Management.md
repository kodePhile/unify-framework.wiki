A task is a unit of programming that is executed in a separate thread. The framework defines a set of classes that allows you to manage the execution of tasks in your web application. This is shown in the figure below.

<img src="images/taskcomponents.png" alt="Task Components" width="520" align="center">

Figure 1.0 Task components
 
Execution of tasks is managed by the _TaskManager_ component. It provides and manages the various methods by which tasks can be execute. Tasks can be setup to run once, a number of times based on a certain period and continuously in a periodic manner. Tasks can start running immediately or after a specified delay period. Each of the task execution methods allow you to pass a set of parameters that a _Task_ might require to run. 

Methods that allow you to group tasks together to run in the same thread in a dependent or independent sequence are also available. A dependent sequence means all tasks in the sequence must run successfully without an exception otherwise all subsequent tasks from the failing task would be aborted. All tasks in an independent sequence would be executed irrespective of any task in the sequence failing. 

Every time the _TaskManager_ prepares a task for execution, a _TaskMonitor_ object is created for that instance of execution and is returned to the calling process. Such a process, can use the shared _TaskMonitor_ object to observe the state of the task as it runs. The _TaskMonitor_ object can also be used by the observing process to exchange messages between itself and the executing task.

A _TaskStatusLogger_ component is used by a _Task_ to log status information as it runs through its different states of execution. You can specify the name of a _TaskStatusLogger_ component for your task when you invoke any of the _TaskManager_ task execution methods. Using a _TaskStatusLogger_ is optional as a task may not require any form of status logging.

Although the task execution methods of a _TaskManager_ component can be accessed directly, we recommend that you use the _TaskLauncher_ component for setting up tasks for execution. It provides a simpler API through a _launchTask()_ method that accepts a _TaskSetup_ object which you construct in a fluent manner.

## Implementing a Task

The framework provides two ways of defining a task which are:
1. By implementing a Task component.
2. By making a business service’s public method taskable.

Any of these two methods can be used based on convenience or design requirements. Tasks are setup for and executed the same way irrespective which method is used for implementation.

### Implementing a Task Component
All task components must implement the _com.tcdng.unify.core.task.Task_ interface.

The _TaskManager_ component runs a _Task_ instance by invoking the _execute()_ method, passing a _TaskMonitor_ object, a _TaskInput_ object and a _TaskOutput_ object.
Any implementation of the _execute()_ method should observe the _TaskMonitor_ object to know if it has received an external message; for example a _stop()_ or _cancel()_ command. This is especially important for long-running tasks that can be canceled before completion. Use the _TaskMonitor_ _addMessage()_ method to relay real-time information of the running task’s progress to the monitoring process.
Get execution input parameters from the _TaskInput object_ and write any expected output to the _TaskOutput_ object.

The framework provides a convenient _AbstractTask_ class that you can extend.


Listing 1. PrintMessageTask.java

```java
@Component("printmessage-task")
public class PrintMessageTask extends AbstractTask {

    public static final String MESSAGE_TO_PRINT = "MESSAGE_TO_PRINT";
    public static final String PRINT_COUNT = "PRINT_COUNT";

    public static final String SUCCESS_INDICATOR = "SUCCESS_INDICATOR";

    @Override
    public void execute(TaskMonitor taskMonitor, TaskInput taskInput,
        TaskOutput taskOutput) throws UnifyException {
        String msg = taskInput.getParam(String.class, MESSAGE_TO_PRINT);
        int printCount = taskInput.getParam(int.class, PRINT_COUNT);

        taskMonitor.addMessage("Starting printing...");
        for (int i = 0; i < printCount; i++) {
            if (taskMonitor.isCanceled()) {
                // Stop printing if cancel message
                break;
            }

            taskMonitor.addMessage("Printing line " + i);

            // Print line
            System.out.println(msg);
        }

        if (taskMonitor.isCanceled()) {
            taskMonitor.addMessage("Printing was canceled!");
            taskOutput.setResult(SUCCESS_INDICATOR, Boolean.FALSE);
        } else {
            taskMonitor.addMessage("Printing completed.");
            taskOutput.setResult(SUCCESS_INDICATOR, Boolean.TRUE);
        }
    }
}
```

### Implementing a Taskable Method

Implement a taskable method by annotating a compliant _BusinessService_ component method with the _@Taskable_ annotation.
Compliant methods have the requirements outlined below.
1. A public access modifier.
2. A non-void return type.
3. A least one parameter and the first parameter must be of type _TaskMonitor_.


Listing 2. Taskable method


