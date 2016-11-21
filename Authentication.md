Node id is a node's public key. Private and public keys are based on ECC (curve secp256k1). 

Messages in Golem network are signed and ecrypted using those public and private keys. 

Additional modifications that can make [Sybil attack](https://github.com/imapp-pl/golem_rd/wiki/P2P-security) more difficult:
* Registration on external smart contract with small deposit
* Hashcash-like difficulty. Hash of id should have `x`-zeros at the beginning. `x` = difficulty of the key. Nodes with better ids may be prioritzed. 
* Sometimes additional human effort (like captcha) is required, but we don't now to how to implement this in our use case. 

These methods will not be necessary during first milestones. With properly constructed Kademlia, connecting to the network takes some time, so creating too many identities that are able to connect to the network effectively won't be possible. We may also add some proof-of-work during first connection with new node. 