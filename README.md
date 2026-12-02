# Currency Service

The Currency Service converts money amounts between currencies over gRPC.

## Build

From the repository root:

```sh
docker build -t currencyservice:local .
npm ci
```

The `test` script in `package.json` is a placeholder and exits with an error; no automated unit-test suite is configured yet.
