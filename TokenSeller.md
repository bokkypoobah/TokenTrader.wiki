The TokenSeller contract is created by a user on the Ethereum blockchain. This contract allows them to sell a digital asset for a specified price in ethers.

The user creating the smart contract to list the buy and/or sell trade is called the market **Maker**.

The user that executes a trade against a smart contract is called the market **Taker**.

**Table of contents**

* [Maker - How to list your contract](#maker---how-to-list-your-contract)
* [Taker - How to execute a trade against a listed contract](#taker---how-to-execute-a-trade-against-a-listed-contract)

<br />

---

## Maker - How to list your contract

<br />

---

## Taker - How to execute a trade against a listed contract

<br />

---

TokenSellerFactory has the following methods:

## `createSaleContract(...)`

`createSaleContract(address _asset, uint256 _sellPrice, uint256 _units, bool _sellsTokens) returns (address)`

## `verify(...)`

`verify(address saleContract) constant returns (bool valid, address asset, uint256 sellPrice, uint256 units, bool sellsTokens)`