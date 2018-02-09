
Geth provides account management via the `account` subcommand:  

	geth account <command> [options...] [arguments...]  

Manage accounts lets you create new accounts, list all existing accounts, import a private key into a new account, migrate to newest key format and change your password. Keys are stored under `<DATADIR>/keystore`>. These ought to be backed up regularly! The newest format of the keyfiles is: `UTC--<created_at UTC ISO8601>-<address hex>`. The order of accounts when listing is lexicographic, but as a consequence of the timespamp format, it is actually the order of creation.

## Creating and updating account.

	geth account new  

will create a new account and print the address. On the console, use:

	> personal.newAccount("passphrase")  

Account passwords can be updated on the command line with the `update` subcommand with the account address or its index as argument.

### Example

	geth account new
	Your new account is locked with a password. Please give a password.  Do not forget this password.  
	Passphrase:  
	Repeat Passphrase:  
	Address: {c385233b188811c9f355d4caec14df86d6248235}  


## Listing accounts and checking balances  

From the command line, 
	
	geth account list  

will list your accounts in order of creation. When using the consoles, the same can be done using 
	
	> eth.accounts  

### Example 
	geth account list
	Account #0: {d1ade25ccd3d550a7eb532ac759cac7be09c2719}
	Account #1: {da65665fc30803cb1fb7e6d86691e20b1826dee0}
	Account #2: {e470b1a7d2c9c5c6f03bbaa8fa20db6d404a0c32}
	Account #3: {f4dd5c3794f1fd0cdc0327a83aa472609c806e99}  

If you want to use an account, you will need to unlock it first. You can do this on the command line with the `--unlock` option which takes a comma separated list of accounts (in hex or index). On the console you can also unlock accounts one at a time by using  

	> personal.unlockAccount(address, "password")  

To check your coinbase balance in the console, 

	> web3.fromWei(eth.getBalance(eth.coinbase), "ether")  

This function can only check the balance of one account at a time, however a JavaScript function can be used to print the balances of all accounts  

	function checkAllBalances() {
    var totalBal = 0;
    for (var acctNum in eth.accounts) {
        var acct = eth.accounts[acctNum];
        var acctBal = web3.fromWei(eth.getBalance(acct), "ether");
        totalBal += parseFloat(acctBal);
        console.log("  eth.accounts[" + acctNum + "]: \t" + acct + " \tbalance: " + acctBal + " ether");
    }
    console.log("  Total balance: " + totalBal + " ether");
	};  

That can then be executed as follows:  

	checkAllBalances();
	eth.accounts[0]: 0xd1ade25ccd3d550a7eb532ac759cac7be09c2719 	balance: 63.11848 ether
	eth.accounts[1]: 0xda65665fc30803cb1fb7e6d86691e20b1826dee0 	balance: 0 ether
	eth.accounts[2]: 0xe470b1a7d2c9c5c6f03bbaa8fa20db6d404a0c32 	balance: 1 ether
	eth.accounts[3]: 0xf4dd5c3794f1fd0cdc0327a83aa472609c806e99 	balance: 6 ether  

