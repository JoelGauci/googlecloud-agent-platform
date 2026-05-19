# Guide de Composant : Policies (Politiques de Sécurité)

## Présentation Générale
Les **Policies** (politiques) constituent le cadre réglementaire et de gouvernance de Gemini Enterprise Agent Platform. Elles définissent les limites opérationnelles de vos agents d'IA : **qui** peut accéder à **quel** outil, sous **quelles** conditions, et **quelles** informations sont autorisées à transiter.

Plutôt que de s'appuyer sur des barrières de sécurité logicielles facultatives ou d'obliger les développeurs à coder manuellement des contrôles de sécurité dans chaque agent, la plateforme applique ces politiques au niveau de l'infrastructure via l'**Agent Gateway**. Cela garantit que la sécurité et la conformité sont appliquées de manière universelle, même si un agent se comporte de manière imprévisible ou fait l'objet d'attaques par injection de prompt.

---

## Flux d'Exécution des Politiques de Sécurité
Ce diagramme montre comment le trafic passe à travers les couches d'autorisation au niveau de la requête, puis de désensibilisation (DLP) au niveau de la réponse, sur l'Agent Gateway.

![Flux d'Exécution des Politiques de Sécurité](../images/policies_execution_flow.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
flowchart TD
    Request[Requête sortante de l'Agent] --> GW[Agent Gateway]
    
    subgraph SG1 ["Request Authorization Stage (REQUEST_AUTHZ)"]
        GW --> IAP{Contrôle IAM IAP}
        IAP -->|Non autorisé| Block403[Bloquer avec HTTP 403]
        IAP -->|Autorisé| CEL{Évaluation des conditions CEL}
        CEL -->|Échec de la condition| Block403
    end

    subgraph SG2 ["Content Filtering Stage (CONTENT_AUTHZ)"]
        CEL -->|Condition validée| MA{Filtres de sécurité Model Armor}
        MA -->|Injection de prompt / Jailbreak détecté| Block400[Bloquer avec HTTP 400]
    end

    MA -->|Payload approuvé| Tool[Egress vers le serveur MCP / Outil du VPC]
    
    Tool --> Response[Réponse brute de l'outil]
    
    subgraph SG3 ["Response Sanitization Stage (CONTENT_AUTHZ)"]
        Response --> DLP{Modèle DLP d'inspection}
        DLP -->|PII / SSN détecté| Redact[Le modèle DLP masque les données]
        DLP -->|Aucune donnée sensible| Deliver[Transmettre la réponse brute]
        Redact --> Deliver
    end
    
    Deliver --> Runtime[Conteneur Agent Runtime]
```
</details>

---

## Types de Politiques

### 1. Politiques d'Accès IAP (IAM & Autorisation)
Ces politiques contrôlent l'accès réseau et applicatif entre les agents et les outils cibles.
* **Mécanisme :** Géré par l'extension de service `REQUEST_AUTHZ` sur l'Agent Gateway en conjonction avec **Identity-Aware Proxy (IAP)**.
* **Autorisations :** Les agents reçoivent le rôle `roles/iap.egressor` sur des ressources spécifiques déclarées dans l'Agent Registry.
* **Contrôle d'Accès Basé sur des Attributs (ABAC) :** Il est possible d'associer des conditions rédigées en langage CEL (Common Expression Language) aux liaisons IAM. Cela permet de définir des règles contextuelles extrêmement précises :
  * **Restriction en Lecture Seule :** Restreindre un agent à n'appeler que les outils configurés en lecture seule sur un serveur MCP :
    ```cel
    api.getAttribute('iap.googleapis.com/mcp.tool.isReadOnly', false) == true
    ```
  * **Restriction à un Outil Spécifique :** N'autoriser l'accès qu'à un outil portant un nom précis :
    ```cel
    api.getAttribute('iap.googleapis.com/mcp.toolName', '') == 'summarize_document'
    ```
  * **Exigence de canal mTLS :** Imposer que la connexion provienne d'un canal mTLS cryptographiquement sécurisé :
    ```cel
    api.getAttribute('iap.googleapis.com/request.auth.type', '') == 'mTLS'
    ```

### 2. Politiques de Contenu Model Armor (Sécurité des Payloads & DLP)
Ces politiques protègent contre les comportements malveillants et la fuite de données en analysant le contenu des requêtes et des réponses HTTP.
* **Mécanisme :** Pris en charge par l'extension de service `CONTENT_AUTHZ` sur l'Agent Gateway et adossé à des modèles de configuration **Model Armor**.
* **Filtres et Protections Supportés :**
  * **Détection d'Injection de Prompt (Prompt Injection Shield) :** Bloque les requêtes malveillantes conçues pour écraser les instructions système de l'agent ou détourner ses boucles de planification.
  * **Protection contre les Jailbreaks :** Bloque les tentatives d'utilisateurs cherchant à contourner les barrières éthiques ou sécuritaires du modèle.
  * **Garde-fous d'IA Responsable (RAI) :** Recherche les contenus toxiques, haineux, de harcèlement ou d'incitation à la violence.
  * **Masquage des Données Sensibles (DLP / SDP) :** S'intègre aux modèles Google Cloud Data Loss Prevention (DLP) pour inspecter le trafic. Par instance, si un outil renvoie un enregistrement de base de données contenant un numéro de sécurité sociale (SSN) ou un compte bancaire, DLP le détecte et le remplace automatiquement par un jeton (ex. `[US_SOCIAL_SECURITY_NUMBER]`) avant qu'il ne soit livré à l'agent ou affiché sur la console de l'utilisateur.

---

## Relations avec les autres composants

* **Agent Gateway :** La passerelle est le **point d'application et de contrôle technique** pour l'ensemble des politiques IAP et Model Armor.
* **Agent Identity :** Les politiques d'accès sont associées directement au principal de l'Agent Identity, reliant les privilèges aux charges de travail.
* **Agent Registry :** Les politiques d'accès ciblent individuellement les ressources du registre (`mcpServers` ou `endpoints`), permettant un contrôle d'accès par outil.
* **Agent Runtime :** Exécute la logique métier qui génère le trafic et les charges utiles (payloads) soumis à l'évaluation de ces politiques.
