# Shared workflows

Reusable workflows and actions for the repositories in this organization.

## Reusable workflows

| Workflow | What it does | Caller permissions |
| --- | --- | --- |
| `dco.yml` | Requires a `Signed-off-by` trailer from the author of every commit in a pull request. | `contents: read` |

Call it from a repository's `ci.yml`:

```yaml
jobs:
  dco:
    uses: ai-openshell-community/workflows/.github/workflows/dco.yml@main
```

The job is named `dco / DCO`, which is the check the `main` ruleset requires.

## Actions

| Action | What it does |
| --- | --- |
| `actions/dco` | The DCO check behind `dco.yml`. |

## Pinning

Callers use `@main`, and `dco.yml` calls its action at `@main`.
