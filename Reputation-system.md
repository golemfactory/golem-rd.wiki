# General description
## Motivation

Golem is decentralized, there's no supervising institution, so we need  a mechanism that monitors nodes behaviours in the network and broadcast information about negative and positive collaborations. Trust in P2P network was a topic of many scientific publications, but only a small part of them can be directly applied to our model. Typical solution are used in networks that have DHT and with an assumption that at the beginning there are well-known supernodes with a default high trust level. 

Reputation system must be:
* scalable
* adapted to the dynamic changes
* robust to attacks (especially Sybil attacks)
 
## Model

Trust matrix is constructed with nodes trust levels to other nodes. All the nodes are put in rows, columns. Value in field `ij` is the trust level of node `i` to node `j`. 
Usually we can imagine a generalised trust in the network as an eigenvector of normalized trust matrix. 

In our use case we may need two main rankings, one for providers and one for requestors. We may accept the situation that someone who's a great requestor is a terrible provider and vice versa. Those rankings however are interdependent. Provider's trust should be computed with taking into account requestor's trust from previous interaction. Can we still talk about convergence to one uniform trust vector in that case? 

We should also take into account the fact that values from the requestor-trust matrix may be slightly delayed from the providers-trust matrix - providers probably have to wait for the payments. 

Also - keeping full vector may require to much disk space. Should we limit the number of nodes that we want to keep information about (and slow down convergence and decrease accuracy) or use different data structure - Bloom filters, etc. 

Some typical solutions need an unifrom discrete time that is known to all nodes. What are we going to use? Real time intervals? Ethereum block numbers? 

## Useful materials

1. [TRUST AND REPUTATION IN PEER-TO-PEER NETWORKS](https://crypto.stanford.edu/portia/papers/marti.pdf) by Sergio Marti
2. [Reputation Aggregation in Peer-to-Peer Network Using Differential Gossip Algorithm](http://arxiv.org/pdf/1210.4301v4.pdf) by Ruchir Gupta, Yatindra Nath Singh

# Information gathering

## Identity 

The crucial question is how we identify the nodes in the network. Ranking should be resilient to Sybil attack. 

## Info - sources
Information can be exchanged in P2P networks, decentralized, Kademlia-base but without DHT. 

1.  Node's direct interaction with other nodes, good and bad behaviours that this node was able to witness (see Good vs. bad behaviours section).
2. Information that nodes get from his neighbours in the network 
3. Information from random nodes that are not node's neighbours in the network but with whom connection was created specially for gossiping. 
4. Information saved in smart contract that everyone can easily and quickly access, but are very important to save and update.

## Info - aggregation

Collected data are save in database and can be used between app session. Potential aggregation mechanism that allows to create one trust vector: http://arxiv.org/pdf/1210.4301v4.pdf

1. Data from direct interaction should be save directly, not as a trust but exact stats. For example positive computed: 27, timeout in computation: 3, error in computation: 2, wrong results in computation: 0. 
2. Neighbour shouldn't send direct stats but rather proper trust measure. Same should apply to gossiping nodes. 
3. Smart contract reputation should contain trust vector. 

## Stranger policy

Should we trust unknown nodes? Should they start with completely neutral position or with some trust / distrust? 
Should we dynamically change the stranger trust level based on previous experience with stranger nodes? How exactly?  

Additional idea: Proof-of-interaction, node can be only trusted if it took part is some transactions in the past. 

# Scoring and ranking

## Good vs. bad behaviours

Requester reputation should be raised after:
* tasks he send computed properly and payment was done on time. 

Requester reputation should be lower after:
* he didn't pay on time (or at all);
* he send task that got errors during computations;
* he send task that got timeout. 

Computing node reputation should be raised after:
* he computed properly task.

Computing node reputation should be lower after:
* he send results that doesn't pass verification;
* he didn't send results. 

Those changes should have different weight. 

## Quantity vs. quality

Trust levels = [-1, 1], where -1 means full distrust and 1 full trust, or [0, 1] where 0 means full distrust. 

How to translate good and bad behaviours into trust?

One stupid idea: `T = min(max((a * p - b * n) / max(p + n, m), 1), 0)`
where: 
* `p` - positively computed tasks, 
* `n` - wrongly computed tasks, 
* `m` - max number of tasks, eg. 50 or 100, 
* `a` - computed tasks importance parameter (eg. 1), 
* `b` - wrongly computed tasks parameters (eg. 1.2). `a` should be greater than `b`.

If we want to diverse types of wrongly computed tasks we may use `b1 * q1 + b2 * q2 + ...` insted of `b * q` where `q1` equals to number of computation with reported error and `q2` equals to number of computation with wrong result. Obviously `b2` should be greater than `b1`. 

Better idea - time dependant trust with cooling down: `delta T = (a * p (1 - T) - b * n * T) * T - sigma * T^2`
Where sigma is cool-down parameter. 

## Time-dependence

We want to identify the nodes that are cheating in the network before the loses that they generate are too high.
Too simplify we can assume that one hour of computation is equal 0.05$. We have to indentify cheating nodes before he generates losses equal to 5$.

Potential problem: the payment won't be done immediately after receiving result, but may be slightly delayed. 

We're still not sure if the trust should be permanent or return to neutral with time. First option looks more useful - user may generate a new account, if he wants to start again. 

## Selection threshold
Selection threshold should be set directly by user. Every node with lower level of trust will not be chosen for cooperation. 

## Peer Selection

How generally decision about having interaction between nodes is made? 
1. Market - requestor collects offers for a period of time than chooses the best set of requestors.
2. FIFO - requestor set a maximum price, trust level, minimum performance and maximum number of providers. Every nodes that wants to compute task that fulfills the criteria will become the provider (until n-nodes are chosen). 
3. Something in between - requestor collect offers and in every, relatively short time window chooses the best provider. 

# Responses

## Incentives and punishments

The node that has too low reputation will not be chosen as a provider / requestor. 
Additional ideas:

* if two nodes has approximately the same price / performance value, than a node with higher reputation may chosen
* if the node has too low reputation is disconnected from the network
* if the node has too low reputation his messages are blocked or delayed in the network


# Literature

* [Application of Trust Mechanisms to a Kademlia-Based Peer-to-Peer Network](http://d-nb.info/1063278287/34)
* [Krótkie wprowadzenie do algorytmów plotkujących](http://students.mimuw.edu.pl/SR/SR-MONO/Epidemic.pdf)
* [Dirichlet PageRank and Trust-based ranking Algorithms](http://www.math.ucsd.edu/~fan/wp/pkturstwaw.pdf)
* [Formalising Trust as Computational Concept](http://www.nr.no/~abie/Papers/TR133.pdf)
* [Computational Trust Model and Machine Learning](http://www.bookspedia.info/details/1712/computational-trust-models-and-machine-learning)
* [Gossip-Based Aggregation of Trust in Decentralized Reputation system](ftp://ftp.cs.huji.ac.il/users/jeff/amecc06procaccia.pdf)
* [Adaptive Push-Then-Pull Gossip Algorithm for Scale-free Network](http://home.iitk.ac.in/~ynsingh/papers/AFPTP.pdf)
* [Trust and Reputation in Peer-To-Peer Network](http://crypto.stanford.edu/portia/papers/marti.pdf)
* [From Epidemics to Distributed Computing](http://infoscience.epfl.ch/record/83478/files/EugGueKerMas04IEEEComp.pdf)

## EigenTrust 
[Wikipedia](http://en.wikipedia.org/wiki/EigenTrust) - requires stable network with large number of nodes with good reputation at the beginning. New nodes start with distrust. Main assumptions: distributed computation of eigenvectors for trust matrix

[EigenTrust++ paper](http://www.cc.gatech.edu/~lingliu/papers/2012/XinxinFan-EigenTrust++.pdf) - EigenTrust++ is Eigen Trust modification that claims to be more attack resistant and better in sparse network model.

### Possible flaws in EigenTrust
The value of ![c_ii], i.e. how much the peer trusts itself is not determined in the paper. It is a really important assumption - with ![c_ii_zero] and two peers fully trusting the other peer the computation doesn't converge at all. 

With the assumption ![c_ii_gtzero] the computation seems to always converge, even without pre-trusted peers. Sketch of the proof: we use the fact that all (complex) eigenvalues need to have their modulus not greater than 1 and the equality may only appear for eigenvalue 1. This is shown using the Jordan basis (generalized eigenvectors). The absence of complex eigenvalues of modulus 1 different than 1 is shown by using the triangle inequality.

[c_ii]: http://chart.apis.google.com/chart?cht=tx&chl=c_{ii}
[c_ii_zero]: http://chart.apis.google.com/chart?cht=tx&chl=c_{ii}=0
[c_ii_gtzero]: http://chart.apis.google.com/chart?cht=tx&chl=c_{ii}>0

## Peer Trust
[PeerTrust paper](http://www.cc.gatech.edu/projects/disl/PeerTrust/pub/xiong03peertrust.pdf) - requires pre-trust peers (set of peers with high reputation at the beginning), global rank saved in DHT

## GossipTrust
[Presentation](http://vc.cs.nthu.edu.tw/home/paper/codfiles/jwhuang/201012281302/GossipTrust991228.ppt) - created for networks without (DHT). There are two phases: gossiping and aggregation. After each aggregation phase nodes with highest ranks become powernodes. Unknown nodes have value 0. Global reputation vector should be initialized with `1/n` where `n`is the number of nodes in the network. Global reputation vectors are saved with Bloom filters. 

## Differential Gossip 
[Paper](http://arxiv.org/pdf/1210.4301v4.pd)

Different nodes can have different opinion about another node and it's completelyl fine. 

If node has its own stats about a node it uses only them. 

For unknown nodes, node uses combination of its neighoburs opinion about this node and global rank collected so far.

### Notes on possible flaws
The whole idea, the big picture is clear, the details are not. For instance, it is unclear how exactly a node takes his own opinion into account. Another threat is that when a node is surrounded by malicious nodes, it can be convinced to drop his opinion entirely. Some parameter indicating a certainty of the node's own judgments should be introduced.

## Power Trust
http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.106.6004&rep=rep1&type=pdf

## Trust Overlay Network
http://www.tml.tkk.fi/Opinnot/T-110.7290/2006/HIIT/9_slides.pdf

## P-Grid

Distributed system for storing data, based on the data collected in the system it's possible to predict if node will cheat in the future. Only neighbour opinions are taken into account. 

## Relative Rank

Alternative Relative Rank implementation with RAW algoritm instead of PageRank - [paper](http://dl.ifip.org/db/conf/ifiptm/ifiptm2007/Traupman07.pdf)

## TrustMe

Nodes keeping global rank are chosen on random. Additional mechanism of public keys to save anonymitity, each time someone needs opinion about another peer, he broadcasts a question. Ranking updates are broadcasted too. 

