# Running a local chain for testing

Instead of running test net and trying to get funds through the faucet, if you want to test the network its easier to start your own network using the DEVNET. It's a network all Iron Fish developers use to spin up their own network with a very low starting difficulty. This allows you to trivially send transactions and mine blocks.

You can see our other networks here, https://github.com/iron-fish/ironfish/wiki/Networks

## 1. Starting a local node

``` bash
yarn start:once start --networkId=2 --port=9001 --bootstrap='' --forceMining --datadir ~/.ironfish1
```

The important points here:
- `--networkId` This starts a new node that connects to network #2. Network #2 is our developer network. It's useful for developing locally and testing rapid changes because it starts with an extremely low difficulty.
- `--port 9001` is setting a specific port, not strictly necessary, but can be easier to remember if you explicitly set it
- `--bootstrap=''` tells the node not to connect to the default bootstrap node, so that you don't join an existing network
- `--forceMining` allows you to mine blocks even if you don't connect another node to this one. Necessary for "bootstrap" nodes, and for 
testing without running multiple nodes.
- `--datadir ~/.ironfish1` tells the node to use this directory to store all the nodes data. This is useful for keeping your nodes separate that you are running.
  - *Note:* You can only have 1 node running in 1 data directory at a time

## 2. Starting a miner

``` bash
yarn start:once miners:start --threads 1 --datadir ~/.ironfish1
```

The important points here:
- `--threads 1` sets the miner to use only 1 thread, which is more than enough for testing while keeping CPU usage low.
- `--datadir ~/.ironfish1` tells the miner which node to connect to via IPC. This should be the same as your node's datadir.

## 3. Starting a second node

``` bash
yarn start:once start --port 9002 --bootstrap=localhost:9001 --datadir ~/.ironfish2
```

The important points here:
- `--port 9002` sets the node to use a different port. Not strictly necessary, but should be different from the port used by the other node.
- `--bootstrap=127.0.0.1:9001` tells the node to connect to your bootstrap node. This is where the port set during step 1 comes into use.
- `--datadir ~/.ironfish-2` is the same concept as above, but this must be a different directory from the other node.