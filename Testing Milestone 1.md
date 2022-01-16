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

The following represent the features outlined as the deliverables outlined for Milestone 1:

### Identity Creation
Given all required input, the Identity Creation extrinsic will create a Storage entry adding a new Identity ID number to the account's list of active identities.

Query the IdentityList storage object by account ID to retrieve all active identities for an account.

### Identity Mutation
### Identity Revocation
### Identity Signature

### Trust Issuance
Given two account IDs, this extrinsic will create a new trust path between the caller's account ID and the address provided as input.

Query the TrustIssuance storage object with two account IDs to determine whether a path exists from one to the next. In the event that the first account trusts the second, an integer will be returned. Otherwise, `<none>` will.

### Trust Request
### Trust Revocation