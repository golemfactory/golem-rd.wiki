## New methods for transaction system
Checklist:
* What is the minimal amount that makes transaction cost-efficient (gas-cost lower than 5%)?
* What is the maximum number of providers that make the payment cost-efficient?
* Does this system discriminate new users (adding new field with non-zero data is more expensive than existing data modification)?
* How quickly can we check that payments was done? 

## Methods
* one time payments  
* batching  
* batching with SaaS intermediaries
* lottery  
* [[atomic swap]] one time payments  
* [[atomic swap]] with 1-1 payment channel  
* [[atomic swap]] with [[Raiden]]  

## Repositories
 * [Ethereum payments used in Golem](https://github.com/imapp-pl/ethereum-payments))
 * [Micropayments whitepaper](https://github.com/imapp-pl/golem-micropayments-whitepaper)
 * [Contract](https://github.com/imapp-pl/ethereum-contracts)

## Docs
Comparison of gas costs of some methods of payments
https://docs.google.com/spreadsheets/d/1N7jXgG68qEbaqA-6qxGBv4gfTYa874Q9YIl8IX8FegY/

Chances of getting 80% of expected income in lottery:
https://docs.google.com/spreadsheets/d/1oeYmwq00Xu091GiuR-IUDaJkefVkLL9UvXo2fwxcmgw/

Old version of micropayments whitepaper on Drive (for historical purpose only):
https://docs.google.com/document/d/12ED-9tqI2FtFAIuoPigCOWVokBiopN6UM5-EVRFwBrM/

