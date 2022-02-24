## Verifying Features

First, run Fennel Protocol as a dev node:
```sh
$ ./scripts/setup.sh
$ ./scripts/build-run.sh
```

Extrinsics are available by navigating to [Polkadot.js](https://polkadot.js.org/apps/#/explorer?rpc=ws://localhost:9944) and entering the `Developer > Extrinsics` menu.

The following represent the features outlined as the deliverables outlined for Milestone 2:

## Keypair Creation
Given key and location, the Key Announcement extrinsic will insert a Storage entry announcing the existence of a Key to the Issued Key's list of keys.

### AES
Fennel provides support in our integration libraries for AES encryption and the generation of AES keys [(source)][1]. A light wrapper around the OpenSSL implementation of AES is used for both key generation and encryption/decryption. An AES key will be generated based on the shared secret for each communication channel established and be used for encrypting the messages exchanged within it.

- `AESCipher::new` generates an AES cipher instance based on a randomly generated secret
- `AESCipher::from_file` generates an AES cipher instance based on a secret stored in a file
- `AESCipher::new_from_shared_secret` generates an AES cipher instance based on a given secret
- `generate_keys` using a given secret, this method will return an AES encryption and decryption keys for the OpenSSL implementation
- `aes_encrypt` encrypts the given plain text using the given AES Key and a randomly generated IV. It returns the cipher text appended to the randomly generated IV
- `aes_decrypt` decrypts the given cipher text using the given AES Key and the appended random IV that was generated for it. It returns the original plain text

### RSA
Fennel provides support in our integration libraries for RSA encryption and the generation of RSA keys. A light wrapper around the RSA 

## Public Key Transmission
Having the capability to map public keys to Fennel identities is critical to offering cryptographically secure avenues for identities to request and establish communication channels between each other. By storing the public keys on-chain in connection with Fennel identities, blockchain level security is achieved for the connection between the public key and the identity connected to it. It also ensures that when an identity retires a public key, it occurs on-chain so that other identities are made aware it is no longer active.

You can announce a new RSA public key to the network by calling the `issue_key` extrinsic [(source)](https://github.com/fennelLabs/Fennel-Protocol/blob/f5f1a87d1564543484f27b4819a7a196fe91994f/pallets/keystore/src/lib.rs#L46) with a key fingerprint and a link to a public key storage location.

Any existing RSA public key on-chain can also be revoked by calling the `revoke_key` extrinsic [(source)](https://github.com/fennelLabs/Fennel-Protocol/blob/main/pallets/keystore/src/lib.rs#L61) by supplying the fingerprint.

## Public Key Retrieval
Public Key Retrieval is implemented as a storage handler around a StorageDoubleMap, mapping accounts to key fingerprints to storage locations. You can find an example of a Rust function to call against this storage endpoint in [fennel-lib][2].

## Encrypted Communication Channel Negotiation
The changes in this milestone include both a library used to integrate key management and encryption negotiation features into Rust-based applications through a new [fennel-lib](https://github.com/fennelLabs/fennel-lib) implementation, and a [Fennel Protocol pallet](https://github.com/fennelLabs/Fennel-Protocol/tree/main/pallets/keystore) used to announce both Diffie-Hellman public keys and RSA public keys to the network. In the next milestone, we'll complete a client/server pair targeting easy deployment with this library integrated.

### Diffie-Hellman
lorem ipsum [(source)][3].


[1]: https://github.com/fennelLabs/fennel-lib/blob/master/src/aes_tools/mod.rs (fennel-lib/aes)
[2]: https://github.com/fennelLabs/fennel-lib/blob/580eb02431774bde4814f0df508b1a6428b7b920/src/fennel/mod.rs#L153 (fennel-lib/fennel)
[3]: https://github.com/fennelLabs/fennel-lib/blob/master/src/dh_tools/mod.rs (fennel-lib/dh)