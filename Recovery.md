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

TBD

## Compromise of PGP Key

## Compromise of Ethereum Address