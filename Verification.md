# Verification

Currently subtasks are verified by called after subtask results is send back to the requester. It may be modified in the future, when we add different verification method in which each subtask will be computed by few computing nodes and their results will be compared. 

Tasks are verified after receiving last subtask results (after task returns True with `finished_computation` method). For rendering tasks there are currently no full task verification methods implemented. 

User should be able to choose among different verification methods, depending on how he valueate probability of correctness of computation, time and prices. For rendering tasks there should be at least:

* Simple verification - check only format, size, name of the final picture and some log files format. _Partially implemented (logs needed)._
* Advance singular verification - choose random smaller part of a subtask and render this part on requester machine. Compare received results with [PSNR](https://en.wikipedia.org/wiki/Peak_signal-to-noise_ratio) or similiar metric. User may choose whether this operation should be done for every subtask, for the first subtask received from a specific node or for a random subtasks (with specific probability). _Partially implemented (boundary conditions for different renderes and renderers settings must be tested)_.
* Advance verification - send the same subtask to two or more computing nodes and compare received results with PSNR or similiar metric. _Not implemented._ 