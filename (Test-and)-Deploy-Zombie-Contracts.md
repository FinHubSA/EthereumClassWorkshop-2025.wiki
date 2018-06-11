You should always (ALWAYS!!!) test your contracts before deploying them. To be an even better developer, you should first write your tests and then implement your functionality (this is called test-driven development). Due to the lack of time, we will not write the CryptoZombie tests in class. But we highly encourage you to practice it by writing tests on your own. 

Create a new truffle project

    $ mkdir CryptoZombies
    $ cd CryptoZombies/
    $ truffle init

and move all your contracts from lesson 1 to 5 to the *contracts/* directory. The best approach is opening Lesson 6, Chapter 1 and copying the `.sol` files from there. However, change the file names and imports to the corresponding contract names, i.e. `zombiefactory.sol` becomes `ZombieFactory.sol`.

Next, we need to create the `2_deploy_contracts.js` file in the *migrations/* folder and add the following code:

```js
var Ownable = artifacts.require("./Ownable.sol");
var SafeMath = artifacts.require("./SafeMath.sol");
var ZombieFactory = artifacts.require("./ZombieFactory.sol");
var ZombieFeeding = artifacts.require("./ZombieFeeding.sol");
var ZombieHelper = artifacts.require("./ZombieHelper.sol");
var ZombieAttack = artifacts.require("./ZombieAttack.sol");
var ZombieOwnership = artifacts.require("./ZombieOwnership.sol");

module.exports = function(deployer) {
    deployer.deploy(Ownable);
    deployer.deploy(SafeMath);
    deployer.deploy(ZombieFactory);
    deployer.deploy(ZombieFeeding);
    deployer.deploy(ZombieHelper);
    deployer.deploy(ZombieAttack);
    deployer.deploy(ZombieOwnership);
};
```

Configure the `truffle.js` file such that it reads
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

Now, we are all set to deploy the contracts. For this tutorial, we will deploy the contracts to Ganache, thus open it. In a shell, navigate to the project folder and run 

    $ truffle migrate

In Ganache, under the tab *Transactions*, you should find all your deployment transactions as well as the calls to the Migrations contract to update its state.