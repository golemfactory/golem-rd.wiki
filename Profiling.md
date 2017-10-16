This is just a quick note of what tools was already tested for golem core profiling.
Note since python interpreter provides easily accessible hooks for function calls, and it's slow in general, all python profilers work as an instrumenting frameworks that is, measurements are accurate, there is no need for snapshoting.
Besides all of them depends on python profiling API:
https://docs.python.org/2/library/profile.html
This is also a source for stats explanation if needed.

# Vprof:
https://github.com/nvdv/vprof
This is an open source profiler, it's main drawback is that profiled application need to be run under vprof process, and if process will crash, you will not get results.

Its advantage its printing nice flame graphs, but wasn't been tested very well (it keeps crashing)

# Pyvmmonitor
http://www.pyvmmonitor.com/
This is closed source project, however it has open source license for open source project.
Its main drawback is some bugs that have to be overcome in order to use this (on Linux, on Windows is working out of the box, Mac was not tested very well)

In it's advantages it has:
* attaching to profiling process
* nice CPU/Memory live charts 
* very good data presentation, instructions sorted by 6 criteria, call/calle view
* easy distinctions of different threads
* works on all platforms

## Installation
Short instruction how work around current bugs on Linux (it has been reported maybe they will be solved soon)

* VBoxOGLcrutil.so problem

Pyvmmonitor depends on this library, however currently it is not distributed with software, moreover on Ubuntu platform there is only one package which provide this, virtualbox-guest-x11. Despite this i would not recommend to install this, as its dependency may mess up your video drivers and you sent some times fixing this. Would i recommend is to download this package, simply extract this, grab VBoxOGLcrutil.so and copy it to pyvmmonitor directory.

* privileges

Run pyvmmonitor with sudo, because otherwise it will not have privileges to attach to different process.

* MKL

Download intel MKL free library from https://software.intel.com/en-us/mkl. This will require to pass e-mail address but it's not checked so can be anything ;). Run installator, with default installation this will copy MKL library here: /opt/intel/compilers_and_libraries_2018.0.128/linux/mkl/lib/intel64.
Copy libraries from here to pyvmmonitor directory.

Pyvmmonitor should now successfully attach to golem process. Don't forget to install yappi:
https://bitbucket.org/sumerc/yappi/downloads/