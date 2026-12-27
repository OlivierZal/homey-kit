# Process and documents: the record

The dated record behind the "Always" and "Process" sections of `CLAUDE.md`.

## The README and its reader

The README speaks to the package's USER: what it gives, how to install
it and how to use it, with examples that compile. It never explains
how the package is built or why (owner's rule, 2026-11-22): the
architecture and the full surface are the generated reference's, the
doctrine and its reasons are `CLAUDE.md`'s and `.claude/`'s, the
workflow is CONTRIBUTING.md's. Doctrine evolves HERE first — a behaviour or a
consumer constraint stated in both files must say the same thing.
Nothing compiles the README's examples (no test reads the file, and
the lint has no Markdown code-block processor): a change of surface
re-reads each of them against the barrels.

## Governance files

`SECURITY.md` and `CONTRIBUTING.md` exist here because this package is a
public npm artifact whose code runs on end-user hardware — the reporting
path and the local workflow have to be written down, not inferred from a
sibling repo. The security policy states the distinction triage needs:
unlike the tooling repos, a vulnerability here reaches devices.

There is deliberately **no `CHANGELOG.md`**: the changelog channel is the
GitHub release notes, written around what a consuming app must do to
adopt the release. That is a verdict, not an omission — a second
file-based history would duplicate the content and let the two drift. The
obligation it carries is that the notes stay substantial; a channel
nobody keeps is not a channel.

## Process

Family process applies: Conventional Commits PR titles (squash, the
title IS the commit), CI green + Copilot threads resolved before merge,
Sonar zero on BOTH windows verified BEFORE merge (issues and
duplication, new and overall alike), publish via GitHub Release →
`publish.yml`, a stub over the family's `reusable-publish.yml` since the
configs 5.0.0 adoption (GitHub Packages, provenance-attested; the `npm`
environment and the `id-token: write` grant travel with the called
job), registry proven by `npm view` before any "published" claim. One
version covers both configs channels — the npm pin and every
`uses: OlivierZal/configs/...@<sha> # vX.Y.Z` ref, the two release
stubs included — and `check-pins.sh` fails a mismatch. Version by the
CONTRACT, not by observed consumers: a signature change is a major even
when every known caller already complies.

Auto-merge is never armed on an authored PR (verdict 2026-09-07:
api-core#12 had it armed and merged 13 s before Copilot's review landed,
leaving two threads on a merged PR, one of them real). A PR is merged by
hand, on its FINAL head, once three things hold at once: every check is
SUCCESS or SKIPPED, the Sonar PR window is at zero open issues with the
gate OK, and every review thread is settled. The Dependabot lane
(`.github/workflows/dependabot.yml` arming `gh pr merge --auto` once CI
passes) is the one deliberate exception and stays as documented.
