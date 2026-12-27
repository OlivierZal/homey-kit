---
paths:
  - 'src/{dom,node,settings,webview,widget}/**'
  - 'tests/fixtures/webview-hashes/**'
  - 'tests/unit/{boot,callback-api,dirty-gate,dom,widget}.test.ts'
  - 'tests/unit/{watch,webview}-*.test.ts'
---

# Web pages

The record is `.claude/decisions/webview.md`.

## Freshness

- The guarantee is the boot check: a new document checks itself. The check
  on return to the foreground covers the one page no app restart remounts,
  a settings page left open on a phone.
- Never add a message from the app to its open pages in its place. It
  leaves at the instant the restart has just disconnected them.
- Every call that leaves `webview-freshness.ts` and `boot.ts` is fenced on
  its own: the caller's sinks (`report`, `onError`, `height`), the page's
  APIs, the storage. Fence the sinks first: a `report` that threw once
  cost the refetch it announced. No catch-all wrapper: a fence nothing can
  reach cannot be tested.
- One refetch per identity, through an address no cache has seen. When
  storage is denied, skip it rather than risk a loop of navigations.
- `getWebviewHashes` requires the manifest URL and remembers nothing. The
  default it once had resolved inside `node_modules`, failed open, and
  switched the handshake off without a word.

## The boot cycle

- The deadline rejects, so that a hung fetch surfaces as an error. The
  work is not cancelled: a late success repaints over the degraded page.
- The timeout's wording is the caller's (`timeoutMessage`). The default
  names neither a settings page nor a widget.

## Forms

- A dirty gate arms from one source, a baseline or a predicate, never
  both. `serialize` stays a pure snapshot of the form.
- `parseFormValue` reads a number by its value, not by its control: a
  select whose option ids are numeric strings reads as numbers, and
  com.melcloud's temperature select relies on it. Never gate it on
  `type === 'number'`. A page whose option ids are words on the wire keeps
  them words in its manifest.
- `parseFormValue` takes no strategy for bounded numbers: the one it had
  reached no app. An app that needs one brings it back as a new argument.
