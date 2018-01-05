Node id is a node's public key. Private and public keys are based on ECC (curve secp256k1). 

Messages in Golem network are signed and ecrypted using those public and private keys. 

Additional modifications that can make [Sybil attack](https://github.com/imapp-pl/golem_rd/wiki/P2P-security) more difficult:

1. Registration on smart contract with small deposit. Pros: low cost, Cons: new user may don't want to pay even a small amount. 
2. Registration on Golem website. Cons: ugly, centralized and we'll have to create secure website. 
3. Having some GNT on given account is required. User will only be chosen as a provider / requestor if he have some GNT tokens on its account. Of course they can be moved soon after he is chosen, but it will still require some gas cost. Cons: new user may don't want to buy GNT. It's can be treated as an alternative version of 1. This methods may be applied only to one group of users (requestor, providers, software developers), etc. 
4. Locking some GNT on additional contract is required. Those tokens are going to be locked for specific period of time. 
5. Hashcash-like difficulty. Hash of id should have `x`-zeros at the beginning. `x` = difficulty of the key. Nodes with better ids may be prioritzed. 
6. Sometimes additional human effort (like captcha) is required, but we don't know to how to implement this in our use case. 
7. uPort or other Ethereum based identity scheme. The problem is that uPort right now supports only OS users. 

These methods will not be necessary during first milestones. With properly constructed Kademlia, connecting to the network takes some time, so creating too many identities that are able to connect to the network effectively won't be possible. We may also add some proof-of-work during first connection with new node. 

