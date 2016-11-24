# Task Definition Framework

To understand task basic methods see: [[Golem Task|Golem Task]]

In the future there will be developed template for task definition, providing public interface. 

The task requires:
* definition that can be easily saved and allows to create a new isntance of the task in the future
* method for collecting and combining the results
* method for splitting task into subtasks (subtask definitions, code, caps, timeouts, environment)
* method for result verification (for subtask results and final task result)
* configuration parameters (metadata)


***
Right now adding new tasks to Golem is simple but connecting them with user interface and logic is quite complicated and should be simplified. 
In the Golem GNR example to add a new task user must:

1. Create new task code with a class that inherits after `GNRTask`, `RenderingTask` or `FrameRenderingTask` and put it in the `examples/gnr/task` directory. Implement task builder class that inherits after GNRTaskBuilder, RenderingTaskBuilder or FrameRenderingTaskBuilder.
 
2. Prepare executed source code and put it `examples/gnr/tasks`.

3. Prepare GUI dialog with specific task options (put this code in ui) and add customizer class that implements gui logic (put this code in customizer class). 

4.  Add build info or build task type method that sets default parameters and return RenderInfo or TaskType. This class will connect Task with its dialog, customizer. 

5. Register new task type with application logic in `examples/gnr/gnrstartapp.py`. You can register rendering tasks or general tasks. General tasks are only supported with `gnradmmain.py`, rendering tasks are supported by `admmain.py` and `main.py`.
