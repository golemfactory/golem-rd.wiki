Maidsafe develop a SAFE Network, open source, decentralized data storage and communication platform. 

Some of their ideas:

* rUDP - reliable UDP with shared sockets
* self-authentication mechanism. There is common storage that anyone cann access. Nodes put inside "passport" to data (key or a set of keys) encrypted with proper key. A special string is stored under value equal to hash from login and salt. User can restore the string known login and salt. Then hash from login + salt + string is a place where encrypted passport is stored. Passport can be read knowing passowrd + salt. Everytime user log out, new random string is created. 
* Valuts = nodes
* MaidNode - manages private data, splits data into chunks
* MaidManager - node that is MaidNode neighbour, manages MaidNodes, verifies PUT and DELETE
* DataManager - node that is data neighbour, manages number of copies in the network
* PmidNode - saves the data
* PmidManager - node that is PmidNode neighbour, check its availability, disk storage, call PUT and DELETE
* Proof of Resource - Data manager create a random piece of data, send it to each PmidNode, with a request to append this data, hash the new data and respond with new value. 
* There should be always 4 copies of each resource. 
* Antiranking is computed taking into account number of lost data divided by available disk space
* DHT library based on Kademlia-like routing tables
* User can get tokens by sharing his hard disk (other people make GET operation on his storage) and use the token by putting files in the network (user make PUT operation). 
* Farming - getting tokens.
* There are additional tokens for app developers. Developer address is stored with the app, everytime someone calls GET on this application, app creator may get some tokens. 
* Tokens have unique ID and are signed by the owner. 
* Token transfer - transfer must be signed by the set of groups of nearest farmers (Transaction managers). 
