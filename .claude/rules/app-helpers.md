---
paths:
  - 'src/*.ts'
  - 'src/{manifest,types}/**'
  - 'tests/types/**'
  - 'tests/unit/{announce-changelog,changelog,errors,manifest,setting-manager,types}.test.ts'
---

# App-side helpers and SDK types

The record is `.claude/decisions/app-helpers.md`.

## Helpers

- `announceChangelog` takes the Homey instance as its scheduler, never a
  bare `setTimeout`: Homey's is bound to `this` and disposed when the app
  stops. A post that fails leaves the version unrecorded, so the next boot
  tries again.
- Host parameters are structural types. `tests/types/structural-hosts.ts`
  holds them to the real `Homey` and `HomeyWidget`.
- `createSettingManager` has no default for its key mapper: a store keyed
  by any string is what `TypedManagerSettings` refuses. Each app keeps its
  own narrowing.
- com.melcloud.extension keeps a `NotFoundError` of its own, which forces
  the message `notFound` that its settings page matches. Never merge it
  into the kit's.

## Manifest readers

- `./manifest` states Homey's shapes structurally, and only as far as it
  reads them. `tests/types/manifest-inputs.ts` holds that the SDK's
  `DriverManifest` fits, so that a field typed too narrowly fails here and
  not at an app's adoption.
- A group is what holds `children`. Groups nest, and a control may sit
  outside any group. A setting's `id` may be a number; it is served as a
  string.
- Among a login step's `options`, only the `*Label` and `*Placeholder`
  entries that hold a string, plain or keyed by language, belong to the
  form. `logo`, a file path, sits beside them.
- `localize` throws on a keyed string without `en`: Homey's schema
  requires it, so a miss is a broken contract and stays loud.

## SDK types

- The one seam to augment the SDK is `HomeyTypes`, for `app` alone, and
  each app declares it: an augmentation cannot be packaged. The older
  `interface Homey extends HomeyLib` block is dead under the 1.x types,
  and a `.d.ts` under `skipLibCheck` never says so.
- An app narrows a manager by picking its members, as in
  `TypedManagerDrivers<MyDriver>['getDrivers']`, and never by extending
  the generic: that loses the SDK's other members, or silently reads as
  the SDK's wider type.
