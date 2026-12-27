# App-side helpers and SDK types: the record

The dated record behind `.claude/rules/app-helpers.md`. A rule says what holds
now; an entry here says what was measured, and what was refused, on its
day. When the two disagree, the rule is right and this file is history.

## The SDK types

**SDK types 1.8.3 (9.0.0, 2026-11-04).** The 1.x types are generated
from the SDK itself, and two things follow for the kit. `homey` now
exports `Homey` as the SDK class by name, and the one augmentation seam
is `HomeyTypes` (`app` only): the 0.3.x `declare module 'homey' {
interface Homey extends HomeyLib { … } }` block names the class as its
own base (TS2310) and collides on every member it re-types (TS2717) —
errors that a `.d.ts` under `skipLibCheck`, which is every app's override
file, never reports, so the block dies in silence and narrows nothing
(measured 2026-11-04 against 1.8.3, both ways). Module augmentation
cannot ship in a package, so each app keeps its own override file,
seven lines (`homey-override.d.ts`). Managers are narrowed
app-side (README, "Type the Homey instance"); carrying
`drivers`/`settings` through `HomeyTypes` is asked of Athom (point 7 of
the 1.7.0 verdict, still open). And `./manifest`'s inputs accept the
SDK's `DriverManifest` structurally: `tests/types/manifest-inputs.ts`
pins it both ways (the SDK type fits, the kit type stays the wider one),
so a kit field typed narrower than the schema fails typecheck HERE,
never at an app's adoption. The lock carries `homey-lib` (2.53.0 at
adoption) as the types' transitive, not as anything the kit imports.

The app-side narrowing PICKS the members (the README's recipe:
`readonly getDrivers: TypedManagerDrivers<MyDriver>['getDrivers']`) and
never extends the generic:
`interface ManagerDrivers extends TypedManagerDrivers<MyDriver> {}` is a
trap, measured on two apps. Without the SDK class as its base the
interface loses `getDriver`, `log`, `error` and the rest. With both
parents, each declares `getDrivers`: in a file the compiler checks that
is TS2320, the two not being identical (re-measured 2026-11-22, native
7.0.2, SDK types 1.8.3, a driver class with a member of its own), and
the member then reads as the first parent's, the SDK's wide type when
its manager comes first. Where nothing reports it (measured the same
day: a declaration file under `skipLibCheck`), the interface compiles
and `getDrivers()` hands back `Driver`s where the app expects
`MyDriver`s. Picking the members keeps one declaration site per member,
so a divergence cannot hide.

## The helpers and the manifest readers

- `NotFoundError`: the extension keeps a LOCAL variant that forces
  `super('notFound')` because its settings UI matches on that message —
  never "deduplicate" it blindly.
- `createSettingManager` has NO identity default for its mapper: a
  `string`-keyed store would be the escape hatch `TypedManagerSettings`
  refuses, and no consumer reaches such a default — each app keeps its
  `prefixKey`/`settingKey` narrowing, with its boundary comment, beside
  its own settings type. A default nothing reaches is the kind of branch
  the 100 % bar rejects (`parseFormValue`, in `webview.md`, carried the one such
  branch the contract kept, until 6.0.0 removed it).
- `./manifest` reads the platform's shapes, stated structurally and only
  as far as it reads them (9.0.0): a group is what holds `children` —
  required by Homey's schema, so the type-less, children-less group the
  8.x type admitted is gone (every group across the apps' compose
  sources carries `type: "group"` and children, 53 counted 2026-11-04);
  groups nest and a control carries the innermost one; a control may sit
  outside any group (8.x read only groups' children and would have
  dropped one silently — neither app declares one: their top-level
  entries are `$extends` of group templates); a setting `id` may be a
  number, served as a string; `name`/`label`/`units` are plain or keyed
  by language; a login step's `options` are `unknown` values, of which
  only the `*Label`/`*Placeholder` entries holding a string, plain or
  keyed, are the form's — `logo`, a file path, sits beside them in both
  apps' real manifests, and selecting by value type alone would fold it
  onto the username title whenever it is listed after the label.
  `localize` THROWS on a keyed string without `en`: the schema requires
  it (`i18nObject`), so a validated manifest always carries it and a
  miss is a contract break that stays loud, never a silent `''` (owner's
  decision, 2026-11-04).
- `announceChangelog` takes the Homey instance as its scheduler (its
  `setTimeout` is `this`-bound and disposed at uninit — never hand it a
  bare `setTimeout`), owns the `notifiedVersion` key and the ten-second
  delay, and swallows a failed post so the version stays unrecorded for
  the next boot. The host halves are structural: the apps' augmented
  `homey.settings` fits without a `(key: string)` widening
  (`tests/types/structural-hosts.ts` pins that, together with the real
  `Homey`/`HomeyWidget` types against the scheduler and the widget host).
