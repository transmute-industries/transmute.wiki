## Manual Instruction (GPG Only)
[Keysigning with GPG](https://wiki.debian.org/Keysigning) is a good reference and can be used as a how to for generating keys with GPG and signing other keys with them.

Included in this repository is a `config/` folder which will allow you to batch your GPG key configuration when generating new keys. These files allow you to specify the following fields:
- Key-Type
- Key-Curve
- Key-Usage
- Name-Real
- Name-Email
- Expire-Date
- Passphrase

Please modify them as needed. For the purposes of this repository, there is a focus on generating an secp256k1 and ed25519 keypair. 

These commands will generate these keys for you and add them to your gpg keyring:

```
gpg --batch --yes --gen-key ./config/gen-secp256k1.ecdsa
gpg --batch --yes --gen-key ./config/gen-ed25519.eddsa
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

You should now be able to upload these keys and use them with the Transmute Platform.
