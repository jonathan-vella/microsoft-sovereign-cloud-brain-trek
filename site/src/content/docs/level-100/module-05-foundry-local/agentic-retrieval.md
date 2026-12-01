---
title: "Agentic Retrieval"
description: "Map the former Edge RAG concepts to Agentic Retrieval in Foundry Local, including collections, APIs, MCP, and model endpoints."
lastVerified: 2026-12-01
sidebar:
  order: 3
---

Agents and Tools with Foundry Local is the current name for the extension formerly called Edge RAG enabled by Azure Arc. Agentic Retrieval is its retrieval and grounding component. The platform became generally available in November 2026; Agent Service, managed knowledge-base connections, SQL knowledge sources, and disconnected operations remain in preview ([release notes](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/whats-new#november-2026), [overview](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/overview)).

Foundry Local on Azure Local is the recommended local model endpoint ([source](https://learn.microsoft.com/azure/azure-sovereign-clouds/private/foundry-local/overview)). The two extensions do different jobs. Foundry Local serves models. Agentic Retrieval ingests and retrieves content, while Agent Service runs agents that use model endpoints and tools.

## Concept map from Edge RAG to Agentic Retrieval

Use this table when you see older Edge RAG material in diagrams, presentations, or legal notes.

| Former Edge RAG concept | Current Foundry Local-family concept | What changed |
|---|---|---|
| Ingestion and local RAG pipeline | Local knowledge sources in Agentic Retrieval | The pipeline still parses, chunks, embeds, and indexes local data. The current docs organize it around knowledge sources and collections. |
| Vector store or semantic-search database | Collections | Collections map to Milvus vector collections and Postgres tables, and each collection has its own lifecycle and role-based access control. |
| Bundled local language model | Foundry Local on Azure Local endpoint or external Bring Your Own Model endpoint | Phi-3.5 and Mistral-7B are no longer bundled. All deployments now require a language model endpoint ([source](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/whats-new#june-2026)). |
| Azure Arc extension packaging | Azure Arc-enabled Kubernetes extension `microsoft.arc.rag` | The Arc extension model remains. |
| AKS on Azure Local runtime | Arc-enabled Kubernetes on Azure Local | The validated runtime remains Azure Local infrastructure with AKS enabled by Azure Arc. |
| Prompt and evaluation tooling | Agentic Retrieval evaluation and Foundry Local model evaluation | Evaluation is split across the retrieval and model-serving layers. |
| Prepackaged chat UI | Local chat UI | Sign-in is required. Connected deployments use Microsoft Entra ID; disconnected deployments use the configured local identity provider ([source](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/overview#local-chat-ui)). |
| Preview agent APIs | Agent Service APIs | Responses and Conversations replace threads, messages, and runs. Retired routes return `410 Gone` ([source](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/whats-new#november-2026)). |
| No agent orchestration layer | Agent Service and Indexed Sources MCP | Agents have immutable versions, model connections, knowledge-base tools, and external MCP tools ([source](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/overview)). |

## What the June 2026 release changed

The June 2026 preview separated retrieval from model serving. Microsoft documents these changes in the [historical release notes](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/whats-new#june-2026):

- Edge RAG enabled by Azure Arc was renamed to Agents and Tools with Foundry Local.
- An agentic layer was added for multistep conversations and tool use.
- Phi-3.5 and Mistral-7B stopped being bundled with the extension.
- All deployments now require a language model endpoint.
- The recommended local model endpoint is Foundry Local on Azure Local.
- GPU mode dropped from four GPUs to two embedding GPUs, while Docling moved to CPU.
- The preview introduced `layerSelection`. Current releases replace it with `indexedSourcesEnabled`; core Agent Service workloads always deploy ([current deployment guidance](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/deploy-overview)).

Current deployments can omit local indexing with `indexedSourcesEnabled=false`. With indexing enabled, CPU mode needs no embedding GPUs; GPU mode needs two. Model-serving capacity is separate ([requirements](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/requirements)).

## Core layers

Agentic Retrieval has two main layers.

The **knowledge layer** ingests local documents and images, chunks content, creates embeddings, and stores searchable vectors in collections. It supports search methods such as full text, vector, hybrid, and hybrid multimodal search. Access is controlled through Azure role-based access control.

Agent Service adds versioned agents, Responses, Conversations, and tool invocation. Knowledge bases group knowledge sources. Indexed Sources MCP exposes search tools over indexed collections, and agents can also connect to external MCP servers ([source](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/overview)).

The local chat experience sits above those layers. It lets users create conversations, stream answers, and inspect citations while backend services handle model calls, token validation, data scoping, and tool use.

## Transparency Note naming

The Edge RAG Transparency Note still uses the old Edge RAG name ([source](https://learn.microsoft.com/legal/edge-rag/transparency-note)). Do not use its historical preview label as the status of the current platform.

## Sources

- [Deployment overview for Agents and Tools with Foundry Local](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/deploy-overview)
- [What is Agentic Retrieval in Agents and Tools with Foundry Local?](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/overview)
- [What's new in Agentic Retrieval in Foundry Local](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/whats-new)
- [What you need for Agentic Retrieval in Foundry Local](https://learn.microsoft.com/azure/azure-arc/agents-tools-foundry-local/requirements)
- [Transparency Note: Edge RAG Preview enabled by Azure Arc](https://learn.microsoft.com/legal/edge-rag/transparency-note)
- [What is Foundry Local on Azure Local?](https://learn.microsoft.com/azure/azure-sovereign-clouds/private/foundry-local/overview)
