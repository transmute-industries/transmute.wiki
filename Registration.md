## Manual Instruction (GPG Only)
[Keysigning with GPG](https://wiki.debian.org/Keysigning) is a good reference and can be used as a how to for generating keys with GPG and signing other keys with them.

When registering with Transmute, you will need to create the following:
- ED25519 Primary Keypair
- SECP256K1 Primary Keypair
- ED25519 Primary Keypair Revocation Certificate
- SECP256K1 Primary Keypair Revocation Certificate
- ED25519 Recovery Keypair
- SECP256K1 Recovery Keypair

Transmute uses the primary keypair to identify and register an account with the name and email specified in both keys. We require that a ED25519 and SECP256K1 keypairs be created and sign each other to enable users to leverage their identities in systems based on both ED25519 and SECP256K1 curves.

The revocation certificates and recovery keypairs are necessary to allow for revocation and replacement of existing public keys associated with a user's account. These should be generated with the primary keys to prevent the case where a user's private keys have been compromised and they do not have a way to revoke and reissue new ones.

### Key Configuration

When generating new keys, you can specify a number of parameters

Here is an example of a file you can use that will allow you to batch your GPG key configuration when generating new keys. This file creates a Ed25519 keypair, so we will refer to it as `gen-ed25519.eddsa`

```
Key-Type: eddsa
Key-Curve: Ed25519
Key-Usage: sign auth
Name-Real: Hank Pickens (ed25519)
Name-Email: hpickens@example.com
Expire-Date: 1000d
Passphrase: y33h4w, 73x45!
```

Please modify them as needed. For the purposes of this repository, there is a focus on generating an secp256k1 and ed25519 keypair. To generate a secpk2561k keypair, you will need to update the `Key-Type` to `ecdsa` and `Key-Curve` to `secp256k1`.

### Generating Primary Keys

These commands will generate these keys for you and add them to your gpg keyring (please update the filenames accordingly):

```
gpg --batch --yes --gen-key gen-secp256k1.ecdsa
gpg --batch --yes --gen-key gen-ed25519.eddsa
```

After adding these keys, you can view the keys in your keyring with:

```
gpg --list-keys
```

Get the identifiers for each key (located under 'pub' when listing) and use the keys to sign one another like so:

```
gpg -u BEEA1E6AA72EADF515CE975179C30B5C7F1662E5 --sign-key AAA4850E4577112FF75B71F7B8BC5B8057CB3424
```

Note, the `-u` flag is to specify the local user that is going to be performing the `--sign-key` operation.

These commands will ask if you really wish to do this and ask for your passphrase. After inputting your passphrase, a certificate will be created on the key being signed, effectively stating that the signing key trusts them. 

### Generating Recovery Keys

In order to generate recovery keys, perform the exact same commands as when generating primary keys. After having the recovery keys signed each other, you will need to have the ed25519 recovery and primary keys sign each other as well as have the secp256k1 keys sign each other.

You can now export the armored keys to be used when registering and recovering with the Transmute Platform.

```
gpg --export -a DEDC7F21177BC0F6A2ADE0B0B4938ECC40652D30 > ./hpickens_ed25519_public_key.asc
gpg --export -a 570795C6E0A366137760B6FBAB45E626212326B3 > ./hpickens_secp256k1_public_key.asc
gpg --export -a BEEA1E6AA72EADF515CE975179C30B5C7F1662E5 > ./hpickens_recovery_ed25519_public_key.asc
gpg --export -a AAA4850E4577112FF75B71F7B8BC5B8057CB3424 > ./hpickens_recovery_secp256k1_public_key.asc
```

### Generating Revocation Keys

To generate revocation keys for your public keys, you will first need to generate a revocation certificate.

To generate a revocation certificate run the following command for both primary keys:

```
gpg --output hpickens_ed25519_revocation_cert.asc --gen-revoke DEDC7F21177BC0F6A2ADE0B0B4938ECC40652D30
gpg --output hpickens_secp256k1_revocation_cert.asc --gen-revoke 570795C6E0A366137760B6FBAB45E626212326B3
```

Store these files in a safe place - if your account is ever compromised, you will need to import them into your gpg keyring with the following command:

```
gpg --import hpickens_ed25519_revocation_cert.asc
gpg --import hpickens_secp256k1_revocation_cert.asc
```

After having imported those, export your armored revoked keys:

```
gpg --output hpickens_ed25519_revoked_public_key.asc --gen-revoke DEDC7F21177BC0F6A2ADE0B0B4938ECC40652D30
gpg --output hpickens_secp256k1_revoked_public_key.asc --gen-revoke 570795C6E0A366137760B6FBAB45E626212326B3
```

These keys will allow you to suspend use of your existing public keys in the Transmute Platform. When recovering for compromise, you will be required to upload these prior to uploading your recovery keys.