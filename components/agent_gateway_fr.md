# Guide de Composant : Agent Gateway

## Présentation Générale
L'**Agent Gateway** est le composant central de gestion réseau et de gouvernance de la sécurité de Gemini Enterprise Agent Platform. Il agit comme la frontière sécurisée pour l'entrée (ingress) et la sortie (egress) du trafic des agents d'IA s'exécutant sur Google Cloud.

En agissant comme un proxy géré, l'Agent Gateway découple le développement d'applications de l'architecture réseau d'entreprise et de l'application de la sécurité. Les administrateurs de sécurité peuvent appliquer des politiques de gouvernance globales, des inspections de contenu et des contrôles d'accès basés sur l'identité sans nécessiter l'intégration d'une logique de sécurité complexe dans le code de l'agent.

---

## Architecture et Flux de Trafic
L'Agent Gateway prend en charge deux modes de fonctionnement principaux :

1. **Client-to-Agent (Ingress) :** Sécurise et gouverne les communications provenant de clients externes (tels que des IDE locaux comme Cursor, des CLI de développement ou des interfaces d'entreprise) entrant dans Google Cloud pour interagir avec les agents déployés.
2. **Agent-to-Anywhere (Egress) :** Sécurise et gouverne les appels sortants des agents s'exécutant sur Google Cloud vers des API, des bases de données d'entreprise, des applications patrimoniales ou des outils tiers (tels que des serveurs Model Context Protocol [MCP]).

### Diagramme d'Architecture Réseau
Ce schéma structurel montre comment la passerelle fait le pont entre l'environnement d'exécution Vertex AI et votre propre réseau VPC d'entreprise.

![Diagramme d'Architecture Réseau](../images/agent_gateway_architecture.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```mermaid
graph TD
    Runtime[Vertex AI Agent Runtime] -->|Flux Sortant / Egress| AGW[Agent Gateway]
    subgraph Gouvernance de la Plateforme d'Agents
        AGW -->|1. REQUEST_AUTHZ| IAP[Identity-Aware Proxy]
        AGW -->|2. CONTENT_AUTHZ| MA[Model Armor / DLP]
    end
    AGW -->|Egress Privé via PSC-I| Attachment[Network Attachment]
    Attachment -->|Routage Interne VPC| ILB[Internal Application LB]
    ILB -->|Routage vers l'Outil| CloudRun[MCP Server / Outils]
```
</details>

### Diagramme de Séquence du Cycle de Vie d'une Requête Proxy
Ce diagramme détaille pas à pas le traitement d'un appel sortant par la passerelle : validation réseau, vérifications de sécurité (IAP), filtre de sécurité (Model Armor), exécution interne et nettoyage de la réponse.

![Diagramme de Séquence du Cycle de Vie d'une Requête Proxy](../images/agent_gateway_proxy_lifecycle.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```mermaid
sequenceDiagram
    autonumber
    participant Runtime as Agent Runtime
    participant AGW as Agent Gateway
    participant IAP as Identity-Aware Proxy (REQUEST_AUTHZ)
    participant MA as Model Armor (CONTENT_AUTHZ)
    participant VPC as VPC Client / Outil

    Runtime->>AGW: Requête HTTP POST (via mTLS)
    note over AGW: Terminaison TLS et extraction de l'Agent Identity SPIFFE
    AGW->>IAP: Vérification d'autorisation (Identité + conditions CEL)
    alt L'identité n'est pas autorisée ou échoue aux conditions
        IAP-->>AGW: HTTP 403 Accès Refusé
        AGW-->>Runtime: HTTP 403 Accès Refusé
    else Autorisation accordée
        IAP-->>AGW: HTTP 200 OK
        AGW->>MA: Inspection du prompt (Scans d'injections & RAI)
        alt Le prompt contient une violation de sécurité
            MA-->>AGW: Bloquer la requête / Signaler la violation
            AGW-->>Runtime: HTTP 400 Bad Request (Blocage de sécurité)
        else Contenu sain et validé
            MA-->>AGW: Contenu Approuvé
            AGW->>VPC: Transmettre la requête privée (via Network Attachment PSC)
            VPC-->>AGW: Réponse brute de l'outil (Payload JSON)
            AGW->>MA: Analyser la réponse (Masquage DLP / Filtres SDP)
            note over MA: Identifier et caviarder les données personnelles / SSN
            MA-->>AGW: Renvoyer la réponse nettoyée et masquée
            AGW-->>Runtime: Réponse d'outil sécurisée et anonymisée
        end
    end
```
</details>

---

## Fonctionnalités Clés et Capacités

### 1. Egress Privé et Sécurisé (Agent-to-Anywhere)
L'Agent Gateway utilise des **interfaces Private Service Connect (PSC)** pour acheminer le trafic depuis l'environnement géré de la plateforme d'agents directement vers un réseau VPC client désigné.
* **Network Attachment PSC-I :** Établit une interface privée sécurisée dans un sous-réseau VPC défini par l'utilisateur.
* **Architecture de Colocalisation :** Les outils et serveurs MCP au sein du VPC sont joints de manière totalement privée, évitant toute exposition sur l'Internet public.
* **Protections Anti-recouvrement :** Garantit que les plages d'adresses IP d'egress de la passerelle ne se superposent pas avec des réseaux d'entreprise critiques.

### 2. Intégration du Peering DNS (DNS Peering)
Pour permettre aux agents de joindre les services privés à l'aide de noms de domaine conviviaux (ex. `email.mcp.internal`), l'Agent Gateway prend en charge le **Peering DNS**.
* Il associe son moteur de résolution DNS interne à celui du VPC du client.
* Les URL des outils sont résolues via vos zones Cloud DNS privées, permettant des configurations DNS de type "split-horizon".

### 3. Extensions de Service (Service Extensions - Hooks d'Autorisation)
La passerelle délègue les décisions d'autorisation à des **Service Extensions** Google Cloud. Celles-ci s'exécutent pendant le cycle de vie du proxy HTTP :
* **Autorisation de Requête (`REQUEST_AUTHZ`) :** Déclenchée au niveau des en-têtes de la requête. La passerelle transmet les métadonnées de la requête et l'**identité de l'agent** à **Identity-Aware Proxy (IAP)**. Si l'identité de l'agent ne dispose pas d'autorisations IAM explicites (`roles/iap.egressor`) pour cet outil spécifique dans l'Agent Registry, l'appel est immédiatement bloqué avec une erreur `403 Forbidden`.
* **Autorisation de Contenu (`CONTENT_AUTHZ`) :** Transmet en continu les corps des requêtes et des réponses à **Model Armor**. Les analyses détectent :
  * Les injections de prompt (Prompt Injection) et tentatives de contournement (Jailbreaks).
  * Les violations de sécurité d'IA Responsable (RAI) (discours de haine, harcèlement, etc.).
  * Les fuites de données sensibles (via des modèles Cloud Data Loss Prevention [DLP] pour masquer ou caviarder les informations personnelles identifiables [PII] telles que les numéros de sécurité sociale, les comptes bancaires ou les identifiants).

---

## Relations avec les autres composants

* **Agent Identity :** La passerelle extrait le jeton d'identité sécurisé de l'agent lors de la connexion mTLS et le transmet à IAP pour l'évaluation des politiques IAM.
* **Agent Registry :** L'gateway consulte le registre pour mapper les URL de requêtes aux services enregistrés correspondants et vérifier leurs spécifications.
* **Policies :** La passerelle est le **point d'application effectif** des politiques d'accès IAP (liaisons IAM) et des modèles d'inspection Model Armor.
* **Agent Runtime :** Les agents exécutés dans Vertex AI sont configurés pour utiliser la passerelle comme proxy réseau pour toutes leurs requêtes sortantes.
