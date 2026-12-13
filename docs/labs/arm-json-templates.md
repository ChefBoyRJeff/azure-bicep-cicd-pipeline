# AZ-104 gap session: ARM JSON templates

[Back to the README](../../README.md)

12-11-2026 · Status: completed, verified, torn down 12-12-2026 · Resource group: `rg-az104-gaps` · Evidence: [`gaps-01-arm-json.txt`](../evidence/gaps-01-arm-json.txt)

## Why I did it

Everything in this pipeline is Bicep, but AZ-104 also expects you to read, change and deploy an ARM template in JSON. Bicep compiles to that JSON, so I knew the shape, but I had never edited one by hand, deployed it and watched what changed.

## What I did

Two hand-written templates in [`arm/`](../../arm/), outside `infra/` on purpose: the deploy workflow runs on changes under `infra/`, and these were never meant for the pipeline.

| File | Contents |
|---|---|
| `nsg-original.json` | One NSG, `nsg-arm-gaps`, with one rule: HTTPS from any source. Parameters for the name and location, one output |
| `nsg-modified.json` | Three changes: HTTPS only from a parameter range (default 10.60.0.0/24); a new `environment` parameter limited to `lab`, `dev`, `prod` and used in a tag; a new rule denying SSH. Adds a `ruleCount` output that reads the deployed NSG with `reference()` |

## Results

| Step | Result |
|---|---|
| Validate the original | Succeeded |
| Deploy the original | Rule 100 `Allow-HTTPS-In`, source `*`; no tags |
| What-if of the modified template | **Modify 1** (`nsg-arm-gaps`: the `securityRules` array changes, tags created), **Ignore 26**. The other 26 resources in the group weren't in the template, and the default incremental mode leaves those alone |
| Deploy the modified template | `ruleCount = 2`; rule 100 now from 10.60.0.0/24, rule 200 `Deny-SSH-In`; tags `costCenter`, `environment=lab`, `owner`, `project` |
| Deliberate failure: `environment=test` | Exit 1: `InvalidTemplate ... The value 'test' is not part of the allowed value(s): 'lab,dev,prod'`, pointing at line 23 of the template |
| NSG after the failure | **Unchanged** (same etag before and after) |

## What I took from it

- `allowedValues` is checked during template validation, before Azure touches anything. The etag comparison proves nothing was written, which is stronger than "the command failed".
- What-if's "Ignore" is the incremental mode working as designed. In complete mode the same 26 resources would have shown as Delete, which is why I'd never run complete mode against a shared resource group.
- The JSON is longer and noisier than the Bicep for the same NSG (`[parameters('...')]` everywhere), but the structure maps one to one: parameters, variables, resources, outputs. `az bicep decompile` goes the other way, which I used in the hub-spoke repo's Lab 2.

## Limitations

- One resource type, one resource group, incremental mode only. I didn't deploy in complete mode or use linked or nested templates.
- These files were deployed from my PC, not through the pipeline, and aren't linted by CI.
