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