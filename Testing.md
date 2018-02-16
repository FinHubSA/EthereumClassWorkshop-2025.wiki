Once you deployed your contract to a running node, you can not mutate it anymore. If you find a bug in your contract, the only possibility you have is to disable the contract, fix the bug, and deploy another instance of the contract. To mitigate this risk, it is important that you test your contract before deploying it to the production environment. 

In terms of testing strategy, you can use several testing environments before final deployment of your solution. You can use truffle develop and Ganache because they are faster and use some specific features to optimize testing. You can use geth to create a private network to check your solution on the same node implementation as one one used in production. You can also use a test network liky Ropsten or Rinkeby as an acceptance environment. Here, you will have the possibility to share the address with testers in any of these testing environments. 

You can test the features of your contract by using a dedicated testing framework. Truffle bundles such a testing framework and provides two ways to test your contract. Either JavaScript, to test you smart contract from a client's point of view, or solidity to test your smart contract within the blockchain by simulating another contract interacting with yours. Testing your contract with solidity is quite new and not the most documented option. This is why we will focus on JavaScript testing.

The main goal of such a testing strategy is to increase your level of confidence in the quality of your solution and to avoid big production issues that might compromise your credibility while harming users.

## JavaScript Testing

Using JavaScript as a testing framework will let us test our smart contract by simulating external client interactions. For that purpose, truffle integrates Mocha as JavaScript testing framework and Chai as a behaviour driven development assertion library. 

Recall the AIRMRMCoin contract.
```js
pragma solidity ^0.4.0;

contract AIFMRMCoin {


    address public minter;

    mapping (address => uint) public balances;

    event Sent(address from, address to, uint amount);

    function AIFMRMCoin() {
        minter = msg.sender;
    }

    function mint(address receiver, uint amount) {
        if (msg.sender != minter) return;
        balances[receiver] += amount;
    }

    function send(address receiver, uint amount) {
        if (balances[msg.sender] < amount) return;
        balances[msg.sender] -= amount;
        balances[receiver] += amount;
        Sent(msg.sender, receiver, amount);
    }
} 
```

In your truffle project, the testing file `./test/AIFMRMCoin.js` contains the following tests:
```js
var AIFMRMCoin = artifacts.require("./AIFMRMCoin.sol");

contract('AIFMRMCoin', function(accounts) {
     it("should initialize with 0 coins in account 0", function() {
        return AIFMRMCoin.deployed().then(function(instance) {
            return instance.balances(accounts[0]);
        }).then(function(balance) {
            assert.equal(balance.toNumber(), 0, "0 wasn't in account 0");
        });
    });
    it("should mint 10 coins if send from account 0", function() {
        return AIFMRMCoin.deployed().then(function(instance) {
            instance.mint(accounts[0], 10, {'from': accounts[0]});
            return instance.balances(accounts[0]);
        }).then(function(balance) {
            assert.equal(balance.toNumber(), 10, "10 wasn't in account 0");
        });
    });
    it("should mint no coins if send from account 1", function() {
        return AIFMRMCoin.deployed().then(function(instance) {
            instance.mint(accounts[1], 10, {'from': accounts[1]});
            return instance.balances(accounts[1]);
        }).then(function(balance) {
            assert.equal(balance.toNumber(), 0, "0 wasn't in account 1");
        });
    });
})

```
The first test checks whether there are 0 coins in account 0 when the contract is first deployed. Obviously, one should check that for every account there is. 

The second test checks that account 0 is able to mint 10 coins and store those in her own wallet. After the call of the `mint` function, the balance should be equal to 10.

Finally, the third test checks whether only account 0, the account that deployed the contract, is able to mint coins. Here, we try to call the `mint` function from account 1 and check its balance afterwards. It should still equal zero because the transaction should be rejected. 

To execute these tests, navigate in the root folder of your truffle project and run the command

    truffle test --network ganache

It will give you a summary of passing and failing tests. 