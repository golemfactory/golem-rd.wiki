[Whitepaper](http://enigma.media.mit.edu/enigma_full.pdf)

Decentralized Computation Platform with Guaranteed Privacy. P2P network that allows to run computation on encrypted data. Other important part - it guarantees correctness. They don't have to add application-specific verification step.

> a highly optimized version of secure multi-party computation, guaranteed by a verifiable secret-sharing scheme". 

Enigma uses DHT and blockchain. Part of the verification took place on the blockchain, heavy-computations are run off-chain. Computation proof is put on the blockchain, where it can be verified. Private information are described using private contracts, enhance version of smart contracts writen in script-language created for this project. This language is Turing-complete. 

DHT is modified Kademlia with data persistance and secure communication channels. Additionally, geographically close nodes are prefered. 

Each query (load data, save data, check data) has its own price (like gas in Ethereum). The price should be in theory lower then in Ethereum because computation took place only on a set of nodes (not on all). 

Operations may include additions and multiplications. For Turing-completeness, control flow is added in rather expensive form. For conditional statements involving secret values, both branches are evaluated and for dynamic loops randomness is added to the execution to hide real value of n in for (int i=0; i<n; i++). This may indicate that computational overhead of MPC in Enigma variant is high.

There are some escrows, so the node cannot leave the network just after getting the result.

Enigma does not seem to be a competitor to Golem because of cost of computation. Their own tests (see Figure #4 in paper) show that it's ~5-8 times slower than single-core machine. And they don't position themselves as a market of cheap computer power, but rather as a place where one can sell their data securely (see Applications section)