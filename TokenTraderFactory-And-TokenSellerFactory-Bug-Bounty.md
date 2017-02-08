A bug bounty is on offer for bugs in the following smart contracts:

* [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/a857c585b22eb75b38a5250bb5141e27bdd8dcf5/contracts/TokenTraderFactory.sol) v1.0 (463 lines of code) that has been deployed to **Mainnet** at [0xa9f801f160fe6a866dd3404599350abbcaa95274](https://etherscan.io/address/0xa9f801f160fe6a866dd3404599350abbcaa95274#code) and Testnet at [0x66bdad9baac0deed299bcd6331e02bc92865db8d](https://testnet.etherscan.io/address/0x66bdad9baac0deed299bcd6331e02bc92865db8d#code). You can find the ABIs at [TokenTrader & Factory](https://github.com/bokkypoobah/TokenTrader/wiki/TokenTrader-And-TokenTraderFactory).
* [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/a857c585b22eb75b38a5250bb5141e27bdd8dcf5/contracts/TokenSellerFactory.sol) v1.0 (318 lines of code) that has been deployed to **Mainnet** at [0xb1eb96f752c624dc784d80961a1accfaf348c923](https://etherscan.io/address/0xb1eb96f752c624dc784d80961a1accfaf348c923#code) and Testnet at [0x2b8ce19465f35419e757e4458defc1c3fd0ffb40](https://testnet.etherscan.io/address/0x2b8ce19465f35419e757e4458defc1c3fd0ffb40#code). You can find the ABIs at [TokenSeller & Factory](https://github.com/bokkypoobah/TokenTrader/wiki/TokenSeller-And-TokenSellerFactory).

If you want to test the contracts above on Testnet, I have deployed a [TestERC20Token](https://github.com/bokkypoobah/TokenTrader/blob/d12e5a16f9ec8c99d0706e814a2f4b778eb86463/contracts/TestERC20Token.sol) at [0x583cbbb8a8443b38abcc0c956bece47340ea1367](https://testnet.etherscan.io/address/0x583cbbb8a8443b38abcc0c956bece47340ea1367#code). Send some Testnet ethers to the test token contract and your account will receive the equivalent number of Testnet BOKKY tokens. This TestERC20Token is not included in this bug bounty program.

<br />

## The Bug Bounty - Reward Now 108 ETH
The maximum reward paid under this bounty is **50 ethers** for bugs that would result in the loss of ethers and/or tokens. In addition to the bounty reward, you will be entered into The BokkyPooBah Hall of Fame.

This amount will be supplemented by any donations to the [https://cryptoderivatives.market/](https://cryptoderivatives.market/) donation address [0x000001f568875f378bf6d170b790967fe429c81a](https://etherscan.io/address/0x000001f568875f378bf6d170b790967fe429c81a) during the months of January and February 2017. Donations so far are:
* Jan 21 2017 - [Tx #0xeecd2155](https://etherscan.io/tx/0xeecd2155f697786c82ee4ee109a96f092e662469b622dbfe874b2622be51f2a7) 3 ETH. The maximum reward is now 53 ETH.
* Jan 23 2017 - A very generous donation [Tx #0xcc9226e3...](https://etherscan.io/tx/0xcc9226e3c6cb5c3564dc5cc0cd99ef2bcfda3a60afe28d64082d3e2614219e2b) of 55 ETH. The maximum reward is now **108 ETH**

Note: 
* Feb 05 2017 - [/u/JonnyLatte](https://www.reddit.com/user/JonnyLatte), the original TokenTraderFactory author, has found a bug in the TokenTraderFactory (see below) but has decided not to claim the bounty.

Please email [bugbounty@cryptoderivatives.market](mailto:bugbounty@cryptoderivatives.market) to report any bugs you find in the contracts.

<br />

## Contributing To The Bug Bounty
If you want to support this bug bounty (and [https://cryptoderivatives.market/](https://cryptoderivatives.market/)), please consider a donation to the address listed above. Executing trades on this site does not cost anything more than the standard Ethereum gas fees.

<br />

## Rules And Rewards
* Bugs that have already been submitted by another user or are already known to the BokkyPooBah are not eligible for bounty rewards.
* Public disclosure of a vulnerability makes it ineligible for a bounty.
* You can deploy the contracts on your private chain for bug hunting. Please respect the Ethereum Mainnet and Testnet and refrain from attacking them.
* The value of rewards paid out will depend on the severity of the bugs found. Determinations of this amount is at the sole and final discretion of the BokkyPooBah but the BokkyPooBah will be fair.

<br />

---

## The BokkyPooBah Hall of Fame

1. Feb 05 2017 - [/u/JonnyLatte](https://www.reddit.com/user/JonnyLatte), the original TokenTraderFactory author, has found a bug in the TokenTraderFactory code when it interacts with the [🦄 ‐ Unicorn](https://github.com/bokkypoobah/TokenTrader/wiki/🦄-‐-Unicorn) token where the natural unit is 1.

  Here are the [diffs](https://github.com/bokkypoobah/TokenTrader/commit/376cdb1feccc4fb613daff9d6b0130b70cc942ce) of the fixed bug in in `TokenTraderFactory` and `TokenSellerFactory`

2. {{Your Name Here?}}

