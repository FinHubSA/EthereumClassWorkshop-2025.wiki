Consider the following smart contract:

```js
pragma solidity ^0.4.8;

contract Cookie {

  string public flavor;
  string ingredients; 

  function Cookie(string _flavor, string _ingredients) public {
      flavor = _flavor;
      ingredients = _ingredients;
  }

  function getIngredients()
    public
    constant
    returns (string)
  {
    return ingredients;
  }
}
```

Let's say you want to deploy multiple cookie contracts, each unique in the flavor. One possibility to do that is a for loop in e.g. python.

```python
from web3 import Web3, HTTPProvider, TestRPCProvider
from solc import compile_source
from web3.contract import ConciseContract

# specify which solidity contract is used
with open('Cookie.sol', 'r') as myfile:
    cookie_contract = myfile.read()

# Compile source code
compiled_sol = compile_source(cookie_contract) 
contract_interface = compiled_sol['<stdin>:Cookie']

# web3.py instance - use local chain
web3 = Web3(HTTPProvider('http://localhost:8545'))

# Instantiate contract
contract = web3.eth.contract(contract_interface['abi'], bytecode=contract_interface['bin'])

# deploy multiple instances and store address
cookies = {'chocolate chip': 'flour, sugar, eggs, chocolate chips', 'macadamia nut': 'flour, sugar, eggs, macadamia nuts'}
cookie_addresses = dict()
for flavor, ingredients in cookies.items():
    tx_hash = contract.deploy(args=[flavor, ingredients], transaction={'from': web3.eth.accounts[0], 'gas': 4100000})

    # Get contract address from deployed contract
    tx_receipt = web3.eth.getTransactionReceipt(tx_hash)
    contract_address = tx_receipt['contractAddress']

    # store values
    cookie_addresses[flavor] = contract_address
```

However, the more elegant solution is to create a contract factory in solidity code because then there is no need to store the flavors and corresponding addresses locally on your computer. They can be stored decentralized on the blockchain and everybody in your peer network will be able to interact with these contracts. We will call our contract factory *Bakery*. 

```js
pragma solidity ^0.4.8;

contract Bakery {

  // index of created contracts
  mapping(bytes32 => address) public flavorToAddress;

  // counter of deployed contracts
  int256 counter;

  // constructor
  function Bakery() {
    counter = 0;
  }

  function getContractCount()
    public
    constant
    returns(int256)
  {
    return counter;
  }

  // deploy a new contract
  function newCookie(string _flavor, string _ingredients)
    public
    constant
  {
    Cookie c = new Cookie(_flavor, _ingredients);
    flavorToAddress[keccak256(_flavor)] = address(c);
    counter += 1;
  }
}

// same as above
contract Cookie {
  
  string public flavor;
  string ingredients; 

  function Cookie(string _flavor, string _ingredients) public {
      flavor = _flavor;
      ingredients = _ingredients;
  }

  function getIngredients()
    public
    constant
    returns (string)
  {
    return ingredients;
  }
}

```
A contract factory is deployed like any other smart contract. Using `web3.py`, this is done as follows:

```python
from web3 import Web3, HTTPProvider, TestRPCProvider
from solc import compile_source
from web3.contract import ConciseContract

# specify which solidity contract is used
with open('Bakery.sol', 'r') as myfile:
    factory_contract = myfile.read() #.replace('\n', '')

# Compile source code
compiled_sol = compile_source(factory_contract)
contract_interface = compiled_sol['<stdin>:Bakery']

# web3.py instance - use local chain
web3 = Web3(HTTPProvider('http://localhost:8545'))

# Instantiate contract
contract = web3.eth.contract(contract_interface['abi'], bytecode=contract_interface['bin'])

# Deployed contract and get transaction hash
tx_hash = contract.deploy(transaction={'from': web3.eth.accounts[0], 'gas': 4100000})
```
Next, we can create an instance of the deployed contract factory and deploy our cookie contracts by calling the `newCookie(string _flavor)` function of the factory contract.

```python 
# extract factory contract address
tx_receipt = web3.eth.getTransactionReceipt(tx_hash)
factory_contract_address = tx_receipt['contractAddress']

# contract instance in concise mode
factory_contract_instance = web3.eth.contract(contract_interface['abi'], factory_contract_address, ContractFactoryClass=ConciseContract)

# deploy cookies
cookies = {'chocolate chip': 'flour, sugar, eggs, chocolate chips', 'macadamia nut': 'flour, sugar, eggs, macadamia nuts'}
for flavor, ingredients in cookies.items():
    factory_contract_instance.newCookie(flavor, ingredients, transact={'from': web3.eth.accounts[0], 'gas': 4100000})
```

Here, we do not need to store the addresses of the cookie contracts because the factory contract stores those as a mapping of flavor to address, `mapping(bytes32 => address) public flavorToAddress;`. The flavor needs to be hashed (we use the `keccak256` hashing algorithm) because a string value can not be a key in a solidity mapping. If you want to retrieve the contract address, you need to hash the flavor and then call the getter `flavorToAddress`.

```python
import sha3

flavor = 'chocolate chip'
k = sha3.keccak_256()
k.update(bytes(flavor.encode('utf-8')))
hashed_flavor = web3.toBytes(hexstr='0x'+str(k.hexdigest()))
cookie_address = factory_contract_instance.flavorToAddress(hashed_flavor)
print('Address of Chocolate Chip Cookie: ', cookie_address)
```
This will return something like

    Address of Chocolate Chip Cookie:  0x37378a35B059bD1cb54cD4aAFE746C71107dFe9D

The address can be used to get the list of ingredients
```python
# get cookie interface from contract
cookie_interface = compiled_sol['<stdin>:Cookie']
# get cookie instance with specific address
cookie_instance = web3.eth.contract(cookie_interface['abi'], cookie_address, ContractFactoryClass=ConciseContract) 

print('Chocolate Chip Cookie ingredients:')
print(cookie_instance.getIngredients())
```
which will return

    Chocolate Chip Cookie ingredients:
    flour, sugar, eggs, chocolate chips
