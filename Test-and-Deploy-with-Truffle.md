Using JavaScript as a testing framework will let you test your smart contract by simulating external client interactions. For that purpose, truffle integrates Mocha as JavaScript testing framework and Chai as a behaviour driven development assertion library. 

Recall the AIRMRMCoin contract.
```js
pragma solidity ^0.4.20;

contract AIFMRMCoin {

    address public minter;

    mapping (address => uint) public balances;

    event Transfer(address from, address to, uint amount);

    constructor() public {
        minter = msg.sender;
    }

    function mint(address _receiver, uint _amount) external {
        if (msg.sender != minter) return;
        balances[_receiver] += _amount;
    }

    function transfer(address _receiver, uint _amount) external {
        if (balances[msg.sender] < _amount) return;
        balances[msg.sender] -= _amount;
        balances[_receiver] += _amount;
        emit Transfer(msg.sender, _receiver, _amount);
    }
} 
```

Note that this coin does not follow any ERC standard (see e.g. [here](https://medium.com/wepower/erc-standards-to-move-ethereum-forward-erc-20-erc-223-erc-721-e1712456449d)). Let us create a truffle project for the contract written above:

    $ mkdir AIFMRMCoin
    $ cd AIRMRMCoin/
    $ truffle init

Create a file called `AIFMRMCoin.sol` inside the *contracts/* folder and copy the above defined contract to that file. Also, create a file called `2_deploy_contracts.js` in the *migrations/* folder and paste the following code:

```js
var AIFMRMCoin = artifacts.require("./AIFMRMCoin.sol");

module.exports = function(deployer) {
    deployer.deploy(AIFMRMCoin);
};
```
To recap the Truffle folder structure, have a look [[here|Truffle]].

## Testing 

In the *test/* folder, create a file called `AIFMRMCoin.js`. We want to test the following aspects:
* the minter is set to the address deploying the contract
* all addresses have zero coins on deployment
* minting works when the function is called from the minter address
* minting does not work when the function is called from any other address
* transfering coins works

Here is the test file: 
```js
var AIFMRMCoin = artifacts.require("./AIFMRMCoin.sol");

contract('AIFMRMCoin', function(accounts) {
    it("should set account 0 to the minter", function() {
        return AIFMRMCoin.deployed().then(function(instance) {
            return instance.minter();
        }).then(function(minter) {
            assert.equal(minter, accounts[0], "minter wasn't properly set");
        })
    });
    for (let i = 0; i < 10; i++) {
        it("should initialize with 0 coins in account" + i.toString(), function() {
            return AIFMRMCoin.deployed().then(function(instance) {
                return instance.balances(accounts[i]);
            }).then(function(balance) {
                assert.equal(balance.toNumber(), 0, "0 wasn't in account" + i.toString());
            });
        });   
    };    
    it("should mint 10 coins if sent from account 0", function() {
        return AIFMRMCoin.deployed().then(function(instance) {
            instance.mint(accounts[0], 10, {'from': accounts[0]});
            return instance.balances(accounts[0]);
        }).then(function(balance) {
            assert.equal(balance.toNumber(), 10, "10 wasn't in account 0");
        });
    });
    it("should mint no coins if sent from account 1", function() {
        return AIFMRMCoin.deployed().then(function(instance) {
            instance.mint(accounts[1], 10, {'from': accounts[1]});
            return instance.balances(accounts[1]);
        }).then(function(balance) {
            assert.equal(balance.toNumber(), 0, "0 wasn't in account 1");
        });
    });
    it("should transfer 5 coins from account 0 to account 1", function() {
        return AIFMRMCoin.deployed().then(function(instance) {
            AIFMRMCoinInstance = instance;
            return AIFMRMCoinInstance.transfer(accounts[1], 5, {'from': accounts[0]});
        }).then(function () {
            return AIFMRMCoinInstance.balances(accounts[0]);
        }).then(function(balance) {
            assert.equal(balance.toNumber(), 5, "5 wasn't in account 0");
        }).then(function () {
            return AIFMRMCoinInstance.balances(accounts[1]);
        }).then(function(balance) {
            assert.equal(balance.toNumber(), 5, "5 wasn't in account 1");
        });
    });
    // add more tests here
})
```
Of course, this test file is not complete. For example, you need to test the behaviour of your contract when you send coins from an address that does not hold the neccessary funds.

To run your test, open a shell, navigate to your project directory, and run

    $ truffle test

## Deploying

Once you are certain that your contract behaves the way you intended, you can deploy it. First, we need to configure the `truffle.js` file. Open it and add the following information
```js
module.exports = {
    networks: {
        development: {
            host: "localhost",
            port: 9545,
            network_id: "*" // Match any network id
        }
    }
};
```
For now, we will only deploy to private nodes or emulators. Therefore, the host is `localhost`. Different nodes and emulators listen to different ports by default:
* Ganache: 7545
* Truffle develop: 9545
* Private node: whatever you specified in the `genesis.json` file


### Using Truffle's built-in emulator
Open a shell and navigate to your project directory. Then run the command 

    $ truffle develop --log

to start an Ethereum emulator. Make sure that the port in the `truffle.js` file is set to 9545. Then, in a second shell, run

    $ truffle migrate

To redeploy the contract after altering it, run

    $ truffle migrage --compile-all --reset

* `compile-all`: forces a recompilation of all your solidity files
* `reset`: resets the state of the migrations contract and foresees a rerun of all the migration scripts

Once you deployed your contract, you should see four transactions in the logs:
* deployment of the `Migrations.sol` contract
* call to the Migrations contract to update the last completed migration field of the Migrations contract
* deployment of the `AIFMRMCoin.sol` contract
* call to the Migrations contract to update the last completed migration field Migrations contract

### Using Ganache
Open Ganache to start an Ethereum emulator. Make sure that the port in the `truffle.js` file is set to 7545 (or whatever you changed the port in Ganache to). Then, migrate your contracts as explained above. 

### Using your private node
Start your private node by navigating to its directory and running

    $ ./startnode.sh

Make sure that the port in the `truffle.js` file is set to 8545 (or whatever you set it to in the `genesis.json` file). Then, migrate your contracts as explained above. 