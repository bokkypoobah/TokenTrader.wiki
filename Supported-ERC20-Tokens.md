Work in progress. See [this](https://github.com/bokkypoobah/TokenTrader/wiki/ERC20-Tokens) in the meantime.

### ERC20 Tokens And TokenTrader Compatibility



### What Is Required For A Token To Be ERC20-Compliant?

For a token to be ERC20-compliant, the following functions will need to be implemented in the token contract.

```javascript
// https://github.com/ethereum/EIPs/issues/20
contract ERC20 {
    function totalSupply() constant returns (uint totalSupply);
    function balanceOf(address _owner) constant returns (uint balance);
    function transfer(address _to, uint _value) returns (bool success);
    function transferFrom(address _from, address _to, uint _value) returns (bool success);
    function approve(address _spender, uint _value) returns (bool success);
    function allowance(address _owner, address _spender) constant returns (uint remaining);
    event Transfer(address indexed _from, address indexed _to, uint _value);
    event Approval(address indexed _owner, address indexed _spender, uint _value);
}
```

#### ERC20 Functions Required For The TokenTrader Smart Contract
The `balanceOf(...)`, `transfer(...)` and `transferFrom(...)` functions are used in the TokenTrader smart contract. Additionally, before selling tokens to a TokenTrader smart contract, the user has to call `approve(...)` to approve the transfer of tokens from the user's wallet address to the smart contract address.

#### ERC20 Functions Required For The TokenSeller Smart Contract
The `balanceOf(...)` and `transfer(...)` functions are used in the TokenSeller smart contract.

Currently, only the [GNT - Golem Network Token](https://github.com/bokkypoobah/TokenTrader/wiki/GNT-%E2%80%90-Golem-Network-Token) does not implement the `transferFrom(...)` and `approve(...)` function and therefore can only be used with the TokenSeller smart contract.