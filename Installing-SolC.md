## Install SolC on any OS via npm
For this option, you need to install [node.js](https://nodejs.org/en/download/) first, that comes with npm - the node package manager. Check if you have it already installed by typing 
    
    $ npm --version

in your command prompt. Once you have node.js and npm installed, it is as easy as running

    $ npm install -g solc

If your are running this on Ubuntu, make sure to run it with super-user rights, i.e. `sudo npm ...`

## Installation instructions for Ubuntu

Open the terminal and execute these commands:

    $ sudo add-apt-repository ppa:ethereum/ethereum
    $ sudo apt-get update
    $ sudo apt-get install solc

## Installation instructions for macOS

Open the terminal and execute these commands:

    $ brew tap ethereum/ethereum
    $ brew install solidity

Make sure to have  [homebrew]((http://brew.sh/)) installed.


<!-- ## Install SolC on Windows

You need [chocolatey](http://chocolatey.org/) in order to install solc.

    cinst -pre solC-stable   -->

## py-solc

To compile solidity out of python using the [web3.py library](http://web3py.readthedocs.io/en/latest/index.html), `py-solc`, a Python wrapper around the `solc` binary, is needed. It requires the `solc` executable to be present. This library can be installed using pip:


    $ pip install py-solc


## Using an online compiler

There is an online [solidity compiler](http://remix.ethereum.org/) available. However, beware that if the compiler is compromised, your contract is not safe. For this reason, it may be safer to [host your own](https://github.com/ethereum/browser-solidity) online compiler.