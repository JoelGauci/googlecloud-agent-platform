# Gemini Enterprise Agent Platform: Documentation Portal

Welcome! This portal contains a comprehensive, production-grade documentation stack for the **Gemini Enterprise Agent Platform**, focusing in-depth on the **Agent Gateway** and its associated secure governance ecosystem. 

All files have been placed inside separate subdirectories to maintain clean architecture and visual clarity, and are fully portable using relative linking.

---

## 📂 Documentation Directory Structure

Click any file link below to open and read the respective guide directly:

### 1. Core Components Documentation
Detailed structural guides presenting what each component is, how it works, and its role in the ecosystem.

| Component | 🇬🇧 English Version | 🇫🇷 French Version |
| :--- | :--- | :--- |
| **Agent Gateway** | [agent_gateway.md](components/agent_gateway.md) | [agent_gateway_fr.md](components/agent_gateway_fr.md) |
| **Agent Runtime** | [agent_runtime.md](components/agent_runtime.md) | [agent_runtime_fr.md](components/agent_runtime_fr.md) |
| **Agent Identity** | [agent_identity.md](components/agent_identity.md) | [agent_identity_fr.md](components/agent_identity_fr.md) |
| **Agent Registry** | [agent_registry.md](components/agent_registry.md) | [agent_registry_fr.md](components/agent_registry_fr.md) |
| **Policies** | [policies.md](components/policies.md) | [policies_fr.md](components/policies_fr.md) |

---

### 2. Architectural Mapping
Visual cartographies mapping the structural dependencies and runtime request lifecycle between all platform components.

* 🇬🇧 **English Mapping:** [mapping.md](architecture/mapping.md)
* 🇫🇷 **French Mapping:** [mapping_fr.md](architecture/mapping_fr.md)

---

### 3. CLI & REST API Command Reference
A complete chronological manual listing every `gcloud` CLI command and equivalent REST API JSON payload to deploy the platform manually without relying on Terraform.

* 🇬🇧🇫🇷 **Bilingual Guide:** [gcloud_rest_commands.md](commands/gcloud_rest_commands.md)

---

## 🌟 Key Design Pillars of the Platform

1. **Decoupled Architecture:** Agents inside the **Agent Runtime** discover capabilities dynamically from the **Agent Registry** instead of hardcoding URLs in their logic.
2. **Cryptographic Trust:** All traffic transiting from runtimes into the **Agent Gateway** is cryptographically verified using SPIFFE **Agent Identity** certificates via mutual TLS (mTLS).
3. **Layered Security:** The gateway acts as a centralized proxy executing pluggable hooks: verifying role-based/attribute-based access via **IAP Policies** (`REQUEST_AUTHZ`), and scanning for prompt injections or redacting sensitive PII using **Model Armor Policies** (`CONTENT_AUTHZ`).
