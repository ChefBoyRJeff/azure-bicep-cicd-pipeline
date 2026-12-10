# Interview guide

How I talk about this project in an interview. Everything happened in my own lab subscription while I studied for AZ-104, so I call it hands-on lab work, not production experience. The proof is in [`evidence/`](evidence/) and the [root cause reports](rca/).

## The 30-second version
I built a CI/CD pipeline for Bicep so infrastructure changes go through review instead of the portal. Every pull request is linted, tested and previewed with what-if against dev and prod. A merge deploys dev, and prod waits for approval. After every deploy, what-if runs again to prove nothing is left to change. There are no stored secrets: GitHub signs in to Azure with OIDC, and the pull request identity provably can't deploy. The pipeline caught two real problems while I built it, and a controlled test showed where its checks stop.

## 3-5 minute walkthrough
Problem (30 s). In my monitoring project, I deleted an NSG rule in the portal to simulate a human error, and the alert I'd built for exactly that case didn't fire. Detection is a backstop. The stronger control is that nobody changes infrastructure by hand: every change goes through a pull request, gets validated and previewed, and is deployed by a pipeline.

What I built (75 s).
- On every pull request: lint with rules raised to errors, typed parameters, a subnet layout test, and what-if against dev and prod, so a reviewer sees what would change in Azure, not just the diff.
- On merge: dev deploys automatically, and prod waits for a person to approve. After each deployment, the pipeline runs what-if again and fails if anything still differs. That's my idempotency check.
- Sign-in uses OIDC. There are no client secrets anywhere, and I verified zero on all three app registrations.
- Three identities. The pull request identity has a custom role that can read and run what-if but can't write, and a guardrail job on every PR proves it by attempting a real deployment that Azure must refuse. Dev's identity can only touch dev, and prod's only prod.

What went wrong (90 s). Two real failures, both caught by the pipeline:
1. The first run couldn't sign in: `AADSTS700213`. The log showed the subject GitHub sent had numeric IDs in it. GitHub moved new repositories to immutable OIDC subjects in July 2026, and my credentials used the old name-based format from documentation examples. I fixed the setup script to build the new format and remove stale credentials.
2. The first deployment succeeded, but my idempotency check failed it. What-if reported a property Azure sets by default that my code didn't declare. I declared it rather than filtering it out, and prod never deployed until it was fixed.

Then a controlled test: a copy-paste error gave two subnets overlapping ranges. It passed lint, type checks and what-if, and failed at deployment with `NetcfgSubnetRangesOverlap`. Azure rejected the whole update, so dev was unchanged and prod never started. I recovered with a revert PR and added a pre-merge test that would have caught it.

Close (15 s). Every check has a blind spot. What-if couldn't see the overlap, so I wrote down where each control stops and added a test for the gap I found.

## 10-minute deep dive (pick by audience)
| Minutes | Topic | Show |
|---|---|---|
| 0-2 | Architecture: PR checks, ruleset, dev, approval, prod | README diagram |
| 2-4 | OIDC: issuer, audience, subject; why three identities; the custom role | [`identity/bicep-whatif-reader.role.json`](../identity/bicep-whatif-reader.role.json), `m1-06` |
| 4-6 | RCA-001: reading the subject from the log, the immutable format, reconciling credentials | [RCA-001](rca/rca-001-oidc-subject-mismatch.md) |
| 6-7 | The idempotency check and RCA-002 | `action.yml` step 4, [RCA-002](rca/rca-002-deploy-not-idempotent.md) |
| 7-9 | The overlap test: what passed, what failed, atomic rejection, revert, prevention | [RCA-003](rca/rca-003-deploy-failure-after-passing-checks.md), `m4b-02`, `m4-03` |
| 9-10 | What I'd change for production | README limitations |

Live demo, if the repository is on screen: open a PR that changes an NSG rule's port and show the what-if summary on the PR's checks, then show the ruleset rejecting a direct push to `main`.

## Problems worth telling (situation, action, result)
| Story | What happened | What I did | Result |
|---|---|---|---|
| Sign-in failed on the first run | Three Azure jobs failed in about 10 seconds with `AADSTS700213`; the job without Azure access passed | Read the subject in the `azure/login` output and checked GitHub's and Microsoft's docs | Immutable subjects for repositories created after 07-15-2026; the setup script builds them and removes stale credentials ([RCA-001](rca/rca-001-oidc-subject-mismatch.md)) |
| A deploy that succeeded and still failed | The idempotency check found `- privateEndpointVNetPolicies` after a successful deploy | Recognized a provider default missing from the code | Declared the value; no filter or exception; prod waited until it was fixed ([RCA-002](rca/rca-002-deploy-not-idempotent.md)) |
| Passed every check, failed at deploy | Overlapping subnets passed lint, types and what-if | Read the deployment operations; recovered with a revert PR | A CIDR test in the required Lint check; dev unchanged, prod skipped ([RCA-003](rca/rca-003-deploy-failure-after-passing-checks.md)) |
| A negative test that failed for the wrong reason | My overlap test hit a type error | Found that PowerShell `-replace` is case-insensitive and had changed `destinationAddressPrefix` too | Redid it with `-creplace` and read the failure text ([RCA-003](rca/rca-003-deploy-failure-after-passing-checks.md)) |
| A file the repository never had | The setup script reads a role file that was never committed | Traced it to `.gitignore` ignoring `*.json`; my copy was lost with a failed drive | Rebuilt it from the live role on 12-10-2026 and added a `.gitignore` exception ([check](evidence/check-2026-12-10.txt)) |

## Questions I expect
**Q: Why OIDC instead of a service principal secret?**
A secret is a long-lived credential: it can leak through a log, a commit, or a laptop, and it has to be rotated. With OIDC, GitHub issues a short-lived signed token per job, and Entra ID only accepts it for an exact subject: this repository plus this trigger. There's nothing stored to steal. I verified zero secrets and zero certificates on all three app registrations.

**Q: Why three identities and not one?**
So a compromise or mistake at one stage can't reach the next. The pull request identity can read and run what-if, but it can't write; that's enforced by a custom role and proven on every PR by the guardrail job. Dev's identity has Contributor on dev's resource group only, prod's on prod's only. No identity has anything at subscription scope.

**Q: Why a custom role? Isn't Reader enough for what-if?**
No. Microsoft documents that what-if needs the same permissions as a deployment. What-if has a validation level, `ProviderNoRbac`, that checks only read access. So I made a role with read plus the two deployment actions `whatIf` and `validate`, and confirmed it works in the pipeline. It's the narrowest role I found that runs what-if.

**Q: What's the guardrail, and why test a refusal?**
It's a negative test that runs on every PR: the PR identity tries a real deployment, and the check passes only if Azure refuses it, specifically for `deployments/write`. If someone later widens that role, the pipeline catches it. I also learned that the refusal comes during preflight as `InvalidTemplateDeployment`, not as `AuthorizationFailed`, so my first version of the check misread it. Now it checks for the specific missing permission.

**Q: Walk me through `AADSTS700213`.**
All three Azure jobs failed in about ten seconds while the job without Azure access passed, which pointed at sign-in. The secrets were there. The `azure/login` step prints the token's issuer, subject, and audience; the subject had my account ID and the repo ID in it. I confirmed in Microsoft's and GitHub's docs that repos created after July 2026 use this immutable format. I changed the setup script to build it and to remove credentials whose subject doesn't match. Then one more failure: one job still failed while the others passed, which was replication delay on the new credential; a re-run fixed it.

**Q: What does your idempotency check do, and what did it catch?**
After deploying, it runs what-if again with the same code. If anything other than "no change" remains, the job fails, and prod doesn't run. On the first deployment it caught `privateEndpointVNetPolicies`, a default Azure adds to the VNet. What-if saw "Azure has it, my code doesn't" and would have reported it on every run. I declared the value instead of adding an exception, so the code describes exactly what Azure stores.

**Q: What-if passed, so why did the overlap fail?**
What-if predicts the change and runs some provider validation, but the network provider only checks subnet overlap when it actually applies the update. The overlap was visible in the what-if output, so a careful reviewer might have caught it, but nothing automated did. Azure rejected the whole VNet update, so nothing changed. I reverted through a PR and added a test that checks the CIDR math before merge, with no Azure access.

**Q: How do you roll back?**
Revert through a pull request: GitHub's revert button, then the same checks and the same deploy path. I don't allow direct pushes to `main`, even for fixes; the ruleset has no bypass. In this lab, the failed deployment changed nothing, so the revert just restored `main`. For a change that had partly applied, I'd rely on the same principle: the code in `main` is the desired state, and redeploying it converges Azure back.

**Q: How do you stop people from changing things in the portal?**
This pipeline doesn't prevent it by itself; it makes the pipeline the normal path. In production I'd remove write access from people (RBAC), keep only the pipeline identities as writers, and add a nightly what-if job that reports drift. That last one is in my improvements list, and it would have caught my Project 2 incident.

**Q: What would you change for production?**
Separate subscriptions for dev and prod; a second person as the prod approver with self-review prevented; actions pinned to commit SHAs; what-if posted as a PR comment; scheduled drift detection; and more pre-merge tests for NSG rules.

**Q: What does it cost?**
Nothing. VNets, NSGs, and route tables are free; app registrations and roles are free; Actions minutes are free on a public repo. I checked the VNet pricing statement on Microsoft Learn before deploying.

## Practice (answer out loud, without notes)
1. Someone forks the repository and opens a PR. What happens at the Azure login step, and why?
2. A prod approval appears for a change that only touched the README. Why did that happen in this project, and how did you fix it?
3. A new subnet is added to `prod.bicepparam` only. Which checks run, and which would catch a mistake in it?
4. The guardrail starts failing with "The plan identity deployed successfully". What does that mean, and what do you check first?
5. What's the difference between a failed required check and a skipped one in a GitHub ruleset? Why does it matter in your workflow?
6. How would you add a storage account to this pipeline without giving the PR identity more permissions?
7. Explain `needs: dev` to a non-technical manager in one sentence.

### Model answers
Check your own answers against these. Don't memorize them; an answer recited word for word sounds rehearsed.

**1. A PR from a fork.** Workflows triggered by pull requests from forks don't receive the repository's secrets, and their token permissions are read-only, so the job can't get the client ID or an OIDC token, and the Azure login fails. That's the intended result: outside contributors can't sign in as my identities. Even with a token, the subject would have to match the plan identity's federated credential exactly.

**2. A prod approval for a README change.** The deploy workflow originally ran on every push to `main`, so docs and evidence merges triggered a full deployment and a prod approval with nothing to approve. I found that in M4 and added a `paths` filter, so `deploy.yml` only runs for changes to `infra/`, `bicepconfig.json` or the deploy workflow and action. The PR checks still run on every PR.

**3. A new subnet in prod only.** All four required checks run. Lint and build runs the subnet layout test on both parameter files, so an overlap or a subnet outside the VNet is caught before merge, with no Azure access. What-if (prod) shows the new subnet for the reviewer. What isn't tested is anything else about the subnet's NSG rules beyond their types.

**4. The guardrail reports a successful deployment.** The plan identity managed to deploy, so it has more access than the custom role gives it. I'd check its role assignments on both resource groups and the role's definition for anything beyond `*/read`, `whatIf` and `validate`, then look at what that deployment changed in dev. The check fails the PR on purpose, so nothing merges until it's fixed.

**5. Failed vs. skipped required checks.** A failed required check blocks the merge, but a skipped one counts as passed in a ruleset. In my workflow, what-if and the guardrail need Lint, so if Lint failed and they were skipped, they could look green. That's why Lint itself is a required check. A skipped matrix job is never expanded, so its required checks stay "expected" and block, which fails closed.

**6. Adding a storage account.** Add it as a module in `infra/` and run it through the same PR. The plan identity's role is generic (`*/read` plus what-if and validate on the two resource groups), so what-if covers a storage account with no new permissions, and the deploy identities already have Contributor on their own group. The guardrail still proves the plan identity can't write.

**7. `needs: dev` in one sentence.** Prod only deploys after the same change has deployed successfully to dev, and if dev fails, prod doesn't start.

## Honest limits
- It's a lab: one person wrote, merged and approved everything.
- Dev and prod are in the same subscription.
- The teardown commands are written but haven't been run.
- The workload is network-only and deliberately small.
- The custom role file wasn't committed until 12-10-2026, so a from-scratch setup would have failed before then.

## AZ-104 objectives this covers
| Area | Where | AZ-104 domain |
|---|---|---|
| App registrations, service principals, federated credentials | `scripts/Initialize-PipelineIdentity.ps1`, [RCA-001](rca/rca-001-oidc-subject-mismatch.md) | Manage Azure identities and governance |
| Built-in and custom roles, scopes, interpreting a 403 | The What-If Reader role; resource-group-scoped Contributor; the guardrail | Manage Azure identities and governance |
| Bicep: modules, user-defined types, `.bicepparam`, what-if, deployment operations | `infra/`, [RCA-002](rca/rca-002-deploy-not-idempotent.md), [RCA-003](rca/rca-003-deploy-failure-after-passing-checks.md) | Deploy and manage Azure compute resources |
| VNets, subnets, NSGs, route tables | The workload; [RCA-003](rca/rca-003-deploy-failure-after-passing-checks.md) | Implement and manage virtual networking |
| Resource groups and deployment history | Per-environment groups; nested deployment diagnosis | Manage Azure identities and governance |

CI/CD itself isn't an AZ-104 objective. It's here because Azure administrator and cloud engineer roles increasingly expect it.
