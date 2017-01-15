## Welcome to the TokenTrader wiki!

The TokenTrader and TokenSeller decentralised trustless exchange contract allows:

* Market **Makers** to list an Ethereum smart contract to buy and/or sell ERC20-compliant digital assets for ethers
* Market **Takers** can execute an transaction against the Maker's contract to buy or sell the digital assets in exchange for in one atomic transaction.

There are two types of these contracts:

* [TokenTrader](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTrader) - Market **Maker** can **buy and/or sell** digital assets for ethers.
* [TokenSeller](https://github.com/bokkypoobah/TokenTrader/wiki/TokenSeller) - Market **Maker** can **only sell** digital asset for ethers.

You can find a list of compatible ERC20-compliant digital assets in [ERC20 Tokens](https://github.com/bokkypoobah/TokenTrader/wiki/ERC20-Tokens). A testing token has also been deployed to Testnet.

The deployment addresses of the latest contracts are:

* On Testnet:
  * [TestERC20Token.sol](https://github.com/bokkypoobah/TokenTrader/blob/f3e861ceaa0b9b98ba6003317ba3ef11c0d0e451/contracts/TestERC20Token.sol) at [0x8d569cc1632da880b5fce4766c499e68a50eff0f](https://testnet.etherscan.io/address/0x8d569cc1632da880b5fce4766c499e68a50eff0f#code).
  * [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1328590fa6f26f15100774b04f1da14c459d707a/contracts/TokenTraderFactory.sol) at [0xc6f2afa746447f62f90042e95e49ce31dc7dcea1](https://testnet.etherscan.io/address/0xc6f2afa746447f62f90042e95e49ce31dc7dcea1#code).
  * [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1328590fa6f26f15100774b04f1da14c459d707a/contracts/TokenSellerFactory.sol) at [0xad2b88af8f0bba78c47de71b994324b11227827b](https://testnet.etherscan.io/address/0xad2b88af8f0bba78c47de71b994324b11227827b#code).

* On Mainnet:
  * [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1a0f97355f0eae9dd43aa448e5c7029319efd2c3/contracts/TokenTraderFactory.sol) at [0x21139f0a1afc136989de119d75534e1eeae4f9ef](https://etherscan.io/address/0x21139f0a1afc136989de119d75534e1eeae4f9ef#code).
  * [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/e3d7ae9a656cc818c325774973211fbbea9645fd/contracts/TokenSellerFactory.sol) at [0x39239803c79940d7c2dca4259dfacbe763835d6b](https://etherscan.io/address/0x39239803c79940d7c2dca4259dfacbe763835d6b#code).

See [History](https://github.com/bokkypoobah/TokenTrader/wiki/History) for previous deployments.

<br />

---

**Table of contents**

* [Actions Outstanding](https://github.com/bokkypoobah/TokenTrader/wiki#actions-outstanding)

<br />

---

## Actions Outstanding

* Security Testing 
* Document usage of the contracts on the Wiki
* Announce the bounty program (I'll personally offer a bug bounty (not a very large amount as I don't have too much spare funds), but you will get ALL the kudos!).
* Rewrite https://cryptoderivatives.market to use the new contracts.
* Rewrite https://github.com/bokkypoobah/FindGNTTokenTrader to list the new contracts.

<br />

---

Enjoy. (c) JonnyLatte, Cintix & BokkyPooBah 2017. The MIT licence.