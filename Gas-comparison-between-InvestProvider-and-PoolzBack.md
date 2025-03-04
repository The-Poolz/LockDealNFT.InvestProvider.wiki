# InvestProvider and PoolzBack Gas Results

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

| Description   |     ~gas usage |% Difference| Num Logs | ~USD Price | Transaction |
|----------|:-------------:|------:|------:|------:|---:|
| **Old Invest ERC20** |  `297,256` |-|9|$0.62|[link](https://bscscan.com/tx/0x02cd771c730372ba6b2defc40935afd534aa639b98dbef2f67e93770696fb244) |
| **Old Invest ETH** |  `363,915` |+22.46%|9|$0.76|[link](https://bscscan.com/tx/0x870fdfa16bc8a82229e59676f11e33950af8077906f4f26143801f41034da304) |
| **Invest v1.0.1**  |  `145,512` |-51.05%|4|$0.31|[link](https://testnet.bscscan.com/tx/0xc63697ec0dcb8c86306da4416eb592b3eebfb8d706701b2b3dc52afa1ea6cb74) |
| **Invest v1.1.0**  |  `424,150` |+42.72%|9|$0.91|[link](https://testnet.bscscan.com/tx/0xb09c9cebe39193e3104472cb6e124dfe42e5d83851cd5965787a4216ceccdb81) |
| **Invest with double sig (cancun evm)** | `397,879`|+33.85%|9|$0.85|[link](https://testnet.bscscan.com/tx/0xbc067c9527ca852b0e2cfa1afc71ecf92536424dc4e9afe34333e76f4f687377) |
| **Transfer directly to vault (cancun evm)**| `375,626`|+26.38%|9|$0.78|[link](https://testnet.bscscan.com/tx/0xa8b61616f5648b1e6c1a94eeee400e47b905221ea0328ed16f4b5ee3278c06d7) |
| **Invest v1.2.0**| `222,106`|-25.28%|4|$0.48|[link](https://testnet.bscscan.com/tx/0xab05fedf6b35f74801c9252a4a17b6930c4cab741716fb6b527ed1e935d618c6) |
| **Invest v1.2.1**| `226,184`|-23.91%|4|$0.48|[link](https://testnet.bscscan.com/tx/0x5f6497851a76c414a8ae639980c069465b3a7066e197001506ecc7307d8d8af3) |