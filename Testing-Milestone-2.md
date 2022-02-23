## Verifying Features

First, run Fennel Protocol as a dev node:
```sh
$ ./scripts/setup.sh
$ ./scripts/build-run.sh
```

Extrinsics are available by navigating to [Polkadot.js](https://polkadot.js.org/apps/#/explorer?rpc=ws://localhost:9944) and entering the `Developer > Extrinsics` menu.

The following represent the features outlined as the deliverables outlined for Milestone 2:

## Key Creation
Given key and location, the Key Announcement extrinsic will insert a Storage entry announcing the existence of a Key to the Issued Key's list of keys.

## Public Key Transmission
## Public Key Retrieval

## Encrypted Communication Channel Negotiation

### AES
Fennel is providing support for AES encryption and the generation of AES keys. A light wrapper around openssl implementation of AES is used for both key generation and encryption/decryption. 

### RSA
lorem ipsum.

### Diffie-Hellman
lorem ipsum.