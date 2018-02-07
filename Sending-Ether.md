# Sending Ether  

To send a transaction using the console, the function `eth.sendTransaction` is used. It takes in as arguments the sending and receiving addresses along with the amount to be sent. The function will output a unique hash that is used to identify the transaction

```
> eth.sendTransaction({from:sender, to:receiver, value: amount})
```

Using the built-in JavaScript, variables can be set to hold these values. For example:

```javascript
> var sender = eth.accounts[0];
> var receiver = eth.accounts[1];
> var amount = web3.toWei(0.01, "ether")
```

Alternatively, the transaction can be executed in a single line:

```
> eth.sendTransaction({from:eth.coinbase, to:eth.accounts[1], value: web3.toWei(0.05, "ether")})
Please unlock account d1ade25ccd3d550a7eb532ac759cac7be09c2719.
Passphrase: 
Account is now unlocked for this session.
'0xeeb66b211e7d9be55232ed70c2ebb1bcc5d5fd9ed01d876fac5cff45b5bf8bf4'
```

If the password was incorrect the following error will be returned instead of the transaction id

```
error: could not unlock sender account
```