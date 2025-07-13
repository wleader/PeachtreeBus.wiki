The TaskManager is the 'Main Loop' for PeachtreeBus. It makes use of several other helper classes to manage when PeachtreeBus does what it does.

## How the TaskManager Works

See [TaskManager.cs](https://github.com/wleader/PeachtreeBus/blob/1661044c45682504dfc711ffe499c1b2d2dbe738/PeachtreeBus.Core/Tasks/TaskManager.cs)

The Task manager is the main loop. The loop runs until the provided cancellation token is cancelled. Each time the loop runs, the TaskManager calls the Starters. The Starters will return a set of System.Task. These tasks will get added to a list, so that they can be awaited and tracked.

If the task list is empty, and the Starters returns no new tasks, then a delay is introduced. This prevents the main loop from running again too quickly and wasting resources.

You may notice in the code that Starters is provided a Continuation action. This action removes the completed task from the list. In this way the list always contains the set of remaining tasks. Upon Cancellation, no new tasks are added, but existing tasks are allowed to complete gracefully.

You may also notice that the the cancellation token is passed to the starters as well, This allows any started tasks to respond to the cancellation.

## Starters
See [Starters.cs](https://github.com/wleader/PeachtreeBus/blob/1661044c45682504dfc711ffe499c1b2d2dbe738/PeachtreeBus.Core/Tasks/Starters.cs)

The purpose of Starters is to call multiple IStarter implementations. This separates the management of the main loop in TaskManager from the decision of what new tasks to start.

The main loop's cancellation token is passed to the starters so that they can pass it on to the code that will be called.

## Starter
See [Starter.cs](https://github.com/wleader/PeachtreeBus/blob/22c977642767f1933c079257273115aafcd831ad/PeachtreeBus.Core/Tasks/Runner.cs)

A Starter's job is to look at the current state and configuration, and if appropriate, create and start a Runner. It accomplishes this by using a Tracker, A TaskCounter, and an Estimator. The Tracker determines if a Runner should be started. The TaskCounter tells the runner how many runners it may start. The Estimator measures how much work is available. 

If the Tracker reports that a runner should be started, It checks if there is availability, and if there is availability, it checks the estimator to determine how many runners to start. It will take the smaller of the the available and estimate and start that many runners. When it starts a runner, it increase the counter. The continuation on the Runner will decrease the counter. It also reports to the tracker when the runner starts and completes.

When a runner is started, it is started in its own Dependency Injection Scope. This allows each runner, and the code that it calls to run in a separate scope with its own database connection, so that the runners don't interfere with each other. The Main Loop's cancellation token is passed to the runner.

## Runner
See [Runner.cs](https://github.com/wleader/PeachtreeBus/blob/22c977642767f1933c079257273115aafcd831ad/PeachtreeBus.Core/Tasks/Runner.cs)

A Runner's job is to run an IBaseTask repeatedly until the base task returns a False indicating that there is no more work for the task to do. The runner will use the main loop's cancellation token to end early. The runner also manages a scoped database connection for the task, and manages the database transaction. If the task throws, the transaction is rolled back.

## IBaseTask
See [IBaseTask.cs](https://github.com/wleader/PeachtreeBus/blob/master/PeachtreeBus.Core/Tasks/IBaseTask.cs)

An implementation of a BaseTask is responsible for querying the database, and performing some work. If it successfully completes the work it returns true. If it decides there is no more work to do, it returns false. This allows the runner to end when there is no more work to do.

## Task Types
### Process Queued
The Process Queued Task reads the queued messages table and calls the queue message processing code.
* Uses the MessageTaskCounter to limit the number of messages being processed concurrently by configuration.
* Uses the AlwaysRunTracker so that it always checks availability and the estimate.
* Uses the ProcessQueuedEstimator which checks the number of queue messages in the table to scale the number of runners started.

### Process Subscribed
The Process Subscribed Task reads the subscribed messages table and call the subscribed message processing code.
* Uses the MessageTaskCounter to limit the number of messages being processed concurrently by configuration.
* Uses the AlwaysRunTracker so that it always checks availability and the estimate.
* Uses the ProcessSubscribedEstimator which checks the number of subscribed messages for the subscriber in the table to scale the number of runners started.

### Update Subscriptions
The Update Subscriptions Task is responsible for making sure that the endpoints subscription in the subscriptions table remains current.
* Uses the ScheduledTaskCounter which does not limit availability.
* Uses an IntervalRunTracker so that it runs on an interval defined by configuration.
* Uses the AlwaysOneEstimator so that when the interval occurs, one runner is started.

### Cleanup Tasks
The cleanup tasks all are responsible for cleaning different tables.
* All cleanup tasks use the ScheduledTaskCounter which does not limit availability.
* All cleanup tasks use the IntervalRunTracker so that it runs on an interval.
* All cleanup tasks use the AlwaysOneEstimator so that when the interval occurs, one runner is started.

There are several cleanup tasks.
* CleanQueueCompletedTask - Cleans up the queue completed table.
* CleanQueueFailedTask - Cleans up the queue completed table.
* CleanSubscribedCompeltedTask - Cleans up the subscribed completed table.
* CleanSubscribedFailedTask - Cleans up the subscribed failed table.
* CleanSubscribedPendingTask - Cleans up subscribed messages that never got processed.
* CleanSubscriptionsTask - Cleans up the subscriptions table.

How often the cleanup occurs, and the number of rows deleted on each run is controlled by configuration.