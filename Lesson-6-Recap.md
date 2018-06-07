Every DApp needs a Front End. This lesson severs as a very short introduction in front-end development with JavaScript and Web3.js.

* Chapter 1: introduces Web3.js
    * Ethereum nodes only speak a language called JSON-RPC
    * the query langues is very ugly
    * Web3.js is a wrapper to conviniently interact with the Etherem node
    * insert it into you html file

* Chapter 2: Web3 Providers
    * setting a Web3 Provider in Web3.js indicates which node the webpage should be talking to handle reads and writes
    * [Infura](https://infura.io/): is a service that maintains several Ethereum nodes you can connect to
    * [Metamask](https://metamask.io/): is a browser extension that helps you manage your accounts and also talks to Infura under the hood

* Chapter 3: How to talk to a contract
    * you need two things: the contract address and the contract ABI
    * contract ABI: 
        * stands for Application Binary Interface
        * is a compiled version of your contract written in JSON
    * contract address:
        * you will get that as a return value when you deploy the contract
    ```js
    myContract = new web3js.eth.Contract(contractABI, contractAddress);
    ```

* Chapter 4: How to call a function of the contract
    * there are two methods to call a function
        * `call`: is used for `view` and `pure` functions
        * `send`: is used for functions that are not `view` or `pure
    ```js
    myContract.methods.getMethod().call();
    ```

* Chapter 5: interaction with Metamask

* Chapter 6: displaying information

* Chapter 7: how to send a transaction
    * `send`ing a transaction requires the `from` argument
    * it is the address of account the transaction is send from
    * this will be `msg.sender` in the Solidity code
    * other possible arguments are `gas` and `gasPrice` 
     ```js
    myContract.methods.setMethod().send({from: web3.eth.accounts[0]});
    ```

* Chapter 8: how to call payable functions
    * `payable` functions need an extra argument, `value`
    * the value has to be specified in Wei, the smallest unit of Ether
    * 1 Ether = 10^18 Wei
     ```js
    myContract.methods.payableMethod().send({from: web3.eth.accounts[0], value: web3js.utils.toWei("0.001", "ether") });
    ```

* Chapter 9: how to listen to events
    * you can subscribe to events
    ```js
    myContract.events.MyEvent({ filter: { _to: web3.eth.accounts[0] } })
    .on("data", function(event) {
    let data = event.returnValues;
    // Something just happend
    // Do something here to update the UI to show it
    }).on("error", console.error);
    ```
    * using the `indexed` keyword when defining your event in Solidity lets you filter for certain events
    * you can even filter the entire blockchain for past events
    ```js
    myContract.getPastEvents("MyEvent", { fromBlock: 0, toBlock: "latest" })
    .then(function(events) {
    // `events` is an array of `event` objects that you can iterate
    // retrieve data just as done above
    });
    ```
