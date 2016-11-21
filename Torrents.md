# NAT Traversal 

[Implementing NAT Traversal on BitTorrent](http://www.cmlab.csie.ntu.edu.tw/~franklai/NATBT.pdf). They used second method - asyncronous send request and disconnect. 
Exact code: https://github.com/kenorb-contrib/BitTorrent/blob/master/BitTorrent/NatTraversal.py

Torrents that claims that they support NAT-traversal
* BitComet - commercial client with very bad reputation, banned by private trackers, NATPMP
* BitLord - commercial client with even worse reputation, BitComet / Deluge copy with additional advertisements, break GPL, blocked by private trackers
* BitTorrent v6 - NATPMP
* Deluge - NATPMP
* KTorrent - ?
* Meerkat - commercial software
* Mi-torrent 2.0 beta - NATPMP, commercial software
* OpenSwarm - ?
* qBittorrent - NATPMP
* Tixati - commercial solution
* Tonidotorrent - commercial solution
* Transmission - UPnP (miniupnp), NATPMP (miniupnp)

So "NAT-traversal" for torrents basically means support for NATPMP. 

