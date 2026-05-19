# Guide de Composant : Agent Runtime

## Présentation Générale
L'**Agent Runtime** (souvent appelé **Agent Engine** ou **Vertex AI Reasoning Engine**) fournit l'environnement d'exécution sans serveur (serverless) et managé pour héberger et exécuter des agents d'IA d'entreprise.

Il agit comme le "conteneur du cerveau" de l'agent, où sont exécutés la logique d'orchestration, les appels aux modèles de langage, la gestion d'état et la sélection des outils. En fonctionnant dans un environnement entièrement géré sur Google Cloud, il garantit que les charges de travail agentiques s'exécutent avec le niveau d'isolation, d'évolutivité et de sécurité requis par les entreprises.

---

## Architecture et Flux d'Exécution

### Initialisation et Découverte Dynamique des Outils
Au démarrage, le runtime interroge l'Agent Registry pour cartographier les outils que l'agent est autorisé à comprendre. Cela évite de coder les points d'accès (endpoints) en dur dans le code de l'agent.

![Initialisation et Découverte Dynamique des Outils](../images/agent_runtime_startup_discovery.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
sequenceDiagram
    autonumber
    participant Container as Conteneur Agent Runtime
    participant Registry as Agent Registry (API)
    participant LLM as Vertex AI LLM

    Container->>Registry: Demander la liste des outils (mcpServers.list)
    Registry-->>Container: Renvoyer les spécifications JSON (ex. legacy-dms, corporate-email)
    note over Container: Analyser les specs & générer les schémas de fonction
    Container->>LLM: Enregistrer les définitions d'outils comme fonctions appelables
    note over LLM: Le modèle est maintenant informé des fonctions et de leurs paramètres
```
</details>

### Flux de Traces d'Observabilité OpenTelemetry
L'Agent Runtime intègre une télémétrie native via OpenTelemetry. Ce diagramme illustre comment les étapes de l'agent, les appels aux modèles et les appels aux outils sont capturés et transmis sous forme de spans de trace.

![Flux de Traces d'Observabilité OpenTelemetry](../images/agent_runtime_opentelemetry_trace.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
flowchart TD
    Query[1. Arrivée de la requête utilisateur] --> Runtime[2. Boucle d'exécution de l'Agent]
    subgraph SG ["Traced Spans via OpenTelemetry"]
        Parse[Analyse du Prompt & Instructions système] --> Model[Appel du modèle Vertex AI LLM]
        Model --> GatewayCall[Appel d'outil via l'Agent Gateway]
        GatewayCall --> ToolExec[Exécution sur le serveur MCP / VPC]
    end
    Runtime --> Parse
    ToolExec -->|Trace Data Exported| Trace[Tableau de bord Google Cloud Trace]
```
</details>

---

## Fonctionnalités Clés et Capacités

### 1. Prise en Charge de Frameworks (ADK)
L'environnement d'exécution est conçu pour exécuter des agents développés à l'aide de frameworks modernes, en particulier l'**Agent Development Kit (ADK)** open-source de Google.
* **Paquet de Déploiement :** Les développeurs programment les agents en Python, empaquettent leurs dépendances et les déploient dans le runtime.
* **Gestion des États (Stateful/Stateless) :** Le runtime gère l'état de la session au fil des échanges, permettant aux agents de conserver le contexte et la mémoire tout au long d'une conversation complexe.

### 2. Découverte Dynamique et Liaison d'Outils (Dynamic Tool Binding)
Contrairement aux architectures classiques où les URL d'API ou d'outils sont codées en dur dans l'application, l'Agent Runtime découple la logique des outils :
* **Intégration avec l'Agent Registry :** Au démarrage, l'agent interroge le catalogue de l'**Agent Registry**.
* **Liaison Dynamique :** Il lit les spécifications des serveurs MCP (Model Context Protocol) et autres services enregistrés. Il enregistre dynamiquement ces capacités comme des outils appelables par le LLM. Ainsi, des outils peuvent être ajoutés, modifiés ou révoqués au niveau du registre sans nécessiter de redéploiement du code de l'agent.

### 3. Observabilité Native
Les workflows agentiques peuvent être complexes et imprévisibles. Pour assurer une transparence totale, l'Agent Runtime intègre une instrumentation OpenTelemetry native :
* **Intégration avec Cloud Trace :** Chaque étape de l'exécution d'un agent (analyse du prompt initial, boucles de planification internes, appels de modèles, exécution d'outils et évaluations de politiques de sécurité) est capturée sous forme de trace span.
* **Diagnostics du Playground :** Le Playground de la console Google Cloud exploite ces traces pour afficher en temps réel le graphe d'appel des outils, l'état des sessions et les journaux de diagnostic pour les administrateurs.

### 4. Isolation Réseau et Egress Sécurisé
Les agents s'exécutant dans le runtime sont isolés de manière sécurisée. Côté réseau :
* **Intégration PSC Interface :** Pour joindre des ressources internes, l'environnement d'exécution est configuré avec une **interface Private Service Connect (PSC)** ciblant votre Agent Gateway.
* Tout appel sortant vers des API externes ou des outils internes est contraint de transiter par cette passerelle, garantissant sa conformité avec les règles IAM (IAP) et de sécurité des contenus (Model Armor).

---

## Relations avec les autres composants

* **Agent Identity :** Lorsqu'il est déployé avec l'option `--enable-agent-identity`, le runtime provisionne un compte de service unique / identifiant SPIFFE pour représenter l'agent. Les connexions mTLS étabelles par le runtime portent automatiquement cette identité.
* **Agent Gateway :** Tous les flux sortants du runtime sont transférés directement à l'Agent Gateway pour gouvernance.
* **Agent Registry :** Sert de catalogue de démarrage dans lequel le runtime découvre les outils disponibles pour l'agent.
* **Policies :** L'accès aux outils par le runtime est encadré par des politiques IAM (IAP) et de contenu (Model Armor) évaluées au niveau de la passerelle.
