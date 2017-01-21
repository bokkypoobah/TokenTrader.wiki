## Welcome to the TokenTrader wiki!

The TokenTrader and TokenSeller decentralised trustless exchange contract allows:

* Market **Makers** to list an Ethereum smart contract to buy and/or sell ERC20-compliant digital assets for ethers
* Market **Takers** can execute an transaction against the Maker's contract to buy or sell the digital assets in exchange for in one atomic transaction.

These exchange contracts are **decentralised** as they execute on the winning miner's node, and then get executed on each node on the Ethereum network.

These exchange contracts are **trustless** as they perform an atomic swap between the ERC20 token and ethers in a single atomic transaction. If the transaction fails, both transfers in the ERC20 token and ether are not executed.

There are two types of these contracts:

* [TokenTrader](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTrader) - Market **Maker** can **buy and/or sell** digital assets for ethers.
* [TokenSeller](https://github.com/bokkypoobah/TokenTrader/wiki/TokenSeller) - Market **Maker** can **only sell** digital asset for ethers.

There is also a soon-to-be-deprecated [GNTTokenTrader & Factory](https://github.com/bokkypoobah/TokenTrader/wiki/GNTTokenTrader-And-GNTTokenTraderFactory) contract deployed at [0xc4af56cd5254aef959d4bce2f75874007808b701](https://etherscan.io/address/0xc4af56cd5254aef959d4bce2f75874007808b701#code). This is the contract supported by the current https://cryptoderivatives.market/ site.

You can find a list of compatible ERC20-compliant digital assets in [ERC20 Tokens](https://github.com/bokkypoobah/TokenTrader/wiki/ERC20-Tokens). A testing token has also been deployed to Testnet.

The addresses of the latest contracts deployed on Jan 15 2017 are:

* On **Mainnet**:
  * [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1328590fa6f26f15100774b04f1da14c459d707a/contracts/TokenTraderFactory.sol) at [0x03563574b3839e2cdd6281d8741497ba82fd6739](https://etherscan.io/address/0x03563574b3839e2cdd6281d8741497ba82fd6739#code)
  * [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1328590fa6f26f15100774b04f1da14c459d707a/contracts/TokenSellerFactory.sol) at [0x49ecdc2ca8052a73f2d785b635db0ea711da9423](https://etherscan.io/address/0x49ecdc2ca8052a73f2d785b635db0ea711da9423#code) - **DO NOT USE THIS AS I WILL NEED TO REDEPLOY WITH A BUG FIX**

* On Testnet:
  * [TestERC20Token.sol](https://github.com/bokkypoobah/TokenTrader/blob/f3e861ceaa0b9b98ba6003317ba3ef11c0d0e451/contracts/TestERC20Token.sol) at [0x8d569cc1632da880b5fce4766c499e68a50eff0f](https://testnet.etherscan.io/address/0x8d569cc1632da880b5fce4766c499e68a50eff0f#code). Send Testnet ethers to this contract to receive a 1-to-1 equivalent token in your account. You can use this to test the contracts below on Testnet
  * [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1328590fa6f26f15100774b04f1da14c459d707a/contracts/TokenTraderFactory.sol) at [0xc6f2afa746447f62f90042e95e49ce31dc7dcea1](https://testnet.etherscan.io/address/0xc6f2afa746447f62f90042e95e49ce31dc7dcea1#code)
  * [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1328590fa6f26f15100774b04f1da14c459d707a/contracts/TokenSellerFactory.sol) at [0xad2b88af8f0bba78c47de71b994324b11227827b](https://testnet.etherscan.io/address/0xad2b88af8f0bba78c47de71b994324b11227827b#code) - **DO NOT USE THIS AS I WILL NEED TO REDEPLOY WITH A BUG FIX**

These new TokenTrader(Factory) and TokenSeller(Factory) can be used currently but do not have a listing mechanism yet. https://cryptoderivatives.market/ will be upgrade soon to support these contracts.

A [Bug Bounty](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTraderFactory-And-TokenSellerFactory-Bug-Bounty) on the TokenTrader(Factory) and TokenSeller(Factory) contracts is currently active.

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