## TASK TIMEOUT

* Requestor defines task timeout as number of hours, minutes and seconds that the task should take in worst case. 
* Task timeout is passed as string in format “hours:minutes:seconds” as a part of task definition called ‘timeout’
* Golem changes string to number of seconds when it’s changes dictionary based definition to full task definition and saves it as `definition.full_task_timeout`.
* When task is build from task definition, then timeout is translated to dealine that is stored in TaskHeader. Full task timeout is also saved (may be need to restart the task). For changing timeout (number of seconds) to deadline (datetime), current date is changed into timestamp and then increased by timeout. 
* TaskServer in it’s main sync_network loop is running method __remove_old_tasks. In this method it calls 
    * Task Manager’s `check_timeouts` method. It checks if current time is bigger than the task header’s deadline. 
    * Task Keeper’s `remove old tasks` method is called. It check if current time is bigger than the task header’s deadline. All information about such tasks as an active task is removed and task is transfer to removed_tasks. Removed tasks are removed after 180 seconds. 
* Task timeouts and subtask timeouts and checked independently. 

## SUBTASK TIMEOUT

* Requestor defines subtask timeout as number of hours, minutes and seconds that the single subtask should take in worst case. 
* Subtask timeout is passed as string in format “hours:minutes:seconds” as a part of task definition called ‘subtask_timeout’
* Golem changes string to number of seconds when it’s changes dictionary based definition to full task definition and saves it as `definition.subtask_timeout`
* When task is build from task definition, then subtask timeout is stored in TaskHeader without any changes.
* When CompTaskDef is created subtask timeout (number of seconds) is changed to deadline (datetime); current date inte changed into timestamp and then increase by timeout. 
* Deadline that is defined by requestor for the subtask is independent from task timeout. [TODO We want to change it to minimum. from subtask deadline and task deadline]
* Provider after receiving subtask make sure that the deadline has not passed and that is not bigger than in declared subtask timeout. 
* Before starting computation provider cuts the subtask deadline to minimum from task timeout and subtask timeout.
* Downloading resources for the task is included in subtask timeout. 
* In TaskThread subtask timeout is checked. After it’s hit then task thread ends with failure, and docker machine is killed. 
    * Computation failure message is sent to requestor. [TODO: It’ shouldn’t be because we’re risking decreasing reputation two times]
    * Information about computation failure and time spend is sent to monitor.
    * Local reputation of requestor is decreased. 
* If requestor gets information about task failure then [TODO: We want to remove it] 
    * Local reputation of provider is decreased.
    * If task was already marked as computed, then we ignore this message. Otherwise we mark task as failure. 
* If requestor detects that subtask got timeout running check_timeouts function then:
    * Subtask is marked as failure
    * Providers reputation is decreased
    * Provider doesn’t get remuneration for the work that was done
    * Results for tasks which states is different than success are not accepted and verification is always finished with error. 
