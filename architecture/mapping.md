# Architectural Mapping: Agent Platform Components

This document provides a comprehensive visual and structural map of the relationships, integrations, and execution flows among the five core components of the Gemini Enterprise Agent Platform:
1. **Agent Runtime**
2. **Agent Identity**
3. **Agent Gateway**
4. **Agent Registry**
5. **Policies**

---

## Component Relationship Map

The diagram below illustrates the structural links and traffic flows between components.

![Component Relationship Map](../images/components_relationship_map.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
classDiagram
    class Agent_Runtime {
        +Executes Agent Logic (ADK/Python)
        +Discovers approved tools
        +Establishes outbound mTLS
    }
    class Agent_Identity {
        +SPIFFE Cert / mTLS Credential
        +Individual Agent Principal
        +Project-Wide PrincipalSet
    }
    class Agent_Gateway {
        +Governed Access Path (Egress)
        +PSC-Interface Network Attachment
        +DNS Peering Engine
    }
    class Agent_Registry {
        +Service Catalog (Google APIs)
        +MCP Servers registry (Toolspecs)
        +Granular IAM Resource Hierarchy
    }
    class Policies {
        +IAP REQUEST_AUTHZ (IAM/ABAC)
        +Model Armor CONTENT_AUTHZ (DLP/PII)
        +CEL Conditions
    }

    Agent_Runtime "1" --> "1" Agent_Identity : Impersonates / Cryptographically represents
    Agent_Runtime "1" --> "1" Agent_Registry : Queries tool list at startup
    Agent_Runtime "1" --> "Egress Traffic" Agent_Gateway : Routes all outbound traffic to
    Agent_Gateway "1" --> "1" Agent_Registry : Validates requested URL exists in
    Agent_Gateway "1" --> "Evaluates" Policies : Invokes Service Extensions for
    Policies "1" --> "Enforces" Agent_Identity : Checks permissions of specific principal
    Policies "1" --> "Binds To" Agent_Registry : Attaches individual rules per resource
```
</details>

---

## End-to-End Request Lifecycle Flow (Phases A-D)

The sequence diagram below maps the chronological execution flow of a single request, visually representing the 16 steps across the platform actors.

![End-to-End Request Lifecycle Flow](../images/lifecycle_execution_flow.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
sequenceDiagram
    autonumber
    actor DevAdmin as Developer / Admin
    actor User as End User
    participant GE as Gemini Enterprise
    participant Runtime as Agent Runtime
    participant Ident as Agent Identity
    participant Registry as Agent Registry
    participant GW as Agent Gateway
    participant IAP as IAP (REQUEST_AUTHZ)
    participant MA as Model Armor (CONTENT_AUTHZ)
    participant Tool as Customer VPC (MCP Server)

    %% Phase A
    note over DevAdmin, Registry: Phase A: Initialization & Discovery (At Startup)
    DevAdmin->>Runtime: 1. Deploy agent code with identity enabled
    Runtime->>Ident: 2. Bind SPIFFE cert & establish Agent Identity
    Runtime->>Registry: 3. Discovery Query (mcpServers.list)
    Registry-->>Runtime: 4. Return approved toolspecs & register tools

    %% Phase B
    note over User, Runtime: Phase B: Chat Execution (The User Turn)
    User->>GE: 5. Send prompt: "Verify this taxpayer's income"
    GE->>Runtime: 6. Model Decision: LLM triggers tool call
    Runtime->>GW: 7. Proxy Routing: Route call via mTLS & PSC-I

    %% Phase C
    note over GW, Tool: Phase C: Security Enforcement (At the Gateway)
    GW->>GW: 8. mTLS Validation: Terminate TLS & extract Agent Identity
    GW->>Registry: 9. Registry Check: Verify target host is registered
    GW->>IAP: 10. REQUEST_AUTHZ: Evaluate egress IAM & CEL conditions
    GW->>MA: 11. CONTENT_AUTHZ: Scan prompt for injections & safety
    GW->>Tool: 12. Private Egress: Route call to private VPC ILB

    %% Phase D
    note over Tool, GE: Phase D: Backend Execution & DLP (Response Sanitization)
    Tool->>Tool: 13. Tool Execution: Process query and generate response
    Tool-->>GW: 14. Response Streaming: Raw response payload with PII
    GW->>MA: 15. DLP Redaction: Scan response & mask PII (SSN)
    GW-->>Runtime: 16. Safe Return: Deliver sanitized response to Agent
    Runtime-->>GE: Complete query with safe data
    GE-->>User: Display safe, redacted taxpayer profile
```
</details>

---

## Interaction Flow Description

Below is the detailed chronological description of the 16 execution steps shown in the lifecycle diagram above:

### Phase A: Initialization & Discovery (At Startup)
1. **Agent Deployment:** The developer deploys the ADK python code to **Agent Runtime** with `--enable-agent-identity`.
2. **Identity Creation:** The platform binds a SPIFFE certificate to the container, establishing its **Agent Identity**.
3. **Discovery Query:** The agent container boots and queries the **Agent Registry** (`mcpServers.list`). 
4. **Tool Registration:** The registry returns the list of approved tools (e.g., `legacy-dms` toolspecs). The agent binds these dynamically as available functions for the LLM.

### Phase B: Chat Execution (The User Turn)
5. **User Input:** An end-user sends a prompt via Gemini Enterprise: *"Verify this taxpayer's income."*
6. **Model Decision:** The Gemini LLM parses the request, recognizes it requires internal data, and generates a tool call request targeting the `income-verification` service.
7. **Proxy Routing:** The agent runtime interceptor captures the outbound call. Because it is configured to use the **Agent Gateway**, it routes the request via mTLS over a Private Service Connect (PSC) interface.

### Phase C: Security Enforcement (At the Gateway)
8. **mTLS Validation:** The **Agent Gateway** receives the connection, terminates the TLS, and extracts the cryptographically verified **Agent Identity** token.
9. **Registry Check:** The gateway verifies that the destination host is registered in the **Agent Registry**. Unregistered domains are immediately dropped.
10. **REQUEST_AUTHZ (IAM Check):** The gateway triggers the IAP Service Extension. **IAP** checks if the extracted **Agent Identity** has the `roles/iap.egressor` role on that specific registry resource (`mcpServers/income-verification`).
    * *Note:* If a CEL condition is attached (e.g., checking if the tool is read-only), IAP evaluates the request payload. If unauthorized, a `403 Forbidden` is returned.
11. **CONTENT_AUTHZ (Payload Scan):** The gateway streams the request body to **Model Armor**. Model Armor scans the prompt for prompt injections and jailbreaks.
12. **Private Egress:** If authorized, the gateway routes the request through the PSC network attachment into the enterprise VPC, reaching the private Internal Load Balancer (ILB).

### Phase D: Backend Execution & DLP (Response Sanitization)
13. **Tool Execution:** The ILB routes the traffic to the Cloud Run container running the **MCP Server**. The tool processes the query and returns the data (including sensitive Social Security Numbers).
14. **Response Streaming:** The gateway receives the tool's response payload and streams it through the **Model Armor / DLP** extension.
15. **DLP Redaction:** The DLP template recognizes the SSN pattern and redacts it, replacing it with `[US_SOCIAL_SECURITY_NUMBER]`.
16. **Safe Return:** The sanitized, governed response is returned to the agent in the **Agent Runtime**, which completes the query and safely displays the redacted results to the user in Gemini Enterprise.
