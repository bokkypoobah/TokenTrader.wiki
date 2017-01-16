The testing scripts and results are available in [testing/test_20170115_1619](https://github.com/bokkypoobah/TokenTrader/tree/master/testing/test_20170115_1619).

## Running The Test

These testing scripts were run on OS/X and should run on Ubuntu.

Start [00_runGeth.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170115_1619/00_runGeth.sh) in one terminal window.

Run the following in a separate terminal window:
* [01_deployERC20Token.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170115_1619/01_deployERC20Token.sh)
* [02_deployTokenTraderFactory.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170115_1619/02_deployTokenTraderFactory.sh)
* [03_executeOrder.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170115_1619/03_executeOrder.sh)
* [04_testOther.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170115_1619/04_testOther.sh)
* [05_checkEvents.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170115_1619/05_checkEvents.sh)

The results from the tests above are generated in:
* [tokenResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170115_1619/tokenResults.txt)
* [factoryResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170115_1619/factoryResults.txt)
* [executionResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170115_1619/executionResults.txt)
* [otherResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170115_1619/otherResults.txt)
* [eventResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20170115_1619/eventResults.txt)

