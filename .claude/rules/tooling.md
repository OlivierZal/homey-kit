---
paths:
  - '/package.json'
  - '/package-lock.json'
  - '/.nvmrc'
  - '/tsconfig*.json'
  - '/typedoc.config.js'
  - '.github/dependabot.yml'
---

# Dependencies and tooling

The record is `.claude/decisions/tooling.md`.

- `dependencies` and `peerDependencies` stay empty. `./testing` takes
  `vitest`, and `./settings` the `homey` types, from what every app holds
  as a devDependency. A missing one fails at its own import, in
  development.
- `@types/homey`, an alias, and `homey-apps-sdk-v3-types` are one package
  under two names, and move together. TypeScript resolves `homey/lib/…`
  through the alias; `import-x/no-extraneous-dependencies` looks for the
  bare name. The second line reads as dead to a grep, and is not.
- `engines` is the Homey's Node. `.nvmrc` is the install floor configs
  derives for the family: it moves with an adoption of configs, never by
  hand.
- `typedoc` and its two plugins are pinned here: configs names them in its
  preset and declares them in no field an installer reads.
- `build` empties `dist` before it emits, in the same script: `tsc` never
  deletes, and `files` ships that folder.
- Dependabot waits seven days on both ecosystems, and its prefixes are
  `build(deps)` and `build(deps-dev)`.
