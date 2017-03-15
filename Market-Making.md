Work in progress. See [this](https://github.com/bokkypoobah/TokenTrader/wiki/GNTTokenTrader-And-GNTTokenTraderFactory#market-maker-operations) or the token information (right hand sidebar) in the meantime.

<br />

---

Notes
* Choose between TokenSeller (GNT) and TokenTrader (fully ERC20-compliant, NOT GNT)

* TokenTraderFactory
  * `createTradeContract(address asset, uint256 buyPrice, uint256 sellPrice, uint256 units, bool buysTokens, bool sellsTokens)`
* TokenTrader
  * 

* TokenSellerFactory
  * `createSaleContract(address asset, uint256 sellPrice, uint256 units, bool sellsTokens)`
* TokenSeller
