### Description ### 
This is a fork of go-ethereum official repository, with a small addition to RPC interface, that allows monitoring transactions made to certain addresses.

### The Setup ###
Clone this repository to a local folder

git clone https://github.com/PubliqNetwork/go-ethereum

And follow the official readme page to build Ethereum go client (geth)
https://github.com/ethereum/go-ethereum/blob/master/README.md

Once the build is finished, we can run the Ethereum node in RPC server mode

./geth --rpc --rpcaddr 0.0.0.0

The RPC server listens for connections on 8545 port

### Syncing With Blockchain ###
It is important to wait till the ethereum node is fully synced. At first it is doing a fast-sync, that is not to get the whole blockchain history, but only the last state, it may be a state of the network that is couple weeks old. The fast-sync usually takes several hours before it is fully finished.
After the fast-sync is done, the node continues to sync with the network, by getting the block after block. This gets only the blocks that are newer that the fast sync state. For example if the fast-sync state is 7 days old, the node will not get the blocks that are 8 or more days old, instead it will continue only from the 7 days old blocks.

### RPC interface modification ### 
A function called "AccountsStatement" is added to the interface, that is scanning the blockchain block by block and is returning a list of transactions that is relevant to the requested address.
It is very important to note that this functionality is not able to scan blocks that happened before the fast-sync state. So, we need to be sure to do the full node fast-sync setup days before the ICO starts. After the ICO start it may not be possible to fast-sync to a state that was before the ICO start, thus some of the transactions may not be trackable.
It would seem that doing a full sync would solve this problem, but usually the full sync is much slower (it can take up to a week), and sometimes it gets stuck and refuses to sync up. This is a maintenance problem and is better to avoid it. Also the full sync requires much more storage (like 1TB or so).
So, once the sync is ready we are able to query for transactions

curl -X POST --data '{"jsonrpc":"2.0","method":"eth_accountsStatement","params":[["0x3a1b455a7c736a615825be36b158b906cef9a435","0xcE92dEb7FD9515891D17fc976Ce3D610e6CC60E6","0xE93b40F8A647566E730537dbC933a953d29e31eE"], "0x417C4F","0x42E2B2"],"id":1}' 18.217.191.97:8545

This example query asks for the list of incoming transactions to specified 3 addresses, that happened in the block range ["0x417C4F","0x42E2B2")
