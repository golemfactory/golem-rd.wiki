## Babl
Babl = script that can be installed on user's machine + server + set of microservices running on cloud. 
Microservices are registered on the server. Script connects with server and is redirected to proper microservice. 
Babl prepared an API that allows user to connect microservices using pipes, so user can call:

`cmd0 | babl cmd1 | babl cmd2`

where 

`cmd0` may be a simple function producing output like `cat` or getting streaming from computer camera

`cmd1` := microservice with registered identity; more precisely Docker with internet connection routed by Babl service. 

`cmd2` := another microservice with registered identity


## Potential use cases for Golem
* Pinging other computers (like 21.co)
* Website monitoring
* Golem on demand
* video encoding (eg. input from computer camera)
* gnu parallel
