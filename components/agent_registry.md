# Component Guide: Agent Registry

## Overview
The **Agent Registry** (part of `agentregistry.googleapis.com`) is the centralized catalog and governance library for all tools, APIs, and external integrations available to AI agents. 

By maintaining an authoritative registry, the platform separates **tool definition** from **agent implementation**. Instead of hardcoding API endpoints, credentials, and schemas directly inside an agent's code, developers register tools centrally. Agents query the registry at runtime to dynamically discover and bind their capabilities, while security teams gain a single dashboard to inspect and govern every connection.

---

## Architecture & Registry Resource Hierarchy
The Agent Registry is organised hierarchically within your Google Cloud project, mapping out distinct resource trees for standard HTTP endpoints and MCP servers.

![Architecture & Registry Resource Hierarchy](../images/agent_registry_hierarchy.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
graph TD
    Project[Google Cloud Project] --> Location[Location / Region]
    Location --> Registry[Agent Registry]
    
    subgraph Endpoints Tree
        Registry --> Endpoints[endpoints/]
        Endpoints --> EndA[Vertex AI Platform / aiplatform]
        Endpoints --> EndB[Discovery Engine / search]
    end

    subgraph MCP Servers Tree
        Registry --> MCPServers[mcpServers/]
        MCPServers --> MCPA[legacy-dms]
        MCPA --> SpecA[toolspec.json schema]
        MCPA --> RouteA[Interface URL: https://dms.mcp...]
        MCPServers --> MCPB[corporate-email]
        MCPServers --> MCPC[income-verification]
    end
```
</details>

---

## Core Resource Types

The Agent Registry manages two primary types of services:

### 1. MCP Servers (`mcpServers`)
Model Context Protocol (MCP) is the open standard that allows foundation models to securely interact with external data and tools. The registry catalogues these servers:
* **Metadata:** Stores names, descriptions, and operational owners.
* **Interface Specification:** References the tool specification JSON schema (e.g., `toolspec.json`). This schema defines what the tool does, its inputs (arguments), and outputs, which the LLM reads to decide when to invoke it.
* **Target URL Binding:** Maps to the backend host (e.g., `https://legacy-dms.mcp.agw.example.com/mcp` or standard Cloud Run public URLs).

### 2. Standard Endpoints (`endpoints`)
For traditional APIs, database connections, or Google Cloud services:
* **Google APIs Integration:** The registry registers standard Google Cloud services (such as Vertex AI `aiplatform`, Discovery Engine, or Google search tools) with specialized interface specifications.
* **Custom REST/gRPC APIs:** Third-party or internal non-MCP web APIs are catalogued, providing the agent with standard interface mappings.

---

## Key Security & Governance Benefits

### 1. Dynamic Startup Discovery
When an agent boots up in the Agent Runtime, it does not need to be configured with a list of tool URLs. Instead, it queries the Agent Registry:
* "What tools are available under `projects/{project_id}/locations/{region}`?"
* The registry returns a list of approved `mcpServers` and `endpoints`.
* The agent reads the tool specifications and registers them on the fly.

### 2. Granular IAM Resource Hierarchy
Every entry in the Agent Registry is represented as a first-class resource path in the Google Cloud IAM hierarchy. For example:
```
projects/{PROJECT_ID}/locations/{REGION}/mcpServers/legacy-dms
```
Because these are distinct IAM resources, security teams can assign **resource-level IAM policies** (using Identity-Aware Proxy egress controls). You can authorize Agent A to access the `legacy-dms` tool, while strictly blocking Agent B from accessing the same tool—even if they run in the same Google Cloud project.

---

## Relationship with Other Platform Components

* **Agent Runtime:** Interrogates the registry during initialization to perform dynamic tool discovery and functional binding.
* **Agent Gateway:** The gateway reads the registry to validate that an incoming tool request targets a registered domain, rejecting any unregistered outbound traffic immediately.
* **Policies:** Serves as the anchor point for attaching Identity-Aware Proxy (`roles/iap.egressor`) IAM policies.
* **Agent Identity:** The principal evaluated against the Registry's IAM policies to verify access before allowing a connection.
