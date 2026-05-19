# Component Guide: Agent Runtime

## Overview
The **Agent Runtime** (often referred to as the **Agent Engine** or **Vertex AI Reasoning Engine**) provides the managed serverless execution environment for hosting and running enterprise-grade AI agents. 

It acts as the "brain's container," where the agent's orchestration logic, model invocation calls, state management, and tool selection strategies are executed. By operating in a fully managed environment on Google Cloud, it ensures that agentic workloads run with the scalability, isolation, and safety expected of enterprise software.

---

## Architecture and Execution Flows

### Dynamic Startup & Tool Discovery
During startup, the runtime interrogates the Agent Registry to map out what tools the agent is permitted to understand. This prevents API endpoints from being hardcoded.

![Dynamic Startup & Tool Discovery](../images/agent_runtime_startup_discovery.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
sequenceDiagram
    autonumber
    participant Container as Agent Runtime Container
    participant Registry as Agent Registry (API)
    participant LLM as Vertex AI LLM

    Container->>Registry: Request Registered Tools list (mcpServers.list)
    Registry-->>Container: Return tools specifications JSON (e.g., legacy-dms, corporate-email)
    note over Container: Parse specs & build function schemas dynamically
    Container->>LLM: Register tool definitions as callable system functions
    note over LLM: Model is now aware of tools and their parameters
```
</details>

### OpenTelemetry & Observability Trace Stream
The Agent Runtime has built-in OpenTelemetry telemetry tracing. This diagram illustrates how agent processing steps, model calls, and tool executions are captured and streamed.

![OpenTelemetry & Observability Trace Stream](../images/agent_runtime_opentelemetry_trace.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
flowchart TD
    Query[1. User Query Arrives] --> Runtime[2. Agent Runtime Loop]
    subgraph SG ["Traced Spans via OpenTelemetry"]
        Parse[Parse Prompt & System Instructions] --> Model[Vertex AI LLM Model Call]
        Model --> GatewayCall[Tool Invocation through Agent Gateway]
        GatewayCall --> ToolExec[VPC Tool / MCP Server execution]
    end
    Runtime --> Parse
    ToolExec -->|Trace Data Exported| Trace[Google Cloud Trace Dashboard]
```
</details>

---

## Core Features and Capabilities

### 1. Framework Support (ADK)
The runtime is designed to support agents developed using modern, flexible frameworks, notably the open-source **Agent Development Kit (ADK)** developed by Google.
* **Deployment Packages:** Developers build agents in Python, package their dependencies, and deploy them to the runtime.
* **Stateful & Stateless Execution:** The runtime manages session state across turns, allowing agents to hold context and memory throughout a complex conversation.

### 2. Dynamic Tool Discovery and Binding
Unlike traditional architectures where API and backend URLs are hardcoded in the application codebase, the Agent Runtime decouples tools from logic:
* **Agent Registry Integration:** During startup, the agent queries the **Agent Registry** catalog.
* **Dynamic Binding:** It reads the specification of registered tools and Model Context Protocol (MCP) servers. It dynamically registers these capabilities as tools the LLM can call, meaning tools can be added, modified, or revoked at the registry level without redeploying the agent code.

### 3. Native Observability
Agentic workflows can be unpredictable. To ensure transparent operations, the Agent Runtime features native OpenTelemetry instrumentation:
* **Cloud Trace Integration:** Every step of an agent's execution—from initial prompt parsing, internal planning loops, model calls, tool execution, and security policy evaluations—is captured as a trace span.
* **Playground Diagnostics:** The Google Cloud Console Playground utilizes these traces to display real-time tool call graphs, state values, and session logs to platform administrators.

### 4. Secure Network Isolation and Egress
Agents running in the Agent Runtime are isolated from other tenants. For networking:
* **PSC Interface Integration:** To reach internal networks, the runtime is configured with a **Private Service Connect (PSC) Interface** targeting your Agent Gateway.
* All outgoing calls to external endpoints or internal tools are forced to transit through this gateway, ensuring they are subjected to IAM checks and Model Armor content sanitization policies.

---

## Relationship with Other Platform Components

* **Agent Identity:** When deployed with `--enable-agent-identity`, the runtime provisions a unique Service Account / SPIFFE credential representing the agent. Mutual TLS (mTLS) connections established from the runtime automatically carry this identity.
* **Agent Gateway:** All egress calls from the runtime are forwarded directly to the Agent Gateway for governance.
* **Agent Registry:** Serves as the startup catalog where the runtime discovers what tools are available for the agent to use.
* **Policies:** The execution of tools by the runtime is governed by fine-grained IAM and Content policies evaluated on the Gateway.
