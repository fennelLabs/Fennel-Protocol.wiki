## Verifying Features

First, run Fennel Protocol as a dev node:
```sh
$ ./scripts/setup.sh
$ ./scripts/build-run.sh
```

Then, within the fennel-server repo, run:
```sh
$ cargo run
```

In the fennel-cli repo, run
```sh
$ cargo run
```
to produce a readout of available commands.

### Create Identity via Fennel Protocol API & Save to Fennel Server Database
The CLI supports account creation. When executing the `create-identity` command, a Fennel Server Packet is generated and passed to the Fennel Protocol API, and creates a new identity. Upon return of the event, the CLI then inserts the returned index into the Fennel Server database, and associates the index with the account which created the identity. 
