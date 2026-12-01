---
title: "Sovereign Control Panel and policy"
description: "Use Sovereign Control Panel and Azure Policy initiatives to evaluate, enforce, and prove sovereignty posture in Azure."
lastVerified: 2026-12-01
sidebar:
  order: 5
---

Sovereign controls need evidence. Sovereign Control Panel helps teams discover and act on sovereignty posture, while Azure Policy initiatives audit or enforce resource configuration. Use both. Sovereign Control Panel gives posture visibility. Azure Policy gives control at management group, subscription, or resource group scope.

Sovereign Control Panel is in public preview. It is a global service hosted in Sweden, where view data and metadata are stored; the preview focuses on European regions ([Learn](https://learn.microsoft.com/azure/azure-sovereign-clouds/public/sovereign-control-panel)).

## Sovereign Control Panel

Sovereign Control Panel is a unified Azure portal experience for viewing, managing, and evaluating sovereignty posture across tenant resources. Microsoft describes it as the integration point for sovereignty in the public cloud and organizes it around Discover, Control, and Act ([Learn](https://learn.microsoft.com/azure/azure-sovereign-clouds/public/sovereign-control-panel)).

| SCP function | What it does | Design use |
|---|---|---|
| Discover | Assesses selected subscriptions or management groups for residency, encryption, network, and continuity posture | Establish the starting state and prepare evidence |
| Control | Selects controls for assessment using non-enforcing policy assignments | Define what the view evaluates, not what deployments must enforce |
| Act | Offers preview remediation for eligible primary-resource data residency findings | Review each supported change before applying it |

Selecting controls doesn't enforce resource configuration. Reports aren't real-time, and linked data copies are assessment-only. Existing view scope and controls can't be edited; create a replacement view ([Learn](https://learn.microsoft.com/azure/azure-sovereign-clouds/public/sovereign-control-panel)).

Continuity assessment doesn't move resources, configure disaster recovery, or prove workload recovery. The preview doesn't report RTO, RPO, or outage duration. Keep recovery design and testing separate ([Learn](https://learn.microsoft.com/azure/azure-sovereign-clouds/public/sovereign-control-panel)).

## Azure Policy sovereignty initiatives

Azure Policy has two sovereignty-related surfaces that are easy to confuse.

The first surface is the Regulatory Compliance category. It includes:

| Initiative | Policies | Version | Use |
|---|---:|---:|---|
| Sovereignty Baseline - Global Policies | 5 | 1.2.0 | Denies creation of resources outside approved regions |
| Sovereignty Baseline - Confidential Policies | 22 | 1.2.0 | Denies resources outside approved regions, resources not backed by Azure Confidential Computing, and data storage resources that do not use customer-managed keys |

These initiatives still use the older "Microsoft Cloud for Sovereignty" wording in their descriptions on the built-in initiatives page, but the current portfolio name is Microsoft Sovereign Cloud. Keep the official initiative names unchanged.

The second surface is the newer Sovereignty category. It contains granular preview initiatives ([Learn](https://learn.microsoft.com/azure/governance/policy/samples/built-in-initiatives)):

| Preview initiative | Main control |
|---|---|
| [Preview]: Enforce Data Residency across Azure Services | Level 1 data residency |
| [Preview]: Enforce Encryption-at-Rest with Customer Managed Keys (CMK) across Azure Services | Level 2 encryption at rest with CMK |
| [Preview]: Enforce Encryption-at-Rest with Customer Managed Keys (CMK) with Azure Key Vault Managed HSM Keys across Azure Services | Level 2 encryption at rest with Managed HSM |
| [Preview]: Enforce Encryption-in-Transit across Azure Services - HTTPS | Level 2 HTTPS enforcement |
| [Preview]: Enforce Encryption-in-Transit across Azure Services - TLS Version | Level 2 TLS version enforcement |
| [Preview]: Enforce Encryption-in-Use across Azure Services | Level 3 encryption in use through confidential compute-backed services and SKUs |
| [Preview]: Private Endpoint configured across Azure Services | Private endpoint audit |
| [Preview]: Restrict Public Network Access across Azure Services | Public network exposure reduction |

There is no built-in initiative named "Sovereignty Confidential Computing". Use the exact names above when you write designs or policy assignments.

## How SCP and Azure Policy work together

Azure Policy can deny, audit, deploy, or remediate configuration. SCP turns sovereignty posture into a review workflow. A design should state which tool owns each outcome:

| Outcome | Use Azure Policy | Use SCP |
|---|---|---|
| Prevent non-approved regions | Assign deny policy at management group or subscription scope | Show residency posture and drift |
| Require CMK or Managed HSM where supported | Assign audit or deny policy after service validation | Show key-control posture across resources |
| Require confidential compute SKUs | Assign preview encryption-in-use initiatives where the SKU set fits the workload | Show Level 3 posture and remediation priority |
| Review exceptions | Use exemptions with expiration and justification | Show risk, owner, and remediation state |
| Prepare audit evidence | Export compliance state and assignment metadata | Use timestamped SCP posture reports within preview coverage |

Use policy progressively. Start in audit mode when the initiative is preview, service coverage is incomplete, or the resource estate has unknown exceptions. Move to deny after you validate false positives, remediation paths, and emergency change handling.

## Link to the landing zone

Sovereign Landing Zone applies policy-as-code and management group structure for sovereign workloads. The Level 300 [Sovereign Landing Zone module](/level-300/module-02-sovereign-landing-zone/) covers its architecture, its policy initiatives, and how to deploy it.

## Implementation checklist

- Define the control target. Use Level 1, Level 2, and Level 3 requirements from the workload classification.
- Choose the right initiative family. Use Regulatory Compliance baseline initiatives for the current baseline names and versions. Use the Sovereignty category preview initiatives for granular controls when preview status is acceptable.
- Assign at the right scope. Management group scope is common for shared sovereignty controls. Subscription or resource group scope may be better for exceptions or phased rollout.
- Decide audit or deny. Deny can block deployments. Use audit first if service behavior or exceptions are not yet understood.
- Add exemptions with expiration. Every exception needs owner, justification, review date, and compensating control.
- Use SCP for assessment evidence. Record the view scope, selected controls, report time, and preview limitations.
- Keep names exact. Do not invent initiatives or rename official built-ins.

## Sources

- [Sovereign Control Panel (SCP)](https://learn.microsoft.com/azure/azure-sovereign-clouds/public/sovereign-control-panel)
- [Azure Policy built-in initiative definitions](https://learn.microsoft.com/azure/governance/policy/samples/built-in-initiatives)
- [Controls and principles in Sovereign Public Cloud](https://learn.microsoft.com/azure/azure-sovereign-clouds/public/overview-controls-principles)
- [Sovereign Landing Zone](https://learn.microsoft.com/azure/azure-sovereign-clouds/public/overview-sovereign-landing-zone)
