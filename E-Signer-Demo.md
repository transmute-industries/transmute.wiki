The easiest way to get this demo up and running is to use docker-compose, and not minikube.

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
