*NOTE: This page talks about price (price per hour) negotiation. For ex-ante work amount measurement see [[Work amount measurement by fair sampling ex ante]]*

# Motivation
A possibility to receive a payment for the available computing power will be a significant innovation introduced by Golem application.
Transaction system in Golem must allow a flexible and effective association of the offered amount of computing power at a particular moment (supply) with current needs for computer power requested by potential users (demand).
Automatic payment system between the users must work without any central node, be stable, resistant to frauds and allow to make a large number of micropayments.

# Basic concepts
* Main scenario (_ask_): requesting node doesn't set price. He may (we should choose only one): 
    - choose best computing nodes from a list of computing nodes (market scenario).
    - start an auction and choose best offers (auction scenario). 
 The **auction scenario** is probably more suitable to Golem system.
* Optional scenario (_bid_, probably won't be used): requesting node may set price per task, than first nodes who accept price and fulfil requirements may compute it. 
* Quality of an offer of computing node should be counted as a function of price, performance and trust. One idea is to add weights (defined by requester) to all this parameters. Another (probably better) is to optimize price for certain trust level and timeout. Timeout will define required performance - we want to accept only offers from nodes that are able to finish the task in specified time. 
* Computing nodes should consider only offers from requesting nodes that have high enough trust level (and whose id is good enough) and for tasks that they want to support. 
* Requesting nodes should consider only nodes that have high enough trust level (and whose id is good enough). 
* Requesting node should be allowed to set max price that he doesn't want to exceed. 
* Computing node shuld be allowed to set max timeout. He doesn't want to compute task that may be comupted longer than this timeout. 

## Market scenario

We need to define a set of typical benchmarks for different type of tasks. Node that wants to compute tasks of given type should execute all assigned to given task type tests. Than he should publish his offer: benchmark results + price per hour + max timeout. We can share it in the network in the same way that we share tasks right now, ie. actively ask for nodes offers and keep a list of actual offers (with some timeout). We can also push it from time to time to the network.

Pros:
* It will be probably quicker for requester (all offers are available at once). 
* Classical auction algorithms may be used (we're buying computing power). 
* More "intuitive" method. 

Cons:
* List of computing nodes is much longer than a list of tasks. Syncing and keeping it may be difficul and require huge bandwith and memory. Are there any sense of keeping kademlia, if we have to keep all offers anyway?
* Computing nodes state and prices may be short-lived, it will create additional problems with syncing network. 
* Difficultier to implement.

?
* Computing nodes prices may be more varied.

## Auction scenario

Each node should keep a list of known tasks. It may ask for new task all the time (like now) or just push new task to the network. 

Pros:
* List of tasks is much shorter than a list of computing nodes. Syncing will be easier and require smaller bandwith and memory. 
* It will allow to add specific benchmarks to the task. 
* Simpler to implement.
* Connected with Contract Net Protocol.

Cons: 
* Requester will have to deal with many connections coming from nodes that want to pass their offer shortly after broadcasting of a new task. 
* Less intuitive. 
* If we don't allow nodes to withdraw their offer they will loose time because they won't be able to take part in other auctions. If we allow them to do this, we may be forced to repeat auction several times, because there won't be enough number of still interested computing nodes. 

?
* Computing nodes prices should be very similiar.

# Real price negotiation

How we may try to scale the price, so computing users won't lengthen computing time. 

[Price negotation scheme](https://docs.google.com/drawings/d/1YX4FLHLyQhs2gkiUK7lIROVcxjVsYhWEgErrjNOnjEM/edit?usp=sharing)

Task parameters: 
* task timeout
* subtask timeout
* price (?) (per hour? per subtask?)
* number of subtasks (?)
* estimated computing time (?) 
* environment (define benchmark) (?)
* owner performance (?)

Computing nodes parameters:
* price per hour
* performance index on benchmark(s)
* general performance index (?)
* max timeout (?)

Idea:

1. Requesting node prepare estimated computing nodes based on tests (eg. rendering image in a very low resolution) or on its own knowledge (scene like this usually takes him x to render). Then he should choose benchmark that is the most similiar to this task (computational heavy, memory heavy, etc.). 
2. Computing nodes share their performance index on given benchmark and price per hour. Golem may suggest price per hour based on prices of nodes with similiar performance indexes (and trust levels). 
3. Requesting nodes scale his own performance on given benchmark with nodes performance and compute estimated time of compliting subtask by given nodes. He mulitply this value by price offered by nodes and send it back to chosen computing nodes as a proposal. 
4. Nodes may agree to given bid (there is a risk that they will compute the task longer (but no longer than timeout) and they will decide whether they want to take the risk. This bid won't change later. 

# Procedures

Names are based on Contract Net Protocol

1. Announecement Procedure: requester defines task parameters (as many as possible should be filled automatically). Then we have two possibilites:
    - broadcasting new task to the network 
    - just adding it to a list of known tasks if somebody asks for it (implemented). 
2. Announcement Ranking Procedure: computing node chooses task that he likes to compute. Currently he chooses random task that he is able to compute, but maybe he should choose task from node with highest rank?
3. Bid procedure: A computing task send his offer to the requesting node. He may do it as long as the task is set as active (maybe there should be defined expiration time?) 
4. Bid ranking procedure: Requesting node should choose offers that are best for him, probably the offers with best prices for nodes that have performance index which allows to compute task in time. There should be some "auction windows". Node is collecting offers for a within particular timeframe than he chooses a best node from given set. 


# Auctions 

* In auction theory we use metric called _usability_. For requesting nodes usability equals benefit that a user will gain by buying product (computing time) minus product price. For computing nodes usbaility equals payment for computing time minus operational costs (electricity, transfer, etc.).
* We're searching for a set of computing nodes, ie. vector of prices that maximize usability function. 
* We're probably need **reverse auction**. In reverse autction objects compete for persons by lowering their prices. 
* What _bidding rules_ do we have? Ie. who and where may put offer?
    - Computing node to requester after receiving task with price call for proposal.  
    - Requesting node to computing node after seeing computing node cfp. (?)
    - Computing node to requester after receiving task without price call for proposal. (?)
* How do we define _resource_? It may be unique, unimodular, continuous? What is our resource? It may be computing time or a subtask that should be computed. 
* How do we define _offer_? It may be restricted with time (we may share computing power only at night) or geographical location (for exactly we want to compute only on computers located in Europe)?
* How do we define _auction_ type? It may be one-shot, time-contineous, repeatable, iterrable, dynamic, open cry, sealed bid, ... (many more). 
* How do define _prices_ type? It may private or common. Probably we should choose private. 


### Wellman's "Auction protocols for decentralized scheduling"
Wellman is writing mainly about scheduling mechanism that should have four properties:

1. _Self-interested agents can make effective decisions with local (private) information, without knowing the private information and strategies of other agents._
2. _The method requires minimal communication overhead._
3. _The method reaches closure in reasonable time and at reasonable computation expense._
4. _Solutions do not waste resources. If there is some way to make some agent(s) better off without harming others, it should be done (ie. it should be Pareto optimal solution)._

Problems with those properties may be solved by _market-oriented programming_. MOP means that we define agent activities in terms of resources required and produced, reducing agent's decision problem to evaluating the tradeoffs of acquiring different resources. Tradeoffs = market price. Markets are naturally decentralized. Communications should be limited to the exchnage of bids and prices between agents.

Ascending auction mechanism:

1. Agent send bids to indicate their wilingness to exchange gooods.
2. Auction may post price quotes - summarized information about the status of price-determination process. 
Steps 1 and 2 may be iterated. 
3. The auction determines the allocation and notifies the agents. 

* _bid price_ is the highest bid in the auction so far. 
* _ask price_ is the bid price + epsilon, if bid price is defined or just any price, if the bid price is undefined. 

Combinatorial Auction Protocol

Combinatorial auctions take place when user are allow to propose their offers not for a single unit but for a combination of goods. Computational problem for combinatorical auction is NP-complete. Generalized Vickrey Auction (GVA) is an combinatorical auction mechanism that allows to find optimal solution. For single-unit problem it can be done in efficient time m^2 * log m or m^3 * log m, where m is a number of agents, however for mulit-unit problem it is NP-complete. 

Scheduling mechanism, however, is not really very representative for Golem so proposed in the paper solutions: ascending single-good markets and the GVA may not be best for as. 


### Wellman's "A market oriented programming enviornment and its application to distributed multicommoidty flow problems"

This paper is about distributed planing system. In this system, agens' individual plans are used to produce a plan for the whole system. There is described implementation of solution for multicommodity flow problem. 

Mechanism of tatonnement (walrasian auction) is an auction where each agent calcluates its demand for the good at every pice from a vector of initial prices. Based on this auctioneer iteratively adjust the prices. This method allows to achieve equilibrium (but not in general).

We should also check if _agent-oriented programming_ may be useful in Golem. 

### Bertsekas' Auction Algorithms For Network Flow Problems

Naive auction algorithm: algorithm ends when all agents are assigned to an object. At the beginning of each iteration a set of unassigned agents is chosen. Each agent chooses a product that maximize his utility function and computes a bidding increment for this object as the difference of best object value and second best object value. If this object was assigned to different person, this person's status is changed to unassigned. 

Gauss-Seidel auction algorithm- only one unassigned agent is chosen at each iterration. 

Jacobi auction algorithm - all unassigned agents are chosen at each iterration. 

Auction algorithm - bidding increment must be higher than given epsilon. 

**Reverse auction** (important for Golem!) is an auction where objects compete for persons by lowering prices. This auction forms can solve the symmetric and asymmetric assignment problems and inequality-constrained assignment-like problems, more efficientlyl than forward auction. 

# Questions

In which way offers should be distributed?
* get_tasks
* get_nodes (with benchmarka as a parameter)
* maybe both ?

***

Literature that may be useful:

* Wellman, Michael P. et. al. [Auction protocols for decentralized scheduling](http://ai.eecs.umich.edu/people/dreeves/dexter/pubs/GEB-00.pdf),. In:Games and Economic Behavior, 271-303.
* Wellman, Michael P. [A market-oriented programming environment and its application to distiributed multicommodity flow problems.](http://ai.eecs.umich.edu/people/wellman/pubs/jair93.pdf). 
* Bertsekas, Dimitri. [Auction algorithms for network flow problems: A tutorial introduction.](https://dspace.mit.edu/bitstream/handle/1721.1/3233/P-2064-24690022.pdf?sequence=1)
* Bertsekas, Dimitri. P. [Linear network optimization: algorithms and codes](https://books.google.pl/books?hl=pl&id=7i3XQVNkJqIC). Chapter 4 [Auction algorithms](http://web.mit.edu/dimitrib/www/LNets_Chapter%204.pdf).
* Shoham, Yaov, Kevin Leyton-Brown. [Multiagents systems: Algorithmic, game-theoretic and logical foundations.](http://www.masfoundations.org/mas.pdf). 
* [Contract Net Protocol](http://www2.ensc.sfu.ca/research/iDEA/courses/files/Contract%20Net%20Protocol1.pdf) - standard transaction protocol in mulit-agent systems
* [An Introduction to MultiAgent Systems](http://coltech.vnu.edu.vn/httt/media/courses/AI++/Tai%20lieu/TLTK.pdf)
* Smith, Reid, [The contract net protocol: a high level negotiation protocol for distributed problem solving.](http://www.reidgsmith.com/The_Contract_Net_Protocol_Dec-1980.pdf).
