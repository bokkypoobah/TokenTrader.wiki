As documented in https://github.com/ethereum/EIPs/issues/20, ERC20 tokens implement the following methods and events:

* function totalSupply() constant returns (uint totalSupply);
* function balanceOf(address _owner) constant returns (uint balance);
* function transfer(address _to, uint _value) returns (bool success);
* function transferFrom(address _from, address _to, uint _value) returns (bool success);
* function approve(address _spender, uint _value) returns (bool success);
* function allowance(address _owner, address _spender) constant returns (uint remaining);
* event Transfer(address indexed _from, address indexed _to, uint _value);
* event Approval(address indexed _owner, address indexed _spender, uint _value);

These methods enable the recording and transfer of token balances.

Note that the Golem Network Token (GNT) does not implement `transferFrom(...)`, `approve(...)`, `allowance(...)` and `Approval(...)` methods, and therefore is not supported by the TokenTraderFactory.

# ERC20 Tokens
| Token | Address | [TokenTrader](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTrader-And-TokenTraderFactory) | [TokenSeller](https://github.com/bokkypoobah/TokenTrader/wiki/TokenSeller-And-TokenSellerFactory) | Notes |
| ------ | ---- | ------- | :------------: | :--------------:| ----- |
| [1ST ‐ First Blood](https://github.com/bokkypoobah/TokenTrader/wiki/1ST-‐-First-Blood) | [0xaf30d2a7...](https://etherscan.io/address/0xaf30d2a7e90d7dc361c8c4585e9bb7d2f6f15bc7) | Y | Y
| [DAO ‐ The DAO](https://github.com/bokkypoobah/TokenTrader/wiki/DAO-‐-The-DAO) | [0xbb9bc244...](https://etherscan.io/address/0xbb9bc244d798123fde783fcc1c72d3bb8c189413) | Y | Y | Discontinued
| [DGD ‐ Digix DAO](https://github.com/bokkypoobah/TokenTrader/wiki/DGD-‐-Digix-DAO) | [0xe0b7927c...](https://etherscan.io/address/0xe0b7927c4af23765cb51314a0e0521a9645f0e2a) | Y | Y
| [GNT ‐ Golem Network Token](https://github.com/bokkypoobah/TokenTrader/wiki/GNT-‐-Golem-Network-Token) | [0xa7447644](https://etherscan.io/address/0xa74476443119a942de498590fe1f2454d7d4ac0d) | **N** | Y | ERC20 Partial
| [GNTW ‐ Wrapped Golem Network Token](https://github.com/bokkypoobah/TokenTrader/wiki/GNTW-‐-Wrapped-Golem-Network-Token) | [0x936f78b9...](https://etherscan.io/address/0x936f78b9852d12f5cb93177c1f84fb8513d06263) | Y | Y | Use to wrap GNT
| [HKG ‐ Hacker Gold](https://github.com/bokkypoobah/TokenTrader/wiki/HKG-‐-Hacker-Gold) | [0x14f37b57...](https://etherscan.io/address/0x14f37b574242d366558db61f3335289a5035c506#code) | Y | Y | This is the new version WITHOUT the [significant bug](https://www.reddit.com/r/ethereum/comments/5lzw0e/psa_hackergolds_hkg_token_has_a_bug_and_will_need/)
| [ICN ‐ Iconomi](https://github.com/bokkypoobah/TokenTrader/wiki/ICN-‐-Iconomi) | [0x888666ca...](https://etherscan.io/address/0x888666ca69e0f178ded6d75b5726cee99a87d698) | Y | Y
| [MKR ‐ Maker DAO](https://github.com/bokkypoobah/TokenTrader/wiki/MKR-‐-Maker-DAO) | [0xc66ea802...](https://etherscan.io/address/0xc66ea802717bfb9833400264dd12c2bceaa34a6d) | Y | Y
| [PLU ‐ Pluton](https://github.com/bokkypoobah/TokenTrader/wiki/PLU-‐-Pluton) | [0xd8912c10...](https://etherscan.io/address/0xd8912c10681d8b21fd3742244f44658dba12264e) | Y | Y
| [REP ‐ Augur](https://github.com/bokkypoobah/TokenTrader/wiki/REP-‐-Augur) | [0x48c80f1f...](https://etherscan.io/address/0x48c80f1f4d53d5951e5d5438b54cba84f29f32a5) | Y | Y
| [SNGLS ‐ SingularDTV](https://github.com/bokkypoobah/TokenTrader/wiki/SNGLS-‐-SingularDTV) | [0xaec2e87e...](https://etherscan.io/address/0xaec2e87e0a235266d9c5adc9deb4b2e29b54d009) | Y | Y
