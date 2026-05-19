# Guide de Composant : Agent Registry

## Présentation Générale
L'**Agent Registry** (faisant partie de `agentregistry.googleapis.com`) est le catalogue centralisé et la bibliothèque de gouvernance de tous les outils, API et intégrations externes mis à la disposition des agents d'IA.

En maintenant un registre de référence faisant foi, la plateforme sépare la **définition des outils** de l'**implémentation de la logique de l'agent**. Au lieu de coder en dur les URL d'API, les informations de connexion et les schémas fonctionnels directement dans le code de l'agent, les développeurs enregistrent les outils de manière centralisée. Les agents interrogent le registre lors de leur exécution pour découvrir et lier dynamiquement leurs capacités, tandis que les équipes de sécurité bénéficient d'un tableau de bord unique pour inspecter et gouverner chaque connexion réseau.

---

## Architecture et Hiérarchie des Ressources du Registre
L'Agent Registry est structuré de manière hiérarchique au sein de votre projet Google Cloud, définissant des arbres de ressources clairs pour les serveurs MCP et les points d'accès standards.

![Architecture et Hiérarchie des Ressources du Registre](../images/agent_registry_hierarchy.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
graph TD
    Project[Projet Google Cloud] --> Location[Localisation / Région]
    Location --> Registry[Agent Registry]
    
    subgraph Arbre des Endpoints
        Registry --> Endpoints[endpoints/]
        Endpoints --> EndA[Vertex AI Platform / aiplatform]
        Endpoints --> EndB[Discovery Engine / search]
    end

    subgraph Arbre des Serveurs MCP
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

## Types de Ressources Clés

L'Agent Registry gère deux types principaux de services :

### 1. Serveurs MCP (`mcpServers`)
Model Context Protocol (MCP) is the open standard that allows foundation models to securely interact with external data and tools. Le registre répertorie ces serveurs :
* **Métadonnées :** Enregistre les noms, descriptions et équipes responsables.
* **Spécification d'Interface :** Référence le schéma JSON des spécifications d'outils (ex. `toolspec.json`). Ce schéma définit ce que fait l'outil, ses arguments (entrées) et ses sorties, que le LLM analyse pour décider d'une invocation.
* **Liaison d'URL Cible :** Pointe vers l'hôte physique (ex. `https://legacy-dms.mcp.agw.example.com/mcp` ou des URL Cloud Run publiques standards).

### 2. Endpoints Standards (`endpoints`)
Pour les API traditionnelles, les connexions à des bases de données ou des services Google Cloud :
* **Intégration d'API Google :** Le registre répertorie les services Google Cloud standards (tels que Vertex AI `aiplatform`, Discovery Engine ou les outils de recherche Google) avec des spécifications d'interface adaptées.
* **API REST/gRPC Personnalisées :** Les API web internes ou tierces non-MCP sont cataloguées, offrant à l'agent des correspondances d'interface standardisées.

---

## Avantages Majeurs pour la Sécurité et la Gouvernance

### 1. Découverte Dynamique au Démarrage
Lorsqu'un agent s'initialise dans l'Agent Runtime, il n'a pas besoin d'être configuré avec une liste figée d'URL d'outils. Au lieu de cela, il interroge l'Agent Registry :
* "Quels outils sont disponibles sous le chemin `projects/{project_id}/locations/{region}` ?"
* Le registre renvoie la liste des serveurs MCP (`mcpServers`) et points d'accès (`endpoints`) approuvés.
* L'agent lit la spécification de chaque outil et l'enregistre à la volée.

### 2. Hiérarchie de Ressources IAM Granulaire
Chaque entrée de l'Agent Registry est représentée comme une ressource à part entière dans la hiérarchie IAM de Google Cloud. Par exemple :
```
projects/{PROJECT_ID}/locations/{REGION}/mcpServers/legacy-dms
```
Puisqu'il s'agit de ressources IAM distinctes, les équipes de sécurité peuvent attribuer des **politiques IAM au niveau de la ressource** (via les contrôles d'accès Identity-Aware Proxy). Vous pouvez autoriser l'Agent A à accéder à l'outil `legacy-dms` tout en bloquant strictement l'Agent B, même s'ils s'exécutent dans le même projet Google Cloud.

---

## Relations avec les autres composants

* **Agent Runtime :** Interroge le registre à l'initialisation pour découvrir dynamiquement les outils et lier leurs fonctions.
* **Agent Gateway :** La passerelle consulte le registre pour valider que les requêtes sortantes ciblent un domaine officiellement enregistré, bloquant immédiatement tout trafic non répertorié.
* **Policies :** Sert de point d'ancrage pour l'attribution des rôles IAM IAP (`roles/iap.egressor`).
* **Agent Identity :** Désigne le principal évalué par les politiques IAM du Registre pour vérifier l'autorisation d'accès avant toute connexion.
