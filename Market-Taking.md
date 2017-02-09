Work in progress. See [this](https://github.com/bokkypoobah/TokenTrader/wiki/GNTTokenTrader-And-GNTTokenTraderFactory#market-maker-operations) in the meantime.

<br />

---

A Market Taker can:
* [Buy Tokens]() from a listed TokenTrader contract by sending ethers to the smart contract address
* [Sell Tokens]() to a listed TokenTrader contract by approving and then executing the smart contract's [Taker Sell Asset]() function

<br />

---

### Buy Tokens From A Smart Contract

To buy tokens from a smart contract, simply send ethers to the smart contract address and the tokens will be transferred to your wallet address.

Always send a small amount initially and confirm you have the process right before committing larger amounts. Refer to the [FAQ](https://github.com/bokkypoobah/TokenTrader/wiki/Frequently-Asked-Questions#why-is-it-advisable-to-initially-send-a-small-transaction-to-the-smart-contract).

Send funds from a wallet that you control. Do not send funds from exchange wallets. Refer to the  [FAQ](https://github.com/bokkypoobah/TokenTrader/wiki/Frequently-Asked-Questions#why-cant-i-buy-or-sell-tokens-fromto-the-smart-contracts-using-an-exchange-wallet).

You are responsible for your own trades. We accept no liability for errors or ommissions.

<br />

---

### Taker Sell Tokens To A Smart Contract



