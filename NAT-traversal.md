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

