# Component Guide: Agent Identity

## Overview
**Agent Identity** is the security and auditability foundation of the Gemini Enterprise Agent Platform. It provides a unique, cryptographically verifiable, and trackable identity for every AI agent executing within the environment. 

Instead of relying on shared credentials, API keys, or high-privilege service account keys, each agent is treated as a first-class security principal. This enables security administrators to apply **least-privilege access controls** and trace every backend call back to the specific agent instance that made it.

---

## Key Concepts and Formats

### 1. Cryptographic Identity (SPIFFE & mTLS)
Agent Identity is built on the industry-standard SPIFFE (Secure Production Identity Framework for Everyone) specification.
* When an agent is deployed with `--enable-agent-identity`, the Agent Platform automatically generates an identity certificate.
* Every connection made from the agent through the Agent Gateway uses **mutual TLS (mTLS)**. The gateway cryptographically validates this SPIFFE-compatible identity before processing the connection.

### 2. Principal and PrincipalSet Formats
Agent identities are resolved into structured IAM identifiers that can be referenced directly in Google Cloud IAM policies:

* **Individual Agent Principal:** Uniquely identifies a single deployed reasoning engine instance.
  ```
  principal://agents.global.org-{ORG_ID}.system.id.goog/resources/aiplatform/projects/{PROJECT_NUMBER}/locations/{REGION}/reasoningEngines/{AGENT_ID}
  ```
  *Use case:* Granting permissions to a specific production mortgage agent without granting them to testing agents.

* **Project-Wide PrincipalSet:** Groups all agents running within a specific Google Cloud project.
  ```
  principalSet://agents.global.org-{ORG_ID}.system.id.goog/attribute.platformContainer/aiplatform/projects/{PROJECT_NUMBER}
  ```
  *Use case:* Granting read access to common Google APIs or service registries for all agents in a development project.

---

## Impersonation and Delegation (MCP Egress Flow)

AI agents often need to call downstream systems (like Cloud Run services or custom APIs). However, many of these legacy systems do not natively recognize the federated `agents.global` principal URI. 

To solve this, the platform uses **Secure Impersonation**:
1. **Target Service Account:** A dedicated service account (e.g., `agent-mcp-invoker@<project-id>.iam.gserviceaccount.com`) is created.
2. **Token Creation Rights:** The Agent Identity principal is granted the `roles/iam.serviceAccountTokenCreator` role.
3. **OIDC ID Token Generation:** At runtime, the agent dynamically impersonates the target Service Account to mint short-lived OIDC ID tokens.
4. **Downstream Authentication:** The OIDC ID token is attached to the HTTP header. Downstream systems (like Cloud Run) authenticate this token, validating the request securely without the agent storing static keys.

### Delegation Flow Diagram

![Delegation Flow Diagram](../images/agent_identity_delegation_flow.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
sequenceDiagram
    autonumber
    participant Agent as Agent Runtime (Agent Identity Principal)
    participant IAM as Google Cloud IAM Service
    participant SA as Service Account (agent-mcp-invoker)
    participant Target as Egress Target (Cloud Run)

    Agent->>IAM: Request OIDC ID Token impersonating target SA
    note over IAM: Verify Agent Identity principal holds roles/iam.serviceAccountTokenCreator
    alt Agent lacks token creation permissions
        IAM-->>Agent: 403 Forbidden (Impersonation denied)
    else Impersonation authorized
        IAM->>SA: Generate short-lived OIDC ID Token
        SA-->>IAM: Return ID Token (JWT signed by Google)
        IAM-->>Agent: Deliver OIDC ID Token (JWT)
    end
    Agent->>Target: Send HTTP Request + "Authorization: Bearer <OIDC_JWT>"
    note over Target: Validate Google signature & check roles/run.invoker for SA
    Target-->>Agent: HTTP 200 OK (Process query)
```
</details>

---

## Relationship with Other Platform Components

* **Agent Runtime:** The runtime hosts the agent and mounts its SPIFFE certificate, embedding the Agent Identity in every network call.
* **Agent Gateway:** The gateway acts as the validator. It reads the mTLS client certificate, extracts the identity, and forwards it to authorization services.
* **Policies:** Policies (such as IAP egress controls) are written using the Agent Identity principal as the member (`member = "principal://..."`).
* **Agent Registry:** Endpoints inside the registry are protected by IAM rules that evaluate if the calling Agent Identity is authorized.
