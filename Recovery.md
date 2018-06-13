Here we will discuss the different situations in which a Transmute account can be compromised and how we deal with each one.


If a user's account has been compromised, upon visiting the login page, they can click "My account has been compromised" underneath the login form.

They will then be asked which of the following has been compromised - their email address, PGP keys, or Ethereum address. The following processes take place for the compromise of each of those situations:

## Compromise of Email

1. User is redirected to a webpage where they are to given a special message they are to sign with the PGP keys that they have associated with their account.
2. User will sign these keys with their PGP keys - demonstrating a continued control of both (secp256k1 and ed25519)
3. Upon verification of the signatures to match those associate to this email, the respective account will be put in a state of suspension (deactivated).

### After the recovery of the compromised email

1. User can go to the login page and click on the "Activate my Account" button.
2. User will undergo the same process to activate their account as they had to de-activate it.

### After failure to recover previous email and creation of a new email

1. User will create new PGP Keypairs to serve as their recovery keys.
2. When uploading these recovery keys to Transmute, the account will be updated with the email stored as metadata on these keys.

## Compromise of PGP Key

1. User can will navigate to their profile page and select the "Upload Revocation Keys" button.
2. User will be navigated to a page where they are to upload their revocation keys. If the user is unfamiliar with the generation of these, they can reference the [wiki entry](https://github.com/transmute-industries/transmute/wiki/Registration#generating-revocation-keys)
3. Upon validation of the revocation keys, the user will be directed to a recovery screen where they can upload the recovery keys they generated when signing up for Transmute. Prior to uploading their recovery keys, they will need to create new revocation certificates for their recovery keys as well as new recovery keys for their recovery keys. [This process](https://github.com/transmute-industries/transmute/wiki/Registration#generating-revocation-keys) is the same as when signing up with the difference being that we have already generated the primary keypairs (our recovery keys).
4. After uploading their recovery keys, the user's account will be updated to reflect the change in public keys that has taken place during the recovery process.

## Compromise of Ethereum Address

On account creation, an EventStore is also created for each user. Each EventStore will be instantiated with a recovery address and owner.

1. If the owner is compromised, EventStore access to their address will be automatically revoked upon revocation of their public Keypairs. At this point, the EventStore will be in a suspended state.
2. The user will then call the 'recover' method  of the EventStore from the specified recovery address stored in the contract. This recovery method also requires the additional parameter of a new recovery address to repeat the process.
3. If the proper recovery address has called this method, the owner and recovery addresses will be updated with their new values and the smart contract will be able to resume normal functionality.

In the case that the recovery address has been lost, then the EventStore will be left as an artifact from the previous identity and the user will be forced to create a new one.