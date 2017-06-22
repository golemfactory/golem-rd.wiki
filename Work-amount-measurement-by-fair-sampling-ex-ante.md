*For price negotiation (per-hour) see [[Transaction system]]*

This page talks about proposed mechanism of measuring real amount of work needed to execute subtask ex-ante. It also includes a mechanism to economically stimulate fast task competition. It assumes that price per hour is already defined. **Please note that this approach to measurement is broken - "reverse tragedy of commons" argument is flawed, sampling does not improve things**

# Motivation
*A priori* estimation of amount of work per subtask by requestor is very imprecise and introduces incentive to cheat by lowering estimate. Other problem is - it is very hard to choose subtask timeouts a-priori. 

## Algorithm
1) inputs published in hidden form (it's impossible to tell which inputs correspond to the same subtasks), i.e. as hashes  
2) providers and requestor (computation members) generate random number X as a group; secrets are committed, but not revealed  
3) secrets are revealed, number X is computed  
4) input ordering is derived as a function of number X by every computation member  
5) initial assignment (1 input per provider) is defined as a function of X  
6) as soon as provider finishes the work, it takes next item in a queue (or some other nice way of assigning tasks *I have a feeling that this is a byzantine problem*)  
7) when all computation is finished, next random number is decided (using pre-images OR hash of next Ethereum block OR combination), which determines which subtasks' execution time is used as measurements of time Z needed to do average subtask. Percentage of subtasks used in this sampling is small! This time Z is can be multiplied by amount of outputs computed by particular provider to determine how much he needs to be paid  
8) Those of outputs that are delivered as last N and their execution time is larger than average * 1.2 are considered to be laggards. They are penalized (they are billed with discount - 20% or more).  

## Nice properties
1) real amount of work is measured  
2) there is motivation to finish work fast  
3) algorithm works great when number of inputs is equal to number of providers

## Problems
1) Implementation might be complicated since BFT parts are involved.  
2) Might require reputation, although point-to-point reputation might be enough.  

### Why does this work?
a) Providers have incentive to do more inputs and to publish proofs of outputs ASAP. They avoid withholding publishing since this means no more work gets assigned. Withholding publishing means direct profit only if this particular output execution time will be used when doing sampling. There is no way to guarantee this. This can be seen as a *tragedy of commons* scenario used for advantage of requester.  
b) Providers don't withhold publishing because they get penalized as laggards.  
c) Provider has no way of knowing if output that he is computing will be finished in next second. Failing the input means not getting paid for work already done.  

### Why doesn't this work?
a) Q: Process of assignment of inputs to providers that finished their work and want to do more work seems to be byzantine. A: This might be fixed with help of Tendermint or other BFT replicated state mechanism   
b) Q: Who exactly measures execution time? Signal propagation means that members of computation have different frames of reference. Requester have a reason to cheat by lowering measured time, providers have a reason to cheat by increasing measured time. A: Same as above - time between assignment and delivery of proof of computation can be put into a BFT replicated state   
c) Q: If there are more inputs in queue, providers are motivated to publish fast. If there are no more outputs, this motivation is gone. There is a chance that FAST providers will still gamble and take those inputs though, hoping to finish before other, slower nodes and be paid 100% of price.   
d) Q: Provider can work on multiple tasks simultaneously, publishing output as late as possible.  
A: If provider is slow he will just not get picked by requestor next time.  
e) Q: Group of colluding providers ("cartel") will effectively override a "tragedy of commons" scenario. A: Not really. Every member of "cartel" does not lose benefits provided by "cartel" by leaving it.

## Other consequences
*Prerequisites*:  
* Subtasks are assigned by network (otherwise sybil attack that drives cost of subtask down is possible)  
* Payment is done after all computation is done  
  Price per task is known only after:  
      - all subtasks are completed  
      - all subtasks are validated  
      - sampling is done  

This means that atomic swap transaction can either be signed late in the protocol * OR *
requestor signs transaction that deals in shares, not GNT. First approach means that amount of temporarily unpaid CPU time of provider is proportional to n/k, not 1. Second means that contract on Ethereum will need to convert shares to GNT - this removes compatibility with Raiden and is very murky waters ATM.
