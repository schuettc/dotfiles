---
name: releasing-a-tools-family-tool
description: Use when shipping, releasing, tagging or cutting a release candidate of a .tools family tool (kempt, muster, galley, hail, tackle's scratch/cast/creel, casebook), when a merged change needs to reach the user's machine, when a release run fails or publishes nothing, or when checking signing credentials or what /dl serves.
---

# Releasing a .tools family tool

The user's standing rules: PRs are approved in advance, so **merge once CI is green**; **anything merged that changes a shipped binary is released**, then **`kempt upgrade -yes <tool>`** puts that one tool on the machine. Every release goes through tools-actions (`release-version` + `go-release`): signed and notarized on macOS, checksums, GitHub release, `<site>/dl/<tool>/<version>/`, and `latest` moves only for a non-prerelease.

## First: is there anything to ship?

Find the change: the merged PR or commit (`gh pr view N --json state,mergeCommit`), and whether the newest release already contains it (`gh api repos/subaud-tools/<repo>/compare/<newest tag>...<branch> --jq .ahead_by`, and for tackle only commits under that tool's directory count). If the tool already has it and `/dl/<tool>/latest` serves it, there is nothing to release: say so, and just check the machine (below).

## Which number

A tool at 1.0 or later: does this break a command, a file or saved work from 1.0? Then it is a major, such as 2.0.0. The user promised that all three keep working through every 1.x version. Otherwise it is a minor when the user can see the change, and a patch when they can't.

## Which model

| Tools | Model | A release is |
|---|---|---|
| kempt, hail, casebook | **main** | a PR into `main` that raises `VERSION` and adds the `CHANGELOG.md` entry; merging it releases |
| galley, muster | **dev → main** | features merge into `dev`; then (1) a "release prep" PR into `dev` setting `VERSION` and turning `## Unreleased` into `## X.Y.Z`, (2) a PR `dev` → `main` titled `<tool> X.Y.Z`; merging (2) releases |
| tackle (scratch, cast, creel, cull, sift, imprint) | **tags** | no `VERSION` file: a `CHANGELOG.md` entry merged to `main` first, then an annotated tag `<tool>/vX.Y.Z` on that commit, pushed **one tag per push** (GitHub drops tag events when more than 3 arrive in one push). tackle's single `CHANGELOG.md` holds one entry per tool release, headed `[<tool> X.Y.Z]` |

The next version comes from the newest release tag and any open PR that already raises `VERSION` (another session's claim), not from memory or muster; that check is enough, so don't announce the version you take. A PR into a release branch that changes no shipped binary carries the `no-release` label; otherwise the version guard fails it until `VERSION` is raised to a newer plain `X.Y.Z`.

**`dev` → `main` shows conflicts (DIRTY)?** Something landed on `main` directly and never came back. Check what (`git log origin/dev..origin/main`); if `dev` already supersedes it, merge `origin/main` into a branch off `dev` keeping `dev`'s side, confirm the tree equals `dev` (`git diff --cached --quiet origin/dev`), PR that into `dev`. Then the promotion is clean and its checks (including the version guard) run.

## Release candidates

VERSION tools: `gh workflow run release.yml -R subaud-tools/<tool> --ref <release ref>` with no tag: cuts `vX.Y.Z-rc.<run>` from that ref's `VERSION` as a prerelease; `/dl/<tool>/<rc>/` exists, `latest` does not move. So set `VERSION` to the coming version first (the release-prep PR), then dispatch. tackle: push a tag `<tool>/vX.Y.Z-rc.N` (precedent `scratch/v0.5.5-rc.1`); a version with `-` is a prerelease. The `release` environment **only accepts release refs** (the user, 2026-09-29): `main` (kempt, hail), `dev` or `main` (galley, muster), `*/v*` tags (tackle). So an rc runs after merge, never from a PR branch; for main-model tools that means the rc is of what `main` already holds. Try one without touching `latest`: `<TOOL>_VERSION=<rc> curl -fsSL https://<site>/install.sh | sh` (the user runs the `curl | sh`).

## After merging: confirm, do not assume

1. The PR is `MERGED` (`gh pr view N --json state`); a conflicting PR does not merge, and a "success" you saw may be another PR's run.
2. The release run finished green: `gh run list -R subaud-tools/<tool> -w release -b main -L1`.
3. `gh release view <tag>`: not a prerelease, assets present.
4. `curl -fsS https://<site>/dl/<tool>/latest` equals the new version.
5. `kempt upgrade -yes <tool>` with the released tool's name: it takes that tool alone. Never `kempt update -yes` here: from kempt 0.175.0 it also updates the user's Homebrew programs and restarts the tools' pages, so it is run only when the user asks to update. The per-tool `<tool> update` is not the machine path. Check `<tool> version`.
6. On a billet workspace, `billet update-tools`: billet's shared diazo and muster follow a release only then or at boot. Check `/srv/billet/bin/<tool> --version` is the new version and its serve restarted after the run.
7. muster only: the running daemon keeps the old binary until restarted. Restart it when the release changes daemon behaviour; see muster's `CHANGELOG.md` and muster#162 (`pgrep -fl 'muster serve'` shows which process actually owns it).

`tools-ops/templates/family/check.sh` checks 3–4 and the signature for every tool at once.

## Signing

The credentials are GitHub **organisation secrets on `subaud-tools`**, readable by every tool repo: `APPLE_DEVELOPER_ID_P12`, `APPLE_NOTARY_KEY`, `APPLE_NOTARY_KEY_ID` (`4N7ZC9G3HF`), `APPLE_NOTARY_ISSUER_ID`. List the names a repo can read with `gh api repos/subaud-tools/<tool>/actions/organization-secrets`. Each release workflow keeps `environment: release`, which still limits which branch may run a release. Identity: the "Developer ID Application" certificate of team `9JA73SU683`. **The Developer ID certificate expires 2027-02-01**; after that every macOS release fails to sign. Replacing it is the user's (Apple account), then the organisation's p12 secret. go-release refuses to publish unsigned macOS binaries.

Proof a binary is signed: `codesign -dv <binary>` shows `TeamIdentifier=9JA73SU683` (capture the output; do not pipe it into `grep -q` under `pipefail`).
