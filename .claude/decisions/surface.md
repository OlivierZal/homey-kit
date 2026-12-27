# What enters the kit, and what left it: the record

The dated record behind "What enters the kit" in `CLAUDE.md`, and what each
major changed in the published surface.

## What enters the kit: two bars

**Our own code** enters when it is identical in at least two apps,
stable for a full cycle, and free of hidden Homey-SDK version coupling.
Two consumers are the evidence: one app's helper is one app's opinion,
and hoisting it early freezes a shape nothing has tested against a
second set of needs.

**Homey's platform surface** enters at one consumer: the SDK transports
(`./settings`, `./widget`), the `homey-form-*` markup (`./dom`), the
boot cycle, the manifest readers. Its generality comes from the
platform, not from our usage — a second app would rediscover the same
API because the platform hands it the same API, and waiting for that
rediscovery only buys a divergent second implementation (the three
spellings of the same element accessor were exactly that).

"It looks generic" is not the test — it is available as an argument for
anything. The test is where the shape comes from: the platform, or a
single app's taste. App-specific ledgers, overrides and manifests stay
in their app; no native-Homey behavior overrides. `./dom` draws the
same line: anything tied to one app's domain stays in that app — zone
pickers, log rows, comboboxes.

**Layered exports are deliberate, not ghosts**: `ensureFreshWebview`
under `watchWebviewFreshness`, itself under `watchSettingsFreshness`
(the settings page's fixed routes) and `watchWidgetFreshness` (the same
routes over the widget transport), `withInitTimeout` under
`runWebview`, `getPageIdentity` beside both, `configureNumericInput`
under `createInput`, `stampHtml`/`stampReferences` under
`stampPackagedPages`, `selectChangelogEntries` under
`announceChangelog`. The orchestrator is the documented path; the
primitive stays public for a consumer that owns the orchestration. Do
not remove a primitive because only the orchestrator calls it today.
The same test kept `createInput`'s `min`/`max` (verified 2026-10-14):
they are the platform's own number-input attributes, and they entered
with a live consumer (com.melcloud's temperature input, until its
widget turned the setpoint into a generated select two days later) —
an idle convenience over a platform shape is not speculative
generality, and dropping it would be a major on `./dom` for two
optional properties.

The 5.2.0 root helpers entered on the first bar — `announceChangelog`
and `logSettingsRoute` were verbatim in three apps, `createSettingManager`
and `settleAll` in two — and `watchWidgetFreshness` on the second (one
consumer; the shape is the SDK transport's, and it is line for line the
settings orchestrator with the other transport). `findLocaleDrift`
(9.2.0) entered on the second too, from the extension's suite: the two
directories and the merge between them are the Homey CLI's.

## What the majors changed

**Shipped in 8.0.0 (2026-10-14)** — four narrowings, each
behaviour-neutral for every installed app and each a major by the
contract rule of `CLAUDE.md`:

- `ContractSurface` lost its `THandler` parameter: only ever
  instantiated as `unknown` once 6.0.0 deleted the suite factory that
  bound it.
- `surfaceError` lost its `message` parameter: every caller ran the
  default; a non-Error still wraps as `Error(UNHANDLED_MESSAGE, { cause })`.
- `trySetDocumentLanguage` lost its `onError` sink: every caller omitted
  it, so the catch is silent by design; the fence stays for the sinks
  that remain.
- `ChangelogSelection.omitted` went: `announceChangelog` never read it
  and `entries` is bit-identical (`slice(-5)` for `slice(max(n - 5, 0))`).

**Shipped in 9.0.0 (2026-11-04)** — SDK types 1.8.3 on both entries
(alias and bare name), and `./manifest` inputs that accept the SDK's
shapes, which is what lets the apps drop their hand-written manifest
types. Breaking by the contract rule, behaviour-neutral for every
installed app:

- `ManifestDriverSetting` is a union of `ManifestDriverSettingData` and
  `ManifestDriverSettingGroup`; a consumer narrowing on `.children`
  discriminates first (`'children' in setting`) — com.heatzy's
  device-settings-contract test is the one measured break, two lines.
  A group's `children` is required and the type-less group form is gone.
- `LoginSetting.options` values widen to `unknown`; the kit selects the
  form's entries by key and value.
- `LocalizedStrings` index values narrow from `string | undefined` to
  `string`, as the schema states them; a consumer's `?? strings.en`
  fallback over an index read becomes dead code (com.melcloud's
  `localizeWithAffix` drops one).
- `localize` takes `ManifestString` and throws on a keyed string without
  `en`.
- `ManifestDriverSettingData.id` admits a number (served as a string);
  `units` is plain or keyed and is localized; `name`, `label` and
  `values[].label` take `ManifestString`.
