You do not need a private or test node if you want to develop and test your smart contracts. A node emulator like Ganache is an easy to handle alternative. It can be seen as a replacement for TestRPC, that was used before Ganache was published. The strength of Ganache is its UI, that allows you to inspect blocks and transactions in a more user-friendly way. Compared to Geth, Ganache is an in-memory Ethereum node, that runs faster and provides the visual components that you need to test your contracts locally before deploying them to a real Ethereum implementation.

To download Ganache, visit [http://truffleframework.com/ganache/] and click on **Download**. 

## Installation instructions for Ubuntu
Under Linux, you will download an AppImage package. To run it, navigate to your Download folder and change its modus and finally execute it.

    $ cd ~/Downloads
    $ chmod a+x ganache-1.1.0-x86_64.AppImage
    $ ./ganache-1.1.0-x86_64.AppImage

It will prompt a window and ask you whether you want to integrate Ganache with your system. Click **Yes** and the programm is ready to use. 

## Installation instructions for macOS
Under macOS, you will downlaod a dmg archive. Once the download process is complete, double-click on the icon and install it like any other Mac application by dragging it into the *Applications* folder. 

## Installation of the CLI
If you are interested in the command-line version (formerly known as the TestRPC), you can get it via npm.

    $ npm install -g ganache-cli

For more information on the CLI, visit this [README](https://github.com/trufflesuite/ganache-cli/blob/master/README.md).