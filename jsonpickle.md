# `jsonpickle` in our code

It's used in multiple places. `pickle` (and thus `jsonpickle`) is inherently
vulnerable to arbitrary code execution.

## List of occurences:
```
golem/task/taskpreset.py:import jsonpickle
golem/core/compress.py:import jsonpickle as json
golem/core/simpleserializer.py:import jsonpickle
golem/core/simpleserializer.py:        return jsonpickle.dumps(obj)
golem/core/simpleserializer.py:        return jsonpickle.loads(data)
golem/model.py:import jsonpickle as json
golem/diag/service.py:import jsonpickle as json
golem/interface/client/tasks.py:import jsonpickle
golem/interface/client/tasks.py:            return jsonpickle.loads(task_file.read())
golem.egg-info/requires.txt:jsonpickle
gui/controller/mainwindowcustomizer.py:import jsonpickle as json
gui/applicationlogic.py:import jsonpickle
gui/applicationlogic.py:            data = jsonpickle.dumps(task_state)
gui/applicationlogic.py:                                         jsonpickle.dumps(data))
gui/applicationlogic.py:                unpacked_presets[preset_name] = jsonpickle.loads(preset_value)
requirements.txt:jsonpickle
tests/golem/monitor/model/test_statssnapshotmodel.py:import jsonpickle as json
tests/golem/diag/test_diagvm.py:import jsonpickle as json
tests/golem/docker/test_docker_luxrender_task.py:import jsonpickle as json
tests/golem/docker/test_docker_blender_task.py:import jsonpickle as json
tests/golem/interface/test_client_commands.py:import jsonpickle
tests/golem/interface/test_client_commands.py:            task_file.write(jsonpickle.dumps(definition).encode())
tests/golem/interface/test_formatters.py:import jsonpickle as json
tests/imunes/imunes.py:import jsonpickle as json
```

### `golem/task/taskpreset.py`
Dead import

### `golem/core/compress.py`
The `load` and `save` functions seem to be used only in the tests

### `golem/core/simpleserializer.py`
This one is used in `golem/core/prochelper.py`.
### `golem/model.py`
Used for `python_value` and `db_value` of `JsonField`. The field is used in the
following classes:

* `Payment`
* `ExpectedIncome`
* `TaskPreset`

### `golem/diag/service.py`
Here only `dumps` is used, so no risk. But why don't we simply use `json`?
### `golem/interface/client/tasks.py`
Here a `loads` in while reading a task from file.
