# v1.0.1 Transactions

**BSC Testnet Contract address:** 
```solidity
0x26285e5e5e721C59775CBd3D1cE7210A24631dA8
```

| Description   |     Func Selector | Transaction |
|----------|:-------------:|------:|
| **Deployment** | `0x60a03461` |    [link](https://testnet.bscscan.com/tx/0xe35a1ac42fbd89b13d426671a7890d54258d2928175f055d9d0c955a3a2ebf94) |
| **CreateNewPool with `msg.sender` as owner** |  `0x78ed4b90` | [link](https://testnet.bscscan.com/tx/0xc04ba3b10afd4d041510ae0c48c1173eb7696b4ce38912bfd22e293c62a6c497) |
| **CreateNewPool with different signature owners** |  `0x83400c42` | [link](https://testnet.bscscan.com/tx/0x4154db749dc7a6ae972c8125050f66a7949429226f2b2d031c57b4c38679a649) |
| **Invest** |  `0xedcc1c1e` | [link](https://testnet.bscscan.com/tx/0xc63697ec0dcb8c86306da4416eb592b3eebfb8d706701b2b3dc52afa1ea6cb74) |
| **Split (Send `ratio` and `receiver` bytes to LockDealNFT)** |  `0xb88d4fde` | [link](https://testnet.bscscan.com/tx/0x3c58730dc420dbbabae5f8a9772e50d2a54ecaab7b9d7debe5df7c1084db7ed3) |

## Gas comparison between InvestProvider and PoolzBack
In the tests, the gas price was set to **3 gwei**, and the **BNB** price was set to **$700**.

**BSC mainnet PoolzBack address:**
```solidity
0xCc8f6A82Ff034C15dFDAcBcab29F7Ea28C616EF7
```
### Create IDO Pool
| Description   |     gas usage |% Difference| Num Logs | ~USD Price | Transaction |
|----------|:-------------:|------:|------:|------:|---:|
| **Old CreatePool** |  `385,869` |-|3|$0.81|[link](https://bscscan.com/tx/0xf65e405ffb7ca7a51a4b5dd368ef70be6bf5bfe88d6fb8851d99850d4019f381) |
| **CreateNewPool with `msg.sender` as owner** |  `427,955` |+10.89%|3|$0.90|[link](https://testnet.bscscan.com/tx/0xc04ba3b10afd4d041510ae0c48c1173eb7696b4ce38912bfd22e293c62a6c497) | 
| **CreateNewPool with different signature owners** |  `428,992` |+11.17%|3|$0.90|[link](https://testnet.bscscan.com/tx/0x4154db749dc7a6ae972c8125050f66a7949429226f2b2d031c57b4c38679a649) |
### Invest in Pool

| Description   |     gas usage |% Difference| Num Logs | ~USD Price | Transaction |
|----------|:-------------:|------:|------:|------:|---:|
| **Old Invest ERC20** |  `297,256` |-|9|$0.62|[link](https://bscscan.com/tx/0x02cd771c730372ba6b2defc40935afd534aa639b98dbef2f67e93770696fb244) |
| **Old Invest ETH** |  `363,915` |+22.42%|9|$0.76|[link](https://bscscan.com/tx/0x870fdfa16bc8a82229e59676f11e33950af8077906f4f26143801f41034da304) |
| **New Invest** |  `145,512` |-50.96%|4|$0.31|[link](https://testnet.bscscan.com/tx/0xc63697ec0dcb8c86306da4416eb592b3eebfb8d706701b2b3dc52afa1ea6cb74) |