<!--
Written 2026-09-13, four days after the archive notice (#2923 / panel #2300, 2026-09-09)
and three days after the final release 0.52.203 (2026-09-10).

SCOPE AND BASIS — read this before trusting a number below.

This is a COVERAGE triage, not a code-reading triage. It answers "what is already
solved and merely unlanded?" rather than "what is the root cause?". That makes it the
cheap counterpart to 2026-08-14-open-issues.md, which diagnosed twelve issues from
source; every one of those twelve has since been closed.

Every count here is MEASURED from the GitHub API on 2026-09-13, not estimated:
  * issue and PR lists via `gh issue list` / `gh pr list --state open`
  * coverage via each PR's own `closingIssuesReferences` — GitHub's link, not a
    guess from the title
  * mergeability by ACTUALLY MERGING each PR into main in a local clone, because
    the API reports `mergeable: UNKNOWN` for most of them (it computes lazily and
    nothing has asked it to since the repo went quiet)

The one inference, labelled where it appears: a PR whose TITLE names an issue but
whose closes[] is empty is reported separately and NOT counted as covered.
-->

# Triage: what the archive left behind

The repositories were archived with **119 open issues and 38 open pull requests**.
The headline finding is that the PRs are in far better shape than "38 stranded
branches" suggests, and that landing them is mostly mechanical.

## The finding that changes the work order

Of the 30 substantive open PRs (excluding dependabot and drafts), tested by real
local merges against `main`:

| result | count |
|---|---|
| merges completely clean | 4 |
| conflicts on `CHANGELOG.md` **only** | 25 |
| has a genuine source conflict | 1 — mcp #2844 (`src/services/process-control.ts`) |

`CHANGELOG.md` is emitted by `scripts/gen-changelog.mjs`. Twenty-five of these
conflicts are therefore an artefact of main accumulating release sections after each
branch was cut — not rotted work. Nearly all carry green CI from their own branch.

**Resolution recipe** (used for every rebase recorded below):

1. Keep main's changelog section verbatim; carry over only the entries the PR itself
   adds. Watch for near-duplicates — PR #2274 re-stated an Autogrow fix that main had
   already landed as #2273, worded differently.
2. Regenerate `web/changelog.json` with `scripts/gen-changelog-json.mjs`. It is a
   GENERATED artefact pinned by a test; hand-editing it or forgetting it fails the
   suite with `changelog.json: the rendered artefact matches CHANGELOG.md`.
3. Run `npm run test:unit`.

🪤 **Commit each merge before starting the next.** A loop that stages without
committing lets `git checkout` carry the previous PR's changes onto the next branch,
and the following merges silently no-op. The tell is identical test counts across
branches that should differ.

## Coverage: what is already solved

| status | issues |
|---|---|
| formally closed by an open PR (`closingIssuesReferences`) | **14** |
| referenced in a PR title only — *inferred, not a GitHub link* | 2 |
| no PR at all | **103** |

The 14, and whether the PR needed a rebase:

| issue | PR | state |
|---|---|---|
| panel #2262 rgthree repeater bypass/mute | #2276 | rebased |
| panel #2263 stale node ids after switch | #2274 | rebased |
| panel #2264 generated-widget refresh throws | #2275 | rebased |
| panel #2267 create_subgraph lost outcome | #2278 | rebased |
| mcp #2692 batch view_image exceeds IPC frame | #2696 | rebased |
| mcp #2723 train_doctor build_image times out | #2797 | rebased |
| mcp #2759 model picker lost on New chat | #2776 | rebased |
| mcp #2765 extract_deps mis-maps node packs | #2775 | rebased |
| mcp #2849 remedies name a deleted env var | #2850 | rebased |
| mcp #2887 unpack scrambles dynamic links | #2895 | rebased |
| mcp #2889 Codex picker hides GPT-6 Astra | #2892 | rebased |
| mcp #2919 `git checkout --detach` on remote-only branch | #2936 | **merges clean** |
| mcp #2921 node_pack read cannot open search result | #2930 | **merges clean** |
| mcp #2922 download_model omits base for legacy Manager | #2940 | **merges clean** |

The last three are from an outside contributor (`wangzhengzhuo05`) and need no rebase
at all — they are free. A fourth outside contributor (`kui123456789`) has a native DSH
backend open against both repos; those also merge clean but are a feature, not a fix.

The two title-only references, which a reader should not mistake for coverage:
`mcp #1477` (PR #2771) and `mcp #2693` (PR #2844 — the one real source conflict).

## What is genuinely still open

103 issues have no PR behind them. By severity:

| | count | note |
|---|---|---|
| P0 | 1 | panel #2023 |
| P1 | 13 | |
| P2 | 74 | |
| P3 | 9 | |
| unlabelled | 8 | |

⚠️ **The P0 is not covered by the PR that appears to address it.** `mcp #2809`
(*"read a crash dump far enough to say WHICH crash it is"*) is a DIAGNOSTIC aid for
panel #2023, not a fix, and carries no closes link. #2023 is a Chromium DirectWrite
null-deref in the Electron renderer that takes the ComfyUI server down with it; the
issue's own analysis concedes it cannot be patched from the panel and proposes four
mitigations of the trigger surface. Treat it as open.

The uncovered P1s, as the realistic next tranche:

- panel #2297 mutation tools reject non-integer node ids
- panel #2044 CivitAI OAuth 403 from ComfyUI's origin-only middleware
- panel #1228 tool-session respawn drops all 92 `panel_*` tools mid-session
- panel #291 Codex sidebar never exposes the live graph tools
- mcp #2914 save refused forever after a frontend "Save As"
- mcp #2904 agent spawns for the orchestrator tab, not the sending tab
- mcp #2883 install_custom_node `manager-enqueue-empty-success`
- mcp #2851 the CI OS matrix is cosmetic — every leg runs Ubuntu
- mcp #2784 restart orphans the server
- mcp #2742 / #1524 `panel_*` tools never reconnect after a mid-session MCP drop
- mcp #2693 restart loses portable launch args, crashes under CP949
- mcp #1477 download_model stages the full file on the system drive

`mcp #2851` is worth doing early and out of severity order: while the matrix is
cosmetic, every "verified on Windows/macOS" claim in CI is unfounded, which affects
confidence in everything else landed here.

## Two stale claims found while doing this

1. **The archive notice overstates.** `CHANGELOG.md` 0.52.203 states *"Issues and
   pull requests are closed."* They are not — 119 issues and 38 PRs are open and
   `hasIssuesEnabled` is true on both repos.
2. **`CONTRIBUTING.md` documented a removed gate.** #2928 deleted
   `scripts/check-anti-slop.mjs` and `tools/oxlint/`, and reduced `npm run lint` to
   `tsc --noEmit`, but the guide still told contributors to record a baseline with a
   script that no longer exists. `.github/workflows/ci.yml` kept the comment whose
   `- run:` had been deleted, its final sentence truncated mid-clause.

## Known-flaky test, so it is not mistaken for a regression

`src/__tests__/services/divergent-install-reachable.test.ts > #1371 … RACE CLOSED`
fails on a clean clone of `main`. It is contention, not logic: the file takes ~64 s
under full-suite load against vitest's 30 s default, and passes 3/3 in isolation. Any
rebase verified against unmodified `main` will show exactly one failure for this
reason. Confirmed by name, not assumed.
