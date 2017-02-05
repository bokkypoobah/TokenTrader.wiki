The testing scripts and results are available in [testing/test_20170205_1849](https://github.com/bokkypoobah/TokenTrader/tree/master/testing/test_20170205_1849).

## Running The Tests

These testing scripts were run on OS/X and should run on Ubuntu. These tests test out the methods of [TokenTraderFactory](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenTraderFactory.sol), [TokenSellerFactory](https://github.com/bokkypoobah/TokenTrader/blob/376cdb1feccc4fb613daff9d6b0130b70cc942ce/contracts/TokenSellerFactory.sol) and the original [GNT SellOnly TokenTraderFactory](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/GNTTokenTraderFactory.sol).

Start [00_runGeth.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/00_runGeth.sh) in one terminal window.

Run the following in a separate terminal window:
* [01_deployERC20Token.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/01_deployERC20Token.sh)
* [02_deployTokenTraderFactory.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/02_deployTokenTraderFactory.sh)
* [03_executeOrder.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/03_executeOrder.sh)
* [04_testOther.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/04_testOther.sh)
* [05_testBug.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/05_testBug.sh)
* [06_checkEvents.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/06_checkEvents.sh)

<br />

# Testing Details

* [01_deployERC20Token.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/01_deployERC20Token.sh)
  * Deploys test ERC20 tokens A, B and C. This contract is not being tested, it is just used for testing
  * Sets up accounts 0, 1 and 2 with 1000 tokens
  * Results in [tokenResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/tokenResults.txt), details in [tokenOutput.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/tokenOutput.txt)
* [02_deployTokenTraderFactory.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/02_deployTokenTraderFactory.sh)
  * Deploys TokenTraderFactory, TokenSellerFactory and GNTTokenTraderFactory
  * Creates TokenTrader(buy @ 1.1, sell @ 1.2), TokenSeller(sell @ 1.2) and GNTTokenTrader (sell @ 1.3) contracts
  * Deposits 100 ETH in the TokenTrader contracts
  * Transfers 100 tokens in the TokenTrader, TokenSeller and GNTTokenTrader contracts
  * Confirms the ETH and token balances
  * Results in [factoryResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/factoryResults.txt), details in [factoryOutput.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/factoryOutput.txt)
* [03_executeOrder.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/03_executeOrder.sh)
  * Results in [executionResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/executionResults.txt), details in [executionOutput.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/executionOutput.txt)
* [04_testOther.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/04_testOther.sh)
  * Results in [otherResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/otherResults.txt), details in [otherOutput.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/otherOutput.txt)
* [05_testBug.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/05_testBug.sh)
  * Results in [bugResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/bugResults.txt), details in [bugOutput.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/bugOutput.txt)
* [06_checkEvents.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/06_checkEvents.sh)
  * Results in [eventResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170205_1849/eventResults.txt)

Note:
* Balances are checked to 0.01 differences so I can ignore the minute changes due to gas cost.

<br />

---

## Why Are My Development And Testing Scripts Bash Shell Scripts?

I was asked a question like this by Roland Kofler. And why not Truffles/Mocha/Testrpc/EthereumJS? Following is my answer:

> Thanks for asking. In short, I'm too lazy to manage too many additional components like node, testrpc, ethereumjs, truffles, mocha. I'm not a JavaScript fan, and don't like npm hell. And I like to know exactly what is going on.

> The longer version:

> 1. I don't like to have too many dependent components for my testing, e.g. node, testrpc, truffles, npm, ... When there is a new version of the component, I'll have to download the new version and get all the libraries in place. My testing "framework" just depends on bash shell scripts. Not much will need to be done to install and run the code.
> 2. If anyone want to run the same test, it is all there. Just need a version of `geth`. Don't have to install anything else.
> 3. The scripts could be done a little better - e.g., by further packaging up common scripting code, but I'll do that incrementally when I have to do further work on it.
> 4. All the results are there if anyone else (or myself after a period of time) want to check it without having to install the environment to run the tests.
> 5. I've some further script that I did not include so I can save and restore the blockchain. If I've got 01_ and 02_ completed and working, I save the blockchain data at that point. I can then restore the blockchain data over and over while I develop and test 03_, 04_ and so on.
> 6. I am running my smart contract code directly against the environment I am deploying to. Not a simulation environment like testrpc / ethereumjs.
> 7. I'm using the same style of scripts that I use normally. I don't have to think too much about setting up the environment.
> 8. The scripts will run on Linux and OS/X and perhaps Windows with Cygwin.