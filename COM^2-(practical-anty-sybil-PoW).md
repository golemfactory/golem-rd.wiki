https://arxiv.org/abs/1708.01285

### Overview
COM^2 works assuming following:
* broadcasts work (since they work in both Bitcoin and Ethereum)  
* attacker possesses less than 1/5 of computational power of network (this is a parameter)  

### Analysis details
* Math proofs are complicated. There is a lot of free variables. At least one variable was not defined.
* Banning concept from the paper is unnecessary. All nodes that rejoin the network in new round should provide entrance fee.  
* Because of uncertainty surrounding network time, during election nodes should rely on Ethereum to cement their committee membership.  
* C. members might be subject to lots of additional work and network bandwidth. They might be reimbursed on Ethereum if we will use it to hold authoritative list of committee members.  

#### Entrance fee
Node connects to committee members, delivers PoW where difficulty is equal to T/B. Committee signs this PoW for current round. B is a parameter that allow to determine how much CPU time attacker needs to spend to trigger new Round.

#### Single Round Puzzle
Committee counts arrivals and departures (of honest nodes). If |new nodes| > |old nodes| / 3 then new round is started. Committee agrees upon and broadcasts random number R. All nodes are expected to generate Hash(R, pub_key) < N within the timeout and deliver it to committee members. Committee signs, confirming that message was delivered on time and replies with signature. Nodes use this signature to proof that they are valid. Nodes that does not own such signature are considered untrusted by the algorithm.

#### Committee election
Committee members broadcast heartbeats. If committee membership is dwindling, c.m-s agree upon random number and publish it via broadcast, thus starting election. In a case when c.m-s don't form a quorum, external observer can publish a challenge on blockchain for c. to demonstrate ability to achieve consensus. If c. fails to do so during n blocks after challenge, than n+1th block hash is new R, and election is started.
During election all nodes generate proofs (hash(pub_key, R)) and broadcast it. Incoming proofs are evaluated 

#### 

### COM^2 Q&A