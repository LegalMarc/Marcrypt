# Marcrypt — Publication Polish Handoff

Date: 2026-12-15
Branch: `main` (no open branches, no open PRs)
Head at handoff: see `git log -1` — the last commit of this work is the
`actions/checkout@v5` bump.

This note is written so a fresh coder can continue with no other context.

---

## 1. Where the project stands

Marcrypt 1.0 is published as a public beta at `LegalMarc/Marcrypt`. The tree
builds, the full local gate passes, and **CI is green for the first time in the
repository's history**.

What is proven, with the command that proves it:

| Check | Command | Result |
|---|---|---|
| Build | `swift build` | clean |
| Unit tests | `scripts/test_all.sh` | 0 failures, only allowlisted skips |
| CLI harness | included in gate | 89 passed |
| Core end-to-end | included in gate | 5 passed |
| Signed app smoke | `RUN_SIGNED_APP_SMOKE=1 scripts/test_all.sh` | passed |
| Publish safety | `python3 scripts/check_publishable.py` | 158 files, nothing confidential |
| CI | GitHub Actions `Public Beta Validation` | **green**, run 49719871142, 2m40s |

The single command for pre-review validation is:

```bash
scripts/test_all.sh
```

Opt-in gates layer on top via `RUN_SIGNED_APP_SMOKE=1`, `RUN_XCODE_UI_TESTS=1`,
`RUN_RELEASE_DRY_RUN=1`. Treat any unchecked opt-in gate as a release risk, not
a pass.

---

## 2. What changed in this pass, and why

### 2.1 CI had never passed — two independent causes

This was the most important finding. Every workflow run since the repository was
created had failed. Two unrelated faults were stacked:

**Cause 1: the C++ language standard was never pinned.**
`PasswordCracker` and `POLEWrapper` use lambdas, `auto`, and range-based for
loops, but `Package.swift` set no `cxxLanguageStandard`, so each toolchain chose
its own default. Locally clang accepts those constructs with a
`-Wc++11-extensions` warning. On CI the same code was a hard error, reported as
`expected expression` where a lambda's `[` was parsed as an Objective-C message
send. `swift test` therefore failed to compile.

Fix: `cxxLanguageStandard: .cxx17` in `Package.swift`. A clean build now emits
`-std=c++17` for all four C++/ObjC++ translation units; the build manifest
previously carried no `-std` flag at all.

**Cause 2: the runner label was retired.**
After fixing the above, runs were cancelled after one second with
`The configuration 'macos-14-arm64-us-default' is not supported`. GitHub had
retired `macos-14`, so the job never started and the compile fix could not even
be observed.

Fix: `runs-on: macos-latest`. Deliberately unpinned — a pinned label is exactly
what broke, and nothing in the gate depends on a specific macOS version. Also
bumped `actions/checkout@v4` to `@v5` to clear the Node 20 deprecation before it
becomes the next version of this same problem.

**Lesson for whoever picks this up:** a green local gate said nothing about CI
here. Check the Actions tab after pushing.

### 2.2 Repository hygiene

- **Duplicated sources consolidated.** The tree carried a large set of Finder
  `"file (1).ext"` duplicates. None were tracked by git; all were stale copies
  of committed code. `*\ (1)*` is now in `.gitignore`.
- **Nested git repository removed.** `Marcrypt/.git` was a second repository
  embedded in the working tree, pointing at the same remote but holding an
  older, separate lineage. Its 22 commits and `v1.1` tag existed **nowhere
  else** — not in the outer repo, not in the pre-existing history bundle. They
  are archived to `.history-archive/marcrypt-nested-xcode-history-20260905.bundle`
  before removal. `.history-archive/` is excluded via `.git/info/exclude` and is
  local-only. Do not delete it and do not push its contents.
- **Broken ref removed.** `refs/heads/main (1)`, another Finder duplicate, was
  breaking `git fetch` and `git push` outright with
  `fatal: bad object refs/heads/main (1)`.
- **Stale worktree removed.** `.claude/worktrees/gifted-jones` had a dangling
  HEAD (`0000000`). Its 25 unique branding and marketing files (app icon sets,
  graphic novel PDFs, social media art) are preserved at
  `ignore-resources/gifted-jones-assets/`. Delete that folder if those assets
  are obsolete; nothing in the build references it.

### 2.3 Documentation

`docs/INDEX.md`, `docs/CONTEXT.md`, and root `llms.txt` were added in the QA
pass. Note that the audit and backlog documents referenced in this note
(`docs/backlog.md` and everything under `docs/backlog/`) are **local-only** —
excluded from the published repository via `.git/info/exclude` because they
carry internal ticket identifiers and audit detail. A fresh clone will not have
them; the issue tracker is the public record. Read `docs/INDEX.md` first; each line gives a document's scope, its
section anchors, and the code globs it covers. Before committing a code change,
run `/docs-sync update --staged` and update the affected docs and their INDEX
line in the same commit.

Two stale documents were corrected in this pass:
- `docs/backlog/testing-gap-closure.md` — Gate 4 was listed as unchecked, but
  the signed-app smoke gate performs all three of its items and passes. Now
  checked, with the divergence noted (the gate uses `--headless-smoke`, not the
  `--headless-encrypt` the plan anticipated).
- `docs/backlog.md` — the open question about `Marcrypt/` being a gitlink with
  no `.gitmodules` entry is resolved; it is folded in as ordinary files.

Be careful with `docs/backlog/public-beta-security-audit.md`. Its unchecked
boxes are a **historical findings list from 2026-05-12**, not a live tracker;
most of those items are marked done in
`docs/backlog/public-beta-remediation-plan.md`. Do not work from it directly.

---

## 3. Open work — all filed as issues

| Issue | Title | State |
|---|---|---|
| #2 | Complete the signed + notarized release pipeline end to end | **Blocked** — Apple agreement |
| #3 | Enable the Xcode UI test gate and expand UI coverage | **Blocked** — missing certificate |
| #4 | Consolidate the duplicate drag-and-drop handling pipeline | Ready |
| #5 | Make batch concurrency actually parallel | Ready |
| #6 | Close the nine PDF-entitlement test skips | Ready |
| #7 | Fail fast on missing verification tools (qpdf, soffice) | Ready |
| #8 | Rotate logs instead of deleting the file at 5 MB | Ready, low priority |

Issues #4 and #5 were carried over from the pre-publication launch audit,
where they were deliberately deferred rather than fixed, to avoid
destabilizing a working drop and concurrency path immediately before
shipping. Every other item from that audit is done.

### Blockers that need the account holder, not a coder

1. **Apple Developer Program License Agreement.** `xcrun notarytool` returns
   **HTTP 403** until the updated agreement is accepted in App Store Connect.
   Until then no release can be notarized. This gates issue #2.
2. **"Mac Development" certificate.** Not in the local keychain, so
   `RUN_XCODE_UI_TESTS=1` cannot run. This gates issue #3.

### Local tooling gaps

`qpdf` and `soffice` are not installed, so `scripts/release_readiness_gate.sh`,
`scripts/verify_docx_watermark_headless.sh`, and `scripts/verify_compliance.py`
cannot run fully. `brew install qpdf libreoffice`. Issue #7 makes this fail
loudly instead of surprising the next person mid-run.

---

## 3a. One open pull request, deliberately not merged

PR #1, "security: add supply-chain / skill-scanning / no-force-push guardrails",
opened 2026-10-12, is mergeable but was left alone. Three reasons:

1. It adds the same 27-line policy block **verbatim to two files** (a new
   `AGENTS.md` and `CLAUDE.md`). Two copies in one repository will drift.
2. The content is general agent operating policy, not Marcrypt-specific.
   Whether it belongs in this public product repository rather than alongside
   the author's other agent configuration is a placement decision for the
   owner, not a mechanical merge.
3. Its CI is red purely because the branch predates the two CI fixes in this
   pass. Rebasing it onto current `main` should turn it green, but rebasing a
   pushed branch is exactly what that PR's own policy forbids without
   interactive approval.

Resolve the duplication and confirm the placement, then it is a clean merge.

## 4. Suggested next step

Start with **#4 (drop pipeline)**. It is self-contained, needs no credentials,
has clear acceptance criteria, and removes a genuine source of drift. #5 is the
natural follow-on in the same file. Leave #2 and #3 until the two account-level
blockers above are cleared — there is no code to write on them yet.

Do not start by reorganizing the backlog docs. They are now accurate; the issue
tracker is the live list.

---

## 5. Things that will bite you

- A green `scripts/test_all.sh` does not imply green CI. It did not for months.
- The default gate passes with **12 allowlisted skips** (9 PDF-entitlement, 3
  XCUITest). `scripts/check_test_skips.py` enforces the exact list, so a new
  skip fails the gate. That is deliberate. Do not widen the allowlist to make a
  build pass.
- `.history-archive/` and `ignore-resources/` are local-only and hold
  confidential material. `scripts/check_publishable.py` guards the tracked tree
  against confidential documents; it runs in the gate and in CI. Do not force-add
  past it.
- This repository was published as a single clean commit on purpose. The
  pre-publication history is retained only in the local-only
  `.history-archive/` bundles and must never be pushed to any remote.
