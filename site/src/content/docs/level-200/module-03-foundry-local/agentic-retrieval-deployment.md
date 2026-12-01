---
title: "Agentic Retrieval deployment"
description: "Plan Agentic Retrieval deployment modes, GPUs, model endpoints, NetworkPolicy, ingress, and disconnected support."
lastVerified: 2026-12-01
sidebar:
  order: 3
---

Agents and Tools with Foundry Local is an Azure Arc-enabled Kubernetes extension on Azure Local. Agentic Retrieval is its retrieval component. The platform became generally available in November 2026, while Agent Service, managed knowledge-base connections, SQL knowledge sources, and disconnected operations remain in preview ([release notes](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/whats-new#november-2026), [overview](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/overview)).

## What the extension installs

The extension type remains `microsoft.arc.rag`. Core Agent Service workloads always deploy. Set `indexedSourcesEnabled` to choose whether to install local ingestion and retrieval workloads ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/deploy-overview)).

The core includes agent management, execution, knowledge-base execution, knowledge sources, and the local chat UI. Optional indexed-source workloads include ingestion, collections, Indexed Sources MCP, embedding models, Docling, Milvus, and PostgreSQL ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/deploy-overview)).

| Component | Runs in | Purpose |
| --- | --- | --- |
| Agent Service | Core | Versioned agents, Responses, Conversations, and SSE streaming. |
| Knowledge Bases API | Core | Manages knowledge bases and links sources. |
| Indexed Sources MCP | Indexed-source stack | Exposes six built-in search tools over Model Context Protocol. |
| Ingestion API | Knowledge layer | Parses, chunks, embeds, and indexes source files. |
| Collections API | Knowledge layer | Manages vector data collections and collection lifecycle. |
| Milvus and PostgreSQL | Knowledge layer | Store vectors, metadata, and collection state. |
| Local chat experience | Core | Provides the authenticated browser chat app. |

## Deployment modes

Current releases replace `layerSelection` with `indexedSourcesEnabled`. The CLI defaults it to `true`; the portal template defaults it to `false` ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/deploy-overview#key-configuration-options)).

| Setting | What it deploys | Embedding GPU need | Use when |
| --- | --- | --- | --- |
| `true`, CPU processing | Core and local indexed-source stack | 0 | You need local text ingestion and retrieval without embedding GPUs. |
| `true`, GPU processing | Core and local indexed-source stack | 2 | You need GPU-accelerated text and image processing. |
| `false` | Core Agent Service and chat | 0 | You use remote sources or tools without local indexing. |

Agents use model connections at `/connections`, configured after deployment. Deployment-time `byom.*` settings are required only with indexed sources for deprecated developer-portal classic chat. Set `foundryClientId` whenever indexed sources or agents use Foundry Local managed identity on the cluster. Models aren't bundled; GPT-OSS-20B through Foundry Local is the recommended local endpoint ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/requirements#language-model-requirement)).

## Language model endpoint

Agent Service sends generation requests to a separately hosted model. Microsoft recommends GPT-OSS-20B through Foundry Local on the same AKS Arc cluster. Install and validate that model first, then configure the agent's model connection after extension deployment. Deployment-time model settings apply to classic chat with indexed sources, not every agent deployment ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/requirements#language-model-requirement)).

For GPT-OSS-20B via Foundry Local, the model host needs its own GPU separate from the Agentic Retrieval embedding GPUs. The documented minimum is one NVIDIA GPU with at least 24 GB VRAM, 8 or more vCPUs, 32 GB RAM, and at least 50 GB storage. The recommended production baseline is one NVIDIA GPU with at least 48 GB VRAM, 16 or more vCPUs, 64 GB RAM, and 50 to 100 GB storage per replica ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/requirements#hardware-requirements-gpt-oss-20b-via-foundry-local)).

Microsoft's July 2026 release notes recommend a 32K token context window for the Foundry Local model used with Agentic Retrieval ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/release-notes#july-2026)). Use a smaller context only after testing the actual retrieval and tool-use flows.

## Cluster capacity

Agentic Retrieval is validated on Azure Local. The requirements page lists Azure Local 2504 as the minimum Azure Local version for connected deployments ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/requirements#minimum-software-requirements)).

The minimum worker guidance is three `Standard_D8s_v3` CPU workers, totaling at least 24 vCPU and 96 GB RAM, whether indexing is enabled or not. GPU indexing adds two GPU workers; CPU indexing adds no embedding GPUs. Budget model-serving capacity separately ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/requirements#minimum-cluster-node-capacity)).

| Capacity item | Indexing enabled | Indexing disabled |
| --- | --- | --- |
| CPU workers | 3 or more | 3 or more |
| Embedding GPU workers | 2 in GPU mode; 0 in CPU mode | 0 |
| Agent model connection | Required for agent execution | Required for agent execution |
| NFS data source | Optional; only needed for NFS ingestion | Not required |
| Entra app registration | Required | Required |

In GPU processing mode, GPU 1 runs BGE-M3 text embeddings and GPU 2 runs CLIP ViT-L/14 image embeddings. Docling runs on CPU. CPU processing mode doesn't require embedding GPUs ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/requirements#language-model-requirement)).

## NetworkPolicy and ingress

July 2026 release notes require a CNI that enforces Kubernetes NetworkPolicy. Microsoft recommends Calico, and the installer checks for this prerequisite ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/release-notes#july-2026)). Do not treat NetworkPolicy as optional hardening. It is part of the platform requirement.

The extension uses Envoy Gateway by default. Customer-managed ingress is supported with `networking.mode=none` and `networking.envoy.enabled=false` ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/deploy-overview#key-configuration-options)). Plan a routable static IP for MetalLB, DNS, and a trusted production TLS certificate. Don't use the generated self-signed certificate in production ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/requirements#azure-resources)).

## Deployment workflow

A reliable rollout starts with the model endpoint and storage, not the chat UI.

1. Prepare Azure Local, AKS Arc, networking, DNS, certificates, and CNI. Add GPU workers when the chosen indexing or model-serving configuration needs them.
2. Deploy Foundry Local and validate the model endpoint if you use the recommended local model path.
3. Create the Entra app registration and assign users and groups.
4. Deploy the extension with `indexedSourcesEnabled` and the required endpoint settings.
5. Assign Reader to the extension identity at extension scope, assign caller roles, and validate health and endpoint reachability.
6. Configure collections and data sources if indexing is enabled, then test ingestion and retrieval.
7. Create model connections and versioned agents, then add knowledge bases or MCP tools.
8. Monitor and evaluate the deployment.

API access and model access need separate grants. In connected deployments, callers need Cognitive Services Contributor for changes, or Cognitive Services OpenAI User plus Reader to run and list agents. Responses and Conversations have no app-role fallback. The extension identity needs Reader at its own extension scope; without it those APIs return `503`. Configure the separate Foundry Local inference grants when using managed identity ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/deploy-overview#required-roles-for-api-access)).

## Disconnected support

Agentic Retrieval supports disconnected deployment on Azure Local in preview ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/disconnected-operations/overview-disconnected)). Disconnected deployment uses the same Arc-enabled Kubernetes extension model, but you import an expansion pack into Azure Local Disconnected Operations before installation. The expansion pack registers the extension type locally, imports container images into the `edgeartifacts` registry, and publishes model artifacts to the registry.

Disconnected deployments still need a reachable OpenAI-compatible language model endpoint. The recommended option is Foundry Local on Azure Local on the same disconnected cluster. NetworkPolicy still applies, and the extension uses MetalLB with an ingress IP that you provide at install time ([Learn](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/disconnected-operations/overview-disconnected)).

:::note[Plan disconnected identity early]
End-user sign-in in disconnected deployments does not use public Entra ID endpoints. You create the Entra application registration on the disconnected stamp with the disconnected Microsoft Graph endpoint.
:::

## Sources

- [What's new in Agents and Tools with Foundry Local](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/whats-new)
- [What is Agentic Retrieval in Agents and Tools with Foundry Local?](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/overview)
- [What you need for Agentic Retrieval in Foundry Local](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/requirements)
- [Deployment overview for Agentic Retrieval in Foundry Local](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/deploy-overview)
- [Release notes for Agentic Retrieval in Foundry Local](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/release-notes)
- [Disconnected operations for Agentic Retrieval in Foundry Local](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/disconnected-operations/overview-disconnected)
