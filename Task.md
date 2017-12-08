_Warning: Many parts may be deprecated_

What type of tasks can be supported by Golem? 

The basic computational tasks should fulfil a few requirements: 
* support for distibuted computations, ie. task can be divided into smaller subtasks
    * time of computing subtask should be proportionally lesser than solving whole task; 
    * subtasks results might be combined into result of original task
* relatively small amount of resources, ie. computational time should be significantly longer than the time of sending resources in the network 
* relatively huge computational time, ie. computational time should be significantly longer than the overhead related with task division, result collection, verification procedure, etc. 
* computations results can be "effectively" verified. 


# Golem Task

Golem task should be an implementation of a class `Task` (from golem/task/task_base.py). It contains `TaskHeader` and a source code that will be executed. 

`TaskHeader` contains a "task offer", other nodes share this information between themselves and decide whether they want to compute it based on this data. `TaskHeader` should contain:
* information that is sufficient to contact requesting node (address and port or id)
* information about task and subtask timeouts
* information about expected caps (estimated memory, resource size)
* information about environment

`ComputeTaskDef` contains information that is forwarded to `TaskComputer` and used to execute code. 

`TaskBuilder` is a helper class for building `Task`. It must implement function build that returns a new Task instance. 

`Task` class has task method `build_task(cls, task_builder)` that return new task instance created with a given `TaskBuilder`.

1. `build_task`

All methods should be called by `TaskManager`. `Task` instance should implement methods:

1.  `initialize(self)`

     Called after adding a new task, may initialize or create some resources or do other required operations. In Blender render task it usually doesn't have to do anything. 

2. `query_extra_data(self, perf_index, num_cores=1, client_id=None)`

    Called when a node asks with given parameters asks for a new subtask to compute. It should   return a `ComputeTaskDef` if a new subtask was assigned or None otherwise. Client_id in that method should be changed to key_id, see [issue](https://github.com/golemfactory/golem/issues/23). 

3. `short_extra_data_repr(self, perf_index=None)`

    Should return a short string with general task description that may be used for logging or stats gathering. Performance index is optional and will be needed only in a very specific scenarios. 

4. `needs_computation(self)`

    Return True if there are still some subtasks that may be dispended, ie. there are subtasks that were never dispended or subtasks that don't pass verification and must be computed again (todo: tasks that has not been computed by sufficient number of nodes). 

5. `finished_computation(self)`
   Return True if all subtasks has been computed and has passed verification. 

6. `computation_finished(self, subtask_id, task_result, dir_manager=None, result_type=0)`

    Inform about finished subtask computations. Result type should be 0 for data (binary data that should be unziped) or files (list of a files that have already been sent). dir_manager should be a directory manager that will allow to get access to the proper directories where results are kept. 

7. `computation_failed(self, subtask_id)`

   Inform task that computation of a task with given id has failed. 

8. `verify_subtask(self, subtask_id)`

    Verify given subtask, return True if subtask passes the verification. More about [[verification|verification]].

9. `verify_task(self)`

    Verify whole task, return True if task passes the verification. 

10. `get_total_tasks(self)`

    Return total number of tasks that should be computed

11. `get_active_tasks(self)`

    Return tasks that are currently being computed (may or may not included tasks that has been already computed). 
    Number should be between 0 and total tasks number. 

12. `get_tasks_left(self)`

    Return tasks that are still waiting for being computed (may or may not include tasks that didn't pass verification method). Number should be between 0 and total tasks number.  
   
13. `restart(self)`

    Restart all subtask computation for this task.

14. `restart_subtask(self, subtask_id)`

    Restart given subtask, ie. mark this subtask as failed and send this part of computation again to different client. 
 
14. `get_progress(self)`

    Return task computation progress, return number between 0.0 and 1.0. Usually it should just count finished subtask to all subtask ration. 

15. `accept_results_delay(self)`
     Right know this method is called after a node informs that he has finished computation and wants to send results. It returns float. If a float is equal -1.0, than client wasn't waiting for this result and connection is dropped. If delay is equal to 0.0 than results are receive at once, otherwise information about delay is send to the computing node (and he should retry sending results after this time). Name of this method should be changed, see [issue](https://github.com/golemfactory/golem/issues/27). 

16. `get_resources(self, task_id, resource_header, resource_type=0)`

    Compare resources that were declared by client in a resource_header and prepare lacking one. Method of
    preparing resources depends from declared resource_type Task_id in this method is unnecessary and should be replaced with list of subtasks_id, see [issue](https://github.com/golemfactory/golem/issues/26). Resource type equal to 0 means that resources should be ziped and named of a ziped file should be return. Resource type equal to 1 means that resources should be send with resource network, ie. a pair containing `TaskResourceHeader` and a list of all necessary hash files should be return. 

17. `update_task_state(self, task_state)`

    Update task information taking into account new task state. For example change result preview, move files to different directory or write some informations. 

18. `get_price_mod(self, subtask_id)`

    Return price modifier for given subtask. This number may be taken into computing total amount that should be payed for this task. 

19. `get_trust_mod(self, subtask_id)`

    Return trust modifier for given subtask. This number may be taken into account during increasing or decreasing trust for given node after successful or failed computation.
20. `abort(self)`

    Abort task and all computations.

21. `add_resoursces(self, resource)`

   Add new resources to a file. Right now it's used only with resouce network sending method, after splitting resources into hash-files, the list of hash-files is given to a task as a resource. This methods is exceptionally called by `Client`. 

Functions that may be added: 

22. `computation_started`

    Will be called after the first part of a task. 

# Golem Renderer Task

Rendering Tasks should implement a few additional methods that will be connected with graphical interface. 

1. `query_extra_data_for_test_task`

   This function is called by `TaskTester`, it should return `ComputeTaskDef` for very small and quick subtask that will be used to check definition correctness. 

## Implemented redering tasks

### Blender Render Task

Main task that we should work with, it takes blend scene and run blender to compute it. It uses python script called blendercrop to change rendering window for different subtasks. Than all parts are paste together. 

### Lux Render Task

Second main task that we should work with, it takes .lxs scene and run luxconsole to compute it. It's a progressive renderer and work in a different way than other renderes. It renders a whole scene (not just a part of it) but with a small number of samples. Final results are save in two files: .flm that allows to resume computation and graphic files (.exr, .png) that is only used to generate preview. Flm result files are merged with luxmerge software. 
