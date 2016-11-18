Maidsafe develop a SAFE Network, open source, decentralized data storage and communication platform. 

Some of their ideas:

* rUDP - reliable UDP with shared sockets
* self-authentication
* Valuts = nodes
* MaidNode - manages private data, splits data into chunks
* MaidManager - node that is MaidNode neighbour, manages MaidNodes, verifies PUT and DELETE
* DataManager - node that is data neighbour, manages number of copies in the network
* PmidNode - saves the data
* PmidManager - node that is PmidNode neighbour, check its availability, disk storage, call PUT and DELETE
* Proof of Resource - Data manager create a random piece of data, send it to each PmidNode, with a request to append this data, hash the new data and respond with new value. 
* Antiranking is computed taking into account number of lost data divided by available disk space
* DHT library based on Kademlia-like routing tables
