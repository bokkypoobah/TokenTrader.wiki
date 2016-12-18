As documented in https://github.com/ethereum/EIPs/issues/20, ERC20 tokens implement the following methods and events:

* function totalSupply() constant returns (uint totalSupply);
* function balanceOf(address _owner) constant returns (uint balance);
* function transfer(address _to, uint _value) returns (bool success);
* function transferFrom(address _from, address _to, uint _value) returns (bool success);
* function approve(address _spender, uint _value) returns (bool success);
* function allowance(address _owner, address _spender) constant returns (uint remaining);
* event Transfer(address indexed _from, address indexed _to, uint _value);
* event Approval(address indexed _owner, address indexed _spender, uint _value);

Note that the Golem Network Token (GNT) does not implement `transferFrom(...)`, `approve(...)`, `allowance(...)` and `Approval(...)`.

# ERC20 Tokens
| Symbol | Name | Address | Total Supply | Decimal Places  | Notes |
| ------------- |:-------------:| -----:| ------------- |:-------------:| -----:|
| 1ST | First Blood | [0xaf30d2a7e90d7dc361c8c4585e9bb7d2f6f15bc7](https://etherscan.io/address/0xaf30d2a7e90d7dc361c8c4585e9bb7d2f6f15bc7) | | 18
| DAO | The DAO | [0xbb9bc244d798123fde783fcc1c72d3bb8c189413](https://etherscan.io/address/0xbb9bc244d798123fde783fcc1c72d3bb8c189413) | | 16
| DGD | Digix DAO | [0xe0b7927c4af23765cb51314a0e0521a9645f0e2a](https://etherscan.io/address/0xe0b7927c4af23765cb51314a0e0521a9645f0e2a) | | 9
