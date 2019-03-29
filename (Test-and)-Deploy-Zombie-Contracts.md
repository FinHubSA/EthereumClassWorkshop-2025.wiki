You should always (ALWAYS!!!) test your contracts before deploying them. To be an even better developer, you should first write your tests and then implement your functionality (this is called test-driven development). Due to the lack of time, we will not write the CryptoZombie tests as part of the preparation. But we highly encourage you to practice it by writing tests on your own. 

Create a new Truffle project. This time, we will make use of a Truffle box. Truffle boxes are boilerplates that come with all the neccessary ingredients to build a DApp. The box we are going to use is a derivation from the [pet-shop box](http://truffleframework.com/boxes/pet-shop) and it includes the bare minimum for us to develop some front-end user interface. If you are an advanced front-end developer, check out the other boxes Truffle provides [here](http://truffleframework.com/boxes/). You can even configure your [own box](http://truffleframework.com/docs/advanced/configuration).

Unbox the Truffle box like so

    $ mkdir CryptoZombies
    $ cd CryptoZombies/
    $ truffle unbox sabinebertram/tutorial-truffle-box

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

The `truffle.js` file has already been preconfigured for you. You can either deploy your contracts to the `truffle develop` emulator or to Ganache.

Now, we are all set to deploy the contracts. For this tutorial, we will deploy the contracts to Ganache, thus open it. In a shell, navigate to the project folder and run 

    $ truffle migrate --network ganache

In Ganache, under the tab *Transactions*, you should find all your deployment transactions as well as the calls to the Migrations contract to update its state.

The compiled contracts can be found in the *build/contracts/* directory.