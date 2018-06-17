MetaMask is a browser extension for Chrome or Firefox that adds an Ethereum connection through a remote Ethereum node called [Infura](https://infura.io/). Infura lets you connect to the main and the test networks. You can also connect MetaMask to your private node or to a running node emulator. MetaMask is still in an early stage of development and can be quite buggy at times. 

To install MetaMask, go to their webpage https://metamask.io/ and click on "GET FIREFOX ADDON" or "GET CHROME ADDON", which ever browser you prefer. After you have clicked on through the install dialog, the MetaMask fox icon will appear in the upper right corner of your browser. 

MetaMask uses the vault concept to contain the keys that correpond to your accounts. It stores them client side in your browser and handles the signature of your transactions before sending them to the node your are connected to. The vault is protected with a global password that is not stored anywhere online. You should, of course, keep it very safe but MetaMask also asks you to save a seed phrase that you may use to restore your password later. 

There are two possibilities to initialize a vault. You can eiher create a vault and MetaMask will generate a random seed phrase or you can restore a vault from an existing seed phrase. This means you can move with your vault. 

One unfortunate behaviour of MetaMask that you have to keep in mind is that it does not create separate vaults for different nodes but keeps all accounts, whether they belong to the main net or an emulator, in the same vault. Therefore, carefully rename all your accounts in your vault to make sure you know where they belong to. 

When you initialize your vault, MetaMask creates an account on the main Ethereum network by default and calles it *Account 1*. It is highly recommended to rename that account to *Main 1* or something like that. This way, you are more likely to remember that this account belongs to the main network. 

We are going to work with the node emulator Ganache for development. Ganache always creates the same 10 accounts when you start it (as long as you don't change the default settings). It makes sense to import at least the first 3 accounts from there into MetaMask. How to do that will be explained in the tutorials. 

Since MetaMask is very fragile and buggy, there is a Slack channel that will help you with your problems. You can find it [here](http://slack.metamask.io).