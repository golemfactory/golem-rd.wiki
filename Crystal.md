Decentralized reputation system for Ethereum. 
[Website](http://www.getcrystal.net/)

Description from Matt Goldenberg (one of the developers)
> It's split into two parts, the first is "values-based" or "identity-based" reputation based on Nodes rating eachother, and call tell which nodes are honest.
> The second part is a "skills-based" or "output-based" reputation. In this type of reputation, you can input several metrics like latency, uptime, dropped jobs, and calculate reputation based on those numbers.
> Both forms of reputation are attack resilient, decentralized, and portable - you get the benefit of reputation not only from your app, but can use the information from every other Dapp that's doing outsourced computation, so the nodes in your network come pre-validated.

[Bitcointalk thread](https://bitcointalk.org/index.php?topic=1609118.0)

[Whitepaper](https://drive.google.com/file/d/0B8jXV0W-_NcWdWxaTnhheG5vUkk/view?usp=sharing)

**Reputarchy** - a mechanism that allows to create a credible reputation metrics that masure an individual's values and skills. 

Values are represented as registered in repositry **value tags** short text representations with a longer description. For every value tag there's associated **value score** that is between 0 and 1. Value scores are computed using [Relative Rank](http://dl.ifip.org/db/conf/ifiptm/ifiptm2007/Traupman07.pdf) and [EigenTrust++](http://www.cc.gatech.edu/~lingliu/papers/2012/XinxinFan-EigenTrust++.pdf) (Sybil-attack resisteance versions of the Eigen Trust). 

Eigentrust++ adds to EigenTrust concept of "feedback similarity" also keeps track about how many feedbacks a peer has received. Additionally it creates thresholds for trust propagation. 

**Affinity score** - score that represents average score of core values of given community



