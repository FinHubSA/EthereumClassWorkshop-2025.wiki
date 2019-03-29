[NodeJS](https://nodejs.org/en/) is a server-side JavaScript runtime built that  is designed to build scalable network applications. When you install NodeJS, also install Node Package Manager (NPM), which is required to set up most of the tools and libraries required for blockchain development.

To check if NodeJS and NPM are already installed on your machine, use the following command:

    $ node -v
    $ npm -v

If they are installed, check that NodeJS is at least version 8 and NPM is at least version 5. 

## Installation instructions for Ubuntu

The installation method uses `curl` to get the installation package. If you are not sure whether you have `curl` already installed, run

    $ sudo apt-get install curl

Next, install NodeJS and NPM by running

    $ curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
    $ sudo apt-get install -y nodejs
    $ sudo apt-get install -y build-essential

## Installation instructions for macOS

All you need to do to install the latest version of NodeJS and NPM  is to run

    $ brew install node

Make sure to have  [homebrew]((http://brew.sh/)) installed.