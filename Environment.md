## Kinds of environments

* Sandboxed
  * Docker
  * Web browser sandbox
* Native
  * OS process

## Current implementation

Right now Golem environment is a class identified by id (string with enviornment name). TaskHeader contains environment id. Node has a list of a known environments. It can compute tasks only from known, supported environments, that use accepted to be used (by changing configuration). 

Environment should implement class method:
* `get_id`

Environment instance should implement methods:
* `supported` - return information if given environment is supported on users machine (software, hardware and configuration requirements are fulfilled. 
* `is_accepted` - return information if user wants to compute tasks from given environment. 
* `description` - return environment description, what users must do to support given environment or what will be automatically installed on user computer after installing given environment. 

## Implemented environments

* DEFAULT (`Environment`) - environment that is always supported
* BLENDER (`BlenderEnvironment`) - checks if `blender` command id available in the system. 
* LUXRENDER ('LuxRenderEnvironment`) - checks if environment variable `LUXRENDER_ROOT` is set. If it is then checks if luxconsole or luxconsole.exe and luxmerger or luxmerger.exe programs are available on this path. 
* VRAY (`VRayEnvironment`) - checks if environment variable `VRAY_PATH` is set. If it is then checks if vray or vray.exe program is available on this path. 
* PBRT (`PBRTEnvironment`) - checks if there is a windows operating system on the user machine. 
* 3DSMAX (`ThreeDSMaxEnvironment`) - checks if there is one of the environment variables (`ADSK_3DSMAX_x64_2015`, `ADSK_3DSMAX_x32_2015`, `ADSK_3DSMAX_x64_2014`,`ADSK_3DSMAX_x32_2014`) set in the system. If it is then checks if 3dsmaxcmd.exe is available on this path. 