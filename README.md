# crux

Crux is a format that records what a codebase promises. A machine can find each promise, and a person can then decide if the work satisfies it. No code implements it yet; this repository holds the specification.

| Read                           | For                                        |
| ------------------------------ | ------------------------------------------ |
| [`ABSTRACT.md`](./ABSTRACT.md) | What crux is, what it refuses to do        |
| [`spec/`](./spec/)             | The full model, written as a crux catalog  |
| [`runbooks/`](./runbooks/)     | What a builder or a reviewer does per turn |
| [`AGENTS.md`](./AGENTS.md)     | House rules for humans and agents          |

## Setup

The toolchain comes from the [baseline](https://github.com/ferntheplant/baseline) template. mise installs every tool, the git hooks, and the TypeScript dependencies. [`BASELINE.md`](./BASELINE.md) covers machine setup, lint presets, dependency versions, and Forgejo repository settings. [`.baseline.jsonc`](./.baseline.jsonc) records the baseline commit this repo last took; `/rebaseline` takes baseline's later changes.

```bash
mise trust
mise install
```

## Daily commands

```bash
mise run ci           # the gate: hk check, lint, tests, fallow
mise run verify:agent # format and run the gate with condensed output for agents
hk fix                # format changed files and apply linter fixes
```
