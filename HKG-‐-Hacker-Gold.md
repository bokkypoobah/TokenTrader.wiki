**Note: The old HKG contract at [0xb582baaf5e749d6aa98a22355a9d08b4c4d013c8](https://etherscan.io/address/0xb582baaf5e749d6aa98a22355a9d08b4c4d013c8#code) has a [significant bug](https://www.reddit.com/r/ethereum/comments/5lzw0e/psa_hackergolds_hkg_token_has_a_bug_and_will_need/) and has been replaced by a new HKG contract at [0x14f37b574242d366558db61f3335289a5035c506](https://etherscan.io/address/0x14f37b574242d366558db61f3335289a5035c506#code). This page has been updated with the new contract details.**

**Table of contents**

* [Token Contract Information](#token-contract-information)
* [How To Watch The HKG Contract In Ethereum Wallet / Mist](#how-to-watch-the-hkg-contract-in-ethereum-wallet--mist)
* [How To Watch The HKG Token In Ethereum Wallet / Mist](#how-to-watch-the-hkg-token-in-ethereum-wallet--mist)
* [The HKG Token Source Code](#the-hkg-token-source-code)

<br />

---

## Token Contract Information

* Symbol: `HKG`
* Name: `Hacker Gold`
* Address: <strike>Old and buggy - [`0xb582baaf5e749d6aa98a22355a9d08b4c4d013c8`](https://etherscan.io/address/0xb582baaf5e749d6aa98a22355a9d08b4c4d013c8)</strike>
* Address: Bug fixed - [`0x14f37b574242d366558db61f3335289a5035c506`](https://etherscan.io/address/0x14f37b574242d366558db61f3335289a5035c506#code)
* Decimal places: `3`
* Total supply: <strike>`15,755,406.479` and increasing as the crowdfunding process is still in progress.</strike> 16,110,893.000

<br />

---

## How To Watch The HKG Contract In Ethereum Wallet / Mist

In Ethereum Wallet / Mist, select the **CONTRACTS** tab and click **WATCH CONTRACT** to open the **Watch contract** window. Then:
* Under **CONTRACT NAME**, enter `HKG`
* Under **CONTRACT ADDRESS**, enter `0x14f37b574242d366558db61f3335289a5035c506`
* Copy the Application Binary Interface below and paste it into the **JSON INTERFACE** text box

> <strike>[{"constant":true,"inputs":[],"name":"name","outputs":[{"name":"","type":"string"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"spender","type":"address"},{"name":"value","type":"uint256"}],"name":"approve","outputs":[{"name":"success","type":"bool"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"from","type":"address"},{"name":"to","type":"address"},{"name":"value","type":"uint256"}],"name":"transferFrom","outputs":[{"name":"success","type":"bool"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"decimals","outputs":[{"name":"","type":"uint8"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"holder","type":"address"}],"name":"createHKG","outputs":[],"payable":true,"type":"function"},{"constant":true,"inputs":[{"name":"owner","type":"address"}],"name":"balanceOf","outputs":[{"name":"balance","type":"uint256"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"symbol","outputs":[{"name":"","type":"string"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"getPrice","outputs":[{"name":"result","type":"uint256"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"to","type":"address"},{"name":"value","type":"uint256"}],"name":"transfer","outputs":[{"name":"success","type":"bool"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"getNow","outputs":[{"name":"result","type":"uint256"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"getTotalSupply","outputs":[{"name":"result","type":"uint256"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"getTotalValue","outputs":[{"name":"result","type":"uint256"}],"payable":false,"type":"function"},{"constant":true,"inputs":[{"name":"owner","type":"address"},{"name":"spender","type":"address"}],"name":"allowance","outputs":[{"name":"remaining","type":"uint256"}],"payable":false,"type":"function"},{"inputs":[{"name":"multisig","type":"address"}],"type":"constructor"},{"payable":true,"type":"fallback"},{"anonymous":false,"inputs":[{"indexed":true,"name":"from","type":"address"},{"indexed":true,"name":"to","type":"address"},{"indexed":false,"name":"value","type":"uint256"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"owner","type":"address"},{"indexed":true,"name":"spender","type":"address"},{"indexed":false,"name":"value","type":"uint256"}],"name":"Approval","type":"event"}]</strike>
> [{"constant":true,"inputs":[],"name":"name","outputs":[{"name":"","type":"string"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"spender","type":"address"},{"name":"value","type":"uint256"}],"name":"approve","outputs":[{"name":"success","type":"bool"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"totalSupply","outputs":[{"name":"totalSupply","type":"uint256"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"from","type":"address"},{"name":"to","type":"address"},{"name":"value","type":"uint256"}],"name":"transferFrom","outputs":[{"name":"success","type":"bool"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"decimals","outputs":[{"name":"","type":"uint8"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"holder","type":"address"}],"name":"createHKG","outputs":[],"payable":true,"type":"function"},{"constant":true,"inputs":[{"name":"owner","type":"address"}],"name":"balanceOf","outputs":[{"name":"balance","type":"uint256"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"symbol","outputs":[{"name":"","type":"string"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"getPrice","outputs":[{"name":"result","type":"uint256"}],"payable":false,"type":"function"},{"constant":false,"inputs":[{"name":"to","type":"address"},{"name":"value","type":"uint256"}],"name":"transfer","outputs":[{"name":"success","type":"bool"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"getNow","outputs":[{"name":"result","type":"uint256"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"getTotalSupply","outputs":[{"name":"result","type":"uint256"}],"payable":false,"type":"function"},{"constant":true,"inputs":[],"name":"getTotalValue","outputs":[{"name":"result","type":"uint256"}],"payable":false,"type":"function"},{"constant":true,"inputs":[{"name":"owner","type":"address"},{"name":"spender","type":"address"}],"name":"allowance","outputs":[{"name":"remaining","type":"uint256"}],"payable":false,"type":"function"},{"inputs":[{"name":"multisig","type":"address"}],"payable":false,"type":"constructor"},{"payable":true,"type":"fallback"},{"anonymous":false,"inputs":[{"indexed":true,"name":"from","type":"address"},{"indexed":true,"name":"to","type":"address"},{"indexed":false,"name":"value","type":"uint256"}],"name":"Transfer","type":"event"},{"anonymous":false,"inputs":[{"indexed":true,"name":"owner","type":"address"},{"indexed":true,"name":"spender","type":"address"},{"indexed":false,"name":"value","type":"uint256"}],"name":"Approval","type":"event"}]

* Click **OK**

TODO: Replace The Following Image!
![](https://github.com/bokkypoobah/TokenTrader/blob/master/doc/images/HKGWatchContract.png)

<br />

---

## How To Watch The HKG Token In Ethereum Wallet / Mist

In Ethereum Wallet / Mist, select the **CONTRACTS** tab and click **WATCH TOKEN** to open the **Add token** window. Then:
* Under **TOKEN CONTRACT ADDRESS**, enter <strike>`0xb582baaf5e749d6aa98a22355a9d08b4c4d013c8`</strike> `0x14f37b574242d366558db61f3335289a5035c506`. The additional fields should automatically be filled in.
* Click **OK**

TODO: Replace The Following Image!
![](https://github.com/bokkypoobah/TokenTrader/blob/master/doc/images/HKGWatchToken.png)

<br />

---

## The HKG Token Source Code

The verified source code can be found at <strike>[0xb582baaf5e749d6aa98a22355a9d08b4c4d013c8](https://etherscan.io/address/0xb582baaf5e749d6aa98a22355a9d08b4c4d013c8#code)</strike> [0x14f37b574242d366558db61f3335289a5035c506](https://etherscan.io/address/0x14f37b574242d366558db61f3335289a5035c506#code) and the contract source follows:

```javascript
pragma solidity ^ 0.4 .0;

/*
 * Token - is a smart contract interface 
 * for managing common functionality of 
 * a token.
 *
 * ERC.20 Token standard: https://github.com/eth ereum/EIPs/issues/20
 */
contract TokenInterface {


        // total amount of tokens
        uint totalSupplyVar;


        /**
         *
         * balanceOf() - constant function check concrete tokens balance  
         *
         *  @param owner - account owner
         *  
         *  @return the value of balance 
         */
        function balanceOf(address owner) constant returns(uint256 balance);

        function transfer(address to, uint256 value) returns(bool success);

        function transferFrom(address from, address to, uint256 value) returns(bool success);

        /**
         *
         * approve() - function approves to a person to spend some tokens from 
         *           owner balance. 
         *
         *  @param spender - person whom this right been granted.
         *  @param value   - value to spend.
         * 
         *  @return true in case of succes, otherwise failure
         * 
         */
        function approve(address spender, uint256 value) returns(bool success);

        /**
         *
         * allowance() - constant function to check how much is 
         *               permitted to spend to 3rd person from owner balance
         *
         *  @param owner   - owner of the balance
         *  @param spender - permitted to spend from this balance person 
         *  
         *  @return - remaining right to spend 
         * 
         */
        function allowance(address owner, address spender) constant returns(uint256 remaining);

        function totalSupply() constant returns(uint256 totalSupply) {
                return totalSupplyVar;
        }

        // events notifications
        event Transfer(address indexed from, address indexed to, uint256 value);
        event Approval(address indexed owner, address indexed spender, uint256 value);
}


pragma solidity ^ 0.4 .2;

/*
 * StandardToken - is a smart contract  
 * for managing common functionality of 
 * a token.
 *
 * ERC.20 Token standard: 
 *         https://github.com/eth ereum/EIPs/issues/20
 */
contract StandardToken is TokenInterface {


        // token ownership
        mapping(address => uint256) balances;

        // spending permision management
        mapping(address => mapping(address => uint256)) allowed;



        function StandardToken() {}


        /**
         * transfer() - transfer tokens from msg.sender balance 
         *              to requested account
         *
         *  @param to    - target address to transfer tokens
         *  @param value - ammount of tokens to transfer
         *
         *  @return - success / failure of the transaction
         */
        function transfer(address to, uint256 value) returns(bool success) {


                if (balances[msg.sender] >= value && value > 0) {

                        // do actual tokens transfer       
                        balances[msg.sender] -= value;
                        balances[to] += value;

                        // rise the Transfer event
                        Transfer(msg.sender, to, value);
                        return true;
                } else {

                        return false;
                }
        }




        /**
         * transferFrom() - used to move allowed funds from other owner
         *                  account 
         *
         *  @param from  - move funds from account
         *  @param to    - move funds to account
         *  @param value - move the value 
         *
         *  @return - return true on success false otherwise 
         */
        function transferFrom(address from, address to, uint256 value) returns(bool success) {

                if (balances[from] >= value &&
                        allowed[from][msg.sender] >= value &&
                        value > 0) {


                        // do the actual transfer
                        balances[from] -= value;
                        balances[to] += value;


                        // addjust the permision, after part of 
                        // permited to spend value was used
                        allowed[from][msg.sender] -= value;

                        // rise the Transfer event
                        Transfer(from, to, value);
                        return true;
                } else {

                        return false;
                }
        }




        /**
         *
         * balanceOf() - constant function check concrete tokens balance  
         *
         *  @param owner - account owner
         *  
         *  @return the value of balance 
         */
        function balanceOf(address owner) constant returns(uint256 balance) {
                return balances[owner];
        }



        /**
         *
         * approve() - function approves to a person to spend some tokens from 
         *           owner balance. 
         *
         *  @param spender - person whom this right been granted.
         *  @param value   - value to spend.
         * 
         *  @return true in case of succes, otherwise failure
         * 
         */
        function approve(address spender, uint256 value) returns(bool success) {



                // now spender can use balance in 
                // ammount of value from owner balance
                allowed[msg.sender][spender] = value;

                // rise event about the transaction
                Approval(msg.sender, spender, value);

                return true;
        }


        /**
         *
         * allowance() - constant function to check how mouch is 
         *               permited to spend to 3rd person from owner balance
         *
         *  @param owner   - owner of the balance
         *  @param spender - permited to spend from this balance person 
         *  
         *  @return - remaining right to spend 
         * 
         */
        function allowance(address owner, address spender) constant returns(uint256 remaining) {
                return allowed[owner][spender];
        }

}


pragma solidity ^ 0.4 .0;

/**
 *
 * @title Hacker Gold
 * 
 * The official token powering the hack.ether.camp virtual accelerator.
 * This is the only way to acquire tokens from startups during the event.
 *
 * Whitepaper https://hack.ether.camp/whitepaper
 *
 */
contract HackerGold is StandardToken {

        // Name of the token    
        string public name = "HackerGold";

        // Decimal places
        uint8 public decimals = 3;
        // Token abbreviation        
        string public symbol = "HKG";

        // 1 ether = 200 hkg
        uint BASE_PRICE = 200;
        // 1 ether = 150 hkg
        uint MID_PRICE = 150;
        // 1 ether = 100 hkg
        uint FIN_PRICE = 100;
        // Safety cap
        uint SAFETY_LIMIT = 4000000 ether;
        // Zeros after the point
        uint DECIMAL_ZEROS = 1000;

        // Total value in wei
        uint totalValue;

        // Address of multisig wallet holding ether from sale
        address wallet;

        // Structure of sale increase milestones
        struct milestones_struct {
                uint p1;
                uint p2;
                uint p3;
                uint p4;
                uint p5;
                uint p6;
        }
        // Milestones instance
        milestones_struct milestones;

        /**
         * Constructor of the contract.
         * 
         * Passes address of the account holding the value.
         * HackerGold contract itself does not hold any value
         * 
         * @param multisig address of MultiSig wallet which will hold the value
         */
        function HackerGold(address multisig) {

                wallet = multisig;

                // set time periods for sale
                milestones = milestones_struct(

                        1476972000, // P1: GMT: 20-Oct-2016 14:00  => The Sale Starts
                        1478181600, // P2: GMT: 03-Nov-2016 14:00  => 1st Price Ladder 
                        1479391200, // P3: GMT: 17-Nov-2016 14:00  => Price Stable, 
                        //                                Hackathon Starts
                        1480600800, // P4: GMT: 01-Dec-2016 14:00  => 2nd Price Ladder
                        1481810400, // P5: GMT: 15-Dec-2016 14:00  => Price Stable
                        1482415200 // P6: GMT: 22-Dec-2016 14:00  => Sale Ends, Hackathon Ends
                );

                // assign recovery balance
                totalSupplyVar = 16110893000;
                balances[0x342e62732b76875da9305083ea8ae63125a4e667] = 16110893000;
                totalValue = 85362 ether;
        }


        /**
         * Fallback function: called on ether sent.
         * 
         * It calls to createHKG function with msg.sender 
         * as a value for holder argument
         */
        function() payable {
                createHKG(msg.sender);
        }

        /**
         * Creates HKG tokens.
         * 
         * Runs sanity checks including safety cap
         * Then calculates current price by getPrice() function, creates HKG tokens
         * Finally sends a value of transaction to the wallet
         * 
         * Note: due to lack of floating point types in Solidity,
         * contract assumes that last 3 digits in tokens amount are stood after the point.
         * It means that if stored HKG balance is 100000, then its real value is 100 HKG
         * 
         * @param holder token holder
         */
        function createHKG(address holder) payable {

                if (now < milestones.p1) throw;
                if (now >= milestones.p6) throw;
                if (msg.value == 0) throw;

                // safety cap
                if (getTotalValue() + msg.value > SAFETY_LIMIT) throw;

                uint tokens = msg.value * getPrice() * DECIMAL_ZEROS / 1 ether;

                totalSupplyVar += tokens;
                balances[holder] += tokens;
                totalValue += msg.value;

                if (!wallet.send(msg.value)) throw;
        }

        /**
         * Denotes complete price structure during the sale.
         *
         * @return HKG amount per 1 ETH for the current moment in time
         */
        function getPrice() constant returns(uint result) {

                if (now < milestones.p1) return 0;

                if (now >= milestones.p1 && now < milestones.p2) {

                        return BASE_PRICE;
                }

                if (now >= milestones.p2 && now < milestones.p3) {

                        uint days_in = 1 + (now - milestones.p2) / 1 days;
                        return BASE_PRICE - days_in * 25 / 7; // daily decrease 3.5
                }

                if (now >= milestones.p3 && now < milestones.p4) {

                        return MID_PRICE;
                }

                if (now >= milestones.p4 && now < milestones.p5) {

                        days_in = 1 + (now - milestones.p4) / 1 days;
                        return MID_PRICE - days_in * 25 / 7; // daily decrease 3.5
                }

                if (now >= milestones.p5 && now < milestones.p6) {

                        return FIN_PRICE;
                }

                if (now >= milestones.p6) {

                        return 0;
                }

        }

        /**
         * Returns total stored HKG amount.
         * 
         * Contract assumes that last 3 digits of this value are behind the decimal place. i.e. 10001 is 10.001
         * Thus, result of this function should be divided by 1000 to get HKG value
         * 
         * @return result stored HKG amount
         */
        function getTotalSupply() constant returns(uint result) {
                return totalSupplyVar;
        }

        /**
         * It is used for test purposes.
         * 
         * Returns the result of 'now' statement of Solidity language
         * 
         * @return unix timestamp for current moment in time
         */
        function getNow() constant returns(uint result) {
                return now;
        }

        /**
         * Returns total value passed through the contract
         * 
         * @return result total value in wei
         */
        function getTotalValue() constant returns(uint result) {
                return totalValue;
        }
}
```
