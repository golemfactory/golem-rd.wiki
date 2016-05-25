## Mining efficiency

Ethereum mining is memory limited.


PU  | Memory | Memory Speed | Power Supply | Max. Hashpower | Efficiency | Relative efficiency | Power Efficiency |
----|-------------------------|------------|---------|------------|--------------|------|--------------|
CPU | RAM DDR3 1600 MHz       |  12.8 GB/s |   200 W |   1.6 MH/s |  28.8 GH/kWh | 100% | 0.15 PLN/kWh |
GPU | AMD R9 280X (theoretic) | 307.2 GB/s |   500 W |  38.4 MH/s | 276.5 GH/kWh | 960% | 1.44 PLN/kWh |
GPU | AMD R9 280X (real)      | 307.2 GB/s |   500 W |  25.0 MH/s | 180.0 GH/kWh | 625% | 0.94 PLN/kWh |

## Task workflow

Requestors buy mining Shares and given Shared Difficulty.

1. The Requestor and the Provider agree about the Shared Difficulty and the price of a Share.
2. The agreement has not timeout, but can be canceled by any side at any time.
3. The Provider starts mining process.
4. The Requestor provides a flow of Block Headers to the Provider.
5. The Provider sends back a stream of found Shares.