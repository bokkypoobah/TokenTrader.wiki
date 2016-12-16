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