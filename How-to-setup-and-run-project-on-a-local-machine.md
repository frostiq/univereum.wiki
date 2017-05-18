Univereum project can be run on Linux, Windows or Mac.

In this guide we will use Ubuntu 16.04, installation steps for other OS are similar. Let's assume that you have already cloned project git repo on your local machine. To run Univereum please do next 6 steps:

1. [Install node.js](https://nodejs.org/en/download/current/) (tested with v7.7.2):
```
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
sudo apt-get install nodejs build-essential
```

2. [Install geth (Ethereum node)](https://ethereum.github.io/go-ethereum/install/)
```
sudo apt-get install software-properties-common
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get install ethereum
```

3. [Install Embark framework](http://embark.readthedocs.io/en/2.4.0/installation.html) (tested with v2.4.0)
```
sudo npm -g install embark
```

4. Install npm project dependencies (from univereum project folder)
```
npm install
```

5. Start Ethereum private blockchain (from univereum project folder)
```
embark blockchain
```
Wait a little bit till the generation of [DAG file](https://github.com/ethereum/wiki/wiki/Ethash-DAG) will be finished: `Done generating DAG for epoch 0`

If `embark blockchain` fails with an error, try to init new blockchain from the genesis block and create a new account. Use password from `config/development/password` file
```
geth --datadir=".embark/development/datadir" account new
geth --datadir=".embark/development/datadir" init config/development/genesis.json
```

6. Run Univereum project in separate terminal, together with `embark blockchain` (from univereum project folder)
```
embark run
```

_Tip:_ You can run blockchain in a background in the same terminal:
```
embark blockchain &>/dev/null &
embark run
``` 

Now all Ethereum smart-contracts must be compiled and deployed to a private blockchain, and a web server with UI must be up and running on http://localhost:8000

Also you can connect Mist browser to geth node:
```
mist --rpc .embark/development/datadir/geth.ipc
```