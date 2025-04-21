## Local Environment Set Up

Let’s start by cloning this repository

1. Navigate to a directory/folder of your choice using `cd example/directory` and run the following git command in your terminal:
```bash
git clone https://github.com/FinHubSA/EthereumClassWorkshop-2025.git
```

> You’ll find two main packages in the packages directory:
> - hardhat: This package contains the Hardhat framework, which is used for compiling, testing, and deploying smart contracts.
> - nextjs: This package holds the code for the frontend application built with Next.js. It includes everything related to the user interface that interacts with your deployed smart contracts.

- These packages help separate the backend (smart contracts) and frontend (UI), streamlining the development process.

2. Navigate into the `EthereumClassWorkshop-2025` then run the command `yarn install` to install the nodejs libraries
```bash
cd EthereumClassWorkshop-2025
yarn install
```

3. Open your VSCode and click on `file` then `open folder`. Find the folder you cloned your project into, click on it and then click `open` on the popup window.

<div style="flex-direction: row;">
<img src="https://github.com/user-attachments/assets/db3266f2-6c1a-4d55-8c3f-fa82f23d379d" width="400">
<img src="https://github.com/user-attachments/assets/0183d8a3-068a-4c1a-b73b-eecf02416ce4" width="400">
</div>

4. Open a terminal on you VSCode. Let’s start by running a local blockchain in a terminal with `yarn chain`.
```bash
yarn chain
```

5. Open a second terminal and run the command `yarn deploy`, which will compile and deploy the YourContract.sol smart contract, located in the `packages/hardhat/contracts` folder, in the local blockchain.
```bash
yarn deploy
```

6. In a third terminal, run `yarn start` to launch the frontend of your application.
```bash
yarn start
```

7. Open your browser and enter the url `http:localhost:3000`


This is the home page of Scaffold-ETH that we find at localhost:3000:

<img src="https://github.com/user-attachments/assets/631bf78b-7bc8-46ca-a443-bf87fa7b6f48" width="700">


### Burner Wallet

Scaffold-ETH includes a burner wallet, which is a temporary wallet created directly in the browser. It provides a simple way to quickly interact with and test your contracts on a local blockchain environment without needing to set up a persistent wallet or manually manage private keys.

<img src="https://github.com/user-attachments/assets/55ba3355-4fbc-407b-a0e3-3e487484c1a2" width="600">


### Local Faucet
Our burner wallet starts with a balance of 0 ETH, but Scaffold-ETH has a built-in faucet feature that allows you to easily add ETH to your burner wallet.

<img src="https://github.com/user-attachments/assets/7f12bb6f-8ac7-4f17-8e34-a0c085c90bff" width="300">

### Debug page

In the top left corner of the interface, you can navigate to the ‘Debug Contracts’ page, which allows you to interact with and test your deployed smart contract:

<img src="https://github.com/user-attachments/assets/5dc40564-dc78-4c73-8b0b-7098a303bc38" width="700">

This page reports the variables and the functions defined in YourContract:


For example we can test the setGreeting function to set a new value for greeting:

<img src="https://github.com/user-attachments/assets/4e1c2c99-9707-4877-b69a-41ae8b577faf" width="700">

In this case we have used the function setGreeting to update the value of the variable greeting from “Building Unstoppable Apps!!!” to “Hello World”.

### Block Explorer

Scaffold-ETH also includes a block explorer, which you can access via the button in the bottom left corner of the page:

<img src="https://github.com/user-attachments/assets/edd21a20-db3c-4279-a03c-471d0ac66974" width="700">

In this page we can check the transactions that we have executed with our wallet.


