# Setup and teardown

[Back to the README](../../README.md)

How to build the pipeline from scratch in your own subscription and GitHub repository, how to check a change locally, and how to remove everything.

## Set it up from scratch

Prerequisites: an Azure subscription where you hold Owner (or User Access Administrator, to create the custom role and role assignments), Azure CLI 2.76+ with Bicep, PowerShell 7, Git, and a GitHub repository.

1. Azure and Entra ID setup. Edit the defaults at the top of `scripts/Initialize-PipelineIdentity.ps1` (`-Repo`, `-OwnerId`, `-RepoId`; the IDs are shown in the `azure/login` log of any run as the *subject claim*). Then run each step and read its output:
   ```powershell
   .\scripts\Initialize-PipelineIdentity.ps1 -Step 1 -OutFile setup-1.txt   # resource groups
   # ... steps 2–5: custom role, app registrations, federated credentials, role assignments
   .\scripts\Initialize-PipelineIdentity.ps1 -Step 6 -OutFile setup-6.txt   # verify (read-only)
   ```
   The script is idempotent: re-running creates nothing new (`m1-07`).
2. GitHub secrets. Repository secrets: `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `AZURE_CLIENT_ID_PLAN`. Copy each value with `... | Set-Clipboard` so it never appears on screen.
3. GitHub environments. `dev` and `prod`, each with deployment branches limited to `main`, admin bypass off, and an environment secret `AZURE_CLIENT_ID` (that environment's deploy identity). `prod` also gets required reviewers.
4. Ruleset on the default branch: require a pull request, require the 4 status checks (`Lint and build`, `What-if (dev)`, `What-if (prod)`, `Guardrail - plan identity cannot deploy`), block force pushes and deletions, empty bypass list. The checks can only be selected after they've run once.
5. Open a PR. After the checks pass and it merges, dev deploys and prod waits for approval.

## Validate locally before pushing

The same rules CI runs:

```powershell
az bicep lint --file infra\main.bicep
.\scripts\Test-SubnetLayout.ps1 -ParamFile infra\params\dev.bicepparam, infra\params\prod.bicepparam
az deployment group what-if -g rg-cicd-dev -f infra\main.bicep -p infra\params\dev.bicepparam
```

## Tear down

Nothing here costs money, so the environments are kept for demos. To remove everything, run these in order (a custom role can't be deleted while it's still assigned). This sequence hasn't been run yet, so check each step's output before the next.

```powershell
$sub  = az account show --query id -o tsv
$plan = az ad sp list --display-name gh-cicd-plan --query "[0].id" -o tsv

# 1. Remove the custom role's assignments, then the role (its assignable scopes are the two resource groups)
foreach ($rg in 'rg-cicd-dev', 'rg-cicd-prod') {
  az role assignment delete --assignee $plan --role "Bicep What-If Reader" --scope "/subscriptions/$sub/resourceGroups/$rg"
}
az role definition delete --name "Bicep What-If Reader" --scope "/subscriptions/$sub/resourceGroups/rg-cicd-dev"

# 2. Resources (also removes the Contributor assignments scoped to these groups)
az group delete -n rg-cicd-dev --yes
az group delete -n rg-cicd-prod --yes

# 3. Identities (also removes their service principals and federated credentials)
foreach ($name in 'gh-cicd-plan', 'gh-cicd-deploy-dev', 'gh-cicd-deploy-prod') {
  $appId = az ad app list --display-name $name --query "[0].appId" -o tsv
  if ($appId) { az ad app delete --id $appId }
}
```

Then, in GitHub, optionally delete the `dev` and `prod` environments and the repository secrets. Without the identities, the workflows fail harmlessly at sign-in.
