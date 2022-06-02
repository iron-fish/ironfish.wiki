## Table of Contents
 - ### [RPC Protocol](https://github.com/iron-fish/ironfish/wiki/RPC-Protocol)
 - ### [Linting and Formatting](https://github.com/iron-fish/ironfish/wiki/Linting-and-Formatting)

## Running a local chain for testing

### 1. Starting a node that won't connect to an existing network

``` bash
yarn start:once start -v --port 9001 --bootstrap='' --forceMining --datadir ~/.ironfish-1
```

The important points here:
- `-v` is verbose output, can skip this one if you find it too noisy or not relevant
- `--port 9001` is setting a specific port, not strictly necessary, but can be easier to remember if you explicitly set it
- `--bootstrap=''` tells the node not to connect to the default bootstrap node, so that you don't join an existing network
- `--forceMining` allows you to mine blocks even if you don't connect another node to this one. Necessary for "bootstrap" nodes, and for testing without running multiple nodes.
- `--datadir ~/.ironfish-1` tells the node to use this directory to read/write data. This is important so that you don't overwrite your regular data directory with testing data. This can be any folder name.

### 2. Starting a miner that connects to your test bootstrap node

``` bash
yarn start:once miners:start -t 1 -v --datadir ~/.ironfish-1
```

The important points here:
- `-t 1` sets the miner to use only 1 thread, which is more than enough for testing while keeping CPU usage low.
- `--datadir ~/.ironfish-1` tells the miner which node to connect to via IPC. This should be the same as your node's datadir.

### 3. Starting a second node and connecting to your bootstrap node

``` bash
yarn start:once start -v --port 9002 --bootstrap=127.0.0.1:9001 --datadir ~/.ironfish-2
```

The important points here:
- `--port 9002` sets the node to use a different port. Not strictly necessary, but should be different from the port used by the other node.
- `--bootstrap=127.0.0.1:9001` tells the node to connect to your bootstrap node. This is where the port set during step 1 comes into use.
- `--datadir ~/.ironfish-2` is the same concept as above, but this must be a different directory from the other node.

### 4. Resetting your local dev chain data

``` bash
rm -rf ~/.ironfish-1 && rm -rf ~/.ironfish-2
```

This simply deletes the data directories, assuming you supply the same arguments as you did for the data directories in the above steps. Be careful not to type the wrong directories, as this will permanently delete the folder without confirmation.