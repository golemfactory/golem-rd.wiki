[Kademlia: A peer-to-peer information system based on the xor metric](https://pdos.csail.mit.edu/~petar/papers/maymounkov-kademlia-lncs.pdf)

Kademlia in Ethereum
> The parameters chosen for kademlia are a bucket size of 16 (denoted k in Kademlia), concurrency of 3 (denoted alpha in Kademlia), and 8 bits per hop (denoted b in Kademlia) for routing. The eviction check interval is 75 milliseconds, request timeouts are 300ms, and the idle bucket-refresh interval is 3600 seconds.
> Dodatkowo wszystkie operacje są podpisywane przy pomocy krzywej eliptycznej (secp256k1). 
> Connections are established via a handshake and, once established, packets are encapsulated as frames which are encrypted using AES-256 in CTR mode. 


Kademlia Entangled (Python implementation:
* k = 8
* alpha = 3
* timeout = 5s
* refresh_timeout = 1 h
* packet size = 8192
