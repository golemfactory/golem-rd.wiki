# Golem High Level Design

![](https://cloud.githubusercontent.com/assets/483392/20756697/f2965be0-b713-11e6-8fdf-ffd1ae69f65f.png)

![Requestor workflow](https://github.com/imapp-pl/golem_rd/wiki/pics/requestor_workflow.jpg)

![Alex's diagram](https://github.com/imapp-pl/golem_rd/wiki/pics/screenshot2017-02-20-1.03.45.png)


### Golem Node

A daemon/service that sustains connection to Golem Network. It accepts task execution requests from trusted parties and offers tasks execution coming from the Network. It is controlled through RPC (e.g. Golem CLI, Golem GUI). One instance per machine is enough for multiple users.

#### Technologies:
- [JSON RPC](http://www.jsonrpc.org/specification)

### Golem Task Definition Framework (???)

A set of libraries and tools for defining/implementing a Golem task (aka Golem SDK).

### Golem CLI

Command line interface for controlling Golem Node.

### Golem GUI

Graphical User Interface for controlling Golem Node.

# Old diagrams
![](https://cloud.githubusercontent.com/assets/483392/20361883/7c41a3ee-ac39-11e6-96f7-8d1c9d233860.png)
![Golem architecture](http://golemproject.net/img/golemschem.png)