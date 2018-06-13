In the Transmute Platform, a profile refers to the publicly available information of a user of the system; profiles include the basic account information necessary for the identifying and interacting with others.

### Profile Anatomy

**SECP256K1 Public Key**
This key is used to communicate with / on any protocols, networks, hardware, and software leveraging the SECP256K1 for their cryptography (Bitcoin, Ethereum,...)

**SECP256K1 Public Revocation Key**
If this field is not empty, it means that the account is in a state of suspension where the user has revoked their existing public keys, but has not yet uploaded their recovery keys to replace them.

If this field is empty, it means that the user has not indicated a compromise of their public keys and that the public keys in the directory are a secure means of communicating with this user.

**ED25519 Public Key**
This key is used to communicate with / on any protocols, networks, hardware, and software leveraging the ED25519 for their cryptography (TLS, SSH, Stellar,...)

**ED25519 Public Revocation Key**
If this field is not empty, it means that the account is in a state of suspension where the user has revoked their existing public keys, but has not yet uploaded their recovery keys to replace them.

If this field is empty, it means that the user has not indicated a compromise of their public keys and that the public keys in the directory are a secure means of communicating with this user.

## Directories (PKI) and Address Books (DPKI)

In Transmute, there are two systems that are supported for discovering peers. 

### Directory

In the user dashboard, we support a centrally-managed directory where every users' public keys are publicly accessible.

In a directory, users will be able to see all other users of the system via a centrally managed, public directory. Users can use the public keys listed in the directory for messaging purposes.

### Address Book

In the network, we support decentralized public key infrastructure whereby each node has a copy of the peers it is aware of in the network with no centralized source of truth. 

With an address book, users will keep track of their own address books with no centrally managed directory. Users will need to discovery each other via sharing of public key information via another medium; after having added another user's public key and information to your address book, it will persist there until removed by the address book owner.