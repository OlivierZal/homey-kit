---
paths:
  - 'src/testing/**'
  - 'tests/fixtures/kernel/**'
  - 'tests/unit/{helpers,testing-kernels}.test.ts'
---

# Test kernels

The record is `.claude/decisions/test-kernels.md`.

- A kernel analyzes and returns what it found (`findContractBreach`,
  `analyzeRouteGuards`, `findLocaleDrift`). Each app declares its own
  `describe` and `it` over it: a factory that declared the tests here made
  every consumer's file read as empty to Sonar (S2187).
- The webview floor of an app is no kernel. The app asks its bundler which
  files its pages emit.
- `findLocaleDrift` compares whole-language files, because the Homey CLI
  merges each source into the generated file and never removes a text. The
  CLI's namespaced sources (`en.<section>.json`) and its `$` sections read
  as drift: extend the kernel before an app uses one. A folder with no
  locale source throws, since a comparison of nothing would pass.
- That every language holds English's texts is an app's policy, not the
  platform's. It stays in the apps.
- `./testing` imports `vitest` and declares it nowhere. Unused on the
  Homey, it still ships there: some 100 KB, accepted, where a second
  package could drift from the version it tests.
