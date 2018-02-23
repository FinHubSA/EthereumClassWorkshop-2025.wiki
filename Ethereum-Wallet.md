
[Ethereum Wallet](https://github.com/ethereum/mist) is an Ethereum UI client that lets you create accounts, send ether, deploy contracts, invoke methods of contracts and many other things. It also supports the sending and receiving of tokens. This client comes with geth bundled, however, when you run it, it will first try to find a local geth instance and connect to it. If it cannot find geth running, it will launch its own geth node and connect to the network.  

Once it launches its own node and it is ready to sync, there will be the option to connect to either the main network or one of the multiple test networks (syncing to the main network will require the node to download the full blockchain so this might take a while). It is recommended to use the test network to test and deploy smart contracts as no real ether is spent here and it can easily be mined. When launched for the first time, you will be prompted to create an account to be used as the coinbase for mining (if Ehereum wallet is being attached to a already running node, this step is skipped.  


![](https://github.com/qobolwakhe/MSc2018/blob/master/wallet1.png)  

Above, is a preview of what the wallet's overview screen looks like. At the top is the information relating to the sync status of the node and the network to which it is connected. Under accounts you can see the number of accounts linked to the wallet along with their respective balances. A list of all pending and completed transactions is available at the bottom of this page.

## Sending ether  

![](https://github.com/qobolwakhe/MSc2018/blob/master/wallet2.png)  


To send ether, go to the SEND tab. Here you can choose which account you want to send funds to, and how much. The transaction fee can also be adjusted here. Before the transaction can be executed you will be prompted for a password for the account from which funds are being sent.  

## Smart contracts

This UI comes with the ability to compile and deploy contracts written in solidity. The contract code must be entered in the provided area and can then be deployed by clicking the button at the bottom of the screen. 

![](https://github.com/qobolwakhe/MSc2018/blob/master/wallet3.png)  

Once the contract has been deployed and the transaction is confirmed, it can be accessed under the contracts tab. Here, the contract's functions can be called and its event can be viewed. 

![](https://github.com/qobolwakhe/MSc2018/blob/master/wallet4.png)  


Selecting an individual account in the accounts overview will allow you to see a complete list of all the transactions that have been executed from that account. This UI also allows the use of wallet contracts. Both single user and multi signature wallet contracts can be created just as easily as a new account. 


 Ethereum Wallet is available for download for Linux, OS X, and Windows [here](https://github.com/ethereum/mist/releases).