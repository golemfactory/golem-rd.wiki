## Lightwallet
[Light wallet in Go](https://github.com/zsfelfoldi/go-ethereum/wiki/Light-Ethereum-Subprotocol-(LES)) On 30/06/2016, the public test phase for the Ethereum Light Client has started.

Other [[Ethereum backends]]


## Micropayments

### Payments channels

Jeff Coleman: _State chanells (...) interactions which could occur on the blockchain, but instead get conducted off of the blockchain, without significantly increasing the risk of any participant_.

Payments channels are usually useful, when two parties have many succeeding micropayments between them, eg. paying for each downloaded kB of data (between downloading user and service provider), for accepting forum post (between forum owner and moderator), for clicking on ads on one's website (between advertiser and website owner). There are three main steps:
1. Creating a channel (with locking escrow for both parties). 
2. Making transactions off-chain
3. Submiting final state to blockchain. 

Difficulties: someone must be only to send appropriate state (if other side tries to submit the old one), it may be the user or someone else who has access to signed off-chain state updated. 

Peter Todd: _Micropayment channels can be extended to arbitrary numbers of parties using a nearly completley untrusted hub, greatly decreasing transaction fees and greatly increasing the maximum number of financial transactions per second that Bitcoin can support._

_Using a nearly completely untrusted hub we can allow any number of parties to mutually send and receive Bitcoins instantly with near-zero transaction fees. Each participant creates one or two micropayment channels with the hub; for Alice to send Bob some funds Alice first sends the funds to the hub in some small increment, the hub sends the funds to Bob, and finally the hub gives proof of that send to Alice. The incremental amount of Bitcoins sent can be set arbitrarily low, limited only by bandwidth and CPU time, and Bob does not necessarily need to actually be online. The worst that the hub can do is leave user's funds locked until the timeout expires._

**Gnosis** must use off-chain transaction to allow bets on short-time predictions. 

**HydraChain** 

HydraChain is an extension of Ethereum, that allows to create private and consortium chains. It uses Ethereum API. It has its own byzantine tolerant consensus protocol that doesn't use proof-of-work but depends on register set of validators.
Validatators are voting for blocks, their decision is final (there are no forks or reverts). Block times are very short but new blocks are produced only when needed (there are new transactions). 

No more than 1/3 of validators in the protocol must be byzantine. The proposer of a block is byzantine (by round-robin algorithm). Voting is done in rounds. In a given round proposer is creating a new block and validators are voting for that block. Round may end when 2/3 of validators have voted. 

Hydrachain seems to be created for small private blockchains when all voting nodes and their number is well known to all nodes. It doesn't seem to fit to dynamic high scale network like Golems. It may be used for tests but not in a live version of a network. 

**Lightning network**

Bitcoin instant, high-volumen anyone-to-anyone micropayments system. Two users don't have to have micropayment channel opened between them to make payments, they just need to find a path of opened channels between them. It uses new bitcoin op code: OP_CHECKLOCKTIMEVERIFY (bitcoin fork required). 

Problem: "finding route", how to this effectively is ignored in papers. 

There are currently few implementation, but all of them are in an early stage. 
Hashplex current implementation _is in its infancy_. There are 4 parts: server, channel, user interface and lightning routing. JSON-RPC is used for inter-node communication and user communication. Routing is implemented as routing table that sends payment over multiple hops. It listens for new open channels and protopagates update of routing table. Right now payments propagation to the next hop is not secured by HTLC.

Thunder network has HTLC implemented but no idea how to solve routing problem. 

Chris Pacia: _If more than 50% of transactions fail to find a route, the lightning network will actually result in more on-chain bitcoin transactions than just paying people directly._

**UPDATE** Very limited implementation of Flare routing results in 80% success rate in large scale test on AWS.

**Sources (general):**
* [Payments channel Jeff Coleman blog post](http://www.jeffcoleman.ca/state-channels)
* [Payments channel resources](https://github.com/utxo/wheels/wiki)
* [Universal Payments Channels](https://gist.github.com/jtremback/058daafe1116435b6a2e)

**Sources (Bitcoin):**
* [Micropayments channels in Bitcoin](https://bitcoin.org/en/developer-guide#micropayment-channel)
* [BitcoinJ code](https://github.com/bitcoinj/bitcoinj) - Java library for working with bitcoin protocol, supports bitcoin micropayment channels. 
* [BitcoinJ documentation](https://bitcoinj.github.io/#documentation)
* [Near Zero fee transactions with hub-and-spoke micropayments](https://www.mail-archive.com/bitcoin-development@lists.sourceforge.net/msg06576.html) bitcoin development post by Peter Todd. 
* [A Fast and Scalable Payment Network with Bitcoin Duplex Micropayment Channels](http://www.tik.ee.ethz.ch/file/716b955c130e6c703fac336ea17b1670/duplex-micropayment-channels.pdf)

**Sources (Lightning network):**
* [Official Lightning Network site](https://lightning.network/)
* [Lightning network slides](https://lightning.network/lightning-network.pdf)
* [Lightning network whitepaper](https://lightning.network/lightning-network-paper-DRAFT-0.5.pdf)
* [Hashplex](https://github.com/hashplex/Lightning) - Lightning network implementation (in Python), _current implementation is very naive (trusting, slow, unsecured)._
* [Thunder network implementation](https://matsjj.github.io/) - _My current estimate for OP_CLTV and OP_CSV activation is around Q3 2016. (...) there are many unresolved problems like routing that are open for discussion_
* [Protocol for lightning development](https://github.com/ElementsProject/lightning) - 
* [Lightning network skepticism by Chris Pacia](https://chrispacia.wordpress.com/2015/12/23/lightning-network-skepticism/?)
* [Large scale Flare test on AWS](https://lists.linuxfoundation.org/pipermail/lightning-dev/2016-September/000614.html)

**Sources (Ethereum):**
* [HydraChain](https://github.com/HydraChain/hydrachain)
* [Gnosis state channel forum topic](http://forum.groupgnosis.com/t/how-offchain-trading-will-work/63/6)
* [Gnosis state channel code](http://pastebin.com/fbCt9V3P)

# Interesting contracts
* BTC Relay (https://github.com/ethereum/btcrelay) - Ethereum contract for Bitcoin Simplified Payments
* Ethereum Alarm Clock (http://www.ethereum-alarm-clock.com)  - wake up the contract at specific hours for payments (no 100% guarantee though)

# Nat traversal 

No NAT-punching, UPnP from miniupnp

There is no need for direct connections, so NAT-punching is not necessary. Direct connection with specific nodes should be implemented with Whisper, but those messages can be routed. For sending messages with higher anonymity Tor-like mechanism are planned to be used. 

