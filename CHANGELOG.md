# Changelog

## [0.12.2](https://github.com/archestra-ai/code-review-action/compare/v0.12.1...v0.12.2) (2026-12-20)


### Bug Fixes

* rebuild dist for undici 8 ([#56](https://github.com/archestra-ai/code-review-action/issues/56)) ([6a43dfc](https://github.com/archestra-ai/code-review-action/commit/6a43dfce50b9ccc7f169775791d62ae9113cefaf))


### Dependencies

* bump @types/node from 24.19.2 to 26.6.6 ([#48](https://github.com/archestra-ai/code-review-action/issues/48)) ([d168d5c](https://github.com/archestra-ai/code-review-action/commit/d168d5c9cd4b164cf1d7df8d02ff924fad24ce68))
* bump actions/setup-node ([#45](https://github.com/archestra-ai/code-review-action/issues/45)) ([a042f37](https://github.com/archestra-ai/code-review-action/commit/a042f37604b411a176543108bba7b402f3982c1d))
* bump actions/setup-node ([#51](https://github.com/archestra-ai/code-review-action/issues/51)) ([20fee38](https://github.com/archestra-ai/code-review-action/commit/20fee38ac1c1f8b69a9fdfd26043da0df77c57dc))
* bump the npm-dependencies group across 1 directory with 3 updates ([#49](https://github.com/archestra-ai/code-review-action/issues/49)) ([8d94267](https://github.com/archestra-ai/code-review-action/commit/8d942679f4dfc38847c24bef88ccb6440ed9e42f))
* bump undici from 6.29.1 to 8.14.1 ([#47](https://github.com/archestra-ai/code-review-action/issues/47)) ([1e24e88](https://github.com/archestra-ai/code-review-action/commit/1e24e881bd89d98547d089794ba86d5637a2e097))
* bump vite from 8.3.5 to 8.4.4 ([#52](https://github.com/archestra-ai/code-review-action/issues/52)) ([5f3a853](https://github.com/archestra-ai/code-review-action/commit/5f3a853f8b753980a748d3992e077bad23f5c2af))


### CI/CD

* **deps:** add a Dependabot config with a seven-day cooldown ([#44](https://github.com/archestra-ai/code-review-action/issues/44)) ([798eae2](https://github.com/archestra-ai/code-review-action/commit/798eae2de2c77d4c0f19ef5e4dbdde0cc748c035))
* leave the Release Please changelog out of Biome ([#55](https://github.com/archestra-ai/code-review-action/issues/55)) ([a62863a](https://github.com/archestra-ai/code-review-action/commit/a62863a9a710e41991cfd64b2480e53386cab14f))
* lock GitHub Actions dependencies in a workflow lockfile ([#50](https://github.com/archestra-ai/code-review-action/issues/50)) ([8c1a3ad](https://github.com/archestra-ai/code-review-action/commit/8c1a3adecd2439f05837fdc4afaa6a2b0ece5087))
* release with Release Please through a keyless release App ([#53](https://github.com/archestra-ai/code-review-action/issues/53)) ([36c1e70](https://github.com/archestra-ai/code-review-action/commit/36c1e703a5901c3749f4de1d6c9fe1bcc55360ec))

## 0.12.1 (2026-11-05)

- With `archestra-auth: github-actions`, an author who has not connected GitHub to Archestra (or whose connection expired or was revoked), or whose Archestra account cannot use the review gateway, is now skipped without a note and without a warning: `status` is `skipped`, and only the job log and summary say why. Before, the action tried to post a note in the review comment and ended with `status` `unauthorized`, which a workflow that requires a completed review reported as a failure. Other refusals (GitHub connected to two Archestra accounts, a repository or workflow the gateway does not trust) still end with `unauthorized` and a note.

## 0.12.0 (2026-11-05)

- Delegate all runtime tier sizing, timeouts, retries, OOM tier escalation, and subagent failover to the Archestra MCP gateway and Agent Runtime configuration on the platform. Removed client-side `retries`, `max-fallbacks`, `timeout-minutes`, `fix-timeout-minutes`, `overall-timeout-minutes`, `min-cpu`, and `min-memory-gib` inputs, `REVIEW_RUN_LIMITS`, and the client-side retry/OOM/fallback loop.

## 0.10.0 (2026-11-03)

- The runtime runs none of the repository's checks any more. Until now a review ran the type check of the changed packages, the linter on the changed files and the test files of the diff, after a dependency installation; the pull request's own CI runs all of that on the same commit, and the reviewer already gets the results (`checks.json`). Now a review reads, waits up to ten minutes at the end for a check still running, and runs code only for a new, small test or script of its own that settles one finding or one claim of the pull request description, run after at most the dependency install of the one package it tests, and deleted afterwards. A fix runs no check either: CI runs them on the pushed commit; a fix verifies itself the same way, and a test the finding asks for is committed with it. The CI triage and the base-branch fix reproduce only the failing part of the one failing command (for example one test file, or one package's type check), only when the log, the annotations and the base-branch result do not settle the class or the cause, and once after a fix to see that the failure is gone; CI runs the whole check on the pushed commit.

## 0.9.1 (2026-10-31)

- A re-review or a fix no longer continues the previous run when its workspace is kept for less time than one attempt may take (`timeout-minutes`, or `fix-timeout-minutes` for a fix). A turn in a kept workspace stops when the workspace's retention ends, and a new turn does not extend it, so such a re-review was stopped a few minutes after it started. The action starts a fresh run instead, also when the gateway refuses the new turn because too little retention is left.

## 0.9.0 (2026-10-31)

- A run killed for memory (`pod.oom_killed`, or "out of memory" in the reason of a deployment without failure codes) is tried again at once on the same agent with more memory than it had: one GiB above half the memory limit the reason names, which is the next tier up, or twice the memory the request implied when the reason names none. At most twice per agent, and only while the gateway puts the retry on a different tier than the one it killed; an Agent with no tier that large refuses the request, which ends that agent's attempts. Before, the failure went to the next agent, sized the same, which died the same way.
- New `min-cpu` and `min-memory-gib` inputs for a repository whose checks need more than the smallest tier with two CPUs.
- Each attempt records the name of the tier its run got; the attempts table and the comment's history show it next to the run link.

## 0.8.0 (2026-10-31)

- A review asks for the smallest runtime tier with at least two CPUs (`min_cpu: 2`) instead of a tier named `S`: organizations name their tiers themselves now. An Agent none of whose allowed tiers has two CPUs refuses the request, and that run starts with the Agent's own limits, as before.
- A review asks for a bounded run: a 10-minute idle timeout and a one-hour maximum duration, each at or below the Agent's own limits. An Agent whose limits are lower refuses them; that run takes the Agent's own limits, and the other Agents still get the request.
- Once a review is complete, posted or not, the action deletes the workspaces of every run it started, so their volumes do not stay reserved until they expire.

## 0.7.0 (2026-10-29)

- New `archestra-connect-to` input: a local `host:port`, such as a tunnel's `127.0.0.1:18443`, that the action dials for the gateway instead of the gateway's own address. The gateway's hostname stays the TLS server name, so its certificate is still checked, and nothing else is dialed there. The system resolver is no longer involved for the gateway, so a job needs no `/etc/hosts` entry or packet redirect for it. On GitHub-hosted runners, that routing intermittently made the job resolve `api.github.com` to the tunnel's loopback address, and every GitHub API call then failed TLS against the staging certificate.

## 0.6.1 (2026-10-28)

- A change request that a later review lifts now says so. GitHub shows a dismissed review as "previously requested changes" over a plain comment, which read as if the action had only commented. When the action dismisses its change request, it replaces that review's verdict with "Changes requested, resolved in `<commit>`", naming the review that found nothing blocking.

## 0.6.0 (2026-10-27)

- A fixed finding's thread is resolved, with no reply under it. When the token may not resolve threads, the thread stays as it is and the review comment still lists the finding as fixed; the job log names the missing permission. An installation token resolves review threads only with `contents: write` besides `pull-requests: write`.
- An applied fix resolves its finding's thread the same way, without an "Applied in" reply.

## 0.5.1 (2026-10-27)

- A finding number in the review's first step ("fix #1 first") links to that finding's inline comment, or reads "finding 1" when it has none. GitHub linked it to issue 1 of the repository before.

## 0.5.0 (2026-10-27)

- New `archestra-auth: github-actions`: the job signs in with its GitHub Actions identity. Archestra runs the review as the pull request author, who must have connected GitHub to Archestra, and returns its GitHub App's token for the repository, so the review posts as the App. Authors who have not connected get a note in the review comment instead of a review.
- While a run works, the progress header shows the runtime's own plan as a checklist (from its `progress.json`).
- The reviewer gets the checks of the head commit (`checks.json`), and the brief asks it to turn a failure the pull request causes into a finding. It also checks resource lifetimes, unbounded loops and retries, and images and copy against the code.
- The review comment moves to a new comment when the old one belongs to the workflow token and the job now posts as a GitHub App.
- A run that someone other than the author started is skipped without a note, and every sign-in try uses a fresh identity token.

## 0.4.0 (2026-10-27)

- Shorter review comment: the verdict and what to do first come first, then the findings table. A finding with an inline comment is written out only there; the table links to it. What the review read, the change map, observations, tests and limitations fold into "Review notes".
- A re-review leads with what changed since the last reviewed commit: fixed findings with their evidence, findings still open, and new ones.
- The verdict follows from the severities (medium or above requests changes; low and nit only comment), so the same findings always get the same verdict.
- The review body names the verdict and links the review comment as the summary.
- New `review-event` input: `request-changes` submits a change request for blocking findings and dismisses it once a later review finds nothing that blocks.
- A fixed finding's thread names the two reviewed commits and the evidence, not a single fix commit.
- The brief drops the required diagrams, gives the summary a word budget that grows with the diff, asks for evidence before a finding counts as fixed, and keeps tools, paths, input files and Guardrails out of the review.
- `fail-on` defaults to `error`: the step fails when the review is unavailable or stops with an error.
- A canceled job stops its runtime run while the job can still reach the gateway, and records itself in History ("superseded by …" or "canceled"). History has one row per job with the duration the header shows.
- GitHub requests that fail before reaching GitHub (DNS, TLS, refused connections) are retried, as are reads after a dropped connection or a 502, 503 or 504.

## 0.3.1 (2026-10-26)

- Display animated Archestra mark in the in-progress review header (`assets/progress.gif`) with dark theme support.

## 0.3.0 (2026-10-24)

- Add change map table to review comments when `changes` are present in `review.json`.
- Display Archestra logo in the progress header.
- Optimize review brief for faster runs: background dependency installation and targeted linter/type checks on changed files.

## 0.2.2 (2026-10-24)

- Post a comment reply under the review thread when GitHub App tokens cannot resolve threads directly.

## 0.2.1 (2026-10-24)

- Truncate overlength review sections in comments instead of failing schema validation.

## 0.2.0 (2026-10-23)

- Format review comments with structured sections: summary, diagrams, findings table with inline diff excerpts, observations, test coverage table, limitations, and verdict.
- Support optional structured fields in `review.json` (`reviewed`, `observations`, `tests`, `coverage`, `limitations`, `conclusion`, `title`).
- Add `fix-commands` input to toggle command hints in review comments.
- Increase default `timeout-minutes` to 30.

## 0.1.0 (2026-10-23)

- Initial release.
- Automated PR reviews via Archestra MCP gateway and dedicated agent runtimes.
- Interactive fix mode (`/archestra fix`) with branch commits authored by requester.
- CI failure triage (`/archestra fix-ci`) and base branch fix PR generation (`/archestra fix-ci-main`).
- Per-actor token routing (`resolve-actor-token.yml`) and agent rotation/failover.
- Sticky PR review comments with progress indicators and attempt history.
