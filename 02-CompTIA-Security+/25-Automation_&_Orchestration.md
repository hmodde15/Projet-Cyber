# Section 25 — Automation and Orchestration

L'**automatisation** exécute une tâche sans intervention humaine ; l'**orchestration** enchaîne plusieurs tâches automatisées dans un workflow. En sécurité, elles réduisent le temps de réaction, appliquent les configurations de référence et libèrent les analystes des tâches répétitives. Cette section présente le **SOAR**, les cas d'usage (tickets, onboarding, sécurité, développement), les risques à évaluer et les **API**.

---

## 1. Les définitions

| Notion | Principe | Exemple |
|:--|:--|:--|
| **Automation** | **Une** tâche automatisée | Créer un ticket quand un formulaire est envoyé |
| **Orchestration** | **Plusieurs** tâches coordonnées dans un workflow | Créer, catégoriser, prioriser et escalader le ticket |
| **SOAR** | Plateforme de **S**ecurity **O**rchestration, **A**utomation and **R**esponse | Enrichir une alerte, isoler un poste, bloquer une IP |
| **Playbook** | Liste structurée d'**actions** pour un scénario | Que faire en cas de phishing |
| **Runbook** | **Procédure** opérationnelle détaillée, manuelle ou automatisée | Comment isoler un poste dans l'EDR |

Exemple d'orchestration sur un poste infecté :

```text
Isoler ─► Image disque (forensic) ─► Analyse ─► Formatage (après autorisation) ─► Image propre ─► Validation ─► Reconnexion
```

Les étapes sensibles (préservation des preuves, reconnexion) peuvent exiger une **validation humaine**.

---

## 2. Avant d'automatiser

L'automatisation convient aux tâches **répétitives**, **stables** et **prévisibles**.

| Point à évaluer | Question |
|:--|:--|
| **Complexity** | Le processus est-il connu et documenté ? |
| **Cost** | Matériel, logiciels, personnel, support continu |
| **Single point of failure** | Une panne de l'automatisation bloque-t-elle un processus critique ? |
| **Redundancy** | Existe-t-il un secours ou une procédure **manuelle** ? |
| **Technical debt** | Les scripts vieillissants et non documentés deviennent ingérables |
| **Ongoing supportability** | A-t-on les compétences pour la maintenir ? |
| **Integrations** | Dépendances entre systèmes (API, webhooks) |

| Bénéfice | Effet |
|:--|:--|
| **Efficiency / time savings** | Tâches répétitives plus rapides |
| **Enforcing baselines** | Configurations de référence appliquées automatiquement |
| **Standard infrastructure configuration** | Cohérence de l'infrastructure |
| **Secure scaling** | Plus de systèmes sans plus de tâches manuelles |
| **Employee retention** | Moins de tâches pénibles |
| **Reaction time** | Délai détection → action réduit |
| **Workforce multiplier** | Une équipe traite plus sans grossir |

---

## 3. Les cas d'usage

### Tickets

| Automatisation | Étapes |
|:--|:--|
| **Création** | Surveillance des demandes → création du ticket → extraction des informations → **catégorisation** → **priorité** → notification |
| **Escalade** | Critères selon urgence et **SLA** → règles (priorité, délai, statut) → transfert au niveau supérieur → suivi → clôture |

Bénéfices : efficacité, cohérence, scalabilité, transparence, traçabilité.

### Onboarding

| Notion | Contenu |
|:--|:--|
| **User provisioning** | Créer le compte, attribuer les **rôles** du poste, notifier, synchroniser (messagerie, outils de travail, communication) |
| **Resource provisioning** | Analyse des besoins → attribution → configuration → **vérification** → retour utilisateur |

Automatisables aussi : formations, matériel, checklists. Bénéfices : productivité, **moins d'erreurs**, expérience cohérente, traces documentaires.

### Sécurité

| Mécanisme | Rôle |
|:--|:--|
| **Guardrails** | Contrôles automatiques qui **empêchent ou corrigent** une configuration non sûre (révoquer une permission, reconfigurer, isoler) |
| **Security groups** | **Pare-feu virtuels** des ressources cloud, attribués et ajustés automatiquement |
| **Service access management** | Revues d'accès automatiques, restriction d'accès en cas d'activité anormale, activation ou désactivation de services |
| **RBAC automatisé** | Droits ajustés à l'**arrivée**, au **changement de poste** et au **départ** |

### Développement

| Pratique | Principe |
|:--|:--|
| **Continuous Integration** (CI) | Fusionner le code **fréquemment** et lancer des **tests automatiques** |
| **Continuous Delivery** | Code construit, testé et **prêt à déployer** ; une **approbation humaine** peut précéder la production |
| **Continuous Deployment** | Déploiement **automatique** en production après réussite des tests |
| **Release** | Préparer une nouvelle version |
| **Deployment** | L'installer dans un environnement |
| **Rollback** | **Revenir** à la version précédente en cas de problème |

---

## 4. API et intégrations

Une **API** permet aux applications de communiquer : administration, supervision, **provisioning**, configuration, **deprovisioning**.

| Critère | **REST** | **SOAP** |
|:--|:--|:--|
| Nature | **Style architectural** | **Protocole** de messagerie |
| Transport | HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), ressources en URI | Enveloppe XML standardisée |
| Format | Souvent **JSON** | **XML** |
| Caractère | Léger, flexible | Formel, normes de sécurité intégrées (WS-Security) |

Un **webhook** envoie automatiquement une notification à une autre application quand un **événement** se produit (le contraire d'une interrogation régulière).

```text
Événement (outil A) ─► Webhook ─► Plateforme d'automatisation ─► API de l'outil B ─► Action (créer un compte, bloquer une IP)
```

---

> [!TIP]
> **À retenir**
> - **Automation** = une tâche, **orchestration** = workflow ; **SOAR** = orchestration + automatisation + réponse.
> - **Playbook** = quoi faire, **runbook** = comment faire ; prévoir une **procédure manuelle** de secours.
> - Risques : **SPOF**, **technical debt**, coût, maintenabilité ; **guardrails** corrigent automatiquement.
> - **CI** = tests à chaque fusion, **continuous delivery** = prêt à déployer, **continuous deployment** = déployé automatiquement ; **REST** = style (JSON), **SOAP** = protocole (XML).
