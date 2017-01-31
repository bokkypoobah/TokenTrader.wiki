## Welcome to the [CryptoDerivatives.Market](https://cryptoderivatives.market/) TokenTrader wiki!

The TokenTrader and TokenSeller decentralised trustless exchange contract allows:

* Market **Makers** to list an Ethereum smart contract to buy and/or sell ERC20-compliant digital assets for ethers
* Market **Takers** can execute an transaction against the Maker's contract to buy or sell the digital assets in exchange for in one atomic transaction.

These exchange contracts are **decentralised** as they execute on the winning miner's node, and then get executed on each node of the [5800+ computers](https://www.ethernodes.org/network/1) running the Ethereum network.

These exchange contracts are **trustless** as they perform an atomic swap between the ERC20 token and ethers in a single atomic transaction. If the transaction fails, both transfers in the ERC20 token and ether are not executed.

There are two types of these contracts:

* [TokenTrader](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTrader) - Market **Maker** can **buy and/or sell** digital assets for ethers.
* [TokenSeller](https://github.com/bokkypoobah/TokenTrader/wiki/TokenSeller) - Market **Maker** can **only sell** digital asset for ethers.

There is also a soon-to-be-deprecated [GNTTokenTrader & Factory](https://github.com/bokkypoobah/TokenTrader/wiki/GNTTokenTrader-And-GNTTokenTraderFactory) contract deployed at [0xc4af56cd5254aef959d4bce2f75874007808b701](https://etherscan.io/address/0xc4af56cd5254aef959d4bce2f75874007808b701#code). This is the contract supported by the current https://cryptoderivatives.market/ site.

You can find a list of compatible ERC20-compliant digital assets in [ERC20 Tokens](https://github.com/bokkypoobah/TokenTrader/wiki/ERC20-Tokens). A testing token has also been deployed to Testnet.

<br />

## Latest Deployed Contracts - Jan 25 2017

The [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenTraderFactory.sol) and [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenSellerFactory.sol) contracts have been updated with the following changes:
* Methods for a safer transfer of tokens (`makerTransferAsset(...)`) and ethers (`makerTransferEther(...)`) from one TokenTrader contract to another
* Method for a safer transfer of tokens (`makerTransferAsset(...)`) from one TokenSeller contract to another
* Here are the [diffs](https://github.com/bokkypoobah/TokenTrader/commit/bff53acd33b07c85aa611d5011816c069cebcc54) in `TokenTraderFactory` and `TokenSellerFactory`

Deployed the following to **Mainnet**:

* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenTraderFactory.sol) to [0xa9fba193140acb3dbae1da75d4a466cdd314d036](https://etherscan.io/address/0xa9fba193140acb3dbae1da75d4a466cdd314d036#code)
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenSellerFactory.sol) to [0x8a628e600c9e170a73cc140b5f5770bd05f102e3](https://etherscan.io/address/0x8a628e600c9e170a73cc140b5f5770bd05f102e3#code)

Deployed the following to Testnet:
* [TestERC20Token.sol](https://github.com/bokkypoobah/TokenTrader/blob/d12e5a16f9ec8c99d0706e814a2f4b778eb86463/contracts/TestERC20Token.sol) to [0x583cbbb8a8443b38abcc0c956bece47340ea1367](https://testnet.etherscan.io/address/0x583cbbb8a8443b38abcc0c956bece47340ea1367#code):
  * Name: BokkyPooBah Test Token
  * Symbol: BOKKY
  * Decimals: 18
  * Send Testnet ETHs to the contract address and receive the equivalent numbers of Testnet BOKKY tokens
* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenTraderFactory.sol) to [0x17ffa2733ed84daacb340016c9ae2feeff196308](https://testnet.etherscan.io/address/0x17ffa2733ed84daacb340016c9ae2feeff196308#code)
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenSellerFactory.sol) to [0xa7c2a6647649f4b54d1d1e5e16aa1015eaff13f7](https://testnet.etherscan.io/address/0xa7c2a6647649f4b54d1d1e5e16aa1015eaff13f7#code)

These new TokenTrader(Factory) and TokenSeller(Factory) can be used currently but do not have a listing mechanism yet. https://cryptoderivatives.market/ will be upgraded soon to support these contracts.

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
* Document usage of the TokenTraderFactory and TokenSellerFactory contracts in this wiki
* Rewrite https://cryptoderivatives.market to use the new contracts
* Rewrite https://github.com/bokkypoobah/FindGNTTokenTrader to list the new TokenTraderFactory and TokenSellerFactory contracts

<br />

---

Enjoy. (c) JonnyLatte, Cintix & BokkyPooBah 2017. The MIT licence.