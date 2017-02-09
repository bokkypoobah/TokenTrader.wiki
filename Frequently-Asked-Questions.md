#### I've read and absorbed this whole Wiki but I still need help. Can anyone help me?

Please email [Support](mailto:support@cryptoderivatives.market)

<br />

#### I am interested in trading token XYZ and it is not listed on the website. Can you list it?

If the token is fully ERC20-compliant, just go ahead and create your trade contracts. This website will automatically pick up the new token. If there are any errors with the display or decimal places, please email [Support](mailto:support@cryptoderivatives.market) and it will be adjusted.

<br />

#### Do I have to registered a username or be verified to use this exchange?

No. All you need is your Ethereum account to create the smart contracts, or execute the trades against the smart contracts.

<br />

#### What wallets can I use to store these ERC20 tokens?

The standard wallets are:

* [Ethereum Wallet or Mist](https://github.com/ethereum/mist/releases). Mist is a decentralised application (Dapp) browser, and Ethereum Wallet is one of the apps that run within the Mist browser. You can download the Ethereum Wallet which is Mist packaged with only the Ethereum Wallet Dapp.

* [Parity](https://ethcore.io/parity.html). Parity is a full Ethereum node client and provides a wallet interface in it's web front-end.

* https://www.myetherwallet.com/ is a client-side JavaScript wallet run within your web browser. Always check that you have the correct URL for this site as there are phishers that copy this software and run it from similar named websites, with modifications to steal your private keys.

<br />

#### How are the ERC20 tokens stored in the wallets?

Your account's token balance is stored as a mapping table in the token contract. View the source code any of the [ERC20 tokens](https://github.com/bokkypoobah/TokenTrader/wiki/ERC20-Tokens) and you will find a data structure within the contract like `mapping (address => uint256) balances`. This data structure holds the balances for each account that has a token balance.
