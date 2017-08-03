# Cyclic buffer problem

As a reminder: we are dealing with situation where `P` calculates first `k` steps honestly, creating a cyclic buffer of solutions, and then just feeds that buffer over and over as the true solution. If the buffer is long enough, then there are very few places where we can spot the inconsistency in the flow: namely, in the steps where we go from `State_end_of_buffer` to `State_start_of_buffer`.

There are two ideas on how to handle that problem:
 - A: Do something to fundamentally remove the possibility of periodicity of solutions.
 - B: Do something to spot the periodicity and then verify one "cycle" of the solution, to check for these non-valid transitions from end of buffer to the beginning.

## A: Removing the periodicity

While in the general setting of iterating unknown `F` over some data the problem is difficult to solve, it is possible in the special case of artificial neural networks (and in general in the broader class of iterative machine learning algorithms).

The idea is to get `P` to compute different iterations over slightly modified training data.

Basic idea:
 1. We divide the training set to `epoch_num` parts. The division and numbering is done by `R` and known to `P` beforehand. 
 2. We train the model in `k`-th epoch over all but `k`-th parts.
That way, attacker `P` cannot create a buffer, because all training steps are different from each other.

There are some possible problems with that scheme:
 1. That the number of epochs can be too large and removing `1/epochs_num` part of training set doesn't really make a difference.
 2. That the number of epochs is too small, and we are training the model over significantly smaller training set each epoch, reducing quality of training.

We can somehow mitigate these by dividing the training set to `n` parts, where `n` doesn't have to be the number of epochs, and then for `k`-th training step choose `k`-th combination of `n-r` batches chosen from `n` making the full training set, where the numbering of combinations is known beforehand and `n` and `r` have to be chosen by `R` such that the number of combinations is big, every combination differ from every other quite significantly, yet not very much (because if it would, then the quality of training may drop).  
Fortunately, the number of combinations grows exponentially with `r`, so this should be possible.

Mathematically, this is almost equivalent to another technique: shuffling the order of batches in one epoch. If `R` gives the series of permutations of `1 ... num_of_batches` along with the task definition, the epochs are different from each other, so there is no way to create a cyclic buffer.

Abandoning the notion of `epoch`, which doesn't really have any meaning now (because originally one *epoch* was one full pass over whole dataset), we can now think of the training as a series `S` of steps, one minibatch at a time, in some order, visiting the same batch multiple times.

Permuting order of batches in epoch means that `S` has the property that every batch will appear exactly once every `num_of_batches` steps.  
Choosing `n-r` batches from `n` every "epoch" means that `S` is just some series of batches with unknown order.

### Granularity problem
For this whole time I talked about the "step" of `F` as "epoch".
However, it may be the case that in reality we want to train the model for just a couple of epochs - so we can't use the assumption that number of epochs is large.  
Then, we have to reduce our step from "full pass over whole dataset" to something smaller. Since our basic unit of computation is training over one minibatch, and the order of samples in minibatch doesn't matter, we have call a "step" some small number of passes over a number of minibatches. This is the most granular approach we can afford, not losing this defense mechanism against cyclic buffer (ie, introducing irregularity in `S`.)

### Group-less/Monoid-less assumption
We are relying on the assumption that artificial neural networks together with the operation of training is not a group, or even a monoid - that is, the operation `F` (training for one step) is not invertible (nor it is not associative).

Why it is important:
 - If it was invertible and commutative, than attacker would just compute the cyclic buffer and then be able to revert this small difference (un-train some minibatches and train some others).
 - If it was associative, then an attacker would basically be able to train `num_of_batches` model and then compute a sum of them dynamically (a full explanation [here](http://machinelearning.wustl.edu/mlpapers/paper_files/icml2013_izbicki13.pdf))  
However, in the same time there would then be of course no need to use this training scheme, so this assuption is trivially met.


## B: Spotting the periodicity
Fortunately, we constructed `f(B(...))` in such a way, that it makes a decision whenever save a state or not taking into account only the current state(s) value(s) (it is a pseudo-random function with randomness depending only on the seed consisting of current state(s)).

So, with this assumption, it is clear that our `f(B(...))` will ask to save exact same states every buffer iteration, making it easy for us to spot the periodicity.

The attack on this scheme (proposed by: Grzegorz) consist of simply adding some random small number `eps` to every step beyond the first iteration of cycle buffer - then our `f(B(...))` doesn't give us the same answer for every step and we are not able to spot the buffer usage.

Now, we are exploring how to be able to see it anyway, for now abstracting away from any implementation details.

Maybe we can try to use the fact that `F` in most cases doesn't commute with `+ eps` operation, eg `F(x + eps) != F(x) + eps`.
Then, the cyclic buffer assumption that every two consecutive states (except from `State_end` -> `State_start` step) satisfy the equation `F(State_previous) = State_next` is violated.
So, if the F really wouldn't commute, then we can almost always spot the mistake in calculations (not only in that edge case of returning to the beginning of the buffer).
`P` of course would be able to then calculate `F(State_t + eps)` but it doesn't make sense at all, because it is equivalent to just honestly calculating the sequence.

However, in our use cases, `F` almost always is a very nice function (for example, in neural networks, all functions have to be differentiable - to be used with gradient descent algorithm). Then, on a compact set, it is Lipschitz-continuous, which then gives us an upper bound on the value of `| F(x + eps) - F(x) | < L * eps` for Lipschitz constant `L`.

So, we would like to make either:
 * `F` a little more chaotic - if that's the case, then `| F(x + eps) - F(x) |` is large, and if we are, as `R`, checking `P`s work, we can easily spot the mistake. As a verificator, we are getting `(x + eps, F(x) + eps)` and than calculating `F(x + eps)`. If `F` is a little chaotic, then the difference in results is large enough to not be attributed to floating-point numbers rounding etc.
 * `B` a little less chaotic - if that's the case, then the hashes of `x` and `x + eps` are very similar. `P` has to add a quite large `eps` to change hash value - if he doesn't do that, then, since the decision whenever save or not save the state is based only on the state, `f(B(..))` will tell him to save at the exactly same positions in the buffer every cycle, and that will allow `R` to see the dishonesty.
 If `P` does do that - if he adds large-enough `eps` - then the difference between `F(x)` and `F(x + eps)` is large enough to be spotted by us.

### Implementation of less-chaotic `f(B(...))`

For simplicity, let's suppose that we are working with original black-box idea (without considering extended ideas).

The scheme works as follows:  

 1. `P` computes next state `State_t` using full-precision float arithmetic and creates `State'_t` which is the projection of `State_t` into the realm of lower-precision representation (so, for example, if `State_t` was originally in floats, then `State'_t` is in integers). 
 2. Then, he feeds hashes of both representations into `B`.
 3. `B` randomly chooses either of them and computes output based on that hash only. 
 4. Then everything goes as in the algorithm described previously, except that when `P` is asked to save state, he saves both representations.

So, let's suppose we are dishonest `P` that wants to attack the scheme by computing cyclic buffer. As we have said previously, he cannot just feed the buffer into `B`, because then `f` will output `true` every iteration in the same moment, so `R` will see the periodicity. Instead, he adds some small random `eps` to each step state.  
But, he can't add the noise only to full-precision states, because `f` makes decision based on them only in half of the all cases. It means that `P` has to add noise to `State'_t` representations as well.   
But, since they are much less granular, the noise added has to be much greater (in our case - the minimal `eps` `P` would be able to add is `1`.)  
So suppose `P` adds that, `f` is then making decisions at random, so `R` is not able to spot the periodicity of solutions.  
But, at the same time, when `R` is checking solutions, `round(F(State_t + eps))` is different than `State'_t + eps`, because the `eps` in the less-precise state is large - so the cyclic buffer assumption does not hold anymore.

The `int` and `float` here are used just for the sake of example, in the real setting there could be more than 2 - `m` - levels of granularity and output of `B` would be chosen at random, according to some distribution, from these `m` levels.

### Notes

The problem with using lower-precision states is that they will be very similar (identical) to each other when `F` converges - that's why we need also the full-precision states to make the decision.

Currently, I'm focused only on the small number of use cases - namely: statistical models parametrized by a collection of real numbers. Only there I am able to do the "rounding" described here.
But, in the general case, I would like to use some hash function with a "threshold" parameter, which would assign the same hash when values differ by at most "threshold" (presumably with some probability).
Then, it would be possible to use this idea in general setting.