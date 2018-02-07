# Solidity


[Solidity](https://solidity.readthedocs.io/en/develop/) is a contract-oriented, high-level language whose syntax is similar to that of JavaScript and it is designed to target the Ethereum Virtual Machine (EVM).  To get started you can find an introduction to the language in the [Solidity documentation](https://solidity.readthedocs.org/). As you will see, it is possible to create contracts for voting, crowdfunding, blind auctions, multi-signature wallets and more. 

## Installing Solidity

If you want to experiment with small contracts, you can try [Remix](https://remix.ethereum.org/). This is a web based IDE and does not require any installation. It is developed by the Ethereum foundation, and is therefore made specifically for developing for Ethereum. There's an HTML window to test your own GUI, and a Javascript console. If you want to use it without connection to the Internet, download the ZIP files as explained on [this page](https://github.com/ethereum/browser-solidity/tree/gh-pages)  

### npm/ Node.js  

To use the latest stable version of the Solidity compiler via Node.js you can install it via npm:  

    npm install solc  

If this package is installed globally (`npm install -g solc`), a command-line tool called `solcjs` will be available. To see all the supported features, execute `solcjs --help`

## Available solidity integrations  

* [IntelliJ IDEA plugin](https://plugins.jetbrains.com/plugin/9475-intellij-solidity)  
      Solidity plugin for IntelliJ IDEA (and all other JetBrains IDEs)  

* [Visual Studio Extension](https://visualstudiogallery.msdn.microsoft.com/96221853-33c4-4531-bdd5-d2ea5acc4799/)  
      Solidity plugin for Microsoft Visual Studio that includes the Solidity compiler.  

* [Package for SublimeText — Solidity language syntax](https://packagecontrol.io/packages/Ethereum/)  
      Solidity syntax highlighting for SublimeText editor.

* [Atom Solidity Linter](https://atom.io/packages/linter-solidity)  
      Plugin for the Atom editor that provides Solidity linting.