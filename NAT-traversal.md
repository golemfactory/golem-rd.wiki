![Simple mindmap of different NAT traversal techniques](https://github.com/imapp-pl/golem_rd/wiki/pics/nat_traversal_techniques.jpg)

# UPNP

UPnP users Simple Service Deiscover Protocol (SSDP), protcol based on HTTPU (HTTP using UDP). Both Ethereum and Bitcoin uses miniupnp implementation. 

Dictionary:
* Devices - physical devices that implements UPnP
* Services - service that are available on devices
* Control point - centrum which managae devices and ask to get access to services
* Media renderer - can download media and send them to the user
* Media server - can stored media and send it to other devices

## Literature
* [UPnP in Python for the Maemo Platform](http://www.seas.upenn.edu/~cse400/CSE400_2009_2010/final_report/Goldberg.pdf) - review of implementations in Python

## Implementations
* http://brisa.garage.maemo.org/
* https://pypi.python.org/pypi/Coherence/0.6.6
* https://code.google.com/p/miranda-upnp/ 
* https://github.com/jrydberg/natmap/tree/master

# Hole punching

Some stats from literature: 
* 82% of NATs supports UDP-hole punching
* 64% of NATs supports TCP-hole punching

Other protocols: SOCKS, MID-COm, HIP, FARA, IPNL, UIP, DOA. 

Python library to check NAT type: [pystun](https://github.com/jtriley/pystun)

Different NAT types:
* Full-cone NAT - address_i:port_i is mapped to address_e:port_e. You can send messages in both direction using this mapping. 
* Address restricted NAT - internal sender can receive message on port_e only if it has previously sent message to the sender address
* Port restricted NAT - internal sender can receive message on port_e only if it has previously sent message to the sender address and port
* Symmetric NAT - in previous cases usually port_e = port_i. In this case always random port is chosen. For NAT-puching some heuristics for trying to guess the number (based on non-perfect pseudorandomness) may be used, but they rarely work. 

## Literature
* [Wiki](https://en.wikipedia.org/wiki/NAT_hole_punching)
* [Wiki about NATs](https://en.wikipedia.org/wiki/Network_address_translation#Methods_of_port_translation)
* [Peer-to-Peer Communication Across Network Address Translators](http://pdos.csail.mit.edu/papers/p2pnat.pdf)
* http://vilkeliskis.com/blog/2010/12/08/how_to_establish_a_p2p_connection.html
* https://gist.github.com/koenbollen/464613


## UDP Hole punching

Implementation of TCP via UDP (UDT): http://udt.sourceforge.net

Classical NAT-punching requires additional server with which both clients behind NAT have open connection. Server keep their private and public addresses and ports. When A want to send bessage to B, he sends the request to the server. The server sends him back private and public address to B and asks B to try to connect to private and public address of A. A and B try to connect with each other (on both private and public addresses). If they are in the same network then they will manage to connect on private address. Connection on public address may be successful or not, but it would be slower than private connection (so private connection is prefered). 
If A and B are behind different NATs then private connection will end up with failure or node may connect to different node in private network (should be drop after unsuccessful verification). Public connection may be succesfful if NATs have typical settings. If A sends message to B than internal address will be added to NAT and connected with external address, so B message will delivered to A without problem. 

To keep UDP session active, nodes have to send "keep alive" message from time to time (a dozen or so seconds)

[How to Establish a P2P Connection](http://vilkeliskis.com/blog/2010/12/08/how_to_establish_a_p2p_connection.html)
[Proof of Concept: UDP Hole Punching](https://gist.github.com/koenbollen/464613)

## TCP Hole punching

[Python TCP Hole Puncher](https://gist.github.com/thirtythreeforty/11231280)
[TCP Hole Punching on Stackoverflow](http://stackoverflow.com/questions/8819118/tcp-hole-punching)

To make it work a socket with SO_REUSADDR is needed. The problem is that this option works differently on different operation system. 

It requires to have 4 open sockets on the same port (to listen, to communicate with S, to communicate with B's public address, to communicate with B's private address) 

Success of operation depends on sending and getting messages in the right moments and right operation system. Some operation system don't answer ACK to SYN, but instead they open anew socket or accepting it as an answer. The "right moment" is when two SYN messages are sent in almost same moment and get to the other side NAT after the holes have been created. Connect ends with failure then, but the real connection is done anyway. 

Different approach: only B tries to contact with A. It fails but the hole should be created. B closes the connection with S and starts listen on the port that it previously use to connect with S. S informs A about new hole and asks A to connect with B. Problmems: holes are open only for some time also it takes some time to close a connection. Additionally new connection with S has to be made every time. 

[QP2P](http://holest.com/index.php/qp2p-nat-traversal-and-peer-to-peer-system.html) - commercial nat puching software


# Connection reversal
Let's imagine that node A is behind NAT and B isn't. If A wants to contact B, he's able to do it directly. If B wants to contact A it uses well known server S with which A has connection. 

# ICE (Interactive Connectivity Establishment) 
https://en.wikipedia.org/wiki/Interactive_Connectivity_Establishment

https://tools.ietf.org/html/rfc5245


# STUN (Simple Traversal of Utilities Through NAT)
https://en.wikipedia.org/wiki/STUN

 https://www.ietf.org/rfc/rfc3489.txt

Python implementation: https://pypi.python.org/pypi/pystun


# TURN  (Traversal Using Relays around NAT) 
https://en.wikipedia.org/wiki/Traversal_Using_Relays_around_NAT

https://tools.ietf.org/html/rfc5766

Python implementation: https://github.com/node/turn-client

It can be used with UDP and TCP, works well with symmetric-NAT. 


# NATPMP (NAT Port Mappig Protocol) 
https://en.wikipedia.org/wiki/NAT_Port_Mapping_Protocol

Python implementation: https://github.com/yimingliu/py-natpmp

Implementation description:
 http://blog.yimingliu.com/2008/01/07/nat-pmp-client-library-for-python/

Slightly outdated algorithm supported by Apple that is implemented in some routers. Not very safe, so it's often replaced with PCP today. 

# PCP (Port Control Protocol)
https://en.wikipedia.org/wiki/Port_Control_Protocol

Python library : https://github.com/libpcp/pcp

PMP successor from 2013. Uses UDP and communication between NAT and firewall. 

# JXTA
XML-based protocol for P2P connection that can be made despite Firewalls or NATs
* ERP (Endpoint Routing Protocol) - find paths in p2p network
* RVP (Rendezvous Protoocl) - broadcast information to a group of peers
* PRP (Peer Resolver Protocol) - protocol used to send message to the specific peer (group of peers)
* PDP (Peer Discovery Protocol) - protocol for getting information about new peers
* PIP (Peer Information Protocol) - protocol for getting information about other peers state
* PBP (Pipe Binding Protocol) - used for opening pipe's with other peers or creation of virtual communication channels with other peers. 

