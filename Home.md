Welcome to the TaskSched wiki!
# TaskSched

## Overview

TaskSched is a cooperative multitasking scheduler for Arduino processors, designed as a simpler alternative to existing schedulers like TaskScheduler. It provides a flexible and efficient way to manage multiple tasks in Arduino projects, particularly tested on ESP32 and ESP8266 processors.

A cooperative task scheduler is a system that manages the execution of multiple tasks, but with a twist compared to a traditional scheduler. Here's the key difference:

Cooperative: In a cooperative scheme, tasks are responsible for voluntarily giving up control of the processor when they're done or need to wait for something. The scheduler simply provides a starting point and trusts the tasks to behave.
This is in contrast to a preemptive scheduler, where the operating system can interrupt a running task and switch to another one.

Here's a breakdown of how cooperative scheduling works:

- The scheduler starts a task.
- The task runs until it finishes its work or needs to wait for something (like user input or data from another task).
- The task then signals the scheduler that it's done or needs to wait.
- The scheduler picks another task to run.
Pros and Cons:

Pros: Simpler to implement, fewer system resources needed.
Cons: Unpredictable behavior if tasks don't cooperate, can lead to unresponsive systems if a task gets stuck.
Use Cases:

Often used in early operating systems or embedded systems with limited resources.
Can be a good choice for specific situations where tasks have well-defined execution times and don't rely on external events heavily.

## Contents

- [Main Features](#main-features)
- [Installation](#installation)
- [Usage](#usage)
  - [Creating Tasks](#creating-tasks)
  - [Task Methods](#task-methods)
  - [Scheduler](#scheduler)
- [Examples](#examples)
- [API Reference](#api-reference)
- [Issues](#issues)
- [Contributing](#contributing)

## Main Features

1. **Periodic task execution**: Tasks can be set to run at specified intervals, with times specified in milliseconds or seconds.
2. **Task enable/disable support**: Tasks can be dynamically enabled or disabled.
3. **Iteration control**: Tasks can be set to run for a specific number of iterations or indefinitely.
4. **Immediate or delayed execution**: Tasks can be scheduled to run immediately when enabled or wait for the interval to expire.
5. **Task restart and parameter modification**: Tasks can be restarted with original or new parameters (interval, callback function, etc.).
6. **Flexible timing control**: The scheduler can be run periodically in the main loop.


## Installation

To install TaskSched, clone the repository:

```
git clone https://github.com/AverageGuy/tasksched.git
```

Or download the [ZIP](https://github.com/AverageGuy/pyconky/archive/refs/heads/main.zip) file.

## Usage

### Creating Tasks

Tasks are created using the `Task` constructor:

```cpp
Task *task = new Task(callback, interval, enabled, iterations, name, runImmediately);
Task *task = new Task(VoidCallBack, interval, enabled, iterations, name, runImmediately);
```

- `TaskCallback`: Function to be called (must accept a `Task*` parameter)
- `VoidCallback`: Function to be called (no parameter)
- `interval`: Time between calls milliseconds if integer
- `enabled`: Whether the task starts enabled
- `iterations`: Number of times to run (0 for infinite)
- `name`: Descriptive name for the task
- `runImmediately`: Whether to run immediately when enabled without waiting for interval to expire

### Task Methods

Key methods for managing tasks:

- `enable()`: Enable the task
- `disable()`: Disable the task
- `restart()`: Restart the task with original parameters
- `setInterval(newInterval)`: Set a new interval
- `setIterations(newIterations)`: Set a new iteration count
- `isEnabled()`: Check if the task is enabled
- `isFirstIteration()`: Check if it's the first iteration
- `isLastIteration()`: Check if it's the last iteration

### Scheduler

The `Sched` class manages multiple tasks:

```cpp
Sched scheduler;
scheduler.addTask(task);
scheduler.begin();

void loop() {
    scheduler.run();
}
```

### More examples

An example of a Task and a description:
```  
void turnLedOn(Task *ta) {
// code to turn a led on
...
}   
    Task *t = new Task(turnLedOn, 1000,true,20,"OnOff",true);
``` 
Note, the task pointer should reside in global scope for hopefully obvious reasons.  You will most likely lose memory if a pointer resides in a function because in most Arduino programs, there are no functions that stay in scope for very long. 


The first parameter in the Task constructor is the function name.  This is a void function.  It shouldn't return a value.  The second parameter is a number, "interval".  It designates the number of milliseconds between iterations of the function being executed, and possibly between the time the task is enabled and the first iteration.  The second option just described depends on the 6th parameter, which is a boolean value of either true if the task is executed without delay the first time it's run, or false if the task needs to delay for the interval specified.  In this case the function will be executed immediately on being enabled and then run after a delay of one second.  The third parameter is another boolean the tells the scheduler whether the Task is initially enabled or not.  If not, then the scheduler will not consider executing the task until something enables the task. The 4th parameter is the iteration count. This limits the task from being executed more than the iteration count. The 5th parameter is a String variable that gives the task a name.  The name has no meaning beyond being stored in the Task object for identification. 

This task is enabled and will run immediately upon being scheduled.  It will run every one second after that for a maximum of 20 iterations.

Sample program structure:
```
#include <TaskSched.h>
...
Sched scheduler;
void firstPass();
...
Task *t1;
Task *t2 = new Task(firstPass,500, true, 1,"First",true);
Task t3 = Task(periodic,5.1*TASK_MINUTE, true, 1,"Status",false);
...
setup()
...
t1=new Task(getData,5*TASK_SECOND, true, 1,"Data collection",false);
...
scheduler.begin();
scheduler.addTask(t1);
scheduler.addTask(t2);
scheduler.addTask(&t3);
...
void loop()
{
scheduler.run();
}

```  

## Task Creation and Scheduling with TaskSched

This section explains how to create and manage tasks using the TaskSched library.

### Task Object:

A Task object represents a scheduled function execution. It defines the function to be called, the interval between executions, and other properties. Here's an example task named "OnOff" that turns an LED on and off:

```
C++
void turnLedOn(Task *ta) {
  // Code to turn LED on
  ...
}

Task *t = new Task(turnLedOn, 1000, true, 20, "OnOff", true);
```

### Task Constructor Breakdown:

* turnLedOn: The function pointer to the task's execution code. This function should be of type void.
* 1000: The interval in milliseconds between task executions.
* true: Enables immediate execution (optional, default is false).
* 20: The maximum number of times the task will be executed (optional, default is 0 for unlimited).
* "OnOff": A descriptive name for the task (optional).
* true: Enables the task initially (optional, default is false).
#### Task Properties:

* interval: The time delay between task executions (in milliseconds).
* immediate: Whether to run the task immediately after enabling it.
* iterationLimit: The maximum number of times the task will run.
* enabled: Whether the task is currently scheduled for execution.
* name: A user-defined name for the task (for identification).
#### Sample Program Structure:

Here's a basic structure for an Arduino program using TaskSched:

```
C++
#include <TaskSched.h>

Sched scheduler;  // Global scheduler object

// Task function definitions...

void setup() {
  // ...

  // Create tasks
  t1 = new Task(getData, 5 * TASK_SECOND, true, 1, "Data collection", false);
  t2 = new Task(firstPass, 500, true, 1, "First", true);
  Task t3 = Task(periodic, 5.1 * TASK_MINUTE, true, 1, "Status", false);

  // Add tasks to the scheduler
  scheduler.addTask(t1);
  scheduler.addTask(t2);
  scheduler.addTask(&t3);

  scheduler.begin();
}

void loop() {
  scheduler.run();
}
````
## Examples

See the `examples` directory for basic examples of blinking an LED using TaskSched. Also the next page of this wiki has a brief description of the examples.

## API Reference

For detailed API documentation, please refer to the Doxygen-generated documentation in the `html` folder.

## Issues

If you encounter any issues or have feature requests, please open an issue on the GitHub repository.

## Contributing

Contributions to TaskSched are welcome. Please feel free to submit pull requests or open issues to discuss potential improvements.

