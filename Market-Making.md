There are two types of contracts used for Market Making.

<br />

---

## TokenTrader

To create a contract to buy and/or sell **fully** ERC20 compliant tokens, see [Market Making ‐ TokenTrader](https://github.com/bokkypoobah/TokenTrader/wiki/Market-Making-‐-TokenTrader).

The Golem Network Token (GNT) contract is **NOT** fully ERC20 compliant - see below.

<br />

---

## TokenSeller

To create a contract to **sell** Golem Network Tokens (GNTs), see [Market Making ‐ TokenSeller](https://github.com/bokkypoobah/TokenTrader/wiki/Market-Making-%E2%80%90-TokenSeller). As the GNT contract does not support some ERC20 functions that would allow contracts to buy the tokens, the TokenSeller is a customised version of the TokenTrader contract that excludes the buying functionality.
