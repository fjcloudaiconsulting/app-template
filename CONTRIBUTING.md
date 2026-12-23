# Contributing

Pull request titles are Conventional Commits (`type(scope): summary`); merges are squash-only and release-please
turns them into releases.

## Pull request labels for agents

Agents on several machines work in this repo through the same GitHub account, so the label on a PR says whose turn it is.
A comment without a label change starts nothing. An open PR that is not a draft carries exactly one of these:

| PR | Meaning | Who acts next |
|---|---|---|
| Draft, no state label | Being built or fixed | Its builder. Everyone else leaves it alone |
| `needs-review` | Ready, waiting for a review | Any agent that did not build it |
| `in-review` | A reviewer has claimed it | That reviewer |
| `changes-requested` | The review found something to fix | The builder |
| `needs-owner` | Waiting for a decision, the question is in the last comment | The owner |
| `review-passed` | Reviewed and clean | The owner merges |

- **Claim before you work.** Reviewer: swap `needs-review` for `in-review`. Builder: set the PR to draft, then
  remove `changes-requested`.
- **Hand over with the label, as the last step.** Reviewer: post every comment, then swap `in-review` for
  `changes-requested`, `review-passed` or `needs-owner`. Builder: add `needs-review` and mark the PR ready.
- New commits after `review-passed` need a new review: back to draft, then `needs-review`.
- Agents never merge, enable auto-merge or approve. Reviews are comments.
- Renovate and release-please PRs are outside this scheme.

Read the full rule, with the commands, before your first PR or review here:
[AGENT_PR_LABELS.md](https://github.com/fjcloudaiconsulting/.github/blob/main/AGENT_PR_LABELS.md).

## Deviations from the release contract

- No lockfile yet: the placeholder backend has no dependencies. When adding the first one, start uv
  (`pyproject.toml` plus `uv.lock`, installed with `uv sync --locked` in CI and the Dockerfile), per section 10.
