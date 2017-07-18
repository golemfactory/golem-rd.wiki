# Solution for cyclic buffer

As a reminder: we are dealing with situation where `P` calculates first `k` steps honestly, creating a cyclic buffer of solutions, and then just feeds that buffer over and over as the true solution. If the buffer is long enough, then there are very few places where we can spot the inconsistency in the flow: namely, in the steps where we go from `State_end_of_buffer` to `State_start_of_buffer`.

Fortunately, we constructed `f(B(...))` in such a way, that it makes a decision whenever save a state or not taking into account only the current state(s) value(s) (it is a pseudo-random function with randomness depending only on the seed consisting of current state(s)).

So, with this assumption, it is clear that our `f(B(...))` will ask to save exact same states every buffer iteration, making it easy for us to spot the periodicity.

The attack on this scheme (proposed by: Grzegorz) consist of simply adding some random small number `eps` to every step beyond the first iteration of cycle buffer - then our `f(B(...))` doesn't give us the same answer for every step and we are not able to spot the buffer usage.

Now, we are exploring how to be able to see it anyway, for now abstracting away from any implementation details.

Maybe we can try to use the fact that `F` in most cases doesn't commute with `+ eps` operation, eg `F(x + eps) != F(x) + eps`.
Then, the cyclic buffer assumption that every two consecutive states (except from `State_end` -> `State_start` step) satisfy the equation `F(State_previous) = State_next` is violated.
So, if the F really wouldn't commute, then we can almost always spot the mistake in calculations (not only in that edge case of returning to the beginning of the buffer).
`P` of course would be able to then calculate `F(State_t + eps)` but it doesn't make sense at all, because it is equivalent to just honestly calculating the sequence.

However, in our use cases, `F` almost always is a very nice function (for example, in neural networks, all functions have to be differentiable - to be used with gradient descent algorithm). So, even if we assume just that it is continuous, then on a compact set it is Lipschitz-continuous, which then gives us an upper bound on the value of `| F(x + eps) - F(x) | < L * eps` for Lipschitz constant `L`.

So, we would like to make either:
 * `F` a little more chaotic - if that's the case, then `| F(x + eps) - F(x) |` is large, and if we are, as `R`, checking `P`s work, we can easily spot the mistake. As a verificator, we are getting `(x + eps, F(x) + eps)` and than calculating `F(x + eps)`. If `F` is a little chaotic, then the difference in results is large enough to not be attributed to floating-point numbers rounding etc.
 * `B` a little less chaotic - if that's the case, then the hashes of `x` and `x + eps` are very similar. `P` has to add a quite large `eps` to change hash value - if he doesn't do that, then, since the decision whenever save or not save the state is based only on the state, `f(B(..))` will tell him to save at the exactly same positions in the buffer every cycle, and that will allow `R` to see the dishonesty.
 If `P` does do that - if he adds large-enough `eps` - then the difference between `F(x)` and `F(x + eps)` is large enough to be spotted by us.

## Implementation of less-chaotic `B`.

**TODO** I currently focused only on the small number of use cases (namely: rendering and statistical models parametrized by a collection of real numbers) - in general, in the method is customizable, but the work of customization must be done case-by-case.

The scheme works as follows:
(number of pictures):