# Contracts
The testing was conducted on a `--dev` blockchain using `geth` `1.5.4-stable` with the following contracts:

* A dummy ERC20 token - [ERC20Token.sol](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20161219_1551/ERC20Token.sol)
* TokenTraderFactory - [TokenTraderFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20161219_1551/TokenTraderFactory.sol)
* TokenSellerFactory - [TokenSellerFactory.sol](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20161219_1551/TokenSellerFactory.sol)

# Scripts
The testing was conducted using the following scripts:

* Deploy dummy ERC20 token - [01_deployERC20Token.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20161219_1551/01_deployERC20Token.sh)
* Deploy TokenTraderFactory and TokenSellerFactory - [02_deployTokenTraderFactory.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20161219_1551/02_deployTokenTraderFactory.sh)
* Execute TokenTrader and TokenSeller methods - [03_executeOrder.sh](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20161219_1551/03_executeOrder.sh)

# Results
The results of the testing are in the following files:
* Token deployment - [tokenResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20161219_1551/tokenResults.txt)
* TokenTraderFactory and TokenSellerFactory deployment - [factoryResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20161219_1551/factoryResults.txt)
* Method execution results - [executionResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20161219_1551/executionResults.txt)

# Interpreted Results

## From [tokenResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20161219_1551/tokenResults.txt)
```
Creating ERC20 Token @ Mon, 19 Dec 2016 15:37:32 AEDT
tokenAddress=0xc56e789115db8755725e08c4c7fb844142748b8f gas=400000 gasUsed=304527
Sent 1000 ETH from eth.accounts[0] to token 0xc56e789115db8755725e08c4c7fb844142748b8f gas=100000 gasUsed=46318
Sent 1000 ETH from eth.accounts[1] to token 0xc56e789115db8755725e08c4c7fb844142748b8f gas=100000 gasUsed=61318
Expecting 1000 TokenBalance in accounts 0 and 1, 2 x 1000 in token EtherBalance
# Account                                                   EtherBalance                TokenBalance
1 0x000d1009bd8f0b1301cc5edc28ed1222a3ce671e   154820.111502480000000000     1000.000000000000000000
2 0x0014060ff383c9b21c6840a3b14aab06741e5c49    71654.172880247272460000     1000.000000000000000000
3 0xc56e789115db8755725e08c4c7fb844142748b8f     2000.000000000000000000        0.000000000000000000
```

## From [factoryResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20161219_1551/factoryResults.txt)

## From [executionResults.txt](https://github.com/bokkypoobah/TokenTrader/blob/master/testing/test_20161219_1551/executionResults.txt)