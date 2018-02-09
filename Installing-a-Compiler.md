## Using an online compiler

There is an online [solidity compiler](http://remix.ethereum.org/) available. However, beware that if the compiler is compromised, your contract is not safe. For this reason, it may be safer to [host your own](https://github.com/ethereum/browser-solidity) online compiler.

## Install SolC on any OS via npm
For this option, you need to install [node.js](https://nodejs.org/en/download/) first, that comes with npm - the node package manager. Check if you have it already installed by typing 
    
    npm --version

in your command prompt. Once you have node.js and npm installed, it is as easy as running

    npm install -g solc

## Install SolC on Ubuntu

Open the terminal and execute these commands:

    sudo add-apt-repository ppa:ethereum/ethereum
    sudo apt-get update
    sudo apt-get install solc
    which solc  

## Install SolC on Mac OSX

You need [brew](http://brew.sh/) in order to install on your mac

    brew tap ethereum/ethereum
    brew install solidity
    which solc  

## Install SolC on Windows

You need [chocolatey](http://chocolatey.org/) in order to install solc.

    cinst -pre solC-stable  

## py-solc

To compile solidity out of python using the [web3.py library](http://web3py.readthedocs.io/en/latest/index.html), `py-solc`, a Python wrapper around the `solc` binary, is needed. It requires the `solc` executable to be present. This library can be installed using pip:

```
pip install py-solc
```
