Geth (or Go-ETHereum) is the command line interface that allow you to run and operate a full Ethereum node. Geth is implemented in Go and allows you to mine blocks, to generate Ether, to deploy and interact with smart contracts, to transfer funds, to inspect block history, to create accounts, ... Geth can be used to connect to the public Ethereum network, also called main net, or to create your own private network for development purposes.

## Installation instructions for Ubuntu
To install from PPA

    $ sudo apt-get install software-properties-common  
    $ sudo add-apt-repository -y ppa:ethereum/ethereum  
    $ sudo apt-get update  
    $ sudo apt-get install ethereum

## Installation instructions for macOS

The easiest way to install go-ethereum is to use the Homebrew tap. If you don't have Homebrew, [install it first](http://brew.sh/). You may need to install XCode from the App Store first. Then run the following commands to add the tap and install `geth`:  

    $ brew update
    $ brew tap ethereum/ethereum
    $ brew install ethereum  

<!-- ## Installation instructions for Windows

The [download page](https://geth.ethereum.org/downloads/) provides an installer as well as a zip file. The installer puts geth into your PATH automatically. The zip file contains the command .exe files and can be used without installing.
1. Download zip file
2. Extract geth.exe from zip
3. Open a command prompt
4. chdir
5. open geth.exe

However, we strongly recommend installing a virtual box, e.g. [Oracle VirtualBox](https://www.virtualbox.org/) und running a Linux distribution for you smart contract development. -->