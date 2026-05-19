# Cartographie Architecturale : Liens entre les composants de la plateforme

Ce document présente une cartographie complète, visuelle et structurelle des relations, intégrations et flux d'exécutions entre les cinq composants clés de la plateforme d'agents Gemini Enterprise :
1. **Agent Runtime**
2. **Agent Identity**
3. **Agent Gateway**
4. **Agent Registry**
5. **Policies (Politiques)**

---

## Carte Relationnelle des Composants

Le diagramme ci-dessous illustre les liaisons structurelles et les flux de trafic entre les composants de la plateforme.

![Carte Relationnelle des Composants](../images/components_relationship_map.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
classDiagram
    class Agent_Runtime {
        +Exécute la logique de l'agent (ADK/Python)
        +Découvre dynamiquement les outils approuvés
        +Établit le canal sortant mTLS
    }
    class Agent_Identity {
        +Certificat SPIFFE / Identifiant mTLS
        +Principal Individuel d'Agent
        +PrincipalSet à l'échelle d'un Projet
    }
    class Agent_Gateway {
        +Gouverne le trafic sortant (Egress)
        +Network Attachment PSC-Interface
        +Moteur de Peering DNS privatif
    }
    class Agent_Registry {
        +Catalogue d'API Google
        +Registre de serveurs MCP (Toolspecs)
        +Hiérarchie IAM des ressources d'outils
    }
    class Policies {
        +Extension IAP REQUEST_AUTHZ (IAM/ABAC)
        +Extension Model Armor CONTENT_AUTHZ (DLP/PII)
        +Conditions CEL applicatives
    }

    Agent_Runtime "1" --> "1" Agent_Identity : Usurpe l'identité / Représente cryptographiquement
    Agent_Runtime "1" --> "1" Agent_Registry : Interroge le catalogue d'outils au démarrage
    Agent_Runtime "1" --> "Egress Traffic" Agent_Gateway : Oriente tout le flux sortant vers
    Agent_Gateway "1" --> "1" Agent_Registry : Valide que l'URL ciblée y est bien répertoriée
    Agent_Gateway "1" --> "Évalue" Policies : Déclenche les extensions de service pour
    Policies "1" --> "Applique sur" Agent_Identity : Vérifie les permissions du principal désigné
    Policies "1" --> "S'associe à" Agent_Registry : Se lie de manière granulaire à chaque ressource
```
</details>

---

## Cycle de vie de l'exécution de bout en bout (Phases A-D)

Le diagramme de séquence ci-dessous cartographie le flux chronologique de traitement d'une requête d'agent, représentant visuellement les 16 étapes à travers les différents acteurs de la plateforme.

![Cycle de vie de l'exécution de bout en bout](../images/lifecycle_execution_flow_fr.svg)

<details>
<summary>📊 Click to view raw Mermaid code / Cliquez pour voir le code Mermaid brut</summary>

```plaintext
sequenceDiagram
    autonumber
    actor DevAdmin as Développeur / Admin
    actor User as Utilisateur Final
    participant GE as Gemini Enterprise
    participant Runtime as Agent Runtime
    participant Ident as Agent Identity
    participant Registry as Agent Registry
    participant GW as Agent Gateway
    participant IAP as IAP (REQUEST_AUTHZ)
    participant MA as Model Armor (CONTENT_AUTHZ)
    participant Tool as VPC Client (Serveur MCP)

    %% Phase A
    note over DevAdmin, Registry: Phase A : Initialisation & Découverte (Au démarrage)
    DevAdmin->>Runtime: 1. Déployer le code avec identité activée
    Runtime->>Ident: 2. Associer le cert SPIFFE & établir l'Agent Identity
    Runtime->>Registry: 3. Interroger le registre (mcpServers.list)
    Registry-->>Runtime: 4. Renvoyer les specs approuvées & enregistrer les fonctions

    %% Phase B
    note over User, Runtime: Phase B : Exécution d'un Échange (L'action utilisateur)
    User->>GE: 5. Envoyer le prompt : "Vérifie le revenu de ce contribuable"
    GE->>Runtime: 6. Décision du modèle : appel d'outil par le LLM
    Runtime->>GW: 7. Routage proxy : acheminer l'appel via mTLS & PSC-I

    %% Phase C
    note over GW, Tool: Phase C : Application de la Sécurité (Sur la passerelle)
    GW->>GW: 8. Validation mTLS : terminer le tunnel & extraire l'Agent Identity
    GW->>Registry: 9. Contrôle conformité : vérifier que la cible est enregistrée
    GW->>IAP: 10. REQUEST_AUTHZ : évaluer le rôle egress IAM & conditions CEL
    GW->>MA: 11. CONTENT_AUTHZ : scanner le prompt contre les injections & RAI
    GW->>Tool: 12. Egress Privé : acheminer l'appel vers l'ILB privé du VPC

    %% Phase D
    note over Tool, GE: Phase D : Exécution en aval & DLP (Masquage de la réponse)
    Tool->>Tool: 13. Traitement outil : exécution et génération de données
    Tool-->>GW: 14. Transit retour : réponse brute avec données sensibles (PII)
    GW->>MA: 15. Masquage DLP : inspecter et caviarder le PII (SSN)
    GW-->>Runtime: 16. Retour sécurisé : livrer la réponse désensibilisée à l'Agent
    Runtime-->>GE: Finaliser la requête avec les données protégées
    GE-->>User: Afficher le profil sécurisé et caviardé
```
</details>

---

## Description Détaillée du Flux d'Interaction

Retrouvez ci-dessous la description chronologique pas à pas des 16 étapes d'exécutions présentées dans le diagramme visuel ci-dessus :

### Phase A : Initialisation & Découverte (Au démarrage)
1. **Déploiement de l'agent :** Le développeur déploie le code ADK en Python sur l'**Agent Runtime** avec l'argument `--enable-agent-identity`.
2. **Génération de l'identité :** La plateforme associe un certificat SPIFFE au conteneur, établissant l'**Agent Identity**.
3. **Interrogation du registre :** Le conteneur de l'agent démarre et interroge le catalogue de l'**Agent Registry** via l'appel `mcpServers.list`.
4. **Liaison des fonctions :** Le registre renvoie la liste des outils autorisés (ex. les schémas du serveur `legacy-dms`). L'agent les enregistre à la volée comme fonctions exécutables par le LLM.

### Phase B : Exécution d'un Échange (L'action de l'utilisateur)
5. **Saisie utilisateur :** Un utilisateur pose une question dans Gemini Enterprise : *"Vérifie le revenu déclaré de ce contribuable."*
6. **Décision du modèle :** Le modèle Gemini LLM analyse la requête, détecte qu'il a besoin d'interroger un outil interne et génère une requête d'appel d'outil ciblant le service `income-verification`.
7. **Routage proxy :** L'intercepteur réseau de l'agent runtime capture cet appel sortant. Étant configuré pour utiliser l'**Agent Gateway**, il achemine la requête en mTLS via une interface Private Service Connect (PSC).

### Phase C : Application de la Sécurité (Au niveau de la passerelle)
8. **Validation mTLS :** L'**Agent Gateway** reçoit la connexion, termine le tunnel TLS et extrait le jeton cryptographique **Agent Identity**.
9. **Contrôle de conformité du domaine :** La passerelle vérifie que la destination demandée figure dans l'**Agent Registry**. Tout appel vers un hôte non répertorié est rejeté.
10. **REQUEST_AUTHZ (Contrôle IAM/IAP) :** La passerelle déclenche l'extension de service IAP. **IAP** vérifie si l'**Agent Identity** dispose du rôle `roles/iap.egressor` sur la ressource concernée (`mcpServers/income-verification`).
    * *Note :* Si une condition CEL est présente (ex. vérifier que l'outil est en lecture seule), IAP valide le contenu. Si l'appel n'est pas autorisé, une erreur `403 Forbidden` est renvoyée.
11. **CONTENT_AUTHZ (Scan de contenu) :** La passerelle diffuse le corps de la requête vers **Model Armor**. Celui-ci inspecte le prompt pour bloquer les injections et tentatives de détournement.
12. **Egress Privé :** Une fois validée, la requête transite via l'attachement réseau PSC vers le VPC d'entreprise pour atteindre l'Internal Load Balancer (ILB) privé.

### Phase D : Exécution en aval & Masquage DLP (Sécurisation de la réponse)
13. **Traitement par l'outil :** L'ILB achemine la requête vers le conteneur Cloud Run hébergeant le **serveur MCP**. L'outil s'exécute et renvoie les données brutes (contenant un numéro de sécurité sociale confidentiel).
14. **Transit retour :** La passerelle intercepte la réponse brute de l'outil et la transmet à l'extension **Model Armor / DLP**.
15. **Masquage de données :** Le modèle DLP identifie le numéro de sécurité sociale et le masque, le remplaçant par la mention `[US_SOCIAL_SECURITY_NUMBER]`.
16. **Retour sécurisé :** La réponse nettoyée et approuvée est retournée à l'agent dans l'**Agent Runtime**, qui finalise sa réponse et l'affiche en toute sécurité dans l'interface Gemini Enterprise de l'utilisateur.
