## Motivation

Golem is decentralized, there's no supervising institution, so we need  a mechanism that monitors nodes behaviours in the network and broadcast information about negative and positive collaborations. 

## Numer of rankings

Basically we may need two main rankings, one for providers and one for requestors. We may accept the situation that someone who's a great requestor is a terrible provider and vice versa.


## Identity 

The crucial question is how we identify the nodes in the network. Ranking should be 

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
