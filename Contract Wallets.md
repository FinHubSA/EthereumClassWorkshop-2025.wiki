
Simple Ethereum accounts can be thought of as private/public key pairs used to sign transactions and transfer value. Another type of account is the contract account, which has no private key but has an address, code, and storage. Contract wallets are built with contract accounts, utilizing the ability of contract accounts to hold and run code and to store data. Fundamentally, wallet contracts are smart-contracts that allow for advanced features such as transaction logging, multi signature, withdrawal limits, and more.

Because contract wallets are controlled by code, it is possible to customize their behavior. However, that code has been written by human so it is ultimately controlled by an account with its private/public key pair. In contrast to simple accounts, which are only able to keep track of outgoing transactions, contract walltes can also listen to incoming transactions. Furthermore, contract wallets can be set up as either simple or multi signature wallets. On the down side, creating contract wallets costs gas as it is fundamentally a contract, which required some computation in order to be deployed, whereas creating accounts does not cost any gas. In fact, just like a standard contract, whenever it is invoked, a contract wallet will incur a cost.  

Unlike accounts, wallet addresses are not very easily derivable from the private key, therefore you need to make sure you keep track of the wallet address. 

## Simple and multi signature wallets

Simple wallets and multi signature wallets are both examples of contract wallets that are created and owned by accounts. With a simple wallet, only a single account both creates and owns the wallet. A multi signature wallet on the other hand has several owner accounts one of which will also be the creator account. Once a wallet contract has been created, the role of managing or controlling the wallet will be the responsibility of its owners. The authority of an account lies in the private key of that account, which is required to sign the necessary transactions. Hence whoever controls that private key is ultimately in charge.  

Multi signature wallets require m out of n signatures  in order to access the funds held . They also have the additional functionality of allowing the user to define a daily limit, and as long as this daily limit is not exceeded, any one owner account can authorize a spend transaction.

![](https://github.com/qobolwakhe/MSc2018/blob/master/wallet5.png)  

