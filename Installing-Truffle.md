To compile, test and deploy your smart contracts, you may want to use a build framework. Truffle is exactly that.

It is installexd as an NPM package. If you already have an older version of truffle, make sure to uninstall that first by running

    $ npm uninstall -g truffle

Then install the newest version of truffle:

    $ npm install -g truffle

If your are running this on Ubuntu, make sure to run it with super-user rights, i.e. `sudo npm ...`

This command will also install the compiler `solc-js`, so you can skip the next section. 