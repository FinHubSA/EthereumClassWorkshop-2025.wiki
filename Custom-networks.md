
Sometimes you might not need to connect to the live public network, you can instead choose to create your own private testnet. This is very useful if you don't need to test external contracts and just want to test the technology, because you won't have to compete with other miners and will easily generate a lot of test ether to play around. An Ethereum network is a private network if the nodes are not connected to the main network nodes. In this context private only means reserved or isolated, rather than protected or secure. 

## Network ID  

Connections between nodes are valid only if peers have identical protocol version and network ID. Your network can effectively be isolated by setting either of these to a non default value. It is recommended that you use the `--networkid` command line option for this. Its argument is an integer, the main network has id 1 (the default). So if you set your own custom network ID to a different number than the main network ID, your nodes will not connect to other nodes and form a private network e.g.  

    geth --networkid 12345 console  
  
## Genesis block  

It is also possible to run geth with a custom genesis block from a JSON file by supplying the `--genesis` flag in the command line. The genesis JSON file should have the format described [[here|Genesis Block]]. If this option is unspecified, the default Ethereum genesis block is used. It is also desirable to keep the data directory of your private network separated, so do also specify a custom `--datadir` flag. To create a database that uses the example genesis block from before, run the following command. This will import and set the canonical genesis block for your chain.  

    geth --datadir path/to/custom/data/folder init genesis.json  

Future runs of geth on this data directory will use the genesis block you have defined.  

    geth --datadir path/to/custom/data/folder --networkid 12345  

## Network connectivity

With all nodes that you want to run initialized to the desired genesis state, you'll need to start a bootstrap node that others can use to find each other in your network and/or over the internet. The clean way is to configure and run a dedicated bootnode:  

    bootnode --genkey=boot.key
    bootnode --nodekey=boot.key  

With the bootnode online, it will display an enode URL that other nodes can use to connect to it and exchange peer information. Make sure to replace the displayed IP address information (most probably [::]) with your externally accessible IP to get the actual enode URL e.g.  


    enode://b799f7d3d3bd8ca7711d9c0fe1f8a047b262e87106298b81e2e8812088e5c7c4d1ff1825300255608545294bfb0fc13f3e6c92c4f828d5aceff78d225c24eef6@[::]:30303

Note: You can also use a full fledged Geth node as a bootstrap node.  


With the bootnode operational and externally reachable, start every subsequent Geth node pointed to the bootnode for peer discovery via the `--bootnodes` flag.  

    geth --datadir path/to/custom/data/folder --networkid 12345 --bootnodes <bootnode-enode-url-from-above>  
  
### Static nodes  

Geth also supports a feature called static nodes if you have certain peers you always want to connect to. Static nodes are re-connected on disconnects. You can configure permanent static nodes by putting something like the following into `<datadir>/geth/static-nodes.json`:  

    [
      "enode://f4642fa65af50cfdea8fa7414a5def7bb7991478b768e296f5e4a54e8b995de102e0ceae2e826f293c481b5325f89be6d207b003382e18a8ecba66fbaf6416c0@33.4.2.1:30303",
      "enode://pubkey@ip:port"
    ]  

You can also add static nodes at runtime via the js console using [`admin.addPeer()`](https://github.com/ethereum/go-ethereum/wiki/JavaScript-Console#addpeer):  

    admin.addPeer("enode://f4642fa65af50cfdea8fa7414a5def7bb7991478b768e296f5e4a54e8b995de102e0ceae2e826f293c481b5325f89be6d207b003382e18a8ecba66fbaf6416c0@33.4.2.1:30303")  

### Setting up multiple local nodes  

In order to run multiple ethereum nodes locally, you have to make sure that:

* each instance has a separate data directory (`--datadir`)
* each instance runs on a different port (both eth and rpc) (`--port` and `--rpcport`)
* in case of a cluster the instances must know about each other
* the ipc endpoint is unique or the ipc interface is disabled (`--ipcpath` or `--ipcdisable`)
* all nodes must have the same [[genesis block|Genesis Block]]  

Start by setting up the genesis block for each node  

    geth --datadir path/to/custom/data/folder/node/1 init genesis.json  
    geth --datadir path/to/custom/data/folder/node/2 init genesis.json  

Start the first node with its console so that you can grab the enode URL  

    geth --datadir path/to/custom/data/folder/node/1 --networkid 12345 --port 30304 --rpcport 3032 --ipcdisable console  

The enode URL can be viewed via the js console using  

    > admin.nodeInfo.enode
    enode://8c544b4a07da02a9ee024def6f3ba24b2747272b64e16ec5dd6b17b55992f8980b77938155169d9d33807e501729ecb42f5c0a61018898c32799ced152e9f0d7@9[::]:30304

Start the second node with its own console and then add the first node as a static node via the js console using [`admin.addPeer()`](https://github.com/ethereum/go-ethereum/wiki/JavaScript-Console#addpeer):  

    geth --datadir path/to/custom/data/folder/node/2 --networkid 12345 --port 30305 --rpcport 3033 -ipcdisable console  
    
    > admin.addPeer("<enode-url-from-above>")  

Connectivity can be tested by typing `admin.peers` in the console of a node, and this should return a detailed list of all the other nodes that it is connected to.  

### Local cluster

As an extention of the above, you can spawn a local cluster of nodes easily. It can also be scripted including account creation which is needed for mining. See the [gethcluster.sh](https://github.com/ethersphere/eth-utils) script, and the README there for usage and examples.

## Running A Private Miner  

In a private network setting, a single CPU miner instance is more than enough for practical purposes as it can produce a stable stream of blocks at the correct intervals without needing heavy resources. To start a Geth instance for mining, run it with all your usual flags, extended by:  

    geth <usual-flags> --mine --minerthreads=1 --etherbase=0x0000000000000000000000000000000000000000  

This will start mining bocks and transactions on a single CPU thread, crediting all proceedings to the account specified by `--etherbase` (make sure to adjust it accordingly). You can further tune the mining by changing the default gas limit blocks converge to (`--targetgaslimit`) and the price transactions are accepted at (`--gasprice`).