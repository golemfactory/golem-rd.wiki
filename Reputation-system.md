## Motivation

Golem is decentralized, there's no supervising institution, so we need  a mechanism that monitors nodes behaviours in the network and broadcast information about negative and positive collaborations. Trust in P2P network was a topic of many scientific publications, but only a small part of them can be directly applied to our model. Typical solution are used in networks that have DHT and with an assumption that at the beginning there are well-known supernodes with a default high trust level. 

## Model

Trust matrix is constructed with nodes trust levels to other nodes. All the nodes are put in rows, columns. Value in field `ij` is the trust level of node `i` to node `j`. 
Usually we can imagine a generalised trust in the network as an eigenvector of normalized trust matrix. 

In our use case we may need two main rankings, one for providers and one for requestors. We may accept the situation that someone who's a great requestor is a terrible provider and vice versa. Those rankings however are interdependent. Provider's trust should be computed with taking into account requestor's trust from previous interaction. Can we still talk about convergence to one uniform trust vector in that case? 

We should also take into account the fact that values from the requestor-trust matrix may be slightly delayed from the providers-trust matrix - providers probably have to wait for the payments. 

Also - keeping full vector may require to much disk space. Should we limit the number of nodes that we want to keep information about (and slow down convergence and decrease accuracy) or use different data structure - Bloom filters, etc. 

Some typical solutions need an unifrom discrete time that is known to all nodes. What are we going to use? Real time intervals? Ethereum block numbers? 

## Identity 

The crucial question is how we identify the nodes in the network. Ranking should be resilient to Sybil attack. 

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


## Other solutions 

