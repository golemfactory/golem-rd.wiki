_copied from: https://github.com/imapp-pl/golem_rd/issues/71_

**Requirements**

1. Newly announced tasks should
    *  be received by large number of  providers (preferebly all, but if it’s not possible than ~10 number of expected provider number should be sufficient);
    * be distributed in a way that won’t cut out some providers from information about task.
    *  Announcement of new task is not too expensive, ie. all costs connected with task announcement + payment shouldn’t be higher than 5% of task value.
    * Information about task should have TTL and task announcement should not be valid after this task. 

2. Information about task header should be sufficient for provider to make estimation about expected ROI of computing it.
    *  This mean, node should know what is the worst case scenario time of computation. 
    * There should be also clear information about remuneration function, eg. min, max, avg payment, payment method, risk of being note chosen as a payee (in case of redundancy).

3. See above. Generally we assume that providers want to choose tasks that allows them to earn as much as possible for as short computation as possible. 
     *  Users may want to modify their Golem apps to implement better mechanism, but they may have tools for proper time / cost / machine performance on this type of tasks estimation. 
4.  Requestor wants to choose providers that will compute the task as cheaply and quickly as possible.
    *  Requestor must know what is the maximum time of computation . 
    * Requestor must know what is the maximum price for computation (including transaction costs). 
    * Requestor should be allowed to choose between speed and cost of computation.
5. Subtasks should be distributed in a way that 
    * allows network to quickly react on errors / offline nodes
    *  don’t add long additional syncing periods to task computation time. 
    * Is proporitional to machine performance on this type of tasks (not crucial requirement, but good to have). 
6. Requestor should not pay too much if there are not enough providers to compute given tasks, ie. if the task cannot be computed if the number of providers is too little, requestor should not pay more than 2% of task value. 
    * Requestor may want to choose what is the minimum and optimum number of providers for this task. 
7. System should react as quickly as possible for providers that that go offline / return wrong results.

    * Maximum cost for requestor may not increase because of this. 
   * Maximum timeout for requestor may increase, but not significantly

8. Same requirement as in 7.

9. Requestor should be allowed to cancel tasks

    * Requestor that cancel task must pay provider for the work that was done up to this point + additional compensation for all providers. 

10. Requestor shouldn’t be allowed to pause tasks. 

11. Requestor going offline should not break the protocol if he goes online quick enough, to accept results and pay for work (this time should be proportional to whole task timeout).

