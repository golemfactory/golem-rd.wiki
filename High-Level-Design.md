_Warning: some parts may be deprecated_

# Golem High Level Design

![](https://cloud.githubusercontent.com/assets/483392/20756697/f2965be0-b713-11e6-8fdf-ffd1ae69f65f.png)

![Requestor workflow](https://github.com/imapp-pl/golem_rd/wiki/pics/requestor_workflow.jpg)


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

# Early API project
https://docs.google.com/document/d/1PfyDC4cZg1wRGrnsWEWnnnKWiJxujSjYYIz_j6ShSUU/edit#heading=h.xrwlefwptj89

# Golem application Ecosystem

https://docs.google.com/document/d/1Q63K-nLJ4YdJ7t9i-I1L8XAWxJy7S5KgCIsBD-bapb8/edit

https://docs.google.com/document/d/1o8ZM5wXw1rDQdF6AL0T1ODChvJU1hjw5BpWuCP7y6ks/edit#heading=h.amg03dprd080

# Old diagrams
![](https://cloud.githubusercontent.com/assets/483392/20361883/7c41a3ee-ac39-11e6-96f7-8d1c9d233860.png)
![Golem architecture](http://golemproject.net/img/golemschem.png)
