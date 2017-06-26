### General

hash - output of cryptographic hash function  
preimage - input that corresponds to particular hash  
requestor - Golem node that buys computation  
provider - Golem node that sells computation  
task - large computational job, defined and announced by requestor  
subtask - piece of a task  
input - blinded subtask; single subtask can correspond to one or more inputs   
output - result of processing of an input by provider  
result - computed subtask  
race - see [this](https://github.com/imapp-pl/golem_rd/wiki/Work-amount-measurement-by-fair-sampling-ex-ante)  
griefing - behavior that is not profitable (inside the system) which generates losses for other participants  

### Benign failures
Hardware failures that causes unresponsiveness, eg. hard drive failures, CPU overheat. 

### Byzantine fault tolerance

Byzantine fault tolerant system is a system that enables Byzantine faults, ie. arbitrary faults (lies and missinformation). 

### Sybil attack

Attack based on using many identities by one node. 

### Verifier's dilemma

Rational miner doesn't know if it's better to validate transaction and get behind other miners in PoW or to get ahead by accept them without verification and risk producing invalid blocks.