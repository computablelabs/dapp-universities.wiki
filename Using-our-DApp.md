The following tutorial walks you through command lines needed to install and run the DApp tutorial *Creating a University Database*. 

Note that these examples are based on using [Ubuntu](https://www.ubuntu.com/); other operating systems may require adjustments for installing the dependencies.

## Installing dependencies

First make sure to install `node-js` version `5.10.0` or later. See [download instructions](https://nodejs.org/en/download/package-manager/).

Then install `ganache-cli` version `6.1.0` or later. See [download instructions](https://nethereum.readthedocs.io/en/latest/ethereum-and-clients/ganache-cli/).
In general, installation via `npm` is:
```
npm install -g ganache-cli
```

## Install the DApp code

Now get the code from this repo on [GitHub](https://github.com/computablelabs/dapp-universities), where this tutorial is built on version `v1`:

```
git clone https://github.com/computablelabs/dapp-universities.git
cd dapp-universities
git checkout tags/v1
npm install
```

## Run the Ganache emulator

In another terminal window, run the CLI for the Ganache blockchain emulator:
```
ganache-cli
```

That should display a TCP port on which Ganache emulator will be listening:

<img src="https://raw.githubusercontent.com/computablelabs/dapp-universities/master/docs/img/tutorial/tutorial.img.0.png" width="332" height="221" />

Note the port given in the `Listening on ...` output -- which in this example was TCP port `8545`.

## Run the DApp

Back in the other terminal with the DApp repo, copy the `.env` template:
```
cp .env.example .env
```

Then edit the `.env` file to paste in the Ganache address and port.
In this example, the environment setting needed to run a websocket to localhost on port `8545` is:
```
GANACHE_URL=ws://127.0.0.1:8545
```

Next, run the DApp:
```
npm run dev
````
That should output a URL, which for this example is:

<img src="https://raw.githubusercontent.com/computablelabs/dapp-universities/master/docs/img/tutorial/tutorial.img.1.png" width="384" height="58" />

Load that URL in a browser window.

## Use the DApp

Enter your university name. You should now see it listed!!!

Check back on the Ganache terminal:
