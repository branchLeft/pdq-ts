# pdq-ts

Meta's PDQ image hash in TypeScript, checked against the original on every change.

PublicPress, branchLeft's platform for independent journalism, uses it to check uploaded pictures against lists of known abuse material. It takes decoded pixels, decodes no image itself and has no runtime dependencies. [docs/evidence.md](docs/evidence.md) says what has been compared with Meta's code.

## Run and test

Use the Node version in `.nvmrc` and pnpm.

```sh
pnpm install --frozen-lockfile
pnpm run typecheck
pnpm run lint
pnpm run test
pnpm run build
pnpm run conformance:bundle
pnpm run conformance:node
```

`pnpm run test:coverage` is the coverage check CI runs. `pnpm run test:reference` compares the port with a build of Meta's code; [test/reference/README.md](test/reference/README.md) says how to build it.

## Contributing

See [the contribution guide](https://github.com/branchLeft/.github/blob/main/CONTRIBUTING.md). Report a security problem privately, as the [security policy](https://github.com/branchLeft/.github/blob/main/SECURITY.md) describes; do not open a public issue.

[BSD-3-Clause](LICENSE); [NOTICE](NOTICE) carries Meta's licence.
