## Raiden + Golem
Raiden allows for very cheap microtransactions. If Raiden goes live and exchanges start to support it, we can use it to transfer GNT very cheaply.

### Raiden + Golem's atomic swap
Raiden uses pay-to-hash payment channels. We can use keccak(secret+i) as our KDF. This makes our atomic swap compatible with Raiden. Other issue is - can we punish provider that does not release the secret if we are using Raiden? Answer is - yes. We just use usual "publish challenge, verify challenge by contract, wait for deadline, punish if deadline not met, disarm challenge if secret is published".

### Q&A
* Q: `providers are sinks, requesters are sources - flow of money is unidirectional and channels will become depleted`  
  A: if requester got his GNT via Raiden (e.g. from shapeshift), provider would want to cash out GNT to ETH/BTC/USD at some point to pay his bills. His GNT can be transferred via Raiden to some exchange (shapeshift or other), reversing the flow  
* Q: `bootstrapping of a payment channel to provider requires someone to put money into this channel, generating money-time cost`  
  A: This cost should be should be considered by requester as a part of price when choosing providers. Provider can decrease a cost of making business with him by making sure that he can be reached via Raiden easily.  
* Q: `how often we would have to close Raiden channels?`  
  A: you need to open a channel when you are starting to use Golem; you are closing a channel **only** if your counterparty goes offline (IMHO we may even choose not to close them unless counterparty is offline for extended period of time). If you want to pay out your GNT you just send it via Raiden to exchange  
* Q: `I want to send some GNT, but my payment channel to Raiden is depleted`  
  A: according to @czepluch you can add more coin to Raiden payment channel at any time and this functionality is already implemented  

## Raiden links
* https://github.com/yoursnetwork/yours-channels/blob/master/docs/gentle-lightning.md  
* http://www.blunderingcode.com/a-lightning-network-in-two-pages-of-solidity/  

## Some LN links
* Original [LN whitepaper](https://lightning.network/lightning-network-paper.pdf).  
* [Original talk](https://www.youtube.com/watch?v=8zVzw912wPo) by authors. Explanation of basic HLTC and economical analysis for network.  
* [General concept talk](https://www.youtube.com/watch?v=wIhAmTqXhZQ) by authors.  
* [Network balancing talk](https://www.youtube.com/watch?v=-lgYYz3y_hY). Single funded channels.  
* Routing in LN. [Flare](https://medium.com/@BitFuryGroup/the-bitfury-group-releases-white-paper-flare-an-approach-to-routing-in-lightning-network-8bc263dcdc92#.rmr1xr38k) algorithm. (AFAIR Raiden also wants to use it)  
* Flare algorithm [first test](https://lists.linuxfoundation.org/pipermail/lightning-dev/2016-September/000614.html).  
* Single payment channel performance test. 1000qps on 70ms latency link with batching and async transaction processing.
