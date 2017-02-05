## Welcome to the [CryptoDerivatives.Market](https://cryptoderivatives.market/) TokenTrader wiki!

The TokenTrader and TokenSeller decentralised trustless exchange contract allows:

* Market **Makers** to list an Ethereum smart contract to buy and/or sell ERC20-compliant digital assets for ethers
* Market **Takers** can execute an transaction against the Maker's contract to buy or sell the digital assets in exchange for in one atomic transaction.

These exchange contracts are **decentralised** as they execute on the winning miner's node, and then get executed on each node of the [5800+ computers](https://www.ethernodes.org/network/1) running the Ethereum network.

These exchange contracts are **trustless** as they perform an atomic swap between the ERC20 token and ethers in a single atomic transaction. If the transaction fails, both transfers in the ERC20 token and ether are not executed. You don't have to trust any third parties with your tokens or ethers.

There are two types of these contracts:

* [TokenTrader](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTrader-And-TokenTraderFactory) - Market **Maker** can **buy and/or sell** digital assets for ethers.
* [TokenSeller](https://github.com/bokkypoobah/TokenTrader/wiki/TokenSeller-And-TokenSellerFactory) - Market **Maker** can **only sell** digital asset for ethers.

There is also a soon-to-be-deprecated [GNTTokenTrader & Factory](https://github.com/bokkypoobah/TokenTrader/wiki/GNTTokenTrader-And-GNTTokenTraderFactory) contract deployed at [0xc4af56cd5254aef959d4bce2f75874007808b701](https://etherscan.io/address/0xc4af56cd5254aef959d4bce2f75874007808b701#code). Market Makers should move their existing GNTTokenTrader contracts to the new TokenSeller contracts when convenient.

You can find a list of compatible ERC20-compliant digital assets in [ERC20 Tokens](https://github.com/bokkypoobah/TokenTrader/wiki/ERC20-Tokens). A testing token has also been deployed to Testnet.

<br />

## Latest Deployed Contracts - Feb 05 2017

The [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenTraderFactory.sol) and [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenSellerFactory.sol) contracts have been updated with the following changes:
* Bug fix in the change calculation for the Unicorn token with natural number 1
* Here are the [diffs](https://github.com/bokkypoobah/TokenTrader/commit/376cdb1feccc4fb613daff9d6b0130b70cc942ce) in `TokenTraderFactory` and `TokenSellerFactory`

Deployed the following to **Mainnet**:

* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenTraderFactory.sol) to [0x21ca8ee818f008692d3a6abd1a1beda5aaecf0e3](https://etherscan.io/address/0x21ca8ee818f008692d3a6abd1a1beda5aaecf0e3#code)
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenSellerFactory.sol) to [0xb1eb96f752c624dc784d80961a1accfaf348c923](https://etherscan.io/address/0xb1eb96f752c624dc784d80961a1accfaf348c923#code)

Deployed the following to Testnet:
* [TestERC20Token.sol](https://github.com/bokkypoobah/TokenTrader/blob/d12e5a16f9ec8c99d0706e814a2f4b778eb86463/contracts/TestERC20Token.sol) to [0x583cbbb8a8443b38abcc0c956bece47340ea1367](https://testnet.etherscan.io/address/0x583cbbb8a8443b38abcc0c956bece47340ea1367#code):
  * Name: BokkyPooBah Test Token
  * Symbol: BOKKY
  * Decimals: 18
  * Send Testnet ETHs to the contract address and receive the equivalent numbers of Testnet BOKKY tokens
* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenTraderFactory.sol) to [0xbc5424cbef24d71b955c6a714bf8720e762d09ca](https://testnet.etherscan.io/address/0xbc5424cbef24d71b955c6a714bf8720e762d09ca#code)
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenSellerFactory.sol) to [0x2b8ce19465f35419e757e4458defc1c3fd0ffb40](https://testnet.etherscan.io/address/0x2b8ce19465f35419e757e4458defc1c3fd0ffb40#code)

These new TokenTrader(Factory) and TokenSeller(Factory) contracts can now be used. These are not currently listed on https://cryptoderivatives.market/ but are listed on the fully-functional Test site https://cryptoderivatives.market/test/. The Test version will be moved into Production once the documentation in this site is completed.

<br />

### Bug Bounty

A [Bug Bounty](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTraderFactory-And-TokenSellerFactory-Bug-Bounty) on the TokenTrader(Factory) and TokenSeller(Factory) contracts is currently active.

<br />

### History

See [History](https://github.com/bokkypoobah/TokenTrader/wiki/History) for previous deployments.

<br />

---

## Actions Outstanding

* Completed - Security Testing. [Result Jan 15 2017](https://github.com/bokkypoobah/TokenTrader/wiki/Testing-Results-%E2%80%90-Jan-15-2017-16:19) 
* Completed - Document usage of the [GNTTokenTrader & Factory](https://github.com/bokkypoobah/TokenTrader/wiki/GNTTokenTrader-And-GNTTokenTraderFactory) contracts
* Completed - Announce the [Bug Bounty](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTraderFactory-And-TokenSellerFactory-Bug-Bounty)
* Completed - List the new contracts on the fully-functional Test site https://cryptoderivatives.market/test/
* Document usage of the TokenTraderFactory and TokenSellerFactory contracts in this wiki
* Deploy the new site to https://cryptoderivatives.market
* Rewrite https://github.com/bokkypoobah/FindGNTTokenTrader to list the new TokenTraderFactory and TokenSellerFactory contracts

<br />

---

Enjoy. (c) JonnyLatte, Cintix & BokkyPooBah 2017. The MIT licence.