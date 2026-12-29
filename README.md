[![Release main](https://github.com/faysaadi/github-workflows/actions/workflows/release.yml/badge.svg)](https://github.com/faysaadi/github-workflows/actions/workflows/release.yml)

# github-workflows

Reusable GitHub Actions workflows.

## Terraform on Azure

| Workflow                 | Does                                                                         |
|--------------------------|------------------------------------------------------------------------------|
| `terraform-validate.yml` | Checks the code: `fmt`, `validate`, TFLint and Checkov. Needs no Azure login |
| `terraform-plan.yml`     | Shows the plan in the job log, and in a pull request comment if you want     |
| `terraform-deploy.yml`   | Plans and applies                                                            |

`terraform-plan.yml` and `terraform-deploy.yml` need `contents: read` and `id-token: write` from the caller. See
`azure-terraform-shared` for a complete example.

With `comment: true`, `terraform-plan.yml` posts the plan on the pull request and updates that comment on every push. It
then also needs `pull-requests: write`. The subscription, tenant and client IDs are removed first, but anyone who can
see
the repository can read the rest.

Checkov only reports by default, in the summary of the run. Many of its rules ask for paid features that a prototype
doesn't need. Pass `checkov_blocks: true` to make it fail instead. To skip a rule for one resource, put a comment with
the reason inside it:

```hcl
#checkov:skip=CKV_AZURE_206:The state doesn't need to survive a regional outage
```

### What the calling repository needs

- With more than one environment: `envs/<environment>.tfvars` and `envs/<environment>.backend.hcl` for each, next to the
  Terraform code. Without an `envs/` folder, the defaults in the code are used
- A committed `.terraform.lock.hcl`
- An entry in `all_projects` in `azure-terraform-bootstrap`
- A GitHub environment `<environment>`, limited to `main`
- These secrets:

| Secret                                     | Where                                                           |
|--------------------------------------------|-----------------------------------------------------------------|
| `AZURE_CLIENT_ID` (plan login)             | Repository                                                      |
| `AZURE_CLIENT_ID` (deploy login)           | `<environment>` environment, where it replaces the repository's |
| `AZURE_SUBSCRIPTION_ID`, `AZURE_TENANT_ID` | Repository                                                      |

## Linting workflows

`actionlint.yml` checks the workflows of the repository that calls it. It has no inputs and needs no secrets.

## Releasing any repository

`github-release.yml` tags the next version and creates a GitHub release with a list of changes. For example, in a
repository
with a Terraform module:

```yaml
name: Release

on:
  push:
    branches: [ main ]

permissions: { }

jobs:
  release:
    permissions:
      contents: write
    uses: faysaadi/github-workflows/.github/workflows/github-release.yml@v1.0.2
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

This repository uses `github-release.yml` too, whenever a reusable workflow changes. Callers pin a tag, so they only get
the
change when you update the version in their workflows. Tag a new major version yourself if callers have to adapt, for
example to a new required secret.

Protect `v*` tags with a ruleset that blocks updating and deleting them, but not creating them. These workflows run with
every caller's Azure access.

This repository must stay public for as long as any public repository uses it.
