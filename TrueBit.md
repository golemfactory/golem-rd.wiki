## TrueBit ##
TrueBit allows to automatically verify **deterministic** computation using Ethereum.

## As potential method of verification ##
We might use it to automatically verify tasks, and, as a corollary, have a strong on-blockchain signal for reputation calculation.

Pros:  
1) on-chain source of truth about someone's behavior  
Cons:  
1) we need additional code for each task definition to perform individual steps of computation in Solidity  
2) it's an expensive protocol  
3) it requires multiple parties computing particular subtask  
4) it requires additional steps even if we do not enter verification stage of protocol  
5) it works only for deterministic computations  

It might look like this (this writeup is based on judges blogpost, not on truebit announcement). Points 1 and 2 are obligatory, even in case when everything goes smoothly.  
1) at least 2 persons compute task  
2) they all publish (commit-reveal?) summaries of tasks in place accessible by Ethereum contract (on blockchain, on sidechain or on IFPS in future)  
3a) requestor accepts computations and pays money; EOT  
3b) there is a conflict [requestor does not pay to provider X for whatever reason]  
4) cheated provider or cheated requestor begins verification stage by placing a bond  
5a) if other side does not answer the challenge it is considered to be a loser; EOT  
5b) other side answers the challenge, also provides a bond  
6) both sides play iterative game on Ethereum (binary search) which allows to determine who is cheating  
For details see Sources below.  

**Sources:**

* [Smart Courts with Stupid Judges](https://blog.ethereum.org/2016/02/17/smart-contracts-courts-not-smart-judges/)
* [TrueBit announcement](https://medium.com/@chriseth/truebit-c8b6a129d580#.f9ifplcly)
* [Truebit whitepaper](https://people.cs.uchicago.edu/~teutsch/papers/truebit.pdf)