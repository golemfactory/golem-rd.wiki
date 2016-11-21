#General description
## Motivation

Golem is decentralized, there's no supervising institution, so we need  a mechanism that monitors nodes behaviours in the network and broadcast information about negative and positive collaborations. Trust in P2P network was a topic of many scientific publications, but only a small part of them can be directly applied to our model. Typical solution are used in networks that have DHT and with an assumption that at the beginning there are well-known supernodes with a default high trust level. 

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

## Time-dependence

## Selection hreshold

## Peer Selection

# Responses

## Incentives and punishments

The node that has too low reputation will not be chosen as a provider / requestor. 
Additional ideas:

* if two nodes has approximately the same price / performance value, than a node with higher reputation may chosen
* if the node has too low reputation is disconnected from the network
* if the node has too low reputation his messages are blocked or delayed in the network

