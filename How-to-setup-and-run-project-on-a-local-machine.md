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

3. [Install Truffle framework](http://truffleframework.com/) (tested with v4.1.7)
```
npm install -g truffle
```

4. Install npm project dependencies (from univereum project folder)
```
npm install
```

5. Start Truffle development console (from univereum project folder)
```
truffle develop
```

6. Compile and migrate the smart contracts.

Note inside the development console we don't preface commands with truffle.
```
compile
migrate
```

7. Run the webpack server for front-end hot reloading (outside the development console).
```
// Serves the front-end on http://localhost:3000
npm run start