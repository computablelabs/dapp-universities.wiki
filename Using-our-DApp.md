The following tutorial walks you through command lines needed to install and run the DApp tutorial *Creating a University Database*. 

Note that these examples are based on using [Ubuntu](https://www.ubuntu.com/); other operating systems may require adjustments for installing the dependencies.

## Installing dependencies

First make sure to install `node-js` version `5.10.0` or later. See [download instructions](https://nodejs.org/en/download/package-manager/).

Then install `ganache-cli` version `6.1.0` or later. See [download instructions](https://nethereum.readthedocs.io/en/latest/ethereum-and-clients/ganache-cli/). In general, installation via `npm` is:
```
npm install -g ganache-cli
```

## Get the code

Now get the code from this repo on [GitHub](https://github.com/computablelabs/dapp-universities), where this tutorial is built on version `v1`:

```
git clone https://github.com/computablelabs/dapp-universities.git
cd dapp-universities
git checkout tags/v1
npm install
```

In another terminal window, run Ganache:
```
ganache-cli
```

That should display a TCP port on which Ganache blockchain listener will be listening:

![ganache-cli port](https://raw.githubusercontent.com/computablelabs/dapp-universities/master/docs/img/tutorial/tutorial.img.0.png)

<img src="https://raw.githubusercontent.com/computablelabs/dapp-universities/master/docs/img/tutorial/tutorial.img.0.png" width="664" />

In your dapp-university dir

- `cp .env.example .env` and then edit the `.env` file to paste the ganache address in place of the example address

- Do `npm run dev`

Copy the localhost address into browser

Enter your university name. You should now see it listed!!!

Check back on the Ganache terminal:
