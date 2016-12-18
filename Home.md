## Welcome to the TokenTrader wiki!

The TokenTrader and TokenSeller decentralised trustless exchange contract allows market **Makers** to list an Ethereum smart contract to buy and/or sell ERC20-compliant digital assets for ethers. Market **Takers** can execute a transaction against the contract to buy or sell the digital assets for ethers.

There are two types of these contracts:

* [TokenTrader](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTrader) - Market **Maker** can **buy and/or sell** digital assets for ethers.
* [TokenSeller](https://github.com/bokkypoobah/TokenTrader/wiki/TokenSeller) - Market **Maker** can **only sell** digital asset for ethers.

You can find a list of compatible ERC20-compliant digital assets in [ERC20 Tokens](https://github.com/bokkypoobah/TokenTrader/wiki/ERC20-Tokens).

<br />

---
## New vs Old TokenTrader and TokenSeller Methods

<style>
table th td {font-size: 12px !important;}
</style>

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
<td>activate()</td>
<td>activate()</td>
<td>activate()</td>
<td>activate()</td>
</tr>
<tr>
<td>makerDepositEther()</td>
<td>deposit()</td>
<td>n/a</td>
<td>n/a</td>
</tr>
<tr>
<td>makerWithdrawAsset()</td>
<td>withdrawAsset()</td>
<td>makerWithdrawAsset()</td>
<td>withdrawAsset()</td>
</tr>
<tr>
<td>makerWithdrawERC20Token()</td>
<td>withdrawToken()</td>
<td>makerWithdrawERC20Token()</td>
<td>withdrawToken()</td>
</tr>
<tr>
<td>makerWithdrawEther()</td>
<td>withdraw()</td>
<td></td>
<td></td>
</tr>
<tr>
<td>takerBuyTokens()</td>
<td>buy()</td>
<td>takerBuyTokens()</td>
<td>buy()</td>
</tr>
<tr>
<td>takerSellTokens()</td>
<td>sell()</td>
<td>n/a</td>
<td>n/a</td>
</tr>
<tr>
<td>()</td>
<td>()</td>
<td>()</td>
<td>()</td>
</tr>
</tbody>
</table>