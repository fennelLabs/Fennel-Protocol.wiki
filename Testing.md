# Testing Fennel Protocol

## Automated Testing

On top of continuous integration provided by GitHub Actions, we also provide quick setup scripts and a Docker environment which will run the full set of tests.

### Setup and Test Scripts
```sh
$ ./scripts/setup.sh
$ ./scripts/build-test.sh
```

### Docker Image
```sh
$ docker compose build
$ docker compose up
```

## Verifying Features

First, run Fennel Protocol as a dev node:
```sh
$ ./scripts/setup.sh
$ ./scripts/build-run.sh
```

Extrinsics are available by navigating to [Polkadot.js](https://polkadot.js.org/apps/#/explorer?rpc=ws://localhost:9944) and entering the `Developer > Extrinsics` menu.

### Identity Creation
### Identity Mutation
### Identity Revocation
### Identity Signature
### Trust Issuance
### Trust Request
### Trust Revocation