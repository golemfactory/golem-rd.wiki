Atomic swap aka payment puzzle

This is a scheme (by Alex Leverington) that allows provider and requestor to exchange output of computation for money (GNT).

Details are here: https://docs.google.com/document/d/16J1DC5WNxscNke5yKGupA7aDLzEHUP9fkxY_F7EX804/edit

Current problems:
* punishment process for attacking encryption scheme involves AES_DECRYPT operation on Ethereum, which is not implemented and might be prohibitively expensive  
* it is not really atomic - provider may attack the scheme by delaying the secret (preimage) reveal. Thus additional incentive is needed to prevent him from doing this. Timeout on payment signature might be enough