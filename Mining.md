# Mining  

When you start up your ethereum node with `geth` it is not mining by default. To start it in mining mode, you use the `--mine` command line option. The `--minerthreads` parameter can be used to set the number parallel mining threads (defaulting to the total number of processor cores).  

	`geth --mine --minerthreads=4`  

You can also start and stop CPU mining at runtime using the console. `miner.start` takes an optional parameter for the number of miner threads.  
	> miner.start(8)
	true
	> miner.stop()
	true  

In order to earn ether from mining you must have your etherbase (or coinbase) address set. If unspecified, the etherbase defaults to your primary account and if you don't have an etherbase address,  `geth --mine` will not start up. You can set your etherbase on the command line:  

	geth --etherbase 1 --mine // 1 is index: second account by creation order OR
	geth --etherbase 'da65665fc30803cb1fb7e6d86691e20b1826dee0' --mine  

Alternatively, you can reset your etherbase on the console using:  

	miner.setEtherbase(eth.accounts[2])  

Note that your etherbase does not need to be an address of a local account, just an existing one. You can check your hashrate with `miner.hashrate`, the result is in H/s (Hash operations per second).  

	> miner.hashrate
	640000  

You can check which blocks are mined by a particular miner (address) with the following function  

```javascript
	function minedBlocks(n, addr) {
		addrs = [];
		if (!addr) {
			addr = eth.coinbase   //defaults to coinbase if addr parameter is not provided
			}
		limit = eth.blockNumber - n   // limits search to the last n number of blocks
		for (i = eth.blockNumber; i >= limit; i--) {
			if (eth.getBlock(i).miner == addr) {
				addrs.push(i)
			}
		}
		return addrs
	}  
```  

```
	>minedBlocks(1000, eth.coinbase);
	[352708, 352655, 352559]   
```

Due to network latency issues, it may happen that you find a block yet it never makes it to the canonical chain. This means when you locally include your mined block, the current state will show the mining reward credited to your account, however, after a while, the canonical chain may exclude your block and therefore no mining reward is credited. Therefore it is quite possible that as a miner monitoring their coinbase balance will find that it may fluctuate quite a bit.  

## CPU and GPU mining  

Although CPU mining is possible on the main network, it remains too inefficient to hold any value. At the moment, Geth only natively supports a CPU miner. Geth however can be used in conjunction with `ethminer`, which supports GPU mining, using the standalone miner as workers and `geth` as scheduler communicating via [JSON-RPC](https://github.com/ethereum/wiki/wiki/JSON-RPC). The algorithm is memory hard and in order to fit the DAG into memory, it needs 1-2GB of RAM on each GPU.

