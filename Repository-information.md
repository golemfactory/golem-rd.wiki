# General workflow
1. Create your own branch from develop / work on it
2. When it's ready create a PR & mark it with label "needs review" 
3. PR can be merged if it passes tests on three CI systems and 2 people give approval


# Github labels

## Active
*  Planning
    * In progress - things that we’re doing this week
    * Planned - things that are planned for the next release
    * Important - this is critical issue and we should work on it as soon as possible
* Type
    * Up-for-grabs - easy things that 
    * Bug - things that are broken or work in a different way than expected
    * Enhancement - new features 
    * Protocol changes - this issue causes changes in protocol and will require version update
* Area
    * Ci & tests - things connected with continuous integration, quality assurance, automatic tests
    * Cleanup - refactoring, changes in style, general code cleanup
    * Ethereum 
    * Verification 
    * User interface 
    * Use cases - issues connected with specific use cases, blender, lux, ml, etc. 
    * Security
    * Reputation
    * Monitor
    * Network
    * Optimization - stuff that will speed up things, reduce resource usage, etc. 
    * Resources
* OS
    * Windows
    * Linux 
    * Macos
* State
    * Duplicate - issues & tasks that were duplicated
    * Got-issues - wrongly defined issues, PR that was not accepted because of the problems but can be fixed 
    * Feedback-needed - open questions, problems, stuff that should be discussed
    * Rejected - this issue will not be fixed, it’s not relevant, we don’t like the idea, it’s not possible, etc. 
    * Needs-review

## Removed tags:
* Accepted - was used only to PR and was sometimes misleading
* Design - design tasks that should be moved to golem_rd
* Docs - this label was not used anyway. May be reintroduce when needed
* Help wanted - use feedback-needed, review-needed or up-fo-grabs instead
* Wontfix - use rejected instead
* Question - use feedback-needed instead
* Python-3.6 - we may reintroduce it if it’s still needed
* Organisation - name changed to “ci & tests”
* Invalid - use rejected instead
* Merge_asap - use important instead
* Task api - we will need a better tag for this

## Additional tags on golem-rd
* Design - for general design: models, interfaces, algorithms etc. 
* Hardware-abstraction
* Other solutions - research about other projects, companies, technical solutions etc. 
* Privacy - privacy related research
