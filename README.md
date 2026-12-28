# github-workflows

Reusable GitHub Actions workflows.

## Terraform on Azure

| Workflow | Does |
|---|---|
| `terraform-pr.yml` | Checks the code and shows the plan in the job log |
| `terraform-deploy.yml` | Plans and applies, without approval |

Callers must grant `contents: read` and `id-token: write`. See `azure-terraform-shared` for a complete example.

A version with approval, encrypted plans, pull request comments and drift checks is in [advanced](advanced/README.md).

### What the calling repository needs

- `envs/<environment>.tfvars` and `envs/<environment>.backend.hcl`, next to the Terraform code
- A committed `.terraform.lock.hcl`
- An entry in `all_projects` in `azure-terraform-bootstrap`
- A GitHub environment `<environment>`, limited to `main`
- These secrets:

| Secret | Where |
|---|---|
| `AZURE_CLIENT_ID` (plan login) | Repository |
| `AZURE_CLIENT_ID` (deploy login) | `<environment>` environment, where it replaces the repository's |
| `AZURE_SUBSCRIPTION_ID`, `AZURE_TENANT_ID` | Repository |

## Releasing any repository

`release.yml` tags the next version and creates a GitHub release with a list of changes. For example, in a repository
with a Terraform module:

```yaml
name: Release

on:
  push:
    branches: [ main ]

permissions: {}

jobs:
  release:
    permissions:
      contents: write
    uses: faysaadi/github-workflows/.github/workflows/release.yml@v1.0.0
    with:
      paths: "*.tf" # optional, only release when these changed. Everything by default
```

- The first version is `v1.0.0`. After that, the last number goes up: `v1.0.0`, `v1.0.1`, and so on.
- For a bigger step, tag it yourself after merging. Automatic versions continue from there:
  ```sh
  git tag v2.0.0 && git push origin v2.0.0
  ```
- It needs no secrets.

## Releasing this repository

This repository uses `release.yml` too, whenever a reusable workflow changes. Callers pin a tag, so they only get the
change when you update the version in their workflows. Tag a new major version yourself if callers have to adapt, for
example to a new required secret.

Protect `v*` tags with a ruleset that blocks updating and deleting them, but not creating them. These workflows run with
every caller's Azure access.

This repository must stay public for as long as any public repository uses it.
