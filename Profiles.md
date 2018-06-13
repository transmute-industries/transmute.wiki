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

### Centralized Directory (PKI)

In a centralized (public key infrastructure) directory, users will be able to see all other users of the system via a centrally managed, public directory. 

### Decentralized Directory (DPKI)

In a centralized (decentralized public key infrastructure) directory, users will be able to see all other users of the system via a centrally managed, public directory. 