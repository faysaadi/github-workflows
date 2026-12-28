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

## Releasing

Callers pin a tag, so a change here only reaches them when they move to a new one:

```sh
git tag v1.0.0 && git push origin v1.0.0
```

Protect `v*` tags with a ruleset. These workflows run with every caller's Azure access.

This repository must stay public for as long as any public repository uses it.
