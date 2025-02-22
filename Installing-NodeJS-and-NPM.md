[NodeJS](https://nodejs.org/en/) is a JavaScript runtime built on Chrome’s V8 JavaScript engine. It is a server-side JavaScript runtime that  is designed to build scalable network applications. When you install NodeJS, also install Node Package Manager (NPM), which is required to set up most of the tools and libraries required for blockchain development.

For these tutorials, you will need Node.js version [(>= v20.18.3)](https://nodejs.org/en/download/). There are many ways that you can install Node.js: for instance, you can use a package manager like snap or homebrew to install it; However, due to the complexity of running different Node.js versions on the same machine, we very strongly suggest using nvm, as explained below.

We recommend installing Node.js using [nvm, the node version manager](https://github.com/nvm-sh/nvm). When language runtimes are in active development (like Node.js is), sometimes you end up needing to have multiple versions of Node.js installed, and different projects that you work on might require different versions of Node.js. These annoyances are quite rare, but when it happens that you need to have mutliple versions of Node.js installed, it’s super handy to have your system set up already so that installing multiple versions and switching between it is easy. You can use our instructions to set up nvm even if you have previously installed Node.js.

## `NVM` Installation for Windows

Before starting the installation, make sure to kill your Visual Studio Code if you have it installed. To do that on Windows, open a command prompt(type cmd in the windows start bar, then select “Run as administrator”) and run the command taskkill.exe /IM code.exe.

It is not required to uninstall your current installation of `node` and `npm`, but sometimes the installation process of `nvm` is smoother if you uninstall your old versions first. To check if NodeJS and NPM are already installed on your machine, use the following command:
```bash
$ node -v
$ npm -v
```
If they are present, you can uninstall them on Ubuntu via
```bash
$ sudo apt-get purge nodejs
$ sudo apt-get autoremove
```
and on macOS via
```bash
$ brew uninstall node
```
## `nvm` Installation instructions for Ubuntu

The installation method uses `curl` to get the installation package. If you are not sure whether you have `curl` already installed, run
```bash
$ sudo apt-get install curl
```
Next, install `nvm` running
```bash
# download and run the installation script
$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
# store the path to nvm
$ export NVM_DIR="${XDG_CONFIG_HOME/:-$HOME/.}nvm"
# load nvm
$ [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```
Verify that `nvm` has been properly installed using
```bash
$ nvm -v
```
If you get the response `nvm: command not found`, close and reopen your terminal. It should be there now.

## `nvm` Installation instructions for macOS

Since OS X 10.9, `/usr/bin/git` has been preset by Xcode command line tools, which means the `nvm` install script can not properly detect if Git is installed or not. You need to manually install the Xcode command line tools before running the `nvm` install script, otherwise, it will fail.

To check whether Xcode command line tools are already installed, run
```bash
$ xcode-select -p
```
If the response is `/Applications/Xcode.app/Contents/Developer`, Xcode is already installed but you may want to update Xcode to the newest version. Go to the App Store application and check _Updates_. After updating Xcode, be sure to launch the Xcode application and accept the Apple license terms.

If Xcode is not already installed, you can install it via
```bash
$ xcode-select --install
```
This will pop up a window that is a bit confusing. You DO NOT need to _Get Xcode_, simply click _Install_.

After the installation process is done, verify that you have successfully installed Xcode command line tools by running the following command again:
```bash
$ xcode-select -p
```
which should respond with `/Applications/Xcode.app/Contents/Developer`.
___
To install `nvm`, you can run the same commands as described in the [Ubuntu section](#nvm-Installation-instructions-for-Ubuntu).

If you get the response `nvm: command not found` even after you have closed and reopened the terminal, your system may not have a `.bash_profile` file where the command is set up. Simply create one with 
```bash
$ touch ~/.bash_profile 
```
and run the install script again:
```bash
# download and run the installation script
$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
# store the path to nvm
$ export NVM_DIR="${XDG_CONFIG_HOME/:-$HOME/.}nvm"
# load nvm
$ [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```
To be on the save side, close and reopen the terminal one last time.

## Installing NodeJS and NPM using `nvm`

Now that `nvm` is installed, it is very easy to install `node` and `npm`. Simply run 
```bash
$ nvm install node
```
to install the latest version. To install a specific version, run
```bash
$ nvm install 6.14.4 # or 10.10.0, 8.9.1, etc
```
To use `node` and `npm`, run
```bash
# latest version
$ nvm use node
# specific version
$ nvm use 6.14.4 # or 10.10.0, 8.9.1, etc
```
You may have to close and reopen your terminal to make these changes effective.

You can list all versions that are available via
```bash
$ nvm ls-remote
```