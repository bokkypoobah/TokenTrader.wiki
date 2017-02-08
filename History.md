### Oct 07 2016
The original REP TokenTraderFactory was deployed to [0x3398080b81a1cff1429af347ce2b17fc28de3937](https://etherscan.io/address/0x3398080b81a1cff1429af347ce2b17fc28de3937#code) by [/u/JonnyLatte](https://www.reddit.com/user/JonnyLatte). [Here](https://github.com/bokkypoobah/TokenTrader/blob/b94177d99cf4f3caaa89d172d033c6632a00aae3/contracts/TokenTraderFactory.sol) is a copy of the source code. 

**Note there is a [bug in this contract](https://www.reddit.com/r/reptrader/comments/5i3wrt/tokentrader_error_found_in_sell_logic_unsafe_to/) that could lead to a loss in ethers and it should not be used**.

<br />

---

### Nov 12 2016
[/u/Cintix](https://www.reddit.com/user/cintix) deployed a SellOnly TokenTraderFactory to [0xc4af56cd5254aef959d4bce2f75874007808b701](https://etherscan.io/address/0xc4af56cd5254aef959d4bce2f75874007808b701#code) for the Golem Network Token (GNT). The difference in this contract from the original REP TokenTraderFactory is that the `sell(...)` method has been removed as the partial ERC20 GNT does not support the selling of these tokens. [Here](https://github.com/bokkypoobah/TokenTrader/blob/3d5b4d69ad1be5816fd39b74bd0a40e7c31a2de0/contracts/TokenSellerFactory) is a copy of the source code (which I have renamed as TokenSellerFactory.sol).

The bug from the original REP TokenTraderFactory does not exist in this contract. There are however some logic errors in this contract that prevent the `UpdateEvent()` from being logged correctly.

<br />

---

### Dec 19 2016
I have deployed a new TokenTraderFactory and TokenSellerFactory to Mainnet at the addresses [0x5a4fc44325aa235b81ad60c60444f515fd418436](https://etherscan.io/address/0x5a4fc44325aa235b81ad60c60444f515fd418436#code) and [0x74c2a14172cf17e8e9afcb32bb1517c4d8f3bb43](https://etherscan.io/address/0x74c2a14172cf17e8e9afcb32bb1517c4d8f3bb43#code) respectively. The source code for this version is at [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/8d09323695fea1f7bd0e571edc0b6aa8d59ad601/contracts/TokenTraderFactory.sol) and [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/8d09323695fea1f7bd0e571edc0b6aa8d59ad601/contracts/TokenSellerFactory.sol) respectively. 

The methods, variables and events have been renamed to clarify the uses by the Market Maker and the Market Taker. The bug from the original REP TokenTraderFactory (see Oct 07 2016 above) has been fixed. The events are now logged correctly.

This version should not be used as it has been superseded with a newer version (see below).

Here are the methods renamed in the TokenTrader and TokenSeller contracts:

<table>
<thead>
<tr>
<th colspan="2">TokenTrader</th>
<th colspan="2">TokenSeller</th>
</tr>
<tr>
<th>New</th>
<th>Old</th>
<th>New</th>
<th>Old</th>
</tr>
</thead>
<tbody>
<tr>
<td><sub>activate()</sub></td>
<td><sub>activate()</sub></td>
<td><sub>activate()</sub></td>
<td><sub>activate()</sub></td>
</tr>
<tr>
<td><sub>makerDepositEther()</sub></td>
<td><sub>deposit()</sub></td>
<td><sub>n/a</sub></td>
<td><sub>n/a</sub></td>
</tr>
<tr>
<td><sub>makerWithdrawAsset()</sub></td>
<td><sub>withdrawAsset()</sub></td>
<td><sub>makerWithdrawAsset()</sub></td>
<td><sub>withdrawAsset()</sub></td>
</tr>
<tr>
<td><sub>makerWithdrawERC20Token()</sub></td>
<td><sub>withdrawToken()</sub></td>
<td><sub>makerWithdrawERC20Token()</sub></td>
<td><sub>withdrawToken()</sub></td>
</tr>
<tr>
<td><sub>makerWithdrawEther()</sub></td>
<td><sub>withdraw()</sub></td>
<td><sub>n/a</sub></td>
<td><sub>n/a</sub></td>
</tr>
<tr>
<td><sub>takerBuyTokens()</sub></td>
<td><sub>buy()</sub></td>
<td><sub>takerBuyTokens()</sub></td>
<td><sub>buy()</sub></td>
</tr>
<tr>
<td><sub>takerSellTokens()</sub></td>
<td><sub>sell()</sub></td>
<td><sub>n/a</sub></td>
<td><sub>n/a</sub></td>
</tr>
<tr>
<td><sub>default () calls buy()</sub></td>
<td><sub>default () calls buy()</sub></td>
<td><sub>default () calls buy()</sub></td>
<td><sub>default () calls buy()</sub></td>
</tr>
</tbody>
</table>

And here are the methods renamed in the TokenTraderFactory and TokenSellerFactory contracts:

<table>
<thead>
<tr>
<th colspan="2">TokenTraderFactory</th>
<th colspan="2">TokenSellerFactory</th>
</tr>
<tr>
<th>New</th>
<th>Old</th>
<th>New</th>
<th>Old</th>
</tr>
</thead>
<tbody>
<tr>
<td><sub>verify()</sub></td>
<td><sub>verify()</sub></td>
<td><sub>verify()</sub></td>
<td><sub>verify()</sub></td>
</tr>
<tr>
<td><sub>createTradeContract()</sub></td>
<td><sub>createTradeContract()</sub></td>
<td><sub>createTradeContract()</sub></td>
<td><sub>createSaleContract()</sub></td>
</tr>
</tbody>
</table>

<br />

---

### Dec 22 2016
I have deployed a test ERC20 token and TokenTraderFactory and TokenSellerFactory to Testnet at [0x04afa8d058beffce172843827ac0106408b7c3bf](https://testnet.etherscan.io/address/0x04afa8d058beffce172843827ac0106408b7c3bf#code), [0x0495634a8f22a6f321ab39ef05060a075542287e](https://testnet.etherscan.io/address/0x0495634a8f22a6f321ab39ef05060a075542287e#code) and [0x0afacbd203b89acbae9271a71a06530bea68646c](https://testnet.etherscan.io/address/0x0afacbd203b89acbae9271a71a06530bea68646c#code) respectively. 

The TokenTraderFactory and TokenSellerFactory contracts are the same as the ones deployed to Mainnet on Dec 19 2016 (see above).

This version should not be used as it has been superseded with a newer version (see below).

<br />

---

### Jan 10 2016
The [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1a0f97355f0eae9dd43aa448e5c7029319efd2c3/contracts/TokenTraderFactory.sol) and [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/e3d7ae9a656cc818c325774973211fbbea9645fd/contracts/TokenSellerFactory.sol) contracts have been update with the following changes:

* Added `indexed` to the `address` parameters of the `TradeListing` and `OwnerWithdrewERC20Token` events for both contracts as suggested by JonnyLatte.
* Renamed the `tokens` parameter of `takerSellAsset(...)` to `etherValueOfTokensToSell` as suggested by JonnyLatte, as this parameter represents the value of the asset tokens in ethers rather than the number of tokens.
* Changed a few `>` to `>=` and `<` to `<=` for the conditional checks.
* Here are the diffs in [TokenTraderFactory](https://github.com/bokkypoobah/TokenTrader/commit/1a0f97355f0eae9dd43aa448e5c7029319efd2c3#diff-62705d62126c8ae1c5b633bc73ea229c) and [TokenSellerFactory](https://github.com/bokkypoobah/TokenTrader/commit/c982acdb29d5f217c0f0f9b7a25620468e2cc751#diff-60d7dd3d56c6a64291595e3b50c709e5).

Deployed the following to Testnet:

* [TestERC20Token.sol](https://github.com/bokkypoobah/TokenTrader/blob/f3e861ceaa0b9b98ba6003317ba3ef11c0d0e451/contracts/TestERC20Token.sol) to [0x8d569cc1632da880b5fce4766c499e68a50eff0f](https://testnet.etherscan.io/address/0x8d569cc1632da880b5fce4766c499e68a50eff0f#code).
* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1a0f97355f0eae9dd43aa448e5c7029319efd2c3/contracts/TokenTraderFactory.sol) to [0x8960e7fa06538bd96eb3138d4e043a911dcb07d1](https://testnet.etherscan.io/address/0x8960e7fa06538bd96eb3138d4e043a911dcb07d1#code).
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/c982acdb29d5f217c0f0f9b7a25620468e2cc751/contracts/TokenSellerFactory.sol) to [0xb11638f30653533fe91658a59c06c6ad5d0be593](https://testnet.etherscan.io/address/0xb11638f30653533fe91658a59c06c6ad5d0be593#code).

Deployed the following to Mainnet:

* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1a0f97355f0eae9dd43aa448e5c7029319efd2c3/contracts/TokenTraderFactory.sol) to [0x21139f0a1afc136989de119d75534e1eeae4f9ef](https://etherscan.io/address/0x21139f0a1afc136989de119d75534e1eeae4f9ef#code).
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/e3d7ae9a656cc818c325774973211fbbea9645fd/contracts/TokenSellerFactory.sol) to [0x39239803c79940d7c2dca4259dfacbe763835d6b](https://etherscan.io/address/0x39239803c79940d7c2dca4259dfacbe763835d6b#code).

<br />

---

### Jan 15 2016
The [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1328590fa6f26f15100774b04f1da14c459d707a/contracts/TokenTraderFactory.sol) and [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1328590fa6f26f15100774b04f1da14c459d707a/contracts/TokenSellerFactory.sol) contracts have been updated with the following changes:

* Added check for null asset address for `createTradeContract(...)`.
* Added comments to note variables being used in divisions have been validated as being non-zero.
* Here are the [diffs](https://github.com/bokkypoobah/TokenTrader/commit/1328590fa6f26f15100774b04f1da14c459d707a#diff-62705d62126c8ae1c5b633bc73ea229c) in `TokenTraderFactory` and `TokenSellerFactory`.

Deployed the following to Testnet:

* [TestERC20Token.sol](https://github.com/bokkypoobah/TokenTrader/blob/f3e861ceaa0b9b98ba6003317ba3ef11c0d0e451/contracts/TestERC20Token.sol) to [0x8d569cc1632da880b5fce4766c499e68a50eff0f](https://testnet.etherscan.io/address/0x8d569cc1632da880b5fce4766c499e68a50eff0f#code).
* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1328590fa6f26f15100774b04f1da14c459d707a/contracts/TokenTraderFactory.sol) to [0xc6f2afa746447f62f90042e95e49ce31dc7dcea1](https://testnet.etherscan.io/address/0xc6f2afa746447f62f90042e95e49ce31dc7dcea1#code).
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1328590fa6f26f15100774b04f1da14c459d707a/contracts/TokenSellerFactory.sol) to [0xad2b88af8f0bba78c47de71b994324b11227827b](https://testnet.etherscan.io/address/0xad2b88af8f0bba78c47de71b994324b11227827b#code).

Deployed the following to Mainnet:

* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1328590fa6f26f15100774b04f1da14c459d707a/contracts/TokenTraderFactory.sol) to [0x03563574b3839e2cdd6281d8741497ba82fd6739](https://etherscan.io/address/0x03563574b3839e2cdd6281d8741497ba82fd6739#code).
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/1328590fa6f26f15100774b04f1da14c459d707a/contracts/TokenSellerFactory.sol) to [0x49ecdc2ca8052a73f2d785b635db0ea711da9423](https://etherscan.io/address/0x49ecdc2ca8052a73f2d785b635db0ea711da9423#code).

<br />

---

### Jan 25 2016
The [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenTraderFactory.sol) and [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenSellerFactory.sol) contracts have been updated with the following changes:
* Methods for a safer transfer of tokens (`makerTransferAsset(...)`) and ethers (`makerTransferEther(...)`) from one TokenTrader contract to another
* Method for a safer transfer of tokens (`makerTransferAsset(...)`) from one TokenSeller contract to another
* Here are the [diffs](https://github.com/bokkypoobah/TokenTrader/commit/bff53acd33b07c85aa611d5011816c069cebcc54) in `TokenTraderFactory` and `TokenSellerFactory`

Deployed the following to Mainnet:

* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenTraderFactory.sol) to [0xa9fba193140acb3dbae1da75d4a466cdd314d036](https://etherscan.io/address/0xa9fba193140acb3dbae1da75d4a466cdd314d036#code)
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenSellerFactory.sol) to [0x8a628e600c9e170a73cc140b5f5770bd05f102e3](https://etherscan.io/address/0x8a628e600c9e170a73cc140b5f5770bd05f102e3#code)

Deployed the following to Testnet:
* [TestERC20Token.sol](https://github.com/bokkypoobah/TokenTrader/blob/d12e5a16f9ec8c99d0706e814a2f4b778eb86463/contracts/TestERC20Token.sol) to [0x583cbbb8a8443b38abcc0c956bece47340ea1367](https://testnet.etherscan.io/address/0x583cbbb8a8443b38abcc0c956bece47340ea1367#code):
  * Name: BokkyPooBah Test Token
  * Symbol: BOKKY
  * Decimals: 18
  * Send Testnet ETHs to the contract address and receive the equivalent numbers of Testnet BOKKIES
* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenTraderFactory.sol) to [0x17ffa2733ed84daacb340016c9ae2feeff196308](https://testnet.etherscan.io/address/0x17ffa2733ed84daacb340016c9ae2feeff196308#code)
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenSellerFactory.sol) to [0xa7c2a6647649f4b54d1d1e5e16aa1015eaff13f7](https://testnet.etherscan.io/address/0xa7c2a6647649f4b54d1d1e5e16aa1015eaff13f7#code)

<br />

---

### Feb 05 2016
The [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenTraderFactory.sol) v0.9 and [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenSellerFactory.sol) v1.0 contracts have been updated with the following changes:
* Bug fix in the change calculation for the Unicorn token with natural number 1
* Here are the [diffs](https://github.com/bokkypoobah/TokenTrader/commit/376cdb1feccc4fb613daff9d6b0130b70cc942ce) in `TokenTraderFactory` and `TokenSellerFactory`

Deployed the following to Mainnet:

* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenTraderFactory.sol) v0.9 to [0x21ca8ee818f008692d3a6abd1a1beda5aaecf0e3](https://etherscan.io/address/0x21ca8ee818f008692d3a6abd1a1beda5aaecf0e3#code)
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenSellerFactory.sol) v1.0 to [0xb1eb96f752c624dc784d80961a1accfaf348c923](https://etherscan.io/address/0xb1eb96f752c624dc784d80961a1accfaf348c923#code)

Deployed the following to Testnet:
* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenTraderFactory.sol) v0.9 to [0xbc5424cbef24d71b955c6a714bf8720e762d09ca](https://testnet.etherscan.io/address/0xbc5424cbef24d71b955c6a714bf8720e762d09ca#code)
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenSellerFactory.sol) v1.0 to [0x2b8ce19465f35419e757e4458defc1c3fd0ffb40](https://testnet.etherscan.io/address/0x2b8ce19465f35419e757e4458defc1c3fd0ffb40#code)

<br />

---

### Feb 08 2016
The [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/a857c585b22eb75b38a5250bb5141e27bdd8dcf5/contracts/TokenTraderFactory.sol) v1.0 have been updated with the following changes:
* Change in `takerSellAsset(...)` parameter from `etherValueOfTokensToSell` to `amountOfTokensToSell` to better describe the parameter, as suggested by JonnyLatte
* Additional check in `createTradeContract(...)` to prevent GNTs from being used with this contract. The asset token will need to have an `allowance(...)` function.
* Here are [diff1](https://github.com/bokkypoobah/TokenTrader/commit/9cd66845617bd059c6bcfeec2b1f88c66060d3a1)  and [diff2](https://github.com/bokkypoobah/TokenTrader/commit/a857c585b22eb75b38a5250bb5141e27bdd8dcf5) in `TokenTraderFactory`

Deployed the following to Mainnet:

* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/a857c585b22eb75b38a5250bb5141e27bdd8dcf5/contracts/TokenTraderFactory.sol) v1.0 to [0xa9f801f160fe6a866dd3404599350abbcaa95274](https://etherscan.io/address/0xa9f801f160fe6a866dd3404599350abbcaa95274#code)

Deployed the following to Testnet:
* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/a857c585b22eb75b38a5250bb5141e27bdd8dcf5/contracts/TokenTraderFactory.sol) v1.0 to [0x66bdad9baac0deed299bcd6331e02bc92865db8d](https://testnet.etherscan.io/address/0x66bdad9baac0deed299bcd6331e02bc92865db8d#code)

<br />

---

### Supported Contracts

The contracts supported by https://cryptoderivatives.market/ are:
* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenTraderFactory.sol) v0.9 at [0x21ca8ee818f008692d3a6abd1a1beda5aaecf0e3](https://etherscan.io/address/0x21ca8ee818f008692d3a6abd1a1beda5aaecf0e3#code)
  * Makers, please move these contracts to TokenTraderFactory v1.0 below when convenient.
* [GNTTokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/3d5b4d69ad1be5816fd39b74bd0a40e7c31a2de0/contracts/TokenSellerFactory) v0.9 at [0xc4af56cd5254aef959d4bce2f75874007808b701](https://etherscan.io/address/0xc4af56cd5254aef959d4bce2f75874007808b701#code)
  * Makers, please move these contracts to TokenSellerFactory v1.0 below when convenient
* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/a857c585b22eb75b38a5250bb5141e27bdd8dcf5/contracts/TokenTraderFactory.sol) v1.0 at [0xa9f801f160fe6a866dd3404599350abbcaa95274](https://etherscan.io/address/0xa9f801f160fe6a866dd3404599350abbcaa95274#code)
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenSellerFactory.sol) v1.0 at [0xb1eb96f752c624dc784d80961a1accfaf348c923](https://etherscan.io/address/0xb1eb96f752c624dc784d80961a1accfaf348c923#code)
