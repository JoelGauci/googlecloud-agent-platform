# Component Guide: Agent Gateway

## Overview
The **Agent Gateway** is the central networking and security governance plane of the Gemini Enterprise Agent Platform. It serves as the secure traffic entry (ingress) and exit (egress) boundary for AI agents running on Google Cloud. 

By acting as a managed proxy, the Agent Gateway decouples application development from corporate network architecture and security enforcement. Security administrators can apply global governance policies, payload inspection, and identity-based access controls without requiring developers to implement security logic in their agent code.

---

## Architecture and Flow
The Agent Gateway supports two primary operational modes:

1. **Client-to-Agent (Ingress):** Secures and governs communication from external clients (such as local IDEs like Cursor, developer CLIs, or enterprise frontends) entering Google Cloud to interact with deployed agents.
2. **Agent-to-Anywhere (Egress):** Secures and governs outgoing calls from agents running on Google Cloud to APIs, enterprise databases, legacy applications, or third-party tools (such as Model Context Protocol [MCP] servers).

### Core Architecture Diagram
This structural map shows how the gateway bridges the Vertex AI execution environment to your VPC networking.

![Core Architecture Diagram](../images/agent_gateway_architecture.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
graph TD
    Runtime[Vertex AI Agent Runtime] -->|Egress Traffic| AGW[Agent Gateway]
    subgraph Agent Platform Governance
        AGW -->|1. REQUEST_AUTHZ| IAP[Identity-Aware Proxy]
        AGW -->|2. CONTENT_AUTHZ| MA[Model Armor / DLP]
    end
    AGW -->|Private Egress via PSC-I| Attachment[Network Attachment]
    Attachment -->|VPC Internal Routing| ILB[Internal Application LB]
    ILB -->|Route to Tool| CloudRun[MCP Server / Tools]
```
</details>

### Request Proxy Lifecycle Sequence Diagram
This sequence diagram outlines how the gateway handles a single request, including metadata extraction, request-level filtering, private VPC delivery, and response-level DLP sanitization.

![Request Proxy Lifecycle Sequence Diagram](../images/agent_gateway_proxy_lifecycle.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
sequenceDiagram
    autonumber
    participant Runtime as Agent Runtime
    participant AGW as Agent Gateway
    participant IAP as Identity-Aware Proxy (REQUEST_AUTHZ)
    participant MA as Model Armor (CONTENT_AUTHZ)
    participant VPC as Customer VPC / Tool

    Runtime->>AGW: HTTP POST Request (via mTLS)
    note over AGW: Terminate TLS & extract SPIFFE Agent Identity
    AGW->>IAP: Check Authorization (Identity + CEL conditions)
    alt Identity is unauthorized or fails CEL condition
        IAP-->>AGW: HTTP 403 Access Denied
        AGW-->>Runtime: HTTP 403 Access Denied
    else Authorized
        IAP-->>AGW: HTTP 200 OK
        AGW->>MA: Inspect Prompt Content (Injects & RAI scans)
        alt Content violates safety filters
            MA-->>AGW: Block Request / Flag safety violation
            AGW-->>Runtime: HTTP 400 Bad Request (Safety block)
        else Safe Content
            MA-->>AGW: Content Approved
            AGW->>VPC: Route private request (via PSC Network Attachment)
            VPC-->>AGW: Tool Response Payload (Raw JSON data)
            AGW->>MA: Scan Response (DLP Redaction / SDP filters)
            note over MA: Identify & Redact PII / SSNs
            MA-->>AGW: Return Masked / Sanitized Payload
            AGW-->>Runtime: Sanitized Tool Response
        end
    end
```
</details>

---

## Core Features and Capabilities

### 1. Secure Private Egress (Agent-to-Anywhere)
The Agent Gateway utilizes **Private Service Connect (PSC) Interfaces** to route traffic from the managed agent platform environment directly into a designated customer-owned VPC network.
* **PSC-I Network Attachment:** Establishes a secure, private interface in a user-defined VPC subnet.
* **Colocation Design:** Workloads inside the VPC are reached privately, avoiding public internet exposure entirely for secure environments.
* **Exclusion Safeguards:** Ensures agent egress IP ranges do not overlap with critical enterprise networks.

### 2. DNS Peering Integration
To reach private backend services by friendly, human-readable hostnames (e.g., `email.mcp.internal`), the Agent Gateway supports **DNS Peering**.
* It peers its internal DNS resolution engine to the customer's VPC DNS.
* Workload URLs are resolved via your private Cloud DNS zones, enabling split-horizon DNS setups where internal tools are resolved privately.

### 3. Pluggable Service Extensions (Authorization Hooks)
The gateway delegates policy enforcement to Google Cloud **Service Extensions**. These are executed during the HTTP proxy lifecycle:
* **Request Authorization (`REQUEST_AUTHZ`):** Triggered at the request header stage. The gateway passes the request metadata and Agent Identity to **Identity-Aware Proxy (IAP)**. If the agent's identity lacks explicit IAM permissions (`roles/iap.egressor`) for that specific tool in the Agent Registry, the request is immediately blocked with a `403 Forbidden` error.
* **Content Authorization (`CONTENT_AUTHZ`):** Streams the request and response bodies to **Model Armor**. PAYLOAD scans detect:
  * Prompt Injection and jailbreaks.
  * Responsible AI (RAI) safety violations (hate speech, harassment, etc.).
  * Sensitive Data Leakage (using Cloud Data Loss Prevention [DLP] templates to redact Personally Identifiable Information [PII] like SSNs, financial account numbers, or credentials).

---

## Relationship with Other Platform Components

* **Agent Identity:** The gateway extracts the agent's unique SPIFFE-compatible Identity token from the mutual TLS (mTLS) connection and forwards it to IAP for identity-aware policy evaluations.
* **Agent Registry:** The gateway references the central Registry to map request URLs to specific registered services and query their endpoint specifications.
* **Policies:** The gateway is the **enforcement point** for both IAP Access Policies (IAM bindings) and Model Armor Inspection Templates.
* **Agent Runtime:** Deployed agents inside the Vertex AI runtime are configured to use the gateway as their proxy endpoint for all outgoing operations.
