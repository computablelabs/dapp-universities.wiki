The following tutorial walks you through all of the command lines needed to install and run the DApp tutorial *Creating a University Database*. These instructions work on Ubuntu; other operating systems may require adjustments for handling the dependencies.

## Installing dependencies

First make sure to install `node-js` version `5.10.0` or later. See [download instructions](ttps://nodejs.org/en/download/package-manager/).

Then install `ganache-cli` version `6.1.0` or later. See [download instructions](https://nethereum.readthedocs.io/en/latest/ethereum-and-clients/ganache-cli/). In general, the installation via `npm` is:
```
npm install -g ganache-cli
```

## Get the code

Now get the code from this repo on [GitHub](https://github.com/computablelabs/dapp-universities):

```
git clone https://github.com/computablelabs/dapp-universities.git
cd dapp-universities
git checkout tags/v1
npm install
```

In a new terminal tab, do:

- `ganache-cli`

- Copy address displayed on "Listening on"

In your dapp-university dir

- `cp .env.example .env` and then edit the `.env` file to paste the ganache address in place of the example address

- Do `npm run dev`

Copy the localhost address into browser

Enter your university name. You should now see it listed!!!

Check back on the Ganache terminal:
