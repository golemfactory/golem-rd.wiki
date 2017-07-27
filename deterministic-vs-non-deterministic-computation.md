[investigation and tools developed by @marmistrz](https://github.com/imapp-pl/golem_rd/wiki/determinism)

Deterministic computations are very convenient.
* we can do verification by replication  
  *  we don't have to write custom metric per application  
* we can [verify-before-swap](https://github.com/imapp-pl/golem_rd/wiki/Verification-of-computation#verification-before-result-delivery) results of computation which greatly reduces amount of needed trust between parties  

Ways to make non-deterministic computations deterministic (_this list is very speculative_)
* replace `/dev/urandom` with custom seeded PRNG  
* replace userspace time with logical time  
* floating point operations (hardware dependent?)  
  * countermeasure: make sure that architecture is the same; processor family is the same etc  
  * countermeasure: use GPUs of the same type in single task  


Sources of non-determinism that are probably harder to remove. Application that use those might be hyper-optimized or/and buggy  
* threads interleaving  
  * allow application to use only one core (expensive, but still scales)  
  * Comment: Even if multithreaded program is executed using only one core, and you do things listed above, you cannot guarantee that threads run in the same order every time; it may depend on IO operations response time which are non-deterministic
* use of uninitialized memory. Although [kernel zeroes memory](https://stackoverflow.com/questions/6004816/kernel-zeroes-memory) as security measure, it does not really help because you can't really know if you will receive a new zero'ed page or the old page you've been already using. Which amounts to one bit of entropy. Other possible source of entropy is reordering of reused, non-zeroed pages.


**More about floating point non determinism:**

Excellent summary from gamedev industry - [Is it possible to make floating point calculations completely deterministic?](https://gafferongames.com/post/floating_point_determinism/)

From BOINC:

https://boinc.berkeley.edu/trac/wiki/HomogeneousRedundancy
https://boinc.berkeley.edu/trac/wiki/ValidationIntro

For scientist's who really wants to dig into- [What Every Computer Scientist Should Know About Floating-Point Arithmetic](http://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)
