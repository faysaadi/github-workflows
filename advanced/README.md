# Advanced version

A fuller version of the Terraform workflows, kept here for later. GitHub only runs files in `.github/workflows`, so
nothing in this folder is active.

What it adds to the simple version:

- **Approval:** a deployment waits until you approve it, then applies exactly the plan you saw
- **Encrypted plan file:** `TF_PLAN_PASSPHRASE` protects it between the plan and apply jobs
- **Plan as a pull request comment**, with the subscription and tenant IDs removed
- **Nightly drift check** that opens an issue when Azure no longer matches the code
- **tflint**

To switch to it:

1. Move `reusable/*.yml` to `.github/workflows/`, replacing the simple versions, and tag a new release.
2. In each repository that uses them, replace its workflows with `callers/*.yml` and update the tag. In
   `azure-terraform-bootstrap`, also add `working_directory: bootstrap` under each `with:`.
3. Plans run in their own GitHub environment here, so that each environment can have its own IDs:
   - In `azure-terraform-bootstrap`, change the end of the plan login's subject from `pull_request` to
     `environment:<environment>-plan`, in `modules/github_actions_oidc/main.tf`. Apply `foundation/`, then deploy.
   - In each repository, create a `prod-plan` environment without any rules, with the plan login's ID in it as
     `AZURE_PLAN_CLIENT_ID`. Add the deploy login's ID to `prod` as `AZURE_DEPLOY_CLIENT_ID`.
4. In each of those repositories, add the `TF_PLAN_PASSPHRASE` secret (`openssl rand -base64 32`), and add yourself as
   required reviewer to the `prod` environment.
