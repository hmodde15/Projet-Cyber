# Section 10 — Governance and Compliance

La **gouvernance** fixe le cadre : qui décide, selon quelles règles, pour atteindre quels objectifs. La **conformité** vérifie que l'organisation respecte les lois, les contrats et ses propres règles. Avec la gestion des risques, elles forment le modèle **GRC**. Cette section détaille la hiérarchie des documents (**policy → standard → procedure → playbook**), les structures de gouvernance et les conséquences de la non-conformité.

| Domaine du GRC | Objectif |
|:--|:--|
| **Governance** | Diriger l'organisation et **aligner** l'IT sur ses objectifs |
| **Risk management** | Identifier, analyser et traiter les risques |
| **Compliance** | Respecter lois, réglementations, contrats et politiques internes |

---

## 1. La gouvernance

Elle doit rester **alignée** sur les objectifs de l'organisation et être **surveillée** (efficacité, forces, faiblesses) puis **révisée** quand l'environnement change : passage au télétravail, nouvelle réglementation sur les données.

| Structure | Rôle |
|:--|:--|
| **Board of directors** | Élu par les actionnaires, **supervise** la direction |
| **Committees** | Sous-groupes du conseil spécialisés : audit, risques, sécurité, conformité |
| **Government entities** | Établissent les **lois** et réglementations à respecter |
| **Centralized** | Décisions prises **au sommet** : cohérence, mais lenteur |
| **Decentralized** | Décisions **réparties** entre entités : réactivité, mais risque d'incohérence |

---

## 2. La hiérarchie documentaire

```text
Policy (quoi et pourquoi) ─► Standard (exigences précises) ─► Procedure (comment) ─► Playbook (que faire face à cette situation)
```

| Document | Rôle | Exemple : les mots de passe |
|:--|:--|:--|
| **Policy** | Règle **générale**, obligatoire | « Les mots de passe doivent être protégés » |
| **Standard** | Exigence **précise et mesurable** | « 14 caractères minimum, stockage haché et salé » |
| **Procedure** | **Étapes** pour réaliser une tâche | Comment réinitialiser un mot de passe |
| **Playbook** | Guide opérationnel pour **une situation** | Que faire quand un compte est compromis |

> [!NOTE]
> Les **guidelines** (recommandations) complètent cette hiérarchie : elles conseillent sans imposer.

### Les politiques

| Policy | Objet |
|:--|:--|
| **AUP** (*Acceptable Use Policy*) | Usage **autorisé** d'Internet, des postes, du réseau, des comptes |
| **Information security policy** | Grandes orientations : classification, contrôle d'accès, chiffrement, sécurité physique |
| **Business continuity** | Maintenir l'activité malgré une perturbation |
| **Disaster recovery** | Restaurer les systèmes après un sinistre |
| **Incident response** | Cadre de réponse aux incidents : rôles, délais, limitation des dégâts |
| **SDLC** | Sécurité et qualité dans le **cycle de développement** logiciel |
| **Change management** | Demande, évaluation, approbation, réalisation et suivi des **changements** |

### Les standards

| Standard | Contenu |
|:--|:--|
| **Password** | Longueur, complexité, unicité, stockage **haché** |
| **Access control** | Modèle utilisé : **DAC**, **MAC**, **RBAC** |
| **Physical security** | Contrôles environnementaux : extinction incendie, CVC, alimentation redondante |
| **Encryption** | Algorithmes et longueurs de clé selon l'usage |

| Modèle d'accès | Qui décide |
|:--|:--|
| **DAC** (*Discretionary*) | Le **propriétaire** de la ressource |
| **MAC** (*Mandatory*) | Une **autorité centrale**, selon des niveaux de classification |
| **RBAC** (*Role-Based*) | Le **rôle** de l'utilisateur |

| Principe | Définition |
|:--|:--|
| **Least privilege** | Uniquement les droits **nécessaires** à la tâche |
| **Separation of duties** | Une tâche sensible est **répartie** entre plusieurs personnes (celui qui crée un fournisseur ne valide pas le paiement) |

### Les procédures

| Procédure | Contenu |
|:--|:--|
| **Évacuation d'urgence** | Conduite à tenir en cas d'incendie ou de catastrophe |
| **Sauvegarde** | Quoi, quand, comment, où stocker, comment **vérifier** |
| **Change management** | Demande → analyse → évaluation des risques → **approbation** → planification → mise en œuvre → vérification → documentation |
| **Onboarding** | Compte, droits, matériel, applications |
| **Offboarding** | **Désactivation** des comptes, retrait des accès, récupération du matériel, transfert des données |

---

## 3. Les facteurs à prendre en compte

| Facteur | Exemples |
|:--|:--|
| **Réglementaire** | Amendes, sanctions en cas de non-respect |
| **Légal** | Droit du travail, santé et sécurité, contrats, litiges |
| **Sectoriel** | Standards et attentes propres au secteur |
| **Géographique** | Exigences locales, régionales, nationales, internationales |

---

## 4. La conformité

| Notion | Définition |
|:--|:--|
| **Compliance monitoring** | Vérifier **régulièrement** que les opérations respectent les exigences |
| **Internal reporting** | Vérifier le respect de ses **propres** politiques |
| **External reporting** | Démontrer la conformité aux **régulateurs**, **auditeurs**, **clients** |
| **Attestation** | **Déclaration formelle** d'un responsable : les contrôles respectent les exigences |
| **Acknowledgement** | **Reconnaissance** d'une exigence (l'employé atteste avoir lu la politique) |
| **Automatisation** | Collecte, contrôles et rapports automatiques, visibilité en temps réel |

| Notion | Rôle | Mémo |
|:--|:--|:--|
| **Due diligence** | **Identifier** et comprendre les risques | Chercher |
| **Due care** | **Agir** de façon raisonnable pour les réduire | Agir |

### Les conséquences de la non-conformité

| Conséquence | Exemple |
|:--|:--|
| **Fines** | Amendes (jusqu'à 4 % du CA mondial avec le RGPD) |
| **Sanctions** | Mesures administratives ou réglementaires |
| **Reputational damage** | Perte de confiance des clients et investisseurs |
| **Loss of license** | Perte de l'autorisation d'exercer |
| **Contractual impacts** | Pénalités, rupture de contrat, litiges |

---

> [!TIP]
> **À retenir**
> - **GRC** = Governance, Risk management, Compliance.
> - **Policy** = quoi/pourquoi, **standard** = exigence précise, **procedure** = comment, **playbook** = réponse à une situation.
> - **Due diligence** = identifier les risques, **due care** = agir pour les réduire.
> - **Attestation** = déclaration formelle, **acknowledgement** = reconnaissance par l'intéressé.
