https://arxiv.org/abs/1708.01285

### Why is this any good?
This approach allows nodes to generate PoW only when network goes though changes - which is different from other PoW approaches. In situation where nodes last long, rounds of PoW generation happen very seldom. This is a good match for Golem, after all we don't want to waste CPU time on stupid stuff.

### Overview
COM^2 assumptions:
* broadcasts work (since they work in both Bitcoin and Ethereum)  
* sybil node is defined as a node that does no possess particular amount of CPU power (parameter)  
* attacker possesses less than 1/5 of computational power of network (this is a parameter)  

### Algorithm and notation
![alt text](https://latex.codecogs.com/gif.latex?S_{old}) - set nodes at the beginning of current epoch  
![alt text](https://latex.codecogs.com/gif.latex?S_{t}) - set of nodes at present time *t*  
![alt text](https://latex.codecogs.com/gif.latex?R) - seed of crypto puzzle  
![alt text](https://latex.codecogs.com/gif.latex?T) - target of a crypto puzzle  
![alt text](https://latex.codecogs.com/gif.latex?\beta) - scaling factor of crypto puzzle for entrance fee  
![alt text](https://latex.codecogs.com/gif.latex?pk) - public key  
![alt text](https://latex.codecogs.com/gif.latex?sk) - private key  

#### Entrance fee
Node connects to committee members, delivers PoW where target is set to ![alt text](https://latex.codecogs.com/gif.latex?T/\beta). Committee signs this PoW for current round. Since public keys of committee members are known, nodes use this signature to proof that they are valid. Nodes that does not own such signature are considered untrusted by the algorithm. Value of ![alt text](https://latex.codecogs.com/gif.latex?\beta) determines how much CPU time attacker needs to spend to trigger new Round.

#### Single Round Puzzle
Committee counts arrivals of all nodes and departures of honest nodes. If ![alt text](https://latex.codecogs.com/gif.latex?|(S_{t}&space;\cup&space;S_{old})-(S_{t}&space;\cap&space;S_{old})|>=|S_{old}/3|), committee agrees upon and broadcasts random number ![alt text](https://latex.codecogs.com/gif.latex?R). All nodes are expected to generate ![alt text](https://latex.codecogs.com/gif.latex?hash(R,&space;pk,&space;nonce)&space;<&space;T) and deliver it within the timeout to committee members. Committee signs, confirming that message was delivered on time and replies with signature of proof.

#### Deciding on new elections
Committee as a group broadcasts signed (group signature of quorum) heartbeats. If committee membership is dwindling, c.m-s agree upon random number and publish it via broadcast, thus starting election. In a case when c.m-s can't form a quorum, external observer can publish a challenge on blockchain for c. to demonstrate ability to achieve consensus. If c. fails to do so during n blocks after challenge, than (n+1)th block hash is new R, and election is started.

#### Committee election
Network agrees on new ![alt text](https://latex.codecogs.com/gif.latex?R) (see above). During
election all nodes generate proofs
![alt text](https://latex.codecogs.com/gif.latex?Candidate=hash(R,&space;pk,&space;nonce))
and broadcast it. Every node evaluates incoming proofs and does not forward inferior ones.
If target number of committee members is set to k, hashing function codomain is [0, 1)
than scoring function is
![alt text](https://latex.codecogs.com/gif.latex?Score(Candidate)=\frac{i+1}{k}&space;-&space;Candidate) for i in [0..k)
such that ![alt text](https://latex.codecogs.com/gif.latex?\frac{i}{k}=<Candidate<\frac{i+1}{k}).
If node observes that it's proof is best for some value of ![alt text](https://latex.codecogs.com/gif.latex?i),
it publishes this proof on the blockchain. Contract accepts if new value of proof for
![alt text](https://latex.codecogs.com/gif.latex?i) is better than one seen before for this
round. At some block number, election is considered finished and nodes elected form a
new committee. Old committee is considered disbanded.

#### Committee signatures
This approach requires committee to sign group messages for the rest of the network. This should be done via Tendermint (so all of c.m-s see the process). As for crypto itself I propose three possibilities.
* collection of K signatures attached to message (simple and dumb)
* BLS signatures (they are robust, which is very important here)
* CoSi (Schnorr multisignatures) (they require additional protocol, which is a minus)


#### Committee coordination
Committee should agree on how many nodes are in network. Some c.m-s might be controlled by attacker (=> be byzantine). Those members might try to sign sybil node's entrance fees without notifying rest of committee about new arrival, thus never triggering round puzzle and violating system properties. Since number members is known (we should make it constant) we can use Tendermint to coordinate members counting and election triggering. 

##### Tendermint
Tendermint is [known to be quite robust](https://jepsen.io/analyses/tendermint-0-10-2). Graph of connections between validators does not need to be complete (important for nodes behind NAT). Tendermint does not handle validator (aka committee member) departure by itself. This should be done by application (COM2 implementation).

#### Codex of Honest Committee member
If honest node detects problems it should stop taking part in process of signing of signature of a heartbeat.

### Protocol messages
P2P messages:
* new round (R, t)
* round pass (signed PoW valid in this round)
* entrance fee
* bad entrance fee
* single round puzzle
* bad single round puzzle
* candidate PoW
* committee group heartbeat

Ethereum transactions:
* new round (R, t)
* candidate PoW
* challenge
* committee group heartbeat

Tendermint transactions:
* new node proposal (PoW)
* departure
* heartbeat proposal
* election proposal

### COM^2 Q&A
* Q: What will happen if majority of committee members will go offline (get DDoSed)?
  A: Without quorum committee is not able to sign a heartbeat. New election will be started by any of the observers.
* Q: Can external attacker achieve quorum in committee by attacking its members?
  A: No, this is not possible. Quorum size is hard-coded and does not depend on number of members being online.
* Q: Throughput of committee during single round puzzle?
  A: Yes, this is a major factor that limits scaling in terms of network size. Fortunately we do not care about latency of proof -> proof reception -> signature generation -> signature delivery process. We can optimize heavily in the direction of throughput.
* Q: Limits of scalability of this PoW network?
  A: Network size is limited by throughput of committee during single round puzzle. It is tunable by actual complexity of puzzle (more complicated puzzle requires larger time window which means that committee will be able to process more messages).
* Q: How expensive is this network in terms of handling it's writes to Ethereum (gas)?
  A: Quite cheap actually. Elections are triggered only when too much of committee members goes down (or gets corrupted). Each election should cost below USD0.2 (15 * [50k](https://docs.google.com/spreadsheets/d/1n6mRqkBz3iWcOlRem_mO09GtSKEKrAsfO7Frgx18pNU/edit#gid=0) at 1GW; people who want to race others may pay extra). If we will add reimbursement for those nodes, we should add 15 GNT transfer costs (around USD0.3 at current prices).

### Notes on paper
* Math proofs in paper are complicated. There is a lot of free variables. At least one variable was not defined.  
* With growth of committee size we gain some resilience but we will also lose some throughput since coordination cost grows with size. Elect fixed size committee instead of logarithmic sized one.  
* Banning concept from the paper is unnecessary. All nodes that rejoin the network in new round should provide entrance fee.  
* Because of uncertainty surrounding network time, during election nodes should rely on Ethereum to cement their committee membership.  
* C. members might be subject to lots of additional CPU work and network bandwidth. They might be reimbursed on Ethereum if we will use it to hold authoritative list of committee members.  


### Additional resources
* https://github.com/imapp-pl/golem_rd/issues/127
* presentation: https://docs.google.com/presentation/d/1CWqWUTwMklmKApYLqzQbUwPgE-W9ZyM0PIGtCBpnId0/edit#slide=id.p
* implementation recommendations and rationale: https://docs.google.com/document/d/1-Oteu4smu_8wVWmLIj_RZe7xOsJA6k624zYE9aPX9N0/edit#
