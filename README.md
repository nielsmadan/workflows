# workflows

Shared GitHub Actions workflows for my repos.

## Dependabot auto-merge

Merges Dependabot's patch and minor updates once the required checks pass. An update that changes `.github/workflows/` always waits for a manual review. It approves and merges as quantumcraftbot through the `QUANTUMCRAFTBOT_TOKEN` Dependabot secret, and refuses to run on a branch without a required CI check.

Call it from `.github/workflows/dependabot-auto-merge.yml`, pinned to a full commit SHA of this repo:

```yaml
name: Dependabot auto-merge
on:
  pull_request_target:
    types: [opened, reopened, synchronize]
permissions:
  contents: write
  pull-requests: write
jobs:
  auto-merge:
    uses: nielsmadan/workflows/.github/workflows/dependabot-auto-merge.yml@<commit>
    secrets: inherit
```

If the calling repo has a `.github/workflows/actions.lock`, run `gh actions-lock` there after adding the caller. The caller's lockfile lists the workflow with no actions, since this repo's own `actions.lock` covers the actions the shared workflow uses.
