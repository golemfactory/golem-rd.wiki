# Sequential task verification ideas
	
## Basic idea
	
It would be nice to have a magic box, to which user would be able to write into, but wouldn't be permitted to change anything that was written.  
In addition, we would like the box to respond, after taking some input, with a hash(salt concatenated with just-taken input), where salt box-internal and not visible to user.
	
If we happened to have such box, then we can implement the verification as follows:
	
  1. `R(equestor)` gives `P(rovider)` a triple `[B(ox), f(unction), D(escription)]`:

  * `B` is the box of the type described above  
  * `f` is a decision function, taking hash and outputting true/false based on some condition happening with known probability `p` (eg, `f` takes a binary hash of length `4` and outputs true if the hash is ending with two zeros - then we know, that, assuming hashes being random, `p=0.25`)  
  * `D` is the task description containing required number of iterations, the function `F` that is meant to be iterated, the input data `State_0`, etc

  2. `P` runs the sequence of applications of `F`, feeding output as an input for the next step.  
  eg, `F(x) = 1/2 x, State_0 = 1`, then `P` runs   
  ```  
  State_1 = F(State_0) = 1/2,   
  State_2 = F(State_1) = 1/4  
  ...  
  State_n = F(State_(n-1)) = 1/(2^n)  
  ```

  3. After each iteration (after computing each `State_t`) `P` feeds the `state_t_hash = hash((State_(t-1), State_t)` into `B`.

  4. `B` runs the pseudocode of  
  ```  
  self.save_to_history(state_t_hash)  
  h = hash(self.salt concat state_t_hash)  
  return h  
  ```  
  Where `salt` is hidden from the `P` (but known to `R`, who created `B`).  
  Then, `if f(h) == False`, `P` resumes the computation of `F`.  
  On the other hand, `f(h) == True` means that `P` has to dump and save the `(State_(t-1), State_t)` pair.  

  It means, that before computing `State_t` `P` won't know if he will have to save it or not - and won't be able to cheat:  
  If `P` cheated and computed some garbage at time `t`, and then got the information that he has to dump&save the state, he wouldn't at this point be able to recompute it honestly and then dump it - because the hash of the previous state is already saved in `B`.

  5. At the end of the computation, `P` sends the steps that he saved, along with `B`, to `R`.

  6. First, `R` checks that the number of steps saved is consistent with probability `p` of function `f` outputting `True` (which is known beforehand, as it is `R` who constructs `f`).

  `R` then can unpack each pair `(State_(t-1), State_t)`, checks if `hash(State_(t-1), State_t)) == Box.history[t]` load the first into memory, run one step of the algorithm and check for himself if he got similar result.[1] He then repeats that procedure for every pair in the results received from P. [2]
  
## Implementation of the magic box ideas  
 
 1. The box is the `R` himself. It works, `P` can't change the state of `R` - but the obvious downside is the communication cost, plus the fact that `R` has to be online during the whole process. Thus, we have to find a better solution.  
 2. The box is the blockchain (or something blockchain-like), which is maintained inside golem. `salt` is the blockchain state after some time (eg. after X minutes, or Y new blocks). `P` then writes State_t to that blockchain, ensuring immutability and then waits for the salt. In practice, `P` would just proceed with computation, keeping the tail of the last n computations, until the `salt` will be available for him, and then save the state or dispose it.  
 Keeping blockchain inside golem could create some overhead, but  
   1. It would be optimized for this particular task, so it shouldn't be too much.  
   2. If this solution (with the magic box) is to be more widely implemented, then maybe the cost would be amortized.  
   3. There is a chance that some form of a blockchain would be needed anyway in the project, for some other tasks, and then this solution would just use existing one.  
 3. Box comes from external provider - it is, for example, implemented on external blockchain, or is kept on a trusted server. It is not quite in line with golem design philosophy of not relaying on trusted third parties, but it may be the easiest to use in practise. Besides, one can hope that these servers would have little incentive to cheat, as their whole business would depend on the reputation (as computation in this case is very cheap, the entry barrier for newcomers is as low as it can be, so the only advantage existing nodes have is their reputation. The response would be that in the case of Really Expensive Computation, the trusted server would be offered a high prize for cheating, which would be worth more than the reputation it has - but then it is trivial for Requestor to use more than one Trusted-Server-Box, so if only the price of the computation doesn't exceed the value of more than half of the trusted servers network, there would always be a way to make the scheme secure)
	

### Problems and notes
	
[1] When we are dealing with almost-deterministic computation (for example -training neural network) floating point rounding can work a little different on every machine. Verification scheme proposed here don't compare hashes of solutions, so it's not prone to rejecting good solution because of epsilon differences resulting from that.  
Moreover, as we are running only small parts (one step) of computation at a time, we are sure we will be very close to the (honest) solution computed on different machine, because we are not facing the problem of accumulating errors.
	
[2] (Grzegorz) It is not clear yet how `P` is supposed to get verification data to `R`. If P would just send the saved states, it would be very easy for `R` to cheat - as the "solution at `time=99`", assuming total numbers of steps to be `100`, is practically equivalent to the final solution, `R` would just claim that there is some error in the data, grab the results and go wihout paying.
	
Solution idea:  
In the special case, when one step of the solution can be computed "locally" - eg. the `F` has such a property, that we are able to compute it over some subset of data. Then `P` doesn't send a list of `[state_t_hash]`, but instead a list of pairs `[(part_of_state_t_hash, state_t_hash)]`, where `part_of_state_t_hash = hash(part_of_State_t)`. Then `P` sends just `part_of_state_t` for verification.
	
Solution refutation:  
If the part_of_state_t would be, for example, random 10% of the whole solution, then it is trivial for R to just request 100x bigger task and the with high probability have almost whole original task sent for verification.
	
Comment:  
Actually, the same problem appears in rendering. The user is able to request a task consisting of 10x10 grid of his originally intended task, so when the verification data is set to be 10% of the whole task, the dishonest requester has a high probability of getting the whole result for free, for verification purposes.
	
Solution for rendering:  
(Grzegorz) Solution for rendering case can be to just set the limit on how much data can `R` get from `P` for verification. Eg if we just set the size of data the be 100px, then no matter how big (if significantly bigger than 100px) the task, `R` would have to run a unmanageable number of tasks to be able to harvest the whole solution that way.
	
Solution:  
Unfortunately, the solution for rendering can't be really converted to general purpose solution working for other tasks, as in each case the structure of task and output data is different. However, it would still be possible to design a way to do verification in special cases (as, for example, when we are restricting ourselves to neural networks, we can easily set the number of parameters to 100). The bigger problem is how to compute part of the solution (as with neural networks - it is not really doable).
	
TODO - other approaches:  
Read something on zero-knowledge proofs, as the problem is an instance of it - then it would be possible to test it on P machine and the problem with calculating part of the solution disappears.  
Also, maybe there is a way to somehow design the swap to handle this type of situation.  
Also, maybe some form of precommitment from R, on agreeded beforehand set of tests could be possible.
	
##  Extended idea
	
The obvious problem with basic idea is that we need to have access to the magic box.
	
But, maybe we can lower the requirements on the box itself, cutting out the need for immutability and the secrecy of salt in `B`. We will, however, be forced to pay a computational price for that.
	
Now our `B` is a function, taking `n` hashes and returning a new hash.
	
Then, `f` takes the hash and outputs a list of booleans (with the same probabilistic requirements as before - eg. that if the hash is random, than the probability of having True at any position is some known value `p` - in other words, `f` is a random vector with probability distribution equal to product of uniform distributions).
	
The algorithm is, as follows:
	
 1. `P` calculates the sequence of steps `[Step_t]`, always keeping in memory last `n` steps.  
 2. `P` puts the hashes of these tail `n` steps into B.  
 3. `B` returns a new hash, which `P` puts into `f`, getting info about which states to save.  
 4. If `P` was cheating and he did not calculate these steps, which `f` requested, he can't just calculate and save them, because the hashes will change, so `f` will, with high probability, ask him for another states.  
 5. When `P` finishes computation, he sends all the hashes and saved states to `R`, which checks if the number of them is close to what he was expecting, and then proceeds with checking each of saved states.
	
The problem is, `P` can calculate only a part of the solution honestly, and the rest will be just garbage. Then, if `f` asks him to save the states he hasn't calculated, he just changes some bits in garbage part and tries again - trying until `f` asks for (maybe a subset of) the states he had calculated.
	
*So, our main problem is to somehow prevent the user from using the `f(B(...))` too many times.*
	
So, to create a function which cannot be run too many times.
	
### Limited-number usage box implementation ideas
	
 1. Using the box is computationally expensive:  
 if cost of using `B` is `x`, then `x` has to satisfy the inequality  
  `Expected(number of tries when trying to cheat on f(B(...))) * x > cost_of_honestly_calculating_F`  
 So, `B` has to be constructed dynamically, taking into account the cost of calculating `F`. (**TODO do actual estimation here - it seems like the cost factor will less or equal to `2` - eg. `B` should cost less than `F`**)
	
 2. As before, `B` can be (in this simpler form, without saving the hashes) calculated by R or by secure server or by ethereum-like blockchain.
	
 3. **TODO it seems like there should be some already developed ideas on how to make limited-number-of-usages-function, will have to read about it**
	
### Problems and notes
	
Problem #1:  
(author: Łukasz) (it affects both the basic and extended idea) What if `P` will calculate a cyclic buffer of solutions? In other words, what if `P` will calculate the first `k` steps honestly, and then will just cycle through these, like
	
`x_1, x_2, x_3, ... , x_k, x_1, x_2, ...`
	
The main problem is that if the buffer is large enough, there is very little places where the calculation is done wrong - eg, in the places `x_k, x_1`.
	
Solution idea:  
But, our decision if the state has to be saved or not depends only on the state (+ some tail) and maybe on `salt`. Then, we would trivially detect that we have received the exact same copies of steps, which would be a signal to do some more verification - or just mark the solution as wrong.
	
Solution refutation #1:  
(author: Grzegorz) Dishonest `P` can construct a sequence of solutions as  
`x_1, x_2, ..., x_(k-1), x_k, x_1 + eps, x_2 + eps, ...`  
Where `eps` is some small random number different for every step.
	
Hashes can be then very different, because of chaotic behavior of `B`, so we can't see the regularity of results, because the `f`, which decides which states to save, will, with high probability, choose a distinct (in a sense of index modulo cyclic buffer length) set.
	
Refutation #1 defense :  
[Here](https://github.com/imapp-pl/golem_rd/wiki/Cyclic-buffer-problem)
	
Problem #2:  
Let's suppose that we have found an algorithm which allows us to see the (possible) repetitions of states.  
But then, how can we know that the problem is with the dishonest `P` using cyclic buffer and not with the `F` itself - being (quasi-)periodic, chaotically oscillating or just converging?  
In machine learning domain, it is very often the case. As it is shown [here](https://lossfunctions.tumblr.com/image/129854058417) - the dishonest `P` would just cut off the `F` when it stabilized and pretend nothing happened after that, when the truth is that only after a number of stabilizing periods the function actually converges.
	
Solution idea:  
(author: Grzegorz) Actually, it is not very much of a problem. The dishonest `P` would have to know that he can do a cut off, then hot swap the algorithm with his preprepared version, yielding the buffer etc. He probably would have to construct a new function for detecting and hot-swapping data for every task, because it would have been difficult to do automatically.  
(comment: Jacek) Also, we are not designing a perfect scheme, because even then there would probably be bugs in the software itself. So, in this case we can safely assume that doing that would be more difficult than breaking some other part of a system.
	
**TODO** But, ultimately, security by assumed laziness of attacker is not the way scheme should work, so it's better to think about some real solution to that problem.  
Some very speculative thoughts:  
 1. Maybe somehow introducing randomness in the process in a way which prevents old solutions from being used?   
 2. Maybe the solution must include an information from `B`, which is a result of the whole previous history. This information would have to be tightly embedded in the State_t, in a way that prevents from changing it without re-calculating the solution itself.  
 3. Maybe a machine learning model learning to differentiate between honestly-cyclic and dishonestly-cyclic solutions?  
 4. Maybe someone else thought about it?
	

 ## Other
	
 Any feedback on the ideas presented here (eg. there is an attack which invalidates scheme) or comments on accessibility of the writing (eg. it is not understandable at some point) is very welcome. 
 Please send it to Jacek Karwowski <jacek@golem.network>.