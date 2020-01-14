MetaMask is a browser extension for Chrome or Firefox that adds an Ethereum connection through a remote Ethereum node called [Infura](https://infura.io/). Infura lets you connect to the main and the test networks. You can also connect MetaMask to your private node or to a running node emulator. MetaMask is still in an early stage of development and can be quite buggy at times. 

To install MetaMask, go to their webpage https://metamask.io/ and click on "GET FIREFOX ADDON" or "GET CHROME ADDON", which ever browser you prefer. After you have clicked on through the install dialog, the MetaMask fox icon will appear in the upper right corner of your browser. The introduction video on that website is also highly recommended.

MetaMask uses the vault concept to contain the keys that correpond to your accounts. It stores them client side in your browser and handles the signature of your transactions before sending them to the node your are connected to. The vault is protected with a global password that is not stored anywhere online. You should, of course, keep it very safe but MetaMask also asks you to save a seed phrase that you may use to restore your password later. 

There are two possibilities to initialize a vault. You can eiher create a vault and MetaMask will generate a random seed phrase or you can restore a vault from an existing seed phrase. This means you can move with your vault. 

One unfortunate behavior of MetaMask that you have to keep in mind is that it does not create separate vaults for different nodes but keeps all accounts, whether they belong to the main net or an emulator, in the same vault. Therefore, carefully rename all your accounts in your vault to make sure you know where they belong to. When you initialize your vault, MetaMask creates an account on the main Ethereum network by default and calls it *Account 1*. It is highly recommended to rename that account to *Main 1* or something like that. This way, you are more likely to remember that this account belongs to the main network. To do that, click on the three burger icon to the left of the account name, click on *Details* and edit by clicking on the pencil (pictures of how to do that are in the section below).

## Connecting Ganache and MetaMask

We are going to work with the node emulator Ganache for development. To connect to Ganache's network, open Metamask, log in, and click on the network tab, click on *Custom RPC*:

![enter image description here](https://lh3.googleusercontent.com/pvUpXgLewDi95KPKkqP0kcpF9ZCKknAFGJoIOQK0G5-y-bnldHIDe0xisHgW3MTpAXOlcwpbqvMt)

Fill in the Ganache properties and click on *Save*:

![enter image description here](https://lh3.googleusercontent.com/cJx3V6xrQxzuWaruqIg-igYriENhK_nkoPOzD9mDUly4UJHFYo-6LDXjHLTQUJVGLJvWRe29b_DO)

You should now see Ganache listed as one of the networks and you are automatically connected to that network. You can click on the X to leave this view:

![enter image description here](https://lh3.googleusercontent.com/TvUEvgH38wjYwFLbnQYOYMsEzl-Q556wCJ_zUtjIzrQhSVpPsW42KrxKObBw3g62IfsGARO0F7kc)

Next, we need to import the Ganache accounts. For that, switch to Ganache and click on the key symbol of the first account:

![enter image description here](https://lh3.googleusercontent.com/HMC3CGHpAD0tyC5ufvX9M0tWHl5XE1uWHivm7rZNHq2mWzXw0yJCjPiLnr2fQx83PEPwI6cgkri4)

Copy the displayed key:

![enter image description here](https://lh3.googleusercontent.com/zqyJvPDdXyip3HalNoXMeWGrHuinWVbNd4EG83Aa525E2fgGLv5wReI4WXgIjYcSCkinS4d8PazO)

Switch back to MetaMask and click on the coloful circle. Then click on *Import Account*:

![enter image description here](https://lh3.googleusercontent.com/PUPZeUOMuzaSNQJMxmi_nYNv3AmUNmX-grpAwZgjfSa8k1kwVk3TglGY-yZslZ8_tuvqhnsb1kcj)

Paste the key you just copied and click *Import*:

![enter image description here](https://lh3.googleusercontent.com/YLH09t8gtFXsIlNfIHc74IGnM-ChOObhJBzMcxNNZX7zXNcH58TouSzwhAz3h7bT3O-GSSWXCYnR)

MetaMask stores all keys in one vault and whenever you add an account, the names are generically generated. To keep them apart from all your other accounts, we are going to rename it. Click on the burger icon on the left:

![enter image description here](https://lh3.googleusercontent.com/XhhLnYP3igRR7WdTfjOiVjC58aMGQGfvFRm-TIhBPxORu_89gWq7h4lFyQ2czMzmh4NpeFtoCck-)

Click on *Details*:

![enter image description here](https://lh3.googleusercontent.com/O1NFij9SrXTFDPJn-d6LvOCpCgT7OCpc2U1l3gbaOVNPZzQLB-TSSHx4aFXOkRzzXXOYDe4ZWAwU)

Click on the little edit pencil:

![enter image description here](https://lh3.googleusercontent.com/IuWg-blRpR17YEoIUUPqZLtWjwlaXR7slffapJqUfn92qPHVqufMx4O5_nml-BWIc4XiUX9rzGUS)

And rename the account:

![enter image description here](https://lh3.googleusercontent.com/AS3ghWXh_1GoRc0QUbirO5WqNqt8QwPCBADCLyZw67hMF1mML1lKIpLS_2gIezFPBOkBaivyHcXW)

Repeat these steps until you have the first 3 Ganache accounts imported:

![enter image description here](https://lh3.googleusercontent.com/MFslfObgHHHqpmQk4NWJ0uQAsPlzcSypIHXzJOAKoFFSQzIVWz4OuMM9mt1ApXiAxyFlJJAehi2Z)

This is it, MetaMask is connected to Ganache.
