The easiest way to get this demo up and running is to use docker-compose, and not minikube.

Checkout the [E-Signer Local Branch](https://github.com/transmute-industries/transmute/tree/feat/local-esigner-demo)

```
docker-compose up
cd ./packages/transmute-dashboard
```

Then edit the transmute config to use localhost: `./src/transmute-config/index.js`

```
const TRANSMUTE_ENV = process.env.TRANSMUTE_ENV || 'localhost';
```

Then migrate the contracts to local ganache (running in docker-compose).

```
npm run truffle:migrate
```

Now start the dashboard:

```
npm run start
```

You may need to clear local storage data.