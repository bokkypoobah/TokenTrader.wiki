**Table of contents**
* [ERC20 Tokens And TokenTrader/TokenSeller Compatibility](#erc20-tokens-and-tokentradertokenseller-compatibility)
* [What Is Required For A Token To Be ERC20-Compliant?](#what-is-required-for-a-token-to-be-erc20-compliant)
  * [ERC20 Functions Required For The TokenTrader Smart Contract](#erc20-functions-required-for-the-tokentrader-smart-contract)
  * [ERC20 Functions Required For The TokenSeller Smart Contract](#erc20-functions-required-for-the-tokenseller-smart-contract)
* [Can Other Tokens Be Listed On CryptoDerivatives.Market?](#can-other-tokens-be-listed-on-cryptoderivativesmarket)

<br />

---

### ERC20 Tokens And TokenTrader/TokenSeller Compatibility

Following is a table of current fully or partially ERC20-compliant tokens, along with the TokenTrader/TokenSeller compatibility and the number of decimal places.

Token | Address | [TokenTrader](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTrader-And-TokenTraderFactory) or <br /> [TokenSeller](https://github.com/bokkypoobah/TokenTrader/wiki/TokenSeller-And-TokenSellerFactory) | Decimals | Notes |
------ | ---- |:------- | ------------: | :-------------- 
[1ST ‐ First Blood](https://github.com/bokkypoobah/TokenTrader/wiki/1ST-‐-First-Blood) | [0xaf30d2a7...](https://etherscan.io/address/0xaf30d2a7e90d7dc361c8c4585e9bb7d2f6f15bc7) | TokenTrader | 18
[AMIS ‐ AMIS](https://github.com/bokkypoobah/TokenTrader/wiki/AMIS-%E2%80%90-AMIS) | [0x949bed88...](https://etherscan.io/address/0x949bed886c739f1a3273629b3320db0c5024c719) | TokenTrader | 9
[ARC ‐ Arcade City](https://github.com/bokkypoobah/TokenTrader/wiki/ARC-%E2%80%90-Arcade-City) | [0xac709fcb...](https://etherscan.io/address/0xac709fcb44a43c35f0da4e3163b117a17f3770f5) | TokenTrader | 18 | [Convert to SWM - Swarm City](https://www.reddit.com/r/ethtrader/comments/5s24h8/swarm_city_token_now_on_etherdelta/)
[BARF - BARF](https://github.com/bokkypoobah/TokenTrader/wiki/BARF-‐-BokkyPooBah-Autonomous-Refundathon-Facility) | [0xcaffa1d6...](https://etherscan.io/token/0xcaffa1d66eae19887319ab9aeca5bd9aeb9d2dde) | TokenTrader | 18 | (discontinued - sell your tokens back to the contract)
[BERP - BokkyPooBah´s Ether Refundable Prize](https://github.com/bokkypoobah/TokenTrader/wiki/BERP-%E2%80%90-BokkyPooBah%C2%B4s-Ether-Refundable-Prize) | [0xed7da010...](https://etherscan.io/token/0xed7da010027967365e0a7c370c1dde2f9fe4477f) | TokenTrader | 18 | Incentivising The DAO Refunds
[DAO ‐ The DAO](https://github.com/bokkypoobah/TokenTrader/wiki/DAO-‐-The-DAO) | [0xbb9bc244...](https://etherscan.io/address/0xbb9bc244d798123fde783fcc1c72d3bb8c189413) | TokenTrader | 16 | Discontinued due to the hack on June 17 2016. Investors are being refunded 
[DGD ‐ Digix DAO](https://github.com/bokkypoobah/TokenTrader/wiki/DGD-‐-Digix-DAO) | [0xe0b7927c...](https://etherscan.io/address/0xe0b7927c4af23765cb51314a0e0521a9645f0e2a) | TokenTrader | 9
[DGDb ‐ Digix DAO Badge](https://github.com/bokkypoobah/TokenTrader/wiki/DGDb-%E2%80%90-Digix-DAO-Badge) | [0x54bda709...](https://etherscan.io/address/0x54bda709fed875224eae569bb6817d96ef7ed9ad) | TokenTrader | 0
[DICE ‐ Etheroll](https://github.com/bokkypoobah/TokenTrader/wiki/DICE-%E2%80%90-Etheroll) | [0x2e071d29...](https://etherscan.io/address/0x2e071d2966aa7d8decb1005885ba1977d6038a65) | TokenTrader | 16 | DICE tokens cannot be transferred currently. Check the periods at [0x2e071d29...](https://etherscan.io/token/0x2e071d2966aa7d8decb1005885ba1977d6038a65#readContract)
[EDG ‐ Edgeless](https://github.com/bokkypoobah/TokenTrader/wiki/EDG-%E2%80%90-Edgeless) | [0x08711d3b...](https://etherscan.io/address/0x08711d3b02c8758f2fb3ab4e80228418a7f8e39c) | TokenTrader | 0 | ~~Cannot be transferred before 16:00 Mar 21 2017 UTC~~
[EMV ‐ Ethereum Movie Venture](https://github.com/bokkypoobah/TokenTrader/wiki/EMV-‐-Ethereum-Movie-Venture) | [0xB802b24E...](https://etherscan.io/token/0xB802b24E0637c2B87D2E8b7784C055BBE921011a) | TokenTrader | 2
[ETB ‐ Ethbits](https://github.com/bokkypoobah/TokenTrader/wiki/ETB-‐-Ethbits) | [0xc2921ea1...](https://etherscan.io/address/0xc2921ea1c150405ef952f73952f37fa2746168d8) | TokenTrader | 0 | Note that transfers are not working yet
[GNO ‐ Gnosis Token](https://github.com/bokkypoobah/TokenTrader/wiki/GNO-‐-Gnosis-Token) | [0x6810e776...](https://etherscan.io/address/0x6810e776880c02933d47db1b9fc05908e5386b96) | TokenTrader | 18 | Note that transfers are not working yet
[GNT ‐ Golem Network Token](https://github.com/bokkypoobah/TokenTrader/wiki/GNT-‐-Golem-Network-Token) | [0xa7447644...](https://etherscan.io/address/0xa74476443119a942de498590fe1f2454d7d4ac0d) | **TokenSeller** | 18 | ERC20 Partial
[GNTW ‐ Wrapped Golem Network Token](https://github.com/bokkypoobah/TokenTrader/wiki/GNTW-‐-Wrapped-Golem-Network-Token) | [0x936f78b9...](https://etherscan.io/address/0x936f78b9852d12f5cb93177c1f84fb8513d06263) | TokenTrader | 18 | Use to wrap GNT
[GUP ‐ Matchpool Guppy](https://github.com/bokkypoobah/TokenTrader/wiki/GUP-%E2%80%90-Matchpool-Guppy) | [0xf7b09829...](https://etherscan.io/address/0xf7b098298f7c69fc14610bf71d5e02c60792894c) | TokenTrader | 3 | GUP tokens cannot be transferred until 2017-04-30T13:00:00+00:00 UTC
[HKG ‐ Hacker Gold](https://github.com/bokkypoobah/TokenTrader/wiki/HKG-‐-Hacker-Gold) | [0x14f37b57...](https://etherscan.io/address/0x14f37b574242d366558db61f3335289a5035c506#code) | TokenTrader | 3 | This is the new version WITHOUT the [significant bug](https://www.reddit.com/r/ethereum/comments/5lzw0e/psa_hackergolds_hkg_token_has_a_bug_and_will_need/)
[HMQ ‐ Humaniq](https://github.com/bokkypoobah/TokenTrader/wiki/HMQ-‐-Humaniq) | [0xcbcc0f03...](https://etherscan.io/address/0xcbcc0f036ed4788f63fc0fee32873d6a7487b908#code) | TokenTrader | 8 |
[ICN ‐ Iconomi](https://github.com/bokkypoobah/TokenTrader/wiki/ICN-‐-Iconomi) | [0x888666ca...](https://etherscan.io/address/0x888666ca69e0f178ded6d75b5726cee99a87d698) | TokenTrader | 18
[INC - Incent](https://github.com/bokkypoobah/TokenTrader/wiki/INC-‐-Incent) | [0x3ff8c78e...](https://etherscan.io/token/0x3ff8c78e266395d08f41ef1631391f0050d48081) | TokenTrader | 8 | Note that this is a dual Waves/Ethereum token
[LOVE - I Love You](https://github.com/bokkypoobah/TokenTrader/wiki/LOVE-‐-I-Love-You) | [0x2129687a...](https://etherscan.io/token/0x2129687ad072c0d040d2d5ff8331b036c8da8bdb) | TokenTrader | 1
[LUN - Lunyr Token](https://github.com/bokkypoobah/TokenTrader/wiki/LUN-‐-Lunyr-Token) | [0xfa05a73f...](https://etherscan.io/token/0xfa05a73ffe78ef8f1a739473e462c54bae6567d9) | TokenTrader | 18 
[MKR ‐ Maker DAO](https://github.com/bokkypoobah/TokenTrader/wiki/MKR-‐-Maker-DAO) | [0xc66ea802...](https://etherscan.io/address/0xc66ea802717bfb9833400264dd12c2bceaa34a6d) | TokenTrader | 18
[MLN ‐ Melon Token](https://github.com/bokkypoobah/TokenTrader/wiki/MLN-%E2%80%90-Melon-Token) | [0xbeb9ef51...](https://etherscan.io/address/0xbeb9ef514a379b997e0798fdcc901ee474b6d9a1) | TokenTrader | 18 | ~~MLN tokens cannot be transferred before Mar 15 2017 @ 11:00am (UTC)~~
[PLU ‐ Pluton](https://github.com/bokkypoobah/TokenTrader/wiki/PLU-‐-Pluton) | [0xd8912c10...](https://etherscan.io/address/0xd8912c10681d8b21fd3742244f44658dba12264e) | TokenTrader | 18
[RBX ‐ Ripto Bux](https://github.com/bokkypoobah/TokenTrader/wiki/RBX-‐-Ripto-Bux) | [0x74aca0f1...](https://etherscan.io/token/0x74aca0f1a40f7e0f3845dadf52c65060de7749af) | TokenTrader | 8 | Note that this is a dual Waves/Ethereum token
[REP ‐ Augur](https://github.com/bokkypoobah/TokenTrader/wiki/REP-‐-Augur) | [0x48c80f1f...](https://etherscan.io/address/0x48c80f1f4d53d5951e5d5438b54cba84f29f32a5) | TokenTrader | 18
[RLC ‐ iEx.ec Network Token](https://github.com/bokkypoobah/TokenTrader/wiki/RLC-‐-iEx.ec-Network-Token) | [0x607f4c5b...](https://etherscan.io/address/0x607f4c5bb672230e8672085532f7e901544a7375) | TokenTrader | 9
[SNGLS ‐ SingularDTV](https://github.com/bokkypoobah/TokenTrader/wiki/SNGLS-‐-SingularDTV) | [0xaec2e87e...](https://etherscan.io/address/0xaec2e87e0a235266d9c5adc9deb4b2e29b54d009) | TokenTrader | 0
[SWT ‐ Swarm City](https://github.com/bokkypoobah/TokenTrader/wiki/SWT-%E2%80%90-Swarm-City) | [0xb9e7f856...](https://etherscan.io/address/0xb9e7f8568e08d5659f5d29c4997173d84cdf2607) | TokenTrader | 18 | Convert from ARC - Arcade City tokens
[TAAS ‐ Token-as-a-Service](https://github.com/bokkypoobah/TokenTrader/wiki/TAAS-‐-Token-as-a-Service) | [0xe7775a6e...](https://etherscan.io/address/0xe7775a6e9bcf904eb39da2b68c5efb4f9360e08c) | TokenTrader | 6
[TIME ‐ Chronobank](https://github.com/bokkypoobah/TokenTrader/wiki/TIME-‐-Chronobank) | [0x6531f133...](https://etherscan.io/address/0x6531f133e6DeeBe7F2dcE5A0441aA7ef330B4e53) | TokenTrader | 8
[TKN ‐ TokenCard](https://github.com/bokkypoobah/TokenTrader/wiki/TKN-‐-TokenCard) | [0xaaaf91d9...](https://etherscan.io/address/0xaaaf91d9b90df800df4f55c205fd6989c977e73a) | TokenTrader | 8
[TRST ‐ WeTrust](https://github.com/bokkypoobah/TokenTrader/wiki/TRST-‐-WeTrust) | [0xcb94be6f...](https://etherscan.io/address/0xcb94be6f13a1182e4a4b6140cb7bf2025d28e41b) | TokenTrader | 6
[UNI ‐ Unicorn 🦄](https://github.com/bokkypoobah/TokenTrader/wiki/UNI-%E2%80%90-Unicorn-%F0%9F%A6%84) | [0x89205a3a...](https://etherscan.io/address/0x89205a3a3b2a69de6dbf7f01ed13b2108b2c43e7) | TokenTrader | 0
[VSL - vSlice](https://github.com/bokkypoobah/TokenTrader/wiki/VSL-‐-vSlice) | [0x5c543e7a...](https://etherscan.io/address/0x5c543e7ae0a1104f78406c340e9c64fd9fce5170) | TokenTrader | 18
[WAV - Waves Token](https://github.com/bokkypoobah/TokenTrader/wiki/WAV-‐-Waves-Token) | [0xe57a4117...](https://etherscan.io/token/0xe57a41170f18fab3248d623f06bd92b32260fae2) | TokenTrader | 8 | Note that this is a dual Waves/Ethereum token
[WBC - Waves Bitcoin Token](https://github.com/bokkypoobah/TokenTrader/wiki/WBC-‐-Waves-Bitcoin-Token) | [0x6f4024e5...](https://etherscan.io/token/0x6f4024e5549bfda253d0997adb228bfeaac9b204) | TokenTrader | 8 | Note that this is a dual Waves/Ethereum token
[WCT - Waves Community Token](https://github.com/bokkypoobah/TokenTrader/wiki/WCT-‐-Waves-Community-Token) | [0x9453be6f...](https://etherscan.io/token/0x9453be6fd512c7d4c97658f856c863bdc88496f3) | TokenTrader | 2 | Note that this is a dual Waves/Ethereum token
[WINGS - WINGS](https://github.com/bokkypoobah/TokenTrader/wiki/WINGS-‐-WINGS) | [0x667088b2...](https://etherscan.io/token/0x667088b212ce3d06a1b553a7221E1fD19000d9aF) | TokenTrader | 18 | 
[XAUR - Xaurum](https://github.com/bokkypoobah/TokenTrader/wiki/XAUR-‐-Xaurum) | [0x4df812f6...](https://etherscan.io/token/0x4df812f6064def1e5e029f1ca858777cc98d2d81) | TokenTrader | 8 | 


<br />

### What Is Required For A Token To Be ERC20-Compliant?

For a token to be [ERC20](https://github.com/ethereum/EIPs/issues/20)-compliant, the following functions will need to be implemented in the token contract.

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
<br />

#### ERC20 Functions Required For The TokenTrader Smart Contract
The `balanceOf(...)`, `transfer(...)` and `transferFrom(...)` functions are used in the TokenTrader smart contract. Additionally, before selling tokens to a TokenTrader smart contract, the user has to call `approve(...)` to approve the transfer of tokens from the user's wallet address to the smart contract address.

<br />

#### ERC20 Functions Required For The TokenSeller Smart Contract
The `balanceOf(...)` and `transfer(...)` functions are used in the TokenSeller smart contract.

Currently, only the [GNT - Golem Network Token](https://github.com/bokkypoobah/TokenTrader/wiki/GNT-%E2%80%90-Golem-Network-Token) does not implement the `transferFrom(...)` and `approve(...)` function and therefore can only be used with the TokenSeller smart contract.

<br />

---

### Can Other Tokens Be Listed On CryptoDerivatives.Market?

If the token is fully ERC20-compliant, just go ahead and create your trade contracts. This website will automatically pick up the new token. If there are any errors with the display or decimal places, please email [Support](mailto:support@cryptoderivatives.market) and it will be adjusted.

Refer to [FAQ](https://github.com/bokkypoobah/TokenTrader/wiki/Frequently-Asked-Questions#i-am-interested-in-trading-token-xyz-and-it-is-not-listed-on-the-website-can-you-list-it).