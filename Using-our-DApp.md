## Requirements

- node-js >= 5.10.0: https://nodejs.org/en/download/package-manager/
- Ganache CLI: https://nethereum.readthedocs.io/en/latest/ethereum-and-clients/ganache-cli/


## Getting started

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
