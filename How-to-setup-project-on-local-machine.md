Univereum project can be run on Linux, Windows or Mac.

In this guide we will use Ubuntu OS, installation steps for other OS are similar.

1. [Install node.js](https://nodejs.org/en/download/current/) (tested with v7.7.2)
for Ubuntu:
```
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt-get install -y build-essential
```

2. [Install geth (Ethereum node)](https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum)
```
sudo apt-get install software-properties-common
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get install ethereum
```

3. [Install Embark framework](http://embark.readthedocs.io/en/2.4.0/installation.html) (tested with v2.0.4)
```
npm -g install embark
```

4. Start Ethereum private blockchain for development purpuses (from univereum project folder)
```
embark blockchain
```

5. In separate terminal run Univereum project (from univereum project folder)
```
embark run
```