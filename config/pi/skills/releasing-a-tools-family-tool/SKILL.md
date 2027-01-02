---
name: releasing-a-tools-family-tool
description: Use when shipping, releasing, tagging or making a trial version (release candidate) of a .tools family tool (kempt, muster, galley, hail, tackle's scratch/cast/creel, casebook), when a merged change needs to reach the user's machine, when a release run fails or publishes nothing, or when checking signing credentials or what /dl serves.
---

# Releasing a .tools family tool

The user's standing rules: PRs are approved in advance, so **merge once CI is green**; **finished work goes to Early as a trial version (below), and ends there**; **a release to everyone happens only when the user starts one** (2027-01-01: "everything should assume that it's going in to early and then we'll do a deliberate release when we want to"). So don't ask whether to release, and don't wait for a release. A change merges with the `no-release` label, `VERSION` unchanged, its lines under `## Unreleased` at the top of `CHANGELOG.md`. A fault that stops someone, loses something or is a security risk is told to the user at once, and its fix goes to Early like any other. When the user starts a release, tell them everything that goes along: all that merged since the last one. Before any release, a trial version the user has tried must hold everything it ships. After a release, the starter walk runs before others count on it, and **`kempt upgrade -yes <tool>`** puts that one tool on the machine. The rule is in `tools-ops/templates/family/README.md`, Versions and changelogs. Every release goes through tools-actions (`release-version` + `go-release`): signed and notarized on macOS, checksums, GitHub release, `<site>/dl/<tool>/<version>/`, and `latest` moves only for a non-prerelease.

## First: is there anything to ship?

Find the change: the merged PR or commit (`gh pr view N --json state,mergeCommit`), and whether the newest release already contains it (`gh api repos/subaud-tools/<repo>/compare/<newest tag>...<branch> --jq .ahead_by`, and for tackle only commits under that tool's directory count). If it does, there is nothing to ship: say so, and just check the machine (below). For work that goes to Early, the newest tag to compare with is the newest one of all, `-rc.N` included; for a release, the newest finished one.

## Which number

A release is a minor when the user can see the change, and a patch when they can't. A new major, such as 2.0.0, is the user's call.

## Which model

| Tools | Model | A release is |
|---|---|---|
| kempt, hail, casebook | **main** | a PR into `main` that raises `VERSION` and turns `## Unreleased` into `## X.Y.Z`; merging it releases |
| galley, muster | **dev → main** | features merge into `dev`; then (1) a "release prep" PR into `dev` setting `VERSION` and turning `## Unreleased` into `## X.Y.Z`, (2) a PR `dev` → `main` titled `<tool> X.Y.Z`; merging (2) releases |
| tackle (scratch, cast, creel, cull, sift, imprint) | **tags** | no `VERSION` file: a `CHANGELOG.md` entry merged to `main` first, then an annotated tag `<tool>/vX.Y.Z` on that commit, pushed **one tag per push** (GitHub drops tag events when more than 3 arrive in one push). tackle's single `CHANGELOG.md` holds one entry per tool release, headed `[<tool> X.Y.Z]` |

The next version comes from the newest release tag and any open PR that already raises `VERSION` (another session's claim), not from memory or muster; that check is enough, so don't announce the version you take. A PR into a release branch that isn't the release carries the `no-release` label; otherwise the version guard fails it until `VERSION` is raised to a newer plain `X.Y.Z`.

**`dev` → `main` shows conflicts (DIRTY)?** Something landed on `main` directly and never came back. Check what (`git log origin/dev..origin/main`); if `dev` already supersedes it, merge `origin/main` into a branch off `dev` keeping `dev`'s side, confirm the tree equals `dev` (`git diff --cached --quiet origin/dev`), PR that into `dev`. Then the promotion is clean and its checks (including the version guard) run.

## Trial versions (release candidates)

VERSION tools: `gh workflow run release.yml -R subaud-tools/<tool> --ref <release ref> -f next=X.Y.Z` with no tag, where X.Y.Z is the version the trial leads to: newer than `VERSION`, and never lower than the one the newest trial version leads to (with 1.3.0-rc.277 out, `next` stays 1.3.0 until 1.3.0 is released), or `early` doesn't move and nobody gets it. It cuts `vX.Y.Z-rc.<run>` as a prerelease; `/dl/<tool>/<rc>/` exists, `latest` does not move. `VERSION` stays as it is: raising it is the release. A tool whose `release.yml` has no `next` input gets it first, as diazo's has. tackle: push a tag `<tool>/vX.Y.Z-rc.N` (precedent `scratch/v0.5.5-rc.1`); a version with `-` is a prerelease. The `release` environment **only accepts release refs** (the user, 2026-09-29): `main` (kempt, hail), `dev` or `main` (galley, muster; their trial versions come from `dev`), `*/v*` tags (tackle). So a trial version is made after the merge, never from a PR branch. Nothing may merge into that repo while a release of it is being published.

A trial version is done when its run is green, its GitHub release is a prerelease with its assets (tackle makes none), and the run's log says `early -> X.Y.Z-rc.N`; `latest` stays. "not moving /dl/<tool>/early" means the number was too low. hail's doesn't until its tools-actions pin is v0.37.0 or newer.

It reaches this device by itself: the user's Releases is on Early, so their next Update brings it, but for a new major version, which waits until they take it. Don't pin it. When it has to be here sooner, `kempt upgrade -yes <tool>` takes that tool alone; then `<tool> version`. It stays until a newer version is out, trial or finished.

Never put a build of your own in `~/.local/bin`: `/dl` doesn't have its files, and an older Kempt (1.2.0 and before) stops every update on it. Run it from a file elsewhere. `install.sh` with `<TOOL>_VERSION` brings the program alone, without its skills and plugin, so don't use it for a trial.

## After a release: confirm, do not assume

For a finished version; a trial version's checks are above.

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
