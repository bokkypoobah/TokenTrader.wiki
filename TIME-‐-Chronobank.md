**Table of contents**

* [Token Information](#token-information)
* [Market Making Information](#market-making-information)
  * [Creating Your Trade Contract](#creating-your-trade-contract)
  * [Watching Your Trade Contract](#watching-your-trade-contract)
  * [Depositing Tokens](#depositing-tokens)
  * [Depositing Ethers](#depositing-ethers)
* [Token Contract Information](#token-contract-information)
* [How To Watch The Token Contract In Ethereum Wallet / Mist](#how-to-watch-the-token-contract-in-ethereum-wallet--mist)
* [How To Watch The Token In Ethereum Wallet / Mist](#how-to-watch-the-token-in-ethereum-wallet--mist)
* [The Token Contract Source Code](#the-token-contract-source-code)

<br />

---

## Token Information

* Website: https://chronobank.io/
* Forum: https://chronobank.herokuapp.com/
* Explorer: https://etherscan.io/token/TIME
* Exchanges: https://coinmarketcap.com/assets/chronobank/#markets

<br />

---

## Token Contract Information

* Symbol: `TIME`
* Name: `Chronobank`
* Address: [`0x6531f133e6deebe7f2dce5a0441aa7ef330b4e53`](https://etherscan.io/address/0x6531f133e6deebe7f2dce5a0441aa7ef330b4e53)
* Decimal places: `8`
* Total supply: `710,112.8108`

<br />

---

## Market Making Information

### Creating Your Trade Contract
If you want to list an TIME TokenTrader contract on https://cryptoderivatives.market, use the [TokenTraderFactory](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTrader-And-TokenTraderFactory#how-to-watch-the-tokentraderfactory-contract-in-ethereum-wallet--mist) contract.

Execute `createTradeContract(address asset, uint256 buyPrice, uint256 sellPrice, uint256 units, bool buysTokens, bool    sellsTokens)` to create your TIME TokenTrader contract.

The formula for working out the `buyPrice` or `sellPrice` follows:

    rate = price / units * 10^(tokenDecimals - etherDecimals)

which is:

    rate = price / units * 10^(tokenDecimals - 18)

and `tokenDecimals = 8`, so:

    rate = price / units * 10^-10

<br />

### Watching Your Trade Contract

Find your newly created Trade contract on https://cryptoderivatives.market/tokenTraderContracts. Watch this contract address using the ABI at [How To Watch A TokenTrader Contract In Ethereum Wallet / Mist](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTrader-And-TokenTraderFactory#how-to-watch-a-tokentrader-contract-in-ethereum-wallet--mist).

### Depositing Tokens

Use the TIME token contract to transfer your tokens to your newly created TokenTrader address.

### Depositing Ethers

Execute your `TokenTrader.makerDepositEther()` function, sending the amount of ethers.

<br />

---

## How To Watch The Token Contract In Ethereum Wallet / Mist

In Ethereum Wallet / Mist, select the **CONTRACTS** tab and click **WATCH CONTRACT** to open the **Watch contract** window. Then:
* Under **CONTRACT NAME**, enter `TIME`
* Under **CONTRACT ADDRESS**, enter `0x6531f133e6deebe7f2dce5a0441aa7ef330b4e53`
* Copy the **Standard ERC20** Application Binary Interface below and paste it into the **JSON INTERFACE** text box

  > [{"constant":false,"inputs":[{"name":"_spender","type":"address"},{"name":"_value","type":"uint256"}],"name":"approve","outputs":[{"name":"success","type":"bool"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"totalSupply","outputs":[{"name":"totalSupply","type":"uint256"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"_from","type":"address"},{"name":"_to","type":"address"},{"name":"_value","type":"uint256"}],"name":"transferFrom","outputs":[{"name":"success","type":"bool"}],"payable":false,"type":"function"},{"constant":true,"inputs":[{"name":"_owner","type":"address"}],"name":"balanceOf","outputs":[{"name":"balance","type":"uint256"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"_to","type":"address"},{"name":"_value","type":"uint256"}],"name":"transfer","outputs":[{"name":"success","type":"bool"}],"payable":false,"type":"function"},{"constant":true,"inputs":[{"name":"_owner","type":"address"},{"name":"_spender","type":"address"}],"name":"allowance","outputs":[{"name":"remaining","type":"uint256"}],"payable":false,"type":"function"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_from","type":"address"},{"indexed":true,"name":"_to","type":"address"},{"indexed":false,"name":"_value","type":"uint256"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_owner","type":"address"},{"indexed":true,"name":"_spender","type":"address"},{"indexed":false,"name":"_value","type":"uint256"}],"name":"Approval","type":"event"}]

* Click **OK**

  ![](https://github.com/bokkypoobah/TokenTrader/blob/master/doc/images/TIMEWatchContract.png)

<br />

---

## How To Watch The Token In Ethereum Wallet / Mist

In Ethereum Wallet / Mist, select the **CONTRACTS** tab and click **WATCH TOKEN** to open the **Add token** window. Then:
* Under **TOKEN CONTRACT ADDRESS**, enter `0x6531f133e6deebe7f2dce5a0441aa7ef330b4e53`. The additional fields should automatically be filled in.
* Click **OK**

  ![](https://github.com/bokkypoobah/TokenTrader/blob/master/doc/images/TIMEWatchToken.png)

<br />

---

## The Token Contract Source Code

There is no verified source code at [0x6531f133e6deebe7f2dce5a0441aa7ef330b4e53](https://etherscan.io/address/0x6531f133e6deebe7f2dce5a0441aa7ef330b4e53#code). The [ERC20](https://github.com/ethereum/EIPs/issues/20) interface has been provided below.:

```javascript
pragma solidity ^0.4.2;

// ERC Token Standard #20
// https://github.com/ethereum/EIPs/issues/20

contract ERC20Interface {

    // Get the total token supply
    // Signature 18160ddd totalSupply()
    function totalSupply() constant returns (uint256 totalSupply);
    
    // Get the account balance of another account with address _owner
    // Signature 70a08231 balanceOf(address)
    function balanceOf(address _owner) constant returns (uint256 balance);
    
    // Send _value amount of tokens to address _to
    // Signature a9059cbb transfer(address,uint256)
    function transfer(address _to, uint256 _value) returns (bool success);
    
    // Send _value amount of tokens from address _from to address _to
    // The transferFrom method is used for a withdraw workflow, allowing contracts to send 
    // tokens on your behalf, for example to "deposit" to a contract address and/or to charge 
    // fees in sub-currencies; the command should fail unless the _from account has 
    // deliberately authorized the sender of the message via some mechanism; we propose 
    // these standardized APIs for approval:
    // Signature 23b872dd transferFrom(address,address,uint256)
    function transferFrom(address _from, address _to, uint256 _value) returns (bool success);
    
    // Allow _spender to withdraw from your account, multiple times, up to the _value amount. 
    // If this function is called again it overwrites the current allowance with _value.
    // Signature 095ea7b3 approve(address,uint256)
    function approve(address _spender, uint256 _value) returns (bool success);
    
    // Returns the amount which _spender is still allowed to withdraw from _owner
    // Signature dd62ed3e allowance(address,address)
    function allowance(address _owner, address _spender) constant returns (uint256 remaining);
    
    // Triggered when tokens are transferred.
    event Transfer(address indexed _from, address indexed _to, uint256 _value);
    
    // Triggered whenever approve(address _spender, uint256 _value) is called.
    event Approval(address indexed _owner, address indexed _spender, uint256 _value);
}
```
