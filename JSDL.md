# Job Submission Description Language

Extensible xml specification from Global Grid Forum. Version 1.0 was created in 2005. 
Specification is [here](https://www.ogf.org/documents/GFD.56.pdf).

> The Job Submission Description Language (JSDL) is a language for describing the requirements
of computational jobs for submission to resources, particularly in Grid environments, though not
restricted to the latter.

JSDL can use RRL (Resource Requirement Language) for describing the resource requirement for a Job. Other languages that are outside scope of JSDL are: 

* SDL (Scheduling Descripton Language) - defines scheduling types. It can be time dependent (starte, end), data dependent (start when data is available) or workflow-dependent (ie. job interdependence).
* WS-AG (Web Services Agreement) - agreement between web front-end and web service
* JPL (Job Policy Language) -
* JLML (Job Lifetime Management Language)