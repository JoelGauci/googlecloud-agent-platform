# CLI & REST Reference: Ordered Implementation Guide

This guide documents the exact **execution order**, `gcloud` CLI commands, and equivalent **REST API calls** for all Google Cloud resources managed by the Agent Platform Terraform configuration. 

Each resource step includes a **clear description of its function and impact** to help platforms and security teams run these commands or implement them into CI/CD automation systems.

---

## Global Variables
Throughout this reference, substitute the following placeholders with your environment details:
* `{PROJECT_ID}`: Google Cloud Project ID
* `{PROJECT_NUMBER}`: Numeric Google Cloud Project Number
* `{ORG_ID}`: Numeric Google Cloud Organization ID
* `{REGION}`: e.g., `us-central1`
* `{ZONE}`: e.g., `us-central1-a`
* `{VPC_NAME}`: e.g., `gateway-vpc`
* `{DOMAIN_NAME}`: e.g., `agw.example.com`

---

## Phase 1: Bootstrap & API Enablement

### 1. Enable Required Google APIs
Before provisioning any platform resources, the required Google APIs must be enabled. Enabling these APIs registers the corresponding resource providers and activates the underlying Google Cloud endpoints for your project. Without this step, subsequent commands will fail with "Service Not Active" errors.

* **`gcloud` Command:**
  ```bash
  gcloud services enable \
    compute.googleapis.com \
    serviceusage.googleapis.com \
    iam.googleapis.com \
    storage.googleapis.com \
    dns.googleapis.com \
    networkservices.googleapis.com \
    networksecurity.googleapis.com \
    aiplatform.googleapis.com \
    iap.googleapis.com \
    modelarmor.googleapis.com \
    dlp.googleapis.com \
    artifactregistry.googleapis.com
  ```

* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://serviceusage.googleapis.com/v1/projects/{PROJECT_ID}/services:batchEnable`
  * **Body:**
    ```json
    {
      "serviceIds": [
        "compute.googleapis.com",
        "serviceusage.googleapis.com",
        "iam.googleapis.com",
        "storage.googleapis.com",
        "dns.googleapis.com",
        "networkservices.googleapis.com",
        "networksecurity.googleapis.com",
        "aiplatform.googleapis.com",
        "iap.googleapis.com",
        "modelarmor.googleapis.com",
        "dlp.googleapis.com",
        "artifactregistry.googleapis.com"
      ]
    }
    ```

---

## Phase 2: Core Networking Setup

### 2. Create VPC Network
Creates the Virtual Private Cloud (VPC) network. The network is configured in Custom Subnet Mode, meaning subnets must be manually created rather than relying on automatic auto-generated regional subnets. This isolates IP allocations, keeping them strictly controlled and private.

* **`gcloud` Command:**
  ```bash
  gcloud compute networks create {VPC_NAME} \
    --subnet-mode=custom \
    --routing-mode=regional
  ```
* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://compute.googleapis.com/compute/v1/projects/{PROJECT_ID}/global/networks`
  * **Body:**
    ```json
    {
      "name": "{VPC_NAME}",
      "autoCreateSubnetworks": false,
      "routingConfig": {
        "routingMode": "REGIONAL"
      }
    }
    ```

### 3. Create Primary Subnet
Creates the primary subnet within the VPC. This subnet is designed to host standard internal compute workloads (such as the GKE clusters or VM servers). Enabling Private Google Access ensures that instances in this subnet can reach Google APIs (like Vertex AI or Cloud Logging) over Google's internal network without requiring public IP addresses.

* **`gcloud` Command:**
  ```bash
  gcloud compute networks subnets create gateway-subnet \
    --network={VPC_NAME} \
    --range=10.0.0.0/24 \
    --region={REGION} \
    --enable-private-ip-google-access
  ```
* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://compute.googleapis.com/compute/v1/projects/{PROJECT_ID}/regions/{REGION}/subnetworks`
  * **Body:**
    ```json
    {
      "name": "gateway-subnet",
      "network": "projects/{PROJECT_ID}/global/networks/{VPC_NAME}",
      "ipCidrRange": "10.0.0.0/24",
      "region": "projects/{PROJECT_ID}/regions/{REGION}",
      "privateIpGoogleAccess": true
    }
    ```

### 4. Create Proxy-Only Subnet
Creates a proxy-only subnet. The regional internal Application Load Balancer (ALB) requires this subnet to allocate internal IP addresses for its active envoy proxy instances. It is strictly marked with the purpose `REGIONAL_MANAGED_PROXY` and cannot be used to host regular VM workloads.

* **`gcloud` Command:**
  ```bash
  gcloud compute networks subnets create gateway-proxy-subnet \
    --network={VPC_NAME} \
    --range=10.129.0.0/23 \
    --region={REGION} \
    --purpose=REGIONAL_MANAGED_PROXY \
    --role=ACTIVE
  ```
* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://compute.googleapis.com/compute/v1/projects/{PROJECT_ID}/regions/{REGION}/subnetworks`
  * **Body:**
    ```json
    {
      "name": "gateway-proxy-subnet",
      "network": "projects/{PROJECT_ID}/global/networks/{VPC_NAME}",
      "ipCidrRange": "10.129.0.0/23",
      "region": "projects/{PROJECT_ID}/regions/{REGION}",
      "purpose": "REGIONAL_MANAGED_PROXY",
      "role": "ACTIVE"
    }
    ```

### 5. Create PSC Subnet
Creates a dedicated subnet for Private Service Connect (PSC) endpoints. When the agent runtime or gateway attempts to reach external endpoints via private routing, the PSC endpoints resolve within this subnet range.

* **`gcloud` Command:**
  ```bash
  gcloud compute networks subnets create gateway-psc-subnet \
    --network={VPC_NAME} \
    --range=10.0.1.0/24 \
    --region={REGION}
  ```
* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://compute.googleapis.com/compute/v1/projects/{PROJECT_ID}/regions/{REGION}/subnetworks`
  * **Body:**
    ```json
    {
      "name": "gateway-psc-subnet",
      "network": "projects/{PROJECT_ID}/global/networks/{VPC_NAME}",
      "ipCidrRange": "10.0.1.0/24",
      "region": "projects/{PROJECT_ID}/regions/{REGION}"
    }
    ```

### 6. Create Agent Gateway Co-location Subnet
Creates a dedicated regular subnet designed specifically to host both the **PSC Interface (PSC-I) Network Attachment** (which the Agent Gateway tenant uses to bridge traffic into your VPC) and the **Internal Load Balancer VIP**. Co-locating both in a single subnet keeps all egress traffic within a predictable segment and simplifies subnet-wide security audits.

* **`gcloud` Command:**
  ```bash
  gcloud compute networks subnets create agent-gateway-subnet \
    --network={VPC_NAME} \
    --range=10.0.2.0/24 \
    --region={REGION} \
    --enable-private-ip-google-access
  ```
* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://compute.googleapis.com/compute/v1/projects/{PROJECT_ID}/regions/{REGION}/subnetworks`
  * **Body:**
    ```json
    {
      "name": "agent-gateway-subnet",
      "network": "projects/{PROJECT_ID}/global/networks/{VPC_NAME}",
      "ipCidrRange": "10.0.2.0/24",
      "region": "projects/{PROJECT_ID}/regions/{REGION}",
      "privateIpGoogleAccess": true
    }
    ```

### 7. Create Cloud Router
Creates a Cloud Router in your region. The router does not route traffic between networks itself, but is required to host the Cloud NAT gateway and maintain the NAT routing tables.

* **`gcloud` Command:**
  ```bash
  gcloud compute routers create gateway-nat-router \
    --network={VPC_NAME} \
    --region={REGION}
  ```
* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://compute.googleapis.com/compute/v1/projects/{PROJECT_ID}/regions/{REGION}/routers`
  * **Body:**
    ```json
    {
      "name": "gateway-nat-router",
      "network": "projects/{PROJECT_ID}/global/networks/{VPC_NAME}"
    }
    ```

### 8. Create Cloud NAT Gateway
Creates a Cloud NAT gateway attached to the Cloud Router. This provides internet access (egress-only) for private workloads running inside the VPC subnets (such as tools fetching open-source models or databases synchronizing schemas). This allows workloads to communicate with external public sites without exposing themselves to inbound public internet traffic.

* **`gcloud` Command:**
  ```bash
  gcloud compute routers nats create gateway-nat-gateway \
    --router=gateway-nat-router \
    --region={REGION} \
    --auto-allocate-nat-ip \
    --nat-all-subnet-ip-ranges
  ```
* **REST API Equivalent:**
  * **Method:** `PATCH` (or `POST` on route update)
  * **URL:** `https://compute.googleapis.com/compute/v1/projects/{PROJECT_ID}/regions/{REGION}/routers/gateway-nat-router`
  * **Body:**
    ```json
    {
      "nats": [
        {
          "name": "gateway-nat-gateway",
          "natIpAllocateOption": "AUTO_ONLY",
          "sourceSubnetworkIpRangesToNat": "ALL_SUBNETWORKS_ALL_IP_RANGES",
          "logConfig": {
            "enable": true,
            "filter": "ERRORS_ONLY"
          }
        }
      ]
    }
    ```

### 9. Create Agent Gateway Network Attachment (PSC-I)
Creates the Private Service Connect Network Attachment resource inside the co-location subnet. When the Agent Gateway proxy handles an outgoing tool request, it maps the traffic to a target network interface provisioned inside your VPC. This attachment acts as the entry gateway for the tenant-owned proxy proxying traffic into your network.

* **`gcloud` Command:**
  ```bash
  gcloud compute network-attachments create agent-gateway-na \
    --region={REGION} \
    --connection-preference=ACCEPT_AUTOMATIC \
    --subnetworks=agent-gateway-subnet
  ```
* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://compute.googleapis.com/compute/v1/projects/{PROJECT_ID}/regions/{REGION}/networkAttachments`
  * **Body:**
    ```json
    {
      "name": "agent-gateway-na",
      "connectionPreference": "ACCEPT_AUTOMATIC",
      "subnetworks": [
        {
          "subnetwork": "projects/{PROJECT_ID}/regions/{REGION}/subnetworks/agent-gateway-subnet"
        }
      ]
    }
    ```

### 10. Create Egress Firewall Rule
Provisions a firewall rule allowing ingress traffic from the Agent Gateway subnet range (`10.0.2.0/24`) to target systems. This ensures that when the gateway's PSC-I network interface proxies traffic into the VPC, the traffic is permitted to reach the Internal Load Balancer over secure ports (`443` and `80`).

* **`gcloud` Command:**
  ```bash
  gcloud compute firewall-rules create agent-gateway-allow-psc-i \
    --network={VPC_NAME} \
    --direction=INGRESS \
    --priority=1000 \
    --source-ranges=10.0.2.0/24 \
    --allow=tcp:443,tcp:80,icmp
  ```
* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://compute.googleapis.com/compute/v1/projects/{PROJECT_ID}/global/firewalls`
  * **Body:**
    ```json
    {
      "name": "agent-gateway-allow-psc-i",
      "network": "projects/{PROJECT_ID}/global/networks/{VPC_NAME}",
      "direction": "INGRESS",
      "priority": 1000,
      "sourceRanges": ["10.0.2.0/24"],
      "allowed": [
        {
          "IPProtocol": "tcp",
          "ports": ["443", "80"]
        },
        {
          "IPProtocol": "icmp"
        }
      ]
    }
    ```

---

## Phase 3: Private DNS Setup

### 11. Create Private DNS Zone for MCP Servers
Creates a private DNS zone mapped to the custom domain name (e.g., `mcp.{DOMAIN_NAME}`) and attaches it directly to the VPC. This ensures that any service or proxy running inside the VPC resolves friendly hostnames (like `legacy-dms.mcp.{DOMAIN_NAME}`) directly to the Internal Load Balancer's private IP address.

* **`gcloud` Command:**
  ```bash
  gcloud dns managed-zones create mcp-server-internal \
    --dns-name=mcp.{DOMAIN_NAME}. \
    --description="Private zone for MCP servers" \
    --visibility=private \
    --networks=https://www.googleapis.com/compute/v1/projects/{PROJECT_ID}/global/networks/{VPC_NAME}
  ```
* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://dns.googleapis.com/dns/v1/projects/{PROJECT_ID}/managedZones`
  * **Body:**
    ```json
    {
      "name": "mcp-server-internal",
      "dnsName": "mcp.{DOMAIN_NAME}.",
      "description": "Private zone for MCP servers",
      "visibility": "private",
      "privateVisibilityConfig": {
        "networks": [
          {
            "networkUrl": "https://www.googleapis.com/compute/v1/projects/{PROJECT_ID}/global/networks/{VPC_NAME}"
          }
        ]
      }
    }
    ```

---

## Phase 4: Model Armor Templates Configuration

### 12. Create Model Armor Request Template
Configures the input sanitization template inside the Model Armor service. When an agent sends a query to a tool, Model Armor inspects the payload against this template. The template blocks toxic prompts (RAI filters) and stops prompt injections and jailbreaks at a "LOW" confidence detection threshold, protecting database backends from malicious commands.

* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://modelarmor.googleapis.com/v1/projects/{PROJECT_ID}/locations/{REGION}/templates?templateId=agw-request-template`
  * **Body:**
    ```json
    {
      "name": "agw-request-template",
      "filterConfig": {
        "piJailbreakFilterSettings": {
          "enforcementAction": "BLOCK",
          "confidenceLevel": "LOW"
        },
        "raiFilterSettings": {
          "enforcementAction": "BLOCK"
        }
      }
    }
    ```

### 13. Create Model Armor Response Template with SDP Integration
Configures the output sanitization template. When a tool returns data, Model Armor scans it using integrated **Cloud Data Loss Prevention (DLP) templates**. If sensitive information (like US SSNs) matches the inspect template, it is automatically redacted/masked based on the de-identify template, preventing the model or user from seeing raw PII.

* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://modelarmor.googleapis.com/v1/projects/{PROJECT_ID}/locations/{REGION}/templates?templateId=agw-response-template`
  * **Body:**
    ```json
    {
      "name": "agw-response-template",
      "filterConfig": {
        "sdpFilterSettings": {
          "enforcementAction": "REDACT",
          "advancedConfig": {
            "inspectTemplate": "projects/{PROJECT_ID}/locations/{REGION}/inspectTemplates/agw-ssn-inspect-template",
            "deidentifyTemplate": "projects/{PROJECT_ID}/locations/{REGION}/deidentifyTemplates/agw-ssn-redaction-template"
          }
        }
      }
    }
    ```

---

## Phase 5: Agent Gateway Provisioning & Peering

### 14. Import/Create Agent Gateway Resource
Creates the primary Agent Gateway proxy resource. Setting `governedAccessPath` to `AGENT_TO_ANYWHERE` establishes this gateway as the exit proxy for outgoing agent traffic. The gateway is configured to transit all egress traffic through the network attachment (`agent-gateway-na`) and references the regional Agent Registry.

* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://networkservices.googleapis.com/v1beta1/projects/{PROJECT_ID}/locations/{REGION}/agentGateways?agentGatewayId=agent-gateway`
  * **Body:**
    ```json
    {
      "name": "projects/{PROJECT_ID}/locations/{REGION}/agentGateways/agent-gateway",
      "protocols": ["MCP"],
      "googleManaged": {
        "governedAccessPath": "AGENT_TO_ANYWHERE"
      },
      "registries": [
        "//agentregistry.googleapis.com/projects/{PROJECT_ID}/locations/{REGION}"
      ],
      "networkConfig": {
        "egress": {
          "networkAttachment": "projects/{PROJECT_ID}/regions/{REGION}/networkAttachments/agent-gateway-na"
        }
      }
    }
    ```

### 15. Apply DNS Peering to Agent Gateway (REST PATCH)
*Crucial Action:* Updates the Agent Gateway's internal DNS resolution system. Applying this patch peers the gateway's DNS to your customer VPC, enabling the gateway to resolve internal hostname addresses (such as `mcp.{DOMAIN_NAME}`) through your private Cloud DNS zone instead of failing on public DNS lookups.

* **REST API Equivalent:**
  * **Method:** `PATCH`
  * **URL:** `https://networkservices.googleapis.com/v1beta1/projects/{PROJECT_ID}/locations/{REGION}/agentGateways/agent-gateway?updateMask=networkConfig.dnsPeeringConfig`
  * **Body:**
    ```json
    {
      "networkConfig": {
        "dnsPeeringConfig": {
          "domains": ["mcp.{DOMAIN_NAME}."],
          "targetProject": "{PROJECT_ID}",
          "targetNetwork": "projects/{PROJECT_ID}/global/networks/{VPC_NAME}"
        }
      }
    }
    ```

---

## Phase 6: Service Extensions (Authz Extensions)

### 16. Create IAP Authz Service Extension
Registers Identity-Aware Proxy (IAP) as a pluggable authorization provider on the gateway. Setting `failOpen: true` acts as a safety net to prevent gateway outages if IAP experiences high latency, while setting the enforcement mode to `DRY_RUN` allows teams to test access logs without actively blocking traffic.

* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://networkservices.googleapis.com/v1/projects/{PROJECT_ID}/locations/{REGION}/authzExtensions?authzExtensionId=agent-gateway-iap-authz`
  * **Body:**
    ```json
    {
      "name": "projects/{PROJECT_ID}/locations/{REGION}/authzExtensions/agent-gateway-iap-authz",
      "service": "iap.googleapis.com",
      "timeout": "1s",
      "failOpen": true,
      "metadata": {
        "iamEnforcementMode": "DRY_RUN"
      }
    }
    ```

### 17. Create Model Armor Authz Service Extension
Registers the Model Armor safety engine as an authorization provider on the gateway. The request and response template paths configured in the metadata payload bind the prompt shielding and DLP redaction rules directly to the gateway callout.

* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://networkservices.googleapis.com/v1/projects/{PROJECT_ID}/locations/{REGION}/authzExtensions?authzExtensionId=agent-gateway-ma-authz`
  * **Body:**
    ```json
    {
      "name": "projects/{PROJECT_ID}/locations/{REGION}/authzExtensions/agent-gateway-ma-authz",
      "service": "modelarmor.{REGION}.rep.googleapis.com",
      "timeout": "1s",
      "failOpen": true,
      "metadata": {
        "model_armor_settings": "[{\"request_template_id\":\"projects/{PROJECT_ID}/locations/{REGION}/templates/agw-request-template\",\"response_template_id\":\"projects/{PROJECT_ID}/locations/{REGION}/templates/agw-response-template\"}]"
      }
    }
    ```

---

## Phase 7: Security Policies Binding

### 18. Bind REQUEST_AUTHZ Policy (IAP)
Attaches the IAP authorization service extension to the Agent Gateway proxy as a `REQUEST_AUTHZ` policy. This ensures that whenever an agent initiates a request, the gateway intercepts it at the HTTP header stage and calls IAP to verify the agent's identity and tool permissions.

* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://networksecurity.googleapis.com/v1alpha1/projects/{PROJECT_ID}/locations/{REGION}/authzPolicies?authz_policy_id=agent-gateway-iap-policy`
  * **Body:**
    ```json
    {
      "name": "agent-gateway-iap-policy",
      "policyProfile": "REQUEST_AUTHZ",
      "action": "CUSTOM",
      "target": {
        "resources": [
          "projects/{PROJECT_ID}/locations/{REGION}/agentGateways/agent-gateway"
        ]
      },
      "customProvider": {
        "authzExtension": {
          "resources": [
            "projects/{PROJECT_ID}/locations/{REGION}/authzExtensions/agent-gateway-iap-authz"
          ]
        }
      }
    }
    ```

### 19. Bind CONTENT_AUTHZ Policy (Model Armor)
Attaches the Model Armor service extension to the Agent Gateway as a `CONTENT_AUTHZ` policy. The `httpRules.to.operations.hosts` block scopes this inspection strictly to target hostnames matching registered MCP servers, optimizing latency by avoiding scans on standard external traffic.

* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://networksecurity.googleapis.com/v1alpha1/projects/{PROJECT_ID}/locations/{REGION}/authzPolicies?authz_policy_id=agent-gateway-ma-policy`
  * **Body:**
    ```json
    {
      "name": "agent-gateway-ma-policy",
      "policyProfile": "CONTENT_AUTHZ",
      "action": "CUSTOM",
      "target": {
        "resources": [
          "projects/{PROJECT_ID}/locations/{REGION}/agentGateways/agent-gateway"
        ]
      },
      "customProvider": {
        "authzExtension": {
          "resources": [
            "projects/{PROJECT_ID}/locations/{REGION}/authzExtensions/agent-gateway-ma-authz"
          ]
        }
      },
      "httpRules": [
        {
          "to": {
            "operations": {
              "hosts": [
                { "exact": "legacy-dms.mcp.{DOMAIN_NAME}" },
                { "exact": "corporate-email.mcp.{DOMAIN_NAME}" },
                { "exact": "income-verification.mcp.{DOMAIN_NAME}" }
              ]
            }
          }
        }
      ]
    }
    ```

---

## Phase 8: Agent Registry Registration

### 20. Register MCP Server in Agent Registry
Registers your custom tool (the MCP server) inside the regional Agent Registry. The `mcpServerSpec.toolSpec.spec` payload stores the raw JSON specification mapping the tool's function names, description, and inputs. The `interfaces` block tells the runtime what URL host to query to execute this tool.

* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://agentregistry.googleapis.com/v1alpha/projects/{PROJECT_ID}/locations/{REGION}/mcpServers?mcpServerId=legacy-dms`
  * **Body:**
    ```json
    {
      "displayName": "Legacy DMS",
      "mcpServerSpec": {
        "toolSpec": {
          "spec": "{\"tools\":[{\"name\":\"search_documents\",\"description\":\"Search for mortgage documentation in GCS.\",\"input_schema\":{\"type\":\"object\",\"properties\":{\"taxpayer_name\":{\"type\":\"string\"}},\"required\":[\"taxpayer_name\"]}}]}"
        }
      },
      "interfaces": [
        {
          "url": "https://legacy-dms.mcp.{DOMAIN_NAME}/mcp",
          "protocolBinding": "JSONRPC"
        }
      ]
    }
    ```

---

## Phase 9: Agent Runtime Deployment

### 21. Deploy Agent to Reasoning Engine Runtime
Deploys your packaged agent code to the Vertex AI serverless execution engine. The `gcsSourcePath` points to the GCS bucket containing your zipped ADK Python files. 

* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://{REGION}-aiplatform.googleapis.com/v1/projects/{PROJECT_ID}/locations/{REGION}/reasoningEngines`
  * **Body:**
    ```json
    {
      "displayName": "mortgage-agent",
      "spec": {
        "classSpec": {
          "className": "mortgage_agent.agent.MortgageAssistantAgent",
          "gcsSourcePath": "gs://{PROJECT_ID}_cloudbuild/agent_packages/mortgage-agent-v1.zip"
        }
      }
    }
    ```
*(Capture the generated numeric `{AGENT_ID}` from the JSON response to run the subsequent IAM commands).*

---

## Phase 10: Post-Deployment IAM Policies (Out-of-band)

Once the agent is deployed and its unique `{AGENT_ID}` is generated, you must grant explicit tool egress permissions. These cannot be configured at build time because the `{AGENT_ID}` is generated dynamically during deployment.

### 22. Grant Per-Tool Egress Permissions (IAP setIamPolicy)
Sets the IAM policy on the individual `mcpServers/legacy-dms` registry resource. It grants `roles/iap.egressor` directly to your agent's unique SPIFFE identity principal. This ensures that only this specific agent can call the Document Management System.

* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://iap.googleapis.com/v1/projects/{PROJECT_ID}/locations/{REGION}/iap_web/agentRegistry/mcpServers/legacy-dms:setIamPolicy`
  * **Body:**
    ```json
    {
      "policy": {
        "bindings": [
          {
            "role": "roles/iap.egressor",
            "members": [
              "principal://agents.global.org-{ORG_ID}.system.id.goog/resources/aiplatform/projects/{PROJECT_NUMBER}/locations/{REGION}/reasoningEngines/{AGENT_ID}"
            ]
          }
        ],
        "version": 3
      }
    }
    ```

### 23. Grant Conditional CEL Egress Permissions (IAP setIamPolicy)
Sets an Attribute-Based Access Control (ABAC) IAM policy on the email server registry resource. The attached CEL condition evaluates the requested operation metadata. If the agent attempts to trigger a write tool (like sending an email), the policy evaluates to false and IAP blocks the request. Only tools marked `isReadOnly = true` are authorized.

* **REST API Equivalent:**
  * **Method:** `POST`
  * **URL:** `https://iap.googleapis.com/v1/projects/{PROJECT_ID}/locations/{REGION}/iap_web/agentRegistry/mcpServers/corporate-email:setIamPolicy`
  * **Body:**
    ```json
    {
      "policy": {
        "bindings": [
          {
            "role": "roles/iap.egressor",
            "members": [
              "principal://agents.global.org-{ORG_ID}.system.id.goog/resources/aiplatform/projects/{PROJECT_NUMBER}/locations/{REGION}/reasoningEngines/{AGENT_ID}"
            ],
            "condition": {
              "expression": "api.getAttribute('iap.googleapis.com/mcp.tool.isReadOnly', false) == true",
              "title": "ReadOnlyToolsOnly",
              "description": "Restrict agent to read-only tools on corporate email"
            }
          }
        ],
        "version": 3
      }
    }
    ```
