# Azure Bicep CI/CD Pipeline

A GitHub Actions pipeline for Bicep that I built so infrastructure changes go through review instead of the portal. Every pull request gets lint, type checks, a subnet layout test and a what-if preview against dev and prod. A merge deploys to dev, and prod waits for my approval. After each deploy, what-if runs again to prove nothing is left to change. Sign-in uses OIDC, so the pipeline holds no secrets, and three identities keep previewing a change separate from making it. It's lab work in my own subscription, done while studying for AZ-104.

> **Status:** done (M0 to M5, 10-26-2026 to 10-30-2026). Both environments are still deployed because they cost nothing. A read-only check on 12-10-2026 found the last deploy (`deploy-7`) succeeded in dev and prod, all three identities still have 0 secrets, and both groups still have only their two intended role assignments, with no charges recorded in Cost Management ([check](docs/evidence/check-2026-12-10.txt)).

## Why I built it

In my [monitoring project](https://github.com/ChefBoyRJeff/azure-monitoring-incident-response), I deleted an NSG rule in the portal to simulate a human mistake, SSH broke, and the alert I'd built for that exact case didn't fire. Detection is a backstop. The stronger control is that nobody changes infrastructure by hand: every change is previewed before anyone approves it, deploys the same way every time (dev first, prod only after approval), and goes through identities that can only do their own step.

## Architecture

```mermaid
flowchart LR
  DEV["Developer<br/>branch + PR"] --> PR

  subgraph GH["GitHub (public repo)"]
    PR["Pull request"] --> V
    subgraph V["validate.yml: required checks"]
      L["Lint and build<br/>bicep lint · subnet layout test · build-params<br/>(no Azure access)"]
      W["What-if dev / prod"]
      G["Guardrail:<br/>PR identity must NOT deploy"]
      L --> W & G
    end
    RS["Ruleset protect-main<br/>PR required · 4 checks · no bypass"]
    V --> RS --> M["merge to main"]
    M --> D
    subgraph D["deploy.yml (infra changes only)"]
      DD["Deploy dev<br/>environment: dev"] --> DP["Deploy prod<br/>environment: prod<br/>required reviewer"]
    end
  end

  subgraph AZ["Azure subscription"]
    subgraph ENTRA["Microsoft Entra ID: 3 app registrations, 0 secrets"]
      I1["gh-cicd-plan<br/>trusts :pull_request"]
      I2["gh-cicd-deploy-dev<br/>trusts :environment:dev"]
      I3["gh-cicd-deploy-prod<br/>trusts :environment:prod"]
    end
    RGD["rg-cicd-dev<br/>VNet 10.40.0.0/16"]
    RGP["rg-cicd-prod<br/>VNet 10.41.0.0/16"]
  end

  W & G -. OIDC .-> I1
  DD -. OIDC .-> I2
  DP -. OIDC .-> I3
  I1 -- "Bicep What-If Reader<br/>(read + what-if + validate)" --> RGD & RGP
  I2 -- Contributor --> RGD
  I3 -- Contributor --> RGP
```

| Identity | Trusts (OIDC subject) | Role and scope | Can change resources? |
|---|---|---|---|
| `gh-cicd-plan` | `...:pull_request` | Custom Bicep What-If Reader on both resource groups | No, and the guardrail proves it on every PR |
| `gh-cicd-deploy-dev` | `...:environment:dev` | Contributor on `rg-cicd-dev` | Dev only |
| `gh-cicd-deploy-prod` | `...:environment:prod` | Contributor on `rg-cicd-prod` | Prod only, after approval |

The workload is deliberately small and free, because the subject is the pipeline: one VNet per environment (10.40.0.0/16 and 10.41.0.0/16) with an app and a data subnet, one NSG per subnet (HTTPS from the VNet to app, SQL 1433 from the app subnet to data, everything else from the VNet denied), and a route table that drops 10.99.0.0/16. The ranges don't overlap my other labs, so they could be peered later.

## Sign-in without secrets

A job asks GitHub for a short-lived signed token whose subject names this repository and the trigger, a pull request or an environment. Entra ID accepts it only if the issuer, audience and subject exactly match the identity's federated credential, then issues an Azure token that lasts about an hour. There's nothing stored to leak, and a fork, another repository or a different trigger gets refused. All three app registrations have 0 secrets and 0 certificates.

The first run couldn't sign in (`AADSTS700213`). The `azure/login` step prints the token's subject, and mine had numeric IDs in it: GitHub sends immutable subjects (`owner@id/repo@id`) for repositories created after 07-15-2026, and I'd used the older name-based format from documentation examples. The setup script now builds the immutable format and removes credentials that don't match. After the fix, one matrix job still failed while its siblings passed seconds later. New federated credentials take about a minute to replicate ([RCA-001](docs/rca/rca-001-oidc-subject-mismatch.md)).

## The read-only identity

Built-in Reader can't run what-if, because what-if needs the same permissions as a deployment by default. With `--validation-level ProviderNoRbac` it only needs read access, so my custom role is `*/read` plus `deployments/whatIf/action` and `deployments/validate/action`, assignable only at the two resource groups ([role file](identity/bicep-whatif-reader.role.json)).

A role that's supposed to be read-only isn't a control until it's tested. On every PR, the guardrail job has the plan identity try a real deployment, and the check passes only if Azure refuses it for `deployments/write`. My first version misread the refusal: it arrives during preflight as `InvalidTemplateDeployment`, not as `AuthorizationFailed`. The check now looks for the missing permission in either form.

## Controls and the evidence for each

| Control | How it works | Proven by |
|---|---|---|
| Lint as errors | `bicepconfig.json` raises 12 linter rules to error; user-defined types reject bad parameter shapes (for example NSG priority 5000) | `m0-01`; an unused parameter blocked a PR (`m4a-01`, `m4a-02`) |
| Subnet layout test | `scripts/Test-SubnetLayout.ps1`: subnets inside the VNet, no overlaps, no host bits, no Azure access | `m4-03` (passes on the real files, fails on the replayed overlap) |
| What-if on every PR | Read-only identity; output in the run summary | `m2-03`: "4 to create" per environment before anything existed |
| Guardrail | The PR identity attempts a real deployment; passes only if refused for `deployments/write` | `m2-03` and every PR since |
| Branch protection | Ruleset: PR required, 4 required checks, no force push, no bypass | `m2-04`: a direct push rejected with `GH013` |
| Environments | Per-environment secret and OIDC subject; `main` only; admin bypass off; prod requires approval | Run #2 (`m3-03`): prod waited for approval |
| Dev before prod | `deploy prod` needs `deploy dev` | Runs #1 and #3: dev failed, prod skipped |
| Idempotency check | After deploying, what-if runs again; anything except NoChange or Ignore fails the job | RCA-002; `m3-03`, `m4-04` pass |
| Root cause in the log | On a failed deploy, the failed nested operation is printed, redacted | Added after RCA-003 |
| No IDs in public logs | GitHub masks secrets; the workflow redacts every other GUID | Added after RCA-001, when an object ID leaked into a run log |

## Idempotency

The first deployment succeeded, and the idempotency check failed it anyway. What-if reported `- privateEndpointVNetPolicies`, a default Azure adds to the VNet that my code didn't declare, so every future run would have shown the same "change." I declared the value in Bicep instead of filtering it out, so the code says exactly what Azure stores, and prod didn't deploy until it was fixed ([RCA-002](docs/rca/rca-002-deploy-not-idempotent.md)).

## A change that passed every check

For a controlled test, I first proved the lint gate: an unused parameter blocked the PR. Then I made a copy-paste error that gave two subnets overlapping ranges. It passed lint, the type checks and what-if, and failed at deploy with `NetcfgSubnetRangesOverlap`. What-if doesn't catch subnet overlap, because the network provider only checks it on the real write. Azure rejected the whole VNet update, so dev was unchanged, and prod was skipped. I recovered with a revert PR and added the subnet layout test to the required Lint check ([RCA-003](docs/rca/rca-003-deploy-failure-after-passing-checks.md)).

The negative test taught me something too. My first attempt "failed" for the wrong reason: PowerShell `-replace` is case-insensitive and corrupted `destinationAddressPrefix` as well, so the test hit a type error instead of the overlap. I redid it with `-creplace` and read the failure text. And in GitHub rulesets, a skipped required check counts as passed, so the first job in a `needs` chain has to be required itself.

## ARM JSON (AZ-104 gap session)
Outside the pipeline, I wrote an NSG template in JSON, deployed it, then changed it by hand: a source range parameter, a new parameter with allowed values used in a tag, and a new rule. What-if showed one resource modified and 26 others in the group ignored (incremental mode). Deploying with a value outside the allowed list failed at validation, and the NSG's etag proved nothing had been written.

Details: [docs/labs/arm-json-templates.md](docs/labs/arm-json-templates.md).

## Cost and security

Cost Management shows no charges for either resource group from 10-01-2026 to 12-10-2026. VNets, NSGs and route tables have no charge, app registrations and roles are free, and Actions minutes are free on a public repository, so both environments can stay deployed for demos.

No pipeline identity has a subscription-scope role, the PR identity can't write, and dev's identity can't touch prod. Workflows triggered by pull requests from forks don't receive the repository's secrets, and their token permissions are read-only, so outside contributors can't sign in to Azure as these identities. The IDs are stored as GitHub secrets, and the workflow redacts every other GUID it prints. Actions are pinned to current major versions, and Bicep is pinned to v0.48.1 so CI matches my local results.

## Repository layout

| Path | Contents |
|---|---|
| `.github/workflows/validate.yml` | PR checks: lint, subnet test and build, then what-if for dev and prod, and the guardrail |
| `.github/workflows/deploy.yml` | On merges that change infrastructure: dev, then approval, then prod |
| `.github/actions/deploy-env/action.yml` | Shared deploy steps: what-if, deploy, verify, idempotency check |
| `bicepconfig.json` | Linter rules raised to error |
| `infra/` | `main.bicep`, `types.bicep` (user-defined types), `modules/vnet.bicep` and `nsg.bicep`, `params/dev.bicepparam` and `prod.bicepparam` |
| `identity/bicep-whatif-reader.role.json` | The custom role, with a `{subscriptionId}` placeholder |
| `scripts/` | `Initialize-PipelineIdentity.ps1` (idempotent setup) and `Test-SubnetLayout.ps1` (pre-merge CIDR check) |
| `arm/` | AZ-104 gap session: the original and modified ARM JSON templates. Outside `infra/` so they never trigger the deploy workflow |
| `docs/` | [Setup and teardown runbook](docs/runbooks/setup-and-teardown.md), [RCAs](docs/rca/), the original [plan](docs/plan.md), the [interview guide](docs/interview-guide.md), and [evidence](docs/evidence/) for every milestone |

## Limitations

- The role file wasn't in the repository until 12-10-2026. The `.gitignore` rule that keeps compiled templates out (`*.json`) also caught it, and my local copy was lost with a failed drive. I rebuilt it from the live role definition and added an exception for it.
- Dev and prod share one subscription. Production would use separate subscriptions or management groups, with Azure Policy.
- I write, merge and approve everything myself. Production would need a second approver and "prevent self-review" on the prod environment.
- There's no scheduled drift detection, so a portal change is only noticed at the next deploy. A nightly what-if against both environments would have caught my monitoring project's incident.
- What-if shows in the run summary, not as a PR comment, and Actions are pinned by major version rather than commit SHA.
- The pre-merge tests only cover subnet layout, not NSG rules.
- The teardown steps are written but haven't been run, because the environments are kept.

Everything runs in my own Azure subscription, and the workload holds no data.
