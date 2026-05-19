# Component Guide: Policies

## Overview
**Policies** are the regulatory framework of the Gemini Enterprise Agent Platform. They dictate the operational boundaries of your AI agents: **who** can access **which** tools, under **what** conditions, and **what** information is allowed to pass through.

Rather than relying on soft guardrails or developers manually coding safety checks, the platform enforces policies at the infrastructure level via the **Agent Gateway**. This guarantees that safety and compliance are universally enforced, even if an agent behaves unpredictably or is subjected to prompt injection attacks.

---

## Execution Flow of Policies
This block diagram shows how traffic transits through the layered request-level and response-level policy checks at the Agent Gateway.

![Execution Flow of Policies](../images/policies_execution_flow.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
flowchart TD
    Request[Agent Outbound Request] --> GW[Agent Gateway]
    
    subgraph SG1 ["Request Authorization Stage (REQUEST_AUTHZ)"]
        GW --> IAP{IAP IAM Check}
        IAP -->|Unauthorized| Block403[Block with HTTP 403]
        IAP -->|Authorized| CEL{CEL Conditions Evaluated}
        CEL -->|Fails Condition| Block403
    end

    subgraph SG2 ["Content Filtering Stage (CONTENT_AUTHZ)"]
        CEL -->|Passes Condition| MA{Model Armor Shield}
        MA -->|Prompt Injection or Jailbreak Detected| Block400[Block with HTTP 400]
    end

    MA -->|Safe Payload| Tool[Egress to VPC MCP Server / Tool]
    
    Tool --> Response[Raw Response Payload]
    
    subgraph SG3 ["Response Sanitization Stage (CONTENT_AUTHZ)"]
        Response --> DLP{DLP Inspect Template}
        DLP -->|PII / SSN Found| Redact[DLP Redact Template Masks PII]
        DLP -->|No PII| Deliver[Deliver Raw Response]
        Redact --> Deliver
    end
    
    Deliver --> Runtime[Agent Runtime Container]
```
</details>

---

## Policy Types

### 1. IAP Access Policies (IAM & Authorization)
These policies control the network access path between agents and target resources.
* **Mechanism:** Handled by the `REQUEST_AUTHZ` Service Extension on the Agent Gateway in conjunction with **Identity-Aware Proxy (IAP)**.
* **Permissions:** Agents are granted the `roles/iap.egressor` role on specific resources in the Agent Registry.
* **Attribute-Based Access Control (ABAC):** You can attach Common Expression Language (CEL) conditions to IAM bindings. This allows you to write highly context-sensitive rules:
  * **Read-Only Enforcement:** Restrict an agent to only call read-only tools on an MCP server:
    ```cel
    api.getAttribute('iap.googleapis.com/mcp.tool.isReadOnly', false) == true
    ```
  * **Specific Tool Restriction:** Allow access to only a specific tool name:
    ```cel
    api.getAttribute('iap.googleapis.com/mcp.toolName', '') == 'summarize_document'
    ```
  * **mTLS Validation:** Enforce that the call must originate from a cryptographically secure mutual TLS channel:
    ```cel
    api.getAttribute('iap.googleapis.com/request.auth.type', '') == 'mTLS'
    ```

### 2. Model Armor Content Policies (Safety & SDP)
These policies protect against adversarial behavior and data leakage by inspecting HTTP request/response payloads.
* **Mechanism:** Handled by the `CONTENT_AUTHZ` Service Extension on the Agent Gateway and backed by **Model Armor** templates.
* **Filters Supported:**
  * **Prompt Injection Shield:** Detects and blocks malicious prompts designed to override system instructions or hijack agent planning loops.
  * **Jailbreak Protection:** Blocks adversarial inputs attempting to bypass model safety boundaries.
  * **RAI (Responsible AI) Guardrails:** Scans for toxic content, hate speech, harassment, or self-harm indicators.
  * **DLP / Sensitive Data Protection (SDP):** Integrates with Google Cloud DLP templates to scan payloads. For instance, if a tool returns a database record containing a Social Security Number (SSN) or financial credit card details, DLP redact templates automatically mask the sensitive digits (e.g. replacing them with `[US_SOCIAL_SECURITY_NUMBER]`) before the data is delivered back to the agent runtime or user console.

---

## Relationship with Other Platform Components

* **Agent Gateway:** The gateway is the **enforcement engine** for both IAP and Model Armor policies.
* **Agent Identity:** Access policies are mapped directly to the Agent Identity principal, ensuring permissions are bound to specific workloads.
* **Agent Registry:** Access policies are attached directly to registry resources (`mcpServers` or `endpoints`), allowing individual access controls per tool.
* **Agent Runtime:** The runtime executes the workflows which generate the payloads evaluated against these policies.
