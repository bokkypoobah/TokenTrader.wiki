There are two types of contracts used for Market Making.

## TokenTrader

To create a contract to buy and/or sell **fully** ERC20 compliant tokens, see [Market Making ‐ TokenTrader](https://github.com/bokkypoobah/TokenTrader/wiki/Market-Making-‐-TokenTrader).

## TokenSeller

To create a contract to **sell** Golem Network Tokens (GNTs), see [Market Making ‐ TokenSeller](https://github.com/bokkypoobah/TokenTrader/wiki/Market-Making-%E2%80%90-TokenSeller). As the GNT contract does not support some ERC20 functions that would allow contracts to buy the tokens, the TokenSeller is a customised version of the TokenTrader contract that excludes the buying functionality.

---

### Below To Be Deleted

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
