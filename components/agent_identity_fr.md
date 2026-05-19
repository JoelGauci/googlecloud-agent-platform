# Guide de Composant : Agent Identity

## Présentation Générale
L'**Agent Identity** est la fondation de la sécurité et de la traçabilité de Gemini Enterprise Agent Platform. Ce composant fournit une identité unique, vérifiable par cryptographie et traçable pour chaque agent d'IA s'exécutant au sein de l'environnement.

Au lieu de s'appuyer sur des identifiants partagés, des clés d'API ou des clés de compte de service à hauts privilèges, chaque agent est traité comme un acteur de sécurité de premier ordre (principal IAM). Cela permet aux administrateurs réseau et de sécurité d'appliquer le **principe du moindre privilège** et d'auditer chaque appel réseau en remontant jusqu'à l'instance précise d'agent qui en est à l'origine.

---

## Concepts Clés et Formats d'Identifiants

### 1. Identité Cryptographique (SPIFFE & mTLS)
L'identité de l'agent repose sur la spécification standard de l'industrie SPIFFE (Secure Production Identity Framework for Everyone).
* Lorsqu'un agent est déployé avec l'option `--enable-agent-identity`, la plateforme génère automatiquement un certificat d'identité.
* Chaque connexion sortante établie de l'agent vers l'Agent Gateway s'effectue via **mTLS (mutual TLS)**. La passerelle valide cryptographiquement cette identité compatible SPIFFE avant de traiter le trafic.

### 2. Formats des Principals et PrincipalSets
Les identités d'agents se résolvent en identifiants IAM structurés qui peuvent être référencés directement dans les politiques IAM de Google Cloud :

* **Principal Individuel d'Agent (Individual Agent Principal) :** Identifie de manière unique une instance d'agent déployée dans le runtime (Reasoning Engine).
  ```
  principal://agents.global.org-{ORG_ID}.system.id.goog/resources/aiplatform/projects/{PROJECT_NUMBER}/locations/{REGION}/reasoningEngines/{AGENT_ID}
  ```
  *Cas d'usage :* Accorder des droits spécifiques à une instance d'agent de prêt immobilier en production, sans en faire bénéficier les instances de test.

* **PrincipalSet à l'échelle d'un Projet (Project-Wide PrincipalSet) :** Regroupe tous les agents s'exécutant au sein d'un projet Google Cloud particulier.
  ```
  principalSet://agents.global.org-{ORG_ID}.system.id.goog/attribute.platformContainer/aiplatform/projects/{PROJECT_NUMBER}
  ```
  *Cas d'usage :* Accorder des accès en lecture seule à des registres communs ou des API de base pour tous les agents d'un projet de développement.

---

## Impersonation et Délégation (Flux de sortie / Egress MCP)

Les agents d'IA doivent régulièrement appeler des outils en aval (tels que des services Cloud Run ou des API internes). Cependant, de nombreux systèmes hérités ne reconnaissent pas nativement les identifiants fédérés `agents.global`.

Pour résoudre cela, la plateforme utilise le mécanisme d'**Impersonation Sécurisée** :
1. **Compte de Service Cible :** Un compte de service dédié est créé (ex. `agent-mcp-invoker@<project-id>.iam.gserviceaccount.com`).
2. **Droits de Création de Jetons :** Le principal d'identité de l'agent (Agent Identity) reçoit le rôle `roles/iam.serviceAccountTokenCreator` sur le projet ou le compte de service.
3. **Génération de Jeton ID OIDC :** Lors de l'exécusion, l'agent usurpe l'identité (impersonate) du compte de service cible pour générer des jetons OIDC temporaires à courte durée de vie.
4. **Authentification en Aval :** Ce jeton OIDC est attaché à l'en-tête HTTP des requêtes. Les services cibles (comme Cloud Run) valident ce jeton, authentifiant ainsi l'appel sans que l'agent n'ait à stocker de clés statiques.

### Diagramme du Flux de Délégation d'Identité

![Diagramme du Flux de Délégation d'Identité](../images/agent_identity_delegation_flow.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
sequenceDiagram
    autonumber
    participant Agent as Agent Runtime (Principal Agent Identity)
    participant IAM as Service IAM Google Cloud
    participant SA as Compte de Service (agent-mcp-invoker)
    participant Target as Cible Sortante (Cloud Run)

    Agent->>IAM: Demander un jeton ID OIDC en usurpant l'identité du SA cible
    note over IAM: Vérifier que le principal Agent Identity possède le rôle roles/iam.serviceAccountTokenCreator
    alt L'agent ne possède pas les permissions de création de jeton
        IAM-->>Agent: 403 Forbidden (Impersonation refusée)
    else Impersonation autorisée
        IAM->>SA: Générer un jeton ID OIDC temporaire
        SA-->>IAM: Renvoyer le jeton ID (JWT signé par Google)
        IAM-->>Agent: Transmettre le jeton ID OIDC (JWT)
    end
    Agent->>Target: Envoyer la requête HTTP + en-tête "Authorization: Bearer <OIDC_JWT>"
    note over Target: Valider la signature Google & vérifier le rôle roles/run.invoker pour ce SA
    Target-->>Agent: HTTP 200 OK (Requête traitée)
```
</details>

---

## Relations avec les autres composants

* **Agent Runtime :** Héberge l'agent et monte son certificat SPIFFE, injectant l'identité cryptographique dans chaque connexion réseau.
* **Agent Gateway :** Agit comme le validateur de la connexion. Il lit le certificat client mTLS, en extrait l'identité et la transmet aux services d'évaluation des politiques.
* **Policies :** Les règles de sécurité (telles que les accès sortants via IAP) sont définies en désignant l'identité de l'agent comme membre (`member = "principal://..."`).
* **Agent Registry :** Les endpoints et serveurs MCP enregistrés sont protégés par des règles IAM évaluant si l'identité de l'agent appelant dispose des privilèges nécessaires.
