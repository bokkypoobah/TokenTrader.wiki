The testing scripts and results are available in [testing/test_20170125_0829](https://github.com/bokkypoobah/TokenTrader/tree/master/testing/test_20170125_0829).

## Running The Tests

These testing scripts were run on OS/X and should run on Ubuntu. These tests test out the methods of [TokenTraderFactory](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenTraderFactory.sol), [TokenSellerFactory](https://github.com/bokkypoobah/TokenTrader/blob/bff53acd33b07c85aa611d5011816c069cebcc54/contracts/TokenSellerFactory.sol) and the original [GNT SellOnly TokenTraderFactory](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/GNTTokenTraderFactory.sol).

Start [00_runGeth.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/00_runGeth.sh) in one terminal window.

Run the following in a separate terminal window:
* [01_deployERC20Token.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/01_deployERC20Token.sh)
* [02_deployTokenTraderFactory.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/02_deployTokenTraderFactory.sh)
* [03_executeOrder.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/03_executeOrder.sh)
* [04_testOther.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/04_testOther.sh)
* [05_checkEvents.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/05_checkEvents.sh)

<br />

# Testing Details

* [01_deployERC20Token.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/01_deployERC20Token.sh)
  * Deploys test ERC20 tokens A, B and C. This contract is not being tested, it is just used for testing.
  * Sets up accounts 0, 1 and 2 with 1000 tokens
  * Results in [tokenResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/tokenResults.txt), details in [tokenOutput.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/tokenOutput.txt)
* [02_deployTokenTraderFactory.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/02_deployTokenTraderFactory.sh)
  * Deploys TokenTraderFactory, TokenSellerFactory and GNTTokenTraderFactory
  * Creates TokenTrader(buy @ 1.1, sell @ 1.2), TokenSeller(sell @ 1.2) and GNTTokenTrader (sell @ 1.3) contracts
  * Deposits 100 ETH in the TokenTrader contracts
  * Transfers 100 tokens in the TokenTrader, TokenSeller and GNTTokenTrader contracts
  * Confirms the ETH and token balances
  * Results in [factoryResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/factoryResults.txt), details in [factoryOutput.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/factoryOutput.txt)
* [03_executeOrder.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/03_executeOrder.sh)
  * Results in [executionResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/executionResults.txt), details in [executionOutput.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/executionOutput.txt)
* [04_testOther.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/04_testOther.sh)
  * Results in [otherResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/otherResults.txt), details in [otherOutput.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/otherOutput.txt).
* [05_checkEvents.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/05_checkEvents.sh)
  * Results in [eventResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/eventResults.txt), details in [eventOutput.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170125_0829/eventOutput.txt).

Note:
* Balances are checked to 0.01 differences so I can ignore the minute changes due to gas cost.