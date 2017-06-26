Deterministic computations are very convenient.
* we can do verification by replication  
  *  we don't have to write custom fuzzy metric per application  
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
* use of uninitialized memory (although [kernel zeroes memory](https://stackoverflow.com/questions/6004816/kernel-zeroes-memory) as security measure)  