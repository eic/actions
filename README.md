# eic/actions

Shared GitHub Actions and reusable workflows for EIC repositories, such as
[eic/EICrecon](https://github.com/eic/EICrecon),
[eic/epic](https://github.com/eic/epic) and
[eic/containers](https://github.com/eic/containers).

## Actions

| Action | Description |
|---|---|
| [`get-artifacts-from-open-prs`](get-artifacts-from-open-prs/README.md) | Download artifacts from the latest completed workflow run of every open PR |
| [`list-open-prs`](list-open-prs/README.md) | List open PRs as a job matrix, `{include: [{pr, head_sha}, ...]}` |

## Reusable workflows

| Workflow | Description |
|---|---|
| [`fork-pr-comment`](.github/workflows/fork-pr-comment.yml) | Comment on PRs opened from a fork, asking the author to join the eic organization and open the PR from a branch in the repository |
| [`list-open-prs`](.github/workflows/list-open-prs.yml) | Same as the [`list-open-prs`](list-open-prs/README.md) action, as a reusable workflow |

### `fork-pr-comment`

Call from a workflow triggered on `pull_request_target`, so that the token can
comment on PRs from forks. The caller must grant `pull-requests: write`. PRs
from branches in the repository itself are skipped. No PR code is checked out.

```yaml
name: Comment on fork pull requests

on:
  pull_request_target:
    types: [opened]

jobs:
  comment:
    permissions:
      pull-requests: write
    uses: eic/actions/.github/workflows/fork-pr-comment.yml@main
```

## Versioning

This repository does not publish tags. Refer to actions and workflows either
by `@main`, or by a commit SHA so that changes here are reviewed before they
run in your pipeline:

```yaml
- uses: eic/actions/get-artifacts-from-open-prs@<sha> # main as of YYYY-MM-DD
```
