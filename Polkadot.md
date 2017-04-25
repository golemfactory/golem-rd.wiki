[Website](polkadot.io)

Polkadot is _heterogenous multi-chain_ architecture created by Gavin Wood. The aim is to separate canonicality and validity in consensus. 

It uses parachains, ie parallelised chains, data-structures hosted on relay-chain. Polkadot is a set of independent chains with pooled-secuirty and trust-free interchain transactability. 

There are four main roles in the system:
* collator - providers block candidates for validators
* fisherman - monitors validators and reports bad behaviour to another group of validators
* nominator - approves validators. It's a stake-holidng party which contributes to the security bond of a validator. 
* validator - seal new blocks on the Polkadot network. Validators must have high deposit (but it can belong to their nominators). 

It can be also implemented differently with only two roles:
* basic validator
* availability guarantor
