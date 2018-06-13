Note: This is an evolving product that is currently under development - if you find any issues with our design philosophy or any bugs, [please open an issue or submit a pull request](https://github.com/transmute-industries/transmute/blob/master/CONTRIBUTING.md).

Transmute provides open source infrastructure, tooling, and scaling solutions for blockchain technology. This mono-repo covers the following aspects of our blockchain enterprise solution.

## Transmute Framework

The Transmute Framework allows developers to leverage the power of smart contracts through event-sourcing. 

How it works:

1. Select your datastore of choice (IPFS by default)
2. Select your Ethereum network
3. Data sent to the framework will be automatically stored in your database and a hash will be generated and stored on Ethereum in an EventStore.
4. Data will automatically be emitted from the smart contract as transactions are processed, applied to the existing state, and added to a cache for your application to read and interact with.

This pattern closely resembles the Redux way of managing state for frontend applications and is 100% compatible.

## Transmute CLI

## Transmute Dashboard

The Transmute Dashboard is the user-facing component of our enterprise blockchain solution. The dashboard provides LDAP functionality with blockchain-compatibility and extendability. 

For how we implement and integrate blockchain functionality into the LDAP design, please reference the following pages:
- [Profile](https://github.com/transmute-industries/transmute/wiki/Profile)
- [Registration](https://github.com/transmute-industries/transmute/wiki/Registration)
- [Recovery](https://github.com/transmute-industries/transmute/wiki/Recovery)
- [Groups](https://github.com/transmute-industries/transmute/wiki/Groups)