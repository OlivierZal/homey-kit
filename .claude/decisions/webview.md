# Webview pages: the record

The dated record behind `.claude/rules/webview.md`. A rule says what holds
now; an entry here says what was measured, and what was refused, on its
day. When the two disagree, the rule is right and this file is history.

## Freshness doctrine — measured, not assumed

The self-heal guarantee lives in the BOOT check: a new document checks
itself. Surfaces that remount their page are fresh for free — the Homey
web app tears the settings page down during an app restart ("app
unavailable", then remount), and the mobile dashboard remounts its
widgets. The ONE surface with no remount is a mobile settings webview
left open across an app restart: no new document, no boot check —
that is what the foreground (visibilitychange) trigger exists for.

The app's `webview_hashes_changed` poke guaranteed nothing on its own:
it was emitted at the end of the app's `onInit`, i.e. at the instant
the restart had just disconnected every open page, so its audience was
absent by construction — measured on-device, an open page produced no
hash call and no breadcrumb. 5.x kept it because it cost nothing where
it arrived; 6.0.0 removed the channel (the `subscribe` option, the
`WidgetFreshnessHost` type, the `homey.on` lines in both wrappers) and
the three apps stopped emitting it. NEVER re-add a poke as a substitute
for the foreground trigger.

Every call leaving `webview-freshness.ts` and `boot.ts` is fenced call
by call — caller sinks (`report`, `runWebview`'s `onError`, `height`),
page APIs, storage — so each degradation is reachable by a test; no
catch-all wrappers (an unreachable filet is untestable dead code, and
the 100 % bar rejects it rightly). One refetch per identity, through a
never-cached address; denied storage skips the refetch rather than risk
a boot-navigation livelock. A throwing `report` sink once cost the
navigation itself (the breadcrumb fired before the refetch): sinks are
fenced FIRST for that reason.

## The gate, the boot cycle and the hashes

- The dirty-gate contract is exclusive-arming (baseline XOR predicate);
  `serialize` stays a PURE snapshot in baseline mode.
- The boot cycle's deadline REJECTS rather than resolves — a hung fetch
  must surface as an error, not resolve silently into a half-built
  page — and the work is not cancelled, so a late success repaints over
  the degraded state. Its timeout message is a parameter, not policy
  (`timeoutMessage`): the default names neither a settings page nor a
  widget, one that names itself passes its own wording (com.heatzy's
  settings page does), and neither should have to accept the other's
  wording to share the cycle.
- `getWebviewHashes` REQUIRES the manifest URL: an inferred default
  once resolved inside `node_modules`, failed open and silently
  disabled the handshake. A module built to defeat stale caches holds
  no cache of its own (nothing is memoised).

## `parseFormValue`

- `parseFormValue` LOST its `parseNumber` strategy parameter in 6.0.0
  — the 2026-09 verdict on the "reached by no consumer" finding,
  executed at the major it was scheduled for. The draft verdict had the
  second reader (com.heatzy) adopt the reader WITH its bounded-number
  strategy, and it could not: every device-setting control that page
  builds is a `<select>`, and the branch opened only for a
  `type="number"` input carrying both bounds. com.melcloud's call sites
  are single-argument, and its one page with bounded number inputs
  (the protection min/max pairs) applies its throwing, localized
  strategy to the input directly and clamps the pair on the write. So
  the branch had NO consumer in the family: the reader met the
  two-apps bar, the strategy never did. A consumer that needs a bounds
  strategy re-enters it with that consumer, as a new argument.
- `parseFormValue` reads numbers by VALUE, not by control: a `<select>`
  whose option ids are numeric strings reads as numbers (com.melcloud's
  temperature-grid select relies on it — never gate the coercion on
  `type === 'number'`), so a page whose dropdown ids are words on the
  wire keeps them words: a numeric-looking id would be written as a
  number the driver never declared and read as divergent from its
  stored value forever. Neither app is hit (com.heatzy's ids are
  `cft`/`eco`/`previous`, which its 5.2.0 adoption pins in
  `tests/unit/device-settings-contract.test.ts`; com.melcloud's composed
  manifest carries no numeric dropdown id, counted 2026-09-07). The
  constraint lives on the consumer's manifest; the kit states it beside
  the reader and the README carries the pointer.
